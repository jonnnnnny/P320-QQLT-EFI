# P320 Tiny + QQLT 黑苹果安装全流程

> 目标：联想 ThinkStation P320 Tiny（10MYS06B1M，主板 310C / Q270，魔改 BIOS）+ QQLT（9750H 转接 ES，6 核 12 线程，UHD 630）装 **macOS Sequoia 15**。
> EFI 用本仓库的 **v3 实机优化版**（OpenCore 1.0.8，SMBIOS Macmini8,1，2026-12-13 实机验证运行 macOS 15.7.3；2026-12-16 复核 USB 9 口映射重启枚举正常、蓝牙 AirPods 配对通过，EFI 无改动）。本文档是 README 的安装执行版：README 讲"为什么"，这篇讲"先做什么、再做什么"。
> **先通读一遍再动手。**

## 0. 总览：8 个阶段

| 阶段 | 做什么 | 在哪台机器上 |
|---|---|---|
| 1. 准备 | 备齐硬件、软件、EFI | Windows |
| 2. 填三码 | GenSMBIOS 生成 **Macmini8,1** 四项 | 任意 Windows 电脑 |
| 3. 做安装 U 盘 | macrecovery.py 下官方 Recovery + EFI 上盘 | Windows |
| 4. BIOS 设置 | 逐项对表，先拍照备份 | P320 开机进 BIOS |
| 5. 装系统 | 抹目标盘 → 装 Sequoia | P320 从 U 盘启动 |
| 6. 首检 | 加速 / 有线网 / 声音 / 蓝牙 / USB | macOS 桌面 |
| 7. EFI 落盘 | EFI 从 U 盘拷到 macOS 盘，脱离 U 盘启动 | macOS |
| 8. 收尾 | WiFi、睡眠设置、（可选）补全 USB3 映射 | macOS |

**红线（别碰）：**
- ❌ 不要用网上任何"一键黑苹果 U 盘 / 精简镜像"——只用苹果官方 Recovery（macrecovery.py 拉）+ 本包 EFI。
- ❌ 不要在 BIOS 里点「恢复默认设置（Load Optimized Defaults）」——会清空魔改的 45W 功耗墙等设置。
- ❌ SMBIOS 不要用 MacBookPro16,1——9750H 虽是它的原装 CPU，但帧缓冲 personality 与台式机 DP 输出不匹配，选完安装器黑屏有背光（实测根源）。用 **Macmini8,1**。
- ❌ 安装时不要选错目标盘。

---

## 1. 准备

### 1.1 硬件

| 东西 | 要求 |
|---|---|
| U 盘 | ≥8G，数据先备份（要格式化） |
| 网线 | 安装全程必须插网线（安装界面里 WiFi 驱动不了；有线 I219LM2 开箱可用） |
| 显示器线 | DP 线（本机无 HDMI 口，只有 2×DP） |
| 键盘鼠标 | 有线最稳 |
| 散热 | 转接板+铜盖叠层偏厚，CPU 压盖扣不上是正常的，拆掉压盖由散热器四螺丝直接压；四螺丝对角、每颗分 2–3 轮渐进，拧到"刚贴合有阻力"停；硅脂必须涂（首次通电前确认）。烤机参考：全核 2.9GHz / 约 75°C / 45W |

### 1.2 软件（全部官方源）

| 软件 | 用途 | 下载地址 |
|---|---|---|
| **macrecovery.py**（OpenCorePkg 自带） | 下载 Sequoia Recovery 镜像 | github.com/acidanthera/OpenCorePkg/releases（1.0.8 包内 `Utilities/macrecovery/`），需 Python 3 |
| **GenSMBIOS** | 生成 Macmini8,1 三码 | github.com/corpnewt/GenSMBIOS |
| **OCAuxiliaryTools / ProperTree** | 改 config.plist（填三码） | 别用记事本改 plist |
| **Rufus** | U 盘 >32G 时格 FAT32 | rufus.ie |
| **HeliPort** | itlwm 连网工具 | OpenIntelWireless release，装完后用 |
| **MountEFI** | macOS 里挂载 EFI 分区 | github.com/corpnewt/MountEFI，装完后用 |
| **本仓库 EFI** | Code → Download ZIP 解压 | 解压后应有 `EFI/BOOT/BOOTx64.efi`、`EFI/OC/config.plist`、`EFI/OC/Kexts/`、`EFI/OC/ACPI/` |

---

## 2. 填三码（装机前必做）

config 里的三码是占位符（Serial=`OEM`、MLB=`GENERATE-YOUR-OWN`、UUID=`OEM`、ROM=空），不能直接登录 iCloud。

1. 运行 GenSMBIOS，先「Install/Update MacSerial」，再「Generate SMBIOS」；
2. 机型输入 **Macmini8,1**；
3. 用 OCAT/ProperTree 打开 `EFI/OC/config.plist`，把 Serial / Board Serial / SmUUID / ROM 填进 `PlatformInfo > Generic`（ROM 填 Data 类型），保存；
4. checkcoverage.apple.com 查序列号，显示"无法验证购买日期 / 未激活"才可用。

