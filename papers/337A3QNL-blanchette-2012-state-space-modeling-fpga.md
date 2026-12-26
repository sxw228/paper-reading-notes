# A State-Space Modeling Approach for the FPGA-Based Real-Time Simulation of High Switching Frequency Power Converters

**作者**：Handy Fortin Blanchette, Tarek Ould-Bachir, Jean Pierre David
**出处**：IEEE Transactions on Industrial Electronics, Vol. 59, No. 12, pp. 4555–4567 (Dec. 2012)
**年份**：2012
**DOI**：10.1109/tie.2011.2182021
**Zotero key**：337A3QNL
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：现代变流器开关频率达 10–200 kHz，RTOS CPU 实时仿真器步长 5–10 μs，按每周期 ≥20 步准则最高仅支持 5–10 kHz [pdf:p1]。既有 FPGA 开关函数法强依赖拓扑状态机，固定导纳法易致人工振荡，传统状态空间法则有切换不连续、维数变化及需拓扑先验三弊 [pdf:p1–p2]。本文提出并联寄生电容的自然换流开关模型与 FPGA 求解架构以支持 10–200 kHz 仿真 [pdf:p2]。
- **开关模型与状态空间**：开关由 Ron/Roff 并联 Csw（类比 MOSFET 的 Cds）构成，按电容电压极性与门极独立更新（硬件为或门），结合漏感 Lleak 实现硬开关自然换流、状态连续且维数恒定 [pdf:p2–p4 Fig. 1–4] [pdf:p9–p10]。取回路电流 il 与电容电压 vc 为状态，先列网孔磁通方程（含物理电感略漏感、无物理电感计漏感，略互感），再列电容电流方程，使开关电导恒在对角线；用二阶隐式后向欧拉（BDF2）离散成 Mw=b [pdf:p4–p6 Eq. (6)–(12)]。
- **双求解路线与 DP 硬件**：路线 A 预存 2^Nsw 组合逆矩阵 Wσ=Mσ^-1 于 ROM，在线矩阵—向量乘更新，支持 200 kHz 但存储指数增长 [pdf:p5–p6] [pdf:p9 Eq. (15)]；路线 B 用片上 Gauss–Seidel（GS）迭代（2 次收敛，Jacobi 需 4 次），借稀疏性与对角时变依赖实现线性存储并支持 LUT 饱和电感 [pdf:p7] [pdf:p10 Fig. 16]。硬件为 N 路并行 4 输入定点点积（DP）器（Fix_25_16×Fix_35_30，2 DSP48E 拼 35×25 乘法），加法树选双 DSP（8 周期，桥路）或单 DSP 截位（5 周期，GS Boost）[pdf:p10–p11 Fig. 15–17]。
- **精确边界条件**：
  - *已验证范围*：Xilinx VC5VSX50T（ML506，200 MHz）综合预计算三相桥与 GS 线性/饱和 Boost，并完成 GS 三相桥 10–100 kHz 精度仿真对比 [pdf:p6–p9] [pdf:p11 Table II]。
  - *显式前置条件*：预计算法受指数 ROM 限制 [pdf:p5]；GS 要求 M 对角占优，步长 h 约束 Csw 下界，增大 Csw 放大高频误差 [pdf:p7 Eq. (14)] [pdf:p8]；略互感，反馈闭环制约最小步长 [pdf:p5] [pdf:p9]。
  - *未涵盖或未报告*：① 精度对比由 Simulink/Xilinx System Generator 与 Altium Designer SPICE 共读 ASCII 门极完成，未报告实板 HIL 或 ADC/DAC 延迟 [pdf:p6 Fig. 7]；② GS 三相桥未报告步长、Csw 与资源 [pdf:p8] [pdf:p11 Table II]；③ Boost 未单列 Gon、RL 及 L2 确值（仅给 L2≥140 nH、Goff=0.001）[pdf:p7]；④ 矩阵变换器留待未来工作 [pdf:p12]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：换流 dVA/dt=Is/(CD+CT)、dILleak/dt≈Vload/Lleak、ωr=1/√(Lleak·CT)(关断)与 1/√(Lleak·Cdiode)(开通) [pdf:p4 Eq. (1)–(4)]；dx/dt=Mr·Ar·x+Mr·Br·u（Mr=diag(L^-1,C^-1)）[pdf:p5 Eq. (9)]；BDF2（h=Δt）得 Mw=b，M=I−(2/3)hA，w=x_{k+1}，b=(4/3)x_k−(1/3)x_{k-1}+(2/3)hBu_{k+1} [pdf:p5–p6 Eq. (11)–(12)]；预计算 x_{k+1}=[(4/3)Wσ,−(1/3)Wσ,(2/3)hWσB][x_k,x_{k-1},u_{k+1}]^T [pdf:p9 Eq. (15)]；GS 为 w^(n+1)=Mw·w^(n)+Mb·b（Mw=(D+L)^-1(−U)，Mb=(D+L)^-1，w^(0)=x_k，x_{k+1}=w^(2)）[pdf:p10 Eq. (16)–(17)]；Boost 对角占优 L1≥2h(1−r1)/3、L2≥2h(3−r2)/3、C1≥2h(2−G1)/3、C2≥2h(1−G2)/3、C3≥2h(1−1/RL)/3 [pdf:p7 Eq. (14)] [pdf:p12 App. B]。
