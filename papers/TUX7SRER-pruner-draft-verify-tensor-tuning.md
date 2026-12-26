# Pruner: A Draft-then-Verify Exploration Mechanism to Accelerate Tensor Program Tuning

**作者**：Liang Qiao, Jun Shi, Xiaoyu Hao, Xi Fang, Sen Zhang, Minfan Zhao, Ziqi Zhu, Junshi Chen, Hong An, Xulong Tang, Bing Li, Honghui Yuan, Xinyang Wang
**出处**：ASPLOS ’25 (Vol. 2)（源 PDF 含 arXiv:2402.02361v3 水印）
**年份**：2025
**DOI**：10.1145/3676641.3716269
**Zotero key**：TUX7SRER
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及立论评估或课题对标时，须回查对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
搜索式深度学习编译器（TVM Ansor、MetaSchedule、TenSet、TLP）在十亿级调度空间中对全部候选运行学习型代价模型，存在三项瓶颈 [pdf:p2 Sec. 1] [pdf:p4 Sec. 2.3]：
1. **探索开销高**：CPU 特征提取与 GPU 推理耗时大；Orin 上 Ansor 2,000 trials 中空间探索约占 40% [pdf:p4 Table 1]。
2. **特征难提难训**：Ansor/TenSet 需手工 164 维语句特征，TIRAMISU 需 2,534 维；TLP 的 one-hot 原语编码在 GEMM 间仅 1.387% 特征值变化，小样本微调易崩溃 [pdf:p2 Sec. 1] [pdf:p4 Sec. 2.3]。
3. **跨平台在线不可感知性（cross-platform online unawareness）**：预训练模型难以在线适配新硬件，早期有偏小样本直接微调易破坏收敛，现有迁移/蒸馏需额外差值模型或权重评估 [pdf:p2 Sec. 1] [pdf:p4 Sec. 2.3] [pdf:p8 Sec. 4.3]。

### 方法机制
提出 **Pruner**（“Draft-then-Verify” 机制）与 **MoA-Pruner**，集成于 TVM（Ansor 与 MetaSchedule），沿用图划分与 Ansor 梯度任务调度器按轮选子图 [pdf:p3–p5 Sec. 3, Fig. 2, Alg. 1]：
1. **Draft（LSE）**：用静态经验公式 **Symbol-based Analyzer (SA)** 指导遗传算法（GA）迭代 `nSteps` 轮，从约 8,000 候选筛出 $\mathcal{S}_{spec}$（默认 512），并入随机初始调度成 $\mathcal{S}_{draft}$ [pdf:p5 Alg. 2] [pdf:p9 Sec. 5] [pdf:p12 Sec. 6.3]。SA 提取 L0/L1/L2 共 8 类符号（S1–S8）并折算 6 项惩罚估算延迟 [pdf:p5–p7 Table 2, Fig. 3]。
2. **Verify（PaCM）**：仅对 $\mathcal{S}_{draft}$ 运行神经代价模型选出实测集 $\mathcal{S}_{measured}$ [pdf:p5 Alg. 1]。PaCM 从低级 IR 多级分块数据搬运提取 23 维时序数据流特征（计算 1、访存 21、分配 1，纯逐元素算子零填充；Fig. 4 示例 10×23），与 Ansor 语句特征双分支均经 3 层 Linear（数据流分支接自注意力），拼接后再经 3 层 Linear 输出，用归一化延迟与 LambdaRank 训练 [pdf:p7–p8 Sec. 4.2, Fig. 4]。
3. **MoA**：仅在线模式启用 [pdf:p4 Fig. 2]。以跨平台预训练模型作 Siamese 网络初始化目标模型并在线微调，再按目标模型梯度以动量 $m=0.99$ 更新孪生权重，免去孪生前反向传播 [pdf:p8 Sec. 4.3, Fig. 5]。
4. **TensorCore 扩展**：接入 MetaSchedule，LSE 增加 TensorCore 利用率符号，PaCM 增加 shared-to-fragment 数据流特征，采用 16×16×16 WMMA 指令 [pdf:p12 Sec. 6.4]。

