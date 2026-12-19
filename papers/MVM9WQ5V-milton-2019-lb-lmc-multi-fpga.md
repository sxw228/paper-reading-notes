# Real-Time Multi-FPGA Simulation of Energy Conversion Systems

**作者**：Matthew Milton, Andrea Benigni, Antonello Monti
**出处**：IEEE Transactions on Energy Conversion, Vol. 34, No. 4, pp. 2198–2208, December 2019
**年份**：2019
**DOI**：10.1109/TEC.2019.2938811
**Zotero key**：MVM9WQ5V
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **研究问题**：单 FPGA 运行延迟基线性多步复合法（LB-LMC）虽达 50 ns 步长，但逻辑资源随规模线性增长并触及单片上限，串行复用又会拉长步长 [pdf:p1 Sec. I]、[pdf:p3 Sec. II]。本文提出 LB-LMC 节点分解（ND）扩展及多 FPGA 并行架构，实现非线性电能变换系统 100 ns 实时仿真 [pdf:p1 Abstract]。
- **LB-LMC 线性/非线性分离**：线性元件（L、C）隐式离散为固定伴随电导与历史源；非线性元件（变流器、饱和变压器）以显式状态方程驱动理想受控源，无开关支路且电导矩阵 $G$ 恒定，离线求逆或 LU 分解后在线无迭代求解，可直接对线性网络用诺顿定理与多端口理论 [pdf:p2–p3 Sec. II, Fig. 1]。
- **无延迟诺顿端口分解（ND）**：按边界节点剖分网络，在开路端口接入其余子网（多子网耦合时取合并等效，如 $Y_{BC},I_{BC}$）的精确多端口诺顿等效 [pdf:p3–p4 Sec. III-A, Fig. 2–6]。各子网同一步内直接交换电流注入，无步长延迟，无需 MATE/Diakoptics 的中央求解器 [pdf:p2 Sec. I]、[pdf:p3–p4 Sec. III-A]。离线借 MNA 测试电路（1 V/0 V 探针与内部 1 V/1 A 激励）提取 $Y_{ii},Y_{ji},\alpha_{i,l},\beta_{i,m}$，并按 7 步算法组装各子网 $G_s,b_s(t)$ 及预求逆 $G_s^{-1}$ [pdf:p4–p6 Fig. 7–8, Sec. IV]。
- **板间通信与调度**：规避串行收发器数百纳秒延迟，采用源同步、中心对齐（随路时钟相移 90°）、DDR 全双工并行总线与 1 bit 到达标志，无握手及检错/纠错，靠屏蔽差分线与 CDC 同步器保障传输 [pdf:p6–p7 Sec. V-B]、[pdf:p9 Fig. 12]。外部单一主时钟等延迟送入各板，四态 FSM（求解—更新—交换—等待）同步；对称子网可合并求解与更新，用 leapfrog 使能信号上升/下降沿交替触发计算与通信 [pdf:p7 Sec. V-C, Fig. 9]、[pdf:p8 Sec. VII-A]。
- **验证边界与未报告项**：硬件仅实测 **2 片 FPGA** 拆分 6 变流器 39 节点微网（半桥、50 kHz、开环、100 ns 步长）的即时启停 [pdf:p8–p9 Sec. VI–VII, Fig. 14–15]；三子网以上仅见概念图 [pdf:p3 Fig. 4]，最优分区留待后续，过度分解会抬高通信与资源开销 [pdf:p5–p6 Sec. IV-C]、[pdf:p10 Sec. VIII]。精度仅以**离线双精度浮点**对比未分解 LB-LMC，未报告硬件实时波形对离线或商业 EMT 工具的误差 [pdf:p10 Sec. VII-C, Table II]。电路具体参数、求解器数制/位宽、交换电流数、BRAM 及最高主频均未报告 [pdf:p7–p8 Sec. V-B, VI–VII]、[pdf:p10 Table I]。

## 2. 关键公式、实验配置与核心量化表

| 公式 | 核心表达 | 含义与原稿微差 | 位置 |
|---|---|---|---|
| (1)–(2) | $\frac{di_i^n}{dt},\frac{dv_j^n}{dt}=f(v,i,x^n,u^n,t)$ | 非线性元件连续状态方程；正文说明写作大写 $X_i^n$、无上标 $u_i$ | [pdf:p2 Eq. (1)–(2)] |
| (3)–(5) | $I_i^n,V_j^n=f(\cdot,k)$；$Gx(k+1)=b(\cdot)$ | 显式离散并行源更新与恒定 $G$ 单步求解 | [pdf:p2 Eq. (3)–(5)] |
| (6)–(7) | $G_sx_s(t+\delta t)=b_s(t)$；$b_s=b'_s+h_{\neq s}$ | 子网求解；$h_{\neq s}$ 为同步长无延迟外子网诺顿注入 | [pdf:p4 Eq. (6)–(7)] |
| (8)–(9) | $I_i=\sum\alpha_{i,l}I_l+\sum\beta_{i,m}V_m$；$G_{sub}x_p=b_{probe}$ | 端口电流线性组合与离线 MNA 探针求参方程 | [pdf:p5 Eq. (8)–(9)] |
| (10)–(11) | $[+I_1\;-I_1\;+I_2\;-I_2\;\cdots]^T$ 与端口电导矩阵 | 嵌入 $G_s,b_s$；Eq. (11) 改记 $Y_{in},Y_{tr}$，右下角端口 $k$ 印作 $\pm Y_{trkk}$ | [pdf:p5 Eq. (10)–(11)] |

