# FPGA-Based Detailed Real-Time Simulation of Power Converters and Electric Machines for EV HIL Applications

**作者**：Luis Herrera, Cong Li, Xiu Yao, and Jin Wang
**出处**：IEEE Transactions on Industry Applications, Vol. 51, No. 2, pp. 1702–1712, March/April 2015
**年份**：2015
**DOI**：10.1109/TIA.2014.2350074
**Zotero key**：G7MWPVIS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高频 SiC、GaN 器件 EV 实时仿真要求极小步长；CPU（≥10 μs）与 GPU 受总线延迟制约，既有 FPGA 模型多忽略导通非线性与电热耦合，电机模型常忽略主磁路饱和或依赖易跳变的密集 FEA 查表 `[pdf:p1 Sec. I]`、`[pdf:p4 Sec. III-A]`。
- **方法机制**：
  1. **常矩阵 Thevenin 电热建模**：将 MNA 开关转为恒阻串电压源，把随电流与结温变化的非线性导通压降注入激励端，保持 A、A⁻¹ 恒定、免切矩阵或每步求逆 `[pdf:p2 Fig. 2, Eqs. (1)–(5)]`。电路、损耗状态机与多阶 RC 热网以 T_s 并行运行：导通损耗由手册拟合压降计入电气侧；开关损耗经边沿计数按外部 PWM 周期结合手册能量平均计算，并在输入并联电流源守恒能量 `[pdf:p3–p4 Figs. 4–6, Eqs. (6)–(12)]`。
  2. **异步电机解析饱和与并行求逆**：静止 dq 系以极坐标定义静态互感 L_m 与动态电感 L_y，建含自轴与交叉饱和的时变电感阵并以前向欧拉离散；利用 det(L) 无关 μ 且恒非零，并行求 L* 与 det(L) 得 L⁻¹=L*/det(L) `[pdf:p5–p6 Figs. 8–10, Eqs. (14)–(24)]`。
