# LLM-SRBench: A New Benchmark for Scientific Equation Discovery with Large Language Models

**作者**：Parshin Shojaee, Ngoc-Hieu Nguyen, Kazem Meidani, Amir Barati Farimani, Khoa D Doan, Chandan K Reddy
**出处**：Proceedings of the 42nd International Conference on Machine Learning (ICML 2025), PMLR 267
**年份**：2025
**DOI**：10.48550/arxiv.2504.10415
**Zotero key**：CPKUCC9Y

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** `[pdf:p1–p2 Fig. 1]`：SRBench（Feynman、Strogatz）与 SRSD 多含教科书公式，易被 LLM 背诵致指标虚高。Llama-3.1-8B 采样 1k 候选在 100 题 Feynman 上 20–50 步内 NMSE 骤降至近 0、符号误差 `0.171`，在 LLM-SRBench 两分支缓降且误差达 `0.741`（Transform）与 `0.961`（Synth）；此前防背诵仅 5 题 `[pdf:p1–p2]`。
- **方法机制** `[pdf:p2–p5 Fig. 2–3]`：输入数据 $D$ 与科学语境 $C$，LLM 迭代生成公式串、树或 Python 程序 $h$。**LSR-Transform（111 题）**：100 题 Feynman 互换特征目标得 471 候选→SymPy 反解删 53 余 418→合法域清洗→GPT-4o 改写题述→按树节点对齐原复杂度删 307 题，并除 Llama-3.1-8B 无数据可解题 `[pdf:p3–p4]` `[pdf:p11–p13]`。**LSR-Synth（正文 128 题）**：化学（36）、生物（24）、物理（正文 43）、材料（25），经 GPT-4o 造已知与合成项→`solve_ivp` 检验→GPT-4o 判新颖→生成 5,000 点并做稳定性与 RMSE 唯一性过滤→2 专家复核 `[pdf:p4–p5]` `[pdf:p13–p14]`。**评估**：保真度测 $\text{Acc}_{0.1}$ 与 NMSE（Synth 含 OOD）；符号准确度（SA）由 GPT-4o 判去注释、常数占位等价性，130 题双作者核验一致率 `94.6%`（123 题）`[pdf:p5]` `[pdf:p15–p16]`。
- **精确边界** `[pdf:p5–p8]`：**已验证**：4 方法（Direct、SGA、LaSR、LLM-SR）× 3 骨干（Llama-3.1-8B-Instruct、GPT-3.5-turbo、GPT-4o-mini）与 PySR，覆盖两分支、OOD 及复杂度分层 `[pdf:p6–p8]` `[pdf:p23]`。**前提**：每题 `1k` 调用（PySR 等价预算）；Transform 限解析可解与原复杂度内；Synth 无噪；SA 依赖 GPT-4o `[pdf:p12–p17]`。**未涵盖或未报告**：Transform 无 OOD；未测噪声、PDE、更大开源或更强推理模型；未报告耗时、费用、方差、Transform 111 题表及 Synth 参数区间与 RMSE 阈值；附录 E 自述部分反解模糊因果或弱化物理直观性 `[pdf:p22]`。

## 2. 关键公式、实验配置与核心量化表

- **公式与配置** `[pdf:p5]` `[pdf:p13–p17]`：$\text{Acc}_\tau=\mathbb{1}(\max_i|\frac{\hat{y}_i-y_i}{y_i}|\le\tau)$（$\tau=0.1$），$\text{NMSE}=\frac{\sum(\hat{y}_i-y_i)^2}{\sum(y_i-\bar{y})^2}$。Synth 每题 5,000 点（4,500 ID、500 OOD；ODE 用 RK45、$t\in[0,60]$；材料 $\epsilon\in[0,0.6],T\in[273,573]\text{ K}$ 按 $T$ 切 OOD）。基线（1k calls，`[pdf:p17 Table 2]`）：Direct（$\tau=0.8$，初采 5 程序，无反馈，30 s，BFGS）；SGA（PyTorch，MSE+Adam）；LaSR（25×550，10×33，max 30，12 算子，权重 0.005，Top-20，PySR）；LLM-SR（$\tau=0.8,b=4,e=4$，30 s、2 GB，10 岛，$k=2$，$\le 10$ 参，BFGS）；PySR（默认 GP，`[pdf:p23]`）。
- **表 1：ID 主结果与 PySR（SA%,$\text{Acc}_{0.1}$%,中位数 NMSE 见 `[pdf:p20]`；L3.1、G3.5、4om 为三骨干；`—`=Table 3 未单列）** `[pdf:p6 Table 1]` `[pdf:p23 Table 3]`

