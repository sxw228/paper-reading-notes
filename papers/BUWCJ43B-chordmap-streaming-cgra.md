# ChordMap: Automated Mapping of Streaming Applications Onto CGRA

**作者**：Zhaoying Li, Dhananjaya Wijerathne, Xianzhang Chen, Anuj Pathania, and Tulika Mitra
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, Vol. 41, No. 2, pp. 306–319
**年份**：2022
**DOI**：10.1109/tcad.2021.3058313
**Zotero key**：BUWCJ43B

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
流式应用由多个以同步数据流（SDF）图表示的通信内核（actor）组成；现有 CGRA 编译器擅长单循环内核映射，但在资源与片上存储（SPM）受限的 CGRA 上自动完成整个 SDF 应用的系统级映射以最大化吞吐量尚未得到充分探索 [pdf:p1–p2 Sec. I]。面向 FPGA 的 SDF 映射器（如 CMOST）仅做纯空间映射，各 actor 长期独占固定区域导致负载失衡与资源闲置；CGRA 支持按周期重构，可实现多内核时分复用，但引入时间维度后需同时满足数据依赖、有界片上缓存峰值与多体存储端口冲突约束 [pdf:p2 Sec. I] [pdf:p8 Sec. IV-C]。

### 方法机制
ChordMap 为编译期静态映射器，同时挖掘应用级流水、同 actor 多实例并行与单实例循环流水并行，采用“迭代分治 + 时空映射”框架 [pdf:p5 Sec. IV-A]：

