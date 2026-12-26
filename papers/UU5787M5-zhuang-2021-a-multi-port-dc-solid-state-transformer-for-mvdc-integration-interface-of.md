# A Multiport DC Solid-State Transformer for MVDC Integration Interface of Multiple Distributed Energy Sources and DC Loads in Distribution Network

**作者**：Yizhan Zhuang, Fei Liu, Yanhui Huang, Shiwen Wang, Shangzhi Pan, Xiaoming Zha, Xiaoguang Diao
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 2, pp. 2283–2296
**年份**：2022
**DOI**：10.1109/TPEL.2021.3105528
**Zotero key**：UU5787M5
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统含 LVDC 与 MVDC 双母线的直流配电网中，光伏（PV）、储能与直流负荷需经额外 LVDC 变换器接入 LVDC 母线，再经 ISOP 型 DCSST 接入 MVDC 母线，存在两级变换、成本高、各直流单元无电气隔离及 LVDC 母线短路致整站停运等缺陷 [pdf:p1–p2 Sec. I, Fig. 1]。既有输入独立输出串联（IIOS）架构虽取消了 LVDC 母线，但各子模块（SM）功率差异会引起 MVDC 侧均压失衡；有源功率均衡器需增加 $N-1$ 组开关与电感，已有 $LC$ 支路方案仅面向纯 PV 接入 [pdf:p2 Sec. I]。本文提出面向多分布式电源与直流负荷直接接入 MVDC 母线的多端口直流固态变压器（MDCSST）及其控制与参数设计方法 [pdf:p1–p2 Abstract, Fig. 2]。

### 方法机制
1. **IIOS 拓扑与无源 $LC$ 支路**：MDCSST 由 $N$ 个 DAB 子模块构成，低压侧全桥（FB 端口）独立接 PV、储能或负荷，高压侧半桥（HB 端口）串联构成 MVDC 母线，高频变压器提供电气隔离 [pdf:p2–p3 Fig. 2(b), Fig. 3]。相邻 SM 半桥中点间跨接串联 $L_B C_B$ 支路，无需额外开关即可传递差额功率并维持 HB 均压 [pdf:p2–p4 Sec. II-A, II-C, Fig. 6]。
2. **双移相传输**：SM 内部调节 $S_1$ 与 $Q_1$ 移相角 $\varphi_{\text{SM}} \in [-T_s/4, T_s/4]$ 控制 FB 平均电流 $i_{F\_\text{AVE}}$ [pdf:p3 Sec. II-B, Fig. 4–5]；相邻模块调节 $Q_1$ 与 $Q_3$ 移相角 $\varphi_B \in [-T_s/4, T_s/4]$ 控制 $LC$ 支路功率，稳态伏秒平衡满足 $V_{CB}=V_H$ [pdf:p3–p4 Sec. II-C, Fig. 6–8]。
3. **四类端口控制与前馈均压**：SM 对应四类闭环：恒 FB 电流（CFBC，储能）、恒 FB 电压（CFBV，负荷）、扰动观察+电流闭环（MPPT，PV）及恒母线电压双闭环（CBV，离网由储能或 PV 稳压）[pdf:p4 Sec. III-A, Fig. 9]。$LC$ 支路采用“相邻 HB 压差 PI 反馈 + 基于各 SM 功率的期望移相角 $\varphi_{B\_e}$ 前馈”，使任一 SM 功率突变时全部支路同步响应 [pdf:p4–p5 Sec. III-B, Fig. 10, Eq. (6)–(7)]。
4. **六种运行模式与软开关/损耗特性**：以五模块（2 PV、2 储能、1 负荷）为例定义并网（Mode 1–3）与离网（Mode 4–6）切换逻辑 [pdf:p5–p6 Sec. III-C, Fig. 11]。理论分析表明半桥 $Q_1, Q_2$ 可实现 ZVS 开通但为硬关断，其导通电流近似取决于全部 SM 平均功率（离网趋零），呈大关断损耗、小导通损耗特征 [pdf:p7–p8 Sec. III-E, Fig. 12–13, Eq. (20)–(26)]。

