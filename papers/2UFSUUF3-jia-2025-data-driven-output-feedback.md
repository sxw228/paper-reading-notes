# Data-Driven Output Feedback Control for Linear Time-Delay Systems

**作者**：Bingyi Jia, Jun Zhao, Qingliang Zeng, Junwei Liang, Guang Wang
**出处**：2025 IEEE 14th Data Driven Control and Learning Systems Conference (DDCLS'25), pp. 1155–1160
**年份**：2025
**DOI**：10.1109/ddcls66240.2025.11065039
**Zotero key**：2UFSUUF3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向含常值状态时滞的连续时间 LTI 系统，在内部状态 $x(t)$ 不可全测时，仅利用输出 $y(t)$ 在线学习静态输出反馈最优控制（OFOC）增益 [pdf:p1–p2 Abstract, Sec. 2]。

### 方法机制
1. **时滞转零和博弈 ARE**：借鉴文献 [13] 的 $H_\infty$ 框架，将时滞项 $x(t-\tau)$ 视作干扰，把二次型代价（式 (2)）转为 $u$ 与 $x(t-\tau)$ 的极小极大零和博弈（式 (3)），得最优状态反馈（式 (4)）与 ARE（式 (5)）[pdf:p2 Sec. 2]。
2. **输出反馈化与状态消去**：设静态输出反馈 $u=-Ky=-KCx$（式 (6)），以 $\bar{K}=KC$、$\bar{L}=LC$（式 (8)）改写 ARE 为式 (9) 并由 Lemma 1 证全局最优；两端同乘 $C^T C$ 与 $x$，代入 $y=Cx$ 消去 $x$ 得仅含 $y$ 的式 (16) [pdf:p2–p3 Lemma 1, Eq. (15)–(16)]。
3. **误差驱动在线学习**：借 Kronecker 积 $\otimes$ 与 $\mathrm{vec}(\cdot)$ 将式 (16) 线性参数化为 $X=-\Gamma^T Y$（式 (17)–(18)）；用一阶滤波变量 $\Theta,\Xi$（式 (19)–(20)）构造误差变量 $M=\Theta\hat{\Gamma}+\Xi=-\Theta\tilde{\Gamma}$（式 (21)–(22)），按 $\dot{\hat{\Gamma}}=-\eta M$（式 (23)）在线更新 [pdf:p3 Sec. 3]。持续激励（PE）保证 $\Theta>0$（Lemma 2）时，Theorem 1 证 $\tilde{\Gamma}$ 指数收敛；Algorithm 1 给出四步在线实施流程 [pdf:p3–p4 Theorem 1, Algorithm 1]。

### 精确边界条件
- **已验证范围**：仅 1 个三阶 SISO（$n=3,m=1,p=1$）LTI 状态时滞数值仿真（引自 [19] 工业能源系统模型，式 (25)），验证 $\tau=1$ s（Fig. 1–2）与 $\tau=2$ s（Fig. 3–4）两组常值时滞 [pdf:p4–p5 Sec. 4, Fig. 1–4]。
- **显式前置条件**：对象为连续时间 LTI 状态时滞系统且 $\tau$ 已知；$Q,R,S>0$ 且 ARE 存在 $P^*=P^{*T}>0$；收敛依赖 PE 条件（Remark 2 称可加探测噪声或在线检正定性）[pdf:p2–p4 Sec. 2, Lemma 2, Remark 2]。正文称式 (17)–(18) 不含 $B$ 且无需离线计算或初始镇定律，但构造 $Y$ 需已知 $A,C$，式 (8) 亦含 $B$ [pdf:p2–p4 Eq. (8), Eq. (17), Remark 3]。
- **本文未涵盖或未报告**：未涵盖非线性、随机/不确定、时变或输入时滞系统（第 5 节列为未来工作）[pdf:p5 Sec. 5]；未报告 $\ell,\eta$、探测噪声、仿真工具、收敛后 $\hat{\Gamma},\hat{P},\hat{K}$ 及理论最优值、调节时间/超调量/代价与耗时；无对比基线与硬件实验 [pdf:p4–p5 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式（按源 PDF 原式）
- **系统与零和博弈 ARE**（式 (1)(3)(5)）[pdf:p2 Eq. (1)–(5)]：$\dot{x}(t)=Ax(t)+A_r x(t-\tau)+Bu(t)$，$x(s)=\phi(s)\ (s\in[-\tau,0])$，$y(t)=Cx(t)$；$\mathcal{V}=\min_u\max_{x(t-\tau)}\int_0^\infty[x^T\bar{Q}x+u^T Ru-x^T(t-\tau)Sx(t-\tau)]dt$（$\bar{Q}=S+Q$）；$A^T P+PA+P(A_r S^{-1}A_r^T-BR^{-1}B^T)P+\bar{Q}=0$。
- **输出 ARE 与回归**（式 (8)(9)(17)(18)）[pdf:p2–p3 Eq. (8)–(9), Eq. (17)–(18)]：$\bar{K}=KC=R^{-1}B^T P^*$，$\bar{L}=LC=S^{-1}A_r^T P^*$，$A^T P^*+P^*A+C^T K^T RKC-C^T L^T SLC+\bar{Q}=0$；$X=-\Gamma^T Y$，其中 $X=[C^T y\otimes C^T y]^T\mathrm{vec}(\bar{Q})\in\mathbb{R}$，$Y=[2(C^T y\otimes AC^T y),(C^T y\otimes C^T y)]^T$，$\Gamma=[\mathrm{vec}(P^i),\mathrm{vec}(C^T(L^i)^T SL^i C-C^T(K^i)^T RK^i C)]$。
- **滤波、更新律与收敛界**（式 (19)(21)–(24)）[pdf:p3–p4 Eq. (19)–(24)]：$\dot{\Theta}=-\ell\Theta+YY^T$，$\dot{\Xi}=-\ell\Xi+YX$（零初值）；$M=\Theta\hat{\Gamma}+\Xi=-\Theta\tilde{\Gamma}$，$\dot{\hat{\Gamma}}=-\eta M\ (\eta>0)$；$\mathcal{L}=\frac{1}{2}\tilde{\Gamma}^T\eta^{-1}\tilde{\Gamma}$，$\dot{\mathcal{L}}=-\tilde{\Gamma}^T\Theta\tilde{\Gamma}\le\alpha\mathcal{L}$，$\mu=\frac{2\sigma}{\lambda_{\max}(\eta^{-1})}$（$\lambda_{\min}(\Theta)>\sigma>0$）。

### 实验配置与核心量化表（第 4 节）[pdf:p4–p5 Sec. 4]
式 (25) 矩阵：$A$ 行 $[-2,0,-4],[1,-1,0],[0,1,-1]$；$A_r$ 行 $[1,0,0],[-0.5,0,0],[1,0,0]$；$B=[1,0,0]^T$，$C=[1,0,0]$；$Q=S=\mathrm{diag}(1,1,1)$，$R=1$（式 (26)）；初值 $\phi(s)=0$，$x(0)=[-0.3,0.5,1]^T$，$\Gamma(0)=\mathrm{zeros}(18,1)$。原文无数据表，仅 Fig. 1–4 曲线图。

| 项目 | 工况 1（$\tau=1$ s）[pdf:p4–p5 Sec. 4] | 工况 2（$\tau=2$ s）[pdf:p4–p5 Sec. 4] | 备注 |
|---|---|---|---|
| 维数 $(n,m,p)$ / $\dim(\Gamma)$ | $(3,1,1)$ / $18$ | $(3,1,1)$ / $18$ | $n^2+n^2=18$ [pdf:p3–p4 Eq. (17)] |
| 步长 / 正文时长 / 图横轴 | $0.01$ s / $20$ s / $0\text{–}20$ s | $0.01$ s / 同左 / $0\text{–}30$ s | Fig. 3–4 延至 30 s [pdf:p4–p5 Fig. 1–4] |
| 参数 $\ell,\eta$ 与探测噪声 | 原文未报告 | 原文未报告 | 仅定义符号 [pdf:p3–p4 Alg. 1] |
| 状态 $x(t)$（纵轴 $-1\text{–}1$） | Fig. 1：初期振荡后平滑收敛 | Fig. 3：振荡更显著、收敛更慢 | 调节时间与误差未报告 [pdf:p5 Fig. 1, Fig. 3] |
| 控制 $u(t)$（纵轴 $-0.1\text{–}0.3$） | Fig. 2：初期大幅调整后趋零 | Fig. 4：初期波动更大、平缓更慢 | 峰值未报告 [pdf:p5 Fig. 2, Fig. 4] |
| 收敛后 $\hat{P},\hat{K}$ / 代价 / 对比 | 原文未报告 | 原文未报告 | 无对比基线 [pdf:p4–p5 Sec. 4] |

### 原稿符号与口径微差（中性并列注记）
- **维度与推导符号**：式 (6) 写 $K\in\mathbb{R}^{m\times n}$（前文 $y\in\mathbb{R}^p,C\in\mathbb{R}^{p\times n}$），Notations 中 $X\in\mathbb{R}^{m\times n}$ 列向量写 $x_i\in\mathbb{R}^n$ [pdf:p2 Eq. (6)]；式 (7) 末项带 $x^T(t)$，式 (10) 左端写 $\mathcal{V}^*(t)$，式 (13) 末项作 $+KL$，式 (15) 括号内为 $+C^T K^T RKC$ 而式 (16) 为 $-C^T K^T RKC$ [pdf:p2–p3 Eq. (7)–(16)]；式 (22) 下文记 $\tilde{W}=W-\hat{W}$，式 (24) 用 $\alpha$ 而下文常数记 $\mu$ [pdf:p3–p4 Eq. (22)–(24)]。
- **PE 与“model-free”口径**：式 (18) 中 $X\in\mathbb{R}$ 为标量，Lemma 2 / Theorem 1 称 $X$ 满足 PE、Remark 2 称检验 matrix $X$ 正定 [pdf:p3–p4 Lemma 2, Remark 2]；摘要/第 1 节/Remark 3 称“model-free”且无需 $B$，第 3 节首段称用“known system matrices”，且式 (17) 含 $A,C$、式 (8) 含 $B$ [pdf:p1–p4 Sec. 1–3, Remark 3]。
- **时长与文本层**：正文称仿真 $20$ s 且 $\tau=2$ 沿用同设置，而 Fig. 3–4 横轴为 $0\text{–}30$ s [pdf:p4–p5 Sec. 4, Fig. 3–4]；文本层首页页眉误作 `2025 lEEE`（原图 `2025 IEEE`）、式 (25) 丢失 $B,C$ 方括号（原图完整）[pdf:p1 header] [pdf:p4 Eq. (25)]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号与主要内容 | 展示内容与关键信息 | 建议直看场景 |
|---|---|---|---|
| 1 | 标题区、Abstract、Section 1、基金与通信脚注 | DDCLS'25 首页、背景与零和博弈输出反馈动机；无图表 [pdf:p1 Title, Sec. 1] | 核对题名、作者/单位、通信作者（Jun Zhao, Qingliang Zeng）与出处 |
| 2 | Notations、Section 2、式 (1)–(12)、Lemma 1 前段 | LTI 时滞模型 (1)、零和博弈代价 (3)、ARE (5)/(9)、输出反馈律 (6) 与增益 (8) [pdf:p2 Sec. 2] | 核对系统假设、ARE 改写与式 (6)(7)(10) 原稿符号 |
| 3 | Lemma 1 后段、式 (13)–(23)、Section 3、Lemma 2、Theorem 1 | 输出 ARE 变换、回归量 $(X,Y,\Gamma)$、滤波 $(\Theta,\Xi,M)$、更新律 (23) 与 PE 定理 [pdf:p3 Sec. 3] | 核对式 (15)–(16) 符号、回归维数与 Lemma 2/Theorem 1 表述 |
| 4 | Theorem 1 证明、**Algorithm 1**、Remark 1–3、Section 4（式 (25)–(26)） | Lyapunov 证明 (24)、4 步在线伪代码、声明口径与仿真矩阵/初值 [pdf:p4 Algorithm 1, Sec. 4] | 核对 Algorithm 1 流程、Remark 1–3 口径与式 (25) 原图矩阵 |
| 5 | **Fig. 1–4**、Section 4 尾段、Section 5、References [1]–[6] | $\tau=1$ s（Fig. 1–2，0–20 s）与 $\tau=2$ s（Fig. 3–4，0–30 s）状态/输入曲线；结论 [pdf:p5 Fig. 1–4, Sec. 5] | 直视两组时滞下振荡与收敛形态、刻度及 20 s/30 s 差异 |
| 6 | References [6]（续）–[19] | 19 篇参考文献（含 [13] $H_\infty$/ADP、[16] 梯度法、[17] PE 引理、[19] 算例来源）[pdf:p6 References] | 追溯前置理论与仿真算例出处 |
