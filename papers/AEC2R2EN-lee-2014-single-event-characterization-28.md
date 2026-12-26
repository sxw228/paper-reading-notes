# Single-Event Characterization of the 28 nm Xilinx Kintex-7 Field-Programmable Gate Array under Heavy Ion Irradiation

**作者**：David S. Lee, Michael Wirthlin, Gary Swift, and Anthony C. Le
**出处**：IEEE Radiation Effects Data Workshop (REDW)（首页仅印版权行 ©2014 IEEE，未印会名与页眉）
**年份**：2014
**DOI**：10.1109/redw.2014.7004595
**Zotero key**：AEC2R2EN
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
表征 TSMC 28 nm HKMG Xilinx Kintex-7 FPGA 在重离子辐照下的配置 SRAM、用户触发器与 BlockRAM 静态 SEU 截面、在轨率及 SEL 响应，评估空间适用性 [pdf:p1 Sec. I]。

### 方法机制
- **样品与测控**：商用倒装无盖 XC7K325T-1FBG900C 减薄至 ~75 μm 保重离子穿透有源区，焊于 KC705 板并过 OEM 测试 [pdf:p1 Sec. II.A]。束流外置 Agilent N6705B（12 V）、两 USB 模块与 COTS 监视板：板载 TI UCD9248 控测 10 路电源轨；片内温度二极管测管芯温度并与热电偶互验；监视板控测状态并提供可关断时钟 [pdf:p1 Sec. II.B]。
- **静态 SEU**：常温标称压停时钟辐照以屏蔽多数动态 SET [pdf:p2 Sec. II.D]。设计含预置全 0 或全 1 触发器链（复位或置位反相初值以捕复位瞬态）及全量 BlockRAM（半置 1、半置 0）；单 LET 目标注量 ≥10^7（多轮累加防争用致过温或过流）；停束后发 capture 写入配置区并回读，配置 SRAM 比对屏蔽动态位 [pdf:p2 Sec. II.D] [pdf:p2 Sec. III.A]。
- **SEL 鉴别与拟合**：>90 °C、规格最高压下记录各轨电流（部分与常温标称压 SEU 同步） [pdf:p2 Sec. II.E]。束后经配置刷新、重配置与 PROG 复位排除争用，再按 100 mV 步长降 VCCAUX 至 1.2 V 后回 1.8 V，以电流复常且保数据验证保持电压 [pdf:p2 Sec. II.E] [pdf:p4–p5 Sec. III.D]。用 SERET [4] 拟合 Weibull，CREME96 [8] 算在轨率 [pdf:p2 Sec. III.A] [pdf:p5 Sec. III.E]。

### 精确边界条件
- **已验证范围**：减薄 XC7K325T-1FBG900C 在 TAMU K500（空气）与 LBL 88 英寸（真空）的 18 组工况（Table I 有效 LET 1.9–126.1 MeV-cm²/mg），含配置 SRAM、触发器、BlockRAM（初步）SEU 与 VCCAUX 小电流 SEL [pdf:p1–p5 Sec. I–IV]。
- **前置条件与局限**：SEU 停时钟仅测静态翻转 [pdf:p2 Sec. II.D]；单触发器翻转难区分单元 SEU 与单触发器复位（作者推测多为 SEU） [pdf:p3 Sec. III.B]；slice 复位可沿同列波及 1–42 个 slice（多为 1–2 个），可能削弱 TMR，LET 相关性待查 [pdf:p3 Sec. III.B]；BlockRAM 约 5.5:1 的 1/0 偏置属初步观测、成因未明 [pdf:p4 Sec. III.C]；VCCAUX 闩锁无功能丧失或损伤，限流结构未知 [pdf:p4–p5 Sec. III.D]。
- **未报告项**：样品数与批次；离子种类、能量、通量、射程、逐轮注量与计数；Table I 各行 SEU 与 SEL 归属；规格最高压具体值、>90 °C 上限与 `10^7` 单位；动态 SET、DSP、收发器、CMT、I/O、TID 及质子或中子测试；MCU 统计见 [9] [pdf:p1–p5]。

## 2. 关键公式、实验配置与核心量化表

### 公式口径与实验配置
原文无编号公式，由 SERET [4] 拟合四参数 Weibull（L_th、σ_sat、W、S），CREME96 [8] 按 GEO 轨道、太阳极小期、100 mils 铝屏蔽算在轨率 [pdf:p2 Sec. III.A] [pdf:p5 Sec. III.E]。标称核心 1.0 V、VCCAUX 1.8 V（标称电流 210±16 mA [pdf:p4 Fig. 6]）、I/O 1.2–3.3 V [pdf:p1 Sec. II.A]。

