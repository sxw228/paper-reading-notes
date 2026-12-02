# Recurrent Equilibrium Networks: Flexible Dynamic Models with Guaranteed Stability and Robustness

**作者**：Max Revay, Ruigang Wang, Ian R. Manchester
**出处**：IEEE Transactions on Automatic Control（源 PDF 为预印本 arXiv:2104.05942v3 [cs.LG]，2023-07-12）
**年份**：2023
**DOI**：10.1109/TAC.2023.3294101
**Zotero key**：V3WCSDRH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：DNN/RNN 易受微小输入扰动影响且难以保证稳定；既有混合整数规划或 SDP/LMI 认证与受约束训练（ADMM、内点法）在大规模网络上难扩展 [pdf:p1–p2 Sec. I]。论文提出循环平衡网络（REN），构建内建稳定性与鲁棒性保证、且支持无约束梯度优化的非线性动态模型族 [pdf:p1 Sec. I]。

**结构与良态性**：REN 将线性系统 $G$ 与逐元素标量激活 $\sigma$ 反馈互联（$x_t\in\mathbb{R}^n, u_t\in\mathbb{R}^m, y_t\in\mathbb{R}^p, v_t,w_t\in\mathbb{R}^q$），经 $D_{11}\neq 0$ 引入隐式平衡层 $w_t=\sigma(D_{11}w_t+C_1x_t+D_{12}u_t+b_v)$ [pdf:p4 Sec. III, Fig. 1]。当存在正定对角阵 $\Lambda$ 使 $2\Lambda-\Lambda D_{11}-D_{11}^\top\Lambda\succ 0$ 时解唯一（良态）；全矩阵 $D_{11}$ 用 Peaceman-Rachford 算子分裂求解并以隐函数定理求导，严格下三角 $D_{11}$ 构成可逐行显式求值的无环 REN（aREN）[pdf:p5 Sec. III-B–C]。

**保证与直接参数化**：在 $\sigma$ 分段可微且斜率限于 $[0,1]$ 前提下（Assumption 1），Theorem 1 借增量 Lyapunov 函数 $V(\Delta x)=|\Delta x|_P^2$ 与对角乘子 $\Lambda$，给出收缩 REN（C-REN，$\alpha<\bar{\alpha}\in(0,1]$）与鲁棒 REN（R-REN，满足 $(Q,S,R)$ 增量 IQC，含 $\ell_2$ Lipschitz 上界 $\gamma$、增量无源性及频域加权 IQC）的充分条件 [pdf:p3–p5 Sec. II–III-D, App. A]；Theorem 2 证任一 C-REN 具有限 Lipschitz 界 [pdf:p6 App. B]。论文先经可逆阵 $E$ 与 $\Lambda$ 构建联合凸 LMI 集 $\Theta_C,\Theta_R$（Theorem 3）[pdf:p6 Sec. IV, App. C]，再借 $H=X^\top X+\epsilon I$ 构造 $\mathbb{R}^N$ 上的光滑无约束直接参数化（覆盖 C-REN 及 $D_{22}=0$ 与 $D_{22}\neq 0$ 的 R-REN，Proposition 1），支持 SGD/Adam 训练与随机采样收缩回声状态网络（ESN）[pdf:p6–p8 Sec. V, App. D]。

**表达能力与应用**：REN 特例含静态深度/残差/平衡网络、既有稳定 RNN（[34]、ciRNN、s-RNN）、全部稳定 LTI、ESN、NFIR 与 Wiener/Hammerstein 模型，并引 [69] 证其对渐忘记忆及有限 Lipschitz 收缩系统具普适逼近性 [pdf:p8 Sec. VI]。应用覆盖非线性系统辨识 [pdf:p8–p10 Sec. VII]、基于“收缩+正确性”（Proposition 2）的 PDE 非线性观测器监督学习 [pdf:p10–p12 Sec. VIII]、及 Youla-Kucera 框架下用收缩 REN/ESN 凸优化学习带约束非线性反馈律 [pdf:p12–p14 Sec. IX]。配套 Julia 库为 `RobustNeuralNetworks.jl` [pdf:p3 Sec. I-E]。

