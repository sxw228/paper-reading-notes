# SkyEgg: Joint Implementation Selection and Scheduling for Hardware Synthesis using E-graphs

**作者**：Youwei Xiao, Yuyang Zou, Yun Liang
**出处**：arXiv:2511.15323v1 [cs.PL]（预印本；内页页眉保留 ACM 模板占位 Conference'17）
**年份**：2025
**DOI**：未报告
**Zotero key**：TDUBN6HS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
异构 FPGA 综合（如 Vitis HLS 与开源框架）通常将**实现选择**（将算子或组合映射到 LUT、DSP48E2 或参数化 IP 并配置流水深度）与**调度**拆分为先后阶段 [pdf:p1–p2 Sec. 1–2.1]。选择阶段依赖局部模式匹配，忽略调度时序且覆盖不全（DSP48E2 乘法器配合四输入 ALU 或预加器的 128 种配置中，Vitis HLS 有 31 种无法映射到单 DSP）[pdf:p3 Sec. 2.3]；调度阶段只能在锁死的次优选择与保守延迟模型上工作（如 16 位 `-(a+b)*c` 在 450 MHz 下，Vitis HLS 给出 3 周期 LUT+DSP 方案，重写为 `-((a+b)*c)` 映射单 DSP48E2 仅需 2 周期）[pdf:p3 Fig. 1]。

### 方法机制
SkyEgg 基于 e-graph 联合优化实现选择与调度，流程含四步 [pdf:p4 Fig. 2]：
1. **初始 e-graph 与等价饱和**：经 HECTOR 将输入降级为 MLIR SSA 并抽取基本块 [pdf:p4 Sec. 4] [pdf:p8 Sec. 7.1]，用 `egglog` Python 绑定构建 $G_{init}$ [pdf:p2 Sec. 2.2]。引入实现 e-node `identifier(Vec(arg1, ...))` 表示候选硬件，将库内实现分三类：基础逻辑（无配置 LUT 算子）、硬件原语（可逐级开关流水寄存器的 DSP48E2）与参数化 IP（可配延迟与资源预设的浮点 IP）[pdf:p4–p5 Sec. 4.1]。实现规则由 Matcher、Applier 与 Condition（如 DSP48E2 整数位宽 $A\le 30, D\le 27, B\le 18$）构成 [pdf:p4 Sec. 4.1]。枚举配置后的实现规则与代数规则联合饱和，得到完整设计空间 $G_{saturate}$ [pdf:p4–p5 Fig. 3]。
2. **画像驱动时序建模**：逐一实例化各“实现—配置”对并经 Vivado 综合优化，从综合报告提取 $(L, t_{in}, t_{out}, t_{cyc})$，统一组合（$L=0$ 时 $t_{out}=t_{cyc}=0$）与时序逻辑 [pdf:p5 Sec. 4.2]；组合链超周期插寄存器时显式计入额外 $t_{net}+t_{su}+t_{clk\to Q}$ [pdf:p6 Fig. 4]。
3. **联合 MILP 建模**：仅对饱和 e-graph 中的实现 e-node 与 e-class 建立 MILP，最小化根完成时间加实现数惩罚，联立选择完备性约束与数据依赖、内部延迟、Big-M 条件完成时间及基于 $\text{cuts}(t_{path}(\pi))$ 的链化约束 [pdf:p6–p7 Sec. 5]。
4. **Top-$k$ 剪枝、ASAP 求解与 RTL 生成**：为避免全路径约束爆炸且防止传统仅留最长链在未选中路径上漏检过链化，对每对实现保留最长 Top-$k$ 路径（默认 $k=3$）[pdf:p7 Sec. 6]。提供 OR-Tools 精确 MILP 与按拓扑序贪心选最早完成时间的线性复杂度 ASAP 启发式求解器，最终输出 SystemVerilog/Verilog [pdf:p4 Sec. 3] [pdf:p7–p8 Sec. 6] [pdf:p8 Fig. 5] [pdf:p10 Fig. 7]。

