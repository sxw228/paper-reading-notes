# A Voltage-Behind-Reactance Synchronous Machine Model for the EMTP-Type Solution

**作者**：Liwei Wang, Juri Jatskevich
**出处**：IEEE Transactions on Power Systems, Vol. 21, No. 4, pp. 1539–1549
**年份**：2006
**DOI**：10.1109/tpwrs.2006.883670
**Zotero key**：WMSCF7WU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
EMTP 中传统全阶 qd 同步机接口（MicroTran Type-50、DCG/EPRI Type-59、ATP 补偿法与人工短线、PSCAD/EMTDC 一步延迟 Norton）在大步长下精度骤降甚至失稳 [pdf:p1 Sec. I]；相域（PD）模型定子直连外网而免电气迭代，但时变电感阵开销高 [pdf:p1–p2 Sec. I]。本文将状态变量法电抗后电压（VBR）模型拓展至 EMTP 求解，实现无电气迭代同步接口 [pdf:p1–p2 Abstract, Sec. I]。

### 方法机制
1. **定转子解耦**：定子留在 abc 坐标以相电流为状态，表现为时变次暂态电感阵串次暂态源；转子留在 qd 系以四绕组磁链为状态 [pdf:p2–p3 Sec. II-C]。
2. **梯形法离散与预计算**：全方程用隐式梯形法；借转子 qd 常系数特性在循环外预计算 E₁–F₃ 与 bᵢⱼ, cᵢⱼ，消去转子磁链并反变换至 abc 得 EMTP 戴维南等效 [pdf:p4–p5 Sec. III-B] [pdf:p9–p10 App. A]。
3. **五步接口**：每步先线性外推转子角与转速，再组装三相戴维南电路、三角分解网阵 G 解节点电压、非迭代更新电流/磁链/历史源，最后算转矩并以梯形法校正机械量 [pdf:p5–p6 Sec. IV, Fig. 1]。
4. **特征值与大网策略**：将离散 PD/VBR 写为 xₙ=Φxₙ₋₁+f，借特征值解释误差传播 [pdf:p8 Sec. VI]；针对时变电导阵重分解，讨论少机用补偿法、大网将电机节点排末位作局部重分解 [pdf:p8–p9 Sec. VII]。

### 精确边界条件
- **已验证范围**：835 MVA/26 kV 隐极机 SMIB，空载稳态（Tₘ=0、额定励磁）下 t=0 机端对称三相短路，0.2 s，Δt=10–1000 μs；经 MicroTran、ATP、Simulink 与 C 实现验证波形、2-范数误差、单步 flops/trig 与 PC 耗时 [pdf:p5–p8 Sec. III-C, Sec. V]；另测 IEEE 第一 SSR 基准用补偿法单步开销约增 15% [pdf:p9 Sec. VII]。
- **显式前置条件**：三相同步机含 fd/kd/kq1/kq2 绕组，电动机惯例，q 轴超前 d 轴 90° [pdf:p2 Sec. II]；定子默认 Y 接接地 [pdf:p5 Sec. IV]；线性磁路；固定步长梯形法与机械量线性外推 [pdf:p4–p6 Sec. III–IV]。
- **本文未涵盖或未报告**：无不对称故障/运行（明示见 [32]）[pdf:p6 Sec. V]；无磁饱和；无多机大网端到端 VBR 基准（仅转引 [14] 190 节点 3 机 PD 重分解比 308.3/70.1）[pdf:p9 Sec. VII]；未实现多速率或延迟技术 [pdf:p2 Sec. I]；未对比 PSCAD/EMTDC 且无 HIL 实测；未报告 C 编译器/优化及 Table II 是否含网阵求逆 [pdf:p8 Sec. V-C]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **VBR 连续方程**（$p=d/dt$，$P$ 极数，$J$ 惯量）[pdf:p2–p4 Eq. (1)–(33)]：$v_{abcs}=R_s i_{abcs}+p[L_{abcs}''(\theta_r)i_{abcs}]+v_{abcs}''$，$v_{abcs}''=(K_s^r)^{-1}[v_q'',v_d'',0]^T$；$L_{md}''=(L_{md}^{-1}+L_{lfd}^{-1}+L_{lkd}^{-1})^{-1}$ 与 $L_{mq}''=(L_{mq}^{-1}+L_{lkq1}^{-1}+L_{lkq2}^{-1})^{-1}$ 经二倍角余弦组成 $L_{abcs}''$；转子 $p\lambda_j=-(r_j/L_{lj})(\lambda_j-\lambda_{mq})$（kq1,kq2）与 $p\lambda_j=-(r_j/L_{lj})(\lambda_j-\lambda_{md})+v_j$（fd,kd）；$T_e=(3P/4)(\lambda_{md}i_{qs}-\lambda_{mq}i_{ds})$。
- **离散接口、外推与误差**[pdf:p5–p7 Eq. (53)–(58)]：$v_{abcs}=R_{eq}^{vbr}i_{abcs}+e_h^{vbr}$，$R_{eq}^{vbr}=R_s+(2/\Delta t)L_{abcs}''+K$，$e_h^{vbr}=e_r^{vbr}+e_{sh}^{vbr}$；机械外推 $y(t)=2y(t-\Delta t)-y(t-2\Delta t)$（$y=\theta_r,\omega_r$）；%error=100·‖f̃−f‖₂/‖f‖₂。

