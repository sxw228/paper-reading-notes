# Real-Time Digital Simulator of the Electromagnetic Transients of Transmission Lines with Frequency Dependence

**作者**：Xuegong Wang, R.M. Mathur
**出处**：IEEE Transactions on Power Delivery, Vol. 4, No. 4, pp. 2249–2255（Paper 89 WM 122-3 PWRD，IEEE/PES 1989 Winter Meeting 录用刊出）
**年份**：1989
**DOI**：10.1109/61.35654
**Zotero key**：GKDER7DW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：前作 [1] 仅适用于常参数、平衡、无损线路（有损靠两端及中点集总电阻近似），而实际架空线含大地回归时 $R, L$ 强频变（文献 [2]：60 Hz–1 MHz 电阻变化达 1000 倍）[pdf:p1–p2]。本文将 EMTP 中 J.R. Marti 频变时域模型引入单芯片 DSP 实时仿真器，实现不平衡三相线实时电磁暂态计算并替代 TNA 传统 $\pi$ 型网络 [pdf:p1] [pdf:p7]。

**方法机制**：
1. 频域定义首/末端前向与反向行波函数，消元得仅含单一权重函数 $A_1(\omega)=e^{-\gamma\ell}$ 的端间关系 [pdf:p1–p2 Eq. (1)–(10)]；
2. 相模变换采用固定于 $f=5000\text{ Hz}$ 评估的常矩阵 [pdf:p2]，沿用 [7][10] 将 mode 1/2/3 称作零/正/负序 [pdf:p4]；
3. 以频不变 Foster I 型 RC 网络 $Z_{eq}$ 替代 $Z_C(\omega)$，经梯形法则并与反向行波项合并为 $R_{eq}$ 并联历史电流源（$I_{sh}, I_{Rh}$）的类 Bergeron 等效电路 [pdf:p2–p3 Fig. 1–3]；
4. 调用 EMTP line constant routine 取离散频点，以自研 Bode 渐近包络程序（$0$/$-20\text{ dB/dec}$ 斜率、左半平面实极零点，$|Z_C(\omega)|$ 单调降）按容差最小化阶数并可人工微调 [pdf:p3 Eq. (13)]；$a_1(t)$ 以指数和加 Semlyen–Dabuleanu 递推卷积更新 [pdf:p2 Eq. (11)–(12)]；
5. 沿用 [1] 单芯片 32 位浮点 DSP（NEC $\mu$PD77230）与 A/D、D/A 框架，汇编 520 条指令、82 $\mu$s 算完 [pdf:p4]。

**精确边界**：
- **已验证范围**：单条三相 500 kV 线（92 $\mu$s 步长）的空载合闸（0–40 ms）与单相接地短路（0–60 ms）示波器实拍，对标同步长离线 EMTP 及 [1] 85 $\mu$s 常参数模型（节点 9）[pdf:p4–p6 Fig. 6–9]。
- **显式前置条件**：相模矩阵固定于 5000 Hz [pdf:p2]；逼近极零点全为左半平面实数且 $|Z_C(\omega)|$ 单调递减 [pdf:p3]；离散频点依赖离线 EMTP 预计算，且单步算时 $\le \Delta t$（$82<92\ \mu\text{s}$）[pdf:p3–p4]。
- **未涵盖或未报告**：导线/杆塔几何与换位详情（仅称模拟 [5] BPA 试验）[pdf:p4]；极零点与 $k_o$、Foster RC、变换矩阵、时延 $\tau$ 及递推系数数值 [pdf:p2–p3]；硬件架构（指向 [1]）、DSP 主频、存储与 A/D、D/A 精度延迟 [pdf:p4]；定量误差指标（如 RMSE，仅目视比较）[pdf:p5–p6]；故障相（C 相）电压与三相电流 [pdf:p6 Fig. 9]；多线互联及电机/变压器实测 [pdf:p4]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**（$S, R$ 首/末端，$\ell$ 线长，$R, L, G, C$ 分布参数）[pdf:p1–p3]：
- 频域线路方程 [pdf:p1 Eq. (1)–(4)]：$U_S=\cosh[\gamma\ell]U_R-Z_C\sinh[\gamma\ell]I_R$，$I_S=Z_C^{-1}\sinh[\gamma\ell]U_R-\cosh[\gamma\ell]I_R$，$Z_C=\sqrt{(R+j\omega L)/(G+j\omega C)}$，$\gamma=\sqrt{(R+j\omega L)(G+j\omega C)}$。
- 行波与权重 [pdf:p2 Eq. (5)–(10)]：$F_{S,R}=U_{S,R}+Z_C I_{S,R}$，$B_{S,R}=U_{S,R}-Z_C I_{S,R}$，$B_S=A_1 F_R$，$B_R=A_1 F_S$，$A_1(\omega)=e^{-\gamma\ell}=1/(\cosh[\gamma\ell]+\sinh[\gamma\ell])$。
- 卷积与逼近 [pdf:p2–p3 Eq. (11)–(13)]：$b_S(t)=\int_\tau^\infty f_R(t-u)a_1(u)\,du$，$b_R(t)=\int_\tau^\infty f_S(t-u)a_1(u)\,du$（$f_R=2U_R-b_R$，$\tau$ 原文未另定义）；$H(s)=k_o\prod_{i=1}^n(s+z_i)/\prod_{j=1}^m(s+p_j)$。

