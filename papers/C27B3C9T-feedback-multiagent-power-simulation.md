# Enhancing LLMs for Power System Simulations: A Feedback-driven Multi-agent Framework

**作者**：Mengshuo Jia, Zeyu Cui, Gabriela Hug
**出处**：arXiv:2411.16707v3 [cs.CL]（2025-05-19 预印本，页眉 JOURNAL OF LATEX CLASS FILES, MAY 2025；对应 IEEE Transactions on Smart Grid DOI）
**年份**：2025
**DOI**：10.1109/tsg.2025.3589114
**Zotero key**：C27B3C9T

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题与归因**：现有大语言模型（LLM）难以准确执行电力系统仿真，即便针对预训练语料已覆盖的成熟工具（如 OpenDSS、MATPOWER）亦表现不佳 [pdf:p1 Sec. I]。作者将障碍归纳为频率低（长尾领域知识）、高质量标注代码匮乏、多步推理复杂及参数/函数精度易语义漂移四类成因，进而提炼为三大核心局限：仿真领域知识有限、仿真推理能力受限、函数与选项应用不精确 [pdf:p1–p2 Sec. I]。标准 RAG 将整条仿真请求作为单一检索单元，易混淆函数与选项元素，检索精度不足 [pdf:p2 Sec. I]；[pdf:p4 Sec. II-A]。
- **反馈驱动多智能体框架（三大模块）**：整体由增强 RAG 模块、增强推理模块和带错误反馈的环境交互模块闭环耦合而成 [pdf:p2 Fig. 1]；[pdf:p8 Algorithm 2]。
  1. **增强 RAG 模块（Sec. II）**：包含自适应查询规划与三元组结构化知识库两项设计 [pdf:p3–p4 Sec. II]。检索智能体（Retrieval Agent）基于 few-shot CoT 结构化提示词，先经语义识别将自然语言仿真请求拆分为函数相关子查询与选项相关子查询，再经关键词映射转为函数名及选项描述/取值关键词，实施并行向量检索 [pdf:p3 Fig. 2]；[pdf:p4 Sec. II-A]。知识库在原版用户手册之外增建三元组结构化选项文档：先用 ChatGPT-4o 从手册抽取选项名、默认值/格式与描述，再解析上下文构建“选项名及默认格式—所属函数依赖关系—选项描述与可选值”三元组，最后由领域专家审核修正 [pdf:p4 Sec. II-B]。
  2. **增强推理模块（Sec. III）**：编码智能体（Coding Agent）采用含 6 段结构的 few-shot CoT 提示词（角色定位、核心功能、4 步 CoT 推理链、基础注意事项、静态基础知识、动态检索知识占位符），按“函数识别 $\rightarrow$ 函数语法学习 $\rightarrow$ 选项信息抽取 $\rightarrow$ 代码生成”四步综合静态工具规则与运行时替换的 RAG 检索结果生成仿真代码 [pdf:p5 Sec. III]；[pdf:p6 Fig. 4]。
  3. **带错误反馈的环境交互模块（Sec. IV）**：通过仿真环境 API 执行生成代码并检测报错信号 [pdf:p6 Sec. IV-A]；[pdf:p7 Fig. 5]。若未报错则输出仿真结果；若报错且未触发最大尝试次数停止条件，则自动组装含问题代码、报错信息、通用提示、修正请求、约束提醒与对话历史的 6 项错误报告，交回检索智能体按错误关键词重检并由编码智能体修订代码，形成闭环自纠 [pdf:p6–p7 Sec. IV-B–C]；[pdf:p8 Algorithm 2]。
- **已验证边界与局限**：实验在两类稳态/数据驱动电力系统 MATLAB 工具上验证：LLM 未见过的 DALINE（34 个任务）与预训练见过的 MATPOWER（35 个任务，含 8 个复杂任务与 27 个标准任务），共 69 项任务 [pdf:p7–p8 Sec. V]。框架依赖工具具备较完善文档（供人类与 RAG 学习）及清晰的代码级报错系统；若去除完善报错机制（GPT4o-RSRNW），DALINE 总成功率降至 78.43% 且首末次尝试几无提升 [pdf:p7 Remark 2]；[pdf:p10 Sec. V-B4]。作者明确指出两大未解局限：（1）无法自动发现“无执行报错但未满足全部子需求”的静默错误；（2）初始请求含糊或欠指定时难以判定用户意图 [pdf:p15–p16 Sec. VI]。
- **未报告项**：未在电磁暂态（EMT）或实时硬件在环（HIL）仿真器上验证；未报告 DALINE 34 项任务中复杂/标准任务各自精确条数（仅在图表中分列）；未报告每项任务单次运行的硬件配置（CPU/内存）及 OpenAI 令牌单价明细；最终得分由人工专家评定，未报告专家人数或评分一致性检验 [pdf:p9 Sec. V-A]；[pdf:p14–p15 Sec. V-F]。

