# SNAC-Pack 2.0: Scaled-Out Surrogate Neural Architecture Codesign

**作者**：Jason Weitz, Dmitri Demler, Benjamin Hawks, Aaron Wang, Nhan Tran, Javier Duarte
**出处**：AutoML 2026（arXiv:2605.16138v3）
**年份**：2026
**DOI**：10.48550/arxiv.2605.16138
**Zotero key**：95HWVNZV

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** [pdf:p1–p3]：FPGA 部署受 LUT/DSP/BRAM/FF 与周期多维预算制约，且与结构、量化、剪枝耦合；既有 NAS 或仅优精度，或用 FLOPs/BOPs 弱代理（如 NAC），而环内完整 HLS/Vivado 综合需分钟至小时级。作者开源 **SNAC-Pack 2.0**（nac-opt），不提新 NAS 算法，统一分布式多目标 NAS、学习型代理、压缩与 hls4ml 部署 [pdf:p1–p2 Fig. 1]。
- **方法机制**：
  - **配置与前端**：单 YAML 配置全流程；可选 MCP 前端暴露工具给智能体（原生/远程/本地），文件访问限仓库根目录 [pdf:p2 Fig. 1]、[pdf:p4–p5 Sec. 3.3]。
  - **全局搜索**：Optuna + NSGA-II 演化前沿；每 trial 训练 TF/Keras 模型计验证指标与解析 BOPs，再以 rule4ml（内置 680k hls4ml FC/CNN 模型训练的 wa-hls4ml GNN，可替换）预估资源与周期 [pdf:p3]、[pdf:p4–p5]。四资源百分比均值为单一最小化目标（分项留日志）；多 worker/Slurm 节点经共享 SQLite 并行跑独立 trial [pdf:p5]。
  - **局部压缩与综合**：选点遍历位宽 (total, int)：转 QKeras QAT 预热后迭代幅度剪枝，每轮评指标、记稀疏度与有效 BOPs，并按 lottery-ticket 回卷权重（剪除清零、存活复原预热值），支持分层 k-fold；最后由 hls4ml 与 Vivado 得 post-route 真值 [pdf:p5 Sec. 3.2]。
- **精确边界条件（事实陈述）**：
  - **已验证范围**：仅验证两项科学 ML 全连接 MLP 任务（LHC 喷注五分类 on VU13P；超导量子比特 I/Q 二分类 on ZCU102），均用 Latency 策略 [pdf:p5–p9]、[pdf:p15–p16]。
  - **显式前置条件**：依赖 TF/Keras+QKeras（PyTorch 为未来工作）及预训练代理覆盖度；喷注案现代理-Vivado 延迟失配 [pdf:p3–p6]、[pdf:p9–p10]。
  - **未涵盖或未报告**：未测 CNN/GNN/Transformer；未报告综合后定点精度/保真度、选定位宽、稀疏度及选中模型具体架构（层数/层宽/激活/窗宽与起点）[pdf:p6–p9]；未报告目标时钟、WNS/TNS、功耗、上板实测与工具版本号；未报告代理/综合单次耗时对比、搜索方差、MCP 评测与样本量/划分比；Tab. 8 未单列 io_type [pdf:p5–p10]、[pdf:p16]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：无形式化推导或编号方程；文字度量：① 预估平均资源 = rule4ml 预测 LUT/FF/BRAM/DSP 百分比算术平均 [pdf:p4–p5]；② 有效 BOPs 按精度（全局）与稀疏度（局部）计算 [pdf:p4–p5]；③ 读出保真度 = 验证集二分类分配准确率（%）[pdf:p7]。
- **实验配置**：
  - **LHC 喷注五分类** [pdf:p5–p7]、[pdf:p15 Tab. 5–6]：hls4ml LHC 数据（8 最大 $p_T$ 粒子，5 类），沿用 Odagiu (2024) MLP 基线（50% 剪枝+8-bit）；对照 NAC（同预算，优 BOPs+精度）。全局（精度+资源+周期）：500 trials、5 ep、batch 128、种群 20、3-fold，单 A100 串行（全局 ~6 h，局部 ~8 h）。Tab. 5 空间：4–8 层、宽 16–128、ReLU/Tanh/Sigmoid、BN/LR/L1/Dropout；选 Opt. Acc.（Acc>0.638 最高）与 Opt. Res.（Acc≥62% 中 BOPs/资源/周期最低）。Tab. 6：预热 5 ep、10×10 ep 剪枝（20%）、位宽 {(32,16),(16,6),(8,3),(4,1)}；VU13P、io_parallel、Latency、RF=1。
  - **超导量子比特读出** [pdf:p6–p9]、[pdf:p16 Tab. 7–8]：微波 I/Q 二分类（Guglielmo 2025）；Baseline 起点 100 cc、宽 400 cc（800 维）。10 Slurm 节点×A100 并行 500 trials（50/节点）、5 ep、分层 3-fold、batch 128（每节点全局 ~3 h/局部 ~1.5 h，对比手调数月）。Tab. 7 空间：隐层 {2,4}、激活 {ReLU,LeakyReLU,None}、BN/None、2 层 head、窗宽 {25..400} 与起点 {0..725}（步长 25）；选最高保真度单点。Tab. 8：预热 20 ep、10×20 ep 剪枝（20%）、同 4 位宽；ZCU102、Latency、RF=8（io_type 未单列）。
