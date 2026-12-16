# P320 Tiny + QQLT 黑苹果 EFI（OpenCore 1.0.8 / macOS Sequoia 15）

- 目标机器：联想 ThinkStation P320 Tiny（机型 10MYS06B1M，主板联想 310C，Q270，魔改 BIOS，支持 9 代 U）
- CPU：QQLT（i7-9750H 转接 ES，6 核 12 线程，核显 UHD 630 原生设备 ID 3E9B）
- 目标系统：**macOS Sequoia 15.x**（实测运行 15.7.3，**不升 Tahoe 26**）
- 机型：**Macmini8,1**（⚠️ 不要用 MacBookPro16,1：9750H 虽是它的原装 CPU，但其帧缓冲 personality 与台式机 DP 输出不匹配，选完安装器黑屏有背光；换 Macmini8,1 后核显原生帧缓冲直接工作，1536MB 显存、Metal 3 加速全开，实测 2560×1440@59Hz）
- 下载：本仓库就是解压后的 EFI 文件夹原样，Code → Download ZIP，解压即得 `EFI` 文件夹；详细分步流程见同仓库的《P320-QQLT-黑苹果安装全流程.md》
- 状态：2026-12-13 实机验证——EFI 已落硬盘脱 U 盘启动，系统更新到 15.7.3 正常

---

## 实测硬件（2026-11-14 Windows 下确认 + 2026-12-13 macOS 下复核）

| 项目 | 实测结果 |
|---|---|
| 机型 / 主板 | 联想 10MYS06B1M，主板联想 310C，Q270 |
| CPU | QQLT，6 核 12 线程；Windows 显示 "Genuine 英特尔 0000 @ 2.40GHz"，0000 是 ES 版品牌字串为空，正常；macOS 识别为 6 核、超线程启用。烤机全核 2.9GHz / 约 75°C / 45W（PL1 已放开，不建议解锁功耗） |
| 内存 | 金士顿 16GB DDR4 2400MHz |
| 显卡 | Intel UHD Graphics 630，DP 输出（本机无 HDMI 口，只有 2×DP），1536MB 显存、Metal 3 |
| 无线网卡 | Intel Wireless-AC **8265**（WiFi 走 itlwm + HeliPort；蓝牙 Intel 8087:0A2B，内建口 HS03） |
| 有线网卡 | Intel **I219LM2**（0x15b7），IntelMausi 驱动，实测可用 |
| 音频 | layout-id 12，内建输出/输入与 DP 音频设备均已枚举（扬声器实际出声请装后自行确认） |
| 硬盘 | WD WDS100T2B0C 1TB NVMe；macOS 盘为 1TB（分盘双系统细节见安装流程） |
| USB | 前 2 + 后 4 共 6 个 USB 3.0 Type-A 口（前面板无 Type-C）；映射见下 |

## 功能状态（2026-12-13 实机，2026-12-16 复核）

| 功能 | 状态 | 说明 |
|---|---|---|
| 核显加速 | ✅ 可用 | UHD 630 原生帧缓冲，1536MB 显存、Metal 3，DP 输出 2560×1440@59Hz |
| 有线网 | ✅ 可用 | I219LM2 + IntelMausi |
| WiFi | ✅ 可用 | AC 8265，itlwm + HeliPort 连网（系统里显示为以太网服务） |
| 蓝牙 | ✅ 可用 | 可开启，内建口 HS03；耳机/鼠标配对稳定性未逐一实测；AirPods 配对实测通过（2026-12-16，需长按充电盒按钮进配对模式） |
| USB 口 | ✅ 可用 | 6 口 USB2 人格实测全通；9 口映射已装（SS01/SS02 两口 USB3 全速），2026-12-16 重启实测枚举正常 |
| 系统更新 | ✅ 可用 | Sequoia 小版本更新实测到 15.7.3；EFI 落硬盘脱 U 盘启动 |
| 声音 | ⏳ 待确认 | layout-id 12，内建输出/输入与 DP 音频设备已枚举；扬声器实际出声未确认 |
| 睡眠/唤醒 | ⏳ 待确认 | 是否秒醒未实测；SSDT-GPRW-XDCI 在包内默认禁用，24 小时挂机建议关自动睡眠 |
| 4 个口的 USB3 速度 | ❌ 暂不可用 | SS 人格未补测映射，插 USB3 设备只有 2.0 速度；补测方法见 USB 映射节 |
| AirDrop / Handoff / Sidecar / 通用剪贴板 / Apple Watch 解锁 | ❌ 不可用 | Intel 网卡 + itlwm 硬限制；想要只能换博通免驱卡 |
| 原生 WiFi 菜单 | ❌ 不可用 | AirportItlwm 无 Sequoia 版；社区 fork（原生菜单/AirDrop）为实验性质，未采用 |
| HDMI 输出 | ❌ 无此口 | 本机只有 2×DP，HDMI 为选配未装 |
| 风扇调速 | ❌ macOS 下不可调 | 风扇由 EC/BIOS 控制，SMC 写不进去；只能监控（Stats 等） |
| Apple Intelligence | ❌ 不可用 | Intel 平台不支持 |
| 升 Tahoe 26 | ❌ 不要升 | 本 EFI 按 Sequoia 组装 |

