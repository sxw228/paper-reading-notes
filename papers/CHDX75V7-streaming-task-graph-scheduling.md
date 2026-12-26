# Streaming Task Graph Scheduling for Dataflow Architectures

**作者**：Tiziano De Matteis, Lukas Gianinazzi, Johannes de Fine Licht, Torsten Hoefler
**出处**：ACM HPDC’23（源 PDF 为 arXiv:2306.02730v1 预印本，含 Appendix A–B）
**年份**：2023
**DOI**：10.1145/3588195.3592999
**Zotero key**：CHDX75V7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向含数十至数千同构 PE 与片上 NoC 的数据流架构，对有向无环任务图（DAG）执行静态时空联合调度，在单次应用迭代内利用任务间流式通信（streaming）最小化完工时间（makespan），并计算无死锁最小 FIFO 缓冲容量 [pdf:p1–p2 Sec. 1–2]。区别于面向多迭代吞吐量的 SDFG/CSDFG，本文优化单迭代延迟 [pdf:p1 Sec. 1] [pdf:p11 Sec. 8]。

### 方法机制
1. **规范任务图**：规范节点输入/输出边数有界，所有输入边数据量均为 $I(v)$，输出边均为 $O(v)=R(v)I(v)$ [pdf:p2 Sec. 3.1]。含计算节点（逐元素 $R=1$、降采样 $R<1$、升采样 $R>1$）、缓冲节点（收齐输入后重放 $R(v)$ 次，不可流水线，不占 PE）及源/汇节点；外积、矩阵乘、向量归一化与 Softmax 通过子图映射 [pdf:p2–p4 Sec. 3.1–3.2]。
2. **稳态流间隔与深度分析**：将缓冲节点拆为前驱汇（tail）与后继源（head）后分出弱连通分量（WCC），按定理 4.1 线性时间求出流间隔 [pdf:p4–p5 Sec. 4.1]；定义工作量 $W(v)$、单核工作量 $T_1$ 与无限 PE 流深度 $T_\infty^s$，给出一般规范 DAG 流深度上界 [pdf:p5–p6 Sec. 4.2]。
3. **空间块划分与块内调度**：当 $P<N$ 时，将图划分为至多 $P$ 个计算节点的时分复用空间块（块间缓冲、块内流式、块间无环） [pdf:p6 Sec. 5]。块内按 $ST/FO/LO$ 协同调度，复杂度 $O(N^2)$ [pdf:p6–p7 Sec. 5.1]。针对 NP 难划分问题提出 $O(N^2)$ 贪心启发式 Algorithm 1：SB-LTS（限制新节点输出量不超块源以防拖慢流间隔，块可不满 $P$）与 SB-RLX（无候选时放宽限制以填满 $P$） [pdf:p7 Sec. 5.2]。附录 A 给出纯逐元素图与降采样图（Algorithm 2）执行时间上界 [pdf:p13–p14 App. A]。
4. **无死锁 FIFO 缓冲**：流式边抽象为定长阻塞写 FIFO [pdf:p7 Sec. 6]。对各空间块用修改版 DFS 在 $O(|V|+|E|)$ 内标出无向环节点，再对环中多前驱节点按 Eq. (5) 计算最小 FIFO 容量，避免死锁与气泡 [pdf:p8 Sec. 6]。

