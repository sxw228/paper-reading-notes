# hls4ml: A Flexible, Open-Source Platform for Deep Learning Acceleration on Reconfigurable Hardware

**作者**：Jan-Frederik Schulte, Benjamin Ramhorst, Chang Sun, Jovan Mitrevski, Nicolò Ghielmetti, Enrico Lupi, Dimitrios Danopoulos, Vladimir Lončar, Javier Duarte, David Burnette, Lauri Laatu, Stylianos Tzelepis, Konstantinos Axiotis, Quentin Berthet, Haoyan Wang, Paul White, Suleyman Demirsoy, Marco Colombo, Thea Klaeboe Aarrestad, Sioni Summers, Maurizio Pierini, Giuseppe Di Guglielmo, Jennifer Ngadiuba, Javier Campos, Ben Hawks, Abhijith Gandrakota, Farah Fahim, Nhan Tran, George A. Constantinides, Zhiqiang Que, Wayne Luk, Alexander Tapper, Duc Hoang, Noah Paladino, Philip Harris, Bo-Cheng Lai, Manuel Valentin, Ryan Forelli, Seda Ogrenci, Lino Gerlach, Rian Brooks Flynn, Mia Liu, Daniel Diaz, Elham E Khoda, Melissa Quinnan, Russell Marroquin Solares, Santosh Parajuli, Mark S. Neubauer, Christian Herwig, Ho Fung Tsoi, Dylan Rankin, Shih-Chieh Hsu, Scott Hauck
**出处**：arXiv 预印本（arXiv:2512.01463v1 [cs.AR]，Manuscript submitted to ACM）
**年份**：2025
**DOI**：10.48550/arxiv.2512.01463
**Zotero key**：GYD4TZC3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：32 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：实时触发与边缘场景需低延迟低功耗推理，主流框架面向 CPU 与 GPU，直映 FPGA 与 ASIC 门槛高；既有工具多绑单框架或单厂商、限特定网络或停维 [pdf:p2–p3 Sec. 1] [pdf:p24–p25 Sec. 12]。本文阐述开源模块化平台 hls4ml 的架构、策略、生态与基准 [pdf:p3–p5 Sec. 1–3]。

**方法机制**：
- **三段编译**：前端解析 Keras 2、Keras 3（含 QKeras、HGQ、HGQ 2）、PyTorch（`torch.fx` 追踪并转置适配 channels-last；Brevitas 经 QONNX）与 ONNX、QONNX 为 `ModelGraph`；优化器做精度传播（v1.0.0 `auto` 累加器、v1.2.0 区间算术比特精确）与非量化仿射+BN 融合；v1.2.0 `MultiModelGraph` 并行综合子图并自动拼接；Extension API 支持自定义层、解析器、优化器与模板 [pdf:p6–p10 Fig. 1–2] [pdf:p18 Sec. 8]。
- **CMVM 与流**：支持定点、2 的幂、三值与二值；CMVM 含 `Latency`（全展开嵌权重，LUT 增 RF 未必省资源且增 II）、`Resource`（按 RF 分块存 BRAM，II=RF）与 `DA`（经 `da4ml` 生成公共子表达式优化移位加减图，0 DSP、仅 RF=1、比特一致）；卷积 `im2col` 用 PF 控并行；ReLU 用多路选择器，tanh、sigmoid 用查表；层间含 `io_parallel` 与 `io_stream` [pdf:p10–p13 Fig. 3–4] [pdf:p16 Sec. 7.3]。
- **后端与生态**：5 大 IP 后端为 Vivado、Vitis（2022.2+）、Quartus、oneAPI（2025.0，资源风格、pipe 任务）与 Catapult（ASIC、FPGA，Bottom-Up 综合）；加速器后端支持 Zynq DMA、Alveo PCIe 多核与 Coyote v2；生态含 QKeras、HGQ（逐参量化、EBOPs 正则、0 bit 剪枝）、da4ml、DSP、BRAM 剪枝、符号回归（PySR、SymbolNet）、代理（rule4ml、lui-GNN）、协同搜索（NAC、MetaML-Pro）与 ESP SoC [pdf:p14–p18 Sec. 6–7]。

