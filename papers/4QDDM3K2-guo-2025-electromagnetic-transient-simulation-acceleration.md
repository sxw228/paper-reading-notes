# The electromagnetic transient simulation acceleration algorithm based on delay mitigation of dynamic critical paths

**作者**：Qi Guo, Yuanhong Lu, Jie Zhang, Jingyue Zhang, Libin Huang, Haiping Guo, Tianyu Guo, Liang Tu
**出处**：Energy Informatics, Vol. 8, Article 58 (2025)
**年份**：2025
**DOI**：10.1186/s42162-025-00516-6
**Zotero key**：4QDDM3K2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例新能源电力系统电磁暂态（EMT）仿真依赖高速互连分布式异构集群，其静态有向无环图（DAG）任务调度属 NP 完全问题 [pdf:p1–p3]。现有列表调度算法（如 HEFT、CPOP）采用任务跨处理器平均计算开销排序且偏重单目标完成时间，难以精细区分异构计算差异与高通信延迟任务 [pdf:p4]。本文提出基于动态关键路径延迟缓解的仿真加速静态调度算法（EMT-DM）[pdf:p1–p2] [pdf:p5]。
- **方法机制**：将仿真任务建模为静态 DAG $(N, E)$，输入处理器传输速率矩阵 $D$、计算开销矩阵 $W$ 与依赖通信矩阵 $C$ [pdf:p3]，按三阶段循环调度（流程图见 Fig. 2，21 行伪代码见 Table 2）[pdf:p5–p7]：
  1. **任务选择**：计算处理器 $p_j$ 的任务平均计算开销 $AVG\_W_{p_j}$ 与全图平均通信开销 $AVG\_C$，以归一化占比加权计算与通信项，自底向上计算优先级 $URank(n_i)_{p_j}$ [pdf:p5–p6]。由 Definition 1 选关键子任务：优先最高 $URank$，相等时选通信占比更高者，再相等则随机选取 [pdf:p6]；迭代中若最高 $URank$ 节点 $n_i$ 已调度，则选其未调度且就绪子节点 $n_k$，否则从就绪集 $N(\text{ready})$ 选最高 $URank$ 节点 $n_x$ [pdf:p7 Table 2]。
  2. **处理器选择**：采用插入式（insertion-based）策略遍历处理器 $p_j \in P$，在不违反依赖约束下优先填入连续已调度任务间的空闲时间槽，无合适槽位则排于末尾，选择使最早完成时间（EFT）最小的处理器 [pdf:p5–p7]。
  3. **状态与属性更新**：任务落核后计算开销固定，同处理器父子任务间通信开销置零（delay resolution）[pdf:p6]；随后动态更新全部节点 $URank$ 与关键路径，经 Fig. 2 `N` 支路循环直至全部任务完成 [pdf:p5–p7]。
- **精确边界条件**：
  - **已验证范围**：① 10 节点、3 异构核（P1–P3）高延迟理论 DAG（对比 HEFT、CPOP）[pdf:p8–p9]；② 真实风电直流（DC）模型任务图（6 核，对比 HEFT）[pdf:p9–p10]；③ 交流大电网（AC large）模型任务图（60 核，对比 HEFT）[pdf:p9–p10]；④ 不同基站缓存容量（横轴 0–350）下平均能耗与平均应用计算成功率曲线（对比 HEFT）[pdf:p10–p11]。
  - **显式前置条件**：静态 DAG 全部节点属性、依赖与传输速率预知；至少含一入口与一出口任务，同核依赖通信为 0 [pdf:p2–p3]；结论明示算法高度依赖输入数据质量（高噪声、缺失值或误标会轻微降效），在数据分布时变的非平稳环境中难以自适应维持性能 [pdf:p11]。
  - **本文未涵盖或未报告**：DC/AC 仿真步长、解耦建模方法、电网元件规模、DAG 总节点/边数及 $D/W/C$ 实测值；CPU/集群硬件型号、互联带宽及代码环境；Speedup 实测数值（p7 仅定义）；DC/AC 排除 CPOP 的具体原因；Fig. 7 基站缓存能耗/成功率数学模型及单位；算法离线调度耗时与 EMT 波形精度核验。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - **输入矩阵**（Eq. (1)–(3), Table 1）[pdf:p3]：$D=[d_{kl}]_{m\times m}$（MB/s，$d_{ii}$ 为核内速率）、$W=[w_{ij}]_{n\times m}$（seconds）、$C=[c_{ij}]_{n\times n}$（milliseconds），其中 $w_{11}=\text{Load(FLOPs)}/\text{Processor FlOPs/s}$，$c_{ij}=(\text{Data(MB)}/d_{kl})\times 1000$（$P_K\neq P_L$，否则 0）。
  - **平均计算与通信开销**（Eq. (4)–(5)）[pdf:p5]：
    $$AVG\_W_{p_j}=\frac{1}{n}\sum_{i=1}^{n} w_{ij},\qquad AVG\_C=\frac{1}{|E|}\sum_{i=1}^{n}\sum_{j=1}^{n} c_{ij}$$
  - **加权向上秩优先级**（Eq. (6)）[pdf:p6]：
    $$URank(n_i)_{p_j}=\frac{AVG\_W_{p_j}}{AVG\_W_{p_j}+AVG\_C}w_{ij}+\max_{n_k\in succ(n_i)}\!\left(\frac{AVG\_C}{AVG\_W_{p_j}+AVG\_C}c_{ik}+URank(n_k)\right)$$
