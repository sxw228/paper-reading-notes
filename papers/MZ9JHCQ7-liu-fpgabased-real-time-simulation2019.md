# FPGA-Based Real-Time Simulation of High-Power Electronic System With Nonlinear IGBT Characteristics

**作者**：Chen Liu, Rui Ma, Hao Bai, Zhongliang Li, Franck Gechter, and Fei Gao
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, Vol. 7, No. 1, March 2019
**年份**：2019
**DOI**：10.1109/jestpe.2018.2873157
**Zotero key**：MZ9JHCQ7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高压 IGBT（HVIGBT）变流器 FPGA 实时仿真面临速度与精度权衡：器件级解析模型延迟过高，理想或固定时间开关模型无法刻画不同电压/电流下的开关斜率与杂散电感过压，显式分割则引入步间延迟 [pdf:p1–p3 Sec.I–II] [pdf:p5 Sec.IV]。本文提出计及栅阻与寄生参数的分段 HVIGBT 模型及并行预测–校正求解器，在 25 ns 固定步长下实现高铁牵引系统实时仿真 [pdf:p1 摘要]。

### 方法机制
1. **分段 HVIGBT 模型**：由两电平桥臂电压误差面积分析指出，高压（$V_{dc}\gg V_d,V_{ces}$）主导误差来自随电压变化的开关斜率 [pdf:p2–p3 Sec.II]。基于有源区等效电路（阶跃门极源、栅阻 $R_G$、$C_{ies},C_{cg},g_m$ 及杂散电感 $L_s$），感性开通分延迟、电流上升及 $L_s$ 压降、电压降至 $V_{tail}=k_{tail}(V_{dc}+V_d)$、拖尾 $t_{tail}$ 共 4 段（含续流二极管 $I_{rrm},t_{rr}$）；关断分延迟、电压上升、电流下降及过压 $V_{rr}=L_s(di_{ce}/dt)$ 共 3 段 [pdf:p3–p5 Sec.III]。硬件将 12 条分段式重组为 4 条通用式，分参数寄存器、斜率与状态比较、开关行为 3 级并行计算 $t+h$ 与 $t+2h$ 电压电流（32 bit 总线）[pdf:p6 Fig.11]。
2. **并行预测–校正求解器**：对 $\dot{x}=f(x,u)$ 并行执行预测层（步长 $2h$ 前向欧拉求 $\hat{x}_{n+2}$）与校正层（用上步 $\hat{x}_{n+1}$ 按隐式后向欧拉求 $x_{n+1}$），用预测值解耦网侧电感、直流电容、IGBT 桥臂与牵引电机以消除步间延迟，误差分析达 $O(h^2)$；各单元以 LabVIEW FPGA 单周期定时循环（SCTL）及移位寄存器互联实现 [pdf:p5–p8 Sec.IV–V]。

