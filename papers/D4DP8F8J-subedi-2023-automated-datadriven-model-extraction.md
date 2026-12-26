# Automated Data–Driven Model Extraction and Validation of Inverter Dynamics with Grid Support Function

**作者**：Sunil Subedi, Bidur Poudel, Pooja Aslami, Robert Fourney, Hossein Moradi Rekabdarkolaee, Reinaldo Tonkoski, Timothy M. Hansen
**出处**：e-Prime - Advances in Electrical Engineering, Electronics and Energy, Vol. 6, 100365
**年份**：2023
**DOI**：10.1016/j.prime.2023.100365
**Zotero key**：D4DP8F8J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题与方法机制
变流器主导电网（CDPS）中，带 IEEE 1547-2018 电网支撑功能（GSF）的逆变器内部多属专有黑箱且具强非线性；详细开关模型难扩展，单一线性传函难覆盖全运行区 [pdf:p1–p2 Sec. 1]。论文提出带 GSF 单相光伏变流器（PEC）的自动化数据驱动分区建模框架，仅凭端口输入—输出提取并聚合降阶动态线性传函（RODLTF）[pdf:p1 Abstract]、[pdf:p2 Sec. 1]：
1. **单相 PEC 与 Volt-VAr**：直流母线供电单相逆变器经 LCL 并网，含 SOGI-QSG 锁相环（跟踪 $\omega',\theta'$）、PQ 参考、$d$-$q$ 轴 PI-2 电流环及 PWM；支撑模式下五段线性 Volt-VAr 曲线（$R_1$–$R_5$，死区 $V_2$–$V_3$）叠加常规参考得 $P^*,Q^*$ [pdf:p3 Fig. 1]、[pdf:p5–p6 Fig. 3]。
2. **分段探测与辨识（Alg. 1）**：在 $[V_{\rm low},V_{\max}]$ 按分区数 $N\in[N_{\min},N_{\max}]$ 以 $dV=(V_{\max}-V_{\rm low})/N$ 分段施加时长 $T$ 的对数扫频方波啁啾电压扰动（总长 $TN$）[pdf:p4–p5 Alg. 1]、[pdf:p8 Fig. 5]。各分区采集 $V_g$ 与 $I_o$，在 Python（CasADi + IPOPT）以最小二乘辨识离散 LTI SISO RODLTF，按 fitpercent 与 Adj. $R^2$ 最高、AICc 与 BIC 最低择优聚合 [pdf:p3–p6]、[pdf:p8 Fig. 4]。
3. **二分搜索与 C 提速（Alg. 2、Sec. 5.4）**：MATLAB API 与 Python 二分搜索 $N$ 至满足 $fit_{\rm req}$ [pdf:p6–p7 Alg. 2]、[pdf:p8 Fig. 4]；多户仿真将 Simulink 模型生成 C 代码并由 GCC 编译为共享库供 Python 调用 [pdf:p10 Sec. 5.4]。

