# Use of efficient task allocation algorithm for parallel real-time EMT simulation

**作者**：Boris Bruned, Pierre Rault, Sébastien Dennetière, Ian Menezes Martins
**出处**：Electric Power Systems Research, Vol. 189, 106604
**年份**：2020
**DOI**：10.1016/j.epsr.2020.106604
**Zotero key**：48FKD8EU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不含对标评价或审稿批判；涉及立论评估或课题对标时，须回查下表源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：多核实时 EMT 仿真分任务分离与映射（TAP，NP-complete）两步，单核超步即失稳。本文首次面向 TSO 大网、LP 精确解与工业 HIL 评估多级递归二分（Multilevel RB）性能 [pdf:p1–p2 Sec. 1–2.2]。

**方法机制**：① **分离**：长线按延时解耦，无延时段用补偿法/MATE、Hybrid 或 Node Tearing（BBD），均于 HYPERSIM 测试 [pdf:p1–p2 Sec. 1, 2.1]。② **映射**：以任务网作源图 SG、架构作目标图 TG，最小化跨核通信权和并以负载不均衡率（LIR）δ 作弱约束 [pdf:p2 Sec. 2.3.2]。Scotch 经 7 步：外层粗化（5000 点）→ RB → 内层粗化（120 点）→ GPA 二分 → 内/外反粗化 → Balance 末加 Exactifier（EX）控 LIR [pdf:p3–p4 Sec. 3.1.1, Fig. 2]。③ **调优**：映射后校核步长、超步增核易致冗余或无解，靠降 δ、定制 Specific（Quality+EX、降外层下界、增 GPA 迭代）与每核 10 次种子迭代缓解 [pdf:p4–p5 Sec. 3.1.2–3.2]。④ **验证**：建严格步长布尔 LP 求 Pareto 前沿 [pdf:p5–p6 Sec. 3.3]，于三端 HVDC HIL 测实时耗时 [pdf:p6–p8 Sec. 4]。

**精确边界**：① **已验证**：法国 400 kV（460 任务）与 400+225 kV（1510 任务，3486 母线/1056 线/274 变）；802 任务网（2052 边，332 母线/513 线/42 变，下限 16 核）；35 母线（103 任务/3 核，约 10⁴⁹ 组合）LP；三端 ±320 kV HVDC（85 任务、30 μs）稳态与 200 ms 故障 HIL [pdf:p2–p8 Sec. 2.4–4]。② **前提**：第 3–4 节限同构架构；“通信可忽略、均衡优先”未必适用高延时异构；种子不保必有解；预估误差致 Quality 在 HIL 超步 [pdf:p3 Sec. 2.4]，[pdf:p4–p5 Sec. 3.2.3]，[pdf:p6–p7 Sec. 4.2–4.3]。③ **未报告**：Specific 粗化下界与 GPA 迭代数；LP 耗时及大网解；Var 单位；HIL 任务预估耗时与 FPGA 资源 [pdf:p3–p7 Sec. 2.4–4.2]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：A\* 择 g(n)+h(n) 增量最小分支 [pdf:p2 Sec. 2.3.1]；图划分目标 $\min\sum_i w_i|\rho_i|$（wᵢ 边权，ρᵢ 映射路径边集），0<δ≤1 [pdf:p2 Eq. (1)]。布尔 LP 用 $x_{ij},\rho_{ij}^{kl}\in\{0,1\}$ [pdf:p5 Eq. (2)–(6)]：
$$\min LIR+CC,\ LIR=\frac{1}{T}\sum_j|\bar{T}-\frac{1}{\mu}\sum_i t_i x_{ij}|,\ CC=\sum_{\{i,k\},j,l\neq j}w_{ik}\rho_{ij}^{kl}$$
s.t. $\forall i,\sum_j x_{ij}=1$；$\forall j,\sum_i t_i x_{ij}\le\mu$；$\forall\{i,k\},j\neq l,\rho_{ij}^{kl}\ge x_{ij}+x_{kl}-1$（T 总耗时、T̄ 核均耗时、μ 步长、tᵢ 任务耗时、wᵢₖ 通信权；原式未明示 T̄ 是否按 μ 归一化）。Pareto 前沿按 $\min_{\alpha+\beta=1}\alpha LIR+\beta CC$ 求解，欧氏距离原印 $\min_{p\in PF}(p-v)$（缺范数符）[pdf:p6 Eq. (7)–(8)]。

**实验配置**：主机 i7-4910MQ @ 2.90 GHz；异构 UV100（96 核，4 机箱×1/2 刀片×2 CPU×8 核，核/槽/刀片/机箱权 10/16/43/65）[pdf:p2–p3 Sec. 2.4]；对比 A\*、Scotch、Chaco（Lanczos+Bisection）、KaFFPa/E（strong）[pdf:p4 Table 2]；LP 用 190 核 AMPL+Xpress [pdf:p6 Sec. 3.3.2]；HIL 用 OP5031（32 核，2×Xeon E5-2697A v4 @ 2.60 GHz）跑 DEMO#2 三端环网（站 1 Model#2 CPU+FPGA 接 ABB，站 2/3 Model#3 CPU 接 Simulink，DCCB 接 ABB，线分 2 段并以 1 MHz 频变模型建模），200 ms 短缆故障隔离后恢复 ±320 kV [pdf:p6–p10 Sec. 4, Fig. 6–12]。

