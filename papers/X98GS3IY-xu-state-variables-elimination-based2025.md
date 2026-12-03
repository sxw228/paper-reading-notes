# A State Variables Elimination-Based EMTP-Type Constant Admittance Equivalent Modeling Method for Power Electronic Converters

**作者**：Mingwang Xu, Wei Gu, Yang Cao, Shuaixian Chen, Fei Zhang, Wei Liu
**出处**：IEEE Transactions on Power Delivery, Vol. 40, No. 2, pp. 1100–1113
**年份**：2025
**DOI**：10.1109/TPWRD.2025.3539334
**Zotero key**：X98GS3IY

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大规模电力电子系统（如百兆瓦 PVPP、PET）在 EMT 仿真中节点维数高、开关切换导致导纳矩阵时变求逆开销大（作者称 PSCAD/EMTDC 以 10 µs 步长仿 100 MW 光伏电站 1 s 耗时超 3 小时）；传统节点消去法（NEM）串行度高且每步需对时变内部导纳矩阵求逆 [pdf:p1–p2 Sec. I.A–I.B]。
- **方法机制（三层架构 + 矩阵分裂 + 混合积分）**：采用“网络—节点电压—历史电流源”三层架构，分三步建模 [pdf:p2–p5 Sec. II.A–II.B, III.A, Fig. 1, Fig. 3]：
  1. **状态方程构建与分裂**：以电容电压 $u_C$、电感电流 $i_L$ 为状态变量（直流口含电容时增广直流注入电流 $i_d$），开关采用二值电阻模型（$r_{\text{on}}/r_{\text{off}}$），将状态矩阵分裂为恒定阵 $A_\alpha$ 与开关时变阵 $A_\beta$，并附加端口输出方程 $i_s=Px$ [pdf:p3 Sec. II.B.1, Fig. 2]。
  2. **恒定导纳端口等值**：对 $A_\alpha x$ 与输入 $Bu_n$ 用梯形积分、对时变项 $A_\beta x$ 用前向欧拉积分，消去 $x(t+\Delta t)$ 得低阶端口方程 $i_s(t+\Delta t)=Y_n u_n(t+\Delta t)+i_h(t)$；$Y_n$ 为常阵，开关变化仅体现在可预存矩阵 $R$ 中，免去在线求逆 [pdf:p3–p4 Sec. II.B.2, II.B.4]。
  3. **状态变量逆解与更新**：外网联立求得 $u_n(t+\Delta t)$ 后，由常系数方程直接逆解 $x(t+\Delta t)$ 更新历史电流源并可还原桥臂/变压器内部电气量，无需如 NEM 反算内部支路 [pdf:p4 Sec. II.B.3]、[pdf:p8 Sec. IV.B–IV.C, Fig. 10]。
