# An Overview of Artificial Intelligence Applications for Power Electronics

**作者**：Shuai Zhao, Frede Blaabjerg, Huai Wang
**出处**：IEEE Transactions on Power Electronics, Vol. 36, No. 4, pp. 4633–4658 (Article 9200511)
**年份**：2021
**DOI**：10.1109/tpel.2020.3024914
**Zotero key**：6PIINQUZ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：27 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

本文从全生命周期视角综述 AI 在电力电子系统中的应用。作者声称审阅逾 500 篇文献 [pdf:p2]，并基于 IEEE Xplore 统计 1990 年至 2020 年 5 月五种期刊（TPEL、JESTPE、TIE、TII、TIA）共 444 篇论文（附在线补充 Excel），正文引用 174 篇 [pdf:p2–p3] [pdf:p23–p27]。

**三层分类框架** [pdf:p3–p4 Fig. 2]：
- **AI 方法（4 类）**：① 专家系统（布尔逻辑 IF–THEN 规则库，通用性弱）[pdf:p4]；② 模糊逻辑（0–1 隶属度、规则推理与去模糊化；分 Mamdani 型与 TSK 型，后者后件为常数或线性函数，所需模糊集更少、逼近更强）[pdf:p4–p5]；③ 元启发式（面向非凸优化，分单解轨迹法 [禁忌搜索、模拟退火] 与并行群体法 [GA、PSO、ACO、DE、IA]）[pdf:p5–p6]；④ 机器学习（监督学习 [NN、概率图模型、核方法]、无监督学习 [聚类与降维] 与基于 MDP 和 Q-table 试错的强化学习 RL）[pdf:p6–p8]。
- **功能层（4 类）**：优化（元启发式用于静态优化、RL 用于动态决策优化）、分类（模糊逻辑与 ML）、回归（专家系统、模糊逻辑与 ML）、数据结构探索（仅 ML）[pdf:p3–p4] [pdf:p10]。
- **生命周期应用（3 阶段）**：① **设计**：四步迭代（目标构建、约束空间、解探索、评估），AI 充当电热与可靠性代理模型（FFNN、NARX）降耗时，或用元启发式寻优散热器与元件参数 [pdf:p10–p11]；② **控制**：分优化类（PID 整定、遮阴 MPPT、PWM 寻优）与回归及决策类（模糊控制、FFNN、RBFN、FNN、ANFIS、含 $Z^{-1}$ 反馈的 RNN、ENN、RFNN 及 RL），支持离线批量与在线序贯训练，部署受算力限制需高性能 DSP 或 FPGA [pdf:p11–p16]；③ **维护**：对齐 IEEE Std 1856-2017，构建“离线训练—状态监测与健康评估（经参数微调层适配变工况/负载）—管理决策”闭环，覆盖无模型与模型基参数辨识、特征挖掘、异常检测与故障诊断及单体 RUL 预测 [pdf:p16–p21 Sec. V] [pdf:p16 Fig. 14]。

**边界、展望与未报告项**：元启发式无全局最优保证 [pdf:p6]；模糊逻辑与 FNN 依赖专家经验（ANFIS 可自动生成规则）[pdf:p12] [pdf:p14]；常规 NN 与 FNN 仅适静态映射，核方法测试期保留训练子集导致内存高、在线慢 [pdf:p7–p8] [pdf:p14]；故障诊断依赖故障可观测且不同模式特征可分两条前提 [pdf:p19]；多数 RUL 研究假设在位工况与加速老化训练集一致，缺乏不确定度量化与在线自适应迁移 [pdf:p21]。作者提出八大方向：工业动机论证、全生命周期跨阶段交织、数据、特征、决策及机理-数据融合、轻量计算 AI、轻量数据 AI、可解释 AI、面向 GDPR 的联邦学习与开源数据库 [pdf:p22–p23]。作为综述，原文未做统一平台复测，444 篇样本限于五刊且 2020 年截至 5 月，未公开检索式、筛选细则及补充表逐篇字段，各文献精度与耗时未归一化 [pdf:p2–p3] [pdf:p20 Table V]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 设计优化 [pdf:p10 Eq. (1)–(2)]：$\max_x f(x)$ 及 $\max_x w^T f(x)$ 或 $\max_x \mathbf{f}(x)$，受限于 $g(x)\le 0, h(x)=0, x\in[x_l,x_u]$。
- 滑模 FNN 与误差指标 [pdf:p13 Eq. (3)]：$l_k=\prod_{i=1}^{n} w_{ji}^{k}\mu_i^j(x_i)$，$u=f(\sum_{k=1}^{N_y} w_k l_k)$，$\mathrm{MSE}=\frac{1}{T}\sum_{d=1}^{T} e_v^2(d)$。
- 反向传播迭代 [pdf:p15 Eq. (4)]：$w_{k+1}=w_k-\eta_k g_k$（权重 $w_k$、梯度 $g_k$、学习率 $\eta_k$）。
- PV 板动态电路与参数辨识 [pdf:p17 Eq. (5)] [pdf:p18 Eq. (6) Fig. 16]：$i_{C_{\mathrm{sh}}}=I_{\mathrm{ph}}-i_D(v_{\mathrm{sh}})-\frac{v_{\mathrm{sh}}}{R_{\mathrm{sh}}}-\frac{v_{\mathrm{sh}}-v}{R_s}$，$\frac{dv_{\mathrm{sh}}}{dt}=\frac{1}{C_{\mathrm{sh}}}i_{C_{\mathrm{sh}}}$；寻优 $G=\{I_{\mathrm{ph}},I_o,v_{\mathrm{sh}},R_{\mathrm{sh}},C_{\mathrm{sh}},R_s\}$ 最小化 $f_{\mathrm{obj}}(G)=\frac{1}{N_1-N_2+1}\sum_{k=N_1}^{N_2}(i_p[k]-i[k])^2$（分母按原式照录）。
- RUL 定义 [pdf:p21 Eq. (7)]：$l=\inf\{l: D(t+l)\ge w \mid D(t)<w, D_{1:j}\}$（阈值 $w$，置信区间 $(l_{\mathrm{lo}},l_{\mathrm{up}})$）。

