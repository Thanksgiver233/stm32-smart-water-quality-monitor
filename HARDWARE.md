# HARDWARE — 硬件系统架构、引脚映射与 PCB 说明

本文档基于 `hardware/schematic/smart_water_quality_schematic_easyeda.json`、`hardware/pcb/smart_water_quality_pcb_easyeda.json`、原技术文档 第 3 章及固件源码（`firmware/USER/main.h`、`adc.c`、`ds18b20.h`、`OLED_I2C.h`、`usart2.c`）整理而成。

---

## 1. 硬件总体构成

主板为基于 **立创 EDA（EasyEDA 标准版 6.5.39）** 设计的双层 PCB（布线遵循 3W 原则并铺铜，经 DRC 检查），集成了以下硬件子模块：

1. **主控核心**：STM32F103C8T6 最小系统板（DIP-40 排母插接），板载 8 MHz 高速外部晶振（HSE）与 32.768 kHz 低速晶振（LSE），配 10 kΩ 上拉电阻 + 1 µF 电容构成的上电复位电路。
2. **电源与滤波电路**：
   - 2-pin Type-C 接口接入 5 V 直流电源；
   - 6 脚自锁开关（`SW8*8`）作为系统总电源开关；
   - `AMS1117`（SOT-223 封装）线性稳压器将 5 V 降压至 3.3 V，为 OLED 与 ESP8266-01S 供电；
   - 两组 `16V 100 µF` 直插铝电解电容 + `104`（0.1 µF）瓷片电容构成电源与 Wi-Fi 模块去耦滤波；
   - 电源指示 LED。
3. **四路水质传感器接口**：
   - **水温**：防水不锈钢封装 DS18B20（3P XH2.54 端子，DQ 上拉电阻）；
   - **浑浊度**：TS300B 浊度传感器模块（3P XH2.54 端子）；
   - **pH 值**：E-201 复合电极 pH 传感器模块（6P XH2.54 端子，仅使用 `Po`、`V`、`G` 引脚，`To`/`Do` 悬空）；
   - **TDS**：模拟 TDS 电导率传感器模块（`Ao`、`VCC`、`GND`）。
4. **本地人机交互**：
   - 0.96 英寸 128×64 4 针 I²C OLED 显示屏（文档标明驱动芯片为 SSD1315，I²C 从机地址 `0x78`）；
   - 4 枚低电平触发独立轻触按键（`SW-2`）。
5. **声光报警电路**：
   - `S8550` PNP 功率三极管驱动 5 V 有源蜂鸣器，并联报警指示 LED，由 STM32 `PB12` 低电平触发。
6. **无线通信模块**：
   - `ESP8266-01S`（8P 2.54 mm 排母插接），独立 3.3 V 滤波供电，通过 USART2 与主控通信。

---

## 2. STM32F103C8T6 完整引脚映射表

以下引脚映射已与固件源码逐一交叉核对：

| 功能模块 | 模块引脚 | STM32 引脚 | 外设 / 电气模式 | 对应源码文件 |
| :--- | :--- | :---: | :--- | :--- |
| **TDS 传感器** | `Ao` | `PA5` | `ADC1_IN5`（模拟输入，DMA Rank 3） | `firmware/USER/adc.c` |
| **TS300B 浊度** | `D` / 模拟输出 | `PA6` | `ADC1_IN6`（模拟输入，DMA Rank 1） | `firmware/USER/adc.c` |
| **E-201 pH 模块** | `Po` | `PA7` | `ADC1_IN7`（模拟输入，DMA Rank 2） | `firmware/USER/adc.c` |
| **DS18B20 水温** | `DQ` | `PB1` | 1-Wire 单总线双向 GPIO（外接上拉） | `firmware/USER/ds18b20.h` |
| **0.96" OLED** | `SCL` | `PB6` | 软件模拟 I²C 时钟 | `firmware/USER/OLED_I2C.h` |
| **0.96" OLED** | `SDA` | `PB7` | 软件模拟 I²C 数据 | `firmware/USER/OLED_I2C.h` |
| **ESP8266-01S** | `RXD` | `PA2` | `USART2_TX`（复用推挽，9600 bps） | `firmware/USER/usart2.c` |
| **ESP8266-01S** | `TXD` | `PA3` | `USART2_RX`（浮空输入，9600 bps） | `firmware/USER/usart2.c` |
| **按键 1（设置/切换）** | 信号脚 | `PC13` | `GPIO_Mode_IPU`（低电平触发） | `firmware/USER/main.h` |
| **按键 2（加 / 跳过配网）** | 信号脚 | `PC14` | `GPIO_Mode_IPU`（低电平触发） | `firmware/USER/main.h` |
| **按键 3（减 / SoftAP）** | 信号脚 | `PC15` | `GPIO_Mode_IPU`（低电平触发） | `firmware/USER/main.h` |
| **按键 4（保存 / AirLink）** | 信号脚 | `PA0` | `GPIO_Mode_IPU`（低电平触发） | `firmware/USER/main.h` |
| **声光报警（蜂鸣器+LED）** | 控制极 | `PB12` | `GPIO_Mode_Out_PP`（经 S8550 驱动，初始高电平关闭） | `firmware/USER/main.c` |

