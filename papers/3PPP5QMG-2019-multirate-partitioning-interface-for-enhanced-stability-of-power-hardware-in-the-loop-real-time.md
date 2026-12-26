# Multirate Partitioning Interface for Enhanced Stability of Power Hardware-in-the-Loop Real-Time Simulation

**作者**：Georg Lauss, Kai Strunz
**出处**：IEEE Transactions on Industrial Electronics, Vol. 66, No. 1, pp. 595–605
**年份**：2019
**DOI**：10.1109/tie.2018.2826482
**Zotero key**：3PPP5QMG
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
功率硬件在环（PHIL）实时仿真中，数字电网模型与物理电力电子设备间的功率接口（PI）直接影响闭环稳定性与系统带宽。缩小步长可提升稳定性和精度，但单速率（SR）仿真中整网步长受实时计算约束（单步耗时不得超步长）而存在下限 [pdf:p1–p2 Abstract, Sec. I–II]。

### 方法机制
1. **SR 电压型理想变压器模型（ITM）基线**：基于分段线性与戴维南等效，软件侧 $S_1$ 为电压源 $U_S$ 串阻抗 $Z_1(s)$，硬件侧 $S_2$ 为阻抗 $Z_2(s)$ [pdf:p2 Sec. II, Fig. 1]。PI 含数字接口（输出延迟 $\tau_{Do}=\tau_S$、输入延迟 $\tau_{Di}=\tau_S$，环路延迟 $\tau_D=2\tau_S$）、外部信号处理（DAC/ADC 及滤波 $T_{SH,FW}(s), T_{HS,FB}(s)$）与模拟接口（电压型功放 $T_{VA}(s)$、电流传感器 $T_C(s)$）[pdf:p2–p3 Sec. II, Fig. 2]。
2. **多速率分区（MRP）架构**：将数字网络 $S_1$ 拆为 $N$ 个子系统 $S_{11},\dots,S_{1N}$（阻抗 $Z_{11}(s),\dots,Z_{1N}(s)$），随靠近 PI 逐级减小步长 $\tau_{S1},\dots,\tau_{SN}$ [pdf:p3–p4 Sec. III-A, Fig. 3]。主子系统 $S_{11}$ 保持较大步长与较高复杂度；快子系统 $S_{12},\dots,S_{1N}$ 复杂度更低、步长更小（步长比不必为整数，各分区须与全局实时时钟同步）；实践指引中 $S_{12}$ 采样率可取 $S_{11}$ 的 5–10 倍以实现动态解耦 [pdf:p4 Sec. III-A]。
3. **虚拟接口（VI）与双环稳定性分析**：相邻软件子系统经虚拟接口 $\text{VI}_i$（数字电压/电流源及内部处理 $T_{VI,FW,i}, T_{VI,FB,i}$）在较大步长末等距交换数据，环路延迟由较大步长决定（$\tau_{Si}>\tau_{S(i+1)}$ 时为 $2\tau_{Si}$）[pdf:p4 Sec. III-A, Fig. 4]。以 $N=2$（$Z_1=Z_{11}+Z_{12}$）为例，系统形成快内环（$S_{12}$ 经 PI 连 $S_2$，延迟 $\tau_{D,2}$）与主外环（$S_{11}$ 经 $\text{VI}_1$ 连快内环，累计延迟 $\tau_D=\tau_{D,1}+\tau_{D,2}$），两环并行计算；整体稳定需内外环均满足 Nyquist 判据，并通过反馈一阶低通滤波器限定最大稳定带宽 $BW_{SYS}$ [pdf:p4–p6 Sec. III-B–C, Fig. 5–8]。

