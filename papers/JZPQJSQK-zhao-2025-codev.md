# CodeV: Empowering LLMs with HDL Generation through Multi-Level Summarization

**作者**：Yang Zhao, Di Huang, Chongxiao Li, Pengwei Jin, Muxin Song, Yinan Xu, Ziyuan Nan, Mingju Gao, Tianyun Ma, Lei Qi, Yansong Pan, Zhenxing Zhang, Rui Zhang, Xishan Zhang, Zidong Du, Qi Guo, Xing Hu
**出处**：arXiv:2407.10424v5 [cs.PL]（2025-05-11 作者版预印本；源 PDF 首页与页眉未印载 IEEE TCAD 卷期页码）
**年份**：2025
**DOI**：10.1109/TCAD.2025.3604320
**Zotero key**：JZPQJSQK

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高质量 HDL 描述-代码配对数据稀缺（The Stack v2 中 Verilog 仅 1.91M、Scala 10.1M，远低于 Python 的 80.6M）[pdf:p1 Sec. I]。现有合成方案先由 LLM 生成指令再生成代码，但 GPT 在 HDL 生成上准确率低，易产生非法组合环路或错误电路；且现有微调模型多局限于 Verilog 与 Chat 任务，缺乏 Chisel 与代码补全（FIM）能力 [pdf:p1–p2 Sec. I, Fig. 2]。
- **核心观察与方法机制**：
  1. **三项前提观察**：真实开源 HDL 代码质量高于 LLM 生成代码；GPT-3.5 总结 Verilog 的人工评估 pass@1 为 64.7%，高于其生成 Verilog 的 33.5% [pdf:p2 Sec. I, Table I]；低资源多语言场景下显式语言标签可同时提升各语言表现 [pdf:p2 Sec. I]、[pdf:p11 Table XI]。
  2. **真实代码采集与清洗**：从 GitHub 抓取超 1.5M Verilog 与 24K Chisel 模块（1,651 个 Chisel 仓库），剔除含 `include`/`import` 外部依赖及超 4096 字符的 Verilog 文件，正则删除与实现无关的注释；用 datasketch 128 维 MinHash 与 Jaccard 阈值 0.8 去重，并用 Icarus Verilog 编译过滤语法错误，得 165.3K Verilog 与 18.7K Chisel 模块 [pdf:p2 Sec. I]、[pdf:p4–p5 Sec. III-A]、[pdf:p6 Table II]。
  3. **多级摘要（MLS）数据合成与去污染**：用 5-shot 示例（ringer、dff16e、count1to10、lfsr5、gatesv100）引导 GPT-3.5 先生成细粒度代码描述（Description）再抽象高层设计需求（Problem）[pdf:p4–p5 Sec. III-B, Fig. 3–4]；按 Eq. (1) 计算训练代码与各基准的 ROUGE-L（$\beta=1.0$），移除得分 $>0.5$ 的样本以防泄漏 [pdf:p5–p6 Sec. III-C, Fig. 5]。
  4. **Chat-FIM-Tag 混合监督微调**：构建 165k-Verilog（FIM 率 0%）与 184k-Verilog-Chisel（165.3K Verilog + 18.7K Chisel，FIM 率 33.3%）两套训练集 [pdf:p6 Table II]。FIM 采用 PSM（Prefix-Suffix-Middle）格式 `<PRE>{prefix}<SUF>{suffix}<MID>{middle}<EOT>`，行级与字符级划分比例 2:1，保留全部三段损失；任务前加 `<verilog>` 或 `<chisel>` 标签与代码块围栏 [pdf:p6 Sec. III-D, Fig. 6]。
  5. **扩展评测基准**：新增 ChiselTutorial（17 题）与 ChiselEval（由 VerilogEval-Human 156 题改写），并将 VerilogEval、RTLLM 与 ChiselEval 改造为单行、多行、随机跨度三类均衡的 FIM 基准（分别 429+468、87、468 题，保留模块头）[pdf:p6–p7 Sec. IV]。