- **算例与平台**：6 台半桥变流器（$f_{sw}=50\text{ kHz}$），1 台 DC-DC 降压至 12 kV 直流母线，5 台 DC-AC 供带滤波电容的三相阻性负载；39 节点跨正负母线拆为子网 A（22 节点，1 DC-DC + 2 DC-AC）与子网 B（19 节点，3 DC-AC），共享 2 个边界节点 [pdf:p8 Sec. VI, Fig. 10–11]。2 块 Xilinx KC705（`XC7K325T`：840 DSP、203,800 LUT、407,600 FF），求解器由 C++（`LBLMC-Solver` [16]）经 `Vivado HLS 2016.1` 综合为 VHDL，外围模块（开环控制器、总线、时钟、FSM）用 VHDL 实现 [pdf:p8 Sec. VII-A]、[pdf:p10 Table I]。FMC 线缆跑 16 位全双工 DDR 总线（220 MHz，0° 输出/90° 随路时钟）与 `FSM Sync`；步长 100 ns（20 MHz 引擎单周期 50 ns + 交换 $\le 50\text{ ns}$，leapfrog FSM）；FPGA 2 经 TI `DAC34H84EVM`（16 位 4 通道）接示波器并配片内 datalogger 采样 $V_{3ph},I_{DCbus}$ [pdf:p8–p9 Sec. VII-A–B, Fig. 12–13]。

| XC7K325T 综合配置（Table I [pdf:p10 Table I]） | DSP（840） | LUT（203,800） | FF（407,600） | BRAM |
|---|---|---|---|---|
| 未分解（单 FPGA 1） | 1,114（133%） | 46,239 | 6,974 | 未单列 |
| 分解后（单 FPGA 1） | 1,178（140%） | 51,483 | 10,240 | 未单列 |
| 分解后（双 FPGA 1 \| 2） | 552 \| 552 | 17,473 \| 16,308 | 3,117 \| 2,876 | 未单列 |

*微差注记*：单板分解因原矩阵块对角且增设注入开销而高于未分解版 [pdf:p10 Sec. VII-C]，但双板合计（1,104 DSP、33,781 LUT、5,993 FF）低于单板两列，原文未解释差额及外围统计口径 [pdf:p10 Table I]。

| 离线双精度 2-范数误差（Table II [pdf:p10 Table II]） | 未分解 vs. A | 未分解 vs. B | 实时波形指标（[pdf:p10 Fig. 16]） |
|---|---|---|---|
| Overall Error % | $2.563\times 10^{-4}$ | $3.237\times 10^{-4}$ | 纹波周期 $20\;\mu\text{s}$（50 kHz） |
| Greatest Error % | $0.628\times 10^{-3}$ | $0.370\times 10^{-3}$ | 局部放大步长 $100\text{ ns}$ |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页（印刷） | 核心定位 | 事实要点与回查用途 |
|---|---|---|
| [pdf:p1]（2198） | Abstract, Sec. I | 题名、作者、DOI、ONR 资助、单板资源瓶颈与 100 ns 目标 |
| [pdf:p2]（2199） | Sec. I–II, Eq. (1)–(5) | 与 MATE/Diakoptics/[4] 对比、两项贡献、LB-LMC 方程及 $x_i^n/X_i^n$ 微差 |
| [pdf:p3]（2200） | Sec. II–III-A, Fig. 1–4 | 双 DC-DC 伴随模型（Fig. 1）、二/三子网无延迟诺顿分解（Fig. 2–4） |
| [pdf:p4]（2201） | Sec. III, Eq. (6)–(7), Fig. 5–7 | 与延迟法 [13][14] 对比、自然解耦（Fig. 5）、通用诺顿与探针（Fig. 6–7） |
| [pdf:p5]（2202） | Sec. IV-A–C, Eq. (8)–(11) | 诺顿电流组合、MNA 离线求参与矩阵嵌入（含 Eq. (11) $Y_{trkk}$ 微差） |
| [pdf:p6]（2203） | Sec. IV-C–E, V-A–B, Fig. 8 | 分区原则、7 步算法、离线/在线流程图（Fig. 8）、串行延迟问题 |
| [pdf:p7]（2204） | Sec. V-B–C, Fig. 9 | 源同步 DDR 总线（无握手/检错、CDC、16/64 位例）、全局 FSM（Fig. 9） |
| [pdf:p8]（2205） | Sec. VI, VII-A, Fig. 10–11 | 6 变流器 39/22/19 节点微网（Fig. 10）、稀疏图（Fig. 11）、KC705 配置 |
| [pdf:p9]（2206） | Sec. VII-B–C, Fig. 12–15 | 两板框图（Fig. 12）、实物（Fig. 13）、关断模拟与启动日志（Fig. 14–15） |
| [pdf:p10]（2207） | Sec. VII-C, VIII, Fig. 16, Table I–II | 50 kHz 纹波与 100 ns 放大（Fig. 16）、资源表、误差表及结论 |
| [pdf:p11]（2208） | Refs. [12]–[17], Biographies | 参考文献（含 `LBLMC-Solver` [16]）与作者简介 |