- **精确边界**：
  - **已验证**：Boost 离线导通对比 SimPowerSystems `[pdf:p2–p3 Fig. 3]`；Opal-RT（Virtex-6）Boost 电热与 IPM 台架对标（功耗、阶跃、温升及 RT 结温） `[pdf:p6–p8 Sec. IV]`；EV 驱动 FPGA HIL（开环、闭环与饱和转矩） `[pdf:p7–p9 Sec. V]`。
  - **显式前提**：开关损耗不建寄生电感暂态而用手册拟合，二极管开关损耗恒取 P_sw^d=3 W `[pdf:p3 Sec. II-B]`、`[pdf:p7 Sec. IV-B]`；电机仅计互感 L_m 饱和、忽略漏感，磁化曲线须 C¹ 连续（拐点 |i_mc| 处 L_m=L_y）；前向欧拉依赖纳秒步长（较 RK 差 `<1%`） `[pdf:p4–p5 Sec. III]`。
  - **未涵盖或未报告**：未报 FPGA 资源（LUT、FF、DSP、BRAM）、主频、位宽格式及电热定量误差（如 RMSE）；EV 饱和未与实物电机对标；三相逆变器电热、电机温度效应及饱和对控制影响留作未来工作 `[pdf:p8–p9 Sec. V-B, Sec. VI]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 开关与二极管判据 `[pdf:p2 Eqs. (3)–(5)]`、`[pdf:p9 Eqs. (26)–(29)]`：E_TH,k+1=-R_TH·i_k+r_on·i_k+v_fk（s_k+1=1）或 v_k（s_k+1=0），稳态 V_eq=r_on·i+v_f；s^d_k+1=s^d_k(i_dk≥0)+s̄^d_k((v_sw,k-v_out,k)>V_fk)。
  - 电热与拟合 `[pdf:p3–p4 Eqs. (6)–(12)]`、`[pdf:p7 Eq. (25)]`、`[pdf:p9–p10 Eq. (30)]`：ẋ=A_th·x+B_th·u，y=C_th·x+D_th·v（y=[T_j^i,T_j^d,T_C,T_f]^T,v=T_a,τ_q^α=R_q^α C_q^α）；P_cond^α=i^α v_f^α，P_sw^i=(E_sw-on^i+E_sw-off^i)F_sw，I_sw=P_sw/V_in；IPM 拟合 v_f^i=0.8433+i_on^i(0.02905+5.818×10⁻⁵T_j^i)，v_f^d=1.023+i_on^d(0.03469-5.896×10⁻⁵T_j^d)。
  - 饱和电机 `[pdf:p5–p6 Eqs. (16)–(24)]`、`[pdf:p10 Eqs. (31)–(32)]`：L_dd=L_y cos²μ+L_m sin²μ，L_qq=L_m cos²μ+L_y sin²μ，L_dq=L_qd=(L_y-L_m)sin(2μ)/2（L_m=|λ_m|/|i_m|,L_y=d|λ_m|/d|i_m|,μ=tan⁻¹(i_mq/i_md)）；v_dq^sr=Ri_dq^sr+ΩL_ri_dq^sr+Lpi_dq^sr；i_k+1=(I+T_sA)i_k+T_sBv_k（A=L⁻¹(-R-ΩL_r),B=L⁻¹）；det(L)=d1(L_m+L_y)+d2L_mL_y+d3（d1=L_ls²L_lr+L_lsL_lr²,d2=L_ls²+L_lr²+L_lsL_lr,d3=L_ls²L_lr²），L⁻¹=L*/det(L)。
- **实验配置（目视核对）**：Opal-RT（Virtex-6 FPGA；ADC 2.5 μs、DAC 1 μs、DIO 0.2 μs）。Boost 含 V_in,L,r_l、下管 IGBT、上管二极管、C,R 及并联 i_sw，用 Powerex PS22A78-E IPM、Magna Power TS1500-16.5、TI TMS320F28335、Yokogawa WT3000，测功耗、300→325 V 阶跃、1.03→2.73 kW（200→325 V）温升与占空比阶跃结温 `[pdf:p6–p8 Sec. IV, Figs. 11–16]`。EV HIL 跑 800 V 两电平逆变器与饱和异步机，外部 Wanda 3U Linux（T_s-cpu=25 μs）发门极，测 24 kHz 开环、±1200 rpm 闭环与 30 Hz 饱和转矩 `[pdf:p7–p9 Sec. V, Figs. 17–20]`。

**表 1：Boost 与 EV 驱动核心参数及步长（Tables I–IV）** `[pdf:p3 Table I]`、`[pdf:p6 Tables II–III]`、`[pdf:p8 Table IV, Sec. V]`

|模块|原表参数与量化指标（未单列项已注明）|
|---|---|
|离线 Boost（Table I）|L=1mH,C=1mF,r_load=2Ω,V_dc=10V,F_sw=1000Hz,V_f=1V,r_on=10mΩ,T_s=1μs（r_l,d,P_in未单列）|
|RT Boost（Table II）|L=13mH,r_l=0.463Ω,C=1.1mF,R=[40 330]Ω,V_in=[200 325]V,F_sw=10800Hz,P_in=[600 4500]W,d=[30 40]%,P_sw^d=3W,T_s=200ns|
|热网（Table III，仅T_a标°C）|IGBT R1–3=0.1568,0.3814,0.2318;C1–3=0.0409,0.2474,3.7644；Diode R1–3=0.2546,0.6191,0.3763;C1–3=0.02519,0.1524,2.3189；R_c-f=0.245,C_c-f=0.1405,R_f-a=0.175,C_f-a=1333,T_a=[20 23.6]°C|
|EV 驱动（Table IV）|R_s=1.97Ω,R_r=2.82Ω,L_ls=10.23mH,L_lr=8mH,L̄_m=0.598mH（见注）,J=0.11kgm²,V_dc=800V,F_sw=[2 24]kHz,P=2（未写极或极对数）,\|i_mc\|=1.25A,T_s^unsat=200ns,T_s^sat=650ns,T_s-cpu=25μs；资源主频未报；前向欧拉vs RK `<1%`|

- **原稿口径注记**：① Table IV 印 L̄_m=0.598 mH，Fig. 19(b) 纵轴单位 H 且线性区 L_m=L_y≈0.6 H（合 Fig. 19(a) 斜率），差 10³ 倍 `[pdf:p8 Table IV, Fig. 19]`；② Fig. 10 印 sin²(2μ)，Eq. (18) 为 (L_y-L_m)sin(2μ)/2 `[pdf:p5 Eq. (18)]`、`[pdf:p6 Fig. 10]`；③ Eq. (7) 写 u=[P^d,P^i]^T，Eq. (30) 的 B_th 为 IGBT 首列、Diode 次列 `[pdf:p3 Eq. (7)]`、`[pdf:p9 Eq. (30)]`；④ Sec. IV-B 称 i_sw 见 Sec. II-B，实见 Sec. II-C Eq. (12)；Eq. (31) 末项印 r̄_r* `[pdf:p4 Eq. (12)]`、`[pdf:p7 Sec. IV-B]`、`[pdf:p10 Eq. (31)]`。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|`[pdf:p1]`|Fig. 1；Sec. I|首页元数据、EV–HEV 架构与综述|核对元数据与拓扑|
|`[pdf:p2]`|Fig. 2；Eqs. (1)–(5)|MNA 与 Thevenin 开关图、常矩阵推导|复核极性与 A⁻¹|
|`[pdf:p3]`|Table I；Figs. 3–5；Eqs. (6)–(10)|离线 Boost 参数波形、RC 热网与框图|核对压降偏差与热网|
|`[pdf:p4]`|Figs. 6–7；Eqs. (11)–(13)|损耗流程图、结温仿真、电机 dq 式|复核计数状态机|
|`[pdf:p5]`|Fig. 8；Eqs. (14)–(24)|磁化曲线、饱和阵 L,L_r 与 det(L)|核对 4×4 饱和阵|
|`[pdf:p6]`|Figs. 9–13；Tables II–III|饱和框图、L⁻¹ 流、Boost 台架与功耗|核对 L⁻¹ 与功耗|
|`[pdf:p7]`|Figs. 14–17；Eq. (25)|阶跃波形、温升、RT 结温、HIL 框图|核对超调与温升|
|`[pdf:p8]`|Figs. 18–19；Table IV|24 kHz 与 ±1200 rpm 波形、EV 表与曲线|核对 Table IV|
|`[pdf:p9]`|Figs. 20–21；Eqs. (26)–(30)|30 Hz 饱和转矩、Boost 图、附录 A|核对转矩与热阵|
|`[pdf:p10–p11]`|Eqs. (31)–(32)；Refs. [1]–[27]|附录 B 与 d1–d3、文献及作者|核对 d1–d3 或追引|