### 精确边界条件
- **已验证范围**：MATLAB/Simulink 五模块仿真（4 kV MVDC、400 V 低压口、50 kHz、100 ns 步长），覆盖并网 Mode 2→1 与离网 Mode 4→6→4 阶跃 [pdf:p8–p9 Sec. IV-A, Table II, Fig. 14–15]；五模块缩比样机实验（480 V 母线、48 V 低压口、20 kHz、ETD49/PC95 11:11 变压器），覆盖 Mode 1–6 切换与稳态高频波形 [pdf:p9–p12 Sec. IV-B, Table II–III, Fig. 16–20]。
- **显式前置条件**：宽范围软开关需 $V_F \approx V_H/(2n_T)$；损耗推导取 1:1 变比并假设名义移相角较小以降低电流换向（CRP）损耗 [pdf:p3]、[pdf:p7]；仿真 MOSFET 仅建模通/断态 [pdf:p8]；实验未接真实 PV 阵列与 P–V 曲线，改用 48 V 恒压源配恒流控制模拟 PV，MVDC 电网用直流源并联 500 $\Omega$ 电阻 $R_g$ 模拟且忽略线路参数 [pdf:p9 Sec. IV-B]。
- **本文未涵盖或未报告**：未报告实测整机效率、分项损耗与温升（仅由理论/实测电流差说明存在损耗）[pdf:p10–p12]；未报告 PI 参数、数字控制器型号与采样周期、死区时间、短路故障切除或冗余容错实验 [pdf:p4–p5]、[pdf:p9–p12]；未与有源均衡器 IIOS 做实验级效率对比。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
1. **SM 传输与漏感设计**（$\varphi_{\text{SM}} \in [-T_s/4, T_s/4]$，正取负号、负取正号）[pdf:p3 Eq. (2)–(3)]、[pdf:p5–p6 Eq. (8)–(10)]：
   `i_F_AVE = V_F(∓2φ_SM + T_s)φ_SM / (T_s L_SM)`，`L_SM ≤ V_F^2 T_s / (8|P_SM|)`
   *注：p3 Eq. (1) 误印为 `(V_H ± V_F/(2n_T))`，与同页正文及 Fig. 4 `V_F ± V_H/(2n_T)` 位置相反 [pdf:p3]。*
2. **$LC$ 支路传输、前馈功率与参数设计**（允许纹波率 $\rho$，$P_{B\_\max}=\max_k |P_{B\_k}|$）[pdf:p4 Eq. (4)–(5)]、[pdf:p5 Eq. (7)]、[pdf:p6–p7 Eq. (11)–(19)]：
   `i_B1_AVE = -i_B2_AVE = V_H(∓2φ_B + T_s)φ_B / (4 T_s L_B)`，`P_B_k = [(N-k)∑_{i=1}^k P_SM_i - k∑_{i=k+1}^N P_SM_i] / N`
   `L_B ≤ V_H^2 T_s / (32 P_B_max)`，`C_B ≥ T_s P_B_max / (ρ V_H^2)`
   *注：p4 Eq. (5) 前文写 `φ_B ≤ 0` 但式末误印 `φ_B ≥ 0`；同页正文“i_B2 equals i_LSM”实指 `i_LB` [pdf:p4]。*
3. **半桥 $Q_1/Q_2$ 关断/导通电流与损耗**（1:1 变比，$V_H \approx 2V_F$）[pdf:p7 Eq. (21)–(26)]：
   `I_Q_off = I_LSM + I_LB1 + I_LB2`，`i_Q_on ≈ -(2/V_H)·(1/N)∑P_SM_i`
   `P_SW = 0.5 I_Q_off V_H t_off + 0.5 C_oss V_H^2 f_s`，`P_CON ≈ 0.5 |i_Q_on|^2 r_Q_on`

### 系统配置与核心量化表
**表 A：传统 LVDC+DCSST 与 MDCSST 对比（$N$ 单元，由 Table I 图像核录）** [pdf:p2 Table I]

