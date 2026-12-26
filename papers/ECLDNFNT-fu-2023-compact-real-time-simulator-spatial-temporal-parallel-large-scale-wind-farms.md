# Compact Real-time Simulator with Spatial-temporal Parallel Design for Large-scale Wind Farms

**作者**：Hao Fu, Peng Li, Xiaopeng Fu, Jinyue Yan, Zhiying Wang, Kun Wang, Jianzhong Wu, Chengshan Wang
**出处**：CSEE Journal of Power and Energy Systems, Vol. 9, No. 1, pp. 50–65
**年份**：2023
**DOI**：10.17775/cseejpes.2021.00200
**Zotero key**：ECLDNFNT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大型风电场微秒级详细 EMT 实时仿真受硬件资源制约：等值模型难复现并联变流器失稳、集电网振荡及场内故障暂态；矩阵指数与 Krylov 迭代次数不确定，移频分析复数开销高；常规 CPU（RT-LAB/RTDS/PC 集群）或空间并行 FPGA 逐机复制硬件并求高维方程，单片 Stratix V 无法详细建模 2 台 PMSG，最多容 4 台 SCIG [pdf:p2]、[pdf:p5]、[pdf:p11]。

### 方法机制
基于同型风机模型一致性，以 Bergeron 线路将风场解耦为 $N$ 个 WECS 与 1 个网络子系统（$K=N+1$），在单片 FPGA 构建时空并行架构 [pdf:p2]、[pdf:p5]、[pdf:p9]：

1. **电气 4 级模块流水**：将 3 步节点法拆为耗时均衡的 4 步（历史电流源、节点注入电流、预存 $G^{-1}$ 求电压、支路更新），以最大步耗时作统一周期，多子系统错拍复用求解器，每步至少需 $K+3$ 周期 [pdf:p5–p6 Fig. 3]。
2. **动态寻址存储**：按间隔 $m$ 调度存储——参数 ROMp 基址逐周期增 $m$；$G^{-1}$ 按行分存 $d$ 个 ROMg，基址 `acc_v+var_v` 由断路器查表得偏移；历史电流 RAM 用差 3 周期的读写指针跨周期存取 [pdf:p6–p7 Fig. 4]。
3. **控制超标量流水**：用伪非线性化（块间加一步延时）消迭代，以单周期指令建并行流水（PMSG 分 3 路：风轮/PMSG/MPPT、有功/MSC/SPWM、无功/GSC/SPWM），经 FIFO/RAM 缓存并借延时平衡长度，$N$ 机仅多耗 $N-1$ 拍 [pdf:p4]、[pdf:p7–p8 Fig. 5]。
4. **空间并行与全局控制**：电气与控制空间并行，控制逐拍输出按间隔 $m$ 写电气 RAM，电气按周期输出连续写控制 RAM [pdf:p7–p8 Fig. 6]。电气及含传递函数控制用双精度浮点，其余控制用单精度 [pdf:p8]。全局控制器由 $t\cdot f$ 计数器控步长与告警，6 状态 FSM 更新周期与 4 路基址 [pdf:p8–p9 Fig. 7]。

### 精确边界条件
- **已验证范围**：单片分别验证 13 台 PMSG（含 crowbar LVRT）与 30 台 SCIG（多风速）风场，与 PSCAD 对比 [pdf:p9–p11]。
- **显式前置条件**：依赖同构 WECS 一致性且元件被网络覆盖（异构更适空间并行）[pdf:p2]、[pdf:p5]；依赖 Bergeron 解耦（集电线均 3 km）[pdf:p2]、[pdf:p14]；控制块间与 SCIG $\omega_r$ 加一步延时 [pdf:p4]、[pdf:p7]、[pdf:p13]；BTB 用开关函数，不能反映开关精确时刻 [pdf:p3]、[pdf:p10]；各断路器 $G^{-1}$ 须预存 ROM（13 台 PMSG 最多容 9 断路器）[pdf:p4]、[pdf:p6–p7]。
- **本文未涵盖或未报告**：未计地形与尾流（3D Jensen-Gaussian 列为未来工作），未搭闭环 HIL 与高速接口，无示波器实拍 [pdf:p12]；未测 DFIG 或异构风场；气动模型仅引 [27]，PI 参数、crowbar 阻值/阈值、30 机风速、算例 1 PSCAD 步长、其余变量误差及子单元资源未报告 [pdf:p3]、[pdf:p9–p14]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **PMSG 与 BTB**（受控电流源接口）[pdf:p3 Eq. (1)–(6)]：同步 $dq$ 电压见 Eq. (1)–(2)；$T_e=1.5P[\lambda i_{qs}+(L_d-L_q)i_{ds}i_{qs}]$，$J\dot{\omega}_r=P(T_m-T_e)-F\omega_r$；BTB 线电压由 PWM 差乘 $u_{dc}$，$i_{dc}=(u_{ab,g}i_{a,g}-u_{bc,g}i_{c,g}+u_{ab,m}i_{a,m}-u_{bc,m}i_{c,m})/u_{dc}$。
- **流水复杂度**（$K$ 个 $d$ 维子系统、$d$ 组乘加器、延迟 $t_3$）[pdf:p4–p6 Eq. (7)–(20)]：$I_n=MI_{hist}$，$U_n=G^{-1}I_n$；所提 $T^*_{sum}=(t_3+d-1)(K+3)$ 为 $O(K)$，常规复用 $T_{sum}=T_1+(t_3+K^2 d-1)+T_3$ 为 $O(K^2)$。
- **SCIG 与误差**：SCIG 同步 $dq0$ q-d 方程见 [pdf:p12–p13 Eq. (A1)–(A4)]（$\omega_r$ 延时一步，Norton 接口）；2-范数误差 $\varepsilon(f)=\|\tilde{f}-f\|_2/\|f\|_2$（判据 $<10^{-3}$）[pdf:p10 Eq. (21)]。

