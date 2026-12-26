# Simulation of Switched-Mode Power Conversion Circuits With Extended Impedance Method

**作者**：Yichao Liu, Yiming Gao, and Junrui Liang
**出处**：IEEE Transactions on Circuits and Systems—I: Regular Papers, Vol. 69, No. 9, pp. 3851–3860
**年份**：2022
**DOI**：10.1109/tcsi.2022.3178447
**Zotero key**：M786E779
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
- 传统时域状态空间平均法抹除开关瞬间高频纹波，且 CCM 与 DCM 需分段建模；暴力时域仿真（如 PSpice）及打靶法、Newton-Raphson 算法每步需算雅可比/梯度，DCM 瞬态较长时耗时显著 [pdf:p1–p2 Sec. I]。
- 现有频域法中，谐波平衡法（HB）需拆分线性/非线性子网并迭代求梯度；谐波域法（HDM）与谐波状态空间法（HSS）仅适用于线性/LTV 系统，无法直接纳入被动二极管等非线性器件及结电容；混合小波法基函数维度随层数指数增长 [pdf:p2 Sec. I]。

### 方法机制
论文将扩展阻抗法（EIM）推广至 PWM 开关变换器稳态分析，从元件级在频域将全网统一表征为 $(2K+1)\times(2K+1)$ 扩展阻抗/导纳矩阵 [pdf:p2–p3 Sec. I–II]：
1. **三类元件建模**：LTI 元件（$R,L,C$）表示为对角阵，直流行以极小常数 $\varepsilon$ 替零防奇异；LTV 元件（主动 PWM MOSFET）经离散卷积表示为 Toeplitz 扩展阻抗阵；非线性元件（被动二极管、电压相关结电容）引入**状态到时间映射（S2TM）**，在第 $n$ 轮固定上轮时域波形将其映射为等效 LTV 元件，再经傅里叶变换得该轮扩展导纳阵 [pdf:p3–p4 Sec. II-A–II-C]。
2. **分段防发散电导**：对二极管 Shockley 方程，正偏（$v_D<0$）以电流表达电导 $g_D$ 防电压微扰指数发散，反偏（$v_D>0$）以电压表达防电流微扰发散，$v_D=0$ 取原点斜率 [pdf:p6 Sec. III-A2]。
3. **无梯度不动点迭代与频域功耗**：按 KCL、KVL 与节点法求解第 $n+1$ 轮频域电压，逆变换更新时域状态直至加权相对范数低于 $\delta$，无需预分 CCM/DCM 即可自动捕获二极管被动关断及第三阶段结电容谐振纹波 [pdf:p4–p7 Sec. II-D–III-C]；再以 Parseval 定理直接计算平均功率与元件损耗分解 [pdf:p8 Sec. III-D]。

