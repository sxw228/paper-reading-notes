# HLSRewriter: Efficient Refactoring and Optimization of C/C++ Code with LLMs for High-Level Synthesis

**作者**：Kangwei Xu, Grace Li Zhang, Xunzhao Yin, Cheng Zhuo, Ulf Schlichtmann, Bing Li
**出处**：ACM Transactions on Design Automation of Electronic Systems, Vol. 31, No. 4, Article 61, pp. 61:1–61:21 (March 2026)
**年份**：2026
**DOI**：10.1145/3749986
**Zotero key**：N6AAUW8Z

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：面向 CPU 的常规 C/C++ 代码含动态指针、动态数组（`malloc()`）、递归、布尔算子约束、不完整语句、不支持的结构（如虚函数）与越界异常处理 7 类 HLS 不兼容问题 [pdf:p2 Sec. 1]、[pdf:p4–p5 Table 1, Sec. 2]。作者指出，现有脚本与早期 LLM 框架（C2HLSC、HLSPilot、Auto-Repair）在全面错误推理、模板库自动构建、递归策略评估、面向 ASIC 时延-面积权衡的循环分解及浮点小数位宽调优上存在不足 [pdf:p3 Sec. 1]、[pdf:p5 Sec. 2]。本文提出开源框架 HLSRewriter（`https://github.com/code-source1/catapult`），自动将常规 C/C++ 重构并优化为 HLS-C [pdf:p1–p2 Abstract]、[pdf:p6 Fig. 2]。

**六阶段方法机制** [pdf:p6–p12 Fig. 2, Sec. 3]：
1. **离线准备与阶段①逐步推理**：离线构建修复库、通用提示词与 pragma 优化库 [pdf:p7 Sec. 3.1]。在线先用 HLS 工具编译 `C_Orig` 得实际报错，再令 LLM 按“What（潜在错误）→ Where（函数/行号）→ Why（不可综合原因）”链式推理补全漏报问题 [pdf:p6–p7 Sec. 3.1–3.2]、[pdf:p20 Fig. 14]。
2. **阶段②RAG 修复库与检索**：脚本按关键词扫描 Catapult 手册并经人工微调，提取 74 个 `T_ref` 模板（覆盖 7 类不兼容，每个约 200 tokens，含报错日志、违规示例、官方指南与修正代码）[pdf:p7–p8 Sec. 3.3, Fig. 3]。运行时以 Sentence Transformer 检索日志最相近模板，每批最多注入 3 个以防长上下文退化 [pdf:p8 Sec. 3.3]。针对递归评估循环迭代、模板编译期展开与显式栈 3 种重构方案 [pdf:p8–p9 Sec. 3.3, Fig. 4]。
3. **阶段③迭代重构**：将 `T_Ref` 嵌入提示词生成 `C_Re`，若编译失败则回传报错迭代修复，通过后存为 `C_Ref` [pdf:p6 Sec. 3.1]、[pdf:p20 Fig. 15]。
4. **阶段④流水线感知分解**：由粗到细渐进拆解循环：策略 1 拆分多层嵌套循环（如 ED 分离读像素与卷积）、策略 2 拆分单层循环（如 DFS 分离插点与遍历）、策略 3 将单循环按 `[0, floor(n/2)-1]` 与 `[floor(n/2), n-1]` 切分并加残余循环处理尾部 [pdf:p9–p10 Sec. 3.4, Fig. 5]、[pdf:p21 Fig. 16]；报错则重试或回滚 [pdf:p9 Sec. 3.4]。
5. **阶段⑤浮点位宽调整器（BWA）**：由 LLM 生成脚本采集数据集极值，确定整数位宽替换为 `ac_int`/`ac_uint`，小数部分以 `ac_fixed<M,N>` 从 1 bit 起迭代递增至满足精度 [pdf:p11 Sec. 3.5, Fig. 6, Eq. (1)]。
6. **阶段⑥等价性验证与 PPA 优化**：综合为 RTL 后基于原测试基准执行 C-RTL 联合仿真验证等价性 [pdf:p6–p7 Sec. 3.1]、[pdf:p11 Sec. 3.6]。设计分析器定位瓶颈后，用 Sentence Transformer 检索手册优化库（如 `#pragma hls_unroll`、`#pragma design_goal area`、`ARRAY_INDEX_OPTIMIZATION`、双端口/缓存）引导 LLM 调优 pragma 与 `.tcl`，再做重定时（retiming）[pdf:p12 Sec. 3.6, Fig. 7]、[pdf:p21 Fig. 17]。

