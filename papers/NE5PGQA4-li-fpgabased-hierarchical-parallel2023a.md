# An FPGA-Based Hierarchical Parallel Real-Time Simulation Method for Cascaded Solid-State Transformer

**作者**：Zirun Li, Jin Xu, Keyou Wang, Guojie Li, Pan Wu, Lei Zhang
**出处**：IEEE Transactions on Industrial Electronics, Vol. 70, No. 4, pp. 3847–3856 (April 2023)
**年份**：2023
**DOI**：10.1109/TIE.2022.3181408
**Zotero key**：NE5PGQA4

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：基于级联 H 桥（CHB）与双有源桥（DAB）的输入串联输出并联（ISOP）级联固态变压器（SST）单模块结构复杂、串并联级联规模大且 DAB 开关频率高（20 kHz 需小于 $2.5\ \mu\text{s}$ 步长），对 FPGA 实时仿真带来沉重计算与资源压力 [pdf:p1 Sec. I] [pdf:p2 Sec. I] [pdf:p8 Sec. V-B.1]。既有基于变压器解耦或模块端口解耦的实时模型仅提升并行度而未削减计算总量，受硬件资源限制在单 FPGA 上最多仅能仿真 3 个详细模块 [pdf:p2 Sec. I]。

**方法机制**：提出运算级、模块级与系统级三层分级并行 FPGA 实时仿真方法，构建级联 SST 的等效双端口网络（EDPN）模型 [pdf:p2–p3 Sec. II, Fig. 1]：
- **运算级（EMTP 并行重构与变压器预处理）**：将高频变压器等效为漏感加 $k:1$ 理想变压器，通过增广节点导纳矩阵并消去变压器原边电流 $i_T$ 得到含变压器的导纳矩阵 $Y_{n\_\text{new}}$ [pdf:p3 Sec. III-A, Eqs. (1)–(7)] [pdf:p4 Fig. 2]。基于后向欧拉（BE）离散电感/电容与二值电阻开关（$R_{\text{on}}=1\text{ m}\Omega, R_{\text{off}}=1\text{ M}\Omega$，离线预存开关状态组合对应的系数矩阵 $A_v, A_i, B$），将传统 EMTP 串行计算重构为支路压流求解与历史电流更新两个并行矩阵乘方程 [pdf:p4 Sec. III-B, Eqs. (8)–(15), Fig. 3] [pdf:p6 Sec. V]。
- **模块级（单模块 EDPN）**：将支路划分为端口支路、内部支路与源/储能支路，仅保留非零历史电流 $I_{h\_\text{md}}$（电感/电容支路）与非零端口源向量 $I_s=[I_{\text{in}}^t;\ Y_{\text{out}}V_{\text{out}}^t]$，结合输入电感解耦与输出电容解耦，导出单模块端口输出与历史状态更新方程，剥离内部节点计算 [pdf:p4–p5 Sec. IV-A, Eqs. (16)–(22), Fig. 4]。
- **系统级（级联 SST EDPN 与可选内部解算）**：利用 ISOP 各模块输入电流相同、输出电压相同的特性，直接累加各模块输入电压与输出电流，形成仅需两个并行矩阵方程的系统级双端口模型（历史更新矩阵 $B_h$ 为块对角阵）[pdf:p5–p6 Sec. IV-B, Eqs. (23)–(28), Fig. 5]。需要控制反馈或内部监测时，可与外部端口并行执行可选的内部支路压流求解方程，不影响外部端口步长效率 [pdf:p6 Sec. IV-C, Eqs. (29)–(30), Fig. 5]。

