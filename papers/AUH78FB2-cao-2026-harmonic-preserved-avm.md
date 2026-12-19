# Harmonic-Preserved Average-Value Model for Converters in Electromagnetic Transient Simulation

**作者**：Yang Cao, Wei Gu, Mingwang Xu, Fei Zhang, Wei Liu, and Suhan Zhang
**出处**：IEEE Transactions on Power Delivery, Vol. 41, No. 1, pp. 325–340
**年份**：2026
**DOI**：10.1109/TPWRD.2025.3645046
**Zotero key**：AUH78FB2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子高渗透系统 EMT 仿真需兼顾精度与效率。Ron/Roff 与开关函数模型（SFM）每次开关切换须重求系统矩阵逆（N 对独立开关每载波周期 ≥2N 次求逆）；L/C 伴随离散电路（ADC）受步长约束且易生虚假谐波；传统平均值模型（AVM）忽略 PWM 纹波与开关谐波；动态相量与谐波状态空间（HSS）受截断阶数限制且难直连时域实时仿真 [pdf:p1–p3 Sec. I–III-A]。论文提出系统级时域谐波保留平均值模型（HP-AVM）[pdf:p1–p2]。
- **核心机制**：
  1. **“AVM+谐波”统一时域框架**：令 x=x̄+Δx，单流程内由 AVM 每半载波周期（HCP，Tc/2=mh）仅 1 次全阵求逆求基频 x̄，再据 SFM 与 AVM 方程差建立无预设截断阶数的时域谐波方程求 Δx 并重构 x，免后处理直接输出纹波与瞬态谐波 [pdf:p3–p4 Sec. III-A, Fig. 2]。
  2. **谐波分量网络解耦**：直接梯形法（TR）解全阶 Δx 仍为 O(K³)，故将全状态一步延时解耦（等价接口前向欧拉）改为仅对幅值更小的 Δx 解耦，以块对角平均阵 J̄ 保留子系统内部耦合，复杂度降至 O(max{K², Kmax³}) [pdf:p4–p5 Sec. III-B, Fig. 3, Eq. (18)–(23)]。对数十 μH/μF 及以下极小 L/C 归入 Subsystem 0 保持内部耦合，实现“Subsystem 0 独立解、子系统 1–M 单向耦合 Subsystem 0”，复杂度 O(max{K², Kmax³, K0³}) [pdf:p5–p6 Eq. (24)–(27)]。两级 PVGS 拆为 4 子系统示范直传（红箭头）与开关态关联（蓝箭头）接口 [pdf:p6 Fig. 4, Eq. (28)–(32)]。
  3. **HCP 占空比预测**：开环可预算；闭环每步分预求解（更新输入/控制/开关态，新 HCP 起点预测 D 并更新 Ā、b̄）与正式求解（算 x̄、ΔX、Δx、x）[pdf:p7–p8 Sec. III-C, Fig. 6]。据上一 HCP 占空比 Dl-1 与末端调制波 vml 外推 Dl（双/单极性 PWM，封锁置 0），误差 O(Tc²)，低载频可每周期细分多于 2 段 [pdf:p7–p8 Fig. 5, Eq. (33)–(38)]。
- **边界、未报告项与口径注记**：验证覆盖离线 C++ 仿真（Boost、VSC 整流、单/多 PVGS）、Simulink 2 μs 仿真及 Imperix 低压（100 V DC）VSC 逆变硬件实验 [pdf:p8–p11 Sec. IV–V]。未报告：FPGA/DSP/实时机硬实时部署与延迟；死区、开关损耗与导通压降建模；DCM 与直流短路测试；常规 AVM 在 Table II–IV 中的定量误差与耗时；定量 FFT/THD 频谱 [pdf:p8–p11]。口径注记：Fig. 2(a) 标公式 (8)/(22) 而正文离散式为 Eq. (9)/(23) [pdf:p3]、[pdf:p5]；Eq. (11) 末项漏 Δ [pdf:p4]；Eq. (24) 右下角印 Aex0 而 Eq. (25) 为 A00 [pdf:p5]；Eq. (A11) ΔA43 末行印 ΔSDup,2−ΔSDavm 且 Eq. (A17) 略 −Δua,b,c/Lac [pdf:p6]、[pdf:p13]；App. C.2 控制器表第 4 行串印 Shunt resistance=1×10⁵ Ω（PVGS 逆变同位项为内环比例增益 5）[pdf:p14]；Fig. 11(d)/13(d) 纵轴单位印 ia (V) [pdf:p9–p10]；Table III Case 1 在 1 μs 下 HP-AVM(0.075 s) 略慢于 SFM(0.074 s) 而正文称小系统略快 [pdf:p10]；Case 2 正文步长 20 μs 而 Table III 测 10/1 μs，Table II 未标 Case 2 步长且未单列稳态误差表（正文称 ≤0.5%）[pdf:p9–p10]。

