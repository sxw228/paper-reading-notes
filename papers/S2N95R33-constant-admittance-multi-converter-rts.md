# A Real-Time Simulation Model with Constant Admittance Matrix for Multiple Grid-Connected Converters System

**作者**：Mingwang Xu, Jiyuan Liu, Wei Gu, Yang Cao, Shuaixian Chen, Fei Zhang, Wei Liu, Yongming Tang, He Li
**出处**：IEEE Transactions on Power Electronics (Early Access / Accepted)
**年份**：2025
**DOI**：10.1109/TPEL.2025.3576605
**Zotero key**：S2N95R33

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：针对多并网变流器系统实时仿真（RTS），论文指出两类局限：基于半步/一步时延的电路级解耦会引入精度损失，且适用步长随场景变化；SSN、UCM 等求解级方法未能彻底分割电路，并行度受限 [pdf:p1–p2 Sec. I]。论文提出结合半步预测-校正积分的恒定导纳解耦模型及 FPGA 硬件求解引擎 [pdf:p1–p2 Abstract, Sec. I]。

**方法机制**：
1. **开关状态空间建模**：以含 2 个直流分裂电容 $C$、3 个交流电感 $L$ 及 6 个开关（$S_1$–$S_6$，导通电阻 $R_{\text{on}}$、关断电阻 $R_{\text{off}}$、同桥臂和 $R_{\text{sum}}=R_{\text{on}}+R_{\text{off}}$）的两电平三相 VSC 为对象，建立状态方程并将状态矩阵 $\mathbf{A}$ 分为常对角块 $\mathbf{A}_\alpha$ 与时变非对角块 $\mathbf{A}_\beta$ [pdf:p2–p3 Sec. II.A–II.B, Fig. 1, Eq. (1)–(5)]。
2. **半步预测-校正与恒导纳解耦**：$[t, t+\Delta t/2]$ 采用显式预测，$[t, t+\Delta t]$ 对 $\mathbf{A}_\alpha\mathbf{x}+\mathbf{B}\mathbf{u}$ 采用梯形积分、对 $\mathbf{A}_\beta\mathbf{x}$ 采用中点积分 [pdf:p3 Eq. (6)–(7)]。消去预测值后得到无迭代递推式，输出矩阵 $\mathbf{Y}$ 恒定对角，将交直流端口无时延解耦为两个并行伴随电路（$R_{\text{eq\_L}},R_{\text{eq\_C}}$ 恒定），历史项由 $\mathbf{M},\mathbf{N}$ 更新；端口求解后可反算开关电压与桥臂电流并保留 $R_{\text{on}}$ 导通损耗 [pdf:p3–p4 Sec. II.B–II.E, Eq. (8)–(17)]。
3. **多机拓扑与 FPGA 引擎**：径向（radial）系统直流侧独立、交流侧并接公共点，2 台解耦为 4 个并行子系统；干线（trunk）系统因联络线阻抗 $R_{12},L_{12}$ 存在，交流侧需整体求解 $(3+3n)\times(3+3n)$ 网络 [pdf:p4 Fig. 3]、[pdf:p8–p9 Fig. 15]。FPGA 引擎由 PWM 信号发生器（BRAM 存单周期正弦/锯齿波，3-bit 开关编码索引矩阵地址）、BRAM 矩阵阵列、定点点积流水线阵列与 FSM（IDLE/WAIT/START/END）构成，FSM 在点积半步期间预取下一开关矩阵实现闭环流水 [pdf:p5 Sec. III.A, Fig. 4]。

