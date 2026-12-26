# Static and Dynamic Power System Load Emulation in a Converter-Based Reconfigurable Power Grid Emulator

**作者**：Jing Wang, Liu Yang, Yiwei Ma, Jingxin Wang, Leon M. Tolbert, Fei (Fred) Wang, Kevin Tomsovic
**出处**：IEEE Transactions on Power Electronics, Vol. 31, No. 4, pp. 3239–3251
**年份**：2016
**DOI**：10.1109/tpel.2015.2448548
**Zotero key**：WFT6K3AE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向多区域可重构电网硬件测试平台（HTB），用三相变流器实现实时负荷模拟，在同一单元上复现静态潮流负荷、三相感应电机启动与加载暂态及 WECC/PSS/E 复合 PQ 母线动态 [pdf:p1–p3]、[pdf:p10–p11]。

### 方法机制
1. **硬件与电流环**：改造 Vacon 三相 IGBT 变流器（10 kHz）挂回馈直流母线，工作于有源整流模式；采样三相线电压与电流，PLL 提取 $\theta$ 与频率作功率不变 $dq$ 变换驱动模型，解耦 $dq$ PI 内环跟踪电流；并联环流用 PWM 同步、共模扼流圈、零序控制及死区补偿抑制 [pdf:p2–p6]。
2. **DSP 排程**：采样、PLL、模型与闭环在 TI TMS320F28335（150 MHz、32 位浮点）100 μs 周期内完成；CAN 用不定期报文中断 [pdf:p7]。
3. **三类负荷**：静态 ZIP 按 Z/I/P 多项式与频率项由 LabVIEW 基准 $P_0,Q_0$ 算 $dq$ 电流，故障跌落切恒阻抗（$p_2=p_3=q_2=q_3=0$，调 $p_1,q_1$）[pdf:p7–p8]；感应电机在同步 $dq$ 建 4 阶标幺状态与机电方程，因 10 kHz 显式欧拉发散，Sec. IV 改用三阶 PECECE [pdf:p9–p10]；复合负荷在 Bus 9 单机合成 ZIP（恒 P+恒 I）、大电机 3L 与小电机 3S，接 Area 2（G3+3.2 mH+L9）[pdf:p10–p11]。

### 精确边界条件
- **已验证范围**：单机电流环频响与 100 Hz 跟踪 [pdf:p5–p6]；Bus 9 静态 ZIP（15 kVA）及单台鼠笼电机空载直启/恒转矩加载（2.55 kVA）实测并对照 Simulink [pdf:p8–p10]；Area 2 单机 ZIP+3L+3S 平方转矩启动（15 kVA）[pdf:p10–p12]。
- **显式前置条件**：电流环视交直流侧恒压（交流由发电机模拟器、直流 400 V 由整流器稳压）[pdf:p4–p5]；三相均衡且依赖 PLL [pdf:p4–p5]、[pdf:p8]；ZIP 限额定电压小幅波动 [pdf:p8]；理想鼠笼模型（$V_{qr}^{pu}=V_{dr}^{pu}=0$）[pdf:p6]、[pdf:p9]。
- **未涵盖或未报告**：未实测三相不平衡、故障切恒阻抗及两区域四机全互联 [pdf:p8]、[pdf:p11]；未报告 PI 参数、滤波电感阻感值、PLL 带宽、ZIP 误差、复合负荷仿真误差、变流器损耗/效率及过流/热限值 [pdf:p4–p12]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式（Eq. (1)–(9) 均标幺值）
- **静态 ZIP（Eq. (1)–(2)）** [pdf:p8]：$P_{ZIP}=P_0(p_1V^2+p_2V+p_3)(1+k_{pf}\Delta f)$，$Q_{ZIP}$ 同形换 $(Q_0,q_{1..3},k_{qf})$；纯静态 $\sum p_i=\sum q_i=1$，典型 $k_{pf}\in[0,3]$、$k_{qf}\in[-2,0]$。
- **ZIP $dq$ 电流（Eq. (3)–(4)，原稿印刷式）** [pdf:p8]：$I_{d\_ZIP\_ref}=(V_qP_{ZIP}+V_dQ_{ZIP})/(V_d^2+V_d^2)$，$I_{q\_ZIP\_ref}=(V_dP_{ZIP}-V_qQ_{ZIP})/(V_d^2+V_d^2)$。
- **感应电机（Eq. (5)–(9)）** [pdf:p10]：Eq. (5) 为含 $r_s,r_r,X_{ss},X_{rr},X_M,\omega,\omega_r,(1/\omega_b)d/dt$ 的 4×1 矩阵；$\lambda_{ds}=X_{ss}i_{ds}+X_mi_{dr}$，$\lambda_{qs}=X_{ss}i_{qs}+X_mi_{qr}$，$T_{em}=\lambda_{ds}i_{qs}-\lambda_{qs}i_{ds}$，$\omega_r=\int_0^t(T_{em}-T_{Load})/(2H)\,d\tau$。

### 实验配置与基线
HTB 用改造 Vacon 三相 IGBT 变流器（通用：Bus 9、$V_{dc}=400$ V、$f_{sw}=10$ kHz、$V_{base}=170$ V、$f_{base}=60$ Hz、无交流滤波电容）与 TMS320F28335（150 MHz、6.67 ns、eZdsp），CompactRIO 经 CAN/以太网接 LabVIEW [pdf:p2]、[pdf:p4]、[pdf:p7–p8]。ZIP 与单电机对照同输入 Simulink；慢动态由 LabVIEW 记录，内部量存 DSP 内存（复合 12.6 s、24 ms 分辨率），示波器拍 $abc$ 波形 [pdf:p6]、[pdf:p8–p11]。

