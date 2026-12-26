# From C/C++ Code to High-Performance Dataflow Circuits

**作者**：Lana Josipović, Andrea Guerrieri, Paolo Ienne
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, Vol. 41, No. 7, pp. 2142–2155（2021 年 8 月在线发表，2022 年 7 月刊出）
**年份**：2022
**DOI**：10.1109/tcad.2021.3105574
**Zotero key**：QFHAXC9H
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统高层次综合（HLS）工具依赖编译期静态调度，固定每条操作的执行周期 [pdf:p1 Abstract, Sec. I]。面对编译期不可判定的潜在访存依赖、数据相关控制流（如循环内条件分支引入的跨迭代依赖）或长延迟控制决策时，静态调度被迫保守预留周期或放弃流水线，限制并行度 [pdf:p1–p2 Sec. I–II, Fig. 1]。本文提出从 C/C++ 自动综合完全同步的动态调度数据流电路的方法及开源编译器 Dynamatic，在运行时依据实际控制流、操作延迟与访存地址动态调度 [pdf:p1 Abstract, Sec. I] 及 [pdf:p10 Sec. VI]。

### 方法机制
1. **延迟不敏感数据流单元**：基于同步握手协议（数据通道配双向 `valid`/`ready` 信号），定义 9 类控制原语：`fork`（任一后继就绪即发，全部接收后再接新令牌）、`lfork`（全后继同时就绪才发）、`join`（多输入同步）、`branch`（按条件分发）、`merge`（非确定性多选一）、`mux`（受控确定性多选一）、`cmerge`（合并并输出所选输入序号）、`source`（恒有效）与 `sink`（恒就绪丢弃），配合标准运算单元建构电路 [pdf:p3 Sec. III-A, Fig. 3]。
2. **控制流与数据流耦合（Algorithm 1）**：从 SSA 形式 LLVM IR 的 CFG 与 DFG 出发，通过活跃性分析求各基本块（BB）的 live-in/live-out，在每块为每个 live-in 置 `merge`、为每个 live-out 置 `branch`，使令牌严格沿控制流仅在直接前驱/后继 BB 间传递，避免跨块直连造成的令牌堆积死锁与循环内饥饿 [pdf:p4–p5 Sec. III-B, Fig. 4, Algorithm 1]。
3. **确定性保障与常量触发**：针对 SSA `phi` 节点因前驱分支延迟差导致普通 `merge` 乱序的问题，将 `phi` 对应 `merge` 替换为 `mux`，并构建贯穿全 CFG 的无数据顺序控制网络，经各 BB 的 `cmerge` 向 `mux` 传递严格程序顺序 [pdf:p5–p6 Sec. III-C, Fig. 5–6]。该结构保证执行确定性、单环至多 1 令牌与无环路径严格保序 [pdf:p6 Sec. III-C]。对无输入操作（如常地址/常数据 `store`），须将至少一常量接至顺序控制网络以防非活跃 BB 误触发；若运算单元已由 live-in 触发，常量可用 `source` 简化 [pdf:p6 Sec. III-D, Fig. 7]。
4. **缓冲区与性能 MILP 优化（Algorithm 2）**：非透明缓冲（`N-buff`）断组合路径并加 1 周期延迟，透明缓冲（`T-buff`）可直通不增周期但增旁路多路器延迟 [pdf:p6–p7 Sec. IV-A, Fig. 8]。任意通道插缓冲不改功能，但防死锁须满足：每条组合环至少含 1 个非透明缓冲，且至少 2 槽（1 令牌 + 至少 1 气泡，如 `N2-buff`）[pdf:p7 Sec. IV-B–C, Fig. 9]。性能优化先剖析并用 ILP 提取性能关键无选择子图，再用基于 Petri 网理论的 MILP 在目标周期约束下联合配置缓冲位置与容量（小 `N-buff` 控关键路径、大 `T-buff` 消慢路径背压），并可识别低利用率单元实现无死锁共享 [pdf:p7–p8 Sec. IV-D, Fig. 10, Algorithm 2]。
5. **乱序访存与 LSQ**：编译期无法消歧的访存接入类处理器加载-存储队列（LSQ），差异在于须由顺序控制网络显式按程序顺序传入各 BB 分配信号 [pdf:p8–p9 Sec. V, Fig. 11–12]。通往 LSQ 的分叉须用 `lfork` 且连线禁止插缓冲，以防分配乱序 [pdf:p9–p10 Sec. V, Fig. 13]。静态可消歧访存则拆接独立 LSQ 或简单仲裁器 [pdf:p9–p10 Sec. V] 及 [pdf:p11 Sec. VII-A]。
6. **端到端工具流（Dynamatic）**：C/C++ 经 Analyze、Elaborate、Clang/LLVM `opt` 与自定义 pass 生成数据流 DOT 网表，经 COIN-OR Cbc MILP 插缓冲，由 `dot2vhdl` 结合按目标 FPGA 静态时序表征的元件库输出 VHDL 并封装为 AXI 加速器 IP [pdf:p10 Sec. VI, Fig. 14]。

