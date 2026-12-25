# The Impact of Time Delays for Power Hardware-in-the-Loop Investigations

**作者**：Jana Ihrens, Stefan Möws, Lennard Wilkening, Thorsten A. Kern, Christian Becker
**出处**：Energies (Vol. 14, No. 11, 3154)
**年份**：2021
**DOI**：10.3390/en14113154
**Zotero key**：ZPWPBDZZ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：PHiL 经功放连接 ROS 仿真与实物 HUT，定步长、功放动态、通信及数模转换延迟会降精度、致失稳或损毁设备 [pdf:p1–p3 Sec. 1–2]。本文依托 TU Hamburg PHiLsLab 对比高/中/低三类仿真器（RTS、PLC、微控制器）及光纤/模拟/SCPI 链路延迟与算力边界，给出选型原则 [pdf:p1–p2] [pdf:p12–p13 Sec. 5]。
- **方法机制**：① **延迟归属**：HUT 内部通信（如电池–控制器 CAN）属真实工况无需补偿；测试链路（仿真器–功放）须计入稳定性与精度 [pdf:p3–p4 Sec. 2.3]。② **三类架构**：同一线性功放接入 RTS（PCI-E + OP4520 FPGA 盒 + Aurora 8b/10b 光纤全数字直连，免 A/D-D/A）、PLC（循环扫描含 I/O 映像表，模拟或 Ethernet/SCPI）及 M-DUINO（模拟幅值调制驱功放与三相变）[pdf:p3–p7 Fig. 3–5] [pdf:p11–p12 Fig. 11–12]。③ **波形合成**：逐点输出 50 Hz 正弦至少需 20 步/周期（1 ms）[pdf:p9–p10 Fig. 10]；慢动态可改用 SCPI 或模拟信号控功放内部振荡器，解耦波形质量与步长并降 CPU 负载 [pdf:p11–p12 Sec. 4.2–4.3]。
- **精确边界**：前提为定步长且总延迟低于被测时间常数；PLC 100 µs 与 RTS 5 µs 已低于厂商标称下限（200/10 µs），再降会编译错或 overflow 增 [pdf:p5 Sec. 3.2] [pdf:p9 Sec. 4.1.2]。**未涵盖/未报告**：OPAL-RT 仅测 CPU 求解器（OP4520 仅作接口盒）；无开关型/同步机功放对照；无稳定裕度或接口算法定量对比；案例 2、3 无实测波形与误差，文外数据不公开 [pdf:p3–p5 Sec. 2.2–3.2] [pdf:p10–p13 Sec. 4.2–5]。

## 2. 关键公式、实验配置与核心量化表

**核心公式（ENTSO-E 电网模型，忽略机械损耗）**[pdf:p8 Fig. 7]：$\frac{\mathrm{d}f}{\mathrm{d}t}=\frac{P_a f_0^2}{T_G P_n f}$ [pdf:p8 Eq. (1)]，$T_G=\frac{J\omega_0^2}{P_n}$ [pdf:p8 Eq. (2)]，德国 TSO 一次调频增益（0.2 Hz 全激活）$K_{FCR}=\frac{P_{FCR,\max}}{0.2\ \text{Hz}}$ [pdf:p8 Eq. (3)]。$f,f_0$ 为实时/额定频率，$P_a,P_n$ 为加速功率与额定负荷，$J,\omega_0$ 为惯量与额定角频率；框图另含自调节 $K_{SR}$、FCR 限幅与爬坡率 $\dot{P}_{FCR,\max}$ 及二次调频（$K^*,K_{SRL},T_{SRL},T_{Akt}$），星号为标幺值 [pdf:p8–p9]。

**硬件配置**：APS 22500 线性四象限功放（3×APS 7500，22.5 kW；sink 默认 1/3 额，接直控电阻满额；270 Vrms AC/425 V DC；30 kHz；52 V/µs；测口延时 0.8 µs）；OP5600（8 核 3.2 GHz，Simulink）；MC210（Atom E680 1.6 GHz，Simulink+MTarget 编译 C，0–10 V 模拟口）；M-DUINO 38R+（C）[pdf:p4–p7 Sec. 3, Fig. 4–5] [pdf:p11]。

**Table 1：各环节最小时间延迟（原表分组与行名）**[pdf:p13 Table 1]

| Group / Device | Minimum Time Delay |
|---|---|
| Simulator time step: OPAL-RTS / Bachmann PLC / M-DUINO µC | 5 µs / 100 µs / 146 ms |
| Communication delay including conversions: OPAL-RTS Aurora / Bachmann PLC analog / Bachmann PLC SCPI / M-DUINO analog µC | 1 µs / 20 µs / 122 µs / 2 ms |
| linear amplifier read-in: Spitzenberger & Spies APS digital / analog / SCPI | 1 µs / 3 µs / 5 ms |

**案例配置与明印定量结果（不从曲线估读）**[pdf:p7–p12 Sec. 4.1–4.3]

