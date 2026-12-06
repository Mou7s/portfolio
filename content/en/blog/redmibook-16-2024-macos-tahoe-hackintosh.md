---
title: "Turning a 13th-Gen Iris Xe Laptop into a Daily-Driver macOS 26.7.3 (Tahoe) Machine"
description: "A deep-dive engineering log on turning a Xiaomi Redmi Book 16 2024 (i5-13500H, Intel Iris Xe 8086:A7A0, 60 MB locked DVMT) into a rock-solid macOS 26.7.3 Hackintosh: disabling CCS for Metal Compute, fixing Display 13 sleep/wake deadlocks, patching FACP warm reboots, unlocking 2560×1600 @ 120 Hz 10-bit HiDPI, and rescuing CPU and battery SMC sensors."
date: 2026-12-06
image: /blog/redmibook-16-2024-macos-tahoe-hackintosh-light.svg
imageDark: /blog/redmibook-16-2024-macos-tahoe-hackintosh-dark.svg
minRead: 15
author:
  name: mou7s
  avatar:
    src: https://avatars.githubusercontent.com/u/79881792?v=4
    alt: mou7s
---

For years, the conventional wisdom in the Hackintosh community was straightforward: anything newer than 10th-gen Ice Lake on Intel integrated graphics is a dead end. Apple moved to Apple Silicon, never shipped a Tiger Lake, Alder Lake, or Raptor Lake Mac, and never wrote a macOS driver for Intel's Xe-LP / Display 13 architecture.

