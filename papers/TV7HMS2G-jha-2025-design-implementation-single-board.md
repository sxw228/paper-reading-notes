# Design and Implementation of Single Board Computer Based HIL System to Validate Air Compressor Controller

**作者**：Vandana Jha, Neha T R, Priyanka Sen
**出处**：2025 Global Conference on Information Technology and Communication Networks (GITCON)
**年份**：2025
**DOI**：10.1109/gitcon65266.2025.11377010
**Zotero key**：TV7HMS2G
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向工业空压机（正文聚焦回转式，Abstract 另称兼容往复/螺杆/离心式）控制器验证，针对纯仿真缺少硬件交互、物理台架高成本与安全受限问题，提出由 Speedgoat 迁移至单板计算机（SBC）与工业 PC 的低成本多平台 HIL 验证架构 [pdf:p1–p2 Abstract, Sec. I–II]。
- **方法机制**：
  1. **对象建模与代码生成**：在 MATLAB/Simulink 中构建 6 模块（空气过滤器、进气止回阀、机头 Airend、油分离器、最小压力止回阀 MPCV、空气冷却器）对象与控制模型，由 Simulink Coder 生成 C/C++ 代码 [pdf:p2–p3 Fig. 3–4, Sec. III.A]。
  2. **多平台 HIL 集成**：以运行 RTOS 的 B&R 工业 PC 为核心实时单元（Abstract 另并列 Raspberry Pi 4B），经 Modbus TCP/IP 互联上位机与自研 I/O 板，再经离散/模拟线束接被测控制器（DUT） [pdf:p1–p2 Abstract, Fig. 3–4]。
  3. **自动化测试与报告**：经 CSV 转 MATLAB 脚本与 Python 框架驱动仿真并入库日志，由 Simulink Test Manager 生成报告 [pdf:p2–p4 Fig. 2, Fig. 4, Sec. III.B]。
- **精确边界条件**：
  - **已验证范围**：Simulink 离线仿真（连续加卸载记录、启动接触器通断）与基于 B&R 工业 PC 的 HIL 实验，涵盖 5 种工况量化测试及仿真—实验 5 项汇总对比 [pdf:p4–p5 Sec. IV.A–IV.C, Table I–II]。
  - **显式前置条件**：依赖 MATLAB/Simulink、Simulink Coder、Test Manager、B&R RTOS 工业 PC、自研 I/O 板、Modbus TCP/IP（Fig. 4 标 `<100ms`）及 Python/数据库环境 [pdf:p1–p2 Abstract, Fig. 3–4]。
  - **本文未涵盖或未报告**：热力学/气动方程与显式控制律（全文无编号公式） [pdf:p1–p6]；B&R PC/RTOS 规格、Raspberry Pi 4B 实际接入与独立实测、自研 I/O 板分辨率/通道数、DUT 型号与实时步长 [pdf:p1–p2 Abstract, Fig. 3–4]；Test Case 1–15 逐项激励幅值、判据与分项结果表 [pdf:p3–p4 Sec. III.B]；仿真稳定裕度（`N/A`）、Table I 各工况稳态误差与故障处理效率 [pdf:p4–p5 Table I–II]；Speedgoat 迁移量化造价及往复/离心式实测 [pdf:p1–p5 Abstract, Sec. II–IV]。

## 2. 关键公式、实验配置与核心量化表

- **模型接口与传递环节**：全文无编号公式 [pdf:p1–p6]；Fig. 6 `LoadSolenoid` 支路含一阶滤波 `1/(0.4s+1)` [pdf:p3 Fig. 6]。6 模块端口（输入→输出）：Air Filter（`P_ambient, T_ambient`→`P_filtered, T_filtered`）、Inlet Check Valve（`P_inlet, T_inlet`→`Q_inlet, S_valve`）、Airend（`P_c_in, T_c_in`→`P_c_out, T_c_out, E_compressor`）、Oil Separator（`P_c_out, T_c_out`→`P_clean, T_clean, R_oil`）、MPCV（`P_system`→`S_valve, ΔP_valve`，原图核实 `ΔP_valve`，文本层乱码）、Air Cooler（`P_hot, T_hot`→`P_cool, T_cool`） [pdf:p2–p3 Sec. III.A, Fig. 5–10]。
- **实验配置与用例**：B&R 工业 PC（RTOS 运行 Simulink C 代码）经 `<100ms` Modbus TCP 连自研 I/O 板与 DUT，上位机配 Python、UI 与数据库 [pdf:p2 Fig. 3–4]。Test Manager 截图显示布尔（3 路）与评估/过程通道（5 路）设 `Sample Time=0.1`、`zoh`、`union`；`T1`–`T3` 为 `double` 且采样时间与单位为空，横轴 `Time` 为 `0`–`18×10^4`（无单位） [pdf:p4–p5 Fig. 11–14]。15 项用例覆盖负载突变、温压/室温扰动、油污染、MPCV 调压、快速启停、冷却效率、传感器故障、变流量/变转速、保压与持续高载 [pdf:p3–p4 Sec. III.B]。
- **核心量化表**：

