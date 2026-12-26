# Digital Twin-Based Online Health Monitoring of Power Electronics Systems With Self-Evolving Compensators and Improved Parameter Identification Capability

**作者**：Yi-Hua Liu, Zong-Zhen Yang, Min-Chen Liu
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, Vol. 13, No. 3, pp. 2725–2737
**年份**：2025
**DOI**：10.1109/jestpe.2024.3495017
**Zotero key**：6PJE7G7J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：Buck 数字孪生（DT）在线健康监测面临两难点：① 元启发算法辨识 (L, C, RC, Rdson, RL) 时，导通态 Rdson 与 RL 串联且阻值小，对 (vo, iL) 影响难区分，误差与方差极大 [pdf:p2]、[pdf:p6]；② 既有 DT 仅识别电容老化或告警，缺依辨识值在线重调补偿器的闭环机制 [pdf:p2]、[pdf:p10]。
- **方法机制**：
  1. **闭环 DT**：DSP 将同一门极信号送入物理 Buck 与虚拟 DT；以负载阶跃实测与仿真 (vo, iL) 均方误差辨识 5 参数；状态空间以 RK4 求解，串接分压低通采样与欧拉离散 PID [pdf:p2–p3 Eq. (1)–(7)]。
  2. **两阶段 PSO**：对比 PSO/GWO/DA 确认 PSO 最优 [pdf:p4–p6]；交替闭环 [pdf:p7 Fig. 8]：PSO_1 做 5 维粗估；Stage 1 固定所估 L，取 2–3 稳态周期均值 (Vin, Vo, IL) 及 iL 升降斜率，由关断/导通态 KVL 解析算 RL、Rdson [pdf:p7 Eq. (21)–(22)]；Stage 2（PSO_m, m≥2）固定 RL、Rdson，降为 3 维 PSO 围绕上轮最优重估 (L, C, RC)，直至两轮间 Rdson、RL 变化均 <3% [pdf:p7–p8]。
  3. **自演化补偿器**：按辨识退化 C、L，取 fc 为 fsw 的 5%–15%，极零点对消置 ωz1=ωz2=1/√(LC)，按 ωp0=1 处环路增益缺口求 ωp0 并更新 KP、KI、KD [pdf:p10–p11 Eq. (23)–(28)]。
