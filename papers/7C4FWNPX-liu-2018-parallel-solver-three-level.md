# A Parallel Solver to the Three-Level VSC Modeling for HIL Application

**作者**：Chen Liu, Rui Ma, Hao Bai, Franck Gechter, Fei Gao
**出处**：2018 IEEE Transportation Electrification Conference and Expo (ITEC)
**年份**：2018
**DOI**：10.1109/itec.2018.8450108
**Zotero key**：7C4FWNPX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与路线**：面向高开关频率电力电子 HIL 实时仿真，论文针对二极管钳位三电平 VSC 提出并行 FPGA 架构，目标为 40 ns 步长、固定时间线、免多开关插值及网格与驱动同步 [pdf:p1 Abstract, Sec. I]。引言对比四类既有方案：ADC [6][7] 用 LC 伴随电路保导纳恒定但需收敛且易诱发振荡；全状态查表 [8] 可达几十 ns 但受存储限制；NTT 配流水线 Gauss-Jordan 耗时 1 µs [9]；串行梯形法并行度低 [10][11] [pdf:p1 Sec. I]。
- **并行预测-校正 ODE**：将串行预测-校正改为同拍并行（引 [12]）：$t_n$ 拍并行算跨 $2h$ 显式预测 $\hat{y}_{n+2}$ 与步长 $h$ 校正 $y_{n+1}$（调用上拍 $\hat{y}_{n+1}$），作者报加速比可达 2，并由 $dy/dt=Ky$（$\text{Re}(K)<0$）按隐式梯形递推称其数值 A-稳定 [pdf:p2 Sec. II, Fig. 1]。
- **理想开关与图论矩阵**：采用零/无穷大阻抗瞬时布尔开关，用预测电流 $\hat{i}_{\text{sw}}(t)$ 代上步电流联合 $V_g(t)$ 判别开关以消 1 步滞后，并给出死区判别式 [pdf:p2–p3 Sec. III.A]。电感/电容等效为电流/电压源，由关联矩阵 $A I_B=0$ 求支路电流，再按孤立/耦合节点构造开关电压方程 $A_k V_N=E_s$ [pdf:p3 Sec. III.B, Fig. 3–4]。
- **三电平分区与 FPGA 实现**：将拓扑拆为交流 RL（N1）、开关网络（N2）与直流双电容负载（N3）并以受控源耦合，依托上拍预测值 $\hat{x}_{(n+1)}$ 实现无步长延迟交换 [pdf:p4–p5 Sec. IV–V.A, Fig. 5–9]。FPGA 以 32-bit 定点乘加并行实现 P/C 步与开关状态机，并于 LabVIEW FPGA 单周期循环落地 [pdf:p4–p5 Sec. IV, V.B]。
- **验证边界与未报告项**：仅在 NI FlexRIO PXIe-7975R（XC7K410T）验证单台三相三电平 VSC 的 40 ns 模型，对比 MATLAB SimPowerSystems 的 $V_d$、误差与三相电流 [pdf:p4–p6 Sec. V]。未报告：双 PI 参数与直流给定、PWM 与开关频率、死区时间、Simulink 步长、32-bit 定点 Q 格式、三相电流定量误差、示波器实测 I/O 波形及外接控制器闭环 HIL 数据 [pdf:p5–p6 Sec. V.B–C]；摘要/引言述 HLS（引 Vivado HLS [10][11]），但实现节未给 HLS 数据，实为 LabVIEW FPGA [pdf:p1], [pdf:p5–p6]。
- **原文排版注记**：正文引 `Fig. 2` 但全文缺图；`Eq. (8)`、`Eq. (17)` 重号；`Fig. 10` 图题印 `Simulation State Flow Chart` 实为 PXIe 硬件照；p6 两图均标 `Fig 11`；`Eq. (3)/(21)/(26)/(29)/(30)` 及 `Fig. 7` 下电容有个别下标印刷差异 [pdf:p2–p6]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 并行 ODE 与稳定性（Eq. 1–8 左栏）：$y'=f(t,y)$；预测 $\hat{y}_{n+2}=y_n+2hf(t_n,y_n)$（Eq. 2）；校正原文印 $y_{n+1}=y_n+(h/2)(f(t_n,\hat{y}_{n+1})+f(t_n,y_n))$（Eq. 3）；误差界 $\varepsilon_n=|y(t_n)-y_n|<C$（Eq. 4）；由 $y_{n+1}=y_n+(h/2)(Ky_n+Ky_{n+1})$（Eq. 5）得 $y_{n+1}=(1+0.5Kh)/(1-0.5Kh)\cdot y_n$（Eq. 6）、同系数 $\delta_{n+1}$（Eq. 7）及 $|\delta_{n+1}|\le|\delta_n|$（Eq. 8 左栏）[pdf:p2 Sec. II]。
  - 开关与图论（Eq. 8 右栏–19）：二极管 $i_{\text{switch}}(t-h)>0$ 导通（Eq. 8 右栏）；IGBT 需同时 $V_g(t)>0$，实作代以 $\hat{i}_{\text{switch}}(t)$（Eq. 9）；死区原文印 $S1=0\,(V_{g1}=0)$ 或 $1\,(V_{g1}>0\text{ or }(V_{g1}+V_{g2}=0\ \&\&\ \hat{I}_c(t)<0))$（Eq. 10）。KCL：$A I_B=0$（Eq. 11）；$A_k V_N=E_s$（Eq. 15, 17, 19），$B_k(i,j)$ 按孤立（对角 $1+S_1\cdots S_n$，Eq. 17 重号）与耦合节点（对角 $1+S_1+\cdots+S_n$，Eq. 18）构造 [pdf:p2–p3 Sec. III]。
  - 三电平分区（Eq. 20–30）：N2 开关电流（Eq. 20–21）得 $I_3=I_d/3-I_{S1}$、$I_6=I_d/3+I_{S4}$ 及直流汇流 $I_{dc1}=\sum I_3$、$I_{dc2}=\sum I_6$（Eq. 22–25），由 $B_{k1}V_{N1}=E_{s1}$、$B_{k2}V_{N2}=E_{s2}$ 解得 $V_A=V_{A1}+V_{A2}$（Eq. 26）。N1：$L_{si}di_i/dt=U_{si}-R_{si}i_{si}-U_{iO}$（Eq. 27–28）；N3 原文印 $C_{d1}dU_1/dt=i_{dc1}-(U_1-U_2)/R$、$C_{d2}dU_2/dt=-i_{dc2}-(U_1-U_2)/R$（Eq. 29–30）[pdf:p4–p5 Sec. V.A]。