### 精确边界条件
- **已验证范围**：Xilinx Kintex UltraScale+ `xcku3p`（`-1`），对比 Vitis HLS 2024.1（`#pragma HLS PIPELINE`）与 Vivado 2024.1 综合报告 [pdf:p8 Sec. 7.1]；频率 100/200/400 MHz（动机例 450 MHz）[pdf:p3 Sec. 2.3] [pdf:p9–p10 Sec. 7.2]；4 领域 21 个真实基准（12 float32、9 integer，含 3 个 16× 展开线性代数核）与 90 个合成核（整数/浮点各 45 个，100–600 算子）[pdf:p8–p10 Sec. 7.1–7.3] [pdf:p9 Table 2]。
- **显式前置条件**：经 HECTOR 拆为独立基本块分别综合，整设计延迟按各块求和 [pdf:p8 Sec. 7.1]；时序库取自 Vivado 综合后线负载模型 [pdf:p5 Sec. 4.2]；受原语类型与位宽限制 [pdf:p4 Sec. 4.1]；链化约束为 Top-$k$（$k=3$）近似，MILP 限时 3,600 s [pdf:p7–p8 Sec. 6–7.1]；ASAP 局部贪心不保证全局最优 [pdf:p7–p8 Sec. 6]。
- **本文未涵盖或未报告**：未报告布局布线后时序与板级实测；Table 3 仅列 FF/LUT 比值，未单列 DSP48E2/BRAM 汇总 [pdf:p10 Table 3]；未建模资源共享、跨块控制流、循环携带依赖与访存；未披露 $\alpha, M$ 及 $t_{net},t_{su},t_{clk\to Q}$ 标定值；未报告 `egglog` 饱和耗时与图规模；未测 Intel/Lattice 器件；开源链接为盲审占位 [pdf:p2 Sec. 1]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
- **时序属性与路径延迟**（原文记 $t_{\text{incoming}}, t_{\text{outgoing}}, t_{\text{cycle}}$，此处简记 $t_{in}, t_{out}, t_{cyc}$；$L=0$ 时 $t_{in,p}=t_{logic,0,p}, t_{out}=t_{cyc}=0$）[pdf:p5–p6 Eq. (1a)–(4)]：
  - $t_{in,p}=t_{logic,0,p}+t_{su}$，$t_{out}=t_{clk\to Q}+t_{logic,L}$，$t_{cyc}=\max_s(t_{clk\to Q}+t_{logic,s}+t_{su})$；
  - $t_{edge}(e)=t_{out}^{I_i}+t_{net}+t_{in,p}^{I_j}$；$t_{path}(\pi)=\sum_{e\in\pi} t_{edge}(e)$（$L(I_1)=0$ 时另加 $t_{in,p}^{I_1}$）；$t_{chain}(I_i,I_j)=\max_{\pi\in\Pi(I_i,I_j)} t_{path}(\pi)$。
- **联合 MILP**（符号见 Table 1：$b_{I_i},b_{cls_j}\in\{0,1\}$，$s_{I_i},f_{I_i},f_{cls_j}$ 为起止周期）[pdf:p6 Table 1] [pdf:p7 Eq. (7a)–(7j)]：
  - 目标 $\min\ f_{cls_{root}}+\alpha\sum_{i=0}^{N} b_{I_i}$；完备性 $b_{cls_{root}}=1$、$b_{cls_j}\le\sum_{I_i\in cls_j} b_{I_i}$、$b_{I_i}\le b_{cls_j}$（$\forall cls_j\in child_{I_i}$）；调度 $s_{I_i}\ge f_{cls_j}$、$f_{I_i}=s_{I_i}+L_{I_i}$、$f_{cls_j}\ge f_{I_i}-M(1-b_{I_i})$、$s_{I_j}\ge f_{I_i}+\text{cuts}(t_{path}(\pi))-M\sum_{I\in\pi}(1-b_I)$。
