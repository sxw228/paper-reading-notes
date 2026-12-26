# A Data-Driven Adaptive Optimal Control for Continuous-Time Nonlinear Systems with Unknown Dynamics from Unstable Initial Policy

**作者**：Xueping Xiong, Xiaohua Wang, Shukai Xu
**出处**：2025 IEEE 26th China Conference on System Simulation Technology and its Applications (CCSSTA)
**年份**：2025
**DOI**：10.1109/ieeeconf65522.2025.11137171
**Zotero key**：NWGZ4G57
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向动力学完全未知的连续时间（CT）仿射非线性系统无限时域二次型最优控制，消除策略迭代（PI）对初始稳定策略的依赖及既有 CT 值迭代（VI）、SDRE 对部分先验知识的依赖 [pdf:p1–p2]。

### 方法机制
1. **分段局部线性化**：受 SDRE 启发，按精度将输入-状态数据短窗分段并局部线性化，级联各段局部 LQR 最优增益构成全局次优控制律 [pdf:p1–p3]、[pdf:p5]。
2. **随机逼近欧拉迭代（Algorithm 1）**：用 Robbins-Monro 步长 $\gamma_n$ 与一阶欧拉离散从半正定 $P_0\ge 0$ 逼近局部 ARE 唯一正定解 $P^*$，以虚拟时间 ODE 与 Lyapunov 函数证明全局指数收敛（Theorem 1）[pdf:p2–p3]。
3. **无模型 ADP 迭代（Algorithm 2）**：对 $x^T P_n x$ 积分并经对称压缩与 Kronecker 积构造在线数据矩阵 $D_{xx}, D_{xu}, \delta_{xx}$；注入探索噪声 $e$ 使系数矩阵满秩后最小二乘解出 $(M_k, K_k)$，更新 $P_n$ 至容差 $\varepsilon$ 并输出 $K_k$ [pdf:p4]。
4. **滚动窗口实施**：每 0.5 s 段前 0.25 s 注入衰减多频余弦噪声采数求解 $K^*$，后 0.25 s 施控并循环滚动 [pdf:p5]。

