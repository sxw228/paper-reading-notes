# Transient Stability Analysis of Renewable Power Generations via VSC-HVDC

**作者**：Xu Zhou, Li Guo, Xialin Li, Zhi Wang, Jiebei Zhu, Chengshan Wang
**出处**：IEEE Transactions on Industrial Electronics, Vol. 72, No. 5, pp. 4889–4899
**年份**：2025
**DOI**：10.1109/tie.2024.3476958
**Zotero key**：2QGPH7ZW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
新能源集群（RPGs）经 VSC-HVDC 送出缺乏大电网支撑，直流大功率阶跃下即便存在小信号稳定平衡点仍可能第一摆失稳 [pdf:p1 Sec. I] [pdf:p4 Sec. II-C]。既有研究多简化构网侧动态或仅计及跟网侧 PLL，未揭示跟网型 RPG（$U_{dc}$–$v_{ac}$）与构网型 VSC-HVDC（$V/f$）的多环耦合机理，也缺高阶非线性快速判稳与功率可行域（PFR）构建方法 [pdf:p1 Sec. I] [pdf:p2 Sec. II-A]。

### 方法机制
1. **同步时间尺度降阶**：忽略 RPG 电流内环与交流电磁暂态，RPG 建为四阶受控电流源（$U_{dc}, I_{tdref}, \theta_{pll}, x_{pll}$），保留 VSC-HVDC 二阶 $V/f$ 电压环（$I_{mdref}, I_{mqref}$），得单机六阶与 $n$ 机通用模型 [pdf:p2–p3 Sec. II-B] [pdf:p3 Fig. 2]。
2. **等效运动方程**：以 $\delta_{pllk}=\theta_{pllk}-\theta_{sm}$ 建运动方程 [pdf:p4 Eq. (13)]；$V_m$ 由含 $V/f$ 动态的高阶模型实时求解，$P_{mk}$ 分解为自耦合 $P_{mkt}$、同步耦合 $P_{mks}$ 与互耦合 $P_{mkjs}$（含互阻尼 $D_{kj}$） [pdf:p4–p5 Sec. III-A]。
3. **数值积分结合面积判据**：沿第一摆轨迹积分求加速面积 $S_{acck}$（$\delta_a\to\delta_b$）与减速面积 $S_{deck}$（$\delta_b\to\delta_c$），$\Delta S_k=S_{acck}-S_{deck}=0$ 稳、$>0$ 失稳，无需积分至 $\delta>\pi$ [pdf:p5 Sec. III-A] [pdf:p6 Sec. III-C]；多机要求全部满足 $S_{acck}\le S_{deck}$ [pdf:p10 Eq. (22)]。
4. **PFR 二分构建**：以 $a=P_n, b=P_0, P_{err}=5$ MW 二分调用判据求最大允许阶跃 $P_{1max}$，量化 $L_{tf}$ 与两侧控制参数对 $\Omega_t$ 的影响 [pdf:p6 Sec. IV-A] [pdf:p7–p9 Sec. IV-B–C]。

