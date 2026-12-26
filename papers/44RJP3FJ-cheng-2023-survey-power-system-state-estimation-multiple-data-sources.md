# A Survey of Power System State Estimation Using Multiple Data Sources: PMUs, SCADA, AMI, and Beyond

**作者**：Gang Cheng, Yuzhang Lin, Ali Abur, Antonio Gómez-Expósito, Wenchuan Wu
**出处**：IEEE Transactions on Smart Grid（已录用未最终编辑作者版，Early Access）
**年份**：2023
**DOI**：10.1109/tsg.2023.3286401
**Zotero key**：44RJP3FJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：22 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题与综述范围
传统状态估计（SE）在输电网依托 SCADA，在配电网因量测稀缺难以普及；PMU、micro-PMU、AMI 与智能电表（SM）、IED、合并单元（MU）及表后资源的接入提升了冗余度与滤波抗差能力，但带来六类挑战 [pdf:p1–p2 Sec. I]：(1) 多类型传感器协同配置；(2) 多上报速率与不同步；(3) 异构量测量导致的方程混用、量级悬殊、平启动奇异与权重病态；(4) 同源 VT 与 CT 及量测时空相关性；(5) 配电网实时量测稀疏；(6) 分布式电源波动、拓扑参数误差及通信异常引发的缺失、延迟、不良与虚假数据 [pdf:p1–p2 Sec. I]。全文综述 246 篇文献，按 Fig. 1 四列体系归类 [pdf:p2–p3 Fig. 1] [pdf:p16–p21]。

### 方法机制（Sec. II–VI）
- **量测体系（Sec. II）**：输网含 RTU 与 SCADA、PMU 与 WAMS、IED、MU；配网含 FTU 与 SCADA、SM 与 AMI、micro-PMU、馈线级传感器（故障电流检测器、含温度漏电监测的 MAS）及表后资源（屋顶光伏、充电站）[pdf:p3–p4 Sec. II-A–B]。另含伪量测（历史曲线、GMM、聚类负荷分配或 ANN、PNN 预测，权小）与虚拟量测（零注入、开关零压降或零潮流及守恒等式，常作等式约束或拉格朗日乘子防病态）[pdf:p4 Sec. II-C–D]。
- **输网静态 SE（TSSE-SSE，Sec. III）**：协同配置含 PMU 与 SCADA 同步规划（IP、GA、BIP、多目标进化）及既有 SCADA 下 PMU 增配（ILP、SDP、LMI-BSDP、二进制 GA，计及单故障与通信限制）[pdf:p5 Sec. III-A]。多速率分 PMU 缓冲（假设检验、漂移阈值或抗振荡 Shewhart 检验定窗长）与估计器切换（非线性 WLS 或 WLAV 与伪 SCADA 线性 SE 切换，可去中心化）[pdf:p5 Sec. III-B]。异构融合（HSE，Fig. 2）分直接融合（直角或首迭代直角坐标防平启动奇异、支路电流约束、Wirtinger 复变量、常增益微扰高斯牛顿）、并行融合（BSC 或 SHGM，先验或大方差伪状态解 PMU 不可观）与双向顺序融合 [pdf:p5–p6 Sec. III-C]。相关性借 VAR、UT 或点估计构稠密协方差（Fig. 3）[pdf:p6–p7 Sec. III-D]。非常规源含分接头、导线温度（直流更敏感）、电热气综合能源（双线性多阶段与分布式）及交直流混联（经典、VSC、LCC 型 HVDC 与 MTDC，含 GMM 与增广 LAV）[pdf:p7–p8 Sec. III-E]。
- **输网动态与预测辅助 SE（Sec. IV）**：DSE 依机电或电磁暂态模型跟踪内部动态，FASE 面向准稳态借历史时序辨识转移，TSE 为单位转移阵简化 FASE [pdf:p8 Sec. IV]。多速率（Fig. 4）分多步状态预测融合（BSC 或 CI 融合，含非整数速率比与双子系统切换）与多步量测预测融合（梯度、ANN、指数移动平均或插值补 SCADA）[pdf:p8–p9 Sec. IV-A]。丢包用伯努利矩阵配 EKF、延迟阈值、西格玛点、RGAN 与低秩矩阵补全 [pdf:p9 Sec. IV-B]；相关性含 CEKF、未知输入 VAR 与参数伪误差相关 TSE [pdf:p9–p10 Sec. IV-C]；非常规源含 IED 准 DSE、MU 采样值变压器与串补线路本地保护 DSE，以及 PMU 频率、天然气、同步机与 PMSG-WT 直流电压 [pdf:p10 Sec. IV-D]。
- **配电网 SE（DSSE，Sec. V）**：以 SSE 为主，少量属 DSE、FASE、稀疏或学习范式 [pdf:p10 Sec. V]。配置含 micro-PMU 与 SM、VMM、IED 联合优化（蒙特卡洛、GA、PSO-KHA、EDA-IPM）、定额配置（序优化、M 最优 MISDP、Fisher D 最优布尔凸规划）及边界注入合并可观岛 [pdf:p10–p11 Sec. V-A]。稀疏量测应对分伪量测（历史曲线、GMM、聚类、负荷分配、SVM、GA-ELM 光伏预测）、稀疏重构（一维二维压缩感知、l1 范数、矩阵补全、张量补全、LASSO 跟踪）与学习法（因子图置信传播、贝叶斯 MMSE、物理感知神经网络及智能逆变器 P2L 主动探测）[pdf:p11–p12 Sec. V-B]。多速率分降采样、慢速填补、状态滤波（序贯与集合卡尔曼滤波、SHGM、深度学习）及估计器切换（线性非线性或 DNN 切 WLAV），并借谐波、时间窗与 Wirtinger 复变量处理异步 [pdf:p12–p13 Sec. V-C]。异常含卡尔曼平滑 EM、SHGM、IR-WLS、MNMR 及基于 KO、MKO、ICP、RDM 的区间估计 ISE [pdf:p13 Sec. V-D]。非常规源含安培量测、低压移相合成量测、光伏变流器及储能 SOC 联合 WLS-IEKF [pdf:p13 Sec. V-E]。
- **计算与数据权衡（Sec. VI）**：DSE 需维护稠密协方差且执行频次高，算力远高于 WLS SSE，常限小系统或去中心化；鲁棒法（如 LAV 线性规划）以耗时换抗差；线性模型免迭代快于非线性；去中心化并行提速但各子区须含电压幅值且边界抗差弱；数据驱动离线训练代价高而在线推理快 [pdf:p13–p14 Sec. VI]。

