# Grid-Mind: An LLM-Orchestrated Multi-Fidelity Agent for Automated Connection Impact Assessment

**作者**：Mohamed Shamseldein
**出处**：arXiv preprint arXiv:2602.20683v1 [eess.SY] (Under review for IEEE Transactions on Smart Grid)
**年份**：2026
**DOI**：10.48550/arxiv.2602.20683
**Zotero key**：LR3WF8B7

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

针对并网队列积压（截至 2023 年美国区域输电组织待审装机与储能超 2600 GW、平均审查周期升至 5.0 年）及并网影响评估（CIA）高度依赖人工串联潮流、N-1、暂态与电磁暂态（EMT）仿真的瓶颈，本文提出 LLM 编排的多保真度智能体 Grid-Mind [pdf:p1 Abstract, Sec. I]。

系统采用四层架构（接口层、智能体层、仿真层、求解器层），通过包含 20 余个抽象方法的求解器无关基类 `GridSolver` 对接四个适配器：PandaPower（稳态 AC PF/OPF）、ANDES（时域暂态稳定）、ParaEMT（弱电网 EMT 筛查）以及 PSS/E（当前为受许可限制的兼容性桩实现）[pdf:p2 Sec. III-A]、[pdf:p3 Fig. 1]。核心 CIA 流水线按四级保真度条件递增执行：稳态 AC 潮流（$f_1$）→ N-1 预想事故（$f_2$）→ 面向逆变器资源（IBR）的暂态稳定（$f_3$）→ 基于短路比（SCR）的 EMT 筛查（$f_4$），并辅以违规检查器（Violation Inspector）输出“批准/拒绝/临界”结论与原因码 [pdf:p3–p4 Sec. IV, Fig. 2]。

智能体层遵循“LLM 优先”循环（单轮最多链式调用 5 次，注册 11 个 OpenAI JSON Schema 工具），含二分容量搜索（`find_max_capacity`，默认 1 MW 容差，0–500 MW 约 8–9 次迭代，内置单调性矛盾检测回退粗扫）及三层反幻觉纵深防御：第一层系统提示词加固（软护栏）；第二层容量查询强制工具路由（硬护栏、不可绕过，针对 DeepSeek-R1 曾把 IEEE 118 节点 14 号母线 3.9 MW 极限编造为 127 MW 的失效）；第三层响应后正则锚定校验器（150 字符上下文窗口扫描未调用解析工具时的数值声明并附加警示）[pdf:p4–p6 Sec. V, Algorithm 1, Tables III–IV]。系统还配备跨会话只追加持久记忆（附“仅限当前会话、非独立历史研究”警示）与无需权重微调的提示级自纠错教训循环 [pdf:p6–p7 Sec. V-F, Sec. VI, Fig. 3]。

精确边界与未报告项：作者明确列出五项验证局限——暂态与 EMT 判据均为筛查级启发式（SCR 由节点导纳对角元 $|Y_{bb}|S_{\text{base}}$ 近似，无数据时退化为系统规模启发式），不可替代公用事业级暂态/短路的正式审批标准；50 场景基准与 56 场景自纠错集虽无文本重叠，但非第三方盲测；尚未与 PSS/E 或 PSLF 在大型实际电网中开展端到端数值对标；N-1 既有违规恶化阈值（+2.0%）需按各 ISO/RTO 规则标定；当前缓解措施仅支持并联无功补偿类干预，不支持拓扑重构、移相器或 RAS [pdf:p3 Sec. IV]、[pdf:p10 Sec. IX-D]。此外，虽框架接入 5 个 OpenRouter 模型，但全文 50 场景完整快照仅报告了 DeepSeek-V3，Claude 3.5 Sonnet 与 Qwen 2.5-72B 未报告端到端量化结果 [pdf:p2 Sec. I]、[pdf:p8–p9 Sec. VIII]。

## 2. 关键公式、实验配置与核心量化表

**核心公式与判据**：适配器注册 $S(b)\to\text{GridSolver}$，违规检查 $V(s)=\{v\mid v\in\text{check}(s,\ell)\}$，$\ell=(V_{\min},V_{\max},L_{\max},\delta_{\max})$ [pdf:p2 Eqs. (1)–(2)]。多保真度升级策略与 EMT 短路比筛查定义为 [pdf:p3 Eqs. (3)–(4)]：
$$f^*(r)=\max\{k \mid \phi_k(r)=\text{true}\},\qquad \mathrm{SCR}_b=\frac{S_{\text{sc},b}}{S_{\text{IBR},b}}\approx\frac{|Y_{bb}|S_{\text{base}}}{S_{\text{IBR},b}}$$
其中 $\phi_1=\text{true}$，$\phi_2=e_c$，$\phi_3=e_t\wedge\mathrm{IBR}(r)$，$\phi_4=e_e\wedge\mathrm{IBR}(r)$，$S_{\text{base}}=100\,\text{MVA}$、默认 $\mathrm{SCR}_{\min}=3.0$ [pdf:p3–p4 Table II]。自然语言解析映射 $\text{parse}(m)\to(b,P,\tau,\iota)$，缺失字段强制澄清而不默认填充“load” [pdf:p5 Eq. (5)]。提示级自纠错评分与更新规则为 [pdf:p7 Eqs. (6)–(7)]：
$$S=0.5\,S_{\text{action}}+0.35\,S_{\text{content}}+0.15\,S_{\text{format}},\qquad s_{t+1}=s_0\oplus L_t$$

