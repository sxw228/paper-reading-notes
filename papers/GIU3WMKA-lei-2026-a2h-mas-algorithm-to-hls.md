# A2H-MAS: An Algorithm-to-HLS Multi-Agent System for Automated and Reliable FPGA Implementation

**作者**：Jie Lei, Ruofan Jia, J. Andrew Zhang, Hao Zhang
**出处**：arXiv preprint arXiv:2508.10904v3 [cs.CL], 21 Jan 2026
**年份**：2026
**DOI**：10.1145/3748173.3779557
**Zotero key**：GIU3WMKA

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对无线通信等时延与资源敏感领域中将 MATLAB 算法原型转换为高效 FPGA HLS 实现的工程瓶颈，指出既有微调方案算力开销大、通用单智能体 LLM 存在幻觉、遗忘、领域知识受限及忽视时延/吞吐量/资源等硬件指标的问题，提出模块化、分层式多智能体系统 A2H-MAS（Algorithm-to-HLS Multi-Agent System） [pdf:p1–p2 Abstract, Sec. I, Fig. 1]。

**系统设计原则**：
- **标准化接口与低耦合**：每个专用智能体以结构化目录为输入输出契约（如 `module_[name]_flat.m`、`_tb.m`、`module_definition.json`、`_in.txt`、`_ref.txt` 输出 `_opt.m` 与 `_opt_tb.m`），支持独立替换与流水线衔接 [pdf:p3 Sec. III-A, Fig. 2]。
- **规则引导与确定性工具验证**：智能体遵循固定分阶段提示词模板并调用确定性外部工具（如 `grep` 特征提取将模块分为 `FULLY_STREAMABLE`、`WINDOW_STREAMABLE`、`ADAPTIVE_STREAMABLE`、`BLOCK_ONLY` 四类；`matlab -batch` 批处理回归验证），并复用模块化技能库 [pdf:p3–p4 Sec. III-B–C, Fig. 3]。

**端到端八阶段工作流（注：图 5 图注称“seven modular phases”、Sec. IV-F/G 仍沿用“fifth/sixth phase”，而图 5 与 Sec. IV-A–H 实际划分为 Phase I–VIII）[pdf:p4–p7 Sec. IV, Fig. 4–6]**：
1. **Phase I（Modularization）**：按数据流原则将复杂 MATLAB 算法拆分为最小接口子模块，自动生成机器可读 JSON 配置文件（含模块名、输入输出类型/维度及流水线位置） [pdf:p4 Sec. IV-A, Fig. 4]。
2. **Phase II（Test Data Generation）**：在原始测试平台中替换子模块并记录中间变量，生成标准化输入 `_in.txt` 与参考输出 `_ref.txt` 作为下游回归基准 [pdf:p4–p5 Sec. IV-B]。
3. **Phase III（Function Flattening）**：利用 MATLAB `which` 定位并内联内置/工具箱函数源码生成 `_flat.m`，显露完整计算语义 [pdf:p5 Sec. IV-C]。
4. **Phase IV（Code Optimization）**：将 CPU 面向帧/全局存储的 MATLAB 代码重构为面向 FPGA 的逐样本流式实现；依托可扩展知识库（如移位寄存器实现 II=1、循环缓冲实现 $O(1)$ 更新映射双口 BRAM、行缓冲、乒乓缓冲）进行上下文学习改写 [pdf:p6 Sec. IV-D, Fig. 6]。
5. **Phase V（Algorithm-Hardware Co-Design）**：遵循“算法级变换优先于 pragma 调优”原则（如查表替代超越函数迭代、相关运算转为 FIR 结构、调整并行度），并在 RTL 联合仿真下验证时延约束 [pdf:p6 Sec. IV-E]。
6. **Phase VI（Code Translation）**：基于模板与知识库将优化后 MATLAB 转为流式接口 HLS C++，初期采用宽位宽保精度，转入 Xilinx Vitis HLS 完成 `csim`、综合与 `cosim` [pdf:p6–p7 Sec. IV-F]。
7. **Phase VII（Refinement）**：通过脚本化设计空间探索（DSE）扫参（循环展开/流水、定点位宽、数组分区及消除冗余初始化），并强制以 RTL `cosim` 验证真实周期时延 [pdf:p7 Sec. IV-G]。
8. **Phase VIII（Integration & Implementation）**：自动生成顶层 `top.cpp`，采用 AXI-Stream 与流通道复制维护一对一数据流语义，完成综合、联合仿真、比特流生成与板级验证 [pdf:p7 Sec. IV-H]。