### 核心量化表

| 工况 / 模块 | 关键参数与配置 | 量化结果 / 实测指标 | 定位 |
|---|---|---|---|
| 电流跟踪 | 带宽 1.2 kHz；FFT 窗 5 s | $\le 100$ Hz 幅差 $\le 0.35$ dB、相移 $\le 4^\circ$；$f>100$ Hz FFT $<0.01$ A | [pdf:p5–p6] |
| DSP 耗时 | 100 μs（ZIP+双电机） | ADC 12.55、PLL 10.22、ZIP 3.82、Motor I 9.6、Motor II 7.18、闭环 17.68、其他 2.9 μs；CAN 3.62 μs | [pdf:p7] |
| 静态 ZIP | 15 kVA，$P_0=0.6$，$Q_0=-0.2$，$p_{1..3}=q_{1..3}=0.2/0.2/0.6$，$k_{pf}=1$，$k_{qf}=-1$ | G3 于 2/8.5/14 s 阶跃，实测 $P,Q$ 吻合 Simulink；$V_{ab}$ 为 PWM（误差未报告） | [pdf:p8] |
| 动态单电机 | 2.55 kVA，$X_M=10.32$，$X_{ss}=10.64$，$X_{rr}=10.60$，$r_s=0.02$，$r_r=0.018$，$H=0.13$ s；8 s 载 0.6 | 欧拉发散、PECECE 收敛；实测与仿真 $dq$ 电流差 $<2\%$；$t<2$ s 稳态 5 A 恒流 | [pdf:p9–p10] |
| 复合负荷 | 15 kVA，Area 2（G3+3.2 mH+L9）；ZIP 恒 P 33.8%+恒 I 23.9%（$p_1=q_1=k_{pf}=k_{qf}=0$）；3L 占 P 15.7%（0.9，$H=1$）；3S 26.6%（0.5，$H=0.6$）；平方转矩 | 0–11 s 启动电压跌至 0.8 p.u.；建磁后无功回近 ZIP 稳态（误差原文未报告） | [pdf:p10–p12] |

> **原稿口径注记**：(1) 电机离散法在 Sec. II-D 写 RK4 [pdf:p7]，Sec. IV 写三阶 PECECE [pdf:p9]；(2) Eq. (3)–(4) 印刷分母均为 $V_d^2+V_d^2$ 且 $P$ 乘 $V_q$ 入 $I_d$、乘 $V_d$ 入 $I_q$；Fig. 13(a) 对齐 $V_{ds}$、Fig. 15 对齐 $V_{q\mathrm{stator}}$ 且吸收 $P,Q$ 取负 [pdf:p8–p9]、[pdf:p11]；(3) Table II 标 $H=0.13$ s [pdf:p9]，Nomenclature/Table IV 将 $p,H$ 标 `p.u.` [pdf:p1]、[pdf:p10]；(4) 笔误：p2 误写 Fig. 3(e)（实 3(c)）、p5 称 Fig. 5 上下伯德图为左右、p7 误引 `[39]`（应 `[40]`）、p8 称 Fig. 11(b) 微秒级（实 20 ms/div）、Fig. 4(a)/8 逆变换印 `abc/dq` [pdf:p2]、[pdf:p4–p8]、[pdf:p13]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 资产与章节 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 摘要、Nomenclature、Sec. I | 题录、DOI、符号表与引言 | 核对符号与出版信息 |
| [pdf:p2] | Sec. I、Fig. 1 | PHIL 框图 Fig. 1 与 HTB 概述 | 查 PHIL 信号—功率接口 |
| [pdf:p3] | Sec. I–II、Fig. 2 | 两区域图 Fig. 2(a) 与 HTB 拓扑 Fig. 2(b) | 查节点、母线与电感 |
| [pdf:p4] | Sec. II–II-A、Fig. 3 | 实物 Fig. 3(a)–(b) 与监控 Fig. 3(c) | 核对硬件与通信链路 |
| [pdf:p5] | Sec. II-A–B、Fig. 4 | 模拟器/PLL/PI（Fig. 4）；环流与带宽 | 复现电流环与环流抑制 |
| [pdf:p6] | Sec. II-B–C、Fig. 5–6 | 伯德图 Fig. 5；启动 5 s FFT Fig. 6 | 核对 100 Hz 跟踪与频谱 |
| [pdf:p7] | Sec. II-D、III、Fig. 7–10 | Fig. 7 放大、DSP Fig. 8–9、ZIP Fig. 10 | 查 DSP 100 μs 分项耗时 |
| [pdf:p8] | Sec. III、Table I、Eq. (1)–(4)、Fig. 11 | ZIP 参数、公式与实测/示波器波形 | 核对 ZIP 原式与 PWM 波 |
| [pdf:p9] | Sec. IV、Table II、Fig. 12–13 | 电机框图、PECECE、Table II 与实测 | 核对 $<2\%$ 精度与波形 |
| [pdf:p10] | Sec. IV–V、Table III–IV、Eq. (5)–(9) | 复合占比/参数表与电机 Eq. (5)–(9) | 核对 4×1 矩阵与复合参数 |
| [pdf:p11] | Sec. V、Fig. 14–16 | 3L/3S、Bus 9 电压/PQ 与 $abc$ 波形 | 查 0.8 p.u. 跌落与正负号 |
| [pdf:p12] | Sec. V–VI、Ref. [1]–[34] | 复合负荷收尾、结论与文献 [1]–[34] | 核对结论与 PHIL 引用 |
| [pdf:p13] | Ref. [35]–[40]、Biographies | 数值/DSP 文献 [35]–[40] 与作者简介 | 查算法出处与作者背景 |
