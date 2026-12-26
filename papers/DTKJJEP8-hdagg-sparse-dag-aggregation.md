# HDagg: Hybrid Aggregation of Loop-carried Dependence Iterations in Sparse Matrix Computations

**作者**：Behrooz Zarebavani, Kazem Cheshmi, Bangtian Liu, Michelle Mills Strout, Maryam Mehri Dehnavi
**出处**：2022 IEEE International Parallel and Distributed Processing Symposium (IPDPS)（源 PDF 无会议页眉与版权脚标，属作者版排版，出处据 DOI 核实）
**年份**：2022
**DOI**：10.1109/ipdps53621.2022.00121
**Zotero key**：DTKJJEP8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多核 CPU 上带循环携带依赖的稀疏矩阵计算（SpTRSV、SpIC0、SpILU0）需在数据局部性、负载均衡与同步开销间权衡 [pdf:p1]。现有方法在**非树结构**依赖图（DAG）上各有短板：DAGP 最小化边割但限制平均并行度，负载不均；Wavefront 逐层全局路障同步开销大且难利用跨波前复用；SpMP 用点对点同步重叠执行改善均衡，但按波前序执行局部性差；LBC 面向树状依赖图，处理非树 DAG 需弦化加边转树，反而损并行度 [pdf:p1–p3]。

### 方法机制
论文提出混合 DAG 聚合算法 **HDagg**（Hybrid DAG Aggregation），基于 C++ 与 OpenMP 的检查器-执行器（inspector-executor）框架实现；为降低开销，检查器直接复用 CSR 输入矩阵隐式表示 DAG，不显式构图 [pdf:p3]。静态划分分两步执行（Algorithm 1）[pdf:p4–p6]：
1. **Step 1：高密度连通顶点聚合（Aggregating Densely Connected Vertices）**：先采用两跳传递边约简近似（若存在 $i \to j$ 与 $j \to f$ 则删除传递边 $i \to f$）由原始 DAG $G$ 得到约简图 $G'$；再以 $G'$ 的全部汇点（sink）初始化队列 $\mathcal{T}$ 并执行改进 BFS：对当前集合中顶点 $v$ 的全部父节点 $A$，若 $\{v\} \cup A$ 构成树（即 $A$ 中每个顶点仅有一条出边），则将 $A$ 并入同一子树强制同核顺序执行以利用数据复用；否则将 $A$ 中未访问节点作为新汇点入队，最终生成树聚合图 $G''$ [pdf:p4–p5]。
2. **Step 2：保负载均衡的波前粗化（Load-balance Preserving Wavefront Coarsening, LBP）**：先计算 $G''$ 的初始波前列表 $W$（共 $l$ 层），随后从首波前起迭代尝试合并连续波前 $W[\text{cut}:i]$；对候选合并区间用 Shiloach-Vishkin 变体算法求连通分量（CCs），并采用首次适应（first-fit）装箱策略将 CCs 分配至至多 $p$ 个箱（箱内顶点按 ID 升序排列以提升空间局部性）；利用静态均衡指标**潜在增益代理（Potential Gain Proxy, PGP）**与阈值 $\epsilon$ 判定是否切分波前；若最终整体调度的累积不均衡度超出阈值，则关闭装箱（`DisableBinPack`）转为细粒度任务，交由运行时调度器动态均衡 [pdf:p4–p6]。

