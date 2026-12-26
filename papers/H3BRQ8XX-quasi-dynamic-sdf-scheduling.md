# From Static to Quasi-Dynamic: Reconsidering Scheduling and Memory in SDF Compilers

**作者**：Pedro Ciambra, Anaëlle Cloarec, Hervé Yviquel, Mickaël Dardaillon, Maxime Pelcat
**出处**：2025 IEEE/SBC 37th International Symposium on Computer Architecture and High Performance Computing Workshops (SBAC-PADW)
**年份**：2025
**DOI**：10.1109/sbac-padw69789.2025.00012
**Zotero key**：H3BRQ8XX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统同步数据流（SDF）编译器（如 Preesm）普遍将多速率（multi-rate）SDF 图展开为单速率（single-rate）等价图，再静态计算调度与内存偏移 [pdf:p1 Abstract] [pdf:p2 Sec. II-B] [pdf:p4 Sec. IV-A]。在多速率比值大或大规模规则负载中，单速率展开导致节点数按最小公倍数爆炸、编译时间剧增、二进制体积膨胀，且丢失粗粒度对称性 [pdf:p1 Sec. I] [pdf:p3 Fig. 2] [pdf:p4 Sec. IV-A]。传统动态数据流运行时（如 Orcc）常用的环形缓冲区仅暴露队首与队尾，限制同一 actor 多次激发的数据并行，且跨回绕边界时存在拷贝开销或需 actor 感知模运算 [pdf:p4–p5 Sec. IV-B]。

### 方法机制
本文在基于 MLIR 的编译器 IaRa 中提出“准动态（quasi-dynamic）”调度与内存管理模式：编译期利用 SDF 静态拓扑与速率预计算块尺寸并生成图专用同步结构，运行期通过 OpenMP Tasks 分配线程、通过 libc malloc 动态管理内存，保留多速率图表示 [pdf:p1 Abstract] [pdf:p3 Sec. III] [pdf:p5 Sec. V] [pdf:p8 Sec. V-C]。核心包含两套机制：

1. **虚拟 FIFO（Virtual FIFO）与块对齐求解**：
   - 以按需独立分配的小内存块（block）替代大连续缓冲区，各边共享空闲内存池，生产前分配、全消费后释放 [pdf:p5 Sec. V-A]。
   - actor 间传递指向块内连续子区域的切片（slice），含指针、尺寸与全局递增虚拟偏移 $v$，运行期据此重构下游依赖，支持同一 actor 多次激发乱序并行 [pdf:p5–p6 Sec. V-A]。
   - 编译期插入 `Alloc`/`Free` 节点并兼容原地端口（in-place ports）拷贝消除 [pdf:p6 Sec. V-A]；为保证激发访问连续且不跨分配边界，将含初始延迟的读写链对齐建模为一次丢番图方程组并用 ILP 求解 [pdf:p6–p7 Sec. V-A]。
2. **键控信号量（Keyed Semaphore）自定时同步**：
   - 针对 OpenMP 任务依赖无法处理编译期顺序未知的自定时执行，为每个 actor 维护并发哈希表（采用 `gtl` 分段加锁并行哈希表降竞争）[pdf:p7–p8 Sec. V-B]。
   - 表项以激发序号为键，首个依赖完成时创建并初始化计数器（等于消费 actor 全部输入速率之和），后续依赖填入切片并递减计数，归零时调度激发并销毁表项，实现锁复用与二进制体积仅与原多速率图成正比 [pdf:p7–p8 Sec. V-B]。

### 精确边界条件
- **已验证范围**：共享内存多核 CPU（Intel Core Ultra 5 125H，限前 8 性能核硬件线程，64 GB RAM）上，以 DDFacet 射电天文去网格化（degridder，SKA 大数据集 31,395,840 样本）为基准，在核数 1–8、分块 1–256 范围内对比 Preesm [pdf:p8–p10 Sec. VI–VII]。
- **显式前置条件与适用限制**：
  - 虚拟 FIFO 牺牲了环形缓冲区的连续内存局部性，在低核数、高度规则且细粒度的图上预期不如大环形缓冲区，更适用于粗粒度或内存受限应用 [pdf:p5 Sec. V]。
  - 读写链对齐方程对部分速率与延迟组合无整数解（如 Fig. 7），此时编译失败且须插入拷贝打断原地链 [pdf:p7 Sec. V-A] [pdf:p7 Fig. 7]。
  - 原型直接调用通用组件（libc malloc、OpenMP Tasks、`gtl` 并行哈希表），未做 SDF 底层特化；且双方调度器均未感知系统可用内存上限，高粒度下复杂自动拷贝消除未完全支持 [pdf:p8 Sec. V-C] [pdf:p10 Sec. VII-C]。
