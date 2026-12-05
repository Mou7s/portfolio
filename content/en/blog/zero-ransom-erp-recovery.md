---
title: "Recovering a 235 GB ERP Database After LockBit 3.0 Without Paying Ransom"
description: "Notes from 48 hours of binary-decoding a header-encrypted SQL Server database, mining non-clustered indexes for missing document headers, fixing post-recovery edge cases, and rebuilding backups with one-way Pull and read-only Btrfs snapshots."
date: 2026-12-05
image: /blog/zero-ransom-erp-recovery-light.png
imageDark: /blog/zero-ransom-erp-recovery-dark.png
minRead: 12
author:
  name: mou7s
  avatar:
    src: https://avatars.githubusercontent.com/u/79881792?v=4
    alt: mou7s
---

Earlier this week, a production ERP SQL Server host I look after got hit by ransomware. Both the live databases and the local backups on the same machine were encrypted. The primary database `.mdf` was about **235 GB**, and the only clean offline backup I could find was several months old.

For a few minutes, it looked like the worst-case scenario: either pay the ransom or ask accounting, warehouse, and shop-floor teams to re-enter months of transactions by hand. Instead, over the next 48 hours, I ended up decoding the raw `.mdf` pages myself, merging **128+ million rows across 3,100+ tables** back into a fresh SQL Server instance, and getting the whole system back online without paying a cent.

This is a write-up of what actually worked, the weird bugs that surfaced after going live, and how I redesigned the backup setup so this cannot happen the same way again.

## First Look: Only the First 25 MB Was Encrypted

Before touching anything, I pulled the host off the network, stopped all writes, and copied the affected `.mdf` files read-only to a separate machine.

From the ransom note and file headers, the payload turned out to be a **LockBit 3.0 leaked-builder variant** (no public decryptor). The saving grace was how it handles large files: to encrypt disks quickly, it only encrypts the **first 5 / 15 / 25 MB** (depending on file size) plus a **~260-byte key footer** at the end.

On a `235 GB` SQL Server `.mdf` (~30.8 million 8 KB pages), that meant:

1. **Pages `0` to `3,199` (first 25 MB)** were wiped—including the file header (Page 0), boot page (Page 9), and initial allocation bitmaps, so SQL Server refused to attach the file.
2. **Pages `3,200` to the end (~99.99% of the file)** were completely untouched plaintext.

Think of it like tearing off the table of contents and the first ten pages of a 30,000-page book. You can't open it normally, but almost every sentence inside is still readable if you know how to scan the pages directly.

I split the work into two tracks: checking offline media and unallocated sectors for deleted `.bak` files, while building an offline SQL Server page decoder using the old clean backup as the schema foundation. The page decoder ended up carrying the entire recovery.

## Decoding 128M+ Rows Offline

### Rebuilding the System Catalog

Without an attachable database, the first problem is figuring out which table an arbitrary 8 KB page belongs to.

Every SQL Server data page has a 96-byte header with an allocation-unit identifier (`m_objId`) and index ID (`m_indexId`). Internally, SQL Server maps those to user tables through two system tables:

- `sys.sysrowsets` (`ObjectID = 5`): maps `rowsetid` (`partition_id`) to `(object_id, index_id)`
- `sys.sysallocunits` (`ObjectID = 7`): maps `auid` (`allocation_unit_id`) to `rowsetid`

Most leaf pages of both tables sat well beyond the 25 MB mark. One sequential scan over the plaintext region gave me the full `AllocationUnitId -> (ObjectId, IndexId)` dictionary for the damaged `.mdf`. Combining that with physical column offsets exported from the old backup's `sys.system_internals_partition_columns`, I could parse fixed-length columns, null bitmaps, and variable-length column arrays directly from raw bytes.

### Practical Bottlenecks at 235 GB

Parsing a few test pages is easy; streaming **3,124 tables and 128.17 million rows** on Windows without crashing took a few iterations:

| Problem | What Broke | Fix |
|---|---|---|
| 3,100+ output files at once | Windows `EMFILE` (FD limit) | 192-FD LRU file handle pool + 256 KB per-table write buffers |
| 3 GB+ intermediate NDJSON | JS 512 MB string limit | `readline` streaming + 50,000-row chunked `MERGE` batches |
| `OPENROWSET` on Chinese collation | Error `4864` with UTF-8 `SINGLE_CLOB` | Write chunks as UTF-16LE BOM (`0xFF 0xFE`), read via `SINGLE_NCLOB` |
| Dynamic `MERGE` failures | Errors `271`, `515`, `1934` | Skip `is_computed = 1`, add `ISNULL` fallbacks, set `QUOTED_IDENTIFIER ON` |

