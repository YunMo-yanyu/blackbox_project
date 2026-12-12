# Blackbox V1.1.1 · 串口与 CAN 2.0 数据记录及无线广播板

Blackbox 是一块基于 ESP32-S3 的 50 × 50 mm 四层板，面向外部开发板串口调试和经典 CAN 总线记录。板上集成 CAN 收发器、UART 电平缓冲、MicroSD 卡座和 USB Type-C 接口，可用于开发同步采集、离线记录和无线广播应用。

**本仓库发布硬件设计和打样文件。** 当前没有配套固件或预编译镜像。数据记录、Wi-Fi / BLE 广播、USB 大容量存储（MSC）读卡及活动指示灯逻辑都需要固件实现。

[查看原理图](blacbox_project/exports/release/blackbox-schematic.pdf) · [下载 Gerber](blacbox_project/exports/release/blackbox-gerber.zip) · [全部打样文件](blacbox_project/exports/release/) · [接口与接线](#接口与接线) · [首次使用](#首次使用)

> **接线前请确认版本。** 从硬件提交 `80c8764` 起，正对板端 J2 插口、元件面朝上时，**左侧 1 脚为 CAN_L，右侧 2 脚为 CAN_H**。早期版本的顺序相反。J3 的 1 脚是 **5 V 电源输入**，请勿用它给外部设备供电。

## 板卡预览

左图为元件面，右图为背面。顶层视图中，天线在上，Type-C 在左，J2 和 J3 在下。J4 卡座安装在背面，卡口朝板边。点击图片可查看原图。

| 顶层 · 3D | 底层 · 3D |
| :---: | :---: |
| [![顶层三维渲染，显示主控、USB、CAN 和串口座](blacbox_project/exports/release/blackbox-top-3D.png)](blacbox_project/exports/release/blackbox-top-3D.png) | [![底层三维渲染，显示 MicroSD 卡座](blacbox_project/exports/release/blackbox-bottom-3D.png)](blacbox_project/exports/release/blackbox-bottom-3D.png) |
| **顶层 · 2D** | **底层 · 2D** |
| [![顶层铜箔、丝印与钻孔](blacbox_project/exports/release/blackbox-top-2D.png)](blacbox_project/exports/release/blackbox-top-2D.png) | [![底层铜箔、丝印与钻孔](blacbox_project/exports/release/blackbox-bottom-2D.png)](blacbox_project/exports/release/blackbox-bottom-2D.png) |

## V1.1.1 工程维护记录

本版沿用 [V1.1](https://github.com/YunMo-yanyu/blackbox_project/commit/c9472536db22d73c39af4b3fefa0387d910462af) 的打样文件。PCB 源文件只补齐了 1 个偏好字段和 4 个显示字段，并清除了 2 条已失去父覆铜边界的旧缓存。57 个器件的位置和方向、466 段走线、120 个过孔、4 个有效覆铜区域及网表均未改变。

通过 `lceda-pro` 重新打开正式工程后，PCB 源格式错误、引用警告、DRC 违规、ERC 违规和未布线数均为 0。重新导出的 14 份 Gerber 图形、3 份钻孔程序及飞针测试数据均与 V1.1 一致。已按 V1.1 下单的板卡无需因本次修复重新打样。

## V1.1 布局与布线对比

V1.1 基于 [0f5515d](https://github.com/YunMo-yanyu/blackbox_project/tree/0f5515dc92a4854d00af5e34061be7c0c649f086/blacbox_project/exports/release) 调整了 C2、C3、C4、C6、C13、R13～R18 和 R24。其余 45 个器件的位置、方向和所在层均未改变。所有接口、安装孔、板框、天线禁布区和四层叠层保持原样。**贴片请使用 V1.1 坐标文件**，旧版坐标不再适用。

| 检查项 | 改版前 | V1.1 |
| --- | ---: | ---: |
| C3（100 nF）至 U1 供电脚 | 25.83 mm | 4.25 mm |
| C2（10 µF）至 U1 供电脚 | 23.52 mm | 7.37 mm |
| C6 至 U4 输入脚 | 6.19 mm | 4.42 mm |
| C13 至 J4 供电脚 | 9.62 mm | 2.56 mm |
| SYS_5V 累计走线 | 70.65 mm | 65.73 mm |
| USB_P / USB_N 累计走线 | 19.768 / 19.768 mm | 18.277 / 18.277 mm |
| CAN_P / CAN_N 累计走线 | 14.660 / 14.660 mm | 14.453 / 14.453 mm |
| SD_D0～D3 与 SD_CMD 合计 | 144.04 mm | 113.21 mm |
| 全板信号与电源走线合计（含地线） | 918.02 mm | 876.16 mm |
| USB 数据过孔 / 全板过孔 | 4 / 134 | 0 / 120 |

前四项按供电焊盘中心在板面上的投影距离计算。其余长度按走线中心线统计，包含分支，排除过孔孔壁和铺铜。详细数据见[校验报告](blacbox_project/exports/release/verification.json)。累计线长不能直接推算端到端时延或差分阻抗。

- **电源与 USB**　C2、C3 靠近模组 3V3 入口。D8 至 C5 改走顶层。J1 的正反插数据脚在顶层汇合，经 D1 到 U1 全程不换层。
- **CAN 与 LED**　保留 CAN_L 的两颗换层过孔，避开 J2 焊盘。三路活动灯信号在模组右侧跨过焊盘排，过孔按列对齐。
- **MicroSD**　缩短上拉支线，SD_CMD 和 SD_CD 各保留一颗过孔。SD_CLK 线宽 0.178 mm，同层异网走线边缘最小间距为 0.648 mm。J4 投影区内 18 个过孔均盖油。

## 硬件参数

| 项目 | 规格与设计 |
| --- | --- |
| 主控 U1 | ESP32-S3-WROOM-1-N16R8，16 MB Flash，8 MB Octal PSRAM，板载 PCB 天线 |
| 无线 | 2.4 GHz Wi-Fi、Bluetooth LE |
| PCB | 50 × 50 mm，四角 Ø2.8 mm 安装孔，适配 M2.5 螺钉，顶部天线区域挖空并保持四层净空 |
| 叠层 | L1 信号与 GND 铺铜 / In1 GND / In2 3V3 / L4 信号与 GND 铺铜 |
| 供电 | USB 或 J3 输入 5 V，两路各经自恢复保险丝和 SS34 肖特基二极管合路，AP2112K-3.3TRG1 稳压至 3.3 V |
| USB | 16P Type-C，ESP32-S3 原生 USB，USBLC6-2SC6 静电保护 |
| CAN | 1 路经典 CAN 2.0，ESP32-S3 TWAI + SN65HVD230DR + PESD2CAN，非隔离，R7 可选 120 Ω 终端 |
| UART | 1 路逻辑电平串口，SN74LVC1T45DBVR 发送、SN74LVC1G17DBVR 接收，TX/RX 各串联 100 Ω |
| 存储 | TF-115-BCP9 自弹式 MicroSD 卡座，立创编号 C720505，引出 SDMMC 四位总线和卡检测，也可配置 SPI |
| 人机交互 | EN、BOOT 轻触按键，4 颗 KT-0603G 绿色 LED，限流电阻均为 1 kΩ |

## 接口与接线

以下方向均以**本板**为参照。J2、J3 为 JST GH 系列 1.25 mm 板端座。请先找板上的 1 脚圆点，再核对线束导通关系。从线束背面观察时左右容易看反。

### J1 · USB Type-C

| 接点 | 网络 | 板内连接 |
| --- | --- | --- |
| A4、A9、B4、B9 | USB_VBUS | 5 V 输入，经 F1、D7 供电，R3/R4 分压接 GPIO16 检测 VBUS |
| A1、A12、B1、B12 及外壳 | GND | 公共地 |
| A5 / B5 | CC1 / CC2 | 各通过 5.1 kΩ 下拉到地 |
| A6、B6 | USB_P（D+） | 经 D1 接 GPIO20 |
| A7、B7 | USB_N（D−） | 经 D1 接 GPIO19 |
| A8、B8 | SBU1、SBU2 | 未连接 |

使用支持数据传输的 USB 线。J1 直接连接主控原生 USB，下载和应用程序可见的 USB 设备类型取决于启动模式及固件。电源按 5 V 设计，无高压 PD 协商电路。

### J2 · CAN，GH 2P

**元件面朝上，正对板端插口看，左 L、右 H。** 板端型号为 `SM02B-GHS-TB(LF)(SN)`。

| 脚号 | 位置 | 信号 | PCB 网络 | 收发器端 |
| --- | --- | --- | --- | --- |
| 1 | 左，圆点侧 | CAN_L | CAN_N | U5.6 |
| 2 | 右 | CAN_H | CAN_P | U5.7 |

- CAN_H 接对端 H，CAN_L 接对端 L。J2 只有两根信号线，无供电和地脚。非隔离连接需确认两端有合适的地参考，必要时通过 J3.2 共地。
- **R7 默认不焊（DNP）**。接入已有两端终端的总线时保持空置。仅当本板位于总线末端且该端缺少终端时，才焊接 120 Ω、0603 电阻（C22787）。
- 只监听时，将 TWAI 配置为监听模式，并将 GPIO21 置高，使 U5 的驱动器关闭、接收器保持工作。R23 将该脚下拉，复位时硬件默认允许收发。接入在用总线前，先在测试总线上验证启动过程。

### J3 · 外部串口与供电，GH 4P

板端型号为 `SM04B-GHS-TB(LF)(SN)`。从圆点侧开始依次为 **5V、GND、TX、RX**。

| 脚号 | 信号 | 方向 | 接线方法 |
| --- | --- | --- | --- |
| 1 | GH_5V_IN | 输入 | 接外部稳压 5 V，经 F2、D8 合路。使用 USB 供电时可悬空 |
| 2 | GND | 公共地 | 接外部开发板 GND |
| 3 | GH_TX | 输出 | 接对端 RX，来自 GPIO17，R10 将 TX_VIO 固定为 3.3 V |
| 4 | GH_RX | 输入 | 接对端 TX，经 U7 缓冲后送入 GPIO18，支持 3.3 V 或 5 V 逻辑输入 |

只采集对端发送的数据时，连接 **对端 TX → J3.4、对端 GND → J3.2** 即可，另行给本板供电。需要双向通信时再连接 J3.3，并确认对端 RX 能识别 3.3 V 高电平。请勿直接接入 RS-232 正负电压或 RS-485 差分线。

### J4 · MicroSD，底层

| 卡座脚号 | SDMMC 信号 | 主控或电源 | SPI 模式 |
| --- | --- | --- | --- |
| 1 | DAT2 | GPIO12 | 不使用 |
| 2 | DAT3 | GPIO13 | CS |
| 3 | CMD | GPIO9 | MOSI |
| 4 | VDD | 3V3 | 供电 |
| 5 | CLK | GPIO8 | SCLK |
| 6 | VSS | GND | 地 |
| 7 | DAT0 | GPIO10 | MISO |
| 8 | DAT1 | GPIO11 | 不使用 |
| 9 | CD | GPIO14 | 卡检测，外部 10 kΩ 上拉 |
| 10～13 | 金属壳固定脚 | GND | 外壳接地 |

C12、C13 为卡座提供 10 µF 和 100 nF 去耦。开外壳时应为卡片插入、按压弹出及背面座体预留空间。

## 固件引脚速查

下表使用 ESP32-S3 的 GPIO 编号。模组物理焊盘号见[原理图第 3 页](blacbox_project/exports/release/blackbox-schematic.pdf#page=3)。

| 功能 | GPIO / 引脚 | 说明 |
| --- | --- | --- |
| TWAI TX / RX | GPIO4 / GPIO5 | 分别接 U5 的 D、R |
| CAN 模式 | GPIO21 | U5.8（RS），低电平正常收发，高电平只接收 |
| UART TX / RX | GPIO17 / GPIO18 | 对应 J3.3 / J3.4 |
| USB D− / D+ / VBUS 检测 | GPIO19 / GPIO20 / GPIO16 | GPIO16 接分压网络 |
| SD CLK / CMD / CD | GPIO8 / GPIO9 / GPIO14 | 卡时钟、命令、检测 |
| SD DAT0～DAT3 | GPIO10 / GPIO11 / GPIO12 / GPIO13 | 按 DAT0 到 DAT3 排列 |
| D3 PWR | 3V3 | 电源指示，硬件直连 |
| D4 CAN / D5 UART / D6 SD | GPIO6 / GPIO7 / GPIO15 | 输出低电平点亮，高电平熄灭 |
| SW1 EN / SW2 BOOT | EN / GPIO0 | 按下拉低，分别用于复位和选择启动模式 |

## 打样与装配

请使用 [`blacbox_project/exports/release/`](blacbox_project/exports/release/) 中的同一套文件。仓库保留了历史导出，早期版本的 CAN 引脚顺序不同，请勿混用。

| 文件 | 用途 |
| --- | --- |
| [Gerber ZIP](blacbox_project/exports/release/blackbox-gerber.zip) | 嘉立创 EDA 原生导出，包含四层铜、阻焊、丝印、锡膏、板框及钻孔，直接上传制板 |
| [独立钻孔 ZIP](blacbox_project/exports/release/blackbox-drill.zip) | 单独复核金属化孔、非金属化孔和过孔，Gerber 包已包含 |
| [BOM XLSX](blacbox_project/exports/release/blackbox-BOM.xlsx) | 采购与贴片用料，含立创商城编号 |
| [CPL CSV](blacbox_project/exports/release/blackbox-CPL.csv) · [完整坐标 TSV](blacbox_project/exports/release/blackbox-coordinates.tsv) | SMT 贴片坐标，TSV 为 UTF-16 编码 |
| [五页原理图 PDF](blacbox_project/exports/release/blackbox-schematic.pdf) | 功能总览、电源与 USB、主控、CAN 与 UART、MicroSD 与指示灯 |
| [PCB 网表 JSON](blacbox_project/exports/release/blackbox-pcb-netlist.json) · [校验报告](blacbox_project/exports/release/verification.json) | 核对引脚连接、设计规则与发布检查结果 |
| [SHA256SUMS](blacbox_project/exports/release/SHA256SUMS) | 检查下载文件完整性 |

1. **制板**。上传 Gerber ZIP，确认识别为 50 × 50 mm 四层板。预览顶边天线挖空、四角安装孔及 Type-C 定位槽，核对内层顺序。板厚和阻抗参数请结合板厂实际叠层确认。
2. **贴片**。上传 BOM 和 CPL，核对 56 个实装位号。R7 默认不装，J4 位于底层，需要安排双面贴装或背面手焊。检查 D7/D8 极性、J2/J3 的 1 脚方向以及 J4 的开口朝向。
3. **装配**。保持天线前方及上下方远离金属外壳和线束，确认 J4 下方过孔盖油。手焊后检查 Type-C 细间距焊盘和模组接地焊盘。

## 首次使用

1. **上电检查**。断电检查 5 V、3V3 与 GND 之间有无短路。先不接外设，仅通过 J1 供电，检查 D3，并用万用表确认 U4 输出约为 3.3 V。
2. **下载固件**。用数据线连接电脑和 J1。按住 SW2（BOOT），按下并松开 SW1（EN），再松开 SW2。使用适配 ESP32-S3 的固件和下载工具烧录，完成后按 EN 重启。Flash 和 PSRAM 设置见上方硬件参数。
3. **验证串口**。先接 GND 和对端 TX，配置相同的波特率、数据位、校验位及停止位，用已知字符串核对接收数据。
4. **验证 CAN**。确认总线速率、终端配置及左右线序，优先在测试总线上以只听模式接收已知报文。仅有发送节点和只听节点时，需另有正常节点提供 ACK。
5. **验证存储**。先测试插卡检测、挂载、写入和回读，再开启连续记录。若固件提供 USB MSC，切换前先停止记录、刷新缓存并卸载本地文件系统。电脑安全弹出后，再由固件重新挂载，避免两端同时写卡。

## 工程与验证

仓库名为 `blackbox_project`，EDA 源工程保留原始拼写 **`blacbox_project`**。请完整保留工程目录结构，在嘉立创 EDA 专业版中打开 [blacbox_project.eprj3](blacbox_project/blacbox_project.eprj3)。[原理图源文件](blacbox_project/sch/Schematic1/)和 [PCB 源文件](blacbox_project/pcb/PCB1.epcb2) 均随仓库提供。

在 Linux 下可克隆仓库并校验全部发布文件：

```bash
git clone https://github.com/YunMo-yanyu/blackbox_project.git
cd blackbox_project/blacbox_project/exports/release
sha256sum -c SHA256SUMS
```

V1.1.1 重新导出的 PCB 网表与 V1.1 逐字节一致，原理图与 PCB 的 40 个网络、183 个已连接引脚和 57 个器件选型一致。原生 Gerber 未作二次裁切，正反面丝印与阻焊开窗交叠面积为 0，四层未检出孤立铜区。

单独校验 `PCB1.epcb2` 时，CLI 保留 1 条信息级提示 `REF_UNVERIFIABLE`，表示单文件检查无法解析跨文档的 `META.board` 引用。对应文档在工程内。尚无实板通信、无线性能、连续写卡或阻抗实测结果。

### 参考资料

- [乐鑫 ESP32-S3-WROOM-1 模组手册](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf) · [ESP32-S3 下载模式说明](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html)
- [TI SN65HVD230 收发器手册](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf) · [TI SN74LVC1G17 输入缓冲器手册](https://www.ti.com/lit/ds/symlink/sn74lvc1g17.pdf)
