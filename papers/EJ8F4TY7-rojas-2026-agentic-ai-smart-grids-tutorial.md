# LLMs and Agentic AI Systems for Smart Grids: A Tutorial on Architectures and Applications

**作者**：Daniela Rojas, Abdulwahab Albassam, Aidan G. Leung, Jett Ngo, Ryan Luo, Peter R. Quawas, Junpyung Kim, Kangkai Liang, Mansi Nanavati, Jonathan Mai, Meng-Chi Tsai, Yun-Tong Tsai, Yize Chen, Yuanyuan Shi
**出处**：arXiv preprint arXiv:2607.18147v1 [eess.SY]
**年份**：2026
**DOI**：10.48550/arxiv.2607.18147
**Zotero key**：EJ8F4TY7

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

针对智能电网中 LLM 与智能体系统缺乏统一设计原则与评测协议、易输出看似合理但违背物理约束的数值幻觉问题，本文提出“求解器锚定（solver-grounded）”设计原则与分层教程 [pdf:p1 Abstract]、[pdf:p2 Sec. 1]。核心规则：任何数值结果仅在源自可信求解器/仿真器且通过显式验证门后才可报告 [pdf:p6 Sec. 2.3]。

方法采用三元职责分离：LLM 仅负责自然语言解析、检索、规划、工具编排与解释；可信工具（CVXPY、PandaPower、MATPOWER 等）执行数值计算；验证门核查约束满足与报告忠实度，未通过时通过有界重试修复或执行安全失败（safe failure）拒答 [pdf:p3 Fig. 1]、[pdf:p6 Sec. 2.3]。教程梳理了四类提示策略（结构化、少样本、CoT、RAG）[pdf:p7–p11 Sec. 3] 与五类智能体架构（ReAct、Plan-and-Act、分层、自反思、多智能体），以及读写工具分离、短期/长期记忆（仅验证通过的结果可写入语义记忆）与编排框架（Agent SDK、多智能体框架、工作流图、MCP/A2A）[pdf:p10–p14 Sec. 4]。

验证范围与边界：四项案例（风电预测、EV 调度、交流潮流 PFAgent、故障诊断 GridDebugAgent）均在相同数据与指标下对比纯 LLM 基线与求解器锚定方案 [pdf:p17–p22 Sec. 6]。其中后三项接入可信求解器并执行完整物理约束核查；风电预测无外部物理求解器，验证门退化为 JSON 结构合法性与 $[0,1500]\,\text{kW}$ 范围裁剪，构成该原则的显式边界 [pdf:p7 Sec. 2.3]、[pdf:p22–p23 Sec. 6.5]。局限与未报告项：均使用现成闭源 API 模型、未做领域微调；未覆盖实时控制、市场出清与继电保护；未做多智能体框架端到端横向基准对比（仅 Table S4 核对 3 条 X-GridAgent 查询），且除 EVAgent 外未完整报告各案例精确 Token 与全量耗时 [pdf:p20 Sec. 6.2]、[pdf:p23 Sec. 7]、[pdf:p31 Table S4]。

## 2. 关键公式、实验配置与核心量化表

**形式化与四组评测协议**：工具输出 $z_i=\mathcal{T}_{k_i}(h_i)$，智能体输出 $y=\mathcal{A}_\theta(x,c,z)$，任务级验证输出 $v=\mathcal{V}(x,c,z,y)\in\{\text{pass},\text{fail}\}\times\mathbb{R}^m$ [pdf:p6 Eqs. (3)–(5)]。评测涵盖任务效用、求解器锚定正确性（可行率 $\mathrm{FR}=\frac{1}{N}\sum_{i=1}^N \mathbf{1}[\text{feas}_i]$、最大违背量、求解状态准确率、$\text{pass}^k$）、忠实度与安全失败率以及成本时延（工具调用数 $n_{\text{tool}}$、Token 消耗与 $\mathrm{TTV}=\sum_{k=1}^{n_{\text{tool}}}(\tau_{\text{llm},k}+\tau_{\text{tool},k}+\tau_{\text{verify},k})$）[pdf:p15–p17 Sec. 5]：
$$\mathrm{Faith}=\frac{1}{K}\sum_{k=1}^K \mathbf{1}[|r_k-z_k|\le\epsilon_k],\quad \mathrm{SFR}=\Pr[\text{abstain}\mid \mathcal{V}(x,c,z,y)=\text{fail}]$$
其中容差 $\epsilon_k$ 如电压 $10^{-3}\,\text{p.u.}$、支路潮流 $1\%$、费用 $\$0.01$ [pdf:p16 Eqs. (8)–(9)]。