### 精确边界条件
- **已验证范围**：综述覆盖输配电网多源 SE 文献 246 篇（至 2023 年），涵盖 SSE、DSE、FASE、TSE 与 DSSE [pdf:p2 Fig. 1] [pdf:p16–p21]。
- **显式前置条件与范围限定**：(1) 单一量测源 SE 原则不纳入，除非具多源启示或极新颖量测 [pdf:p3 Sec. I]；(2) 配网三相不平衡解耦（Fortescue 变换）与负荷、变压器接法不展开 [pdf:p10 Sec. V]；(3) 多数多速率方案默认均匀离散步长、整数速率比与精确已知网络模型 [pdf:p14–p15 Sec. VII]；(4) 稀疏法依赖稀疏或低秩假设，学习法依赖海量历史数据与离线训练 [pdf:p11 Sec. V-B]。
- **本文未涵盖或未报告**：纯综述无自建仿真、实测或统一基准对比；作者明言各文献算例、配置、容差与硬件各异，无法作严格横向计算成本定量比较 [pdf:p13 Sec. VI]。Sec. VII 提出 10 项开放缺口：连续时间异步上报、预测转移模型理论不足、未知时变误差统计与不良数据检测、权重跨度与安培量测多解及数值稳定、网络模型辨识、传感通信协同规划、任意量测通用融合理论、智能逆变器与气象融合、跨设施（交通、气热、水、建筑）融合，以及 RMS 相量与 EMT 采样值跨模型融合 [pdf:p14–p16 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（按页图像素核对）
- **并行 BSC**：$\hat{x}^{\mathrm{final}}=W_1\hat{x}^{\mathrm{scada}}+W_2\hat{x}^{\mathrm{pmu}}$ [pdf:p6 Eq. (1)]。
- **块对角协方差（Fig. 3）**：$\hat{R}=\mathrm{diag}(\hat{R}^s,\hat{R}^p)$，合并 UT 或点估计阵 $\hat{R}^s$ 与 VAR 或点估计阵 $\hat{R}^p$ [pdf:p7 Fig. 3]。
- **多步融合**：$\hat{x}_p^{(k_p)}=\alpha_s\hat{x}_{p|s}^{(k_p)}+\alpha_p\hat{x}_{p|p}^{(k_p)}$，$\alpha_s,\alpha_p\in\mathbb{R}^{N\times N}$ 由 BSC 求得 [pdf:p8–p9 Eq. (2)]。
- **双子系统切换 [140]**：子系统 I $x_{k+1}=x_k+w_k$；子系统 II $x_{k+1}=x_k+J^{-1}(u_{k+1}-u_k)+w_k$；量测 $z_k=h(x_k)+v_k$；判据 $\min_\alpha\|h_\alpha(\hat{x}_{k-1})-z_k\|_2,\alpha\in\{I,II\}$（$u_k$ 控制输入，$J$ 潮流雅可比）[pdf:p9 Eq. (3)–(7)]。
- **随机缺失 [28]**：$z=C h(x)+v$，$C=\mathrm{diag}\{\gamma_1,\dots,\gamma_m\}$，$\gamma_i$ 伯努利分布 [pdf:p9 Eq. (8)]。
- **SM 填补 [208]**（周期 $T_p$，$k=j,\dots,j+n-1$）：阶跃 $z_k=z_j$ [pdf:p12 Eq. (9)]；外推 $z_k=z_j+\frac{t_k-t_j}{T_p}(z_j-z_{j-1})$ [pdf:p12 Eq. (10)]；插值 $z_k=z_j+\frac{t_k-t_j}{T_p}(z_{j+1}-z_j)$ [pdf:p12 Eq. (11)]。

### 实验配置与基线
纯综述无自建算例、平台或误差表 [pdf:p13 Sec. VI]。唯一单列概率指标为 [192] 序优化配置目标：`95%` 算例下最大相对误差不超预设阈值 [pdf:p11 Sec. V-A]。

### 核心量化表（原文明示的多源量测参数）
| 量测源 | 层级 | 量测量 | 速率或周期 | 同步性与精度 | 页 |
|---|---|---|---|---|---|
| RTU 与 SCADA | 输 | 电压幅值、有功无功 | `2~5 s` | 非同步；精度未报 | [pdf:p2–p3] |
| PMU 与 WAMS | 输 | 电压、电流相量 | `5–60 scans/s`（最快 `60/s`） | GPS 同步、高精度低延迟 | [pdf:p2–p3] |
| IED | 输配 | 测控、保护交互数据 | 未报 | 同步或非同步；精度未报 | [pdf:p3] [pdf:p10] |
| MU | 输 | VT 与 CT 瞬时采样 | `80/cyc`（50 Hz `4000/s`，60 Hz `4800/s`） | 非始终同步，本地保护 | [pdf:p3–p4] [pdf:p8] |
| FTU 与 SCADA | 配 | 开关、电压电流幅值、功率 | 未单列 | 非同步；精度未报 | [pdf:p4] |
| SM 与 AMI | 配 | 电量、相别、电压电流、功率因数 | 固件 `30 Hz`；常规 `1 次/1–2 天`；试点 `15、30 或 60 min` | 非同步、低精度高延迟 | [pdf:p2] [pdf:p4] |
| Micro-PMU | 配 | 配网相量与波形 | 波形最快 `512/cyc` | 同步；相角 `±0.01°` | [pdf:p4] |
| 表后资源 | 配 | 功率、交直流电参、SOC | 示例 `5 min`（光伏） | 无线或互联网；精度未报 | [pdf:p4] |
| 伪与虚拟量测 | 配为主 | 预测负荷；零注入守恒 | 无传感周期 | 伪权小；虚拟无噪作约束 | [pdf:p4] |

**原稿微差注记（未最终编辑版）**：Sec. III-C-1 误引 PMU 缓冲为 III-A（实为 III-B）[pdf:p5–p6]；p7 左栏两句重复 [pdf:p7]；p9 Eq. (2) 实数集符呈缺字方框 [pdf:p9]；Sec. V-C 导语 `down-reporting` 与标题及 Fig. 1 `Down-Sampling` 略有出入 [pdf:p2] [pdf:p12]；全文无编号表，页眉留稿号占位符 [pdf:p1–p22]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产与章节 | 核心内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、I | TSG 已录用作者版、DOI、挑战 1 | 核版本、作者与引论 |
| [pdf:p2] | Fig. 1、I（2–6） | 9 源、3 SE、11 方法框、6 挑战 | 速查方法簇与引文 |
| [pdf:p3] | I 续、II-A | 综述对比、单源排除、输网传感速率 | 查排除界与输网速率 |
| [pdf:p4] | II-B–D、III | FTU、SM、micro-PMU、表后、伪虚拟 | 查配网参数与分类 |
| [pdf:p5] | III-A–B、III-C | TSSE 配置、PMU 缓冲与切换 | 查输网配置与缓冲 |
| [pdf:p6] | Fig. 2、Eq. (1)、III-C–D | 三类 HSE 框图、Eq. (1)、复变量 | 看 Fig. 2 与 Eq. (1) |
| [pdf:p7] | Fig. 3、III-D–E | 块对角协方差图；分接头、温度、IES、HVDC | 看 Fig. 3 与左栏重复 |
| [pdf:p8] | III-E、IV、Fig. 4、Eq. (2) | DSE、FASE、TSE；多步融合时序与 Eq. (2) | 看 Fig. 4 与 Eq. (2) |
| [pdf:p9] | Eq. (3)–(8)、IV-A–C | 切换模型 Eq. (3)–(7)、丢包 Eq. (8)、RGAN | 核公式与缺字方框 |
| [pdf:p10] | IV-C–D、V、V-A | CEKF、IED、MU 保护；DSSE 排除与配置 | 查 MU 保护与排除界 |
| [pdf:p11] | V-A 续、V-B | 95% 序优化、MISDP；伪量测、稀疏、学习 | 查配网稀疏与学习法 |
| [pdf:p12] | V-B、V-C、Eq. (9)–(11) | 逆变器 P2L；降采样、填补 Eq. (9)–(11) | 核分式原图与微差 |
| [pdf:p13] | V-C–E、VI（1） | EM、MNMR、ISE；安培、合成、光储 SE | 查 ISE 与合成接线 |
| [pdf:p14] | VI（1–5）、VII（1） | 五维度算力数据权衡；方向 1 连续异步 | 查算力对比与无表声明 |
| [pdf:p15] | VII（方向 1–10） | 预测、未知误差、多解、协同、RMS/EMT | 引述十大未来方向 |
| [pdf:p16] | VII（10）、Refs [1]–[42] | RMS/EMT 收尾；基础 SE、SCADA 与综述 | 查收尾与基础引文 |
| [pdf:p17] | Refs [43]–[84] | MU 保护、表后、伪虚拟与输网配置 | 查 Sec. II、III-A–B |
| [pdf:p18] | Refs [85]–[131] | HSE、相关性、综合能源、HVDC、早期 DSE | 查 Sec. III-C–E |
| [pdf:p19] | Refs [132]–[175] | DSE 与 FASE 融合、丢包、IED、滤波 | 查 Sec. IV、V-C |
| [pdf:p20] | Refs [176]–[221] | 稀疏、学习法、配置、填补、复变量、ISE | 查 Sec. V-A–D |
| [pdf:p21] | Refs [222]–[246]、简介（1–2） | ISE、安培合成、光储、误差统计、RMS/EMT | 查 Sec. V-E、VII |
| [pdf:p22] | 作者简介（3–5） | Ali Abur、Antonio Gómez-Expósito、Wenchuan Wu | 核资深作者履历 |
