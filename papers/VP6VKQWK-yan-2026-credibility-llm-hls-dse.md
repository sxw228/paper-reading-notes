# Beyond Surrogate Accuracy: Credibility-Aware LLM-Guided Design Space Exploration for High-Level Synthesis

**作者**：Yujie Yan, Guanhua Chen, Yukang Chen, Jiaxin Huang, Jianyi Cheng, Keren Zhu
**出处**：ACM Transactions on Reconfigurable Technology and Systems (ACM TRETS, Just Accepted)
**年份**：2026
**DOI**：10.1145/3871844
**Zotero key**：VP6VKQWK

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** [pdf:p1–p4]：HLS pragma 空间极大（3mm 达 1.77e13），单次综合耗数十分钟至数小时，5 h 仅实测 50 点 [pdf:p18–p19]。AutoDSE 短预算覆盖窄；模型法（HARP、ProgSG、HGBO-DSE、HOLMES-HLS）在稀疏 OOD 区易因代理或方差失准误配预算；LLM 中心法（HLSPilot、LIFT、iDSE、MPM-LLM4DSE）依赖单次输出。LENS-HLS 重构闭环，仅代理与 LLM 同错时退化 [pdf:p2–p3 Tab. 1]。
- **方法机制** [pdf:p8 Fig. 2]：离线库 [3] 用于预训练与冷启动，在线实测更新 GP、可信度与 Prompt [pdf:p4]。冷启动先 6 层采样（性能 15%、边界 8%、聚类 25%、分布 22%、探索 13%、随机 17%）并用签名余弦去重（τ=0.95），再由 LLM 从 40 候选中精选 5 类种子 D0 [pdf:p8–p10] [pdf:p25]。**Stage 1**：内循环以 LLINBO 三策略（Transient、Justify、Constrained）混合 BO 与 LLM，LLM 依 5 模块自动填充模板及 Merlin 先验生成，在线冻结代理估延迟与 4 资源并累积池 C，GP 承担在线适应 [pdf:p10–p13]。**Stage 2**：CNRS 成对排序 C 按合法与非法 90% 比 10% 送 LLM；误差集 E 计 F1、双合法相对误差 ē 与 FP/FN 偏向；LLM 按硬拒绝（资源≥0.90、性能>1e9 或≤0）、可信度自适应（F1<0.5 放宽探索，F1>0.8 紧跟 CNRS，FP>FN 慎选 0.75–0.80 边界）与分层多样性选 K 点实测，Alg. 1 加 SafetyCheck，异常回退 NN_fallback [pdf:p13–p16]。每轮更新 Dt、GP、E、FOM 与定长摘要（Stage 1 限 16 配置；Stage 2 用定长统计） [pdf:p16–p17 Alg. 2]。
- **精确边界**：**已验证**：ACM TRETS Just Accepted（未赋卷期） [pdf:p1]；库 [3] 样本>10 的 37 核（空间 114–1.77e13；消融全集，余 10 核子集）；Merlin + Vitis 2021.1 + Alveo U200 @ 250 MHz，真值为 HLS 综合估计（无 post-P&R） [pdf:p3] [pdf:p18–p20]；LLM 仅测 Kimi-K2-0711-Preview（T=0.7）；单目标约束延迟最小化，另在 2mm 测资源 FOM [pdf:p29]。**前置**：Merlin 消解耦合（仅搜 PIPELINE、PARALLEL、TILE，派生 ARRAY_PARTITION 与展开） [pdf:p5]；需同族历史数据（70:15:15），换器件须重训，换原生 Vitis 或 Intel HLS 须重写先验并重训 [pdf:p11–p12]；DeepSeek-Coder-6.7B（23 层）仅作聚类示意 [pdf:p6–p7]。**未涵盖或未报告**：无应用级、DATAFLOW、post-P&R 及全集 Pareto [pdf:p18] [pdf:p31]；未与同期 LLM 框架及 ScaleHLS 同协议实测（LIFT 3.52× 存 Vitis 2020.2 对 2021.1、无资源约束、无搜索及 9 核差异） [pdf:p29–p30]；未报告 (ρ1,ρ2,ρ3)、βt、St、B、SafetyCheck 与资源 FOM 精确式、GP 核函数及重复方差 [pdf:p10–p11] [pdf:p16] [pdf:p29]。

## 2. 关键公式、实验配置与核心量化表

- **公式与配置**：BO Eq.(1)–(4) [pdf:p5–p6]；min f(p) s.t. gi(p)<0.8（4 资源） [pdf:p7 Eq. (5)]；去重 Eq.(6)–(7) [pdf:p9]；p_BO=min(t^2/(T+1),0.8)、UCB_LLM=μ+√βt·σ+σmax/t、条件 GP [pdf:p10–p11 Eq. (8)–(11)]；代理 f̂ [pdf:p12 Eq. (12)]；CNRS、E、F1、ē [pdf:p13 Eq. (13)–(17)]；FOM=−log10 f(p) 或 −999 [pdf:p16 Eq. (18)]；Speedup=AutoDSE/Method [pdf:p20 Eq. (19)]；A=∑Ur、T=L/250MHz、ADP=A·T [pdf:p27]。复用 HOLMES 代理同划分重训，全集固定超参；在线 5 h（AutoDSE 25 h），T_outer=5、K=10（50 次/核），由 Tab. 6 得 T_inner=3 [pdf:p18–p20] [pdf:p25]。