## 包内组件

| 组件 | 版本 | 备注 |
|---|---|---|
| OpenCore | 1.0.8 | |
| Lilu / WhateverGreen / VirtualSMC（+SMCProcessor/SMCSuperIO）/ AppleALC / IntelMausi / NVMeFix / RestrictEvents | 1.7.2 / 1.7.1 / 1.3.8 / 1.9.8 / 1.0.8 / 1.1.3 / 1.1.6 | |
| itlwm | v2.3.0 | 默认启用（WiFi，配合 HeliPort） |
| AirportItlwm | v2.3.0 Sonoma 14.4 构建 | **默认禁用，Sequoia 上不要启用**（官方无 Sequoia 版）；与 itlwm 绝不能同时启用 |
| IntelBluetoothFirmware + IntelBTPatcher | 2.5.4（Sequoia 构建） | 旧版 v2.4.0 在 Sequoia 上不可用，别降级 |
| BlueToolFixup | v2.7.2 | 修复第三方蓝牙被拒 |
| USBMap | 自制 9 口映射（codeless） | 见下节；USBToolBox + UTBDefault 保留但禁用 |
| ACPI | SSDT-PLUG / EC-USBX / PMC 启用；SSDT-AWAC / GPRW-XDCI 在包内但**禁用** | GPRW-XDCI 是治 XDCI 秒唤醒的 _PRW 热补丁，未经实机 DSDT 核对前不要启用 |

关键配置：AAPL,ig-platform-id = 07009B3E（原生帧缓冲，无 device-id 伪装、无 stolenmem/fbmem、无 connector 补丁），声卡 alc-layout-id = 12（DeviceProperties），boot-args 为空，AppleXcpmCfgLock 开，**XhciPortLimit 关**，Picker Timeout 5 秒，SecureBootModel=Disabled（15.7.3 更新实测可走）。

### USB 映射（2026-12-13 实测）

系统默认只枚举 15 个口（HS02–HS14 + SS01/SS02），SS03 起被 15 口上限截断——不定制的后果是只有 2 个口能跑 USB3 速度。本包已含实测映射 `USBMap.kext`（9 口）：

| 口 | 用途 | 类型 |
|---|---|---|
| HS03 | 蓝牙内建 | 255 |
| HS05 / HS06 / HS07 / HS08 / HS11 / HS12 | 6 个物理 A 口的 USB2 人格 | 3 |
| SS01 / SS02 | 其中 2 个口的 USB3 人格 | 3 |

其余 4 个口的 SS 人格尚未实测（需 USB3 设备逐口插拔确认对应关系），当前插 USB3 设备在那 4 个口上只有 2.0 速度。补全方法：拿 USB3 U 盘/移动硬盘逐口插，看设备出现在哪个 SS 口，把确认的 SS 口加进 USBMap.kext 的 ports（总数 ≤15），连接器类型标 3。

---

## 使用步骤

### 第 1 步：填三码（装机前必做）

config.plist 里的三码是**占位符，不能直接拿去登录 iCloud**：SystemSerialNumber=`OEM`、MLB=`GENERATE-YOUR-OWN`、SystemUUID=`OEM`、ROM=空。