**实验配置**：固定基准采用 PandaPower 内置 IEEE 118 节点系统（118 母线、186 支路、54 发电机），共 9 类 50 场景（温度 $T=0$，OpenRouter API，快照日期 2026-02-23）；自纠错回归集为跨 IEEE 14/30/57/118 节点的 56 场景（含 24 个类对抗切片与 32 个非对抗对照，与 50 场景集用户轮次零重叠）[pdf:p7–p8 Sec. VII, Table V]。四阶段通过判据：$f_1$ 稳态正常限值 0.95–1.05 p.u. / Rate A 100%（临界带 $\pm 0.01$ p.u. / $\pm 5\%$）；$f_2$ N-1 紧急限值 0.90–1.10 p.u. / Rate B 110%（默认新增故障即拒，可选既有裕度恶化 >+2.0%）；$f_3$ ANDES 默认 10 s、POI 三相故障 0.1–0.2 s 且末态功角差 $\le 2\pi\,\text{rad}$；$f_4$ ParaEMT $\mathrm{SCR}_b \ge 3.0$ [pdf:p4 Table II]。

| 评测实验 / 切片 | 模型与条件 | 核心定量指标 | 来源 |
| :--- | :--- | :--- | :--- |
| 主基准快照（IEEE 118, $N=50$） | DeepSeek-V3 ($T=0$) | TSA **84.0%**，PA **100.0%**，平均时延 **15.89 s**，总费用 **$\$0.102$**（$\$0.0020$/场景）；分项 TSA：歧义/追问/理论均 **100.0%**，多轮 83.3%，完整发电 75.0%，完整负荷 62.5%，边界 50.0% | [pdf:p8 Tables VI–VII] |
| 跨模型试点（完整负荷切片 $N=8$） | DeepSeek-V3 / R1 / GPT-4o | TSA: 62.5% / 62.5% / **0.0%**（GPT-4o 过度澄清）；PA: 100.0% / 86.7% / –；时延: 17.24 / 78.05 / 1.55 s；费用: $\$0.0178 / \$0.0840 / \$0.1240$ | [pdf:p9 Table VIII] |
| 自纠错回归 & 冻结教训压力测试（$N=56$） | DeepSeek-V3 (24 条教训) | 回归迭代 1：通过 **49/56 (87.5%)**，均分 **89.29**；独立冻结教训压力评测：非对抗 32 例 96.9%（92.90），类对抗 24 例 **100.0%**（93.30），总计 **98.2%**（93.07） | [pdf:p9 Tables IX–X] |
| 反幻觉消融（$N_{\text{cap}}=8$） | DeepSeek-V3 / R1（无 L2/L3 vs. L2+L3） | 路由召回均 100.0%、检出编造率均 0.0%；L2+L3 降时延：V3 从 35.98 降至 **25.44 s**，R1 从 93.66 降至 **27.67 s** | [pdf:p9 Table XI] |
| 澄清门升级后歧义复测（$N=15$） | DeepSeek-V3（基线 vs. 升级后） | 汇总 TSA 从 13.3% 跃升至 **100.0%**（+86.7 pp；缺母线/缺类型 0%→100%，缺功率 40%→100%） | [pdf:p10 Table XII] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码定位 | 原文定位 | 核心内容与回查用途 |
| :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Nomenclature, Sec. I | 核对作者 Mohamed Shamseldein、单位、arXiv:2602.20683v1（IEEE TSG 在审）、符号表与核心摘要数据 |
| [pdf:p2] | Sec. I–III-B, Table I, Eqs. (1)–(2) | 回查先导工作 6 维能力对比表（Table I）、四求解器适配器与违规检查器定义 |
| [pdf:p3] | Fig. 1, Sec. III-B–IV, Eqs. (3)–(4) | 回查 Grid-Mind 四层系统架构图（Fig. 1）、多保真度升级策略与 SCR 近似公式 |
| [pdf:p4] | Fig. 2, Sec. IV-A, Table II, Sec. V-A | 回查四阶段 CIA 条件级联流程图（Fig. 2）、二分容量搜索、阶段通过判据表（Table II）与 LLM 优先流程 |
| [pdf:p5] | Algorithm 1, Sec. V-B–D, Eq. (5) | 回查含反幻觉护栏的智能体主循环伪代码（Algorithm 1）、11 工具分组、NL 解析映射与物理锚定原则 |
| [pdf:p6] | Tables III–IV, Sec. V-E–F | 回查 11 工具完整契约表（Table III）、三层反幻觉防御表（Table IV，含 127 MW vs. 3.9 MW 案例）与持久记忆 |
| [pdf:p7] | Fig. 3, Sec. VI–VII-C, Eqs. (6)–(7), Table V | 回查提示级自纠错循环图（Fig. 3）、加权评分公式、50 场景分类表（Table V）与数据隔离策略 |
| [pdf:p8] | Sec. VII-D–VIII-E, Tables VI–VII | 回查五模型设定、DeepSeek-V3 主基准快照（Table VI）与 9 类分项准确率（Table VII） |
| [pdf:p9] | Tables VIII–XI, Sec. VIII-F–IX-B | 回查跨模型试点（Table VIII）、自纠错与压力切片（Tables IX–X）、反幻觉消融（Table XI）与四类失效模式 |
| [pdf:p10] | Table XII, Sec. IX-C–X | 回查澄清门升级复测表（Table XII）、五项验证局限（Sec. IX-D）、记忆扩展与工程部署讨论 |
| [pdf:p11] | Sec. X, AI Use Statement, Refs [1]–[26] | 结论收尾、未来研究方向、AI 辅助声明与 26 篇参考文献 |
