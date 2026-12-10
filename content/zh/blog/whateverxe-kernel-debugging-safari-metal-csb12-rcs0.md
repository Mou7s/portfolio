---
title: 深入 WhateverXe 内核排障（二）：修复 Safari 零 Metal 加速、GPU 复位卡顿与 2200 万分之一的 CSB12 死机
description: 小米 Redmi Book 16 2024（i5-13500H、Intel Iris Xe 8086:A7A0）在 macOS 26.7.3 日用阶段挖出的四个底层驱动 Bug：补齐 2 字节沙盒白名单恢复 Safari Metal 加速、反汇编揭开切分辨率治好 GPU 复位卡顿的真相、修补 2200 万分之一触发的 CSB12-intake 内核 Panic，以及补齐 Wa_14010919138 与挂起采样链路。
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

在[上一篇文章](/zh/blog/redmibook-16-2024-macos-tahoe-hackintosh)里，我把小米 Redmi Book 16 2024（`i5-13500H`、Intel Iris Xe `8086:A7A0`、BIOS 锁死 60 MB DVMT）调到了能在 macOS 26.7.3（Tahoe）下跑原生 `2560×1600 @ 120 Hz` 10-bit HiDPI、正常息屏唤醒、热重启不黑屏，以及完整 CPU 和电池传感器读数。

但真正把它当主力机天天高强度用起来之后，又冒出了三个非常典型、只有在长时间日用里才会浮现的底层问题：
1. **Safari 网页动画明显发涩**，明明屏幕跑着 120 Hz，滑动和动画却像没有硬件加速；
2. **偶尔触发一次 `Signature 803` GPU 复位后，系统日志里一片风平浪静，但桌面却一直卡顿**，必须在系统设置里把分辨率切走再切回来才瞬间恢复丝滑；
3. **一天内连续死机重启了两次**，每次都在连续跑了大约 10 小时后直接炸出完全一模一样的 `WhateverXe igfx: @ r113 CSB12-intake e=0 error=4` 内核 Panic。

