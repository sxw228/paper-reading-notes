# Graph Neural Networks for High-Level Synthesis Design Space Exploration

**作者**：Lorenzo Ferretti, Andrea Cini, Georgios Zacharopoulos, Cesare Alippi, Laura Pozzi
**出处**：ACM Transactions on Design Automation of Electronic Systems (TODAES), Vol. 28, No. 2, Article 25
**年份**：2022
**DOI**：10.1145/3570925
**Zotero key**：CV2X2APN

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向 FPGA 的 HLS 设计空间探索（DSE）需在编译指令（pragma）笛卡尔积配置空间 $X_D$ 中寻找有效延迟（周期数乘估计时钟周期）与资源（FF、LUT、DSP、BRAM 利用率）的帕累托集 $P_D$ [pdf:p3–p4 Sec. 2.1]。因空间指数增长且综合耗时高，穷举不可行；既有解析模型依赖特定工具逆向且难泛化，定长向量学习难以刻画任意规模的程序结构 [pdf:p1–p2 Sec. 1] [pdf:p4 Sec. 2.2] [pdf:p15–p16 Sec. 5]。论文提出 `gnn4hls`，以图表示学习联合预测延迟与资源，并通过少样本微调迁移至新配置空间 [pdf:p1–p2 Sec. 1]。

### 方法机制
1. **混合控制数据流图（HCDFG，$\mathcal{G}_{\mathrm{hls}}$）**：融合 CFG 与 DFG，经定制 LLVM IR 遍、Clang AST、源码分析与 Frama-C 依赖分析构建 [pdf:p6–p7 Sec. 3.1] [pdf:p10 Sec. 4]。相比传统 CFG，按指令细化基本块，将单条主存读写拆为独立节点，分循环（L）、读（R）、写（W）、调用、标准（B）并增设参数块（P）[pdf:p5–p6 Sec. 3.1] [pdf:p5 Fig. 2]。边 $e_{i,j}$ 为 3 维独热编码（控制、参数 def-use 数据、参数流）；节点 $v_i$ 含 27 维特征（类型、块特征与指令值，指令数、循环次数、分区因子与数据类型取对数）[pdf:p6–p7 Sec. 3.1]。原稿微差：正文写类型 5 + 属性 14 + 指令 7 维（和 26），图 2 图例标 1–5、6–19、20–27 维（指令 8 维，和 27，印作 `20st`）[pdf:p5 Fig. 2] [pdf:p6 Sec. 3.1]。全局向量 $u$ 拼接指令数、参数数及配置指令均值、中位数相对空间均值、中位数的单位方差归一化偏差 [pdf:p7 Eq. (3)]。
2. **注意力 MPNN（`gnn4hls`）**：含独立 MLP 编码器、多层传播块与回归头 [pdf:p8 Fig. 3]。每层先对入边消息 `MEAN` 聚合更新节点，再由上层全局状态经多头注意力对节点加权 `SUM` 聚合更新 $u^t$，避免末端池化瓶颈；末层池化节点与 $u^T$ 拼接后由单一 MLP 联合预测延迟及 FF、LUT、DSP 对数值 [pdf:p7–p8 Sec. 3.2] [pdf:p10 Sec. 4]。
3. **迁移微调与迭代帕累托 DSE**：在历史综合库离线一次性预训练；面对新函数时随机综合小比例样本微调并预测其余配置，按加权资源开销 $C$ 与预测延迟迭代剥离最多 5 轮估计帕累托前沿再综合验证 [pdf:p9–p10 Sec. 3.3] [pdf:p9 Fig. 4] [pdf:p13–p14 Sec. 4]。