### 精确边界条件
- **已验证范围**：PSCAD/EMTDC 详细开关模型对照六阶模型验证了单机 Case 1–3 与三机（$N=3$）Case 4–5 [pdf:p4 Sec. II-C] [pdf:p9–p10 Sec. V]；RT-LAB + TI DSP28335 HIL 验证了 5 组参数（$L_{tf}, k_{pvac}, k_{pudc}, k_{ppll}, k_{pmv}$）的 PFR 边界 [pdf:p7–p10 Sec. IV-B–C, Appendix]。
- **显式前置条件**：扰动后存在小信号稳定平衡点；忽略 RPG 电流内环与交流电磁暂态；主文单机推导取 $k=1$（$P_{mkjs}=0$），仅考察直流有功阶跃 [pdf:p2 Sec. II-B] [pdf:p5 Sec. III-A]。
- **本文未涵盖或未报告**：RPG 改构网、多构网 VSC-HVDC 并联（下垂/VSG）及混联比例列为未来工作 [pdf:p2 Sec. II-A] [pdf:p10 Sec. VI]；未涵盖交流故障；未报告 PSCAD 步长、开关模型类型、RT-LAB 步长与型号、降阶模型定量误差及 CPU 耗时（仅报仿真时刻 0.48 s 对 0.83 s） [pdf:p4 Sec. II-C] [pdf:p6 Sec. III-C] [pdf:p10 Appendix]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **同步点电压与 $V_m$** [pdf:p3 Eqs. (1)–(4)]：$I_{tk}=(I_{tdrefk}-jI_{tqrefk})e^{j\theta_{pllk}}$，$V_{tk}=V_m+Z_{tk}I_{tk}+Z_m(I_{tk}+\sum_{j\ne k}^n I_{tj})$，$V_m=\frac{1}{\omega C_{mf}}\sqrt{(I_{mdref}-\sum I_{tdrefk})^2+(I_{mqref}-\sum I_{tqrefk})^2}$。
- **外环与直流动态** [pdf:p3 Eqs. (5)–(7)]：$I_{mdref}=(V_{mdref}-V_{md})(k_{pmv}+k_{imv}/s)+V_{mq}\omega C_{mf}$，$I_{mqref}=(V_{mqref}-V_{mq})(k_{pmv}+k_{imv}/s)-V_{md}\omega C_{mf}$；$I_{tdref}=k_{pu}U_{dc}+k_{iu}(U_{dc}-U_{dcref})/s$，$I_{tqref}=-k_{pv}V_t$，$\dot{U}_{dc}=(P_{ref}-P_{dc})/(C_{dc}U_{dc})$。
- **等效运动方程** [pdf:p4 Eqs. (13)–(14)]：$J_k\ddot{\delta}_{pllk}=P_{mkt}+P_{mks}+P_{mkjs}-D_k\dot{\delta}_{pllk}-P_{ek}$，其中 $J_k=1/k_{ik}$，$D_k=(k_{pk}/k_{ik})V_m\cos\delta_{pllk}$，$P_{ek}=(V_m+\frac{k_{pk}}{k_{ik}}\dot{V}_m)\sin\delta_{pllk}$。（注：原文 Eq. (13) 左侧分母印作 $\mathrm{d}t$，下方 $k_{ik}, k_{pk}$ 释义与 Eq. (9) 相反；Eq. (5) 下方将 $k_{pmv}, k_{imv}$ 误称 current-loop，而 Fig. 1(c)、Table A1 为 $V/f$ 电压环 [pdf:p3 Eq. (5)] [pdf:p4 Eq. (13)] [pdf:p10 Table A1]。）
- **面积判据与 PFR** [pdf:p5 Eq. (20)] [pdf:p6 Eq. (21)] [pdf:p10 Eq. (22)]：$S_{acck}=\int_{\delta_a}^{\delta_b}(P_{mk}-P_{ek}-D_k\Delta\omega_{pllk})\mathrm{d}\delta$，$S_{deck}=\int_{\delta_b}^{\delta_c}(P_{mk}-P_{ek}-D_k\Delta\omega_{pllk})\mathrm{d}\delta$，$\Delta S_k=S_{acck}-S_{deck}$；多机判稳 $\bigcap(S_{acck}\le S_{deck})$；$\Omega_t\triangleq\{P\in\mathbf{R}\mid x_{P_0}\in\Omega_s(x_{P_0+\Delta P}), P\le P_n\}$。

### 实验配置与基准参数
PSCAD/EMTDC 详细开关模型对照六阶模型 [pdf:p4 Sec. II-C] [pdf:p10 Sec. V]；HIL 为 RT-LAB（主电路）+ TI DSP28335（控制周期 100 $\mu$s），示波器采 $V_{ac}$（100 V/div）与 $\Delta\theta_{PLLk}$（0.2 rad/div），时基 1 s/div [pdf:p7 Fig. 11] [pdf:p10 Appendix, Fig. A1]。Table A1 基准参数：600 MVA、333 kV、50 Hz；$C_{dc}=2000\ \mu\mathrm{F}$；$L_{ft}=L_{fm}=0.088$ H，$C_{ft}=C_{fm}=1\ \mu\mathrm{F}$；$R_{tf}=0.001\ \Omega, L_{tf}=0.5$ H；$k_{pu}=0.03, k_{iu}=0.05, k_{pv}=0.03, k_{ppll}=0.01, k_{ipll}=0.1, k_{pmv}=0.07, k_{imv}=0.4, k_{pmi}=14.285, k_{imi}=100$ [pdf:p10 Table A1]。

### 核心量化结果表
| 工况 / 验证项 | 条件 | 关键量化指标 | 结论 | 出处 |
| :--- | :--- | :--- | :--- | :--- |
| 单机 Case 1 | 300→500 MW | $S_{acck}=9.79$ ($S_{amk}=48.53, S_{aek}=38.73$)；$S_{deck}=9.79$ ($57.92, 67.71$) | YES | [pdf:p5 Table I] [pdf:p6 Table II] |
| 单机 Case 2 | 500→587 MW | $S_{acck}=4.12$ ($50.58, 46.46$)；$S_{deck}=4.12$ ($57.04, 61.16$) | YES | [pdf:p5 Table I] [pdf:p6 Table II] |
| 单机 Case 3 | 300→587 MW | $S_{acck}=27.64$ ($125.02, 97.38$)；$S_{deck}=9.60$ ($159.67, 169.27$) | NO | [pdf:p5 Table I] [pdf:p6 Table II] |
| 判稳时刻 | Case 3 | 所提法点 A：$0.48$ s；数值积分点 B（$\delta>\pi$）：$0.83$ s | 提前 0.35 s | [pdf:p6 Sec. III-C] [pdf:p7 Fig. 8] |
| 基准 PFR | $P_0=300$ MW | $L_{tf}=0.45$ H 最大阶跃 $\Delta P=285$ MW（300→585 MW） | 稳定边界 | [pdf:p6 Sec. IV-A] [pdf:p7 Fig. 9] |
| HIL：$L_{tf}$ | $a_1$: 100→500 MW | $0.47$ H 稳；$0.50$ H 失稳 | 吻合 PFR | [pdf:p7 Figs. 10–11] |
| HIL：$k_{pvac}$ | $c_1$: 200→500 MW | Fig. 13：$0.03$ 稳、$0.01$ 失稳 | 见微差(2) | [pdf:p8 Figs. 12(a), 13] |
| HIL：$k_{pudc}$ | $d_1$: 300→450 MW | Fig. 14：$0.03$ 稳、$0.003$ 失稳 | 见微差(2) | [pdf:p8 Figs. 12(b), 14] |
| HIL：$k_{ppll}$ | $f_1$: 100→550 MW | $0.10$ 稳；$0.03$ 失稳 | 吻合 PFR | [pdf:p8 Figs. 15–16] [pdf:p9 Sec. IV-C] |
| HIL：$k_{pmv}$ | $h_1$: 100→500 MW | $0.07$ 稳；$0.17$ 失稳 | 见微差(3) | [pdf:p8 Fig. 17(a)] [pdf:p9 Fig. 18] |
| 三机 Case 4 | 300→500 MW | VSC1(0.50 H): 10.58；VSC2(0.47 H): 9.25；VSC3(0.45 H): 8.53 | YES | [pdf:p9 Table III, Fig. 19] |
| 三机 Case 5 | 300→587 MW | VSC1: 27.64 / 9.60 (NO)；VSC2: 5.51 (YES)；VSC3: 4.56 (YES) | 失稳(见(4)) | [pdf:p9 Table III, Figs. 20–21] |

