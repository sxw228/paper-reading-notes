# On Modeling Depths of Power Electronic Circuits for Real-Time Simulation – A Comparative Analysis for Power Systems

**作者**：Giovanni De Carne, Georg Lauss, Mazheruddin H. Syed, Antonello Monti, Andrea Benigni, Shahab Karrari, Panos Kotsampopoulos, Md. Omar Faruque
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 9, pp. 76–87
**年份**：2022
**DOI**：10.1109/oajpe.2022.3148777
**Zotero key**：DWXFPT5X
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子化电网实时仿真须权衡精度与耗时，且实时超步常源于系统规模而非单机复杂度 [pdf:p1–p3 Sec. I–II]。本文（IEEE PES 实时仿真任务组支持 [pdf:p1 Title]）提出五级变流器建模深度分层，量化动态精度与多机算力权衡，给出 CPU/FPGA 及电网场景选型指南 [pdf:p1–p2 Sec. I]、[pdf:p9–p10 Sec. VII]。

### 方法机制
1. **五级模型 (a)–(e)**：将跟网变流器拆为功率变换（红）、无源硬件（橙）与控制（蓝）[pdf:p2 Fig. 1]，递进构建五类模型 [pdf:p4–p5 Fig. 3]：**(a)** 开环一阶受控电流源（时间常数 $T_{eq}$，无 PLL，需全局相角）；**(b)** 含滤波器 $Z_f$、受控电压源 $mV_{dc}$、PLL 与电流环；**(c)** 并入前级功率控制，忽略直流母线（交直流解耦）；**(d)** 加入直流电容平均模型、直流电压环与原边功率受控电流源，半导体取周期平均电压并省 PWM；**(e)** 保留开关器件、PWM 信号 $S_{1,\dots,n}$、直流电容、LCL 滤波器及全部控制层 [pdf:p4 Sec. III]、[pdf:p10 App.]。
2. **双基准与平台选型**：单机以一次调频与对称三相 LVRT 用相对二范数误差 $E^J$ 评精度 [pdf:p3 Sec. II.C]、[pdf:p6–p8 Sec. V]；多机以 OP4510/RT-LAB 测 1–15 台并联归一化耗时 [pdf:p8–p9 Sec. VI]。对比 CPU（灵活高主频）与 FPGA（低延迟、高并行、支持 $<1$ μs 至 50 ns 步长，开发耗时且资源受限，常借 HLS 或多 FPGA）[pdf:p5 Sec. IV]，形成六类电网场景选型矩阵 [pdf:p9–p10 Table 4]。

### 精确边界条件
- **已验证范围**：10 kW / 400 V / 50 Hz / 750 Vdc 理想网侧单台跟网变流器一次调频（(a)–(d)）与 100 ms 对称三相 LVRT（(c)–(e)，0.7/0.3 p.u.）[pdf:p5–p8 Sec. V]；1–15 台并联在 OP4510 的归一化耗时扩展 [pdf:p8–p9 Fig. 11]。
- **显式前置条件**：多机算例刻意规避谐振与控制交互 [pdf:p3 Sec. II.A]；(a) 需全局相角且限远慢于电流环的动态 [pdf:p5 Sec. III]、[pdf:p9 Sec. VII.A]；0.3 p.u. 深跌耗尽直流电容致 $V_{dc}$ 低于交流峰值，(d)/(e) 失稳而 (c) 呈虚假稳定 [pdf:p7–p8 Sec. V.B.2]；CPU 运行 (e) 仅宜少量台数，开关频率 $>20$ kHz 或受极小寄生参数（如短电缆直流保护）主导时推荐 FPGA [pdf:p9 Sec. VII.A]。
- **本文未涵盖或未报告**：未建具体能源本体与开关热模型，共模效应注明尚未验证 [pdf:p4 Sec. III]、[pdf:p9 Sec. VII.A]；Table 4 中构网、无功、孤岛与故障电流无本文仿真验证 [pdf:p5–p10 Sec. V–VII]；未报告仿真步长、开关频率 $f_s$、调制与离散求解器、PLL 及调频下垂参数，亦无实测 FPGA 资源或 HIL 波形 [pdf:p5–p10 Sec. IV–App.]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **相对二范数误差** [pdf:p3 Eq. (1)]：$E^J = \|x_i^J - x_i^{J+K}\|_2 / \|x_i^{J+K}\|_2 = \sqrt{\sum_{i=1}^{N_s}(x_i^J - x_i^{J+K})^2} / \sqrt{\sum_{i=1}^{N_s}(x_i^{J+K})^2}$，$x_i$ 为电气量（以有功为例），$N_s$ 为步数，$J+K$ 为高 $K$ 级基准；原文举例 $E^J<1\%$ 可选 $J$ 级模型。
2. **周期平均电压** [pdf:p4 Eq. (2)]：$\bar{v}(t) = \frac{1}{T_s}\int_{\tau-T_s/2}^{\tau+T_s/2} S_{1,\dots,n}(\tau)V_{dc}\,d\tau$，$S_{1,\dots,n}\in\{0,1\}$ 为开关信号，$T_s$ 为开关周期。
3. **开环电流注入** [pdf:p4 Fig. 3(a)]：$I_s(s)=\frac{1}{1+T_{eq}s}I_s^*$，$T_{eq}=20$ ms [pdf:p10 Table 5]。

