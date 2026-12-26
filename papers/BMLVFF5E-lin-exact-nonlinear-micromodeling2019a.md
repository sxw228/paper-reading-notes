# Exact Nonlinear Micromodeling for Fine-Grained Parallel EMT Simulation of MTDC Grid Interaction With Wind Farm

**作者**：Ning Lin, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 66, No. 8, pp. 6427–6436
**年份**：2019
**DOI**：10.1109/tie.2018.2860566
**Zotero key**：BMLVFF5E
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
PSCAD/EMTdc 等系统级 EMT 工具采用固定电阻二态开关模型（TSSM）或聚合模型，缺失开关过冲、反向恢复、门极驱动效应及精确损耗/结温；SaberRD/PSpice 等器件级工具在 CPU 上求解大规模 MMC 极慢且易发散（单相 11-L 即不收敛）[pdf:p1]、[pdf:p7]。本文面向海上风场（OWF）接入的 CIGRÉ B4 多端直流（MTDC）电网，提出改进非线性行为级电热模型（NBM）、细粒度分割与 GPU 动态并行仿真框架 [pdf:p1–p2]、[pdf:p6]。

### 方法机制
- **风场与 MTDC 双层解耦**：CIGRÉ B4 含 3 个直流系统（DCS1–3）、11 个换流站与 5 个风场（OWF1–5）[pdf:p2]。DFIG 用 α–β 4 阶磁链方程，整流站 MMC 用 d–q 控制与含 AVG/BC 的载波移相控制（PSC），并在电机端口及 PCC（乘风机数 ND）设双层 V–I 受控源解耦 [pdf:p2–p3]。
- **MMC 分割与改进 NBM 电热模型**：利用相邻步长 Δt 内桥臂电流近似恒定，以 V–I 耦合拆分各桥臂 N 个子模块（SM）为独立子电路，步进交换 ΣvSM 与桥臂电流 Js [pdf:p3]。原 IGBT(5 节点)+二极管(3 节点)共 6 节点，半桥 SM（HBSM）10 节点；剥离致发散的 rtail–Ctail 为独立 RC 子电路直接算 itail，特定工况可省反向恢复仅留 NLD，HBSM 降至 8 节点 [pdf:p3–p4]。系统级用梯形法、非线性器件用后向欧拉+Newton–Raphson（N–R）迭代，功耗经 Zth–Te 热网求结温 [pdf:p3–p5]。m 只并联器件同电位分组缩放不增节点；全桥 SM（FBSM）正常工况略去恒关断的第 4 只 IGBT，由 15 降至 13 节点 [pdf:p4–p5]。
- **GPU SIMT 与动态并行**：单 SM 映单 CUDA 线程独立做 N–R 迭代；外核 `Kernel0` 封全网，主机仅起止各一次单向 Memcpy，每步串行启动 7 子核（控 3 核：Outer-Loop/PSC-AVG/PSC-BC；电 4 核：DC Line/DC Yard/MMC Linear/MMC SM），核间靠全局内存交互 [pdf:p5–p6]。

