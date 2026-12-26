# Constraint-Aware E-Graph Rewriting for Hardware Performance Optimization

**作者**：Samuel Coward, Theo Drane, George A. Constantinides
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), Vol. 44, No. 4, pp. 1366–1379（在 DAC 2023 初版 [9] 基础上扩展）
**年份**：2025
**DOI**：10.1109/TCAD.2024.3483096
**Zotero key**：2ADTFV6F
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
硬件 RTL 中由条件 mux 或输入约束引入的数据相关约束普遍存在 [pdf:p1 Sec. I]。专家常借此裁剪不可达输入或手动插入 case-split（如浮点加减法器的 near-path、far-path 双路径）缩短关键路径，但商业逻辑综合工具通常不利用 RTL 的 mux 约束优化面积或延迟 [pdf:p1 Sec. I] [pdf:p3 Sec. II-C]。同时，e-graph 默认只表达单一全局同余关系，难以直接编码子域等价改写；而 Colored E-Graphs 需改动底层等价饱和算法，复杂度高 [pdf:p3 Sec. II-A]。

### 方法机制
本文提出无需修改 `egg` 底层算法的约束感知 e-graph 改写框架，并集成至基于 `egg` 与 Slang 的 RTL 优化工具 ROVER [pdf:p1 Sec. I] [pdf:p6 Sec. IV] [pdf:p7 Fig. 3]：
1. **`ASSUME` 编码子域等价**：在域 $D$ 并入底元素 $\bot$（$D'=D\cup\{\bot\}$），定义 `ASSUME(x,c)` 在 $c$ 为真时取 $x$、否则取 $\bot$ 并向任意函数传播 $\bot$ [pdf:p4 Sec. III-B]。借此将子域同余转为全局同余 `ASSUME(x,c) ≅ ASSUME(y,c)`，配合 Table I 四类改写实现局部推理与死代码消除 [pdf:p4 Table I] [pdf:p5 Sec. III-B]。
2. **活等价类分析**：维护可达等价类集合 $L(x)$，仅当条件与表达式活等价类相交（$L(a)\cap L(b)\neq\emptyset$）时创建或传播 `ASSUME`，避免无关控制信号引发无益子图复制 [pdf:p4–p5 Sec. III-B]。
3. **有符号位向量值域分析（VRA）**：以 e-class analysis 为等价类绑定无符号整数闭区间并集 $\mathcal{A}$，结合 `ASSUME` 区间交与等价类重写简化约束推导 [pdf:p5 Sec. III-C] [pdf:p6 Fig. 2]。经补码/无符号转换 $S_n$、$U_n$ 遵循 Verilog 符号语义，支撑位宽缩减、常量折叠与 LZC 裁剪；ROVER 共 179 条改写（本文新增 122 条）[pdf:p6–p8 Sec. IV-A–B]。
4. **延迟模型与帕累托 ILP**：基于 Table II 固定微架构建立 VeriLang 算子关键路径门延迟模型 [pdf:p8 Table II]。先由 `egg` 贪心提取最小延迟 $d_{\min}$，再解面积 ILP 得 $d_{\max}$，最后对 $d\in[d_{\min},d_{\max})$ 用 CBC 求解延迟约束 ILP 提取帕累托前沿，并输出优化 SystemVerilog 及供商业等价性检查器（EC）逐级验证的中间 RTL 链 [pdf:p7 Fig. 3] [pdf:p8–p9 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：7 个组合 RTL 基准（平均 65 行 SystemVerilog），在 TSMC 5nm 标准单元库与商业逻辑综合工具（启用数据通路聚类、常量折叠、公共子表达式共享）下完成零延迟约束综合，且全部输出经 [14] 的形式化等价性验证链通过验证 [pdf:p9 Sec. V] [pdf:p12–p13 Sec. V-C]。
- **显式前置条件**：聚焦纯组合 RTL（可扩展至无重定时的前馈流水线，ILP 保留寄存器边集 $E_R$，但未测重定时）[pdf:p6 Sec. IV] [pdf:p9 Sec. IV-C]；双路径浮点减法器与 Normalization 的初始 case-split mux（`ExpDiff > c ? Out : Out`）需人工插入 [pdf:p9 Sec. V-A] [pdf:p13 Sec. V-C] [pdf:p13 Sec. VI]；FP16 减法器仅含核心数据通路，不含输入排序与指数差计算 [pdf:p10 Fig. 5]；Max Tree 因相关 mux 过多，在帕累托实验关闭 `ASSUME`，在延迟测试中需分两趟（two passes）运行 [pdf:p12 Sec. V-B] [pdf:p13 Sec. V-C]；代价模型限定固定组件架构 [pdf:p8 Sec. IV-C] [pdf:p13 Sec. VI]。
- **本文未涵盖或未报告**：未报告商业综合工具与 EC 的名称/版本、宿主机硬件规格、各基准绝对功耗（仅报平均功耗 +1%）及逐基准精确 ROVER 耗时（仅报均值 69 s 与 120 s ILP 超时）；未验证带反馈时序电路、重定时、FPGA 实现或 `assert` 自动转 `ASSUME` [pdf:p9 Sec. V] [pdf:p12–p13 Sec. V-C] [pdf:p13 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与规则
1. **子域同余与 `ASSUME` 语义** [pdf:p4 Eqs. (2)–(9)]：子域同余 $e_a \cong_{J'} e_b \iff \forall\rho\in J', \llbracket e_a\rrbracket_\rho = \llbracket e_b\rrbracket_\rho$，格运算取交并。在 $D'=D\cup\{\bot\}$ 上 `ASSUME(x,c)` 当 $c$ 为真取 $x$ 否则取 $\bot$（函数见 $\bot$ 得 $\bot$），得 $x\cong_{\llbracket c\rrbracket^T}y \iff \text{ASSUME}(x,c)\cong\text{ASSUME}(y,c)$。
2. **Table I 改写与活等价类** [pdf:p4 Table I] [pdf:p5 Sec. III-B]：Create（`a?b:c` 引入 `ASSUME(b,a)` 或 `ASSUME(c,~a)`，受 $L(a)\cap L(b)\neq\emptyset$ 门控，$L(x)=\{x\}\cup\bigcup_{n\in x,(n,y)\in E}L(y)$）；Propagate（穿透任意 `op`）；Combine（合取嵌套条件 `b&c`）；Refine（`False` 死代码与已知条件分支消去）。
3. **区间精化与位向量转换** [pdf:p5 Eq. (15)] [pdf:p6–p7 Sec. IV-A]：$\mathcal{A}\llbracket\text{ASSUME}(e,C)\rrbracket=\mathcal{A}\llbracket e\rrbracket\cap I$（依 $C$ 中 $e$ 与常量 $c^*$ 比较式定界）；模截断 $[l,u]\bmod p$ 跨商退化为 $[0,p-1]$；$S_n$、$U_n$ 完成无符号与补码区间互转并在跨符号界时拆分为区间并集。
4. **延迟约束 ILP**（注：p008 末句误将目标函数标为 `(15)`，实际在 p009 为 `(16)`）[pdf:p8–p9 Eqs. (16)–(22)]：$\min \sum_{n\in\mathcal{N}}\text{area}(n)x_n$，约束含子节点依赖 $x_n\le\sum_{n'\in\mathcal{N}_c}x_{n'}$、输出覆盖 $\sum_{n\in\mathcal{N}_c}x_n=1$、无环拓扑 $t_{\mathcal{C}(n)}-Nx_n-t_k\ge 1-N$，及组合延迟 $d_{\mathcal{C}(n)}\ge d_c+x_n(\text{delay}(n)+K)-K$（$\forall(n,c)\in E\setminus E_R$）、$d_{\mathcal{C}(n)}\ge\text{input\_delay}(n)$、$d_c\le d$。

### 实验配置
Slang [33] 解析 SystemVerilog 至 VeriLang，`egg` [2] 执行等价饱和，CBC [39] 解 ILP（超时 120 s）[pdf:p6 Sec. IV] [pdf:p7 Fig. 3] [pdf:p9 Sec. IV-C] [pdf:p13 Sec. V-C]。综合基于 TSMC 5nm 工艺库与商业综合工具（全数据通路优化开启、零延迟约束）[pdf:p9 Sec. V] [pdf:p12–p13 Sec. V-C]。Table II 代价模型固定架构：Add/Sub、Neg、Cmp 用 Prefix Adder；Mult、FMA 用 Booth Radix-4；Reduce 用 Log Tree；Shift 用 Mux Tree；Mux 用 Mux Gates；Concat 为 Wiring；自定义 `REG`(D-FF)、`LZC`(LUT)、`SUM`(CSA+PA)、`ABSDIFF`(Compound Adder) [pdf:p8 Table II]。

### 核心量化表
表 2-1：零延迟约束下 7 项基准消融综合结果（源自 Table III，延迟 ps，面积 $\mu\text{m}^2$，括号为 Constraint-Aware ROVER + VRA 相对 Baseline 变化）[pdf:p13 Table III]

| 基准 | E-Graph（初→终） | Baseline（延/面） | ROVER [20]（延/面） | ROVER+VRA（延/面） | CA-ROVER+VRA 延迟 | CA-ROVER+VRA 面积 |
|---|---:|---:|---:|---:|---:|---:|
| Media Kernel | 40→645 | 288.6 / 192.2 | 267.5 / 199.2 | **241.4** / **156.7** | **241.4** (-16.3%) | **156.7** (-18.5%) |
| Unorm8 to FP32 | 32→88 | 36.7 / 11.2 | 27.0 / 9.1 | 33.9 / **8.0** | **23.2** (-36.8%) | 8.2 (-26.5%) |
| FP16 to Unorm11 | 44→71 | 54.3 / 12.8 | 54.5 / 15.0 | **31.5** / **3.0** | **31.5** (-41.9%) | **3.0** (-76.6%) |
| FP16 Sub | 79→416 | 170.9 / 36.2 | 176.5 / **34.7** | 180.9 / 37.7 | **136.1** (-20.3%) | 37.5 (+3.5%) |
| FP8 Sub | 86→405 | 68.9 / 13.6 | 68.9 / 13.6 | 68.6 / **11.7** | **58.3** (-15.4%) | 14.1 (+3.8%) |
| Normalization | 134→493 | 173.5 / 54.0 | 167.6 / **52.1** | 168.6 / **52.1** | **135.2** (-22.0%) | 77.6 (+43.5%) |
| Max Tree (†) | 43→960 | 173.7 / **33.9** | 89.8 / 51.2 | 89.8 / 51.2 | **78.1** (-55.0%) | 56.4 (+66.5%) |

- **汇总与案例指标**：相对 Baseline 平均降延迟 30%（七项算术均值 -29.7%）、减面积 1%（均值 -0.6%）、功耗 +1%；相对 ROVER [20]，仅 VRA 降延迟 3%，再加约束感知降 20% [pdf:p1 Abstract] [pdf:p12 Sec. V-C]。FP16 减法器 <10 s 从 100 节点扩至 >400 节点，发现 $c=1$ 双路径（双 12-bit 替代 42-bit 减法器），提速 20%、面积 +3% [pdf:p10–p11 Sec. V-A]。Max Tree 生成 202 节点 e-graph，8 s 解 18 个 ILP 得 4 个帕累托设计 [pdf:p12 Sec. V-B]。FP16 to Unorm11 上活等价类门控使饱和节点减 48%（正文误称 Sec. III-A，实际在 Sec. III-B）[pdf:p13 Sec. V-C]。全集 ROVER 均耗 69 s、e-graph 扩 11 倍，商业综合单次 1–2 min [pdf:p13 Sec. V-C]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 展示内容与关键事实 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 刊期（TCAD 2025）、问题与四项贡献前两条、均值 30%/1% 摘要口径 | 核对元数据与立论 |
| [pdf:p2] | Sec. I 续、Sec. II-A、Fig. 1 | 相对 DAC 2023 [9] 的增量贡献；e-graph 基础与 Fig. 1 示例 | 厘清与初版边界 |
| [pdf:p3] | Sec. II-A–C、Eq. (1)、Sec. III | 对比 Colored E-Graphs [21]、抽象解释、商业综合与 Voss II | 查相关工作定位 |
| [pdf:p4] | Sec. III-A–B、Eqs. (2)–(10)、Table I | 子域同余格、`ASSUME` 语义、Table I 改写表（文本层缺失） | 核对 Table I 与语义 |
| [pdf:p5] | Sec. III-B–C、Eqs. (11)–(15) | 活等价类 $L(x)$、五步改写示例、`ASSUME` 区间精化 Eq. (15) | 查区间交精化推导 |
| [pdf:p6] | Fig. 2、Sec. III-C、Sec. IV-A | Fig. 2 `ASSUME` 精化 e-graph；值域集合 $\mathcal{A}$ 与模截断式 | 查区间精化图示 |
| [pdf:p7] | Fig. 3、Sec. IV-A–B | Fig. 3 ROVER 工具与 EC 验证链；$S_n$、$U_n$ 转换与 FMA 位宽缩减 | 查工具链与补码算例 |
| [pdf:p8] | Fig. 4、Sec. IV-B–C、Table II | Fig. 4 LZC 裁剪；179/122 改写统计；Table II 算子架构表（文本层缺失） | 查 Table II 模型假设 |
| [pdf:p9] | Sec. IV-C、Eqs. (16)–(23)、Sec. V-A | 面积—延迟 ILP 约束、CBC 扫描、TSMC 5nm 设置、Eq. (23)（与水印微重叠） | 核对 ILP 与实验设置 |
| [pdf:p10] | Fig. 5、Fig. 6、Sec. V-A、Eq. (24) | Fig. 5 FP16 减法器基线与 $c=1$ 双路径；Fig. 6 $c\in\{1,2,4,8\}$ 代价 | 看双路径结构演化 |
| [pdf:p11] | Sec. V-A–B、Eqs. (25)–(27)、Fig. 7 | far-path 改写、Fig. 7 FP16 综合曲线、$2K$ 浮点点积式 | 核对 FP16 综合曲线 |
| [pdf:p12] | Fig. 8、Fig. 9、Sec. V-B–C | Fig. 8 Max Tree；Fig. 9 模型与综合帕累托对比；各基准机制剖析 | 查模型与综合偏差 |
| [pdf:p13] | Table III、Sec. V-C、Sec. VI | Table III 7 项基准全表（文本层缺失）；活等价类减 48%；69 s 与局限 | 核对主表与自述局限 |
| [pdf:p14] | References [7]–[41]、作者简介 | 参考文献 [7]–[41] 与三位作者履历 | 追溯引文源头 |