### 精确边界条件
- **已验证范围**：仅 1 个二阶开环发散仿射非线性算例（$n=2, m=1$）的 MATLAB `ode45` 数值仿真，含开环发散（Fig 1）及闭环对比解析最优控制（Fig 2）[pdf:p4–p5]。
- **显式前置条件**：紧集 $\Omega\subset\mathbb{R}^n$ 上局部 Lipschitz 连续，可控且 $F(0)=0, 0\in\Omega$（Assumption 1）[pdf:p2]；$Q^T=Q\ge 0, R^T=R>0$；局部线性化子系统可镇定（Assumption 2）且可检测（Assumption 3，$Q=C^T C>0$）[pdf:p2–p3]；窗口足够小，满足 Robbins-Monro 步长与零均值有界方差噪声条件，探索噪声保证式 (16) 满秩，给定 $P_0=P_0^T\ge 0$ 与 $\varepsilon$ [pdf:p2–p5]。
- **本文未涵盖或未报告**：无硬件实验，无高维（$n>2$）、多输入（$m>1$）、约束或参数摄动/外扰动定量仿真 [pdf:p4–p5]；若干初值、超参数、解析基准公式与定量误差/耗时未披露（见下表）[pdf:p4–p5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式（以源 PDF 页图为准）
- **系统与随机欧拉**（式 (1)–(3), (6)）[pdf:p2]：$\dot{x}=F(x)+B(x)u$，$U(x,u)=x^T Q(x)x+u^T R(x)u$，$y_{n+1}=y_n+\gamma_n[f(t_n,y_n)+\zeta_n]$（式 (2) 印作 $v(x(t)=\int_0^\infty u(x(t),u(\tau))d\tau$）。
- **局部 ARE 与 Algorithm 1**（式 (7)–(10)）[pdf:p3]：$\dot{x}=Ax+Bu$，$-PA-A^T P+PBR^{-1}B^T P-Q=0$；$\tilde{P}_{n+1}\leftarrow P_n+\gamma_n[-P_n A-A^T P_n+P_n BR^{-1}B^T P_n-Q]$，$\|\tilde{P}_{n+1}-P_n\|<\varepsilon$ 终止，$\|\tilde{P}_{n+1}\|\le 0$ 重置 $P_0$。
- **无模型重构与 Algorithm 2**（式 (14)–(17)）[pdf:p4]：$x(t+\Delta t)^T P_n x(t+\Delta t)-x(t)^T P_n x(t)=\int_t^{t+\Delta t}(x^T M_n x+2(Ru)^T K_n x)dt$（$M_n=A^T P_n+P_n A, K_n=R^{-1}B^T P_n$）。令 $\chi_k=[D_{xx}, D_{xu}(I_n\otimes R)]$、$\theta_k=[\widehat{M}_k^T,\mathrm{vec}(K_k)^T]^T$，式 (16)–(17) 为 $\chi_k\theta_k=\delta_{xx}\widehat{P}$ 与 $\theta_k=(\chi_k^T\chi_k)^{-1}\chi_k^T\delta_{xx}\widehat{P}$；Algorithm 2 Step 4 印作 $\tilde{P}_{n+1}=P_n+\gamma_n[M_k-K_k^T R K_k+Q]$，$\|\tilde{P}_{n+1}-P_n\|\le\varepsilon$ 输出 $K_k$。
- **测试对象与探索噪声**（式 (18)–(19)）[pdf:p4–p5]：$F(x)=[-x_1+x_2,\; -0.5x_1-0.5x_2(1-(\cos(2x_1)+2)^2)]^T$，$B(x)=[0,\; \cos(2x_1)+2]^T$，$e=A(t)\frac{1}{250}\sum_{l=0}^{250}\cos(w_l t)$。

### 实验配置与核心量化表
全文无原始数值表，明确披露参数与未报告项如下：

| 项目 | 原文报告值或范围 | 依据页码 |
|---|---|---|
| 仿真环境 | MATLAB 内置 `ode45` | [pdf:p5] |
| 维数与权重 | $n=2, m=1$；$Q(x)=\mathrm{diag}(1,1)$，$R(x)=1$ | [pdf:p4–p5] |
| 探索噪声 | $w_l$ 随机取自 $[-500,500]$（衰减函数 $A(t)$ 未报告） | [pdf:p5] |
| 分段与迭代 | 0.5 s/段（前 0.25 s 采数求解、后 0.25 s 施控）；约 100 次迭代/段，容差 $\|P_{n+1}-P_n\|\le 0.001$ | [pdf:p5] |
| 开环（Fig 1） | 0–30 s，$u=0$，状态纵轴 $-2.5\times 10^{20}$ 至 $0.5\times 10^{20}$ | [pdf:p5 Fig 1] |
| 闭环（Fig 2） | 0–8 s（状态 $[-3,3]$、输入 $[-2,8]$）；所提方法与最优控制均在 3 s 内稳定收敛，初期有界振荡 | [pdf:p5 Fig 2] |
| 未报告项 | $x_0$、$P_0$、$\gamma_n$、$A(t)$、$q$、$\Delta t$、解析最优解公式、定量误差与代价值、耗时 | [pdf:p4–p5] |

### 原稿口径与排版微差注记
- **公式与推导**：[pdf:p2] 步长平方和印作 $\sum_{n=1}^\infty\gamma_n^2=\infty$；[pdf:p3–p4] 式 (8) 及 Algorithm 1 与 Algorithm 2 Step 4 括号符号相反，Step 4–5 混用下标 $n,k$，Step 3 误引 “(18)”（实指 (17)），式 (14)–(15) 系数 2 未保留至 (16)–(17)，式 (14) 左侧缺一处 $x$ 且前文引 “(15)”；Theorem 1 Step 3 引 Assumption 1 称 $A+A^T$ 负定（原 Assumption 1 在 [pdf:p2] 仅言可控与 $F(0)=0$），Step 4 混用 $a,\alpha$ [pdf:p3]。
- **实验与图示**：式 (19) 求和 $l=0\dots 250$ 而正文写 $l=1\dots 200$；[pdf:p5] $B(x)$ 后多印 `AB`，正文将每段 100 次迭代称 “policy iterations”；正文称 Fig 1 前 3 s 指数发散，而图横轴为 0–30 s（在 $10^{20}$ 纵轴下 25–30 s 现明显落差）[pdf:p5]。
- **文本层偏差**：[pdf:p3–p4] 文本层存在局部错提（如 `eiistence`、`matrii`、`rrobenius`、`eiponentially`）及范数/上下标脱落，均以页图像素为准。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号与章节 | 页面展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、摘要、Sec. I（前）、侧边栏 | 题名、上海大学作者、摘要、ADP/PI/VI/SDRE 综述；左侧竖排 2025 IEEE 26th CCSSTA 与 DOI | 核验题名、作者与会议出处 |
| [pdf:p2] | Sec. I（后）、Sec. II、式 (1)–(6)、Assumption 1 | 三点挑战、仿射系统与代价函数、欧拉法与 Robbins-Monro 条件 | 核对 Assumption 1、式 (2) 与步长条件 |
| [pdf:p3] | Sec. III、Assumption 2–3、式 (7)–(12)、Algorithm 1、Theorem 1 | 分段线性化与 ARE、Algorithm 1 框、虚拟时间 ODE 与 Lyapunov 证明 | 核验 Algorithm 1 判据/重置与证明（避乱码） |
| [pdf:p4] | 式 (13)–(17)、Algorithm 2、Sec. IV（前）、式 (18) | 无模型积分、对称压缩与 Kronecker 算子、$D_{xx}, D_{xu}, \delta_{xx}$、最小二乘、Algorithm 2 与 $F(x)$ | 核验式 (14)–(17) 系数与 $F(x)$（避失真） |
| [pdf:p5] | $B(x)$、式 (19)、**Fig 1**、**Fig 2**、Sec. V、Ref [1]–[4] | $B(x)$ 与权重、`ode45`、探索噪声、0.5 s/0.25 s 分段、Fig 1（0–30 s）与 Fig 2（0–8 s）、结论 | 直看 Fig 1 发散尺度、Fig 2 振荡与收敛曲线及式 (19) |
| [pdf:p6] | References [5]–[10] | 参考文献 [5]–[10]（Bian & Jiang 2016 CDC、Xiao et al. 2020 CAC、Ljung 1977 TAC 等） | 追溯 CT-VI、SDRE 与随机逼近源文献 |
