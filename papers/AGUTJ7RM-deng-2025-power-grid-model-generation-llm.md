# Power Grid Model Generation Based on the Tool-Augmented Large Language Model

**作者**：Kaihang Deng, Yanzhen Zhou, Hongtai Zeng, Zhengcheng Wang, Qinglai Guo
**出处**：IEEE Transactions on Power Systems, vol. 40, no. 6, pp. 5487–5490 (Letter)
**年份**：2025
**DOI**：10.1109/TPWRS.2025.3609049
**Zotero key**：AGUTJ7RM

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：受安全限制，公开可用的电力系统算例与电网模型极为有限；现有合成电网方法（地理真实合成、深度图生成模型）大多忽视多运行方式约束，或需针对不同规模电网单独训练、缺乏泛化与自然语言交互能力 [pdf:p1 Sec. I]。作者将结构化文本格式的电网算例建模为 JSON 文本生成问题，提出工具增强大语言模型（Tool-Augmented LLM）电网生成框架 [pdf:p1–p2 Sec. I–II]。
- **三模块协同框架** [pdf:p2 Fig. 1] [pdf:p2 Sec. II-B]：
  1. **拓扑生成（Topology Generation）**：因 LLM 难以直接构造邻接矩阵，由 LLM 从自然语言提取节点数与平均节点度等拓扑特征并调用开源工具 AutoSynGrid，将生成拓扑转为 JSON（`bus`、`branch`）传给下一模块 [pdf:p2 Fig. 1] [pdf:p2 Sec. II-B]。
  2. **潮流数据注入（Power Flow Data Insertion）**：基于定制提示词（角色、输入/输出格式、领域知识嵌入与示例）由 LLM 补全负荷与发电等交流潮流数据，合并其余字段形成完整 MATPOWER 文本模型 [pdf:p2 Fig. 1] [pdf:p2–p3 Sec. II-B, III-B]。
  3. **潮流校正与运行方式调整（Power Flow Adjustment）**：结合两类优化算法与双层反馈闭环——模块间闭环在潮流收敛优化失败时将越限原因（如支路视在功率超 `rateA`）回传给数据注入模块修正；模块内闭环在工具名或参数调用出错时把报错信息回传 LLM 自我纠正 [pdf:p2–p4 Sec. II-B, III-C, IV] [pdf:p4 Fig. 3]。
- **语言描述与提示词增强**：将电网语言描述拆分为 JSON 格式说明 $T_j$、规模 $T_n(g)$、拓扑特征 $T_t(g)$ 与潮流特征 $T_p(g)$；模块 1 与模块 3 结合少样本提示（few-shot），模块 3 进一步引入思维链（CoT）引导多步工具调用；提示词仓库公开于 `github.com/KhDeng03/PowerGridGen-prompt` [pdf:p2–p3 Sec. III-A–B]。
- **验证边界与未报告项**：仅在稳态交流潮流（MATPOWER 格式）与 120 节点规模（另展示 1 例 35 节点图示）下评测，未涉及机电/电磁暂态或动态模型；所有实验仅用单一模型 `gpt-4o-mini-2024-07-18`，且模块间反馈校正仅限 1 次迭代 [pdf:p3 Sec. IV] [pdf:p3 Fig. 2]。AutoSynGrid 原生仅生成直流潮流数据，实验中由作者按负荷功率因数 $[0.85, 0.95]$ 经验补全无功作为基线 [pdf:p3 Sec. IV]。未报告优化求解器名称与具体算法、生成与求解壁钟耗时、Token 消耗以及更大规模（如千节点级）电网的扩展性测试。

## 2. 关键公式、实验配置与核心量化表

- **JSON 表示与语言描述**（$k_i$ 为键名，$[x_1^i,\dots,x_{n_i}^i]$ 为对应字段元素列表）[pdf:p1 Eq. (1)] [pdf:p2 Eq. (2)]：
  $$g = \left\{ k_i : [x_1^i, x_2^i, \dots, x_{n_i}^i] \mid i = 1, 2, \dots, K \right\}, \qquad T_f(g) = \{T_j, T_n(g), T_t(g), T_p(g)\}$$
