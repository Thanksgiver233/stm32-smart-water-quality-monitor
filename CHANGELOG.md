# Changelog / 版本变更记录

## [1.0.2-rebuild] - 2026-12-15（去预编译固件重建）

### Removed
- 移除预编译固件 `firmware/releases/Project_20250418.hex` 并重建仓库历史：预编译二进制会内嵌编译时的机智云 `PRODUCT_KEY` / `PRODUCT_SECRET`，公开分发等于公开密钥。仓库只保留源码（密钥为占位符），请填入自己的密钥后自行编译。
- 清理 Keil 工程文件中残留的调试器序列号。

---

## [1.0.1-rebuild] - 2026-12-10（去论文全文重建）

### Removed
- 仓库已删除并重建：原技术文档与文件说明全文（原 `docs/original/*.doc`）不再随仓公开，以防论文抄袭；其余代码、硬件、图片与文档内容不变。原文档由作者自存，需要者请联系作者。

所有基于原始压缩包及后续 GitHub 规范化整理的重要变更均记录于此。

---

## [1.0.0-github] - 2026-12-09（GitHub 规范化整理版）

### Release notes (publication)
- 正式发布至 GitHub：https://github.com/Thanksgiver233/stm32-smart-water-quality-monitor
- 开源协议定为 MIT License（第三方库遵循各自原始许可，见 `LICENSE` 内说明）。
- 机智云 `PRODUCT_KEY` / `PRODUCT_SECRET` 已替换为占位符，部署时请填自己的产品密钥。
- 从立创 EDA 原理图 JSON 提取全部 29 个位号生成 `hardware/BOM_extracted_from_easyeda.csv`，电阻 R1–R7 精确阻值已补入 `HARDWARE.md`。
- 原 GBK 编码源码文件已转 UTF-8 以便 GitHub 在线浏览（不影响 Keil 编译逻辑）。
- 实物照片已从 `技术文档.doc` 内嵌图片提取至 `docs/images/`（14 张，含整机标注图与实测场景），README 新增「实物展示」一节。
- 更正：本项目无 Proteus 仿真工程（作者确认），README 占位说明已按此修正。


### Added
- 新增中英双语 `README.md`，包含约 350 字中文简介与约 350 词英文简介、系统架构、实测指标与快速上手指南。
- 新增 `SCIENCE.md`，系统整理水环境科学背景、四项传感器物理化学机理、固件数学换算模型、第 5 章 28 组实测误差分析与参考文献。
- 新增 `HARDWARE.md` 与 `docs/QUICKSTART.md`，补全源码核验后的 STM32 引脚映射表、立创 EDA 导入步骤、机智云配网与校准流程。
- 新增 `.gitignore`、`CONTRIBUTING.md`、`CHANGELOG.md` 与 `LICENSE` 占位说明文件。

### Changed
- 重组目录层级：消除原压缩包内 `程序/程序/` 冗余嵌套，按 `firmware/`、`hardware/`、`docs/` 规范划分。
- 将原 `USER/` 中未纳入 `Project.uvprojx` 编译列表的 11 组模板驱动文件归档至 `firmware/legacy_unused_drivers/`，同时保留 `USER/USART.h` 以保证原工程开箱即编译。
- 原编译生成的预编译固件不随仓公开（预编译二进制会内嵌编译时的机智云密钥），请填入自己的密钥后自行编译。

### Removed
- 清理 `MDK-ARM/Obj/`、`MDK-ARM/List/`、`JLinkLog.txt`、`*.uvguix.*`、`*.bak` 等非源码编译缓存与本地 IDE 临时文件，显著减小仓库体积并避免泄露本地路径信息。

---

## [0.1.0-original] - 2025-04-18（原始压缩包基线）

- 完成基于 STM32F103C8T6 + ESP8266-01S + 机智云的四参数智能水质监测系统硬件 PCB/原理图设计与 Keil μVision5 固件构建（`0 Error(s), 2 Warning(s)`，Flash 约 27.7 KB，RAM 约 3.28 KB）。
- 完成水温、浑浊度、pH 与 TDS 四项指标对比实验验证及完整技术文档编写（原技术文档，作者自存、未公开）。
