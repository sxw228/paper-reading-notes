# An Artificial Neural Network-Based System-Level Modeling of Power Converters for Real-Time Simulation

**作者**：Qian Li, Elena Breaz, Hao Bai, Robin Roche, Fei Gao
**出处**：2022 4th International Conference on Smart Power & Internet Energy Systems (SPIES), pp. 175–180
**年份**：2022
**DOI**：10.1109/SPIES55999.2022.10082098
**Zotero key**：4S8IV8HT

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对电力电子变换器 FPGA 实时仿真中理想二值电阻/分段线性开关模型忽略器件非线性静态伏安特性、而直接迭代求解非线性方程耗时过长的问题，提出一种基于人工神经网络（ANN）的半桥单元系统级实时建模方法 [pdf:p1 Abstract, Sec. I]。

方法包含三部分：
1. **半桥非线性静态建模与 ANN 代理**：将半桥视为基本构建单元，外部电路等效为电流源 $I_S$ 与电压源 $V_{DC}$；按互补门极信号 $g_1,g_2$ 与 $I_S$ 方向判别 4 种导通模式，将开关管与反并联二极管在关断电阻 $R_{off}$ 下的非线性联立方程统一为 $i=I-u/R_{off}$ 与 $i=f(u,T_j)$ [pdf:p2 Sec. II, Fig. 1, Eqs. (1)–(3)]。IGBT 饱和区输出特性与二极管正向指数特性参数均表示为结温 $T_j$ 的线性函数 [pdf:p2 Eqs. (4)–(6)]。为避免在线迭代，采用两层前馈 ANN（2 输入 $I,T_j$、5 隐藏神经元 `tansig`、1 线性输出 $u$）分别拟合 IGBT 与二极管静态特性，离线以数值解生成 330,011 组样本并由 MATLAB 贝叶斯正则化训练 [pdf:p2–p3 Sec. II, Fig. 2, Eq. (7)]。
2. **多相浮地交错升压变换器（FIBC）显式分网**：以 $2N$ 相 FIBC 为例，采用前向欧拉法离散 $2N$ 个电感电流与 2 个电容电压，将全电路拆分为 $2N$ 个独立半桥子电路（由 ANN 并行求解）与 1 个接口子电路（$\text{Sub}_{2N+1}$），并在步末更新电感电压与电容电流历史项 [pdf:p3–p4 Sec. III-A, Figs. 5–6, Eqs. (8)–(10)]。
3. **FPGA 定点并行与分段线性激活实现**：在 NI PXIe-7975R FlexRIO 平台通过 LabVIEW FPGA 与 IP Builder 综合为单周期定时循环 IP 核，所有变量标幺化并采用 40 位定点数；激活函数 `tansig(x)` 转为分段线性 $y=k(i)x+b(i)$（斜率与偏置存 BRAM），使硬件运算仅含乘加 [pdf:p4–p5 Sec. III-B, Fig. 7]。

