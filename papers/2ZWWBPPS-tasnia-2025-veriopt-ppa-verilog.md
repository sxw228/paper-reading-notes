# VeriOpt: PPA-Aware High-Quality Verilog Generation via Multi-Role LLMs

**作者**：Kimia Tasnia, Alexander Garcia, Tasnuva Farheen, Sazadur Rahman
**出处**：arXiv:2507.14776v1 [cs.SE] (20 Jul 2025)（本源 PDF 首页仅印载 arXiv 预印本标识；元数据显示收录于 2025 IEEE/ACM ICCAD）
**年份**：2025
**DOI**：10.1109/ICCAD66269.2025.11240771
**Zotero key**：2ZWWBPPS

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：现有基于 LLM 的 RTL/Verilog 生成方法（监督微调、提示工程、MCTS 等混合搜索）主要聚焦语法与功能正确性，忽视工业级硬件所需的功耗-性能-面积（PPA）优化，且因 GitHub 语料中硬件代码仅占 0.3% 以及黑盒生成缺乏中间推理步骤，导致生成代码常含冗余逻辑或次优结构、难以调试扩展 [pdf:p1–p2 Sec. I–II, Fig. 1–2, Table I]。论文围绕两个研究问题展开：RQ1 如何在不进行昂贵预训练/微调的情况下透明且可读地生成功能正确代码；RQ2 如何令 LLM 依据设计约束权衡并优化 PPA [pdf:p1 Sec. I]。

**两阶段核心机制** [pdf:p3–p6 Fig. 3–6, Sec. III]：
1. **多角色提示（Multi-Role Prompting，面向 RQ1）**：将单次黑盒生成拆解为模拟人类 RTL 流程的四角色闭环 [pdf:p3–p4 Sec. III-A2, Fig. 3–4]：
   - **LLM Planner**：根据纯文本规格与模块端口定义，规划细粒度实现步骤（内部寄存器、参数、FSM 状态、`always` 块数、阻塞/非阻塞赋值等）[pdf:p3 Sec. III-A2]。
   - **LLM Programmer**：严格按 Planner 步骤编写 Verilog 代码，并在代码行旁以注释标明对应步骤以便追溯调试 [pdf:p3 Sec. III-A2]。
   - **LLM Reviewer**：逐项核查代码是否落实全部规划步骤并给出核对清单，发现遗漏即退回 Programmer 修正 [pdf:p3–p4 Sec. III-A2, Fig. 4]。
   - **LLM Evaluator**：将代码送入仿真工具运行黄金测试平台（testbench），若报错则将错误日志与测试平台回传 Evaluator 定位根因并提出修改建议，由 Programmer 带注释修改、Reviewer 复核，循环直至功能通过 [pdf:p4 Sec. III-A2, Fig. 4]。
2. **PPA 感知上下文学习（PPA-Aware In-Context Learning，面向 RQ2）**：在获得功能正确基线 RTL 后，不微调模型权重，而是通过 4 项策略（S1–S4）将 RTL 级 PPA 优化知识注入上下文 [pdf:p5–p6 Sec. III-B2, Fig. 5–6]：
   - **S1**：以高层自然语言与 VLSI 寄生延迟/功耗估算概念描述 RT 级优化原理，避开要求 LLM 直接执行门级静态时序分析 [pdf:p5 Sec. III-B2]。
   - **S2**：汇集 VLSI 教材、开源 Verilog 代码（如 openMSP430）、厂商文档与论文中的三类 RT 级优化技术：功耗（时钟门控、电源门控、操作数隔离、寄存器更新抑制、条件累加）、性能（流水线、寄存器重定时、循环展开、逻辑努力、数据前递/旁路、路径重构）、面积（资源共享、FSM 编码、逻辑合并、寄存器优化、工艺映射）[pdf:p5 Sec. III-B2, Fig. 5]。
   - **S3**：输入基线代码的综合报告（动态/静态功耗、单元内部/线网翻转功耗、单元/设计/组合/时序面积、关键路径长度、关键路径裕量、总负裕量、逻辑级数），弥补 LLM 无法仅凭文本量化 PPA 的缺陷 [pdf:p5 Sec. III-B2]。
   - **S4**：分析基线 RTL 的组合/时序结构与控制流，推荐并组合适用技术，分别生成功耗、时序、面积优化版本 [pdf:p5–p6 Sec. III-B2–B3, Fig. 6]。