- **实验配置**：
  - **理论 DAG**：10 任务、3 核（P1–P3），任务开销范围 P1: 5–21、P2: 7–19、P3: 9–20，边权范围 9–22，见 Fig. 3 [pdf:p8]。
  - **DC 模型**：基于真实风场数据构建，Table 4 给出 DFIG（$2.1\times 10^6\text{ VA}$、50 Hz、620 V、定子电阻 0.01 pu、漏感 0.22 pu）、风机（$2\times 10^6\text{ W}$、最大桨距角 $45^\circ$）及变流器（0.5 pu、网侧耦合电感 0.25 pu）；Table 5 给出风速（基本 6、阵风峰值 12、最大渐变 15、最大阵风峰值 118 m/s）；调度至 6 核 [pdf:p9–p10]。
  - **AC 大模型**：节点多，调度至 60 核（core 1–60）；规模与硬件未报告 [pdf:p9–p10]。
  - **基站缓存对比**：横轴缓存容量 0–350（曲线约 40–320），纵轴平均能耗 15–60、计算成功率 0.3–1；随缓存增大能耗降、成功率升，EMT-DM 曲线均优于 HEFT（原图无数值标注）[pdf:p10–p11]。
- **核心量化表**（注：p7 定义 Speedup 指标，但全表未单列数值）：

| 算例（核数） | 算法 | 原表所列调度序列 | Makespan（原表 / 摘要口径） | 证据位置 |
|---|---|---|---|---|
| 理论 DAG（3 核） | EMT-DM | `n1, n2, n4, n3, n5, n9, n6, n7, n8, n10` | 83（无单位）/ — | [pdf:p8–p9 Fig. 4a, Table 3] |
| 理论 DAG（3 核） | HEFT | `n1, n4, n2, n5, n3, n6, n9, n7, n8, n10` | 84（无单位）/ — | [pdf:p8–p9 Fig. 4b, Table 3] |
| 理论 DAG（3 核） | CPOP | `n1, n2, n3, n7, n4, n5, n9, n6, n8, n10` | 96（无单位）/ — | [pdf:p8–p9 Fig. 4c, Table 3] |
| DC 模型（6 核） | EMT-DM | `n70, n71, n63, n65, n0, n1, n2, n3, n4, n5` | 38.294975 / 38.29 $\mu\text{s}$ | [pdf:p1 Abstract] [pdf:p9–p10 Table 6, Fig. 5a] |
| DC 模型（6 核） | HEFT | `n78, n76, n65, n70, n71, n63, n68, n62, n60, n61` | 39.853293 / 39.85 $\mu\text{s}$ | [pdf:p1 Abstract] [pdf:p9–p10 Table 6, Fig. 5b] |
| AC 大模型（60 核） | EMT-DM | `n1186, n1210, n1187, n1218, n1195, n1215, n1196, n1217, n1214, n1209` | 26.5073425 / 26.51 $\mu\text{s}$ | [pdf:p1 Abstract] [pdf:p10 Table 7, Fig. 6] |
| AC 大模型（60 核） | HEFT | `n2718, n173, n163, n1965, n185, n191, n167, n738, n165, n1912` | 31.2345025 / 31.23 $\mu\text{s}$ | [pdf:p1 Abstract] [pdf:p10 Table 7, Fig. 6] |

