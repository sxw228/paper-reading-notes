# RepairLLaMA: Efficient Representations and Fine-Tuned Adapters for Program Repair

**作者**：André Silva, Sen Fang, and Martin Monperrus
**出处**：IEEE Transactions on Software Engineering, Vol. 51, No. 8, pp. 2366–2380, August 2025
**年份**：2025
**DOI**：10.1109/TSE.2025.3581062
**Zotero key**：GR9HCSJ6

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：探索面向自动程序修复（APR）的开源代码大模型微调范式，解决既有工作采用朴素整函数代码表示（忽视现实故障定位信号）及全量微调（FFT）在有限修复数据下显存开销大、易过拟合两大问题 [pdf:p1–p2 Sec. I]。
- **目标缺陷边界**：仅针对 Java 语言、附带至少一个失败测试用例、函数内（single-function）功能性缺陷，显式支持函数内多位置/多代码块（multi-location）修复，不假设函数长度 [pdf:p2 Sec. II-B]。
- **区域故障定位与代码表示设计**：放弃不切实际的精确多行故障定位假设，改为以“起止行区间（code region）”编码可疑区域（函数含 $N$ 行时至多 $N(N+1)/2$ 即 $O(N^2)$ 个候选区间） [pdf:p3 Sec. II-D1]、[pdf:p12 Sec. V-B]。系统设计 4 种输入表示（IR1 原始缺陷函数；IR2 缺陷函数+起止注释；IR3 以 `<FILL_ME>` 替换缺陷块的填空掩码；IR4 注释保留原缺陷代码+紧随 `<FILL_ME>`）与 4 种输出表示（OR1 整函数；OR2 仅替换缺陷块的修复片段；OR3 三行上下文 unified diff；OR4 单行上下文 diff），组合成 6 组有效输入/输出对（Table I） [pdf:p3–p5 Sec. II-D, Fig. 2–3, Table I]。
- **LoRA 修复适配器（Repair Adapter）**：遵循开源、大规模代码预训练、支持填空（infilling）三原则，主模型选用 `CodeLlama-7b`（7B 参数，500B 代码 token 预训练，知识截止 2022-09），外部效度另测 `deepseek-coder-6.7b-base`（6.7B） [pdf:p2 Sec. II-C]、[pdf:p6 Sec. III-B]、[pdf:p7 Sec. III-E]。冻结主干权重，仅在每层自注意力 `q_proj` 与 `v_proj` 注入低秩矩阵（$r=8,\ \alpha=16,\ \text{dropout}=0.05$），约 4M 可训练参数（约为 7B 基座的 1/1600，占目标投影矩阵 0.39%），单步非迭代推理，无外部工具反馈循环 [pdf:p2 Sec. I]、[pdf:p5 Sec. II-F]、[pdf:p13 Sec. VI-A]。
- **数据泄漏控制、验证范围与未报告项**：
  - **训练与评测数据**：从 `Megadiff` 提取去重单函数 Java 变更且总长 $<1024$ token，不同表示得 30,000–50,000 训练对 [pdf:p6 Sec. III-B]。评测覆盖 `Defects4J v2`（488 个单函数缺陷，剔除与 Megadiff 函数重叠的 Math-28、Math-44、JacksonDatabind-82）、分布外人工基准 `HumanEval-Java`（162 个）与 2023 年真实提交基准 `GitBug-Java`（90 个，晚于所有被测模型预训练截止期） [pdf:p6 Sec. III-B]、[pdf:p12 Sec. V-D]。
  - **已知局限与未报告项**：仅验证 Java 单函数缺陷，未评估跨函数/跨文件缺陷或其他语言 [pdf:p2 Sec. II-B]、[pdf:p12 Sec. V-D]；RQ3 中 GitBug-Java 的 GPT-3.5 评测于 2024-11-17 改用 `gpt-3.5-turbo-0125`，其余 GPT 实验于 2023-12-01 用 `gpt-3.5-turbo-0613` 与 `gpt-4-0613` [pdf:p7 Sec. III-F]；未报告各模型单次训练墙钟耗时、峰值显存实测值及各类别精确训练对数（仅见附录仓库） [pdf:p6 Sec. III-B]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与统计检验**：LoRA 推理有效权重 $W=W_0+BA$（$B\in\mathbb{R}^{d\times r}, C\in\mathbb{R}^{r\times k}$）；McNemar 检验零假设 $H_0:P(A=1,B=0)=P(A=0,B=1)$（基于 Semantic Match） [pdf:p5 Sec. II-F]、[pdf:p7 Sec. III-D]。