**精确边界与未报告项**：
- **验证范围与已知局限**：全部实验仅在 RTLLM 基准（29 个模块）上用 GPT-4o、Icarus Verilog 与 Synopsys Design Compiler 完成 [pdf:p6 Sec. IV-A]。作者明确指出两项局限：LLM 无法实时接入综合工具自主验证，须经外部 Design Compiler 人工反馈闭环；受固定上下文长度限制，难以直接处理大规模设计或长迭代历史 [pdf:p8 Sec. V-C]。
- **未报告项**：论文未报告 Synopsys Design Compiler 所用工艺节点与标准单元库、目标时钟周期约束、GPT-4o 采样超参（temperature/top_p）、每题尝试次数（pass@k）与最大反馈轮数、token 消耗与运行耗时、开源代码仓库链接，也未报告 25 个设计的全集平均 PPA 降幅（仅报单题数值与最大值）[pdf:p6–p8 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

**公式与指标**：本 PDF 全文未列出编号数学公式（仅在 Sec. III-B2 与 Fig. 5 概念性提及 VLSI 估算方程）[pdf:p5 Sec. III-B2, Fig. 5]。功能指标为先检验语法正确性，再经 RTLLM 黄金测试平台全用例通过判定为功能 `pass` [pdf:p6 Sec. IV-A2]；PPA 指标将优化后设计与同框架产出的功能正确基线对比，涵盖 Cell/Design Area、Dynamic/Leakage Power、Critical Path (CP) Length 与 CP Slack（组合电路标 `N/A`）[pdf:p6 Sec. IV-A2]、[pdf:p8 Table III]。

**实验配置**：LLM 为 OpenAI GPT-4o；语法与功能仿真工具为 Icarus Verilog；综合与 PPA 评估工具为 Synopsys Design Compiler；基准为 RTLLM [3]（29 个设计）[pdf:p6 Sec. IV-A]。

| 评估维度 | 对比对象 / 代表设计 | 论文报告核心量化结果 | 证据位置 |
| --- | --- | --- | --- |
| 功能通过率（RTLLM 29 题） | GPT-3.5 / GPT-4 / Thakur et al. / StarCoder / RTLCoder-Mistral-4bit / RTLCoder-Mistral / RTLLM GPT-3.5 / RTLLM GPT-4 / **VeriOpt** | `10/29` / `15/29` / `5/29` / `5/29` / `12/29` / `14/29` / `14/29` / `19/29` / **`25/29`**（约 86%，语法通过率 100%；未通过 4 题：`div 8bit`, `parallel2serial`, `pulse detect`, `traffic light`） | [pdf:p7 Sec. IV-B, Table II] |
| 16 位全加器案例（`adder 16bit`） | 分别生成时序（CLA）、功耗（操作数隔离）、面积（行为级 `a+b+cin`）优化版 vs. 纹波进位基线 | Cell Area `-58.70%`（187.05→77.26 um2）、Design Area `-59.11%`（202.13→82.64 um2）、Dynamic Power `-57.03%`（19.62→8.43 uW）、Leakage Power `-61.21%`、CP Length `-58.40%`（5.77→2.40 ns，逻辑级数 32→12） | [pdf:p6 Sec. III-B3, Fig. 6]、[pdf:p8 Table III] |
| PPA 最大改善幅（25 题，单项分别优化） | `JC counter`（面积/功耗）、`div 16bit`（CP Length）、`multi 16bit` / `multi pipe 4bit`（CP Slack） | Cell Area 最高 `-75.89%`、Design Area `-75.84%`、Dynamic Power `-87.96%`、Leakage Power `-76.87%`（均见 `JC counter`）；CP Length 最高 `-73.23%`（`div 16bit`）；CP Slack 正文称最高 `39.44%`（`multi 16bit`），Table III 另列 `multi pipe 4bit` 为 `90%` | [pdf:p7 Sec. IV-C]、[pdf:p8 Table III] |
| PPA 负向权衡项（25 题） | 表格红字标注退化项 | Leakage Power 升高：`multi 8bit` (`-2.97%`)、`multi pipe 8bit` (`-5.84%`)、`signal generator` (`-3.36%`)、`PE` (`-0.16%`)；CP Slack 退化：`right shifter` (`-50%`，基线 `-0.02 ns`) | [pdf:p7 Sec. IV-C]、[pdf:p8 Table III] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与图表定位 | 何时回查 |
| --- | --- | --- |
| [pdf:p1 Abstract, Fig. 1] | 题名、作者、arXiv 边注、Abstract、Sec. I、Fig. 1 | 核对作者单位、arXiv:2507.14776v1 预印本标识、RQ1/RQ2 与现有流程局限图示 |
| [pdf:p2 Table I, Fig. 2] | Table I、Fig. 2(a)–(c)、Sec. II | 核对 9 项前人工作对比、GitHub 0.3% 硬件代码占比饼图及 FSM 门控时钟示例（85%/25%/29%） |
| [pdf:p3 Fig. 3, Sec. III-A] | Fig. 3、Sec. II-C 续、Sec. III-A1–A2 | 核对 VeriOpt 总体双环框图（绿：多角色；紫：PPA 上下文）及 Planner/Programmer/Reviewer 职责 |
| [pdf:p4 Fig. 4, Sec. III-A–B] | Fig. 4、Sec. III-A2 续、Sec. III-B 开头 | 核对 `signal_generator` 完整四角色交互、3 处错误修复注释与两轮收敛过程 |
| [pdf:p5 Fig. 5, Sec. III-B] | Fig. 5、Sec. III-B1（C1–C5）、Sec. III-B2（S1–S4） | 核对 PPA 上下文知识来源、16 项优化技术分类清单及综合报告输入字段 |
| [pdf:p6 Fig. 6, Sec. IV-A] | Fig. 6(a)–(f)、Sec. III-B3、Sec. IV-A–B 开头 | 核对 16 位全加器三种优化代码与综合报告、GPT-4o/Icarus/DC 实验配置 |
| [pdf:p7 Table II, Sec. IV-B–C] | Table II、Sec. IV-B–C、Sec. V-A 开头 | 核对 RTLLM 29 题逐题通过/失败/语法错矩阵（9 种方法对比）及 PPA 文本分析 |
| [pdf:p8 Table III, Fig. 7] | Table III、Fig. 7、Sec. V-B–C、Sec. VI | 核对 25 题逐题基线与 PPA 改善百分比全表、三组 PPA 散点权衡图及局限性声明 |
| [pdf:p9 References] | References [1–43] | 核对 RTLLM [3]、RTLCoder [5]、OPL4GPT [6]、RTLRewriter [13] 与 VLSI/厂商参考源 [29–43] |
