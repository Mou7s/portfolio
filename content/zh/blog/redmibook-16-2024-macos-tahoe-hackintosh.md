---
title: 把 13 代 Iris Xe 轻薄本调成日用 macOS 26.7.3（Tahoe）：从内核反汇编到原生 120 Hz 10-bit HiDPI
description: 记录在小米 Redmi Book 16 2024（i5-13500H、Iris Xe 8086:A7A0、60 MB 锁定 DVMT）上折腾日用 macOS 26.7.3 的六次底层排障：屏蔽 CCS 根治 Metal 冻屏、修复 Display 13 休眠唤醒死锁、改写 FACP 解决热重启黑屏、突破 60 MB DVMT 与 120 Hz 缩放闪屏，以及补齐 CPU 和电池 SMC 传感器。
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

很长一段时间里，黑苹果圈的共识都很直接：Intel 核显止步于 10 代 Ice Lake。苹果转向 Apple Silicon 之后，从来没发布过 11/12/13 代核显的 Mac，自然也没有原生的 macOS Display 13 驱动。

后来 `WhateverXe` 开始让 11–13 代 Intel Iris Xe 核显跑起真正的 Metal 硬件加速，我决定拿手头这台 **小米 Redmi Book 16 2024（`TM2305`）** 试一把——`i5-13500H`（Raptor Lake-H，4P+8E）、Iris Xe `8086:A7A0`（80 EU）、**BIOS 物理锁定 60 MB DVMT**，配一块 `NE160QDM-NX3` `2560×1600` 120 Hz 10-bit eDP 屏幕，目标系统是 **macOS 26.7.3（Tahoe）** + OpenCore `1.0.8`。

跑进桌面并不算难，难的是把它打磨成一台真正能天天用的主力机：开 Electron 应用不冻屏、息屏唤醒不黑屏、点 macOS 重启能正常回来、不刷 BIOS 就能开原生 `2560×1600 @ 120 Hz` 10-bit Retina HiDPI，并且 CPU 功耗温度和电池循环数都老老实实显示真实硬件读数。