### 精确边界条件
- **已验证范围**：7 个小型内核（3 访存依赖、2 不规则控制流、2 规则内核），在 ModelSim 仿真与 Vivado 布局布线后时序/资源分析下对比启用流水线的 Vivado HLS；工具流支持 Xilinx 与 Intel FPGA，实测数据来自 Vivado 流程 [pdf:p10–p12 Sec. VI–VII, Table I, Fig. 15]。
- **显式前置条件**：双方均未启用循环展开，动态设计复用与 Vivado 相同的算术单元（配握手封装）与 RAM 块 [pdf:p11 Sec. VII-A]；MILP 缓冲优化依赖应用剖析及目标 FPGA 元件库时序表征 [pdf:p8 Algorithm 2] 及 [pdf:p10 Sec. VI]。
- **本文未涵盖或未报告**：推测执行 [34] 与跨 BB 令牌旁路优化划出本文范围 [pdf:p1 Sec. I] 及 [pdf:p5 Sec. III-B]；MILP 具体数学约束式与 LSQ 内部队列分配细节省略并指向前作 [36]、[32] [pdf:p8–p9 Sec. IV-D, Sec. V]；未报告具体 FPGA 器件型号、BRAM 数、功耗、编译/MILP 耗时，以及 Table I 各基准的精确迭代次数与输入数据依赖率 [pdf:p11–p12 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

### 关键算法与结构准则（原文无编号公式）
原文无带编号数学方程，核心形式化定义为两套算法与无死锁准则：
- **Algorithm 1**：输入 `(CFG, DFG)`，经 `LivenessAnalysis(CFG)` 得各块 `liveIns`/`liveOuts`，遍历每块创建 `merge`/`branch` 并仅连至块内操作及直接后继块 `merge` [pdf:p5 Algorithm 1]。
- **Algorithm 2**：输入 `(CFG, DFG)`，先 `ProfileApplication` 与 ILP `ExtractCycles` 得无选择子图 `subgraph(c)`，再构建 `ThroughputConstraints` 与 `PeriodConstraints(u, e)`，调用 `MILP(th, cp, CP_target)` 输出各通道缓冲容量与透明性 [pdf:p8 Algorithm 2]。
- **无死锁必要条件**：单环恰含 1 令牌；每条组合环须至少含 1 个非透明缓冲且至少 2 个槽位（1 令牌 + 至少 1 气泡，如 `N2-buff`）[pdf:p6–p7 Sec. III-C, Sec. IV-C, Fig. 9]。

### 实验配置
静态基线为 Vivado HLS（2018），启用循环流水线、不做展开；动态电路由 Dynamatic（LLVM + COIN-OR Cbc 2.9.9 + VHDL 元件库）生成，复用相同算术单元（配握手封装）与 RAM 块 [pdf:p10–p11 Sec. VI–VII-A] 及 [pdf:p13 Ref. 22]。ModelSim（2016）仿真测平均循环启动间隔 `II_avg`，Vivado 布局布线后时序分析得关键路径 `CP` 与总执行时间，并统计 CLB Slices、LUTs、FFs 与 DSPs；具体 FPGA 型号未报告 [pdf:p11 Sec. VII-A]。

### 核心量化表（核自源 PDF 第 11 页 Table I）

| 基准内核 | 类别 | `II_avg` (S/D) | `CP` ns (S/D) | 执行 us (S/D) | Slices (S/D) | LUTs (S/D) | FFs (S/D) | DSPs (S/D) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Histogram | 访存依赖 | 13.0 / 2.3 | 3.5 / 4.9 | 45.5 / 11.1 | 129 / 220+1073 | 254 / 4294 | 510 / 2033 | 2 / 2 |
| Matrix power | 访存依赖 | 13.0 / 2.7 | 3.4 / 4.9 | 16.8 / 4.9 | 200 / 295+1020 | 340 / 4463 | 735 / 2055 | 5 / 5 |
| Matching | 访存依赖 | 16.0 / 9.0 | 3.3 / 5.1 | 21.1 / 18.4 | 141 / 296+104 | 336 / 1087 | 446 / 1084 | 0 / 0 |
| If loop add | 不规则控制 | 10.0 / 1.1 | 3.2 / 5.0 | 32.0 / 5.5 | 141 / 393 | 315 / 960 | 525 / 1318 | 2 / 4 |
| If loop mul | 不规则控制 | 7.0 / 1.1 | 3.2 / 5.2 | 22.4 / 5.5 | 177 / 348 | 334 / 892 | 655 / 1127 | 5 / 5 |
| FIR | 规则内核 | 1.0 / 1.0 | 2.9 / 3.5 | 2.9 / 3.5 | 47 / 221 | 83 / 575 | 176 / 628 | 3 / 3 |
| Matvec | 规则内核 | 1.0 / 1.0 | 3.2 / 4.0 | 2.9 / 3.6 | 63 / 309 | 119 / 903 | 221 / 699 | 3 / 3 |

- 注：表中 S=静态 Vivado HLS，D=动态 Dynamatic；前 3 项动态 Slices 为“内核 + LSQ”之和 [pdf:p11 Table I]。动态 II 随输入依赖率变化（全依赖时退化至静态 II）；`If loop add` 动态版因高吞吐不复用加减器（4 vs. 2 DSP），`If loop mul` 双方同为 5 DSP；`FIR` 与 `Matvec` 均达 `II_avg = 1.0`，因握手开销致 CP 与面积增加，在 Fig. 15 中被静态设计 Pareto 支配 [pdf:p11–p12 Sec. VII-C, Fig. 15]。
- **文本层异常注记**：源 PDF 文本提取层完全缺失第 11 页 Table I 表格内容，上表全部数值均自第 11 页高清页图目视录入 [pdf:p11 Table I]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与核心资产 | 内容摘要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| `[pdf:p1]` | 标题、摘要、Sec. I–II | IEEE TCAD 2022 刊出信息、作者资助、动静态 HLS 权衡与全文结构 | 核对出处、DOI 与范围界定 |
| `[pdf:p2]` | Fig. 1、Sec. II–II-A | 示例 C 代码（Fig. 1(a)）及静态流水线/顺序 FSM/动态调度时序对比（Fig. 1(b)–(d)） | 直观对比静态保守调度与动态重叠 |
| `[pdf:p3]` | Fig. 2、Fig. 3、Sec. III-A | Fig. 1(a) 对应数据流电路（Fig. 2）与 9 类握手原语符号及语义（Fig. 3） | 核对握手原语定义与示例电路连接 |
| `[pdf:p4]` | Fig. 4、Sec. III-B | 跨 BB 直连与循环不变变量直连致失配/饥饿反例及 `merge`/`branch` 耦合修正 | 回查令牌守恒与控制-数据耦合机制 |
| `[pdf:p5]` | Algorithm 1、Fig. 5、Sec. III-B–C | 控制流耦合伪代码；BB 旁路边界说明；`phi` 节点分支延迟差致乱序反例 | 核查控制流转换算法与 `phi` 乱序 |
| `[pdf:p6]` | Fig. 6、Fig. 7、Sec. III-C–D | 顺序控制网络与 `cmerge`/`mux` 保序（Fig. 6）、三项确定性性质；常量触发（Fig. 7） | 核对确定性网络与常量触发连接 |
| `[pdf:p7]` | Fig. 8、Fig. 9、Sec. IV-A–D | 1 槽非透明 vs. 5 槽透明缓冲（Fig. 8）；环路死锁与 `N2-buff` 无死锁对比（Fig. 9） | 回查缓冲透明性与无死锁两槽条件 |
| `[pdf:p8]` | Fig. 10、Algorithm 2、Sec. IV-D | `CP = 4 ns`、`II = 1` 缓冲优化前后电路对比（Fig. 10）；ILP/MILP 优化流程 | 核查 `N-buff`/`T-buff` 协同优化实例 |
| `[pdf:p9]` | Fig. 11、Fig. 12、Sec. V | LSQ 接收 BB 分配信号示意（Fig. 11）及内部架构与处理器 LSQ 差异（Fig. 12） | 查阅数据流 LSQ 独有 BB Allocator |
| `[pdf:p10]` | Fig. 13、Fig. 14、Sec. V–VI | LSQ 误连（`fork`/插缓冲）vs. 正连（无缓冲 `lfork`）；Dynamatic 编译流（Fig. 14） | 核对 LSQ 保序约束与端到端工具链 |
| `[pdf:p11]` | Table I、Fig. 15、Sec. VII-A–C | 7 基准时序与资源对比表（纯图元未进文本层）及归一化 Slices-时间散点图 | 精确引用实验数值与 Pareto 分布必看 |
| `[pdf:p12]` | Sec. VII-C、Sec. VIII | LSQ 容量对 CP/Slices 影响、DSP 复用归因；静态/混合 HLS 与数据流相关工作 | 核查开销归因与相关文献差异 |
| `[pdf:p13]` | Sec. VIII–IX、Refs [1]–[22] | 粗/细粒度数据流 HLS 对比、全文结论及前半参考文献 | 核对粗/细粒度界限与引文 |
| `[pdf:p14]` | Refs [23]–[55]、作者简介 | 后半参考文献（含前作 [30]–[36]）与作者简历 | 追踪 LSQ [32]、MILP [36] 等前作 |
