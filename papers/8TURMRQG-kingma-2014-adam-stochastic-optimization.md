# Adam: A Method for Stochastic Optimization

**作者**：Diederik P. Kingma, Jimmy Lei Ba
**出处**：International Conference on Learning Representations (ICLR) 2015（arXiv:1412.6980v9，2017-01-30 修订版）
**年份**：2015
**DOI**：10.48550/arxiv.1412.6980
**Zotero key**：8TURMRQG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向高维可微随机标量目标 E[f(θ)]（小批量或 dropout 噪声），提出一阶自适应矩估计法 Adam，结合 AdaGrad 稀疏梯度与 RMSProp 非平稳目标优势，低内存且对梯度对角缩放不变 [pdf:p1 Abstract, Sec. 1]、[pdf:p2 Sec. 2]。
- **矩估计与步长界**：对逐元素梯度及平方梯度维护零初始化滑动平均 m_t, v_t，除 (1−β₁^t) 与 (1−β₂^t) 消向零偏置得 m̂_t, v̂_t 后更新参数，另给合并偏置的高效顺序 [pdf:p2 Alg. 1, Sec. 2]、[pdf:p3 Sec. 3]。ε=0 时有效步长 Δ_t=α·m̂_t/√v̂_t 具两段上界：极端稀疏（仅当前步非零）且 (1−β₁)>√(1−β₂) 时 |Δ_t|≤α(1−β₁)/√(1−β₂)，其余 |Δ_t|≤α；常规 |Δ_t|⪅α（信任域），信噪比 m̂_t/√v̂_t 近最优点趋零自动退火，且对正标量梯度缩放不变 [pdf:p2–p3 Sec. 2.1]。
- **算法联系与扩展**：较动量 RMSProp，Adam 直接平均一、二阶矩并含偏置修正，防 β₂→1 初期发散；β₁=0、(1−β₂)→0⁺ 且 α_t=αt⁻¹/² 时带修正的 Adam 退化为 AdaGrad（去修正不成立）；v̂_t 近似对角 Fisher 矩阵 [pdf:p5 Sec. 5]。扩展：(1) **AdaMax** 将 L₂ 推至 L∞，免二阶修正，步长界 |Δ_t|≤α [pdf:p8–p9 Sec. 7.1, Alg. 2]；(2) **Temporal Averaging** 追加参数滑动平均 θ̄_t=β₂θ̄_{t-1}+(1−β₂)θ_t 及修正 θ̂_t=θ̄_t/(1−β₂^t) [pdf:p9 Sec. 7.2]。
- **理论与实验边界**：收敛分析基于在线凸优化框架，原文明确声明**不适用于非凸目标** [pdf:p4 Sec. 4]、[pdf:p6 Sec. 6.2]。Thm. 4.1 需凸函数、有界梯度（G, G∞）与直径（D, D∞）、β₁²/√β₂<1、α_t=α/√t 及 β_{1,t}=β₁λ^{t-1} [pdf:p4 Thm. 4.1]；实际 Alg. 1 与非凸实验均取常值 β₁，仅逻辑回归用 α_t=α/√t [pdf:p2 Alg. 1]、[pdf:p5–p8 Sec. 6]。实证仅评**训练代价/损失**，未报测试泛化 [pdf:p5–p8 Fig. 1–4]。CIFAR-10 CNN 中 v̂_t 数轮后趋零由 ε 主导，加速主因一阶矩降方差，较 SGDNesterov 仅边际提升 [pdf:p7 Sec. 6.3]。
- **未报告项与印刷核对**：AdaMax 与 Temporal Averaging 无实验 [pdf:p8–p9 Sec. 7]；网格范围与最优超参、L2 系数、除 IMDB 50% 外 dropout 率、VAE 数据集与批大小、硬件与绝对耗时均未报告（致谢提 SURF，Fig. 2(b) 为归一化耗时）[pdf:p5–p10 Sec. 6, 9]。原文三处印刷差异：p3 Eq. (4) 下文写“β₁”与“small value of β₂” [pdf:p3 Sec. 3]；Lem. 10.4 声明缺 G∞ 且分母 (1−γ)，末行含 G∞ 与 (1−γ)² [pdf:p13 Lem. 10.4]；Thm. 4.1/10.5 末项分母为 2α(1−β₁)(1−λ)²，p15 末行印为 2αβ₁(1−λ)² [pdf:p4 Thm. 4.1]、[pdf:p14–p15 Thm. 10.5]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式与默认超参数

- **Adam（Alg. 1）**：m_t=β₁m_{t-1}+(1−β₁)g_t，v_t=β₂v_{t-1}+(1−β₂)g_t²，m̂_t=m_t/(1−β₁^t)，v̂_t=v_t/(1−β₂^t)，θ_t=θ_{t-1}−α·m̂_t/(√v̂_t+ε)；m₀=v₀=0，默认 α=0.001, β₁=0.9, β₂=0.999, ε=10⁻⁸；等价式 α_t=α√(1−β₂^t)/(1−β₁^t) [pdf:p2 Alg. 1, Sec. 2]。
- **偏置修正**：v_t=(1−β₂)∑_{i=1}^t β₂^{t-i}g_i²，E[v_t]=E[g_t²](1−β₂^t)+ζ（平稳时 ζ=0）[pdf:p3 Eq. (1)–(4)]。
- **在线凸遗憾界**：R(T)=∑_{t=1}^T[f_t(θ_t)−f_t(θ*)] ≤ [D²/(2α(1−β₁))]∑_{i=1}^d√(Tv̂_{T,i}) + [α(1+β₁)G∞/((1−β₁)√(1−β₂)(1−γ)²)]∑_{i=1}^d‖g_{1:T,i}‖₂ + ∑_{i=1}^d[D∞²G∞√(1−β₂)/(2α(1−β₁)(1−λ)²)]，γ=β₁²/√β₂<1，λ 典型 1−10⁻⁸；推论 R(T)/T=O(1/√T)，稀疏特征达 O(log d·√T) [pdf:p4 Eq. (5), Thm. 4.1, Cor. 4.2]。
- **AdaMax（Alg. 2）**：u_t=max(β₂u_{t-1}, |g_t|)，u₀=0，θ_t=θ_{t-1}−[α/(1−β₁^t)]·m_t/u_t；默认 α=0.002, β₁=0.9, β₂=0.999，|Δ_t|≤α [pdf:p8–p9 Eq. (6)–(12), Alg. 2]。