| 实验工况（Table I [pdf:p4 Table I]） | 响应时间 (ms) | 峰值过冲 (%) | 稳定裕度 (%) |
|---|---:|---:|---:|
| 额定负载 (Nominal) | 14 | 6 | 94 |
| 高载 (150%) | 22 | 9 | 90 |
| 轻载 (50%) | 12 | 5 | 96 |
| 突加负载 (0%→100%) | 24 | 10 | 88 |
| 传感器故障 | 28 | 12 | 85 |

| 对比指标（Table II [pdf:p5 Table II]） | 仿真 | 实验 | 差值/备注 [pdf:p1 Abstract] [pdf:p6 Sec. V] |
|---|---:|---:|---|
| 响应时间 (ms) | 12 | 14 | 差 2 ms |
| 峰值过冲 (%) | 5 | 6 | 差 1% |
| 稳定裕度 (%) | N/A | 94 | 仿真未报告 |
| 稳态误差 (%) | 0.5 | 0.7 | 差 0.2% |
| 故障处理效率 (%) | 90 | 88 | 差 2%（实验 88%） |

- **原稿口径与图面注记**：
  - **Abstract 内部微差**：中段写“响应时间 2 ms 内、稳态误差 <0.5%、故障检测处理效率 85%”；随后的 Key results 句写仿真与实验“响应时间差 2 ms、过冲差 1%、稳态误差差 0.2%、故障处理效率 88%”，后者与 Table II 及 Sec. V 一致，前者与 Table II 差值/仿真误差及 Table I 故障稳定裕度（85%）存在口径差异 [pdf:p1 Abstract] [pdf:p4–p6 Table I–II, Sec. V]。
  - **图面核对**：`Fig. 10. Air Cooler` 实图复用 `Fig. 8` 的 `Oil Separator` 模块 [pdf:p3 Fig. 8, Fig. 10]；`Fig. 11` 为 11 通道属性表而非波形 [pdf:p4 Fig. 11]；`Fig. 13`（`T2`/`T3`）与 `Fig. 14`（`Data Type Conversion:1`、`T1`）中 `T1`–`T3` 在 `0`–`18×10^4` 均从 `0` 近似线性升至约 `1.8×10^5` 且无物理单位 [pdf:p5 Fig. 13–14]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与图表资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| `[pdf:p1]` | 题录、Abstract、Sec. I、Fig. 1 | 2025 GITCON 题录；Abstract（两处性能口径）及通用 HIL 闭环图（Fig. 1）。 | 核对元数据、Abstract 口径与 HIL 框图。 |
| `[pdf:p2]` | Sec. I 续、Fig. 2–5、Sec. II、Sec. III.A | CSV 转脚本/Speedgoat（Fig. 2）；Simulink Coder 至 PC/DUT（Fig. 3）；B&R RTOS、Python、数据库与 `<100ms` Modbus 详图（Fig. 4）；Air Filter（Fig. 5）。 | 回查软硬件拓扑、Modbus 链路与过滤器端口。 |
| `[pdf:p3]` | Sec. III.A 续、Fig. 6–10、Sec. III.B（1–9） | 进气阀（Fig. 6，含 `1/(0.4s+1)`）、Airend（Fig. 7）、油分离器（Fig. 8）、MPCV（Fig. 9，核实 `ΔP_valve`）、Air Cooler（Fig. 10，实为 Oil Separator）；用例 1–9。 | 核对子模块连线、Fig. 10 复用与前 9 用例。 |
| `[pdf:p4]` | Sec. III.B（10–15）、Sec. IV.A–B、Fig. 11–12、Table I | 用例 10–15；Test Manager 信号表（Fig. 11）；接触器脉冲（Fig. 12）；5 工况实验表（Table I）。 | 核对 15 用例、采样属性、脉冲图及 Table I。 |
| `[pdf:p5]` | Sec. IV.B 续、Fig. 13–14、Sec. IV.C–D、Table II | 温度通道 `T2`/`T3`（Fig. 13）与压力通道（Fig. 14）曲线；仿真—实验表（Table II）；推论与改进方向。 | 核查 Fig. 13–14 曲线特征与 Table II。 |
| `[pdf:p6]` | Sec. IV.D 续、Sec. V、References [1]–[14] | 结论（复述 Table II 并指出仿真缺稳定裕度）及 14 篇参考文献。 | 核对结论措辞与 14 篇参考文献。 |
