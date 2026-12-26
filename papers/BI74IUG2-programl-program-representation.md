# ProGraML: A Graph-based Program Representation for Data Flow Analysis and Compiler Optimizations

**作者**：Chris Cummins*, Zacharias V. Fisches*, Tal Ben-Nun, Torsten Hoefler, Michael O'Boyle, Hugh Leather（*Equal contribution）
**出处**：Proceedings of the 38th International Conference on Machine Learning (ICML), PMLR 139
**年份**：2021
**DOI**：未报告
**Zotero key**：BI74IUG2
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
ML 广泛用于编译器优化启发式，但现有表示难以复现基础数据流分析（如 liveness、available expressions），说明其尚不具备可靠的程序语义推理能力 [pdf:p1 Abstract, Sec. 1]。定长静态特征易受死代码干扰 [pdf:p1 Sec. 1]；源码/AST 表示（如 code2vec）对命名与风格敏感且无法处理已部分优化的 IR [pdf:p1–p3 Sec. 1–2, Fig. 2a]；现有 IR 图表示丢失关键语义：CDFG 仅保留操作码而省略操作数、变量、常量与数据类型，XFG 省略控制流边、变量/常量节点及参数顺序，无法区分非交换运算（如 `fdiv`） [pdf:p1–p3 Sec. 1–2, Fig. 2b–c]。

### 方法机制
1. **ProGraML 图构建**：单次 $\mathcal{O}(|V|+|E|)$ 遍历编译器 IR，生成语言与编译器无关的有向多重图 $G=(V,E)$ [pdf:p3–p4 Sec. 3, Fig. 3]：
   - **控制流**：每条指令建一顶点，控制边带递增位置属性以区分分支；控制边不跨函数，$|F|$ 个函数形成 $|F|$ 个控制不连通子图 [pdf:p3–p4 Sec. 3(I)(III), Fig. 3b]。
   - **数据流**：变量（椭圆）与常量（菱形）作独立顶点，有向数据边表征 use/def 关系并带操作数位置属性；不同作用域变量分属不同顶点，数据边可跨函数（如全局常量） [pdf:p3–p4 Sec. 3(II)–(III), Fig. 3c]。
   - **调用流**：调用边连调用点至被调函数入口，返回边连各终止指令回调用点；支持外部链接时增设 `[external]` 顶点连外部可见函数，未定义外部函数各自建单指令哑函数顶点 [pdf:p4 Sec. 3(III), Fig. 3d]。
2. **GGNN 消息传递模型**：以 MPNN 模拟经典数据流分析的传递函数与汇合算子 [pdf:p4–p5 Sec. 4]：
   - **输入编码**：顶点映射为可学习向量 $h_v^0\in\mathbb{R}^d$；LLVM-IR 以指令名（如 `store`）和变量/常量类型（如 `i32*`）建词表，未见键归未知嵌入 [pdf:p5 Sec. 4(I)]。
   - **消息传播与更新**：由常值正弦位置编码生成位置门控调制邻居状态，按边类型线性变换后取邻域均值聚合；为每条边增设独立类型的反向边以支持后向分析；用 GRU 更新并迭代 $T$ 步 [pdf:p5 Sec. 4(II)]。
   - **结果读出**：带 $h_v^0$ 跳跃门控的读出头输出逐指令或逐变量分类概率 [pdf:p5–p6 Sec. 4(III)]。
3. **DeepDataFlow 基准**：由 2.56 亿行 LLVM-IR（461k 程序）构建 5 项数据流监督任务（Reachability、Dominance、DataDep、Liveness、Subexpressions），共 15.4M 样本、85 亿标签；图均值 581 顶点、1,051 边 [pdf:p2 Sec. 1] [pdf:p5–p6 Sec. 5.1, Fig. 4]。

