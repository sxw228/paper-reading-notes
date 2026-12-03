# Latency Insertion Method Based Real-Time Simulation of Power Electronic Systems

**作者**：Matthew Milton, Andrea Benigni
**出处**：IEEE Transactions on Power Electronics, Vol. 33, No. 8, pp. 7166–7177, August 2018
**年份**：2018
**DOI**：10.1109/TPEL.2017.2757449
**Zotero key**：6YIEEL4Z

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：SiC 功率模块将变流器开关频率推向 100–200 kHz，现有实时仿真工具与方法难以在超小步长下对大规模电力电子系统实现高并行、可扩展的实时仿真 [pdf:p1 Sec. I]。论文将原用于无源传输网络的时延插入法（LIM）改造为支持理想开关变流器的 FPGA 实时求解器 [pdf:p1 Sec. I]。

**方法与机制**：
- **LIM 蛙跳求解与稳定性**：要求每条支路含串联电感 $L_{ij}$（配 $R_{ij}$ 与电压源 $E_{ij}$）、每个节点含对地电容 $C_i$（配 $G_i$ 与电流源 $H_i$），采用半隐式蛙跳积分在半步长上交替更新节点电压与支路电流，具线性复杂度与二阶精度，受条件稳定约束 $\Delta t < \sqrt{L_k C_k}$ [pdf:p2 Sec. II-A, Figs. 1–2, Eqs. (1)–(5)]。本文避免额外插入虚拟电感/电容以防改变原电路 [pdf:p2 Sec. II-A]。
- **基于 $E/H$ 的理想开关建模**：将开关排除出固定 LIM 拓扑，通过动态切换 $E$ 与 $H$ 实现理想开关动作且不引入额外积分延时 [pdf:p3 Sec. II-A]、[pdf:p4 Sec. III]。推导了 Buck（CCM/DCM）、Boost（CCM/DCM）及三相 DC/AC（含死区与反并联二极管续流）的 $E/H$ 开关函数 [pdf:p4–p7 Sec. III-A–III-C, Figs. 5–11, Eqs. (6)–(14)]。
- **FPGA 架构与资源权衡**：将支路与节点封装为泛型参数化 RTL 实体，由有符号定点组合逻辑与状态寄存器实现 [pdf:p3 Sec. II-B, Fig. 3]；两状态有限状态机配合周期 $\Delta t/2$ 时钟交替驱动更新 [pdf:p3 Sec. II-C, Fig. 4]；$E/H$ 开关经多路选择器（MUX）在半步长内输出 [pdf:p7 Sec. III-D, Fig. 12]。每实体专用资源可获最小步长，也可经状态机共享资源池以时间换面积（$N$ 路共享理想资源降为 $1/N$、周期增为 $N$ 倍）[pdf:p4 Sec. II-D]，并支持将单变流器封装为可复用元件库 [pdf:p7 Sec. III-E]。