### 精确边界条件
- **已验证范围**：Python 原型在 4 类随机合成拓扑（Chain、FFT、Gaussian、Cholesky，各 100 图，无缓冲节点）上评估加速比、SSLR、与 SDF3/Kiter 耗时及 makespan 对比，并经 SimPy 仿真验证无死锁与误差 [pdf:p8–p10 Sec. 7.1–7.2] [pdf:p14–p15 App. B.1]；在 ResNet-50（54,252 节点含 246 缓冲）与 Transformer 编码层（4,748 节点含 37 缓冲）上评估流式加速比 [pdf:p10–p11 Sec. 7.3]。
- **显式前置条件**：$P$ 个同构 PE、无限全局存储、无竞争 NoC、非抢占单任务 PE [pdf:p2 Sec. 2]；节点耗时与输入/输出元素数呈线性（每元素 1 周期）且空间常数，PE 恒满足速率需求 [pdf:p2 Sec. 3.1]；规范图由前端编译器/综合器生成 [pdf:p3 Sec. 3.2]；含缓冲流深度上界要求忽略非缓冲边方向后不存在含缓冲节点的有向环 [pdf:p6 Sec. 4.2.3]。
- **本文未涵盖或未报告**：未处理 CGRA 物理布局布线（placement）与局部性 [pdf:p2 Sec. 2] [pdf:p12 Sec. 9]；未扩展至异构 PE 或多设备集群 [pdf:p12 Sec. 9]；无真实硬件实测（频率、功耗、资源或实机时间），全部为离线调度与 SimPy 仿真 [pdf:p8–p11 Sec. 7] [pdf:p14–p15 App. B]；真实 ML 算例的 FIFO 缓冲总量及 SimPy 验证结果原文未报告 [pdf:p10–p11 Sec. 7.3]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **流间隔** [pdf:p4–p5 Eq. (1)–(2), Thm. 4.1]：$s(e)\ge 1$，$S^o(v)=S^i(v)/R(v)$，且 $S^o(v)=\max_{u\in WCC(v)} O(u)/O(v)$。
- **工作量与流深度** [pdf:p5–p6 Sec. 4.2, Eq. (3)–(4)]：$W(v)=\max\{I(v),O(v)\}$，$T_1=\sum W(v)$；非源非缓冲节点 $LO(v)=\max_{(u,v)\in E} LO(u)+\lceil (R(v)-1)S^o(v)\rceil+1$（$R>1$）或 $+1$（其余）；单 WCC 流深度 $T_\infty^s \le L(G)+\max_{u\in G} O(u)$，含缓冲超图满足 $T_\infty^s(G)\le T_\infty(H)\le T_\infty^s(G)+\hat{L}$。
- **块内调度时刻** [pdf:p7 Sec. 5.1]（页图核验，文本层取整符乱码）：非缓冲非块源 $FO(v)=\max_{(u,v)\in E(G[B_i])} FO(u)+\lceil (1/R(v)-1)S^i(v)\rceil+1$（$R<1$）或 $+1$；缓冲节点 $FO(v)=\max LO(u)+1$；图源 $FO=1, ST=0$，块源 $ST=\max_{G} LO(u)$，其余 $ST=\max_{G[B_i]} FO(u)$。
- **无死锁 FIFO 容量** [pdf:p8 Eq. (5)]：$B(u,v)=(\max_{(t,v)\in G[B_i]} FO(t)-FO(u))/S^o(u)$（上限为边数据量）。
- **特例并行上界** [pdf:p13–p14 Thm. A.1–A.2]：纯逐元素图 $T_\infty^s\le T_P\le T_1/P+T_\infty^s$；降采样图 $T_p\le T_1/p+T_\infty^s+\min(n-1,(x-1)(L(G)-1))$。

### 实验配置与基线
- **平台**：Python 框架 streamingsched + SimPy 仿真，主机 AMD Ryzen 9 5950X（16C/32T）、128 GB RAM，系统原文写 Ubuntu 20.20 [pdf:p8 Sec. 7] [pdf:p14 App. B.1]。
- **基线与算例**：NSTR-SCH 为全缓冲关键路径列表调度（类似 CP/MISF 加空隙插入） [pdf:p9 Sec. 7]；CSDFG 基线为 SDF3 与 Kiter（单图 1 小时超时，加汇到源初始令牌边取吞吐倒数得 makespan，本方法取 SB-RLX 且 $P=|V|$） [pdf:p9–p10 Sec. 7.2]。算例含 4 类合成图（Chain 8、FFT 223、Gaussian 135、Cholesky 120 节点，各 100 图）及 DaCeML 提取 ONNX 转换的 ResNet-50 与 Transformer 编码层 [pdf:p8–p11 Sec. 7.1–7.3]。

### 核心量化表

**表 1：真实 ML 推理任务图流式（STR-SCH，SB-LTS）与非流式（NSTR-SCH）加速比及增益 $G$** [pdf:p11 Table 2]

| 应用（总节点 / 缓冲节点） | #PEs | STR-SCH Speedup | NSTR-SCH Speedup | 增益 $G$ |
|---|---:|---:|---:|---:|
| ResNet-50（54,252 / 246） | 512 | 109.4 | 83.6 | 1.3 |
| ResNet-50（54,252 / 246） | 1024 | 123.2 | 88.3 | 1.4 |
| ResNet-50（54,252 / 246） | 1536 | 128.8 | 90.1 | 1.4 |
| ResNet-50（54,252 / 246） | 2048 | 135.0 | 90.2 | 1.5 |
| Transformer 编码层（4,748 / 37） | 256 | 153.7 | 111.7 | 1.4 |
| Transformer 编码层（4,748 / 37） | 512 | 218.8 | 142.5 | 1.5 |
| Transformer 编码层（4,748 / 37） | 768 | 290.6 | 149.4 | 1.9 |
| Transformer 编码层（4,748 / 37） | 1024 | 305.0 | 153.0 | 2.0 |

**表 2：合成任务图与 CSDFG 工具（SDF3 / Kiter）对比（每类 100 图，1 小时超时）** [pdf:p10 Fig. 12]

| 拓扑（任务数） | STR-SCHD 中位耗时 / 超时 | SDF3 中位耗时 / 超时 | Kiter 中位耗时 / 超时 | Makespan Ratio 中位数（STR-SCHD / SDF3） |
|---|---:|---:|---:|---:|
| Chain（8） | 0.002 s / 0/100 | 0.524 s / 2/100 | 0.408 s / 2/100 | 1.00 |
| Gaussian（135） | 0.021 s / 0/100 | 9.364 s / 23/100 | 35.252 s / 23/100 | 1.00 |
| FFT（223） | 0.043 s / 0/100 | 7.209 s / 17/100 | 56.751 s / 20/100 | 1.00 |
| Cholesky（120） | 0.019 s / 0/100 | 9.948 s / 30/100 | 37.054 s / 32/100 | 1.02 |

