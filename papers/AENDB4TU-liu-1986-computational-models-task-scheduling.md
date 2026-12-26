# Computational models and task scheduling for parallel sparse Cholesky factorization

**作者**：Joseph W.H. Liu
**出处**：Parallel Computing, Vol. 3, pp. 327–342, North-Holland (Elsevier Science Publishers B.V.)
**年份**：1986
**DOI**：10.1016/0167-8191(86)90014-1
**Zotero key**：AENDB4TU

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题与方法机制
本文研究共享内存多处理器（以 Denelcor HEP 为代表）上的大规模稀疏对称正定（SPD）矩阵并行 Cholesky 数值分解，系统统一不同粒度的任务图模型，提出新型中粒度列任务图及基于关键路径启发的并行分解方案 [pdf:p1–p2 Sec. 1]。

- **细粒度（运算任务图）**：回顾 Wing 与 Huang [20] 模型，每次乘法为一任务，按操作数依赖构成无冗余边 DAG，节点数为总乘法数 $\theta(A)$ [pdf:p3 Sec. 2.1]；因任务数庞大且单次乘法启动开销过高，作者指出其不适用于大规模稀疏矩阵 [pdf:p10 Sec. 3.2]。
- **中粒度（列任务图，本文提出）**：沿用并行稠密分解 [8] 定义列标量除法 `cdiv(j)`（第 $j$ 列除以对角元平方根）与列修正 `cmod(j, k)`（$k < j$，第 $k$ 列标量倍修正第 $j$ 列）；节点总数为因子非零元数 $\eta(L)$（含对角元，Proposition 2.1）[pdf:p3–p4 Sec. 2.2]。该图与 $A$ 的填充图（filled graph）结构同构：顶点 $x_j$ 对应 `cdiv(j)`，填充边 $\{x_k, x_j\}$（$k<j$）插点 $l_{jk}$ 对应 `cmod(j, k)` 并拆为 $x_k \to l_{jk} \to x_j$ [pdf:p4–p5 Sec. 2.2]。单任务内部串行，任务间采用常规 Type-1 前驱约束 [pdf:p4 Sec. 2.2] [pdf:p7–p8 Sec. 2.3.2]。
- **粗粒度（消元树）**：将 Jess 与 Kees [12] 的消元树推广至一般不可约稀疏矩阵，含 $n$ 个节点，为列任务图与运算任务图的商图（quotient graph）[pdf:p4–p5 Sec. 2.3] [pdf:p8 Sec. 2.4]。经传递约简后，同一消元树统一刻画三种分解形态：submatrix-Cholesky（$kji$，`Tsub(k)`，Type-3 前驱）、column-Cholesky（$jki$，`Tcol(j)`，Type-2 前驱，允许在父子前驱完成前率先启动独立 `cmod`）及 row-Cholesky（$ijk$，`Trow(i)`，作者认为列分解更具前景而未深入）；三者共享树结构，仅任务时长 `time[t]` 不同 [pdf:p5–p9 Sec. 2.3–2.4]。
- **自调度循环与关键路径调度**：面向 $p$ 处理器共享内存系统，主进程建队列并派生 $p-1$ 从进程循环取队首执行，非抢占下须拓扑排序防死锁，因队首可能未就绪而存在忙等（区别于 list scheduling）[pdf:p9–p10 Sec. 3.1]。因不等时长树与一般任务图最优调度为 NP 完全，采用以乘法次数为时长的关键路径启发式，按 `level[t]` 降序排队列 [pdf:p10 Sec. 3.2]。对列任务图给出沿消元树递推 `level[cdiv(j)]` 的公式（Proposition 3.1），并利用 `level[cmod(j, k)]` 接近 `level[cdiv(j)]` 的上界构造近似调度：按 `level[cdiv(j)]` 降序等价重排节点（子恒在父前），使重排后列索引直接作为任务队列 [pdf:p12–p13 Sec. 3.4]。
- **非抢占五步方案与抢占变体**：为避免同列并发 `cmod` 写冲突，Sec. 4.1 将同一列 `Tcol(j)` 的所有更新交由单处理器串行且按就绪顺序乱序执行：生成消元树 $\to$ 算 `time` 与 `level` $\to$ 按 `level` 降序等价重排 $\to$ 符号分解 $\to$ 由共享变量 `nextcol`（HEP 异步变量保护）驱动自调度数值分解；并进一步提出整列优先度 `priority[j]` [pdf:p13–p14 Sec. 4.1]。Sec. 4.2 提出抢占变体：处理器忙等时挂起任务并回队列首优先恢复，可仅按 `priority[j]` 降序排队（不再对应等价重排），但额外实现开销与实用收益的权衡尚不明确 [pdf:p14–p15 Sec. 4.2]。