**精确边界条件**：
- **已验证范围**：OOC P&R 覆盖 VU9P、7A35T、VU13P、Agilex7；Catapult 验 28 nm Smart Pixels；实景含 CMS L1（~10 μs）、聚变（7.7、17.6 μs）、100 Gbps 检测（44 ns）与 ZCU102 分割（~5 ms） [pdf:p18–p23 Sec. 9–10]。
- **显式前置条件**：算子不均（实图）：Dense、Conv、BN 全支；LSTM、GRU 无 ONNX、QONNX；Einsum 仅 Keras 3、HGQ 2、PyTorch 与 Vitis、Vivado；MHA 仅 v1.2.0 HGQ 2 与 Vitis、Vivado；LayerNorm 仅 Keras 2、PyTorch 与 Vitis、Vivado；通用 GNN 全无 [pdf:p6–p7 Table 1–2]。Keras 3 不直读 `.keras` 且仅支 HGQ；QKeras 2 的幂仅权重；DA 禁 RF>1，PF 整除 CMVM 次数；oneAPI 2025.1 停支 Altera，现面向 2025.0；大模型受片上资源限 [pdf:p7–p8 Sec. 4.1] [pdf:p11–p14 Sec. 6] [pdf:p24 Sec. 11]。
- **本文未涵盖或未报告**：T3–T9 均为 OOC P&R，缺含 I/O 全芯片资源与在板功耗（仅引 Smart Pixels、ECG）；未报各基准综合时长，SVHN、粒子喷注、MNIST 无 oneAPI、Catapult 对照；Transformer 仅 T10 标部分支持，SmartHLS、Flax、Bambu、HEPT、AIE 在研 [pdf:p19–p26 Sec. 9–13]。

## 2. 关键公式、实验配置与核心量化表

- **公式与环境**：$M\times N$ 权重下每周期乘数上限 $N_{\text{MULT}}=P=\frac{M\cdot N}{\text{RF}}$，`Resource` 分块存 BRAM、II=RF；`io_stream` 经协同仿真设 FIFO 深度 $\text{Occ}_{\max}+1$；AMD BRAM 为 18 bit×1,024，查表经验 ~2,048 项 [pdf:p10–p13 Sec. 6.1]。Vivado、Vitis 2023.2（VU9P、VU13P、7A35T）、oneAPI 2025.0+Quartus 23.1（Agilex7）、Catapult（28 nm CMOS）；T3、7、8、9 周期 5 ns（T3 `*` 7 ns），T4 目标 1 GHz，T6 目标 200、480 MHz，均 OOC P&R [pdf:p19–p22 Sec. 9]。

|基准(器件)|方案|精度|延迟与`Fmax`|DSP·LUT(ALM)·FF·BRAM|II与出处|
|---|---|---|---|---|---|
|喷注(VU9P)|QK vs HGQ|75.9–76.9%|QK 10–15cc[50–105ns];HGQ 3–5cc(12.1–23.6ns)|QK 5504–13042†·70–175†·3036·0;Lat 15–55·3–13.3k;DA 0·2.9–12k·0.7–2.1k·0|1–2 [pdf:p19 T3]|
|喷注(1G)|Lat vs DA|75.9–76.9%|Lat 30–37cc,694–739M;DA 21–28cc,713–756M|Lat 17–57·3.8–14.6k·5.8–21.4k·0;DA 0·2.9–12.5k·4.7–18k·0|1 [pdf:p19 T4]|
|喷注(7A35T)|Lat vs DA|75.9–76.9%|Lat 76.9%败,余45–53cc,182–187M;DA 46–58cc,172–185M|Lat 17–30·5.6–11.1k·11–25k·0;DA 0·5.5–19.5k[93.6%]·10–37k·0|1 [pdf:p20 T5]|
|喷注(Agilex7)|oneAPI|76.9%|21–90cc[62–115ns],341–782M|<0.01%·11.4–13.6k ALM·8.9–40.1k·<0.01%|1 [pdf:p20 T6]|
|SVHN(VU9P)|QK vs HGQ|88–94%|QK 1035–1059cc[5.2–5.3μs];DA 1045cc[5.2μs]|QK 72–174·48–111k·15–33k·32.5–67;DA 0·31–53k·14–20k·23.5–32|1029–1030 [pdf:p21 T7]|
|Mixer(VU13P)|DA(非DA败)|80.3–81.4%|12–13cc[60–65ns],未报|0·51–126k[3.0–7.3%]·11–26k·0|1 [pdf:p21 T8]|
|MNIST(VU13P)|DA(非DA败)|97.0–97.7%|2cc[10ns],未报|0·5040–9671[0.29–0.56%]·1349–2039·0|1 [pdf:p22 T9]|

