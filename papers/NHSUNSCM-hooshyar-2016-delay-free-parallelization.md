# Delay-Free Parallelization for Real-Time Simulation of a Large Active Distribution Grid Model

**作者**：Hossein Hooshyar, Luigi Vanfretti, Christian Dufour
**出处**：IECON 2016 - 42nd Annual Conference of the IEEE Industrial Electronics Society, pp. 6278–6284
**年份**：2016
**DOI**：10.1109/IECON.2016.7793885
**Zotero key**：NHSUNSCM

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统电力系统实时仿真的并行计算依赖输电线行波传播延迟（Bergeron 或频变线路模型）进行网络解耦；但配电网馈线过短（传播延迟小于仿真步长），采用插入单步长人工解耦元件（Stubline）的经典延迟并行法会向网络引入寄生电容、改变电网阻抗，导致暂态与动态响应失真 [pdf:p1–p3 Sec. I, Sec. II.A–B, Sec. IV.A]。
- **方法机制（无延迟 SSN 并行与混合保留策略）**：
  - **测试对象（IDE4L 参考主动配电网）**：在 MATLAB/Simulink（SimPowerSystems）中构建并移植至 OPAL-RT 实时仿真器的 79 母线多相电网，含 4 个电压等级（HV 220 kV / 6 母线、MV 36 kV / 34 母线、LV 6.6 kV / 37 母线、RLV 0.4 kV / 2 母线）与 10 类元件（含风电、光伏、储能、电机负荷、调压器、过流保护与重合闸等） [pdf:p1 Sec. I] [pdf:p2–p3 Sec. III, Fig. 1]。
  - **延迟并行基线（11 核）**：在 100 μs 实时步长约束下，利用 ARTEMiS 分布式参数线路（100–101 输电段）、7 处馈线 Stubline 短线（816–824、854–852、858–834、701–702、713–704、703–730、733–734，扣除三相平衡阻抗建模）及 2 处 Stubline 变压器（104–106、832–888，将副边漏感漏阻移入串联 Stubline）将全网拆分为 11 个子模型（HV 2 核、MV 4 核、LV/RLV 5 核） [pdf:p2 Sec. IV.A] [pdf:p4 Fig. 2]。其中 LV 段相关 Stubline 合计引入 249.998 μF 人工电容（4 条短线 62.83/63.8/55.29/59.24 μF 加 832–888 变压器 8.838 μF） [pdf:p3 Sec. IV.A] [pdf:p4 Fig. 2]。
  - **无延迟 SSN 并行方案（7 核）**：采用 OPAL-RT ARTEMiS 中的 State-Space-Nodal（SSN）无延迟求解器，将全网划分为 11 个 SSN 组（HV 2 组配 1 核、MV 4 组配 3 核、LV/RLV 5 组配 3 核），通过多线程在单步内无延迟并行求解各组，移除全部短馈线 Stubline；仅保留 104–106（$C=0.303\ \mu\text{F}$）与 832–888（$C=8.838\ \mu\text{F}$）两处 Stubline 变压器（因变压器原有漏感较大、等效电容较小） [pdf:p3–p5 Sec. IV.B–C, Fig. 3]。
  - **步内并行瓶颈机理**：作者测试 MV/LV 各分配 1–4 核时发现，SSN 步内加速比最高接近 1.4，4 核时性能反降（甚至劣于单核串行 SSN）；归因于两项机制：一是 15 个 SSN 节点的节点导纳矩阵 LU 分解具有 $O(n^3)$ 复杂度且不可忽略，二是多核共享内存映射与 L3 缓存引发 cache trashing（缓存抖动） [pdf:p5–p6 Sec. IV.D, Table II]。
- **可核实边界与未报告项**：
  - **实验实测边界**：在 Intel Xeon E5-2687W（Xeon V3）多核处理器上对比了 11 核延迟方案与 7 核 SSN 方案的单步最大耗时及 1–4 核扩展性，并以纯 SimPowerSystems 离线仿真为基准，在母线 709（LV）、812（MV）永久三相金属性短路及母线 858（MV）6 周期故障+重合闸场景下目视对比了相电压/电流 RMS 曲线 [pdf:p4 Sec. IV.C] [pdf:p6–p7 Sec. IV.E, Figs. 4–6]。
  - **未报告项与原文数据差异**：全文未列出数学编号公式，亦未报告离线对比的定量波形误差指标（如 RMSE、最大偏差）或完整 HIL 外部物理控制器闭环实测数据 [pdf:p1–p7]；未报告操作系统、编译器及仿真器完整软件版本号（仅提及 RT-LAB/ARTEMiS 与 Xeon V3） [pdf:p1 Sec. I] [pdf:p4 Sec. IV.C]；**原文数值互换差异**：p. 4 正文写 SSN 方案下 MV 与 LV 耗时分别为 50.29 μs 与 45.17 μs，而 p. 6 Table II（`nb_core = 3`）中 MV 与 LV 分别为 45.17 μs 与 50.2 μs [pdf:p4 Sec. IV.C] [pdf:p6 Table II]。

## 2. 关键公式、实验配置与核心量化表