### 精确边界条件
- **已验证范围**：开环 DC-DC Buck（IRF510 + 1N4148，SPICE Level-3 参数），在 $v_i=10\text{ V}$、$f_s=100\text{ kHz}$ 下验证 1 组 CCM 与 1 组 DCM 稳态波形、收敛、效率与损耗分解，及变占空比/变负载系数 $B$（覆盖 CCM/BCM/DCM）电压变比 $M(\xi,B)$，对照 PSpice、ADS HB 与实测 [pdf:p6–p9 Sec. III]。
- **显式前置条件**：仅限周期稳态分析；多频激励时基频须取各频率最大公约数；需预设谐波阶数 $K$（算例取 100）、奇异保护常数 $\varepsilon$、容差 $\delta$（$10^{-10}$）与零初值，并从 SPICE 模型导出器件参数 [pdf:p3–p6 Sec. II–III] [pdf:p9 Sec. IV]。
- **本文未涵盖或未报告**：多频小信号波特图与伪瞬态分析因最大公约数基频极小导致 $K$ 剧增而低效（留待多分辨率分析改进）；无梯度不动点迭代在复杂网络中收敛性无保证 [pdf:p9 Sec. IV]。未验证闭环控制、其他拓扑或高功率等级；未报告 EIM 编程语言/环境、$\varepsilon$ 具体值、内存占用、$K$ 敏感度扫描及电流探头型号 [pdf:p5–p9 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
- **LTV/LTI 扩展阻抗矩阵** [pdf:p3–p4 Eq. (1)–(16)]：频域截断向量 $V = [V_{-K},\dots,V_0,\dots,V_K]^T$ 满足 $V = Z_R I$，其中 $Z_R$ 为由 $r(t)$ 傅里叶系数 $R_{-2K}\dots R_{2K}$ 构成的 $(2K+1)\times(2K+1)$ Toeplitz 阵；LTV 电感 $Z_L = j\omega_0 M_L$、LTV 电容 $Z_C = (j\omega_0)^{-1} M_C^{-1}$，第 $k$ 行含频域乘子 $k$，中间行以 $\varepsilon$ 替 $0$；LTI 元件退化为对角阵 $Z_R=\text{diag}(R)$、$Z_L=j\omega_0 L\,\text{diag}(-K,\dots,\varepsilon,\dots,K)$、$Z_C=(j\omega_0 C)^{-1}\text{diag}(-1/K,\dots,1/\varepsilon,\dots,1/K)$。
- **S2TM 迭代与收敛判据** [pdf:p4–p5 Eq. (17)–(19)]：$r[v_x^{(n)}(t), i_y^{(n)}(t)] \to r^{(n)}(t) \to Z_R^{(n)}$；终止判据为 $\sum_x a_x \|V_x^{(n+1)}-V_x^{(n)}\|_2 / \|V_x^{(n+1)}\|_2 + \sum_y b_y \|I_y^{(n+1)}-I_y^{(n)}\|_2 / \|I_y^{(n+1)}\|_2 < \delta$，Buck 算例仅用单位权重的 $V_o$ 判定 [pdf:p6 Sec. III-B]。
- **器件非线性模型** [pdf:p5–p6 Eq. (20)–(25)]：MOSFET 开关电阻 $r_{\text{sw}}(t)$ 傅里叶系数 $R_{\text{sw},0} = R_{\text{on}}\xi + R_{\text{off}}(1-\xi)$，$R_{\text{sw},k} = (R_{\text{on}}-R_{\text{off}})\frac{\sin(k\pi\xi)}{k\pi}e^{-jk\pi\xi}$ ($k\neq 0$)；二极管反向定义 $v_D, i_D$ 下，$g_D(i_D,v_D)$ 在 $v_D>0$ 取 $I_s(e^{-v_D/(nV_T)}-1)/(-v_D)$、$v_D=0$ 取 $I_s/(nV_T)$、$v_D<0$ 取 $-i_D/(nV_T\ln(1-i_D/I_s))$；结电容 $c_D(v_D) = C_{j0}(1+v_D/V_{\text{bi}})^{-m}$ ($v_D\ge 0$) 或 $C_{j0}$ ($v_D<0$)，$c_{\text{DS}}$ 同式。
- **Buck 节点方程与 Parseval 功率** [pdf:p6–p8 Eq. (26)–(28)]：第 $n$ 轮导纳 $Y_Q^{(n)}=Y_{\text{CDS}}^{(n)}+Y_{\text{sw}}$、$Y_D^{(n)}=Y_{\text{GD}}^{(n)}+Y_{\text{CD}}^{(n)}$；节点方程 $[V_s^{(n+1)}, V_o^{(n+1)}]^T = A^{-1}[Y_Q^{(n)}V_i, 0]^T$，其中原文 Eq. (27) 印作 $A_{11}=Y_Q^{(n)}+Y_D^{(n)}+Y_L+Y_R$、$A_{12}=A_{21}=-Y_L-Y_r$、$A_{22}=Y_L+Y_C+Y_R+Y_r$（注：Fig. 6 中 $L$ 与 $r$ 串联，本卡按原式忠实记录）；平均功率 $\bar{P} = \text{Re}[V^T I]$。

### 实验配置与基线设定
- **计算平台与基线** [pdf:p7 Sec. III-C]：统一运行于 Intel Core i7-9700 @ 3.00 GHz PC；对比 PSpice（最大步长 50 ns，CCM 停时 50.02 ms，DCM 停时 150.02 ms）及 ADS HB（相同 SPICE 模型，$K=100$）。EIM 软件平台原文未报告。
- **器件 SPICE Level-3 参数（Table I，原文表题/表头印作 IN4148）** [pdf:p6 Table I]：IRF510 ($Q$) 取 $R_{\text{on}}=0.47\ \Omega$、$R_{\text{off}}=444.4\text{ k}\Omega$、$C_{j0}=366.5\text{ pF}$、$V_{\text{bi}}=0.8\text{ V}$、$m=0.5$；1N4148 ($D$) 取 $I_s=2.682\text{ nA}$、$n=1.836$、$V_T=26\text{ mV}$、$V_{\text{bi}}=0.5\text{ V}$、$m=0.3333$、$C_{j0}=4\text{ pF}$。
- **电路参数（Table II）与变比扫参** [pdf:p6 Table II] [pdf:p8–p9 Sec. III-E]：两组均设 $v_i=10\text{ V}$、$f_s=100\text{ kHz}$、$K=100$、$\delta=10^{-10}$；#1 (CCM) 设 $\xi=40\%$、$L=1.0\text{ mH}$、$r=7.3\ \Omega$、$C=10\ \mu\text{F}$、$R=198.8\ \Omega$；#2 (DCM) 设 $\xi=20\%$、$L=97.7\ \mu\text{H}$、$r=0.6\ \Omega$、$C=220\ \mu\text{F}$、$R=130.0\ \Omega$。变比实验基于 #2 调 $R$ 改变 $B=2Lf_s/R \in \{1.47, 0.50, 0.15, 0.01\}$（临界 $B_c=1-\xi$）；实测示波器为 RIGOL [pdf:p7 Fig. 7–8]。

### 核心量化结果（Table III–V 及正文，文本层无表格，全由页图核验）

| 指标 | 参数组 #1（CCM） | 参数组 #2（DCM） | 来源 |
| :--- | :--- | :--- | :--- |
| $v_o$ 相对误差（基准 PSpice） | EIM: **0.12%**；HB: 0.56% | EIM: **0.05%**；HB: 1.62% | [pdf:p7–p8 Table III] |
| 实测 $v_o$ 平均值 | 3.56 V | 3.75 V | [pdf:p7 Fig. 7–8] |
| EIM 迭代轮数（$\delta=10^{-10}$） | 15 轮 | 18 轮 | [pdf:p7–p8 Table III] |
| 耗时（EIM / PSpice / HB） | **0.16 s** / 5.84 s / 22.18 s | **0.10 s** / 19.56 s / 55.52 s | [pdf:p7 Sec. III-C] |
| 加速比（Table III，比 PSpice / HB） | **36×** / **138×** | **195×** / **555×** | [pdf:p8 Table III] |
| $P_{\text{in}}$（EIM vs PSpice） | 73.4 vs 73.8 mW | 129.9 vs 130.6 mW | [pdf:p8 Table IV] |
| $P_{\text{out}}$（EIM vs PSpice） | 62.2 vs 62.0 mW | 112.8 vs 113.3 mW | [pdf:p8 Table IV] |
| 效率（EIM vs PSpice） | 84.7% vs 84.0% | 86.8% vs 86.8% | [pdf:p8 Table IV] |
| 损耗 $P_Q / P_D / P_r$（EIM） | 7.9 / 0.7 / 2.7 mW | 13.8 / 1.9 / 1.5 mW | [pdf:p8 Table V] |
| 损耗 $P_Q / P_D / P_r$（PSpice） | 7.9 / 1.2 / 2.7 mW | 14.7 / 1.0 / 1.5 mW | [pdf:p8 Table V] |

**原稿口径微差**：正文耗时比值（CCM 36.5/138.6，DCM 195.6/555.2）与 Table III 加速比（36/138，195/555）存在截尾取整差 [pdf:p7–p8]；Table IV 总损 $P_{\text{in}}-P_{\text{out}}$ 与 Table V 分项之和存在 0.1 mW 舍入差，且有限次谐波无法精确刻画开关二极管电流尖峰致 $P_D, P_Q$ 与 PSpice 有微差 [pdf:p8 Sec. III-D]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产编号 | 核心展示内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、TCAS-I 出处与时间线、摘要及引言（时域法综述） | 核对题录、资助及引言对时域法的分类 |
| [pdf:p2] | Sec. I, Fig. 1, Sec. II | 频域/小波综述；Fig. 1 传统建模 vs EIM 阻抗网络概念；EIM 四优势 | 核对 EIM 与 HB/HDM/HSS 定位差异 |
| [pdf:p3] | Sec. II-A, Eq. (1)–(11) | 三类元件建模总览；LTV 电阻（Toeplitz）、电感、电容扩展阻抗推导 | 复核 EIM 与 HSS 分界及 Eq. (6)(9) 矩阵排布 |
| [pdf:p4] | Sec. II-A–II-D, Eq. (12)–(18), Fig. 2 | LTV 电容逆阵、LTI 对角阵、直流源向量、S2TM 与 Fig. 2 11 步流程图 | 核对 S2TM 机制与不动点迭代闭环流程 |
| [pdf:p5] | Sec. II-D–III-A, Eq. (19)–(22), Fig. 3–5 | 终止判据 Eq. (19)；Buck Fig. 3、CCM/DCM 电流 Fig. 4、器件等效 Fig. 5 | 复核器件等效拓扑与 PWM 开关谐波系数 |
| [pdf:p6] | Sec. III-A–C, Eq. (23)–(26), Fig. 6, Table I–II | Shockley 分段电导与结电容；Table I（印 IN4148）；Fig. 6 三色电路；Table II | 须直看原图核对 Table I–II（文本层无表） |
| [pdf:p7] | Sec. III-C, Fig. 7–9, Eq. (27) | CCM/DCM 仿真与示波器实测（Fig. 7–8 图注将 (b) 误标为 (c)）；Fig. 9 收敛；Eq. (27) | 核对 DCM 结电容谐振纹波实测及 Eq. (27) 写法 |
| [pdf:p8] | Sec. III-D–E, Table III–V, Fig. 10, Eq. (28)–(30) | Table III–V 量化结果；Fig. 10 $v_s, i_s$（图注 (b)(c) 与子图互换）；Parseval 功率式 | 须直看原图核对 Table III–V（文本层无表）与尖峰 |
| [pdf:p9] | Sec. III-E, Fig. 11, Sec. IV–V, Refs [1]–[7] | Fig. 11 $M(\xi,B)$ 理想/实测曲线（纵轴印 $M(D,B)$）；Sec. IV 局限讨论；结论 | 核对多频 GCD 与收敛局限及变比吻合度 |
| [pdf:p10] | Refs [8]–[34], Biographies | 参考文献 [8]–[34] 与作者简介 | 追溯 EIM 前作 [29]–[32] 与 HB 基准 [21] |