**验证范围与未报告项**：
- **验证覆盖**：PSCAD/EMTDC 10 kV 三变流器 $P/Q$ 算例离线对比参考模型（RM）与一步时延模型（DM）[pdf:p6–p7 Sec. IV]；Imperix RCP 单台 5 kHz V/F 物理样机实测对比 [pdf:p7–p8 Sec. V.A]；XCKU060 FPGA 板上对比 PSCAD、RT-LAB 及节点分析法 [pdf:p8–p10 Sec. V.B]。
- **边界与未报告项**：多变流器 FPGA 实验因物理控制器通道受限，采用“同桥臂多变流器复用预存 FPGA RAM 的周期 PWM”开环激励，未实施大规模多控制器闭环 HIL [pdf:p5 Sec. III.B]、[pdf:p10 Sec. VI]；未报告 $R_{\text{on}}/R_{\text{off}}$ 具体取值、10 μs 离线故障 MRE、130 台径向系统波形 MRE 及功耗 [pdf:p2 Sec. II.A]、[pdf:p6–p9 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **状态方程与递推** [pdf:p3 Eq. (5), (8)–(9)]：$\mathbf{x}(t+\Delta t)=\mathbf{M}\mathbf{x}(t)+\mathbf{N}\mathbf{u}(t)+\mathbf{Y}\mathbf{u}(t+\Delta t)$，$\mathbf{Y}=\frac{\Delta t}{2}(\mathbf{E}-\frac{\Delta t}{2}\mathbf{A}_\alpha)^{-1}\mathbf{B}$。
- **恒定等效电阻** [pdf:p3 Eq. (15)]：$R_{\text{eq\_L}}=\frac{2L+\Delta t R_{\text{on}}}{\Delta t}$，$R_{\text{eq\_C}}=\frac{\Delta t}{2C}$。
- **开关内部变量** [pdf:p3–p4 Eq. (16)–(17)]：$u_{\text{sw1}}=\frac{R_1}{R_{\text{sum}}}(u_{C1}-u_{C2})-R_{\text{on}}i_{\text{sa}}$，$i_{\text{sw1}}=\frac{R_4}{R_{\text{sum}}}i_{\text{sa}}$。
- **稳定域判据** [pdf:p4 Eq. (20), Fig. 2]：$\left|\frac{1+\frac{\lambda h}{2}+\frac{1}{2}\lambda h(1+\lambda h)}{1-\frac{\lambda h}{2}}\right|<1$，负实轴左界达 $-4$（一步时延与改进欧拉法均为 $-2$）。
- **干线步长公式** [pdf:p9 Sec. V.B.2]：$\Delta t=200+(N-1)\times 30\text{ ns}$。

**实验与定点配置**：XCKU060（LUTs 331680，FFs 表 III 记 663660 / 表 IV 记 663360，BRAMs 1080，DSPs 2760），Vivado 2023.2，Verilog RTL，125 MHz 双通道 DAC；系数矩阵 56-bit、波形表 30-bit、非核心运算 48-bit（整数 24-bit）、核心点积 64-bit（整数 34-bit）[pdf:p5–p6 Sec. III]、[pdf:p9 Table III]、[pdf:p10 Table IV]。

| 场景 / 对比项 | 平台与配置 | 步长 / 频率 | 资源与规模 | 实测精度 | 位置 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 离线大步长故障 | PSCAD 3 变流器 10 kV | 50 μs | 3 台（5/4/10 MW） | PM MRE < 4%（DM > 10%） | [pdf:p6–p7 Table I, Fig. 9] |
| 物理样机阶跃 | Imperix RCP，5 kHz，100V/20V | 未报告 | 1 台 VSC（20 Ω） | 峰峰值最大误差 3.48% | [pdf:p7–p8 Sec. V.A, Fig. 12] |
| 单机 FPGA（Tf / Rf / 高频） | XCKU060 | 80 ns / 500 ns / 53 ns（100/100/150 MHz） | Tf: 2593 LUT, 2052 FF, 35.5 BRAM, 70 DSP；Rf: 1316 LUT, 1653 FF, 35.5 BRAM, 21 DSP；高频: 3005 LUT, 3029 FF, 35.5 BRAM, 70 DSP | Rf（500 ns）：$I_a$ 0.45%，$U_{\text{dc}}$ 0.6% | [pdf:p8 Fig. 14, Table II] |
| 径向多机上限 | XCKU060 | 500 ns / 80 ns | 130 台（780 开关，DSP 98.91%）/ 40 台（DSP 100.00%） | 未报告波形 MRE | [pdf:p8–p9 Fig. 16, Table III] |
| 干线多机上限 | XCKU060 | 500 ns（11 台）/ 620 ns（15 台） | 11 台（66 开关）/ 15 台（DSP 89.78%） | 15 台：$U_{\text{dc}}$ 0.41%，$I_{\text{ga}}$ 0.86%，$I_{\text{line\_a}}$ 2.06% | [pdf:p9 Fig. 17–18] |
| 横向对比（RT-LAB / [12]） | RT-LAB 7K410T / 节点法 [12] | RT-LAB 1000 ns；6 机：本文 350 ns vs [12] 1970 ns | RT-LAB 径向 8 / 干线 6 台；6 机 DSP：本文 993 vs [12] 1776 | — | [pdf:p10 Table IV–VII] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心元素 | 内容摘要与回查触发条件 |
| :--- | :--- | :--- |
| p1 | Title, Abstract, Sec. I | 元数据、130 台径向 / 11 台干线核心规模指标及解耦综述 [pdf:p1]。核对作者与资助时回查。 |
| p2 | Sec. I, II.A, Fig. 1, Eq. (1)–(3) | 两类局限、三条贡献、VSC 拓扑与解耦伴随电路及微分方程 [pdf:p2]。核对开关编号与电阻矩阵时回查。 |
| p3 | Sec. II.B–II.D, Eq. (4)–(16) | 状态方程、半步预测-校正、恒导纳 $\mathbf{Y}$、等效电阻及开关电压公式 [pdf:p3]。复现离散矩阵时必查。 |
| p4 | Sec. II.D–II.F, Eq. (17)–(20), Fig. 2–3 | 桥臂电流、三种方法稳定域图（Fig. 2）与径向/干线两机解耦图（Fig. 3）[pdf:p4]。核对稳定边界时回查。 |
| p5 | Sec. III.A–III.B, Fig. 4 | FPGA 求解引擎架构图（PWM/BRAM/点积阵列/FSM）与 56/48/64-bit 定点位宽 [pdf:p5]。核对流水与 PWM 复用时必查。 |
| p6 | Sec. III.B, IV, Fig. 5–8, Table I | 三变流器拓扑与 $P/Q$ 控制、Table I 参数、故障时序及 10 μs 交直流短路波形 [pdf:p6]。复现离线算例时必查。 |
| p7 | Sec. IV.3–IV.4, V.A, Fig. 9–12 | 50 μs 大步长与真实线路波形、三套实验平台图（Fig. 11）及电压阶跃实测波形 [pdf:p7]。核对实验配置时回查。 |
| p8 | Sec. V.A–V.B.2, Fig. 13–16, Table II | 丢脉冲实测、单机 FPGA 波形与 Table II 资源表、多机拓扑及径向 500 ns 资源图 [pdf:p8]。核对单机折中时必查。 |
| p9 | Sec. V.B.2–V.B.5, Table III, Fig. 17–18 | 径向 80 ns 资源表、干线资源与步长曲线及 15 台干线波形（原图纵轴误标 kV）[pdf:p9]。核对扩展性与精度时必查。 |
| p10 | Sec. V.B.5, VI, Table IV–VII | 与 RT-LAB、节点法 [12] 及单机/综合基准对比表（Table IV–VII）与结论 [pdf:p10]。横向对比引用时必查。 |
| p11 | References [4]–[41] | 参考文献列表（LIM、SSN、改进欧拉 [29] 及基准 [31]–[41]）[pdf:p11]。追溯基线原文时回查。 |
| p12 | Biographies | 全部 9 位作者简历与照片 [pdf:p12]。核实作者背景时回查。 |