### 精确边界条件
- **已验证范围**：MachSuite 6 类基准（`gemm`、`spmv`、`radix sort`、`Stencil`、`md`、`backprop`）共 23 函数（SLOC 28–127，$|CS|$ 392–31,213，共 103,093 配置）及加密域 `aes` 2 函数 [pdf:p10–p11 Table 1] [pdf:p14–p15 Sec. 4.1]；工具 `VivadoHLS 2018.2`、器件 `ZynqMP Ultrascale+ (xczu9eg)`、主时钟 `10 ns`（`local_scan` 另测 `5`、`20`、`50 ns`）[pdf:p10 Sec. 4] [pdf:p14 Sec. 4.1]；5 类指令（资源类型、数组分区类型与因子、循环展开、函数内联）[pdf:p11 Table 1]。
- **显式前置条件**：依赖 `db4hls` 预训练，并需综合目标空间至多 5% 样本微调（原稿微差：两处分别写上限 150 设计与 128 点）[pdf:p12–p13 Sec. 4]；前端依赖 LLVM、Clang、Frama-C，明确不支持 C `struct` 与全局数组 [pdf:p10 Sec. 4] [pdf:p15 Footnote 4]；仅在库内可综合子集上探索 [pdf:p13 Sec. 4]。
- **本文未涵盖或未报告**：未预测 BRAM（因 DSE 未改变 BRAM 占用）[pdf:p4 Footnote 1]；未涵盖功耗、布局布线后实测、循环流水线（pipeline）及跨工具、版本、器件迁移 [pdf:p18 Sec. 6]；未报告参数量、预训练耗时、损失函数形式、`zero-shot` 与边消融精确均值及各函数综合数（除 `local_scan` 与 `aes`）；与 `HLScope+`、`MPSeeker` 仅为引用原论文指标的定性对照 [pdf:p11 Footnote 3] [pdf:p12 Fig. 6] [pdf:p13 Fig. 7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **通用 MPNN** [pdf:p4 Eq. (1)–(2)]：$v_i^t = \tau_v^t(v_i^{t-1}, \mathrm{AGGR}_v\{\psi_v^t(v_j^{t-1}, v_i^{t-1}, e_{j,i})\}, u^{t-1})$，$u^t = \tau_u^t(u^{t-1}, \mathrm{AGGR}_u\{\psi_u^t(v_i^t, u^{t-1})\})$。
- **全局属性** [pdf:p7 Eq. (3)]：$u = l \parallel p \parallel (s - c) \parallel (s' - c')$（$l$ 指令数，$p$ 参数数，$s, c \in \mathbb{R}^5$ 为空间与配置指令均值，$s', c'$ 为中位数，差值单位方差归一化）。
- **编码与传播** [pdf:p8 Eq. (4)–(8)]：独立 MLP 编码 $v_i^0, u^0, e_{i,j}^{\mathrm{enc}}$（Eq. 4）；节点 $v_i^t = \mathrm{MLP}_{\tau_v}^t(v_i^{t-1} \parallel \mathrm{MEAN}\{\mathrm{MLP}_{\psi_v}^t(v_j^{t-1} \parallel e_{j,i}^{\mathrm{enc}})\})$（Eq. 5）；全局注意力 $r_i^t = \mathrm{MLP}_\alpha(u^{t-1}, v_i^t)$，$\alpha_i^t = \mathrm{softmax}_i(r_i^t)$，$u^t = \mathrm{MLP}_{\tau_u}^t(u^{t-1} \parallel \mathrm{SUM}\{\alpha_i^t \odot \mathrm{MLP}_{\psi_u}^t(v_i^{t-1})\})$（Eq. 6–8；注：Eq. 8 印作 $v_i^{t-1}$ 而 Eq. 2、6 为 $v_i^t$，图 3 末层标 $u^K$ 而正文标 $u^T$ [pdf:p8 Fig. 3]）。
- **资源开销与 ADRS** [pdf:p9 Eq. (9)] [pdf:p13 Eq. (10)–(11)]：$C = \frac{1}{4}(\mathrm{FF}_r + \mathrm{LUT}_r + \mathrm{DSP}_r + \mathrm{BRAM}_r)$，各项为已用与可用比值（Eq. 9）；$\mathrm{ADRS}(\bar{P}, P) = \frac{1}{|P|}\sum_{p\in P}\min_{\bar{p}\in \bar{P}} d(\bar{p}, p)$，$d(\bar{p}, p) = \max\{0, (A_{\bar{p}}-A_p)\div A_p, (L_{\bar{p}}-L_p)\div L_p\}$（Eq. 10–11；Eq. 10 分母印作 $P$）。

### 实验配置与基线
- **平台与超参数**：`db4hls`（`VivadoHLS 2018.2`，`xczu9eg`，时钟 `10 ns`）；计时与微调测于 Xeon Silver 2.10 GHz 与 Titan V GPU [pdf:p10 Sec. 4] [pdf:p12 Sec. 4]。GNN 为 4 传播块、每块 2 头注意力，单层 ELU MLP（节点 128、全局 256 维）；Adam 训练 800 轮、lr 0.001、批 128、梯度裁剪 3、对数目标、无正则化 [pdf:p10 Sec. 4]。
- **评测与基线**：预测按 70% 训练、10% 验证、20% 测试划分（5 种子），基线为参数相当的 DeepSets（5 层 512 维 ReLU + `SUM` + 1 层 512 维 ReLU），并定性对照 `HLScope+` 与 `MPSeeker` [pdf:p10–p11 Sec. 4]。DSE 留一法在其余 22 函数预训练，目标采样至多 5%（上限 128 点，批 32，150 步 SGD，GPU 耗时小于 5 min），40 次运行均值对比 `prior-knowl` [14] 与 `zero-shot` [pdf:p12–p13 Sec. 4]。

### 核心量化结果表

| 评测任务 | 指标 | `gnn4hls` 实测 | 基线或对照 | 备注与源页 |
|---|---|---|---|---|
| 预测精度（23 函数） | 平均 MAPE | **2.7%** | DeepSets **15.4%** | 降超 82%，5 种子 [pdf:p11 Sec. 4] |
| 分项预测 | 延迟、FF、LUT、DSP MAPE | **2.1%、4.8%、2.6%、1.3%** | `HLScope+` 1.1%；`MPSeeker` 14.7%、13.2%、12.7% | 文献定性对照；无 BRAM [pdf:p11 Sec. 4] |
| 推理耗时（`get_delta_matrix_weights2`） | 单点与全空间 | CPU **≈10 ms** 每点；GPU **≈3.5 s** 全空间（**≈0.11 ms** 每点） | 解析模拟器为秒至分钟级 | Xeon Silver 与 Titan V [pdf:p12–p13 Sec. 4] |
| 留一法 DSE（23 函数） | 平均 ADRS（40 次） | **0.20**（范围 **0.0001–1.3**） | `prior-knowl` **0.45**；`zero-shot` 未报值 | 降 55%，离群点少 [pdf:p11 Table 1] [pdf:p13 Sec. 4] |
| 最低延迟达成率 | 平均 $S_{\mathrm{rel}}^{\max}$ | **0.94x**（范围 **0.60x–1x**） | 上限 1x；基线未报 | 最低 `local_scan`，最高 `bias_second_layer` [pdf:p11 Table 1] [pdf:p13 Sec. 4] |
| 时钟迁移（`local_scan`） | ADRS（综合数） | 5 ns **0.058**(94)；10 ns **0.162**(89)；20 ns **0.076**(92)；50 ns **0.098**(91) | 10 ns 预训练微调 | Table 1 载 0.167；50 ns 误印 200 MHz [pdf:p11 Table 1] [pdf:p14 Sec. 4.1] |
| 跨应用域（`aes`） | ADRS（综合数） | `aes_addRoundKey` **0.016**(37)；`_cpy` **0.006**(29)；均值 **0.011** | 训练集无加密域 | 仅选无 `struct`、全局数组函数 [pdf:p14–p15 Sec. 4.1] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与章节 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页、摘要 | 题名、五位作者（共一注记）、TODAES 题录与摘要 | 核对题录与摘要声明 |
| [pdf:p2] | Sec. 1 | HLS-DSE 动机、`gnn4hls` 贡献与章节安排 | 核对引言立论与贡献 |
| [pdf:p3] | Fig. 1、Sec. 2.1 | `sum_scan` HLS 流程图、配置空间与有效延迟定义 | 查看示例源码与流程 |
| [pdf:p4] | Eq. (1)–(2)、Footnote 1、Sec. 2.2、3.1 | 帕累托定义、BRAM 排除说明、通用 MPNN 与 CFG | 核对 BRAM 说明与 Eq. 1–2 |
| [pdf:p5] | Fig. 2、Sec. 3.1 | CFG、DFG 与 HCDFG 对比图、27 维节点与 3 维边图例 | 核对节点拆分与图例微差 |
| [pdf:p6] | Sec. 3.1（续） | DFG 与 HCDFG 三类边、LLVM 与 Clang 特征提取 | 核对特征来源与 5+14+7 |
| [pdf:p7] | Eq. (3)、Sec. 3.1–3.2 | 对数缩放、全局向量 $u$ 构造与注意力动机 | 核对全局偏差编码公式 |
| [pdf:p8] | Fig. 3、Eq. (4)–(8)、Sec. 3.2 | `gnn4hls` 架构图（4 目标）、编码与注意力公式 | 核对网络流与 Eq. 6–8 下标 |
| [pdf:p9] | Fig. 4、Eq. (9)、Sec. 3.3 | 三阶段迁移 DSE 框图与加权资源开销公式 $C$ | 查看迁移闭环与代价定义 |
| [pdf:p10] | Sec. 4、Footnote 2 | `db4hls` 23 函数、VivadoHLS 2018.2、`xczu9eg` 与超参 | 核对平台、超参与基线 |
| [pdf:p11] | Table 1、Footnote 3、Sec. 4 | 23 函数清单（SLOC、指令、$|CS|$、ADRS、$S_{\mathrm{rel}}^{\max}$）与 MAPE | 查单函数规模、ADRS 与加速比 |
| [pdf:p12] | Fig. 5、Fig. 6、Sec. 4 | MAPE 对比箱线图、图边消融箱线图与推理耗时 | 看误差分布与边消融幅度 |
| [pdf:p13] | Fig. 7、Fig. 8、Eq. (10)–(11)、Sec. 4 | 留一法 ADRS 箱线图、1–5 轮帕累托双轴图与 ADRS 式 | 看离群点与多轮收敛趋势 |
| [pdf:p14] | Sec. 4（续）、Sec. 4.1 | 综合数高于 `prior-knowl` 解释与 `local_scan` 时钟迁移 | 核对时钟数值与 50 ns 笔误 |
| [pdf:p15] | Fig. 9、Fig. 10、Footnote 4、Sec. 4.1、5 | 时钟与 5 域 ADRS 箱线图、`aes` 结果与前端限制 | 看迁移分布与 `struct` 限制 |
| [pdf:p16] | Sec. 5 | 解析模型（SODA、PolySA、COMBA、Aladdin 等）与黑盒综述 | 查解析与向量学习局限 |
| [pdf:p17] | Sec. 5（续）、Sec. 6 | 元启发式、先验迁移、GNN-HLS（含 IronMan 对比）与结论开头 | 查与 IronMan 差异定位 |
| [pdf:p18] | Sec. 6、Refs [1]–[17] | 总结、未来方向（少样本、跨版本、RL）与前 17 文献 | 核对作者显式局限与方向 |
| [pdf:p19] | Refs [18]–[40] | 参考文献 [18]–[40]（LLVM、MachSuite、操作延迟 GNN 等） | 回查基准与相关文献 |
| [pdf:p20] | Refs [41]–[57]、审稿日期 | 参考文献 [41]–[57]（GAT、VivadoHLS、IronMan、DeepSets）与日期 | 回查基线文献与录用日期 |
