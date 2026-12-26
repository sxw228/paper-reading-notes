# DASS: Combining Dynamic & Static Scheduling in High-Level Synthesis

**作者**：Jianyi Cheng, Lana Josipović, George A. Constantinides, Paolo Ienne, John Wickerson
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), Vol. 41, No. 3, pp. 628–641
**年份**：2022
**DOI**：10.1109/tcad.2021.3065902
**Zotero key**：9XPKVH4Z

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题与定位
在 HLS 中，静态调度（SS）在编译期排程，支持算子共享与关键路径优化，但面对运行时分支或变延迟访存时只能保守排程，制约吞吐 [pdf:p1 Sec. I] [pdf:p4 Sec. III-B]；动态调度（DS）用握手数据流电路按输入就绪触发，可提升不规则程序吞吐，但握手开销与难以共享算子致面积增大、频率下降 [pdf:p1 Sec. I] [pdf:p3 Sec. II] [pdf:p4 Sec. III-C]。本文提出动静混合调度框架 DASS，扩展前作 FPGA 2020 会议版，解决静态子模块嵌入动态数据流的封装及 SS 与 DS 共享片上存储问题 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **动静划分**：输入 C++ 默认由 DS 综合；用户以 `#pragma SS II=N`（仅支持流水线类 pragma）将控制简单、延迟固定或低波动且可资源共享的函数标为 SS，其余保留为 DS [pdf:p2 Sec. I] [pdf:p5 Sec. IV-A] [pdf:p8 Sec. V]。
2. **SS 到 DS 接口封装（Wrapper）**：针对 SS 的集中式 FSM 控制口（`ap_ce`、`ap_ready`、`ap_vld`）与 DS 捆绑数据握手口（`pValid`、`valid`、`nReady`、`ready`）不兼容，DASS 自动生成封装 [pdf:p5–p6 Sec. IV-B]：
   - **气泡过滤**：允许 SS 持续流水处理无效输入（气泡），以长度为 $\lceil \text{latency}/\text{II} \rceil$ 的移位寄存器随 `ap_ready` 右移标记有效性（1 有效、0 气泡），仅当 `ap_vld` 与最旧位 `sr(0)` 同高时拉高 `valid` 并执行有效访存 [pdf:p6 Fig. 4]；
   - **双向反压**：`ap_ready` 直连 `ready` 向 DS 前级反压；当 `valid=1` 且 `nReady=0` 时置 `ap_ce=0` 冻结 SS 时钟使能，防止单周期输出丢失 [pdf:p6 Sec. IV-B]；
   - **多输入与多输出**：多输入经 DS 的 Join 组件同步后送入 SS；多输出按路计算 `valid_i` 并汇总反压控制 `ce` [pdf:p5 Table I] [pdf:p7 Sec. IV-B]。
3. **共享存储与无冲突验证**：将 SS 函数内联回顶层送入 DS 编译器（Dynamatic）做多面体静态访存别名分析，生成纯 DS 访存图 [pdf:p7 Fig. 5]：直连 MC 的无冲突节点各自成组，共享同一 LSQ 的潜在冲突节点归入同一最小集合 [pdf:p7–p8 Sec. IV-C]。DASS 仅允许以完整集合划入 SS（含不可预测访存或迭代间依赖的 SS 函数禁用顶层流水、采用顺序调度），避免 SS 黑盒与 DS 冲突 [pdf:p7–p8 Sec. IV-C] [pdf:p8 Sec. V]。共享数组时，在 BRAM 前插入轮询仲裁器（SS 优先级高于 DS）与 MUX，通过控制各模块 `ce` 串行化冲突访存；11 个基准中全部 LSQ 均被移除 [pdf:p8 Fig. 6]。
4. **原型工具链**：前端解析 pragma 拆分 C++，Vivado HLS 综合 SS，Dynamatic 综合 DS；Wrapper Generator 生成封装，Schedule Merger 回填 II 与 latency 至 Dynamatic 后端，Memory Manager 生成共享存储仲裁器并输出 RTL [pdf:p8 Fig. 7] [pdf:p8–p9 Sec. V]。

