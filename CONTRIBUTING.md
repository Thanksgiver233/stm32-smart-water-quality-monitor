# Contributing Guide / 贡献指南

欢迎参与 **STM32 Smart Water Quality Monitoring System** 的改进与扩展！为了保持嵌入式固件与硬件设计文件的可维护性，请在提交 Issue 或 Pull Request 前遵循以下规范。

---

## 1. 如何贡献

- **报告问题（Issue）**：提交 Bug 报告时，请注明你的硬件版本（MCU 批次、传感器型号）、Keil/编译器版本、故障现象与复现步骤。
- **功能改进与 PR**：欢迎贡献以下方向的改进：
  - 软件滤波（中值/滑动均值/卡尔曼滤波）与 DS18B20 联动温度补偿算法；
  - 针对标准 64 KB Flash 批次 STM32F103C8T6 的 Flash 地址与启动文件适配；
  - STM32CubeMX / GCC / CMake 跨平台构建支持；
  - 完整 BOM 表格、3D 外壳模型（STL/STEP）或实测校准脚本。

---

## 2. 提交与仓库规范

1. **禁止提交编译中间产物**：切勿将 `MDK-ARM/Obj/`、`MDK-ARM/List/`、`*.o`、`*.crf`、`*.d`、`*.axf`、`*.uvguix.*` 或 `JLinkLog.txt` 提交至版本库（`.gitignore` 已配置自动忽略）。
2. **禁止提交个人密钥**：修改 `firmware/Gizwits/gizwits_protocol.h` 时，请勿将个人的机智云 `PRODUCT_KEY` / `PRODUCT_SECRET` 或 Wi-Fi 密码硬编码后提交。
3. **代码风格与编码**：建议新增/修改 C 文件统一采用清晰注释并注意 Keil GB2312/UTF-8 中文字符兼容性；提交前确保 Keil MDK-ARM 编译 0 Error。
4. **硬件改动同步**：若修改立创 EDA 原理图或 PCB，请同步更新 `hardware/` 下的 JSON 文件及 `HARDWARE.md` 中的引脚映射表。
5. **Commit 信息约定**：推荐使用 Conventional Commits 格式，例如：
   - `feat(firmware): add temperature compensation for TDS calculation`
   - `fix(flash): adjust threshold storage address for 64KB STM32F103C8T6`
   - `docs(hardware): complete BOM resistor values from EasyEDA`