与其靠临时手段凑合，我索性继续对着 `AppleIntelTGLGraphics` 反汇编、系统统一日志、`.gpuRestart` 和 `.panic` 报告把这四个驱动层问题一次性根治掉。所有改动现已合入 [RedmiBook-16-2024-Hackintosh-EFI（`v1.3.2`）](https://github.com/Mou7s/RedmiBook-16-2024-Hackintosh-EFI) 与我的 [`WhateverXe`](https://github.com/Mou7s/WhateverXe) 分支。下面把每次排障的实锤证据和底层修复完整记录下来。

---

## 1. 两个字母引发的惨案：Safari 为什么完全没有 Metal 加速

### 现象与实锤
虽然 WindowServer、Electron 和硬件视频解码都工作正常，但查一下正在运行的 `com.apple.WebKit.GPU` 进程，真相立刻浮出水面：
- `lsof` 显示 `com.apple.WebKit.GPU` 加载了硬解组件（`AppleIntelTGLGraphicsVADriver`、`TGLVA`、`P`），**却完全没有映射 `AppleIntelTGLGraphicsMTLDriver`**；
- `ioreg -l -r -c IOAccelerator` 里，`com.apple.WebKit.GPU` 持有的 `IGAccelDevice ("API" = "Metal")` 数量是 **`0`**。

拉出系统统一日志，在 `com.apple.WebKit.GPU` 启动的瞬间直接抓到了现行：

```text
Sandbox: com.apple.WebKit.GPU(741) deny(1) file-map-executable
  /Library/GPUBundles/AppleIntelTGLGraphicsMTLDriver.bundle/Contents/MacOS/CS
Error loading AppleIntelTGLGraphicsMTLDriver:
  Library not loaded: @loader_path/CS (file system sandbox blocked mmap())
```

用 `otool -L` 查 `AppleIntelTGLGraphicsMTLDriver` 的依赖链，发现它直接链接了 `@loader_path/CS` 和 `@loader_path/impostor.dylib`（后者又链接 `@loader_path/descriptor.dylib`）。

由于 `WhateverXe` 把用户态驱动装在 `/Library/GPUBundles/` 下，macOS 对 `com.apple.WebKit.GPU` 施加了极严格的沙盒策略，必须由 `WhateverXe` 在内核层白名单放行可执行 `mmap()`。翻开 `WhateverXe/kern_xe_data_policy.hpp`，`Client::WebKitGPU` 白名单里放行了：
- `AppleIntelTGLGraphicsMTLDriver`
- `descriptor.dylib`
- `impostor.dylib`
- `libigdmd.dylib`

偏偏漏掉了只有两个字母的 **`"CS"`**！就因为这一个漏网之鱼，`dlopen(AppleIntelTGLGraphicsMTLDriver)` 直接失败，导致 Safari 的 Canvas 2D、WebGL、WebGPU 和 GPU 合成全部静默退化到了 CPU 软件路径。

### 修复与验收
1. 在 `WhateverXe/kern_xe_data_policy.hpp` 中为 `Client::WebKitGPU` 补上 `!strcmp(path, "CS")`；
2. 顺手扩展了 `tests/xe_data_access.py`，让依赖检查同时遍历 `VADriver` 与 `MTLDriver` 的全部 `LC_LOAD*_DYLIB`，防止今后新增依赖再次回归；
3. 在 **Safari → 设置 → 功能标志** 中取消勾选 **Prefer Page Rendering Updates near 60fps** 并重启 Safari，解除 120 Hz 屏幕下的默认 60 帧锁。

换上新版 kext 重启后，两个 `com.apple.WebKit.GPU` 进程都干净加载了 `AppleIntelTGLGraphicsMTLDriver`、`impostor.dylib`、`descriptor.dylib` 与 `CS`，`IOAccelerator` 中立刻出现了 `"API" = "Metal"` 客户端，Safari 动画瞬间丝滑。

---

## 2. 切分辨率就能治好 GPU 复位卡顿？反汇编揭开真相

### 现象
当 Electron 的 GPU 进程偶尔触发一次 `RCS0` `PIPE_CONTROL` 挂起（`Signature: 803`）后，`WhateverXe` 的 `TGLRecovery::resetAndResume` 在 `203 µs` 内就完成了硬件复位，`WindowServer` 也恢复了响应。接下来的 25 秒里系统日志没有任何报错，但整个桌面持续掉帧发卡；只要把分辨率切一下（`2880×1800 → 2560×1600 → 2880×1800`），流畅度立刻满血回归。

### 切分辨率到底干了什么
单看帧缓冲日志会以为只是轻量操作：`FB0: Partial modeset by updating scaler`（底层 pipe 时序甚至没离开 `2560×1600 @ 120 Hz`）。但统一日志里藏着一个关键细节：第一次切换时 `IOAccelDisplayPipe::display_change_handler(event = 1)` 耗时高达 **475 ms**，两秒后切回却只需 **205 ms**。

反汇编 `IOAcceleratorFamily2` 与 `AppleIntelTGLGraphics` 之后，谜底彻底解开——`display_change_handler(event = 1 / 2)` 背后实际上触发了整套引擎启停：
- `event = 1` → `IGAccelDisplayMachine::displayModeWillChange()` → **`IntelAccelerator::stopGraphicsEngine()`**
- `event = 2` → `IGAccelDisplayMachine::displayModeDidChange()` → **`IntelAccelerator::startGraphicsEngine()`**

把 `TGLRecovery::resetAndResume` + `resetGraphicsEngine` 与完整的 `stop/startGraphicsEngine` 逐项对比，直接定位出 **3 个实锤的 RCS0 复位遗留缺陷**：

1. **RCS0 跳过了复位后的有界 stamp 校验**：`kern_tgl_recovery.hpp` 原先只对 `BCS`（`engine == 2`）做单次有界 stamp 等待，跳过了 `RCS0`（`engine == 0`），导致 `203 µs` 提前返回时既没确认 RCS0 能跑通一条复位后指令，也没清零 `affected->0x17C`；
2. **8 秒挂起时长残留在调度器限流统计里**：`IGHardwareCommandStreamer5::processGPUReset()` 从未清零 `IGHwCsStatsTracker::LastContextRunTimeNS[0..3]`（`*(uint8_t**)(streamer + 0x70) + 0x658`）。一次长达 8 秒的挂起残留在统计器里，每次 `evalWaitQueue` 都会触发 `IGScheduler5::verifyThrottling` 持续限流；
3. **`FF_MODE2`（`0x6604`）被硬件复位清空**：`0x6604`（`0xE0040000`）并不在原生驱动的 `_rcsResetRegisters` 恢复表里，RCS0 执行 `GDRST` 复位后会被清回 `0`，直到 `startGraphicsEngine()` 重新运行才会写回。

### 修复
- 修改 `WhateverXe/kern_tgl_recovery.hpp`：将单次有界 stamp 校验扩展到 `(result.engine == 0 || result.engine == 2)`，并在 `!timedOut && result.engine == 0` 时清零 `affected->0x17C = 0`（严格保持单次无重试契约，避免在 IOAccel 锁下死锁）。
- 修改 `WhateverXe/kern_xe.cpp`（`XE::wrapTGLCSBReset`，此时 `resetGraphicsEngine` 正持有 `SafeForceWake`）：针对 `engine == 0` 补写 `0x6604 = 0xE0040000U`，并清零 `LastContextRunTimeNS[0..3]`（`stats + 0x658` 处 32 字节）。

---

## 3. 2200 万分之一的死机：`CSB12-intake error=4` 内核 Panic

### 现象
同一天里两次莫名重启，两次 Panic 日志的签名竟然一字不差，而且都发生在处理完约 **2200 万次** CSB 事件之后：

```text
panic(cpu 0): WhateverXe igfx: @ r113 CSB12-intake e=0 error=4
  Panic #1 (consumed=22,118,409): head=1->4 sampledTail=4 raw=00038000_00038000
  Panic #2 (consumed=22,774,584): head=11->2 sampledTail=2 raw=00050000_00050000
```

### 解码硬件 CSB MMIO 环形缓冲
把两次 Panic 日志里抓出来的全部 12 个 MMIO CSB 槽位解码后，发现了令人头皮发麻的巧合——两次崩溃前的 4 步硬件状态转移**完全一致**：

| 步骤 | 死机 #1（Context `7`） | 死机 #2（Context `10`） | 含义 |
|---|---|---|---|
| 1 | `5:0 -> 7:0`（`nq=0, det=0`） | `5:0 -> 10:0`（`nq=0, det=0`） | `ElementSwitch`（上次中断停在此处） |
| 2 | `7:0 -> IDLE`（`nq=0, det=0`） | `10:0 -> IDLE`（`nq=0, det=0`） | `ActiveToIdleComplete` |
| 3 | `IDLE -> 7:0`（`nq=1, det=0`） | `IDLE -> 10:0`（`nq=1, det=0`） | `IdleToActive` |
| 4 | **`7:0 -> 7:0`（`nq=0, det=0`）** | **`10:0 -> 10:0`（`nq=0, det=0`）** | **被判非法 → 直接 `PANIC()`** |

甚至连 `WhateverXe` 上游测试文件 `tests/tgl_csb.cpp` 里也早就记录过一模一样的 `r82` 硬件样本（`IDLE -> 2:0` → `2:0 -> 2:0 (nq=0, det=0)` → `2:0 -> IDLE`）。

因为 `kern_tgl_csb.hpp` 把 `!newQueue && !away.idle() && away == to` 直接归类为 `Kind::Invalid`，`wrapTGLCSBProcess` 收到后就返回 `Error::Rejected (4)` 并主动调用 `PANIC("igfx", "r113 CSB12-intake ...")`，把整台机器直接拉崩。

### 修复：基于实时 Bank 状态的安全分发
与其盲目吞掉错误或直接 Panic，触发该事件时 `wrapTGLCSBProcess` 手里直接握着当前 `streamer` 的活动队列 `bank[active]` 和待切队列 `bank[1-active]` 的实时上下文 ID：
- **仅活动槽 0 匹配 `away.id`，且活动槽 1、待切槽 0 均为空**：硬件发出的冗余同上下文状态通知 → **安全吸收（no-op）**，让紧随其后的 `X -> IDLE` 正常退休 `X`；
- **活动槽 0 匹配 `away.id` 且待切槽 0 匹配 `to.id`**：确实存在挂起的 LiteRestore、只是硬件漏置 `newQueue` 位 → 补置 `entry.flags |= 2` 走 `csbProcessPreempted` 正常提升；
- **活动槽 0 和活动槽 1 均匹配同一上下文**：双槽同上下文 → 走 `csbProcessElementSwitch`；
- **其他任何队列不匹配**：继续保留 `PANIC`，并在日志里额外打印实时 `active` 与 4 个槽位的上下文 ID。

同时在 IORegistry 暴露了 `TGLCSB12SameCtxLive` 实时计数器，既不破坏 `TGLCSB::classify()` 原有的纯 PRM 单元测试，也能在运行期观测命中情况。

---

## 4. `Signature 803` 硬件 WA 与挂起采样补齐

在排查 `Signature 803` 的 `.gpuRestart` 报告时，还顺带修掉了三处细节：
1. **启用原生 `Wa_14010919138`（`GEN7_FF_THREAD_MODE` `0x20A0[19]`）**：崩溃转储显示 `[0x20A0] = 0x24a00000`（bit 19 为 `0`）。反汇编 `AppleIntelTGLGraphics::startGraphicsEngine`（`0x257B2`）发现原生代码本来就写了 `orl $0x80000, 0x20a0(%rax)`（且 `0x20A0` 在 `_rcsResetRegisters[10]` 中，复位会自动保留），只是被一条过时的 WA 表跳转（`0x73 0x21`）挡住了。NOP 掉这条跳转即可无痛开启（`TGLFFThreadModeReady = Yes`）。
2. **修复 `kern_tgl_hang_detail.hpp` 两个采样 Bug**：原扫描器写死了 `0x18900101`（漏掉了无 POCS 的 `0x18800101`），且扫描 stamp `PIPE_CONTROL` 时停在 `head` 之前、没有继续向前扫到 `tail`，导致每次 803 挂起都抓不到 batch buffer 指令。现已一并修复并通过 ASan/UBSan 回归测试，同时在 `8086:A7A0` 上解锁了 `TGLSubmitHistoryReady`。
3. **新增默认关闭的 `-wex-rcs-wa=<mask>` 调试开关**：方便后续安全做 A/B 验证（默认 `0`，不影响日常启动稳定性）。

---

## 稳妥部署与重启验收

动本机硬盘 EFI 之前，我先把上一版稳定运行的 EFI 完整同步到了应急 U 盘（`OC_RESCUE`），把 `LauncherOption` 设为 `Disabled` 并去掉 `-allow3d`（保证出问题时能靠软件帧缓冲无痛救援进系统），随后才把新编译的 `WhateverXe.kext` 写入本机 `ESP_EFI`。

一次重启点亮进桌面，全部指标一次性通过验收：
- `TGLFFThreadModeReady = Yes`、`TGLSubmitHistoryReady = Yes`、`TGLRecoverySinglePassReady = Yes`、`TGLCSB12SameCtxLive` 正常上线；
- `com.apple.WebKit.GPU` 成功加载 `AppleIntelTGLGraphicsMTLDriver`、`impostor.dylib`、`descriptor.dylib` 与 `CS`；
- `IOAccelerator` 中确认 `com.apple.WebKit.GPU` 拿到了 `"API" = "Metal"` 客户端，Safari 动画彻底恢复原生 120 Hz 流畅体验。
