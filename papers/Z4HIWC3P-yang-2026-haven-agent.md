# HaVen-Agent: Enhancing Hallucination-Mitigated Verilog Code Generation Aligned with HDL Engineers through Code Repair and Multi-Agent Orchestration

**作者**：Yiyao Yang, Fu Teng, Pengju Liu, Mengnan Qi, Cheng Zou, Shuo Yang, Ruitong An, Chen Nie, Xuhong Zhang, Zhezhi He
**出处**：ACM Transactions on Design Automation of Electronic Systems (ACM Trans. Des. Autom. Electron. Syst., Just Accepted; ACM 1557-7309/2026/10-ART，卷期与文章号未分配)
**年份**：2026
**DOI**：10.1145/3856825
**Zotero key**：Z4HIWC3P

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文为 DATE 2025 论文 HaVen 的期刊扩展，面向 LLM 生成 Verilog RTL 时的格式失配与幻觉，将单次生成框架 HaVen 扩展为推理修复模型 **HaVen-R** 与多智能体系统 **HaVen-Agent**（开源 `https://github.com/Intelligent-Computing-Research-Group/HaVen`）[pdf:p1–p3 Sec. 1]、[pdf:p7 Table 4]。原 HaVen 未经修复训练，在 36 例修复诊断集仅 8.3% pass@1，低于基座 Qwen3-8B (16.7%) [pdf:p5 Sec. 2.4]、[pdf:p21 Table 8]。

**幻觉分类**：按认知阶段分为符号幻觉（状态图/波形图/真值表误读）、知识幻觉（设计惯例/语法/属性误用）与逻辑幻觉（逻辑式/边界条件/指令逻辑错误）[pdf:p3 Table 2]、[pdf:p7–p8 Sec. 3]。

**方法与角色模型**：
1. **HaVen**：推理用 **SI-CoT**（解析器转译真值表/波形图，CoT 模型译状态图并补模块头）[pdf:p8 Fig. 1]、[pdf:p9–p10 Sec. 4.2]。训练从 GitHub ~550k 样本经 `GPT-3.5` 标注过滤得 43k vanilla、`slang` 匹配+范例改写得 14k **K-dataset**、脚本模板+`GPT-3.5`（±10 词）演化得 5k **L-dataset**（共 62k）；基座为 `CodeLlama-7b-Instruct` (7B)、`Deepseek-Coder-6.7b-Instruct` (6.7B)、`CodeQwen1.5-7B-Chat` (7B) [pdf:p10–p12 Sec. 4.3–4.4]、[pdf:p17 Sec. 5.1]。
2. **HaVen-R**：编译过滤后用 `GPT-4o` 复杂度打分（1–10，保留 >6）并生成指令与测试平台，经仿真交叉验证得 4k 三元组（351 例人工/黄金复核：语法 98.6%、覆盖 91.2%、精确率 94.3%、假阳性 5.7%、黄金一致 96.8%）[pdf:p14–p15 Sec. 4.6.1]。`HaVen-CodeQwen` 每题采样 $n=10$：通过者去重得 1k **RFT Dataset**；失败者由离线教师 `OpenAI o3-mini`（`reasoning_effort` 由 `medium` 升 `high`，上限 3 轮）生成三阶段 CoT 修复轨迹（定位→诊断→修复与理由），仅留复验通过者构成 **Reasoning Dataset** [pdf:p15–p17 Sec. 4.6.2]。合并数据微调 `Qwen3-8B` (8B) 与 `Qwen3-14B` (14B) 得 HaVen-R，推理采用选择性 **CoT-Retry**（失败才触发修复，不调商业推理模型）[pdf:p16–p18 Sec. 4.6.2]。
3. **HaVen-Agent**：**Planner (`GPT-4o`)** 统筹分解、**Coder (`HaVen-R` 8B/14B)** 生成/修复、**Verifier (`Icarus Verilog 12.0`+`vvp`)** 编译仿真，闭环上限 3 轮 [pdf:p12–p13 Sec. 4.5]。

**边界与未报告项**：Planner 为闭源托管 `GPT-4o`，系统非全本地私有；作者称接口可换本地 Qwen 但**未评测替换** [pdf:p12 Sec. 4.5.1]、[pdf:p28 Sec. 6]。Verifier **不读 VCD 波形**；自动测试平台仅用于训练过滤，评测一律用参考测试平台 [pdf:p17–p18 Sec. 5.1]。去污染（SHA-256 + 5-token MinHash/LSH）测得精确匹配 0.2%、近重复 1.1%、移除 0.6%，未排除低词法相似度语义等价 [pdf:p18 Sec. 5.1]、[pdf:p28 Sec. 6]。未报告 Reasoning Dataset 条数、PPA 综合商业工具名与工艺库、本地硬件美元成本；CVDP 123 道理解题与大型工业 IP 未纳入 [pdf:p17 Sec. 5.1]、[pdf:p23 Table 11]、[pdf:p28–p29 Sec. 6]。