### 精确边界条件
- **已验证范围**：NVIDIA A100、TITAN V、Jetson Orin-AGX 三平台，CUDA Core 全精度（F）与 A100 TensorCore 半精度（H）推理；14 类 DNN（7 CNN + 7 Transformer 含 6 LLM，另含 Bert-Large 与 ResNet3D18）、A100 单算子及 Llama 1K/4K 解码；对比 PyTorch 2.2、Triton、Torch-TensorRT 与 8 编译器（Ansor、TenSetMLP、TLP、MetaSchedule、Felix、Adatune、Roller、TLM）[pdf:p8 Table 3–4] [pdf:p10–p13 Sec. 6.1–6.5]。
- **显式前置条件**：离线需 TenSet 预训练及目标平台约 50 万程序微调；在线 MoA 需 TenSet K80-6M 初始化 [pdf:p9 Sec. 5]。纯逐元素算子（<3%）零填充 [pdf:p7 Sec. 4.2]。归约轴大、并行轴小的矩阵乘受限于 TVM 分块规则，缺 splitK/sliced1x4/Winograd 优化，可弱于手写库 [pdf:p11–p13 Table 8]。
- **本文未涵盖或未报告**：未在 CPU、AMD GPU 或非 NVIDIA DLA 实测 [pdf:p8 Sec. 5]；未报告 GA 的 `nSteps`、种群规模、变异率及多数方差（仅提随机 GA 5,000 次、PyTorch 单算子 500 次）[pdf:p5 Alg. 2] [pdf:p11 Sec. 6.2] [pdf:p13 Sec. 6.5]；未涵盖多机搜索、训练调优、INT8/FP8 与功耗。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
1. **LSE 符号与六项惩罚**（页图定义符 `:=`，文本层误提取为 `B`）[pdf:p5–p6 Table 2, Sec. 4.1]：L0 含 S1(MemAlloc)、S2(CompCount)，$P_{l0,m}:=\min(m_{l0}/S1,1)$，$P_{l0,c}:=1+S2/S1$；L1 含 S3(MemAlloc)、S4(ParaInfo)，$P_{l1,m}:=\min(m_{l1}/S3,1)$，$P_{l1,c}:=sch_{l1}/(\lceil sch_{l1}/pu_{l1}\rceil\cdot pu_{l1})$（$sch_{l1}=\lceil S4/n_{l1}\rceil$，$\alpha_{l1}:=S4/(sch_{l1}n_{l1})$）；L2 含 S5(MemFootprint)、S6(ParaInfo)、S7(TransDim)、S8(CompCount)，$P_{l2,c}:=S6/(\lceil S6/pu_{l2}\rceil\cdot pu_{l2})$，$P_{l2,m}:=S7/(\lceil S7/n_{l2}\rceil\times n_{l2})$。
2. **SA 延迟估算（Eq. 1）**[pdf:p7 Eq. (1)]：$U_p=T_p\prod P_{l_i,c}$，$U_m=T_m\prod P_{l_i,m}$，$L_c^i=S8/U_p$，$L_m^i=S5/U_m$，$L_{total}=\sum_i(L_c^i+L_m^i)$（$T_p,T_m$ 为峰值算力与 L2 带宽）。
3. **MoA 动量更新（Fig. 5 图内公式，文本层缺失）**[pdf:p8 Fig. 5]：$\phi_s=m\phi_s+(1-m)\Delta_t$（$m=0.99$，$\phi_s$ 为 Siamese 参数，$\Delta_t$ 为目标模型梯度）。
4. **静态数据集指标（Eq. 2–3）**[pdf:p13 Eq. (2)–(3)]：$Top_k=(\sum_i L_i^* w_i)/(\sum_i \min_{1\le j\le k}(L_{i,j}) w_i)$，$Best_k=(\sum_i L_i^* w_i)/(\sum_{i,L_{i,k}^*\in M}\hat{L}_{i,k} w_i)$（$w_i$ 为子图频次，$L_i^*$ 为最优延迟，$\hat{L}_{i,k}$ 为 $\mathcal{S}_{spec}$ 第 $k$ 优延迟）。

### 实验配置与核心量化表
默认 200 轮×10=2,000 trials，$|\mathcal{S}_{spec}|=512$；Roller 对比 50 trials/子图；单算子 800 trials [pdf:p9 Sec. 5] [pdf:p11 Sec. 6.1–6.2]。TenSet 含 >2,308 子图、1,600 万程序（训练各采 600 万）；bs=4,096 推理显存：PaCM 1,694 MB，TenSetMLP/Ansor 1,546 MB，TLP 4,812 MB [pdf:p12 Sec. 6.3] [pdf:p13–p14 Sec. 6.5]。