为了解决这些问题，我先后啃了六块硬骨头，从 `BootKernelExtensions.kc`、`Lilu` 和 `WhateverXe` 反汇编，一路追到 Display 13 寄存器和 DSDT/EC 偏移。最终成果整理发布在 [RedmiBook-16-2024-Hackintosh-EFI（`v1.3.1`）](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) 以及五合一补丁分支仓库 [`Mou7s/WhateverXe`](https://github.com/Mou7s/WhateverXe)（基于 `WhateverXe 0.8.7`）。下面把这六次排障的真实根因和解法完整记下来。

## 硬件底子与硬约束

| 硬件 | 型号与规格 | 关键约束 |
|---|---|---|
| 整机 | 小米 Redmi Book 16 2024（`TM2305`） | InsydeH2O BIOS，无高级隐藏菜单 |
| 处理器 | Intel Core i5-13500H（Raptor Lake-H，`model=0xBA`） | 4P + 8E 大小核，仅暴露 S0ix |
| 核显 | Intel Iris Xe（`8086:A7A0`，80 EU） | BIOS DVMT 物理锁死在 **60 MB** |
| 屏幕 | `NE160QDM-NX3` 16" eDP（`2560×1600`） | 原生 120 Hz、10 bpc，Display 13 CDCLK `652.8 MHz` |
| 系统与引导 | macOS 26.7.3（Tahoe）· OpenCore `1.0.8` | 自编译五合一 `WhateverXe 0.8.7` |

## 1. 根治 Electron / Metal Compute 冻屏（`-wex-noccs`）

显卡加速刚点亮时，最先劝退的是日常软件：打开 VS Code、Chrome 或任意现代 Electron 应用没几分钟，指针就会突然卡死，WindowServer 卡顿几秒后直接吐出一份 `.gpuRestart` 崩溃日志，严重时整个显示管线直接僵死。

现场高度指向 **Skia Graphite** 和 Metal Compute 负载。在 Tiger Lake / Alder Lake / Raptor Lake 架构上，Intel 除了渲染命令流处理器（RCS），还额外暴露了一个 **计算命令流处理器（CCS，Compute Command Streamer）**。在 `WhateverXe` 嫁接的 Ice Lake 驱动栈下，Metal Compute 任务落到 CCS 上就会频繁触发 GPU Hang。

解法很直接（对应上游 [WhateverXe#200](https://github.com/b00t0x/WhateverXe/issues/200)）：在 `WhateverXe` 里新增 `-wex-noccs` 启动参数，在 TGL/ADL/RPL 上屏蔽掉 CCS 引擎，避免计算队列撞进不稳定的路径。

加上 `-wex-noccs` 之后，Electron、Chromium 和 Metal 合成彻底稳了下来：日常高强度使用 **`0` 次 `.gpuRestart`**，同时核显空闲 RC6 驻留率依然保持在 `99.7%`，Metal 2 加速完整保留。

## 2. 修掉息屏唤醒死锁

13 代轻薄本普遍砍掉了传统 S3 深度睡眠，只留了 S0ix（Modern Standby）。黑苹果下的标准姿势是禁用系统睡眠、只保留**显示器休眠**（电池 5 分钟、插电 10 分钟）。问题在于，原版驱动下息屏后唤醒经常卡死在黑屏状态。

顺着 Display 13 唤醒路径追下去（[WhateverXe#252](https://github.com/b00t0x/WhateverXe/issues/252)），抓出两个并发缺陷：

1. **唤醒时 `workLoop` gate 获取过于脆弱**：显示电源切换和帧缓冲状态更新撞车时没有做健壮重试；
2. **加锁顺序反转**：唤醒流程中 IOKit `workLoop` gate 与 `c.lock` 存在反向获取，直接导致死锁。

给 `workLoop` gate 补上健壮的重试逻辑，并把整条路径统一成规范的 **`workLoop -> c.lock`** 加锁顺序后，息屏唤醒彻底不再黑屏，敲一下键盘屏幕立刻亮起。

## 3. 解决 macOS 热重启黑屏

冷开机一切正常，但只要在 macOS 里点「重新启动」，机器就会卡死在纯黑屏——风扇还在转、键盘背光还亮，永远进不了开机 Logo。一开始我怀疑过 OpenCore 的 UEFI 运行时补丁，也怀疑过 eDP 面板时序。

与其盲猜，不如直接看内核代码。反汇编 `BootKernelExtensions.kc` 里的 `AppleACPIPlatformExpert::platformHaltRestart(1)` 后，一大半猜测瞬间被排除了：

> 在 macOS 里，`AppleACPIPlatformExpert::platformHaltRestart(1)` **只调用 `_AcpiReset()`**，压根不会回退去调用 UEFI 的 `gRT->ResetSystem()`。

也就是说，macOS 热重启的唯一出口就是 ACPI `FACP`（`FADT`）里定义的 Reset Register。进 `OpenShell.efi` 跑一遍 `acpiview -s FACP`，真凶立刻现形：InsydeH2O 原厂 `FACP` 把重启寄存器指到了 **`0xB2`**（传统 APM SMI 端口），macOS 切出内核后触发 SMM 中断直接把机器卡死了。

当场在 `OpenShell.efi` 里用 PCH 寄存器做了一次硬复位验证：

```text
Shell> acpiview -s FACP
# 原厂 Reset Register：I/O 0xB2（InsydeH2O SMI 复位）-> macOS 重启必卡死

Shell> mm 0cf9 0e -io
# PCH Reset Control Register 0xCF9 写入 0x0E（FULL_RST）-> 瞬间干净重启
```

在 OpenCore 里打补丁把 `FACP` 的 `0xB2` 改成 PCH **`0xCF9 / 0x0E`（`FULL_RST`）**，芯片组复位立刻打通；再配合 `WhateverXe` 里新增的 **eDP 面板电源时序器（PPS）启动上下电循环与关机停靠（shutdown park）**，确保 `NE160QDM-NX3` 每次复位后都回到干净的电气状态。从此在 macOS 里点「重新启动」再也没黑过屏。

## 4. 60 MB 锁定 DVMT 上跑通 900p+ 2× Retina HiDPI

这台机器的原厂 BIOS 把 DVMT Pre-Allocated 死锁在 **60 MB**，菜单里没有任何解锁选项。在 `2560×1600` 屏幕上，只要开 `1280×800` 以上的 2× Retina HiDPI（比如 `1440×900`，底层渲染帧缓冲是 `2880×1800`），轻则花屏，重则开机直接 Panic。

按老经验，大家通常会掏出 CH341A 编程器夹 BIOS 芯片硬改 DVMT。动烙铁之前，我先查了一遍驱动本身——结果发现 `60 MB` 根本不是真瓶颈，真正绊脚的是 `WhateverXe` 里的两个开机阶段 Bug（[WhateverXe#297](https://github.com/b00t0x/WhateverXe/issues/297)）：

1. **漏掉了第 7 处 `Display13FBMemory::inspect()` 调用点**：开机早期 `slot 0` 帧缓冲交接时，有一处漏网调用没有走 Display 13 的 stolen memory 补丁，直接撞在 60 MB 校验上；
2. **`WM_LINETIME（0x45270）` 算错了像素时钟**：水位线行时间寄存器吃进了 HiDPI 缩放后的时钟，而不是 `AppleIntelDisplayPath+0x118` 里保存的**未缩放基础 pipe dotclock**，导致显示 FIFO 欠载。

在 `WhateverXe` 里把这两个点一起修掉后，**完全不需要解锁 BIOS DVMT**，原厂 60 MB 配置下 `1440×900`、`1600×1000`、`1680×1050` 全部稳稳点亮。

## 5. 零闪屏原生 `2560×1600 @ 120 Hz` + `10 bpc` HiDPI

60 Hz 跑稳之后，我把目标定在了这块 `NE160QDM-NX3` 面板的满血规格：**原生 `2560×1600 @ 120 Hz` + `10 bpc` 色深 + 2× Retina HiDPI**（[WhateverXe#304](https://github.com/b00t0x/WhateverXe/issues/304)）。

第一步是喂给 macOS 一份干净的 256 字节自定义 EDID 覆盖文件（`DisplayVendorID-9e5/DisplayProductID-c5d`），把面板原生的 **`552.92 MHz` DTD #2** 120 Hz 时序和 `10 bpc` 描述明确写进去。

原生 `2560×1600 @ 120 Hz` 顺利点亮——但只要切到 `1440×900` HiDPI（`2880×1800` 缩放到 `2560×1600 @ 120 Hz`），屏幕立刻剧烈横纹闪烁、疯狂 FIFO underrun。

反汇编 Ice Lake 原版驱动里的 `AppleIntelScaler::isSupportedByScaler`，一眼就看到了原因：

> 原版驱动判断硬件管线缩放器（pipe scaler）能不能接管当前分辨率时，对比的是 **2× CDCLK（`1305.6 MHz`）**；而 Intel Display 13 硬件管线缩放器的真实上限严格是 **1× CDCLK（`652.8 MHz`）**。

把 `1440×900` 2× HiDPI @ 120 Hz 的账算一遍就明白了：

| 参数 | 数值 |
|---|---|
| HiDPI 虚拟渲染分辨率 | `2880 × 1800` |
| 物理面板目标时序 | `2560 × 1600 @ 120 Hz`（`552.92 MHz` 像素时钟） |
| 硬件管线缩放器所需时钟（`2880/2560 × 1800/1600 × 552.92 MHz`） | **`699.79 MHz`** |
| 原版驱动判断阈值（`2× CDCLK`） | `1305.6 MHz`（误判为 `true`！） |
| Display 13 真实硬件上限（`1× CDCLK`） | **`652.8 MHz`**（`699.79 > 652.8` -> 溢出闪屏！） |

因为 `isSupportedByScaler` 错误地返回了 `true`，macOS 把 `2880×1800 -> 2560×1600 @ 120 Hz` 交给了 Display 13 的硬件管线缩放器，直接撑爆 `652.8 MHz` CDCLK。

在 `WhateverXe` 里加上 `scalerFitsCDCLK()` 边界校验，把超过 `1× CDCLK` 的模式拒掉。硬件缩放器一说“接不了”，WindowServer 就会非常优雅地退回到 **Metal GPU 缩放**，同时底层依然以原生 `2560×1600 @ 120 Hz` + `10 bpc` 驱动屏幕。五档 2× Retina HiDPI（`1024×640`、`1280×800`、`1440×900`、`1600×1000`、`1680×1050`）全系 120 Hz，连续重启验证**零闪屏**。

## 6. 补齐最后两块硬件传感器拼图（`v1.3.1`）

显卡、声卡、Wi-Fi、蓝牙、原生 GPIO 触控板（上游已合并 [VoodooGPIO#23](https://github.com/VoodooI2C/VoodooGPIO/pull/23)）全通之后，日用里还剩两个碍眼的小尾巴：CPU 温度/功耗传感器一片空白，以及系统设置里对着一块健康电池天天报「**建议维修**」、循环次数显示 `65535`。

### CPU 传感器失踪：`Lilu` 跳表漏了 Raptor Lake-H `0xBA`

`SMCProcessor 1.3.8` 明明加载了，SMC 却只有 `88` 个键（`#KEY = 88`），一条 CPU 温度和功耗记录都没有。反汇编 `Lilu 1.7.2` 的 CPU 识别函数一看：Raptor Lake-H 的 CPUID **`model=0xBA`**（`i5-13500H`）压根不在 `Lilu` 的模型跳表里，`cpuGeneration` 被落成了 `0`（未知），`SMCProcessor` 启动探测时直接退出。

解法甚至不用改 kext：在 `boot-args` 里加上 **`lilucpu=17`** 显式指定 CPU 代数。重启后 `#KEY` 从 **`88` 涨到 `118`**，整整 **30 个** `TC*`（温度）、`PC*`（封装/核心功耗）、`VC*`（电压）键位全部上线——实测待机封装功耗约 `3.6 W`，插电满载睿频直冲 `4.7 GHz`。

### 电池误报「建议维修」：从 DSDT 里挖出隐藏的 EC `BTCC` 寄存器

电池警告的根因更有意思。反编译本机 `DSDT` 后，发现小米在 `BAT0._BIX`（扩展电池信息）里直接把 `CycleCount` 硬编码成了 **`0xFFFFFFFF`**（未知）。`SMCBatteryManager` 把这个 32 位值截断成 16 位的 `65535`，macOS 一看循环了六万多次，立马弹出「建议维修」。

但我顺手翻了翻同一份 `DSDT` 里的嵌入式控制器（`ERAM`）字段定义，惊喜地发现里面静静躺着一个**从未被引用的 16 位 `BTCC` 寄存器**——EC 固件其实一直在老老实实记录循环次数，只是 `_BIX` 没去读它。

于是写了一份 `SSDT-BATC.aml`：仅在 `If (_OSI ("Darwin"))` 下把 `_BIX` 重命名为 `XBIX`（完全不影响 Windows），先调原版 `XBIX`，再从 EC 读取 `BTCC` 填回 `CycleCount`，并加上 `>= 0xFFFF -> 0` 的兜底保护：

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

把 `SSDT-BATC.aml` 放进 OpenCore 重启后，「建议维修」警告瞬间消失，系统报告里准确显示出了电池的真实硬件循环次数：**`301` 次**。

## 几条值得留下的经验

- **先反汇编，再动手改。** 看一眼 `AppleACPIPlatformExpert::platformHaltRestart(1)`、`AppleIntelScaler::isSupportedByScaler` 和 `Lilu` 的 CPUID 跳表，往往能把几小时的盲目试错压缩成五分钟的精准定位。
- **硬件规格不会撒谎，但嫁接驱动的旧假设会。** `699.79 MHz > 652.8 MHz` 的 CDCLK 溢出不是屏幕或 EDID 的锅，而是 Ice Lake 的 `2× CDCLK` 假设跑在了 Display 13 的 `1× CDCLK` 硬件上。
- **别急着夹编程器改 BIOS。** 60 MB 锁定 DVMT 看着吓人，但把驱动里漏掉的 `slot 0` 校验和 `WM_LINETIME` 时钟修对之后，原厂 BIOS 照样能跑满 2× Retina HiDPI。
- **补丁要克制、可隔离、可上游。** 把 `WhateverXe` 的改动拆成五个独立的特性/修复分支，ACPI 补丁严格包在 `If (_OSI ("Darwin"))` 里，双系统 Windows 零污染，后续跟进上游版本也省心。

完整的 EFI 配置、SSDT 源码和 EDID 覆盖文件已经开源在 [Mou7s/RedmiBook-16-2024-Hackintosh-EFI](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI)，五合一 `WhateverXe 0.8.7` 源码补丁托管在 [Mou7s/WhateverXe](https://github.com/Mou7s/WhateverXe)。