- **电路与硬件配置**：交流源 330 V（幅值）/ 50 Hz；$L_{s}=20\times 10^{-5}\text{ H}$、$R_{s}=10^{-4}\ \Omega$；$C_{d1,d2}=75\times 10^{-3}\text{ F}$、$R_d=1.25\ \Omega$；双 PI 直流调压保单位功率因数 [pdf:p4 Sec. V.A], [pdf:p6 Sec. V.C]。平台为 Kintex-7 `XC7K410T`（NI PXIe-7975R）、PXIe-8135 机箱、NI 5741（200 MHz）；LabVIEW FPGA + RT；32-bit 定点；满足 5 ns 约束，单周期循环 25 MHz，计算时间 40 ns [pdf:p5 Sec. V.B, Fig. 10]。
- **核心量化表（Table 1 [pdf:p5 Table 1]）**：左列因排版截断（括号为对应 XC7K410T 项）；多行实印百分比与 `Occupied/Available` 商不同，如实附注：

| 指标（原文截断印字 / 对应项） | Occupied | Available | 原文实印 Percen / 备注 |
|---|---:|---:|---|
| `Total`（Total Slices） | 17,566 | 63,550 | 27.6% |
| `Slice`（Registers） | 42,642 | 508,400 | 11.2%（商约 8.4%） |
| `Slice`（LUTs） | 47,028 | 254,200 | 25.8%（商约 18.5%） |
| `Block`（RAMs） | 91 | 795 | 11.6%（商约 11.4%） |
| `DSP48s` | 120 | 1,540 | 17.7%（商约 7.8%） |
| `Time`（单步） | 40 ns | N/A | 结论述 below 40 ns；预计算延迟 40 ns [pdf:p6 Sec. VI] |
| `Clock`（频率） | 200 MHz | N/A | 对应 5 ns 约束；单周期循环正文述 25 MHz [pdf:p5 Sec. V.B] |

- **精度结果**：相对 MATLAB SimPowerSystems，正文与结论报 $V_d$ 整体相对误差 `< 0.8%`（`Fig. 11` 下子图 0.1–0.3 s 曲线在 0.18 s 附近峰值处于 0.8%–0.9%）；三相电流（0.2–0.3 s）定性吻合，未报定量误差 [pdf:p6 Sec. V.C, Fig. 11–12, Sec. VI]。

## 3. 视觉与证据地图（逐页回查索引）

> 注：源 PDF 字体编码异常致文本层整体乱码，所有公式、图注、数值及表格核对须直看源 PDF 页图。

| 物理页（印页） | 章节与资产 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1]（108） | Title, Abs., Sec. I | 题名、单位、三理念、四类既有路线综述 | 核对署名、摘要及 Ref [6]–[11] |
| [pdf:p2]（109） | Sec. II–III.A, Eq. 1–9, Fig. 1 | 并行预测-校正图（Fig. 1）、稳定性、开关式 | 核对 Fig. 1、Eq. (3)/(5) 与 (8) 重号 |
| [pdf:p3]（110） | Sec. III.A–B, Eq. 10–19, Fig. 3–4 | 死区式、图论图（Fig. 3/4）、开关电压矩阵 | 核对节点编号、Eq. (10) 与 (15)–(18) |
| [pdf:p4]（111） | Sec. IV–V.A, Eq. 20–22, Fig. 5–8 | FPGA 架构（Fig. 5）、流程图（6）、分区（7）与树图（8） | 核对定点通路、反馈拍数与支路 |
| [pdf:p5]（112） | Sec. V.A–B, Eq. 23–30, Fig. 9–10, Table 1 | 直流汇流与矩阵解、分区（9）、离散式、台架（10）、Table 1 | 核对 Table 1 截断与百分比、25/200 MHz |
| [pdf:p6]（113） | Sec. V.C, VI, Refs 1–13, Fig. 11（二）, 12 | LabVIEW 框图与 $V_d$ 误差（两 Fig. 11）、三相电流（12）、文献 | 核对误差峰值与 <0.8%、确认无示波器图 |