## 2. 关键公式、实验配置与核心量化表

**公式与设置**：无偏 $\text{pass@}k:=\mathbb{E}[1-\binom{n-c}{k}/\binom{n}{k}]$（VE v1/RTLLM v1.1：$n=10,k\in\{1,5\}$，$T\in\{0.2,0.5,0.8\}$ 配置级择优）[pdf:p18 Eq. (1)]、[pdf:p29 Sec. 6]。VE-M CoT-Retry 期望 Coder Token $\mathbb{E}[T]=(\bar{T}_{\text{gen,in}}+\bar{T}_{\text{gen,out}})+\frac{36}{143}(\bar{T}_{\text{rep,in}}+\bar{T}_{\text{rep,out}})\approx 648$ tok/题（+64%），15 次成功摊销 $\approx 2414$ tok/次（~1500 入 + ~914 出）[pdf:p21–p22 Sec. 5.3]。训练：2×A100-80GB、3 epochs、AdamW+cosine、lr $5\times10^{-5}$、batch 256；Icarus 12.0 SV-2012；CVDP 660 题（$n=5,T=0.2,\text{top-}p=0.7$）[pdf:p17 Sec. 5.1]、[pdf:p19 Sec. 5.1]、[pdf:p27 Sec. 5.8]。

**表 A：主基准对比（VerilogEval v1 & RTLLM v1.1，%）**[pdf:p19 Table 7]、[pdf:p27 Table 19]

| 模型 (参数) | VE-M p@1/p@5 | VE-H p@1/p@5 | RTLLM Syn p@1/p@5 | RTLLM Func p@1/p@5 |
| --- | --- | --- | --- | --- |
| GPT-4 / Qwen3-14B | 60.0/70.6；62.8/72.9 | 43.5/55.8；36.8/44.7 | n/a/98.0；84.9/95.8 | n/a/65.5；31.5/47.8 |
| CraftRTL-Starcoder2 (15B) | 81.9 / 86.9 | 68.0 / 72.4 | 79.8 / 93.9 | 49.0 / 65.8 |
| HaVen-DeepSeek / CodeQwen | 78.8/84.5；77.3/81.2 | 57.3/64.2；61.1/64.8 | 88.9/92.8；87.6/92.8 | 51.9/66.0；50.1/62.2 |
| HaVen-R 8B / 14B | 79.2/84.7；81.4/88.2 | 68.8/73.2；70.1/76.0 | n/a/97.4；n/a/98.6 | 68.1/70.9；71.1/75.3 |
| HaVen-Agent-Qwen3-8B | 82.2 / 88.9 | 71.5 / 77.0 | 94.9 / 100.0 | 72.3 / 78.1 |
| HaVen-Agent-Qwen3-14B | 84.5 / 90.8 | 72.7 / 78.2 | 96.1 / 100.0 | 76.8 / 82.0 |

**表 B：修复、消融、CVDP 与成本延迟** [pdf:p21–p28 Sec. 5.3–5.8]

