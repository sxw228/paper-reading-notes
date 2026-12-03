# RTLCoder: Fully Open-Source and Efficient LLM-Assisted RTL Code Generation Technique

**作者**：Shang Liu, Wenji Fang, Yao Lu, Jing Wang, Qijun Zhang, Hongce Zhang, and Zhiyao Xie
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, Vol. 44, No. 4, pp. 1448–1461, April 2025（在线发表 2024-10-17）
**年份**：2025
**DOI**：10.1109/TCAD.2024.3483089
**Zotero key**：3PGU2V7G

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：自然语言指令自动生成 RTL（Verilog）代码的高精度方案依赖闭源商业 LLM 或闭源微调模型，存在科研受限与 IP 隐私风险；已有开源数据集与模型精度均低于 GPT-3.5 [pdf:p1–p2 Sec. I, Table I]。
- **方法机制**：
  1. **三阶段自动化数据合成（RTLCoder-27K）**：仅数据合成阶段使用 GPT-3.5 [pdf:p3 Sec. II, Fig. 1]。阶段 1（❶）以树状提示 $P_{\text{key}}$ 生成约 350 个数字 IC 关键词池 $\mathcal{L}_{\text{key}}$ [pdf:p3 Sec. II-A]。阶段 2（❷–❺）双路径生成初始指令：从 $\mathcal{L}_{\text{key}}$ 采样 1–2 关键词经 $P_{\text{ext}}^{\text{key}}$ 扩展约 5K 高层指令（❷），并将文献 [14] 源码片段 $\mathcal{L}_{\text{code}}$ 经 $P_{\text{ext}}^{\text{code}}$ 转为细粒度行为指令（❸）；再以单电路变异 $P_{\text{mut}}^s$ 与双电路串/并联组合 $P_{\text{mut}}^c$ 迭代扩增并附推理步骤（❹），经无效词与相似度规则过滤（❺）得超 50K 指令池 $\mathcal{L}_{\text{ins}}$ [pdf:p3–p6 Sec. II-B]。阶段 3（❻–❼）每条指令生成至少 5 份代码并经自动语法检查筛选，得超 27,000 条指令-代码对 [pdf:p6 Sec. II-C–D]。
  2. **质量评分反馈微调**：为缓解 MLE 曝光偏差与无意义重复，由初始预训练模型用 Beam search 生成 3 份候选并与参考代码合并为 $K$ 个候选，用 Pyverilog 语法检查评分（参考代码与通过者得 1 分，未通过者取与参考代码的 Rouge-L 相似度），结合长度归一化对数概率 softmax 构造对比损失并与 MLE 损失相加 [pdf:p7–p10 Sec. III-A–B, Sec. IV-C]。
  3. **梯度切分与 4-bit 量化**：按单卡批大小 $J$ 将 $K$ 个候选分 $Q$ 组，两次前向并按链式法则累计梯度，将显存复杂度由 $O(K)$ 降至 $O(1)$，使 7B 模型可在 4×RTX 4090（24 GB）训练 [pdf:p9–p10 Sec. III-C, Algorithm 1, Sec. IV-C]；再用 GPTQ [36] 量化为 4-bit（4 GB 显存）以支持笔记本本地部署 [pdf:p1 Abstract]、[pdf:p10 Sec. IV-C]。
