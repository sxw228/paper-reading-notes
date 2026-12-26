# Real-Time PC-Based Simulator of Electric Systems and Drives

**作者**：Simon Abourida, Christian Dufour, Jean Bélanger, Guillaume Murere, Nicolas Léchevin, Biao Yu
**出处**：IEEE Applied Power Electronics Conference and Exposition (APEC 2002), pp. 433–438
**年份**：2002
**DOI**：10.1109/apec.2002.989281
**Zotero key**：42A52SIU

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向电力电子与电机驱动的实时仿真和快速控制原型（RCP），传统高压电力系统数字实时仿真器（如基于 EMTP Dommel 算法的 RTDS、Hypersim）依赖昂贵专用硬件，且 Tustin 梯形积分易在开关切换处引发数值振荡 [pdf:p1 Sec. I]。Simulink 原生 Power System Blockset（PSB）虽含 Tustin 定步长求解器，但存在代数环迭代、电路矩阵动态重算、无阻尼开关振荡、近奈奎斯特极限离散失真及步长过小致仿真极慢等问题，难以直接用于实时仿真 [pdf:p1 Sec. II]。

### 方法机制
提出基于商用现成（COTS）标准 PC 与 MATLAB/Simulink 的实时电气仿真系统，由 ARTEMIS 与 RT-LAB 组合构成 [pdf:p1 Abstract] [pdf:p1 Sec. I]：

1. **ARTEMIS 定步长求解器**：作为 Simulink/PSB 附加工具包，采用抗数值振荡的高阶定步长积分算法与五项实时计算技术——拓扑拆分独立子系统以缩减矩阵尺寸与数量、大规模系统分布式并行、恒定计算时间实现、严格非迭代积分、步内任意时刻开关事件（GTO、IGBT 等）实时离散时间补偿（图中标注为 RT-EVENTS / RTE），在较大实时步长下消除开关延迟导致的低频抖动与虚假畸变 [pdf:p1 Sec. II] [pdf:p4 Sec. V-A–B]。
2. **RT-LAB 分布式实时平台**：以 MATLAB/Simulink 为前端，经 Real-Time Workshop（RTW）自动生成代码并下载至单/多台 x86/Pentium 兼容目标 PC [pdf:p2 Sec. III] [pdf:p3 Fig. 3]；HIL 外部 I/O（模拟、数字、PWM、编码器、正交信号等）以拖放式 Simulink 模块配置并自动映射物理板卡 [pdf:p2 Sec. III]。互联按步长分级：宿主-目标 100 Mb/s 快速以太网；目标间毫秒级用以太网，小步长（低至 20 µs）用 400 Mb/s IEEE 1394（FireWire）；同主板多 CPU 用共享内存 [pdf:p2 Sec. III] [pdf:p2 Fig. 1]。
3. **三类运行模式与高频平均值建模**：支持离线仿真（Simulink 加挂 ARTEMIS）、自由运行加速模式（RT-LAB 编译后不挂实时时钟同步）及带 I/O 的实时模式 [pdf:p3 Sec. IV-A] [pdf:p3 Fig. 3]；覆盖全数字教学科研、RCP、真实控制器 HIL、船舶/列车独立电力系统仿真及 TestManager 多 PC 批处理优化 [pdf:p3 Sec. IV-B] [pdf:p3 Fig. 4–5]。针对更高开关频率变流器，以广义平均值模型替代开关细节以放宽步长约束 [pdf:p4–p5 Sec. V-C]。