- **精确边界与未报告项**：
  - **对比范围**：因 OriGen、AutoVCoder、HAVEN 使用 Self-Reflection、RAG 或 CoT 提示增强，本文未将其纳入 Table III 对比 [pdf:p9 Sec. V-A]；RTLCoder 等已有基线成绩引自原论文，GPT-3.5-turbo-0125 及四个开源基座由作者评测 [pdf:p8–p9 Table III, Sec. V-B]。
  - **评测不对称项**：FIM 评测中基座模型输出经去冗余模块与特殊 token 截断等后处理，CodeV-All 仅去除句首多余空格 [pdf:p11 Sec. V-C]；MLS 消融因预算限制仅在 10K Verilog 子集进行，Tag 消融在 20K 混合子集进行 [pdf:p11 Sec. V-D]。
  - **未报告项**：未报告去污染具体剔除条数、Chisel 侧编译器过滤细节、总训练时长与 API 合成费用，且未涉及模型量化或端侧部署延迟 [pdf:p5–p8 Sec. III, V-A]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与指标**：
  - 去污染相似度（Eq. 1）：$\text{ROUGE-L}(C_{\text{train}}^i)=\max_j\frac{(1+\beta^2)\text{LCS}(C_{\text{train}}^i,C_{\text{test}}^j)}{\text{len}(C_{\text{train}}^i)+\beta^2\text{len}(C_{\text{test}}^j)}$，$\beta=1.0$，阈值 $0.5$ [pdf:p5–p6 Sec. III-C]。
  - 微调负对数似然损失（Eq. 2）：$\mathcal{L}=-\frac{1}{|D|}\sum_{i=1}^{|D|}\frac{1}{n}\sum_{t=1}^{n}\log p_\theta(x_t^i\mid x_{<t}^i)$ [pdf:p6 Sec. III-D]。
  - 无偏 pass@k（Eq. 3，原文排印将分子写作 $1-\binom{n-c}{k}$）：$\text{pass@}k=\mathbb{E}[1-\binom{n-c}{k}/\binom{n}{k}]$，VerilogEval、Chisel 及 FIM（除 RTLLM-FIM）均取 $n=20$；RTLLM v1.1 与 RTLLM-FIM 默认 5 次采样报成功率，另在 Table XII 补测 $n=20$ [pdf:p8 Sec. V-A]、[pdf:p11 Sec. V-E]。
- **实验配置**：基座为 CodeLlama-7b-Instruct（CL）、DeepSeek-Coder-6.7b-Instruct（DS）、CodeQwen1.5-7B-Chat（CQ）与 Qwen2.5-Coder-7B（QC）；4×NVIDIA A100-80GB SMX、PyTorch DDP 全参微调 3 epochs，Adafactor 优化器，线性调度初始学习率 $5\text{e-}5$、15 warmup 步，全局 batch 256，最大长度 2048 [pdf:p7–p8 Sec. V-A]。Verilog Chat 测温度 $\{0.2,0.5,0.8\}$ 取最佳；Chisel 与 FIM 固定温度 $0.2$ [pdf:p8 Sec. V-A]。
- **Verilog 主对比结果（Table III，单位 %）**[pdf:p8 Table III]：

| 模型（开源性） | VE-Machine (p@1 / 5 / 10) | VE-Human (p@1 / 5 / 10) | RTLLM v1.1 Syntax / Func |
| :--- | :---: | :---: | :---: |
| GPT-3.5 / GPT-4 (×) | 46.7/69.1/74.1 \| 60.0/70.6/73.5 | 26.7/45.8/51.7 \| 43.5/55.8/58.9 | 89.7/37.9 \| 100.0/65.5 |
| RTLCoder-DS (✓) | 61.2 / 76.5 / 81.8 | 41.6 / 50.1 / 53.4 | 93.1 / 48.3 |
| BetterV-CQ (×) | 68.1 / 79.4 / 84.5 | 46.1 / 53.7 / 58.2 | - / - |
| CraftRTL-DS (×) | 77.8 / 85.5 / 88.1 | 65.4 / 70.0 / 72.1 | 84.3 / 58.8 |
| Qwen2.5-Coder (✓) | 66.2 / 79.2 / 83.9 | 34.6 / 45.6 / 51.0 | 89.6 / 41.4 |
| CodeV-Verilog-CL (✓) | 78.1 / 86.0 / 88.5 | 45.2 / 59.5 / 63.8 | 93.1 / 62.1 |
| CodeV-Verilog-QC (✓) | 80.1 / 87.9 / 90.5 | 59.2 / 65.8 / 69.1 | 96.6 / 51.7 |
| CodeV-All-CQ (✓) | 79.9 / 88.3 / 91.1 | 54.1 / 65.1 / 68.6 | 93.1 / 58.6 |
| CodeV-All-QC (✓) | 81.9 / 89.9 / 92.0 | 56.6 / 67.9 / 71.4 | 96.6 / 55.2 |

