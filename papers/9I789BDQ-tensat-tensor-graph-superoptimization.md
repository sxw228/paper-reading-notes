# Equality Saturation for Tensor Graph Superoptimization

**作者**：Yichen Yang, Phitchaya Mangpo Phothilimthana, Yisu Remy Wang, Max Willsey, Sudip Roy, Jacques Pienaar
**出处**：Proceedings of the 4th MLSys Conference (MLSys 2021)
**年份**：2021
**DOI**：未报告
**Zotero key**：9I789BDQ
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
深度学习框架与编译器中的张量图重写在工业界多依赖人工规则与启发式顺序，而已有超级优化器（如 TASO 回溯与后续采样搜索）仍按顺序施加替换 [pdf:p1 Sec. 1]、[pdf:p10 Sec. 7]。顺序替换受 phase-ordering 制约且破坏性覆盖中间表达，仅能探索指数级等价空间的局部 [pdf:p1 Sec. 1]、[pdf:p2 Sec. 2.1]。本文提出 **TENSAT**，将**等价饱和**引入张量图级优化，非破坏性地同时施加全部重写，并针对多输出规则与有环 e-graph 抽取给出两项核心扩展 [pdf:p1–p2 Sec. 1]。

### 方法机制
1. **图与规则表示（Sec. 3）**：沿用并修改 TASO 表示，支持 20 类节点（含 `matmul`/`conv`/`concat_n`/`split`/`split0`/`split1`/`enlarge`/`merge`/`noop` 等）与四类类型（张量 `T`、字符串 `S`、整数 `N`、张量元组 `TT`）；计算图为 DAG，以零开销 `noop` 合并多输出为单根 [pdf:p3–p4 Sec. 3.1, Table 2]。规则以带变量（`?`）的 S-expr 表示，多输出规则为 S-expr 列表（多模式规则） [pdf:p3–p4 Sec. 3.2, Fig. 2]。
2. **探索与多模式扩展（Sec. 4）**：以原图建 e-graph，每轮匹配规则、借 `egg` 的 e-class analysis 按 TASO 方式做静态形状检查并加等价边，直至饱和或达上限 [pdf:p4 Sec. 4]、[pdf:p7 Sec. 6]。Algorithm 1 对多模式源 S-expr 规范化去重以复用单模式匹配，再做笛卡尔积、反规范化并验共享变量同 e-class [pdf:p4–p5 Sec. 4, Algorithm 1]。因多模式规则可致双指数膨胀（$N$ 个共享输入 `matmul` 1 轮达 $\mathcal{O}(N^2)$、2 轮达 $\mathcal{O}(N^4)$），设独立上限 $k_{\text{multi}}$，超出后仅用单模式规则 [pdf:p5 Sec. 4]。
3. **抽取、ILP 与高效环过滤（Sec. 5）**：沿用 TASO 独立算子实测耗时加和代价模型（含融合算子） [pdf:p5 Sec. 5]。因贪心抽取忽视跨输出共享子图，改用 ILP 抽取 [pdf:p5–p6 Sec. 5.1]、[pdf:p9 Sec. 6.5]。合法重写会在 e-graph 成环（Fig. 3），ILP 内置防环约束（Eq. (4)–(5)）在大图严重超时 [pdf:p6 Sec. 5.1–5.2]、[pdf:p10 Table 5]。Algorithm 2 在探索期每轮初预建后代 e-class 表做 $\mathcal{O}(1)$ 预过滤（可靠但不完备），轮末 DFS 找漏网环，将环中最后加入节点入过滤表 $l$ 并在 ILP 固定 $x_i=0$，从而移除 ILP 环约束，后处理最坏复杂度由朴素 $\mathcal{O}(n_m N)$ 降至 $\mathcal{O}(n_c N)$（$n_c\ll n_m$） [pdf:p6–p7 Sec. 5.2, Algorithm 2]。