- **切分寄存器数、Top-$k$ 路径集与加速比** [pdf:p7 Eq. (8)–(10)] [pdf:p8 Eq. (11)]：
  - $\text{cuts}(t_{path}(\pi))=\lceil (t_{path}(\pi)-T_{clk})/(T_{clk}-(t_{su}+t_{clk\to Q}+t_{net}))\rceil$；$\mathcal{T}_{top\text{-}k}(I_i,I_j)=\text{top-}k\{t_{path}(\pi):\pi\in\Pi(I_i,I_j)\}$；$\text{Speedup}=(\text{Latency}_{Vitis}+1)/(\text{Latency}_{SkyEgg}+1)$。

### 实验配置
- **工具与实现库**：`xcku3p`（`-1`），HECTOR→MLIR→`egglog`→OR-Tools（限时 3,600 s，$k=3$）→Vivado 2024.1，基线为 Vitis HLS 2024.1（`#pragma HLS PIPELINE`）；整数含 `(*use_dsp=no*)` LUT RTL、DSP48E2 原语与除法 IP，浮点含可配流水/资源预设的 Xilinx 浮点 IP [pdf:p2 Sec. 2.2] [pdf:p7–p8 Sec. 6–7.1]。
- **基准明细**：Math（liquid-dsp 5 核）、NN（ggml 激活 5 核、归一化 2 核）、Scientific Computing（PolyBench 常规 3 核、16× 展开 3 核）、Signal Processing（Vitis Library 3 核）及 90 合成核 [pdf:p8 Sec. 7.1] [pdf:p9 Table 2]。注：Table 2 未展开线性代数行列 3 个基准，而 `# of Math Ops` 列印有 5 个数值 `12,6,10,10,11` [pdf:p9 Table 2]。

### 核心量化表与原稿口径注记
| 评估维度 | 对比对象 / 配置 | 原文报告量化结果 | 证据页码 |
|---|---|---|---|
| 总体平均加速比 | 21 基准 × 3 频率 | **3.10×**（MILP **3.12×**，ASAP **3.08×**）；摘要与结论写作 **3.01×**（原稿口径微差并列注记） | [pdf:p1 Abstract] [pdf:p2 Sec. 1] [pdf:p8 Sec. 7.2] [pdf:p11 Sec. 8] |
| 浮点加速比（12 核） | SkyEgg vs. Vitis HLS | 平均 **3.64×**（**2.78×–5.22×**）；400 MHz：`rmsnorm` 73→25 周期，`randnf_pdf` 154→52 周期 | [pdf:p8–p9 Sec. 7.2] [pdf:p9 Fig. 6] |
| 整数加速比（9 核） | SkyEgg vs. Vitis HLS | 平均 **2.38×**（最高 **4.33×**）；16× 展开低深度核部分 1.0×，400 MHz 仍持续占优 | [pdf:p9–p10 Sec. 7.2] [pdf:p9 Fig. 6] |
| 资源比值（3 频率均值） | MILP / ASAP 相对 Vitis | FF：MILP **0.87×**（0.26–2.06）、ASAP **0.95×**（0.21–2.06）；LUT：MILP **1.51×**（0.00–5.11）、ASAP **1.28×**（0.00–5.11）；DSP/BRAM 未单列 | [pdf:p10 Table 3] [pdf:p10 Sec. 7.2] |
| 时序闭合率 | MILP / ASAP vs. Vitis | SkyEgg MILP/ASAP 均 **100%**（1.00）；Vitis HLS **52%**（0.52，48% 违例集中在 400 MHz 浮点核） | [pdf:p10 Table 3] [pdf:p10 Sec. 7.2] |
| 可扩展性（90 合成核） | MILP（3,600 s）vs. ASAP | 整数（45 例）：MILP >400 算子超时（4/45），ASAP **< 3 s**；浮点（45 例）：MILP ~150 算子起超时（37/45），ASAP **< 1 s**（p2 笼统写作 >600 算子 <1 s）；41 整数共解例中 ASAP 仅 1 例略差 | [pdf:p2 Sec. 1] [pdf:p10–p11 Sec. 7.3] [pdf:p10 Fig. 8] |