表 2.1 大网基准：UV100 40 μs [pdf:p3 Table 1] 与同构 400 kV [pdf:p4 Table 2]（Scotch: Bal.+δ=0.01; KaFFPa/E: strong）

|Instance|NbTask|Solver|NbProc|Comm|Var|Time(s)|
|---|---:|---|---:|---:|---:|---:|
|400(异)|460|A\*|16|15096|4.93|0.98|
|400(异)|460|Scotch|16|6960|0.14|0.06|
|400+225(异)|1510|A\*|79|148974|14.35|81.1|
|400+225(异)|1510|Scotch|79|123216|0.34|0.17|
|400(同)|460|Scotch|16|610|0.07|0.13|
|400(同)|460|Chaco|16|1256|3.04|0.001|
|400(同)|460|KaFFPa|16|510|1.30|0.20|
|400(同)|460|KaFFPaE|16|510|1.15|0.36|

表 2.2 802 任务网（同构 19 核、40 μs）LIR（T3）与种子（T4），各格按 Q/B/S 序 [pdf:p5 Table 3–4]

|表|δ|NbProc|NbIter|Comm|Var|Time(s)|
|---|---:|---|---|---|---|---|
|T3|0.25|19/-/18|∅|390/-/396|8.874/-/4.979|0.036/-/0.029|
|T3|0.10|18/18/18|∅|390/402/384|4.644/4.004/3.647|0.036/0.033/0.036|
|T3|0.01|17/17/17|∅|450/480/444|0.463/0.032/0.040|0.023/0.018/0.026|
|T4|0.25|18/19/18|26/32/21|372/396/396|6.435/12.13/5.417|0.257/0.202/0.167|

表 2.3 35 母线距 Pareto 距离（T5，正文称 10⁻⁴ 尺度）与 HIL（T6，30 μs, δ=0.01）[pdf:p6 Table 5–6]

|δ|Bal.|Spec.|Qual.|HIL|NbProc|Comm|Var|Time(s)|Max RT(μs)|
|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|
|0.25|3.30|6.37|3.30|Quality|6|375|18.47|0.0028|31.5|
|0.10|0.95|0.95|2.01|Balance|6|524|0.09|0.0029|24.0|
|0.05|6.37|6.37|6.37|Specific|6|522|0.27|0.0113|24.0|
|0.01|120000|120000|3.30|—|—|—|—|—|—|

**附录与注记**：附录含海缆（1000–1350 MW、XLPE 320 kV、铜 1800 mm²）与架空线（1000 MW/1751 A、ACSR 1274 mm²、40 km）1 MHz 矩阵 [pdf:p8–p10 Table 7–16]。口径微差：① T5 无乘数、正文述 10⁻⁴ 尺度，但 δ=0.01 处 Bal./Spec. 印 120000（Fig. 5 左上点）[pdf:p6 Fig. 5, Table 5]；② 海缆正文写 2 段 32/100 km，附录印 200/70 km [pdf:p7 Sec. 4.1]，[pdf:p8 Appendix]；③ Fig. 6 站 3 断路器印 S1.B3 [pdf:p7 Fig. 6]；④ T7 Rext2 重复（61.725 mm 对应 Rext3），ρ₃/ε₃ 互换；T9 Pole -/Core–Sheath 留空 [pdf:p9 Table 7, Table 9]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|元数据/Sec. 1|题名、RTE 作者、DOI、摘要引言|核元数据|
|[pdf:p2]|Sec. 2/Eq. (1)|分离、TAP、Eq. (1)、UV100|核 Eq. (1)|
|[pdf:p3]|Fig. 1/T1/3.1|400/225 kV 图、异构表、Scotch|核拓扑/权|
|[pdf:p4]|T2/Fig. 2/3.2|四求解器表、7 步图、超参调优|核 Fig. 2|
|[pdf:p5]|Fig. 3/T3–4/LP|802 网图、调参/种子表、Eq. (2)–(6)|核 LP 原式|
|[pdf:p6]|Fig. 4–5/T5–6|35 母线、Pareto 图、Eq. (7)–(8)|核 Fig. 5|
|[pdf:p7]|Fig. 6–9/Sec. 4|三端拓扑、HIL 照、耗时/通信波|核 Fig. 6/8/9|
|[pdf:p8]|Fig. 10–11/Sec. 5|恢复电压、结论、海缆截面|核 Fig. 10–11|
|[pdf:p9]|T7–11/Fig. 12|海缆矩阵、架空线图|核 T7/T9|
|[pdf:p10]|T12–16/Ref. 1–11|架空线矩阵、文献 1–11|复现架空线|
|[pdf:p11]|Ref. 12–42|参考文献 12–42|追溯模型源|
