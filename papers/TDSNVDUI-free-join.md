# Free Join: Unifying Worst-Case Optimal and Traditional Joins

**作者**：Yisu Remy Wang, Max Willsey, Dan Suciu
**出处**：arXiv:2301.10841v2 [cs.DB]（预印本，2023-01-27；对应 ACM DOI 10.1145/3589295）
**年份**：2023
**DOI**：10.1145/3589295
**Zotero key**：TDSNVDUI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
最坏情况最优连接（WCOJ，以 Generic Join 为代表）在环状查询上渐近更优，但在常见无环查询上常慢于高度优化的传统二元哈希连接（Binary Join） `[pdf:p1 Sec. 1]`。Umbra、EmptyHeaded、Graphflow 等混合系统仅对环状子查询用 WCOJ、其余回退二元连接，导致优化器与执行基础设施重复且复杂 `[pdf:p1 Sec. 1]`。此外，Generic Join 需为每张表（含最大左表）全量建哈希 trie，且逐值嵌套循环局部性差 `[pdf:p2 Sec. 1]` `[pdf:p8–p9 Sec. 4.2–4.3]`。本文提出 **Free Join**，以统一数据结构、计划与执行框架覆盖二元连接到 Generic Join 的整个设计空间 `[pdf:p1–p2 Sec. 1]`。

### 方法机制
1. **GHT（Generalized Hash Trie）**：内部节点为元组键到子节点的哈希映射，叶节点为元组向量 `[pdf:p4 Def. 3.1]`。键宽为 1 且叶为空向量时退化为 Generic Join 哈希 trie；两层结构对应二元连接哈希表，统一提供 `new`/`iter`/`get` 接口 `[pdf:p4 Fig. 5]` `[pdf:p4–p5 Sec. 3.1]`。
2. **Free Join 计划与执行**：计划为节点列表 $[\phi_1, \dots, \phi_m]$，各节点的子原子（subatom）划分每个关系原子；有效计划要求同节点无重复关系，且存在覆盖子原子（cover）包含全部新变量 `[pdf:p5 Def. 3.4–3.7]`。构建阶段若末子原子为 cover 则省去末层空向量；连接阶段迭代 cover 并探查同节点其余 trie 后递归 `[pdf:p6 Sec. 3.3]` `[pdf:p6 Fig. 7]`。
3. **计划转换与保守因式分解**：复用 DuckDB 代价优化器输出的二元计划，浓密树（bushy）拆解为若干左深计划（右子连接先行物化） `[pdf:p3 Sec. 2.2]` `[pdf:p7 Sec. 4.1]`；经 `binary2fj` 转等价 Free Join 计划，再由 `factor` 逆序将变量已可用且无关系冲突的探查前移至前驱节点，仅当前序探查均已前移时才继续前移，保持原优化器探查序 `[pdf:p7–p8 Sec. 4.1]` `[pdf:p7 Fig. 9–10]`。
4. **COLT（Column-Oriented Lazy Trie）**：基于内存列存，叶节点仅存基表偏移向量 `Vec<u64>` `[pdf:p8 Def. 4.2]` `[pdf:p8 Fig. 11–12]`。仅在 `get` 或对非模式后缀调用 `iter` 时由 `force()` 展开当前层哈希映射；无 `get` 的最左表直接迭代基表，消除左表建索引与剪枝子树开销 `[pdf:p8–p9 Sec. 4.2]`。
5. **向量化、动态 Cover 与输出因式分解**：`iter_batch(batch_size)` 批量取元组并分 trie 批量探查、剔除失败项后再递归以提升局部性 `[pdf:p9 Sec. 4.3]` `[pdf:p9 Fig. 13]`；运行时选键数最少 cover（未展开 COLT 用向量长估计）以匹配 Generic Join 最优性，并支持大输出因式分解压缩 `[pdf:p9 Sec. 4.4]` `[pdf:p12 Sec. 5.2]`。