> ⚠️ 填好三码的 config 不要再被仓库版本覆盖；EFI 落盘时拷的是这一份。

---

## 3. 做安装 U 盘（Windows 上）

1. U 盘数据先备份；
2. 在 `macrecovery` 目录运行：
   ```
   python macrecovery.py -b Mac-937A206F2EE63C01 -m 00000000000000000 download
   ```
   得到 `com.apple.recovery.boot`（BaseSystem.dmg + BaseSystem.chunklist，约 600MB）。
   ⚠️ 别用 gibMacOS（Recovery-Only 只认老式 RecoveryHD 包，Sequoia 不在列表里）；别用 Macmini8,1 自己的 board-id 拉 latest（该机型支持 Tahoe，可能拉到 Tahoe）；
3. U 盘格式化 **FAT32**（超 32G 用 Rufus：非可启动 + Large FAT32）；
4. `com.apple.recovery.boot` 和填好三码的 **`EFI` 文件夹**都拷到 U 盘**根目录**，并列；
5. 自检：`EFI\BOOT\BOOTx64.efi`、`EFI\OC\config.plist`、`com.apple.recovery.boot\BaseSystem.dmg`、`com.apple.recovery.boot\BaseSystem.chunklist` 都在。

---

## 4. BIOS 设置（开机 F1）

**先拍照备份每一页**（魔改 BIOS 设置丢了不好找回），再逐项对：

| 项目 | 设置 |
|---|---|
| CSM | 关（纯 UEFI） |
| Secure Boot | 关 |
| CFG Lock | 有开关就关（关了记得把 config 里 AppleXcpmCfgLock 改回 false）；没有就不管，quirk 已兜底 |
| Above 4G Decoding / XHCI Hand-off | 能开就开 |
| DVMT Pre-Allocated | 能设设 64M+（Macmini8,1 原生帧缓冲下不是硬性要求） |
| Fast Boot | 首装期关 |
| BIOS 日期 | 确认是当天（换过 CMOS 电池会回到 2017 年，导致安装器报 damaged） |
| 来电自启动（可选） | 电源菜单「电源恢复后状态」= 开机，且「增强的省电模式」= 关（打开会切待机电源致来电不自启，本机 2026-12-16 实测；关后待复测） |

**不要点「恢复默认设置」。** 改完 F10 保存。

---

## 5. 装系统

1. 插网线、DP 线、键鼠、安装 U 盘；
2. 开机反复按 **F12**，选 U 盘 UEFI 项；
3. OpenCore 菜单选 **Install macOS Sequoia**；
4. 磁盘工具 → 显示所有设备 → 选目标物理盘 → 抹掉（APFS + GUID 分区图）。**认准容量/型号，别选错盘**；
5. 开始安装。自动重启几次是正常的：**每次都从 U 盘进 OpenCore，后几次选硬盘上新出现的「macOS Installer」条目**（别选 Windows、别重选 U 盘安装项，否则看起来像无限重启）；
6. 若报「This copy of the Install macOS application is damaged」：安装器终端 `date` 看年份，多半 BIOS 时间错乱；`date 080112002024` 设到 2024-08-01 后重开安装器，并回 BIOS 改对日期；
7. 进设置向导，先不登 Apple ID，建本地管理员账户，进桌面。

> 安装全程保持网线插着、不拔 U 盘、不断电。

---

## 6. 首检（三项过关再登 iCloud）

| 检查项 | 确认方法 |
|---|---|
| 画面加速 | 关于本机 UHD 630、显存 1536MB，拖动窗口不卡 |
| 有线网 | 插网线自动获取 IP（I219LM2 + IntelMausi，实测可用） |
| 声音 | 内建输出/3.5mm/DP 音频设备已枚举（layout-id 12）；实际出声自行确认，不行试 layout 11→13→21→15（改 DeviceProperties 里 `Pci(0x1f,0x3)` 的 alc-layout-id） |
| 蓝牙 | 系统设置里蓝牙可开（HS03 内建口 + 2.5.4 Sequoia 构建 + BlueToolFixup） |
| USB | 6 个口逐个插设备有反应（映射已含，见第 8 节） |

---

## 7. EFI 落盘（脱离 U 盘启动）

1. MountEFI 挂载 macOS 盘的 EFI 分区；
2. 把 U 盘的 `EFI` 文件夹**整个拷过去**（含填了三码的 config；不要从仓库重下覆盖）；
3. 拔 U 盘重启验证能进 OpenCore 菜单；BIOS 启动顺序把 macOS 盘设第一；
4. 安装 U 盘留着别格式化，作回退用。改配置前先备份 config。

---

## 8. 收尾

### 8.1 WiFi

默认 itlwm + **HeliPort** 选 SSID（系统里显示为以太网服务）。AirportItlwm 是 Sonoma 构建，**Sequoia 上不要启用**，与 itlwm 也绝不能同时启用。Intel 网卡无 AirDrop/Handoff 等苹果生态功能，硬限制。