- **训练与推理超参**：LoRA 学习率 `5e-4`（余弦衰减），FFT 学习率 `2e-5`；其余一致：`AdamW`、2 epochs、每卡 batch size 16、max length 1024，运行于 `4×A100 40GB`；推理用 HuggingFace `transformers` 在单卡 `A100 40GB` 上执行 beam search（`beam=10`，每缺陷仅生成 10 个候选补丁） [pdf:p6 Sec. III-B]、[pdf:p7 Sec. III-E]。补丁按四级评估：Plausible（过全部测试）、Exact Match、AST Match（Spoon+GumTree）、Semantic Match（前两作者独立标注+第三作者仲裁） [pdf:p6 Sec. III-C]。

| 实验组（模型 / 表示 / 方法） | Defects4J v2 (488) P / E / A / S | HumanEval-Java (162) P / E / A / S | GitBug-Java (90) P / E / A / S | 出处 |
| :--- | :---: | :---: | :---: | :--- |
| CodeLLaMA-7B IR3×OR2（未微调） | 131 / 52 / 70 / 83 | 107 / 71 / 81 / 103 | 17 / 8 / 9 / 12 | [pdf:p8 Table II] |
| CodeLLaMA-7B IR4×OR2（未微调） | 107 / 50 / 60 / 69 | 95 / 65 / 72 / 91 | 19 / 11 / 12 / 13 | [pdf:p8 Table II] |
| CodeLLaMA-7B LoRA IR1×OR1 / OR3 / OR4 | S: 45 / 24 / 3 | S: 72 / 37 / 4 | S: 4 / 1 / 1 | [pdf:p8 Table II] |
| CodeLLaMA-7B LoRA IR2×OR2 | **198** / 121 / 122 / 139 | **118** / 69 / 77 / 108 | 23 / **16** / **17** / 19 | [pdf:p8 Table II] |
| CodeLLaMA-7B LoRA IR3×OR2 | 153 / 83 / 86 / 102 | 103 / 63 / 68 / 99 | 21 / 12 / 12 / 13 | [pdf:p8 Table II] |
| **RepairLLaMA (CodeLLaMA-7B LoRA IR4×OR2)** | 195 / **124** / **125** / **144** | **118** / **75** / **82** / **109** | **25** / 15 / 16 / **20** | [pdf:p8 Table II] |
| CodeLLaMA-7B FFT (IR4×OR2) | 146 / 66 / 84 / 98 | 109 / 74 / 83 / 100 | 21 / 11 / 11 / 13 | [pdf:p10 Table III] |
| DeepSeek-Coder-6.7B Base / FFT / LoRA | S: 104 / **138** / 128 | S: 110 / 119 / **124** | S: 13 / **19** / 13 | [pdf:p10 Table III] |
| GPT-3.5 / GPT-4（零样本 IR4×OR2 提示） | S: 45 / 72 | S: 97 / **116** | S: 8 / 10 | [pdf:p11 Table IV] |

（注：P=Plausible，E=Exact Match，A=AST Match，S=Semantic Match。）