**444 篇五刊统计与演进节点** [pdf:p3–p5 Fig. 3–Fig. 4] [pdf:p8–p9 Fig. 5–Fig. 6]：生命周期占比：控制 77.8%、维护 12.4%、设计 9.8%；功能层：回归 58.4%、优化 33.3%、分类 6.6%、数据结构探索 1.7%；AI 方法：ML 45.8%、元启发式 32.0%、模糊逻辑 21.3%、专家系统 0.9%；群体元启发式内 GA 48%、PSO 43%、其他 9% [pdf:p5 Fig. 4]；ML 内监督 91%、RL 5%、无监督 4% [pdf:p8 Fig. 5]。演进节点（提出→首用）：PCA(1930→1995)、NN(1943→1989；RNN 1999、ANFIS 2000、RBFN 2008、RFNN 2010、TDNN 2016、ESN 与 CNN 2019)、k-means(1957→2007)、GA(1960s→1995)、KM(1964→2007；RVM 2013、GPR 2018)、ES(1965→1988)、FL(1965→1990)、RL(1980s→2008)、BN(1985→2008)、PSO(1995→2003) [pdf:p9 Fig. 6]。

**表 2-1：三阶段 AI 需求对比（高 `+++`、中 `++`、低 `+`）** [pdf:p22 Table VI]

| 需求项 | 散热器设计 | 智能控制器 | RUL 预测 |
|---|---|---|---|
| 计算开销、算法速度 | +++、+ | ++、+++ | ++、++ |
| 精度、数据集、可解释性 | ++、+、+ | +++、+、+++ | +++、+++、+++ |

**表 2-2：控制类 AI 对比（优 `+++`、中 `++`、劣 `+`）** [pdf:p16 Table IV]

| 指标 | FL | FFNN | FNN | RNN | RFNN | RL |
|---|---|---|---|---|---|---|
| 逼近、鲁棒 | +、++ | ++、+ | +++、+++ | +++、++ | +++、+++ | +++、+++ |
| 算力负担、数据需求 | +++、++ | +++、+++ | ++、++ | +、+ | +、+ | +、N/A |
| 动态、嵌专家知识 | No、Yes | No、No | No、Yes | Yes、No | Yes、Yes | Yes、No |

注：Table I [pdf:p6] 示群体法（PSO、GA、ACO、DE、IA）支持并行且 PSO、GA、DE 全局收敛 `+++`，轨迹法（禁忌、模拟退火）不支持并行但实现简易与收敛速 `+++`；监督与无监督详表见 Table II–III [pdf:p7–p8]。

**表 2-3：异常检测与故障诊断算法量化对比** [pdf:p20 Table V]

| 文献 | 方法 | 故障数 | 时间 | 准确率 | 原文特点 |
|---|---|---|---|---|---|
| [94] | FFNN | 5 | N/A | >85.0% | 易陷局部解；权敏感 |
| [112] | ESN | 4 | 训 0.0626 s | N/A | 训练全局最优；快 |
| [115] | 1-D CNN | 9 | 测 <0.1 s | 99.70% | 无需特征挖掘 |
| [7] | SVM | 41 | N/A | 94.82% | 特征挖掘要求较低 |
| [127] | RVM | 33 | 测 <0.14 s | >97.30%* | 概率输出；更稀疏快 |
| [117] | BN | 22 | 训 0.172 s | 98.99% | 概率输出；抗噪偏佳 |
| [33] | FL | 12 | 测 <0.017 s | N/A | 测试速度快 |
| [96] | 集成 | 3 | N/A | >97.0% | 精度与鲁棒性更佳 |

