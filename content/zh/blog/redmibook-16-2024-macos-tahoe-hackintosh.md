---
title: 把 13 代 Iris Xe 轻薄本调成日用 macOS 26.7.3（Tahoe）：从内核反汇编到原生 120 Hz 10-bit HiDPI
description: 深度记录在小米 Redmi Book 16 2024（i5-13500H、Iris Xe 8086:A7A0、60 MB 锁定 DVMT）上打磨日用 macOS 26.7.3 的六次底层排障：屏蔽 CCS 根治 Metal 冻屏、修复 Display 13 息屏唤醒死锁、改写 FACP 解决热重启黑屏、突破 60 MB DVMT 与 120 Hz 缩放闪屏，以及补齐 CPU 和电池 SMC 传感器。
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

很长一段时间里，黑苹果圈的共识都很干脆：Intel 核显止步于 10 代 Ice Lake。苹果转向 Apple Silicon 之后，从来没发布过 11/12/13 代核显的 Mac，自然也不存在原生的 macOS Xe-LP / Display 13 驱动。

这个局面直到 [`WhateverXe`](https://github.com/b00t0x/WhateverXe) 出现才开始松动——它通过运行时修补，让 11–13 代 Intel Iris Xe 核显跑上了真正的 Metal 2 硬件加速，不再只能靠 VESA 无加速硬扛。

于是我决定拿手头这台 **小米 Redmi Book 16 2024（`TM2305`）** 挑战一下 **macOS 26.7.3（Tahoe）** + OpenCore `1.0.8`。单看纸面规格，它几乎集齐了所有“地狱难度”标签：`i5-13500H` 4P+8E 大小核、Intel Iris Xe `8086:A7A0` 核显、**BIOS 物理锁死 60 MB DVMT**（且没有隐藏高级菜单）、一套极其讨厌 macOS 热重启的 InsydeH2O 固件，以及一块素质极好的 `NE160QDM-NX3` `2560×1600` **120 Hz 10-bit** eDP 屏幕。

其实点亮进桌面并不算难，真正折磨人的是把它打磨成一台**安静、稳定、能当主力机天天用**的系统：开 VS Code 和 Chrome 不冻屏、息屏唤醒不黑屏、点 macOS「重新启动」能老老实实回来、不用拆机刷 BIOS 就能开满原生 `2560×1600 @ 120 Hz` 10-bit Retina HiDPI，并且 CPU 温度功耗和电池循环次数全都是真实硬件读数。

为此我先后啃下了六块硬骨头，从内核缓存反汇编、Display 13 硬件寄存器、EDID 时序公式一路追到 DSDT 和 EC 偏移。最终所有成果都整理发布在 [RedmiBook-16-2024-Hackintosh-EFI（`v1.3.1`）](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) 和五合一补丁仓库 [`Mou7s/WhateverXe`](https://github.com/Mou7s/WhateverXe)（基于 `WhateverXe 0.8.7`）。这篇文章把这六次排障的来龙去脉、底层原理和最终解法完整展开讲清楚。

## 硬件底子与前置心智模型

| 硬件 | 型号与规格 | 在 macOS 下的难点 |
|---|---|---|
| 整机 | 小米 Redmi Book 16 2024（`TM2305`） | InsydeH2O UEFI，无隐藏高级 BIOS 菜单 |
| 处理器 | Intel Core i5-13500H（Raptor Lake-H，`model=0xBA`） | 4P + 8E 混合架构，仅支持 S0ix（无传统 S3） |
| 核显 | Intel Iris Xe（`8086:A7A0`，80 EU，Display 13） | 无原生驱动；BIOS DVMT 物理锁死 **60 MB** |
| 屏幕 | `NE160QDM-NX3` 16" eDP（`2560×1600`） | 120 Hz、10 bpc，Display 13 CDCLK 上限 `652.8 MHz` |
| 系统与引导 | macOS 26.7.3（Tahoe）· OpenCore `1.0.8` | 自编译五合一 `WhateverXe 0.8.7` + `AMFIAnchor 0.1.2` |

在看下面六个 Bug 之前，先建立一个关键背景：`WhateverXe` 并不是一套从零重写的核显驱动，而是把苹果原有的 10/11 代核显驱动栈（`AppleIntelTGLGraphicsFramebuffer` 加上由 `AMFIAnchor` 注入信任链的 Metal 用户态组件）在内存里动态打补丁，嫁接到 12/13 代 Xe-LP 硬件上。只要新硬件和旧驱动的假设有一点对不上——多出一个计算引擎、硬件时钟上限变窄、水位线寄存器算法变了——就会冒出非常隐蔽但又极具规律的底层故障。

---

## 1. 根治 Electron / Metal Compute 冻屏（`-wex-noccs`）

### 现象
核显加速刚点亮时，桌面动画丝般顺滑——但撑不过五分钟。只要打开 VS Code、Chrome 或者任意现代 Electron 应用，鼠标就会突然顿住，WindowServer 卡死 5–10 秒，随后系统吐出一堆 `.gpuRestart` 崩溃报告，严重时整条显示管线直接僵死，只能长按电源键强关。

### 底层发生了什么
现代 Chromium 和 Electron 在 macOS 上默认走 **Skia Graphite + Metal** 后端，除了常规的 3D 渲染管线外，还会大量下发 **Metal Compute（通用计算着色器）** 任务。

在 Intel Gen12 / Xe-LP（Tiger Lake / Alder Lake / Raptor Lake）硬件上，GPU 的命令流引擎被拆成了两路：
- **RCS（Render Command Streamer）**：负责传统的 3D 渲染与界面合成；
- **CCS（Compute Command Streamer）**：Xe-LP 新增的独立计算命令流引擎，专门承接通用计算任务。

但在 `WhateverXe` 嫁接过来的旧版苹果驱动栈里，Metal Compute 任务一旦被路由到 CCS 引擎上，就会撞进未适配的提交与同步路径，直接触发 GPU Hang 恢复机制——于是每次 Electron 窗口重绘都在反复制造 `.gpuRestart`。

### 解法与结果
这个问题对应上游 [WhateverXe#200](https://github.com/b00t0x/WhateverXe/issues/200)。我在 `WhateverXe` 里新增了一个可选启动参数 `-wex-noccs`（分支 `feat/wex-noccs`），在 TGL/ADL/RPL 初始化阶段把 CCS 引擎能力位屏蔽掉，让计算队列彻底避开这条不稳定的路径。

加上 `-wex-noccs` 后（IORegistry 中可看到 `TGLNoCCSReady = Yes`）：
- Electron、Chrome 和 WindowServer 合成再也没有冻过屏，连续高强度日用 **`0` 次 `.gpuRestart`**；
- 功耗完全没受影响，核显空闲 **RC6 驻留率依然高达 `99.7%`**，Metal 2 加速完整保留。

---

## 2. 修掉息屏唤醒死锁

### 为什么息屏唤醒在这台机器上格外重要
和绝大多数 13 代轻薄本一样，Redmi Book 16 2024 在固件里彻底砍掉了传统的 ACPI **S3** 深度睡眠，只留了 Windows 的 **S0ix（Modern Standby）**，而 x86_64 macOS 并不支持 S0ix。

因此黑苹果下最稳妥的电源策略是：关闭系统睡眠（`disablesleep 1`、`sleep 0`、`hibernatemode 0`、`powernap 0`、`proximitywake 0`、`tcpkeepalive 0`、`womp 0`，顺带根治每 5 分钟一次的 `RTC XDCI/Maintenance` 暗唤醒循环），平时靠**显示器休眠**（电池 5 分钟、插电 10 分钟）来熄灭背光省电。

但原版驱动下，屏幕熄灭后再敲键盘唤醒，经常直接死在黑屏状态。

### 抓出两处并发死锁
顺着 Display 13 的唤醒路径一路排查（[WhateverXe#252](https://github.com/b00t0x/WhateverXe/issues/252)），抓出了两个非常典型的并发 Bug：

1. **`workLoop` gate 获取不够健壮**：息屏唤醒触发显示电源状态切换时，如果恰好与 WindowServer 或中断处理访问帧缓冲撞车，获取 IOKit `workLoop` gate 失败后缺少可靠的退避重试；
2. **AB-BA 锁顺序反转**：正常路径是先拿 `workLoop` gate 再拿 `c.lock`，而唤醒重建路径里反过来先持有了 `c.lock` 再尝试进入 `workLoop`。一旦并发撞上，两个线程互相死等。

### 解法与结果
在 `fix/display13-wake-gate` 中，我补强了 `workLoop` gate 的重试逻辑，并把唤醒全链路的加锁顺序严格统一为 **`workLoop -> c.lock`**。反复实测多次息屏（包括超过 39 秒的彻底断电熄屏），现在敲任意按键都能干脆利落地瞬间亮屏。

---

## 3. 解决 macOS 热重启黑屏

### 诡异的现象
冷开机百发百中，但只要在 macOS 菜单里点「重新启动」，机器就会卡死在纯黑屏——风扇还在转、键盘背光亮着，永远到不了小米开机 Logo。

搜黑苹果热重启黑屏，社区里流传着十几种玄学配方：开 `FadtEnableReset`、改 `SetupVirtualMap`、怀疑 `itlwm` 网卡卸载卡死、怀疑 eDP 屏幕没断电。我一开始也试过 `FadtEnableReset = true` 和同系机型的 `FACP` 补丁，全部无效。

### 直接反汇编内核，终结盲猜
与其继续猜，不如直接看 macOS 重启时到底执行了什么指令。我把 `BootKernelExtensions.kc` 拖出来反汇编，直接定位到 `AppleACPIPlatformExpert::platformHaltRestart(1)`，五分钟就推翻了一大半猜测：

> 在 x86_64 macOS 上，`AppleACPIPlatformExpert::platformHaltRestart(1)` **只调用 `_AcpiReset()`**；如果复位没生效，它会在原地执行 `jmp .` 无限死循环，**绝对不会回退去调用 UEFI 的 `gRT->ResetSystem()`**。

换句话说，ACPI `FACP`（`FADT`）表里写的那个 Reset Register，就是 macOS 复位芯片组的唯一出口。

接着我切进 `OpenShell.efi`，直接读取原厂 `FACP` 表并现场验证芯片组复位：

```text
Shell> acpiview -s FACP
# 小米 InsydeH2O 原厂 Reset Register：
#   AddressSpace = SystemIO (0x01)，Address = 0x00000000000000B2，ResetValue = 0xFB
#   （传统 APM SMI 端口 0xB2 -> 触发 SMM 中断，macOS 环境下必卡死）

Shell> mm 0cf9 0e -w 1 -io -n
# 直接向 Intel PCH 复位控制寄存器 0xCF9 写入 0x0E（FULL_RST）
# -> 机器瞬间干净地完成全芯片组冷复位！
```

真相大白：InsydeH2O 原厂 `FACP` 让操作系统往 `0xB2` 发软件 SMI 中断来重启，这套逻辑在 Windows 的 ACPI 状态机下没问题，但 macOS 切出内核后一碰就死在 SMM 里；而直接往标准 Intel PCH 复位端口 **`0xCF9`** 写 **`0x0E`（`FULL_RST`）** 就能干脆利落地重启整机。

### 双管齐下的修复
1. **OpenCore `FACP` 补丁**：把 `FACP` 里 13 字节的 Reset Register 结构（`0xB2 / 0xFB` 或 `0x0E`）精准替换为 PCH **`0xCF9 / 0x0E`**（`01 08 00 01 F9 0C 00 00 00 00 00 00 0E`），同时配合 `Booter -> Quirks -> SetupVirtualMap = true`。
2. **eDP 面板电源时序器（PPS）保护**：芯片组能复位了，但如果 eDP 屏幕还停在半初始化的电气状态，热重启回来依然可能黑屏。于是我在 `fix/display13-edp-warm-reboot` 中给 `WhateverXe` 补上了开机一次性 PPS 上下电循环和关机 PPS 停靠（shutdown park）。

两步合体之后，在 macOS 里点「重新启动」每次都能稳稳穿过 POST 回到桌面。

---

## 4. 不刷 BIOS：在 60 MB 锁定 DVMT 上跑通 900p+ 2× Retina HiDPI

### 看起来“无解”的 60 MB 墙
这台机器的原厂 BIOS 把 **DVMT Pre-Allocated**（预分配显存）死锁在 **60 MB**，刚好比黑苹果教程常说的 64 MB 门槛少了 4 MB。

为什么 HiDPI 会撞上 DVMT？因为在这块 `2560×1600` 的屏幕上，当你选择 `1440×900` 2× Retina HiDPI 时，macOS 底层实际上会先渲染一张 **`2880×1800`** 的虚拟帧缓冲，再缩放到 `2560×1600` 输出。原版 `WhateverXe` 下，`1280×800` HiDPI（`2560×1600` 帧缓冲）能进桌面，但只要切到 `1440×900`（`2880×1800`），重启就狂报 283/283 次 `IOAccelDisplayPipe` 失败，直接黑屏。

传统黑苹果的解法很粗暴：*买个 CH341A 编程器夹主板 BIOS 芯片，读固件、解锁 `SaSetup`、把 DVMT 刷成 64 MB 或 128 MB。*

### 为什么根本不用动编程器
动烙铁之前，我先看了一眼加速状态下 WindowServer 实际是怎么分配显存的。`IORegistry` 显示，WindowServer 在普通系统内存里已经顺利分配了 **`88.281 MiB`** 的 `IGAccelSysMemory`——这说明 **60 MB 并不是加速后 2× Retina 帧缓冲的物理死胡同**，问题出在开机早期显示管线初始化的软件 Bug 上。

沿着上游 [WhateverXe#297](https://github.com/b00t0x/WhateverXe/issues/297) 继续深挖，在 `fix/display13-hidpi-wm` 里揪出了 **两个原生的开机阶段 Bug**：

1. **漏掉了第 7 处 `Display13FBMemory::inspect()` 调用点**：`WhateverXe` 原本已经修补了 6 处 Display 13 帧缓冲内存关联调用，但唯独漏掉了 `Display13FBMemory::inspect()` 里的第 7 处。开机早期 `slot 0` 帧缓冲交接时刚好走到这里，一头撞在 60 MB 校验上。
2. **`WM_LINETIME（0x45270）` 算错了像素时钟**：`WM_LINETIME` 是 Intel 显示引擎用来衡量“扫描一行像素需要多久”的水位线寄存器，决定了显示 FIFO 的供水节奏。在 HiDPI 缩放模式下，驱动错误地把**缩放后的虚拟模式时钟**塞进了 `pipeLineTime()`，而不是 `AppleIntelDisplayPath+0x118` 里保存的**未缩放基础 pipe dotclock**（导致 `Status::Readback` 校验失败：期望 `0x3f`，实测 `0x4f`）。参照 Intel PRM 手册和 Linux `i915` 驱动改为未缩放基础时钟后，水位线立刻恢复正常。

把这两个软件 Bug 修掉之后，**原厂 60 MB BIOS 一字未动**，`1440×900`、`1600×1000`、`1680×1050` 2× Retina HiDPI 全部丝滑开机点亮。

---

## 5. 零闪屏原生 `2560×1600 @ 120 Hz` + `10 bpc` HiDPI

60 Hz HiDPI 跑通之后，自然不甘心浪费这块 `NE160QDM-NX3` 面板的满血参数：**原生 `2560×1600 @ 120 Hz` + `10 bpc` 色深 + 2× Retina HiDPI**。让这三个特性同时稳定工作且零闪屏，是整轮折腾里最有成就感的一关（[WhateverXe#304](https://github.com/b00t0x/WhateverXe/issues/304)）。

### 第一步：定制 256 字节 EDID 覆盖文件
macOS 默认解析这块屏幕的 EDID 时，既没完整放出 120 Hz，也没带齐 5 档 Retina HiDPI。我手工构造了一份 256 字节的 `DisplayVendorID-9e5/DisplayProductID-c5d`：
- **DTD #1**：原生 `2560×1600 @ 60 Hz`
- **DTD #2**：原厂 `2560×1600 @ 120 Hz`（`552.92 MHz` 像素时钟，原厂 `H- V-` 极性 `0x18`），`0xFD` `MaxPClk = 560 MHz`
- **Byte 20 = `0xb5`**：声明原生 **10 bpc** 数字色深
- **Apple `IOGFlags = 4`** + 5 档原生 Retina HiDPI（`1024×640` 到 `1680×1050`）

### 第二步：一条决定性的闪屏线索
装上 EDID 重启后，出现了一个极其耐人寻味的对照现象：
- **`1280×800 @ 120 Hz` HiDPI**（`2560×1600` -> `2560×1600`，**1:1 无需缩放**）：**稳如磐石，丝毫不闪**；
- **`1440×900 @ 120 Hz` HiDPI**（`2880×1800` -> `2560×1600`，**需要下采样缩放**）：**瞬间剧烈横纹闪烁、疯狂 FIFO underrun**。

同一块屏、同一个 `552.92 MHz` 120 Hz 时序、同一个 `10 bpc` 色深，唯一变量就是 macOS 有没有调用显示管线的**硬件缩放器（pipe scaler）**去把 `2880×1800` 压成 `2560×1600`。

### 第三步：反汇编 `AppleIntelScaler::isSupportedByScaler`
在 macOS 的 Retina 缩放机制里，当虚拟帧缓冲大于物理分辨率时，WindowServer 会先问显卡驱动的 `AppleIntelScaler::isSupportedByScaler`：“硬件管线缩放器扛得住吗？”如果驱动回答 `true`，就交给显示硬件实时缩放；如果回答 `false`，WindowServer 就会无缝改用 **Metal GPU** 在显存里缩好图，再把原生 `2560×1600` 喂给屏幕。

把原版驱动里的 `AppleIntelScaler::isSupportedByScaler`（`0x669b9`）反汇编出来，问题一眼见底：

> 原版 Ice Lake 驱动判断管线缩放器带宽时，对比的是 **2× CDCLK（`1305.6 MHz`）**；但在 Intel **Display 13** 硬件上，管线缩放器的真实下采样带宽上限严格是 **1× CDCLK（`652.8 MHz`）**。

把 `1440×900` 2× Retina HiDPI @ 120 Hz 的账一算，数字精确得令人发指：

| 参数 | 数值 |
|---|---|
| HiDPI 虚拟帧缓冲 | `2880 × 1800` |
| 物理面板原生时序 | `2560 × 1600 @ 120 Hz`（`552.92 MHz` 像素时钟） |
| 管线缩放器所需时钟（`2880/2560 × 1800/1600 × 552.92 MHz`） | **`699.79 MHz`** |
| 原版驱动判断阈值（`2× CDCLK`） | `1305.6 MHz`（误判为 `true`！） |
| Display 13 真实硬件上限（`1× CDCLK`） | **`652.8 MHz`**（`699.79 > 652.8` -> 硬件直接溢出！） |

`699.79 MHz` 实打实超出了 Display 13 `652.8 MHz` 上限整整 `47 MHz`，但原版驱动还以为自己有 `1305.6 MHz` 的余量，自信地把任务丢给了硬件缩放器，结果每一帧都在欠载闪屏。

### 解法与结果
在 `fix/display13-scaler-cdclk` 中，我在 `wrapDSIScalerSupport` 里加入了 `Display13WM::scalerFitsCDCLK()` 边界校验：只要缩放所需时钟超过 `1× CDCLK`，就果断返回 `false`。硬件缩放器一退让，WindowServer 立刻优雅地接管 **Metal GPU 缩放**，底层依然以原生 `2560×1600 @ 120 Hz`（`552.92 MHz < 652.8 MHz`）+ `10 bpc` 驱动面板。

重启实测：`Resolution: 2880 x 1800`、`UI Looks like: 1440 x 900 @ 120.00Hz`、`IOFBCurrentPixelClock = 552,920,000`、`TGLPanelDepthLast = 10 bpc`，五档 HiDPI 全系 120 Hz，**零闪屏、零报错**。

---

## 6. 补齐最后两块硬件传感器拼图（`v1.3.1`）

当核显、原生亮度调节（`SSDT-PNLF.aml`）、声卡（`ALC256` + `SimpleHDA`）、Wi-Fi/蓝牙、NVMe 电源管理（`NVMeFix`）和 Goodix `GXT7863` 原生 GPIO 触控板全部就位后，系统里还剩两个强迫症忍不了的小尾巴。

### CPU 温度与功耗传感器全空：`Lilu` 跳表漏了 `0xBA`
`kmutil` 显示 `SMCProcessor 1.3.8` 明明已经加载，但直接打开 `AppleSMC` 枚举全部键位，总数只有 **`88` 个**（`#KEY = 88`），`TC*` / `PC*` / `VC*` 全军覆没（`kSMCKeyNotFound`），`ioreg -rc SMCProcessor` 也是空的。

原因非常隐蔽：虽然 OpenCore 的 `Cpuid1Data` 把 `sysctl machdep.cpu.model` 伪装成了 `165`（`0xA5`，Comet Lake），但反汇编 `Lilu 1.7.2`（`0x877d`）发现，**`Lilu` 会直接执行硬件 `cpuid` 指令**，读到 `i5-13500H` 真实的芯片 ID `0x000b06a2`（**`model=0xBA`**，移动版 Raptor Lake-P/H）。

而在 `Lilu 1.7.2` 的 CPU 模型跳表（`0x9648`）里，桌面版 Raptor Lake-S（`0xB7` / `0xBF`）正确映射到了 `17`（`CpuGeneration::RaptorLake`），**却唯独漏掉了移动版 `0xBA`**。结果 `cpuGeneration` 掉进了 `default:`（`0` / `Unknown`），`SMCProcessor::start()` 一看 `<= 0`，打印一句 `"failed to find a compatible processor"` 就直接返回 `false` 自我释放了。

解法干净到不需要改任何 kext：在 `boot-args` 里加上 **`lilucpu=17`** 显式覆盖 CPU 代数（提前反汇编确认了 EFI 里其他 kext 均不受影响）。重启后：
- `SMCProcessor 1.3.8` 立刻激活，`#KEY` 从 **`88` 涨到 `118`**；
- 整整 **30 个** `TC*`（封装与各核心温度）、`PC*`（封装/核心/核显 RAPL 功耗）和 `VC*`（核心电压）传感器全部上线——实测待机封装功耗约 `3.6 W`，核心电压 `0.96 V`，插电睿频直冲 `4.7 GHz`。

### 电池 `CycleCount = 65535` 与隐藏的 EC `BTCC` 寄存器（`SSDT-BATC.aml`）
另一个碍眼的问题是：系统报告里的电池循环次数赫然写着 **`65535`**，状态栏还挂着「**建议维修**」。

macOS 触发「建议维修」的逻辑是二选一：要么电池满充容量低于设计容量的 `80%`，要么循环次数超过设计上限（`MacBookPro16,2` 是 `1000` 次）。哪怕一块刚出厂的 100% 新电池，只要循环次数被报成 `65535`，用这份公开 EFI 的人就会被误报「建议维修」。

反编译本机 `DSDT` 并对照 `SMCBatteryManager 1.3.8` 的汇编，把整条链路摸得一清二楚：
1. 在 `\_SB.PC00.LPCB.H_EC.BAT0._BIX` 里，小米原厂固件把 `BPK1[0x08]`（循环次数）初始化成了 **`0xFFFFFFFF`**（ACPI 未知占位符），然后**从未给它赋过值**；
2. `SMCBatteryManager 1.3.8` 读取 `_BIX[8]` 时没有过滤 `0xFFFFFFFF`，在 `B0CT` 和 `SMCSMBusController` 里直接用 `movzwl` 截断成 16 位无符号整数——`0xFFFFFFFF` 就这么变成了 **`0xFFFF`（`65535`）**；
3. **意外惊喜**：顺手翻看同一份 `DSDT` 里 `H_EC` 的内存映射区 `ERAM`（`0xFE0B0300`），偏移 `0x95..0x96` 处居然静静躺着一个 **16 位 `BTCC`（Battery Cycle Count）寄存器**——EC 固件一直在老老实实计数，只是小米的 `_BIX` 忘了去读它！

检查确认 `_BIX`（`5F 42 49 58 08`）在整个 `DSDT` 和 25 张 `SSDT` 中**全局唯一出现 1 次**后，我用 OpenCore 把 `BAT0._BIX` 重命名为 `XBIX`（`Count: 1`），并写了 `SSDT-BATC.aml` 包在 `If (_OSI ("Darwin"))` 里（完全不碰 Windows/Linux）：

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

重启验证，`CycleCount` 立刻从 `65535` 变成了我这块电池的**真实硬件循环次数：`301` 次**，且 0 条 ACPI 报错。（我自己这块循环 301 次的老电池实测满充容量是 `3364 / 4663 mAh ≈ 72.1%`，所以本机依然会按真实容量衰减提示「建议维修」；但任何用这份公开 EFI、电池健康度 `>= 80%` 的机器，现在都会准确显示真实循环次数与「**正常 / Normal**」。）

---

## 坦诚的日用现状清单

如果你也打算在同款机型上折腾，以下是 `v1.3.1` 实打实的现状：

- **完全可用**：Intel Iris Xe Metal 2 加速（`0` 次 `.gpuRestart`）、原厂 60 MB DVMT 原生 `2560×1600 @ 120 Hz` + `10 bpc` + 5 档 Retina HiDPI、原生亮度调节（`SSDT-PNLF`）、息屏唤醒、macOS 热重启、`ALC256` 扬声器与内置麦（`SimpleHDA`）、定制 USB（`USBToolBox` + `UTBMap`）、摄像头、Intel AX211 Wi-Fi（`itlwm` + `HeliPort`）与蓝牙、Goodix `GXT7863` GPIO 触控板（小贴士：机械微动 ClickPad 建议在触控板设置里关闭「用力点按」以防吞点击）、NVMe APST（`NVMeFix`）、完整 CPU 与电池 SMC 传感器。
- **平台固有局限（非 Bug）**：不支持 S0ix 深度休眠（配合 `sleep 0` 使用息屏唤醒）、`itlwm` 下无隔空投送/接力、FPC 指纹模块无 macOS 驱动、Safari 不支持硬件 Widevine L1 DRM（Chrome/Firefox 软解正常）。

## 几条值得留下的经验

- **先反汇编，再动手改。** 看一眼 `AppleACPIPlatformExpert::platformHaltRestart(1)`、`AppleIntelScaler::isSupportedByScaler`、`Lilu` 的 CPUID 跳表和 `SMCBatteryManager` 的 `movzwl`，往往能把几小时的盲目试错压缩成五分钟的精准定位。
- **硬件规格不会撒谎，但嫁接驱动的旧假设会。** `699.79 MHz > 652.8 MHz` 的 120 Hz 闪屏不是屏幕或 EDID 的锅，而是 Ice Lake 的 `2× CDCLK` 假设跑在了 Display 13 的 `1× CDCLK` 硬件上。
- **别急着夹编程器刷 BIOS。** 60 MB 锁定 DVMT 看着吓人，但把驱动里漏掉的 `slot 0` 调用点和 `WM_LINETIME` 时钟修对之后，原厂 BIOS 照样能跑满 2× Retina HiDPI。
- **补丁要克制、可回滚、双系统无污染。** 把 `WhateverXe` 的改动拆成五个独立分支、ACPI 补丁严格包在 `If (_OSI ("Darwin"))` 里，既不伤 Windows，也方便后续跟进上游。

完整的 EFI 配置、`SSDT-BATC.aml`、`SSDT-PNLF.aml` 和 120 Hz 10-bit EDID 覆盖文件已经开源在 [Mou7s/RedmiBook-16-2024-Hackintosh-EFI](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI)（`v1.3.1`），五合一 `WhateverXe 0.8.7` 补丁源码托管在 [Mou7s/WhateverXe](https://github.com/Mou7s/WhateverXe)。
