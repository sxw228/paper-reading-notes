# On Model Order Reduction and Exponential Integrator for Transient Circuit Simulation

**作者**：Cong Wang, Dongen Yang, Jinming Lyu, Yong Dai, Cheng Zhuo, Quan Chen
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, Vol. 43, No. 1, pp. 328–339
**年份**：2024
**DOI**：10.1109/tcad.2023.3309734
**Zotero key**：IIZI5QDP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模 IC 后仿瞬态分析常含数亿至数十亿未知数，传统 BDF 难以兼顾全精度与效率 [pdf:p1 Sec. I]。基于 Krylov 投影的模型降阶（MOR，如 PRIMA）与基于 Krylov 近似的指数积分器（EI）长期被视为独立路线，两者数学关联与多输入/参数选取/非线性扩展场景下的复杂度取舍缺乏系统分析 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **数学等价性（EI = 每步单输入有理 Krylov 矩匹配 MOR + 降阶系统单步 EI）**：
   - **正交基等价（Lemma 1）**：零初值 $x_0=0$、单列输入 $b$ 与实展开点 $s_0=1/\gamma$ 下，MOR 的 $m$ 维基 $V_M$ 与 EI 在增广矩阵 $\tilde{A}$ 上的 $(m+1)$ 维基 $V_E$ 满足 $V_E = [o, V_M; 1, o^T]$ [pdf:p3–p4 Sec. III-A]。
   - **直流与交流展开等价（Theorem 1–2）**：$\gamma=\infty$（$s_0=0$）或有限实数 $\gamma$（$s_0=1/\gamma$）下，$(m+1)$ 维有理 Krylov EI 单步解等价于在 $s_0$ 做 $m$ 维 MOR 后对降阶系统执行单步 EI，推导利用了忽略 Arnoldi 秩一余项的近似 $V_M^T A V_M \approx s_0 I + H_M^{-1}$ [pdf:p4–p5 Sec. III-B–C]。
   - **非零初值与矩匹配（Corollary 1–2）**：经 $\hat{x}(t)=x(t)-x_0$ 将 $-Gx_0$ 视为附加恒定输入并按线性叠加推广至非零初值；$(m+1)$ 维 $V_E$ 所得 EI 解在 $s_0$ 处匹配原系统精确解前 $m$ 个矩（p5 左栏述为 $m-1$ 阶，Corollary 2 述为前 $m$ 个矩） [pdf:p5 Sec. III-C]。
2. **工作流对比**：传统 MOR 属“一劳永逸”频域建模，ROM 可复用但规模 $mp$ 随输入数 $p$ 线性增长，跨频时域致误差控阶与展开点选取困难；EI 属“按需”时域仿真，每步将多输入压缩为 $b=Bu$，单步代价与 $p$ 无关，可用时域后验残差控阶并易接非线性器件，但每步 ROM 不可复用 [pdf:p5–p7 Sec. IV-A]。
3. **复杂度判据**：全状态输出假设下建立 $C_{MOR}$ 与 $C_{EI}$ 模型，给出 $k=1$ 时 EI 更优的步数上界；规模增大时，稠密内积正交化代价 $C_{OR}$ 相对稀疏前代回代 $C_{BF}$ 的比值上升，EI 盈亏平衡点向更小输入数左移 [pdf:p7–p8 Sec. IV-B]。

