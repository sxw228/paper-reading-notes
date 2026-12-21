# PM2Lat: Highly Accurate and Generalized Prediction of DNN Execution Latency on GPUs

**作者**：Truong-Thanh Le, Hoang-Loc La, Amir Taherkordi, Frank Eliassen, Phuong Hoai Ha, Peiyuan Guan
**出处**：2026 IEEE 26th International Symposium on Cluster, Cloud and Internet Computing (CCGrid), pp. 604–614
**年份**：2026
**DOI**：10.1109/ccgrid68966.2026.00070
**Zotero key**：VZDXEPQR

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：现有高精度 GPU 深度学习延迟预测器（如 NeuSight、Habitat）依赖多层感知机或深度神经网络（DNN），在神经架构搜索（NAS）预处理等需百万至十亿级评估的场景下推理开销过大；且多聚焦 FP32（CUDA Core）而忽视 BF16（Tensor Core）下近百种矩阵乘核函数组合与 Split-K/Swizzling 等库级优化造成的显著性能分化，同时因 L1/L2 缓存带宽未公开导致跨未知硬件泛化误差难以界定 [pdf:p1–p2 Sec. I–II]；[pdf:p4–p5 Sec. III-B]；[pdf:p7 Sec. IV-A]。

**方法机制**：
- **核函数区分与逐设备建模**：PM2Lat 放弃面向未知硬件的跨设备神经网络建模，改为在目标 NVIDIA GPU 上逐设备剖析，并将每种算子配置组合（库、算法、分块大小、Split-K、归约方案、Swizzling、转置模式与精度）视为独立核函数 [pdf:p3–p5 Sec. III]。利用 NVIDIA 的 `cublasLtMatmulAlgoGetHeuristic()` 直接在目标设备上获取最优核配置，消除 NeuSight 依赖预采集数据集近邻匹配的开销与外推退化 [pdf:p5 Sec. III-B]。
- **计算密集型核函数（MatMul 及自定义核）吞吐插值**：基于 SIMT 锁步执行特性，固定分块大小、波次（wave）数与 GPU 频率，仅在完整块/波次下按 2 的幂次采样 $K\in\{32,64,\dots,8192\}$（每核预热后运行至少 25 次且总时长 $\ge 500\text{ ms}$，用 CUPTI 采集），观测到吞吐率随 $K$ 呈有理函数趋势并于 $K=8192$ 趋于稳定，由此对任意 $K$ 线性插值吞吐并换算延迟；该思路进一步推广至 TritonMM、Flash Attention v2 与 Cutlass Attention [pdf:p5–p6 Sec. III-C, Fig. 3–Fig. 4]；[pdf:p9–p10 Sec. IV-C]。
- **访存密集型辅助层线性回归与整网累加**：对 Softmax、GeLU、ReLU、Vector 等层，通过 Nsight Compute（NCU）采集实际访存量与指令数（浮点、整数、加载/存储）并用 CUPTI 测延迟，拟合线性回归模型；整网延迟按 CUDA 核顺序执行假设逐层累加 [pdf:p3 Sec. III]；[pdf:p6 Sec. III-C]。