**边界与未报告项**：
- 仅建模静态伏安特性（未含动态开关瞬态、栅极电阻与驱动电压影响），作者在结论中将栅极电阻与驱动电压列为未来工作 [pdf:p2 Sec. II]、[pdf:p6 Sec. IV]；实测仅针对 2 相 FIBC（$N=1$），未报告多相扩展资源/延时实测 [pdf:p5 Sec. III-C]。
- 所谓“HIL 实验”（Sec. III-D）将 FIBC 模型与双环 PI 控制器**共同部署在同一 FPGA 平台**上，由示波器经 NI 5741 信号转接模块采集，并未接入独立外部物理控制器硬件 [pdf:p5 Sec. III-D]。
- **原文型号不一致与未报告项**：p1（Sec. I）称芯片为 `XC7K70T`，而 p4（Sec. III-B）称 `XC7K410T`（Table I 资源总量对应 `XC7K410T`）[pdf:p1 Sec. I]、[pdf:p4 Sec. III-B, Table I]。未报告 `tansig` 分段数、测试时的具体结温 $T_j$ 设定值、闭环 PI 控制器参数及热网络耦合模型 [pdf:p4–p6 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 统一非线性方程 [pdf:p2 Eqs. (3)–(5)]：$i=I-u/R_{off}$，$i=f(u,T_j)$；IGBT：$I_C=a(V_{CE}-V_{on})^{z+1}-b(V_{CE}-V_{on})^{z+2}$；二极管：$I_F=I_S(e^{(V_F-R_S I_F)/V_b}-1)$。
- 前馈 ANN 映射 [pdf:p2 Eq. (7)]：$u=f_{ANN}(I,T_j)=W_o\cdot\text{tansig}\big(W_h[I,T_j]^T+b_h\big)+b_o$。
- FIBC 前向欧拉分网与误差指标 [pdf:p4 Eq. (8)]、[pdf:p5 Eq. (11)]：$i_{L_i}^{n+1}=i_{L_i}^n+(h/L_i)v_{L_i}^n$，$v_{C_j}^{n+1}=v_{C_j}^n+(h/C_j)i_{C_j}^n$；$\text{error}\%=\frac{y_{sim}-y_{ref}}{\text{RMS}(y_{ref})}\times 100\%$。

**器件、训练与电路参数** [pdf:p3 Sec. II]、[pdf:p5–p6 Sec. III-C–D]：
- 器件与 ANN：Infineon `IKQ75N120CT2`（IGBT+二极管）；$I\in[0,150]\text{ A}$（步长 $0.005\text{ A}$）、$T_j\in[20,120]\,^\circ\text{C}$（步长 $10\,^\circ\text{C}$），共 330,011 样本（7:3 划分训练/测试，归一化至 $[-1,1]$）；最优训练 MSE：IGBT $2.9425\times 10^{-5}$、二极管 $1.0633\times 10^{-5}$（1000 epoch），全工况预测相对误差均 $<2\%$ [pdf:p3 Figs. 3–4]。
- 2 相 FIBC 参数：$V_{in}=72\text{ V}$、$R_o=20\ \Omega$、$L_1=L_2=1000\ \mu\text{H}$、$C_1=C_2=200\ \mu\text{F}$、$f_{sw}=20\text{ kHz}$、$R_{off}=1000\ \Omega$；开环验证 $D=0.7$（对比）/ $0.6$（示波器）；闭环目标 $v_o=400\text{ V}$，负载扰动 $20\leftrightarrow 40\ \Omega$、输入电压扰动 $72\leftrightarrow 100\text{ V}$。

**2 相 FIBC FPGA 资源与时序（NI PXIe-7975R / `XC7K410T`，50 MHz，步长 200 ns，II=8 周期，延时 7 周期，最小步长 160 ns）** [pdf:p4 Table I]、[pdf:p5 Sec. III-C]：

| 资源项 | 总量 | 已用 | 占比 |
| --- | --- | --- | --- |
| Total Slices | 63,550 | 22,325 | 35.1% |
| Slice Registers | 508,400 | 55,724 | 11.0% |
| Slice LUTs | 254,200 | 60,782 | 23.9% |
| Block RAMs | 795 | 111 | 14.0% |
| DSP48s | 1,540 | 395 | 25.6% |

**50 ms 仿真平均误差对比（以 Simulink Simscape 非线性模型为基准）** [pdf:p5 Table II, Fig. 8]：

| 状态变量 | ANN 模型 vs Simscape | SPS 模型 vs Simscape |
| --- | --- | --- |
| $i_{L1}$ | 0.0077% | 0.49% |
| $i_{L2}$ | 0.0068% | 0.48% |
| $v_{C1}$ | 0.0059% | 0.42% |
| $v_{C2}$ | 0.0043% | 0.41% |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素 | 何时回查 |
| --- | --- | --- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者、SPIES 2022 页脚（p. 175）、DOI、Abstract、Sec. I（背景与 `XC7K70T` 笔误） | 核对元数据、200 ns 声明及研究背景 |
| [pdf:p2 Sec. II, Eqs. (1)–(7), Figs. 1–2] | Fig. 1（半桥电路与 4 模式判别框图）、Eqs. (1)–(7)（静态非线性与 ANN 公式）、Fig. 2（2-5-1 ANN 结构） | 核对半桥方程、器件特性公式与网络拓扑 |
| [pdf:p3 Sec. II–III-A, Figs. 3–4] | 样本构建细节、Fig. 3（IGBT/二极管 MSE 曲线）、Fig. 4（全工况相对误差三维图）、Sec. III-A 开头 | 核对训练超参、精确 MSE 与 $<2\%$ 误差分布 |
| [pdf:p4 Sec. III-A–B, Eqs. (8)–(10), Figs. 5–7, Table I] | Fig. 5–6（$2N$ 相 FIBC 与分网）、Eqs. (8)–(10)、Fig. 7（FPGA 并行硬件框图）、Table I（FPGA 资源表） | 核对前向欧拉分网、分段线性 `tansig` 框图与资源表 |
| [pdf:p5 Sec. III-B–D, Eq. (11), Table II, Figs. 8–9] | 40 位定点与 8/7 周期时序、Eq. (11)、Fig. 8 & Table II（ANN/SPS/Simscape 对比）、Fig. 9（示波器波形） | 核对平均误差表、电路参数与示波器实测波形 |
| [pdf:p6 Sec. III-D–IV, Refs. 1–18] | 闭环扰动工况描述、Sec. IV（结论与未来工作）、致谢、Refs. [1]–[18] | 核对扰动参数、局限声明与参考文献 |
