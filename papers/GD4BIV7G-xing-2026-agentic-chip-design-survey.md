# Agentic Chip Design: A Survey of Architectures, Design Methodologies, and Evaluation

**作者**：Mingzhe Xing, Bowei Dai, Xuanzhe Ye, Boyuan Zeng, Ziqi Li, Shudong Chen, Bing Li, Hailong Shi, Zhiqiang Li, Hanbo Jia, Zhixiong Di, Tianyu Jia, Zhicheng Yao, Bin Zhang, Zhiwei Xu, Peipei Liu, Chang Tian, Hangyu Mao
**出处**：预印本（AI Center, Institute of Microelectronics, Chinese Academy of Sciences；PDF 首页与页眉未印载期刊/会议名、arXiv 编号及发布日期）
**年份**：2026
**DOI**：未报告
**Zotero key**：GD4BIV7G

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题与三类挑战**：论文综述基于大语言模型（LLM）的芯片设计智能体（agentic chip design），将其界定为利用设计上下文与 EDA 工具反馈选择并修正设计操作以逼近给定目标的闭环过程 [pdf:p4 Sec. 2.2]。作者归纳跨设计流程自动化面临的三类耦合挑战：单任务优化难以扩展为面向高层规格的跨阶段工具协同；EDA 报错可能源于设计逻辑、验证环境或工具配置，导致故障归因与修复困难；局部阶段优化（如减少 RTL 逻辑深度）可能恶化后端布线与时序，难以直接转化为最终实现质量收益 [pdf:p2 Sec. 1.1]。
- **自主化分级与四分支分类体系**：图 1 抽象出“规格/工程师监督—LLM 智能体（规划、记忆、工具使用）—设计表示（架构/RTL/网表/版图）与 EDA 工具”的交互闭环，并综合 Synopsys [1] 与 Cadence [2] 观点将自主化划分为 L1（AI 辅助设计）至 L5（限定范围内自主设计）五级 [pdf:p1 Fig. 1]、[pdf:p2–p3 Sec. 1.1]。图 2 将全篇综述组织为四大分支 [pdf:p6–p7 Sec. 2.3.4, Fig. 2]：
  1. **按设计任务划分（Sec. 3）**：数字设计覆盖规格/架构与软硬件协同（SpecLoop、ArchAgent、SparseCraft）、RTL 生成与仓库级演化（AutoChip、VerilogCoder、MAGE、HORIZON）、验证/断言/测试平台与调试（ProofLoop、PRO-V-R1、ReflectBench、BTTF）、RTL 优化（RTLRewriter、SymRTLO、ASPEN、VeriOpt、RTLScout）、HLS 与设计空间探索（HLSPilot、C2HLSC、LAAFD、iDSE、ChatHLS）、逻辑综合序列（SynAct）及物理设计/流程调优/时序收敛（CROP、ORFS-agent、AgenticPD、Timing Analysis Agent、LATCH）[pdf:p8–p12 Sec. 3.1, Table 1, Fig. 3]；另专节覆盖模拟、混合信号与射频电路拓扑、参数尺寸与版图（AnalogXpert、AnalogCoder-Pro、EEsizer、LEDRO、AutoSizer、LayoutCopilot、RFChipAgent、TACS-RF）[pdf:p12 Sec. 3.2]。
  2. **智能体架构与执行系统（Sec. 4）**：剖析领域知识检索与 API 探索（JARVIS、ZhuLong）、轨迹数据构建与监督/强化学习训练（SiliconMind-V1、PRO-V-R1、VFlow、REvolution）、任务规划与多智能体角色分工（ChatEDA、EDAid、MAGE、Nexus、ASIC-Agent）、跨任务程序记忆与预算感知状态优化（ChipMEM、StateTune）以及 MCP/微服务接口与持久化工具后端（AutoEDA、MCP4EDA、FluxEDA、FlowFixer-EDA）[pdf:p13–p16 Sec. 4, Fig. 4, Table 2]。
  3. **EDA 算法发现与工具开发（Sec. 5）**：区分“修改电路或流程配置”与“修改 EDA 源码/算法”，覆盖逻辑综合与工艺映射算子演化（MappingEvolve、Self-Evolved ABC）、布局布线算法演化（EvoPlace、GR-Evolve）、仓库级工具 QoR 改进（AuDoPEDA）、DRC 规则检查器生成（DRC-Coder）与电路仿真器差分模糊测试（SpiceFuzz）[pdf:p16–p18 Sec. 5, Fig. 5]。
  4. **基准与评估方法（Sec. 6）**：沿功能正确性、实现质量（PPA/物理约束）与计算成本三维度对比 12 个代表性基准，并强调参考测试平台可见性、实现阶段一致性、探索成本与跨电路泛化切分对结论解释的影响 [pdf:p18–p22 Sec. 6, Table 3, Table 4]。