**验证边界与未报告项**：
- 已验证范围：5 款 NVIDIA GPU（RTX 3060M、T4、L4、A100、RTX 5070）、FP32 与 BF16（T4 不支持 BF16）下的单层随机维度预测、6 个静态 Transformer 推理模型（GPT-2 Large、FLAN-T5 Base、Qwen3-0.6B/4B、DeepSeek-R1-Distill-Qwen-7B/14B）、4 类自定义核（TritonMM/Vec、Flash/Cutlass Attention）以及双 GPU 流水线切分与 NAS 预处理速度 [pdf:p6–p11 Sec. IV]。
- 作者明示局限：仅支持 NVIDIA GPU（AMD 留待未来），且需对新设备重新采集剖析；仅支持稠密 MatMul 与静态 DNN 拓扑，不支持稀疏 MatMul、卷积（FFT/Winograd）、RNN、动态路由 MoE 与功耗实测；因采用低频小样本剖析，未捕捉被动散热卡（T4/L4）的热节流（导致 L4 上 BMM 误差高于 NeuSight）；小 batch 下 BF16 并行度未饱和时固定核启动开销主导（如 A100 上 Qwen3-0.6B BS=1 误差达 -51.4%）；FlashAttention v2 不支持 T4（Turing），两种 Attention 均不支持 RTX 5070（Blackwell）[pdf:p3–p4 Sec. III-A–III-B]；[pdf:p8–p11 Sec. IV–V]。
- **未报告项**：未报告每个目标设备完成一次全量 CUPTI/NCU 剖析所需的总时间开销、辅助层线性回归的具体系数与跨设备缩放公式、CPU 型号与 CUDA/cuBLAS/PyTorch/ONNX 版本号，以及单层采样中各核函数的中位数/分位误差值 [pdf:p5–p10 Sec. III-C–IV]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 吞吐有理趋势与 $K$ 维延迟插值：$y=(ax+b)/(cx+d)$，$\mathrm{newDur}=\mathrm{orgDur}\times\frac{\mathrm{newK}}{8192}\times\frac{\mathrm{orgThrPut}}{\mathrm{newThrPut}}$，其中 $\mathrm{newThrPut}=\frac{K_{new}-K_1}{K_3-K_1}(\mathrm{ThrPut}_3-\mathrm{ThrPut}_1)+\mathrm{ThrPut}_1$（$\mathrm{orgDur}$ 为 $K=8192$ 实测耗时）[pdf:p5–p6 Eq. (1)–(2)]。
- 核级能耗关系：$E_{kernel}=P_{kernel}\times t_{kernel}$（文中仅作动机讨论，未实测功耗）[pdf:p10 Eq. (3)]。

**实验配置**：
- 5 款 GPU（Table I）[pdf:p6 Table I]：3060M（16.05/32.10 TFLOPs FP32/BF16, 336 GB/s, 6 GB, 30 SM, 130 W）、T4（8.141/–, 320 GB/s, 16 GB, 40 SM, 70 W）、L4（30.29/121.16, 300 GB/s, 24 GB, 58 SM, 70 W）、A100（19.49/311.87, 1560 GB/s, 40 GB, 108 SM, 400 W）、RTX 5070（37.97/75.94, 672 GB/s, 12 GB, 48 SM, 250 W）。
- 单层采样：每层每精度 1000 样本；BMM 维 $\le 1024$，MatMul/Linear $M,N\le 8192, K\le 20000$，辅助层 batch/特征 $\le 16384$；基线 NeuSight 按精度重新采集与重训 [pdf:p6 Sec. IV-A]。
- 整网推理：GPT-2 Large（774M, ONNX FP32）、FLAN-T5 Base（250M, ONNX FP32）、Qwen3-0.6B/4B（PyTorch BF16）、DeepSeek-R1-7B/14B（PyTorch BF16），5 次预热 + 25 次平均，模型图信息于 A100 采集后映射至各卡 [pdf:p8 Sec. IV-B, Table III]。

**核心量化结果（原文精确值）**：

1. **单层平均相对误差（%）：PM2Lat (PL) vs. NeuSight (NS)** [pdf:p6 Table II]：

| 精度 | 层类型 | 3060M (PL/NS) | T4 (PL/NS) | L4 (PL/NS) | A100 (PL/NS) | 5070 (PL/NS) |
|---|---|---|---|---|---|---|
| FP32 | BMM | 2.3 / 7.8 | 18.1 / 27.0 | 21.4 / 11.1 | 2.0 / 1.8 | 8.2 / 9.1 |
| FP32 | MM / Linear | 6.0/11.0；4.0/7.2 | 12.1/13.1；16.7/25.3 | 8.8/12.0；7.1/12.6 | 3.1/4.0；3.1/6.0 | 5.1/7.8；7.2/21.5 |
| FP32 | SoftMax / Vec | 11.9/29.9；0.8/38.0 | 20.2/18.1；1.7/37.0 | 44.9/23.9；14.1/50.5 | 8.2/27.8；1.4/35.4 | 8.6/7.4；5.4/36.9 |
| BF16 | BMM | 4.5 / 17.7 | – | 32.6 / 27.0 | 9.3 / 38.5 | 5.4 / 28.1 |
| BF16 | MM / Linear | 6.6/15.1；6.4/18.9 | – | 8.5/24.5；8.4/28.2 | 12.9/62.3；10.3/70.5 | 4.4/50.7；5.9/46.6 |
| BF16 | SoftMax / Vec | 9.2/43.5；3.3/72.2 | – | 31.7/127.1；19.4/115.3 | 7.8/19.9；2.6/14.2 | 19.9/43.2；5.3/82.9 |

