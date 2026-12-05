---
title: "Zero Ransom in 48 Hours: Binary-Decoding a 235 GB SQL Server ERP Database After LockBit 3.0"
description: "How we recovered 128M+ rows from a header-encrypted SQL Server ERP database without paying a cent—reconstructing system catalogs, decoding MS-BINXML LOBs, mining non-clustered indexes, hunting post-cutover edge cases, and building an immutable Pull backup architecture."
date: 2026-12-05
image: /blog/zero-ransom-erp-recovery.svg
minRead: 12
author:
  name: mou7s
  avatar:
    src: https://avatars.githubusercontent.com/u/79881792?v=4
    alt: mou7s
---

When ransomware encrypts a production ERP database and wipes local backups, the conventional playbook offers two grim options: pay the extortion demand or rebuild months of accounting, inventory, and shop-floor records by hand.

Over an intense 48-hour incident response at a manufacturing enterprise, we took a third path. By dissecting the attacker's encryption footprint and reading SQL Server's on-disk 8 KB page format directly from raw `.mdf` files, we recovered **128+ million rows across 3,100+ tables**, restored **99.56%** of orphaned document headers from non-clustered index pages, closed every post-cutover edge case without halting factory operations, and paid **zero ransom**.

This post is a technical field note on how the recovery worked, the traps we hit after going live, and the zero-credential defense architecture we built afterward.

---

## 1. Triage: Finding the 99.99% Plaintext Window

The first rule of ransomware response is to **stop writing immediately**—isolate the host, preserve forensic artifacts, and clone affected disks read-only before touching anything.

Inspection of the ransom note, file extension, and encrypted file headers quickly identified the payload as a **LockBit 3.0 leaked-builder variant** (no public decryptor exists). Crucially, to maximize encryption speed across large virtual disks and database files, this variant uses **tiered header-only encryption** (`5 / 15 / 25 MB` depending on file size) plus a `~260-byte` key footer:

```text
  235 GB Primary ERP Database (.mdf) — ~30,820,000 × 8 KB Pages
  ┌──────────────────┬─────────────────────────────────────────────────────────┬────────┐
  │ Pages 0 .. 3,199 │              Pages 3,200 .. 30,820,000+                 │ ~260 B │
  │  FIRST 25 MB     │                  99.99% PLAINTEXT                       │ Footer │
  │   ENCRYPTED      │   All user data pages, NCI leaf pages, LOB pages,       │ (Key)  │
  │ (Boot/GAM/SGAM)  │   and most sys.sysrowsets / sys.sysallocunits pages     │        │
  └──────────────────┴─────────────────────────────────────────────────────────┴────────┘
```

Because the first 25 MB destroys the file header (Page 0), boot page (Page 9), and initial allocation bitmaps, SQL Server refuses to attach the file. Yet **99.99% of the actual business data sits completely unencrypted** starting at byte offset `26,214,400` (`Page 3200`).

We opened two parallel recovery tracks:

- **Line A (Out-of-Band & Unallocated Sectors)**: Audit hypervisor/NAS snapshots, offline media, and unallocated disk sectors for deleted `.bak` files.
- **Line B (Offline Binary Page Decoding)**: Use a clean historical full backup from several months prior as the schema and system-table foundation, then scan and binary-decode every plaintext 8 KB page (`page >= 3200`) from the compromised `.mdf` and merge the delta straight into a freshly provisioned SQL Server instance.

Line B became our primary lifeline.

---

## 2. Line B Engine: Decoding 128M+ Rows Without SQL Server

### Reconstructing the System Catalog Offline

Without an attachable `.mdf`, how do you know which table an arbitrary 8 KB data page belongs to?

