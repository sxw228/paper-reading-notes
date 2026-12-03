# Event-Synchronous Time-Asynchronous Method for Controller HIL Simulation of 10 kVA Modular Multilevel Converters

**作者**：Yangbin Zeng, Jialin Zheng, Zhengming Zhao, Weicheng Liu, Zuoxing Wang, Hong Li
**出处**：IEEE Transactions on Power Electronics, Vol. 38, No. 8, pp. 9351–9357, August 2023 (Letters)
**年份**：2023
**DOI**：10.1109/TPEL.2023.3277190
**Zotero key**：33DIT9ZF

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
在模块化多电平变换器（MMC）的控制器硬件在环（CHIL）仿真中，大量子模块导致状态矩阵庞大、变量众多，使数字仿真器难以在单个数据交互周期内完成电路求解，从而引发仿真数据与控制信号之间的逻辑失配，最终导致 CHIL 仿真失败 [pdf:p1 Sec. I]、[pdf:p2 Sec. II-B]。作者指出，现有基于固定时间步长的模型简化或等效电路方法仍受限于步长与计算耗时之间的矛盾 [pdf:p1–p2 Sec. I]。

### 1.2 核心方法机制（ESTA）
本文提出事件同步时间异步（Event-Synchronous Time-Asynchronous, ESTA）CHIL 仿真方法 [pdf:p1 Abstract]、[pdf:p2 Sec. I]：
- **CPU 仿真器与 PCIe 共享内存交互架构**：仿真器运行于 Linux 操作系统，由 CPU 求解数字电路模型；实际控制器为带片上系统（SoC）架构与 PCIe 接口的 Xilinx 控制板，二者通过 PCIe 共享内存交互数据，并由标志位 `Flag#1`、`Flag#2` 控制数据流向（如 `Flag#1 = 0, Flag#2 = 1` 表示控制器向仿真器发送控制信息，`Flag#1 = 1, Flag#2 = 0` 表示反向传输采样信号）[pdf:p2 Sec. II-A, Fig. 2]。
- **虚拟时间与虚拟时间流速定义**：将数字电力电子电路仿真波形对应的运行时间定义为虚拟时间（virtual time），将虚拟时间相对于实际时间的流逝速率定义为虚拟时间流速（virtual time flow rate）[pdf:p2 Sec. II-B, Fig. 3]。
- **事件同步数据交互策略**：以控制器主动配置时间间隔 $\Delta T_E$ 的数据交互事件 $E_n$ 触发控制计算与仿真计算（由 PCIe 共享内存标志位翻转触发）；仿真器在数据交互事件发生时刻记录并标定虚拟时间，使数字电路的虚拟控制周期保持不变 [pdf:p3 Sec. II-C, Fig. 4]。当单次虚拟控制周期内的仿真耗时超过实际控制周期时，通过拉长实际数据交互周期 $\Delta T_E$ 降低虚拟时间流速（如放慢至 1/2、1/4 或 1/10），确保仿真数据 $X_n$ 与控制信息 $M_n$ 的严格逻辑匹配 [pdf:p3 Sec. II-C, Fig. 4]、[pdf:p4 Sec. III-B]。
- **事件驱动变步长电路求解**：数字电路内部计算沿用文献 [8] 的状态事件与开关事件驱动机制，采用双电阻开关模型（引自文献 [9]）与变步长计算以减少计算点数 [pdf:p2 Sec. I]、[pdf:p3 Sec. II-C, Fig. 4]、[pdf:p5 Table II]。

