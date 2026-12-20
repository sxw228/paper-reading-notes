# LLMs for Bayesian Optimization in Scientific Domains: Are We There Yet?

**作者**：Rushil Gupta, Jason Hartford, Bang Liu
**出处**：Findings of the Association for Computational Linguistics: EMNLP 2025
**年份**：2025
**DOI**：10.48550/arxiv.2509.21403
**Zotero key**：3M4TPW6T

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** `[pdf:p1–p2 Sec. 1–2]`：检验现成指令微调 LLM（不微调、无工具）仅靠提示词追加历史观测，能否在科学闭环实验设计中执行上下文实验设计（in-context experimental design）。基于 BioDiscoveryAgent（BDA）实证：开源与闭源 LLM 对反馈不敏感，随机置换反馈（BDA-Rand）后命中数不变或略升 `[pdf:p4–p5]`；同等嵌入下 Linear UCB/GP 多数优于开源 No-Tool BDA `[pdf:p5]`；混合方法 LLMNN 解耦先验与近邻利用，大幅超越 BDA 并在部分任务追平或超越经典基线 `[pdf:p7–p9]`。
- **方法机制** `[pdf:p4–p6 Fig. 1–2]`：
  - **BDA-Rand**：固定边际分布，随机配对 $(c_i,f(c_j))$ 破坏联合依赖；Level 1 改分值，Level 2 换 hit/non-hit 归属，单基因可叠加修改 `[pdf:p4–p5]`。
  - **LLMNN**：Candidate Memory 以 `{"name","score","explored"}` 存 HGNC/SMILES 防重复采样（BDA 缺此状态 `[pdf:p8]`）；Achilles 用余弦距离，其余用 L2 平方距离 `[pdf:p6]`。每轮按 `Reflection`、`Research Plan`（≤5 句）、`Solution` 输 $n_c$ 中心（`NoE` 仅输 `Solution`），绕各中心均分预算采未探索最近邻组批 $B$，查表反馈后迭代 $N$ 轮 `[pdf:p6]` `[pdf:p10]`。
- **精确边界** `[pdf:p3–p10]`：
  - **已验证**：8 个离线查表集——单基因 5 集（各 $|C|>18{,}000$）与分子 3 集（ESOL $1{,}128$、FreeSolv $642$、Ion. E. 经 $[-10,10]$ 与仅 C、H、N、O 过滤后 $11{,}565$ `[pdf:p4]` `[pdf:p14–p15]`）；单卡 A100 40 GB，单次 LLMNN 5–10 min `[pdf:p15]`。
  - **前置条件**：需合法 HGNC/SMILES 与“近邻相似”偏置（分子域偏置较弱）；伦理节强调实测须人类在环或约束候选空间，并注意人群遗传变异 `[pdf:p10]`。
  - **未涵盖/未报告**：无湿实验或在线仿真 `[pdf:p3]`；分子域未测 BDA（不受限于库 `[pdf:p8]`）；BDA-Rand 未在 C4、G4m、Q2.5 或 LLMNN 报告 `[pdf:p4]`；未做微调、自适应预算或外部富集工具 `[pdf:p1]` `[pdf:p10]`；未报方差、基因域具体 $\tau$、UCB/GP/Coreset 超参与核函数、温度、重试率及 T3–T4 基线嵌入 `[pdf:p3–p9]`。

## 2. 关键公式、实验配置与核心量化表

- **公式与配置** `[pdf:p2–p3]` `[pdf:p15]`：候选集 $\mathcal{C}$、观测 $f: \mathcal{C} \to \mathbb{R}$、$N=5$ 轮、每轮批 $C_i\subseteq\mathcal{C}$（$|C_i|=B$），命中 $f(c)>\tau$（分子取 90th percentile，基因未报）；历史 $Z_i=\{(c,f(c))\mid c\in\bigcup_{t<i}C_t\}$，累计命中 $C_a=\bigcup_{t=1}^N C_t^+$，真值 $\mathcal{C}_{gt}=\{c\in\mathcal{C} : f(c)>\tau\}$，指标 $|C_a|$（5 次均值）。基因 $B=128,n_c=5$（Achilles 808d）；分子 Ion. E.、ESOL、FreeSolv 取 $B=128,64,32$ 与 $n_c=5,4,4$（MoLFormer-XL-10pct 768d 及 OpenAI `text-embedding-3-large`）；T2 用 LLM2Vec-Llama-3.1（4096d）与 `gte-Qwen2-7B-instruct`（3584d）`[pdf:p5]` `[pdf:p8–p9]` `[pdf:p15]`。经典基线无方程。简称：L3.1=Llama-3.1-8B、Q2=Qwen-2-7B、Q2.5=Qwen-2.5-14B（Instruct）、C4/C3.5=Claude 4/3.5 Sonnet、G4m=GPT 4o-mini、GS=BDA-GS、NoE=LLMNN NoExp、NN=LLMNN、OAI=OpenAI嵌入。

**基因域汇总（T1/T2/T3/T5，$N=5,B=128$）** `[pdf:p4–p5]` `[pdf:p7]` `[pdf:p9]`