- **精确边界条件**：
  - **已验证范围**：单相 Buck 阶跃辨识；三算法 20 次对比与两阶段 5 轮收敛；仿真 12 位 ADC 量化及 1–10 倍噪声抗扰；TI LAUNCHXL-F280049C 硬件 3 组电容辨识与 PID/PI 瞬态实测 [pdf:p5–p12]。
  - **显式前置条件**：忽略二极管压降（VD=0），仅建 D∈{0,1} 两态 CCM 模型 [pdf:p2–p3]；需负载阶跃与 2–3 稳态周期 diL/dt，默认 Vin、R 已知 [pdf:p5]、[pdf:p7]；自演化仅验电容退化，Type III/MPC/模糊控制留待后续 [pdf:p10]。
  - **本文未涵盖或未报告**：宿主机平台、步长 h、采样率、点数 N 及挂钟耗时（仅计评估次数） [pdf:p3]、[pdf:p8]；算法超参数（w/c1/c2、DA 权重与边界）、采样阻容（R1/R2/Rf/Cf）、具体 fc 及调参前后 KP/KI/KD [pdf:p3–p5]、[pdf:p11]；PI 调参式 [pdf:p11]；DSP 与 DT 通信时延及无扰切换；硬件仪器标定真值，及独立变 Rdson/RL/L 或真实热电老化 [pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 状态空间与闭环（VD=0，[pdf:p2–p3 Eq. (1)–(7)]）：diL/dt=-(A/L)iL-Rvc/[L(Rc+R)]+[Dvin-(1-D)VD]/L，dvc/dt=(RiL-vc)/[C(Rc+R)]，vo=R(RciL+vc)/(Rc+R)，A=DRdson+RL+RcR/(Rc+R)；经一阶分压低通采样 vad 与欧拉离散 PID 控制量 vc（与电容电压同符号）比 vtri 得 D；目标 fobj=(1/N)∑[(vo,i-vop,i)²+(iL,i-iLp,i)²]。
  - KVL 与自演化 [pdf:p7 Eq. (21)–(22)]、[pdf:p10–p11 Eq. (23)–(29)]：OFF 态 RL=(-LdiL/dt-Vo)/IL，ON 态 RL+Rdson=(Vin-LdiL/dt-Vo)/IL；ωz1=ωz2=1/√(LC)，Greq=0 dB-||Gloop(j2πfc)||_(ωp0=1)，ωp0=10^(Greq/20)，KP=ωp0(ωz1+ωz2)/(ωz1ωz2)，KI=ωp0，KD=ωp0/(ωz1ωz2)；Evaluation=∫e(t)dt（无单位）。
- **实验配置**：Buck 标称 Vin=40 V、Vo=30 V、fsw=100 kHz、Ro=45/4.1 Ω（0.06 s 10%→满载）、L=150 μH、C=660 μF、RC=0.05 Ω、Rdson=0.06 Ω、RL=0.03 Ω；DSP TI LAUNCHXL-F280049C（TMS320F280049C） [pdf:p5 Table I]、[pdf:p6 Fig. 6]。评估次数 50 000（100×500，20 次）降至 20 000（100×100+4×50×50，-60%） [pdf:p8]。抗扰叠 12 位 ADC 量化（3.6 mA/7.3 mV）及 1–10 倍噪声，各 20 次 [pdf:p8–p9]。

| 测试项 | 核心定量结果（序：L μH, C μF, RC Ω, Rdson Ω, RL Ω） | 来源 |
|---|---|---|
| GWO/DA | L/C/RC 均误 <5%；Best(Rdson,RL)：GWO(0.1000,0)、DA(0,0.0713)；Mean/Std：GWO(0.0522/0.0413,0.0352/0.0289)、DA(0.0385/0.0401,0.0446/0.0286) | [pdf:p6 Table II] |
| PSO | Best(149.84,661.63,0.0501,0.0786,0.0165)；Mean(149.83,661.67,0.0501,0.0603,0.0293)；Std(2.08e-7,9.16e-7,0.00015,0.0376,0.0263) | [pdf:p6 Table II] |
| 两阶段 | PSO_1(149.67,662.36,0.0503,0.0993,0.0020)→PSO_4(...,0.0627,0.0281)→PSO_5(149.98,660.92,0.0500,0.0609,0.0293)；Rdson/RL 误 1.5%/2.3%（较 PSO Best 降 29.5%/42.7%） | [pdf:p8 Table III] |
| 抗扰 | 纯 PSO：Rdson/RL 最大误 31.7%/44.6%、均误 11.8%/16.7%、均 Std 39.1/23.4 mΩ；两阶段：最大误 ≤0.35%，最大 Std RC=6e-5 | [pdf:p9 Fig. 11–12] |
| 三电容 | C1(660)/C2(600)/C3(528 μF)：L 150.0/149.8/149.9，C 660.9/600.5/528.7，RC 50.6/55.3/60.2 mΩ，Rdson 60.9/60.3/60.1 mΩ，RL 29.2/29.3/29.0 mΩ；ΔVo/ΔIL RMSE 0.061/0.034、0.060/0.032、0.053/0.030（无单位） | [pdf:p10 Table IV] |
| 自演化 | 误差面积：PID@600 μF 74.432→70.927(-4.7%)；PID@528 μF 76.673→68.511(-10.6%)；PI@528 μF 88.397→79.171(-10.4%) | [pdf:p11–p12 Fig. 13–14] |

> **原稿口径微差**：① Table II L,C 标 μH/μF 但 Std 为 H/F 量级 [pdf:p6]；② p8 称 PSO_1 误 RL=65.5%/Rdson=33.3%/RC=0.20%，Table III 实数对应 Rdson=65.5%/RL=93.3%/RC=0.60% [pdf:p8]；③ 两阶段 Rdson/RL Std：p2 为 1.3e-5/8.6e-6，p12 为 6.3e-6/1.3e-5 [pdf:p2]、[pdf:p12]；④ 正文称 1–10 倍 ADC 噪声，Fig. 11–12 横轴标 1%–10% noise [pdf:p9]；⑤ 摘要/结论称耗时减超/最高 60%，正文仅计评估次数减 60% [pdf:p1]、[pdf:p8]、[pdf:p12]；⑥ Table I/Fig. 13–14 为 30 V，Fig. 6(b)/Fig. 9 稳态 vo 约 28 V [pdf:p5–p6]、[pdf:p8]、[pdf:p11]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 刊期与摘要量化（含重复句）；核题录口径 |
| [pdf:p2] | Sec. I–II-A、Eq. (1) | 5 条贡献与 Buck 状态方程 |
| [pdf:p3] | Fig. 1–2、Eq. (2)–(7) | 导通/关断电路、DT 框图、采样/PID 与目标式 |
| [pdf:p4] | Fig. 3–4、Eq. (8)–(13) | PSO/GWO 流程图与更新式 |
| [pdf:p5] | Fig. 5、Table I(图)、Eq. (14)–(20) | DA 流程/公式与 Buck 规格表（文本缺表） |
| [pdf:p6] | Fig. 6–7、Table II(图) | F280049C 实物、阶跃波形、20 次表与 ANOVA |
| [pdf:p7] | Fig. 8、Eq. (21)–(22) | 两阶段 PSO 流程图（5D→KVL→3D）与 KVL 式 |
| [pdf:p8] | Table III(图)、Fig. 9–10 | 5 轮收敛表、DT/物理波形叠合图、散点与 ADC |
| [pdf:p9] | Fig. 11–12、Sec. III-D | 纯 PSO 与两阶段噪声误差/Std 三维柱图 |
| [pdf:p10] | Table IV(图)、Eq. (23)、Sec. IV | 三电容辨识与 RMSE 表、自演化与 PID 传函 |
| [pdf:p11] | Eq. (24)–(29)、Fig. 13–14 | 极零点对消式、误差面积与 600/528 μF 波形 |
| [pdf:p12] | Sec. IV–V、Ref. [1]–[24] | PI 总结、结论汇总（含 Std 口径）与引文 |
| [pdf:p13] | Ref. [25]–[50]、作者简介 | 后 26 篇引文（含 [27][39]）与作者履历 |