> 注：Table 3 表注写 `I and A denote MILP and ASAP`，表头实际列名为 `FF_M, FF_A, LUT_M, LUT_A, T_M, T_A, T_V` [pdf:p10 Table 3]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 页面展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. 1 | 北大作者、arXiv 2511.15323v1 预印本标识、摘要（3.01× 口径）与顺序综合痛点 | 核对预印本版本与摘要/正文加速比口径微差 |
| [pdf:p2] | Sec. 1（续）、Sec. 2.1–2.3 | 三条贡献、评估总览（3.10×）、DSP48E2 600 vs. 304 MHz 流水特性与 `egglog` 背景 | 核对引言评估摘要与 DSP48E2 频率数据 |
| [pdf:p3] | Sec. 2.3（续）、Fig. 1 | `-(a+b)*c` 动机例：C 代码、e-graph 重写、Vitis HLS 3 周期 vs. SkyEgg 2 周期单 DSP48E2 对比；128 配置中 31 种失配 | 直观查看 DSP48E2 预加器/取反流水映射差异 |
| [pdf:p4] | Sec. 3、Fig. 2、Sec. 4.1 | SkyEgg 总体架构图（MLIR→e-graph→饱和→MILP→求解器→Verilog）、实现规则三要素与 DSP48E2 位宽条件 | 快速核对编译流模块接口与章节对应 |
| [pdf:p5] | Fig. 3、Sec. 4.1–4.2、Eq. (1a)–(2) | 饱和 e-graph 示例、组合 LUT 与时序 DSP48E2 内部时序路径拆解图、四元组时序公式与边延迟 | 核对实现规则与 $t_{in},t_{out},t_{cyc}$ 物理对应 |
| [pdf:p6] | Fig. 4、Eq. (3)–(6b)、Sec. 5、Table 1 | 级联链时序分析与插寄存器切分图、路径/链延迟公式、MILP 全部符号表（Table 1） | 核对插寄存器后增量开销推导与变量定义 |
| [pdf:p7] | Sec. 5、Eq. (7a)–(9)、Sec. 6、Eq. (10) | 完整联合 MILP、时序闭合不等式、上取整切分寄存器公式（Eq. 9）与 Top-$k$ 定义 | **必看原页**：文本层丢失 Eq. (9) 上取整与 Eq. (10) 花括号 |
| [pdf:p8] | Fig. 5、Sec. 7.1–7.2、Eq. (11) | ASAP 17 行伪代码、实验方法学（HECTOR/Vitis HLS/Vivado/OR-Tools）、加速比公式 | 复现 ASAP 逻辑或核对实验设置与实现库 |
| [pdf:p9] | Table 2、Fig. 6、Sec. 7.2 | 21 真实基准与 90 合成核表（Table 2）、3 频率 MILP/ASAP 加速比柱状图（Fig. 6）、`rmsnorm`/`randnf_pdf` 案例 | 查看逐基准柱状加速比与 Table 2 明细 |
| [pdf:p10] | Table 3、Fig. 7–8、Sec. 7.2–7.3 | 逐基准 FF/LUT 比值与时序闭合表（Table 3）、RoPE MLIR/RTL 对比（Fig. 7）、合成核求解耗时散点图（Fig. 8） | 核对极端资源项（`rmsnorm` LUT 5.11×）及 MILP 超时分布 |
| [pdf:p11] | Sec. 7.3（续）、Sec. 8、Ref. [1]–[34] | 浮点 37/45 超时统计、结论（3.01× 口径）及前半参考文献 | 核对超时统计与前半引文 |
| [pdf:p12] | Ref. [34]–[49] | 后半参考文献（HECTOR、`egglog`、MapBuf、EqMap 等） | 追溯相关工作出处 |