### 精确边界条件
- **已验证范围**：在 Xilinx `xc7z020clg484`、Vivado 2018.3 综合后报告与 ModelSim 10.6c 仿真下，完成 11 基准（10 适配基准与反例 `bubbleSort`）在三类输入分布下的验证与评估，并分析 `filterSum` 的 II 探索与 `bubbleSort` 反例 [pdf:p9–p13 Sec. VI]。
- **显式前置条件**：仅支持以函数为单位标注 SS，需手写流水线类 pragma 指定划分与 II [pdf:p2 Sec. I] [pdf:p8 Sec. V] [pdf:p12 Sec. VI-C] [pdf:p14 Sec. VII]；SS 运转处理气泡带来额外功耗 [pdf:p6 Sec. IV-B]；封装引入 1 周期延迟，若 SS 因迭代间访存依赖被迫顺序调度（如 `bubbleSort`），性能会劣于纯 SS [pdf:p12–p13 Sec. VI-D]。
- **原文未涵盖或未报告**：未报告 Post-P&R 结果与板级实测 [pdf:p9 Sec. VI]；未报告 BRAM 用量、实测功耗及综合耗时 [pdf:p10 Table II]；未实现自动划分与非流水线类 pragma [pdf:p14 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **封装移位寄存器长度** [pdf:p6 Sec. IV-B]：$L_{\text{sr}} = \lceil \text{latency}/\text{II} \rceil$。
- **多输出握手与反压** [pdf:p7 Sec. IV-B]：$\text{valid}_i = \text{ap\_vld}_i \wedge \text{sr}(0)$，$\text{ce} = \neg \bigwedge_i ((\neg \text{nReady}_i) \wedge \text{valid}_i)$。
- **数据流速率与最优 II** [pdf:p11–p12 Sec. VI-C]：非控制流组件各端口速率相等 $r_{p_i}=r_{s_j}=r \le \min(1/\text{II}_g, 1/\text{II}_{p_i}, 1/\text{II}_{s_j})$；控制流组件满足 $\text{Merge}: r_{\text{out}}=r_{\text{in1}}+r_{\text{in2}}$、$\text{Branch}: r_{\text{in1}}=r_{\text{in2}}=r_{\text{out1}}+r_{\text{out2}}$。含循环携带依赖的 Branch 约束与分支速率为 [pdf:p12 Eq. (1)–(3)]：
  $$1/r_{\text{branch,in1}} \ge \max(\text{II}_{\text{in}},\; \text{II}_{\text{out1}} p_1 + \text{II}_{\text{out2}}(1 - p_1)),\quad r_{\text{out1}} = p_1 r_{\text{in}},\quad r_{\text{out2}} = (1 - p_1) r_{\text{in}}$$
  在 `filterSum` 中设长延迟比例为 $\eta$，由 $\text{II}_1 \ge 1$、$\text{II}_2 \ge 5$ 得 $\text{II}_0 = 1+4\eta$（原稿第 12 页行内不等式曾误印为 $\text{II}_0 \ge 1+4L$），从而导出 $\text{II}_{\text{opt2}} = 1/\eta + 4$（$\eta=0.5$ 时为 6；$\eta=1$ 时为 5）[pdf:p12 Sec. VI-C]。

### 实验配置与基线
SS 用 Vivado HLS（Vivado 2018.3），DS 用 Dynamatic，目标器件 `xc7z020clg484`；周期数与功能验证取自 ModelSim 10.6c，资源与 $F_{\max}$ 取自 Vivado Post-Synthesis 报告 [pdf:p8 Sec. V] [pdf:p9 Sec. VI]。基线为各基准最优 SS 与最优 DS；主评测假设输入分布未知，DASS 采用最坏情况（$\eta=1$）保守最小 II [pdf:p9–p10 Sec. VI]。

### 核心量化结果（Table II 核心指标摘录）
各列按 `SS|DS|DASS` 排布，区间对应不同输入分布，汇总行不含反例 `8 bubbleSort`（完整 Registers 与 Total Cycles 列见原页）[pdf:p10 Table II]：

| 基准 (DASS II) | LUTs | DSPs | $F_{\max}$ MHz | Wall Clock Time $\mu$s |
|---|---|---|---|---|
| 1 `sparseMatrixPower` (299) | 206\|465\|317 | 3\|6\|3 | 64.9\|60.2\|67.8 | 4.7–473\|2.3–498\|2.1–437 |
| 2 `histogram` (1) | 902\|1002\|990 | 3\|3\|3 | 111.4\|111.4\|111.4 | 80.9\|9.0–9.1\|9.0–9.1 |
| 3 `filterSum` (5) | 2209\|7874\|4514 | 17\|79\|23 | 111.4\|77.3\|84.9 | 45.6\|13.2–65.6\|12–59.8 |
| 4 `filterSumIf` (5) | 3352\|12068\|5222 | 31\|152\|37 | 111.4\|73.2\|85.0 | 45.6\|13.9–69.3\|12–59.8 |
| 5 `getTanh` (11) | 3768\|6154\|4072 | 6\|12\|6 | 42.4\|64.7\|45.2 | 1298.7\|38.8–1.02k\|55.5–243 |
| 6 `getTanh(double)` (1) | 2272\|2453\|2579 | 50\|50\|50 | 111.4\|111.4\|111.4 | 341.2\|9.1–9.3\|9.1–9.4 |
| 7 `BNNKernel` (303&402) | 306\|1250\|664 | 3\|9\|3 | 143.3\|61.1\|112.8 | 215.7\|498\|270 |
| 8 `bubbleSort` (3，反例) | 91\|785\|829 | 0\|0\|0 | 224.2\|64.4\|58.6 | 8.92k\|15.5k–31.0k\|17.1k–42.6k |
| 9 `LFK7` (4) | 1466\|6620\|3179 | 14\|40\|10 | 120.0\|46.1\|45.0 | 83.7\|31.7\|32.5 |
| 10 `distSum` (10&10&10) | 1746\|11068\|4807 | 12\|128\|28 | 120.0\|78.2\|82.6 | 167.2\|139.4\|132.0 |
| 11 `getIntersection` (4&13) | 2241\|4788\|2832 | 5\|39\|19 | 120.0\|83.8\|108.1 | 1.3\|1.1–1.3\|0.9–1.0 |
| **归一化几何均值（不含 8）** | **1\|2.48\|1.52** | **1\|2.65\|1.08** | **1\|0.89\|0.92** | **1\|0.51–1.04\|0.34–0.73** |

- **其余两列几何均值（不含 8）**：Registers 为 `1|3.34|1.6`，Total Cycles 为 `1|0.29–0.76|0.29–0.61` [pdf:p10 Table II]。
- **原稿汇总口径并列注记**：除 `Table II` 几何均值外 [pdf:p10 Table II]，Sec. VI-B 正文述 10 基准上 DS 为 0.51×–0.85× 时间与 3.03× 面积，DASS 为 0.38×–0.63× 时间与 1.68× 面积 [pdf:p11 Sec. VI-B]；摘要与引言称获 DS→SS 省面积的 74% 与 SS→DS 提速的 135% [pdf:p1 Abstract] [pdf:p2 Sec. I]；结论称相对 DS 省面积 45%、相对 SS 获 1.98× 加速 [pdf:p13–p14 Sec. VII]。
- **个案要点**：`filterSum` 纯 SS 将 II 从 5 增至 7 降 LUT 28% 但延迟增 39% [pdf:p11 Sec. VI-C]；DASS 取 `II_opt` 位于各分布曲线拐点 [pdf:p11 Fig. 9]。`bubbleSort` 纯 SS 最优，DASS 因顺序调度与封装 1 周期延迟在时间与 LUT 上均劣于 SS [pdf:p10 Table II] [pdf:p13 Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I, Fig. 1 | 题录与 SS、DS、DASS 面积—时间概念图 | 核对题名与总论点 |
| [pdf:p2] | Sec. I–II, Fig. 2 | 相对 FPGA 2020 扩展；`filterSum` 代码与排程甘特图 | 直看循环依赖与气泡 |
| [pdf:p3] | Sec. II, Fig. 3 | SS 集中式 FSM 与 DS 及函数 `g` 替换为 SS 对比 | 核对算子共享机制 |
| [pdf:p4] | Sec. III-A–C | HLS 调度背景（CDFG、SDC、Dynamatic 与 LSQ） | 查证相关工作脉络 |
| [pdf:p5] | Table I, Sec. III-D, IV-A–B | **图像表** Table I（Merge、Fork、Join、Branch）；适用条件 | 核对 DS 基础组件 |
| [pdf:p6] | Sec. IV-B, Fig. 4 | DS 握手口与 SS 封装图（移位寄存器、`ap_ce` 冻结） | 核查气泡过滤与反压 |
| [pdf:p7] | Sec. IV-B–C, Fig. 5 | 多端口公式；纯 DS 访存图（MC、LSQ、BRAM）与分组 | 核对访存冲突分组 |
| [pdf:p8] | Sec. IV-C, V, Fig. 6–7 | 共享存储仲裁器与 MUX；pragma 示例与工具流 | 核查仲裁与工具集成 |
| [pdf:p9] | Sec. V–VI-A, Fig. 8 | 11 基准归一化面积—时间箭头图；实验配置与 1–8 基准 | 直看各基准象限迁移 |
| [pdf:p10] | Table II, Sec. VI-A–B | **图像大表** Table II（11 基准全量指标）；9–11 基准 | **必看**：文本层无数据 |
| [pdf:p11] | Sec. VI-B–C, Fig. 9 | 10 基准正文口径；`filterSum` 不同 $\eta$ 与 II 曲线 | 核对 II 拐点与口径 |
| [pdf:p12] | Sec. VI-C–D, Fig. 10, Eq. (1)–(3) | 边速率与 II 约束图；Branch 约束与 $\text{II}_{\text{opt2}}$ 推导 | 核对推导与排版笔误 |
| [pdf:p13] | Sec. VI-D, VII, Fig. 11 | `bubbleSort` 反例与图（正文称对数轴实为线性）；结论 | 核查失效机理与坐标 |
| [pdf:p14] | Sec. VII, Refs, Biographies | 结论尾段（45% 省面积、1.98× 加速）、引文与作者简介 | 查证引文与局限表述 |
