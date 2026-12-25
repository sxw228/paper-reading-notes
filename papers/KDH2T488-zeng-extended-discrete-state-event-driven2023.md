# Extended Discrete-State Event-Driven Hardware-in-the-Loop Simulation for Power Electronic Systems Based on Virtual-Time-Ratio Regulation

**作者**：Yangbin Zeng, Zhengming Zhao, Jialin Zheng, Don Tan, Weicheng Liu, Bochen Shi, Hong Li
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, Vol. 11, No. 3, pp. 2428–2440, June 2023
**年份**：2023
**DOI**：10.1109/JESTPE.2023.3266348
**Zotero key**：KDH2T488
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：强耦合高频系统使传统实时 CHIL 点数激增且易超时失步；超 20 开关且交互周期 <50 µs（引 [29]）时，仿真落后将致数据与控制错位 [pdf:p2 Sec. I]。固定步长（RTDS、ode1/ode4）缩步长致点数暴增；定阶变步长（ode45、PLECS）未预调度主动事件且被动事件迭代耗时；离线 DSED（引 [32]，DSIM）缺 CHIL 交互 [pdf:p2–p3 Sec. I, II-B]。
- **方法机制**：① **混合步长**：外层固定交互周期 ΔT_D，内层按状态/开关事件变步长 Δt [pdf:p2–p3 Fig. 2]。② **周期内 DSED**：区分预计算主动事件（可控开关）与过阈迭代被动事件（不可控开关），以导数递推和 Taylor 展开复用 Δ_i x_k 做误差判定（η_k）与积分，受 Δt_max、O_max 约束 [pdf:p3–p4 Fig. 3–4]。③ **VTR 与 DIE 匹配**：v_VT=T_V/T_C=λσ [pdf:p4 Eq. (5)–(6)]；超时时拉长 DIE 间隔（如 2ΔT_D），由 DIE 定虚拟时序并触发双方计算，虚拟域控制频率与策略不变 [pdf:p5–p6 Fig. 6]。④ **平台**：Linux PC CPU 跑仿真核、Xilinx SoC 作控制器，PCIe 交互，主机 PC 下发代码并显示 [pdf:p6 Fig. 7–8]。
- **精确边界**：**已验证**：20 kHz 样机对比 CPU EDSED CHIL——50 kW PET（跌落/振荡，λ=1/0.5/0.33/0.25）及 1 MW MPR（Case 1/2，λ=0.167，1s 耗 6s），另 PET 5s 对比商用 FPGA CHIL [pdf:p6–p11 Sec. IV]。**前置代价**：须在被测控制器添少量交互代码响应 DIE 并调 ΔT_D [pdf:p6 Sec. III-B] [pdf:p11 Sec. IV-F]；λ 据离线耗时比设定 [pdf:p6 Sec. IV]；理想二值电阻开关忽略寄生参数，无法复现开关瞬态振荡 [pdf:p9 Sec. IV-C]。**未涵盖/未报告**：未实测 >20 kHz、非理想开关或 PHIL [pdf:p7 Sec. IV-A] [pdf:p9 Sec. IV-C]；未报告 ΔT_D、PCIe 延迟、Δt_max/O_max/η_k、商用型号、跌落幅值、振荡参数与 MPR 功率 [pdf:p3–p11 Sec. II–IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：x^(i)=A_k x^(i-1)+B_k u^(i-1) (i≥1) [pdf:p3 Eq. (1)]；x_{k+1}=x_k+Σ_{i=1}^p x_k^(i)Δt_k^i/i!（Δt_k=t_{k+1}−t_k）[pdf:p3 Eq. (2)]；ε_k=x_k^(p+1)Δt_k^(p+1)/(p+1)!+o(Δt_k^(p+2))≈x_k^(p+1)Δt_k^(p+1)/(p+1)! [pdf:p3 Eq. (3)]；Δ_i x_k=x_k^(i)Δt_k^i/i!，取 min{Δt_k,Δt_max}、判 Δ_i x_k≤η_k，达 O_max 超限则调步长 [pdf:p3 Eq. (4)] [pdf:p4 Fig. 4]；v_VT=T_V/T_C=λσ (λ>0，T_V 虚拟时间、T_C 耗时、σ 实时基准) [pdf:p4 Eq. (5)–(6)]。
- **平台与拓扑**：仿真器 Linux（Ubuntu V18.04）PC CPU（Sec. IV-A 记 i7-11700，Table VIII 记 Core 10C 4.8GHz），控制器 Xilinx Zynq Ultrascale（1.5GHz），PCIe 直连 [pdf:p6 Fig. 7–8] [pdf:p11 Table VIII]。**PET**（50kW，24管）：三相 T 型三电平整流（380V AC，L_g=2mH，C_H1/2=13.6mF，V_DCH=700V，4kHz）+ DAB（L_k=34.04µH，L_m=50mH，C_L=9.4mF，V_DCL=350V，20kHz）+ 单相逆变（220V AC，L_o=1.5mH，C_o=74µF，8kHz）[pdf:p7 Fig. 9, Table I]。**MPR**（单口 1MW，32管）：I/III 口 380V AC（L_g=2µH），II/IV 口 220V AC，各口经 H 桥、C_mi=1mF（500V）、HFM1–4、L_s=42µH 与 4 台 20kHz HFT（1:1）共连母线 v_H [pdf:p7 Fig. 10, Table II]。

**PET 耗时、误差与点数（Table III–V）** [pdf:p8–p10 Table III–V]

|VTR/方案|0.4s耗时|Er_avr|Er_rms|Ea_avr|Ea_rms|1s点数|2s点数|3s点数|
|---|---|---|---|---|---|---|---|---|
|Fixed(1e-9s)|未单列|—|—|—|—|1.000e9|2.000e9|3.000e9|
|λ=1|0.4s|基准|基准|基准|基准|2.620e5|5.236e5|7.864e5|
|λ=0.5|0.8s|0.2857|1.1396|21.4277|24.1417|2.632e5|5.261e5|7.898e5|
|λ=0.33|1.2s|0.2450|0.9612|18.2197|20.5797|2.631e5|5.262e5|7.894e5|
|λ=0.25|1.6s|0.0432|0.1649|3.3166|3.7779|2.631e5|5.263e5|7.893e5|

*注：Table IV 相对 λ=1 无单位、正文称 p.u.；Table V 印 ×e^n、无步长单位 [pdf:p9–p10 Sec. IV-D, Table V]。*

**MPR 性能（Table VI）** [pdf:p11 Table VI]

|方法|1s点数|开关时间误差|λ|
|---|---|---|---|
|EDSED|4.606e5|0|0.167|
|Fixed(1e-6)|1.000e6|1000ns|0.015|
|Fixed(1e-7)|1.000e7|100ns|0.004|

**PET 5s 商用 FPGA 对比（Table VII–VIII，费用 USD）** [pdf:p11 Table VII–VIII]

|指标|EDSED (CPU)|Commercial (FPGA)|
|---|---|---|
|步长/阶数/开关|Variable；Variable；Ideal|Fixed；Fixed；L/C-ADC [20]|
|点数/总时/单步|1.32e6；2.37s；1.8e-6s|1e7；4.90s；0.49e-6s|
|硬件费用|Core 10C 4.8GHz(323.00)；无FPGA|Xeon 16C 3.3GHz(1160.00)；Virtex7 485t(5244.00)|
|OS/软件/附加|Ubuntu18.04(Free)；无；无|Win+RedHat(349.00/yr)；Simulink(1250–1400)；DAC/ADC|

- **原稿口径微差**：① Eq. (5)–(6)、Table III/VI 及 Sec. IV-C/E 按 v_VT=T_V/T_C=λσ（λ 越小越慢，MPR λ=0.167 为 1s 耗 6s）[pdf:p4 Eq. (5)–(6)] [pdf:p11 Table VI]；而 Fig. 5–6、Sec. III-A/B 与 Sec. IV 首段将超时（T_C>T_V，MPR）标 Case 1/λ>1、未超时（PET）标 Case 3/0<λ<1，且 Fig. 6(c) 并写 2ΔT_D 与 0.5σ [pdf:p4–p6 Fig. 5–6, Sec. IV]。② CPU 在 Sec. IV-A 记 i7-11700、Table VIII 记 10C 4.8GHz；Sec. IV-E 误将 Table VI 引为 Table IV；Table VII–VIII 印 EDESD，Table II 印 turns radio [pdf:p6–p7 Sec. IV-A, Table II] [pdf:p11 Sec. IV-E, Table VII–VIII]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|展示内容|直看场景|
|---|---|---|---|
|[pdf:p1]|首页、Sec. I、Fig. 1|元数据、摘要、CHIL 框图|核题名/作者/DOI|
|[pdf:p2]|Sec. I 续、II-A|CHIL 瓶颈、贡献、混合步长|查 >20 开关出处|
|[pdf:p3]|Fig. 2、II-B、Eq. (1)–(4)|混合时序、DSED、Taylor 式|核公式与截断误差|
|[pdf:p4]|Fig. 3–5、III-A、Eq. (5)–(6)|算法图、流程图、VTR 图|核分支与 T_C/T_V|
|[pdf:p5]|Fig. 6、III-B|0<λ<1、λ>1 误算及 2ΔT_D|核 DIE 与 λ 差异|
|[pdf:p6]|Fig. 7–8、III-C、IV-A|CPU+PCIe+Zynq 框图与台架|核控制器与硬件|
|[pdf:p7]|Fig. 9–10、Table I–II、IV-B|PET/MPR 样机、拓扑、参数|核开关数与电路|
|[pdf:p8]|Fig. 11、Table III、IV-C|PET 跌落对比与耗时表|比超调纹波/耗时|
|[pdf:p9]|Fig. 12、Table IV、IV-C–D|四组 VTR 波形、误差与振荡|核理想开关/误差|
|[pdf:p10]|Fig. 13–14、Table V、IV-E|MPR 对比、点数、振荡波形|比 MPR 高频振荡|
|[pdf:p11]|Fig. 15–16、Table VI–VIII|FFT、点数放大、MPR/商用表|核 FFT/商用口径|
|[pdf:p12–p13]|Sec. V、Refs [1]–[35]、简介|结论数字、文献与履历|溯 [20][29][32]|