### 精确边界条件
- **已验证范围**：单线程纯内存（Apple M1、16 GB RAM）独立 Rust 库；包语义全合取查询（含下推基表选择及连接后投影/聚合）；实测 JOB 108 条非空无环查询（IMDB）与 LSQB 前 5 条（环状 q2/q3、无环 q1/q4/q5，SF 0.1/0.3/1/3） `[pdf:p2 Sec. 2.1]` `[pdf:p9–p10 Sec. 5.1–5.2]`。
- **显式前置条件**：仅限哈希连接；无自连接（重命名消除）、无空值（null）、选择已下推；依赖外部优化器（DuckDB）给初始二元计划；浓密树右子树须先物化 `[pdf:p1–p3 Sec. 1–2.2]` `[pdf:p10 Sec. 5.1]`。
- **本文未涵盖或未报告**：不支持反连接与外连接（排除 LSQB 后 4 条） `[pdf:p10 Sec. 5.1]`；不支持磁盘外存（随机偏移低效） `[pdf:p12 Sec. 6]`；无统一代价优化器且未利用外键索引 `[pdf:p12 Sec. 6]`；未测多线程并行；单查询精确毫秒、内存峰值与计划转换耗时未列总表 `[pdf:p10–p12 Sec. 5]`。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与形式化定义
- **全合取查询** `[pdf:p2 Eq. (1)]`：$Q(\mathbf{x}) \text{ :- } R_1(\mathbf{x}_1), \dots, R_m(\mathbf{x}_m)$；超图 $\alpha$-无环即无环查询 `[pdf:p2–p3 Sec. 2.1]`。
- **可用变量与有效计划** `[pdf:p5 Def. 3.5]` `[pdf:p5 Def. 3.7]`：$avs(\phi_k) = \bigcup_{j < k} vs(\phi_j)$；每节点 $\phi_k$ 无重复关系且存在 cover 包含 $vs(\phi_k) - avs(\phi_k)$。
- **三叶草查询 $Q_\clubsuit$ 三类计划** `[pdf:p4 Fig. 3]` `[pdf:p5 Eq. (2)]` `[pdf:p5 Eq. (3)]` `[pdf:p7 Sec. 4.1]`：左深对应 `[[R(x,a),S(x)], [S(b),T(x)], [T(c)]]`（倾斜实例耗时 $O(n^2)$）；因式分解优化 `[[R(x,a),S(x),T(x)], [S(b)], [T(c)]]`（免建 $R$ 哈希表且降至 $O(n)$）；Generic Join 对应 `[[R(x),S(x),T(x)], [R(a)], [S(b)], [T(c)]]`。
- **动态 Cover 与 AGM 界**：`covers(plan[0]).min_by(|t| t.keys().len)` `[pdf:p9 Sec. 4.4]`；三角形查询 $Q_\triangle$ 的 AGM 界为 $\sqrt{|R|\cdot|S|\cdot|T|}$（等规模 $n$ 时 $n^{3/2}$，二元连接可达 $\Omega(n^2)$），不含 trie 建表预处理 `[pdf:p4 Sec. 2.4]`。

### 实验配置
MacBook Air（Apple M1，16 GB RAM），单线程纯内存；基线为默认配置 DuckDB 二元哈希连接、自研 Rust Generic Join（Free Join 全量建 trie + 关闭向量化，偏序扩全序）及 LSQB 额外对比的 Kùzu `[pdf:p9–p10 Sec. 5.1]`。所有系统共享 DuckDB 优化计划；JOB 113 条去 5 条空结果余 108 条（JOB 仓库 Issue #11）；LSQB 测 q1–q5、SF 0.1/0.3/1/3（更大规模 OOM）；计时不含选择与聚合（平均 <1%）；差计划通过篡改 DuckDB 基数估计恒返 1 生成 `[pdf:p10 Sec. 5.1–5.2]`。

### 核心量化结果汇总表

| 实验维度 | 对比对象 / 配置 | 基准与范围 | 原文报告核心定量指标 | 证据定位 |
|---|---|---|---|---|
| 无环性能 | Free Join vs. DuckDB | JOB（108 条） | 几何平均 **2.94x**；最大 **19.36x**；最小 **0.85x**（慢 17%，均为大物化浓密计划） | `[pdf:p10 Sec. 5.2]` `[pdf:p11 Fig. 14]` |
| 无环性能 | Free Join vs. Generic Join | JOB（108 条） | 几何平均 **9.61x**；最大 **31.6x**；最小 **2.63x** | `[pdf:p10 Sec. 5.2]` `[pdf:p11 Fig. 14]` |
| 单查询剖析 | DuckDB / GJ / Free Join | JOB Q13a（中间结果 >1 亿元组） | DuckDB **>10 s**；Generic Join **7 s**；Free Join **略高于 1 s** | `[pdf:p10 Sec. 5.2]` |
| 环状性能 | Free Join vs. DuckDB / GJ | LSQB q2、q3（SF 0.1–3） | 相对二元最高 **15.45x**（q3）；相对 GJ 最高 **4.08x**（q2）；q2 无倾斜大规模略慢于二元 | `[pdf:p10 Sec. 5.2]` `[pdf:p11 Fig. 16]` |
| 无环性能 | Free Join vs. DuckDB / GJ | LSQB q1、q4、q5（SF 0.1–3） | 相对二元最高 **13.07x**（q4）；相对 GJ 最高 **3.25x**（q5）；输出因式分解显著加速 q1 | `[pdf:p10 Sec. 5.2]` `[pdf:p11 Fig. 16]` `[pdf:p11 Fig. 19]` `[pdf:p12 Sec. 5.2]` |
| 超时/失败 | Kùzu / DuckDB | LSQB（10 min 阈值） | Kùzu SF 3 加载报错、q1 SF 1 超 10 min 且全项慢于自研 GJ；DuckDB q3 SF 3 超 10 min | `[pdf:p10 Sec. 5.2]` |
| COLT 消融 | COLT vs. SLT / simple trie | JOB（batch = 1000） | 相对 SLT 几何平均 **1.91x**（最大 **11.01x**）；相对 simple trie **8.47x**（最大 **26.29x**） | `[pdf:p11 Fig. 17]` `[pdf:p12 Sec. 5.3]` |
| 向量化消融 | batch 1000 vs. batch 1 | JOB（含 batch 10/100/1000） | batch 1000 几何平均 **2.12x**、最大 **5.33x**；三档差异小（短查询小批优、长查询大批优） | `[pdf:p11 Fig. 18]` `[pdf:p12 Sec. 5.3]` |
| 计划鲁棒性 | 默认基数 vs. 恒返 1 | JOB 三系统 | 相对快慢排序不变（FJ > Binary > GJ）；FJ 与 DuckDB 退化幅度相近（浓密物化所致），GJ 退化最小但基线最慢 | `[pdf:p11 Fig. 15]` `[pdf:p11 Fig. 20]` `[pdf:p12 Sec. 5.4]` |