### 2.2 实验配置与实证汇总（全文无数值表，均由 Fig. 1–4 曲线及正文报告）

所有对比同初始化、密集网格搜索取最优超参 [pdf:p5 Sec. 6]。

| 任务与数据配置 | 基线与正则 | 指标与图轴范围 | 核心结果与页码 |
|---|---|---|---|
| 逻辑回归（凸）：MNIST 784 维，batch=128，α_t=α/√t | AdaGrad、SGDNesterov；L2 | 训练 NLL；0–45 epochs，0.2–0.7 | Adam 与 SGDNesterov 相近，快于 AdaGrad [pdf:p5–p6 Fig. 1 左] |
| BoW 逻辑回归：IMDB 10,000 词，批大小未报，α_t=α/√t | AdaGrad、RMSProp、SGDNesterov；50% dropout | 训练 NLL；0–160 epochs，0.20–0.50（图仅绘 +dropout） | Adam 与 AdaGrad 相近，远优于 SGDNesterov [pdf:p5–p6 Fig. 1 右] |
| MLP（MNIST 2×1000 ReLU, batch=128）：(b) 确定性交叉熵+L2；(a) dropout | (b) SFO；(a) AdaGrad、RMSProp、SGDNesterov、AdaDelta | 训练代价对数轴：(b) 10⁻⁶–10¹（0–25 epochs 与 0–100 walltime）；(a) 10⁻²–10⁻¹（0–200 epochs） | (b) Adam 轮数与耗时均快，SFO 单步慢 5–10×、内存线性增且加 dropout 发散；(a) Adam 最低 [pdf:p6–p7 Fig. 2] |
| ConvNet：CIFAR-10 白化，c64-c64-c128（5×5 卷+3×3 s=2 池化）+1000 ReLU，batch=128 | AdaGrad、SGDNesterov（无/有输入与 FC dropout） | 训练代价：左 0–3 epochs（0.5–3.0），右 0–45 epochs（10⁻⁴–10²） | 前 3 轮 Adam/AdaGrad 快；45 轮 Adam/SGD 远快于 AdaGrad，较 SGD 仅边际提升但免分层调参 [pdf:p6–p7 Fig. 3] |
| 偏置修正（VAE）：500 softplus + 50 维潜变量（数据与批大小未报） | 有修正（红）vs 无修正/RMSProp（绿）；β₁∈{0,0.9}，β₂∈{0.99,0.999,0.9999} | 10/100 epochs Loss（100–140）vs log₁₀(α)∈[−5,−1]（2×3×2 网格） | β₂→1 无修正不稳/超界（10 epochs 尤甚）；有修正配大 β₂ 最优，全设定下不劣于 RMSProp [pdf:p8 Fig. 4] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与定位 | 内容与直看场景 |
|---|---|
| [pdf:p1 Sec. 1] | 标题、作者/单位、ICLR 2015 与 arXiv v9（2017-01-30）、共一脚注、动机 |
| [pdf:p2 Alg. 1] | Adam 伪代码与默认参数、等价重排式、步长界起点；核对 m̂_t, v̂_t, ε̂ 原符号 |
| [pdf:p3 Sec. 3] | 信任域/SNR 退火、缩放不变性、Eq. (1)–(4) 偏置修正推导与笔误 |
| [pdf:p4 Thm. 4.1] | 遗憾 Eq. (5)、Thm. 4.1 上界、稀疏界与 Cor. 4.2 |
| [pdf:p5 Sec. 5] | 与 SFO/NGD/RMSProp/AdaGrad 联系及退化推导、实验总设与逻辑回归 |
| [pdf:p6 Fig. 1] | Fig. 1（MNIST 与 IMDB+dropout 逻辑回归）、MLP/CNN 配置与 SFO 耗时 |
| [pdf:p7 Fig. 2–3] | Fig. 2 MLP（含文本层缺失坐标的 vs SFO 双图）、Fig. 3 CNN、v̂_t 趋零；**必看**核对 Fig. 2(b) 对数轴与 Fig. 3 |
| [pdf:p8 Fig. 4] | Fig. 4 VAE 2×3×2 扫描图（文本层缺失刻度）、L_p 推广 Eq. (6)–(7)；**必看**核对曲线失界 |
| [pdf:p9 Alg. 2] | AdaMax 伪代码与默认参数、Eq. (8)–(12) 推导、Temporal Averaging |
| [pdf:p10–p11 Refs] | 结论、致谢（DeepMind、SURF、AdaMax 勘误）与 23 条文献 |
| [pdf:p12–p15 App. 10.1] | 附录证明：p12 Def. 10.1/Lem. 10.2–10.3；p13 Lem. 10.4（**直看**系数差异）；p14 Thm. 10.5 展开与 Young 不等式；p15 末项化简（**直看**分母 2αβ₁(1−λ)² 差异） |