- **原稿口径微差注记**：① Table 1 中 $W$ 注 seconds、$C$ 注 milliseconds，Eq. (6) 将 $AVG\_W_{p_j}$ 与 $AVG\_C$ 直接相加，Table 3/6/7 无单位而摘要与 Fig. 5–6 注 $\mu\text{s}$ [pdf:p1] [pdf:p3] [pdf:p6] [pdf:p9–p10]；② 正文先称 `AVG_W` 跨所有处理器求均，Eq. (4) 与后文说明则为单核 $p_j$ 均值，Eq. (6) 右侧 $URank(n_k)$ 未标下标 $p_j$ [pdf:p5–p6]；③ 摘要称高延迟拓扑平均改善超 1.2%，正文仅含单个理论 DAG（83 vs 84）与 DC/AC 两实测例 [pdf:p1] [pdf:p8–p10]；④ 正文误将输入图写作 `Fig. 4a`（实为 Fig. 3a），Fig. 3a 第 5 节点印作 `5`，图用 `t1–t10` 而 Table 3 用 `n1–n10`，Table 6/7 仅列 10 节点而编号达 `n78`/`n2718` [pdf:p8–p10]；⑤ Table 2 为嵌入式图片表致文本层缺失；Table 5 最大阵风峰值印为 `118 m/s`；Fig. 5(a)/(b) 纵轴范围不同（35.5–38.5 vs 36.5–40.5 $\mu\text{s}$）；Fig. 7 无单位且前文未定义缓存能耗模型 [pdf:p7] [pdf:p9–p11]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 关键资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| p1 | 首页、Abstract | 题名、南网 8 位作者与 4 单位、DOI、摘要量化结果及引言开篇 [pdf:p1] | 核对出处署名与摘要口径 |
| p2 | 正文 | 静态调度背景、三点贡献、章节结构及问题引入 [pdf:p2] | 核查作者声明贡献 |
| p3 | Eq. (1)–(3)、Table 1 | $D, W, C$ 三矩阵及维度、单位与计算方式表 [pdf:p3] | 核对矩阵定义与单位口径 |
| p4 | Fig. 1 | 静态调度算法分类树及 DLS/MH/LMT/LDCP/HEFT/CPOP 评述 [pdf:p4] | 回查基线分类定位 |
| p5 | Eq. (4)–(5)、Fig. 2 | $AVG\_W_{p_j}, AVG\_C$ 公式与 EMT-DM 双列流程图（含 `N` 回指环） [pdf:p5] | 核对算法控制流与迭代路径 |
| p6 | Eq. (6)、Definition 1 | $URank$ 加权公式、关键子任务 tie-break、插入式选核与延迟解耦 [pdf:p6] | 复现优先级与插入选核逻辑 |
| p7 | Table 2（图片表） | 21 行 EMT-DM 完整伪代码（文本层空白）及 Makespan/Speedup 定义 [pdf:p7] | 必看原图核读完整伪代码 |
| p8 | Fig. 3、Fig. 4 | 10 节点理论 DAG 与 3 核代价表；EMT-DM/HEFT/CPOP 甘特图对比 [pdf:p8] | 核验理论算例输入与排程 |
| p9 | Table 3–6 | 理论算例表、DFIG/风机/变流器表、风速表（含 118 m/s）、DC 调度表 [pdf:p9] | 提取模型参数与 Makespan 原值 |
| p10 | Fig. 5、Table 7、Fig. 6 | DC 6 核耗时柱状图（纵轴刻度不同）、AC 调度表、AC 60 核耗时折线图 [pdf:p10] | 核对多核负载均衡与耗时 |
| p11 | Fig. 7、Conclusions | 基站缓存容量-能耗/成功率曲线、数据质量与非平稳局限、基金号 [pdf:p11] | 核查缓存曲线与自述局限 |
| p12 | 日期栏、References | 投稿/录用/在线日期（`Published online: 30 April 2025` 仅图可见）及 13 篇文献 [pdf:p12] | 查证发表时间线与引文 |