- **开放挑战（Sec. 7）**：作者归纳六大方向：规格解释与故障归因、仓库级设计可扩展性、跨阶段优化决策、计算成本与工具效率、跨环境泛化与可复现性，以及人机协作审查时机 [pdf:p22–p23 Sec. 7]。
- **精确边界与未报告项**：本文为纯文献综述，未开展新的基准实验或跨系统统一重测；文中明确指出各方法的优化结果依赖于各自电路集、工艺库、采样预算与参考可见性，不可脱离条件直接横向比较 [pdf:p11 Sec. 3.1.4]、[pdf:p18 Sec. 6.1]、[pdf:p21–p22 Sec. 6.5]。文献检索虽给出数据库、三组关键词、纳入/排除准则及四项质量评估问题，但未报告初筛命中数、排除数与最终纳入文献精确数量（文末共列 149 篇参考文献）[pdf:p5–p6 Sec. 2.3]、[pdf:p24–p32]。PDF 首页与页眉未印载正式发表期刊/会议、arXiv 编号、发布日期及 DOI [pdf:p1]。

## 2. 关键公式、实验配置与核心量化表

- **问题形式化与变量定义** [pdf:p4–p5 Sec. 2.2]：
  - 交互与状态转移（Eq. (1)）：$a_t \sim \pi(\cdot \mid \mathcal{R}, h_t),\ (s_{t+1}, o_{t+1}) \sim P_{\mathcal{E}}(\cdot \mid s_t, a_t)$ [pdf:p5 Eq. (1)]。其中 $\mathcal{R}$ 为任务需求，$\mathcal{E}$ 为执行环境（可用工具、工艺设置与允许操作），$s_t$ 为步 $t$ 执行状态（当前设计与验证工件、流程配置及持久化工具状态），$o_t$ 为观测（源码、诊断信息、分析报告），$h_t=(o_0,a_0,\dots,a_{t-1},o_t)$ 为交互历史，$a_t$ 为操作（工具调用或设计修改），$\pi$ 为完整智能体决策策略，$P_{\mathcal{E}}$ 为包含失败执行在内的环境响应。
  - 约束优化目标（Eq. (2)）：$\min_{d \in \mathcal{F}_{\mathcal{E}}(\mathcal{R})} q_{\mathcal{E}}(d)$ [pdf:p5 Eq. (2)]。其中 $d$ 为候选实现，$\mathcal{F}_{\mathcal{E}}(\mathcal{R})$ 为环境 $\mathcal{E}$ 中满足行为与工程约束的可行集合，$q_{\mathcal{E}}(d)$ 为声明的标量质量目标（如固定面积与功耗约束下的延迟）；生成或修复任务则寻求进入 $\mathcal{F}_{\mathcal{E}}(\mathcal{R})$ 的可行解。
- **文献检索配置**：时间截止 2026 年 10 月；主检数据库为 ACM Digital Library、IEEE Xplore、DBLP、arXiv，辅以 Crossref 与 OpenAlex；查询由“模型与智能体”“芯片设计与 EDA”“任务与资源”三组关键词经组内 OR、组间 AND 组合而成；排除无智能体与环境交互且不提供评测资源的传统 EDA/ML/RL/单次 LLM 生成研究 [pdf:p5–p6 Sec. 2.3]。
- **原文引述的核心定量消融与开销数据**（仅列正文明确给出数值的转引实验）：

| 来源系统 | 评估任务与条件 | 对比配置 | 原文报告指标 | 物理页定位 |
|---|---|---|---|---|
| VerilogCoder [20] | VerilogEval v2 规格到 RTL 任务 [58]；使用给定黄金测试平台 | 基线规划器 / +AST 波形追踪 / 替换规划器 / 两者结合 | 通过率 66.7% / 78.2% / 74.4% / 94.2% | [pdf:p8 Sec. 3.1.2] |
| VerilogCoder [20] | 同上，对比 GPT-4 Turbo [144] 基线 | 完整智能体运行 vs. 单次基线 | Token 消耗约为基线的 13 倍（approximately thirteen times） | [pdf:p18 Sec. 6.1] |
| MAGE [43] | VerilogEval v2；Claude 3.5 Sonnet (2024-10-22) [112] 低温消融 | 合并单智能体 vs. 角色分工多智能体 | 通过率 83.9% vs. 93.6% | [pdf:p14 Sec. 4.2] |