### 精确边界条件
- **已验证范围**：① SISO 频域稳定性解析对比（$N=2$，纯阻性等值阻抗，功放延迟 $\tau_{D,VA}=4\,\mu$s 与 $25\,\mu$s）[pdf:p6–p7 Sec. III-C, Table I, Fig. 9–10]；② 低压配电网 MIMO PHIL 实验（230 V / 50 Hz 三相源、节点 “a” 并联两台 4.6 kVA 光伏逆变器、$\tau_{S1}=100\,\mu$s 与 $\tau_{S2}=25\,\mu$s、$Q(U)$ 稳态与暂态响应），以及第一阶段纯硬件实测对照确认 [pdf:p7–p10 Sec. IV, Appendix, Table II, Fig. 11–16]。
- **显式前置条件**：假设分段线性与连续时间域分析；各分区时钟与主时钟同步；解析案例将 $Z_1, Z_{11}, Z_{12}$ 简化为纯欧姆电阻，并设前向处理与电流采样理想（$T_{VI,FW,1}T_{SH,FW}T_C=1$）；分区数 $N$ 无通用公式，须依网络规模与 DRTS 能力逐案确定 [pdf:p2 Sec. II]、[pdf:p4 Sec. III-A]、[pdf:p6–p7 Sec. III-C]。
- **本文未涵盖或未报告**：未报告实验用 DRTS 型号、核数、是否实际用 FPGA 及实测单步耗时；未报告功放与逆变器型号；未报告实验案例中 $Z_{11}$ 与 $Z_{12}$ 的具体拆分数值；未给出第一阶段纯硬件与 MRP PHIL 对比的波形或量化误差；未给出 SR 接口时序图（Appendix Fig. 15–16 仅含 MRP）；未实测 CIGRE 或 IEEE 大规模基准配电网（仅说明数字侧可扩展）[pdf:p7–p10 Sec. IV-A–B, Appendix]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **SR ITM 开环传递函数与延迟** [pdf:p3 Eq. (1)–(4)]：$F_O(s)=U_{Z1}(s)/U_D(s)=T_{SH,FW}T_{VA}T_C T_{HS,FB}Z_1(s)e^{-s\tau_D}/Z_2(s)$，$\tau_D=\tau_{Do}+\tau_{Di}=2\tau_S$。
- **Nyquist 特征方程（SISO / MIMO）** [pdf:p3 Eq. (5)–(6)]：$1+F_O(s)=0$，$\det(\mathbf{I}+\mathbf{F}_O(s))=0$。
- **VI 延迟与 $N=2$ 快内环闭环传递函数** [pdf:p4–p5 Eq. (7), (9)–(13)]：$\tau_{D,i}=\tau_{Do,i}+\tau_{Di,i}$，$\tau_{D,2}=\tau_{Do,2}+\tau_{Di,2}$，
  $T_1(s)=I_{D,12}/U_{S,12}=[T_{SH,FW}T_{VA}T_C T_{HS,FB}e^{-s\tau_{D,2}}/Z_2]/[1+T_{SH,FW}T_{VA}T_C T_{HS,FB}(Z_{12}/Z_2)e^{-s\tau_{D,2}}]$。
- **$N=2$ MRP 主外环开环传递函数** [pdf:p5–p6 Eq. (14)–(21)]：令 $T_{D1}=e^{-s\tau_{D,1}}, T_{D2}=e^{-s\tau_{D,2}}, T_D=e^{-s(\tau_{D,1}+\tau_{D,2})}$，
  $F_O(s)=U_{Z11}/U_{D,11}=[T_{VI,FW,1}T_{SH,FW}T_{VA}T_C T_{HS,FB}T_{VI,FB,1}Z_{11}T_D]/[Z_2+T_{SH,FW}T_{VA}T_C T_{HS,FB}Z_{12}T_{D2}]$；MIMO 矩阵形式见 [pdf:p6 Eq. (21)]。
- **滤波器、功放与简化开环模型** [pdf:p6 Eq. (22)–(28)]：反馈滤波器 $T(s)=1/(s/(2\pi f_C)+1)$；功放 $T_{VA}(s)=e^{-s\tau_{D,VA}}/(s^2\cdot 2.9\times 10^{-7}\,\mu\text{s}^2+s\cdot 0.8\,\mu\text{s}+1)$；在 $T_{VI,FW,1}T_{SH,FW}T_C=1$ 下得简化式 $F_{O,SR}(s)$ 与 $F_{O,MRP}(s)$ [pdf:p6 Eq. (27)–(28)]。