## 2. 关键公式、实验配置与核心量化表

- **关键方程**：SFM：ẋ=Ax+b，A=A0+Σ(Sup,k Aup,k+Slow,k Alow,k)，F=I−hA/2；AVM 以 D 代 S，F̄=I−hĀ/2 [pdf:p2–p3 Eq. (1)–(9)]。谐波解耦：Δẋ=J̄Δx+(A−J̄)ΔX+ΔA x̄+Δb（ΔA=A−Ā, ΔSD=S−D, ΔX(t)=Δx(t−h)），误差 εxn=h²(A−J̄)dΔx(ηn)/dt，Qjj=Ijj−hĀjj/2；含子系统 0 时先用 (F00)⁻¹ 解 Δx0n 再代入子系统 j [pdf:p4–p6 Eq. (10), (18)–(27)]。HCP 预测：双极性 Dl=(1+vml/M)−Dl-1、单极性 Dl=2vml/M−Dl-1，限幅 [0,1] [pdf:p7–p8 Eq. (33)–(38)]。指标 xerr=|x1−x2|max/xref、τ=τtotal/10；单 HCP 开销 tSFM=Nτ1+mτ2 vs. tHP-AVM=τ1+mτ2+mτ3（τ1=O(K³), τ2,τ3=O(K²)）[pdf:p3 Fig. 2(b)]、[pdf:p8 Eq. (39)]。
- **平台与算例**：i7-12700H @ 2.30 GHz / 16 GB DDR5；精度基准 PSCAD Ron/Roff，耗时在自研 C++ 平台统一测得 [pdf:p8]。
  - Case 1(Boost)：Edc=400 V, rdc=1 mΩ, Rload=5 Ω, Cdc1/2=5 mF, L=2 mH, D=0.6, fc=10 kHz；1 s, h=10 μs(插值)；0–0.2 s 待机，0.4–0.6 s 跌压 50% [pdf:p8]、[pdf:p13]。
  - Case 2(VSC 整流)：400 V/50 Hz, Edc=1 kV, rdc=0.1 Ω, Cdc=5 mF, Lac=8 mH, Rac=0.1 Ω, Pref=75 kW, Qref=0, fc=5 kHz；1 s, h=20 μs；0–0.2 s 封锁，0.4–0.45 s S1 丢脉冲，0.6–0.65 s A 相接地 [pdf:p9]、[pdf:p13–p14]。
  - Case 3(PVGS)：PV(Ns=720, Np=45, 1000 W/m², 298 K, P&O)+Boost(Cpv=5 mF, Ldc=2 mH, fc=2 kHz)+VSC(400 V, Cdc=5 mF, Lac=8 mH, Rac=0.1 Ω, Pref=45 kW, fc=2 kHz)；1 s, h=10 μs；0.3–0.4 s 光照降 700 W/m²，0.7–0.71 s A 相接地；多模块 N=2,5,10,20 [pdf:p9–p10]、[pdf:p14]。
  - 硬件实验(VSC 逆变 V/F)：Imperix 控制器+LCL 负载；Edc=100 V, rdc=0.1 Ω, Cdc=1.36 mF, Lac=5 mH, Rac=20 Ω, Lf=0.1 mH, Cf=0.01 mF, uref=40 V, fc=5 kHz；对标 Simulink 2 μs；稳态 ua 仿真 ±40 V、实测 ±39.3 V(<2%)，40→20 V 阶跃与 S1 丢脉冲声称偏差 <2% [pdf:p11]、[pdf:p14]。

