---
title: "Turning a 13th-Gen Iris Xe Laptop into a Daily-Driver macOS 26.7.3 (Tahoe) Machine"
description: "Debugging six low-level blockers on a Xiaomi Redmi Book 16 2024 (i5-13500H, 8086:A7A0, 60 MB locked DVMT): disabling CCS for Metal Compute, fixing Display 13 sleep/wake locks, patching FACP warm reboots, unlocking 2560×1600 @ 120 Hz 10-bit HiDPI, and rescuing missing CPU and battery SMC sensors."
date: 2026-12-06
image: /blog/redmibook-16-2024-macos-tahoe-hackintosh-light.svg
imageDark: /blog/redmibook-16-2024-macos-tahoe-hackintosh-dark.svg
minRead: 11
author:
  name: mou7s
  avatar:
    src: https://avatars.githubusercontent.com/u/79881792?v=4
    alt: mou7s
---

For years, the conventional wisdom in the Hackintosh community was simple: anything past 10th-gen Ice Lake on Intel integrated graphics is a dead end. Apple moved to Apple Silicon, never shipped a Tiger Lake, Alder Lake, or Raptor Lake Mac, and never wrote a macOS Display 13 driver.

When `WhateverXe` started bringing real Metal acceleration to 11th–13th gen Intel Iris Xe iGPUs, I decided to see how far I could push my **Xiaomi Redmi Book 16 2024 (`TM2305`)**—an `i5-13500H` (Raptor Lake-H, 4P+8E) ultrabook with Intel Iris Xe `8086:A7A0` (80 EU), a **60 MB BIOS-locked DVMT**, and a `NE160QDM-NX3` `2560×1600` 120 Hz 10-bit eDP panel—on **macOS 26.7.3 (Tahoe)** with OpenCore `1.0.8`.

Getting to the desktop was the easy part. Turning it into a quiet, reliable daily driver—one that doesn't freeze in Electron apps, wakes cleanly from display sleep, survives macOS Restart, runs native `2560×1600 @ 120 Hz` 10-bit Retina HiDPI without a BIOS flash, and reports honest CPU and battery sensors—took six deep dives into kernel disassembly, Display 13 registers, and ACPI tables.