- **核心量化表**（原值/单位/加粗；未单列综合后精度/保真度、位宽、稀疏度、时钟与功耗 [pdf:p6–p8]）：

**表 1：喷注（Tab. 1 [pdf:p6] + Tab. 2 VU13P [pdf:p7]）**

|Model|Acc%|BOPs|Res%|Est.cc|Lat[ns](cc)|II[ns](cc)|DSP|LUT|FF|BRAM|
|---|---|---|---|---|---|---|---|---|---|---|
|Baseline|63.77|25,916|7.10|183.74|105 (21)|5 (1)|262 (2.1%)|155080 (9.0%)|25714 (0.7%)|4 (0.1%)|
|Opt. NAC|63.81|7,904|3.60|62.69|125 (25)|60 (12)|**0**|54075 (3.13%)|12016 (0.35%)|8 (0.3%)|
|Opt. Acc.|**63.84**|8,352|3.12|72.24|140 (24)|70 (12)|**0**|57728 (3.34%)|12605 (0.36%)|**0**|
|Opt. Res.|62.30|**4,768**|**1.96**|**56.59**|**50 (10)**|**5 (1)**|**0**|**34472 (1.99%)**|**5061 (0.15%)**|**0**|

**表 2：量子比特（Tab. 3 + Tab. 4 ZCU102 [pdf:p8]）**

|Model|Fid%|BOPs|Res%|Est.cc|Lat[ns](cc)|II[ns](cc)|DSP|LUT|FF|BRAM|
|---|---|---|---|---|---|---|---|---|---|---|
|Baseline|**96.06**|3,487,250|0.79|948.67|19.35 (6)|16.1 (5)|**0**|15045 (5.49%)|3656 (0.67%)|**0**|
|Opt. SNAC|95.21|**1,026,048**|**0.61**|**810.36**|**12.9 (4)**|**12.9 (4)**|**0**|**6996 (2.55%)**|**2330 (0.43%)**|**0**|

- **原稿口径注记**：① Tab. 2 [pdf:p7] Opt. Acc. 为 140 ns(24 cc) 与 70 ns(12 cc)（约 5.83 ns/cc），另三行均 5.0 ns/cc，未释因；Tab. 4 [pdf:p8] 约 3.22–3.225 ns/cc 且未声明时钟。② 量子比特目标：Sec. 4.2 [pdf:p7–p8]、Fig. 3 [pdf:p9] 含 BOPs，Tab. 3 [pdf:p8] 未列。③ 图表：Sec. 4.2 [pdf:p8] 称 Fig. 3 均为保真度对单轴，实图 Fig. 3(a) [pdf:p9] 为资源对周期且 (b)–(d) 纵轴印 Accuracy；Tab. 2 [pdf:p7] 两行 II 同 5(1) 仅末行加粗；Fig. 1 [pdf:p2] 资源预估绘于精度评估前，与 Sec. 3.1 [pdf:p4] 略异。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|内容|回查场景|
|---|---|---|---|
|[pdf:p1]|首页/Sec. 1|标题、作者、AutoML 2026/arXiv、摘要|题录与贡献|
|[pdf:p2]|Fig. 1/Sec. 1–2.1|Codesign Hub 框图、开源库、NAS|双入口与闭环|
|[pdf:p3]|Sec. 2.1–2.3|硬件感知 NAS、rule4ml/wa-hls4ml|680k 训练集|
|[pdf:p4]|Sec. 2.4/3–3.1|AutoML、Optuna/NSGA-II、代理调用|接口与目标|
|[pdf:p5]|Sec. 3.1–3.3/4.1|资源均值、SQLite、QAT+剪枝、MCP|压缩与回卷|
|[pdf:p6]|Tab. 1/Sec. 4.1–4.2|喷注代理表、VU13P 配置、选点/失配|原值与耗时|
|[pdf:p7]|Tab. 2/Fig. 2|VU13P 实测表、喷注 4 图 Pareto|必查：周期微差|
|[pdf:p8]|Tab. 3–4/Sec. 4.2|量子比特代理与 ZCU102 表、Slurm|必查：Tab. 3 微差|
|[pdf:p9]|Fig. 3/Sec. 5|量子比特 4 图 Pareto、结论开篇|必查：Fig. 3(a)|
|[pdf:p10]|Sec. 5|结论与未来工作（校准/方差/PyTorch）|显式局限性|
|[pdf:p11]|致谢|费米实验室号、DOE/NSF/NERSC|资助与算力|
|[pdf:p12]|文献 1/3|A–H（Optuna/hls4ml/Guglielmo）|工具与基线|
|[pdf:p13]|文献 2/3|H–S（wa-hls4ml/rule4ml/Odagiu）|代理与基线|
|[pdf:p14]|文献 3/3|T–Z（Weitz 2025 NAC/AutoMMLab）|NAC 与智能体|
|[pdf:p15]|App. A.1/Tab. 5–6|喷注空间与局部/VU13P 配置|8 层与 io_parallel|
|[pdf:p16]|App. A.2/Tab. 7–8|量子比特空间与局部/ZCU102 配置|窗步长/缺 io_type|