### 实验配置
- **电网与分区**：三相源 $U_{L1}, U_{L2}, U_{L3}$ 额定 230 V / 50 Hz；至节点 “a” 规范阻抗（IEC TR 60725）为 $Z_{L1,a}=Z_{L2,a}=Z_{L3,a}=0.25+j0.15\,\Omega$，$Z_{Na}=0.15+j0.10\,\Omega$。SR 步长 $\tau_S=100\,\mu$s；MRP 步长 $\tau_{S1}=100\,\mu$s、$\tau_{S2}=25\,\mu$s [pdf:p7–p8 Sec. IV-A, Fig. 11]。
- **硬件与工况**：两台 $P_{AC,nom}=4.6$ kVA 逆变器 InvL1a,I 与 InvL1a,II 并接于节点 “a” L1-N，直流由带宽 3 kHz 线性 PV 模拟器 PVAS 1/2 供电；两路 PI 用相同功放（Eq. (25)）与 LEM PR30 电流探头；实验台配实物电网阻抗支持纯硬件测试 [pdf:p8–p9 Sec. IV-A, Fig. 12]。$Q(U)$ 依 VDE-AR-N 4105 设置；Appendix 时序含稳态区间（$[0,11], [32,46], [66,76]$ s）、$t\in[28,30]$ s 期间 InvL1a,I 有功突降至 0 再复至 0.75 p.u. 及两次功放预设电网电压变化 [pdf:p8 Sec. IV-A]、[pdf:p10 Appendix, Fig. 15–16]。

### 核心量化表

**表 2.1：SISO 解析稳定性参数与结论（补录自图像表 Table I 与 Fig. 9–10）** [pdf:p6–p7 Table I, Sec. III-C, Fig. 9–10]

| 算例 | $\tau_{D,SR}$ ($\mu$s) | $\tau_{D,MRP,1}$ ($\mu$s) | $\tau_{D,MRP,2}$ ($\mu$s) | $\tau_{D,VA}$ ($\mu$s) | $f_{C,SR}$ (kHz) | $f_{C,VI,1,MRP}$ / $f_{C,HS,MRP}$ (kHz) | $Z_1/Z_{11}/Z_{12}/Z_2$ ($\Omega$) | Nyquist 稳定性与带宽结论 |
|---|---|---|---|---|---|---|---|---|
| setup 1 | 50 | 40 | 10 | 4 | 2.5 | 7.5 / 7.5 | 2 / 1.1 / 0.9 / 1 | 均稳定；MRP 带宽（7.5 kHz）为 SR 3 倍且稳定半径更大 |
| setup 2 | 50 | 40 | 10 | 25 | 2.5 | 7.5 / 7.5 | 2 / 1.1 / 0.9 / 1 | SR 处不稳定边界；MRP 在 3 倍带宽下仍有稳定裕度 |

**表 2.2：MIMO PHIL 逆变器 $P$-$Q$ 参数（补录自图像表 Table II）与实测对比** [pdf:p8–p9 Table II, Sec. IV-A–B, Fig. 13–14]

| 逆变器 | 并网点 | 死区 $[U_{DB,lo}; U_{DB,hi}]$ (p.u.) | 线性区 $[U_{LIN,lo}; U_{LIN,hi}]$ (p.u.) | $\tau_{avg}$ (ms) | $\Delta Q/\Delta t$ ($\%\cdot\text{s}^{-1}$) | 实测最大稳定带宽与 $Q(U)$ 轨迹特征 |
|---|---|---|---|---|---|---|
| InvL1a,I | L1-N | [0.93; 1.07] | [0.91; 1.09] | 20 | 200 | $BW_{SYS,SR}=0.5$ kHz，$BW_{SYS,MRP}=2.5$ kHz（5 倍）；MRP 暂态轨迹超 1.09 p.u.，SR 未超 1.09 p.u. |
| InvL1a,II | L1-N | [0.93; 1.07] | [0.91; 1.09] | 20 | 5 | 共用同网带宽；两接口定性一致但高动态幅值有定量差异 |