### 精确边界条件
- **已验证范围**：线性电源地（P/G）网络 IBM benchmark（ibmpg1t–6t，54K–3.2M 节点）；单步等价性（ibmpg1t，$s_0 \in \{10^7, 10^8, 10^9\}$，$m \in \{4,6,8\}$）与多步脉冲验证；参数敏感性（ibmpg1t，单脉冲与 20 脉冲源）；扩展性测试（ibmpg3t–6t） [pdf:p8–p10 Sec. V]。
- **显式前置条件**：理论证明限定于线性电路、非奇异 $C$（奇异 $C$ 须先正则化）、单步内输入恒定 $u(\tau)=u_n$ 与实展开点 $s_0=1/\gamma$ [pdf:p2–p3 Sec. II-B] [pdf:p3 Sec. III]；复杂度分析限定全状态输出，且 MOR 计时不含 ROM 瞬态求解时间 [pdf:p7 Sec. IV-B] [pdf:p10 Sec. V-C]。
- **本文未涵盖或未报告**：实验未测非线性电路、奇异 $C$ 正则化、输入相关型 MOR（如 FastEM）及 ibmpg2t；未报告 CPU/内存硬件配置与 Ahkab 版本号 [pdf:p7 Sec. IV-A] [pdf:p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **DAE 与 MOR** [pdf:p2 Eq. (1)–(6)]：$C\dot{x}+Gx=Bu$，$Y(s)=(I_n-sM)^{-1}R$，$M=-G^{-1}C$，$R=G^{-1}B$；块 Arnoldi 基 $V_M \in \mathbb{R}^{n \times mp}$ 满足 $MV_M=V_M H_M+v_{m+1}h_{m+1,m}e_m^T$。
- **EI 增广单指数与有理 Krylov 近似** [pdf:p2–p3 Eq. (7)–(15)]：$x_{n+1}=e^{Ah}x_n+h\varphi_1(Ah)C^{-1}Bu_n=\exp(\tilde{A}h)\tilde{x}_n$（$A=-C^{-1}G$）；$e^{Ah}v \approx \beta V_m e^{(I-H_m^{-1})h/\gamma} e_1 = \beta V_m e^{\mathcal{H}_m h} e_1$。注：p3 说明漏印 $\mathcal{H}_m$ 的 $1/\gamma$ 因子；p9 提及后验残差时引用了标准 Krylov 的 Eq. (13) 而非 Eq. (15) [pdf:p3 Sec. II-B] [pdf:p9 Sec. V-B]。
- **等价单步解（Theorem 2）** [pdf:p4–p5 Eq. (38)–(42)]：$x^{MOR}=x^{EI}=-hV_M\varphi_1((s_0 I_M+H_M^{-1})h)H_M^{-1}e_1 u_0$（原稿单步推导混用了下标 $z_1, z_2$ 与 $x_2^{MOR}, x_2^{EI}$）。
- **复杂度与盈亏平衡** [pdf:p7–p8 Eq. (47)–(51)]：$C_{MOR}=k(C_{LU}+mpC_{BF}+\frac{m(m+1)}{2}p^2 C_{OR})$，$C_{EI}=C_{LU}+n_t(mC_{BF}+\frac{m(m+1)}{2}C_{OR})$；$k=1$ 且略去 EI 正交化项时，EI 占优条件为 $n_t \le [1+\frac{m+1}{2}p(C_{OR}/C_{BF})]p$（p7 正文笔误将 $C_{OR}$ 印作 $C_{BF}$，Eq. (47)/(49)/(51) 正确）。

### 实验配置与基线
Python 仿真器 Ahkab 实现；IBM P/G 基准 ibmpg1t–6t [pdf:p8 Sec. V]。精度参考为 1 ps 步长梯形法，EI/MOR 步长 10 ps [pdf:p9 Sec. V-B]；性能对比中 MOR 采用单点 PRIMA（仅算一次降阶，不含 ROM 仿真），EI 固定 $n_t=1000$ [pdf:p10 Sec. V-C]。

### 核心量化表

**表 A：MOR 与 EI 特性对照（摘自 Table I，原文文本层缺失，已核对页图）** [pdf:p7 Table I]

| 维度 | 求解域 | 矩匹配 | 子空间 | 输入数 | 展开点 | ROM 规模 | 推进法 | 可复用 | 非线性 | 误差估计 |
|---|---|---|---|---|---|---|---|---|---|---|
| MOR | 频域(降阶)/时域(仿真) | Yes | Rational Krylov | $p$ | $s=2\pi f$ | $mp$ | BDF | Yes | Hard | Hard |
| EI | 时域 | Yes | Rational Krylov | $1$ | $s=1/\gamma$ | $m$ | EI | No | Easy | Easy |

**表 B：IBM P/G 算例规格（摘自 Table II，原文文本层缺失，已核对页图）** [pdf:p8 Table II]

| 算例 | Node | #R | #C | #L | #ISource | #VSource |
|---|---|---|---|---|---|---|
| ibmpg1t | 54K | 40K | 10K | 277 | 10K | 14K |
| ibmpg2t | 164K | 245K | 36K | 330 | 36K | 330 |
| ibmpg3t | 1M | 1.60M | 201K | 955 | 201K | 955 |
| ibmpg4t | 1.2M | 1.83M | 265K | 962 | 266K | 962 |
| ibmpg5t | 2.1M | 1.55M | 473K | 277 | 473K | 539K |
| ibmpg6t | 3.2M | 2.41M | 761K | 281 | 761K | 836K |

**表 C：MOR-EI 单步等价验证（ibmpg1t，单电流源，全 1 初值，$h=10^{-11}$；摘自 Table III，已核对页图）** [pdf:p8 Table III]

| 展开点 $s_0$（$\gamma=1/s_0$） | 匹配矩数 $m$ | 相对误差 $\|x^{EI}-x^{MOR}\|/\|x^{EI}\|$ |
|---|---|---|
| $10^7$（$10^{-7}$） | 4 / 6 / 8 | $2.5418\times 10^{-14}$ / $8.1615\times 10^{-14}$ / $1.2139\times 10^{-13}$ |
| $10^8$（$10^{-8}$） | 4 / 6 / 8 | $2.3310\times 10^{-14}$ / $5.9894\times 10^{-14}$ / $1.0884\times 10^{-13}$ |
| $10^9$（$10^{-9}$） | 4 / 6 / 8 | $4.6395\times 10^{-14}$ / $7.7582\times 10^{-13}$ / $6.3915\times 10^{-12}$ |

**核心实验趋势**：
- **矩数需求（Fig. 4，ibmpg1t，20 脉冲源，$s_0=10^9$）**：EI 最多 3 阶矩（最大子空间维数 4）即吻合 1 ps 参考解；MOR 需 6 阶矩，降至 5 阶即严重失真 [pdf:p8 Fig. 4] [pdf:p9 Sec. V-B]。
- **展开点鲁棒性（Fig. 5，ibmpg1t，$m=6$）**：MOR 仅在 $s_0 \in \{10^9, 5\times 10^9\}$ 准确，$5\times 10^8$ 与 $10^{10}$ 失真；EI 在图例 $\gamma \in \{10^{-12}, 10^{-11}, 10^{-10}, 10^{-9}\}$ 均准确（p10 正文述为 $10^{10}$ 至 $2\times 10^{11}$，与图例存在口径微差） [pdf:p9 Fig. 5] [pdf:p9–p10 Sec. V-B]。
- **扩展性（Fig. 6–8，$n_t=1000$）**：$m=6$ 时 EI 耗时几乎独立于 $p$，MOR 随 $p$ 二次增长，约 $p>100$ 后 EI 反超且大算例盈亏点更早；$p=100$ 时 EI 随 $m$ 线性增长，MOR 由线性转二次 [pdf:p10 Fig. 6–8]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 核心资产 | 内容摘要 | 建议回查场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 元数据、MOR 三大痛点与 EI 背景 | 核对作者、DOI 与引言原话 |
| [pdf:p2] | Sec. I–II、Eq. (1)–(9) | 三项贡献、DAE、块 Arnoldi 与 EI 积分式 | 核对 Eq. (1)–(9) 与 $u(\tau)=u_n$ |
| [pdf:p3] | Sec. II-B–III-A、Eq. (10)–(23)、Lemma 1 | 增广单指数、有理 Krylov 残差与基等价证明 | 核对 Eq. (13)–(15) 及 Lemma 1 |
| [pdf:p4] | Sec. III-B–C、Eq. (24)–(38)、Theorem 1–2 | 直流/交流零初值等价证明与通栏 Eq. (30) | 核对 Theorem 1–2 与分块指数推导 |
| [pdf:p5] | Fig. 1、Eq. (39)–(44)、Corollary 1–2 | 等价框图、秩一近似、非零初值与矩匹配推论 | 直看 Fig. 1 及 Corollary 1–2 |
| [pdf:p6] | Fig. 2、Sec. IV-A | MOR 与 EI 工作流对比图及三大优势分析 | 直看 Fig. 2 与参数自适应讨论 |
| [pdf:p7] | Table I、Sec. IV-B、Eq. (45)–(50) | 十维度特性表（文本层缺失）与复杂度模型 | 直看 Table I 与 $C_{OR}$ 口径 |
| [pdf:p8] | Table II–III、Fig. 3–4、Eq. (51) | 盈亏判据、IBM 规格表、误差表及多步/矩数波形 | 必查：文本层缺失 Table II–III |
| [pdf:p9] | Fig. 5(a)–(h)、Sec. V-B | 8 幅展开点敏感性子图与参数分析 | 核对 Fig. 5 图例 $\gamma$ 与 p10 微差 |
| [pdf:p10] | Fig. 6–8、Sec. V-C、Sec. VI | 输入数/矩数耗时与比值曲线及全文结论 | 直看 Fig. 6–8 交叉点与趋势 |
| [pdf:p11] | Appendix、Eq. (52)–(57)、Refs [1]–[6] | 增广有理 Krylov 前三基向量推导与文献 | 复核 Eq. (21) 及 Eq. (55)–(56) |
| [pdf:p12] | Refs [7]–[22]、作者简介 | 其余 16 篇文献与六位作者履历 | 追溯 PRIMA/EI-NK/EI-MOR 引文 |