**精确边界与未报告项**：
- **验证范围与硬件上限**：实验仅验证单相 ISOP 级联 SST（作者声称方法适用于 ISOS/IPOS/IPOP 但未给出实验）[pdf:p2 Sec. I] [pdf:p6 Sec. V]。精度对比（1.0 s 时输出电压 400→450 V 阶跃、4.0 s 时低压直流口 $0.1\ \Omega$ 短路 2 ms）仅在 3 模块模型上对比 PSCAD/EMTDC 4.6 详细模型，文中声称最大相对误差小于 3% [pdf:p6–p8 Sec. V-A, Figs. 7–8]；42 模块（630 个关键元件）验证仅展示输入电压示波器波形，未给出与 PSCAD 的误差对比 [pdf:p8 Sec. V-C, Fig. 9]。按 DSP48 理论上限为 47 模块，受 FPGA 布线约束实际编译上限为 42 模块 [pdf:p8 Sec. V-C]。
- **原文笔误与未报告项**：Table I 中高压直流参考值 $V_{href}$ 标为 `4000` 而单位印为 `kV`（应为 V 级）[pdf:p7 Table I]；摘要称 42 模块最小步长 400 ns，而 Table II/III 仅列至 40 模块 [pdf:p1 Abstract] [pdf:p8 Tables II–III]。文中未报告：相对误差定义式与分信号误差值、定点/浮点数据位宽与 HDL/HLS 开发工具链、42 模块的精确 tick 数与资源占比、三相及非 ISOP 拓扑实测、IGBT 闭锁纯二极管工况验证，以及 Fig. 3 所示 64 种开关组合与单模块 12 开关（Fig. 4）的分组映射细节 [pdf:p4 Fig. 3] [pdf:p5 Fig. 4] [pdf:p7–p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 含变压器导纳矩阵 [pdf:p3 Eq. (7)]：$Y_{n\_\text{new}}=[Y_n^{-1}-Y_n^{-1}K^T(KY_n^{-1}K^T)^{-1}KY_n^{-1}]^{-1}$。
- 运算级并行方程 [pdf:p4 Eqs. (11)–(15)]：$[V_b^t;\ I_b^t]=[A_v;\ A_i](I_{\text{history}}^t+I_{\text{source}}^t)$，$I_{\text{history}}^{t+\Delta t}=B(I_{\text{history}}^t+I_{\text{source}}^t)$，其中 $A_v=-M^TY_{n\_\text{new}}^{-1}M$，$A_i=-Y_bM^TY_{n\_\text{new}}^{-1}M+I$，$B=[(\lambda_L+\lambda_C)Y_bM^TY_{n\_\text{new}}^{-1}M+\lambda_L]$。
- 系统级 EDPN 与内部解算 [pdf:p6 Eqs. (28)–(30)]：$[V_{\text{in}}^t;\ I_{\text{out}}^t]=A_s I_s^t+A_h I_h^t$，$I_h^{t+\Delta t}=B_s I_s^t+B_h I_h^t$；可选内部支路 $[V_{b\_\text{INT}}^t;\ I_{b\_\text{INT}}^t]=A_{s\_\text{INT}}I_s^t+A_{h\_\text{INT}}I_h^t$。

**软硬件平台与系统参数（Table I）**[pdf:p6 Sec. V, Fig. 6] [pdf:p7 Table I] [pdf:p8 Sec. V-B]：
- 实时平台：NI PXI（Intel i7-3610QE CPU + Xilinx Kintex-7 XC7K410T FPGA，编译时钟 120 MHz，即 $1\ \mu\text{s}=120\text{ ticks}$）；离线基准：Intel i5-8500 (3.00 GHz)/16 GB RAM 运行 PSCAD/EMTDC 4.6 (64-bit)，$1\ \mu\text{s}$ 步长下实时仿真效率为 PSCAD 的 800 倍 [pdf:p6 Sec. V] [pdf:p8 Sec. V-B.1–B.2]。
- 3 模块验证参数：单相 $V_{\text{in}}=7.2\text{ kV}/50\text{ Hz}$，$L_{\text{in}}=30\text{ mH}$，$C_h=3000\ \mu\text{F}$，$V_{href}=4000$（表印单位 kV），$C_l=400\ \mu\text{F}$，$V_{lref}=400\text{ V}$，变比 $k=10:1$，$L_s=165\text{ mH}$，$f_r=5\text{ kHz}$，$f_{DAB}=20\text{ kHz}$，$\Delta t=1\ \mu\text{s}$ [pdf:p7 Table I]。

**最小实时仿真步长（120 MHz 时钟）与 XC7K410T 资源占用对比 [pdf:p8 Tables II–III]**：

| 模型与模块数 | 消耗 Ticks | 最小步长 | FF | LUT | RAM | DSP48 |
| --- | --- | --- | --- | --- | --- | --- |
| 传统 EMTP 详细模型 (3) | 未报告 | 未报告 | 43.2% | 62.7% | 16.4% | 62.9% |
| 本文等效模型 (3) | 39 | 325 ns | 11.1% | 19.9% | 13.2% | 7.4% |
| 本文等效模型 (10) | 41 | 342 ns | 17.0% | 26.9% | 16.7% | 21.9% |
| 本文等效模型 (20) | 42 | 350 ns | 25.3% | 36.9% | 21.8% | 42.7% |
| 本文等效模型 (30) | 42 | 350 ns | 33.7% | 46.8% | 26.8% | 63.5% |
| 本文等效模型 (40) | 43 | 359 ns | 42.1% | 56.8% | 31.8% | 84.3% |

同等规模下，本文等效模型资源消耗约为传统 EMTP 详细模型的 1/10，仿真规模提升 10 倍，且各资源随模块数呈线性增长 [pdf:p8 Sec. V-C]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码与定位 | 核心内容 | 回查场景 |
| --- | --- | --- |
| [pdf:p1 Title, Abstract, Nomenclature, Sec. I] | 书目信息、42 模块/400 ns 摘要、符号表与 SST 背景 | 核对卷期、单位、DOI 与矩阵符号定义 |
| [pdf:p2 Sec. I–II] | 级联 SST 实时仿真 3 大难点、文献综述与三层并行概述 | 核对既有 3 模块上限综述与四类拓扑适用声明 |
| [pdf:p3 Sec. II-C, Fig. 1, Sec. III-A, Eq. (1)–(7)] | 三层分级并行架构图（Fig. 1）与变压器导纳预处理推导 | 核对三层时序并行关系与 $Y_{n\_\text{new}}$ 消元公式 |
| [pdf:p4 Fig. 2–3, Sec. III-B, Eq. (8)–(17)] | 变压器预处理图、64 组合预存与并行框图（Fig. 3）及 Eq. (11)/(14) | 核对运算级并行计算路径与 $A_v, A_i, B$ 定义 |
| [pdf:p5 Fig. 4, Sec. IV-A–B, Eq. (18)–(27)] | 单模块 12 开关 EDPN 图（Fig. 4）、单模块与级联 EDPN 推导 | 核对端口解耦矩阵分块与 $A_s, A_h, B_s, B_h$ 结构 |
| [pdf:p6 Fig. 5–6, Eq. (28)–(30), Sec. IV-C, Sec. V] | 系统级并行框图、可选内部解算、NI PXI 平台照与 $R_{\text{on}}/R_{\text{off}}$ 设定 | 核对外部/内部并行结构及 XC7K410T 硬件配置 |
| [pdf:p7 Fig. 7–8, Table I, Sec. V-A] | 3 模块 400→450 V 阶跃与 0.1 Ω 短路对比波形及参数表（Table I） | 核对示波器与 PSCAD 波形对齐及 Table I 原始参数 |
| [pdf:p8 Table II–III, Sec. V-B–C, Fig. 9, Sec. VI] | 最小步长表（Table II）、XC7K410T 资源表（Table III）与 42 模块波形 | 核对 325–359 ns 延迟、DSP48 线性扩展与 42 模块上限 |
| [pdf:p9 Sec. VI, References, Biography] | 结论、参考文献 [1]–[31] 与第一作者履历 | 追踪 [13][19][24] 等前期同组文献与结论表述 |
| [pdf:p10 Biographies] | 其余五位作者履历 | 核对作者研究背景与单位 |