### 精确边界条件
- **已验证范围**：① Infineon FZ1200R33KF2C（3300 V，1200 A）800 V/1000 A 双脉冲实测对比及 1800 V/1200 A 栅阻扫描 [pdf:p4–p5 Sec.III-C] [pdf:p8 Fig.15]；② 高铁 AC–DC–AC 牵引系统（2 路单相源、2 套单相 4QC 共 8 管、母线电容 $C_d$、2 套三相逆变器共 12 管、2 台静止坐标系异步电机）在 PXIe-7975R（XC7K410T）40 MHz/25 ns 实仿并与 Simulink 对比 [pdf:p7–p9 Sec.V]。
- **显式前置条件**：感性硬开关、上下管驱动一致且为理想阶跃源、高压仅保留主导斜率；求解器要求小步长 $h$ 与 Lipschitz 连续 [pdf:p2–p3 Sec.II–III] [pdf:p5–p6 Sec.IV-A]；牵引算例 4QC 不可控整流、逆变器开环 PWM（载波 2000 Hz，调制比 0.4，基频 50 Hz）、电机恒速 80 rad/s [pdf:p8–p9 Sec.V-C]。
- **本文未涵盖或未报告**：无电热耦合、损耗/结温、外部控制器闭环 HiL 实测及示波器实拍图（Fig. 14(b) 仅示机箱照）[pdf:p8–p9 Sec.V]；未报告 Simulink 开关模型/求解器/步长、双脉冲误差数值、$u_{cd}$ 与 $I_{Ls1}$ 相对 Simulink 文字最大误差、32 bit 定点小数位、$V_{g\pm},V_{th},V_{ces},V_d,L_\sigma$ 及电机 $n_p,J,T_L$ 数值 [pdf:p4–p9 Sec.III–V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与配置
- **核心方程**：开关斜率 $di_{ce}/dt=[g_m(V_{g\pm}-V_{th})-I]/(R_g C_{ies}+g_m L_\sigma)$、$dv_{ce}/dt=(V_{th}-V_{g\pm}+I/g_m)/(R_g C_{cg})$，$V_{rr}=L_s(di_{ce}/dt)$ [pdf:p3–p4 Eq.4,9]；通用式 $I_{ce}=I_{ce0}+A_x+B_x h$、$V_{ce}=V_{ce0}+C_x+D_x h$ [pdf:p6 Eq.20]；预测–校正 $\hat{x}_{n+2}=x_n+2h f(t_n,x_n)$、$x_{n+1}=x_n+h f(t_{n+1},\hat{x}_{n+1})$，$|X_{n+1}-x_{n+1}|\le|R_{n+1}|+h L_f|R_{n+1}^p|=O(h^2)$ [pdf:p5–p6 Eq.15–19]；牵引网侧 $R_s$-$L_s$、母线 $C_d$ 离散式及静止 $\alpha\beta$ 坐标系四阶感应电机方程 [pdf:p7 Eq.21–27]。
- **硬件与参数**：NI PXIe-8135 + PXIe-7975R（XC7K410T，400 Mb/s 单端）+ NI 5741（200 MHz），LabVIEW FPGA SCTL 定点 40 MHz/25 ns [pdf:p7–p8 Fig.14]。Table I 双脉冲：$R_G=1.5\ \Omega, g_m=259$ S, $C_{ies}=220$ nF, $C_{res}=2$ nF, $L_s=110$ nH, $t_{d\_on}=280$ ns, $t_{d\_off}=160$ ns, $k_{tail}=0.1, t_{tail}=550$ ns, $I_{rrm}=400$ A, $t_{rr}=0.6\ \mu$s [pdf:p4–p5 Table I]。Table III 牵引：$U_{s1},U_{s2}=3600$ V（50 Hz），$L_{s1}=L_{s2}=2$ mH, $R_s=0.039\ \Omega, C_d=9.01$ mF, $R_G=10\ \Omega, L_s=10$ nH（余同 Table I），电机 $R_{s1}=R_{s2}=0.087\ \Omega, L_{sl1}=L_{sl2}=8.01\text{e-4}$ H, $L_m=0.03469$ H [pdf:p8 Table III]。

### 核心量化表
| 项目 | 口径 / 基准 | 原文报告数值（原表字面值） | 来源 |
|---|---|---|---|
| Total Slices | 已用 / 总量 | 248,985 / 633,550*（39.3%） | [pdf:p8 Table II] |
| Reg / LUT | 已用 / 总量 | Reg 49,823 / 508,400（9.8%）；LUT 68,876 / 254,200（27.1%） | [pdf:p8 Table II] |
| BRAM / DSP48 | 已用 / 总量 | BRAM 101 / 795（12.7%）；DSP48 410 / 1,540（26.6%） | [pdf:p8 Table II] |
| 时钟与延迟 | 40 MHz SCTL | 步长 25 ns；IGBT/元件延迟 1 周期，牵引模型 3 周期 | [pdf:p1 摘要] [pdf:p8 Sec.V-B] |
| 双脉冲与栅阻 | 实测 / 自对比 | 800 V/1000 A $V_{rr}\approx 770$ V（误差未报）；1800 V/1200 A ($R_G=1.5,5.5,10\ \Omega$) $V_{rr}<70$ V | [pdf:p5 Fig.9] [pdf:p8 Fig.15] |
| 预测–校正差 | 延迟 25 ns 对齐 | $u_{cd}$ 最大误差 1e-5 V；$I_{Ls1}<$3e-5 A | [pdf:p8–p9 Fig.16–17] |
| 离线对比 | vs. Simulink | $u_{cd},I_{Ls1}$ 未报最大误差值；$\phi_{r\alpha}<$7e-3 Wb，$\phi_{r\beta}<$8e-3 Wb，$i_{sa1}<4$ A | [pdf:p8–p9 Fig.16–21] |

**原稿口径微差**：① 摘要/结论称步长与 IGBT 执行 25 ns，Sec. V-B 并列说明 40 MHz 下 IGBT/元件延迟 1 周期、牵引模型 3 周期 [pdf:p1 摘要] [pdf:p8 Sec.V-B]；② Table II Total Slices 印为 633,550/248,985（与同表 Reg 508,400、LUT 254,200 差 10 倍量级，照录原值），Table III 误留标题 `UNITS FOR MAGNETIC PROPERTIES`，Table I/III 单位拼作 `omh`，双脉冲与牵引 $L_s$ 为 110 nH 与 10 nH [pdf:p5 Table I] [pdf:p8 Table II–III]；③ 式 (3) 缺 `d`、式 (6)–(7) 印 $L_s dv_{ce}/dt$、式 (11)–(12) 下标误印 `ON`、式 (13) $V_{dc}-V_d$ 与 Fig. 7 $V_{dc}+V_d$ 异号、式 (23) 首项误印 $i_{s1(n)}$、式 (26) $B$ 矩阵错列、Sec. IV-A 误称局部误差 $O(h^2)$ 为 global error [pdf:p3–p7 Sec.III–V]；④ 正文误将 Fig. 7 引为 Fig. 3、Fig. 17(b) 引为 Fig. 2(b)，且将 $\phi_{r\alpha},\phi_{r\beta}$ 称作 d/q 轴并误引 Fig. 20(b) [pdf:p4 Sec.III-B] [pdf:p9 Sec.V-C]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名、摘要、Nomenclature | 题录、DOI、符号表与 IGBT 建模综述 | 核对元数据与符号 |
| [pdf:p2 换流] | Fig. 1–4, Sec. II | 两电平桥臂、$I_0\gtrless 0$ 路径与电压畸变 | 核对死区直通波形 |
| [pdf:p3 开通] | Eq. (1)–(5), Fig. 5–6 | 误差面积、IGBT 等效电路与感性开通 | 核对等效电路与开通式 |
| [pdf:p4 关断] | Eq. (6)–(13), Fig. 7–8 | 关断方程；双脉冲开通对比（标 $I_{rrm},t_{rr},\tau_4$） | 核对关断式与开通图 |
| [pdf:p5 求解] | Table I(图), Fig. 9–10, Eq. (14)–(18) | 纯图片参数表、关断对比（$V_{rr}$）、预测–校正 | 必看：读缺失 Table I |
| [pdf:p6 架构] | Eq. (19)–(20), Fig. 11–12 | 误差阶、3 级 32 bit IGBT 与元件并行框图 | 必看：核 32 bit 框图 |
| [pdf:p7 牵引] | Fig. 13, Eq. (21)–(27) | 牵引主电路（2×4QC+$C_d$+2×逆变器+2×电机） | 核对拓扑与电机矩阵 |
| [pdf:p8 硬件] | Fig. 14–16, Table II–III(图) | FPGA 框图与平台照、纯图片资源/参数表、$R_G$ 与 $u_{cd}$ | 必看：读 Table II–III |
| [pdf:p9 波形] | Fig. 17–21, Sec. V-C | $I_{Ls1}$、$V_{FG}$ 与 $S_1$、磁链 $\phi_{r\alpha},\phi_{r\beta}$ 与 $i_{sa1}$ | 核对牵引波形与误差图 |
| [pdf:p10 结论] | Sec. VI, Ref. [1]–[27] | 全文结论、27 篇文献与前 3 位作者简介 | 追查器件/仿真引文 |
| [pdf:p11 简介] | 后 3 位作者简介 | Zhongliang Li、Franck Gechter、Fei Gao 简历 | 核对作者所属团队 |