## 2. 关键公式、实验配置与核心量化表

- **评分与总成功率定义** [pdf:p9 Sec. V-A]：设总任务数为 $T$，任务 $t$ 最大允许尝试次数为 $N_{\max}^{(t)}$，第 $i$ 次尝试得分 $P_{t,i} \in \{100, 50, 0\}$（100 分：满足全部要求且无冗余设置；50 分：满足全部要求但含不影响运行的冗余/默认值设置；0 分：任一要求未满足）。未报错则不再后续尝试，未使用的尝试沿用最后一次得分。单任务总分与跨任务总成功率定义为：
  $$S_t = \sum_{i=1}^{N_{\max}^{(t)}} P_{t,i}, \qquad R_{\text{overall}} = \frac{\sum_{t=1}^{T} S_t}{\sum_{t=1}^{T}\left(100 \times N_{\max}^{(t)}\right)} \times 100\%$$
- **超参数与基线配置** [pdf:p7 Table I]；[pdf:p8 Table II]；[pdf:p12 Sec. V-D]：
  - RAG：`.txt` 切块 30 词，`.pdf` 切块 50 词，嵌入模型 `text-embedding-v1`，返回 Top-20 片段 [pdf:p8 Table II]。
  - LLM：Temperature `0.1`，Max Tokens `4096`，Top P `1`，Frequency/Presence Penalty 均为 `0`；主评估用 `gpt-4o-2024-05-13`（含 ChatGPT4o 与仅测 MATPOWER 复杂任务的 `o1-preview`），SFT 对比与 50 次尝试实验用 `gpt-4o-2024-08-06` [pdf:p7 Table I]；[pdf:p8 Table II]；[pdf:p12 Sec. V-D]。
  - 尝试预算：常规评估 DALINE $N_{\max}^t = 3$、MATPOWER $N_{\max}^t = 5$；扩展预算实验上限提至 50 次 [pdf:p8 Table II]；[pdf:p14 Sec. V-E]。
  - SFT 对比配置：MATPOWER 用 50 条随机任务（24,249 tokens），DALINE 用全部 34 条测试任务加 16 条附加任务（32,346 tokens），均微调 3 epochs、batch size 1、learning rate multiplier 2 [pdf:p12 Sec. V-D]。
- **核心量化结果汇总（仅录原文精确披露数值）**：

| 评估维度与环境 | 对比方案（模型版本） | 全部任务成功率 | 复杂任务成功率 | 标准任务成功率 | 备注与来源 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| DALINE 主评估（34 任务） | GPT4o-Full (`2024-05-13`) | 93.13% | 未标精确值（见图） | 未标精确值（见图） | 完整三模块 [pdf:p9 Sec. V-B1]；[pdf:p11 Fig. 8] |
| DALINE 主评估（消融/基线） | GPT4o-NP / GPT4o-RSRNW / GPT4o-NCS | 81.37% / 78.43% / 65.19% | GPT4o-RSR 复杂任务 66.67% | 未标精确值 | 去三元组/去报错/去 CoT [pdf:p9–p10 Sec. V-B] |
| DALINE 主评估（基线） | CGPT4o-R / GPT4o-SR / GPT4o-Sole | 33.82% / 31.37% / 0% | GPT4o-Sole 0% | GPT4o-Sole 0% | 均含环境反馈 [pdf:p9 Sec. V-B1] |
| MATPOWER 主评估（35 任务） | GPT4o-Full (`2024-05-13`) | 96.85% | 93.75% | 97.77% | 8 复杂 + 27 标准 [pdf:p12 Sec. V-C1] |
| MATPOWER 主评估（消融） | GPT4o-PR / GPT4o-RSR | 89.71% / 63.42% | 70.00% / 37.50% | 未标精确值 | 去增强推理 / 去查询规划 [pdf:p12 Sec. V-C2] |
| MATPOWER 主评估（基线） | GPT4o-SR / GPT4o-Sole / o1p-Sole | 未标精确值 | 13.75% / 0% / 0% | 52.96% / 27.77% / 未测 | o1p-Sole 仅测复杂任务 [pdf:p12 Sec. V-C1]；[pdf:p13 Fig. 12] |
| DALINE SFT 对比（`2024-08-06`） | GPT4o-Full / Sole-SFT / Sole | 95.098% / 51.961% / 0.000% | 95.238% / 28.571% / 0.000% | 95.062% / 58.025% / 0.000% | 首次/末次：Full 91.176%/97.059%，SFT 50.000%/52.941% [pdf:p12 Table III] |
| MATPOWER SFT 对比（标准任务） | GPT4o-Sole-SFT / GPT4o-Sole (`08-06`) | — | — | 51.11% / 35.18% | GPT4o-Full 第 2 次起全 100 分 [pdf:p12 Sec. V-D]；[pdf:p14 Fig. 14] |