| 维度 | 条件与基线 | 原文数值 | 依据 |
|---|---|---|---|
| 在线搜索 | 3 平台（A100/TITAN V/Orin），达 2k 最优 | Pruner vs. Ansor：**2.7×/2.5×/2.59×**（均 **2.6×**）；MoA-Pruner：**4.18×/4.77×/5.51×**（均 **4.82×**） | [pdf:p1] [pdf:p10] |
| 离线搜索 | 3 平台（TLP 仅 A100），达 2k 最优 | Pruner vs. TenSetMLP：**4.67×/4.53×/5.06×**（均 **4.75×**）；vs. TLP：**4.05×** | [pdf:p1] [pdf:p10] |
| 高 trial | A100；Ansor 6k–10k vs. MoA 2k | R50 **1.444 ms/91 m**（1.458/743）；I-V3 2.739/93（**2.694**/739）；B-Base **3.527/98**（462）；B-Tiny **1.27/84**（441）；优 TenSet 迁移（122–136 m） | [pdf:p10 Table 5] |
| 编译器/框架 | A100 全精度；10 DNN / Llama 1K&4K | vs. TLM/Felix/Adatune **1.37×/1.85×/2.77×**；vs. PyTorch/Triton/TensorRT **1.95×/2.27×/1.21×**；Llama 1K/4K vs. Ansor **1.28×**、Felix **1.57×** | [pdf:p10–p11] |
| Roller | TITAN V，50 trials/子图 | R50 (bs=1/128): **1.886/101.01 ms** vs. 4.72/136.15；Bert-Large: **17.533** vs. 18.04 ms | [pdf:p10 Table 6] |
| 编译耗时 | TITAN V，2k trials，5 模型 | 占 Ansor（99.38–124.63 m）：Pruner **84.1%**（93.47–102.95），MoA-Pruner **75.3%**（82.27–91.67 m） | [pdf:p12 Table 7] |
| TensorCore | A100 半精度，6 LLM，bs=1&4 | 推理加速 vs. MetaSchedule **1.22×**、PyTorch **1.23×**、Triton **1.3×**；搜索加速 **4.08×**（1.85×–9.26×）；GPT-2 ID 4 为 23.46 μs 弱于 cudaLib 18.96 μs | [pdf:p12 Table 8–9] |
| 静态集 | TenSet T4 / K80（6M 采样） | LSE $Best_1$（50/128/256/512）：**0.914/0.968/0.986/0.995**；PaCM Top-1/5：T4 **0.892/0.962**，K80 **0.897/0.969** | [pdf:p13–p14] |
| 消融 | TITAN V 在线 / A100 离线 | 在线去 LSE 退化最大；离线留 LSE 延迟降 0.047–0.241 ms、耗时 111–115→**89–96 m** | [pdf:p14 Table 12–13] |

> **原稿细节注记**：Table 12 中 `w/o MoA` 在 I-V3（3.856 ms）与 B-tiny（1.611 ms）略优于 `MoA-Pruner`（3.866/1.655 ms）[pdf:p14 Table 12]。Table 3 将 DeTR 引用误印为 `[18]`，Sec. 7 将 Moses 引用误印为 `[37]` [pdf:p8 Table 3] [pdf:p15 Sec. 7]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节/资产 | 核心内容 | 回查场景 |
|---|---|---|---|
| [pdf:p1] | 元信息、Abstract | 13 作者、ASPLOS ’25 与 arXiv 水印、加速比摘要 | 核对署名与版本 |
| [pdf:p2] | Sec. 1 | 搜索式 DLC 三大痛点、现有局限与动机 | 核对三项挑战 |
| [pdf:p3] | Sec. 1–2.2, Fig. 1 | 四条贡献与开源链接；Fig. 1 流程与优化区 | 看方法边界 |
| [pdf:p4] | Sec. 2.3–3, Table 1, Fig. 2 | Table 1 Orin 耗时；TLP 1.387%；Fig. 2 总览 | 核对耗时架构 |
| [pdf:p5] | Alg. 1–2, Sec. 4.1, Table 2 | Alg. 1–2 伪代码；Table 2 S1–S8 符号 | 核对伪代码 |
| [pdf:p6] | Fig. 3, Sec. 4.1 | Fig. 3 GEMM-ReLU 提取；6 项惩罚（修 `:=`） | 核对符号公式 |
| [pdf:p7] | Eq. (1), Sec. 4.2, Fig. 4 | Eq. (1) SA 延迟；Fig. 4 PaCM 10×23 特征 | 核对延迟网络 |
| [pdf:p8] | Sec. 4.2–5, Fig. 5, Table 3–4 | Fig. 5 MoA 动量公式；Table 3–4 负载 | 核对公式负载 |
| [pdf:p9] | Fig. 6, Sec. 5–6.1 | Fig. 6 4×6 在线/离线曲线；2k trials 设定 | 看收敛与缺失 |
| [pdf:p10] | Sec. 6.1, Fig. 7–8, Table 5–6 | Fig. 7 时间；Table 5；Fig. 8；Table 6 Roller | 核对高 trial |
| [pdf:p11] | Sec. 6.1–6.2, Fig. 9–11 | Fig. 9 框架；Fig. 10 Llama；Fig. 11 单算子 | 核对 splitK |
| [pdf:p12] | Sec. 6.3–6.4, Table 7–9, Fig. 12 | Table 7 耗时显存；Fig. 12 & Table 8–9 | 核对 TensorCore |
| [pdf:p13] | Sec. 6.4–6.5, Fig. 13–14, Eq. (2)–(3), Table 10 | Fig. 13 解码 5 算子；Eq. (2)–(3)；Table 10 | 核对 LSE 消融 |
| [pdf:p14] | Fig. 15–16, Table 11–13, Sec. 6.6 | Fig. 15 & Table 11；Fig. 16 & Table 12–13 | 核对消融数值 |
| [pdf:p15] | Sec. 6.6–8, Ack, Refs [1–6] | 离线 LSE 原理、相关工作、结论与致谢 | 查相关工作 |
| [pdf:p16] | References [6–41] | 参考文献第 6–41 条 | 溯源文献 |
| [pdf:p17] | References [41–53] | 参考文献第 41–53 条 | 溯源文献 |