### 实验配置
- **变流器参数（LCL 滤波器 $Z_f$，PI 按 [31] 整定）**[pdf:p10 Table 5]：$P_n=10$ kW，$V_n=230$ V（电网 $U_{\text{LL}}=400$ V、50 Hz [pdf:p5–p6 Sec. V]），$V_{dc}=750$ V；$L_c=0.85$ mH，$R_c=0.1$ Ω，$L_g=0.5$ mH，$R_g=0.1$ Ω，$C_f=5.5$ μF，$R_f=2$ Ω，$C_c=5$ mF；电流 PI $=2.5/150$ p.u.，功率 PI $=5/200$ p.u.，直流 PI $=0.7/135$ p.u.，$T_{eq}=20$ ms。
- **工况与平台**：理想三相电压源；一次调频 0–10 s [pdf:p6 Fig. 4]；FRT 设定有功 0.5 p.u.、无功 0 p.u.，$t=0.3$ s 跌落 100 ms（Case 1 至 0.7 p.u.，Case 2 至 0.3 p.u.）[pdf:p6–p8 Sec. V.B]；OP4510/RT-LAB 取连续 100 步耗时，1–15 台经 0.1 Ω 并联，步长与 CPU 配置未报告 [pdf:p8 Sec. VI]。

### 核心量化表

**Table 1（环节）[pdf:p4 Table 1] 与 Table 4（推荐：✓适用 ✗不适 ○无需）[pdf:p10 Table 4]**

|模型|电流|PLL|功率|直流|开关|调频|无功|构网|孤岛|FRT|故障|
|---|---|---|---|---|---|---|---|---|---|---|---|
|(a)/A|✓|✗|✗|✗|✗|✓|✗|✗|✗|✗|✗|
|(b)/B|✓|✓|✗|✗|✗|✓|✓|✗|✗|✗|✗|
|(c)/C|✓|✓|✓|✗|✗|✓|✓|✓|✓|✗|✗|
|(d)/D|✓|✓|✓|✓|✗|○|○|✓|✓|✓|✗|
|(e)/E|✓|✓|✓|✓|✓|○|○|○|○|✓|✓|

**Table 2（调频 $E^J\%$）[pdf:p6 Table 2] 与 Table 3（FRT Case 1 $E^J\%$）[pdf:p7 Table 3]**（行=基准，列=待评；Case 2 失稳未报）

|调频|(a)|(b)|(c)|FRT1|(b)|(c)|(d)|
|---|---|---|---|---|---|---|---|
|(b)|1.09|—|—|(c)|702.9|—|—|
|(c)|2.37|1.47|—|(d)|709.7|78.0|—|
|(d)|2.28|1.37|0.10|(e)|707.4|66.3|18.3|

**OP4510 算力扩展（1–15 台）**[pdf:p8–p9 Sec. VI]：单台 (e) 基准 2.61 μs（归一化=1）；(e) 增数台即非线性陡增，约 4–5 台超纵轴上限 20；(b)/(c)/(d) 抛物线近重合（控制复杂度几无耗时增量）；(a) 最缓，相对其他平均模型具 3 倍加速因子（单点值原稿未制表）。

**原稿口径微差**：① Fig. 3 仅绘 (a)–(e) 五图，图注误列 (a)–(f) 并写不存在的 (f) [pdf:p4 Fig. 3]；② Eq. (2) 下文误称周期 $T_s$ 为 switching frequency 且积分限与变量同用 $\tau$ [pdf:p4 Eq. (2)]，Sec. VII.A 字面称 “ratio between switching frequency and real time simulation time-step is higher than 10” [pdf:p9 Sec. VII.A]；③ Table 2/3 未明示 $x_i$ 与 $N_s$，Table 2 止于 (d)，Table 3 含 (b) 但 Fig. 5–7 未绘 (b) [pdf:p6–p7 Table 2–3]；④ Sec. I 漏提 Sec. VI [pdf:p2 Sec. I]，FRT 曾误拼 FTR [pdf:p3 Sec. II.B]，文本层缺失全部 5 表及 Ω/✓/✗（已由页图补齐）[pdf:p4 Table 1]、[pdf:p6–p8 Table 2–3]、[pdf:p10 Table 4–5]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页与资产|展示内容|建议直看场景|
|---|---|---|
|[pdf:p1 Title / Sec. I]|书目元数据、任务组资助与引言|核对作者单位与 DOI|
|[pdf:p2 Fig. 1–2 / Sec. I–II]|红/橙/蓝分层框图与多机馈线拓扑|查证模块分层与多机拓扑|
|[pdf:p3 Eq. (1) / Sec. II–III]|文献综述与误差公式 $E^J$|核对 $E^J$ 定义与 1% 示例|
|[pdf:p4 Fig. 3 / Table 1 / Eq. (2)]|五级电路、Table 1 与平均电压式|必看：核对电路、原表与图注错位|
|[pdf:p5 Sec. III–V.A]|(a)–(d) 机理与 CPU/FPGA 综述|查证 HLS、50 ns 文献引据|
|[pdf:p6 Fig. 4 / Table 2]|一次调频波形与 Table 2 误差表|必看：查重合度与 Table 2 原数|
|[pdf:p7 Fig. 5–7 / Table 3]|FRT Case 1 波形与 Table 3 误差表|必看：查 (e) 纹波、(d) 包络与原表|
|[pdf:p8 Fig. 8–11 / Sec. VI]|FRT Case 2 失稳与 1–15 台算力曲线|必看：查直流崩塌与 Fig. 11|
|[pdf:p9 Sec. VI–VII.B]|算力结论、CPU/FPGA 阈值与工况分述|核查 $>20$ kHz 与共模未验证原文|
|[pdf:p10 Table 4–5 / Sec. VIII]|推荐矩阵、变流器全参、结论与 Refs 1–17|必看：核对 Table 4 与 Table 5 原表|
|[pdf:p11 Refs 18–31 / 作者简介]|后半参考文献与前 4 位作者简介|追溯 FPGA/多 FPGA 仿真引文|
|[pdf:p12 作者简介]|后 4 位作者简历与 IEEE 任职|核查作者背景与任务组任职|