### 精确边界条件
- **已验证范围**：① 器件级（对照 SaberRD）：BSM300GA160D 单相 9-L MMC（8 kV、死区 5 μs、Rg=10/15 Ω、Vg=±15 V 及 15/0 V）开关瞬态与结温，及 5-L–33-L 耗时（100 ms/100 ns）[pdf:p6–p7]；② 模型对比（对照 PSCAD）：9-L NBM vs TSSM1（20 μs）/TSSM2 [pdf:p7]；③ 系统测试（对照 PSCAD）：DCS1 100 台 2 MW DFIG 风速 11→8 m/s、t=3 s 极间故障 F1（HBSM/FBSM）及 11 站潮流 [pdf:p7–p8]；④ 算力基准：全网 51-L–401-L（HBSM/FBSM）1 s/200 ns 耗时对照 1/20 核 CPU [pdf:p8–p9]。
- **显式前置条件**：GPU 算力 > `sm_35`（动态并行）[pdf:p6]；步长内桥臂电流近似恒定且用 100/200 ns 小步长 [pdf:p3–p4]、[pdf:p7–p8]；风场同质聚合、m 器件均流同电位、FBSM 正常工况第 4 只 IGBT 恒关断 [pdf:p2–p5]。
- **本文未涵盖或未报告**：属离线加速（非实时），无硬件实测 [pdf:p8–p9]；未报 N–R 收敛阈值/迭代次数、m 取值、CUDA 网格/块配置、显存与浮点精度；未列 Is/Vb/Cge/Ccg/Cce/a2/b2/Zth/Te 数值及线路长度与 Cd-E1 内部电路 [pdf:p4–p9]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **DFIG 方程** [pdf:p2 Eq.(1)–(7)]：Φ̇=AΦ+BU，I=CΦ，Te=1.5Pp(ΦαsIβs−ΦβsIαs)，ωr=∫(P/J)(Te−Tm)dt（式 (6) 印 Pp，式 (7) 印 P）。
- **IGBT 与二极管** [pdf:p4 Eq.(8)–(17)]：imos 分关断(0)、导通(a2·vd^(z+1)−b2·vd^(z+2))与暂态((vcge−Vt)²/[a1+b1(vcge−Vt)])三段并线性化为 Gmosvd、Gmosvcge 与 Imoseq；itail=(vtail/rtail−imos)irat（vtail/rtail>imos，否则 0；注：式 (12) 首行印 `vtail/rtail d imos`）。二极管 Id=Is(exp(Vj/Vb)−1) 线性化为 Gj 与 Ijeq，反向恢复电流源 ir 由 rLd–Ld 电压乘 Kr 控制（注：式 (16) 正文拼作 `conductor` 且电导印 GLd=Ld/Δt）。
- **HBSM 方程** [pdf:p5 Eq.(18)–(20)]：USM=GSM⁻¹·JSM，8×8 阵 GSM 由 GC、上开关 m·GS(5×5) 与接地后下开关 m·GS(4×4) 叠加（注：式 (18) 第二项三零块均印 `0_{3×3}`，Fig. 7(b) 框内简印 `U=G·J`）。
- **平台与参数**：Nvidia Tesla V100（5120 CUDA 核，16 GB HBM2）对照 Win10 64-bit、2.20 GHz 20 核 Xeon E5-2698 v4 / 128 GB RAM（OpenMP、SaberRD、PSCAD）[pdf:p6]。主参数：BSM300GA160D（Vt=6.3 V, von=0.8 V, rtail=1 μΩ, Ctail=10 F, rg=5 Ω, irat=0.05, Kr=9874）；MMC（Cdc=100 μF, C=N·100 μF, Lu,d=0.1 p.u.，270/135 kV）；DFIG（2 MW, 50 Hz, 690/2070 V）；直流线（12.1 mΩ, 0.1 mH, 0.3 μF/km）[pdf:p9]。

### 核心量化表

**表 1：单相 NBM-MMC 耗时与加速比（100 ms，Δt=100 ns；文本层缺，p7 图核验）**[pdf:p7 Table I]
> SP1=SaberRD/CPU1，SP2=SaberRD/GPU，SP3=CPU1/GPU；11-L 起 SaberRD 不收敛。正文叙述 9-L 约 1700 s/18×/11×，表值精确为 1720 s/17.5/10.5 [pdf:p7]。

| 电平 | SaberRD(s) | CPU1(s) | GPU(s) | SP1 | SP2 | SP3 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 5-L | 709 | 56.2 | 159.1 | 12.6 | 4.5 | 0.35 |
| 7-L | 1240 | 80.3 | 159.8 | 15.4 | 7.8 | 0.50 |
| 9-L | 1720 | 98.4 | 163.7 | 17.5 | 10.5 | 0.60 |
| 11-L | – | 121.2 | 163.3 | – | – | 0.74 |
| 21-L | – | 260.3 | 206.0 | – | – | 1.26 |
| 33-L | – | 368.9 | 238.4 | – | – | 1.55 |