### 原稿口径微差与笔误注记
- **分区数表述差异**：[pdf:p4 Sec. III-A] 称 Sec. IV-A 将 $S_1$ 分为三个子系统（$S_{11}$ 及 $S_{12,I}, S_{12,II}$），而 [pdf:p7 Fig. 11] 与 [pdf:p8 Sec. IV-A] 软件侧仅分 $S_{11}$ 与单个 $S_{12}$，硬件侧含 $S_{2,I}, S_{2,II}$。
- **逆变器梯度笔误**：[pdf:p8 Sec. IV-A] 正文写作“InvL1,I ... 200%·s⁻¹，while InvL1,I ... 5%·s⁻¹”（漏字母 a 且重复 InvL1,I）；[pdf:p8 Table II]、[pdf:p9 Fig. 14] 与 [pdf:p10 Fig. 16] 均标明 InvL1a,I 为 200%·s⁻¹、InvL1a,II 为 5%·s⁻¹。
- **线型与符号微差**：[pdf:p7 Sec. III-C] 正文称 Fig. 10 中 SR 为蓝色实线，但 [pdf:p7 Fig. 9–10] 实际绘为蓝色虚线；[pdf:p10 Appendix] 正文与图例记无功上限为 $Q_{LIN,hi}$，图注记为 $Q_{MAX,hi}$；[pdf:p3 Sec. III] “smallest type size” 系 “smallest time step size” 笔误。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 印刷页 | 原文资产编号与章节 | 页面展示内容 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 595 | Title, Abstract, Symbols | 题名、作者、DOI、摘要与大部分符号表 | 核对元数据、符号定义与发表日期 |
| [pdf:p2] | 596 | Symbols (续), Sec. I–II, Fig. 1 | 符号表余项、引言、戴维南建模与 SR 架构图（Fig. 1） | 核对 SR 戴维南等效与软硬件边界 |
| [pdf:p3] | 597 | Sec. II–III, Fig. 2–3, Eq. (1)–(6) | ITM 模型与框图（Fig. 2）、Eq. (1)–(6)、MRP 架构图（Fig. 3） | 核对 ITM 延迟、Nyquist 判据与 MRP 分区 |
| [pdf:p4] | 598 | Sec. III-A–B, Fig. 4–5, Eq. (7) | 虚拟接口模型（Fig. 4）、VI 延迟式、$N=2$ 电路模型（Fig. 5） | 核对 VI 双向信号交换与 $N=2$ 接线 |
| [pdf:p5] | 599 | Sec. III-B, Fig. 6–8, Eq. (8)–(15) | $N=2$ 整体框图（Fig. 6）、快内环/主外环框图（Fig. 7–8）与推导 | 复核内外双环信号流与 Eq. (13)/(15) |
| [pdf:p6] | 600 | Sec. III-B–C, Eq. (16)–(28), Table I | MIMO 扩展 Eq. (21)、功放/滤波器公式与图像表 Table I | 必看原图核对 Table I 数值与 Eq. (21)–(28) |
| [pdf:p7] | 601 | Sec. III-C, IV-A, Fig. 9–11 | setup 1/2 Nyquist 与稳定半径图（Fig. 9–10）、实验电路图（Fig. 11） | 核对稳定裕度对比与 MIMO 实验分区 |
| [pdf:p8] | 602 | Sec. IV-A, Table II, Fig. 12–13 | 图像表 Table II、实验台实物照（Fig. 12）、InvL1a,I $Q(U)$ 图（Fig. 13） | 必看原图核对 Table II 与暂态超限差异 |
| [pdf:p9] | 603 | Sec. IV-A–B, Fig. 14 | 纯硬件/PHIL 模式说明、结果分析与 InvL1a,II $Q(U)$ 图（Fig. 14） | 核对 InvL1a,II 的 MRP/SR 轨迹差异 |
| [pdf:p10] | 604 | Sec. V, Appendix, Fig. 15–16, Refs. | 结论、Appendix 时序说明与两逆变器 MRP 电压/功率时序图 | 核对稳态/启停暂态窗与波形细节 |
| [pdf:p11] | 605 | Refs. [5]–[30], Biographies | 参考文献 [5]–[30] 与作者简介 | 追查引文出处（IEC TR 60725、VDE-AR-N 4105、[12]） |