### 1.2 精确边界条件
- **已验证范围**：理论模型分析、6×6 稀疏矩阵图解示例（含 1 填充元）、1 组 $n=3600$ 实用稀疏矩阵三粒度任务数统计（Table 1）及 1 组 $n\times n$ 构造稀疏矩阵在 $p=3$ 下的理论时间步对比（Fig. 9）[pdf:p4 Fig. 1] [pdf:p8 Table 1] [pdf:p14–p15 Fig. 9]。
- **显式前置条件**：$A$ 为稀疏、对称正定且不可约（保证消元树唯一根 $x_n$ 与 $\text{PARENT}(k)>k$）；已预先经降填充排序（如最小度排序）；仅覆盖线性求解四阶段（排序、符号分解、数值分解、回代）中的数值分解并行化；依赖共享内存多处理器及共享计数器同步原语 [pdf:p2 Sec. 1] [pdf:p5 Sec. 2.3] [pdf:p13–p14 Sec. 4.1] [pdf:p16 Sec. 5]。
- **本文未涵盖或未报告**：无 Denelcor HEP 或其他真实硬件实测加速比、运行时间、忙等或抢占开销数据；Table 1 中 $n=3600$ 算例的矩阵来源与初始排序未报告；未研究初始等价排序对消元树并行度的影响；未提出并行排序、并行符号分解及并行回代算法；Proposition 3.1 未附证明 [pdf:p8 Sec. 2.4] [pdf:p12 Sec. 3.4] [pdf:p14–p16 Sec. 4.2–5]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **通用消元内核**：$a_{ij} := a_{ij} - (a_{ik} \cdot a_{kj}) / a_{kk}$，循环次序 $ijk$、$jki$、$kji$ 分别对应行、列、子矩阵 Cholesky [pdf:p2 Sec. 1]。
- **列任务图（Proposition 2.1）**：任务集 $\{cdiv(j)\mid 1\le j\le n\} \cup \{cmod(j,k)\mid 1\le k<j\le n\}$，总节点数 $\eta(L)$（$\eta(\Delta)$ 为非零元数，$\eta(L)$ 含对角元）[pdf:p2–p4 Sec. 1–2.2]。
- **消元树与粗粒度归组**：父节点 $p=\text{PARENT}(k)=\min\{j\mid l_{jk}\ne 0\}$（$k<n$）；$Tsub(k)=\{cdiv(k)\}\cup\{cmod(j,k)\mid k<j\}$（含 $\eta(L_{*k})-1$ 个 `cmod`）；$Tcol(j)=\{cmod(j,k)\mid k<j\}\cup\{cdiv(j)\}$（含 $\eta(L_{j*})-1$ 个 `cmod`），其中 $L_{*k}$ 与 $L_{j*}$ 分别为因子 $L$ 第 $k$ 列与第 $j$ 行 [pdf:p5 Sec. 2.3] [pdf:p7 Sec. 2.3.2]。
- **任务时长（乘法次数）**：$time[cdiv(k)]=\eta(L_{*k})$；$time[Tsub(k)]=\eta(L_{*k})\{\eta(L_{*k})+1\}/2$；$time[cmod(j,k)]$ 与 $time[Tcol(j)]$ 无此类闭式但由结构与排序唯一确定 [pdf:p8–p9 Sec. 2.4]。
- **关键路径层级与优先度**：终结节点 $level[t]=time[t]$，其余 $level[t]=time[t]+\max\{level[w]\mid t\to w\}$ [pdf:p10 Sec. 3.2]。对列任务图（Proposition 3.1）：$level[cdiv(n)]=1$，$j<n$ 时 $level[cdiv(j)]=level[cdiv(\text{PARENT}(j))]+2\eta(L_{*j})-1$，且 $level[cmod(j,k)]\le level[cdiv(j)]+\eta(L_{*k})-1$（$k<j$）[pdf:p12 Sec. 3.4]。整列优先度为 $priority[j]=level[cdiv(j)]-time[cdiv(j)]+time[Tcol(j)]$ [pdf:p14 Sec. 4.1]。

### 2.2 算例配置与核心量化表
全文无实机实验，以 $p$ 处理器共享内存模型（背景参考 Denelcor HEP）配合 3 组解析算例展开：6×6 稀疏对称矩阵（Fig. 1，下三角 13 非零元含 1 填充元 $l_{64}$）、$n=3600$ 实用稀疏算例（Table 1，来源与排序未报告）及 $n\times n$ 箭形构造稀疏矩阵（Fig. 9，对角及末行末列全非零，$p=3$）[pdf:p4 Fig. 1] [pdf:p8 Table 1] [pdf:p14–p15 Fig. 9]。