**精确边界与未报告项**：
- 实验仅覆盖无线通信领域的两个任务：符合 3GPP 标准的 5G NR SSB 检测（NI USRP X310 平台 + MATLAB + Vitis HLS + RFNoC，PSS 相关配置为每 8 周期 1 样本以满足 7.68 Msps 需求）与 WLAN 时频同步（支持 20/40/80 MHz 及 Non-HT/HT/VHT/HE，不含后续基带处理）；两任务均由 Claude Code 驱动生成与优化 [pdf:p7 Sec. V]。
- 未报告具体 FPGA 芯片型号、Vitis HLS/MATLAB 版本、Claude Code 具体模型版本、Token 消耗、迭代次数、多次运行成功率及端到端耗时；表 II 中 Latency 列未注明单位（周期或 ns）；未报告定点量化后与 MATLAB 参考间的数值精度指标（如 MSE/误检率）；未与人工专家设计或其他 LLM 硬件框架（如 HLSPilot、VeriMind）做同题横向对比，也未给出板级实测吞吐或功耗数据 [pdf:p7–p8 Sec. V, Table I–II]。

## 2. 关键公式、实验配置与核心量化表

**公式与算法模型**：本文为系统框架与工作流论文，正文未给出显式数学方程；核心机制以确定性规则分类、知识库代码模板（移位寄存器与循环缓冲 MATLAB 示例）及 HLS 综合/联合仿真闭环呈现 [pdf:p3 Fig. 3] [pdf:p6 Fig. 6]。

**实验配置与消融基线**：
- 工具链与平台：Claude Code + MATLAB + Xilinx Vitis HLS + RFNoC（5G NR 部署于 NI USRP X310）[pdf:p7 Sec. V]。
- 消融设置：选取 `calcThreshold` 与 `extractSSBsig` 两个 5G NR 子模块对比三种策略——`Direct`（LLM 直接将 MATLAB 译为 HLS C++）、`Adaptation`（先在 MATLAB 层做循环缓冲、滑动累加与 FSM 流式重构）、`Refinement`（再在 HLS 层做定点位宽调优、未初始化存储条件处理与控制逻辑简化）[pdf:p8 Sec. V-B, Table II]。

**全模块与顶层实现结果（Table I）[pdf:p8 Table I]**：

| 任务与模块 | LUTs | FFs | DSP | BRAMs | 时钟频率（MHz） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5G NR：`pssCorrelator` | 6,329 | 21,088 | 276 | 0 | 254.00 |
| 5G NR：`calcThreshold` / `peakFinder` | 173 / 1,061 | 274 / 1,439 | 3 / 0 | 1 / 0 | 322.27 / 279.02 |
| 5G NR：`collectLocations` / `extractSSBsig` | 85 / 155 | 211 / 148 | 0 / 0 | 0 / 4 | 332.78 / 269.11 |
| **5G NR Top level** | **8,669** | **24,216** | **279** | **7** | **292.23** |
| WLAN：`filter_detect` / `coarse_cfo` | 908 / 3,699 | 4,190 / 2,393 | 111 / 15 | 0 / 16 | 407.83 / 359.19 |
| WLAN：`fine_timing` / `fine_cfo` | 1,784 / 3,942 | 5,016 / 2,755 | 68 / 16 | 0 / 29 | 359.71 / 358.81 |
| **WLAN Top level** | **10,981** | **14,787** | **210** | **76** | **337.61** |