### 精确边界与未报告项
- **验证边界**：单户及 12 户加拿大郊区低压辐射馈线均仅在 **Volt-VAr 模式**与无 GSF 基准下软件仿真验证（Volt-Watt 留作后续工作），未涉硬件在环或样机测试 [pdf:p5–p6]、[pdf:p10–p11]。
- **原文未报告项**：最终收敛分区数 $N$、各分区 RODLTF 阶数 $(m,n)$ 与系数、$fit_{\rm req}$ 阈值、采样周期 $T_s$、开关频率/直流电压/PLL 增益、单户交叉验证精确 NRMSE、24 h 步长及绝对耗时均未报告 [pdf:p3–p11]。
- **排版核对提示**：正文及 App. A 表号引用与实际印出表序错位（实为 p3 Table I–III、p8 Table IV、p10 Table V–VI）[pdf:p3]、[pdf:p8]、[pdf:p10]、[pdf:p12]；p10 Fig. 9 图注误印电压标题，实图为 24 h 光伏与负荷功率曲线 [pdf:p9–p10]；配变原边正文记 14.4 kV-120/240 V，Fig. 8 标 14.5 kV/240 V [pdf:p8]、[pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与实验配置
- **公式**：状态空间、最小二乘 $V_N=\frac{1}{N}\sum\epsilon^2(k,\theta)$ 与离散 RODLTF 见 Eqs. (1)–(6) [pdf:p4]；啁啾 $x(t)=A\cos(2\pi f(t)+\phi_0)$，原文印作 $f(t)=f_0(f_0/f_1)^{t/T}$ [pdf:p4 Eqs. (7)–(8)]；$fitpercent=100(1-\text{NRMSE})\%$，NRMSE、Adj. $R^2$、AICc、BIC 见 Table II [pdf:p3]、[pdf:p5 Eq. (9)]；五段 Volt-VAr 与限幅 $Q_{\rm ref}=\min(Q,\sqrt{S^2-P_{\rm inv}^2})$ 见 Eqs. (10)–(11) [pdf:p5–p6]；二次 ZIP 负荷与 $P_{\rm MPPT}=\mu I A$（$\mu=16.7\%, A=50.2605\text{ m}^2$）[pdf:p9 Eqs. (12)–(14)]。
- **平台与 PEC（Tables I, III）**：i7-2600 @ 3.40 GHz / 16 GB RAM，MATLAB/Simulink、Python（CasADi/IPOPT）与 GCC [pdf:p6]、[pdf:p10]。额定 8.4 kW、净功率 6.25 kW；LCL 原表按 `Li, Ri, Lo, Ro` 印 `0.1 Ω, 0.0018 H, 0.1 Ω, 0.0018 H`、$C_a=8.8\ \mu\text{F}$；PI-2 为 $K_P=4.5, K_I=60$ [pdf:p3 Table I]。Volt-VAr 折点 $V_L\text{–}V_H$ 为 0.88, 0.92, 0.98, 1.02, 1.08, 1.10 p.u.，$Q_1\text{–}Q_4$ 原表印 `6.25, 0, 0, -6.25 kW` [pdf:p3 Table III]。
- **单户与 12 户配网**：单户扰动 0.88–1.1 p.u.（步进 0.01 p.u.、$T=6\text{ s}$、1–32 Hz），$N\in[1,22]$，70%/30% 辨识验证并附 5 段阶跃 [pdf:p6]、[pdf:p8–p9]。12 户含 75 kVA 单相配变（副边 1.02 p.u.、5% 最大压降，Table IV）、100 m 主干（5×20 m，每杆 2 户）+ 20 m 接户线（Table V）、保护 0.88–1.1/重连 0.89–1.09 p.u.，配加州 REDD 1 s 负荷（Stratum D：$Z_p=1.31, I_p=-1.94, P_p=1.63; Z_q=9.20, I_q=-15.27, P_q=7.07$）与芝加哥 SolarAnywhere 1 s 插值辐照 [pdf:p8–p10]。

### 核心量化结果表

| 场景 / 指标 | 条件与基线 | 核心定量结果 | 来源 |
| :--- | :--- | :--- | :--- |
| 总体准确度 | RODLTF vs 详细 PEC（Volt-VAr） | 摘要 >97%，结论 97%（单户精确值未报告） | [pdf:p1]、[pdf:p11] |
| 12 户负荷扫描 | ±75 kW、单位功率因数、无 GSF | 零净负荷副边 1.02 p.u.；仅 H1–H4 ≤1.058 p.u.，其余过压 | [pdf:p10–p11] |
| 24 h 电压（无 GSF） | 均载 ≈4 kW + 8.4 kW PV/户 | H11/12 峰值 1.08 p.u.；H5–H12 过压；建议 PV ≤4.5 kW | [pdf:p11 Fig. 11] |
| 24 h 电压（Volt-VAr） | 12 户启用 Volt-VAr | H11/12 降至 1.059 p.u.（降 ≈0.021 p.u.）；H1–H10 ≤1.058 p.u.；副边 ≈1.02 p.u. | [pdf:p11 Fig. 12] |
| H11/12 电流误差 | RODLTF vs 详细 PEC | 无 Volt-VAr 均 NRMSE 0.67%；启用 Volt-VAr 为 1.98% | [pdf:p11 Fig. 13] |
| 12 户仿真加速比 | Simulink 分区 / C+Python vs 详细 | 分别 2.5× 与 6.5× 加速（绝对耗时未报告） | [pdf:p1]、[pdf:p11] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产定位 | 内容摘要 | 建议回查场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题录、Abstract、Sec. 1 | 作者、基金、摘要指标与引言 | 核对元数据与摘要 |
| [pdf:p2] | Sec. 1、Nomenclature | 建模综述、三项贡献与缩写表 | 核对与 [15] 增量 |
| [pdf:p3] | Fig. 1、Tables I–III | PEC 控制图与逆变器/指标/Volt-VAr 表 | 核对控制流与原印单位 |
| [pdf:p4] | Fig. 2、Eqs. (1)–(8) | SysId 图、状态空间、RODLTF 与啁啾式 | 核对 Eq. (2)(8) 原印 |
| [pdf:p5] | Eqs. (9)–(10)、Alg. 1 | 拟合度、Volt-VAr 式与侧排探测算法 | 核对 `T_run ≠ t` 条件 |
| [pdf:p6] | Eq. (11)、Fig. 3、Sec. 4 | Volt-VAr 分区图与单户协同仿真 | 核对死区与 $r_{ij}$ |
| [pdf:p7] | Algorithm 2（横排） | 二分搜索分区建模伪代码 | 核对迭代停止逻辑 |
| [pdf:p8] | Fig. 4–5、Table IV | 5 阶段框架、啁啾波形与配变表 | 核对 CasADi 流与跳变 |
| [pdf:p9] | Eqs. (12)–(14)、Fig. 6–7 | 单户电流（5 放大框）、阶跃与 ZIP 式 | 核查死区（70–73 s）振荡 |
| [pdf:p10] | Fig. 8–10、Tables V–VI | 12 户拓扑、线/ZIP 表、功率（Fig. 9 误注）、扫描 | 核对拓扑、Fig. 9 轴与表 |
| [pdf:p11] | Sec. 6.2–7、Fig. 11–13 | 24 h 电压、H11/12 电流与加速比 | 核对过压抑制与峰值拟合 |
| [pdf:p12–p13] | App. A、Refs.、简历 | Mendeley [31]、表索引、文献与简历 | 追查 [31][32] 与错位表 |