### 精确边界条件
- **已验证范围**：词表与数据流实验仅在 **LLVM-IR**（DeepDataFlow）上进行；正文提及提供 XLA IR 实现但未报告 XLA 定量结果 [pdf:p2 Sec. 1] [pdf:p5–p7 Sec. 5]。数据流任务采用单根顶点查询二元分类，训练固定 $T=30$ 且剔除传统需 $>30$ 步的训练/验证图；测试覆盖 DDF-30（$T=30$，除 28.7% 图）、DDF-60（$T=60$，除 19.6% 图）与全量 DDF（$T=200$，9.6% 图需 $>200$ 步，最大 28,727 步） [pdf:p6–p7 Sec. 5.2–5.3, Table 2]。下游验证 OpenCL 异构设备映射与 104 类算法分类（含 7 项消融） [pdf:p8–p9 Sec. 6, Table 3–4]。
- **显式前置条件**：依赖编译器前端生成 IR 及各 IR 的嵌入键映射 $f:v\mapsto h_v^0$ [pdf:p4 Fig. 3a] [pdf:p5 Sec. 4(I)]；纯静态分析，无需运行时追踪或手工规则 DSL [pdf:p2 Sec. 2]；每项数据流任务单独训练模型，并在输入嵌入拼接 one-hot 顶点选择器 [pdf:p5–p6 Sec. 5.1–5.2]。
- **本文未涵盖或未报告**：本 10 页 ICML 正文版不含正文引用的 Appendix A、B、C.2、D.1、D.2 [pdf:p5–p8 Sec. 5–6]；未报告模型参数量、显存、训练耗时、单图推理延迟及与传统求解器的速度对比 [pdf:p5–p8 Sec. 5–6]；全量 DDF（$T=200$）暴露 MPNN 扩展性瓶颈（Dominance/Liveness 过近似致精确率骤降，Reachability/DataDep 步数不足致召回下降），动态稀疏传播与自适应迭代留作未来工作 [pdf:p7–p9 Sec. 5.3, Sec. 7, Table 2]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
1. **位置门控消息函数** [pdf:p5 Sec. 4(II)]：$M(h_w^{t-1}, e_{wv}) = W_{\text{type}(e_{wv})} (h_w^{t-1} \odot p(e_{wv})) + b_{\text{type}(e_{wv})}$，其中 $h_w^{t-1}\in\mathbb{R}^d$ 为邻居状态，$\text{type}(e_{wv})$ 区分控制/数据/调用及对应反向边，消息经邻域均值聚合后送入 GRU 更新。
2. **位置门控向量** [pdf:p5 Sec. 4(II)]：$p(e_{wv}) = 2\sigma(W_p\,\text{emb}(e_{wv}) + b_p)$，其中 $\text{emb}(e_{wv})$ 为常值正弦位置编码，$\sigma(\cdot)$ 为 sigmoid。
3. **节点读出头** [pdf:p5–p6 Sec. 4(III)]：$R_v(h_v^T, h_v^0) = \sigma(f(h_v^T, h_v^0)) \cdot g(h_v^T)$，其中 $f, g$ 为线性层，$h_v^0$ 经门控构成跳跃连接。

### 实验配置摘要
- **数据流分析**：DeepDataFlow 按 3:1:1 划分训练/验证/测试；全预测 true 的平凡基线 F1=0.073 [pdf:p5 Sec. 5.1]。基线为 inst2vec（200 维预训练词向量+LSTM+逐 token 选择器）与 CDFG（75 操作码词表，同款 GGNN）；CDFG 与 ProGraML 用随机初始化 32 维嵌入，训练固定 $T=30$ [pdf:p5–p6 Sec. 5.2]。
- **异构设备映射**：OpenCL DevMap（7 套件 256 个 kernel，AMD/NVIDIA 两组 CPU/GPU 共 680 样本），基线含 Static Mapping、DeepTune、$\text{DeepTune}_{\text{IR}}$、inst2vec [pdf:p8 Sec. 6.1, Table 3]。
- **算法分类**：Mou et al. (2016) 104 类算法（每类约 500 份），多编译选项扩增至 240k 样本，验证/测试各约 10k；基线含 TBCNN、NCC、XFG [pdf:p8 Sec. 6.2, Table 4a]。

### 核心量化结果

**表 A：LLVM-IR 词表规模与测试集顶点覆盖率** [pdf:p7 Table 1]

| 方法 | 词表规模 | 测试覆盖率 |
|---|---:|---:|
| inst2vec / CDFG / **ProGraML** | 8,565 / 75 / 2,230 | 34.0% / 47.5% / **98.3%** |

**表 B：DeepDataFlow 五项分析（P / R / F1）** [pdf:p7 Table 2]

| 任务（示例优化） | inst2vec (DDF-30) | CDFG (DDF-30) | ProGraML (DDF-30) | ProGraML (DDF-60) | ProGraML (DDF, $T=200$) |
|---|---:|---:|---:|---:|---:|
| Reachability（死代码消除） | 0.105 / 0.007 / 0.012 | **1.000** / 0.996 / **0.998** | 0.998 / **0.998** / **0.998** | 0.997 / 0.998 / 0.997 | 0.996 / 0.917 / 0.943 |
| Dominance（全局代码移动） | 0.053 / 0.002 / 0.004 | 0.999 / **1.000** / 0.999 | **1.000** / **1.000** / **1.000** | 0.983 / 1.000 / 0.991 | 0.066 / 0.950 / 0.123 |
| DataDep（指令调度） | — | — | **0.998** / **0.997** / **0.997** | 0.992 / 0.996 / 0.993 | 0.987 / 0.949 / 0.965 |
| Liveness（寄存器分配） | — | — | **0.962** / **0.916** / **0.937** | 0.931 / 0.955 / 0.939 | 0.476 / 0.925 / 0.625 |
| Subexpressions（公共子表达式） | 0.000 / 0.000 / 0.000 | 0.139 / 0.005 / 0.009 | **0.997** / **0.996** / **0.996** | 0.954 / 0.999 / 0.967 | 0.938 / 0.992 / 0.959 |