**重离子束流（Table I 图像表，18 组，MeV-cm²/mg；`*`=降能片；0° 有效与初始 LET 相同，倾角括注初始 LET 与角度）** [pdf:p2 Table I]：
- **TAMU（空气，11 组）**：1.9、3.9*、6.3、6.9*、7.1*、8.8、24.2、32.9*（0°）；63.5 (53.9, 31.8°)、109.1 (62.6, 55°)、126.1 (63.1, 60°)。
- **LBL（真空，7 组）**：2.19、9.7、30.9（0°）；3.1 (2.19, 45°)、4.38 (2.19, 60°)、13.8 (9.7, 45°)、43.6 (30.9, 45°)。

**关键实测补充**：配置 SRAM 与单触发器无 0/1 偏置，配置 MCU 呈相邻逻辑字物理位交织（适配 SECDED） [pdf:p3 Sec. III.A–III.B]；SEL 仅见于 VCCAUX，单台阶均值 125 mA（σ_i=40 mA），Fig. 6 见 7–8 级台阶，保持电压约 1.2 V；高 LET 器件截面 2.9×10⁻⁴ cm²，有效 LET 15 MeV-cm²/mg 处降超两数量级（仅 1 次，更低 LET 为 0） [pdf:p4–p5 Sec. III.D]。

### 核心量化表（Weibull 参数与 Table II 在轨率 [pdf:p5 Table II]）

| 事件类型 | L_th (MeV-cm²/mg) | σ_sat（原图注，cm²/bit） | W (MeV-cm²/mg) | S | 单元率 (每单元·天)⁻¹ | 器件率 (device·day)⁻¹ | 图注定位 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 配置存储器 SEU | 1.9 | 1.43e-8 | 125.3 | 0.78 | 1.52E-8 (bit) | 1.12 | [pdf:p3 Fig. 1] |
| 用户触发器 SEU | 0.6 | 3.0e-8 | 58.4 | 1.74 | 1.33E-8 (bit) | 5.42E-3 | [pdf:p3 Fig. 3] |
| Slice 复位瞬态 | 1.8 | 5.44e-8* | 265 | 0.91 | 3.2E-8 (slice) | 1.63E-3 | [pdf:p4 Fig. 4] |
| BlockRAM SEU（初步） | 0.8 | 7.94e-9 | 5.0 | 0.7 | 2.81E-7 (bit) | 4.62 | [pdf:p4 Fig. 5] |
| 电流台阶 SEL | 1.9* | 3.16e-4* | 53.4 | 3.8 | — | 9.2E-5 | [pdf:p5 Fig. 7] |

*原稿口径差异注记*：① LET 下限：Sec. I 为 1.5–126.1 [pdf:p1 Sec. I]，Sec. II.C、Table I、Sec. IV 为 1.9–126.1 MeV-cm²/mg [pdf:p2 Table I] [pdf:p5 Sec. IV]；② 日期：Sec. I 列 2013.09、2014.03、2014.06 [pdf:p1 Sec. I]，Fig. 6 标 TAMU April 2014 Run 21 [pdf:p4 Fig. 6]；③ SEL：正文述 LET 15 首现（Table I 邻行 13.8、24.2）且高 LET 器件截面 2.9×10⁻⁴ cm² [pdf:p2 Table I] [pdf:p4–p5 Sec. III.D]，Fig. 7 给 L_th=1.9、σ_sat=3.16e-4 `[cm²/bit]` [pdf:p5 Fig. 7]；④ Fig. 4 印 σ_sat 单位 `[cm²/bit]`，Table II 按 slice 计 [pdf:p4 Fig. 4] [pdf:p5 Table II]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 展示内容摘要 | 建议回查场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 首页、Abstract、Sec. I–II.C | 元数据、版权行；XC7K325T 减薄 75 μm 及 KC705、N6705B、UCD9248、测温与监视板架构；TAMU 介绍 | 核对元数据、测控架构及 Sec. I 的 1.5 LET 与日期口径 |
| [pdf:p2] | Sec. II.C–III.A、Table I（图像） | LBL 设施；Table I 18 组束流；静态 SEU 预置回读；SEL 高温高偏压与降压鉴别 | 查文本层缺失的 Table I 原表及 SEU 与 SEL 流程 |
| [pdf:p3] | Sec. III.A–III.B、Fig. 1–Fig. 3 | Fig. 1 配置 SRAM Weibull；Fig. 2 MCU 位图；触发器单翻转与 1–42 slice 复位；Fig. 3 触发器 Weibull | 查测点误差棒及 Fig. 2 MCU 交织图示 |
| [pdf:p4] | Sec. III.B–III.D、Fig. 4–Fig. 6 | Fig. 4 slice 复位 Weibull；BlockRAM 5.5:1 偏置与 Fig. 5（0–50 LET 仅 5 点）；VCCAUX 125 mA 台阶、1.2 V 保持电压与 Fig. 6 | 查 BlockRAM 测点及 Fig. 6 April 2014 电流波形 |
| [pdf:p5] | Sec. III.D–V、Fig. 7、Table II（图像） | Fig. 7 Micro-Latch Weibull；Table II 五类事件 GEO 极小期在轨率；结论与文献 [1]–[9] | 查文本层缺失的 Table II 原表、Fig. 7 单位差异及文献 |