**实验配置**：500 kV、60 Hz、138 英里三相线，首端经每相 $R=5\ \Omega, L=39.8\text{ mH}$ 接对称源 $V_a=\cos(\omega t)$、$V_b=\cos(\omega t-120^\circ)$、$V_c=\cos(\omega t-240^\circ)$ [pdf:p4 Fig. 6]。(1) 零初值空载合闸观测远端节点 7/8/9；(2) $t=10.15\text{ ms}$ 对 C 相经 $2\ \Omega$ 杆塔接地电阻短路（大地电阻率 $100\ \Omega\cdot\text{m}$）[pdf:p4–p6]。经 D/A 拍照记录实时波形，对标 92 $\mu$s EMTP 与 [1] 85 $\mu$s 常参数模型 [pdf:p4] [pdf:p6]。

**表 1：各模域有理逼近极零点数（Table 1）[pdf:p3 Table 1] [pdf:p4]**

| 函数 | 零序 Mode 1（极/零） | 正序 Mode 2（极/零） | 负序 Mode 3（极/零） | 拟合曲线特征 |
|---|---:|---:|---:|---|
| $Z_C(\omega)$ | 4 / 4 | 2 / 2 | 2 / 2 | $\log(\omega)\in[-4,9]$，dB 单调降 [pdf:p3 Fig. 4] |
| $A_1(\omega)$ | 3 / 2 | 4 / 3 | 3 / 2 | $\log(\omega)\in[-4,9]$，幅值 $0$–$1$ [pdf:p4 Fig. 5] |

**表 2：实时开销与基线对照 [pdf:p2] [pdf:p4] [pdf:p6]**

| 指标 | 本文频变模型 | 常参数模型 [1] | 离线 EMTP | 依据 |
|---|---|---|---|---|
| 平台 / 编码 | NEC $\mu$PD77230（32 位浮点）/ 汇编 520 指令 | 同硬件 / 未报告 | 离线主机 / EMTP | [pdf:p4] |
| 算时 / 步长 | 82 $\mu$s / 92 $\mu$s（实时） | 未报告 / 85 $\mu$s | 非实时 / 92 $\mu$s | [pdf:p4] [pdf:p6] |
| 相模阵 / 误差 | 5000 Hz 常阵 / 未报告（目视吻合） | 未报告（高频毛刺多） | 基准曲线 | [pdf:p2] [pdf:p5–p6] |

**原稿口径与印刷注记**：(1) Fig. 6 接地支路在节点 7，正文称 C 相短路，Fig. 9 标 node 8 为 b 相、node 9 为 a 相（即节点 7 为 C 相）；Fig. 7 仅标 node 7/8/9 未标相别，且节点 7 首峰向上、节点 9 向下，与 p. 4 $V_a, V_b, V_c$ 映射原文未述 [pdf:p4–p6]。(2) p. 7 小结第 3 点称计算速度 "not higher than" 常参数模型，紧随 Conclusions 第 3 点称二者 "close"（92/82 $\mu$s 对 85 $\mu$s）[pdf:p6–p7]。(3) 源 PDF 无正文文本层（仅水印），全卡凭页图核验；p. 6 三处 "microseconds" 印作 "mircoseconds"，Fig. 9 `-1.00` 漏负号，p. 4 末句跨 Fig. 7 至 p. 6 续接 [pdf:p1–p7]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 原文资产与章节 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页（印页 2249）、Abstract、Introduction、Eq. (1)–(4) | 题录与 89 WM 122-3 PWRD 信息；常参数 [1] 局限及千倍阻变；频域方程 | 核对出处与方程符号 |
| [pdf:p2] | 印页 2250、Eq. (5)–(12)、Fig. 1–2 | 行波与 $A_1(\omega)$；Foster I 网络（Fig. 1）与解耦电路（Fig. 2）；卷积与 5000 Hz 常阵 | 回查 Foster I 与常阵前提 |
| [pdf:p3] | 印页 2251、Fig. 3、Eq. (13)、Table 1、Fig. 4 | 诺顿等效 Fig. 3；Bode 最小阶拟合与 Eq. (13)；Table 1 极零点；$|Z_C(\omega)|$ 拟合 Fig. 4 | 核对 Table 1 与包络拟合 |
| [pdf:p4] | 印页 2252、Fig. 5、Real-time digital simulation、Fig. 6 | Fig. 4/5 图例与 $A_1(\omega)$ Fig. 5；序量—模域说明；$\mu$PD77230、520 指令、82/92 $\mu$s；Fig. 6 | 核实 DSP 开销与回路节点 |
| [pdf:p5] | 印页 2253、Fig. 7（整页对照） | 空载合闸（0–40 ms）节点 7/8/9：左 EMTP（`scale 10**(+0)`）与右示波器实拍（2.0/1.0/1.0） | 直看合闸吻合与初始极性 |
| [pdf:p6] | 印页 2254、Fig. 8、Results 续段、Fig. 9 | Fig. 8 展示 [1] 85 $\mu$s 节点 9 实拍；92 $\mu$s EMTP 说明；Fig. 9 短路 phase b（node 8）/phase a（node 9） | 对比振荡差异与短路标注 |
| [pdf:p7] | 印页 2255、Conclusions、Acknowledgements、References [1]–[10]、作者简历 | 三条小结与结论；Manitoba HVDC Research Center 与 J. Marti 致谢；10 篇文献；作者履历 | 核对速度表述、文献与团队 |
