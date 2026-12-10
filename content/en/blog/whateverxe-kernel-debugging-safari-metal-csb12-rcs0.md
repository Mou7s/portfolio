---
title: "Hunting Four Subtle Iris Xe Driver Bugs in WhateverXe: Safari Metal, Post-Reset Lag, and a 1-in-22M CSB12 Kernel Panic"
description: "A follow-up kernel debugging log on macOS 26.7.3 (Redmi Book 16 2024, Intel Iris Xe 8086:A7A0): fixing Safari's missing Metal acceleration caused by a 2-letter sandbox allowlist omission, tracing why switching display resolution cured post-GPURestart UI lag, hardening Signature 803 RCS0 hangs, and solving a 1-in-22-million Gen12 CSB12-intake kernel panic."
date: 2026-12-10
image: /blog/whateverxe-kernel-debugging-safari-metal-csb12-rcs0-light.svg
imageDark: /blog/whateverxe-kernel-debugging-safari-metal-csb12-rcs0-dark.svg
minRead: 12
author:
  name: mou7s
  avatar:
    src: https://avatars.githubusercontent.com/u/79881792?v=4
    alt: mou7s
---

In my [previous post](/blog/redmibook-16-2024-macos-tahoe-hackintosh), I documented how I got my Xiaomi Redmi Book 16 2024 (`i5-13500H`, Intel Iris Xe `8086:A7A0`, 60 MB locked DVMT) running macOS 26.7.3 (Tahoe) with native `2560×1600 @ 120 Hz` 10-bit HiDPI, clean sleep/wake, warm reboots, and real CPU/battery sensors.

Then came the real test: **actually living in the machine every day**.

Over a few days of heavy daily use, three annoying edge cases surfaced that only show up after hours of uptime:
1. **Safari felt sluggish**—animations looked choppy and suspiciously CPU-bound, even though the desktop was running at 120 Hz.
2. **After an occasional GPU reset (`Signature 803`), the UI stayed mysteriously laggy**—with zero errors in the logs—until I toggled the display resolution in System Settings and switched it right back.
3. **Twice in one day, the kernel panicked out of nowhere** with an identical `WhateverXe igfx: @ r113 CSB12-intake e=0 error=4` crash after ~10 hours of uptime.