|方法+骨干|Transform|Chem|Bio|Phys|MatSci|
|---|---|---|---|---|---|
|Dir+L3.1|3.61,1.801,0.3697|0.0,0.0,0.0644|0.0,0.0,0.5481|0.0,0.0,0.0459|0.0,0.0,0.0826|
|Dir+G3.5|2.10,1.801,0.3553|0.0,8.33,0.0023|0.0,4.16,0.5990|0.0,2.27,0.0274|0.0,0.0,0.0277|
|Dir+4om|7.21,6.306,0.2631|0.0,13.88,0.0221|0.0,4.16,0.4648|4.54,9.09,0.0647|0.0,0.0,0.0484|
|SGA+L3.1|2.70,0.909,0.3519|0.0,8.33,0.0458|0.0,0.0,0.2416|0.0,2.27,0.1549|0.0,12.12,0.0435|
|SGA+G3.5|0.0,0.909,0.3465|0.0,8.33,0.0071|0.0,8.33,0.1279|2.27,4.54,0.0249|0.0,28.10,0.0019|
|SGA+4om|9.91,8.11,0.2321|0.0,16.66,5.46e-4|4.16,12.51,0.0128|4.54,9.09,0.0511|0.0,36.11,6.02e-4|
|LaSR+L3.1|5.41,45.94,0.0021|0.0,27.77,2.77e-4|4.16,16.66,2.73e-4|4.54,25.02,0.0018|8.21,64.22,7.44e-5|
|LaSR+G3.5|12.61,47.74,0.0015|0.0,38.89,1.51e-4|0.0,16.66,2.31e-4|6.81,22.71,0.0011|20.66,64.09,3.77e-5|
|LaSR+4om|6.31,**50.45**,**0.0011**|2.77,38.92,9.11e-5|8.33,20.83,1.53e-4|**9.91**,31.81,9.94e-4|**28.12**,72.04,9.23e-6|
|LLM-SR+L3.1|30.63,38.55,0.0101|8.33,**66.66**,8.01e-6|**25.30**,**58.33**,**1.04e-6**|6.97,34.09,1.23e-4|4.10,88.12,1.15e-7|
|LLM-SR+G3.5|10.81,10.81,0.1449|0.0,50.22,2.87e-5|0.0,25.03,2.33e-5|0.0,25.12,8.84e-4|12.42,82.14,2.75e-8|
|LLM-SR+4om|**31.53**,39.64,0.0091|**11.11**,52.77,**4.12e-6**|16.66,29.16,3.06e-6|**9.91**,**36.36**,**7.62e-5**|20.24,**88.28**,**3.21e-9**|
|PySR|8.11,56.76,—|0,41.67,—|0,25.0,—|4.54,29.55,—|0,68.0,—|

- **趋势与微差**：4 档复杂度（`[0-15]`至`[25-35]`）Transform 远低于 Feynman `[pdf:p6–p7 Fig. 4]`；4om 在 OOD 退化且化、生落差大于物、材，LLM-SR 在 ID、OOD 均最优 `[pdf:p7 Fig. 5]`；全 Synth 均值 SA <15%，与 OOD $\text{Acc}_{0.1}$ 正相关、与 NMSE 负相关 `[pdf:p8 Fig. 6]` `[pdf:p22 Fig. 13]`。**微差**：①正文称 Synth 128 题、Phys 43 题（总 239）`[pdf:p1]` `[pdf:p3]` `[pdf:p5]`，但 Table 4 实列 `PO1`–`PO44` 共 44 条（合 129 条）`[pdf:p25–p27]`；②`[pdf:p3]`“28.1% on LSR-Synth”实为材料单域最高 `28.12%`（Table 1 无总均，Phys 并列 `9.91%` 仅 LLM-SR 下划线；Table 3 `(best)` 跨骨干拼接）`[pdf:p6]` `[pdf:p23]`；③NMSE 中位数口径仅见 `[pdf:p20]`；④Fig. 9 合成项红字（同 `[pdf:p13]`）但 `[pdf:p14]` 图注作 `(in blue)`；NMSE 分母 `[pdf:p5]` 为 $\bar{y}$、`[pdf:p15]` 为 $\bar{y}_i$；`[pdf:p13]` 现 `La Cava et al. (?)`；Fig. 14–17 题号 0 起始（`BPG0`、`CKR2`、`MatSci0`、`PO0`）对应 Table 4 `BPG1`、`CKR3`、`MatSci1`、`PO1`，且 Fig. 17 `(a)`、`(d)` 逐字一致 `[pdf:p25–p35]`。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|内容与回查点|
|---|---|---|
|`[pdf:p1]`|首页, Fig. 1|ICML 2025 首页；记忆双轴图（0.171、0.741、0.961）|
|`[pdf:p2–p4]`|Fig. 2–3, Sec. 1–2|闭环图、239 题（31.5%、28.1%）与双 7 步框图|
|`[pdf:p5]`|Sec. 2.2–3.1|$\text{Acc}_\tau$、NMSE（$\bar{y}$）、GPT-4o SA（94.6%）、1k 设置|
|`[pdf:p6]`|Table 1, Fig. 4|180 格 ID 主表（下划线）与 4 档复杂度柱图|
|`[pdf:p7–p8]`|Fig. 5–6, Sec. 3–4|4om ID/OOD 柱图、全 Synth 散点（<15%）、综述|
|`[pdf:p9–p10]`|Sec. 5, Refs|结论、NSF 2416728 与参考文献|
|`[pdf:p11–p13]`|App. A, Fig. 7–8|变换例、复杂度、471→418→111、RK45、`La Cava et al. (?)`|
|`[pdf:p14–p15]`|Fig. 9–10, App. B|合成项（红字 vs `(in blue)`）、四域复杂度、NMSE（$\bar{y}_i$）|
|`[pdf:p16–p17]`|Fig. 11, Table 2|GPT-4o 评审 prompt、4 基线超参表与脚本|
|`[pdf:p18–p20]`|App. C.2.2–D|LaSR、SGA 提示词；p20 声明 Table 1 中位数|
|`[pdf:p21–p22]`|Fig. 12–13, App. D–E|NMSE 箱线图、分域散点、反解因果局限|
|`[pdf:p23–p27]`|App. F, Table 3–4|PySR 表与 Synth 全方程（`PO44` 共 44 条微差）|
|`[pdf:p28–p35]`|Fig. 14–17|`BPG0`、`CKR2`、`MatSci0`、`PO0`（Fig. 17 `(a)`、`(d)` 雷同）|
