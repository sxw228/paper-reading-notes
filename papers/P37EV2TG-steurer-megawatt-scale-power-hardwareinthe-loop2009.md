# A Megawatt-Scale Power Hardware-in-the-Loop Simulation Setup for Motor Drives

**作者**：Michael Steurer, Chris S. Edrington, Michael Sloderbeck, Wei Ren, and James Langston
**出处**：IEEE Transactions on Industrial Electronics (Vol. 57, No. 4, pp. 1254–1260)
**年份**：2010
**DOI**：10.1109/TIE.2009.2036639
**Zotero key**：P37EV2TG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：既有电机驱动 PHIL 限于 < 10 kW；兆瓦级高精度线性放大器难得且昂贵，而电力电子放大器的时延、非线性、传感器及开关噪声易致误差或失稳 [pdf:p1 Sec. I, Fig. 1]。本文报道用 5-MW 可变电压源（VVS）放大器将商业 2.5-MW 有源前端（AFE）驱动器（VSD）接入虚拟电网的兆瓦级电气接口 PHIL 装置及动态验证 [pdf:p1 Abstract, Sec. I]。
- **方法机制**：① RTDS（50 µs）模拟虚拟电网，经 VVS1 与升压变压器 T6 建立 4.16 kV 实验母线，经 T2 供电给转速控制 VSD1 与测功机 M1；同轴 M2 由电网供电的转矩控制 VSD2 加载 [pdf:p2 Sec. II, Fig. 2]。② 因 VSD1 开关致实验母线严重凹口与振铃、使 VVS1 厂商闭环电压控制失稳，全程仅用 VVS1 开环旁路模式（Bypass Mode），由 V_REF 直驱逆变级 PWM [pdf:p2 Sec. II] [pdf:p4 Sec. IV-A]。③ 理想变压器模型（ITM）接口：仿真节点 ATG1 (A, B, C) 电压送 VVS1；T2 4.16-kV 侧电流 I_MEAS 经 0.2 ms 一阶 LPF 与 0–1 可调安全系数驱动仿真侧 Y 接不接地可控电流源 [pdf:p2–p3 Sec. III, Fig. 3]。
- **精确边界**：
  - **已验证范围**：上游电网等效校验（0→225 r/min 空载加速，含直连电网与串 8.3% 人工电阻的反馈对照；100%→0 减速反送电仅文字述及） [pdf:p3–p4 Sec. IV-A]；虚拟 4-MW/5-MVA 燃机三工况（阻性阶跃、感性斜坡、转矩振荡） [pdf:p5–p6 Sec. IV-B, Table I]。
  - **显式前提与失真**：旁路模式未补偿 VVS1—T6 滤波电感与 T6 合计 6% 阻抗（为 2% 电网阻抗的 3 倍），致低电流谐波偏低、开关凹口/振铃显著及约 350 µs 电压滞后（含 ≥1 步长采集）；0.2-ms LPF 滤除高频凹口并引入约 300 µs 电流滞后（VVS 亦难复现 > 3 kHz 分量），使单位功率因数 VSD1 在仿真侧呈轻微人工无功；Case II 斜坡选较缓 50 mH/s 保电压稳定 [pdf:p3–p6 Sec. IV]。
  - **未涵盖与未报告**：未实现含凹口的 VVS1 闭环电压控制（列为后续工作） [pdf:p6 Sec. V]；未用 VVS2 或验 5 MW 满载；原文未报告 RTDS 板卡型号、VVS/VSD/测功机商业型号与器件参数、同步机/燃机数值参数、THD 及稳定性解析裕度；除 Case I 阶跃前三相电压外，未展示 Case I–III 硬件侧电机波形及减速波形 [pdf:p2–p6 Sec. II–IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：本文无形式化数学推导，全篇无解析方程 [pdf:p1–p7]。定量接口与基准：ITM 电流反馈经 0.2 ms 一阶 LPF 与 0–1 比例系数驱动可控电流源；Sec. IV-A 基准 2.5 MVA / 4.16 kV，Sec. IV-B 基准 5 MVA / 4.16 kV / 60 Hz / 106 kN·m [pdf:p2–p3 Sec. III–IV-A] [pdf:p5 Sec. IV-B]。
- **实验配置（目视核对）**：实验室电网为 115 kV—T0—12.47 kV—T1—4.16 kV 母线；VVS1/VVS2 为双向 AFE（直流母线 0–1.1 kV，正常模式 0–4.16 kV、40–65 Hz，经 T6/T7 双联实现等效 10 kHz 开关），本文仅用 VVS1 旁路模式 [pdf:p2 Sec. II, Fig. 2]。VSD1/VSD2 为商业三电平 NPC 背靠背四象限 AFE（固定模式 PWM，T2/T3 4.16-kV 侧单位功率因数），驱动同轴 M1/M2（2×2.5 MW，额定 225 r/min、恒功率至 450 r/min、106 kN·m）；V_MEAS/I_MEAS 位于 T6—T2 间，默认 A 相量 [pdf:p2–p3 Sec. II–IV] [pdf:p5 Sec. IV-B]。虚拟模型：① T1/T0 与 115 kV 短路容量等效阻抗（对照直连电网及断开反馈） [pdf:p3–p4 Sec. III–IV-A]；② RTDS 库 4-MW/5-MVA dq 同步机（励磁调压、惯量、阻尼）、双轴航改燃机（调速器、燃烧室、排气温度时间常数）、Y 接不接地可控阻性负载及 Y 接接地可控感性负载 [pdf:p2–p3 Sec. III, Fig. 3]。

**表 1：接口参数与电网等效验证（基准 2.5 MVA / 4.16 kV）** [pdf:p2–p4 Sec. II–IV-A]

| 项目 | 条件 / 对照 | 原文量化结果 | 依据 |
|---|---|---|---|
| 步长与放大器 | RTDS / VVS1 旁路 | 50 µs；带宽 40 Hz–1 kHz；等效开关 10 kHz（难复现 > 3 kHz） | [pdf:p2] [pdf:p4] |
| 源侧阻抗 | 电网 vs VVS1+滤波+T6 | 2% vs 6%（电网约 1/3，低电流直连电网谐波更高） | [pdf:p3–p4 Fig. 4–5] |
| 通道滞后 | 电压前馈 / 电流反馈 | 参考至母线约 350 µs（含 ≥1 步长）；0.2-ms LPF 致电流约 300 µs | [pdf:p4 Fig. 6, Fig. 8] |
| 空载加速 | 0→225 r/min（12.5%/s） | 视在功率 250 kW→1.25 MW；高电流段 RMS 吻合（峰约 0.5 p.u.） | [pdf:p3 Fig. 4] |
| +8.3% 电阻 | 无反馈 vs 有反馈 | 无反馈压降 < 1.5%（6% 电抗）；有反馈额外压降约 3.5%（预期 4%） | [pdf:p4 Fig. 7–8] |

**表 2：虚拟燃机 PHIL 工况与结果（Table I，168.75 r/min，基准 5 MVA / 4.16 kV / 60 Hz）** [pdf:p5–p6 Table I]

| CASE | Load torque in % | Condition | Mechanical shaft power in pu of 5 MVA | 仿真侧发电机观测（正文报告值） |
|---|---|---|---|---|
| I | 20 | 2 MW step of simulated resistive load | 0.075 | 0.25 s 阶跃后有功约 0.16→0.56 p.u.（0.8→2.8 MW）；无功约 0.17 p.u.；压降 1%；频偏 < 0.02 p.u.；阶跃前实测三相电压平衡 [pdf:p5 Fig. 9–10] |
| II | 20 | Ramping inductive load from 60 mH to 20 mH with 50 mH/s | 0.075 | 0.8 s 内感性无功约 0.15→0.46 p.u.；总无功略高（LPF 人工无功）；压降 0.03 p.u.；频率守 1 p.u.（仅微瞬态）；基础有功未单列 [pdf:p5 Fig. 11] |
| III | 40 | ± 10% torque oscillation @ 0.2 Hz | 0.15 ± 0.0375 | 并联电抗 50 mH；有功与频率随转矩同频振荡；无功平稳约 0.2 p.u.（含电抗及滞后人工无功）；电压平直 [pdf:p5–p6 Fig. 12] |

- **原稿口径注记**：① 刊期 April 2010（Vol. 57, No. 4），脚注首次在线出版 Nov. 24, 2009，DOI 含 2009 [pdf:p1]；② [pdf:p3 Sec. IV-A] 称“apparent power ... 250 kW to 1.25 MW”，视在功率后用 kW/MW（VSD1 单位功率因数）；③ [pdf:p3 Fig. 3] 标受控电流源为“measured * 14.6”，正文未解释 14.6 来源，仅提 0–1 比例系数 [pdf:p2–p3 Sec. III]；④ Case II 在 [pdf:p5 Table I] 记 50 mH/s，正文记 0.8 s 内 60→20 mH，等价 [pdf:p5 Sec. IV-B-2]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 元数据、Sec. I、Fig. 1 | 题录、单位、DOI、刊期及 CHIL/PHIL 结构框图 | 核对出版口径或引用 CHIL/PHIL 框图 |
| [pdf:p2] | Fig. 2、Sec. II–III | 5-MW PHIL 单线拓扑与 RTDS 信号流（T0–T7、VVS、VSD、M1/M2） | 核对变压器联结、母线切换及测点 |
| [pdf:p3] | Fig. 3–5、Sec. III–IV-A | 燃机 PHIL 分界图（measured * 14.6）、加速 RMS 与低电流谐波 | 核查 ITM 标注与低电流谐波形态 |
| [pdf:p4] | Fig. 6–8、Sec. IV-A–B | 电压凹口与 350 µs 滞后、+8.3% 电阻压降、瞬时电流与 300 µs 滞后 | 查验开关凹口/振铃与滤波滞后波形 |
| [pdf:p5] | Table I、Fig. 9–11、Sec. IV-B | 燃机三工况表、Case I 响应与实测三相母线电压、Case II 响应 | 核对 Table I 原始栏位与三相电压凹口 |
| [pdf:p6] | Fig. 12、Sec. IV-B–V、Refs [1]–[20] | Case III 0–8 s 响应、三点结论及前 20 篇文献 | 查看 0.2 Hz 机械振荡耦合与结论原话 |
| [pdf:p7] | Refs [21]–[22]、作者简介 | 双联变流器 [21]、燃机模型 [22] 引文及作者履历 | 追溯 10 kHz 双联与燃机原始文献 |
