# ThinkBook 14 G4 +IAP Hackintosh EFI

基于 **OpenCore** 的 ThinkBook 14 G4 +IAP（Intel 12 代 Alder Lake，Iris Xe 核显）黑苹果 EFI，使用 [WhateverXe](https://github.com/Orange-11126) 驱动核显。

## 硬件与驱动概况

| 项目 | 说明 |
| --- | --- |
| 引导 | OpenCore，SMBIOS 机型 `MacBookPro16,2` |
| 核显 | Iris Xe，由 `WhateverXe.kext` 驱动 |
| 电源管理 | `SSDT-PLUG-ALT.aml` + `CpuTopologyRebuild.kext` |
| 声卡 | `AppleALC.kext` + `SimpleHDA.kext` |
| 电池 / 传感器 | `SMCBatteryManager` / `SMCLightSensor` / `SMCProcessor` / `SMCSuperIO` / `YogaSMC` |
| 无线 / 蓝牙 | `AirportMtkWlan.kext` + `SimpleMtkBtFw.kext` + `BlueToolFixup.kext` |
| 有线网卡 | `IntelMausiEthernet.kext` |
| 触控板 / 触控屏 | `VoodooI2C.kext` + `VoodooI2CHID.kext` + `VoodooPS2Controller.kext` |
| USB | `USBToolBox.kext` + `UTBDefault.kext` + `XHCI-unsupported.kext` |
| 其他 | `Lilu`、`NVMeFix`、`AMFIPass`、`RestrictEvents`、`BrightnessKeys` |

已启用的 SSDT：`SSDT-PLUG-ALT`、`SSDT-RTCAWAC`、`SSDT-XOSI`、`SSDT-EC`、`SSDT-PNLF`。

启动参数（`boot-args`）：
```
keepsyms=1 debug=0x100 -amfipassbeta -allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling
```

## 给别人用之前必读（重要）

本 `config.plist` 已清理干净，不含任何个人身份信息：`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` 四个字段均为空，`ApECID = 0`，`PasswordHash / PasswordSalt` 为空，没有其它身份信息残留。机型 `MacBookPro16,2`、`ProcessorType` 等非敏感字段按原样保留，便于参考。

**正因为这四个字段是空的，直接拿去用会无法激活 iMessage / FaceTime / Apple ID**，需要每位使用者自行生成并填写：

1. 使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成一套 `MacBookPro16,2` 对应的序列号、MLB、UUID。
2. 填入 `EFI/OC/config.plist` → `PlatformInfo` → `Generic`：
   - `SystemSerialNumber`（序列号）
   - `MLB`（主板序列号）
   - `SystemUUID`
   - `ROM`：**填成自己网卡的 MAC 地址（6 字节）**
3. 生成后建议检查序列号是否被苹果拉黑（[CheckCoverage](https://checkcoverage.apple.com)）。

> **机型强相关提示**：`EFI/OC/Kexts` 中的 USB map（如 `USBToolBox` / `UTBDefault`）与 `EFI/OC/ACPI` 中的 SSDT 都是针对 ThinkBook 14 G4 +IAP 这一具体机型定制的。分享或移植到其它机器时请注明这一点，直接套用到别的机型可能无法正常驱动 USB 或电源管理。

## 安装方法

1. 将本仓库的 `EFI` 文件夹复制到 U 盘 / 移动硬盘的 **EFI 分区**（可用 [MountEFI](https://github.com/corpnewt/MountEFI) 挂载）。
2. 开机按 `F12`（ThinkBook）选择该引导盘启动 OpenCore，进入 macOS 安装流程。
3. 安装完成进入系统后，把 `EFI` 文件夹复制到系统内置磁盘的 EFI 分区，实现免 U 盘引导。
4. 若 BIOS 中开启了 Secure Boot，请先关闭；建议同时关闭 Intel SGX、快速启动等。

## 目录结构

```
EFI/
├── BOOT/BOOTx64.efi
└── OC/
    ├── ACPI/        # SSDT 补丁
    ├── Drivers/     # UEFI 驱动
    ├── Kexts/       # 内核扩展
    ├── Resources/
    ├── Tools/
    ├── config.plist
    └── OpenCore.efi
```

## 免责声明

本 EFI 仅供学习与个人设备研究使用，请遵守 macOS 最终用户许可协议及相关法律法规。不同批次硬件可能存在差异，不保证所有机型开箱即用。
