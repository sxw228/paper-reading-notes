# A comprehensive survey on generative AI for power systems: Methods, applications, and emerging trends

**作者**：Tingwei Chen, Kai Sun
**出处**：Cybernetics and Intelligence (Tsinghua University Press / IEEE Xplore), Vol. 1, No. 3, Art. 9390018
**年份**：2026
**DOI**：10.26599/cai.2026.9390018
**Zotero key**：A27NNMEH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本综述系统梳理了四类生成式人工智能（GenAI）架构——生成对抗网络（GAN）、变分自编码器（VAE）、扩散模型（Diffusion，含流匹配、校正流、一致性模型与潜在扩散 LDM）及大语言模型（LLM，含编码器、解码器、编解码器三范式及 RLHF/DPO/MoE/LoRA）——在电力系统四大核心领域（潮流分析、稳定性分析、故障诊断、规划与运行）的方法谱系与演进趋势 [pdf:p1–p4 Sec. 1–2]。

除文献归类外，论文核心贡献是提出基于证据的**三层级工程就绪度评估框架**（Three-tier readiness assessment） [pdf:p1 Abstract]（详述见 [pdf:p2 Sec. 1] 与 [pdf:p10–p11 Sec. 7]）：
- **Tier 1（已确立 / Established）**：数据中心支撑与接口任务，包括风光/负荷场景生成、数据集增强、缺失量测重构及自然语言到工程模型转译。此类任务不要求实时安全保证且可容忍偶发生成误差，GenAI 相对传统方法已展现出稳定优势 [pdf:p1 Abstract]（分析见 [pdf:p10 Sec. 7.1]）。
- **Tier 2（有条件就绪 / Conditional）**：经典暂态稳定评估（TSA）、交流潮流近似与元件级故障诊断等核心分析任务。GenAI 已具竞争力，但落地受限于物理约束强制执行（如非线性交流潮流可行性无形式化保证）与跨拓扑泛化能力不足（电网拓扑随检修、新能源并网和再调度频繁变化，重训成本高） [pdf:p1 Abstract]（分析见 [pdf:p10–p11 Sec. 7.1]）。
- **Tier 3（尚未就绪 / Not yet application-ready）**：安全关键的自主实时电网控制与变流器主导宽频带动态（次同步振荡、谐波谐振与高频控制交互）分析。受限于高质量宽频数据极度稀缺（标准 PMU 上报率最高 100 帧/秒，难以捕捉宽频动态，而 EMT 仿真与高速录波部署稀疏）、缺乏形式化可行性/安全验证及毫秒级保护决策时延约束，现有 GenAI 均未达到部署条件 [pdf:p6 Sec. 4.1]（论证见 [pdf:p11 Sec. 7.1]）。

综述总结了跨领域分工规律：GAN 与扩散模型主导数据增强、稀缺尾部分布生成与缺失量测重构（扩散模型训练更稳定但采样开销更高，GAN 适合低时延控制）；VAE 适合不确定性量化与参数辨识；LLM 主导自然语言到建模/代码转译与知识融合；混合架构（物理约束结合神经去噪，或检索增强结合误差反馈循环）持续优于单一模型基线 [pdf:p1 Abstract]（亦见 [pdf:p5 Sec. 3.4] 与 [pdf:p10 Sec. 6.3]）。未来路线聚焦三方向：物理信息嵌入式 GenAI、多模态领域基础模型，以及将 GenAI 定位为离线特征/表征生成器配合轻量可解释在线模型（并在 Tier 3 探索共形预测与李雅普诺夫安全证书） [pdf:p11 Sec. 7.2]。