| 测试/案例 | 配置与工况 | 原文明印结果 |
|---|---|---|
| 阶跃延迟 [pdf:p7 Fig. 6] | 0→100 V，31 Ω/相电阻；MC210 模拟 vs. OP5600 厂商 [24] | PLC 10%→90% 约 25 µs、功放滞后约 5 µs；RTS 瞬变、功放 4 µs 起升、8 µs 达 100 V |
| ENTSO-E CPU [pdf:p9 Fig. 8] | 31 Ω/相；MC210（500/200/100 µs）vs. OP5600（200–500/100/5 µs） | PLC 约 20%/50%/98.1%（<100 µs 编译错，300/400 µs 未单列）；RTS 低个位/5%/92%（<5 µs overflow 增，同负载快约 20 倍） |
| 14 节点 CIGRE [pdf:p9–p10 Fig. 9] | 三相中压网，100 µs | OP5600 平均负载 67%；MC210 无法合适运行 |
| 50 Hz 离散正弦 [pdf:p9–p10 Fig. 10] | 5 µs / 100 µs / 1 ms / 5 ms | 无失真 / 200 步 / 20 步（最低限）/ 4 步（不足） |
| 案例 2：BESS FCR [pdf:p10–p11 Fig. 11] | 3 GW 故障（$P_n=150\ \text{GW}$ 2% 阶跃，限 ±800/±200 mHz）；MC210（64 位，5 ms）+SCPI+CAN+3 逆变器/20 kWh LFP+测频表 | SCPI 最大延迟 5 ms（用内部振荡器）；波形与误差未报告 |
| 案例 3：电流级 [pdf:p11–p12 Fig. 12] | M-DUINO 调制功放+三相变 ≤800 A（单步 ≤10 min）；4 µs 传感器或 sense-wire 闭环 | 周期 ≥146 ms，转换 2 ms，总延迟约 148 ms；精度未报告 |

**原稿口径微差**：① Fig. 10(c) 误印 1 µs，图注与正文为 1 ms（20 步/周期）[pdf:p10]；② Fig. 7 标 $P^*_{aFCR}$，正文记 aFRR [pdf:p8]；③ Table 1 记 PLC SCPI 122 µs、APS SCPI 5 ms，第 11 页称最大延迟 5 ms，第 13 页举例又提 200 µs [pdf:p11] [pdf:p13]；④ Fig. 1/4/12 反馈侧部分 A/D 图标仍印 D/A（Fig. 4 功放反馈印 A/D）[pdf:p2] [pdf:p6] [pdf:p12]；⑤ Fig. 12 标 ≥146 ms 及双侧各 2 ms，正文称总延迟约 148 ms；第 9 页末称案例 1.2 仅含电源/变压器/少量线路，与 Fig. 7 并存；第 5 页拼 Intel Xenon E5V3，第 14 页将 BESS 误展为 Battery Energy Management System [pdf:p4–p5] [pdf:p8–p9] [pdf:p14]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. 1 | 题目、作者、Energies 14(11) 3154 与 DOI | 核对题录与日期 |
| [pdf:p2] | Sec. 1–2.1, Fig. 1 | CHiL/PHiL 区分与通用三色框图 | 核对流向与反馈图标 |
| [pdf:p3] | Sec. 2.1–2.3 | RTS/PLC 机理、三类功放与延迟归属 | 核对功放与归属原话 |
| [pdf:p4] | Sec. 3, Fig. 2–3 | PHiLsLab 实拍与三链路架构（OP4520） | 查看实物与级联拓扑 |
| [pdf:p5] | Sec. 3.1–3.2 | APS 22500、MC210、OP5600 参数 | 核对功率带宽与步长 |
| [pdf:p6] | Sec. 4–4.1, Fig. 4–5 | PLC 模拟与 RTS 光纤逐级延迟框图 | 核对延迟与转换符号 |
| [pdf:p7] | Sec. 4.1.1, Fig. 6 | 0→100 V 阶跃 PLC 与 RTS [24] 波形 | 核对上升沿（丢 µ 符） |
| [pdf:p8] | Sec. 4.1.2, Fig. 7, Eq. (1)–(3) | ENTSO-E 框图与三方程 | 核对 PI 与 aFCR 符号 |
| [pdf:p9] | Sec. 4.1.2, Fig. 8 | PLC 与 RTS 5–500 µs CPU 负载曲线 | 查看中间点与溢出界 |
| [pdf:p10] | Sec. 4.1.2–4.2, Fig. 9–10 | CIGRE 框图、离散正弦与 3 GW 故障 | 核实 Fig. 10(c) 误印 |
| [pdf:p11] | Sec. 4.2–4.3, Fig. 11 | BESS 调频架构（SCPI/CAN/HUT） | 核对 HUT 边界划分 |
| [pdf:p12] | Sec. 4.3, Sec. 5, Fig. 12 | M-DUINO 800 A 与 sense-wire 框图 | 核对反馈与延迟标注 |
| [pdf:p13] | Sec. 5, Table 1 | 最小延迟总表 Table 1 与数据声明 | 直查原表与数据声明 |
| [pdf:p14–p15] | Abbrev., Ref. [1]–[29] | 缩略语（BESS 误展）与 29 篇文献 | 溯源 [24] 手册与标准 |