### 原稿口径与文本层注记
源 PDF 为 `arXiv:2301.10841v2` 预印本（无正式期刊页眉），Zotero 绑定后续 ACM DOI `10.1145/3589295` `[pdf:p1]`；文本层将 p3 连接符 `⋈` 抽为 `Z`、`⋂` 抽为 `Ñ`、p5 `⋃` 抽为 `Ø`，页图均正确 `[pdf:p3]` `[pdf:p5]`；原稿微差含 Fig. 7 第 8 行 `iter_r.get(t)`（实指 `tries[0].get(t)`） `[pdf:p6 Fig. 7]`、p5/p8 混用 $\phi_k/\Phi_k$ 及 Fig. 20 轴标签 `caridinality` `[pdf:p11 Fig. 20]`。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 页面展示内容摘要 | 建议直看源 PDF 页的场景 |
|---|---|---|---|
| `[pdf:p1]` | 摘要、Sec. 1、Fig. 1 | 题名、作者、arXiv v2 预印本标识；Fig. 1 按属性数与关系数绘制连接算法设计空间 | 核实预印本版本与设计空间图 Fig. 1 |
| `[pdf:p2]` | Sec. 1（续）、Sec. 2.1、Eq. (1) | COLT/向量化动机、贡献与加速摘要；全合取查询 Eq. (1) 及 $Q_\triangle$ 示例 | 核查摘要声称与满合取查询前提 |
| `[pdf:p3]` | Sec. 2.2–2.3、Fig. 2(a)(b) | Fig. 2 并列对比 $Q_\triangle$ 上二元连接与 Generic Join 伪代码；浓密树拆解与 trie 求交 | 核对 `⋈` 原式及两范式循环差异 |
| `[pdf:p4]` | Sec. 2.4、Sec. 3.1、Def. 3.1、Fig. 3–5 | $Q_\triangle$ AGM 界；Fig. 3–4 定义并可视化倾斜三叶草实例 $Q_\clubsuit$；Fig. 5 GHT 接口 | 理解 $Q_\clubsuit$ 倾斜结构与 GHT 接口 |
| `[pdf:p5]` | Sec. 3.1–3.2、Fig. 6、Def. 3.4–3.7、Eq. (2)–(3) | Fig. 6 图示哈希 trie 与哈希表型 GHT；subatom、Free Join 计划与 cover 形式定义 | 核对 GHT 结构图与有效计划约束 |
| `[pdf:p6]` | Sec. 3.3–3.4、Fig. 7 | Fig. 7 Free Join 递归伪代码与构建阶段叶向量优化；静态 vs 动态 cover 讨论 | 核对主循环伪代码与 `iter_r` 笔误 |
| `[pdf:p7]` | Sec. 4.1、Fig. 8–10 | Fig. 8 对比三种 Free Join 执行代码；Fig. 9 `binary2fj`；Fig. 10 `factor` 算法 | 核查计划转换与保守因式分解逻辑 |
| `[pdf:p8]` | Sec. 4.2、Def. 4.2、Fig. 11–12 | Fig. 11 非平衡 COLT 偏移结构；Fig. 12 COLT 结构体与 `force()` 延迟展开实现 | 核对 COLT 延迟展开触发与偏移结构 |
| `[pdf:p9]` | Sec. 4.3–4.4、Fig. 13、Sec. 5 | Fig. 13 批量探查向量化伪代码；动态 cover 选择、输出因式分解与左表选择分歧 | 核对向量化循环与动态 cover 逻辑 |
| `[pdf:p10]` | Sec. 5.1–5.2 | 实验环境、JOB/LSQB 筛选与基数劫持；端到端倍速、Q13a 与 q2 无倾斜剖析 | 核对主实验数字、超时与排除项 |
| `[pdf:p11]` | Fig. 14–20 | 全部 7 组对数坐标实验图（JOB、差基数、LSQB、COLT/向量化消融、因式输出、好坏计划） | 目视核验散点/曲线分布与离群点 |
| `[pdf:p12]` | Sec. 5.3–5.4、Sec. 6 | 消融精确倍速与劣质计划剖析；纯内存、两阶段优化、无索引三大局限与开放问题 | 核对消融数据、边界与未来工作 |
| `[pdf:p13]` | References | 参考文献 `[1]`–`[28]` 完整书目 | 追溯 WCOJ、DuckDB、JOB、LSQB 引文 |