### 8.2 睡眠

是否秒醒未经实机确认。24 小时挂机直接关自动睡眠（系统设置 → 节能）。SSDT-GPRW-XDCI（治 XDCI 秒唤醒）在包内但默认禁用，启用前须核对实机 DSDT。

### 8.3 （可选）补全 USB3 映射

已含实测 9 口映射（蓝牙 HS03=255；6 个物理口 HS05/06/07/08/11/12 + SS01/SS02，类型 3）。其余 4 个口的 SS 人格未实测，插 USB3 设备只有 2.0 速度。补全：USB3 设备逐口插，看出现在哪个 SS 口，把确认的 SS 口加进 `USBMap.kext` 的 ports（总数 ≤15、类型标 3），重启验证。XhciPortLimit 保持关闭，不要开。2026-12-16 重启实测 9 口枚举正常（HS03 内建 + 6 个 HS 口 + SS01/SS02）。

---

## 9. 排障速查

### 9.1 黑屏

- 菜单都不显示：PickerMode 改 `Builtin`（文字菜单）。
- 选完安装器黑屏有背光：**先查 SMBIOS 是不是 Macmini8,1**（MacBookPro16,1 是实测根源）；再换另一个 DP 口、只插一根线。不要加 stolenmem / device-id 伪装 / -igfxvesa，Macmini8,1 下都不需要。

### 9.2 卡代码 / 点不亮

- 卡 CFG Lock 相关：确认 AppleXcpmCfgLock 为 true，或 BIOS 关 CFG Lock。
- 卡 `apfs_module_start`：换 USB 口插安装盘。
- 电源灯亮、风扇转、无画面、Caps Lock 无反应：多半散热器压合问题，四螺丝全退出按对角渐进重装；内存重插；别先怀疑 EFI。
- Windows 下 Edge/GitHub 黑屏（核显硬件加速冲突）：Edge 设置里关"使用硬件加速"，或 `msedge --disable-gpu` 启动验证；与 macOS 帧缓冲无关。

### 9.3 没网 / 没声音 / 蓝牙 / 睡眠秒醒

- 有线不通：确认网线与 BIOS 网卡开关；型号应为 I219LM2（VEN_8086/DEV_15B7）。
- 没声音：见第 6 节 layout 试值。
- 蓝牙找不到：USBMap.kext 是否启用；BT kext 必须是 2.5.4 + BlueToolFixup，别用旧 v2.4.0。
- 睡眠秒醒：关自动睡眠，或核对 DSDT 后启用 SSDT-GPRW-XDCI。

---

## 10. 配置速查表

| 配置项 | 值 |
|---|---|
| SMBIOS | **Macmini8,1**（三码自填） |
| 核显 | ig-platform-id `07009B3E` 原生帧缓冲，无伪装无补丁，1536MB / Metal 3 |
| 声卡 | alc-layout-id 12（DeviceProperties），备选 11→13→21→15 |
| boot-args | 空 |
| CFG Lock | AppleXcpmCfgLock = true（BIOS 能关则改 false） |
| XhciPortLimit | **false**（映射已含，不要开） |
| USB 映射 | USBMap.kext 9 口（HS03 蓝牙 255；HS05/06/07/08/11/12 + SS01/SS02 类型 3） |
| WiFi / 蓝牙 | itlwm + HeliPort；IntelBluetoothFirmware/IntelBTPatcher 2.5.4 + BlueToolFixup 2.7.2 |
| ACPI | PLUG / EC-USBX / PMC 启用；AWAC / GPRW-XDCI 禁用 |
| Picker / 安全 | Timeout 5 秒；SecureBootModel=Disabled（15.7.3 更新实测可走） |
| 系统 | 只升 Sequoia 15.x，**不要升 Tahoe（26）** |

组件版本：OpenCore 1.0.8、Lilu 1.7.2、WhateverGreen 1.7.1、VirtualSMC 1.3.8、AppleALC 1.9.8、IntelMausi 1.0.8、NVMeFix 1.1.3、RestrictEvents 1.1.6、itlwm v2.3.0、AirportItlwm v2.3.0 Sonoma 构建（禁用）、IntelBluetoothFirmware + IntelBTPatcher 2.5.4、BlueToolFixup v2.7.2、USBToolBox 1.2.0（禁用，备用）。

已知妥协：4 个口 USB3 速度待补测映射；睡眠未验证；Intel 网卡无苹果生态功能。

---

## 11. 动手前检查清单

- [ ] 三码已用 GenSMBIOS 生成 **Macmini8,1** 并填进 config（不是占位值）
- [ ] 安装 U 盘结构自检通过（EFI + com.apple.recovery.boot 在根目录）
- [ ] BIOS 已拍照备份、日期正确、没点"恢复默认设置"
- [ ] 网线已插、DP 线接好、硅脂已涂、散热器对角渐进装好
- [ ] 认准目标盘，数据有备份
