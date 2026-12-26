# Development and Evaluation of a Low-Cost Hardware-in-the-Loop Simulation for Synchronous Boost Converter

**作者**：Mohammed Bachiri, Driss Yousfi, Mohammed Chaker, Racha Jamila Guessous, and Andronic Boanarijesy
**出处**：Digital Technologies and Applications (S. Motahhir et al., eds.), Lecture Notes in Networks and Systems, vol. 1642, Springer Nature Switzerland AG, pp. 457–466
**年份**：2026
**DOI**：10.1007/978-3-032-07915-2_36
**Zotero key**：JPEMPTFB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子物理样机测试耗时、成本高且高功率工况存在安全隐患 [pdf:p1 Sec. 1]。现有 HIL 方案中，TI C2000 手写 C++ 虽达 860 ns 步长但不利快速原型，老旧 TMS320F28335 面临兼容与扩展顾虑，商用 RT-LAB（OP5600）成本高昂 [pdf:p2 Sec. 1]。本文以低成本 TI TMS320F28069M 配合 Simulink 自动代码生成实现同步 Boost 变换器实时 HIL 仿真，并评估 PWM 调制加低通滤波的输出重建方案 [pdf:p1–p2 Abstract, Sec. 1]。
- **方法机制**：
  1. **建模与离散化**：对含内阻 $r$ 的同步 Boost 拓扑（开关 $S$、$\bar{S}$）[pdf:p2 Fig. 1]，取 $X_1=i_L$、$X_2=V_{out}$ 建立二阶连续状态方程并以 Simulink $\frac{1}{s}$ 积分器搭建 [pdf:p3 Eqs. (1)–(5)] [pdf:p4 Fig. 2]，再替换为离散积分器 $\frac{K T_s}{z-1}$ 得离散模型 [pdf:p3 Sec. 2.3] [pdf:p4 Fig. 3]。
  2. **离线对比**：固定步长 `ode5`（100 ns）下，以 100 ns 步长 Simscape 电路为参考对比 10 µs 离散模型阶跃响应 [pdf:p4–p5 Sec. 2.4, Figs. 4–5]。
  3. **MCU 实时部署与输出重建**：经 Embedded Coder 与 C2000 库生成代码并由 CCS 烧录至 90 MHz TMS320F28069M [pdf:p2 Sec. 1] [pdf:p6 Sec. 3]。每 10 µs 步长内完成 GPIO DI 读 PWM、离散求解与片上 PWM 调制输出 $V_{out}$，外接 RC 低通滤波器解调模拟电压 $V_o$ 供示波器观测 [pdf:p6–p7 Sec. 3, Figs. 6–7]。
