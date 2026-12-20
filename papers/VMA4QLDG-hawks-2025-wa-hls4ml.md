# wa-hls4ml: A Benchmark and Surrogate Models for hls4ml Resource and Latency Estimation

**作者**：Benjamin Hawks, Jason Weitz, Dmitri Demler, Karla Tame-Narvaez, Dennis Plotnikov, Mohammad Mehdi Rahimifar, Hamza Ezzaoui Rahali, Audrey C. Therrien, Donovan Sproule, Elham E Khoda, Keegan A. Smith, Russell Marroquin, Giuseppe Di Guglielmo, Nhan Tran, Javier Duarte, Vladimir Loncar
**出处**：arXiv 预印本（arXiv:2511.05615v1 [cs.LG]，6 Nov 2025；FERMILAB-PUB-25-0359-CSAID；Manuscript submitted to ACM）
**年份**：2025
**DOI**：10.48550/arxiv.2511.05615
**Zotero key**：VMA4QLDG

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** [pdf:p1–p3] [pdf:p5 Fig. 1]：hls4ml 面向 FPGA 的 ML 加速器设计中，C-synthesis 资源估不准，logic synthesis 耗时数分至数时且偶发失败；本文提出开源数据集、基准及免综合代理模型，将评估缩至秒级。
- **方法机制** [pdf:p5–p8] [pdf:p13–p16]：
  - **数据集**：Keras/QKeras 合成网络经 hls4ml+Vitis 综合，含 683,176 样本（训 478,220/验 102,472/测 102,484；608,679 FC、31,278 Conv1D、43,219 Conv2D，含 `2_20` 等 7 群）及 7 示例 887 样本；9 字段 JSON 存配置、逻辑综合资源、HLS 资源/时延与版本，开源工程及 HLS/LLVM IR（CC-BY-NC 4.0）[pdf:p5–p8] [pdf:p22]。
  - **代理模型**：预测 6 绝对值（BRAM/DSP/FF/LUT/Cycles/II）。MLP 改自 rule4ml（嵌入+层均值，逐目标训 6 模型）；GNN 按层序建有向图（加自环），18 维节点特征经 5 层 5-head GATv2Conv（512×5, LN/ELU/Dropout/Residual）+ 多策略池化 + 4 维全局特征 + 3 层 MLP（516→512→256→6）；Transformer 用同 18 维序列（无连边/全局特征，限 51 层加 mask），512 维嵌入 + 位置编码 + [CLS] 经 2 层 8-head Encoder 线性输出 6 目标 [pdf:p13–p16 Fig. 5–6]。
- **精确边界** [pdf:p6–p12] [pdf:p15–p21]：
  - **已验证**：合成集仅前馈 FC（2–7 层、`2_20` 2–20 层，8–128 神经元，复用 1–4093，`io_parallel`）与 1D/2D CNN（3–7 层，32–128 特征/8–64 滤波，含 Dense/Flatten/Pooling，复用 8192–32795，`io_stream`），激活 linear/ReLU/tanh/sigmoid（含 BN），策略 Resource/Latency，精度 `ap_fixed<X,1>`（2–16 bit），Alveo U250（Vitis 2023.2/2024.2）；示例 7 模型全为 2–5 层前馈 FC（385–7,776 参，ReLU/Softmax/Sigmoid），覆 U200/U250、Vivado 2019.1/2020.1、5/10 ns 及 `ap_fixed<2,1>/<8,3>/<16,6>` [pdf:p6–p8 Tab. 2] [pdf:p12 Tab. 3]。
  - **前置条件**：资源取 post-logic synthesis（非 post-P&R），Cycles/II 取 post-HLS（Fig. 2–4 为 `cycles_max`/`interval_max`）；GNN/T 需标准化与对数缩放，GNN 测示例前去激活层 [pdf:p8–p11] [pdf:p15] [pdf:p18 Fig. 10]。
  - **未涵盖/未报告**：不含 RNN/LSTM/GRU、状态反馈、skip connections（未来工作）及 Transformer/GNN 被测模型；不含 post-P&R 资源、$F_{\max}$/时序违例、功耗与上板；未报合成集时钟/`hls4ml` 版本、建库与推理耗时、代理参数量、部分超参及摘要“75% 分位”表 [pdf:p2] [pdf:p6–p8] [pdf:p13–p16] [pdf:p21]。

## 2. 关键公式、实验配置与核心量化表

- **公式与配置** [pdf:p4] [pdf:p7] [pdf:p12–p16]：标准 $R^2$/RMSE [pdf:p12 Eq. (1)–(3)]；$\epsilon=1$ 防零除：$\text{SMAPE}=(200\%/n)\sum|y_i-\hat{y}_i|/(|y_i|+|\hat{y}_i|+1)$ [pdf:p12 Eq. (2)]，$\text{RPE}=100\%(y_i-\hat{y}_i)/(y_i+1)$ [pdf:p13 Eq. (4)]；GATv2：$\mathbf{x}'_i=\sigma(\sum_j\alpha_{i,j}\mathbf{W}\mathbf{x}_j)$、$\alpha_{i,j}=\text{softmax}_j(\mathbf{a}^\top\text{ELU}(\mathbf{W}_s\mathbf{x}_i+\mathbf{W}_t\mathbf{x}_j))$ [pdf:p14–p15 Eq. (5)–(6)]。集群 NRP K8s（Vitis 2023.2, 3 vCPU/16 GB）与 TAMU ACES（Vitis 2024.2, 2 vCPU/32 GB）；MLP 200 ep（Adam/MSLE）、GNN 200 ep（AdamW/MSE, A10）、T 250 ep（bs 1024, A100）。基线 Wu [38] 线性修正后在 2 层 MLP 上 SMAPE：DSP 34.30%、LUT 36.03%、FF 31.26% [pdf:p4]。
- **表 1：合成测试集（Tab. 4；All 列 B/D/F/L/C/II，余列 B/D/L/C）** [pdf:p20 Tab. 4]：