- **实验配置**：Simulink S-Function 按 Ts* 生成 ASCII 门极驱动 Altium Designer SPICE 与 Xilinx System Generator（Boost 另对照 SPS）[pdf:p6 Fig. 7] [pdf:p8]；芯片 VC5VSX50T（ML506，200 MHz）[pdf:p11]。三相桥（Table I）：开环 SVM，基频 500 Hz，E1=100 V，L=1 mH，GR=0.033 S，r7–r9=5 mΩ，L1–L3=100 nH，C1–C6=20 nF，g1–g6 标 10 mΩ(ON)/10 kΩ(OFF) [pdf:p6 Table I]。Boost（GS）：fsw=20 kHz，占空比 0–4/4–8/8–14 ms 为 40%/30%/50%，输入 75 V 于 12 ms 跌至 45 V，r1=r2=5 mΩ，Goff=0.001，C1=100 nF，C2=50 nF，C3=100 μF；线性 L1=600 μH，饱和 L1(i) 查 LUT 更新行 #1/#3 [pdf:p7–p8 Fig. 11] [pdf:p11]。

| 算例与方法 | 规模(开关/状态) | fsw | 步长拆解(总步长) | 对比 SPICE 精度 | 定位 |
|---|---|---|---|---|---|
| 三相桥(预计算) | 6(2^6)/11(11×23) | 200kHz | 8+6+1+1=16周期(80ns) | <30mA(峰值2.25A的1.32%) | [pdf:p6] [pdf:p11] |
| 线性Boost(GS 2次) | 2/5(最长行10项) | 20kHz | 3+1+5+5+1=15周期(75ns) | 除初始零电流外相对误差<2% | [pdf:p7–p8] [pdf:p11] |
| 饱和Boost(GS 2次) | 2/5(行#1/#3 LUT) | 20kHz | 同线性求解器(75ns) | 除初始零电流外相对误差<3% | [pdf:p8] [pdf:p11] |
| 三相桥(GS) | 6/11 | 100/50/25/10kHz | 原文未报告 | 100kHz远低于0.1A(约4.4%)，降频减小 | [pdf:p8–p9] |

| VC5VSX50T(Table II) | Bridge(预计算) | Boost(GS) | Available |
|---|---|---|---|
| Time-step(cycles/ns) | 16/80 | 15/75 | — |
| Slices/Regs/LUTs | 1,167/3,531/229 | 797/2,535/1,199 | 8,160/32,640/32,640 |
| DSP/BRAM/Mem(KB) | 176/44/1,584 | 60/24/864 | 288/132/4,752 |
| Min/Act period/Freq | 4.978/5.000ns/200MHz | 4.975/5.000ns/200MHz | — |

> **原稿口径注记**：① Table I 行标电导 g1–g6 但数值标电阻 10mΩ/10kΩ [pdf:p6 Table I]；② Boost 对角占优下界正文写 L1≥40nH、L2≥140nH、C1≥100nF、C2≥50nF、C3≥32nF（按 h=75ns、r=5mΩ 代入 Eq. (14) 有微差）[pdf:p7]；③ 印刷笔误：Sec. II-A2 将 Fig. 4(h) 写作 Fig. 4(f) [pdf:p4]，Eq. (10) 将 vc2 印为 vc1 [pdf:p5]，对角占优左端印为 |mjj| [pdf:p7]，多处拼作 Gauss–Siedel [pdf:p5–p9]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与章节 | 展示内容与直看场景 |
|---|---|---|
| [pdf:p1] | 标题/摘要、Sec.I | 题录、10–200kHz 背景与综述；核元数据与基线 |
| [pdf:p2] | Sec.I–II、Fig.1–3 | 开关模型对比、真值表与 Boost 图；核更新逻辑 |
| [pdf:p3] | Sec.II-A1、Fig.4 | 硬开关 6 阶段电路与 30/40ns 波形；核换流机理 |
| [pdf:p4] | Sec.II–III、Eq.(1)–(7)、Fig.5 | 换流斜率/谐振式与 Boost 回路图；核建模规则 |
| [pdf:p5] | Sec.III–IV、Eq.(8)–(12)、Fig.6 | 电容符号约定、Boost Mr/Ar 与 BDF2；核 Eq.(10) |
| [pdf:p6] | Sec.IV–IV-A、Fig.7–8、Table I | Altium SPICE+SysGen 验证台、桥路与图像表 Table I |
| [pdf:p7] | Fig.9、Sec.IV-B、Eq.(13)–(14) | 200kHz 误差波形、对角占优式与 Boost 工况 |
| [pdf:p8] | Fig.10–12、Sec.IV-B1–2 | 线性/饱和 Boost 误差对照(SPS)与饱和曲线 |
| [pdf:p9] | Fig.13–14、Sec.V–V-A、Eq.(15) | GS 三相桥 50kHz 波形与四频点误差、Eq.(15) |
| [pdf:p10] | Fig.15–16、Sec.V-B–C、Eq.(16)–(17) | DP 框图、GS 迭代式与 Boost 稀疏依赖图 |
| [pdf:p11] | Fig.17、Sec.V-C–VII、Table II | DSP48E DP 定点图、周期算账与图像表 Table II |
| [pdf:p12] | Sec.VII、App.A–B、Refs[1]–[30] | 三相桥 11 状态方程与 Boost M 分块 |
| [pdf:p13] | Refs[31]–[38]、作者简介 | 文献 [31]–[38]（含 Xilinx UG193）与作者履历 |