精确边界与未报告项：本文为纯文献综述（共引用 121 篇文献，横向对比表汇总 47 项代表性研究），**未开展原创数值实验或统一基准重测**；未报告系统文献检索协议（检索数据库、时间截止点与纳入排除标准），且各领域表 1–4 仅列出原文献采用指标名称，除个别条目外未做跨文献统一数值汇总 [pdf:p4–p9 Table 1–4]（参考文献见 [pdf:p11–p15 References]）。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：综述给出 VAE 证据下界（ELBO）目标函数与经典电力系统潮流/最优潮流数学模型 [pdf:p3 Eq. (1)]（潮流与 OPF 见 [pdf:p4 Eq. (2)–(6)]）：
- VAE 证据下界：$L_{\text{ELBO}} = \mathbb{E}_{q(z|x)}[\log p_\theta(x|z)] - D_{\text{KL}}(q(z|x)\|p(z))$ [pdf:p3 Eq. (1)]。
- 交流复功率平衡与有功/无功方程：$S_i = P_i + jQ_i = V_i \sum_{j=1}^N Y_{ij}^* V_j^*$，$P_i = \sum_{j=1}^N |V_i||V_j|(G_{ij}\cos\theta_{ij}+B_{ij}\sin\theta_{ij})$，$Q_i = \sum_{j=1}^N |V_i||V_j|(G_{ij}\sin\theta_{ij}-B_{ij}\cos\theta_{ij})$，其中 $Y_{ij}=G_{ij}+jB_{ij}$、$\theta_{ij}=\theta_i-\theta_j$ [pdf:p4 Eq. (2)–(4)]。
- 直流潮流线性化：$P_i = \sum_{j=1}^N B'_{ij}(\theta_i-\theta_j)$（$B'_{ij}=-1/X_{ij}$）[pdf:p4 Eq. (5)]。
- 最优潮流（OPF）：$\min_{x,u} f(x,u)$，受潮流等式约束 $g(x,u)=0$ 与运行不等式约束 $h(x,u)\le 0$ 限制 [pdf:p4 Eq. (6)]。

**综述覆盖结构与引用关键定量事实**：全文无原创实验配置，四个应用领域的横向对比表覆盖架构、问题、系统/数据、指标与核心优势，正文及表中报告的代表性定量事实包括：多智能体 LLM+RAG+CoT 在 PSS/E 与 PSCAD 仿真脚本生成中代码成功率 $>95\%$（引 [45]）、GPT-2 上下文学习仅用 128 个样本实现配网拓扑自适应调压（引 [46]）、工程中 PMU 数据缺失率常达 $10\%\text{–}30\%$ 且标准上报率最高 $100\text{ fps}$（引 [70, 71, 73]）、小干扰稳定特征值计算复杂度为 $O(n^3)$、TimeGPT 预训练语料达 1000 亿数据点（引 [114]）、MaxAbsScaler 在 5 种预处理对比中保持深层生成模型统计保真度最优（引 [117]） [pdf:p4 Table 1]（稳定性与规划见 [pdf:p6 Sec. 4.1–4.2] 与 [pdf:p9–p10 Sec. 6.1]）。