### 精确边界条件
- **已验证范围**：3 个 CSR 稀疏核（SpTRSV、SpIC0、SpILU0）；34 个 SuiteSparse 对称正定（SPD）矩阵（非零元 $51 \times 10^3$ 至 $59 \times 10^6$）；Intel Xeon Gold 6248（20 核）与 AMD EPYC 7742（64 核），GCC 8.3.0 `-O3`、`close` 线程绑定、10 次中位数 [pdf:p7]。
- **显式前置条件**：矩阵限定为 SPD（保证 SpIC0 数值稳定），且全部先经 Metis 重排；核数 $p$ 为物理核数；静态检查器假设稀疏模式在迭代求解器中复用或单次加速足以覆盖检查开销 [pdf:p3] [pdf:p7] [pdf:p10]。
- **本文未涵盖或未报告**：未测非 SPD/一般非对称矩阵；未报告阈值 $\epsilon$ 取值及敏感性；未单列 34 个矩阵的维度/非零元/并行度明细表；未涉 GPU 或分布式架构；MKL 因不支持并行 SpIC0/SpILU0，仅对比 SpTRSV [pdf:p7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与理论复杂度
- **潜在增益代理（PGP）**（Eq. 1，衡量静态负载均衡，取值范围 $[0, 1 - 1/p]$，0 表示完全均衡）[pdf:p6]：
  $$\text{PGP} = 1 - \frac{\bar{\mathcal{B}}}{\max_{1 \le i \le p}(B_i)}, \quad B_i = \sum_{j \in I_i} C_j$$
  其中 $I_i$ 为分配给核 $i$ 的顶点集合，$C_j$ 为顶点 $j$ 的代价（检查阶段取触及非零元数，实测 PG 分析阶段取 PAPI 测得的每核周期数）[pdf:p4] [pdf:p6] [pdf:p8]。在 SpTRSV 数据集上，PGP 与实测 PG 呈线性相关，$R^2 = 0.83$ [pdf:p6]。
- **检查开销摊销所需执行次数（NRE）**（Eq. 2）[pdf:p10]：
  $$\text{NRE} = \frac{\text{inspector\_time}}{\text{sequential\_time} - \text{parallel\_time}}$$
- **检查器理论复杂度** [pdf:p6–p7]：
  - 两跳传递边约简：$O(|E| \cdot E[D] + |V| \cdot \text{Var}[D])$（$D$ 为每行平均非零元数）；
  - Step 1 顶点聚合与改进 BFS：$O(|E| + |V|)$；
  - Step 2 连通分量检测（最多调用 $l$ 次）：单核 $O(l \cdot |E| \cdot \log(|V|))$，充足并行核下收敛至 $O(l \cdot \log(|V|))$。

### 实验平台与对比基线配置
- **硬件与编译**：Intel Xeon Gold 6248（2.50 GHz，20 核，28 MB LLC，所有机理与归因分析均在该平台完成）；AMD EPYC 7742（2.25 GHz，64 核，256 MB LLC）；GCC 8.3.0 `-O3`，OpenMP `close` 线程绑定，10 次中位数 [pdf:p7]。
- **基线设置**：MKL 2020.4.304（启用检查器，`expected_call = 1000`，仅测 SpTRSV）；DAGP 调优分区数后取最优加速比配置 $k = 1000$；LBC、Wavefront 与 SpMP 使用公开开源最新版本与默认/最优配置；全部矩阵先经 Metis 重排 [pdf:p7]。
- **性能归因指标**：局部性用平均访存延迟（average memory access latency，PAPI 采集）；负载均衡用实测 PG 与不均衡波前比例（load imbalance ratio，独立任务数 $< p$ 的波前占比）；同步开销用等效点对点同步次数（全局路障按 $p \log p$ 折算）[pdf:p8]。

### 核心量化结果表

**表 A：HDagg 相对各基线的平均加速比（Table I 与正文汇总）**[pdf:p1] [pdf:p8]

| 平台 | 稀疏核 | vs DAGP | vs LBC | vs Wavefront | vs SpMP | vs MKL |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Intel (20 核) | SpTRSV | 3.8× | 5.3× | 2.9× | 1.56× | 3.56× |
| Intel (20 核) | SpIC0 | 4.12× | 2.67× | 1.52× | 1.34× | — |
| Intel (20 核) | SpILU0 | 3.41× | 2.82× | 1.62× | 1.47× | — |
| Intel (20 核) | **三核平均** | **3.87×** | **3.41×** | **1.95×** | **1.43×** | — |
| AMD (64 核) | SpTRSV | 8.34× | 4.67× | 13.53× | 1.13× | 3.36× |
| AMD (64 核) | SpIC0 | 10.01× | 10.62× | 1.31× | 1.12× | — |
| AMD (64 核) | SpILU0 | 7.13× | 6.96× | 1.27× | 1.06× | — |
| AMD (64 核) | **三核平均** | **8.41×** | **7.01×** | **2.83×** | **1.10×** | — |

**表 B：Intel 平台 SpILU0 性能归因指标（Table II）与矩阵分类表现（Table III）**[pdf:p8–p9]

| 对比维度 / 矩阵类别 | 关键量化数值 | 补充说明 |
| :--- | :--- | :--- |
| SpILU0 局部性提升（Table II） | vs DAGP 2.66×；LBC 2.33×；Wavefront 1.52×；SpMP 1.44× | 基于平均访存延迟 [pdf:p8] |
| SpILU0 负载均衡改善（Table II） | vs DAGP 2.60×；LBC 2.27×；Wavefront 0.56×；SpMP 0.34× | 相对 Wavefront/SpMP 负载略逊 [pdf:p8] |
| SpILU0 同步次数缩减（Table II） | vs DAGP 5.07×；LBC 0.07×；Wavefront 7.95×；SpMP 1.49× | HDagg 同步仅占执行时间 0.0011% [pdf:p8–p9] |
| $nnz > 10^7$（Table III） | 每波前均非零元 61747；局部性 1.90×；均衡 0.47×；胜率 93%；加速 1.75× | 相对 SpMP 与 Wavefront 较优者 [pdf:p9] |
| $nnz < 10^7$ 且平均并行度 $> 400$ | 每波前均非零元 47280；局部性 1.37×；均衡 0.43×；胜率 100%；加速 1.26× | 前两类加速比与局部性提升 $R^2 = 0.95$ [pdf:p9] |
| $nnz < 10^7$ 且平均并行度 $< 400$ | 每波前均非零元 7787；局部性 0.92×；均衡 0.22×；胜率 63%；加速 0.90× | 37% 矩阵劣于 SpMP/Wavefront [pdf:p9] |

- **逐矩阵胜率与检查摊销（NRE）**：Intel 平台上，HDagg 在 SpTRSV 与 SpIC0 中超过 94% 的矩阵领先其余算法，在 SpILU0 中击败其余全部算法占 73%、快于 SpMP/Wavefront 占 88% [pdf:p8–p9]。SpTRSV 平均 NRE：HDagg 为 16，LBC 为 24，Wavefront 为 9.4，SpMP 为 21，DAGP 为 5305（图 9 未绘出）；HDagg 在 SpIC0 与 SpILU0 的平均 NRE 分别为 0.38 与 0.41（单次执行含检查时间已快于串行）[pdf:p10]。

### 原稿口径微差中性注记
1. **Algorithm 1 Line 36 与正文判定方向相反**：Algorithm 1 Line 36 写作 `if PGP(S) < ε then S.DisableBinPack()` [pdf:p4]，而正文描述为“若累积不均衡代价高于阈值则关闭装箱”（higher than）[pdf:p5]。
2. **Fig. 2 示例子树节点描述差异**：正文先称约简图 $G'$ 新增子树 `{11, 12}` 与 `{5, 6, 7, 8}`，随后又说明顶点 8 有多条出边无法与父节点合并，Fig. 2(c) 实际合并为 `{1, 2}`、`{5, 6, 7}` 与 `{11, 12}`（不含 8）[pdf:p5]。
3. **Fig. 3 题注与图面边标差异**：Fig. 3 题注将 $S5$ 与 $S6$ 均写为“W3 not merged with [W1, W2]”，而图 3 实际边标为 $S2 \to S5$ 标 `NM`（不合并）、$S2 \to S6$ 标 `M`（合并）[pdf:p6]。
4. **表号笔误**：第 9 页右栏将前两类矩阵的来源误写作“Table I”，上下文实指 Table III [pdf:p9]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 资产编号 / 章节 | 展示内容与关键视觉信息 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、摘要、Sec. I | 题名、作者单位、摘要平均加速比与五类调度背景综述 | 核对作者、摘要指标与问题定义 |
| [pdf:p2] | Fig. 1 (a)–(e)、Sec. I–II | 双核示例下五种调度对比（含 LBC 紫色弦化加边与 cut；文本层图字乱码） | 直观对比五类调度与弦化代价必看 |
| [pdf:p3] | Listing 1–2、Sec. II–III | CSR SpTRSV 核心代码、SpILU0 驱动代码与框架总览 | 核对隐式 DAG 复用与 OpenMP 接口 |
| [pdf:p4] | Algorithm 1、Sec. IV-A–B | HDagg 完整伪代码（Line 1–38）与 Step 1 传递边约简/子树聚合 | 核对算法细节与 Line 36 符号微差 |
| [pdf:p5] | Fig. 2 (a)–(d)、Sec. IV-B–C | $G \to G' \to G'' \to S$ 演化图（红传递边、粉合并子树；文本层乱码）与 LBP | 复核两步演化与顶点 8 未合并事实 |
| [pdf:p6] | Fig. 3–4、Eq. (1)、Sec. IV-C–E | Fig. 3 粗化决策树（文本层乱码）；Fig. 4 PGP-PG 散点（$R^2=0.83$）；Eq. (1) 与复杂度 | 核对搜索路径、PGP 相关性与复杂度 |
| [pdf:p7] | Fig. 5、Sec. IV-E、Sec. V | Intel 34 矩阵三核 GFlops 堆叠图（Step 1/2 消融）与实验配置 | 查矩阵名、Step 1/2 增益与硬件配置 |
| [pdf:p8] | Table I–II、Fig. 6、Sec. V-A | 双平台加速比总表、SpILU0 三指标表与 34 矩阵延迟/PG/同步对数图 | 核对双平台加速比与三指标拆解 |
| [pdf:p9] | Table III、Fig. 7–8、Sec. V-A | 34 矩阵不均衡波前比例图、加速比-局部性回归图（$R^2=0.95$）与三分类表 | 核对低并行度小矩阵失效边界 |
| [pdf:p10] | Fig. 9、Eq. (2)、Sec. V-B、VI–VIII | 三核 NRE 箱线图、Eq. (2)、相关工作、结论、致谢与 Ref. [1]–[4] | 核对检查摊销分布与相关工作 |
| [pdf:p11] | References [5]–[46] | 纯参考文献尾页（文本层清晰完整） | 追溯引文出处 |