2. **整网推理误差（代表性大 batch 与极值，%：PL / NS）** [pdf:p9 Table IV–Table V]：
- FP32（BS=32）：GPT2 在 T4/L4/A100/5070 为 +9.1/+25.5、+0.3/+12.6、+0.0/+2.1、-4.6/-2.4；FLAN-T5 在 3060M/T4/L4/A100/5070 为 +6.9/+31.9、+5.2/+21.7、+3.5/+11.7、+0.7/+3.2、+5.4/+7.1。
- BF16：Qwen3-0.6B BS=16 在 L4/A100/5070 为 +13.0/+61.6、+7.3/+104.7、+7.2/+85.1（BS=1 在 L4/A100 出现异常大误差 -49.1%、-51.4%）；Qwen3-4B BS=16 在 L4/A100 为 +9.4/+48.1、+8.3/+138.7；DS R1-7B BS=16 在 L4/A100 为 +1.3/+54.3、+2.8/+179.4；DS R1-14B BS=16 在 A100 为 +0.2/+161.9。

3. **自定义核平均误差（%）** [pdf:p9 Table VI]：TritonMM（PL / TruthCFG）为 4.4–9.6 / 4.3–8.2；TritonVec 为 0.8–7.4；Flash Attention v2（3060M/L4/A100）为 3.1 / 7.4 / 5.6；Cutlass Attention（3060M/T4/L4/A100）为 5.7 / 7.9 / 5.7 / 4.0。

4. **应用评估** [pdf:p10–p11 Sec. IV-D]：Qwen3-4B（BS=8）跨 3060M+5070 流水线切分 100 请求，PM2Lat 选第 12 块后切分（预测瓶颈 570 ms，实测总耗时 58.1 s），NeuSight 选第 13 块后（预测 951 ms、偏差 52.9%，实测 62.2 s）；单次预测耗时 PM2Lat 为 0.045 ms（CPU）对比 NeuSight 6.5 ms（GPU），4 亿配置 NAS 预处理由约 30 天缩至约 5 小时。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位 | 核心内容 | 何时回查 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、CCGrid 2026 出处、摘要及 NAS/延迟预测动机 | 核对元数据与问题背景 |
| [pdf:p2] | Sec. I–II | FP32/BF16 核心差异、三项贡献、Habitat 与 NeuSight 评述 | 查证与既有工作边界 |
| [pdf:p3] | Sec. III–III-A, Fig. 1 | 方法总览、SIMT 原理、Tile-Based GEMM 示意图、NVIDIA 聚焦声明 | 核对分块波次与稀疏排除声明 |
| [pdf:p4] | Fig. 2, Sec. III-A–III-B | GPU 访存层级图（DRAM/L2/L1）、NeuSight 硬件/库建模缺口与逐设备策略 | 核对缓存未公开与库优化分析 |
| [pdf:p5] | Fig. 3–4, Eq. (1)–(2), Sec. III-B–III-C | `cublasLtMatmulAlgoGetHeuristic()`、耗时/吞吐随 $K$ 曲线与插值公式 | 核对吞吐插值与采样规则 |
| [pdf:p6] | Table I–II, Sec. III-C–IV-A | 辅助层 NCU/CUPTI 回归、5 款 GPU 规格表 Table I、单层误差主表 Table II | 查证硬件参数与全量单层误差 |
| [pdf:p7] | Fig. 5–9, Sec. IV-A | MatMul 分桶最大相对误差图与 4 张误差分布柱状图、BF16 组合数解释 | 核对最坏误差与分布对比 |
| [pdf:p8] | Table III, Sec. IV-A–IV-B | 被动散热热节流局限、6 个 Transformer 列表 Table III、NeuSight 损失偏差分析 | 核对热节流与误差成因 |
| [pdf:p9] | Table IV–VI, Sec. IV-B–IV-C | 整网误差表 Table IV–V、A100 BS=1 异常分析、静态拓扑局限、自定义核表 Table VI | 查证整网与自定义核精确数据 |
| [pdf:p10] | Eq. (3), Sec. IV-C–IV-D | Attention 架构支持说明、双 GPU 切分实验、能耗关系式与 NAS 预测耗时对比 | 核对两项下游应用实测数据 |
| [pdf:p11] | Sec. IV-D–V, Ack, Ref. [1]–[26] | 结论、未来方向（卷积/RNN/llama.cpp）、资助项与 26 篇参考文献 | 追踪引文 [4][6][11][13]–[15] |