### 精确边界条件
- **已验证范围**：单卡 NVIDIA Tesla T4、16 核 CPU、60 GB 内存（Google Cloud），复用 TASO 规则与 cuDNN 后端，评 7 个推理图（BERT、ResNeXt-50、NasNet-A、NasRNN、Inception-v3、VGG-19、SqueezeNet） [pdf:p7 Sec. 6.1–6.2]。
- **显式前置条件**：算子耗时独立可加（单算子顺序执行 GPU）；规则语义等价且过静态形状检查；依赖外部给定规则集（复用 TASO 规则） [pdf:p1 Sec. 1]、[pdf:p3 Sec. 2.3]、[pdf:p4 Sec. 4]、[pdf:p5 Sec. 5]。
- **未涵盖或未报告**：仅评推理图（无训练图）；ResNet-50 在 T4 上经 TASO 规则无加速，未入主表 [pdf:p7 Sec. 6.1]；多内核并行非局部代价模型与学习式抽取/选规则留作未来工作 [pdf:p5 Footnote 2]、[pdf:p9 Sec. 6.4]、[pdf:p10 Sec. 7]；原文未报告 batch size、输入维度、规则总数与 ILP 线程数；$k_{\text{multi}}=3$ 时 BERT、NasNet-A、NasRNN、Inception-v3 的 ILP 触发 1 小时超时 [pdf:p9 Fig. 7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **ILP 抽取模型**（$i\in\{0,\dots,N-1\}$ 为 e-node，$m\in\{0,\dots,M-1\}$ 为 e-class，$e_m$ 为类 $m$ 节点集，$h_i$ 为 $i$ 的子 e-class 集，$g(i)$ 为 $i$ 所属类，$m=0$ 为根类，$c_i$ 为节点实测耗时） [pdf:p5–p6 Sec. 5.1]：
  - 目标与基本约束：$\min \sum_i c_i x_i$，s.t. $x_i\in\{0,1\}$ [Eq. (1)]，$\sum_{i\in e_0} x_i = 1$ [Eq. (2)]，$\forall i, \forall m\in h_i,\; x_i \le \sum_{j\in e_m} x_j$ [Eq. (3)] [pdf:p6 Eq. (1)–(3)]。
  - 防环约束（实数变体）：$\forall i, \forall m\in h_i,\; t_{g(i)} - t_m - \epsilon + A(1 - x_i) \ge 0$，$0 \le t_m \le 1$（$\epsilon < 1/M$，$A > 1+\epsilon$） [pdf:p6 Eq. (4)–(5)]；整数变体：$t_m\in\{0,\dots,M-1\}$，$t_{g(i)} - t_m + A(1 - x_i) \ge 1$（$A \ge M$） [pdf:p6 Sec. 5.1]。
  - 完整版 TENSAT：经高效环过滤后移除 Eq. (4)–(5)，改为 $\forall i\in l,\; x_i = 0$ [pdf:p7 Sec. 5.2, Sec. 6.1]。
- **实现与超参**：Rust + `egg` + SCIP（Google OR-tools），cuDNN 测时（每组 5 次取均值/标准误）；$N_{\max}=50000$，$k_{\max}=15$，默认 $k_{\text{multi}}=1$（Inception-v3 另测 2），ILP 超时 3600 s [pdf:p7 Sec. 6–6.2]、[pdf:p8 Fig. 4]。TASO 基线用 artifact 默认 $n=100, \alpha=1.0$（测得 $\alpha=1.05$ 差异 $<0.1\%$，$n=1000$ 增益 $<1\%$ 但耗时 $>11\times$），记录 $T_{\text{total}}$ 与理想停止耗时 $T_{\text{best}}$ [pdf:p7 Sec. 6.1]、[pdf:p8 Sec. 6.3]。

### 核心量化结果

**表 A：端到端优化时间与推理加速比（整合 Table 1、Table 3、Fig. 5）** [pdf:p1 Table 1]、[pdf:p8 Table 3, Fig. 5]

| 模型 | TASO (s) | TENSAT (s) | 探索/抽取 (s) | 相对 $T_{\text{total}}$ 提速 | TASO 加速 (%) | TENSAT 加速 (%) |
|---|---:|---:|---:|---:|---:|---:|
| NasRNN | 177.3 | 0.5 | 0.10 / 0.37 | 379.4x | 45.4 | 68.9 |
| BERT | 13.6 | 1.4 | 0.83 / 0.60 | 9.5x | 8.5 | 9.2 |
| ResNeXt-50 | 25.3 | 0.7 | 0.68 / 0.05 | 34.6x | 5.5 | 8.8 |
| NasNet-A | 1226 | 10.6 | 8.81 / 1.79 | 115.7x | 1.9 | 7.3 |
| SqueezeNet | 16.4 | 0.3 | 0.16 / 0.12 | 59.9x | 6.7 | 24.5 |
| VGG-19 | 8.9 | 0.4 | 0.42 / 0.02 | 20.0x | 8.9 | 8.9 |
| Inception-v3 | 68.6 | 5.1 | 4.38 / 0.75 | 13.4x ($k=2$); 127.4x ($k=1$) | 6.3 | 10.0 |

**表 B：关键消融实验（整合 Table 4、Table 5、Table 6）** [pdf:p9–p10 Table 4–6]

| 模型 | 推理耗时 (ms, $k_{\text{multi}}=1$)<br>Orig / Greedy / ILP | $k_{\text{multi}}$ | ILP 抽取 (s)<br>含环 real / int / 无环 | 环过滤探索 (s)<br>Vanilla / Efficient |
|---|---:|---:|---:|---:|
| BERT | 1.88 / 1.88 / **1.73** | 1 / 2 | 0.96 / 0.98 / **0.16**；>3600 / >3600 / **510.3** | 0.18 / **0.17**；32.9 / **0.89** |
| NasRNN | 1.85 / 1.15 / **1.10** | 1 / 2 | 1116 / 1137 / **0.32**；>3600 / >3600 / **356.7** | 1.30 / **0.08**；2932 / **1.47** |
| NasNet-A | 17.8 / 22.5 / **16.6** | 1 / 2 | 424 / 438 / **1.81**；>3600 / >3600 / **75.1** | 3.76 / **1.27**；>3600 / **8.62** |

- **原稿口径微差注记**：(1) Table 1 与 Table 3 中 Inception-v3 对应 $k_{\text{multi}}=2$（5.1 s、10.0%、快 13.4x），其余 6 模型为 $k_{\text{multi}}=1$；Inception-v3 在 $k_{\text{multi}}=1$ 下加速比低于 TASO、快 127.4x [pdf:p1 Table 1]、[pdf:p8 Fig. 4–5, Table 3]。(2) 摘要/结论称相对 TASO 最高提速 16%、平均快 48x，Sec. 1 称最高快 300x，Sec. 6.3/Fig. 5 报告相对 $T_{\text{total}}$ 快 9.5x–379.4x、相对 $T_{\text{best}}$ 快 1.8x–260x [pdf:p1 Abstract]、[pdf:p2 Sec. 1]、[pdf:p8 Sec. 6.3, Fig. 5]、[pdf:p10 Sec. 8]。(3) Table 3（主实验）与 Table 5/6（消融）在 $k_{\text{multi}}=1$ 下的探索/抽取耗时存在差异（如 BERT 探索 0.83 vs 0.17 s、抽取 0.60 vs 0.16 s），原文未说明原因 [pdf:p8 Table 3]、[pdf:p10 Table 5–6]。(4) Fig. 7 显示 SqueezeNet 因代价模型与真实图耗时偏差，加速比随 $k_{\text{multi}}$ 下降（$k_{\text{multi}}=3$ 仍高于 TASO），其余 5 模型随 $k_{\text{multi}}$ 提升 [pdf:p8–p9 Sec. 6.4, Fig. 7]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节 / 资产 | 展示内容 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. 1, Table 1 | 题名、作者、MLSys 2021 出处、动机与 7 模型主表 | 核对出处或速查 Table 1 |
| [pdf:p2] | Sec. 1 (续), Sec. 2.1–2.3 | 贡献、GitHub 链接、项重写与 e-graph 定义 | 核对 e-graph 定义或代码链接 |
| [pdf:p3] | Fig. 1, Sec. 2.3–3.2 | $(a\times 2)/2$ e-graph 示意；证明反例；图/规则表示 | 直看 e-graph 重写或 `noop` 单根化 |
| [pdf:p4] | Table 2, Fig. 2, Sec. 3.2, 4 | 20 算子签名表（脚注 a–i）；多模式 S-expr 图；形状检查 | 查算子签名、编码与 S-expr 语法 |
| [pdf:p5] | Algorithm 1, Sec. 4–5.1 | 多模式匹配伪代码；双指数膨胀；代价模型与贪心/ILP | 核对 Algorithm 1 或代价假设 |
| [pdf:p6] | Eq. (1)–(5), Fig. 3, Sec. 5.1–5.2 | ILP 目标与防环约束；成环红边示意；环过滤思路 | 核对 ILP 公式或 Fig. 3 成环 |
| [pdf:p7] | Algorithm 2, Sec. 5.2, 6–6.2 | 高效环过滤伪代码与复杂度；Rust/`egg`/SCIP 与超参 | 查 Algorithm 2 与实验配置 |
| [pdf:p8] | Fig. 4–6, Table 3, Sec. 6.2–6.4 | 加速比柱图、对数优化时间、权衡曲线、时间拆解表 | 核对 Inception-v3 $k=1/2$ 与误差棒 |
| [pdf:p9] | Fig. 7, Table 4, Sec. 6.4–6.5 | $k_{\text{multi}}$ 三联曲线；贪心 vs ILP 耗时表 | 查 SqueezeNet 偏差、超时与贪心失效 |
| [pdf:p10] | Table 5–6, Sec. 7, Sec. 8 | 环约束与环过滤消融表；相关工作与结论 | 核对消融倍数与相关工作对比 |
| [pdf:p11] | References (A–P) | 参考文献前半（Bansal 2006–Premtoon 2020） | 溯源 TASO/SCIP/egg 文献 |
| [pdf:p12] | References (R–Z) | 参考文献后半（Rust–Zoph 2018） | 溯源 SPORES/Tate 2009 文献 |
| [pdf:p13] | Appendix A, Fig. 8–9 | BERT `matmul` 合并（Fig. 8）；NasNet-A/Inception `conv` 合并（Fig. 9） | 查看多模式合并重写子图 |
| [pdf:p14] | Appendix A, Fig. 10–11 | NasNet-A 四卷积合两卷积（Fig. 10）；NasRNN 双 `matmul` 求和合并（Fig. 11，图注末句称共享共同输入，图示为不同输入 `x`/`y`） | 核对权重预拼接及 Fig. 11 笔误 |