**验证范围、前提与未报告项**：
- **已验证边界**：在 Xilinx VC707（Virtex-7）配 TI DAC34H84EVM 上，用 Vivado HLx 2015.4（C++/VHDL）、64 位有符号定点（35 位小数）、50 MHz（20 ns）时钟，以 40 ns 步长验证 100 kHz 三相逆变器、单母线（3 变流器，40 MW）与双母线（6 DC/AC + 2 DC/DC）舰船系统，并单独演示 260 ns 死区 [pdf:p8–p9 Sec. IV-A–IV-C, Figs. 13–19]；在同平台评估 $N=1\text{–}17$ 扩展性 [pdf:p11 Sec. V-C–V-D, Table III]。
- **方法局限**：传统 LIM 无法无畸变直接建模支路电容、节点电感、星/角接电感（需节点对地插虚拟小电容）及浮地互感/互容；每类新拓扑需人工推导 $E/H$ 方程；仅建模理想开关 [pdf:p4 Sec. III]、[pdf:p7–p8 Sec. III-E–III-F]。
- **未报告项**：全部测试为开环 PWM（避免闭环掩盖误差）[pdf:p8–p9 Sec. IV-B]；未报告 DC/DC 参数、电缆 $RL_{\text{cable}}$ 数值、死区测试感性负载参数及含 DAC 的端到端延时；Table III 仅计求解引擎不含外设；Table II 精度基于 RTL 仿真日志而非板卡实采 [pdf:p8–p9 Sec. IV-A–IV-D]、[pdf:p11 Sec. V-C]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 支路更新：$I_{ij}^{n+1} = I_{ij}^n + \frac{\Delta t}{L_{ij}}(V_i^{n+1/2} - V_j^{n+1/2} - R_{ij} I_{ij}^n + E_{ij}^{n+1/2})$ [pdf:p2 Eqs. (1)–(2)]；节点更新：$V_i^{n+1/2} = \frac{(C_i/\Delta t)V_i^{n-1/2} + H_i^n - \sum_{j=1}^{M_i} I_{ik}^n}{C_i/\Delta t + G_i}$ [pdf:p2 Eqs. (3)–(4)]；稳定条件：$\Delta t < \sqrt{L_k C_k}$ [pdf:p2 Eq. (5)]。
- 三相逆变器：输入电阻支路 $I_g^{n+1} = (V_g - V_j^{n+1/2})/R_g$ [pdf:p6 Eq. (6)]；正常调制 $H_+ = -\sum I_x s_x$、$H_- = -\sum I_x \bar{s}_x$、$E_x = V_+ s_x + V_- \bar{s}_x$ [pdf:p7 Eqs. (7)–(11)]；死区按相电流符号分段给出 $H'_+、H'_-、E'_a$ [pdf:p7 Eqs. (12)–(14)]。
- 误差与步长下界：50 ms 二范数误差 $\text{error}\% = \frac{\|\hat{x}-x\|_2}{\|x\|_2}100\%$ [pdf:p9 Eq. (15)]；瞬时误差 $\frac{|\hat{x}-x|}{\text{rms}(x)}100\%$ [pdf:p10 Eq. (16)]；步长下界 $\Delta t \ge 2t_{\text{clk}} \ge 2\max(t_{\text{branch}}, t_{\text{node}})$，$t_{\text{branch}} = t_{\text{switch\_compute}} + t_{\text{update}}$，$t_{\text{node}} = t_{\text{switch}\parallel\text{sum\_compute}} + t_{\text{update}}$ [pdf:p11 Eqs. (17)–(20)]。

**实验参数与基准**：三相逆变器直流 $12\ \text{kV}$、$100\ \text{kHz}$，$C_{\text{FILTER}} = 1\ \mu\text{F}$，$C_{\text{DC\_BUS}} = 1\ \text{mF}$，$L_{\text{FILTER}} = 0.1\ \text{mH}$，Table I 第 4 列印作 $L_{\text{FILTER}} = 7\ \Omega$（对照 Fig. 14 为 $R_{\text{LOAD}}$）[pdf:p8 Fig. 14, Table I]。精度基准为 40 ns 双精度浮点 C++ LIM 与 400 ps 隐式 EMTP 求解器 [pdf:p9 Sec. IV-D]。

**核心定量结果汇总**：