**精确边界与未报告项**：
- **验证范围**：主实验仅基于 Catapult HLS、GPT-4 Turbo 与 Synopsys Design Compiler（Nangate 45nm ASIC 库）[pdf:p13 Sec. 4]；24 题用于通过率与 PPA，其余为子集评估（C2HLSC 9 题、递归 6 题、分解/HLSPilot 10 题、BWA 5 题）[pdf:p12–p15 Sec. 4]。
- **未报告项**：未报告主实验 LLM 温度/top_p、token 消耗与重构耗时、DC 目标时钟频率、PPA 策略库条目数、BWA 数据集规模与精度阈值，以及 Fig. 8–12 逐题精确数值表 [pdf:p12–p15 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

**公式与指标**：
- **整数位宽**：`m = 1`（`max|x| < 1`），否则 `m = ceil(log2(max|x|)) + 1`，覆盖有符号范围 `[-2^(m-1), 2^(m-1)-1]` [pdf:p11 Sec. 3.5, Eq. (1)]。
- **阶段③通过率**：`Pass Rate (%) = m / n`（`n = 15` 实例/题，每实例最多按报错查询 LLM 5 次；需同时通过 HLS 综合与功能仿真）[pdf:p13 Sec. 4]。

**实验配置**：GPT-4 Turbo（OpenAI API）；Catapult HLS（Intel Xeon Silver 4314 2.40 GHz）；Synopsys DC + Nangate 45nm 库 [pdf:p13 Sec. 4]。24 题源自 [10, 11, 13, 14]：DP, HT, DNN, LP, BT, KNN, LL, DFS, BFS, ED, GA, BS, SVM, FT（图注 FFT）, CC, FS, CR, AES, DS, LIP, MPL, QRD, DF（Fig. 11 标 Filter）, TE [pdf:p12–p15 Sec. 4, Figs. 8, 11–12]。

| 评估维度 | 对比对象 / 配置 | 基准集合 | 论文报告核心量化结果 | 证据位置 |
| --- | --- | --- | --- | --- |
| 重构通过率 | GPT-4 Turbo / +Scripts / +RAG / HLSRewriter | 24 题（`n=15`） | `55.83%` / `65.83%` / `79.73%`（+23.90%）/ `86.67%`（较基线 +30.84%，较 RAG +6.94%） | [pdf:p13 Sec. 4, Fig. 8] |
| RAG 模板消融 | 随机采样 10% / 50% / 80% / 100%（74 个） | 24 题 | `60.54%`（-19.19%）/ `72.50%` / `76.38%` / `79.73%` | [pdf:p7 Sec. 3.3]、[pdf:p13 Sec. 4] |
| 对比 C2HLSC [41] | HLSRewriter vs. C2HLSC（同工具与 LLM 配置） | 9 题 | 仿真通过率平均 `+14.81%` | [pdf:p14 Sec. 4, Fig. 9(a)] |
| 递归策略对比 | 显式栈（基线）vs. 模板展开 vs. 循环迭代 | 6 题（DP–BFS） | 模板展开：面积 `-9.3%`、功耗 `-6.84%`；循环迭代：面积 `-23.13%`、功耗 `-16.92%` | [pdf:p14 Sec. 4, Fig. 9(b)–(c)] |
| 流水线分解 | 分解后 vs. 分解前（100%）；vs. 直接提示 | 10 题 | 平均时延 `-36.58%`、面积 `+7.38%`；迭代次数 `-2.61x` | [pdf:p14 Sec. 4, Fig. 10] |
| 对比 HLSPilot [42] | HLSRewriter vs. HLSPilot（同配置） | 同上 10 题 | 相近时延下，平均面积 `-53.39%`、平均功耗 `-41.46%` | [pdf:p14–p15 Sec. 4, Fig. 10] |
| 浮点 BWA | BWA vs. 默认浮点类型 | 5 题（DNN–Filter） | 保精度下平均面积 `-17.78%`、平均功耗 `-7.52%` | [pdf:p15 Sec. 4, Fig. 11] |
| PPA 调优+重定时 | 阶段⑥优化后 vs. 优化前 | 24 题 | 平均面积 `-24.99%`、功耗 `-12.69%`、时延 `-18.34%` | [pdf:p15 Sec. 4, Fig. 12] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与图表定位 | 何时回查 |
| --- | --- | --- |
| [pdf:p1 Abstract] | 题名、作者、Abstract、卷期页脚 | 核对作者单位、DOI 与 Vol. 31, No. 4, Art. 61 卷期 |
| [pdf:p2 Sec. 1] | Abstract 续、Sec. 1 Introduction | 核对开源链接与传统 HLS 重构综述 [8–13] |
| [pdf:p3 Sec. 1] | Sec. 1 贡献列表 | 核对 5 项局限与贡献量化声称 |
| [pdf:p4 Table 1] | Table 1、Sec. 2 开头 | 核对 7 类 HLS 错误码（CIN/CRD/HIER）与重构对照 |
| [pdf:p5 Fig. 1] | Fig. 1、Sec. 2 续 | 核对传统手工流程与 C2HLSC/HLSPilot/Auto-Repair 局限 |
| [pdf:p6 Fig. 2] | Fig. 2、Sec. 3.1 | 核对六阶段总框图与代码流转 |
| [pdf:p7 Sec. 3.2–3.3] | Sec. 3.1 续、3.2、3.3 | 核对离线步骤、What/Where/Why 推理与 74 个 `T_ref` |
| [pdf:p8 Fig. 3] | Fig. 3、Sec. 3.3 续 | 核对 RAG 递归模板四要素与每批最多 3 模板策略 |
| [pdf:p9 Fig. 4] | Fig. 4、Sec. 3.3–3.4 | 核对 4 种递归流程图与分解回滚机制 |
| [pdf:p10 Fig. 5] | Fig. 5、Sec. 3.4 续 | 核对 ED/DFS/SortAndProc 三策略重构前后代码 |
| [pdf:p11 Fig. 6, Eq. (1)] | Fig. 6、Sec. 3.5、Eq. (1) | 核对 BWA 流程与整数位宽公式 |
| [pdf:p12 Fig. 7] | Fig. 7、Sec. 3.6、Sec. 4 开头 | 核对 PPA 检索框图、retiming 与 24 题全称 |
| [pdf:p13 Fig. 8] | Fig. 8、Sec. 4 配置与通过率 | 核对工具链配置、24 题通过率柱图与模板消融 |
| [pdf:p14 Fig. 9–10] | Fig. 9(a)–(c)、Fig. 10 | 核对 C2HLSC/递归/分解/HLSPilot 对比柱图 |
| [pdf:p15 Fig. 11–12] | Fig. 11–12、Sec. 5 | 核对 5 题 BWA 精度-面积/功耗图与 24 题 PPA 柱图 |
| [pdf:p16 Refs] | Sec. 5 续、Refs [1–20] | 核对基准来源 [10–14] 与 Catapult 手册 [15] |
| [pdf:p17 Refs] | Refs [21–42] | 核对 C2HLSC [40–41]、HLSPilot [42] 等引用 |
| [pdf:p18 App. I] | Refs [43–49]、Appendix I 开头 | 核对 Auto-Repair [43] 与 BFS 示例步骤 (1)–(3) |
| [pdf:p19 Fig. 13] | Fig. 13(a)–(b)、Appendix I 续 | 核对 BFS 原码与重构后 HLS-C 代码 |
| [pdf:p20 Fig. 14–15] | Appendix II、Fig. 14–15 | 核对逐步推理与 RAG 修复提示词及输出示例 |
| [pdf:p21 Fig. 16–17] | Fig. 16–17、录用日期 | 核对分解与 PPA（含 `run.tcl`）提示词及 2025-07-05 录用日期 |
