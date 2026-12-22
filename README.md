<div align="center">

# FA608FM OpenCore EFI

**An OpenCore EFI suite for ASUS TUF Gaming A16 / 天选 6 Pro (`FA608FM`)**

AMD Ryzen 9 9955HX · Radeon 610M + RTX 5060 Laptop · Intel AX210

[![OpenCore](https://img.shields.io/badge/OpenCore-bootloader-1F6FEB?style=flat-square)](https://github.com/acidanthera/OpenCorePkg)
[![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.3-000000?logo=apple&logoColor=white&style=flat-square)](https://www.apple.com/macos)
[![AMD](https://img.shields.io/badge/CPU%20%2F%20iGPU-Ryzen%209%209955HX%20%2B%20610M-ED1C24?logo=amd&logoColor=white&style=flat-square)](https://www.amd.com)
[![NVIDIA](https://img.shields.io/badge/dGPU-RTX%205060%20Laptop-76B900?logo=nvidia&logoColor=white&style=flat-square)](https://www.nvidia.com)
[![Release](https://img.shields.io/badge/release-latest-2ea44f?style=flat-square)](../../releases/latest)

[硬件情况](#-硬件情况) · [工作情况](#-工作情况) · [双模式切换](#-双模式切换) · [快速开始](#-快速开始) · [致谢](#-致谢) · [免责声明](#-免责声明)

</div>

---

## 💻 硬件情况

| 项目 | 本机配置 |
| :--- | :--- |
| 机型 | ASUS 天选 6 Pro（TUF Gaming A16），主板标识 `FA608FM` |
| CPU | AMD Ryzen 9 9955HX（Fire Range，Zen 5，16C/32T） |
| 核显 | AMD Radeon 610M（`1002:13c0`），自编译定制版 `RembrandtGfx.kext` 驱动内屏（BOE `NE160QDM-NYM` 2560×1600@60Hz） |
| 独显 | NVIDIA GeForce RTX 5060 Laptop GPU（`10de:2d59`），NullMoth NVIDIA 3.4.1 驱动外接显示器 |
| 无线网卡 | Intel AX210（替换原装 Realtek RTL8852CE） |
| 触摸板 | ASUS `ASCP1200` I2C 触摸板 |
| 内置音频 | Realtek ALC256 |
| 系统 | macOS Sequoia 15.8.3（`24H241`） |
| SMBIOS 机型 | `MacBookPro16,2` |
| 引导 | OpenCore，以 [1401](https://github.com/nullmoth/1401) 生成的 EFI 为基线深度定制 |

本仓库 EFI 已在测试 U 盘逐项验证通过，并同步到内置 NVMe EFI 分区（关闭 `-v` 跑码、关闭 OpenCore 与 `RembrandtGfx` 落盘日志）。记录截至 2026 年 12 月 22 日。

> [!NOTE]
> 适配结论仅适用于以上硬件与 BIOS 混合输出（MSHybrid）组合。BIOS 固件版本、无线网卡型号或显示器接口变化都可能影响结果。

## ✅ 工作情况

### 已确认可用

| 功能 | 改动 | 验证结果 |
| :--- | :--- | :--- |
| **双显混合输出（610M + RTX 5060）** | 基于 [raphael-610m-gfx](https://github.com/Yangcheng811/raphael-610m-gfx) 自编译 `RembrandtGfx.kext`（新增 9955HX `0x13c0` PCI ID 原生识别）；移除 `-rmbnopresdiag` 与 `nvfbhotplugpoll=3`，配合 NullMoth 3.4.1。 | 内屏由 610M 驱动、外屏由 RTX 5060 驱动，内外屏均丝滑无 `IOAccelDisplayPipeTransaction` 超时卡顿。 |
| **内屏硬件背光调节** | 启用 `SSDT-PNLF.aml` 与 `SSDT-ECBL.aml`（将 `LCD._BCM` 重命名为 `XBCM` 并转发至华硕 WMI `\_SB.PCI0.AWMI.WMAA`），由定制版 `RembrandtGfx.kext` 联动调用 `LCD._BCM`。 | 控制中心亮度滑块与快捷键均可真实调节面板硬件背光。 |
| **单核显低功耗静音模式（`iGPU Only`）** | 新增免确认工具 `NullMothOnce.efi`（跳过 `Press Y`）与 `SSDT-R3PG.aml`（`PEGP.ROFF -> PG00._OFF`）；定制版 `RembrandtGfx.kext` 在检测到 `-nvoff` 时自动执行：① 硬件切断 RTX 5060 供电；② 通过华硕 WMI（`ATKD.WMNB`）切换 EC 静音档并设置 `PL1=15W / PL2=20W` 功耗墙；③ 对 9955HX 全部 32 线程关闭睿频（`CpbDis=1`）并切至最低硬件 `P2`。 | 离电整机功耗从独显通电时的 ~59.7W 降至 **~29W**（90Wh 电池约 3 小时续航，接近 Windows 水平），风扇安静；正常启动自动切回华硕平衡模式。 |
| **I2C 触摸板（`ASCP1200`）** | 禁用 `VoodooPS2Mouse.kext` 与 `VoodooPS2Trackpad.kext`，将 `VoodooInput.kext` 移至 `VoodooI2C.kext` 之前加载，保留 `-vi2c-force-polling`。 | 冷启动、热启动均稳定可用，不再间歇失效。 |
| **Wi-Fi / 蓝牙 / 隔空投送** | 使用 `ForbiddenItlwm` 0.7.0-beta.4 + `BTLEAdvFixup` 0.9.13（`-btleadv -btleadvnodupfilter`）配合 Intel 蓝牙驱动套件。 | Wi-Fi、蓝牙正常，Mac ↔ iPad **双向隔空投送**与 **iPad 隔空播放投屏到 Mac** 均已验证通过。 |
| **关机** | 加入 `SSDT-XPME.aml`，将匹配本机 DSDT 的 `_PTS` 重命名为 `ZPTS` 处理 S5 关机。 | 正常关机不重启。 |
| **电池与充电器** | 加入 `SSDT-ACPWR.aml`（`_PSR` 重命名为 `XPSR`），从 EC `ACIN` 读取电源状态。 | 拔插适配器实时准确识别电池 / 交流电状态。 |
| **扬声器、耳机与显示器音频** | `AppleALC.kext`（ALC256 layout-id 13）+ `NMHDA.kext`（`nmhdavol=1`）。 | 内置扬声器、3.5 mm 耳机、HDMI/DP 外接显示器音频均正常。 |
| **USB** | 保留 `USBToolBox.kext`、`UTBDefault.kext`、`SSDT-USB-Reset.aml`、`SSDT-USBX.aml`。 | 常用 USB 端口可用。 |
| **AMD-V 硬件虚拟化（`RyzenHV`）** | 集成 [ryzen-hypervisor.framework](https://github.com/OverlordDev/ryzen-hypervisor.framework) `RyzenHV.kext` 0.7.8，并在 `boot-args` 加入 `rhv_enable_svm=1 rhv_allow_users=1 rhv_hv=1`（需配合 `rhv-info hv sysctl 1` 或开机 LaunchAgent 将 `kern.hv_support` 置 `1`）。 | 9955HX 全部 32 逻辑核心 AMD-V / SVM + NPT 均已激活，QEMU `-accel hvf` 与 **VirtualBox 7.2.22** 实测成功安装并运行 Windows 10（Zen 5 在 VirtualBox 需设置 `--cpu-profile "Intel Core i7-6700K"` 以避开 `MSR 0x48/0x49` 拒绝，且关闭 3D 加速）。 |
| **无白字、无落盘日志** | 移除 `-v`，设置 `Misc → Debug → Target = 0`、`SysReport = False`，并加入 `-rmbnodisklog`。 | 静默苹果 Logo 启动，不向磁盘写入 OpenCore 或 `RembrandtGfx` 日志文件。 |

### 已知限制

- **睡眠（S3/S0ix）**：当前暂不支持正常睡眠唤醒，建议在系统设置中关闭自动休眠。
- **Mac 镜像投屏到 iPad（随航 / 通用控制）**：双向隔空投送与 iPad → Mac 投屏可用，但 Mac → iPad 镜像暂不可用。
- **NullMoth 显卡驱动**：`NVRM` / `NVAccel` / `NVRMFB` 安装在 macOS 的 `/Library/Extensions` 内，**仅复制 EFI 不会安装独显驱动**，重装系统或换机后需单独安装 NullMoth 3.4.1。
- **UEFI NVRAM**：本机 `FA608FM` 固件下 `NVRAM → LegacyOverwrite / WriteFlash` 与 `Quirks → DisableVariableWrite = true` 需保持现状，切勿关闭 `DisableVariableWrite`（否则登录后易死锁、风扇狂转）。

## ⚡ 双模式切换

OpenCore 启动菜单已精简为两个紧邻入口（位于 `Macintosh HD` 右侧第一位）：

| 启动方式 | 适用场景 | 行为 |
| :--- | :--- | :--- |
| **直接选 `Macintosh HD`** | 插电办公 / 外接显示器 / 图形加速 | **双显混合模式**：610M 驱动内屏（含硬件背光）+ RTX 5060 驱动外屏，华硕 EC 自动切回平衡模式。 |
| **先点 `iGPU Only`（免按 `y`）再选 `Macintosh HD`** | 离电移动办公 / 追求续航与静音 | **纯核显低功耗静音模式**：不加载 `NVRM`，开机自动切断 RTX 5060 硬件供电 + 华硕 EC 静音/15W 功耗墙 + 9955HX 全核关睿频切 `P2`，整机功耗约 **29W**，风扇极安静。 |

## 🚀 快速开始

### 前置条件

| 依赖 | 要求 |
| :--- | :--- |
| BIOS 设置 | 显卡输出模式设为 **混合模式（MSHybrid / Standard）**，关闭 Secure Boot 与 Fast Boot |
| 测试介质 | 一个 FAT32 格式的 U 盘，EFI 分区中包含 `EFI` 目录 |
| SMBIOS 信息 | 为 `MacBookPro16,2` 生成 `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` |
| 显卡驱动 | 如需 RTX 5060 外屏与加速，需在 macOS 内安装 NullMoth 3.4.1 驱动 |

### 1. 获取 EFI

从 **Releases** 下载最新发布包，或克隆本仓库获取完整内容。

### 2. 生成并填写 SMBIOS

仓库中 `EFI/OC/config.plist` 的 `PlatformInfo → Generic` 以下隐私字段已清空：

- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`

请使用 GenSMBIOS 或 OCAT 为 **`MacBookPro16,2`** 生成一套新的三码并填入 `EFI/OC/config.plist`（**不要更改机型为 `MacBookPro16,1`**，Sequoia 下会触发 `displaypolicyd` 导致内屏黑屏）。

### 3. 写入 U 盘验证并同步到内置盘

1. 将整个 `EFI` 目录复制到测试 U 盘的 EFI 分区（保持 `EFI/BOOT/BOOTx64.efi` 与 `EFI/OC/config.plist` 层级）。
2. 从 U 盘启动，分别验证 **直接进 `Macintosh HD`（双显混合）** 和 **先点 `iGPU Only` 再进 `Macintosh HD`（纯核显低功耗）**。
3. 验证无误后，先完整备份内置盘原有 EFI，再将验证通过的 `EFI` 目录同步到内置 EFI 分区。

## 🙏 致谢

- **[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)**、**[Lilu](https://github.com/acidanthera/Lilu)**、**[VirtualSMC](https://github.com/acidanthera/VirtualSMC)**、**[WhateverGreen](https://github.com/acidanthera/WhateverGreen)**、**[AppleALC](https://github.com/acidanthera/AppleALC)**、**[NVMeFix](https://github.com/acidanthera/NVMeFix)**、**[RestrictEvents](https://github.com/acidanthera/RestrictEvents)**：OpenCore 引导与核心驱动。
- **[raphael-610m-gfx](https://github.com/Yangcheng811/raphael-610m-gfx)**：`RembrandtGfx.kext` 上游源码（AMD Radeon 610M / 680M macOS 核显驱动）。
- **[ryzen-hypervisor.framework](https://github.com/OverlordDev/ryzen-hypervisor.framework)**：`RyzenHV.kext`（基于 AMD-V / SVM 的 macOS `Hypervisor.framework` 实现）。
- **[NullMoth 1401](https://github.com/nullmoth/1401)** 与 **[NullMoth NVIDIA 驱动](https://github.com/nullmoth/nvidia-macos-driver)**：RTX 5060 Laptop 的 macOS 驱动、`NMHDA` 与初始 EFI 基线。
- **[OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm)**、**ForbiddenItlwm**、**BTLEAdvFixup**：Intel AX210 Wi-Fi、蓝牙与隔空投送支持。
- **[USBToolBox](https://github.com/USBToolBox/tool)**：USB 端口定制。
- **[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)**、**[VoodooPS2](https://github.com/acidanthera/VoodooPS2)**：I2C 触摸板与键盘输入驱动。
- **[RapidEFI](https://github.com/JeoJay127/RapidEFI-Tool)**：硬件信息采集与 ACPI 报告。

## 📄 免责声明

本 EFI 仅用于记录个人硬件适配过程与学习交流。使用他人 EFI 存在风险，请先备份数据并在独立 U 盘上验证。因使用本仓库内容造成的设备损坏、数据丢失或账号问题，作者不承担责任。

[1401](https://github.com/nullmoth/1401) 采用 PolyForm Noncommercial License 1.0.0，[RapidEFI](https://github.com/JeoJay127/RapidEFI-Tool) 采用 AGPL-3.0。本仓库只分发配置文件与开源驱动，不包含这两个工具本身；上游驱动与工具的许可归各自作者所有，使用或再分发前请自行核对对应项目的许可证与声明。