- **算法复杂度与关键参数**：全文无独立编号公式，仅在讨论 SSN 步内并行瓶颈时给出节点导纳矩阵 LU 分解复杂度为 $O(n^3)$（$n$ 为 SSN 节点数，MV 与 LV 段各为 15 个 SSN 节点） [pdf:p5 Sec. IV.D, Fig. 3]。实时仿真步长约束为 100 μs [pdf:p2 Sec. IV.A]。
- **测试电网与实验平台配置**：
  - **IDE4L 电网**：HV（220 kV，6 母线，7 三相支路，源自 RBTS + 50 MW 风电，70 EMTP 节点 / 3 SSN 节点）；MV（36 kV，34 母线，28 三相 + 8 单相支路，源自 IEEE 34 节点 + 110 kVA 电机负荷 + 2×1.5 MW 风电 + 断路器/过流保护/三相重合闸，241 EMTP 节点 / 15 SSN 节点）；LV/RLV（6.6 kV 37 母线 39 三相支路 + 0.4 kV 2 母线 1 三相支路，源自 IEEE 37 节点 + 150 kVA 电机负荷 + 1.05 MW 光伏场 + 0.77 MW 户用光伏 + 325 Ah 储能 + 2 组单相重合闸，269 EMTP 节点 / 15 SSN 节点） [pdf:p2–p3 Sec. III, Fig. 1] [pdf:p5 Fig. 3]。
  - **硬件与基线**：OPAL-RT 实时仿真器（Intel Xeon E5-2687W / Xeon V3 核）；离线精度基准为移除全部实时接口/Stubline 模块后的纯 MATLAB SimPowerSystems 模型 [pdf:p4 Sec. IV.C] [pdf:p6 Sec. IV.E]。
- **核心量化对比表**：

| 对比维度 | 延迟并行方案（Delay-Based / Stubline） | 无延迟 SSN 方案（SSN-Based） | 依据来源 |
| --- | --- | --- | --- |
| 实时仿真所需总核数（100 μs 约束） | 11 核（HV 2 / MV 4 / LV 5） | 7 核（HV 1 / MV 3 / LV 3） | [pdf:p2 Sec. IV.A] [pdf:p4 Table I] [pdf:p5 Fig. 3] |
| 全网单步最大计算耗时（Xeon V3） | 63 μs | 50.29 μs（HV 17.58 μs；MV/LV 见下注） | [pdf:p4 Sec. IV.C, Table I] |
| MV 段单步最大耗时（1 / 2 / 3 / 4 核） | — | 62.5 / 49.0 / 45.17 / 82.9 μs | [pdf:p6 Table II] |
| LV 段单步最大耗时（1 / 2 / 3 / 4 核） | — | 71.9 / 53.5 / 50.2 / 61.4 μs | [pdf:p6 Table II] |
| 保留的人工解耦 Stubline | 7 条短馈线 + 2 台变压器（LV 侧合计 +249.998 μF） | 仅 2 台变压器（0.303 μF 与 8.838 μF） | [pdf:p3–p4 Sec. IV.A–B, Fig. 2] [pdf:p5 Fig. 3] |
| 故障暂态与动态精度（对比离线基准） | Bus 709 出现 1000 A 虚假峰值；Bus 812 与 Bus 858 重合闸后出现非真实剧烈波动 | 三项测试曲线均与纯 SimPowerSystems 离线结果高度吻合 | [pdf:p6–p7 Sec. IV.E, Figs. 4–6] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表定位 | 核心内容摘要与回查触发条件 |
| --- | --- | --- |
| [pdf:p1] | Title, Abstract, Sec. I, Sec. II.A | 论文元数据、IDE4L 项目背景及长输电线行波延迟并行原理（含 Hypersim 千母线案例）；核对研究动机与文献信息时回查。 |
| [pdf:p2] | Sec. II.B–C, Sec. III, Sec. IV.A | Stubline 与 SSN 原理概述、79 母线电网 HV/MV/LV 改造明细及 11 核延迟拆分点位；核对电网元件容量与拆分母线编号时回查。 |
| [pdf:p3] | Sec. IV.A–B, Fig. 1 | IDE4L 参考配电网完整单线图、电压等级/母线/支路汇总表、10 类元件数量图例及 LV 侧 249.998 μF 人工电容说明；核对电网拓扑与元件清单时回查。 |
| [pdf:p4] | Sec. IV.B–C, Fig. 2, Table I | 11 核 Stubline 并行拓扑与全部 9 处 Stubline 的精确 R/L/C 参数、Table I 核数与单步最大耗时对比（63 vs 50.29 μs）；核对 Stubline 参数或正文 HV/MV/LV 耗时时回查。 |
| [pdf:p5] | Sec. IV.D, Fig. 3 | 7 核 11 组 SSN 并行拓扑、各电压等级 EMTP/SSN 节点数表（70/241/269 与 3/15/15）及 LU $O(n^3)$ 与共享 L3 缓存抖动分析；核对 SSN 分组方式与并行瓶颈机理时回查。 |
| [pdf:p6] | Sec. IV.D–E, Sec. V, Table II, Figs. 4–5 | Table II（MV/LV 1–4 核耗时扩展表）、Bus 709（1000 A 虚假峰值）与 Bus 812 故障相电流 RMS 波形对比及结论；核对多核扩展性或故障电流失真时回查。 |
| [pdf:p7] | Sec. IV.E (cont.), Fig. 6, References | Bus 858 故障与重合闸全过程（30–140 s）MV 相电压 RMS 曲线对比（含负荷与 DG 自保护投切动态）及 10 篇参考文献；核对长时动态失真或引用文献时回查。 |
