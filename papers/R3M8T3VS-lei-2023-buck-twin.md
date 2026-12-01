# Digital twin based monitoring and control for DC-DC converters

**作者**：Zhongcheng Lei, Hong Zhou, Xiaoran Dai, Wenshan Hu, Guo-Ping Liu
**出处**：Nature Communications，14，文章号 5604
**年份**：2023
**DOI**：10.1038/s41467-023-41248-z
**Zotero key**：R3M8T3VS
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡索引源论文的模型、实验和图面读数。引用波形数值时，请按物理页码核对对应工况、曲线和标注位置。

## 1. 核心问题、方法机制与精确边界

**核心问题。** 当降压型 DC-DC 变换器（Buck）的输入电压改变时，按固定输入电压建立的模型会给出与实物不同的占空比。作者提出两个可以在同一台架上检验的问题：数字孪生能否随实物更新、跟踪输出电压；物理控制器失效时，孪生控制器能否接管同一台变换器。[pdf:p2 Simulation cases I–III] [pdf:p4 Experimental cases II–III]

**模型如何更新，控制如何接管。** 实物将电感电流 $i_L$、电容电压 $u_C$ 和控制占空比 $u(t)$ 送入 RT-LAB。孪生先用电路方程预测下一步的电流和电压，再用测量值与预测值的差递推更新模型参数。物理控制器和孪生控制器各有反馈回路，接收同一个参考值 $r(t)$。在控制器故障实验中，物理侧控制输入降为零，信号切换后，孪生控制器的 $u'(t)$ 作用于实物。[pdf:p4 Experimental case III] [pdf:p6–p8 Eqs. (3)–(8)] [pdf:p9 Fig. 8b–c]

**验证范围。** 四种工况均有仿真和实物实验。前三种使用 IGBT Buck，第四种在另一台同电压、同功率等级的 SiC MOSFET Buck 上重复接管实验。验证跨了两种开关器件和两档开关频率，主电路拓扑相同。在线更新依赖实物的电流、电压与占空比数据。传感器故障被列为后续研究，正文也未给出从检测到接管的实测时延。[pdf:p2 Table 1] [pdf:p3 Fig. 2] [pdf:p4 Experimental case III] [pdf:p5 Experimental case IV and Discussion]

## 2. 关键公式、实验配置与核心量化表

**从开关电路到平均模型。** 输入电源经受控开关接到电感 $L$，开关节点与负母线之间接续流二极管。电感另一端的电容 $C$ 与负载电阻 $R$ 并联，输出为 $u_C$。开通时电感两端电压为 $V_{\rm in}-u_C$，关断续流时为 $-u_C$。在一个开关周期内按占空比 $\mu$ 加权，式 (3) 可逐行写为 [pdf:p6 Eqs. (1)–(3)] [pdf:p9 Fig. 8a]

$$
\dot i_L=\frac{\mu V_{\rm in}-u_C}{L},\qquad
\dot u_C=\frac{i_L-u_C/R}{C}.
$$

**在线辨识。** 令 $x(t)=[i_L(t),u_C(t)]^\mathsf{T}$。离散化后的式 (4) 给出一步预测，$u(t)$ 为当前占空比。输入电压进入离散控制矩阵 $B_d$，因此在线更新 $[A_d\mid B_d]$ 可反映输入电压变化。对照模型采用实测参数，实验 II 中其控制器沿用固定的输入电压设定。[pdf:p4 Experimental case II] [pdf:p7 Eq. (4)] [pdf:p8 Methods]

$$
\hat y(t)=A_d x(t)+B_d u(t),\qquad
\hat y(t)=\begin{bmatrix}\hat i_L(t+1)\\ \hat u_C(t+1)\end{bmatrix}.
$$

作者用卡尔曼递推按预测残差 $y(t)-\hat y(t)$ 修正参数。沿用式 (5)–(8) 的记号，$\psi(t)$ 由两项状态和控制输入组成，$P$ 为递推中的协方差矩阵，$R_1$ 为参数噪声协方差，$R_2$ 为噪声源方差。固定参数的对照模型不做这步更新。[pdf:p7 Eq. (4)] [pdf:p8 Eqs. (5)–(8)]

$$
\begin{aligned}
\hat\theta(t)&=\hat\theta(t-1)+K(t)\bigl(y(t)-\hat y(t)\bigr),\\
K(t)&=Q(t)\psi(t),\\
Q(t)&=\frac{P(t-1)}{R_2+\psi^\mathsf{T}(t)P(t-1)\psi(t)},\\
P(t)&=P(t-1)+R_1-
\frac{P(t-1)\psi(t)\psi^\mathsf{T}(t)P(t-1)}
{R_2+\psi^\mathsf{T}(t)P(t-1)\psi(t)}.
\end{aligned}
$$