- **精确边界与未报告项**：
  - **验证范围**：仅实测 VerilogEval（Machine 143 题、Human 156 题）、RTLLM V1.1（29 题）及 HumanEval+/BigCode 跨语言遗忘；未在 VHDL/Chisel 上实测 [pdf:p1 Footnote 1]、[pdf:p9–p13 Sec. IV]。
  - **数据与评测边界**：数据集仅过语法检查、不保证功能正确；训练前去污染剔除与基准 Rouge-L $>0.5$ 的约 100 条样本 [pdf:p6–p7 Sec. II-C–D]、[pdf:p10 Sec. IV-B]；闭源基线 VerilogEval/ChipNeMo/BetterV 未测 RTLLM，其 VerilogEval 成绩引自原论文 [pdf:p8 Table III]。
  - **未报告项**：未报告训练总轮数/耗时、阈值 $\lambda$ 取值、阶段 2 相似度去重阈值、4-bit 量化 group size 及推理延迟/吞吐实测值（仅定性声称 Mistral 推理更快）[pdf:p5 Sec. II-B]、[pdf:p9–p11 Sec. III-B, IV-C–D]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 多样性压缩比：$\text{CR}(D)=\frac{\text{size of }D\oplus}{\text{compressed size of }D\oplus}$（gzip 压缩；$\text{CR:POS}$ 压缩 36 类词性序列，越低越多样）[pdf:p6 Sec. II-D]。
  - 损失函数：$\text{loss}_{\text{mle}}=-\sum_{t=1}^T \log P_\pi(y_i^t\mid x_i,y_i^{<t})$；$p_{i,k}=\frac{\sum_t\log P_\pi(y_{i,k}^t\mid x_i,y_{i,k}^{<t})}{\|y_{i,k}\|}$；$s_{i,k}=\frac{e^{p_{i,k}}}{\sum_{\tau=1}^K e^{p_{i,\tau}}}$；$\text{loss}_{\text{compare}}=\sum_{z_{i,k}<z_{i,\tau}}\max(s_{i,k}-s_{i,\tau}+\lambda,0)$；$\text{loss}=\text{loss}_{\text{compare}}+\text{loss}_{\text{mle}}$；梯度切分 $\frac{\partial\text{loss}}{\partial w}=\sum_k\frac{\partial\text{loss}}{\partial s_{i,k}}\frac{\partial s_{i,k}}{\partial w}$ [pdf:p7–p9 Sec. III-A–C]。
  - 评估指标：$\text{pass@}k=E_i(1-C_{n-c_i}^k/C_n^k)$（VerilogEval 取 $n=20$；RTLLM V1.1 采样 5 次等效 pass@5，含 Syn-VCS、Syn-DC 与 VCS 仿真 Func）[pdf:p9–p10 Sec. IV-A]。
- **实验配置**：基座为 Mistral-7B-v0.1 与 DeepSeek-Coder-6.7b；Adam（$\beta_1=0.9,\beta_2=0.999,\gamma=1\text{e-}5$，无 weight decay），上下文 2048，全局 batch 256，4×RTX 4090 配 DeepSpeed stage-2；采样解码 $\text{top}_p=0.95,\text{temperature}\in\{0.2,0.5,0.8\}$ 取最佳 [pdf:p10 Sec. IV-A, IV-C]。
- **数据集多样性（Table II）**：RTLCoder-27K 的 CR/CR:POS 为 4.41/7.61，优于 Goh et al. [18]（5.27/10.1）与 MG-Verilog [17]（5.80/9.16），接近 Magicoder-OSS-Instruct-75K（4.02/6.67）[pdf:p6 Table II]。
- **主对比、消融与量化结果（Table III，单位 %）**[pdf:p8 Table III]：

| 模型（参数量） | Eval-Machine (k=1/5/10) | Eval-Human (k=1/5/10) | RTLLM Syn-VCS / Func |
| :--- | :---: | :---: | :---: |
| GPT-3.5 / GPT-4 | 46.7/69.1/74.1 \| 60.0/70.6/73.5 | 26.7/45.8/51.7 \| 43.5/55.8/58.9 | 89.7/37.9 \| 100/65.5 |
| VerilogEval* (16B) / BetterV* (7B) | 46.2/67.3/73.7 \| 64.2/75.4/79.1 | 28.8/45.9/52.3 \| 40.9/50.0/53.3 | N/A \| N/A |
| StarCoder (15B) / Thakur (16B) | 46.8/54.5/59.6 \| 44.0/52.6/59.2 | 18.1/26.1/30.4 \| 30.3/43.9/49.6 | 93.1/27.6 \| 86.2/24.1 |
| Mistral-7B / DeepSeek-6.7b | 36.9/48.8/57.4 \| 54.1/63.8/67.5 | 4.49/12.6/18.6 \| 30.2/42.2/46.2 | 72.4/20.7 \| 89.6/34.5 |
| RTLCoder-Mistral-10k / Direct | 56.5/66.6/69.4 \| 58.9/70.0/74.1 | 31.7/42.2/46.5 \| 34.4/42.3/45.1 | 86.2/34.5 \| 89.7/41.4 |
| RTLCoder-DeepSeek-10k / Direct | 55.3/70.4/76.2 \| 59.8/73.6/77.2 | 36.7/47.0/50.4 \| 39.1/48.3/51.3 | 79.3/37.9 \| 86.2/44.8 |
| RTLCoder-Mistral-4bit / DeepSeek-4bit | 59.5/72.2/76.9 \| 56.5/73.2/78.4 | 33.8/42.3/47.1 \| 37.5/50.5/55.5 | 86.2/41.4 \| 93.1/37.9 |
| RTLCoder-Mistral (7B) | 62.5/72.2/76.6 | 36.7/45.5/49.2 | 96.6 / 48.3 |
| RTLCoder-DeepSeek (6.7B) | 61.2/76.5/81.8 | 41.6/50.1/53.4 | 93.1 / 48.3 |