| 评估维度 | 模型 / 规模 | 对比基准 / 配置 | 核心定量结果 | 原文位置 |
|---|---|---|---|---|
| 最大单节点误差（总误差） | 三相逆变器 | 浮点 C++ LIM / 400 ps EMTP | 0.0011% (676.07e-6%) / 0.02643% (0.0162%) | [pdf:p10 Table II] |
| 最大单节点误差（总误差） | 单母线（Table II 印作 Ship-Bus） | 浮点 C++ LIM / 400 ps EMTP | 0.00196% (0.0011%) / 0.02645% (0.01402%) | [pdf:p10 Table II] |
| 最大单节点误差（总误差） | 双母线舰船系统 | 浮点 C++ LIM / 400 ps EMTP | 0.001189% (452.72e-6%) / 0.02635% (0.01077%) | [pdf:p10 Table II] |
| 扩展性（支路/节点各 $5N$） | $N=1 / 4 / 7$ | VC707（64 位定点，仅引擎） | 延时 18.0 / 18.2 / 19.3 ns，步长 40 ns；LUTs 10149 / 40478 / 70939；DSPs 140 / 560 / 980 | [pdf:p11 Table III] |
| 扩展性（单芯片上限 17 台） | $N=10 / 13 / 16 / 17$ | 同上（每台约 10000 LUTs + 140 DSPs） | 延时 19.2 / 19.9 / 19.9 / 19.8 ns，步长 40 ns；LUTs 101341 / 131792 / 162634 / 172903；DSPs 1400 / 1820 / 2240 / 2380 | [pdf:p11 Sec. V-D, Table III, Fig. 23] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 期刊页 | 章节与核心元素 | 摘要与回查时机 |
|---|---|---|---|
| [pdf:p1 Sec. I] | 7166 | 标题、摘要、Sec. I | 元数据、DOI、100–200 kHz 动机与 40 ns 步长声明；核对出处时回查。 |
| [pdf:p2 Sec. II-A, Figs. 1–2] | 7167 | Sec. II-A、Figs. 1–2、Eqs. (1)–(5) | 通用支路/节点电路、蛙跳时基、KVL/KCL 离散式与稳定条件；核对 LIM 公式时回查。 |
| [pdf:p3 Sec. II-B–II-C, Figs. 3–4] | 7168 | Sec. II-B–II-C、Figs. 3–4 | 支路/节点 RTL 实体接口与两状态机求解引擎框图；核对硬件架构时回查。 |
| [pdf:p4 Sec. II-D–III-A, Figs. 5–6] | 7169 | Sec. II-D、III-A、Figs. 5–6 | 专用与共享资源权衡；Buck 电路及固定拓扑 LIM 映射；核对调度与 Buck 映射时回查。 |
| [pdf:p5 Sec. III-A–III-B, Figs. 7–9] | 7170 | Sec. III-A–III-B、Figs. 7–9 | Buck 导通/关断 CCM/DCM 的 $E/H$ 图解；Boost 电路与 LIM 映射；核对模态赋值时回查。 |
| [pdf:p6 Sec. III-B–III-C, Figs. 10–11] | 7171 | Sec. III-B–III-C、Figs. 10–11、Eq. (6) | Boost 三模态 $E/H$ 图解；三相 DC/AC 拓扑、LIM 映射及电阻支路式；核对逆变器映射时回查。 |
| [pdf:p7 Sec. III-C–III-F, Fig. 12] | 7172 | Sec. III-C–III-F、Eqs. (7)–(14)、Fig. 12 | 三相逆变器正常/死区 $H/E$ 公式、FPGA 两种 MUX 开关结构及元件库/局限说明；核对开关公式与硬件结构时回查。 |
| [pdf:p8 Sec. IV-A–IV-B, Table I] | 7173 | Sec. IV-A–IV-B、Figs. 13–16、Table I | 顶层平台框图、VC707/DAC/Vivado 配置、逆变器参数表（含列头勘误）与单/双母线拓扑；核对实验配置时回查。 |
| [pdf:p9 Sec. IV-C–IV-D, Figs. 17–19] | 7174 | Sec. IV-C–IV-D、Figs. 17–19、Eq. (15) | 单/双母线实测模拟输出波形、260 ns 死区相电压波形及二范数误差公式；核对实测波形时回查。 |
| [pdf:p10 Sec. IV-D–V-A, Table II] | 7175 | Table II、Figs. 20–21、Eq. (16)、Sec. V-A | 三模型误差总表、双母线纹波局部放大对比及 50 ms 瞬时误差曲线；核对主精度表时回查。 |
| [pdf:p11 Sec. V-B–V-D, Table III] | 7176 | Sec. V-B–V-D、Figs. 22–23、Eqs. (17)–(20)、Table III | 步长关键路径公式、$N$ 台扩展拓扑及 $N=1\text{–}17$ 延时与 LUT/DSP 扩展图与表；核对资源数据时回查。 |
| [pdf:p12 Sec. VI] | 7177 | Sec. VI、Refs [1]–[22]、Bios | 布线拥塞解释、多 FPGA 与元件库结论及参考文献；核对结论与引文时回查。 |