- **收敛校正优化问题**（$\boldsymbol{x}$ 含 PV 节点有功/无功出力及 PQ/PV 节点电压，$\boldsymbol{\theta}$ 为线路阻抗等固定参数，$\boldsymbol{P}_{\mathrm{res}}, \boldsymbol{Q}_{\mathrm{res}}$ 为节点有功/无功潮流残差，$\boldsymbol{S}(\boldsymbol{x},\boldsymbol{\theta}) \le \overline{\boldsymbol{S}}$ 为支路热稳极限）[pdf:p3 Eqs. (3)–(4)]：
  $$\min_{\boldsymbol{x}}\ \boldsymbol{P}_{\mathrm{res}}(\boldsymbol{x},\boldsymbol{\theta})^2 + \boldsymbol{Q}_{\mathrm{res}}(\boldsymbol{x},\boldsymbol{\theta})^2 \qquad \text{s.t.}\ \underline{\boldsymbol{x}} \le \boldsymbol{x} \le \overline{\boldsymbol{x}},\ \boldsymbol{S}(\boldsymbol{x},\boldsymbol{\theta}) \le \overline{\boldsymbol{S}}$$
- **运行方式调整优化问题**（如最小化发电成本 $c(\boldsymbol{P}_g)$，强制潮流等式与安全不等式约束）[pdf:p3 Eqs. (5)–(7)]：
  $$\min_{\boldsymbol{x}}\ c(\boldsymbol{P}_g) \qquad \text{s.t.}\ \boldsymbol{P}_{\mathrm{res}}(\boldsymbol{x},\boldsymbol{\theta}) = \mathbf{0},\ \boldsymbol{Q}_{\mathrm{res}}(\boldsymbol{x},\boldsymbol{\theta}) = \mathbf{0},\ \underline{\boldsymbol{x}} \le \boldsymbol{x} \le \overline{\boldsymbol{x}},\ \boldsymbol{S}(\boldsymbol{x},\boldsymbol{\theta}) \le \overline{\boldsymbol{S}}$$
- **实验设置与变体**：LLM 为 `gpt-4o-mini-2024-07-18`，电网格式为 MATPOWER。`Agent_0` 为模块 1+2 简单提示词；`Agent_1` 在此基础上启用定制提示词；`Agent_2`（所提方法）再加入模块 3 潮流校正与单次反馈闭环 [pdf:p3 Sec. IV]。任务 1 为 120 节点模型生成（各方法重复 100 次）；任务 2 从任务 1 采样 100 个可行算例随机指定 1 条线路调整有功潮流，不收敛时相对误差记为 1，统计平均相对误差（MRE）[pdf:p3–p4 Sec. IV]。

| 评测指标 | $\mathrm{Agent}_0$ | $\mathrm{Agent}_1$ | $\mathrm{Agent}_2$（本文方法） | AutoSynGrid（经验补无功） |
| --- | --- | --- | --- | --- |
| 潮流收敛率（Convergence） | **100%** | 96% | **100%** | 96% |
| 电压约束满足率（Voltage Cons） | 3% | 70% | **96%** | 3% |
| 发电机约束满足率（Generator Cons） | **100%** | 95% | 95% | 3% |
| 线路热稳约束满足率（Line Cons） | 0% | 71% | **100%** | 3% |
| 全物理约束满足率（Full Cons） | 0% | 70% | **95%** | 0% |
| 任务 2 线路有功潮流调整 MRE（Line Pf MRE） | 26.80% | 15.70% | **0.48%** | /（不支持） |

数据来源：[pdf:p3 Table I]、[pdf:p3–p4 Sec. IV]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 原文定位 | 核心内容与回查时机 |
| --- | --- | --- |
| [pdf:p1 Eq. (1)] | 首页, Abstract, Sec. I, Sec. II-A | 核对清华大学 5 位作者、TPWRS 2025 卷期页码（pp. 5487–5490）与电网 JSON 定义式 |
| [pdf:p2 Fig. 1] | Sec. II-B, Sec. III-A–B, Eq. (2) | 查三模块工具增强架构全图、AutoSynGrid 接口、$T_f(g)$ 语言分解式与提示词构成 |
| [pdf:p3 Table I] | Sec. III-B–C, Eqs. (3)–(7), Fig. 2, Sec. IV | 查潮流收敛/运行方式优化公式、Table I 图像型量化主表及 35/120 节点生成图示 |
| [pdf:p4 Fig. 3] | Sec. IV 续, Sec. V, References | 查模块间（`rateA` 越限修正）与模块内（工具名纠错）双反馈闭环示例及任务 2 说明 |