### 精确边界条件
- **已验证范围**：三个算例（详见第 2 节量化表）：① 闭环三相 AC-DC 晶闸管变流器带直流电机负载（100 µs 精度对比及双机 FireWire 实测 42 µs）[pdf:p4 Sec. V-A]；② 三相 DC-AC PWM 变流器带变压器与 RLC 负载（50 µs 精度对比）[pdf:p4–p5 Sec. V-B]；③ 三台并联三相 PWM IGBT 逆变器（两组 PI 参数下开关与平均值模型占空比对比，单机 200 µs 实时步长实测 39 µs）[pdf:p4–p5 Sec. V-C]。
- **显式前置条件**：依赖 MATLAB/Simulink、PSB 与 RTW [pdf:p1 Sec. II] [pdf:p2 Sec. III] [pdf:p3 Fig. 3]；多机低至 20 µs 步长需 400 Mb/s IEEE 1394 链路 [pdf:p2 Sec. III]；据文献 [5]，ARTEMIS 在 50 µs 步长下适用于开关频率最高 2 kHz 的 PWM 变流器，更高频率须改用平均值模型 [pdf:p4 Sec. V-B–C]。
- **本文未涵盖或未报告**：全文无任何数学方程，未公开 ARTEMIS 积分阶次与公式、拓扑分块算法、矩阵预计算细节及 RTE 开关补偿数学推导 [pdf:p1 Sec. II]；未报告实时操作系统名称、I/O 延迟及 FireWire 实测通信时延 [pdf:p2 Sec. III]；三个算例均未给出完整电路元件参数、PWM 载波频率及定量误差指标（如 RMSE、THD），也未呈现物理 HIL/RCP 实机示波器波形 [pdf:p4–p5 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与方法出处
全文（p1–p6）无编号数学公式或伪代码 [pdf:p1–p6]。底层算法仅通过外部引用指明：EMTP Dommel 算法 [1] [pdf:p1 Sec. I]、ARTEMIS v2.0 软件手册 [2] [pdf:p1 Sec. II]、离散时间开关事件补偿 [5] [pdf:p4 Sec. V-B]、广义平均法 [6] 及平均值模型应用笔记 [7] [pdf:p4–p5 Sec. V-C] [pdf:p6 Sec. VIII]。

### 平台规格与核心算例量化表

| 类别 / 算例 | 拓扑、硬件与图示参数 | 步长与实测性能 | 对比基线与关键结果 | 原文未报告项 | 定位 |
|---|---|---|---|---|---|
| 平台架构（RT-LAB） | 形态含桌面、笔记本、机架、工业机、嵌入式 PC/104；CPU 从 MHz 级 x86 至 GHz 级 Pentium/Athlon（单/双 Pentium 至四路 Xeon）；软件栈含 MATLAB/Simulink、PSB、ARTEMIS v2.0、RT-LAB、RTW、TestManager | 宿主-目标 Fast Ethernet `100 Mb/s`；目标间 Ethernet（ms 级）与 FireWire `400 Mb/s`（低至 `20 µs`）；同主板共享内存；PWM 开关级适用 `≤2 kHz @ 50 µs`（引 [5]） | 拖放式 Simulink I/O 模块（模拟、数字、PWM、编码器、正交等）自动映射物理板卡 | RTOS 名称、I/O 延迟、FireWire 实测时延与抖动 | [pdf:p2 Sec. III] [pdf:p2 Fig. 1–2] [pdf:p3 Fig. 3] [pdf:p4 Sec. V-B] |
| 算例 1：三相 AC-DC 晶闸管变流器 | 三相电源经 RL 接晶闸管桥与直流电机等效电路，PI 电流闭环（`RT-EVENTS $Control System`）；图注示 `Ts=100 µs`、`RTE: On`；实测用 2 台 Pentium II 660 MHz + FireWire（电路与控制各占 1 机） | 离线步长 `100 µs`；实时实测计算时间 `42 µs`（称步长可低至 `50 µs`） | 0.66–0.7 s 直流电流（22–28 A）：Tustin `100 µs` 出现明显低频抖动与相幅偏移；ARTEMIS `100 µs` 紧贴变步长紧容差参考 | 电压频率、电机与 RL 参数、PI 增益、定量误差、通信耗时 | [pdf:p3–p4 Sec. V-A] [pdf:p4 Fig. 6–7] |
| 算例 2：三相 DC-AC PWM 变流器 | `Vdc=400 V`，6 脉冲 PWM 经 `RTE` 驱动逆变桥，经 $\Delta$-$Y_g$ 变压器带 `1 kW`、`0.5 kvar @ 208V` 并联 RLC 负载；图注示 `Ts=50 µs`、`RTE: On` | 离线步长 `50 µs`（对标 Tustin `50 µs` 与 `1 µs`）；未测实时耗时 | 0.05–0.1 s 负载线电压 `Vab_load`（±400 V）：Tustin `50 µs` 严重畸变，须降至 `1–2 µs` 才消除；ARTEMIS `50 µs` 与 Tustin `1 µs` 一致 | 硬件节点、载波频率、变压器变比、THD/误差指标 | [pdf:p4–p5 Sec. V-B] [pdf:p4 Fig. 8] [pdf:p5 Fig. 9] |
| 算例 3：三台并联三相 PWM 逆变器 | 3 台独立直流源（`Vdc1`–`Vdc3`）供电 IGBT 逆变器，经 LC 滤波器汇至 `B2 2400 V` 母线，带 `50 kW`、`380 V rms`、`50 Hz` 负载；统一控制器输出 3 路 `Duty cycle`；图注示 `Ts=50 µs`、`RTE: On`；1 台 Pentium II 550 MHz | 实时步长 `200 µs`；ARTEMIS 实测计算时间 `39 µs`（称步长可再降） | 0–0.3 s 两组 PI（`Kp=0.25, Ki=200` 与 `Ki=300`）下，开关模型与平均值模型占空比响应几乎重合 | 开关频率、`Vdc` 数值、LC 参数、开关模型步长及耗时、电参量误差 | [pdf:p4–p5 Sec. V-C] [pdf:p5 Fig. 10–11] |

### 原稿口径与文本层核验注记
- **算例 3 步长口径并列**：Fig. 10 截图内 `ARTEMIS Guide` 标注 `Ts=50 µs`、`RTE: On` [pdf:p5 Fig. 10]，正文报告 Pentium II 550 MHz 实时步长 `200 µs`、实测 `39 µs` [pdf:p5 Sec. V-C]，且未显式标明 `39 µs` 对应平均值模型还是开关模型。
- **页图与文本层差异**：Fig. 6 与 Fig. 8 为嵌入式位图，文本层缺失电路参数与 `ARTEMIS Guide` 标注 [pdf:p4 Fig. 6] [pdf:p4 Fig. 8]；Fig. 9 页图自上而下依次为 `Tustin 1 µs`、`ARTEMIS 50 µs`、`Tustin 50 µs`（文本层顺序相反）[pdf:p5 Fig. 9]；Fig. 10 控制输出 `Duty cycle` 在文本层乱码为 `'XW\F\FOH` [pdf:p5 Fig. 10]；第 2 页正文有原文拼写 `MATLABT/Simulink` [pdf:p2 Sec. III]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 印刷页码 | 章节与图表资产 | 核心展示内容 | 建议直看源 PDF 页的场景 |
|---|---|---|---|---|
| [pdf:p1] | 433 | 标题、作者、Abstract、Sec. I–II、脚注 TM1–TM4 | 论文身份（APEC 2002，Opal-RT）、RTDS/Hypersim 与 PSB 局限、ARTEMIS 五项定步长技术 | 核对作者全称、商标归属及 PSB 局限与 ARTEMIS 特性原话 |
| [pdf:p2] | 434 | Sec. III、Fig. 1、Fig. 2 | RT-LAB COTS 软硬件规格、Ethernet 与 400 Mb/s FireWire（低至 20 µs）互联；Fig. 1 集群拓扑，Fig. 2 PC/104 与机架集群形态 | 核查 PC 集群与 FireWire 互联架构及硬件形态 |
| [pdf:p3] | 435 | Sec. IV（A–B）、Sec. V-A（起）、Fig. 3–5 | Fig. 3 离线/自由运行/实时三模式流程；Fig. 4 RCP 框图；Fig. 5 PC 集群 HIL 框图；五类典型应用 | 查验 PSB-ARTEMIS-RT-LAB-RTW 工程链路及 RCP/HIL 架构 |
| [pdf:p4] | 436 | Sec. V-A（续）、Sec. V-B、Sec. V-C（起）、Fig. 6–8 | Fig. 6 晶闸管模型位图（`Ts=100 µs`）；Fig. 7 直流电流全窗与放大对比；Fig. 8 PWM 模型位图（400 V、$\Delta$-$Y_g$、1 kW / 0.5 kvar @ 208V、`Ts=50 µs`）；42 µs 实测与 2 kHz @ 50 µs 说明 | 必须直看原图核对 Fig. 6 与 Fig. 8 文本层缺失的电路参数及 Fig. 7 抖动波形 |
| [pdf:p5] | 437 | Sec. V-C（续）、Sec. VI–VII、Sec. VIII（[1]–[2]）、Fig. 9–11 | Fig. 9 三行负载线电压对比；Fig. 10 三台并联逆变器系统图（2400 V、50 kW / 380 V rms / 50 Hz、`Ts=50 µs`）；Fig. 11 两组 PI 占空比对比；39 µs 实测与结论 | 核对 Fig. 9 自上而下波形顺序、Fig. 10 拓扑（避开文本层乱码）及 Fig. 11 拟合度 |
| [pdf:p6] | 438 | Sec. VIII References（[3]–[7]） | 参考文献 [3]–[7] 完整题录（汽车 HIL、COTS 集群、IECON 2001 开关补偿 [5]、广义平均法 [6] 及应用笔记 [7]） | 追查开关事件补偿 [5] 与平均值模型 [6]–[7] 原始出处 |