**边界与未报告项**：理论依赖 $[0,1]$ 斜率激活与对角乘子 $\Lambda$ [pdf:p5–p6 Remark 5]；观测器保证全局收敛但不精确满足正确性条件（误差界见 Eq. (45)）[pdf:p11 Remark 8]。实验均为离线仿真/基准测试，无硬件部署；辨识未报告推理/训练耗时、硬件平台与具体激活函数 [pdf:p8–p10 Sec. VII]；PDE 观测器未报告 $\Delta z,\Delta t$、训练 epoch 或定量误差指标 [pdf:p11–p12 Sec. VIII-A]；控制示例未报告凸求解器、测试 $\ell_1$ 代价精确值或多种子统计 [pdf:p13–p14 Sec. IX-B]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **REN 与激活**：$x_{t+1}=Ax_t+B_1w_t+B_2u_t+b_x$，$y_t=C_2x_t+D_{21}w_t+D_{22}u_t+b_y$，$v_t=C_1x_t+D_{11}w_t+D_{12}u_t+b_v$，$w_t=\sigma(v_t)$ [pdf:p4 Eqs. (6)–(10)]；$0\le\frac{\sigma(y)-\sigma(x)}{y-x}\le 1$ [pdf:p5 Eq. (14)]。
- **收缩与 IQC**：$|x_t^a-x_t^b|\le K\alpha^t|a-b|$；$\sum_{t=0}^T [\Delta y_t^\top,\Delta u_t^\top] [Q,S^\top; S,R] [\Delta y_t^\top,\Delta u_t^\top]^\top\ge -d(a,b)$，Lipschitz 界 $\gamma$ 取 $Q=-\frac{1}{\gamma}I,R=\gamma I,S=0$ [pdf:p3–p4 Eqs. (4)–(5)]。
- **直接参数化**：$H=X^\top X+\epsilon I$ 得 $F=H_{31},\mathcal{B}_1=H_{32},\mathcal{P}=H_{33},\mathcal{C}_1=-H_{21}$，$E=\frac{1}{2}(H_{11}+\frac{1}{\bar{\alpha}^2}\mathcal{P}+Y_1-Y_1^\top)$；无环由 $H_{22}=\Phi-L-L^\top$ 得 $\Lambda=\frac{1}{2}\Phi,\mathcal{D}_{11}=L$；全矩阵取 $\Lambda=e^{\mathrm{diag}(g)},\mathcal{D}_{11}=\Lambda-\frac{1}{2}(H_{22}+Y_2-Y_2^\top)$；$D_{22}\neq 0$ 取 $D_{22}=-\widetilde{Q}^{-1}S^\top+L_Q^{-1}NL_R$ [pdf:p6–p7 Eqs. (21)–(33)]。
- **辨识指标**：$L_{\mathrm{se}}=\|\tilde{y}-R_a(\tilde{u})\|_T^2$；$\mathrm{NRMSE}=\|\tilde{y}-R_a(\tilde{u})\|_T/\|\tilde{y}\|_T$；经验最大敏感度 $\underline{\gamma}=\max_{u,v,a}\|R_a(u)-R_a(v)\|_T/\|u-v\|_T$（Adam 梯度上升局部解）[pdf:p9 Eqs. (37)–(39)]。

**实验配置**：
- **F16** [pdf:p9 Sec. VII-A1]：7 组全频多正弦（73,728 点/组，3 输出），1、3、5、7 训练，2、4、6 测试；约 118,000 参数（RNN 340、LSTM 170、REN $n=75,q=150$、Robust RNN [34]）；Adam 70 epochs，序列长 1024，lr $10^{-3}$ 每 20 epochs 降 10 倍。
- **Wiener-Hammerstein** [pdf:p9 Sec. VII-A2]：2 组含过程噪声多正弦训练（8,192 点/组），无噪多正弦与扫频测试；约 42,000 参数（RNN 200、LSTM 100、REN $n=40,q=100$）；60 epochs，序列长 512，lr $10^{-3}$ 于 40 epochs 降至 $10^{-4}$。
- **PDE 观测器** [pdf:p11 Sec. VIII-A]：$\partial_t\xi=\partial_{zz}\xi+\frac{1}{2}\xi(1-\xi)(\xi-\frac{1}{2})$，$z\in[0,1]$，边界输入 $b(t)$，中心量测 $\xi(0.5,t)$；$N=50$，$10^5$ 步数据；C-REN $n=51,q=200$，$[C_2,D_{21},D_{22}]=[I,0,0]$；测试初值 1、观测器初值 0。
- **Youla-REN 控制** [pdf:p13 Sec. IX-B]：$T_0=T_1=-T_2=\frac{0.3}{q^2-2\rho\cos(\phi)q+\rho^2}$（$\rho=0.8,\phi=0.2\pi$），最小化输出 $\ell_1$ 范数且 $|u_t|\le 5$；25,000 步分段常数扰动（保持 50 步、$[-10,10]$）；随机 C-REN ESN $n=50,q=500$，$X_{ij}\sim\mathcal{N}(0,\frac{4}{2n+q})$，对比谱半径 $\lambda\in(0,1)$ 线性 $Q$。

