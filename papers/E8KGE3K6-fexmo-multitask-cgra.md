# FexMo: Enabling Fuse Execution Mode for Multi-task CGRAs

**作者**：Yufei Yang, Chenhao Xie, Chuliang Guo, Liansheng Liu, Xiyuan Peng, Datong Liu, Yu Peng
**出处**：58th IEEE/ACM International Symposium on Microarchitecture (MICRO ’25)
**年份**：2025
**DOI**：10.1145/3725843.3756019
**Zotero key**：E8KGE3K6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：传统粗粒度可重构阵列（CGRA）多任务执行多采用固定或自适应空间分区，将阵列切分为子阵列分配给各任务，忽视时间维度空闲周期；受无寄存器堆、访存冲突等架构约束影响，分区模式易产生流水气泡、增大启动间隔（II）并降低 tile 时间利用率 [pdf:p1–p3 Sec. 1–2.2]。多任务融合共享整个阵列（fuse execution mode）可提升时间利用率与吞吐，但带来两项障碍 [pdf:p2 Sec. 1] [pdf:p3–p4 Sec. 2.3]：
1. **架构层强制同步阻塞**：时空 CGRA 各 tile 同步从配置存储器（Cfg Mem）取指，任一任务在一级片上草稿存储器（SPM）发生 load（LD）缺失时，全局停顿会阻塞其余共执行任务；若继续推进则会传播错误结果并浪费动态功耗 [pdf:p3–p4 Sec. 2.3.1, Fig. 4]。
2. **映射器层跨 DFG 调度失衡**：现有映射器顺序映射各任务数据流图（DFG），缺乏跨 DFG 协同调度约束，导致多任务节点在 II 内各模周期分布不均，迫使模路由资源图（MRRG）扩大 II [pdf:p4 Sec. 2.3.2, Fig. 5]。