Every SQL Server page carries a 96-byte header containing `m_objId` (the `AllocationUnitId`'s middle bits) and `m_indexId`, which map to tables via two internal system tables:

- **`sys.sysrowsets`** (`ObjectID = 5`): maps `rowsetid` (`partition_id`) → `(idmajor = object_id, idminor = index_id)`
- **`sys.sysallocunits`** (`ObjectID = 7`): maps `auid` (`allocation_unit_id`) → `ownerid` (`rowsetid`)

Most leaf pages of both system tables lived well past the 25 MB mark. By scanning the plaintext region once to extract `sys.sysrowsets` and `sys.sysallocunits` records, we rebuilt the exact `AllocationUnitId → (ObjectId, IndexId)` dictionary for the compromised database. Pairing that dictionary with physical column offsets exported from the clean historical backup (`sys.system_internals_partition_columns`), we could parse fixed-length columns, null bitmaps, and variable-length column offset arrays directly from raw bytes.

### Surviving Scale: 3,124 Tables and 128 Million Rows

Writing a proof-of-concept SQL Server page parser is one thing; streaming a `235 GB` primary ledger (`3,124` tables, `128.17 million` rows) plus a `20 GB` secondary ledger without crashing is another. Three engineering bottlenecks had to be solved on the fly:

| Bottleneck | Failure Mode | Production Fix |
|---|---|---|
| **3,100+ concurrent table outputs** | Windows `EMFILE` (too many open file descriptors) | Bounded **192-FD LRU file handle pool** with 256 KB per-table write buffers |
| **3 GB+ NDJSON intermediate files** | JavaScript 512 MB max string length crash | Line-by-line `readline` streaming + **50,000-row chunked `MERGE`** batches |
| **SQL Server `OPENROWSET` on Chinese collation** | Error `4864` with `SINGLE_CLOB` + `CODEPAGE='65001'` | Emit staging chunks as **UTF-16LE with BOM (`0xFF 0xFE`)** and load via `SINGLE_NCLOB` |
| **Dynamic `MERGE` edge cases** | Error `271` (computed columns), `515` (`NOT NULL` trailing var-cols), `1934` (`QUOTED_IDENTIFIER OFF`) | Dynamically filter `sys.columns.is_computed = 1`, apply `ISNULL` fallbacks, and enforce `SET QUOTED_IDENTIFIER ON` |

### Decoding MS-BINXML (`0xDFFF01`) and Multi-Page LOB Trees

Plain rows were only half the battle. Critical ERP metadata—including chart-of-accounts definitions and custom print templates—lives in `XML` columns stored as **SQL Server Binary XML (`MS-BINXML`, magic header `0xDFFF01`)**, often spilled across multi-page **B-Tree LOB chains**.

To rescue these records, we implemented a standalone MS-BINXML decoder and LOB tree walker:

```text
  In-Row 24-Byte LOB Pointer
        │
        ▼
  BlobType 2 / 5 (INTERNAL / LARGE_ROOT_YUKON)
    ├─ 20-byte header
    └─ 16-byte Yukon child links: [8..11] = PageId, [14..15] = SlotId
        │
        ▼
  BlobType 3 (DATA Leaf)
    └─ Payload length = recLen - 14 bytes  ──►  Concatenate ──►  Decode 0xDFFF01 XML
```

The decoder cleanly reconstructed **18 of 19** multi-page LOB metadata rows—recovering the core accounting metadata and more than a dozen custom print templates that would have taken weeks to redraw.

---

## 3. Closing the 25 MB Blind Spot: Mining Non-Clustered Indexes

Once the 128M+ rows were merged and the ERP booted cleanly on a fresh database server, a predictable physical artifact remained: **roughly 0.01% of clustered data pages had been sitting inside the encrypted first 25 MB**.

In an ERP database, that manifests as **orphaned child lines**—detail rows (`*ENTRY`) and financial sub-tables (`*FIN`) survive intact in plaintext, while their parent document header (`FID`) vanished inside `Pages 0..3199`.

Then came our biggest forensic breakthrough of the weekend:

> **Clustered indexes and non-clustered indexes (NCIs) are physically allocated independently.** Even when a table's clustered leaf page landed inside the encrypted first 25 MB, its **non-clustered index leaf pages (`m_type = 2, m_level = 0`)** almost always sat untouched in the 99.99% plaintext zone.

One subtle SQL Server internal detail matters here: for non-clustered indexes (`index_id > 1`), `sys.system_internals_partition_columns.partition_column_id` joins **`sys.index_columns.index_column_id`** (not `sys.columns.column_id`), with the clustered key column(s) appended at the end of every leaf entry.

We built a single-pass scanner covering **36 non-clustered indexes across 11 orphaned header tables** (`235.2 GB` scanned sequentially in **17.8 minutes**). The hit rate exceeded every expectation:

| Domain | Tables Scanned | Orphan Headers | NCI Exact Hit | Key Fields Recovered Directly from NCI Leaves |
|---|---:|---:|---:|---|
| Financial & GL (AP / AR / Vouchers) | 3 | 1,375 | **100.0%** | Bill No, Date, Create Date, Book ID, Status, Posted Flag |
| Sales & Delivery (Orders / Notices / Outbound) | 3 | 454 | **100.0%** | Bill No, Date, Create Date, Customer ID, Cancel Status |
| Production & Shop Floor (MO / Plans / Reports / Picks) | 4 | 793 | **98.4%** | Bill No, Date, Approve Date, MO ID, Product ID |
| OEM / Consignment Receiving | 1 | 309 | **100.0%** | Bill No, Date, Customer ID |
| **Total** | **11** | **2,931** | **99.56%** | **10 of 11 tables achieved 100.0% exact hit rate** |

Combined with intact child/finance/supplier/link tables (`*FIN`, `*_LK`, `T_STK_INVENTORYLOG`), we cross-verified and restored **3,200+ orphaned headers (`98.6%`)** and **3,700+ missing detail/sub-table rows** across recent operating periods.

### Non-Negotiable Engineering Guardrails

Every single write script followed the same strict safety protocol—no exceptions:

1. **Dry-run by default**: Every tool runs read-only unless `--apply` is explicitly passed, asserting `bad_fk = 0`, `dup_id = 0`, and `dup_billno = 0` before touching a row.
2. **Zero guessing**: Whenever a missing header block had a non-bijective bill-number span (`billno_span != fid_span`), missing supplier/customer foreign keys, or partial credit splits that could not be mathematically derived 1-to-1, we **strictly skipped and isolated** those rows for human review rather than fabricating dirty data.
3. **Single-transaction `@@ROWCOUNT` guards**: Every insert ran inside `SET XACT_ABORT ON; BEGIN TRAN` with `WHERE NOT EXISTS` and an exact `IF @@ROWCOUNT <> N THROW` rollback guard.
4. **Accounting safety line**: Provisional accruals and formal financial payables share the same table (`FSETACCOUNTTYPE = 2` vs. `3`). Formal financial payables were strictly isolated—never submitted, never audited, never auto-posted.
5. **Dual independent verification**: Every restored batch was verified both via raw SQL orphan-zero checks and via live read-only ERP WebAPI `View` calls (`IsSuccess = true`)—all without restarting IIS or disconnecting active users.

---

## 4. Deep-Water Post-Cutover Debugging

Getting the ERP back online is milestone one. Making sure accounting, warehouse, and shop-floor teams can trust every number is where real production engineering happens. Five subtle post-recovery traps surfaced over the next 24 hours—each one a textbook lesson:

### Trap 1: Stale Application Sequences (`Z_BAS_*`)
Merging historical rows back into SQL Server does not automatically advance the ERP's internal sequence tables. As soon as users tried saving new documents, primary-key collisions occurred until we audited every `MAX(FID)` across the database and advanced all corresponding `Z_*` sequence counters.

### Trap 2: "Invisible" Custom Print Templates
Even after our LOB decoder rescued the XML definitions of 13 custom print templates, they did not appear in the UI. The culprit: the main metadata table was intact, while its companion localization table (`_L`) and print-extension table (`NOTEPRINTEXTEND`) had lost rows in the 25 MB window. Restoring both companion tables in a single transaction brought all 13 templates back immediately.

### Trap 3: Whole-Document Vanishing (The Physical Blind Spot)
Orphan-header checks only catch documents where the header vanished while child lines survived. What if **both** the header and child pages landed in the first 25 MB?

We ran a sequence-continuity and downstream broken-link (`*_LK`) audit across **19 core business tables** for the most recent 33 days:
- **General Ledger vouchers**: **100% continuous, zero missing numbers**.
- **9 of 10 core upstream-downstream chains**: **zero dangling references**.
- **Exact catch**: 6 consecutive shop-floor operation plans had lost both their header and sequence tables simultaneously—completely invisible to orphan checks, but exposed by **18 intact downstream production reports** still pointing to them.

### Trap 4: External Dashboard Mismatch & The Incremental Sync Trap
An external inventory dashboard synced from the ERP showed a **`42,120K`** shortage for a major account. Root-cause tracing pinned it to a single outbound delivery document missing 8 detail lines—yet all 8 lines were 100% reconstructible from four intact sources (finance sub-table, order-link sub-table, downstream AR invoice, and inventory movement log).

After restoring all 31 affected outbound documents (`78` lines total) in one transaction, we caught a second trap in the external sync worker:

```js
// Incremental sync filter in the external dashboard worker:
// Filter: FModifyDate > MAX(sync_time) OR FApproveDate > MAX(sync_time)
```

Because SQL-restoring historical detail lines preserves the original historical `FModifyDate` and `FApproveDate`, incremental sync **would never pick up the restored rows**. Triggering a one-time full sync immediately reconciled the dashboard to the exact decimal.

### Trap 5: 367 "Zombie Inventory" Rows—And Why We Avoided a Full Factory Recount
When a warehouse lead questioned whether a material's real-time stock (`T_STK_INVENTORY`) could be trusted—and asked whether the entire factory needed to halt for a physical recount—we ran a full-database reconciliation across all `41,344` `(T_STK_INVENTORY ⟕ T_STK_INVENTORYLOG)` records and month-end balances (`T_STK_INVBAL`):

- **Good news**: Active stock and month-end balances were **98.24%+ exact** with zero missing positive-stock items (`log_orphan_nonzero = 0`). The reported `12K` variance on the sample SKU turned out to be a frontend report filter discrepancy—all underlying vouchers and real-time stock matched to `0.0000`.
- **The hidden catch**: By comparing `T_STK_INVENTORY.FUPDATETIME` against `MAX(T_STK_INVENTORYLOG.FUPDATETIME)`, we uncovered **`367` stale rows** whose latest `.mdf` data pages had landed inside the encrypted 25 MB. Because they weren't overwritten during the Line B merge, they stayed stuck at their old historical backup balances—even though subsequent movement logs had zeroed them out months earlier.

Running the ERP's built-in **Inventory Reconciliation** utility zeroed out those 367 zombie rows cleanly, **saving the company from an unnecessary plant-wide physical recount**.

---

## 5. Aftermath: Designing a Ransomware-Immune Backup Architecture

Recovering once without paying ransom is a victory; needing to do it twice is a failure. We replaced the compromised local backup setup with a **zero-credential Pull + immutable snapshot** architecture:

```text
  ┌─────────────────────────┐          Pull-Only (SSH / Read-Only)          ┌──────────────────────────────┐
  │   Production DB Host    │ ◄──────────────────────────────────────────── │   Isolated Cold-Backup Node  │
  │                         │                                               │                              │
  │  • Holds ZERO backup    │   Production host CANNOT connect to,          │  • Pulls encrypted/verified  │
  │    credentials or keys  │   mount, write, or delete backup storage      │    dumps on schedule         │
  │  • Tight Geo-IP &       │                                               │  • Writes to Btrfs subvolume │
  │    intranet-only ports  │                                               │  • Locks Read-Only immutable │
  └─────────────────────────┘                                               │    Btrfs snapshots           │
                                                                            └──────────────────────────────┘
```

1. **Unidirectional Zero-Credential Pull**: The production host holds **zero credentials, mounts, or network routes** capable of writing to or deleting the backup repository. Even full `SYSTEM`/domain compromise on production cannot reach the backup vault.
2. **Immutable Btrfs Read-Only Snapshots**: Every completed backup pull is sealed into a read-only Btrfs snapshot with retention policies, neutralizing silent corruption and delayed-detonation wipers.
3. **Perimeter & Credential Hardening**: Geo-IP firewall restriction, strict intranet isolation for database and management ports, and full rotation of all service and admin credentials.

---

## Takeaways

- **Never assume a ransomware-encrypted database is a total loss** until you inspect the byte-level encryption pattern. Header-only encryption on multi-hundred-gigabyte databases often leaves 99.9%+ of pages completely intact.
- **Non-clustered indexes are an underrated forensic goldmine.** Because NCIs allocate pages independently of clustered tables, they routinely survive localized header/page corruption with near-100% key coverage.
- **Treat post-recovery reconciliation as a first-class engineering phase.** Sequence tables, localization extensions, incremental sync cursors, and stale baseline rows ("zombie records") are where silent business damage hides long after the login screen comes back up.
- **Make backup immutability structural, not procedural.** If a compromised production host possesses the credentials to delete its own backups, you do not have backups—you have a second copy waiting to be encrypted.