| 算例与指标 | 细粒度（运算图） | 中粒度（列任务图） | 粗粒度（消元树） | 定位与备注 |
|---|---|---|---|---|
| 一般稀疏矩阵 $A$ 任务数 | $\theta(A)$ | $\eta(L)$ | $n$ | [pdf:p8 Table 1] |
| 稠密矩阵 $A$ 任务数 | $O(n^3)$ | $O(n^2)$ | $n$ | [pdf:p8 Table 1] |
| 实用稀疏算例（$n=3600$）任务数 | 3,095,583 | 105,648 | 3,600 | 来源未报告 [pdf:p8 Table 1] |
| 6×6 示例最大 `level` | 原文未报告 | 14（`cdiv(3)`） | `Tsub(3)`: 16；`Tcol(3)`: 18 | 三图列序同为 3,2,4,1,5,6 [pdf:p11–p12 Fig. 7–8] |
| 构造 $n\times n$ 算例（$p=3$）步数 | 原文未报告 | 非抢占：$5n / 3 + O(1)$ | 抢占（按 `priority`）：$n + O(1)$ | `Tcol(n)` 优先度 $n$，余为 4 [pdf:p14–p15 Fig. 9] |

- **原稿注记**：Sec. 3.1 末段将抢占式并行方案误引至 Section 5 [pdf:p10 Sec. 3.1]，实际位于 Section 4.2 [pdf:p14–p15 Sec. 4.2]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页（印刷页） | 章节与核心资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1]（327） | 题头、摘要、Sec. 1 | 题名、作者单位、基金与填充图注脚、三粒度总览 | 核对题录出处与填充图定义注脚 |
| [pdf:p2]（328） | Sec. 1（续） | 六种循环形态与消元内核、$\eta(\Delta)$ 记号、提纲 | 核对行、列、子矩阵分解对应循环序 |
| [pdf:p3]（329） | Sec. 2.1–2.2 | 运算任务图（$\theta(A)$）；`cdiv` 与 `cmod` 定义及依赖图式 | 核对中粒度列操作定义（OCR 乱码） |
| [pdf:p4]（330） | Sec. 2.2–2.3；Prop. 2.1；Fig. 1–2 | Prop. 2.1（$\eta(L)$）；填充图变换；6×6 矩阵与列任务图 | 直看 6×6 稀疏结构与 13 节点列任务图 |
| [pdf:p5]（331） | Sec. 2.3–2.3.1；Fig. 3–4 | 填充图诱导任务图（Fig. 3）；`PARENT(k)` 与消元树（Fig. 4）；`Tsub` | 核对虚线填充边映射与消元树构造 |
| [pdf:p6]（332） | Sec. 2.3.1–2.3.2；Fig. 5 | `Tsub` 分组与传递约简消元树（Fig. 5）；冗余边消除示意 | 核对子矩阵分组与传递约简过程 |
| [pdf:p7]（333） | Sec. 2.3.2；Fig. 6 | `Tcol` 分组与消元树（Fig. 6）；Type-1、2、3 前驱辨析 | 直看 `Tcol` 与 `Tsub` 前驱语义差异 |
| [pdf:p8]（334） | Sec. 2.3.3–2.4；Table 1 | `Trow` 说明；商图关系；时长公式；Table 1 任务数表 | 核对 Table 1 原表数字与时长公式（OCR 乱码） |
| [pdf:p9]（335） | Sec. 2.4、Sec. 3.1 | 共享内存自调度循环伪代码；拓扑排序与忙等说明 | 核对 Master、Slave 与 Work Routine 伪代码 |
| [pdf:p10]（336） | Sec. 3.1–3.2 | 非抢占与 list scheduling 差异；NP 完全性；`level[t]` 定义 | 核对 `level[t]` 分段公式与 Sec. 5 误引处 |
| [pdf:p11]（337） | Sec. 3.3；Fig. 7 | 粗粒度关键路径序列、等价重排及 `Tsub`、`Tcol` 标注（Fig. 7） | 核对 Fig. 7 各节点任务时长与层级值 |
| [pdf:p12]（338） | Sec. 3.4；Prop. 3.1；Fig. 8 | 列任务图调度序列；Prop. 3.1 与 `cmod` 上界；列图（Fig. 8） | 核对 Prop. 3.1 公式及 Fig. 8 全部标注 |
| [pdf:p13]（339） | Sec. 3.4、Sec. 4.1 | 近似关键路径规则；非抢占五步并行方案（Step 1–5 伪代码） | 直看五步算法及 `nextcol` 自调度伪代码 |
| [pdf:p14]（340） | Sec. 4.1–4.2 | 异步变量保护；`cmod` 乱序执行；`priority[j]`；抢占规则 | 核对 `priority[j]` 公式与抢占挂起机制 |
| [pdf:p15]（341） | Sec. 4.2、Sec. 5；Fig. 9 | $n\times n$ 构造矩阵与 `Tcol` 优先度（Fig. 9）；步数对比；Sec. 5 | 核对 Fig. 9 矩阵形态与 $n+O(1)$、$5n/3+O(1)$ |
| [pdf:p16]（342） | Sec. 5（续）、References | 初始等价排序未解问题；四阶段分工边界；文献 [1]–[20] | 核对未涵盖边界声明与原始参考文献 |