- **同规模、多语言、FIM 与消融核心数值**：
  - **27K 同规模对比（Table IV）**：CodeV-Verilog-DS-27K 在 VE-Machine p@1/5/10 达 72.3 / 82.2 / 85.6，高于 RTLCoder-DeepSeek（61.2 / 76.5 / 81.8）与 Direct 版（59.8 / 73.6 / 77.2）；VE-Human p@1 为 39.1、p@5/10 为 53.4 / 58.3 [pdf:p9 Table IV]。
  - **Chisel Chat（Table V, IX）**：CodeV-Verilog-QC 在 Chisel 上为 0；CodeV-All-QC 在 ChiselTutorial 达 74.7 / 86.6 / 88.1、ChiselEval 达 34.4 / 47.3 / 51.0（p@5/10 超过 GPT-4 的 46.5 / 49.7），CodeV-All-CQ 在 ChiselTutorial p@1 达 78.8 [pdf:p9 Table V]、[pdf:p10 Table IX]。
  - **FIM 补全（Table VI–VIII）**：较基座模型平均提升 VE-FIM-Machine 17.0%、VE-FIM-Human 13.7%、RTLLM-FIM 语法 5.7% 与功能 9.5%、ChiselEval-FIM 8.3% [pdf:p10–p11 Table VI–VIII, Sec. V-C]。
  - **消融与鲁棒性（Table X–XII）**：10K 子集 MLS（temp=0.2）将 CodeV-Verilog-CL 的 VE-Machine/Human p@1 从 59.0 / 28.3 提至 63.0 / 31.7 [pdf:p10 Table X]；20K 混合集加 Tag 将 CodeV-All-QC-20K 在四项基准 p@1 分别由 70.0 / 29.2 / 67.2 / 42.9 提至 78.8 / 30.5 / 69.9 / 46.3 [pdf:p11 Table XI]；RTLLM $n=20$ 时 CodeV-Verilog-QC 语法 p@1/5/10 为 91.0 / 96.4 / 96.5，CodeV-Verilog-DS 功能 p@1 达 43.9，CQ 功能 p@10 达 63.4 [pdf:p11 Table XII]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与图/表/公式定位 | 何时值得回查 |
| :---: | :--- | :--- |
| p1 | 题名、作者单位、Abstract、Sec. I | 核实左侧 arXiv:2407.10424v5（11 May 2025）印载与 The Stack v2 数据量 [pdf:p1] |
| p2 | Fig. 1–2、Table I、Sec. I 续 | 回查 CodeV 全流程总框图（Fig. 1）、RTLCoder 非法环路反例（Fig. 2）与 Table I [pdf:p2] |
| p3 | Sec. I 贡献、Sec. II-A | 查五项贡献陈述与现有 HDL-LLM（RTLCoder/BetterV/CraftRTL 等）综述 [pdf:p3] |
| p4 | Fig. 3、Sec. II-B、Sec. III-A | 回查 MLS 与无 MLS 摘要对比实例（Fig. 3）及 Verilog 抓取清洗规则 [pdf:p4] |
| p5 | Fig. 4–5、Sec. III-A–C、Eq. (1) | 核对 5-shot 提示词（Fig. 4）、ROUGE-L 分布（Fig. 5）与去污染公式 Eq. (1)[pdf:p5] |
| p6 | Fig. 6–7、Table II、Sec. III-D、Eq. (2)、Sec. IV | 核对 Chat/FIM/Tag 训练格式（Fig. 6）、数据集构成（Table II）与损失 Eq. (2)[pdf:p6] |
| p7 | Sec. IV-A–B、Fig. 8、Sec. V-A | 查 ChiselTutorial/ChiselEval 与 FIM 基准构造细节及 FIM 提示示例（Fig. 8）[pdf:p7] |
| p8 | Table III、Sec. V-A、Eq. (3) | 核对 Verilog 主对比完整成绩表（Table III）、A100 训练超参与 Eq. (3)[pdf:p8] |
| p9 | Table IV–V、Sec. V-A–C | 核对 27K 同规模对比（Table IV）与 Chisel Chat 完整成绩（Table V）[pdf:p9] |
| p10 | Table VI–X、Sec. V-C | 核对三套 FIM 表（注：Table VIII 题注误印 Chisel，表头为 RTLLM-FIM）与 MLS 消融 [pdf:p10] |
| p11 | Table XI–XII、Fig. 9、Sec. V-C–E | 核对 Tag 消融（Table XI）、RTLLM $n=20$ 表（Table XII）与数据规模缩放曲线 [pdf:p11] |
| p12 | Fig. 10、Sec. V-E、Sec. VI、Refs [1]–[30] | 回查采样温度影响曲线（Fig. 10）、结论及前 30 条参考文献 [pdf:p12] |
| p13 | Refs [31]–[49] | 查 Icarus Verilog、datasketch、FIM、基座模型等后半参考文献 [pdf:p13] |