- **稳定性、振荡与闭锁**：离散转移阵 $\varphi=QR$ 稳定条件为谱半径 $\rho(\varphi)<1$，二电平 VSC 参数扫描显示电容对步长约束最严（测试范围内 $\Delta t\le 112\text{ }\mu\text{s}$ 稳定） [pdf:p4 Sec. II.B.2, Table I]。检测到非状态变量突变致数值振荡时切换为后向欧拉积分 [pdf:p4 Sec. II.C]。闭锁模式按二极管电流/电压判据更新 $S_{\text{diode}}$（$r_{\text{off}}=1\times 10^6\text{ }\Omega$），不改变等值拓扑 [pdf:p4 Sec. II.D]。
- **复杂度与适用对象**：理论复杂度由 NEM 的 $O(n^3)$ 降至 $O(q^2)$（Fig. 8(a) 算例运算量由 488 降至 195） [pdf:p5–p6 Sec. III.B, Fig. 4, Table II]。应用于 PVPGU（单单元降 10 维，百兆瓦 PVPP 降超 1000 维）与 CHB-DAB PET [pdf:p6–p8 Sec. IV.A–IV.B, Fig. 5–9]。
- **边界与未报告项**：验证含 50 V VSC 物理平台、OP4610 RT-LAB 1 µs 步长 HIL（1000 V DAB）、PSCAD 3–50 机多变换器、5 模块 PET 及改进 IEEE 118 节点系统 [pdf:p8–p12 Sec. V]。未报告项：物理实验与 HIL 仅作波形对比，未给量化误差及 OP4610 资源/单步耗时；闭锁与后向欧拉切换无独立算例波形；CHB-DAB 变压器忽略铜/铁损与铁芯饱和 [pdf:p7 Sec. IV.B]、[pdf:p9 Sec. V.A–V.B]；Sec. V.C.2 文字将 SR1/SR2 定义为 RM/EM 与 RM/NEM，而 Fig. 20 与 Table IV 将 SR1/SR2 定义为 RM/NEM 与 RM/EM [pdf:p11–p12 Fig. 20, Table IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心方程** [pdf:p3–p4 Eq. (3)–(12)]：$M\dot{x}=(A_\alpha+A_\beta)x+Bu_n$，$i_s=Px$；消元得 $i_s(t+\Delta t)=Y_n u_n(t+\Delta t)+i_h(t)$、$x(t+\Delta t)=Ku_n(t+\Delta t)+\varphi(t)$，其中 $Q=(M-\frac{\Delta t}{2}A_\alpha)^{-1}$，$R=M+\frac{\Delta t}{2}A_\alpha+\Delta t A_\beta$，$Y_n=\frac{\Delta t}{2}PQB$，$K=\frac{\Delta t}{2}QB$，$i_h=PQRx+\frac{\Delta t}{2}PQBu_n$。稳定性扫描（Table I）：$L\in[1,10]\text{ mH}$ 时 $\Delta t\le 560\text{ }\mu\text{s}$；$C\in[100,8000]\text{ }\mu\text{F}$ 时 $\le 112\text{ }\mu\text{s}$；$R_L\in[5,100]\text{ }\Omega$ 时 $\le 505\text{ }\mu\text{s}$ [pdf:p4 Table I]。
- **复杂度式** [pdf:p5–p6 Eq. (17)–(20)]：$T_{\text{sum}}^{\text{NEM}}=\frac{2}{3}n^3+(2m+3)n^2+4nm^2+nm-\frac{2}{3}n\sim O(n^3)$；$T_{\text{sum}}^{\text{proposed}}=(2p+3)q^2+2pq\sim O(q^2)$。
- **平台配置**：物理台（Imperix 控制器 + 50 V/5 kHz VSC，V/F 控制）；HIL（RT-LAB OP4610 + Imperix，1 µs，1000 V/10 kHz DAB）；离线（PSCAD/EMTDC 对比 RM/NEM，i5-12600K 3.70 GHz、16 GB RAM） [pdf:p9–p11 Sec. V.A–V.C]。

| 验证场景与工况 | 步长/时长 | 相对 RM 最大相对误差 (MRE) 或仿真耗时/加速比 | 源定位 |
| --- | --- | --- | --- |
| System 1（三机 25/50/22 kV）交流母线 A 相接地（0.5 s，0.01 s） | 10 µs / 2 s | $P_1$ 1.81%、$P_2$ 1.95%、$U_a$ 0.43%、$I_{ga}$ 0.41% | [pdf:p10 Table III, Fig. 16] |
| System 1 变换器 3 直流短路（0.9 s，0.05 s） | 10 µs / 2 s | $P_3$ 0.78%、$U_a$ 0.10%、$P_{\text{load}}$ 0.04%、$I_{ga}$ 1.41% | [pdf:p10–p11 Fig. 17] |
| System 1 断开 S2 减载（1.5 s，0.1 s） | 10 µs / 2 s | $P_{\text{load}}$ 0.03%、$I_{ga}$ 0.23% | [pdf:p10–p11 Fig. 18] |
| System 2（5 模块 6 kV/10 kHz PET）直流接地（1.5 s，0.02 s） | 1 µs / 2 s | $U_{\text{dc}}$ 0.06%、$U_{T2}$ 0.07%、$i_{T1}$ 1.48% | [pdf:p10–p11 Table III, Fig. 19] |
| 多变换器效率（1–50 台） | 未单列 | 50 台时 EM 相对 RM >7×，相对 NEM >2×（NEM/RM 近 3×） | [pdf:p11 Sec. V.C.2, Fig. 20] |
| 改进 IEEE 118 节点（PVPP 260+j122.74 MVA）节点 34 接地 | 未单列 | $U_{34}$ 0.52%、$P_{19}$ 0.81%、$U_{36}$ 0.35%、$P_{40}$ 1.0% | [pdf:p11–p12 Fig. 21–22] |
| IEEE 118 节点不同开关频率（1 s 仿真） | 1 s 仿真 | 2 kHz：RM 5310.223 s / NEM 2095.589 s / EM 801.221 s（2.534× / 6.628×）；5 kHz：8762.267 / 2266.494 / 1058.855 s（3.866× / 8.275×） | [pdf:p12 Table IV] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图/表/公式定位 | 核心内容与何时值得回查 |
| --- | --- | --- |
| [pdf:p1 Title/Sec. I] | 题名、Abstract、Sec. I.A–I.B | 核实卷期页码（Vol. 40, No. 2, April 2025, pp. 1100–1113）、DOI 与研究动机。 |
| [pdf:p2 Sec. I.B–II.A] | Sec. I.B–I.C、Sec. II.A | 核对 NEM/NAM/SSM/SSN 综述、贡献声明与三层架构思想。 |
| [pdf:p3 Fig. 1–2/Eq. (1)–(7)] | Fig. 1–2、Eq. (1)–(7) | 回查架构对比图（Fig. 1）、二电平 VSC 拓扑（Fig. 2）与矩阵分裂/混合积分。 |
| [pdf:p4 Table I/Eq. (8)–(14)] | Table I、Eq. (8)–(14) | 回查参数-步长稳定性表（Table I）、逆解方程、后向欧拉与闭锁模式判据。 |
| [pdf:p5 Fig. 3/Eq. (15)–(18)] | Fig. 3、Eq. (15)–(18) | 回查 NEM 与所提流程对比图（Fig. 3）、既有恒导纳法差异及 NEM 复杂度。 |
| [pdf:p6 Fig. 4–5/Table II] | Fig. 4–5、Table II、Eq. (19)–(26) | 回查复杂度 3D 图（Fig. 4）、NEM 对比表（Table II）、PVPGU 拓扑与等值推导。 |
| [pdf:p7 Fig. 6–8/Eq. (27)–(30)] | Fig. 6–8、Eq. (27)–(30) | 回查单/多 PVPGU 等值电路（Fig. 6–7）与 CHB-DAB 拓扑/变压器等值（Fig. 8）。 |
| [pdf:p8 Fig. 9–10/Eq. (31)–(33)] | Fig. 9–10、Eq. (31)–(33) | 回查 2 模块 PET 等值电路（Fig. 9）、内部电压反算式（Eq. 33）与流程图（Fig. 10）。 |
| [pdf:p9 Fig. 11–14] | Fig. 11–14、Sec. V.A–V.B | 回查物理与 OP4610 HIL 平台图（Fig. 11）及 VSC/DAB 实测与仿真波形（Fig. 12–14）。 |
| [pdf:p10 Fig. 15–16/Table III] | Fig. 15–16、Table III | 回查测试拓扑（Fig. 15）、系统参数表（Table III）及交流短路波形与 MRE（Fig. 16）。 |
| [pdf:p11 Fig. 17–20] | Fig. 17–20、Sec. V.C.1–V.C.3 | 回查直流短路/减载/PET 故障波形（Fig. 17–19）及 1–50 台加速比图（Fig. 20）。 |
| [pdf:p12 Fig. 21–22/Table IV] | Fig. 21–22、Table IV、Sec. VI | 回查 IEEE 118 节点拓扑（Fig. 21）、故障波形（Fig. 22）、2/5 kHz 耗时表（Table IV）与结论。 |
| [pdf:p13 Ref. 8–33] | Ref. [8]–[33]、作者简介 | 核对参考文献及前四位作者简历。 |
| [pdf:p14 Bios] | 后两位作者简介 | 核对末页作者简历（印刷页码 1113）。 |
