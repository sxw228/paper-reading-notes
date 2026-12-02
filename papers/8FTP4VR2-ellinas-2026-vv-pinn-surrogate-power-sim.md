# Verification and Validation of Physics-Informed Surrogate Component Models for Dynamic Power-System Simulation

**作者**：Petros Ellinas, Indrajit Chaudhuri, Johanna Vorwerk, Spyros Chatzivasileiadis
**出处**：arXiv 预印本（arXiv:2603.17836v1 [eess.SY]，2026-03-18）
**年份**：2026
**DOI**：10.48550/arXiv.2603.17836
**Zotero key**：8FTP4VR2

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **具体问题**：在电力系统微分-代数方程（DAE）动态仿真中，仅替换选定高开销动态组件为代理模型（保留网络方程、数值流程与其余组件）时，训练残差或独立组件平均误差不足以判定嵌入仿真器后的适用性；组件输出通过代数耦合方程（接口变量，如电流、电压）影响邻近组件轨迹，局部小误差可能在系统级被放大 [pdf:p1 Abstract, Sec. I]。
- **方法机制**：
  - **两类误差与接口嵌入**：区分微分方程残差误差（functional error $e_{\mathrm{fun}}$）与轨迹解误差（solution error $e_{\mathrm{sol}}$）[pdf:p2 Sec. II, Eq. (3)–(4)]；将代理模型嵌入 DAE 系统，定义组件与外部仿真器交换的接口信号 $z=\psi(x,y,u)$ 及其误差 $e_z=\hat{z}-z$ [pdf:p2 Sec. III-A, Eq. (8)–(12)]。
  - **有限时域仿真器级验收界（Theorem 1）**：假设可行域内代数映射对 $x,z$ 全局 Lipschitz（常数 $K_{yx},K_{yz}$），微分右端对 $y$ 满足 Lipschitz（$L_y$）且对 $x$ 满足单边 Lipschitz（$\mu_{\mathrm{cl}}$），在同初值 $e_x(0)=e_y(0)=0$ 下由一致接口界 $\|e_z(t)\|\le\varepsilon$ 导出终端偏差 $\|e_x(T)\|+\|e_y(T)\|$ 上界及容差 $\Delta$ 对应的充分接口阈值 $\varepsilon_{\max}$ [pdf:p3 Sec. III-B, Eq. (13)–(22)]。
  - **双轨 V&V 框架**：有参考求解器时，以基于伴随/轨迹灵敏度的可微最坏情况搜索（Adjoint PGD/Adam/SGD/LBFGS）或面向黑盒/HIL 的全局搜索 ECP 最大化误差，并以轨迹距离驱动的新颖性采样（novelty-based trajectory generation）扩展动态覆盖 [pdf:p3 Sec. IV-A, Eq. (23)–(24)]、[pdf:p5 Sec. V-B]；仅有回放或量测数据时，在接口变量通道上用 Split Conformal 及其高置信度 UCB 变体（图中标为 CRC）校准不确定区间，并通过 Proposition 1 将一致接口界 $\bar{\varepsilon}$ 映射回 Theorem 1 [pdf:p3–p4 Sec. IV-B, Eq. (25)–(27)]、[pdf:p6 Sec. V-C, Fig. 4]。
- **实验测得 vs. 作者声称**：
  - **实验测得**：SMIB 中固定目标 $\varepsilon=0.02$，强网与弱网工况最大接口误差几乎相同（0.01995 vs. 0.01997），但最大仿真器偏差由 0.00775 升至 0.01801（约 2.3 倍），且随 $X_{\mathrm{line}}$ 扫描（Fig. 1 下图横轴 $K_{yz}\approx X_{\mathrm{line}}\in[0.1,0.9]$）单调递增（注：原文未写明强/弱网具体 $X_{\mathrm{line}}$ 数值，且 Fig. 1 上方两子图标题均印作 Weak grid）[pdf:p4–p5 Sec. V-A, Fig. 1]。在 SM2/SM4/SM6 同步机 PIML 代理上，同预算下可微搜索与 ECP 检出的最大 $L_2$ 误差均大于随机与新颖性采样；缩小搜索框宽度时归一化最大误差显著下降；新颖性采样在三模型上的 Mean MSE 均高于朴素采样 [pdf:p5 Sec. V-B, Fig. 2]。SM6 对比显示残差呈瞬态局部脉冲而解误差随时间累积漂移；最大接口失配位于 Park/dq 变换后的 $I_q$ 通道；对 $I_q$（名义覆盖率 0.95），小校准比例下 Split Conformal 趋于欠覆盖，CRC（UCB）区间略宽但覆盖更稳健 [pdf:p5–p6 Sec. V-C, Fig. 3–Fig. 4]。
  - **作者声称与边界结论**：框架适用于更广泛动态组件与实测/HIL 场景 [pdf:p1 Abstract, Sec. I]、[pdf:p4 Sec. V-A]；作者明确指出当前证据仅支持将所测 PIML 同步机代理用于受限运行域，尚不足以作为无约束即插即用替代模型 [pdf:p6 Sec. VI]。