| 指标 | Traditional type | MDCSST based type |
|---|---|---|
| LVDC 母线 / 变换级数 | 1 / 2 | None / 1 |
| 开关数*（含 IGBT/MOSFET 与二极管） | 8N | 6N |
| 电感 / 电容数 | 2N / 3N | 2N−1 / 3N−1 |
| 直流单元间隔离 | No | Yes |

**表 B：五模块仿真与实验参数（由 Table II–III 图像及正文核录）** [pdf:p8 Table II]、[pdf:p9 Table III, Sec. IV-B]

| 参数项 | 仿真（Simulink, 100 ns） | 实验样机（5 SM） |
|---|---|---|
| MVDC / 单模块 $V_H$ | 4 kV / 800 V | 480 V / 96 V（Chroma 62100H-600S + 500 Ω 1500 W） |
| PV 口（SM#1–2） | 403 V（13串×4并, 230.64 W, 31 V/7.44 A）/ 12 kW | 48 V / 288 W（IETCH-IT6513D 恒压源模拟） |
| 储能（SM#3–4） | 满充 428 V（截止 276 V），40 Ah，17.39 A（30 s） | Table II 记 50 V、16 Ah、12 串；Table III 记 44.4 V、22 Ah、20C |
| 负荷（SM#5） | 10 Ω（双电阻切换）/ 400 V / 16 kW（双路 32 kW） | 6 Ω（双 RXLG-800W 12 Ω 并联+接触器 $T_1$）/ 48 V / 384 W |
| SM 主参数 | 变比 1:1 / $L_{\text{SM}}$=4.27 μH / $f_s$=50 kHz | 11:11（ETD49 PC95, $L_m$=562 μH, 54×54×15 mm³, 223 g）/ 9.6 μH / 20 kHz |
| $LC$ 支路 | $L_B$=1.07 μH / $C_B$=160 μF | $L_B$=7 μH / $C_B$=180 μF |

*注记：电池容量 Table II（16 AH）与 Table III（22 Ah）存在口径微差；p9 变压器频率误印“−20 kHz”；p8 负荷突变时刻误印“t = 0.1 s”（图及前文为 1 s）[pdf:p8–p9]。*

**表 C：仿真与实验工况定量结果** [pdf:p8–p12 Fig. 14–15, Fig. 17–19]

| 场景 | 模式切换 | 关键电流（理论 vs 实测）与电压波动 | 定位 |
|---|---|---|---|
| 并网仿真 | Mode 2→1（$t=1$ s） | 负荷 80→40 A，PV 24 kW，$i_{\text{bus}}$ 由 −2 变至 +2 A；$\Delta v_H$=8–20 V，$\Delta v_{F\_5}$=18 V | [pdf:p8 Fig. 14] |
| 离网仿真 | Mode 4→6→4（1 s, 3 s） | 负荷 80→40 A，PV 30→15 A；储能单路 +10→−10→+5 A；$\Delta v_H$=10–50 V（恢复 ~0.6 s），$\Delta v_{\text{bus}}$=25 V，$\Delta v_{F\_1,2}$=62 V | [pdf:p9 Fig. 15] |
| 并网实验 | Mode 1→2→1（$t_1, t_2$） | PV 576→288 W，负荷 384→192 W；$i_{\text{bus}}$ 理论 0.4、−0.2、0.2 A，实测 0.32、−0.22、0.18 A；$v_F\approx 48$ V、$v_H\approx 96$ V、$v_{\text{bus}}\approx 480$ V | [pdf:p10–p11 Fig. 17] |
| 离→并网 | Mode 4→3→2（$t_3, t_4$） | PV 76.8 W，负荷 384 W；Mode 4 储能理论 3.2/实测 3.4 A；Mode 3 充电 −2 A，$i_{\text{bus}}$ 理论 1.04*/实测 −1.1 A；Mode 2 理论 0.64/实测 −0.7 A | [pdf:p11 Fig. 18] |
| 并→离网 | Mode 1→6→5（$t_5, t_6$） | PV 528 W，负荷 384 W；Mode 1 $i_{\text{bus}}$ 理论 0.3/实测 0.25 A；Mode 6 储能充电理论 1.5/实测 −1.2 A；Mode 5 PV 理论 4/实测 4.2 A | [pdf:p11–p12 Fig. 19] |