|Method|IL2|IFNG|Carnevale|Sanchez|Sanchez Down|
|---|---|---|---|---|---|
|GT ($\|\mathcal{C}_{gt}\|$)|654|920|943|924|924|
|T1 L3.1 BDA,Rand|39.4,37|44,51|32.4,31.6|23.2,30.8|**43.6**,45|
|T2 L3.1 UCB,GP|35,**147.8**|**72**,23|**38**,22.2|**39**,27.6|42,30|
|T1 Q2 BDA,Rand|33.2,29|26.2,32.4|27.2,29|26.4,24.2|26,35.4|
|T2 Q2 UCB,GP|93,**147.8**|**74**,23|**31**,22.2|**31**,27.6|**41**,30|
|T1 C3.5 原,复,Rand|68.01,59.4,57.6|87.4,78.8,79.4|39.6,43.8,42|60.72,31.6,33.8|N/A,51.8,57.6|
|T3 Rand,Core|23.8,9.2|26,31.4|35,29.4|32.2,33.8|34.6,30.2|
|T3 UCB,GP|110,139|98,24|51,20.4|**75**,24.6|**87**,33|
|T3 GS C3.5原|65.4|88.32|40.55|57.28|N/A|
|T5 RandCent|76|53.6|44.6|36.8|29.4|
|T3 L3.1 GS,NoE,NN|63.4,137.8,163.3|57.4,86.3,107.9|42.59,58.9,65.6|22.2,42.5,54.2|39.6,42.3,45.5|
|T3 Q2 GS,NoE,NN|38.6,146.4,160.7|35.2,59.1,78|32.8,44.5,60.9|28.6,62.8,53.5|38,46.4,45.1|
|T3 Q2.5 GS,NoE,NN|49,88.6,151.8|63.7,57.8,88|47,58.6,66.4|39.2,63.4,62.8|48.4,48.2,43|
|T3 C4 GS,NoE,NN|65.2,**179.4**,159|83.6,95.2,89.8|38.6,**68.2**,62.4|45.8,63.6,59.2|60,47.2,45.6|
|T3 G4m GS,NoE,NN|38.8,117.4,165|50.6,**108.2**,97|34,55,54.8|27,64.4,63.2|43.5,41.2,45.8|

**分子域汇总（T4/T6/T7，$B=128,64,32$）** `[pdf:p8–p9 Tab. 4, 6–7]`

|Method|Ion. E.(1156)|ESOL(112)|FreeSolv(64)|
|---|---|---|---|
|Rand,Core,UCB,GP|77.8,151.6,**283**,151.39|29,57.6,**76**,35|14.4,20.4,39,16.8|
|T6 RandCent|83.2|24|16|
|L3.1 NoE,NN|152.8,103.2|23.4,22.2|12.2,10.2|
|Q2 NoE,NN|147.2,134.8|24,36.2|25.8,23|
|Q2.5 NoE,NN|185.6,136.2|33.6,32|17.2,12.6|
|C4 NoE,MolF,OAI|173.3,189.6,200.2|60.6,63.8,75.4|**43.6**,38,39.6|
|G4m NoE,MolF,OAI|179.8,119.8,169|27.4,31,46|34.2,29.8,46.2|

- **原稿微差**：(1) T2 称用各自 LLM 嵌入，但 L3.1（4096d）与 Q2（3584d）`GP` 行 5 列全同（`147.8,23,22.2,27.6,30`）；正文称 5 集上 UCB/GP 均超 BDA，而 L3.1 在 `Sanchez Down` 最大值为 `BDA`（**43.6**>42,30）`[pdf:p5]`。(2) 引言闭源列 C4/G4m `[pdf:p1]`，T1 实测 C3.5（因更新重跑 `[pdf:p5 fn. 1]`）；T3 注仅提 L3.1/Q2 族用 Achilles `[pdf:p7]`，正文与 T5 示全组 NN 均用 `[pdf:p8–p9]`。(3) Sec. 2 写 $f(c)>\tau$ `[pdf:p2–p3]`，但 Listing 1（未注骨干，169 命中）`[HITS]` 含负分（`HNF4A -0.34, TLN1 -0.49`），R2 错数 13 为 11、R5 现 `RPS0L1..128` 重复 `[pdf:p16–p17]` `[pdf:p28]`；`p13` 作 `{meas desc}`，正文与 T8 作 `score desc` `[pdf:p13]` `[pdf:p29]`。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|核心内容与回查重点|
|---|---|---|
|`[pdf:p1–p3]`|首页/Sec. 1–4.1|元数据、三发现、公式与查表声明|
|`[pdf:p4]`|Sec. 4–5, Tab. 1|数据集、随机反馈、T1（必查 C3.5 复现差）|
|`[pdf:p5]`|Sec. 5–6, Tab. 2, Fig. 1|T2、Fig. 1 两级置换（必查 GP 同值与微差）|
|`[pdf:p6]`|Sec. 6, Fig. 2|Fig. 2 LLMNN 框图、Memory 与 5 步流|
|`[pdf:p7]`|Sec. 7, Tab. 3|T3 基因主表（必查 5 骨干 × 3 变体）|
|`[pdf:p8]`|Sec. 7, Tab. 4|T4 分子主表与分析（必查预算与 UCB）|
|`[pdf:p9]`|Sec. 7–8, Tab. 5–7|T5–T7 消融与结论（必查随机中心/OAI）|
|`[pdf:p10–p12]`|Lim., Ethics, Refs|均分预算与分子偏置局限、伦理与文献|
|`[pdf:p13–p15]`|App. A–B, C R1|Prompt（`{meas desc}`）、过滤、A100、4 嵌入维数|
|`[pdf:p16–p27]`|App. C Listing 1|IL2 R1–R5 共 512 反馈（负分命中与 R2 错数）|
|`[pdf:p28–p29]`|App. C 末, Tab. 8–9|R5 169 hits（必查 `RPS0L1..128`）与描述表|