- **补充结果**：RTLLM V1.1 逐题与 Syn-DC（Table IV）中 RTLCoder-Mistral 达 Syn-VCS 96.6%、Syn-DC 79.3%、Func 14/29，4-bit 版为 86.2%、75.9%、12/29 [pdf:p11 Table IV]；改用 Beam search（beam=5，Table V）后 RTLCoder-Mistral 降至 75.9、72.4、37.9 [pdf:p13 Table V]；跨语言 pass@1（Table VI）中 RTLCoder-DeepSeek（41.6、66.7、63.0、32.6）遗忘小，RTLCoder-Mistral（36.7、25.3、21.4、1.99）在 Cpp 与 Sh 上退化明显 [pdf:p13 Table VI]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与图/表/公式定位 | 何时值得回查 |
| :---: | :--- | :--- |
| p1 | 题名、Abstract、Sec. I、Table I | 核实卷期页码（p.1448）、日期资助与现有 LLM-RTL 开源对比 [pdf:p1] |
| p2 | Sec. I 续、贡献、Sec. II 引言 | 查开源仓库链接（Footnote 3）与四项贡献 [pdf:p2] |
| p3 | Sec. II-A–B、Fig. 1–3 | 回查三阶段数据合成管线框图（Fig. 1）与关键词提示示例 [pdf:p3] |
| p4 | Sec. II-B 续、Fig. 4–6 | 回查关键词扩展与源码转指令提示词模板 [pdf:p4] |
| p5 | Sec. II-B 续、Fig. 7–9 | 回查单电路变异与双电路组合提示示例及过滤原则 [pdf:p5] |
| p6 | Sec. II-C–D、Table II、CR 公式 | 回查阶段 3 语法过滤与数据集多样性 Table II [pdf:p6] |
| p7 | Sec. II-D、Fig. 10、Sec. III-A、$\text{loss}_{\text{mle}}$ | 回查四组电路类型占比饼图（Fig. 10）与曝光偏差说明 [pdf:p7] |
| p8 | Table III、Fig. 11、Sec. III-B、$p_{i,k}$ | 核对主对比/消融/量化完整表（Table III）与训练框图（Fig. 11）[pdf:p8] |
| p9 | Algorithm 1、Sec. III-B–C、Sec. IV-A | 核对梯度切分算法、对比损失公式与 pass@k/Syn-DC 定义 [pdf:p9] |
| p10 | Sec. IV-A–D、Fig. 12–13 | 查 token/Rouge-L 分布（Fig. 12）、训练超参及 pass@1 柱图 [pdf:p10] |
| p11 | Table IV、Sec. IV-D–E | 查 RTLLM V1.1 全部 29 题逐任务热力表与错误分析 [pdf:p11] |
| p12 | Fig. 14、Sec. IV-E、Sec. V | 查 VerilogEval 143+156 题热力图（Fig. 14）与局限讨论 [pdf:p12] |
| p13 | Table V–VI、Sec. V–VI、Refs [1]–[31] | 核对 Beam search 消融（Table V）与跨语言遗忘（Table VI）[pdf:p13] |
| p14 | Refs [32]–[41]、作者简介 | 核对末页印刷页码（p.1461）与参考文献/作者履历 [pdf:p14] |