### 1.3 验证范围、边界前提与未报告项
- **已验证对象**：10 kVA（正文 Sec. I 亦写作 10 kW）三相 MMC，共 60 个半桥子模块（每相上下桥臂各 10 个子模块，其中 8 个有效子模块、2 个冗余子模块，总计 120 个开关、66 个电路节点），采用载波移相调制实现九电平输出，开关频率 10 kHz，CHIL 实验将虚拟时间流速设为实际时间的 0.1（1/10）[pdf:p1 Fig. 1]、[pdf:p2 Sec. I]、[pdf:p4 Sec. III-A, Sec. III-B, Table I]、[pdf:p5 Table II]。
- **明确前提与局限**：作者明确指出 ESTA 牺牲了实时性（非实时运行），仅适用于系统设计与控制策略/代码验证阶段 [pdf:p3 Sec. II-C]、[pdf:p5–p6 Sec. III-C, Sec. III-D]；因通过 PCIe 直接数字交互而省去 ADC/DAC，无法测试模拟采样调理电路与驱动电路 [pdf:p6 Sec. III-D, Fig. 9]；控制器必须作为“灰盒（gray box）”系统开放通信程序接口，以供用户访问控制程序输入输出数据、配置数据传输频率及仿真器虚拟时序 [pdf:p6 Sec. III-D, Fig. 9]。
- **未报告项**：全文未给出 CPU 具体型号、主频与核数，未给出 Xilinx SoC 控制板具体型号，未报告 Simulink 离线仿真所用求解器类型与步长，未给出图 8 对比所用固定步长仿真的具体步长数值，也未给出图 6 相对误差的精确统计汇总值（如均方根或最大误差数值）[pdf:p2–p5 Sec. II–III]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键定义与数值算例
正文未设独立编号公式，核心计算关系在图 3 与正文给出 [pdf:p2 Sec. II-B, Fig. 3]：
- **虚拟时间流速**：$\text{Virtual time flow rate} = \text{Virtual time} / \text{Actual time}$ [pdf:p2 Fig. 3]。图 3 示例（虚拟时间均取 $300\ \mu\text{s}$）：实际耗时 $300\ \mu\text{s}$ 时流速为 $300/300 = 1$（实时）；实际耗时 $527\ \mu\text{s}$ 时流速为 $300/527 = 0.57$（非实时）；实际耗时 $1.6\ \text{ms}$ 时流速为 $300/1600 = 0.18$（高耗时）[pdf:p2 Fig. 3]。
- **交互时序变量**：$X_n$ 为仿真数据，$M_n$ 为控制信息，$E_n$ 为数据交互事件，$\Delta T_E$ 为相邻交互事件时间间隔，$t_n$ 为实际时刻，$t'_n$ 为虚拟时刻 [pdf:p3 Fig. 4]。在本文 120 开关 MMC 案例中，开关周期为 $100\ \mu\text{s}$，虚拟时间流速设为 $0.1$，单次计算环路实际耗时为 $1000\ \mu\text{s}$ [pdf:p5–p6 Sec. III-C, Table II]。

### 2.2 MMC 仿真与实验参数（Table I）[pdf:p4 Table I]

| 参数 | 数值 | 参数 | 数值 |
| :--- | :--- | :--- | :--- |
| 电平数（Number of levels） | 9 | 载波频率（Carrier frequency） | 10 kHz |
| 直流母线电压（DC voltage） | 800 V | 调制比（modulation ratio） | 0.7775 |
| 子模块电容（Capacitor in submodules） | 4.28 mF | 负载电阻（Load resistor） | 20 Ω |
| 桥臂电感（Inductor of bridge） | 5 mH | 负载电感（Load inductor） | 1.5 mH |

### 2.3 与经典实时 CHIL 技术对比（Table II）[pdf:p5 Table II, Sec. III-C]

| 对比维度 | 本文 ESTA 方法 | HIL606 (Typhoon) | eHSx128X (RTLAB) |
| :--- | :--- | :--- | :--- |
| 仿真器硬件类型 | CPU | MPSoC（ZU9EG Zynq UltraScale+ MPSoC） | FPGA |
| 最大开关数量 | 无限制（降低虚拟时间流速；120 开关 MMC 设流速 0.1） | 64（Converter models） | 144（Converter models） |
| 开关模型 | 双电阻模型 [9] | 双电阻模型 [9] | L/C-ADC 模型 |
| 最小仿真步长 | < 50 ns（事件驱动） | 200 ns | 145 ns |
| 步长类型 | 变步长（Variable） | 固定步长（Fixed） | 固定步长（Fixed） |
| 主要计算硬件成本 | 含 CPU 的计算机（$1119.99） | MPSoC XCZU9EG（$5618.64） | FPGA Virtex7 XC7VX485T（$8894.13） |
| 是否实时（Real-Time） | 否（No） | 是（Yes） | 是（Yes） |
| 单环路整体速度 | 取决于虚拟时间流速（本例 1000 µs） | 取决于控制周期 | 取决于控制周期 |
| 适用领域 | 大规模高精度系统控制代码测试与验证 | 小规模系统控制器实时 CHIL | 中规模系统控制实时 CHIL |