**物理模型与实验设定**：EV 调度（96 时段，$\Delta t=0.25\,\text{h}$，$\lambda=10^6\,\$/\text{kWh}$）最小化 $\Delta t\sum_t c_t\sum_i p_{i,t}+\lambda\sum_i u_i$，受单车功率、50 kW 场站上限与电量平衡约束 [pdf:p18–p19 Eqs. (11)–(15)]；交流潮流求解节点 $(P_i,Q_i)$ 方程并校验电压与支路热极限 [pdf:p20 Eqs. (16)–(17)]。

| 案例 / 实验配置 | 方法对比 | 核心定量结果 | 来源 |
| :--- | :--- | :--- | :--- |
| 风电 48 h (SDWPF, 134 风机, 10 min, 245 天; 3/6/48 h) | Gemini 3 Flash (Naive / APBF) vs. GRU | 48 h Overall: 1072.48 / **241.07** vs. 315.82 kW (MAE 189.79, RMSE 292.34)；3 h 最优 Gemini 3+Naive (147.21)，6 h 最优 GRU (203.81) | [pdf:p18 Table 3] |
| EV 调度 (ACN-Data JPL 20 天, 5 次均值, TOU $\$0.45/\$0.12$) | EVAgent (GPT-4o & Sonnet 4.6) vs. LLM-Only | 100% 复现 CVXPY（$\$100.83$、峰 47.35 kW、未满足 **27.82 kWh**、满足 **71.31%**、标记 15.80，零硬违背，~30 s）；LLM-Only 未满足 209.47 / 264.61 kWh（高 7.5–9.5×）且违背 50 kW 限额 | [pdf:p19–p20 Table 4] |
| 交流潮流 IEEE-14/30/57/118 ($k=1$ 扰动, 40 种子, 8 轮上限) | PFAgent vs. LLM-Only (Opus 4.7 / GPT-5.4 / 5.5) | IEEE-118: $V_{\text{MAE}}$ $8.55\text{–}13.7\times10^{-6}$ vs. $0.00739\text{–}0.00831\,\text{p.u.}$；$F_{\text{MAE}}$ $0.00157\text{–}0.00250$ vs. $53.66\text{–}98.79\,\text{MW}$；$B_{\text{mean}}$ $<10^{-6}$ vs. $60.66\text{–}95.19\,\text{MW}$ | [pdf:p21 Table 5] |
| 故障诊断 IEEE-14/30/57 (39 场景, GPT-4o $T=0.3$, $\le50$ 步) | GridDebugAgent vs. LLM-Only | 总修复 **17/39 (43.6%)**，总违背 497→**237** (-52.3%)；分网修复率 **61.5% / 46.2% / 23.1%**（LLM-Only: 0.0% / 23.1% / 0.0%）；平均调用 13.0→42.5 次 | [pdf:p22 Table 6] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码定位 | 原文定位 | 核心内容与回查用途 |
| :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. 1 | 核对 14 位完整作者、单位、arXiv:2607.18147v1 与摘要核心指标 |
| [pdf:p2] | Sec. 1 | 智能电网异构栈、纯 LLM 失败模式与本文三项贡献 |
| [pdf:p3] | Fig. 1 | 传统人工流程 (a) 与求解器锚定智能体工作流 (b) 框图 |
| [pdf:p4] | Sec. 1.1, Table 1 | 四条智能电网 LLM/Agent 文献脉络分类表 |
| [pdf:p5] | Sec. 2.1–2.2, Eqs. (1)–(2) | 自回归下一词元公式与三阶段训练（预训练/SFT/RLHF-RLVR） |
| [pdf:p6] | Sec. 2.3, Eqs. (3)–(5) | 求解器锚定规则形式化、任务级验证函数与安全失败契约 |
| [pdf:p7] | Sec. 2.3–2.4, Sec. 3.1 | 可信工具定义、无求解器预测边界与三大工作流瓶颈 |
| [pdf:p8] | Sec. 3.1–3.2, Figs. 2–3 | 结构化与少样本提示在功率因数算例上的幻觉与修正（GPT-4o） |
| [pdf:p9] | Sec. 3.3–3.4, Fig. 4 | CoT 配网过电压诊断示例与 RAG 两阶段检索原理 |
| [pdf:p10] | Fig. 5, Sec. 4.1, Eq. (6) | 电网规范合规 RAG 示例与 ReAct 轨迹 $\tau_t$ 定义 |
| [pdf:p11] | Fig. 6, Sec. 4.2 | 四类提示策略对比框图（Fig. 6）与读写工具分离原则 |
| [pdf:p12] | Table 2, Sec. 4.3 | 五类电力系统工具家族表与 ReAct/Plan-and-Act/分层/自反思说明 |
| [pdf:p13] | Fig. 7, Sec. 4.3–4.4 | 五类智能体架构对比图（Fig. 7）、可训练性与短期记忆 |
| [pdf:p14] | Sec. 4.4–4.5, Sec. 5 | 长期情景/语义记忆过滤规则与四层工程框架选型指南 |
| [pdf:p15] | Sec. 5.1–5.2, Eq. (7) | 四组评测框架、任务效用与可行率 $\mathrm{FR}$ 公式 |
| [pdf:p16] | Sec. 5.2–5.4, Eqs. (8)–(9) | 求解状态准确率、$\text{pass}^k$、$\mathrm{Faith}$、$\mathrm{SFR}$ 与工具调用数 |
| [pdf:p17] | Sec. 5.4, Eq. (10), Sec. 6.1 | 验证耗时 $\mathrm{TTV}$ 公式与案例一（风电预测 SDWPF）设定 |
| [pdf:p18] | Fig. 8, Table 3, Sec. 6.2, Eqs. (11)–(15) | 风电 APBF 轨迹、Table 3 预测误差表与 EV 调度 LP 公式 |
| [pdf:p19] | Fig. 9, Table 4, Sec. 6.2 | EVAgent 7 车轨迹与 Table 4（ACN-Data 20 天对比） |
| [pdf:p20] | Sec. 6.3, Eqs. (16)–(17), Fig. 10 | EVAgent 耗时开销、交流潮流公式、PFAgent 架构与 IEEE-14 轨迹 |
| [pdf:p21] | Table 5, Sec. 6.4 | PFAgent 三层误差表（IEEE 14/30/57/118）与 GridDebugAgent 设定 |
| [pdf:p22] | Fig. 11, Table 6, Sec. 6.4–6.5 | GridDebugAgent 断线修复轨迹与 Table 6（39 场景修复表） |
| [pdf:p23] | Sec. 6.5, Sec. 7, Refs [1]–[6] | 案例总结、三项局限、未来工作与参考文献起始 |
| [pdf:p24–p28] | References [7]–[87] | 正文参考文献全列表 |
| [pdf:p29] | Supp. Sec. 1–3, Table S1 | 补充材料：四组指标到四案例映射表与代码仓链接 |
| [pdf:p30] | Table S2, Supp. Sec. 3.1, Sec. 4 | 四案例失败模式汇总表与可复现超参数清单 |
| [pdf:p31] | Tables S3–S4, Supp. Sec. 5–6 | 电力智能体显式验证对比表、X-GridAgent 对比与 8 条设计清单 |
| [pdf:p32] | Supp. Sec. 7, Figs. S1–S2 | 风电 48 h 预测曲线（Fig. S1）与 IEEE-14 潮流拓扑图（Fig. S2） |
| [pdf:p33] | Supp. References [1]–[13] | 补充材料参考文献列表 |