- **单任务平均耗时与 Token 成本（GPT4o-Full）** [pdf:p15 Table IV]：DALINE 平均耗时 29.446 s、输入 7882.294 tokens、输出 168.353 tokens、费用 0.014 USD；MATPOWER 平均耗时 32.703 s、输入 5338.514 tokens、输出 274.371 tokens、费用 0.013 USD（每小时约可完成 120 项任务，总费用约 1.68 USD）[pdf:p14 Sec. V-F]；[pdf:p15 Table IV]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素定位 | 内容要点与回查触发场景 |
| :---: | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I | 论文原题、作者、arXiv 印记、摘要核心指标与 LLM 仿真四大成因；核对元信息与动机时回查。 |
| [pdf:p2] | Fig. 1, Sec. I | 三模块反馈闭环总框图、电力系统 LLM 综述与四项核心贡献；引用整体架构与文献定位时回查。 |
| [pdf:p3] | Fig. 2, Fig. 3, Algorithm 1, Sec. II | 增强 RAG 语义识别+关键词映射流程、Prompt 模板、通用 RAG 图与文档向量化伪代码；复用 RAG 设计时回查。 |
| [pdf:p4] | Sec. II-A–C, Remark 1 | 自适应查询规划细节（`runuopf` 隐式映射例）与三元组结构化选项库四步构建法；核对知识库构造时回查。 |
| [pdf:p5] | Sec. III-A–D | 增强推理模块角色定义、4 步 few-shot CoT 推理链及静/动态知识占位符整合；核对编码智能体机制时回查。 |
| [pdf:p6] | Fig. 4, Sec. IV-A–C | 编码智能体 6 段结构化 Prompt 与工作流框图、代码执行检测及 6 项错误报告字段；复现提示词结构时回查。 |
| [pdf:p7] | Fig. 5, Table I, Sec. IV-D–E, Remark 2, Sec. V | 环境交互与错误反馈闭环图、14 种评估/消融方案策略勾选矩阵（Table I）及文档可学习前提；核对消融定义时回查。 |
| [pdf:p8] | Algorithm 2, Table II, Sec. V-A | 完整多智能体闭环伪代码、RAG/LLM/尝试次数超参表（Table II）及 DALINE/MATPOWER 任务范围；核对实验设置时回查。 |
| [pdf:p9] | Sec. V-A–B3, Remark 3 | $S_t$ 与 $R_{\text{overall}}$ 评分公式、冗余设置扣分示例（Remark 3）及 DALINE 主结果文字分析；核对评分细则时回查。 |
| [pdf:p10] | Fig. 6, Sec. V-B4–5, Remark 4 | DALINE 与 MATPOWER 代表性标准/复杂任务文本示例、报错系统质量影响分析及外部纠错策略；查看任务复杂度时回查。 |
| [pdf:p11] | Fig. 7, Fig. 8, Fig. 9 | DALINE 12 方案得分小提琴图、五类成功率柱状图与 1–3 次尝试分布 3D 柱状图；核对 DALINE 消融趋势时回查。 |
| [pdf:p12] | Table III, Sec. V-C–D | MATPOWER 主结果文字分析、DALINE SFT 精确对比表（Table III）及 SFT 训练细节；引用精确百分点时回查。 |
| [pdf:p13] | Fig. 10, Fig. 11, Fig. 12, Fig. 13 | MATPOWER 复杂任务逐次热力图、得分分布、五类成功率柱图与 1–5 次尝试分布；核对 MATPOWER 消融细节时回查。 |
| [pdf:p14] | Fig. 14, Fig. 15, Sec. V-E–F | MATPOWER/DALINE SFT 逐次热力图与得分分布、50 次预算三类典型失败模式及成本说明；分析 SFT 与长循环失效时回查。 |
| [pdf:p15] | Table IV, Fig. 16, Sec. VI | GPT4o-Full 耗时与 Token 成本表（Table IV）、3–16 子查询 50 次尝试演进热力图（Fig. 16）与结论；引用效率与难度扩展性时回查。 |
| [pdf:p16] | Sec. VI, Acknowledgement, References | 静默错误与需求歧义两大未来挑战、ChatGPT-4o 润色致谢与 28 篇参考文献；核对局限声明与引文时回查。 |