**消融实验结果（Table II）[pdf:p8 Table II]**：

| 模块 | 方法阶段 | LUT | FF | DSP | BRAM | 时钟（MHz） | Latency |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `calcThreshold` | Direct | 36,500 | 80,434 | 38 | 16 | Failed | 6,385 |
| `calcThreshold` | Adaptation | 685 | 1,176 | 24 | 4 | 277.09 | 6,301 |
| `calcThreshold` | Refinement | 173 | 274 | 3 | 1 | 322.27 | 6,013 |
| `extractSSBsig` | Direct | 4,468 | 7,071 | 0 | 24 | 265.11 | 24,890 |
| `extractSSBsig` | Adaptation | 275 | 353 | 0 | 4 | 253.29 | 12,441 |
| `extractSSBsig` | Refinement | 155 | 148 | 0 | 4 | 269.11 | 6,730 |

注：正文报告经 Adaptation 与 Refinement 后，时延降幅最高达 73%（`extractSSBsig`：24,890→6,730），`calcThreshold` 从布线后时序收敛失败（Failed）提升至 322.27 MHz [pdf:p8 Sec. V-B, Table II]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 关键内容与何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者、arXiv 印记、摘要、Sec. I | 论文元数据（arXiv:2508.10904v3）、MATLAB-to-HLS 问题动机与微调/单智能体局限；核对背景与出处时回查。 |
| [pdf:p2 Fig. 1, Sec. I–II] | Fig. 1, Sec. I 贡献、Sec. II 相关工作 | 单智能体与 A2H-MAS 对比示意图、三项贡献声明及 LLM-MAS/硬件生成相关文献综述；核对框架定位时回查。 |
| [pdf:p3 Fig. 2–3, Sec. III-A–B] | Fig. 2–3, Sec. III-A–B | 标准化目录接口模板与规则驱动提示词模板（`grep` 四分类与 `matlab -batch` 验证）；核对智能体契约与规则机制时回查。 |
| [pdf:p4 Fig. 4, Sec. III-C–IV-B] | Fig. 4, Sec. III-C, Sec. IV-A–B | 子模块配置 JSON 示例（`module_packet_detection`）、模块化技能库及 Phase I–II；核对接口元数据格式时回查。 |
| [pdf:p5 Fig. 5, Sec. IV-B–C] | Fig. 5, Sec. IV-B–C | Phase I–VIII 端到端流程图及每阶段验证闭环、测试数据生成与 `which` 函数展平；核对全流程数据传递时回查。 |
| [pdf:p6 Fig. 6, Sec. IV-D–F] | Fig. 6, Sec. IV-D–F | 知识库示例（移位寄存器 II=1 与循环缓冲代码模板）、流式重构、算法-硬件协同设计与代码翻译起始；核对优化模板时回查。 |
| [pdf:p7 Sec. IV-F–V-A] | Sec. IV-F–H, Sec. V, Sec. V-A | Vitis HLS 验证闭环、脚本化 DSE 强制 `cosim`、AXI-Stream 顶层集成及 5G NR/WLAN 实验配置；核对实验前提时回查。 |
| [pdf:p8 Table I–II, Sec. V-B–VI] | Table I, Table II, Sec. V-B, Sec. VI | 5G NR 与 WLAN 全子模块/顶层综合结果表、两模块三阶段消融表及结论；引用精确资源/主频/消融数据时回查。 |
| [pdf:p9 Sec. VI, References] | Sec. VI 展望、参考文献 1–26 | 未来扩展方向（计算机视觉/信号处理与更大规模基准）及 26 篇参考文献（含 VeriMind/HLSPilot/AutoChip 等）；溯源对比基线时回查。 |