**原稿口径微差**：(1) Fig. 10 蓝线 $\Omega_{t1}$ 为 $L_{tf}=0.45$ H，p6 误述 0.47 H [pdf:p6 Sec. IV-B] [pdf:p7 Fig. 10]；(2) p8 对 $c_1$ 正文现“0.03、0.01 稳，0.30 失稳”与“0.01、0.001”，Fig. 13 实为 0.03 稳、0.01 失稳；$d_1$ Fig. 14 实为 0.03 稳、0.003 失稳，p8 末段印作 0.01、0.001 [pdf:p8 Figs. 12–14]；(3) Fig. 17 图注误印 PLL 参数（实为 $k_{pmv}$ 与 $k_{imv}$）；Fig. 18 图注误印 $K_{ppll}=0.17$（实为 $k_{pmv}=0.17$，p9 误将 $h_1$ 写 $i_1$）；Table A1 额定 $k_{ppll}=0.01$ 与 Fig. 15(a) 的 0.10 不同 [pdf:p8 Figs. 15, 17] [pdf:p9 Fig. 18] [pdf:p10 Table A1]；(4) Table III 第二组误印“Case4”（实为 Case 5），VSC1 面积在 Table III 为 27.64 与 9.60、Fig. 20 标 28.84 与 10.60 [pdf:p9 Table III, Fig. 20]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产与章节 | 核心内容 | 直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | Abstract, Sec. I | IEEE TIE 2025 Vol. 72 No. 5 p. 4889、作者与天津大学、动机与贡献 | 核对出处与立论 |
| [pdf:p2] | Sec. II-A–B, Fig. 1 | 主电路拓扑、$U_{dc}$–$v_{ac}$ 与 $V/f$ 控制框图、两条假设 | 核对框图与假设 |
| [pdf:p3] | Sec. II-B, Fig. 2, Eqs. (1)–(11) | 降阶框图（4+2 阶）、$dq$ 相量图与单机六阶方程 | 核对公式（文本乱码） |
| [pdf:p4] | Sec. II-C, Fig. 3, Eqs. (12)–(17) | PSCAD 与六阶模型 Case 1–3 波形、运动方程与耦合项 | 核对波形与方程 |
| [pdf:p5] | Sec. III-A–C, Fig. 4, Table I, Eqs. (18)–(20) | 互耦合项 $P_{mkjs}$、面积示意图、Case 1–3 表与积分判据 | 核对 EAC 积分限 |
| [pdf:p6] | Sec. III-C, Fig. 5, Table II, Sec. IV-A–B, Alg., Eq. (21) | Case 1 曲线、Table II 面积明细、PFR 定义与二分算法 | 核对 Table II 与算法 |
| [pdf:p7] | Figs. 6–11, Sec. IV-B–C | Case 2–3 曲线、0.48 s 对 0.83 s 曲线、$L_{tf}$ PFR 与 HIL 实测 | 核对时刻与 $L_{tf}$ |
| [pdf:p8] | Figs. 12–17, Sec. IV-C | 两侧控制参数 PFR 簇及三组 HIL 示波器实测 | 核对敏感度与微差 |
| [pdf:p9] | Figs. 18–21, Table III, Sec. IV-C, Sec. V | $k_{pmv}$ HIL 实测、三机 Case 4–5 Table III 与仿真波形 | 核对多机与微差 |
| [pdf:p10] | Eq. (22), Sec. V–VI, Appendix, Table A1, Fig. A1 | 多机判据、结论、Table A1 参数表、RT-LAB+DSP28335 实物图 | 核对参数与 HIL |
| [pdf:p11] | Refs. [7]–[20], 作者简介 | 参考文献（至 p. 4899）与六位作者简介 | 追溯引文与作者 |