### 2.4 与其他仿真/实验手段的定性定位（Table III）[pdf:p6 Table III]

| 类型 | 安全性（Security） | 可信度（Credibility） | 易用性（Usability） | 硬件投入（Hardware） |
| :--- | :--- | :--- | :--- | :--- |
| Proposed method | High | Medium | High | Medium |
| Offline simulation | Highest | Low | Highest | Low |
| Controller HIL | High | Medium | High | Medium |
| Power HIL | Medium | High | Medium | High |
| Real hardware | Low | Highest | Low | Highest |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表/表格定位 | 核心内容与何时值得回查 |
| :--- | :--- | :--- |
| `[pdf:p1]` | [pdf:p1 Title, Abstract, Sec. I, Fig. 1] | 核对题名、作者单位、资助基金、出版卷期（Vol. 38, No. 8, Aug. 2023, p. 9351）及 Fig. 1 三相 60 子模块半桥 MMC 主电路拓扑（含节点 P/Q/W/R/M/K/J/G、桥臂电感与阻感负载标注）。 |
| `[pdf:p2]` | [pdf:p2 Sec. I–II, Fig. 2, Fig. 3] | 回查 Fig. 2 CPU-PCIe 共享内存 CHIL 架构及 `Flag#1`/`Flag#2` 标志位握手逻辑；回查 Fig. 3 虚拟时间流速定义公式与 $300\ \mu\text{s}$ 下的三组流速算例（1、0.57、0.18）。 |
| `[pdf:p3]` | [pdf:p3 Sec. II-C, Sec. III-A, Fig. 4, Fig. 5] | 回查 Fig. 4(a)–(c) 三种流速（实时、1/2、1/4）下的事件同步交互时序图（$X_n, M_n, E_n, \Delta T_E$）；回查 Fig. 5(a)–(d) CPU-PCIe CHIL 实物与 60 子模块 MMC 实验平台照片。 |
| `[pdf:p4]` | [pdf:p4 Sec. III-A–B, Table I, Fig. 6, Fig. 7] | 回查 Table I 全部电气与调制参数；回查 Fig. 6(a)–(c) A 相桥臂电压 $u_{PQ}$、输出电压 $u_{AN}$ 及动态桥臂电压在实验、本文 CHIL 与 Simulink 间的波形及相对误差对比；回查 Fig. 7(a)–(b) 动态波形（$u_{PQ}, i_{a/b/c}$）与三相上桥臂首子模块电容电压 $v_{c\_a1/b1/c1}$ 对比。 |
| `[pdf:p5]` | [pdf:p5 Sec. III-B–C, Fig. 8, Table II] | 回查 Fig. 8 本文事件驱动变步长 CHIL 与固定步长仿真在 $u_{PQ}$、$i_a$ 波形及局部放大计算点分布上的对比；回查 Table II 与 HIL606、eHSx128X 在硬件、开关数、步长、成本与实时性上的定量对比及表注。 |
| `[pdf:p6]` | [pdf:p6 Sec. III-C–D, Fig. 9, Table III] | 回查 Fig. 9(a)–(c) 黑盒、灰盒、白盒三类 CHIL 架构对比（含 ADC/DAC 与 PCIe 路径差异）；回查 Table III 五类验证手段的四维定性评估表及灰盒前提讨论。 |
| `[pdf:p7]` | [pdf:p7 Sec. IV, References] | 回查全文结论与 9 篇参考文献（重点包括事件驱动求解器来源 [8] 与双电阻开关模型来源 [9]）。 |