- **关键控制变量与文献对照结论**：
  - **RQ1 表示消融**：IR4×OR2 显著优于未微调基线及其他表示（$p\le 1.27\times 10^{-4}$），与 IR2×OR2 差异不显著（$p\approx 0.545$）；RepairLLaMA 正确修复 51 个多位置缺陷 [pdf:p8–p9 Sec. IV-A]。
  - **RQ2 LoRA vs FFT**：在 `codellama-7b` 上 LoRA 显著胜过 FFT（$p\le 1.29\times 10^{-3}$，Defects4J S: 144 vs 98）；在 `deepseek-coder-6.7b` 上二者均显著优于基座（FFT $p\approx 2.72\times 10^{-5}$，LoRA $p\approx 4.21\times 10^{-4}$），但 FFT 在 Defects4J/GitBug-Java 更高而 LoRA 在 HumanEval-Java 更高，表明 PEFT 相对 FFT 的优势依赖基座与基准 [pdf:p10 Sec. IV-B, Table III]。相较 RAP-Gen（CodeT5 全量微调，100 补丁+完美行级 FL，Defects4J 125 个）与 Jiang et al. Incoder-6B（69/70），RepairLLaMA 仅用 10 补丁即达 144/109 [pdf:p10 Sec. IV-B]。
  - **RQ3 对比 ChatGPT**：RepairLLaMA 在 Defects4J（144 vs 72）与 GitBug-Java（20 vs 10）显著优于 GPT-3.5/GPT-4（$p\le 4.10\times 10^{-8}$），仅 HumanEval-Java 语义匹配低于 GPT-4（109 vs 116，Exact/AST 仍更高） [pdf:p11 Sec. IV-C, Table IV]。
  - **区域枚举规模**：三基准缺陷函数候选区域数的 75 分位数约为 GitBug-Java 8,485、Defects4J 861、HumanEval-Java 91 [pdf:p12 Sec. V-B]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位 | 核心内容 | 何时回查 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 标题、Abstract、Sec. I | 卷期页码（Vol. 51, No. 8, p. 2366）、DOI、作者单位与研究动机 | 核对元信息与引言 |
| [pdf:p2] | Sec. I–II-C | 贡献清单、开源仓库、目标缺陷边界与初始模型选择三原则 | 查任务范围与基座筛选 |
| [pdf:p3] | Fig. 1、Sec. II-D1–D2 | RepairLLaMA 三阶段总览图；区域故障定位与 IR1–IR3 定义 | 核对框架图与输入表示 |
| [pdf:p4] | Fig. 2–3、Sec. II-D2–D3 | Chart-5 多位置缺陷的 IR1–IR4 与 OR1–OR4 代码样例对照图 | 核对 IR/OR 具体格式 |
| [pdf:p5] | Table I、Sec. II-D4–G | 6 组 IR×OR 属性对照表；LoRA 权重分解公式与 0.39% 计算脚注 | 核对表示组合与 LoRA 细节 |
| [pdf:p6] | Sec. III-A–C | RQ1–RQ3；CodeLlama-7b、Megadiff、三基准、LoRA 超参、四级评估 | 核对训练/推理配置与基准 |
| [pdf:p7] | Fig. 4、Sec. III-D–F、Sec. IV-A | GPT 零样本提示框；McNemar 检验、RQ2 FFT 基线与 RQ3 API 日期 | 核对提示模板与实验控制 |
| [pdf:p8] | Table II、Sec. IV-A | RQ1 八组表示×三基准×四指标主结果表；灾难性遗忘分析 | 核对 RQ1 全部精确数值 |
| [pdf:p9] | Fig. 5–6、Sec. IV-A–B | Math-86 与 STRONGEST_EXTENSION 多位置精确补丁样例；RQ1 总结 | 查多位置修复案例与 p 值 |
| [pdf:p10] | Table III、Sec. IV-B | RQ2 CodeLLaMA-7B 与 DeepSeek-Coder-6.7B 的 Base/FFT/LoRA 对比表；对照 Jiang/RAP-Gen | 核对 PEFT vs FFT 跨基座结果 |
| [pdf:p11] | Table IV、Sec. IV-C、Sec. V-A | RQ3 对比 GPT-3.5/GPT-4 完整表；10 补丁采样预算讨论 | 核对 RQ3 数值与采样开销 |
| [pdf:p12] | Sec. V-B–D、Sec. VI-A | 区域枚举 $O(N^2)$ 与 75 分位数；微调 vs 提示；Megadiff 重叠剔除 | 核对数据泄漏与有效威胁 |
| [pdf:p13] | Sec. VI-A–C、Sec. VII | 与 APR/PEFT 相关工作差异定位及结论 | 查相关工作边界与定位 |
| [pdf:p14] | Acknowledgment、Refs [1]–[50] | Berzelius 算力致谢与前 50 篇参考文献 | 查算力来源与核心引文 |
| [pdf:p15] | Refs [51]–[70]、作者简介 | 其余 20 篇参考文献（至 p. 2380）与三位作者履历 | 核对终页页码与引文 |