**表 3：合成任务图 PE 利用率与 SimPy 仿真验证关键量化摘要** [pdf:p9 Fig. 10] [pdf:p14–p15 Fig. 13, App. B.1]
- **PE 利用率（Figure 10 白底标值）**：Chain（2→8 PE）下 STR-SCH-1 为 87%→34%、STR-SCH-2 为 85%→47%、NSTR-SCH 为 50%→12%；FFT（32→128 PE）下分别为 71%→43%、76%→44%、73%→18%；Gaussian（32→128 PE）下分别为 60%→21%、51%→23%、16%→4%；Cholesky（32→128 PE）下分别为 41%→14%、46%→22%、16%→4% [pdf:p9 Fig. 10]。
- **SimPy 离散事件验证**：全部合成算例零死锁完成；相对误差中位数为 0 或接近 0，最大须线区间出现在 Cholesky 128 PE 为 $[-7\%, 4\%]$，最大离群值绝对误差超过 50% [pdf:p14–p15 Fig. 13, App. B.1]。
- **原稿口径微差注记**：(1) p10 正文称 Makespan Ratio 位于图左（left side），但 Figure 12 实际排布与图注显示其位于右侧（Right）；(2) p10 正文写超时比例最高达 30%，Figure 12 标注显示 Kiter 在 Cholesky 上为 32/100（32%），SDF3 为 30/100；(3) p14 B.1 节定义负相对误差表示调度 makespan 大于仿真值，而 p15 首段解释负离群值时称分析可能低估实际执行时间，两处符号解释存在口径微差 [pdf:p10 Sec. 7.2] [pdf:p14–p15 App. B.1]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. 1–2, Fig. 1 | HPDC’23 预印本标识、动机与端到端调度框图 | 核对版本与整体流水线 |
| [pdf:p2] | Sec. 2, Sec. 3.1–3.2 | 数据流设备抽象、缓冲/流式通信与规范节点定义 | 核对硬件假设与节点语义 |
| [pdf:p3] | Sec. 3.2.1–3.2.3, Fig. 2–4 | 外积、矩阵乘、向量归一化的规范任务图示例 | 核对复杂算子子图拆解 |
| [pdf:p4] | Sec. 3.2.4, Sec. 4.1, Fig. 5–6, Table 1, Eq. (1)–(2) | Softmax 规范图、符号表 Table 1、流间隔时序图与基本公式 | 查符号口径与流间隔定义 |
| [pdf:p5] | Sec. 4.1–4.2.1, Fig. 7, Thm. 4.1, Lem. 4.2–4.3 | 缓冲拆分与 WCC 流间隔图（Fig. 7）、Thm. 4.1 证明与流深度 | 核对 WCC 分解与证明 |
| [pdf:p6] | Sec. 4.2.2–4.2.3, Sec. 5–5.1, Eq. (3)–(4) | 一般 DAG 层次/LO/流深度上界、超图 $H$ 约束与块优化目标 | 核对流深度上界与无环假设 |
| [pdf:p7] | Sec. 5.1–5.2, Sec. 6, Fig. 8, Alg. 1 | 空间块调度表（Fig. 8）、FO/ST 公式、Algorithm 1 伪代码 | 核对取整公式原貌与伪代码 |
| [pdf:p8] | Sec. 6, Sec. 7, Fig. 9, Eq. (5) | 两类流式死锁图与表（Fig. 9，FIFO 18/32）、Eq. (5) 与实验平台 | 核对死锁图例与缓冲推导 |
| [pdf:p9] | Sec. 7, Sec. 7.1–7.2, Fig. 10 | 4 类合成图加速比箱线图与 PE 利用率白底标值、CSDFG 映射 | 直读 Fig. 10 加速比与利用率 |
| [pdf:p10] | Sec. 7.2–7.3, Fig. 11–12 | SSLR 分布（Fig. 11）、SDF3/Kiter 耗时与比值（Fig. 12）、ONNX 映射 | 直读 Fig. 12 标值与左右微差 |
| [pdf:p11] | Sec. 7.3, Sec. 8–9, Table 2 | ResNet-50/Transformer 主表（Table 2）、SDFG 三点差异与结论 | 核对真实 ML 主表与对比论述 |
| [pdf:p12] | Sec. 9, Ack, References [1]–[35] | 未来工作（异构 PE/布局/多设备）、致谢与参考文献 | 核对局限声明与引文 |
| [pdf:p13] | References [36]–[38], App. A.1–A.2, Thm. A.1–A.2, Alg. 2 | 尾段文献、逐元素图上界（Thm. A.1）与降采样图 Alg. 2/Thm. A.2 | 核对并行上界与 Alg. 2 |
| [pdf:p14] | App. A.2, App. B.1, Fig. 13–14 | SimPy 相对误差箱线图（Fig. 13）、降采样划分图（Fig. 14）与仿真设定 | 核对 Fig. 13 分布与仿真模型 |
| [pdf:p15] | App. B.1 | SimPy 误差总结（Cholesky 128 PE 须线 $[-7\%,4\%]$ 及超 50% 离群值） | 核对误差结论与符号微差 |