- **ASIC 与生态**：28 nm Smart Pixels ~1,200 参分类器 <1 μW/pixel（总 <1 W/cm²）、带宽降 54.4–75.4%；5 层混合密度网（~3,000 参，II=1，2 cc）2D、1D 面积 0.81、0.39 mm²；较手写 Verilog 与 Versal AIE 部分更优、最差劣 ≤2× [pdf:p22 Sec. 9.5–9.6]。HGQ 降 LUT 50–95%、DSP 50–100%、延迟 ≤80% [pdf:p15 Sec. 7.2]；da4ml 再降 LUT ~1/3、0 DSP；剪枝降 DSP 2.2–12.2×、BRAM 1.4–5.2× [pdf:p16 Sec. 7.3–7.4]；rule4ml（>15k 样）80% 误差 <10% [pdf:p17 Sec. 7.6]；Alveo 占用 96%、>1.4M inf/s [pdf:p15 Sec. 6.3]；ResNet 子图综合 7→3 h [pdf:p9 Sec. 5.1]。
- **原稿微差**：†T3 题注写 QK 引 `[31]`，行内标 `[98]*`、`[93]`，且 DSP、LUT 栏印 `5,504` 与 `175`、`13,042` 与 `70`，照原表留存 [pdf:p19 Table 3]；Sec. 9.4 写 MNIST 矩阵 `768×128` [pdf:p21 Sec. 9.4]；Fig. 1 含 `MicroChip/Libero` 但正文称 5 后端、SmartHLS 在研 [pdf:p6 Fig. 1] [pdf:p26 Sec. 13]；T1、T2、T10 方框文本提取失真，须看原图 [pdf:p7 Table 1–2] [pdf:p25 Table 10]。

## 3. 视觉与证据地图（逐页回查索引）

|页与资产|展示内容|直看场景|
|---|---|---|
|[pdf:p1 题名]|原题、arXiv标、前49人|核署名|
|[pdf:p2 摘要]|末4人、摘要、CCS、注|核全员|
|[pdf:p3 Sec.1]|背景、竞品局限、URL|查动机|
|[pdf:p4 Sec.1–2]|两范式；FPGA背景|查术语|
|[pdf:p5 Sec.2–3]|剪枝与HLS；总览|查分层|
|[pdf:p6 Fig.1]|转换编译流程图|查架构|
|[pdf:p7 T1–2]|8前端3后端支持表|**必看**☑☐|
|[pdf:p8 Sec.4–5]|QK、HGQ、PT、ONNX|查前端|
|[pdf:p9 Fig.2]|QK vs QONNX；切分|查切分|
|[pdf:p10 公式]|精度传播；CMVM式|核公式|
|[pdf:p11 Sec.6.1]|Lat、Res、DA与PF|查约束|
|[pdf:p12 Fig.3]|RF、Res与激活查表|查架构|
|[pdf:p13 Fig.4]|`io_parallel`与`stream`|查FIFO|
|[pdf:p14 Sec.6.2]|5后端、Catapult注5|核版本|
|[pdf:p15 Sec.6–7]|Alveo、Coyote、HGQ|查吞吐|
|[pdf:p16 Sec.7]|da4ml、剪枝、SR|查压缩|
|[pdf:p17 Sec.7]|PySR、rule4ml、ESP|查生态|
|[pdf:p18 Sec.8–9]|Ext.API；评测设定|查扩展|
|[pdf:p19 T3–4]|VU9P喷注5ns与1G|**必看**微差|
|[pdf:p20 T5–6]|7A35T与Agilex7表|核数据|
|[pdf:p21 T7–8]|SVHN与Mixer表|核流式|
|[pdf:p22 T9]|MNIST；Pixels；2×|核ASIC|
|[pdf:p23 Sec.10]|跨领域部署综述|查应用|
|[pdf:p24 Sec.11–12]|局限；工具分类|查局限|
|[pdf:p25 T10]|17工具8维对比表|**必看**☑⊞☐|
|[pdf:p26 Sec.13]|路线图(JAX、AIE)|查路线|
|[pdf:p27 Ref.]|致谢尾与[1]–[19]|查引|
|[pdf:p28 Ref.]|[20]–[48]|查引|
|[pdf:p29 Ref.]|[49]–[71]|查引|
|[pdf:p30 Ref.]|[72]–[89]|查引|
|[pdf:p31 Ref.]|[90]–[120]|查引|
|[pdf:p32 Ref.]|[121]–[137]|查引|