\*[127] 正文述特定算例达 100%，Table V 记 `>97.30%` [pdf:p19–p20]。

**其余引述量化**：NARX 热模型 ~109 s（传统 1005 s），误差 $<1\,^\circ\mathrm{C}$ [pdf:p11]；GA 50 kW 散热器体积减 27%、结温降 6% [pdf:p11]；IA-PWM 输出 THD 0.79%（滞环 1.23%、GA 0.99%）[pdf:p11]；ANFIS 2600 h 估超级电容 ESR NRMSE 0.025 [pdf:p17]；MOSFET 以 $\Delta R_{\mathrm{DS(on)}}=0.08\,\Omega$ 判失效并 k-means 分为 11 状态 [pdf:p18]；遗传规划融合 SiC 前兆使 RUL 精度升 35.3%、不确定度降 16.3% [pdf:p18]；FFNN 微网诊断算力降至既有 10% [pdf:p19]；1-D CNN 对 MMC 在 100 ms 内检测与诊断准确率分别为 98.9% 与 99.7% [pdf:p19]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 要点与回查建议 |
|---|---|---|
| [pdf:p1] | 机构仓储封面 | Aalborg Univ. 题录与 CC BY 4.0，仅核元数据 |
| [pdf:p2] | Sec. I；Fig. 1 | 首页元数据与 1990–2020.5 五刊发文柱状图 |
| [pdf:p3] | Sec. I–II | 444 篇口径、综述对比、贡献与四功能定义 |
| [pdf:p4] | Sec. II-A–B；Fig. 2–3 | 三层映射总图与 Sankey 占比图（必看原图） |
| [pdf:p5] | Sec. II-B–C；Fig. 4 | Mamdani 与 TSK、元启发式与 GA、PSO 饼图 |
| [pdf:p6] | Sec. II-C–D1；Table I | 7 种元启发式嵌入表（必看）；监督 NN 引言 |
| [pdf:p7] | Sec. II-D1；Table II | 监督学习 12 变体嵌入大表（必看）；核方法 |
| [pdf:p8] | Sec. II-D2–E；Table III；Fig. 5 | 无监督嵌入表与 ML 占比饼图（必看）；RL |
| [pdf:p9] | Sec. II-E；Fig. 6 | 10 类方法里程碑时间线 A0–J2（必看） |
| [pdf:p10] | Sec. II-E–III-A；Eq. (1)–(2) | 功能-方法总结；四步设计流程与代理模型 |
| [pdf:p11] | Sec. III-A–IV；Fig. 7 | 散热器 9 单元 GA 图案；设计与控制优化 |
| [pdf:p12] | Sec. IV–IV-B1；Fig. 8 | 传统控制局限；风电模糊控制框图与规则表 |
| [pdf:p13] | Sec. IV-B1–B2；Fig. 9–10；Eq. (3) | RBFN 与 Boost 滑模 FNN 框图及连乘与 MSE |
| [pdf:p14] | Sec. IV-B2–B3；Fig. 11–12 | 五层 ANFIS 与含 $Z^{-1}$ 自组织 RFNN 结构 |
| [pdf:p15] | Sec. IV-B4–C；Eq. (4)；Fig. 13 | 反向传播与批量、序贯学习；风电 RL 框图 |
| [pdf:p16] | Sec. IV-D–V；Fig. 14；Table IV | 维护三阶段流程图与控制 AI 嵌入表（必看） |
| [pdf:p17] | Sec. V-A1；Fig. 15；Eq. (5) | 无模型参数辨识三框图与 PV 微分方程 |
| [pdf:p18] | Sec. V-A1–A2；Fig. 16–17；Eq. (6) | PV 等效电路与目标式；MOSFET 退化离散化 |
| [pdf:p19] | Sec. V-B1–B2；Fig. 18 | 整流器 FFNN 残差异常检测与诊断案例 |
| [pdf:p20] | Sec. V-B3–C；Table V；Fig. 19 | 8 类诊断嵌入表（必看）；RUL 失效 PDF 流程 |
| [pdf:p21] | Sec. V-C；Eq. (7)；Fig. 20–21 | RUL 定义、ESN 框图与 IGBT GPR 误差棒 |
| [pdf:p22] | Sec. VI；Table VI | 三阶段五维需求嵌入表（必看）；展望 1–5 |
| [pdf:p23] | Sec. VI–VII；Refs [1]–[19] | 展望 6–8、五条结论与参考文献起始 |
| [pdf:p24–p26] | References [20]–[150] | 参考文献主体（印刷 p.4655–4657） |
| [pdf:p27] | References [151]–[174]；作者简介 | 尾页文献与三位作者简历及照片 |