Instead of living with workarounds, I dug back into `AppleIntelTGLGraphics` disassembly, unified logs, `.gpuRestart` reports, and `.panic` dumps. All four fixes are now live in [RedmiBook-16-2024-Hackintosh-EFI (`v1.3.2`)](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) and my [`WhateverXe`](https://github.com/Mou7s/WhateverXe) fork. Here is what actually broke under the hood.

---

## 1. Why Safari Had Zero Metal Acceleration (A 2-Letter Sandbox Bug)

### The Symptom
Even with Metal 2 working everywhere else—WindowServer, Electron, VideoToolbox—Safari web animations felt noticeably choppy on the 120 Hz panel.

### The Smoking Gun
Checking `lsof` and `ioreg` on the running `com.apple.WebKit.GPU` process told an immediate story:
- `com.apple.WebKit.GPU` had **hardware video decoding** loaded (`AppleIntelTGLGraphicsVADriver`, `TGLVA`, `P`).
- It had **zero** `AppleIntelTGLGraphicsMTLDriver` mapped and **zero** `IGAccelDevice ("API" = "Metal")` clients in `IOAccelerator`.

Unified logs caught the exact failure at process launch:

```text
Sandbox: com.apple.WebKit.GPU(741) deny(1) file-map-executable
  /Library/GPUBundles/AppleIntelTGLGraphicsMTLDriver.bundle/Contents/MacOS/CS
Error loading AppleIntelTGLGraphicsMTLDriver:
  Library not loaded: @loader_path/CS (file system sandbox blocked mmap())
```

Running `otool -L` on `AppleIntelTGLGraphicsMTLDriver` confirmed that it directly links `@loader_path/CS` alongside `@loader_path/impostor.dylib` (which links `@loader_path/descriptor.dylib`).

Because `WhateverXe` installs its donor GPU bundles under `/Library/GPUBundles/`, macOS's strict `com.apple.WebKit.GPU` sandbox blocks executable `mmap()` calls unless `WhateverXe`'s kernel policy explicitly allowlists them. Looking at `WhateverXe/kern_xe_data_policy.hpp`, `Client::WebKitGPU` allowlisted:
- `AppleIntelTGLGraphicsMTLDriver`
- `descriptor.dylib`
- `impostor.dylib`
- `libigdmd.dylib`

It omitted **`"CS"`**—two letters—which caused the entire `dlopen()` of `AppleIntelTGLGraphicsMTLDriver` to abort, silently dropping Canvas 2D, WebGL, WebGPU, and GPU-accelerated CSS compositing in Safari back to software paths.

### The Fix & Live Verification
1. Added `!strcmp(path, "CS")` to the `MTLDriver.bundle/Contents/MacOS/` allowlist for `Client::WebKitGPU` in `WhateverXe/kern_xe_data_policy.hpp`.
2. Extended `tests/xe_data_access.py` to walk `LC_LOAD*_DYLIB` dependencies of **both** `VADriver` and `MTLDriver` against the live system so a missing helper binary can never regress WebKit Metal again.
3. Unchecked **Prefer Page Rendering Updates near 60fps** under **Safari → Settings → Feature Flags** so Safari actually renders at 120 Hz instead of capping animations at 60 fps.

After rebooting with the patched kext, both `com.apple.WebKit.GPU` processes immediately loaded `AppleIntelTGLGraphicsMTLDriver`, `impostor.dylib`, `descriptor.dylib`, and `CS`, and acquired `"API" = "Metal"` `IGAccelDevice` clients in `ioreg`.

---

## 2. Why Switching Resolution Cured Post-`GPURestart` Lag

### The Symptom
Occasionally, a heavy Electron GPU process triggered an `RCS0` `PIPE_CONTROL` GPU hang (`Signature: 803`). `WhateverXe`'s `TGLRecovery::resetAndResume` recovered the GPU in `203 µs`, `WindowServer` regained readiness, and for the next 25 seconds there were **zero** further GPU hangs or kernel errors—yet the entire UI stayed sluggish until I switched resolution (`2880×1800 → 2560×1600 → 2880×1800`).

### What Switching Resolution Actually Did
At first glance, the framebuffer log looked deceptively minor: `FB0: Partial modeset by updating scaler` (pipe timing never even left `2560×1600 @ 120 Hz`). However, `IOAccelDisplayPipe::display_change_handler(event = 1)` took **475 ms** on the first switch vs. **205 ms** two seconds later.

Disassembling `IOAcceleratorFamily2` and `AppleIntelTGLGraphics` revealed what `display_change_handler(event = 1 / 2)` actually triggers under the hood:
- `event = 1` → `IGAccelDisplayMachine::displayModeWillChange()` → **`IntelAccelerator::stopGraphicsEngine()`**
- `event = 2` → `IGAccelDisplayMachine::displayModeDidChange()` → **`IntelAccelerator::startGraphicsEngine()`**

Comparing `TGLRecovery::resetAndResume` + `resetGraphicsEngine` against a full `stop/startGraphicsEngine` uncovered **three concrete RCS0 post-reset bugs**:

1. **RCS0 skipped bounded post-reset stamp verification**: `kern_tgl_recovery.hpp` only ran its single-pass stamp completion for `BCS` (`engine == 2`), skipping `RCS0` (`engine == 0`). That returned in `203 µs` without verifying RCS0 could execute a single post-reset command, and never cleared `affected->0x17C`.
2. **Stale hang duration left `IGScheduler5::verifyThrottling` throttling the UI**: `IGHardwareCommandStreamer5::processGPUReset()` never clears `IGHwCsStatsTracker::LastContextRunTimeNS[0..3]` (`*(uint8_t**)(streamer + 0x70) + 0x658`). After an 8-second hang, that stale runtime stays in the tracker and feeds directly into `IGScheduler5::verifyThrottling` on every `evalWaitQueue`.
3. **`FF_MODE2` (`0x6604`) was wiped by `GDRST`**: `0x6604` (`0xE0040000`) is **absent** from `AppleIntelTGLGraphics`'s `_rcsResetRegisters` restore table. An RCS0 engine reset wipes it back to `0` until `startGraphicsEngine()` runs again.

### The Fix
- In `WhateverXe/kern_tgl_recovery.hpp`: extended bounded single-pass stamp completion to `(result.engine == 0 || result.engine == 2)` and cleared `affected->0x17C = 0` on `!timedOut && result.engine == 0` (preserving the strict single-pass contract—no retry loop under IOAccel recovery locks).
- In `WhateverXe/kern_xe.cpp` (`XE::wrapTGLCSBReset`, which runs under `SafeForceWake` right after `GDRST` and `_rcsResetRegisters`): for `engine == 0`, re-wrote `0x6604 = 0xE0040000U` and zeroed `LastContextRunTimeNS[0..3]` (`4 * sizeof(uint64_t)` at `stats + 0x658`).

---

## 3. Solving the 1-in-22-Million `CSB12-intake` Kernel Panic

### The Symptom
Twice in a single day—once in the morning, once in the afternoon—the laptop abruptly rebooted with an identical kernel panic after ~22 million processed CSB events:

```text
panic(cpu 0): WhateverXe igfx: @ r113 CSB12-intake e=0 error=4
  Panic #1 (consumed=22,118,409): head=1->4 sampledTail=4 raw=00038000_00038000
  Panic #2 (consumed=22,774,584): head=11->2 sampledTail=2 raw=00050000_00050000
```

### Decoding the Hardware CSB Ring
Decoding all 12 indexed MMIO CSB slots from both panic dumps exposed an uncanny, **100% identical 4-step sequence** right before both crashes:

| Step | Panic #1 (Context `7`) | Panic #2 (Context `10`) | Meaning |
|---|---|---|---|
| 1 | `5:0 -> 7:0` (`nq=0, det=0`) | `5:0 -> 10:0` (`nq=0, det=0`) | `ElementSwitch` (previous drain stopped here) |
| 2 | `7:0 -> IDLE` (`nq=0, det=0`) | `10:0 -> IDLE` (`nq=0, det=0`) | `ActiveToIdleComplete` |
| 3 | `IDLE -> 7:0` (`nq=1, det=0`) | `IDLE -> 10:0` (`nq=1, det=0`) | `IdleToActive` |
| 4 | **`7:0 -> 7:0` (`nq=0, det=0`)** | **`10:0 -> 10:0` (`nq=0, det=0`)** | **Rejected → `PANIC()`** |

Even more telling: this is the exact same Gen12 hardware event captured in `WhateverXe`'s own `tests/tgl_csb.cpp` (`r82`: `IDLE -> 2:0`, `2:0 -> 2:0 (nq=0, det=0)`, `2:0 -> IDLE`).

Because `kern_tgl_csb.hpp` explicitly classifies `!newQueue && !away.idle() && away == to` as `Kind::Invalid`, `wrapTGLCSBProcess` treated it as `Error::Rejected (4)` and deliberately called `PANIC("igfx", "r113 CSB12-intake ...")`.

### The Fix: Live Bank-State-Aware Dispatch
Instead of blindly guessing or ignoring invalid CSB packets, `wrapTGLCSBProcess` has direct access to the streamer's live `bank[active]` and `bank[1-active]` context IDs at the exact moment the event arrives:
- **Active slot 0 matches `away.id`, active slot 1 is null, pending slot 0 is null**: redundant hardware notification for the sole active context → **safely absorb (no-op)** so the following `X -> IDLE` retires `X` cleanly.
- **Active slot 0 matches `away.id` AND pending slot 0 matches `to.id`**: pending LiteRestore where hardware cleared `newQueue` → set `entry.flags |= 2` and dispatch `csbProcessPreempted`.
- **Active slot 0 matches `away.id` AND active slot 1 matches `to.id`**: 2-element same-context bank → dispatch `csbProcessElementSwitch`.
- **Anything else**: preserve the `PANIC` and print live `active` + all 4 bank IDs in the panic string.

A live IORegistry counter (`TGLCSB12SameCtxLive`) tracks any absorbed or promoted occurrences without touching `TGLCSB::classify()`'s pure PRM unit tests.

---

## 4. Hardening `Signature 803` (`RCS0` `PIPE_CONTROL`) & Hang Telemetry

Finally, while inspecting the `Signature 803` `.gpuRestart` dump, I noticed three gaps:
1. **Missing `Wa_14010919138` (`GEN7_FF_THREAD_MODE` `0x20A0[19]`)**: The crash dump showed `[0x20A0] = 0x24a00000` (bit 19 = `0`). Disassembling `AppleIntelTGLGraphics::startGraphicsEngine` (`0x257B2`) revealed native code *already* executes `orl $0x80000, 0x20a0(%rax)` under render forcewake before `populateResetRegisterList` (and `0x20A0` is in `_rcsResetRegisters[10]`, so it survives GPU resets)—it was just gated behind an obsolete WA-table jump (`0x73 0x21`). NOPing that branch enabled `TGLFFThreadModeReady = Yes` cleanly.
2. **Two telemetry bugs in `kern_tgl_hang_detail.hpp`**: The ring scanner hardcoded `0x18900101` (missing `0x18800101` no-POCS batch starts) and stopped scanning for the stamp `PIPE_CONTROL` at `head` instead of looking ahead to `tail`, leaving `TGLHangDetail0` empty on `803` hangs. Both are now fixed and covered by ASan/UBSan regression tests, and `TGLSubmitHistoryReady` is now enabled on `8086:A7A0`.
3. **Safe A/B testing (`-wex-rcs-wa=<mask>`)**: Added an opt-in (default `0`) boot-arg mask to test `TGLCompletionConstAlternativeReady`, `Wa_18022495364` `INDIRECT_CTX`, and outer `TILE_CACHE_FLUSH` without risking boot regressions.

---

## Verification & Safety Net

Before touching the internal SSD's EFI partition, I synced the previous known-good EFI onto a USB rescue drive (`OC_RESCUE`) with `LauncherOption = Disabled` and `-allow3d` removed (software framebuffer rescue boot), then deployed the new `WhateverXe.kext` to the internal `ESP_EFI`.

Booting back into macOS 26.7.3 confirmed every single check on the first try:
- `TGLFFThreadModeReady = Yes`, `TGLSubmitHistoryReady = Yes`, `TGLRecoverySinglePassReady = Yes`, `TGLCSB12SameCtxLive` active.
- `lsof` on `com.apple.WebKit.GPU` shows `AppleIntelTGLGraphicsMTLDriver`, `impostor.dylib`, `descriptor.dylib`, and `CS` all mapped cleanly.
- `ioreg -l -r -c IOAccelerator` confirms `"API" = "Metal"` `IGAccelDevice` clients owned by `com.apple.WebKit.GPU`—and Safari animations now run silky-smooth at 120 Hz.