**台架与时间尺度。** TMS320F28335 DSP 控制实物，RT-LAB OP5700 运行孪生与对照模型，直流电源为 IT-M3123。表 1 给出 $L=2$ mH、$C=3300$ µF、$R=20$ Ω、额定参考电压 48 V。IGBT 模块 PM50RLA120 用于工况 I–III，开关频率为 10 kHz。SiC MOSFET NTH4L040N120SC1 用于工况 IV，开关频率为 100 kHz。仿真和台架上的孪生模型步长均为 **0.1 ms（100 µs）**。按表中频率换算，工况 IV 的一个模型步跨 10 个开关周期。[pdf:p2 Table 1 and Simulation setup] [pdf:p3 Experimental setup] [pdf:p4 Fig. 3]

| 原文实验工况 | 改变的量 | 与实物对照的结果 | 实验出处 |
| --- | --- | --- | --- |
| I · Reference value tuning | 输出参考 0 → 48 → 20 V | 在 48 → 20 V 的下降段谷值附近，固定机理模型与实物的电压差标为 **9.5 V**，孪生与实物的电压差标为 **1.5 V**。 | [pdf:p5 Fig. 4 下方放大窗] |
| II · System model variation | 输入电压 100 → 90 → 80 V | 上图显示实物与孪生的占空比随输入下降而增大，固定机理模型的占空比维持原值。第一次降压的输出电压放大窗标出 **0.8 V**。 | [pdf:p4 Experimental case II] [pdf:p6 Fig. 5] |
| III · DT responses under controller failure | IGBT 台架上物理控制器的占空比降至零 | 孪生控制器继续输出占空比。图中标出接管瞬态的孪生与实物输出电压差 **1.6 V**。 | [pdf:p4 Experimental case III] [pdf:p7 Fig. 6] |
| IV · Generalization ability verification | 换用 SiC 台架，沿用工况 III 的占空比条件 | 图中标出的孪生与实物输出电压差为 **1.0 V**，正文将它与 IGBT 台架的 1.6 V 直接比较。 | [pdf:p5 Experimental case IV] [pdf:p8 Fig. 7] |

这些电压差取自图中指明的位置。论文未报告全段输出电压的均方根误差或重复试验的离散程度。表 2 另按实物参与、器件适用性、参考跟踪、系统变化和控制器替换五项比较方法。只有本文方法在 *Controller replacement* 一行打勾。[pdf:p5–p8 Figs. 4–7] [pdf:p7 Table 2]

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 图、表或章节 | 回原页核对什么 |
| --- | --- | --- |
| [pdf:p1] | 首页、摘要与引言 | 英文题名、五位作者、线上发表日期，以及由 DC-DC 应用收束到 Buck 控制的问题。 |
| [pdf:p2] | Fig. 1，Table 1，Simulation setup | 图 1 是可再生能源直流母线应用示意。查实验元件、两种开关频率和孪生步长看下半页。 |
| [pdf:p3] | Fig. 2a–d，Experimental setup | 四组仿真各画哪些对照曲线，及实物 DSP、功率器件和 RT-LAB 型号。 |
| [pdf:p4] | Fig. 3，Experimental cases II–III | 台架实物与接线照片、固定机理模型得到的输入信息、零占空比故障判据。 |
| [pdf:p5] | Fig. 4，Experimental case IV，Discussion | 参考下降时三个输出如何分离；下方文字比较两种器件的接管误差。 |
| [pdf:p6] | Fig. 5，Eqs. (1)–(3) | 区分输入电压阶跃与参考阶跃，对照占空比和输出波形，核对开通、关断及平均方程。 |
| [pdf:p7] | Fig. 6，Eq. (4)，Table 2 | IGBT 故障时上下两幅图如何对应，离散状态与控制矩阵如何排列，哪些方法支持替换控制器。 |
| [pdf:p8] | Fig. 7，Eqs. (5)–(8)，Control architecture | 核对 SiC 接管的放大波形、参数更新公式以及滤波器适用的模型。 |
| [pdf:p9] | Fig. 8a–c，Data availability | 电路和两个开关状态、实物到孪生的数据方向、控制权切换方向，以及作者的源数据声明。 |
| [pdf:p10] | References，Author contributions，Additional information | 查比较方法和递推估计的文献、仿真与实验分工，以及补充材料入口。 |
| [pdf:p11] | Open Access | 核对 CC BY 4.0 许可及第三方图像的署名说明。 |
