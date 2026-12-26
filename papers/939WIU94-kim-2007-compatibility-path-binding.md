# Compatibility Path Based Binding Algorithm for Interconnect Reduction in High Level Synthesis

**作者**：Taemin Kim, Xun Liu
**出处**：IEEE/ACM International Conference on Computer-Aided Design (ICCAD), pp. 435–441（PDF 首页印有 1-4244-1382-6/07/$25.00 ©2007 IEEE 与页码 435，会议全称由 DOI 核实）
**年份**：2007
**DOI**：10.1109/iccad.2007.4397304
**Zotero key**：939WIU94
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
工艺微缩与芯片尺寸增大使全局互连（global interconnects）的 RC 延迟与电容功耗成为 VLSI 瓶颈 [pdf:p1 Sec. 1]。高层次综合（HLS）阶段缺乏物理布局坐标，常以多路复用器（MUX）总输入数近似互连复杂度 [pdf:p1 Abstract, Sec. 1]、[pdf:p2 Sec. 2]。针对给定已调度数据流图（scheduled DFG），本文研究如何协同完成功能单元（FU）与寄存器绑定，在尽量控制 FU 和寄存器开销的前提下最小化 MUX 总输入数，从而缩减全局互连数与版图总线长 [pdf:p1 Abstract, Sec. 1]、[pdf:p3 Sec. 4.2]。

### 方法机制
本文提出基于兼容路径的联合绑定启发式算法 `Path_FU_REG_Bind`，包含 4 个图模型定义与 5 个核心步骤 [pdf:p2–p5 Sec. 4–5, Fig. 3]：

- **核心定义** [pdf:p2–p3 Sec. 4.1, Fig. 2]：
  1. **加权有序兼容图（WOCG）** $G(V,E)$：面向单一运算类型的 DAG；若两运算在不同 c-step 执行且 $u$ 早于 $v$，则建有向边 $u\to v$，边权 $w_{uv}$ 反映数据流依赖与公共输入数（Def. 1）。
  2. **路径与生存期**：WOCG 路径为按调度时刻严格递增的兼容运算序列（Def. 2）；路径生存期 $L(p)$ 为首运算开始至末运算结束时刻（Def. 3）。
  3. **路径兼容图（PCG）** $G_p(V_p,E_p)$：节点为各 WOCG 提取的路径，生存期不重叠则连边，边权反映路径间数据流依赖（Def. 4）。
  4. **旁路变量（side variable）**：路径 $P=\{op_1,\dots,op_n\}$ 中 $op_i$ 生成的变量 $v_i$ 若存在晚于 $op_{i+1}$ 所在 c-step 的使用时刻，则无法仅靠路径共用寄存器保存，记为 side variable（Def. 5）[pdf:p3 Sec. 4.1]、[pdf:p5 Fig. 10]。

- **五步流程（核对 Fig. 3 伪代码与 Sec. 5.2）** [pdf:p3–p5 Sec. 5.2, Fig. 3]：
  1. **Step 1（构造 WOCG，Fig. 3 lines 1–4）**：为每种 FU 类型按 Eq. (1) 赋权并建立 $\text{WOCG}_{\text{futype}}$ [pdf:p3 Fig. 3]、[pdf:p4 Fig. 6]。
  2. **Step 2（FU 绑定，Fig. 3 lines 5–12）**：对各 WOCG 迭代求最长路径 [9] 加入路径集 $P_{\text{futype}}$，并移除路径节点、边及连向该路径的外部边直至图空；每条路径分配 1 个 FU，路径内运算输出默认共享同一寄存器 [pdf:p4 Step 2]、[pdf:p5 Fig. 7]。
  3. **Step 3（跨类型路径合并，Fig. 3 lines 13–19）**：基于所有类型路径构造 PCG（边权仅计路径间数据流依赖，不计跨 FU 公共输入），迭代求最长路径合并形成 mega-path 集合 $P_g$ 并记录生存期；同一 mega-path 输出绑定至单寄存器，其驱动源数不超过所含运算类型数 [pdf:p4 Step 3]、[pdf:p5 Fig. 8–9]。
  4. **Step 4（查找 side variable 与主输入变量，正文记 lines 20–24，Fig. 3 括号记 lines 20–23）**：扫描 $P_g$ 识别需额外寄存器的 side variable，同时查找主输入变量（常量不绑定寄存器），并记录各自起止使用时刻 [pdf:p3 Fig. 3]、[pdf:p5 Step 4, Fig. 10]。
  5. **Step 5（最终寄存器绑定，正文记 line 25，Fig. 3 括号记 lines 24–25）**：汇总 mega-path、side variable 与主输入变量生存期，用左边缘算法（LEA [17]）合并无重叠生存期的寄存器 [pdf:p3 Fig. 3]、[pdf:p5 Step 5]。

