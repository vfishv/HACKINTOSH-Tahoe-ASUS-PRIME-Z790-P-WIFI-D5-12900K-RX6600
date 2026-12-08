# Hackintosh OpenCore EFI — ASUS PRIME Z790-P WIFI D5 + i9-12900K + RX 6600

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026%20%7C%20Sequoia%2015-blue?logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-EFI-brightgreen)
![Motherboard](https://img.shields.io/badge/Motherboard-ASUS%20PRIME%20Z790--P%20WIFI%20D5-orange)
![CPU](https://img.shields.io/badge/CPU-Intel%20Core%20i9--12900K-0071C5?logo=intel)
![GPU](https://img.shields.io/badge/GPU-AMD%20Radeon%20RX%206600-ED1C24?logo=amd)

适用于 **ASUS PRIME Z790-P WIFI D5 + Intel Core i9-12900K + AMD Radeon RX 6600** 平台的 OpenCore 黑苹果引导配置，已针对 **macOS Tahoe (26)** 完成核心适配，同时向下兼容 **macOS Sequoia (15)**。

```
macOS26.5.2 系统更新到 26.7.3 (25G342)
```

> **重要提醒**：`EFI/OC/config.plist` 中的三码（`MLB`、`SystemSerialNumber`、`SystemUUID`）及 `ROM` 已脱敏为占位符。**使用前请务必自行生成并填入新的 SMBIOS 三码！**

---

## 硬件配置

| 组件 | 规格 | 备注 |
| --- | --- | --- |
| **主板** | ASUS PRIME Z790-P WIFI D5 | Intel Z790 芯片组 / DDR5 |
| **处理器** | Intel Core i9-12900K | Alder Lake（12 代酷睿，Comet Lake CPUID 仿冒） |
| **显卡** | AMD Radeon RX 6600 | Navi 23，由 `NootRX.kext` 驱动 |
| **有线网卡** | Realtek RTL8125B 2.5GbE | 由 `LucyRTL8125Ethernet.kext` 驱动 |
| **板载声卡** | Realtek HDA (`PciRoot(0x0)/Pci(0x1F,0x3)`) | `layout-id = 11`（详见下方 Tahoe 音频说明） |
| **USB 控制器** | Intel Z790 XHCI (`0x7a608086`) | `Z790-XHCI-unsupported` + `USBToolBox` + `UTBMap` |
| **SMBIOS 机型** | `MacPro7,1` | 搭配 `RestrictEvents` 修复内存/PCI/CPU 名称显示 |

---

## macOS Tahoe (26) 适配说明

本 EFI 针对 macOS Tahoe (26) 的系统变更做了如下关键配置：

1. **显卡驱动 (`NootRX.kext`)**
   - 启用 `NootRX.kext` v1.0.0（`REL-100-2025-08-11`，支持 RX 6600 Navi 23 及 SysKC AGDP 补丁），并保持 `WhateverGreen.kext` 为**禁用**状态（二者互斥，切勿同时启用）。
   - 启动参数包含 `agdpmod=pikera`。
2. **APFS / FileVault 修复 (`apfs_aligned.efi`)**
   - 在 `UEFI -> Drivers` 中启用 `apfs_aligned.efi`，解决 Tahoe 下的 APFS / FileVault 引导兼容问题。
3. **USB 端口映射双格式兼容 (`USBToolBox` + `UTBMap`)**
   - 使用 `USBToolBox.kext` v1.2.0 与 `UTBMap.kext` v1.1，端口配置同时包含 `port` / `UsbConnector` 以及 `usb-port-number` / `usb-port-type` 字段，兼容 macOS Sequoia 与 Tahoe。
   - 搭配 `Z790-XHCI-unsupported.kext` 注入 Z790 XHCI 控制器 (`0x7a608086`) 支持。
4. **音频说明 (`AppleALC.kext`)**
   - macOS Tahoe 移除了原生 `AppleHDA`，因此 `AppleALC.kext` 设置了 `MaxKernel = 24.99.99`（仅在 macOS Sequoia 15 及以下生效）。
   - 在 **macOS Tahoe** 下，推荐使用显卡 **HDMI / DP 音频**、**USB 声卡 / 外置 DAC** 或其他 Tahoe 音频方案。
5. **安全与引导参数**
   - `SecureBootModel` 设为 `Disabled`，`csr-active-config` 为 `03080000` (`AwgAAA==`)，并内置 `ToggleSipEntry.efi` 便于在引导界面切换 SIP。
   - `boot-args`：`keepsyms=1 agdpmod=pikera debug=0x100 e1000=0 swd_panic=1 npci=0x2000 -lilubetaall revcpu=1`。
   - `NVRAM` 中通过 `RestrictEvents` 注入 `revcpuname = Intel(R) Core(TM) i9-12900K` 与 `revpatch = cpuname,diskread,sbvmm,pci`。

---

## EFI 组件清单

### ACPI (SSDT)

| 文件名 | 状态 | 用途 |
| --- | :---: | --- |
| `SSDT-RTCAWAC.aml` | ✅ 启用 | 修复 AWAC 系统时钟兼容性 |
| `SSDT-EC-USBX.aml` | ✅ 启用 | 仿冒嵌入式控制器（EC）并注入 USB 供电属性 |
| `SSDT-PLUG-ALT.aml` | ✅ 启用 | 12 代混合架构 CPU 电源管理（`plugin-type = 1`） |
| `SSDT-RHUB.aml` | ✅ 启用 | 重置 USB Root Hub |
| `SSDT-SBUS-MCHC.aml` | ✅ 启用 | 修复 SMBus 与 MCHC 设备 |
| `SSDT-GPRW.aml` | ✅ 启用 | 辅助睡眠防秒醒（对应 `GPRW -> XPRW` 重命名补丁默认关闭，可按需启用） |
| `FixShutdown-USB-SSDT.aml` | ✅ 启用 | 辅助修复关机变重启（对应 `_PTS -> ZPTS` 重命名补丁默认关闭，可按需启用） |

### Kexts

| Kext | 版本 | 状态 | 说明 |
| --- | :---: | :---: | --- |
| `Lilu.kext` | 1.7.2 | ✅ 启用 | 核心补丁框架 |
| `VirtualSMC.kext` | 1.3.8 | ✅ 启用 | SMC 模拟器 |
| `SMCProcessor.kext` | 1.3.8 | ✅ 启用 | CPU 温度传感器监控 |
| `SMCSuperIO.kext` | 1.3.8 | ✅ 启用 | 主板风扇与传感器监控 |
| `NootRX.kext` | 1.0.0 | ✅ 启用 | AMD RX 6600 (Navi 23) 显卡驱动与 AGDP 修复 |
| `WhateverGreen.kext` | 1.7.1 | ⏸️ 禁用 | 与 `NootRX.kext` 互斥，默认禁用 |
| `AppleALC.kext` | 1.9.8 | ✅ 条件启用 | 板载声卡驱动（`MaxKernel = 24.99.99`，仅 Sequoia 及以下生效） |
| `Z790-XHCI-unsupported.kext` | 0.9.2 | ✅ 启用 | Z790 XHCI (`0x7a608086`) 控制器注入 |
| `USBToolBox.kext` | 1.2.0 | ✅ 启用 | USB 定制驱动框架（支持 Tahoe） |
| `UTBMap.kext` | 1.1 | ✅ 启用 | 本机 USB 端口映射（Sequoia & Tahoe 双格式） |
| `CPUFriend.kext` | 1.3.0 | ✅ 启用 | CPU 变频与电源管理优化 |
| `CPUFriendDataProvider.kext` | 1.0.0 | ✅ 启用 | `CPUFriend` 配套数据文件 |
| `NVMeFix.kext` | 1.1.3 | ✅ 启用 | 第三方 NVMe 固态硬盘电源管理与兼容性修复 |
| `RestrictEvents.kext` | 1.1.6 | ✅ 启用 | 修复 CPU 名称显示、PCI/内存警告及 OTA 更新（`sbvmm`） |
| `LucyRTL8125Ethernet.kext` | 1.2.4 | ✅ 启用 | Realtek RTL8125B 2.5G 有线网卡驱动 |
| `IntelBluetoothFirmware.kext` | 2.4.0 | ⏸️ 禁用 | Intel 蓝牙固件（预置，按需启用） |
| `BlueToolFixup.kext` | 2.7.2 | ⏸️ 禁用 | macOS 12+ 蓝牙协议栈修复（预置，按需启用） |

### UEFI Drivers & Tools

- **Drivers**：`HfsPlus.efi`、`apfs_aligned.efi`、`OpenCanopy.efi`（主题 `chris1111\Flavours-OSX26`）、`OpenRuntime.efi`、`ResetNvramEntry.efi`、`AudioDxe.efi`、`CrScreenshotDxe.efi`、`ToggleSipEntry.efi`（`OpenVariableRuntimeDxe.efi` 默认关闭）
- **Tools**：`CleanNvram.efi`、`OpenShell.efi`、`ResetSystem.efi`

---

## BIOS 建议设置

在 ASUS PRIME Z790-P WIFI D5 主板 BIOS 中建议检查以下选项：

### 建议关闭（Disable）
- **Fast Boot**（快速启动）
- **Secure Boot**（安全启动，或将 OS Type 设为 `Other OS`）
- **CSM (Compatibility Support Module)**（兼容支持模块）
- **Serial/COM Port**（串口）
- **Intel SGX**（如有）
- **CFG Lock**（若 BIOS 中存在该选项建议关闭；未关闭时本配置已开启 `AppleCpuPmCfgLock` 与 `AppleXcpmCfgLock` 兜底）

### 建议开启（Enable）
- **Above 4G Decoding**
- **Re-Size BAR Support**（按需开启；本配置已设置 `ResizeAppleGpuBars = 0`）
- **XHCI Hand-off**
- **SATA Mode Selection**：`AHCI`
- **VT-x**（虚拟化技术；VT-d 开启时已通过 `DisableIoMapper = true` 兼容）
- **CPU C-States**

---

## 使用步骤

1. **下载 EFI**
   克隆或下载本仓库，获取根目录下的 `EFI` 文件夹。
2. **重新生成 SMBIOS 三码（必须）**
   使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 或 ProperTree / OpenCore Configurator，选择机型 **`MacPro7,1`** 生成全新的三码，并替换 `EFI/OC/config.plist` 中 `PlatformInfo -> Generic` 下的占位符：
   - `MLB`：替换 `XXX`
   - `SystemSerialNumber`：替换 `YYY`
   - `SystemUUID`：替换 `ZZZ`
   - `ROM`：替换 `AAAAAAAA`（建议填入本机网卡 MAC 地址对应的 6 字节数据，或随机 6 字节十六进制值）
3. **检查 USB 定制与无线/蓝牙**
   - 如机箱前置 USB 接线不同或部分接口无响应，建议在 Windows / macOS 下使用 USBToolBox 重新生成 `UTBMap.kext`。
   - 如使用板载 Intel 蓝牙，可在 `config.plist` 中按需启用 `IntelBluetoothFirmware.kext` 与 `BlueToolFixup.kext`（并按对应系统版本补充 Wi-Fi 驱动或使用免驱网卡）。
4. **部署与引导**
   - 将修改后的 `EFI` 文件夹复制到目标磁盘或安装 U 盘的 **EFI (ESP)** 分区。
   - 首次引导或更新 EFI 后，建议在 OpenCore 引导菜单中选择 **Reset NVRAM** 再进入系统。

---

## 注意事项

- 当前仓库中的 `OpenCore.efi` 为 **DEBUG** 构建且开启了调试日志（`Misc -> Debug -> Target = 67`），便于安装排错；系统长期稳定运行后，可按需替换为同版本的 **RELEASE** 构建并关闭调试输出以加快开机速度。
- 每次升级 macOS 大版本前，请先使用 U 盘测试新版 OpenCore 与 Kexts，确认无误后再覆盖本地硬盘 EFI。

---

## 免责声明

本仓库仅用于个人学习与技术交流。请在使用前做好重要数据备份，作者不对因使用本 EFI 造成的任何数据丢失或硬件问题承担责任。