**方法机制（架构与映射器协同设计）**：
- **访存监控器（Memory Access Monitor）**：挂接于一级 SPM 各存储体（bank）旁，为每 bank 维护按任务分位的状态寄存器（1 为 LD hit，0 为 LD miss），对各 bank 状态按位与（AND）生成窄位宽集中控制信号 `Ctrl`（位宽等于并发任务数，4 任务仅 4 bit）广播至全部 tile [pdf:p4–p5 Sec. 3.1, Fig. 6(a)–(b)]。
- **周期级分布式检查点、配置覆写与门控时钟**：每个 tile 为功能单元（Func units）与路由交叉开关（Routing xbar）的寄存器增配按任务隔离的检查点寄存器 `TaskCkptReg[i]`（时序写、组合读），保存上一周期操作数（`OPRD`）与配置地址（`CfgAddr`） [pdf:p5 Sec. 3.2, Fig. 6(c)]。某任务 LD 缺失后，下一周期上升沿置 `Ctrl` 对应位为 0 并保存上下文，经组合逻辑生成门控时钟 `gClk`（恒定高电平 1）锁定检查点并省电；配置照常递增使其余任务无阻塞执行 [pdf:p5–p6 Sec. 3.2–3.3, Fig. 7]。缺失期间，若当前 `Config.TaskID` 对应任务缺失且 `Config.addr` 与检查点 `CfgAddr` 不匹配（`Retry = 0`），则将配置覆写为 `NOPs` 并门控对应 tile；模周期回卷至相同 `CfgAddr`（`Retry = 1`）时重载上下文重试 LD，命中后下一周期恢复并清空检查点 [pdf:p5–p6 Fig. 6(c), Fig. 7]。状态寄存器将集中控制关键路径减半 [pdf:p6 Sec. 3.4]。
- **FexMo-Mapper**：① *Inter-DFGs Co-Scheduling（Algorithm 1）*：统计各任务 DFG 在给定 II 下各模周期节点数 `schedNodeCnts`，循环移位枚举所有 $II^{\#Tasks-1}$ 种相对偏移，以总节点数相邻差分均值 `avgDiff` 最小者为 `optimalSchedCase` [pdf:p6–p7 Sec. 4.1, Alg. 1, Fig. 8]；② *Utilization-Aware Heuristic Mapping（Algorithm 2）*：从 `max(ResMII, RecMII)` 起步，调用 Algorithm 1 并构建 MRRG，综合静态路由代价（SRC）、已用邻接资源代价（UARC）与访存资源代价（MRC，约束仅最左列 tile 访存）选最小代价 tile，严格按 `optimalSchedCase` 调度布线，失败则 II 加 1 重启 [pdf:p7 Sec. 4.2, Alg. 2]。

**精确边界条件**：
- **已验证范围**：16 个 PolyBench 静态控制流内层循环核构造的 16 组双任务与 16 组四任务组合 [pdf:p7–p8 Sec. 5.1, Table 1–2]；4×4/5×5/6×6 网格（SPM 16/20/24 KB），性能仿真覆盖 4×4（2/4 任务）与 6×6（2 任务） [pdf:p8–p9 Sec. 5.2–5.3, Fig. 9]；硬件开销基于 OpenCGRA 衍生 Verilog 与 ASAP7 7-nm PDK 综合布局布线（支持 4 任务） [pdf:p8–p10 Sec. 5.2.1, Sec. 6.2, Table 4–5]。
- **显式前置条件**：面向无本地寄存器堆（或同类复用约束）、仅最左列 tile 访存的同步配置驱动时空 CGRA [pdf:p3 Sec. 2.2] [pdf:p7 Sec. 4.2]；目标为 2–4 并发任务的低功耗嵌入式 SoC [pdf:p11 Sec. 7.1.1]；更大规模建议经 NoC 互联多个 4×4 CGRA 横向扩展（scale out），而非放大单片阵列至 8×8/16×16（防集中 `Ctrl` 成关键路径及映射解空间指数膨胀） [pdf:p11 Sec. 7.2]。
- **本文未涵盖或未报告**：不同任务执行速率差异引起的动态启停与配置在线切换明确属本文范围之外 [pdf:p11 Sec. 7.1.2]；功耗与面积报告明确不含 SPM（SRAM 宏） [pdf:p8 Sec. 5.3.2] [pdf:p10 Sec. 6.2.2]；未在真实硅片或 FPGA 实测，性能由 Python 周期精确仿真器结合 Gem5 L1 缺失率建模 [pdf:p8 Sec. 5.2.1]；未报告各算例具体 Gem5 L1 缺失率、L2/DDR 访存延迟参数及映射器宿主机 CPU 配置。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 调度枚举数与均衡度评分（Alg. 1）：`#schedCases = II^(#Tasks - 1)`，`avgDiff[i] = sum(diff(schedTotalNodeCnts[i])) / (II - 1)`，其中 `diff` 为沿模周期的相邻节点数差值（伪代码未显式写绝对值，Fig. 8 示例取非负差如 `6-2=4`、`4-4=0`） [pdf:p6–p7 Alg. 1, Fig. 8]。
- 初始启动间隔（Alg. 2）：`ResMII = (#nodes in DFGs) / (#tiles in cgraArch)`，`RecMII = AnalyzeMaximumRecurrenceEdges(DFGs)`，`II = max(ResMII, RecMII)` [pdf:p7 Alg. 2]。

**实验配置与基线**：
- **基准**：PolyBench 4.2.1 选 16 核（Linear algebra 8 个、Stencil 6 个、Medley 2 个），相邻组合构成 16 组 2-Task 与 16 组 4-Task 用例 [pdf:p7–p8 Sec. 5.1, Table 1–2]。
- **对比对象**：执行模式对比 `PartitionBase`（基于 DRIPS [40] 空间分区，缺失阻塞）、`FuseBase`（朴素融合，无检查点，缺失阻塞）与 `FexMo`（均含门控时钟）；映射器对比 `MapperBase`（LLVM + CGRA-Mapper [39] 顺序映射）与 `FexMo-Mapper`（将 Alg. 1–2 集成至 `Mapper.cpp`） [pdf:p8 Sec. 5.2, Table 3]。
- **工具链**：扩展 OpenCGRA Python 周期精确仿真器 [44] 输出吞吐、时间利用率与门控周期；Gem5 [2] 以等容量 L1 数据缓存缺失率模拟 SPM 缺失率；OpenCGRA [45] 生成 4×4/5×5/6×6（SPM 16/20/24 KB）Verilog，经 ASAP7 7-nm PDK [14]、Synopsys Design Compiler 与 Cadence Innovus 综合布局布线 [pdf:p8 Sec. 5.2.1]。

**核心量化结果（吞吐、利用率、能效与映射性能，16 算例均值）**：

| 场景 | PartitionBase 利用率 | FuseBase/FexMo 利用率 | FuseBase 吞吐 | FexMo 吞吐 | FexMo 能效 | FexMo-Mapper 质量 | MapperBase 耗时(s) | FexMo-Mapper 耗时(s) |
|---|---|---|---|---|---|---|---|---|
| 4×4 (2 Tasks) | 33.7% | 75.4% | 1.84× | 2.07× | 1.24× | 2.17× | 10.81 | 17.09 |
| 4×4 (4 Tasks) | 51.7% | 81.9% | 1.25× | 1.67× | 1.07× | 4.11× | 159.70 | 96.64 |
| 6×6 (2 Tasks) | 26.1% | 64.8% | 1.97× | 2.24× | 1.35× | 1.89× | 3.56 | 7.22 |
| **三场景均值** | **差值 +36.9%** | — | **1.69×** | **1.99×** | **1.22×** | **2.72×** | **58.02** | **40.32** |

*注*：吞吐与能效以 PartitionBase 为 1.0×，映射质量以 MapperBase 为 1.0×（II 越小越高） [pdf:p9–p11 Sec. 6.1–6.3, Fig. 9–11]。动机预实验（4×4、2/3/4 核、CGRA-Mapper）显示融合模式平均提升利用率 17.7%、改善 II 24.9% [pdf:p3 Sec. 2.2, Fig. 3]。

**硬件实现开销（ASAP7 7-nm，支持 4 任务，不含 SPM）**：

| 规模 | 频率 (MHz) | 总功耗 (mW) | 检查点功耗 (mW) | 监控器功耗 (mW) | 总面积 (mm²) | 检查点面积 (mm²) | 监控器面积 (mm²) |
|---|---|---|---|---|---|---|---|
| 4×4 | 434 | 88.1 | 32.4 | 0.035 | 2.99 | 1.6E-2 | 1.5E-5 |
| 5×5 | 434 | 132.9 | 50.6 | 0.042 | 4.65 | 2.6E-2 | 1.8E-5 |
| 6×6 | 434 | 186.9 | 72.9 | 0.048 | 6.67 | 3.7E-2 | 2.2E-5 |

*注*：检查点寄存器平均占总功耗 37.9%（4 任务需 4 倍原寄存器且每周期采样），平均占总面积 0.55% [pdf:p9–p10 Sec. 6.2, Table 4–5]。

**原稿口径微差注记**：
- 摘要称映射在 1 分钟内完成 [pdf:p1 Abstract]（对应三场景均值 40.32 s [pdf:p11 Sec. 6.3.1]），但 4×4（4 Tasks）单场景均值为 96.64 s [pdf:p10 Fig. 10] [pdf:p11 Sec. 6.3.2]，Sec. 7.1.1 写作几分钟内 [pdf:p11 Sec. 7.1.1]。
- Sec. 3.1 称 `bit 0` 为 Task 1、`bit 1` 为 Task 2，而 Fig. 6(b) 真值表与 Fig. 7 中 `Ctrl = "01"` 表示 Task 1 Miss / Task 2 Hit（左位对应 Task 1）；另 Sec. 3.4 正文写作 `Task 0`，Fig. 7 编号为 `Task 1`/`Task 2` [pdf:p5–p6 Sec. 3.1, Sec. 3.4, Fig. 6(b), Fig. 7]。
- Fig. 11 中 4×4（4 Tasks）在 Case 9–11 等个别算例归一化能效略低于 1.0，均值 1.07× [pdf:p10 Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与视觉资产 | 核心事实与内容 | 建议回查场景 |
|---|---|---|---|
| [pdf:p1] | 首页元信息、Abstract、Sec. 1 | 题名、作者单位、MICRO ’25 出处与 DOI、全文核心指标与问题引入 | 核对引用元数据与摘要数字 |
| [pdf:p2] | Sec. 1（续）、Sec. 2.1、Fig. 1 | 贡献清单；Fig. 1 示三级存储、经典 tile 结构、LLVM→DFG→Mapper 流程与 II=4 执行 | 核对基线 tile 结构与存储层级 |
| [pdf:p3] | Sec. 2.1–2.3.1、Fig. 2–3 | Fig. 2 对比 2×2 分区（II=3）与融合（II=2）；Fig. 3 示 2/3/4 核预实验 II 与利用率 | 查融合消除气泡动机与预实验 |
| [pdf:p4] | Sec. 2.3.1–3.1、Fig. 4–5 | Fig. 4 对比 Block/Unblock/FexMo 缺失处理；Fig. 5 对比朴素（II=3）与协同调度（II=2）MRRG | 核对两大挑战的周期因果与 MRRG |
| [pdf:p5] | Sec. 3.1–3.3、Fig. 6(a)–(c) | Fig. 6 示整体架构、多 bank 监控器 AND 树与 `Ctrl` 真值表、tile 检查点/门控/`NOPs` 覆写电路 | 核对硬件电路改动与 `Ctrl` 位序 |
| [pdf:p6] | Sec. 3.3–4.2、Fig. 7、Alg. 1 | Fig. 7 示双任务 II=4 单 tile 周期 0–5 状态转移；关键路径分析；Alg. 1 协同调度伪代码 | 核查逐周期重试时序与 Alg. 1 |
| [pdf:p7] | Sec. 4.2–5.1、Fig. 8、Alg. 2、Table 1 | Fig. 8 示循环移位与 `avgDiff` 示例；Alg. 2 启发式映射伪代码；Table 1 16 个 PolyBench 核 | 核对映射流程、代价函数与核清单 |
| [pdf:p8] | Sec. 5.1–5.3、Table 2–3 | Table 2 示 32 组多任务组合；Table 3 汇总执行模式与映射器特性；仿真与 ASAP7 流程 | 核对多任务组合与实验工具链 |
| [pdf:p9] | Sec. 5.3.3–6.2.1、Fig. 9、Table 4 | Fig. 9 示三场景 16 算例吞吐柱图与利用率折线；Table 4 示 4×4/5×5/6×6 功耗分解 | 核对单算例吞吐/利用率与功耗 |
| [pdf:p10] | Sec. 6.2.1–6.3.1、Fig. 10–11、Table 5 | Fig. 10 示映射质量与耗时；Fig. 11 示归一化能效折线；Table 5 示面积分解；频率 434 MHz | 核对映射耗时、能效低点与面积 |
| [pdf:p11] | Sec. 6.3.1–8.1 | 任务数/规模对映射影响；2–4 任务适用性、动态启停边界、NoC scale-out；空间分区相关工作 | 核对可扩展性与动态切换边界 |
| [pdf:p12] | Sec. 8.2–9、Ack.、Refs [1–20] | CGRA 映射器分类综述；全文结论；基金资助与参考文献前 20 条 | 核对映射器综述与结论口径 |
| [pdf:p13] | Refs [20–54] | 参考文献第 20–54 条（OpenCGRA、DRIPS、MultiSky、ASAP7、PolyBench 等） | 追溯基线与工具链文献 |
| [pdf:p14] | Refs [54–57] | 参考文献第 54–57 条及尾页 | 追溯剩余参考文献 |