1. 下载 **GenSMBIOS**（github.com/corpnewt/GenSMBIOS），运行后选 Generate SMBIOS，机型输入 **Macmini8,1**；
2. 把输出的四个值填回 config.plist 的 `PlatformInfo > Generic`（Serial / Board Serial / SmUUID / ROM，ROM 填 Data 类型）；
3. 去 checkcoverage.apple.com 查序列号：显示「无法验证购买日期 / 未激活」才是可用的；
4. 填 config 推荐用 **OCAuxiliaryTools** 或 ProperTree，别用记事本硬改。

### 第 2 步：做安装 U 盘（Windows 上操作）

走在线恢复镜像路线，**装机时 P320 必须插网线**（有线网卡开箱可用，WiFi 在安装界面里驱动不了）。

1. 准备 U 盘（≥8G，数据先备份）；
2. 装好 Python 3，下载 OpenCorePkg 1.0.8 发布包，找到 `Utilities/macrecovery/macrecovery.py`；
3. 在 `macrecovery` 目录运行：
   ```
   python macrecovery.py -b Mac-937A206F2EE63C01 -m 00000000000000000 download
   ```
   拉 Sequoia 15 恢复镜像（board-id 对应一台最高只支持到 Sequoia 的机型，`m` 后是 17 个 0），得到 `com.apple.recovery.boot` 文件夹（约 600MB）。⚠️ 别用 gibMacOS：其 Recovery-Only 只认老式 RecoveryHD 包，Sequoia 不会出现在列表里；完整安装器在 Windows 上也做不成启动盘。⚠️ 也别用 Macmini8,1 自己的 board-id 拉 latest——该机型支持 Tahoe，可能拉到 Tahoe。
4. U 盘格式化成 **FAT32**（超 32G 用 Rufus：非可启动 + Large FAT32）；
5. `com.apple.recovery.boot` 和本仓库的 **`EFI` 文件夹**都拷到 U 盘**根目录**，并列不要多套一层；
6. 自检：`EFI\BOOT\BOOTx64.efi`、`EFI\OC\config.plist`（三码已填）、`com.apple.recovery.boot\BaseSystem.dmg`、`com.apple.recovery.boot\BaseSystem.chunklist` 都在。

> ⚠️ 别用网上任何「一键黑苹果 U 盘 / 精简镜像」——只用苹果官方恢复镜像 + 本包 EFI。

### 第 3 步：BIOS 设置

| 项目 | 设置 |
|---|---|
| CSM | 关（纯 UEFI） |
| Secure Boot | 关 |
| CFG Lock | 有开关就关；没有就不管，config 里 AppleXcpmCfgLock 已开兜底（BIOS 能关的话把该 quirk 改回 false） |
| Above 4G Decoding / DVMT Pre-Allocated / XHCI Hand-off | 能开就开（DVMT 64M+）；实机未逐项回传，config 已按能跑的状态配好 |
| Fast Boot | 首装期关 |

⚠️ **不要在 BIOS 里点「恢复默认设置（Load Optimized Defaults）」**——魔改 BIOS 的 45W 功耗墙等设置会丢，动手前先拍照备份。

无人值守/来电自启动（可选）：电源菜单「电源恢复后状态」设为「开机」，同时「增强的省电模式」必须关——打开是 ErP 深度省电，会切待机电源，来电自启和网络唤醒都失效（本机 2026-12-16 实测打开时来电不自启，关后待复测）。测试时断电后等 30 秒再插电，拔插太快 EC 可能没登记到断电。

### 第 4 步：装系统

1. U 盘插上，开机 F12 选 U 盘 UEFI 项；
2. OpenCore 菜单选「Install macOS Sequoia」；
3. 安装中自动重启几次：每次都从 U 盘进 OpenCore，后几次选硬盘上新出现的「macOS Installer」条目（别选 Windows，也别重选 U 盘安装项，否则像无限重启）；
4. 若安装器报「damaged / 已损坏」：多半是 BIOS 时间不对（换过 CMOS 电池会回到 2017 年），在安装器终端先 `date` 看年份，`date 080112002024` 设到 2024-08-01 后重开安装器，并进 BIOS 把日期改回当天；
5. 进桌面后先别登 iCloud，做首检。

### 第 5 步：首检 + 收尾