注：原稿口径微差并列——第 2 页贡献列表称受限规模内全任务 F1 $\ge 0.939$ [pdf:p2 Sec. 1]，而 Table 2 中 Liveness 在 DDF-30 为 0.937、在 DDF-60 为 0.939 [pdf:p7 Table 2]。inst2vec 与 CDFG 不支持逐变量分类，故 DataDep/Liveness 为“—” [pdf:p6–p7 Sec. 5.3, Table 2]。

**表 C：下游任务测试误差（Error [%]）与算法分类消融** [pdf:p8 Sec. 6, Table 3–4]

| 任务 / 消融 | 方法或消融设置 | 测试误差 [%] | 备注 / 相对变化 |
|---|---|---:|---|
| 设备映射（AMD / NVIDIA） | Static / DeepTune / $\text{DeepTune}_{\text{IR}}$ / inst2vec | 41.2, 28.1, 26.2, 19.7；43.1, 39.0, 31.6, 21.5 | 基线误差 [pdf:p8 Table 3] |
| 设备映射（AMD / NVIDIA） | **ProGraML** | **13.4** / **20.0** | F1 0.88（AMD）/ 0.80（NVIDIA） [pdf:p8 Sec. 6.1] |
| 算法分类（104 类） | TBCNN / NCC / XFG(inst2vec) / XFG / **ProGraML** | 6.00 / 5.17 / 4.56 / 4.29 / **3.38** | 相对 ProGraML +77.5, +53.0, +34.9, +26.9% [pdf:p8 Table 4a] |
| 算法分类消融（vs 3.38%） | No vocab / inst2vec vocab | 3.70 / 3.78 | +9.5% / +11.8% [pdf:p8 Table 4b] |
| 算法分类消融（vs 3.38%） | No control / No data / No call edges | 3.88 / 7.76 / 3.88 | +14.8% / **+129.6%** / +14.8% [pdf:p8 Table 4b] |
| 算法分类消融（vs 3.38%） | No backward edges / No edge positions | 4.16 / 3.43 | +23.1% / +1.5% [pdf:p8 Table 4b] |

注：正文概述两项下游任务相对先前 SOTA 分别降低测试误差 $1.20\times$ 与 $1.35\times$ [pdf:p8 Sec. 6]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 页面核心内容 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. 1, Fig. 1 | 元信息（ICML 2021, PMLR 139）、研究动机、Fig. 1（编译器 IR→ProGraML→MPNN 框架） | 核对出处与系统总览 |
| [pdf:p2] | Sec. 1（续）, Sec. 2 | 三项贡献（含 GitHub 与 DeepDataFlow 规模）、源码/AST/动态图相关工作 | 核对贡献口径（含 $\ge 0.939$ 表述） |
| [pdf:p3] | Fig. 2, Sec. 2（续）, Sec. 3(I)–(II) | Fig. 2（code2vec 命名敏感、CDFG 缺操作数、XFG 无序 `fdiv`）；IR 图综述；控制/数据流定义 | 核对反例图（Fig. 2a 文本层概率错位，以原图为准） |
| [pdf:p4] | Fig. 3, Sec. 3(II)–(III), Sec. 4 | Fig. 3（Fibonacci 的 LLVM-IR 四步构图）；调用流与外部/哑函数规则；MPNN 引言 | 核对节点/边/位置属性与跨函数规则 |
| [pdf:p5] | Sec. 4(I)–(III), Sec. 5–5.2(I) | 词表构造、位置门控消息函数与读出头公式；DeepDataFlow 与 inst2vec 基线 | 核对 GGNN 公式与基线设置 |
| [pdf:p6] | Fig. 4, Sec. 5.2–5.3 | Fig. 4（五项数据流任务输入选择器与输出二元标签图）；GGNN 设定与 DDF-30 讨论 | 理解五项任务图输入输出形态 |
| [pdf:p7] | Table 1, Fig. 5, Table 2, Sec. 5.3（续） | Table 1（词表覆盖）、Fig. 5（10k 验证 F1 曲线）、Table 2（DDF-30/60/全量结果）；扩展性分析 | 核对全套数据流指标与 $T=200$ 失效机理 |
| [pdf:p8] | Table 3, Table 4(a)–(b), Sec. 6–6.2 | Table 3（设备映射误差）、Table 4a（104 类算法分类）、Table 4b（7 项组件消融） | 核对下游基准与各图组件贡献度 |
| [pdf:p9] | Sec. 6.2（续）, Sec. 7, Ack., Refs | 消融解读、全文结论与未来方向（动态稀疏与自适应步数）、致谢与前半参考文献 | 核对结论边界与未来工作 |
| [pdf:p10] | References（续） | 后半部分参考文献（Cummins 2017a 至 Ziwei 2020） | 溯源参考文献条目 |