**Table I（VSC 稳定步长上界, ρ<1）** [pdf:p9 Table I]

|系统|Lac(mH)|Cdc(mF)|rdc(Ω)|Rac(Ω)|hmax(μs)|
|:---|:---:|:---:|:---:|:---:|:---:|
|整流(Fig.10)|0.01~20;8;8;8|5;0.5~20;5;5|0.1;0.1;0.001~10;0.1|0.1;0.1;0.1;0.02~10|338;72;333;94|
|逆变(Fig.14)|0.01~20;5;5;5|1.36;0.02~20;1.36;1.36|0.1;0.1;0.001~10;0.1|20;20;20;0.2~100|>1000;266;>1000;188|

**Table II–IV（最大误差 % 与 1 s 耗时 τ/s；“—”为未报告）** [pdf:p10 Table II–IV]

|算例|HP-AVM P;Q;u;i(%)|SFM P;Q;u;i(%)|10μs:HP-AVM;SFM;Ron/Roff|1μs:HP-AVM;SFM;Ron/Roff|
|:---|:---:|:---:|:---:|:---:|
|Case 1|0.55;—;0.08;0.88|0.55;—;0.07;0.87|0.011;0.012;0.026|0.075;0.074;0.098|
|Case 2|0.91;0.82;0.37;2.19|0.88;0.73;0.32;1.64|0.069;0.075;1.035|0.607;0.699;1.428|
|Case 3|2.45;2.41;1.60;2.31|2.17;2.36;1.72;2.10|0.145;0.183;0.742|0.779;0.783;1.470|
|2 PVGS|—|—|0.347;0.462;2.603|1.590;1.648;4.239|
|5 PVGS|—|—|1.457;2.202;19.464|4.577;5.363;25.817|
|10 PVGS|—|—|5.378;8.624;126.705|12.128;18.083;139.867|
|20 PVGS|—|—|25.936;77.375;795.790|43.064;105.907;886.043|

## 3. 视觉与证据地图（逐页回查索引）

|页|印刷页与定位|图表/公式|回查要点|
|:---:|:---|:---|:---|
|[pdf:p1]|p.325 首页/Sec.I|—|元数据/DOI/综述|
|[pdf:p2]|p.326 贡献/II-A SFM|Fig.1;Eq.(1)–(6)|N相桥/开关判据|
|[pdf:p3]|p.327 II-B/III-A框架|Fig.2;Eq.(7)–(9)|单步图/耗时式|
|[pdf:p4]|p.328 谐波式/常规解耦|Fig.3;Eq.(10)–(17)|全阶Δx/解耦图|
|[pdf:p5]|p.329 谐波解耦/子系统0|Eq.(18)–(26)|J̄解耦/单向阵|
|[pdf:p6]|p.330 离散式/PVGS|Fig.4;Eq.(27)–(32)|红蓝接口/PVGS式|
|[pdf:p7]|p.331 III-C HCP预测|Fig.5;Eq.(33)–(36)|交点几何/O(Tc²)|
|[pdf:p8]|p.332 流程图/IV-A|Fig.6–8;Eq.(37)–(39)|闭环流/纹波图|
|[pdf:p9]|p.333 IV-B/C|Fig.9–11;Table I|Δx/故障图/表I|
|[pdf:p10]|p.334 多PVGS/IV-D|Fig.12–13;Table II–IV|控制图/主结果表|
|[pdf:p11]|p.335 V实验/VI结论|Fig.14–16|Imperix/示波图|
|[pdf:p12]|p.336 App.A–B前半|Eq.(A1)–(A8)|VSC阵/PVGS分块|
|[pdf:p13]|p.337 App.B后半/C.1–2|Eq.(A9)–(A18);表×2|推导/主参数表|
|[pdf:p14]|p.338 App.C.2–3/D|参数表×8|增益表/串印点|
|[pdf:p15]|p.339 文献[8]–[42]/简介|—|引文/前二作者|
|[pdf:p16]|p.340 作者简介|—|其余四作者背景|