### Rescuing Binary XML (`0xDFFF01`) and Multi-Page LOBs

Some of the trickiest rows were ERP metadata—chart-of-accounts definitions and custom print templates stored as SQL Server internal **Binary XML (`MS-BINXML`, magic `0xDFFF01`)** spilled across multi-page **B-Tree LOB chains**.

Walking those chains by hand came down to two record layouts:

- **`BlobType = 2` or `5` (internal / Yukon root)**: 20-byte header followed by 16-byte child pointers (`[8..11] = PageId`, `[14..15] = SlotId`).
- **`BlobType = 3` (data leaf)**: raw payload length is `recLen - 14` bytes.

Concatenating the leaves and feeding them into a small MS-BINXML decoder recovered **18 of 19** multi-page LOB XML rows, saving weeks of recreating accounting metadata and custom print layouts.

## Mining Non-Clustered Indexes for the Missing 0.01%

Once the 128M+ rows were merged and the ERP booted on a fresh database server, the leftover damage was very specific: **a handful of clustered data pages had lived inside the encrypted first 25 MB**.

In an ERP schema, that shows up as **orphaned detail rows**—the line items (`*ENTRY`) and financial sub-tables (`*FIN`) are intact in plaintext, while their parent header row vanished.

Then I noticed something that changed the whole math of the recovery:

> Clustered indexes and non-clustered indexes (NCIs) are allocated separately on disk. Even when a table's clustered leaf page landed inside the first 25 MB, its **non-clustered index leaf pages (`m_type = 2, m_level = 0`)** almost always lived in the plaintext region.

One SQL Server quirk worth remembering: for non-clustered indexes (`index_id > 1`), `sys.system_internals_partition_columns.partition_column_id` joins `sys.index_columns.index_column_id`—not `sys.columns.column_id`—with the clustered key columns appended at the end.

I wrote a single-pass scanner for **36 non-clustered indexes across 11 orphaned header tables** (`235.2 GB` in ~18 minutes). The results surprised even me:

| Area | Tables | Orphan Headers | NCI Hit | Fields Extracted from NCI Leaves |
|---|---:|---:|---:|---|
| GL / AP / AR | 3 | 1,375 | **100.0%** | Bill No, Date, Create Date, Book, Status, Posted |
| Sales & Delivery | 3 | 454 | **100.0%** | Bill No, Date, Create Date, Customer, Cancel Flag |
| Production & Shop Floor | 4 | 793 | **98.4%** | Bill No, Date, Approve Date, MO ID, Product |
| Consignment Receiving | 1 | 309 | **100.0%** | Bill No, Date, Customer |
| **Total** | **11** | **2,931** | **99.56%** | **10 of 11 tables hit 100.0%** |

Cross-checking those extracted keys against intact child, finance, supplier, link (`*_LK`), and inventory-log tables let me restore **3,200+ orphaned headers (`98.6%`)** and **3,700+ missing detail/sub-table rows** across recent periods.

### Rules I Refused to Break

Whenever I had to write directly to SQL Server, I stuck to four simple rules:

1. **Dry-run by default.** Every script checks `bad_fk = 0`, `dup_id = 0`, and `dup_billno = 0` first and only writes when `--apply` is passed.
2. **Never guess.** If a missing block had a non-bijective bill-number span (`billno_span != fid_span`), missing supplier/customer IDs, or partial credit splits I couldn't derive 1-to-1, I skipped those rows and handed the exact list to the business team.
3. **Guard every transaction.** Every insert ran inside `SET XACT_ABORT ON; BEGIN TRAN` with `WHERE NOT EXISTS` and an exact `@@ROWCOUNT` check before `COMMIT`.
4. **Verify twice, never touch formal AP workflow.** Provisional accruals and formal financial payables share a table; formal payables stayed strictly untouched (no submit/audit). Every restored batch was checked via SQL and read-only ERP WebAPI `View` calls—without restarting IIS or kicking logged-in users.

## Five Bugs That Only Showed Up After Going Live

Getting the login screen back is only half the story. The real headaches appeared once people started working on the live system:

### 1. Stale Sequence Counters (`Z_BAS_*`)
Merging rows straight into SQL Server doesn't advance the ERP's internal sequence tables. The first time someone tried to save a new document, it threw a primary-key collision. Comparing `MAX(FID)` across all business tables and advancing every `Z_*` sequence table cleared it up.

### 2. Custom Print Templates Going "Invisible"
Even after the LOB decoder rescued the XML for 13 custom print templates, users couldn't see them in the print list. Turned out the main metadata table was fine, but the companion localization (`_L`) and print-extension (`NOTEPRINTEXTEND`) tables had lost rows in the 25 MB window. Restoring both companion tables brought all 13 templates back immediately.

### 3. Six Completely Vanished Shop-Floor Plans
Orphan-header checks only catch documents where the header disappeared while child rows survived. To find documents where **both** header and child pages landed in the first 25 MB, I ran a bill-number continuity and downstream `_LK` broken-link scan across **19 core tables** for the last month:

- General Ledger vouchers: **zero missing numbers**.
- 9 of 10 core business chains: **zero dangling links**.
- The one real catch: **6 consecutive shop-floor operation plans** had lost both their header and sequence tables at once—invisible to orphan checks, but caught because **18 intact downstream production reports** still pointed to them.

### 4. External Dashboard Missing `42,120K` (and an Incremental Sync Trap)
An external inventory dashboard synced from the ERP was short by `42,120K` for one major account. Tracing it down led to a single outbound delivery document missing 8 detail lines—all 8 fully reconstructible from its finance sub-table, order link, downstream AR invoice, and inventory movement log.

After restoring all 31 affected outbound documents (`78` lines), the dashboard still didn't update. Reading the sync worker explained why:

```js
// Incremental sync filter in the external dashboard
const filter =
  "FModifyDate > MAX(sync_time) OR FApproveDate > MAX(sync_time)"
```

Because restoring historical lines in SQL keeps the original historical `FModifyDate` and `FApproveDate`, incremental sync simply skipped them. Running a one-time full sync reconciled the numbers immediately.

### 5. 367 "Zombie Inventory" Rows—and Avoiding a Full Factory Recount
A warehouse manager noticed a `12K` discrepancy on a long-range stock movement report and asked whether the entire plant needed to stop for a physical recount.

I reconciled all `41,344` `(T_STK_INVENTORY / T_STK_INVENTORYLOG)` rows against the month-end balance snapshot (`T_STK_INVBAL`):

- **Active stock was solid.** `98.24%` matched to `0.0000`, with zero positive-stock items missing from `T_STK_INVENTORY`. The `12K` report difference turned out to be a frontend filter mismatch—every underlying document and the real-time stock balance matched exactly.
- **The hidden bug.** Comparing `T_STK_INVENTORY.FUPDATETIME` against `MAX(T_STK_INVENTORYLOG.FUPDATETIME)` caught **367 stale rows** whose latest `.mdf` data pages had fallen into the encrypted 25 MB. During the Line B merge, they stayed stuck at their old historical backup quantities even though later stock-out logs had zeroed them out months earlier.

Running the ERP's built-in **Inventory Reconciliation** cleared those 367 zombie rows cleanly—no plant shutdown and no full physical recount needed.

## Rebuilding Backups So This Can't Repeat

Recovering once without paying ransom feels great; having to do it a second time would just be negligence. The old setup failed because the production host could write to—and therefore encrypt—its own backups.

I replaced it with three simple changes:

1. **One-way, zero-credential Pull.** A separate cold-backup node initiates scheduled read-only pulls from production. The production host holds no credentials, mounts, or network routes that can write to or delete anything on the backup node.
2. **Read-only Btrfs snapshots.** After each verified pull completes, the backup node locks it into an immutable read-only Btrfs snapshot with a fixed retention window.
3. **Tighter perimeter and rotated credentials.** Restricted firewall rules (including Geo-IP filtering), intranet-only database/management ports, and full rotation of service and admin passwords.

## What I Took Away From This

- **Check the bytes before writing off an encrypted database.** Header-only ransomware on large `.mdf` files often leaves 99.9%+ of pages intact.
- **Non-clustered indexes are a lifesaver.** Because they allocate pages independently of clustered data pages, they often survive localized corruption with near-100% key coverage.
- **Recovery isn't finished when the app boots.** Sequences, localization tables, incremental sync cursors, and stale baseline rows ("zombie records") are where quiet bugs hide.
- **Backup safety has to be structural.** If a compromised production server has credentials to delete its own backups, you don't really have backups.