- **前提与未报告项**：Theorem 1 依赖同初值及 Lipschitz/单边 Lipschitz 常数估计 [pdf:p3 Remark 1]；Split Conformal 依赖可交换性 [pdf:p4 Sec. IV-B]。最坏情况搜索限于固定预算（每模型 10 次重启、100 次轨迹评估），属经验最大值而非形式化全局证书 [pdf:p4 Sec. V-A]。SMIB 直接注入解析电流扰动而非训练代理；数据确认使用高保真仿真回放而非实测/HIL [pdf:p4 Sec. V-A]。未报告 SM2/SM4/SM6 具体方程参数、运行域 $\Omega$ 数值边界、训练样本量/耗时、计算硬件与加速比、多机闭环嵌入实测结果、Fig. 2–Fig. 4 精确数值表及代入常数的数值化 $\varepsilon_{\max}$ 判定 [pdf:p4–p6 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：PIML 损失 $L(\theta)$ 为 ODE 残差（$N_r$）、数据拟合（$N_d$）与初值一致性（$N_0$）等权 MSE 之和；$e_{\mathrm{fun}}=\|\partial_\tau U_\theta - f(U_\theta,u,\tau)\|_2$，$e_{\mathrm{sol}}=\|U_\theta-G\|_2$ [pdf:p2 Eq. (2)–(4)]。Theorem 1 令 $\alpha:=\mu_{\mathrm{cl}}+L_y K_{yx}$，$\Phi(T,\alpha)=(e^{\alpha T}-1)/\alpha$（$\alpha\neq 0$）或 $T$（$\alpha=0$），若 $\|e_z(t)\|\le\varepsilon$，则 $\|e_x(T)\|+\|e_y(T)\|\le[(1+K_{yx})L_y K_{yz}\Phi(T,\alpha)+K_{yz}]\varepsilon$，$\varepsilon_{\max}=\Delta/[(1+K_{yx})L_y K_{yz}\Phi(T,\alpha)+K_{yz}]$ [pdf:p3 Eq. (17)–(22)]。最坏情况 $\max_{\eta\in\Omega}\max_{t\in[0,T]}\|U(\eta,t)-G(\eta,t)\|_2$，新颖性目标 $N(\eta)=-\frac{1}{\beta}\log\sum_{i=1}^k\exp(-\beta d(\tau(\eta),\tau_i)^2)$（$d^2=\frac{1}{T}\int_0^T\|x_a-x_b\|_2^2 dt$）[pdf:p3 Eq. (23)–(24)]、[pdf:p4 Eq. (28)]。非一致性分数 $v_i=|r_i-\hat{r}_i|/\sigma(\chi_i)$ 与区间 $C_\alpha(\chi)=[\hat{r}\pm q_\alpha\sigma(\chi)]$（Proposition 1 将一致界 $\bar{\varepsilon}$ 代入 Theorem 1）[pdf:p3–p4 Eq. (25)–(27)]。SMIB 网络 $I=(\bar{E}(\delta)-V_\infty)/(jX_{\mathrm{eq}})$，$V=V_\infty+jX_{\mathrm{line}}I$，$P_e=\Re(V I^*)$，扰动 $\hat{I}=I(\hat{\delta})+a s(t)e^{j\phi}$，$a=\varepsilon(X'_d+X_{\mathrm{line}})/X'_d$，$e_{\mathrm{sim}}:=\|e_x\|_2+\|e_y\|$ [pdf:p4 Eq. (29)–(31)]。

| 实验模块 | 对象与配置参数 | 关键观测与原文精确数值 | 定位 |
| :--- | :--- | :--- | :--- |
| PIML 同步机代理 | SM2/SM4/SM6（参数与训练沿用 [8]）；3 隐藏层×64 神经元；L-BFGS；$t_{\max}=0.2\text{ s}$；开源 `elpetros99/PINNProof` | 最坏情况搜索预算固定为每模型 10 次随机重启、共 100 次轨迹评估 | [pdf:p2 Sec. I]、[pdf:p4 Sec. V-A] |
| SMIB 灵敏度验证 | $H=3.5, D=0, E'=1.1, X'_d=0.3, P_{m0}=0.7, dP_m=0.08, t_{\mathrm{step}}=1.0\text{ s}, T=8\text{ s}$，RK4 $\Delta t=0.01\text{ s}$；$(t_{\mathrm{on}},t_{\mathrm{off}},w,\phi)=(1.2,3.0,0.03,0.7)$；$\varepsilon=0.02$；强/弱网及 $X_{\mathrm{line}}\in[0.1,0.9]$ 扫描（强/弱网具体 $X_{\mathrm{line}}$ 值未报） | 最大 $\|e_z\|$ 近似相等（0.01995 vs. 0.01997），最大仿真器偏差由 0.00775 增至 0.01801（约 2.3 倍），随 $X_{\mathrm{line}}$ 单调上升 | [pdf:p4–p5 Sec. V-A, Fig. 1] |
| 最坏情况与新颖性 | SM2/SM4/SM6；对比 Adjoint（PGD/Adam/SGD/LBFGS）、ECP、Random、Active（novelty）；搜索框宽度 100/50/25 | Adjoint 与 ECP 最大 $L_2$ 误差高于采样基线；缩框后最大误差显著下降（集中于边界）；Active Mean MSE 高于 Naive（仅图示） | [pdf:p5 Sec. V-B, Fig. 2] |
| 残差/解误差与 $I_q$ 校准 | SM6 的 $\delta,\omega$（$t\in[0,0.2]\text{ s}$）；$I_q$ 通道高保真回放校准，$1-\alpha=0.95$，多组校准比例 $\rho$（图坐标起自 $10^{-3}$ 并过 $10^{-1}$） | 残差呈瞬态尖峰、解误差累积漂移；最大接口失配在 $I_q$；低 $\rho$ 下 Split 欠覆盖，CRC（UCB）区间略宽但覆盖更稳健（仅图示） | [pdf:p5–p6 Sec. V-C, Fig. 3–4] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 原文定位（章节 / 公式 / 图表） | 页面核心内容与回查指引 |
| :--- | :--- | :--- |
| p1 | Title, Abstract, Sec. I | 题名、作者与 DTU 单位、ERC 949899 资助、arXiv:2603.17836v1（18 Mar 2026）及部署/接口变量问题界定 [pdf:p1]。 |
| p2 | Sec. I–III-A, Eq. (1)–(12) | 三项贡献、开源仓库 `elpetros99/PINNProof`、PIML 损失 Eq. (2)、残差/解误差 Eq. (3)–(4) 与 DAE 接口嵌入 Eq. (8)–(12) [pdf:p2]。 |
| p3 | Sec. III-B–IV-B, Theorem 1, Remark 1, Eq. (13)–(24) | 有限时域上界 Theorem 1 与 $\varepsilon_{\max}$ Eq. (18)–(22)、可微最坏情况 Eq. (23)、新颖性目标 Eq. (24) 及 ECP 思路 [pdf:p3]。 |
| p4 | Sec. IV-B–V-A, Proposition 1, Eq. (25)–(31), Fig. 1 | Split Conformal 与 Proposition 1 Eq. (25)–(27)、SM2/4/6 配置、SMIB Eq. (29)–(31)（含 $P_e=\Re(VI^*)$）及 Fig. 1 [pdf:p4]。 |
| p5 | Sec. V-A–V-C, Fig. 2(a)–(c), Fig. 3(a)–(b) | SMIB 2.3× 结论、最坏情况柱状图 Fig. 2(a)、缩框曲线 Fig. 2(b)、Mean MSE Fig. 2(c) 及 SM6 残差/解误差 Fig. 3 [pdf:p5]。 |
| p6 | Sec. V-C–VI, Fig. 4(a)–(b), Refs [1]–[13] | Park/dq 变换下 $I_q$ 失配、Split vs. CRC（UCB）覆盖率/宽度 Fig. 4、受限运行域结论、LLM 润色声明及参考文献 [pdf:p6]。 |
