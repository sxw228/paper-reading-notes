# Training a Reasoning Large Language Model for Improving Power Flow Convergence

**作者**：Yunqi Yan, Ying Chen, Tannan Xiao
**出处**：IEEE Transactions on Power Systems, Vol. 41, No. 6, pp. 4397–4409, November 2026
**年份**：2026
**DOI**：10.1109/TPWRS.2026.3702687
**Zotero key**：W94NXISW

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

论文针对交流潮流（牛顿-拉夫逊法）在常规数值补救失效后的不收敛控制问题，提出基于两阶段后训练（SFT + 可验证奖励强化学习 RLVR）的推理大语言模型（Reasoning LLM）框架，通过多轮显式思维链（CoT）生成可解释的控制变量调整序列，将不收敛运行点引导回收敛解域 [pdf:p1 Sec. I-A] [pdf:p4 Sec. III-A, Eq. (2)–(4)]。

方法包含交互机制、逆向语料合成、两阶段训练与压缩推理四个核心环节：
1. **文本交互与状态观测**：系统状态完全以文本传递，依赖两个预定义规则/模板模块——`Observer` 将潮流仿真状态、最大失配量及局部灵敏度（梯度信息）转为自然语言描述；`Interpreter` 将 LLM 输出的 JSON 百分比调整指令（`[{"bus_id": ..., "adj_pct": ..., "var_type": "P"|"Q"|"V"}]`，亦支持并联投切等离散变量）解析送入潮流求解器执行并处理 PV-PQ 转换等求解器逻辑 [pdf:p3–p5 Sec. II-B, Sec. III-B, Fig. 1]。
2. **可逆轨迹语料合成**：在 IEEE 39 节点收敛基准态 $\mathcal{O}_0$ 上施加 40% 以内的单变量随机扰动（上限 100 步，未发散样本丢弃），到达首个不收敛态 $\mathcal{O}_k$ 后再追加最多 7 步扰动得到 $(\mathcal{O}_{k-1}, \dots, \mathcal{O}_{k+n})$，随后数学反转轨迹方向生成监督样本序列 $d_i$ [pdf:p6 Sec. IV-B, Fig. 2, Eq. (5)] [pdf:p8 Sec. V-A]。
3. **开源基座与两阶段训练（VeRL + LoRA）**：主实验基座为开源稠密模型 **Qwen2.5-7B（7B 参数）**，规模对比覆盖 **Qwen2.5-1.5B / 3B / 7B / 14B**；SFT 阶段采用 **Qwen3-32B（32B 参数）** 为逆向轨迹补全 `<think></think>` CoT 与 `<answer></answer>` JSON 格式数据（数千条）以实现格式热启动，防止纯 RLVR 下长思维链坍缩 [pdf:p7 Sec. IV-D, Eq. (14)] [pdf:p8 Sec. V-A] [pdf:p9 Table III] [pdf:p10 Sec. V-F1, Fig. 5]。RLVR 阶段采用 **GRPO**，仅输入不收敛状态（不依赖示范轨迹），依据规则可验证物理奖励优化策略：严格标签顺序格式奖励 $r_{i,\text{format}} \in \{0,1\}$、潮流收敛与最大失配量级降幅奖励 $r_{i,\text{PF}}$（矩阵奇异罚 $-1$），以及受拉格朗日安全 RL 启发的归一化越限惩罚 $r_{i,\text{bound}}$ [pdf:p6–p7 Sec. IV-C, Fig. 3, Eq. (6)–(13)] [pdf:p8 Algorithm 1]。策略熵分析另对比了纯 GRPO 训练下的标准模型 **Qwen2.5-1.5B**、混合推理模型 **Qwen3-8B** 与纯推理模型 **DeepSeek-Qwen2.5-7B** [pdf:p11 Sec. VI-B, Fig. 6]。
4. **压缩 CoT 多轮推理**：推理阶段每轮仅将状态观测与已执行动作 $A_t$ 压入历史，丢弃前轮 `<think>` 过程以减轻上下文负担；在 IEEE 118 节点跨拓扑迁移中通过 YaRN 将最大上下文从 32K 扩展至 128K [pdf:p7–p8 Sec. IV-E, Algorithm 2] [pdf:p10 Sec. V-E]。