### 实验配置摘要
Stratix V 5SGSMD5K2F40C2N DSP 板（Logic 172,600、DSP 1,590、Memory 41,246,720 bits）[pdf:p5]、[pdf:p9]。算例 1 逻辑占 94% 时，借降频 125 MHz、I/O 与时序约束、组合逻辑插触发器及高扇出寄存器复制收敛时序 [pdf:p10]。共用 34.5/115 kV 主变、115 kV 双回 T1/T2（29.8 km）与 T3（2 km，电网阻抗 $0.145+j2.897\ \Omega$）；算例 1 为 3 馈线 4+5+4=13 台 PMSG（0.575/34.5 kV 2 MVA 变、惯量 $10^5$ kg·m²、120 对极、5 kHz 载波、1500 V/55 mF 直流），算例 2 为 4 馈线 7+8+8+7=30 台 SCIG（1.667 MVA、400 kVar 电容、惯性 5.040 s）[pdf:p14 Fig. A5, Table AI–AIII]。基线 PSCAD（算例 2 为 8 µs，算例 1 未明示），误差源于部分单精度、开关函数与 $R_{on}/R_{off}$ 差异及一步延时 [pdf:p10–p11]。

### 核心量化对比表

| 算例与方案 | 规模 | 时钟/周期/步长 | Logic | DSP | Mem | 工况与 2-范数误差（vs PSCAD） | 来源 |
|-|-|-|-|-|-|-|-|
| Test 1 PMSG-所提 | 13+1 网 | 125 MHz/80 clk（≥17 期）/11 µs | 94% | 43% | 63% | 2.4–2.6 s 跌 0.2 p.u.；PCC A 相电压 8.8e-4 | [pdf:p9–p10 Table I] |
| Test 1 PMSG-常规* | 13 机 | 未报告 | >1066% | >482% | >61% | 未报告（单片<2 台） | [pdf:p5]、[pdf:p9 Table I] |
| Test 2 SCIG-所提 | 30+1 网 | 150 MHz/35 clk（≥34 期）/8 µs | 96% | 34% | 47% | 3.1–3.3 s 跌 0.8 p.u.；PCC A 相电流 7.9e-4 | [pdf:p11 Table II] |
| Test 2 SCIG-常规* | 30 机 | 未报告 | >660% | >240% | >51% | 未报告（单片≤4 台） | [pdf:p11 Table II] |

注：* 常规资源由单台 PMSG 与 4 台 SCIG 外推 [pdf:p9]、[pdf:p11]。原稿微差：(a) 算例 1 单机正文称 1.5 MW [pdf:p9]、Table AI 记 1.500 MVA [pdf:p14]；(b) 附录仅设 A 节，正文 Appendix B–H 实指 Fig. A2–A5 与 Table AI–AIII [pdf:p3–p4]、[pdf:p9]、[pdf:p11–p14]；(c) 35 clk@150 MHz 印 0.234 µs（精确 0.2333 µs）[pdf:p11]；(d) Eq. (A3) 系数印 $3P/4$ [pdf:p13]，Eq. (3) 为 $1.5P$ [pdf:p3]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 核心资产 | 建议直看场景 |
|-|-|-|
| [pdf:p1] | 原题（无 A）、作者、p. 50、DOI、摘要、符号表 | 核对题名、日期与符号 |
| [pdf:p2] | 符号表续、Sec. I 引言 | 追溯背景与同类平台 |
| [pdf:p3] | 贡献、PMSG 与 BTB Eq. (1)–(6) | 查 PMSG 与开关函数 |
| [pdf:p4] | Eq. (7)–(13)、伪非线性化、**Fig. 1** | 查电气 3 步与控制流向 |
| [pdf:p5] | **Fig. 2**（架构对比）、Eq. (14)–(15) | 对比映射与 4 级流水 |
| [pdf:p6] | Eq. (16)、**Fig. 3**（时空图）、Eq. (17)–(20) | 复核 $O(K)$ 对 $O(K^2)$ |
| [pdf:p7] | **Fig. 4**（ROM/RAM 寻址）、超标量流水 | 查寻址与 9 断路器上限 |
| [pdf:p8] | **Fig. 5**（3 路流水）、**Fig. 6**（跨速率交互） | 查指令编排与 RAM 节拍 |
| [pdf:p9] | **Fig. 7**（FSM）、Test 1、**Table I** | 核对 FSM、11 µs 与表 I |
| [pdf:p10] | 时序措施、Eq. (21)、**Fig. 8**（Test 1 波形） | 核查 0.2 p.u. 跌落波形 |
| [pdf:p11] | Test 2、**Table II**、**Fig. 9**（30 机波形） | 核查 8 µs、表 II 与失稳 |
| [pdf:p12] | 结论、Appendix A、**Fig. A1**、Eq. (A1)–(A2) | 核对 SCIG 跨页矩阵原式 |
| [pdf:p13] | **Fig. A2–A4**（PMSG/BTB/双闭环）、Eq. (A3)–(A4) | 查开关电路与寄存器图 |
| [pdf:p14] | **Fig. A5**（拓扑）、**Table AI–AIII**（参数） | 查馈线与 10⁵ kg·m² 惯量 |
| [pdf:p15] | References [1]–[40] | 追查 ADC/节点法/[36] |
| [pdf:p16] | References [41]–[43]、8 位作者简介（p. 65） | 核对作者机构与背景 |