*注：p11 Mode 3 将 499.2/480=1.04 A 分子误印为 576；p12 Fig. 19 图注将离网时刻 $t_5$ 误印为 $t_3$ [pdf:p11–p12]。*

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 资产 | 页面核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I、Fig. 1 | 元信息、研究动机、传统 LVDC+MVDC 双母线 DCSST 结构 | 核对真实题名（Multiport）与传统架构基准 |
| [pdf:p2] | Sec. I、Fig. 2、Table I | 综述、MDCSST 配电网与 IIOS+$LC$ 主电路、器件对比表（嵌入图） | 核对主拓扑接线与 Table I 器件数 |
| [pdf:p3] | Sec. II-A–C、Fig. 3–6、Eq. (1)–(3) | 单 SM 电路与波形、$i_{F\_\text{AVE}}$ 曲线、$LC$ 支路电路与方程 | 核对 SM 移相定义与 Eq. (1) 笔误 |
| [pdf:p4] | Sec. II-C、III-A–B、Fig. 7–9、Eq. (4)–(5) | $LC$ 波形与特性曲线、SM 四类控制框图（CFBC、CFBV、MPPT、CBV） | 核对 $LC$ 伏秒平衡、控制极性与 Eq. (5) 笔误 |
| [pdf:p5] | Sec. III-B–D、Fig. 10、Eq. (6)–(9) | $LC$ 电压闭环+功率前馈框图、功率分配方程、六模式定义 | 核对前馈公式 Eq. (7) 与六模式控制逻辑 |
| [pdf:p6] | Sec. III-C–D、Fig. 11、Eq. (10)–(18) | 五模块六模式状态转移总图、$L_{\text{SM}}$、$L_B$、$C_B$ 参数设计公式 | 核对六模式切换条件与无源元件选型公式 |
| [pdf:p7] | Sec. III-D–E、Fig. 12–13、Eq. (19)–(26) | 第 $k$ 模块上下支路拓扑、ZVS/CRP 波形、$Q_1/Q_2$ 损耗模型 | 核对半桥 ZVS 条件、CRP 区间与导通电流化简 |
| [pdf:p8] | Sec. III-E、IV-A、Table II、Fig. 14 | 仿真/实验参数表（嵌入图）、Simulink 建模、并网仿真波形 | 核对 Table II 参数与并网暂态 $\Delta v$ |
| [pdf:p9] | Sec. IV-A–B、Fig. 15、Table III | 离网仿真波形、实验器材表（嵌入图）、样机与变压器说明 | 核对离网暂态、Table III 型号及容量差异 |
| [pdf:p10] | Sec. IV-B、Fig. 16–17 | 实验原理图、样机与 ETD49 变压器实物照、Mode 1↔2 实测波形 | 核对实验接线（$R_g, T_1, T_2$）与并网实测 |
| [pdf:p11] | Sec. IV-B、Fig. 18 | Mode 1–6 实验文字数据、Mode 4→3→2 实测示波器波形 | 核对离转并网实测波形与电流损耗差 |
| [pdf:p12] | Sec. IV-B、V、Fig. 19–20、Ref. [1] | Mode 1→6→5 实测波形、稳态 20 kHz 高频电感/驱动波形、结论 | 核对并转离网与稳态开关波形一致性 |
| [pdf:p13] | Ref. [2]–[30]、作者简介（前 3 位） | 参考文献（含团队前期工作 [26][29]）与前三位作者简历 | 追踪引文脉络与前期工作 |
| [pdf:p14] | 作者简介（后 4 位） | Shiwen Wang、Shangzhi Pan、Xiaoming Zha、Xiaoguang Diao 简历 | 核对作者研究背景 |