**核心定量表（F16：无环 vs 有环 REN）[pdf:p10 Table I]**：

| 上界 $\gamma$ | 10 | 20 | 40 | 60 | 100 | $\infty$ |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| Acyclic $\underline{\gamma}$ | 8.8 | 17.5 | 36.7 | 44.9 | 60.56 | 91.0 |
| Acyclic NRMSE(%) | 30.0 | 25.7 | 20.1 | 18.5 | 17.2 | 16.2 |
| Cyclic $\underline{\gamma}$ | 9.1 | 17.1 | 36.0 | 44.6 | 57.9 | 85.26 |
| Cyclic NRMSE(%) | 30.3 | 26.8 | 21.8 | 19.9 | 19.3 | 16.8 |

**其他原文精确值**：F16 收缩模型 NRMSE：C-REN 0.16 vs Robust RNN($\gamma=\infty$) 0.24 [pdf:p9 Sec. VII-B]；F16 对抗扰动（$\|\Delta u\|<0.05$）实测增益 $\Delta u\to\Delta y$：RNN 980、LSTM 290、R-aREN($\gamma=40$) 37、R-aREN($\gamma=10$) 8.6、Robust RNN($\gamma=40$) 38.9、Robust RNN($\gamma=10$) 9.1 [pdf:p10 Fig. 4]；REN 敏感度约为 RNN 的 10%（F16）与 1%（W-H）[pdf:p9 Sec. VII-B]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与内容 | 定位 | 回查用途 |
| :-: | :--- | :--- | :--- |
| [pdf:p1] | 题名、摘要、Sec. I 及 I-A | Abstract; Sec. I, I-A | 核对作者、基金与三项贡献 |
| [pdf:p2] | Sec. I-B–D 鲁棒性与参数化动机 | Sec. I-B–D | 追溯 Lipschitz/Youla 脉络 |
| [pdf:p3] | Sec. I-E–F 会议版差异；Sec. II | Def. 1–3; Eqs. (1)–(5) | 核对 CDC [60] 增量与 IQC 定义 |
| [pdf:p4] | IQC 特例；Sec. III 结构与表达 | Fig. 1; Eqs. (6)–(11) | 查反馈框图与 DNN 嵌入 $D_{11}$ |
| [pdf:p5] | Sec. III-B–D 良态性、求导与 Thm. 1 | Assump. 1; Thm. 1; Eqs. (12)–(17) | 核对 LMI 与斜率/乘子前提 |
| [pdf:p6] | Thm. 2；Sec. IV 凸集；Sec. V-A | Thm. 2–3; Def. 4; Eqs. (18)–(22) | 核对花体符号与 $\Theta_C,\Theta_R$ |
| [pdf:p7] | Sec. V-A 续；Sec. V-B 直接参数化 | Prop. 1; Eqs. (23)–(33) | 复现 $E,\Lambda,\mathcal{D}_{11},D_{22}$ 公式 |
| [pdf:p8] | Sec. V-C ESN；Sec. VI 表达；Sec. VII | Sec. V-C, VI; Eqs. (34)–(36) | 查 Wiener/Hammerstein 构造 |
| [pdf:p9] | Sec. VII-A 配置；VII-B 与 F16 图 | Eqs. (37)–(39); Fig. 2 | 核对超参与 Fig. 2 基线对比 |
| [pdf:p10] | W-H/扰动/训练图、Table I；Sec. VIII | Fig. 3–6; Table I; Eqs. (40)–(41) | 核对 Table I 与 Fig. 4 增益 |
| [pdf:p11] | Sec. VIII 收缩观测器与 PDE 配置 | Prop. 2; Remark 7–8; Eqs. (42)–(50) | 核对 Eq. (45) 与 PDE 离散 |
| [pdf:p12] | PDE 观测器图；Sec. IX Youla 控制 | Fig. 7–8; Eqs. (51)–(58) | 查观测器对比图与闭环方程 |
| [pdf:p13] | Sec. IX-A–B 凸控制与示例；Sec. X | Remark 9; Eq. (59); Sec. IX–X | 核对五步凸流程与对象参数 |
| [pdf:p14] | 控制响应图；Appendix A–C 证明 | Fig. 9; Eqs. (60)–(66); App. A–C | 查 Fig. 9 限幅曲线与定理证明 |
| [pdf:p15] | Appendix D–E 证明；Refs. [1]–[3] | App. D–E; Refs. [1]–[3] | 核对 $D_{22}$ 与观测器证明 |
| [pdf:p16] | 参考文献 [4]–[83] | Refs. [4]–[83] | 追溯 [12],[34],[59],[60],[69] |