### 实验配置与基线
- **电机参数**（[30]）：835 MVA, 26 kV, 0.85 pf, 2 极, 3600 r/min, J=0.0658×10⁶ J·s²；电阻电抗（Ω）：rs=0.00243, Xls=0.1538, Xd=Xq=1.457, rfd=0.00075, Xlfd=0.1145, rkd=0.0108, Xlkd=0.06577, rkq1=0.00144, Xlkq1=0.6578, rkq2=0.00681, Xlkq2=0.07602 [pdf:p10 App. B]。
- **基线与平台**：参考解为 Simulink qd 状态变量法 + RK4（Δt=1 μs）[pdf:p6 Sec. V-A]；对比 MicroTran Type-50（MT）、ATP qd（注：Sec. I 称 ATP 用通用电机补偿法且 DCG/EPRI 为 Type-59，Sec. V-B 称 ATP Type-59）及 C 自编 PD/VBR；PC 为 Pentium 4 2.66 GHz / 512 MB RAM [pdf:p1 Sec. I] [pdf:p7–p8 Sec. V-B, V-C]。

### 核心量化表

**表 A：单步计算量（Table I）与 0.2 s 耗时（Table II，Δt=50 μs）**[pdf:p5 Table I] [pdf:p8 Table II]

| 指标 | PD 模型 | VBR 模型 | 注记 |
|---|---|---|---|
| 时变阵/变换（flops/trig） | Ls,Lsr,Lrs: 33/9 | L''abcs,Ksr,(Ksr)⁻¹: 20/9 | 1 flop = 1 次加减乘除 |
| Req / eh / 转子（flops） | 96 / 280 / 76 (iqdr) | 76 / 105 / 46 (λqdr) | 预计算削减 eh |
| 转矩 Te（flops/trig） | 62 / 1 | 4 / 0 | Eq. (33) 替 Eq. (15) |
| **Table I 总计（flops/trig）** | **546 / 10** | **241 / 9** | 分项和 547/251，原印 546/241 |
| **0.2 s 总耗时 / 单步** | **0.031 s / 7.75 μs** | **0.015 s / 3.75 μs** | 原文称快约 200%（2.07×） |

**表 B：精度阈值、同容限步长与 7 阶特征值（Table III、Fig. 5–6）**[pdf:p7–p8 Sec. V–VI, Table III]

| 维度 | MT / ATP (qd) | PD 模型 | VBR 模型 |
|---|---|---|---|
| ias≤0.25% 步长 | 10 μs / 10 μs | 150 μs | 500 μs（PD 3.3×，qd 50×） |
| 0.25% 综合加速 | 未报告 | 基准 | 原文记 660%（2.0×3.3=6.6×） |
| Δt>0.2 ms 表现 | MT>4%；ATP 不收敛 | 1 ms 稳定 | 1 ms 稳定且更近参考解 |
| 连续时间特征值 | 未报告 | 954.2, 890.3, -4.2, -6.00, -24.2, -904.6, -968.3 | 32.0±j26.4, -0.88, -5.39, -5.96, -57.3±j30.6 |
| 离散特征值（1 ms） | 未报告 | 0.395, 0.418, 0.976, 0.994, 0.996, 2.358, 2.498 | 0.945∓j0.028, 0.994, 0.995, 0.999, 1.031∓j0.027 |
| 离散最大模长 | 未报告 | 2.498 | 原文记 1.031（精确模长 1.0314） |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位与资产 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、Sec. I（印 p. 1539） | 元数据、DOI；三类 qd 接口与 PD 背景 | 核对元数据与接口分类 |
| [pdf:p2] | Sec. I–II-B、Eq. (1)–(13) | VBR 四特点；机械、qd、PD 方程 | 核对绕组、惯例与符号 |
| [pdf:p3] | Sec. II-B/C、Eq. (14)–(32) | PD 转矩；VBR 次暂态阵与转子方程 | 复现 VBR（Eq. 30 印 pλj） |
| [pdf:p4] | Sec. III–III-B、Eq. (33)–(48) | VBR 转矩；梯形法离散机械、PD/VBR | 核对离散推导与对照 |
| [pdf:p5] | Sec. III-B/C–IV、Eq. (49)–(55)、Table I | 戴维南式；flops/trig 表；步骤 1 | 核查 Table I 分项与总计 |
| [pdf:p6] | Sec. IV–V-A、Eq. (56)–(57)、Fig. 1–3 | 戴维南图；步骤 2–5；50 μs/1 ms 波形 | 直看 Fig. 1 与 1 ms 偏移 |
| [pdf:p7] | Sec. V-B、Eq. (58)、Fig. 4–6 | 1 ms ias 放大；误差式与步长曲线 | 核验 0.25% 交点与发散 |
| [pdf:p8] | Sec. V-C–VII、Eq. (59)、Table II–III | CPU 耗时表；连续/离散特征值表 | 核对耗时与特征值谱 |
| [pdf:p9] | Sec. VII–VIII、App. A、Eq. (A1)–(A6) | 重分解与 SSR 15%；E1–F3, bij, k1 | 复现预计算阵与大网边界 |
| [pdf:p10] | App. A–B、Eq. (A7)–(A10) | k2, hqdr, cij, Φ；835 MVA 电机参数 | 复现参数与 Eq. (A10) |
| [pdf:p11] | Ack.、Ref. [1]–[39]、作者简介 | 致谢 Dommel 等、39 文献与简历 | 追踪 [25][26][27][38][39] |