|集|模|$R^2$|SMAPE%|
|---|---|---|---|
|All|MLP|0.32/0.03/0.20/0.49/0.54/0.56|33.9/105.7/24.9/15.5/31.8/25.8|
|All|GNN|0.51/0.89/0.74/0.73/0.89/0.91|19.5/15.1/11.6/11.4/15.7/13.4|
|All|T|0.39/0.29/0.72/0.67/0.95/0.95|14.1/10.8/2.9/2.9/10.1/14.1|
|Dense|M/G/T|0.47/0.03/0.49/0.74;-0.51/-0.74/0.73/0.82;0.39/0.29/0.67/0.95|33.3/106.6/14.8/30.9;24.6/23.9/11.6/15.8;13.6/10.2/2.7/9.9|
|Conv1D|G/T|0.69/0.02/0.96/0.97;0.77/0.41/0.96/0.96|33.7/36.7/6.2/11.0;29.9/22.7/5.8/10.4|
|Conv2D|G/T|0.44/0.51/0.95/0.84;0.79/0.55/0.96/0.93|31.2/34.8/6.7/19.5;18.8/25.3/6.8/16.3|

Conv1D MLP DSP $R^2$ -0.07、Conv2D BRAM -0.50；All RMSE（D/L/C）：M 590.4/40463.1/450879.5，G 580.0/104945.7/227987.8，T 1472.3/115943.6/147137.7；Dense G DSP RMSE 18950.8 [pdf:p20]。

- **表 2：7 示例外推（Tab. 3 & 5；M/G/T LUT% 与 Cyc% SMAPE）** [pdf:p12] [pdf:p20]：

|示例|LUT%|Cyc%|极值 $R^2$|
|---|---|---|---|
|Jet|74.1/80.8/90.1|89.1/86.6/103.4|C:M 0.53; B:T -23.19|
|Quarks|91.9/113.6/117.4|158.4/171.1/144.2|B N/A*(0); C:G -95.13|
|Anomaly|49.2/91.5/160.7|51.5/76.2/45.8|D:T 0.71; B:T -185.38|
|BiPC|82.3/89.6/120.4|75.9/87.7/69.3|II:G/T 0.45; B:T -17.38|
|Cookie|67.9/118.4/138.4|32.2/45.7/39.0|D:G 0.98; L:G -90.18|
|AutoMLP|68.9/78.9/120.8|86.8/79.0/101.8|F:M 0.69; B:T -59.19|
|Particle|71.2/81.4/89.1|87.5/83.5/108.0|C:M 0.52; B:T -24.92|

- **原稿微差** [pdf:p11–p13] [pdf:p17–p21] [pdf:p25–p30]：① Fig. 15–18 轴标签与量级较 Fig. 13–14/Fig. 2–4 错位（Fig. 15/17 标 BRAM 至 $10^5$、DSP 至 $10^7$、LUT $10^1$–$10^3$；Fig. 16/18 标 LUT $10^0$–$10^1$）；② Tab. 4 Conv1D MLP DSP $R^2$ -0.07 而 p21 写 -0.7，Dense G DSP RMSE 18950.8 超 All 580.0，与 p21“Dense 均优”不符；③ Eq. (4) 负 RPE 为高估，p17–p18 反称 Fig. 9 正 RPE 高估、Fig. 10/12 负 RPE（及 Fig. 16/18 红线上方点）低估；④ p21 称 T 示例资源 SMAPE（拼 `SMPAPE`）更低，实则 Tab. 5 B/F/L 7/7 均 MLP 最低（D 为 M/T 各 3/7、G 1/7）；⑤ Jet p11 引 [17]/p12 引 [15]，p13 MLP 引 [29]（应为 [30]）。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|内容|回查|
|---|---|---|---|
|[pdf:p1–p3]|首页/Sec. 1|16 作者、arXiv v1、680k 与 6 目标|版本与口径|
|[pdf:p4–p5]|Tab. 1/Fig. 1|7 工具对比、Wu [38]、流程图与划分|基线与样本|
|[pdf:p6–p8]|Sec. 2.1/Tab. 2|7 群、算子/精度/集群、示例超参、JSON|综合口径|
|[pdf:p9–p11]|Fig. 2–4|FC/CNN vs BOPs 与示例-训/测分布|必查：偏移|
|[pdf:p12–p13]|Tab. 3/Eq. 1–4|7 示例架构、公式与 MLP 基线|架构与符号|
|[pdf:p14–p16]|Fig. 5–6/Eq. 5–6|GNN/T 框图、18 维特征与 GATv2|张量与层限|
|[pdf:p17–p19]|Fig. 7–12|三模型测试集与示例集 RPE 箱线图|必查：p18 去激活|
|[pdf:p20]|Tab. 4–5|测试集与 7 示例完整 18 列大表|必查：异常值|
|[pdf:p21–p24]|Sec. 5.2–7/Refs|结果、未来工作、开源库与 Refs [1]–[39]|口径与文献|
|[pdf:p25–p30]|App. A Fig. 13–18|MLP 与 GNN/T 双对数散点图|必查：轴标错位|
