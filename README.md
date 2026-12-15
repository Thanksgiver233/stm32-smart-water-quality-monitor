# STM32 Smart Water Quality Monitoring System / 基于 STM32 的智能水质监测系统

[![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-03234B?logo=stmicroelectronics)](./HARDWARE.md)
[![IoT](https://img.shields.io/badge/IoT-ESP8266--01S%20%2B%20Gizwits-2E8B57)](./docs/QUICKSTART.md)
[![IDE](https://img.shields.io/badge/IDE-Keil%20MDK--ARM%205-0091BD)](./firmware/MDK-ARM)
[![EDA](https://img.shields.io/badge/EDA-EasyEDA%20(立创EDA)-1A73E8)](./hardware)
[![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE)

> **全栈开源硬件与嵌入式固件参考工程**：集多参数实时传感、DMA 高效采样、本地 OLED 中文交互、片内 Flash 掉电保存、声光超限报警与机智云（Gizwits）Wi-Fi 远程监控于一体，附完整立创 EDA 原理图/双层 PCB 与实验误差验证数据。

---

## 📖 项目简介（中文）

本项目是一套基于 **STM32F103C8T6** 与 **ESP8266-01S** 的智能水质在线监测系统，面向家庭饮用水检测、水产养殖监控、小型农田灌溉及嵌入式物联网教学实验，以低成本、高集成方案替代传统人工采样与离线化验。

硬件集成 **DS18B20** 防水测温、**TS300B** 浊度、**E-201** 复合电极 pH 与 **TDS** 电导率四路传感，通过 12 位 ADC 配合 DMA 循环扫描实现多指标实时采集与换算；本地配备 0.96 英寸 OLED 中文屏与四键菜单，支持阈值在线设定、片内 Flash 掉电保存及蜂鸣器+LED 声光告警；云端对接**机智云**，支持 SoftAP、AirLink 与离线模式，实现 APP 1 秒级同步。

仓库完整归档 Keil 固件、立创 EDA 原理图/双层 PCB 及实测报告（最大误差：水温 0.6 ℃、浊度 5 NTU、pH 0.10、TDS 11 ppm），开箱可复现。觉得有帮助欢迎 Star 支持！

---

## 🌍 Project Overview (English)

This repository provides a complete, open-hardware and embedded firmware solution for real-time water quality monitoring built on the **STM32F103C8T6** microcontroller and an **ESP8266-01S** Wi-Fi module. Tailored for domestic drinking water inspection, small-scale aquaculture ponds, agricultural irrigation checks, and university embedded-IoT courses, the system replaces labor-intensive manual sampling and delayed laboratory assays with continuous, low-cost, cloud-connected sensing.

The hardware integrates four core probes: a waterproof stainless-steel **DS18B20** 1-Wire digital temperature sensor, a **TS300B** optical turbidity module, an **E-201** composite glass-electrode pH probe, and an analog **TDS** conductivity sensor. Using the STM32's 12-bit ADC in continuous scan mode paired with circular DMA, the firmware acquires multi-channel analog readings with minimal CPU overhead and runs calibrated linear and third-order polynomial conversion models on chip. For local interaction, a 0.96-inch 128×64 I²C OLED display renders live Chinese-language readouts alongside an intuitive four-button menu for adjusting custom alarm thresholds, which are persisted across power cycles in internal Flash memory. Whenever temperature, turbidity, pH, or TDS crosses its configured limit, a transistor-driven 5 V buzzer and warning LED trigger immediate audio-visual alerts.

For remote monitoring, the firmware embeds the **Gizwits (机智云)** IoT protocol stack over USART2 (9600 bps) with a 1 ms timer heartbeat, supporting three startup modes—SoftAP provisioning, AirLink broadcast pairing, and offline local-only operation—while streaming all four telemetry data points to a mobile app at 1-second intervals. Beyond modular Keil MDK-ARM C firmware (verified at ~27.7 KB Flash and ~3.3 KB RAM with zero build errors), this repository packages EasyEDA (立创EDA) schematic and two-layer PCB JSON source files, detailed hardware pinouts, and experimental accuracy benchmarks across 28 real test samples (maximum measured errors: 0.6 °C for temperature, 5 NTU for turbidity, 0.10 for pH, and 11 ppm for TDS). Whether you are reproducing a full-stack STM32 IoT node, studying electrochemical and optical sensor calibration, or building a custom water-analytics platform, this clean, grounded project offers a ready-to-use foundation. If it helps your learning or engineering work, please star the repository!

---

## ✨ 核心功能与亮点

| 模块 | 实际实现特性（均基于仓库源码与硬件文件核验） |
| :--- | :--- |
| **四参数同步采集** | `DS18B20`（单总线，PB1）+ `TS300B` 浊度（PA6）+ `E-201` pH（PA7）+ `TDS` 电导率（PA5） |
| **DMA 循环零干预采样** | `ADC1` 独立扫描连续转换 + `DMA1_Channel1` 循环模式，3 通道 55.5 周期采样，降低 CPU 轮询开销 |
| **本地 OLED 中文交互** | 0.96" 128×64 I²C OLED（PB6/PB7，地址 `0x78`），实时显示四项参数，支持参数设置界面选中项反白高亮 |
| **阈值掉电存储** | 4 枚独立低电平按键（PC13/PC14/PC15/PA0）在线调整 5 项阈值（水温、浊度、pH 下/上限、TDS），按 `KEY4` 写入片内 Flash（校验位 `set_code[19] == 66`） |
| **声光双重超限报警** | `TIM2` 定时中断（0.5 s 周期）驱动 `PB12` 经 `S8550` 三极管控制 5 V 蜂鸣器与报警 LED，任一指标越限自动触发 |
| **多模式 Wi-Fi 云端同步** | 集成机智云协议栈（`USART2` 9600 bps + `TIM3` 1 ms 心跳），支持 **跳过配网离线模式 / SoftAP 热点配网 / AirLink 一键配网**，上报周期 `1000 ms` |
| **软硬件全栈可复现** | 同时提供 Keil μVision5 固件工程、立创 EDA 原理图/双层 PCB JSON 及完整技术文档（原技术文档全文未公开） |

---

## 📊 实测性能指标

基于 原技术文档 第 5 章实测数据（对比温度计、光电浊度计、0.01 分辨率 pH 计、便携电导率仪，共 4 组 28 个实测样本；详细数据与公式推导见 [`SCIENCE.md`](./SCIENCE.md)）：

| 监测参数 | 传感器型号 | 实测样本范围 | 最大绝对误差 | 实测响应时间 | 默认报警阈值（固件 `begin_code`） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **水温** | DS18B20（防水不锈钢） | 4.8 – 61.3 ℃ | `0.6 ℃` | `< 30 s` | `> 30 ℃`（可调 0–80 ℃） |
| **浑浊度** | TS300B | 0 – 1877 NTU | `5 NTU` | `< 20 s` | `> 500 NTU`（可调 0–2000 NTU） |
| **pH 值** | E-201 复合电极 | 4.00 – 11.05 | `0.10` | `< 50 s` | `<= 4` 或 `>= 10`（可调 0–14） |
| **TDS 电导率** | 模拟 TDS 传感器 | 300 – 1167 ppm | `11 ppm` | `< 40 s` | `> 500 ppm`（固件可调上限 1000 ppm） |

---

## 🏗️ 系统架构与技术栈

```text
[传感器层]  DS18B20 (PB1, 1-Wire) ──┐
            TS300B 浊度 (PA6, ADC)  ├──► [主控层] STM32F103C8T6 (72MHz Cortex-M3)
            E-201 pH    (PA7, ADC)  │      ├── ADC1 + DMA1 循环采集 + 标定换算
            TDS 传感器  (PA5, ADC)  ┘      ├── 片内 Flash 阈值掉电持久化
                                           ├── 4×独立按键 (PC13/14/15, PA0)
                                           ├── 0.96" OLED 显示 (PB6/PB7, 软件 I²C)
                                           ├── 声光报警电路 (PB12 → S8550 → 蜂鸣器 + LED)
                                           └── USART2 (PA2/PA3, 9600bps) ──► ESP8266-01S (GAgent)
                                                                                   │ Wi-Fi (SoftAP / AirLink)
                                                                                   ▼
                                                                       机智云 (Gizwits) + 手机 APP
```

- **硬件平台**：STM32F103C8T6（ARM Cortex-M3，8 MHz HSE + 32.768 kHz LSE）、ESP8266-01S Wi-Fi 模块、0.96" OLED（SSD1315）、AMS1117 5V→3.3V 稳压、Type-C 5V 供电、双层 PCB（立创 EDA 标准版 6.5.39）
- **嵌入式软件**：C 语言（ARMCC V5.06）、STM32F10x 标准外设库（StdPeriph_Driver + CMSIS CM3）、机智云 MCU 协议栈（Protocol v00000004 / P0 v00000002）、环形缓冲区（RingBuffer）
- **开发与构建工具**：Keil μVision5（`MDK-ARM 5.23+`，`Keil.STM32F1xx_DFP 2.4.0`）、ST-LINK / J-Link、CH340C（ESP8266 烧录）、立创 EDA
- **已验证编译资源占用**（原构建日志 `2025-04-18`）：`Code = 24,100 B`、`RO-data = 3,668 B`、`RW-data = 232 B`、`ZI-data = 3,048 B`（Flash ≈ 27.7 KB，RAM ≈ 3.28 KB）

---

## 📁 目录结构

```text
stm32-smart-water-quality-monitor/
├── README.md                          # 项目主说明（中英双语简介、架构、指标与导航）
├── SCIENCE.md                         # 科学背景、传感原理、数学标定方程与实测误差分析
├── HARDWARE.md                        # 硬件电路说明、完整引脚映射表与立创EDA导入指南
├── CONTRIBUTING.md                    # 开源协作与代码/硬件提交规范
├── CHANGELOG.md                       # 版本演进记录
├── LICENSE                            # MIT License（第三方库遵循各自原始许可，见文件内说明）
├── .gitignore                         # Keil MDK-ARM 与 EDA 临时文件忽略规则
├── firmware/                          # STM32 固件工程（已清理 Obj/List 编译缓存）
│   ├── Gizwits/                       # 机智云物联网协议与产品回调接口
│   ├── Libraries/                     # STM32F10x CMSIS 与标准外设驱动库
│   ├── MDK-ARM/                       # Keil μVision5 工程文件（Project.uvprojx）
│   ├── USER/                          # 活跃应用与外设驱动（main, adc, ds18b20, OLED_I2C, flash, timer, usart2 等）
│   ├── Utils/                         # 环形缓冲区与数据点编解码工具
│   ├── legacy_unused_drivers/         # 原压缩包中未参与编译的模板驱动归档（保留溯源）
├── hardware/                          # 硬件设计源文件（立创 EDA 标准版 JSON）
│   ├── schematic/                     # 原理图 JSON
│   └── pcb/                           # 双层 PCB JSON
└── docs/                              # 文档目录
    ├── QUICKSTART.md                  # 编译、烧录、ESP8266 配网与校准操作指南
    ├── images/                        # 自技术文档.doc 提取的实物照片与实测截图
```

---

## 📷 实物展示

以下照片提取自原技术文档内嵌图片（原技术文档全文未公开，以防论文抄袭，作者自存）（完整提取图集见 [`docs/images/`](./docs/images/)）：

![整体智能水质监测系统完整实物及各部分标注](./docs/images/system-overview-annotated.jpg)

| 模块实物 | 实测场景 |
| :---: | :---: |
| ![DS18B20](./docs/images/ds18b20-sensor.jpg) | ![测量自来水水温](./docs/images/test-water-temperature.jpg) |
| ![TS300B](./docs/images/ts300b-sensor.jpg) | ![测量混合液体浊度](./docs/images/test-turbidity-mixture.jpg) |
| ![PH传感器模块](./docs/images/ph-sensor-module.jpg) | ![测量 PH=4.00 校正缓冲液](./docs/images/test-ph-buffer-4.jpg) |
| ![TDS传感器模块](./docs/images/tds-sensor-module.jpg) | ![测量标准 TDS 电导率溶液](./docs/images/test-tds-standard.jpg) |

机智云 APP 远程显示与超限报警实拍见 `docs/images/app-water-temperature.jpg`、`docs/images/test-hot-water-alarm.jpg`。

---

## 🚀 快速开始

> 完整图文步骤、安全配置与排错指南请阅读 [`docs/QUICKSTART.md`](./docs/QUICKSTART.md)。

1. **克隆仓库**
   ```bash
   git clone https://github.com/Thanksgiver233/stm32-smart-water-quality-monitor.git
   cd stm32-smart-water-quality-monitor
   ```
2. **配置机智云凭证（重要）**
   - 在 `firmware/Gizwits/gizwits_protocol.h` 中，将 `PRODUCT_KEY` 与 `PRODUCT_SECRET` 替换为你自己在机智云开发者中心创建的产品密钥（数据点：`shuiwen`、`zhuodu`、`ph`/`PH`、`TDS`）。
3. **编译与烧录 STM32 固件**
   - 使用 **Keil μVision5**（已安装 `Keil.STM32F1xx_DFP`）打开 `firmware/MDK-ARM/Project.uvprojx`。
   - 点击 **Rebuild** 编译生成 `.hex`，通过 **ST-LINK** 或 **J-Link** 烧录至 STM32F103C8T6。（仓库不提供预编译固件：预编译二进制会内嵌编译时的机智云密钥，请用自己的密钥自行编译。）
4. **ESP8266-01S 烧录与上电配网**
   - 使用 CH340C 为 ESP8266-01S 烧录机智云 GAgent 固件并插入主板。
   - 上电进入 `Device Starting` 界面后按键选择模式：
     - `KEY2`：跳过配网（纯本地 OLED 监测与报警）
     - `KEY3`：SoftAP 热点配网（连接 `XPG-GAgent-*`，默认密码 `123456789`）
     - `KEY4`：AirLink 一键配网（配合 2.4 GHz Wi-Fi 与机智云 APP）

---

## 🎯 适用场景

- **家庭与校园饮用水监测**：快速检测自来水、净水器出水及桶装水的 pH、TDS 与浑浊度。
- **小型水产养殖与水族箱监控**：实时监控水温与水质恶化，超限声光提醒并支持手机远程查看。
- **农业灌溉水源巡检**：低成本部署于蓄水池或灌溉渠，防范高浊度或酸碱异常水体入田。
- **高校嵌入式与物联网课程/毕设参考**：涵盖 STM32 ADC+DMA、I²C/1-Wire 驱动、Flash 持久化、机智云接入与双层 PCB 设计的完整闭环案例。

---

## ⚠️ 已知工程细节与待补充占位项

为严格忠实于原始压缩包内容，以下工程差异与缺失信息在此明确标注，未做编造：

1. **代码与文档细微差异**：
   - **pH 校正公式**：`技术文档.doc` 记载为 $\text{pH} = -5.7541 \cdot V + 16.654$，而 `firmware/USER/main.c` 实际代码为 `PH = PH * (-5.7541) + 16.654 + 15`（含实测经验偏置，更换电极后建议按标准缓冲液重新标定）。
   - **Flash 地址与启动文件**：目标芯片为 `STM32F103C8`（标准 64 KB Flash），但原工程选用 `startup_stm32f10x_hd.s`，且 `flash.c` 写入地址为 `0x0801F800`–`0x0801FFFF`（位于 128 KB 尾部区域，利用了常见 C8T6 隐藏 128 KB Flash 特性；若在严格 64 KB 批次芯片上运行，建议改至 `0x0800FC00`）。
   - **TDS 阈值上限**：`技术文档.doc` 写为 `0–2000 ppm`，`main.c` 按键逻辑上限为 `999/1000 ppm`。
2. **待仓库维护者补充的占位信息**：
   - 作者 / 维护者：GitHub [@Thanksgiver233](https://github.com/Thanksgiver233)，问题反馈请走仓库 Issue（真实姓名与邮箱暂不公开）
   - GitHub 仓库：https://github.com/Thanksgiver233/stm32-smart-water-quality-monitor
   - 开源许可证：MIT License（已定，见 `LICENSE`；第三方库遵循各自原始许可）
   - 元器件 BOM：已从立创 EDA 原理图 JSON 提取全部 29 个位号，见 `hardware/BOM_extracted_from_easyeda.csv`；电阻 R1–R7 精确阻值已补入 `HARDWARE.md`（供应商编号原理图未填的仍为空）
   - 实物照片与 APP 截图：已从原技术文档提取至 `docs/images/` 并在上方「实物展示」中引用；运行演示视频仍待补充。
   - 原技术文档全文（论文）不公开：为防抄袭，仓库不含原技术文档与文件说明全文，需要查阅请联系作者。
   - Proteus 仿真：本项目**没有** Proteus 仿真工程（作者确认），系统验证以实物调试与第 5 章实测数据为准，请勿按「待补充仿真文件」理解。

---

## 📚 文档导航

- [`SCIENCE.md`](./SCIENCE.md) — 科学背景、传感物理化学原理、数学换算模型、实测误差分析与研究价值
- [`HARDWARE.md`](./HARDWARE.md) — 硬件系统架构、STM32 引脚定义、电源/报警电路与立创 EDA 文件说明
- [`docs/QUICKSTART.md`](./docs/QUICKSTART.md) — 编译环境配置、烧录、机智云配网与电极校准指南
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — 贡献指南与提交流程
- [`CHANGELOG.md`](./CHANGELOG.md) — 版本变更记录