1. **多版本算子库**：用基于 SPR 的 CGRA 编译器将各 actor 的 CDFG 映射至多尺寸子 CGRA（1×2、2×2、2×4 等），形成三维时空（X×Y 空间 PE、Z 执行周期）版本库 [pdf:p3 Sec. II] [pdf:p5 Sec. IV-A] [pdf:p10 Sec. VI-A]。
2. **CGRA 与 SDF 迭代划分（Algorithm 1）**：每轮将分区数加 1 直至吞吐不再提升 [pdf:p5 Sec. IV-A]。子 CGRA 边长限为 2 的幂次，从两个等尺寸子阵列起步，后续拆最大且对应 sub-SDF 最慢的瓶颈子 CGRA [pdf:p6 Sec. IV-B]。SDF 按 Eq. (1) 估算执行时间，经 DFS 贪心切分后用类 Kernighan–Lin 启发式在相邻 sub-SDF 间交换边界节点均衡负载 [pdf:p6–p7 Sec. IV-B]。子 CGRA 间经每行共享总线通过全局多体 SPM 通信，不走 PE 阵列互联 [pdf:p5 Sec. IV-A] [pdf:p10 Sec. VI-A]。
3. **缓存受限调度与重分配（Algorithm 2）**：先按各 sub-SDF 最小缓存比例分配 SPM；每个 sub-SDF 从最大缓存调度出发，用重复向量（RV）公因子（≤GCD）因式分解调度序列（仍超限则分解最大 actor 链或回退至最小缓存调度），逼近缓存预算以换取并行度，并将余量迭代重分配给瓶颈 sub-SDF [pdf:p7 Sec. IV-C]。
4. **访存冲突感知映射（Algorithm 3）**：假设 SPM 每 bank 具双读端口（单读端口亦适用），通过三规则消解三类冲突——不同 SDF 通道分置不同 bank（不足时由不同时访存通道共享）防 actor 间冲突；同周期最多并行启动 2 个同 actor 实例防实例间冲突；单实例模调度错周期排布 load 防实例内冲突 [pdf:p8 Sec. IV-C]。按资源利用率遍历前 1000 组版本搭配，基于扩展前驱图按 ASAP 顺序完成时空放置 [pdf:p8 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：8 个无反馈环、无输入相关 `while` 循环的流式基准（6 个 StreamIt + 2 个按 fpgaConvNet 构建的 CNN 与 CNN2）；阵列 8×8、16×8、16×16；存储含受限 SPM（8×8 配 16 KB、16×8 配 32 KB）、基准可变 SPM（8×8 取 Min 与 Max 均值）及无限缓存 [pdf:p10–p12 Sec. VI]。
- **显式前置条件**：输入须为无反馈环静态 SDF 且不含输入相关 `while` 循环 [pdf:p10 Sec. VI-A]；CGRA 须支持按周期静态重构及按行共享总线访问全局多体 SPM [pdf:p5 Sec. IV-A] [pdf:p10 Sec. VI-A]；子 CGRA 边长为 2 的幂次 [pdf:p6 Sec. IV-B]；版本搭配搜索上限为 1000 [pdf:p8–p9 Sec. IV-C]。
- **原文未涵盖或未报告**：无真实 CGRA 芯片或 FPGA 实测；虽称用 Verilog HDL 实现并在 40 nm 工艺下以 Synopsys 综合，但未报告面积、功耗、最高频率及配置存储开销 [pdf:p10 Sec. VI-A]；未报告编译时间实验宿主机硬件配置，亦未单列 Fig. 11–Fig. 16 的逐应用绝对数值表 [pdf:p11–p13 Sec. VI-B]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与复杂度
1. **Actor 估算执行时间** [pdf:p6 Eq. (1)]：$\mathrm{ET}(v) = (o(v) \times \mathrm{RV}) / (X \times Y)$，其中 $o(v)$ 为 actor $v$ 操作数，$\mathrm{RV}$ 为重复向量实例数，$X$、$Y$ 为子 CGRA 空间维度；sub-SDF 估算时间为其各 actor $\mathrm{ET}(v)$ 之和 [pdf:p6 Sec. IV-B]。
2. **时间复杂度**：Algorithm 1 为 $O(p n^3)$（$p$ 为优化迭代数，$n$ 为节点数）[pdf:p7 Sec. IV-B]；Algorithm 2（含 Algorithm 3）为 $O(p n f m^3)$（$p<10$ 为缓存重分配迭代数，$f=1000$ 为版本搭配数，$m$ 为实例总数）；单次迭代总复杂度为 $O(p n^3) + O(p n f m^3)$ [pdf:p8–p9 Sec. IV-C]。

### 实验配置与基线
- **工具链**：StreamIt-to-C 生成 actor C 代码；LLVM 8.0 pass 提取 CDFG；基于 SPR 的 CGRA 编译器生成多尺寸子 CGRA 版本库 [pdf:p10 Sec. VI-A]。
- **三基线**：**PPAM**（基于 PPA 任务图流水，同阶段节点须用相同子 CGRA 尺寸，受限 SPM 下已做约束适配）[pdf:p11]；**MP-C**（ILP 在 1800 MHz ARM Cortex-A73 与 CGRA 间分配，CGRA 仅串行跑单核，Ramulator 模拟 4 GB DDR4）[pdf:p11]；**CMOST**（FPGA 多面体 SDF 映射，支持同 actor 多实例并行但无跨 actor 时分复用，同限 1000 组版本搭配）[pdf:p11]。

### 核心量化表

**表 A：8 个流式基准特征（还原自 Table III 页图）** [pdf:p10 Table III]

| 基准 | Actor 数(含循环,顺序) | Min-Buffer (KB) | Max-Buffer (KB) |
| :--- | :---: | :---: | :---: |
| CNN | 8 (8,0) | 7.87 | 30.99 |
| CNN2 | 8 (8,0) | 7.20 | 20.73 |
| FFT-128 | 13 (13,0) | 8.13 | 16.38 |
| FFT-256 | 15 (15,0) | 11.94 | 32.00 |
| Filterbank | 7 (3,4) | 1.10 | 1.34 |
| MatrixMultBlock (MMB) | 13 (13,0) | 6.47 | 11.81 |
| MPEG-2 | 14 (14,0) | 5.61 | 16.90 |
| TDE_PP | 27 (27,0) | 22.75 | 196.88 |

**表 B：核心吞吐提升与负载均衡汇总（仅列原文明确数值）** [pdf:p1–p2] [pdf:p4 Table II] [pdf:p11–p13 Sec. VI-B]

| 评估场景与指标 | vs PPAM | vs MP-C | vs CMOST | 备注 |
| :--- | :---: | :---: | :---: | :--- |
| 4×4 动机算例无缓存约束（120 tokens） | — | — | — | ChordMap PI=160 vs Spatial PI=240 [pdf:p4 Table II] |
| 4×4 动机算例限 100 tokens | — | — | — | PI=240 vs 280；放宽至 120 时 ChordMap 增 50%，Spatial 增 17% [pdf:p4–p5] |
| 受限 SPM：8×8 + 16 KB | 2.96× | 3.29× | 2.21× | PPAM 无法容纳 CNN 与 TDE_PP，均值仅计 6 个应用 [pdf:p11] |
| 受限 SPM：16×8 + 32 KB | 4.73× | 7.89× | 1.65× | TDE_PP 仅超 PPAM 1.11×（Min-Buffer 22.75 KB）[pdf:p11] |
| 无限缓存：8×8 CGRA | 3.48× | 4.41× | 1.97× | 归一化基准为 8×8 PPAM [pdf:p11–p12] |
| 无限缓存：16×8 CGRA | 4.36× | 6.7× | 1.39× | 阵列翻倍时 ChordMap 吞吐近乎翻倍 [pdf:p12] |
| 无限缓存：三尺寸同尺寸均值 | 4.4× | 6.35× | 1.62× | 含 8×8、16×8、16×16（16×16 单独均值未单列）[pdf:p11–p12] |
| 可变 SPM：8×8（Min 与 Max 均值） | 2.73× | 2.76× | 1.7× | 正文称 CNN、FFT、TDE_PP 的 SPM 过小致 CMOST 难适用 [pdf:p12] |
| 摘要与结论总平均吞吐增益 | 3.94× | 5.49× | 1.74× | 原文未明示总均值涵盖的具体实验组合与平均口径 [pdf:p1–p2] [pdf:p13] |
| 16×8 负载均衡执行时间 RSD | — | — | 18.2% vs 41.8% | ChordMap 18.2% 显著低于 CMOST 41.8% [pdf:p12 Fig. 14] |

### 原稿口径微差注记
1. **Algorithm 1 伪代码与正文反向**：伪代码第 18 行将 `T_min` 写为具“maximum ET”邻居、第 21 行将 `v` 移入 `T_min`；同页正文则写找“minimum ET”邻居 `T_min` 并将 `v` 移至 `T_curr` [pdf:p6 Algorithm 1]。
2. **Fig. 9(a) 与正文尺寸不一**：Iteration 3 图示为 4 个 `(n/2)×(n/2)` 子 CGRA，p009 正文写作拆为两个 `(n/2)×(n/4)` [pdf:p8 Fig. 9(a)] [pdf:p9 Sec. IV-D]。
3. **Fig. 16 措辞笔误**：正文称比较“three methodologies”编译时间，实为四种方法；除 TDE_PP 外 ChordMap 编译耗时数百秒，无额外运行时开销 [pdf:p13 Fig. 16]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I, Fig. 1 | 元数据与经典 4×4 CGRA 框图（PE 内部 ALU、RF、Config Mem 与两侧 Data Memory） | 核对元数据与目标 CGRA 结构 |
| [pdf:p2] | Sec. I–II, Fig. 2, Fig. 3 | 纯空间 vs 时空复用 3D 对比；动机算例三节点 SDF 图 | 理解时分复用与纯空间映射差异 |
| [pdf:p3] | Sec. II, Fig. 4, Fig. 5 | `A(BC^2)^2` 扩展前驱图（含缓存约束虚线边）；MMB 部分 SDF 与 C 源码 | 核查扩展前驱图与多循环 actor 定义 |
| [pdf:p4] | Sec. III, Fig. 6, Table I–II | 四方案 3D 甘特图；Table I（版本表）与 Table II（缓存与 PI 详表，文本层缺失） | 必看页图：还原 Table I–II 数值与排程 |
| [pdf:p5] | Sec. III, IV-A, Fig. 7 | ChordMap 端到端工作流框图与全局多体 SPM 通信说明 | 把握整体算法流程与架构通信假设 |
| [pdf:p6] | Sec. IV-B, Algorithm 1, Eq. (1) | SDF 划分伪代码、Eq. (1) 执行时间估算公式与 2 的幂次 CGRA 划分 | 核查 Algorithm 1 伪代码与正文口径差异 |
| [pdf:p7] | Sec. IV-B–C, Fig. 8, Algorithm 2 | 九节点 SDF 划分优化演变图；基于公因子与最大链分解的调度伪代码 | 核对调度因式分解与 Fig. 8 演化 |
| [pdf:p8] | Sec. IV-C, Algorithm 3, Fig. 9 | 访存冲突感知映射伪代码、三类 bank 冲突规则、迭代划分与时空放置示例 | 核查存储冲突机制与 Fig. 9(a) 尺寸标注 |
| [pdf:p9] | Sec. IV-C–D, Sec. V | 总复杂度总结、Fig. 9 周期演进（8000→6000→5500）及相关工作综述 | 核对复杂度参数与 Fig. 9(a) 口径差异 |
| [pdf:p10] | Sec. V, VI-A, Fig. 10, Table III | 评估工具链框图；Table III 八基准完整特征表（文本层缺失）；排除 `while` 与反馈环边界 | 必看页图：还原 Table III 与实验边界 |
| [pdf:p11] | Sec. VI-A–B, Fig. 11 | 三基线配置；Fig. 11 受限 SPM（16 KB 与 32 KB）归一化吞吐柱图与均值 | 核查受限 SPM 结果及 8×8 排除项 |
| [pdf:p12] | Sec. VI-B, Fig. 12–15 | 无限缓存三尺寸吞吐、可变 SPM 吞吐、CMOST vs ChordMap RSD 及估算 vs 最终 RSD | 核查阵列扩展性、例外基准与 RSD 趋势 |
| [pdf:p13] | Sec. VI-B, Sec. VII, Fig. 16 | 四方法对数坐标编译时间柱图、RSD 差异分析与全文结论 | 核查编译时间量级与结论数值 |
| [pdf:p14] | References [21]–[47], Biographies | 参考文献 [21]–[47] 及作者简介 | 追踪 CMOST、PPA、MP-C、StreamIt 原文 |