**表 2：CIGRÉ B4 全网 11 站耗时与加速比（1 s，Δt=200 ns；文本层缺，p9 图核验）**[pdf:p8–p9 Table II]
> 原文指出 PSCAD/EMTdc 即使用简化模型也无法完成全网仿真 [pdf:p9]。

| 电平 | 1核CPU HB/FB(s) | 20核CPU HB/FB(s) | V100 HB/FB(s) | SP1(vs1核) | SP2(vs20核) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 51-L | 2.29e5/4.03e5 | 2.64e4/5.31e4 | 901/908 | 254/444 | 29.3/58.5 |
| 101-L | 4.42e5/8.96e5 | 5.81e4/1.12e5 | 957/957 | 462/936 | 60.7/117 |
| 201-L | 9.47e5/2.13e6 | 1.14e5/2.26e5 | 1215/1218 | 779/1749 | 93.8/186 |
| 401-L | 2.25e6/4.51e6 | 2.31e5/4.59e5 | 1728/1729 | 1302/2608 | 134/265 |

**验证指标与原稿口径注记**：① 9-L 稳态 190 A 下 PSCAD TSSM1（20 μs）较 NBM 差 ΔI=6 A；结温 S2 峰 135 °C、S1 稳态 67.5 °C；Fig. 12 原稿图题将 (c) 结温与 (d) 模型对比互换，实图与正文均为 (c) 电流、(d) 结温 [pdf:p7]。② DCS1 风速 11→8 m/s：转速 188→137 rad/s，站功率 200→约 76 MW，逆变站直流电压暂降至 199 kV；单机功率 Fig. 13(a) 标 1.995/0.769 MW，Fig. 13(e) 及正文记 1.96/0.76 MW [pdf:p7–p8]。③ F1 故障下 FBSM 归零而 HBSM 电流逾 10 kA；全网稳态潮流（GPU vs PSCAD）：DCS1(±100 kV) Cm-A1 197.8(198.0) MW；DCS3(±200 kV) Cb-A1/B1/B2 合计 892 MW（441.2/291.4/159.4 vs 442.4/289.1/160.1 MW），Cd-E1 送 100(100) MW；DCS2(±100 kV) Cm-B2/B3 收 257.8/636.4(256.2/638.0) MW [pdf:p8]。④ FBSM 口径：III-B 称略去第 4 只 IGBT 降为 13 节点（Fig. 6(b)），III-C-b) 文字另称 FBSM 核调用器件函数 4 次 [pdf:p5]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 关键资产 | 页面内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题头, Abstract, Sec. I | 元数据、DOI；TSSM 与 CPU 瓶颈 | 核对元数据与立题 |
| [pdf:p2] | Fig. 1; Eq.(1)–(7) | CIGRÉ B4+OWF 拓扑；DFIG 矩阵 | 核查站号与电机方程 |
| [pdf:p3] | Fig. 2–5 | 控制、双层 V–I 解耦、SM 分割与 NBM | 核对接口与剥离电路 |
| [pdf:p4] | Eq.(8)–(17) | IGBT/二极管离散、降节点与 m 分组 | 核验式 (12)/(16) 排印 |
| [pdf:p5] | Fig. 6–7; Eq.(18)–(20) | HBSM/FBSM 节点与导纳；SIMT 核图 | 核查节点与 8×8 阵 |
| [pdf:p6] | Fig. 8–10; Sec. IV-A | 动态并行 `Kernel0`、7 子核、硬件平台 | 核查调度与平台规格 |
| [pdf:p7] | **Table I**; Fig. 11–12 | 单相 5–33-L 耗时（文本缺）；波形/结温 | 核对表 I 与 Fig. 12 错位 |
| [pdf:p8] | Fig. 13–15 | 风速跌落、F1 故障对比、全网潮流 | 核查标值与各站 MW |
| [pdf:p9] | **Table II**; Appendix | 全网 51–401-L 耗时（文本缺）；附录参数 | 核对表 II 与附录参数 |
| [pdf:p10] | Ref.[15–27]; 作者简介 | 后半参考文献与作者履历 | 追溯 [19],[20],[25],[26] |