| 应用领域（对应综述表） | 归类子挑战维度 | 主导 GenAI 范式 | 代表性系统/数据与特征 | 就绪度定位 |
| :--- | :--- | :--- | :--- | :--- |
| 潮流分析（Table 1，10 篇）[pdf:p4–p5 Sec. 3] | 数据稀缺不平衡、计算幻觉与语义漂移、动态拓扑适应、语言-建模鸿沟 | 数据侧：GAN/CcGAN/DDPM；接口侧：多智能体 LLM+RAG/CoT、OPRO、PowerGraph-LLM | IEEE 300/欧洲 1354 节点、PSS/E、PSCAD、OpenDSS、SCADA/PMU/AMI | 接口属 Tier 1；AC 潮流近似属 Tier 2 [pdf:p1–p2 Sec. 1] |
| 稳定性分析（Table 2，9 篇）[pdf:p5–p7 Sec. 4] | 数据质量与样本稀缺（PMU 缺失 10%–30%、长尾失稳、仿实差异）、计算复杂度与实时约束 | 增强与尾部生成：GAN/cGAN/CycleGAN；参数校准与电压稳定：CVAE/VAE | PMU 实测、暂态稳定库、节点电压数据（普遍限于低频机电动态，缺宽频数据） | 数据重构/增强属 Tier 1；经典 TSA 属 Tier 2；宽频动态属 Tier 3 [pdf:p6–p7 Sec. 4] |
| 故障诊断（Table 3，13 篇）[pdf:p7–p8 Sec. 5] | 样本稀缺不平衡、多模态异构与环境强耦合、隐蔽网络攻击/可解释性/毫秒级时延 | 增强：DDPM/ACGAN/WGAN-GP；异构时序：LSTM-VAE/SCVAE/CTSDD/BERT；安全：SoM-GI/TSDM | DGA、GESL、DER 局部脱网、SCADA/光伏/风机、IEC 61850、HMI 界面 | 样本增强属 Tier 1；元件级诊断属 Tier 2；毫秒级保护控制属 Tier 3 [pdf:p7–p8 Sec. 5] |
| 规划与运行（Table 4，15 篇）[pdf:p8–p10 Sec. 6] | 领域知识与表征鸿沟、数据复杂性与不确定性混淆、算法失稳与多时间尺度控制冲突 | 场景与概率预测：Diffusion/LDM/DiffLoad/SocioDiff；接口与调度：GAIA/RL2/TimeGPT；实时控制：RDGANs/TSGAN | 风光与智能电表、综合能源系统（IES）、数值天气预报（NWP）、LMP 电价 | 场景生成与 NL 接口属 Tier 1；自主实时控制属 Tier 3 [pdf:p9–p10 Sec. 6] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位（章节 / 公式 / 图表） | 回查价值 |
| :--- | :--- | :--- |
| p1 | 题名、作者单位、DOI、图文摘要（Graphical Abstract）、摘要、Sec. 1 [pdf:p1 Abstract] | 核对全卡总览框图、三层就绪度结论与期刊元数据 |
| p2 | Sec. 1 引言与三层就绪度；Sec. 2–2.1 GAN，Fig. 1 应用映射，Fig. 2 演进时间轴 [pdf:p2 Fig. 2] | 核对 2014–2023 年 GenAI 关键模型演进脉络 |
| p3 | Sec. 2.1–2.4 GAN 变体、VAE Eq. (1)、Diffusion/FM/LDM、LLM Fig. 3 三范式 [pdf:p3 Eq. (1)] | 核对 ELBO 公式与 LLM 三种主干结构示意图 |
| p4 | Sec. 2.4 RLHF/DPO/MoE/LoRA；Sec. 3 Eq. (2)–(6)，Table 1 潮流汇总 [pdf:p4 Table 1] | 核对 AC/DC 潮流与 OPF 公式及 10 篇潮流代表文献 |
| p5 | Sec. 3.1–3.4 潮流四类挑战与范式分工总结；Sec. 4 稳定性分析开篇 [pdf:p5 Sec. 3.4] | 回查 LLM 幻觉缓解、拓扑自适应与潮流领域分工结论 |
| p6 | Sec. 4 宽频振荡引入；Sec. 4.1–4.2 PMU 局限与复杂度，Table 2 稳定性汇总 [pdf:p6 Table 2] | 核对 PMU 100 fps/10%–30% 缺失率与 9 篇稳定性文献 |
| p7 | Sec. 4.2 稳定性范式总结与宽频数据缺口；Sec. 5 故障诊断，Table 3 诊断汇总 [pdf:p7 Table 3] | 核对 13 篇物理故障与网络攻击诊断代表文献 |
| p8 | Sec. 5.1–5.3 故障诊断三类挑战（稀缺、异构耦合、安全与时延）及总结；Sec. 6 开篇 [pdf:p8 Sec. 5.3] | 回查异构日志/环境耦合解耦及隐蔽 FDI/HMI 攻击方案 |
| p9 | Sec. 6 电价/LMP 预测与 Sec. 6.1 表征鸿沟，Table 4 规划运行汇总 [pdf:p9 Table 4] | 核对 15 篇规划、预测、调度与控制代表文献 |
| p10 | Sec. 6.1–6.3 数据复杂性、不确定性解耦与多尺度控制；Sec. 7.1 三层挑战开篇 [pdf:p10 Sec. 6.3] | 回查 MaxAbsScaler、NWP 两周衰减与规划领域分工 |
| p11 | Sec. 7.1–7.2 物理可行性、拓扑脆弱性、三大未来方向（含特征生成器）；Ref. [1]–[4] [pdf:p11 Sec. 7.2] | 核对 Tier 2/3 核心壁垒及共形预测/李雅普诺夫方向 |
| p12 | References [5]–[39] [pdf:p12 References] | 查证基础 GenAI（GAN/VAE/Diffusion/Transformer/RLHF）文献 |
| p13 | References [40]–[73] [pdf:p13 References] | 查证潮流分析与电力系统稳定性分析综述文献 |
| p14 | References [74]–[109] [pdf:p14 References] | 查证混合 EMT-TS 仿真、故障诊断与规划运行文献 |
| p15 | References [110]–[121] 与作者简介（Tingwei Chen, Kai Sun） [pdf:p15 References] | 查证预测/扩散/LLM 规划文献及作者学术背景 |