**已验证范围、开销与未报告项边界**：
- 训练仅在 IEEE 39 节点系统上进行，零样本跨拓扑验证覆盖 IEEE 57 节点（321 样本）与 IEEE 118 节点（253 样本）；作者指出更大规模系统受文本观测长度制约（如 `case1354pegase` 单步观测约 50K tokens），且 RL 会引发推理刚性（消融中 CoT-SFT+GRPO 决策标准差为 9.96，低于 NoCoT-SFT 的 18.95）[pdf:p10 Sec. V-E] [pdf:p12 Sec. VI-C]。
- 7B 模型在 8 × NVIDIA Tesla A100（320 GB 总显存、768 GB 内存）上 SFT 耗时约 1.5 小时、GRPO 耗时约 14 小时；单卡 A100 推理吞吐约 63 tokens/s，单轮推理平均约 40 秒 [pdf:p8 Sec. V-A] [pdf:p11 Sec. VI-A]。
- 论文**未报告**：训练集 $\mathcal{D}$ 与 SFT 子集 $\mathcal{D}_{\text{SFT}}$ 的精确样本总数、39 节点测试集样本数、潮流完全收敛时 $r_{i,\text{PF}}$ 的具体封顶数值（Table II 单例收敛总奖励为 4.89）、GRPO 组采样数 $G$、批大小、LoRA 注入层位以及 SFT 阶段学习率与轮数 [pdf:p6–p9]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：潮流方程与收敛/解域定义见 Eq. (2)–(4) [pdf:p4]；GRPO 裁剪目标与 KL 惩罚见 Eq. (6)–(8) [pdf:p6]；复合奖励 $r_i = r_{i,\text{format}} + r_{i,\text{PF}} + r_{i,\text{bound}}$，其中未收敛时 $r_{i,\text{PF}}=\frac{1}{3}\log(\|\Delta F_{i,k}\|_\infty-\|\Delta F_{i,k+1}\|_\infty)$、归一化越限 $\xi_{i,k}$ 与边界奖励 $r_{i,\text{bound}}=-\frac{1}{K_i}\sum_{k=1}^{K_i}(-\alpha\mathbb{I}(\xi_{i,k}=0)+\beta\xi_{i,k})$（$\alpha=1.0, \beta=5.0$）见 Eq. (9)–(13) [pdf:p6–p7]；SFT 损失见 Eq. (14) [pdf:p7]；Token 级策略熵 $\mathcal{H}(\pi_\theta, \mathcal{D})$ 见 Eq. (15) [pdf:p11]。
- **软件栈与 GRPO 超参（Table I）**：潮流与灵敏度引擎为开源 `TorchPF`（`github.com/shepardyan/TorchPF`），权重与样例公开于 `github.com/shepardyan/ReasoningPFLLM`，训练框架为 `VeRL`；GRPO 超参：LoRA rank = 32、LoRA $\alpha$ = 64、$\beta$ = 0.001、Learning rate = 1e-5、Optimizer = Adam、Random Seed = 42、$\varepsilon$ = 0.2、Max model length = 16,384 [pdf:p8 Sec. V-A, Table I]。

**表 A：IEEE 39 节点主结果（模型规模与数值 RL 对比）与 Qwen2.5-7B 消融** [pdf:p9 Table III] [pdf:p10 Table V]

| 实验分组 | 模型 / 配置 | 调整成功率 (%) | 备注 |
| :--- | :--- | :--- | :--- |
| 39 节点主对比 | Qwen2.5-14B / 7B / 3B / 1.5B | 83.37 / 74.35 / 67.74 / 54.11 | 同数据集与物理奖励；39 节点在 128K 上下文下达 86.01% [pdf:p10 Sec. V-E] |
| 39 节点数值基线 | SAC-Agent / PPO-Agent | 72.60 / 63.00 | 约 0.6M 参数，无格式奖励 [pdf:p9 Sec. V-D] |
| 7B 消融（Table V） | NoCoT-SFT / NoCoT-SFT+GRPO | 50.10 / 51.70 | 无思维链数据微调及后续 GRPO |
| 7B 消融（Table V） | CoT-SFT / CoT-SFT+GRPO | 58.16 / 74.35 | 完整两阶段推理微调提升最显著 |