Everything ended up shipping in [RedmiBook-16-2024-Hackintosh-EFI (`v1.3.1`)](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) and my 5-in-1 fork of [`WhateverXe 0.8.7`](https://github.com/Mou7s/WhateverXe). Here is what actually broke, how I traced each bug down to the instruction or register, and the fixes that held up in daily use.

## The Hardware Baseline

| Component | Hardware / Spec | Constraint |
|---|---|---|
| Laptop | Xiaomi Redmi Book 16 2024 (`TM2305`) | InsydeH2O UEFI, no hidden advanced menu |
| CPU | Intel Core i5-13500H (Raptor Lake-H, `model=0xBA`) | 4P + 8E hybrid topology, S0ix only |
| iGPU | Intel Iris Xe (`8086:A7A0`, 80 EU) | BIOS DVMT physically locked at **60 MB** |
| Panel | `NE160QDM-NX3` 16" eDP (`2560×1600`) | 120 Hz, 10 bpc, Display 13 CDCLK `652.8 MHz` |
| OS / Loader | macOS 26.7.3 (Tahoe) · OpenCore `1.0.8` | Custom 5-in-1 `WhateverXe 0.8.7` |

## 1. Stopping Electron & Metal Compute Freezes (`-wex-noccs`)

Once accelerated graphics came up, the first showstopper hit within minutes of opening VS Code, Chrome, or any modern Electron app: the cursor would hitch, WindowServer would stall for several seconds, and macOS would log a `.gpuRestart` crash—or lock up the whole display pipeline.

The pattern pointed straight at **Skia Graphite** and Metal Compute workloads. On Tiger Lake, Alder Lake, and Raptor Lake, Intel exposes a **Compute Command Streamer (CCS)** alongside the Render Command Streamer (RCS). Under `WhateverXe`'s grafted Ice Lake donor driver stack, Metal Compute dispatches landing on CCS were tripping the GPU hang recovery path.

The fix—tracked in [WhateverXe#200](https://github.com/b00t0x/WhateverXe/issues/200)—was to add a `-wex-noccs` boot-arg patch in `WhateverXe` that masks off the Compute Command Streamer on TGL/ADL/RPL so compute work stays off the unstable CCS engine.

With `-wex-noccs` active, Electron apps, Chromium-based browsers, and Metal UI compositing stopped hanging altogether: **`0` `.gpuRestart` crashes** across daily work, while keeping `99.7%` RC6 idle residency and full Metal 2 acceleration.

## 2. Fixing Display Sleep and Wake Deadlocks

Like most 13th-gen ultrabooks, the Redmi Book 16 2024 only exposes S0ix (Modern Standby) rather than legacy S3 deep sleep. Disabling system sleep while keeping **display sleep** (`5` min on battery, `10` min on AC) is the standard workaround—except waking the panel from display sleep intermittently wedged the display driver and left a black screen.

Tracing the Display 13 wake path ([WhateverXe#252](https://github.com/b00t0x/WhateverXe/issues/252)) turned up two concurrency bugs in the wake handler:

1. **Fragile `workLoop` gate acquisition** when the display power transition raced with ongoing framebuffer activity.
2. **Lock-order inversion** between the IOKit `workLoop` gate and `c.lock` during wake teardown/re-init.

Hardening the `workLoop` gate retry logic and enforcing a strict canonical **`workLoop -> c.lock`** acquisition order eliminated the deadlock. Display sleep and wake became boring again—just tap a key and the panel comes straight back.

## 3. Solving the Warm Reboot Black Screen

Cold booting worked fine, but clicking **Restart** inside macOS always ended in a dead black screen—fans spinning, keyboard lit, never reaching the firmware logo. For a long time, I suspected `OpenCore`'s UEFI runtime quirks or eDP panel state alone.

To stop guessing, I disassembled `BootKernelExtensions.kc` and looked directly at `AppleACPIPlatformExpert::platformHaltRestart(1)`. That single check killed half my theories:

> On macOS, `AppleACPIPlatformExpert::platformHaltRestart(1)` **only** calls `_AcpiReset()`—it never falls back to UEFI `gRT->ResetSystem()`.

That meant the ACPI `FACP` (`FADT`) reset register was the sole path macOS used to reboot the machine. Booting into `OpenShell.efi` and running `acpiview -s FACP` showed why it hung: InsydeH2O's stock `FACP` pointed the reset register at **`0xB2`** (the legacy APM SMI port), which relies on SMM handlers that wedge during a macOS warm restart.

Testing PCH full reset directly from `OpenShell.efi` confirmed it immediately:

```text
Shell> acpiview -s FACP
# Stock Reset Register: I/O 0xB2 (InsydeH2O SMI reset) -> hangs on macOS Restart

Shell> mm 0cf9 0e -io
# PCH Reset Control Register 0xCF9, value 0x0E (FULL_RST) -> instant clean reboot
```

Patching `FACP` in OpenCore to replace the `0xB2` SMI reset with PCH **`0xCF9 / 0x0E` (`FULL_RST`)** fixed the chipset reset itself. Pairing that with an **eDP Panel Power Sequencer (PPS) boot power-cycle and shutdown park** in `WhateverXe` ensured the `NE160QDM-NX3` panel always came out of reset in a known-good electrical state. Warm reboots from macOS Restart now land cleanly back at the desktop every time.

## 4. 900p+ 2× Retina HiDPI on a 60 MB Locked DVMT

The Redmi Book 16 2024 ships with its BIOS DVMT Pre-Allocated memory **hard-locked at 60 MB** and no exposed setup option to bump it to 64 MB or 128 MB. On a `2560×1600` display, any 2× Retina HiDPI mode above `1280×800` (such as `1440×900`, whose backing framebuffer is `2880×1800`) either panicked at boot or produced broken scanout.

Conventional Hackintosh advice here is "dump the SPI flash with a CH341A programmer and unlock DVMT in BIOS." Before pulling out a clip, I wanted to know if `60 MB` was actually too small—or if the driver just had bugs when handling stolen memory and HiDPI modes on Display 13.

Two bugs in `WhateverXe` ([WhateverXe#297](https://github.com/b00t0x/WhateverXe/issues/297)) turned out to be the real culprits:

1. **A 7th missed `Display13FBMemory::inspect()` caller**: During the early `slot 0` framebuffer handoff at boot, one remaining call site bypassed the Display 13 stolen-memory patch, causing the framebuffer memory check to miscalculate against the 60 MB ceiling.
2. **Wrong pixel clock fed to `WM_LINETIME (0x45270)`**: Watermark line-time calculation was using the scaled HiDPI mode clock instead of the **unscaled base pipe dotclock** stored at `AppleIntelDisplayPath+0x118`. Under HiDPI scaling, that programmed an invalid `WM_LINETIME`, starving the display FIFO.

Fixing both inside `WhateverXe` proved that **no BIOS DVMT unlock was ever needed**. `1440×900`, `1600×1000`, and `1680×1050` 2× Retina HiDPI booted cleanly straight on the stock `60 MB` BIOS.

## 5. Zero-Flicker Native `2560×1600 @ 120 Hz` + `10 bpc` HiDPI

Getting HiDPI working at 60 Hz was one thing; getting the `NE160QDM-NX3` panel to run at its native **`2560×1600 @ 120 Hz`** with **10-bit color (`10 bpc`)** and zero flicker across scaled Retina modes was the trickiest puzzle of the whole build ([WhateverXe#304](https://github.com/b00t0x/WhateverXe/issues/304)).

First, macOS wouldn't expose the panel's full 120 Hz + 10-bit timing cleanly from stock EDID parsing, so I built a custom 256-byte EDID override (`DisplayVendorID-9e5/DisplayProductID-c5d`) carrying the panel's **`552.92 MHz` DTD #2** 120 Hz timing and `10 bpc` descriptor.

Native `2560×1600 @ 120 Hz` came up—until I selected `1440×900` HiDPI (`2880×1800` virtual framebuffer scaled to `2560×1600` at 120 Hz). The screen immediately broke into violent horizontal flicker and FIFO underruns.

Disassembling `AppleIntelScaler::isSupportedByScaler` in the Ice Lake donor driver explained the math in one line:

> The donor driver checked whether the pipe scaler could handle a mode by comparing against **2× CDCLK (`1305.6 MHz`)**—which was valid on older hardware, but Intel Display 13's pipe scaler is strictly limited to **1× CDCLK (`652.8 MHz`)**.

Run the numbers for `1440×900` 2× Retina HiDPI at 120 Hz:

| Parameter | Value |
|---|---|
| Virtual HiDPI source | `2880 × 1800` |
| Native panel target | `2560 × 1600 @ 120 Hz` (`552.92 MHz` pixel clock) |
| Required pipe-scaler clock (`2880/2560 × 1800/1600 × 552.92 MHz`) | **`699.79 MHz`** |
| Donor driver's check (`2× CDCLK`) | `1305.6 MHz` (falsely returns `true`!) |
| Display 13 hardware limit (`1× CDCLK`) | **`652.8 MHz`** (`699.79 > 652.8` -> underrun!) |

Because `isSupportedByScaler` returned `true`, macOS handed the `2880×1800 -> 2560×1600 @ 120 Hz` downscale to the Display 13 hardware pipe scaler, overflowing `652.8 MHz` CDCLK and causing flicker.

Adding a `scalerFitsCDCLK()` guard in `WhateverXe` rejects pipe-scaler modes that exceed `1× CDCLK`. The moment the hardware scaler says "no," WindowServer gracefully falls back to **Metal GPU scaling** while driving the physical panel at native `2560×1600 @ 120 Hz` + `10 bpc`. Result: five rock-solid 2× Retina HiDPI tiers (`1024×640`, `1280×800`, `1440×900`, `1600×1000`, `1680×1050`) at 120 Hz with **zero flicker** across reboots.

## 6. Polishing the Last Two Hardware Sensors (`v1.3.1`)

With graphics, audio, Wi-Fi, Bluetooth, and GPIO touchpad (`VoodooGPIO#23`) all working, two small imperfections still bothered me in daily use: CPU temperature/power sensors were completely missing, and macOS System Settings flagged my healthy battery as **"Service Recommended"** with `65,535` cycles.

### Missing CPU Sensors: `Lilu` and Raptor Lake-H `0xBA`

`SMCProcessor 1.3.8` was loaded, yet `smc` only reported `88` keys (`#KEY = 88`) and zero `TC*`/`PC*`/`VC*` CPU sensors. Disassembling `Lilu 1.7.2`'s CPU identification routine showed why: Raptor Lake-H's CPUID **`model=0xBA`** (`i5-13500H`) wasn't in `Lilu`'s model jump table. `Lilu` left `cpuGeneration = 0` (`Unknown`), and `SMCProcessor` immediately bailed out during probe.

Passing **`lilucpu=17`** in `boot-args` overrides `Lilu`'s CPU generation lookup without touching any kext binary. On the very next boot, `#KEY` jumped from **`88` to `118`**, unlocking all **30** `TC*` (temperature), `PC*` (package/core power), and `VC*` (voltage) SMC keys—confirming ~3.6 W idle package power and full 4.7 GHz turbo on AC.

### Battery "Service Recommended": Finding the Hidden EC `BTCC` Register

The battery warning was even funnier once I decompiled the laptop's `DSDT`. Inside `BAT0._BIX` (Extended Battery Information), Xiaomi's firmware simply left `CycleCount` hardcoded to **`0xFFFFFFFF`** (unknown). `SMCBatteryManager` truncates that 32-bit value to 16-bit (`65535`), and macOS sees 65,535 charge cycles and immediately warns "Service Recommended."

Looking closer at the Embedded Controller (`ERAM`) field definitions in the same `DSDT`, I spotted an **unreferenced 16-bit `BTCC` register** sitting right inside `ERAM`—wired up by the EC firmware, just never read by `_BIX`.

I wrote `SSDT-BATC.aml` to rename `_BIX -> XBIX` under `If (_OSI ("Darwin"))` (leaving Windows untouched), call the original `XBIX`, read `BTCC` directly from the EC, and populate `CycleCount` with a safe `>= 0xFFFF -> 0` fallback:

```asl
Method (_BIX, 0, NotSerialized)
{
    Local0 = XBIX ()
    If (_OSI ("Darwin") && \_SB.PC00.LPCB.H_EC.ECAV)
    {
        Acquire (\_SB.PC00.LPCB.H_EC.ECMT, 0xFFFF)
        Local1 = \_SB.PC00.LPCB.H_EC.BTCC
        Release (\_SB.PC00.LPCB.H_EC.ECMT)
        If (Local1 >= 0xFFFF)
        {
            Local1 = Zero
        }
        Local0 [0x08] = Local1
    }
    Return (Local0)
}
```

After dropping `SSDT-BATC.aml` into OpenCore, macOS immediately cleared the "Service Recommended" warning and reported the battery's real hardware cycle count: **`301` cycles**.

## What Stuck With Me

- **Disassemble before guessing.** Checking `AppleACPIPlatformExpert::platformHaltRestart(1)`, `AppleIntelScaler::isSupportedByScaler`, and `Lilu`'s CPUID jump table each turned hours of trial-and-error into a five-minute root-cause diagnosis.
- **Hardware specs rarely lie; donor drivers often do.** The `699.79 MHz > 652.8 MHz` CDCLK overflow wasn't a faulty panel or bad EDID—it was an Ice Lake assumption (`2× CDCLK`) running on Display 13 (`1× CDCLK`).
- **Locked BIOS limits aren't always the bottleneck.** Before reaching for an SPI flasher to unlock 60 MB DVMT, check whether the driver itself is miscalculating stolen memory or `WM_LINETIME`.
- **Keep patches scoped and upstream-friendly.** Splitting the `WhateverXe` work into five clean feature/fix branches and guarding ACPI patches with `If (_OSI ("Darwin"))` keeps Windows dual-boot clean and makes every fix easy to verify or upstream.

All EFI configs, SSDTs, and EDID overrides are open-source in [Mou7s/RedmiBook-16-2024-Hackintosh-EFI](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI), and the five `WhateverXe 0.8.7` patches live in [Mou7s/WhateverXe](https://github.com/Mou7s/WhateverXe).
