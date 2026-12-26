# CRUSH: A Credit-Based Approach for Functional Unit Sharing in Dynamically Scheduled HLS

**作者**：Jiahui Xu, Lana Josipović
**出处**：Proceedings of the 30th ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 1 (ASPLOS '25), March 30–April 3, 2025, Rotterdam, Netherlands（ACM 会议论文，附 ETH Library 封面页）
**年份**：2025
**DOI**：10.1145/3669940.3707273
**Zotero key**：QGBJPJEI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
动态调度 HLS 将 C/C++ 编译为基于 valid-ready 握手的数据流电路，适合不规则控制流与动态访存，但 FPGA 资源（尤其是稀缺 DSP）开销高 [pdf:p2 Sec. 1] [pdf:p10 Sec. 6]。数据流电路中朴素共享功能单元会产生两类死锁：(1) 包装器与后继交互引发队头阻塞（head-of-line blocking）死锁 [pdf:p4 Sec. 3]；(2) 固定顺序仲裁忽略前驱依赖引发死锁 [pdf:p5–p6 Sec. 4.2]。此前全令牌序方案（In-order，文献 [33]）限制乱序访问导致部分场景 II 劣化、需反复解 MILP 耗时高，且依赖基本块（BB）组织，难以直接用于无 BB 数据流架构 [pdf:p4–p5 Sec. 3] [pdf:p12–p13 Sec. 6.5]。

### 方法机制（CRUSH）
CRUSH 提出模块化、局部化且与控制流无关的信用（credit）共享方案 [pdf:p5 Sec. 4] [pdf:p6 Sec. 4.3] [pdf:p7–p9 Sec. 5]：
1. **信用流控防队头阻塞**：为共享组 $G=\{op_1,\dots,op_{|G|}\}$ 中每个 $op_i$ 配信用计数器 $CC_i$（无数据令牌，初值 $N_{CC,i}$）与分支后输出缓冲 $OB_i$（槽数 $N_{OB,i}$）。$Join_i$ 同步操作数与信用，发射耗 1 信用；结果离开 $OB_i$ 时由惰性分叉 $Fork_i$ 返还 1 信用（同周期不可立即复用，防组合环路）。满足 $N_{CC,i}\le N_{OB,i}$ 即可消除队头阻塞死锁 [pdf:p5 Sec. 4.1] [pdf:p6 Sec. 4.3 Eq. (1)]。
2. **优先级仲裁防前驱死锁**：输入端采用带优先级的自适应仲裁合并器（arbiter merge）与 mux，高优先级无请求时放行低优先级，不引入前驱间依赖 [pdf:p5–p6 Sec. 4.2]。
3. **基于 SCC 的分组与优先级启发式**：
   - **分组（Algorithm 1）**：$K$ 个候选操作初始化为单元素组，贪心合并降成本 Eq. (2) 且满足 R1（同类型）、R2（性能关键 CFC 内占用率之和不超单元容量）、R3（性能关键 CFC 内同 SCC 任意两操作，SCC 内其他节点 $u$ 到二者最大距离不同，防同周期争用致 II 劣化）的组对 [pdf:p8 Sec. 5.2] [pdf:p9 Algorithm 1]。
   - **优先级（Algorithm 2）**：按性能关键 CFC 的 SCC 图拓扑序冒泡排序，上游 SCC 操作优先于下游（$SCC_i\prec SCC_j \Rightarrow op_i\prec op_j$）；同 SCC 内优先级任意 [pdf:p7–p8 Sec. 5.1] [pdf:p8 Sec. 5.3] [pdf:p9 Algorithm 2]。
4. **缓冲与信用定容**：重汇聚路径上仲裁等待延迟 $t_{\max}=|G|-1\le II-1$，不致稳态堆积，无需额外扩容外部缓冲；初始信用与 $OB$ 槽数按 $N_{CC,op}=\Phi_{op}+1$ 分配（额外 1 信用掩盖返还延迟与 $OB$ 暂存）[pdf:p8–p10 Sec. 5.4 Eq. (3)]。

### 精确边界条件
- **已验证范围**：集成于 Dynamatic，针对单线程 C 生成的 BB 组织架构与无 BB 快速令牌架构（Fast token，文献 [21]）验证；覆盖 11 个内核（PolyBench 9 个：atax、bicg、2mm、3mm、symm、gemm、gesummv、mvt、syr2k；不规则内核 gsum、gsumif）及 75 倍展开 gesummv；共享对象为浮点加/乘（fadd/fmul），经 ModelSim 20.1 功能/无死锁仿真与 Vivado 2019.1（Kintex-7 xc7k160tfbg484-1，目标 CP 6 ns）布局布线评估 [pdf:p10–p11 Sec. 6.1] [pdf:p13 Sec. 6.5] [pdf:p14 Appendix A]。
- **显式前置条件**：共享前电路本身无死锁 [pdf:p5 Sec. 4]；测试内核因浮点循环依赖均满足 $II>1$ [pdf:p10 Sec. 6.1]；优化目标为性能关键 CFC（如最内层循环）的 II [pdf:p7 Sec. 5]；$Fork_i$ 须为惰性分叉且信用返还不形成同周期组合环路 [pdf:p6 Sec. 4.3]。
- **本文未涵盖或未报告**：无 FPGA 物理上板实测；未报告功耗与 BRAM；未实验评估整数单元/BRAM/寄存器共享（指出整数加法器共享不划算）[pdf:p6–p7 Sec. 4.3] [pdf:p10 Sec. 6]；未将包装器组合延迟纳入 Dynamatic 时序模型（多操作共享如 gsumif 使 CP 增大）[pdf:p12 Sec. 6.4]；未用模型检查裁剪冗余 $OB$ [pdf:p12 Sec. 6.4]；未评估多线程电路 [pdf:p3 Sec. 2.1]；未提供机器化形式证明 [pdf:p5–p6 Sec. 4] [pdf:p10 Sec. 6.1]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
1. **无死锁信用约束** [pdf:p6 Eq. (1)]：$N_{CC,i} \le N_{OB,i}, \forall i$（$N_{CC,i}$ 为 $CC_i$ 初始信用数，$N_{OB,i}$ 为 $OB_i$ 槽位数）。
2. **共享资源成本模型** [pdf:p6 Eq. (2)]：$C_T \cdot |\text{groups}| + \sum_{G_i \in \text{groups}} C_{WP}(|G_i|)$（$C_T$ 为单功能单元成本，$C_{WP}(|G_i|)$ 为组大小 $|G_i|$ 包装器成本）。
3. **占用率与保 II 信用定容** [pdf:p3 Sec. 2.1] [pdf:p9 Eq. (3)]：$\Phi_{op} = \text{lat}_{op} / II_{\text{CFC}}$，$N_{CC,op} = \Phi_{op} + 1$（原文 p3 用小写 $\phi_{op}$、p9 用大写 $\Phi_{op}$ 表示同一量）。

### 实验配置与基线
Dynamatic 编译器 + Gurobi 11.0.3（MILP 超时 2 min）+ ModelSim 20.1 + Vivado 2019.1，目标器件 Kintex-7 `xc7k160tfbg484-1`（101k LUTs / 202k FFs / 600 DSPs），目标 CP = 6 ns；$\text{Exec. time}=\text{CP}\times\text{Cycles}$，Opt. time 含 MILP 与共享优化 [pdf:p10–p11 Sec. 6.1–6.3 Table 1] [pdf:p14 Appendix A]。基线：Naive（无共享 [34]）、In-order（全令牌/BB 序共享 [33]）、Fast token（无 BB 快速令牌 [21]，In-order 不适用）[pdf:p10–p13 Sec. 6.1–6.5]。

### 核心量化结果
- **gesummv 展开 75 倍** [pdf:p10 Table 1]：No sharing 需 76k LUTs (75%)、115k FFs (57%)、790/600 DSPs (132%，超容)；CRUSH 降至 46k LUTs (45%)、45k FFs (22%)、60/600 DSPs (10%)。
- **11 基准平均改进汇总** [pdf:p11 Table 2] [pdf:p13 Table 3]：

| 对比组 | Functional units | DSPs | Slices | LUTs | FFs | Exec. time | Opt. time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CRUSH vs Naive（Table 2）[pdf:p11] | 均缩至 `1 fadd 1 fmul`（5 DSPs） | -66% | -17% | -6% | -32% | +1% | +47%（多在 1 s 内） |
| CRUSH vs In-order（Table 2）[pdf:p11] | gsum 5+4→1+1；gsumif 3+2→1+1 | -12% | -7% | -3% | -15% | -4% | -90% |
| CRUSH vs Fast token（Table 3）[pdf:p13] | 均缩至 `1 fadd 1 fmul`（5 DSPs） | -66% | -14% | -7% | -29% | -0% | +21% |

- **典型内核与包装器分解**：(1) **gsum**（Table 2）：In-order 无法共享（22 DSPs，Opt. 33.6 s），CRUSH 降至 5 DSPs（Opt. 1 s，Exec. 21.1 vs 21.9 us）[pdf:p11]；(2) **gsumif**：Naive 26 DSPs，In-order 12 DSPs（Opt. 61.4 s），CRUSH 5 DSPs（Opt. 1.2 s），CP 由 6.3 升至 6.6 ns（Table 3 由 6.4 升至 6.9 ns）[pdf:p11] [pdf:p13]；(3) **symm**（Table 2）：In-order 306.2 us / 60.3 s，CRUSH 248 us / 1.7 s（均 5 DSPs）[pdf:p11]；(4) **独立综合（fadd 组大小 1–13）**：CRUSH 与 In-order 包装器总成本相近（同等共享数下 CRUSH 略多 LUT、In-order 略多 FF），输出缓冲占主要 LUT 开销（共享 7 操作时约 50% LUT）[pdf:p12 Fig. 9 Fig. 10 Sec. 6.4]。
- **原稿口径注记**：(1) [pdf:p4 Fig. 1] 图例写作 `M2:Y/X : M1 initially has Y credits, currently X credits.`，对象名串写且 `Y/X` 顺序与 Fig. 1c 标注 `M2: 0/1` 及 [pdf:p5 Sec. 4.1] 正文“初始 1、当前 0”相反；(2) [pdf:p8 Sec. 5.2] 正文 R2 写 `lower than`，[pdf:p9 Algorithm 1] 注释写 `≤ capacity`。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 核心内容 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | ETH Library 封面页 | 题名、作者、2025-03、CC-BY 4.0、原始 DOI | 核对机构仓储元数据与页码偏移（正文始于 p2） |
| [pdf:p2] | 论文首页（印刷页 249）、Abstract、Sec. 1 | 真实题名、ETH Zurich 单位、ASPLOS '25 版权、3 枚 Artifact 徽章、摘要与引言 | 核对官方出版信息与核心贡献摘要 |
| [pdf:p3] | Sec. 1（续）、Sec. 2 | 贡献列表、数据流原语定义、CFC/II/$\phi_{op}$ 定义与相关工作 | 核对数据流组件与占用率定义 |
| [pdf:p4] | Fig. 1(a–e)、Sec. 3 | 队头阻塞与固定序两类死锁及信用/优先级防死锁 5 图对照 | 理解死锁机理与核对 Fig. 1 图例微瑕 |
| [pdf:p5] | Fig. 2(a–b)、Sec. 3–4.2 | 全序（II=4）vs 乱序（II=2）甘特图；信用流控与固定序死锁分析 | 比对乱序共享释放 II 潜力的调度机制 |
| [pdf:p6] | Fig. 3、Sec. 4.2–4.3、Eq. (1)–(2) | $|G|=3$ 信用共享包装器微架构、Eq. (1) 信用约束与 Eq. (2) 成本模型 | 核查硬件包装器连线、防组合环路约束与成本建模 |
| [pdf:p7] | Fig. 4–5、Sec. 5–5.1 | 访问优先级对 II 影响及同 SCC 不可共享反例（II=2→3） | 理解优先级排序与同 SCC 禁共享的时序反例 |
| [pdf:p8] | Sec. 5.1–5.4 | SCC 图、分组规则 R1–R3、SCC 拓扑优先级、重汇聚路径无额外缓冲推导 | 核查 R1–R3 数学表述与 $t_{\max}\le II-1$ 论证 |
| [pdf:p9] | Alg. 1–2、Fig. 6、Sec. 5.4、Eq. (3) | 分组与优先级伪代码、重汇聚调度图、信用定容 $N_{CC,op}=\Phi_{op}+1$ | 复现伪代码与核查信用加一的时序原因 |
| [pdf:p10] | Table 1、Sec. 5.4、Sec. 6–6.3 | gesummv 75 倍展开表（790→60 DSPs）、完整实验工具链配置 | 核查 FPGA 型号、工具版本与大展开算例 |
| [pdf:p11] | Table 2、Fig. 7–8、Sec. 6.3 | 11 基准 Naive/In-order/CRUSH 完整指标主表与 Pareto 散点图 | 查阅逐基准精确 DSP/Slice/LUT/FF/CP/Cycles/Opt. time |
| [pdf:p12] | Fig. 9–10、Sec. 6.3–6.5 | fadd 组大小 1–13 的 LUT/FF 比例曲线与包装器子模块分解图 | 核查包装器开销随组规模变化与 OB 占比（约 50% LUT） |
| [pdf:p13] | Table 3、Fig. 11、Sec. 6.5、Sec. 7 | Fast token vs CRUSH 11 基准完整对比表、Pareto 图与结论 | 验证 CRUSH 迁移至无 BB 数据流架构的收益 |
| [pdf:p14] | Appendix A（A.1–A.6） | Zenodo DOI（10.5281/zenodo.14017399）、Docker/软件版本与复现流程 | 复现实验环境或核对 ModelSim 20.1 等依赖 |
| [pdf:p15] | References [1]–[30] | 前 30 篇参考文献（含 [21] Fast token、[29] Dynamatic） | 追溯数据流 HLS 与互连流控引文 |
| [pdf:p16] | References [31]–[51] | 后 21 篇参考文献（含 [33] In-order、[34] 缓冲、[41] 时序） | 追溯核心基线 [33] 与作者前期工作 |