**表 B：未见拓扑零样本迁移性能（IEEE 57 节点 321 样本；IEEE 118 节点 253 样本）** [pdf:p10 Sec. V-E, Table IV]

| 基座模型 | 测试系统 | 最大上下文 | 调整成功率 (%) | P95 调整轮数 |
| :--- | :--- | :--- | :--- | :--- |
| Qwen2.5-14B / 7B | IEEE 57-bus | 32K | 91.59 / 77.81 | 6.00 / 9.70 |
| Qwen2.5-14B / 7B | IEEE 118-bus | 32K | 59.68 / 36.76 | 5.00 / 4.00 |
| Qwen2.5-14B / 7B | IEEE 118-bus | 128K (YaRN) | 83.79 / 68.77 | 8.00 / 10.35 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 原文定位（章节 / 图表 / 公式） | 核心内容与何时回查 |
| :--- | :--- | :--- |
| [pdf:p1] | 标题、作者单位、摘要、Sec. I-A–I-B | 核实期刊卷期页码（Vol. 41, No. 6, pp. 4397–4409）、收稿/发表日期、基金与通讯作者信息。 |
| [pdf:p2] | Sec. I-B 续、Sec. I-C 贡献 | 回查 LLM 在电力系统三类演进范式梳理与本文三项核心贡献陈述。 |
| [pdf:p3] | Sec. I-C 续、Sec. II-A–II-B、Eq. (1) | 回查自回归建模、RLVR/GRPO 动机及 Observer/Interpreter 文本交互定位。 |
| [pdf:p4] | Fig. 1、Sec. III-A–III-B、Eq. (2)–(4) | 回查人-机-仿真器交互框图、潮流收敛域 $\mathcal{P}_{\mathcal{A},\epsilon}$ 与解域 $\mathcal{S}_\epsilon$ 严格定义。 |
| [pdf:p5] | Sec. III-B 续、Sec. IV-A–IV-B | 回查灵敏度梯度观测设计、JSON 动作格式及 SFT+GRPO 两阶段总览。 |
| [pdf:p6] | Fig. 2、Sec. IV-B–IV-C、Eq. (5)–(10) | 回查发散采样与轨迹反转示意图、GRPO 目标函数及格式奖励公式。 |
| [pdf:p7] | Fig. 3、Sec. IV-C–IV-E、Eq. (11)–(14) | 核对 GRPO 训练闭环图、潮流失配奖励、归一化越限惩罚（$\alpha=1.0, \beta=5.0$）与 SFT 交叉熵损失。 |
| [pdf:p8] | Algorithm 1–2、Table I、Sec. V-A–V-C | 核查两阶段训练与压缩 CoT 推理伪代码、GRPO 超参表、硬件配置（8×A100）及开源代码仓库地址。 |
| [pdf:p9] | Table II、Fig. 4、Table III、Sec. V-C–V-E | 回查单步 CoT 可解释性案例、118 节点“试错-反思-纠偏”多轮曲线及 39 节点 6 模型主结果表。 |
| [pdf:p10] | Table IV、Fig. 5、Table V、Sec. V-E–V-F | 核查 57/118 节点零样本迁移与 YaRN 128K 对比表、纯 RLVR 思维链坍缩曲线及 7B 消融表。 |
| [pdf:p11] | Sec. V-F 续、Sec. VI-A–VI-C、Eq. (15)、Fig. 6 | 核查训练/推理耗时数据、Token 策略熵公式及 Qwen2.5-1.5B / Qwen3-8B / DeepSeek-Qwen2.5-7B 熵-奖励散点图。 |
| [pdf:p12] | Sec. VI-C 续、Sec. VII 结论、参考文献 [1]–[20] | 回查失败模式分类、`case1354pegase` 50K token 瓶颈、RL 决策标准差刚性数据及前 20 条参考文献。 |
| [pdf:p13] | 参考文献 [21]–[47]、作者简介 | 回查基座模型与算法引用（Qwen2.5/Qwen3/VeRL/YaRN 等）、作者履历及尾页页码 4409。 |