That changed when [`WhateverXe`](https://github.com/b00t0x/WhateverXe) began grafting Apple's Ice Lake / Tiger Lake donor graphics stack onto 11th–13th gen Intel Iris Xe iGPUs—bringing real Metal 2 hardware acceleration to machines that were previously stuck in VESA framebuffer mode.

I decided to see how far I could push my **Xiaomi Redmi Book 16 2024 (`TM2305`)** on **macOS 26.7.3 (Tahoe)** with OpenCore `1.0.8`. On paper, it is a textbook "hard mode" laptop for Hackintosh: an `i5-13500H` hybrid 4P+8E CPU, an Intel Iris Xe `8086:A7A0` iGPU with its BIOS DVMT **physically locked at 60 MB** (and no hidden advanced BIOS menu), an InsydeH2O firmware that hates macOS warm reboots, and a gorgeous `NE160QDM-NX3` `2560×1600` **120 Hz, 10-bit** eDP panel.

Booting to the desktop with basic acceleration was the easy part. Turning it into a quiet, predictable daily driver—one that doesn't freeze in VS Code or Chrome, wakes cleanly from display sleep, survives clicking **Restart**, runs native `2560×1600 @ 120 Hz` 10-bit Retina HiDPI without flashing the BIOS chip, and reports real CPU temperatures, package wattage, and battery cycle counts—took six deep dives into kernel disassembly, Display 13 hardware registers, EDID timing math, and ACPI tables.

Everything shipped in [RedmiBook-16-2024-Hackintosh-EFI (`v1.3.1`)](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) alongside my 5-in-1 fork of [`WhateverXe 0.8.7`](https://github.com/Mou7s/WhateverXe). Here is the full story of what broke, why it broke under the hood, and how each fix works.

## The Hardware Baseline & Constraints

| Component | Hardware / Spec | Why It's Tricky on macOS |
|---|---|---|
| Laptop | Xiaomi Redmi Book 16 2024 (`TM2305`) | InsydeH2O UEFI, no exposed advanced BIOS menu |
| CPU | Intel Core i5-13500H (Raptor Lake-H, `model=0xBA`) | 4P + 8E hybrid topology, S0ix Modern Standby only (no S3) |
| iGPU | Intel Iris Xe (`8086:A7A0`, 80 EU, Display 13) | No native Apple driver; BIOS DVMT hard-locked at **60 MB** |
| Panel | `NE160QDM-NX3` 16" eDP (`2560×1600`) | 120 Hz, 10 bpc, Display 13 CDCLK ceiling at `652.8 MHz` |
| OS / Loader | macOS 26.7.3 (Tahoe) · OpenCore `1.0.8` | Custom 5-in-1 `WhateverXe 0.8.7` + `AMFIAnchor 0.1.2` |

To understand why the bugs below happen, it helps to keep one mental model in mind: `WhateverXe` is not a from-scratch GPU driver. It patches Apple's existing Intel graphics stack (`AppleIntelTGLGraphicsFramebuffer` / donor Metal user-space bundles trusted via `AMFIAnchor`) at runtime so that a 10th/11th-gen Apple driver can talk to 12th/13th-gen Xe-LP silicon. Whenever the newer silicon diverges from what Apple's donor driver expects—an extra command streamer, a tighter clock limit, a different watermark register—things break in subtle, fascinating ways.

---

## 1. Stopping Electron & Metal Compute Freezes (`-wex-noccs`)

### The Symptom
Once graphics acceleration came up, the laptop looked great on the desktop—for about five minutes. The moment I opened VS Code, Chrome, or any modern Electron app, the cursor would hitch, WindowServer would freeze for 5–10 seconds, and macOS would either log a `.gpuRestart` crash report or wedge the entire display pipeline until a hard power-off.

### What Was Actually Happening
Modern Chromium and Electron apps on macOS use **Skia Graphite** backed by **Metal**, which leans heavily on **Metal Compute** shaders—not just traditional 3D render passes.

On Intel's Gen12 / Xe-LP architecture (Tiger Lake, Alder Lake, Raptor Lake), the GPU splits work across multiple hardware command engines:
- **RCS (Render Command Streamer)**: handles traditional 3D rendering and compositing.
- **CCS (Compute Command Streamer)**: a dedicated engine introduced on Xe-LP for general-purpose compute workloads.

Under `WhateverXe`'s grafted donor driver stack, Metal Compute dispatches routed onto the CCS engine were hitting unhandled submission/synchronization paths and tripping Intel's GPU hang recovery—causing `.gpuRestart` storms whenever an Electron window repainted.

### The Fix
Tracked upstream in [WhateverXe#200](https://github.com/b00t0x/WhateverXe/issues/200), I added an opt-in `-wex-noccs` boot-arg patch to `WhateverXe` (`feat/wex-noccs`). When enabled, it masks off the Compute Command Streamer capability on TGL/ADL/RPL during GPU initialization, keeping compute workloads off the unstable CCS engine.

With `-wex-noccs` active (`TGLNoCCSReady = Yes` in IORegistry):
- Electron apps, Chrome, and WindowServer compositing stopped freezing completely: **`0` `.gpuRestart` crashes** across days of heavy work.
- Power efficiency stayed intact: the iGPU still maintains **`99.7%` RC6** idle power-gating residency with full Metal 2 acceleration.

---

## 2. Fixing Display Sleep & Wake Deadlocks

### Why Display Sleep Matters So Much Here
Like almost every 13th-gen Intel ultrabook, the Redmi Book 16 2024 does not implement legacy ACPI **S3** deep sleep in firmware—only **S0ix** (Windows Modern Standby), which x86_64 macOS cannot use.

The clean Hackintosh power setup is to disable system sleep (`disablesleep 1`, `sleep 0`, `hibernatemode 0`, `powernap 0`, `proximitywake 0`, `tcpkeepalive 0`, `womp 0`—which also kills the 5-minute `RTC XDCI/Maintenance` DarkWake loop) and rely on **display sleep** (`5` min on battery, `10` min on AC) to blank the panel and drop power draw.

The problem was that waking the screen from display sleep intermittently wedged the framebuffer driver, leaving the backlight dead and forcing a hard reboot.

### Tracing the Deadlock
Auditing the Display 13 wake path ([WhateverXe#252](https://github.com/b00t0x/WhateverXe/issues/252)) revealed two classic concurrency bugs hiding in the power-state transition:

1. **Fragile `workLoop` gate acquisition**: When macOS woke the display while WindowServer or an interrupt handler was still touching framebuffer state, the wake path could fail to acquire the IOKit `workLoop` gate cleanly without retrying.
2. **AB-BA lock-order inversion**: One code path acquired the IOKit `workLoop` gate first and then `c.lock`, while the wake teardown/re-init path acquired `c.lock` first and then tried to enter `workLoop`. Under contention, the two threads deadlocked permanently.

### The Fix
In `fix/display13-wake-gate`, I hardened the `workLoop` gate retry loop and enforced a single canonical **`workLoop -> c.lock`** acquisition order across the wake path. Tested across repeated display sleeps (including 39+ second full panel power-downs), pressing any key now wakes the screen cleanly every time.

---

## 3. Solving the macOS Warm Reboot Black Screen

### The Mystery
Cold-booting from power-off worked 100% of the time. Clicking **Restart** inside macOS, however, was a guaranteed black screen—fans spinning, keyboard lit, never reaching the Xiaomi firmware logo.

If you search Hackintosh forums for "warm reboot black screen," you get a dozen superstitious fixes: toggle `FadtEnableReset`, flip `SetupVirtualMap`, try `FixShutdown`, blame `itlwm` Wi-Fi teardown, blame the eDP panel. I tried `FadtEnableReset = true` and a sibling laptop's `FACP` patch first; neither worked.

### Disassembling the Kernel Instead of Guessing
To stop guessing, I disassembled `BootKernelExtensions.kc` and looked directly at `AppleACPIPlatformExpert::platformHaltRestart(1)`. That five-minute inspection eliminated half the theories on the spot:

> On x86_64 macOS, `AppleACPIPlatformExpert::platformHaltRestart(1)` **only** calls `_AcpiReset()`—and if that returns, it spins forever in `jmp .`. It **never** falls back to UEFI `gRT->ResetSystem()`.

That meant the ACPI `FACP` (`FADT`) Reset Register was the *only* mechanism macOS used to reset the chipset.

I booted into `OpenShell.efi` and inspected the live `FACP` table:

```text
Shell> acpiview -s FACP
# Stock InsydeH2O Reset Register:
#   AddressSpace = SystemIO (0x01), Address = 0x00000000000000B2, ResetValue = 0xFB
#   (Legacy APM SMI port 0xB2 -> SMM handler wedges during macOS warm restart)

Shell> mm 0cf9 0e -w 1 -io -n
# Writing 0x0E (FULL_RST) to Intel PCH Reset Control Register 0xCF9
# -> Instant, clean full chipset cold-reboot!
```

Everything clicked: InsydeH2O's stock `FACP` told the OS to trigger a software SMI via port **`0xB2`**, which works under Windows's ACPI/WMI state machine but hangs inside SMM when triggered by macOS. Meanwhile, writing `0x0E` (`FULL_RST`) to the standard Intel PCH reset port **`0xCF9`** cleanly power-cycled the entire platform.

### The Two-Part Fix
1. **OpenCore `FACP` ACPI Patch**: Replaced the 13-byte `FACP` Reset Register struct (`01 08 00 01 B2 00 ... FB` / `0E`) with PCH **`0xCF9 / 0x0E`** (`01 08 00 01 F9 0C 00 00 00 00 00 00 0E`), alongside `Booter -> Quirks -> SetupVirtualMap = true`.
2. **eDP Panel Power Sequencer (PPS) Hygiene**: Even with a clean chipset reset, an eDP laptop panel can stay in a half-initialized electrical state across warm resets. In `fix/display13-edp-warm-reboot`, I added a one-shot boot PPS power-cycle and a clean shutdown PPS park in `WhateverXe`.

After both changes landed, clicking **Restart** in macOS reliably reboots straight through POST and back to the desktop.

---

## 4. Cracking 900p+ 2× Retina HiDPI on a 60 MB Locked DVMT

### The "Impossible" 60 MB Wall
The Redmi Book 16 2024 ships with its BIOS **DVMT Pre-Allocated** stolen memory hard-locked at **60 MB**—just shy of the 64 MB threshold that macOS graphics guides always demand.

Why does DVMT matter for HiDPI? When you pick `1440×900` 2× Retina HiDPI on a `2560×1600` screen, macOS renders the desktop into a **`2880×1800`** virtual framebuffer and then downscales it to `2560×1600`. On stock `WhateverXe`, booting at `1280×800` HiDPI (`2560×1600` backing) worked, while selecting `1440×900` (`2880×1800`) caused 283/283 `IOAccelDisplayPipe` failures and a black screen on reboot.

The standard Hackintosh answer here is: *"Buy a CH341A SPI programmer, clip onto the motherboard BIOS chip, dump the firmware, unlock `SaSetup`, and flash DVMT to 64 MB or 128 MB."*

### Why We Didn't Need a BIOS Flash
Before risking a bricked motherboard, I checked what WindowServer was actually allocating once accelerated. `IORegistry` showed WindowServer already allocating **`88.281 MiB`** of `IGAccelSysMemory` in normal system RAM! That proved the 60 MB BIOS stolen-memory region was **not** a hard ceiling for accelerated 2× Retina framebuffers—the failure was happening in software during early display pipe setup.

Digging into `WhateverXe` (starting from upstream [WhateverXe#297](https://github.com/b00t0x/WhateverXe/issues/297) and extending it in `fix/display13-hidpi-wm`) uncovered **two original boot-time bugs**:

1. **A 7th missed `Display13FBMemory::inspect()` caller**: Six call sites in `WhateverXe` already knew how to redirect Display 13's framebuffer memory associations, but a 7th caller inside `Display13FBMemory::inspect()` was missed. During early `slot 0` boot handoff, it fell back to the unpatched path and blew up against the 60 MB stolen-memory check.
2. **Wrong pixel clock fed to `WM_LINETIME` (`0x45270`)**: Intel's display engine uses the `WM_LINETIME` register to know how long it takes to scan out one horizontal line, so it can keep the display FIFO fed without underrunning. Under scaled HiDPI modes, `WhateverXe` was computing `pipeLineTime()` from the scaled mode clock instead of the **unscaled base pipe dotclock** stored at `AppleIntelDisplayPath+0x118` (producing a `Status::Readback` mismatch: expected `0x3f` vs observed `0x4f`). Computing it from the unscaled base pipe dotclock—matching Intel's PRM and Linux `i915`—fixed the watermark calculation cleanly.

With both fixed in software, `1440×900`, `1600×1000`, and `1680×1050` 2× Retina HiDPI booted cleanly on the **untouched stock 60 MB BIOS**.

---

## 5. Zero-Flicker Native `2560×1600 @ 120 Hz` + `10 bpc` HiDPI

Getting 900p+ HiDPI working at 60 Hz was a huge milestone, but the `NE160QDM-NX3` panel is capable of **`2560×1600 @ 120 Hz`** at **10 bits per channel (`10 bpc`)**. Making all three—120 Hz, 10-bit color, and scaled Retina HiDPI—work together with zero flicker turned out to be the most rewarding puzzle of the entire project ([WhateverXe#304](https://github.com/b00t0x/WhateverXe/issues/304)).

### Step 1: A Clean 256-Byte EDID Override
macOS didn't expose the panel's 120 Hz timing and 5-tier Retina HiDPI modes cleanly from stock EDID parsing. I crafted a custom 256-byte EDID override (`DisplayVendorID-9e5/DisplayProductID-c5d`) containing:
- **DTD #1**: Native `2560×1600 @ 60 Hz`
- **DTD #2**: Factory `2560×1600 @ 120 Hz` (`552.92 MHz` pixel clock, factory `H- V-` sync polarity `0x18`), with `0xFD` `MaxPClk = 560 MHz`
- **Byte 20 = `0xb5`**: Native **10 bpc** digital color depth
- **Apple `IOGFlags = 4`** + 5 native Retina HiDPI tiers (`1024×640` through `1680×1050`)

### Step 2: The 120 Hz Flicker Clue
Here was the crucial clue that pointed straight to the root cause:
- **`1280×800 @ 120 Hz` HiDPI** (`2560×1600` backing -> `2560×1600` panel, **1:1, no downscaling**): **100% rock-solid, zero flicker.**
- **`1440×900 @ 120 Hz` HiDPI** (`2880×1800` backing -> `2560×1600` panel, **downscaled**): **instant violent horizontal flicker and FIFO underruns.**

Same panel. Same `552.92 MHz` 120 Hz timing. Same `10 bpc`. The *only* difference was whether macOS invoked the display hardware's **pipe scaler** to downscale `2880×1800` to `2560×1600`.

### Step 3: Disassembling `AppleIntelScaler::isSupportedByScaler`
In macOS, when a virtual HiDPI framebuffer is larger than the physical panel, WindowServer asks the graphics driver (`AppleIntelScaler::isSupportedByScaler`) whether the display pipe's hardware scaler can handle the downscale in real time. If the driver says `true`, the hardware pipe scaler does it; if it says `false`, WindowServer seamlessly downscales the frame on the **Metal GPU** and sends a native `2560×1600` image to the panel.

Disassembling `AppleIntelScaler::isSupportedByScaler` (`0x669b9`) in the donor driver revealed a one-line hardware assumption mismatch:

> The donor driver checked whether the required pipe-scaler clock fit under **2× CDCLK (`1305.6 MHz`)**—which was true on older architectures, whereas Intel **Display 13**'s pipe scaler downscale bandwidth is strictly capped at **1× CDCLK (`652.8 MHz`)**.

Plug in the exact numbers for `1440×900` 2× Retina HiDPI at 120 Hz:

| Parameter | Value |
|---|---|
| Virtual HiDPI framebuffer | `2880 × 1800` |
| Physical panel native timing | `2560 × 1600 @ 120 Hz` (`552.92 MHz` pixel clock) |
| Required pipe-scaler clock (`2880/2560 × 1800/1600 × 552.92 MHz`) | **`699.79 MHz`** |
| Donor driver's threshold (`2× CDCLK`) | `1305.6 MHz` (falsely returns `true`!) |
| Display 13 actual hardware limit (`1× CDCLK`) | **`652.8 MHz`** (`699.79 > 652.8` -> hardware overflow!) |

The math didn't even leave room for doubt: `699.79 MHz` exceeded Display 13's `652.8 MHz` CDCLK ceiling by `47 MHz`, yet the donor driver told macOS "sure, the hardware scaler can handle it!"—overflowing the pipe scaler on every single frame.

### The Fix
In `fix/display13-scaler-cdclk`, I added `Display13WM::scalerFitsCDCLK()` inside `wrapDSIScalerSupport` so any pipe-scaler mode exceeding `1× CDCLK` cleanly returns `false`. The instant the pipe scaler declines, macOS falls back to **Metal GPU scaling** while still driving the physical panel at native `2560×1600 @ 120 Hz` (`552.92 MHz < 652.8 MHz`) and `10 bpc`.

Verified live across reboots: `Resolution: 2880 x 1800`, `UI Looks like: 1440 x 900 @ 120.00Hz`, `IOFBCurrentPixelClock = 552,920,000`, `TGLPanelDepthLast = 10 bpc`—**zero flicker, zero faults**.

---

## 6. Polishing the Last Two Hardware Sensors (`v1.3.1`)

Once graphics, native backlight (`SSDT-PNLF.aml`), audio (`ALC256` + `SimpleHDA`), Wi-Fi/Bluetooth, NVMe power management (`NVMeFix`), and the Goodix `GXT7863` GPIO touchpad were all humming along, two nagging sensor bugs remained.

### Missing CPU Temperature & Power Sensors (`lilucpu=17`)
`SMCProcessor 1.3.8` was loaded in `kmutil`, yet querying `AppleSMC` directly showed only **`88` total keys** (`#KEY = 88`) and **zero** `TC*`, `PC*`, or `VC*` CPU sensor keys (`kSMCKeyNotFound`). `ioreg -rc SMCProcessor` came back completely empty.

Why? Even though `sysctl machdep.cpu.model` showed `165` (`0xA5`, Comet Lake) thanks to OpenCore's `Cpuid1Data` spoof, disassembling `Lilu 1.7.2` (`0x877d`) revealed that **`Lilu` executes the hardware `cpuid` instruction directly**—seeing the i5-13500H's real silicon ID `0x000b06a2` (**`model=0xBA`**, Raptor Lake-P/H).

In `Lilu 1.7.2`'s CPU model jump table (`0x9648`), Raptor Lake-S (`0xB7` / `0xBF`) mapped to `17` (`CpuGeneration::RaptorLake`), **but mobile Raptor Lake-P/H (`0xBA`) was missing**. It fell straight into `default:` (`cpuGeneration = 0`, `Unknown`). When `SMCProcessor::start()` saw `cpuGeneration <= 0`, it logged `"failed to find a compatible processor"` and returned `false`, so IOKit immediately freed the instance.

The fix didn't even require patching a kext: adding **`lilucpu=17`** to `boot-args` overrides `Lilu`'s generation lookup to `RaptorLake` (verified safe across every other kext in the EFI). On the next boot:
- `SMCProcessor 1.3.8` became active (`#KEY` jumped from **`88` to `118`**).
- All **30** `TC*` (package & per-core temps), `PC*` (package/core/iGPU RAPL wattage), and `VC*` (core voltage) SMC keys came online immediately—showing ~`3.6 W` idle package power, `0.96 V` Vcore, and full `4.7 GHz` turbo.

### Battery `CycleCount = 65535` and the Hidden EC `BTCC` Register (`SSDT-BATC.aml`)
System Settings also showed an alarming **`Cycle Count: 65535`** and **"Service Recommended"**.

macOS triggers **"Service Recommended"** when *either* battery full-charge capacity drops below `80%` of design capacity, *or* cycle count exceeds the design cycle limit (`1000` on `MacBookPro16,2`). Even for a brand-new battery with 100% capacity, reporting `65,535` cycles would falsely trip the warning for anyone using this public EFI.

Dumping and decompiling the live `DSDT` plus disassembling `SMCBatteryManager 1.3.8` exposed the full chain:
1. Inside `\_SB.PC00.LPCB.H_EC.BAT0._BIX`, Xiaomi's firmware initialized `BPK1[0x08]` (Cycle Count) to **`0xFFFFFFFF`** (ACPI "Unknown") and **never overwrote it**.
2. `SMCBatteryManager 1.3.8` reads `_BIX[8]` as a `uint32_t` without checking for `0xFFFFFFFF`, and both `B0CT` and `SMCSMBusController` truncate it to `uint16_t` (`movzwl`)—turning `0xFFFFFFFF` into **`0xFFFF` (`65535`)**.
3. **The surprise**: Looking inside `H_EC`'s memory-mapped `ERAM` (`OperationRegion (ERAM, SystemMemory, 0xFE0B0300, 0xFF)`), there was a **real 16-bit `BTCC` (Battery Cycle Count) register** sitting right at offset `0x95..0x96`—defined in the DSDT, updated by the EC firmware, and never referenced anywhere!

Because `_BIX` (`5F 42 49 58 08`) appears **exactly once** across the entire DSDT and all 25 SSDTs, we can cleanly rename `BAT0._BIX -> XBIX` in OpenCore (`Count: 1`) and wrap it in `SSDT-BATC.aml` guarded by `If (_OSI ("Darwin"))` so Windows and Linux remain 100% untouched:

```asl
Method (_BIX, 0, Serialized)
{
    Local0 = XBIX ()
    If (_OSI ("Darwin"))
    {
        Local1 = Zero
        If (\_SB.PC00.LPCB.H_EC.ECAV)
        {
            If ((Acquire (\_SB.PC00.LPCB.H_EC.ECMT, 0xA000) == Zero))
            {
                Local1 = \_SB.PC00.LPCB.H_EC.BTCC
                Release (\_SB.PC00.LPCB.H_EC.ECMT)
            }
        }
        If ((Local1 >= 0xFFFF))
        {
            Local1 = Zero
        }
        Local0 [0x08] = Local1
    }
    Return (Local0)
}
```

After rebooting with `SSDT-BATC.aml`, `CycleCount` immediately dropped from `65535` to my battery's **actual hardware cycle count: `301` cycles**, with zero ACPI errors. (My own well-used 301-cycle battery is at `3364 / 4663 mAh ≈ 72.1%`, so macOS still legitimately notes wear on my unit—while anyone running this EFI on a healthy `>= 80%` battery now gets their real cycle count and **Condition: Normal**.)

---

## Honest Daily-Driver Status

For anyone considering this build, here is where things genuinely stand in `v1.3.1`:

- **Working great**: Intel Iris Xe Metal 2 acceleration (`0` `.gpuRestart`), native `2560×1600 @ 120 Hz` + `10 bpc` + 5-tier Retina HiDPI on stock 60 MB DVMT, native brightness (`SSDT-PNLF`), display sleep/wake, clean macOS warm reboot, `ALC256` speakers + mic (`SimpleHDA`), USB mapped (`USBToolBox` + `UTBMap`), webcam, Intel AX211 Wi-Fi (`itlwm` + `HeliPort`) & Bluetooth, Goodix `GXT7863` GPIO touchpad (tip: disable **Force Click** in Trackpad settings since mechanical ClickPads don't have strain gauges), NVMe APST (`NVMeFix`), full CPU & battery SMC sensors.
- **Expected Hackintosh / hardware limits**: No S0ix Modern Standby (use display sleep with `sleep 0` instead), no AirDrop/Handoff/Continuity with `itlwm`, no macOS Touch ID driver for the FPC fingerprint sensor, and no Safari hardware Widevine L1 DRM (Chrome/Firefox software playback works fine).

## Takeaways

- **Disassemble before guessing.** Looking directly at `AppleACPIPlatformExpert::platformHaltRestart(1)`, `AppleIntelScaler::isSupportedByScaler`, `Lilu`'s CPUID jump table, and `SMCBatteryManager`'s `movzwl` turned hours of blind config-tweaking into five-minute root-cause fixes.
- **Hardware specs rarely lie; donor drivers often do.** The `699.79 MHz > 652.8 MHz` flicker wasn't a bad panel or broken EDID—it was an Ice Lake `2× CDCLK` assumption running on Display 13's `1× CDCLK` hardware.
- **Locked BIOS limits aren't always the real bottleneck.** Before buying an SPI clip to unlock 60 MB DVMT, check whether the driver itself is missing a stolen-memory call site or miscalculating `WM_LINETIME`.
- **Keep every fix scoped, reversible, and dual-boot safe.** Splitting `WhateverXe` into five clean branches, guarding ACPI overrides with `If (_OSI ("Darwin"))`, and avoiding risky BIOS flashes means Windows stays completely untouched and every fix is easy to upstream.

All EFI configs, `SSDT-BATC.aml`, `SSDT-PNLF.aml`, and the 120 Hz 10-bit EDID override are open-source in [Mou7s/RedmiBook-16-2024-Hackintosh-EFI](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) (`v1.3.1`), and the five `WhateverXe 0.8.7` patches live in [Mou7s/WhateverXe](https://github.com/Mou7s/WhateverXe).