- **本文未涵盖或未报告**：
  - 原文未报告 FPGA、DSP 或裸机嵌入式平台实测数据（仅在背景段提及）[pdf:p2 Sec. II] [pdf:p4 Sec. IV-B]。
  - 原文未报告 SKA 小（3,924,480）与中（7,848,960）数据集结果 [pdf:p8–p9 Sec. VI-B]；Sec. VI-A2 提及测量 IaRa ring buffer 调度器 [pdf:p8 Sec. VI-A2]，但 Sec. VII 与 Fig. 8 仅报告单组 `IARA` 结果，未单列 ring buffer 独立数据 [pdf:p9–p10 Sec. VII]。
  - 原文未报告其他基准应用、能耗指标，以及锁竞争与动态分配各自占比的耗时分解 [pdf:p8–p10 Sec. VI–VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
虚拟 FIFO 读写链块尺寸对齐的一次丢番图方程组（用于求解每个块容纳的 actor 激发次数）[pdf:p7 Eq. (1)]：
$$D_{ij} + R_i \alpha_i = R_j \alpha_j \quad \forall e_{ij} \in E$$
$$R_i \beta_i = R_j \beta_j \quad \forall e_{ij} \in E$$
- **变量定义**：$E$ 为共享同一内存块的一条读写链（至少包含 `Alloc`、写 actor、读 actor、`Free` 4 个节点）；$e_{ij} \in E$ 为链中由生产者 $i$ 指向消费者 $j$ 的边；$D_{ij}$ 为边 $e_{ij}$ 的初始延迟 token 数；$R_i, R_j$ 分别为生产者与消费者的端口速率；正整数决策变量 $\alpha_i, \alpha_j$ 表示含初始延迟的首个内存块上各 actor 的激发次数，$\beta_i, \beta_j$ 表示后续无延迟内存块上各 actor 的激发次数 [pdf:p7 Sec. V-A]。
- **求解方式与特例**：编译器可借助简单整数线性规划（ILP）求解 $\alpha, \beta$（文中指出 Hermite 正规形在理论上更高效，但实际读写链规模下 ILP 已足够）；无延迟简单链的最小块尺寸退化为各速率的最小公倍数 [pdf:p7 Sec. V-A]。

### 实验配置
- **基准应用与数据集**：DDFacet 射电天文模拟器的 degridder 阶段（由 Preesm piSDF 模型直接转换至 IaRa 数据流方言，复用相同 C 与 C++ 核心计算内核并去除 Preesm 专属代码）；采用 SKA 大数据集（31,395,840 个可见度样本）[pdf:p8–p9 Sec. VI]。
- **公平性处理**：原 Preesm 实现将 I/O actor 绑定至单核、仅允许 degridding 核使用全核；由于 IaRa 不支持单 actor 核心亲和性约束，实验中移除了 Preesm 的该项限制 [pdf:p8 Sec. VI-A1]。
- **硬件与扫描空间**：Intel Core Ultra 5 125H（4 性能核 + 10 能效核）笔记本、64 GB RAM；为保证一致性，所有测试限定在全部位于性能核上的前 8 个硬件线程 [pdf:p9 Sec. VI-B]。扫描核数 $1, 2, 4, 6, 8$，图像分块粒度（Chunks）覆盖 $1, 2, 4, 8, 16, 32, 64, 128, 256$（对应 Preesm 展开后的 SRDAG 边数为 $17, 31, 45, 73, 129, 241, 465, 913, 1809$）[pdf:p9 Fig. 8]；正文亦提及 512 与 1024 块测试点 [pdf:p9 Sec. VII-A]。
- **度量口径**：编译耗时仅统计调度生成墙钟时间（Preesm C 代码生成 vs IaRa LLVM IR 生成）；最大内存取 GNU `time` 报告的 Maximum RSS（页粒度 4096 字节）；二进制体积重点展示编译器生成的调度目标文件贡献 [pdf:p9–p10 Sec. VII]。

### 核心量化表

**表 1：IaRa 准动态调度器相对 Preesm 静态调度器的总体对比（基于成功运行至 128-chunk 的实例汇总）**

| 评估维度 | 统计口径 | 论文报告结果 | 源页定位 |
|---|---|---|---|
| 编译墙钟时间 | 调度生成时间（至 128-chunk 成功实例平均） | IaRa 平均加速 **12.2x**；IaRa 全程不超过 **1.5 s** | [pdf:p1 Abstract] [pdf:p9 Sec. VII-A] |
| 二进制体积 | 最终可执行文件与调度器目标文件贡献 | IaRa 平均缩小 **4.4x**，且不随图参数变化 | [pdf:p1 Abstract] [pdf:p10 Sec. VII-D] |
| 执行墙钟时间 | 全部成功实例平均相对减速比 | IaRa 平均减速 **1.43x**（摘要四舍五入写 **1.4x**） | [pdf:p1 Abstract] [pdf:p9–p10 Sec. VII-B] |
| 最大常驻内存（RSS） | 成功运行实例的 GNU `time` Max RSS | 两者几乎一致，IaRa 缩小 **1.007x** | [pdf:p10 Sec. VII-C] |
| 大粒度（256 块起）行为 | 内存与启动能力 | Preesm 因静态 BSS 超 64 GB 无法启动；IaRa 可启动但运行中耗尽内存被 OS 终止 | [pdf:p9 Fig. 8] [pdf:p10 Sec. VII-C] |

**表 2：按核数统计的 IaRa 相对 Preesm 平均执行减速比（原文 Table I）[pdf:p10 Table I]**

| 核数（# Cores） | 1 | 2 | 4 | 6 | 8 | All instances |
|---|---|---|---|---|---|---|
| 平均减速比（Avg. slowdown） | 1.03 | 0.96 | 1.63 | 1.77 | 1.61 | 1.43 |

> **原稿口径微差注记**：(1) Abstract 报告执行减速比为 `1.4x` [pdf:p1 Abstract]，Sec. VII-B 与 Table I 报告精确值 `1.43x` [pdf:p9–p10 Sec. VII-B] [pdf:p10 Table I]。(2) Sec. VII-A 正文写称 256、512、1024 块实例因 Preesm 超过 5 分钟编译超时而未画入图中 [pdf:p9 Sec. VII-A]，但 Fig. 8(a)–(e) 及横轴数据表实际包含 256-chunk 实例（SRDAG Edges = 1809），且 Fig. 8(a) 给出了该组 Preesm 的编译耗时柱 [pdf:p9 Fig. 8]。(3) Sec. VIII 结论首句将本文原型误拼为 `quasi-static scheduler`，与全文标题及 Sec. V 定义的 `quasi-dynamic` 不同 [pdf:p5 Sec. V] [pdf:p10 Sec. VIII]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 资产 | 核心展示内容 | 建议回查场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 论文元数据、动机与摘要指标（12.2x、4.4x、1.4x） | 核对出处 DOI 与摘要口径 |
| [pdf:p2] | Sec. II、**Fig. 1** | 动态/静态 MoC 对比；Fig. 1 含 2 延迟的低通滤波 SDF 图 | 核对 SDF 术语与自环延迟 |
| [pdf:p3] | Sec. II-B、III、**Fig. 2** | Fig. 2 多速率向单速率展开；PiMM、piSDF、IaRa、Orcc、Preesm、Spider、Taskgraph | 核对单速率展开与相关工具 |
| [pdf:p4] | Sec. IV、**Fig. 3** | 静态调度扩展性缺陷；Fig. 3 示 3:2 环形缓冲区回绕边界 | 核对环形缓冲区痛点 |
| [pdf:p5] | Sec. IV-B、V（V-A） | 环缓双拷贝策略与自增长；准动态定义、虚拟 FIFO 与局部性权衡 | 核对虚拟 FIFO 适用边界 |
| [pdf:p6] | Sec. V-A、**Fig. 4–5** | Fig. 4 `Alloc`/`Free` 与虚拟偏移 $v$ 乱序时序；Fig. 5 延迟对齐与跨迭代重叠 | 核对切片分裂与并发时序 |
| [pdf:p7] | Sec. V-A/B、**Eq. (1)**、**Fig. 6–7** | Eq. (1) 丢番图方程；Fig. 6 原地 30-token 求解；Fig. 7 无解反例；键控信号量动机 | 核对 Eq. (1) 与无解反例 |
| [pdf:p8] | Sec. V-B/C、VI | 并发哈希表条目生命周期；malloc/OpenMP/gtl 选型；degridder 与公平性设置 | 核对同步机制与移植口径 |
| [pdf:p9] | Sec. VI-B、VII-A/B、**Fig. 8** | 实验平台；Fig. 8 五子图及核数/分块/SRDAG 边数表 | 核对柱状图趋势与 256-chunk 标记 |
| [pdf:p10] | Sec. VII-B–D、VIII、**Table I** | Table I 按核减速比；2 核超线程解释；BSS/RSS 与二进制体积分析；结论 | 核对 Table I 与结论微差 |
| [pdf:p11] | References（[11]–[45]） | 参考文献尾页（SDF、Preesm、IaRa、DDFacet、SKA 等） | 溯源外部工具与文献 |