| 组 | 方法（核） | Arith. | Geo. | 结论与页码 |
| --- | --- | --- | --- | --- |
| 基线 | AutoDSE 25h、HARP+GA、HGBO、HARP+BO (10) | 1.00、0.25、0.73、0.79× | 1.00×、余未列 | 3 法劣于 AutoDSE [pdf:p20–p21] |
| 基线 | HOLMES 5h、LENS@1h、LENS@5h (10) | 2.13、2.15、2.83× | 未列、未列、1.56× | 1h 超 5h；5h +33% [pdf:p20–p22] |
| 消融 | LENS-HLS、-R、-B、-D (37) | 2.20、2.12、2.04、1.87× | 1.43、1.34、1.36、1.32× | 降 3.64、7.27、15.00% [pdf:p23] |
| 噪声 | LENS-B：0、5、10、20% (10) | 2.62、1.60、1.50、1.36 | 1.49、1.20、1.13、1.12 | 20% 降 −47.94%、−25.17% [pdf:p24] |
| 噪声 | LENS-HLS：0、5、10、20% (10) | 2.83、2.63、2.56、2.17 | 1.56、1.45、1.42、1.40 | 20% 降 −23.47%、−10.43% [pdf:p24] |

- **开销、案例与 ADP**：墙钟 4.99 h（HLS 92.06%、LLM 4.30%、代理 0.15%、余 3.49%） [pdf:p25 Tab. 5]；LLM 21 次全成（生成 15 占 85.05%），142,050 tok（114,025 入、28,025 出），估 RMB 5/核 [pdf:p25 Tab. 6]；池 60→100 时 R1–R5 Prompt 21,033–21,274 tok（波动 1.15%，峰 10,782），历史 28.41–29.07% [pdf:p26 Tab. 7]。三模式与 10 核 ADP：A 挖潜（3mm 覆盖 3.9e-11、DSP 0.12→0.35、17.24×、ADP 5.69×；trmm-opt 1.99×；fdtd-2d 1.45×；correlation 1.33×），B 结构（gemver-med 1.49×、ADP 1.48×；2mm 1.23×），C 饱和（atax-med、mvt-med 1.00×）；10 核 ADP 均增益 1.17×（4 升含 syr2k 1.16× 且 A 0.24→0.22 与 covariance 1.02×；3 平 1.00×；3 降：gemm-p 0.96×、trmm-opt 0.72×、fdtd-2d 0.71×） [pdf:p27–p28 Tab. 8–9]。2mm 资源 FOM：AutoDSE 5,389 cyc、A 1.23、ADP 26.5；延迟向 4,389 cyc（1.23×、ADP 1.22×）；资源向 4,789 cyc（1.13×、A 0.70 降 43%、DSP 0.65→0.33、ADP 1.98×） [pdf:p29 Tab. 10]。
- **原稿微差**：(1) [pdf:p6] 称 nw 分离，[pdf:p7 Fig. 1] 未标 nw（42 点标 12 核）；(2) [pdf:p21 Fig. 5] 图注仅述 arithmetic mean，图画双柱无值，基线几何均值未列；(3) [pdf:p27] 拆 ADP 为 4 升、3 平、3 降，[pdf:p28] 写 holds for seven of the ten kernels（含 3 平）；(4) [pdf:p18] 称 5 轮持续提升，[pdf:p21–p22 Fig. 6] 示 R4–R5 趋平 2.83×。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产与回查点 |
| --- | --- |
| [pdf:p1] | 首页：Just Accepted、DOI |
| [pdf:p2] | Sec.1：痛点与闭环 |
| [pdf:p3] | Tab.1 必查：10 框架（缺✓✗） |
| [pdf:p4] | Sec.1–2.1：两源历史、贡献 |
| [pdf:p5] | Sec.2.1–2.2：Merlin、Eq.1–3 |
| [pdf:p6] | Sec.2.2–2.3：Eq.4、nw 原句 |
| [pdf:p7] | Fig.1、Eq.5 必查：无 nw 标 |
| [pdf:p8] | Fig.2 必查：两阶段总图 |
| [pdf:p9] | Sec.3.3：6 层采样、Eq.6–7 |
| [pdf:p10] | Sec.3.3、4.1：种子、Eq.8–10 |
| [pdf:p11] | Sec.4.1：Eq.11、跨工具边界 |
| [pdf:p12] | Fig.3、Eq.12 必查：生成模板 |
| [pdf:p13] | Sec.4.2–4.3：CNRS、Eq.13–17 |
| [pdf:p14] | Fig.4 必查：过滤模板、阈值 |
| [pdf:p15] | Sec.4.3：过滤理由、Alg.1 原则 |
| [pdf:p16] | Alg.1、Eq.18 必查：SafetyCheck |
| [pdf:p17] | Alg.2 必查：闭环、16 截断 |
| [pdf:p18] | Sec.5–5.1：37 核非应用级 |
| [pdf:p19] | Tab.2 必查：37 核空间、配置 |
| [pdf:p20] | Sec.5.1–5.3：10 核、Eq.19 |
| [pdf:p21] | Fig.5 必查：双柱图注微差 |
| [pdf:p22] | Fig.6 必查：1h 越点、R4–5 平 |
| [pdf:p23] | Tab.3：37 核消融、噪声协议 |
| [pdf:p24] | Tab.4 必查：20% 噪声 2.17× |
| [pdf:p25] | Tab.5–6 必查：墙钟、RMB 5 |
| [pdf:p26] | Tab.7 必查：Prompt 演化 |
| [pdf:p27] | Tab.8 必查：3 模式、ADP 式 |
| [pdf:p28] | Tab.9 必查：10 核 ADP、7/10 |
| [pdf:p29] | Tab.10 必查：2mm 1.98× |
| [pdf:p30] | Sec.5.8、6：LIFT、ScaleHLS |
| [pdf:p31] | Sec.6、Refs：局限、[1]–[11] |
| [pdf:p32] | Refs：[12]–[31] |
| [pdf:p33] | Refs：[32]–[36]（末页） |