| 维度 | 核心量化结果 | 定位 |
| --- | --- | --- |
| 36 例 VE-M 修复 | HaVen-Agent 66.7%（组合 73.3%/时序 77.8%/FSM 50.0%）；GPT-4o+CoT 44.4%；GPT-4o 33.3%；Qwen3-8B 16.7%；HaVen 8.3% | [pdf:p21 Table 8]、[pdf:p27 Table 18] |
| 400 例跨源修复 | HaVen-Agent 57.3% (229/400)（HaVen 64.0%/Qwen3-8B 58.0%/DeepSeek 55.0%/GPT-4o 52.0%）；GPT-4o+CoT 43.0%；GPT-4o 34.0%；Qwen3-8B 19.0% | [pdf:p21 Table 9] |
| 44 例符号模态 | HaVen-CodeQwen 47.7%（真值表 60.0%/波形 30.8%/状态图 52.4%）vs DeepSeek-V2 34.1%、GPT-4 22.7%；SI-CoT 提商业模型 +9.1~11.4 pct | [pdf:p23 Table 12]、[pdf:p25 Table 15] |
| 反馈粒度 (8B) | Binary vs Trace：VE-M p@1 82.2/81.8；VE-H p@5 75.6/77.0；VE-H p@1 (71.5) 与 RTLLM-Func p@5 (78.1) 持平 | [pdf:p24 Table 13] |
| 编排消融 (14B) | One-shot (81.4/70.1)→+Ver 1/3 次 (82.5/71.0；83.3/71.8)→Plan 无反馈 (82.2/70.9)→Full (84.5/72.7)（VE-M/VE-H p@1） | [pdf:p26 Table 16] |
| 轮次预算 (14B) | 0/1/2/3/5 轮：VE-M 81.4/82.9/84.0/84.5/85.0；RTLLM-Func 71.1/73.8/75.6/76.8/77.6 | [pdf:p26 Table 17] |
| CVDP (660 题) | Agentic 总 30.0% (166：RTL 31.0%/89、TB/断言 27.0%/66、调试 38.0%/11)；Non-Agentic HaVen-R 24.0% (494) | [pdf:p28 Table 20] |
| 成本与延迟 | GPT-4o Planner $0.004581/题（$2.50/$10.00 per 1M，0.52 修复次/题）；Icarus 0.9 s；HaVen-R 4.5/13.6 s（28 tok/s）；端到端均 15.0 s、p50 7.5 s、p95 47.0 s；PPA 综合 30.0 s（闭环外） | [pdf:p23 Table 11] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位 | 回查要点 |
| --- | --- | --- |
| [pdf:p1] | 首页元信息/摘要 | 10 作者单位、ACM 1557-7309/2026/10-ART、Just Accepted 水印 |
| [pdf:p2] | Sec. 1, Table 1 | 开源仓库 URL、LLM 与 HDL 工程师格式对比 |
| [pdf:p3] | Table 2, Sec. 1 | 三类九小类 Verilog 幻觉分类与红字错例 |
| [pdf:p4] | Sec. 2.1–2.2 | VeriGen/RTLCoder/CraftRTL/VeriCoder/CodeV-R1/VeriReason |
| [pdf:p5] | Sec. 2.2–2.4 | CVDP 范围、AutoChip/VerilogCoder/REvolution、修复动机 |
| [pdf:p6] | Table 3, Sec. 2.4 | 跨论文协议感知对比表与不可直接排名声明 |
| [pdf:p7] | Table 4, Sec. 3 | DATE 2025 与 TODAES 四维差异、符号/知识幻觉定义 |
| [pdf:p8] | Sec. 3–4, Fig. 1 | 逻辑幻觉定义、HaVen/HaVen-R 两阶段训练与推理总览图 |
| [pdf:p9] | Sec. 4.1–4.2 | SI-CoT 流程与 CoT/CodeGen 共用基座说明 |
| [pdf:p10] | Table 5, Sec. 4.3 | SI-CoT 三模态转译例、GPT-3.5 标注理由 |
| [pdf:p11] | Fig. 2, Sec. 4.3–4.4 | K/L-dataset 生成流程图、slang 匹配与范例改写 |
| [pdf:p12] | Sec. 4.4–4.5.1 | 43k/14k/5k 规模、Planner/Coder/Verifier 职责边界 |
| [pdf:p13] | Fig. 3, Sec. 4.5.2, 4.6 | HaVen-Agent 四步闭环流程图、3 轮上限 |
| [pdf:p14] | Fig. 4, Sec. 4.6.1 | RFT/Reasoning 数据框图、GPT-4o 复杂度 >6 筛选 |
| [pdf:p15] | Table 6, Sec. 4.6.2 | 351 例测试平台质量复核表、1k RFT 采样 |
| [pdf:p16] | Sec. 4.6.2 续 | o3-mini 离线教师强度升级、三阶段 CoT 修复步骤 |
| [pdf:p17] | Sec. 5.1 | 训练超参、Qwen3-8B/14B、Icarus 12.0、不读 VCD 理由 |
| [pdf:p18] | Sec. 5.1, Eq. (1) | 去污染统计、CoT-Retry 策略、无偏 pass@k 公式 |
| [pdf:p19] | Table 7, Sec. 5.1–5.2 | VE v1/RTLLM v1.1 主表全量基线、CVDP 解码参数 |
| [pdf:p20] | Sec. 5.2 续 | 相对 OriGen/AutoVCoder/CraftRTL 的差值分析 |
| [pdf:p21] | Sec. 5.3, Tables 8–9 | 36 例分类修复表、400 例四源跨生成器修复表 |
| [pdf:p22] | Sec. 5.3–5.4, Table 10 | 期望 Token 与摊销公式、Table 10、延迟右偏说明 |
| [pdf:p23] | Tables 11–12, Sec. 5.5 | 端到端成本延迟表、44 例符号模态对比表 |
| [pdf:p24] | Table 13, Sec. 5.6, Fig. 5 | 二值/Trace 反馈表、HaVen 与 KL 比例消融图 |
| [pdf:p25] | Tables 14–15, Sec. 5.6 | HaVen-R (RFT+RD) 消融表、商业模型 SI-CoT 表 |
| [pdf:p26] | Sec. 5.7, Tables 16–17 | Planner/Verifier/Retry 消融表、0/1/2/3/5 轮次表 |
| [pdf:p27] | Tables 18–19, Sec. 5.8 | 36 例商业推理对比表、8B/14B 扩展表、CVDP 说明 |
| [pdf:p28] | Table 20, Sec. 6 | CVDP 660 题表、闭源 Planner/偏差/工具局限 |
| [pdf:p29] | Sec. 6–7 | 温度配置择优、基准边界、结论 |
| [pdf:p30–p32] | References [1]–[51] | 参考文献条目与收稿/修订/录用日期（p32 末） |