### 精确边界条件
- **已验证范围**：在 11 个 DSP 数据流基准（源自 [24]，由 C 转 MATLAB 后经内部编译器生成 DFG）上完成 RTL 绑定及 Cadence SOC Encounter 布局布线验证，评测 MUX 输入数、全局互连数、总全局线长、寄存器数与加/乘法器数 [pdf:p5 Sec. 6]、[pdf:p6–p7 Table 1–5]。
- **显式前置条件**：输入为已调度 DFG（调度在绑定之前完成）[pdf:p3 Sec. 4.2]、[pdf:p5 Sec. 6]；评测对象为无控制依赖（no control dependency）的数据流程序 [pdf:p5 Sec. 6]；采用分布式寄存器架构而非寄存器堆 [pdf:p2 Sec. 2]；常量不绑定寄存器 [pdf:p5 Step 4]。
- **本文未涵盖或未报告**：未报告工艺节点、标准单元库、数据位宽、时钟频率、关键路径延迟、芯片总面积（摘要仅定性提及 minor area overhead）、功耗、算法运行时间与复杂度分析 [pdf:p1 Abstract]、[pdf:p5–p7 Sec. 6]；未报告 Table 3 总线长的物理单位 [pdf:p6 Table 3]；未报告调度算法、内部编译器细节及主输入寄存器单列占比；未涉及含控制分支（CDFG）、多周期/流水线 FU 扩展或 FPGA 上板实测 [pdf:p5–p7 Sec. 6–7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与参数
- **WOCG 边权** [pdf:p3 Eq. (1)]：$W_{ij} = \alpha * F_{ij} + NIN_{ij} + 1$。其中 $i,j$ 为起止节点索引（$v_i$ 调度早于 $v_j$）；$F_{ij}\in\{0,1\}$ 表示是否存在数据流依赖；$NIN_{ij}$ 为公共输入个数；$\alpha$ 为数据流依赖权重常数，本文取 $\alpha=2$；无依赖且无公共输入时边权为 $1$ [pdf:p3 Sec. 5.2]。
- **PCG 边权**：按类似方式仅计路径间数据流依赖、不计公共输入，原文未单列显式公式 [pdf:p4 Step 3]。

### 实验配置与基线
- **工具与流程**：C++ 实现并集成至自研 MATLAB-to-Verilog HLS 工具；内部编译器生成并调度 DFG，绑定后输出 Verilog RTL，再由 Cadence SOC Encounter 生成版图并测量全局互连（定义为 FU 与/或寄存器间互连）总长度 [pdf:p1 Abstract]、[pdf:p5 Sec. 6]。
- **基准与基线**：11 个源自 [24] 的 DSP 基准（`aircraft`, `chem`, `dir`, `feig_dct`, `honda`, `mcm`, `pr`, `u5ml`, `wang`, `arai`, `lee`）；对比 3 种基线：Left Edge Algorithm（`leftedge`/LEA [17]）、Weighted Bipartite Matching（`bipartite` [5]）与 `k-cofamily` [4] [pdf:p5 Sec. 6]、[pdf:p6 Table 1]。

### 核心量化结果（Table 1–5 汇总）
Table 1–3 以本文（ours = 1.000）归一化，Table 4–5 以 LEA（leftedge = 1）归一化 [pdf:p6 Table 1–3]、[pdf:p7 Table 4–5]：

| 指标（表号） | 口径 / 代表基准 | ours | leftedge [17] | bipartite [5] | k-cofamily [4] |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **MUX 输入数**（Table 1）[pdf:p6] | `aircraft` / `arai` | 1384 / 69 | 2901 / 97 | 1597 / 81 | 2888 / 83 |
| | 11 基准 AVG（ours=1.000） | **1.000** | 1.588 | 1.118 | 1.436 |
| **全局互连数**（Table 2）[pdf:p6] | `aircraft` / `arai` | 5.89E4 / 3.00E3 | 7.60E4 / 3.90E3 | 6.10E4 / 3.17E3 | 7.55E4 / 3.26E3 |
| | 11 基准 AVG（ours=1.000） | **1.000** | 1.352 | 1.079 | 1.241 |
| **总全局线长**（Table 3，无单位）[pdf:p6] | `aircraft` / `arai` | 8.78E7 / 3.42E5 | 1.14E8 / 4.31E5 | 9.41E7 / 4.07E5 | 1.12E8 / 4.20E5 |
| | 11 基准 AVG（ours=1.000） | **1.000** | 1.300 | 1.101 | 1.223 |
| **寄存器数**（Table 4）[pdf:p7] | `aircraft`/`feig_dct`/`pr`/`wang` | 1176/97/20/19 | 1176/94/15/17 | 未单列 | 未单列 |
| | 11 基准 AVG（leftedge=1） | **1.04** | 1 | 未单列 | 未单列 |
| **FU 数 $N_+/N_*$**（Table 5）[pdf:p7] | `aircraft` / `feig_dct` / `wang` / `arai` | 52/1159 ; 15/8 ; 8/10 ; 8/3 | 52/1159 ; 12/8 ; 8/8 ; 8/2 | 未单列 | 未单列 |
| | 11 基准 AVG（leftedge=1） | **1.02 / 1.07** | 1 / 1 | 未单列 | 未单列 |

- **资源开销明细**：11 基准中 8 个寄存器数与 LEA 持平，仅 `feig_dct`（1.03×）、`pr`（1.33×）、`wang`（1.12×）增加，均值 +4% [pdf:p7 Table 4]；$N_+$ 仅 `feig_dct` 增加（1.25×，均值 +2%），$N_*$ 仅 `wang`（1.25×）与 `arai`（1.5×）增加（均值 +7%）[pdf:p7 Table 5]。
- **原稿口径注记**：(1) Table 1–3 以 `ours=1.000` 归一化，正文直接将 `AVG - 1.000` 记作相对各基线的平均减少百分比（MUX 输入 58.8%/11.8%/43.6%，全局互连 35.2%/7.9%/24.1%，总线长 30.0%/10.1%/22.3%），未按 `(基线-ours)/基线` 折算 [pdf:p1 Abstract]、[pdf:p5–p6 Sec. 6, Table 1–3]；(2) 正文将 Step 4 记为 lines 20–24、Step 5 记为 line 25，而 Fig. 3 左侧括号将 lines 20–23 括为 `step4`、lines 24–25 括为 `step5` [pdf:p3 Fig. 3]、[pdf:p5 Step 4–5]；(3) 正文称 Table 5 第 6 与第 9 列为归一化 $N_+$、$N_*$，实际第 6–7 列为 leftedge 归一化、第 8–9 列为 ours 归一化 [pdf:p7 Sec. 6, Table 5]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 原文资产编号与章节 | 展示内容与核心事实 | 建议直看原页场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、Abstract、Sec. 1、Sec. 2（部分） | 论文身份、互连瓶颈背景、五步法概览与主要量化摘要；文献综述前两类（min-cut 图划分与物理布局驱动 HLS） | 核对作者单位、发表年份、整体立论与摘要汇总数据 |
| [pdf:p2] | Fig. 1(a)–(g)、Sec. 2（续）、Sec. 3、Sec. 4.1（Def. 1–2） | 6 节点纯加法 DFG 动机示例：无互连优化绑定 vs 互连导向绑定（同为 2 加法器、4 寄存器，MUX 输入从 16 降至 8，减半）；WOCG 与路径定义 | 直观核对 MUX 输入数统计方式及分布式寄存器网表连线差异 |
| [pdf:p3] | Fig. 2(a)–(c)、Fig. 3、Sec. 4.1（Def. 3–5）、Sec. 4.2、Sec. 5.1–5.2、Eq. (1) | PCG 构造示例与 side variable 示意；嵌入式图片伪代码 `Path_FU_REG_Bind`（25 行）；Eq. (1) 边权公式（$\alpha=2$） | **必看页**：核验 Fig. 3 伪代码全文及 step4/step5 行号括号归属微差 |
| [pdf:p4] | Fig. 4(a)–(d)、Fig. 5(a)–(d)、Fig. 6、Sec. 5.2（Step 1–3） | Fig. 4 展示数据流依赖将 MUX 输入由 8 降至 0；Fig. 5 展示公共输入将 MUX 输入由 11 降至 10；Fig. 6 为由 Fig. 1(a) 构造的带权 WOCG；Step 2–3 机制详述 | 核验数据流依赖与公共输入对 MUX 输入的具体削减机制及 WOCG 边权算例 |
| [pdf:p5] | Fig. 7(a)–(b)、Fig. 8(a)–(c)、Fig. 9、Fig. 10(a)–(b)、Sec. 5.2（Step 4–5）、Sec. 6（部分） | WOCG 迭代删最长路径过程、PCG 跨类型路径合并及双驱动寄存器绑定示意、side variable $v_2'$ 额外寄存器插入示意；实验环境、工具链与 Table 1–5 文字解读 | 核验路径合并、side variable 处理示意图及 Cadence SOC Encounter 实验口径 |
| [pdf:p6] | Table 1、Table 2、Table 3 | 11 个 DSP 基准在 4 种算法下的 MUX 输入数、全局互连数与总全局线长完整绝对值及归一化值（ours=1.000） | 核查任意单个基准的原始数值与归一化汇总均值 |
| [pdf:p7] | Sec. 6（尾）、Sec. 7、Table 4、Table 5、Sec. 8 References（[1]–[27]） | 11 个基准上本文与 LEA 的寄存器数及加法器/乘法器数对照表；全文结论与 27 篇参考文献 | 核查各基准寄存器/FU 增幅明细、Table 5 列结构及基线文献出处（[4],[5],[17],[24]） |