> **注**：`firmware/USER/main.h` 中另有 `#define water_pump_out PAout(15)` 宏定义，但在实际 `main.c` 逻辑及原理图中未接水泵执行机构，属于模板遗留定义。

---

## 3. 立创 EDA（EasyEDA）工程导入说明

仓库已提供完整原始 JSON 设计文件：
- 原理图：`hardware/schematic/smart_water_quality_schematic_easyeda.json`
- 双层 PCB：`hardware/pcb/smart_water_quality_pcb_easyeda.json`

**打开步骤**：
1. 打开 [立创 EDA 标准版](https://lceda.cn/editor)（网页端或桌面客户端，原工程版本 `6.5.39`）。
2. 在菜单栏选择 **文件 → 打开 → 立创 EDA...**，分别导入上述原理图与 PCB JSON 文件即可查看网络标号、导出 Gerber 制板文件及完整 BOM 表。

---

## 4. 关键物料清单（BOM）与缺失占位说明

以下清单基于 `技术文档.doc` 与原理图 JSON 整理；电阻精确阻值已于 2026-12-09 从立创 EDA 原理图 JSON 逐位号提取核对（完整 29 位号提取表见 `hardware/BOM_extracted_from_easyeda.csv`），原理图中未填写的供应商编号仍为空：

| 序号 | 器件名称 / 型号 | 封装 / 规格 | 数量 | 备注 |
| :---: | :--- | :--- | :---: | :--- |
| 1 | STM32F103C8T6 最小系统板 | DIP-40 排母座 | 1 | 主控 MCU |
| 2 | ESP8266-01S Wi-Fi 模块 | 2×4P 2.54 mm 排母 | 1 | 需预烧录机智云 GAgent 固件 |
| 3 | 0.96 英寸 I²C OLED 模块 | 4P 排针（SSD1315，128×64） | 1 | 供电 3.3 V |
| 4 | DS18B20 防水温度传感器 | 不锈钢探头 + XH2.54-3P | 1 | 配上拉电阻 |
| 5 | TS300B 浊度传感器模块 | 含探头 + XH2.54-3P | 1 | 模拟输出接 PA6 |
| 6 | E-201 复合电极 pH 传感器模块 | 含 BNC 电极 + XH2.54-6P | 1 | `Po` 接 PA7 |
| 7 | TDS 电导率传感器模块 | 含防水探头 | 1 | `Ao` 接 PA5 |
| 8 | AMS1117-3.3 稳压芯片 | SOT-223 | 1 | 5 V 转 3.3 V |
| 9 | S8550 PNP 三极管 | TO-92 | 1 | 驱动蜂鸣器 |
| 10 | 5 V 有源蜂鸣器 | 直插 | 1 | 报警发声 |
| 11 | 铝电解电容（16 V / 100 µF） | 直插 | 2 | 电源与 Wi-Fi 滤波 |
| 12 | 瓷片电容（104 / 0.1 µF） | 直插 | 2 | 高频去耦滤波 |
| 13 | 独立轻触按键 | SW-2 | 4 | KEY1–KEY4 |
| 14 | 6 脚自锁开关 | SW8*8 | 1 | 电源总开关 |
| 15 | Type-C 供电接口 | 2-pin TYPE-C | 1 | 5 V 输入 |
| 16 | LED 指示灯（电源 / 报警） | 直插 LED | 2 | 配限流电阻 |
| 17 | 限流/上拉电阻（R0.4 直插） | R1=1 kΩ、R2=2 kΩ、R3=1 kΩ、R4=1 kΩ、R5=10 kΩ、R6=1 kΩ、R7=1 kΩ | 7 | 阻值源自原理图 JSON 位号提取；供应商编号原理图未填 |
| 18 | 辅助烧录工具（外部） | ST-LINK V2 + CH340C | 各 1 | 分别用于 STM32 与 ESP8266 烧录 |