- **精确边界条件**：
  - **已验证范围**：单拓扑同步 Boost；10 kHz 开关频率；$T_{sHIL}=10\ \mu\text{s}$；双 TMS320F28069M（仿真器+控制器）开环阶跃实验 [pdf:p6–p8 Secs. 3–4, Table 1, Figs. 7–9]。
  - **显式前置条件**：依赖 MATLAB/Simulink、Embedded Coder、C2000 库与 CCS；单步采算输出须在 10 µs 内完成 [pdf:p2 Sec. 1] [pdf:p6 Sec. 3]；作者指出该 MCU 无法达 1 µs 或 100 ns 极小步长，仅适于中等性能应用 [pdf:p2 Sec. 1] [pdf:p6 Sec. 3] [pdf:p9 Sec. 5]；PWM 加滤波会引入幅值衰减与高频分量 [pdf:p7 Sec. 4]。
  - **本文未涵盖或未报告**：未开展闭环实验（Fig. 7 绘有 ADC 支路但正文仅做开环测试 [pdf:p6–p7 Secs. 3–4, Fig. 7]）；未报告输出 PWM 载波频率、分辨率、缩放比例及 RC 滤波阻容值与截止频率；未报告 $i_L$ 实验波形、定量误差指标（RMSE/MAE/最大偏差/延时）、单步实测耗时、CPU 占用、数制、内存占用与硬件成本；未涉及 DCM、器件损耗与复杂多管拓扑 [pdf:p9 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**（依据页图核验，修复文本层 MathML 乱码 [pdf:p3 Eqs. (1)–(5)]）：
  $$L\frac{di_L}{dt}=V_{dc}-r i_L-(1-u)V_{out},\quad C\frac{dV_{out}}{dt}=(1-u)i_L-\frac{V_{out}}{R}$$
  取 $X_1=i_L$、$X_2=V_{out}$，矩阵形式（Eq. (5)）：
  $$\begin{bmatrix}\frac{dX_1}{dt}\\ \frac{dX_2}{dt}\end{bmatrix}=\begin{bmatrix}-\frac{r}{L} & -\frac{1-u}{L}\\ \frac{1-u}{C} & -\frac{1}{RC}\end{bmatrix}\begin{bmatrix}X_1\\ X_2\end{bmatrix}+\begin{bmatrix}\frac{1}{L}\\ 0\end{bmatrix}V_{dc}$$
  离散模型仅将 Simulink 框图中 $\frac{1}{s}$ 换为 $\frac{K T_s}{z-1}$，正文未写显式差分公式 [pdf:p3 Sec. 2.3] [pdf:p4 Fig. 3]。
- **实验配置**：离线基线为 Simscape 电路（`Powergui Discrete 1e-07 s.`）配 `ode5`（100 ns）对比 10 µs 离散模型 [pdf:p4–p5 Sec. 2.4, Fig. 4]；实物用两块 90 MHz TMS320F28069M LaunchPad（USB 连 PC/CCS，GPIO 传 10 kHz PWM）、面包板 RC 低通滤波器及 100 MHz / 2 GS/s 示波器 [pdf:p6–p8 Secs. 3–4, Figs. 7–9]。

| 类别 | 参数 / 指标 | 原文数值或事实 | 源 PDF 定位 |
|---|---|---|---|
| 变换器 | $V_{dc}$ / $L$ / $C$ | 100 V / 20 mH / 20 µF | [pdf:p6 Table 1] |
| 变换器 | $r$ / $R_L$ | 0.01 Ω / 100 Ω（文本层缺 Ω，页图核实） | [pdf:p6 Table 1] |
| 步长与频率 | $F_{pwm}$ / $T_s$ / $T_{sHIL}$ | 10 kHz / 100 ns / 10 µs | [pdf:p6 Table 1] |
| 硬件平台 | 仿真器与控制器 MCU | 双 TI TMS320F28069M（90 MHz） | [pdf:p6–p7 Sec. 3, Fig. 7] |
| 仪器与基线 | 示波器 / 文献 [1] 步长 | 100 MHz, 2 GS/s / 860 ns（C2000 手写 C++） | [pdf:p2 Sec. 1] [pdf:p7 Sec. 4] |
| 量化结果 | 误差、耗时、RC 值、成本 | 原文未报告（仅波形图与定性吻合描述） | [pdf:p4–p8 Secs. 2.4–4] |

- **原稿口径微差（中性并列）**：① Sec. 2.2 写 `ON (u = 0)`、`OFF (u = 1)`，而同页 Eqs. (1)–(5) 耦合项为 $(1-u)$（按方程 $u=1$ 对应导通、$u=0$ 对应关断）[pdf:p3 Sec. 2.2]；② 负载在 Fig. 1 与 Table 1 记 $R_L$，在 Eqs. (2)–(5) 与 Figs. 2–3 记 $R$ [pdf:p2 Fig. 1] [pdf:p3 Eqs. (2)–(5)] [pdf:p6 Table 1]；③ Table 1 给定 $V_{dc}=100\text{ V}$、Fig. 4 参考为 `Vdc/(1-u)`、波形由约 100 V 过渡至 200 V，而 Sec. 2.4 称“200 V input”、Sec. 4 与 Fig. 8 称“step response of 200 V”[pdf:p4–p8 Secs. 2.4–4]；④ Sec. 2.4 称 Fig. 5 为 Simscape 与离散模型对比，Sec. 4 称 Fig. 8 为离线与 HIL 对比，但源 PDF 中 Fig. 5 与 Fig. 8 版面图像完全重合（均标图例 `Simulation`/`Real Time Simulator` 及相同三处放大插图，右侧放大图横轴并列 `0.022 0.024` 与 `x10^-3`）[pdf:p5 Fig. 5] [pdf:p8 Fig. 8]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 原文节 / 图 / 表 | 核心展示内容 | 建议直看源 PDF 页的场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. 1 | 题名、作者单位、LNNS 1642 出处、DOI、10 µs 摘要 | 核对题录、作者与出版信息 |
| [pdf:p2] | Sec. 1, Sec. 2.1, Fig. 1 | 文献 [1]/[11]/[8] 对比；Fig. 1 同步 Boost 拓扑 | 核实拓扑元件与综述口径 |
| [pdf:p3] | Sec. 2.2–2.3, Eqs. (1)–(5) | 连续状态方程与矩阵形式（文本层含 MathML 乱码） | 必看页图核验公式与 $u$ 定义微差 |
| [pdf:p4] | Figs. 2–3, Sec. 2.4 | 连续（$\frac{1}{s}$）与离散（$\frac{K T_s}{z-1}$）框图、`ode5` 配置 | 核验前向欧拉离散积分器结构 |
| [pdf:p5] | Figs. 4–5 | Fig. 4 Simscape 对比程序；Fig. 5 阶跃对比曲线 | 核对参考电路并与 Fig. 8 图像比对 |
| [pdf:p6] | Table 1, Sec. 3 | Table 1 参数表（页图含 Ω）；MCU 架构与步长限制 | 核实 Ω 单位与 1 µs/100 ns 算力上限 |
| [pdf:p7] | Figs. 6–7, Sec. 4 | MCU 程序框图、HIL 全系统框图及开环实验说明 | 核实 GPIO/PWM/RC 链路与 ADC 支路 |
| [pdf:p8] | Figs. 8–9 | Fig. 8 曲线（与 Fig. 5 重合）；Fig. 9 双板与滤波实拍 | 核对实物接线及 Fig. 8/Fig. 5 重合 |
| [pdf:p9] | Sec. 5, Ack., Refs [1]–[9] | 结论、未来工作、TRONICO ATLAS 致谢与前 9 条引文 | 核实结论边界与前期文献出处 |
| [pdf:p10] | Refs [10]–[13] | 文献 [10]–[13] 完整著录（含 F28335 与 WBG 文献） | 追查引文 [11] 等基线文献题录 |