1. **首检**：画面加速（UHD 630 1536MB）、有线网、声音、蓝牙、6 个 USB 口逐个插设备有反应；
2. **EFI 落盘**：MountEFI 挂载 macOS 盘 EFI 分区，把 U 盘 EFI 整个拷过去（**含你填了三码的 config**，不要从仓库重下覆盖），拔 U 盘验证能启动；安装 U 盘留着别格；
3. **WiFi**：装 HeliPort，itlwm 连网（系统里显示为以太网服务）；
4. **睡眠**：是否秒醒未经实机确认；24 小时挂机建议关自动睡眠。想试睡眠先确认再决定要不要启用 SSDT-GPRW-XDCI（须先核对实机 DSDT）。

---

## 排障速查

1. **OpenCore 菜单黑屏** → 本包已补齐 `EFI/OC/Resources`（OcBinaryData）；仍黑屏把 `Misc > Boot > PickerMode` 改 `Builtin`（文字菜单）。
2. **选完安装器黑屏有背光** → 先查 SMBIOS 是不是 Macmini8,1（MacBookPro16,1 就是这个症状的根源）；再换另一个 DP 口、只插一根线。不要加 stolenmem/device-id 伪装，Macmini8,1 下不需要。
3. **卡代码 / 早期重启** → 查 CFG Lock quirk；卡 `apfs_module_start` 换 USB 口；怀疑散热器没压好（转接板+铜盖叠层，散热器四螺丝对角 2–3 轮渐进、刚贴合有阻力停，太松太紧都点不亮）先重装散热别怀疑 EFI。
4. **没声音** → layout-id 当前 12；不行依次试 11、13、21、15（改 DeviceProperties 里 `Pci(0x1f,0x3)` 的 alc-layout-id，重启）。
5. **WiFi** → itlwm + HeliPort 是唯一路线；AirportItlwm 是 Sonoma 构建，Sequoia 上不要启用。
6. **蓝牙找不到** → 确认 USBMap.kext 已启用（蓝牙在 HS03，标 255）；BT kext 必须是 2.5.4 Sequoia 构建 + BlueToolFixup。
7. **睡眠秒醒** → 关自动睡眠最省心；或核对 DSDT 后启用 SSDT-GPRW-XDCI。

## 已知妥协

- **4 个口 USB3 速度待补全**：见 USB 映射节，补测后加进映射即可。
- **睡眠未验证**：XDCI 秒唤醒是这块板的通病，补丁在包内但默认禁用。
- **Intel 网卡无苹果生态**：AirDrop/Handoff/Sidecar/通用剪贴板/Apple Watch 解锁都用不了（itlwm 硬限制）；想要只能换博通免驱卡。
- **系统更新**：只升 Sequoia 15.x 小版本，**不要升 Tahoe（26）**。

## 版本说明

- v3.1（2026-12-16）：文档复核更新，EFI 无改动。USB 9 口映射重启实测枚举正常；蓝牙 AirPods 配对实测通过（需长按充电盒按钮进配对模式）；仓库 config 与实机逐项核对一致（仅三码占位不同）；补来电自启动 BIOS 说明（增强省电模式须关）。
- v3（2026-12-13）：实机优化版同步。SMBIOS 改 Macmini8,1（修复选安装器黑屏根源）、boot-args 清空、核显原生帧缓冲（去伪装/去 stolenmem）、蓝牙 kext 升 2.5.4 Sequoia 构建 + BlueToolFixup 2.7.2、新增实测 USBMap 9 口映射、XhciPortLimit 关闭、ACPI 启用状态按实机（PLUG/EC-USBX/PMC 开，AWAC/GPRW-XDCI 关）。系统实测 macOS 15.7.3。
- v2（2026-11-14）：按实测硬件复核重出（MacBookPro16,1 版，已被 v3 取代，勿再用）。
- 2026-11-15 修复：补齐 `EFI/OC/Resources`（OcBinaryData 469 个文件），图形 Picker 不再黑屏。

## 文件对照

- `EFI/OC/config.plist` — 主配置（三码占位，装机前填自己的）
- `EFI/OC/ACPI/` — SSDT-PLUG / EC-USBX / PMC（启用），AWAC / GPRW-XDCI（禁用，源码 .dsl 同目录）
- `EFI/OC/Kexts/` — 驱动全家桶；USBMap 为本机实测映射，AirportItlwm/USBToolBox/UTBDefault 默认禁用
- `EFI/OC/Resources/` — Picker 图形素材（OcBinaryData）