- **原文四大汇总表结构索引**：Table 1 按 7 类数字任务归纳智能体操作、反馈检查与代表工作 [pdf:p9 Table 1]；Table 2 对比 8 个系统（ChatEDA、MAGE、PRO-V-R1、VFlow、ChipMEM、StateTune、FluxEDA、ZhuLong）的决策机制、保留信息与环境检查 [pdf:p16 Table 2]；Table 3 沿功能正确性、实现质量与计算成本对比 12 个基准（VerilogEval v1/v2、RTLLM、RTLBench、ScaleBench、CVDP、ReflectBench、EDA-Eval-PyAether、TicTacBench、PDAGENT-BENCH、PostEDA-Bench、Agentic DRC benchmark、CLOSER-Bench）[pdf:p19 Table 3]；Table 4 按功能正确性、实现质量与计算成本给出评测对象、指标及测量条件 [pdf:p21 Table 4]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图/表/公式定位 | 核心内容与何时值得回查 |
|---|---|---|
| [pdf:p1] | 首页元信息；Abstract；Fig. 1(a)(b) | 核对 18 位作者、8 家机构、无 DOI/期刊印载事实，以及图 1 闭环架构与 L1–L5 自主化分级。 |
| [pdf:p2] | Sec. 1.1 | 传统 EDA/ML/BO/RL 背景、跨流程自动化三大挑战与图 1 文本说明。 |
| [pdf:p3] | Sec. 1.1（续）–Sec. 1.4 | 相关综述视角对比（含交接视角与算法研究案例）、本文三大贡献与章节结构。 |
| [pdf:p4] | Sec. 2.1–Sec. 2.2 | 数字/HLS/模拟设计背景、传统至智能体演进及问题形式化符号引入。 |
| [pdf:p5] | Sec. 2.2 Eq. (1)–(2)；Sec. 2.3–2.3.1 | 核查 Eq. (1) 交互策略转移与 Eq. (2) 约束优化公式原式，以及文献检索截止日期与关键词组。 |
| [pdf:p6] | Sec. 2.3.2–2.3.4 | 核查文献纳入/排除准则、四项质量评估问题及四主题组织逻辑。 |
| [pdf:p7] | Fig. 2 | 整篇综述四主枝分类树及代表工作映射，定位任意子类与对应章节。 |
| [pdf:p8] | Sec. 3、Sec. 3.1.1–3.1.2 | 规格/架构/软硬协同方法及 RTL 生成（含 VerilogCoder 消融数值 66.7%→94.2%）。 |
| [pdf:p9] | Table 1；Sec. 3.1.2（续）–3.1.3 | 核查数字设计 7 类任务方法对比表，以及层次分解、种群演化、仓库级 RTL 与形式化断言方法。 |
| [pdf:p10] | Fig. 3(a)–(d)；Sec. 3.1.3（续） | 核查四类工具反馈修复闭环图（编译/仿真/断言/时序）及测试平台、覆盖率、安全验证与调试方法。 |
| [pdf:p11] | Sec. 3.1.4–3.1.5 | RTL 优化（分区、符号推理、e-graph、多智能体与 Spire）及 HLS 代码重构与指令 DSE。 |
| [pdf:p12] | Sec. 3.1.5（续）–Sec. 3.2 | 逻辑综合序列（SynAct）、物理设计与时序收敛（CROP、ORFS-agent、AgenticPD、LATCH）及模拟/混合信号/RF 设计。 |
| [pdf:p13] | Fig. 4(a)–(d)；Sec. 4、Sec. 4.1.1 | 核查四大执行机制图（规划依赖、角色分工、分阶段评估、记忆与持久后端）及工程知识检索/API 探索。 |
| [pdf:p14] | Sec. 4.1.2–4.2 | 轨迹构建与强化学习反馈、工作流演化及多智能体编排（含 MAGE 83.9% vs. 93.6% 消融）。 |
| [pdf:p15] | Sec. 4.2（续）–4.4 | 持久化工件协同（Nexus、ASIC-Agent）、程序记忆与预算分配（ChipMEM、StateTune）及 MCP/持久后端接口。 |
| [pdf:p16] | Table 2；Sec. 5、Sec. 5.1–5.2 | 核查 8 个代表系统决策机制与状态管理对比表，以及逻辑综合/工艺映射算法演化（MappingEvolve、Self-Evolved ABC）。 |
| [pdf:p17] | Fig. 5(a)(b)；Sec. 5.2（续）–5.3 | 核查电路优化与 EDA 软件演化对照图，以及布局布线演化、仓库级工具改进（AuDoPEDA）、DRC-Coder 与 SpiceFuzz。 |
| [pdf:p18] | Sec. 5.3（续）；Sec. 6、Sec. 6.1–6.2 | 算法发现成本摊销讨论、RTL/仓库与验证基准分析（含 VerilogCoder 约 13 倍 token 消耗）。 |
| [pdf:p19] | Table 3；Sec. 6.2（续）–6.3 | 核查 12 个基准在正确性、实现质量与计算成本三维度的对比总表及物理/跨阶段基准介绍。 |
| [pdf:p20] | Sec. 6.3（续）–6.5.1 | 模拟 sizing 基准（AMS-SizingBench）、EDA 算法/工具评估切分及功能正确性与参考独立性。 |
| [pdf:p21] | Table 4；Sec. 6.5.1（续）–6.5.4 | 核查评估方法与测量条件汇总表，以及 PPA 约束/Pareto 评估、计算成本、泛化切分与可复现性。 |
| [pdf:p22] | Sec. 6.5.4（续）；Sec. 7、Sec. 7.1–7.3 | 受控消融比较原则，以及规格解释与故障归因、仓库级可扩展性、跨阶段优化挑战。 |
| [pdf:p23] | Sec. 7.3（续）–7.6 | 跨阶段规划、计算成本与工具效率权衡、跨环境泛化与可复现性、人机协作审查时机。 |
| [pdf:p24] | Sec. 8；References [1]–[12] | 全文结论总结及参考文献 [1]–[12]。 |
| [pdf:p25–p32] | References [13]–[149] | 参考文献 [13]–[149] 完整书目、DOI 与 arXiv 链接回查。 |
