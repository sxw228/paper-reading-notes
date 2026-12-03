# CPU/FPGA-Based Real-Time Simulation of a Two-Terminal MMC-HVDC System

**作者**：Tarek Ould-Bachir, Hani Saad, Sébastien Dennetière, Jean Mahseredjian
**出处**：IEEE Transactions on Power Delivery, Vol. 32, No. 2, pp. 647–655
**年份**：2017
**DOI**：10.1109/TPWRD.2015.2508381
**Zotero key**：27W8T9ID

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **针对问题**：高压大容量 MMC-HVDC（如 Trans Bay Cable >200 SM/臂、INELFE >400 SM/臂）含数千功率开关与非线性二极管；纯 CPU 仿真步长在数十微秒级限制精度，而在无迭代的实时 FPGA 详细等效模型（DEM）中，闭锁模式（BM）下桥臂电流过零易引发子模块 ON/OFF 振荡；此外，高电平数（≥200 SM/臂）要求极小均压控制（BCA）采样步长（如 401 电平需 9 μs、501 电平需 ≤7.6 μs），受限于 PCIe 通信开销无法在单速率下满足 [pdf:p1–p2 Sec. I]、[pdf:p6 Sec. V-B]。
- **方法机制**：
  1. **非迭代实时 DEM 与过零强制高阻（HZ）算法**：半桥子模块开关用 `R_ON`/`R_OFF` 二值电阻替代，电容用后向欧拉（BE）离散为伴随电路，逐子模块戴维南等效后归约为桥臂诺顿等效（保留各子模块电容电压记录）[pdf:p2–p3 Sec. III-A, Fig. 2–3, Eq. (1)–(2)]。受 CPU-FPGA 每步单次双向数据交换限制，桥臂模型使用上一步电流 `i_{arm}(t-\Delta t)`；在 BM 下检测到桥臂电流过零且未捕获窄 HZ 区间时，强制子模块进入 HZ 状态一个步长，借高阻平滑电流斜率消除 ON↔OFF 振荡 [pdf:p3–p4 Sec. III-B–C, Fig. 4–5, Eq. (3)]。
  2. **异构 CPU/FPGA 与自定义浮点 ASP 架构**：基于 INELFE 双端 1 GW / ±320 kV 系统，交流网与直流电缆在 CPU 上经 SimPowerSystems（SPS）与状态空间节点法（SSN）以 25 μs 仿真，两座换流站各由 1 块 Virtex 7 `VX458T` FPGA 仿真（每片含 6 个桥臂专用处理器 ASP 及 BCA，200 MHz 主频，支持高达 500 SM/臂且可按子模块独立配置参数）[pdf:p4–p5 Sec. IV-A–C, Fig. 6–7]。ASP 采用 34 位尾数非标准浮点与自对齐格式（SAF，加法器 80 位尾数），寄存器组每拍读写 4 路（500 SM 最多 125 拍），单 FPGA 峰值算力 28.8 GFLOPS [pdf:p5 Sec. IV-C, Fig. 7]。
  3. **多速率时序解耦**：定义整数倍关系 `ts_{CPU} ≥ ts_{BCA} ≥ ts_{v_C}`，在保持 CPU-FPGA 通信步长 25 μs 的同时，将 FPGA 内部 BCA 与电容积分步长缩至 5 μs 与 1.25 μs（多速率下与电网呈半步长接口）[pdf:p5 Sec. IV-D, Fig. 8]。
- **验证范围与前提**：在 Opal-RT OP5030 工控机（4 CPU 核）+ 两台 OP7020 FPGA 扩展箱上实时运行，对照基线为离线 EMTP 全详细模型（FDM，非线性开关 + 迭代求解），验证 101 电平单速率（Seq. #1、Seq. #4）与 501 电平多速率（Seq. #2、Seq. #3）四种 3 s 序列 [pdf:p4–p7 Sec. IV–VI]。文中明确揭示 `R_ON`/`R_OFF` 模型在全闭锁（Seq. #4）下的精度-稳定性权衡：`R_OFF` 过大（100 kΩ）虽能复现 EMTP 桥臂电压饱和，但因一步通信延时触发电流/电压振荡；`R_OFF` 较小（10 kΩ）更稳定却漏掉饱和现象 [pdf:p6–p8 Sec. VI, Fig. 13–14]。
- **未报告事实**：未报告 PCIe 通信延迟及各 CPU 核实际计算耗时 [pdf:p4 Sec. IV-A–B]；除 Seq. #2 电容总电压差异 `0.48%` 外，未报告 Seq. #1/3/4 的定量误差指标 [pdf:p6–p8 Sec. V–VI]；未说明 Seq. #1–#4 使用的 `R_ON` 数值及 Seq. #1–#3 使用的 `R_OFF` 数值 [pdf:p6–p7 Sec. V–VI]；未进行外接物理控制器的真实 I/O 闭环 HIL 实验（上层控制运行于 CPU #3/#4）[pdf:p4 Sec. IV-A, Fig. 6]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与变量**：
  - 桥臂诺顿等效与子模块戴维南等效 [pdf:p3 Eq. (1)–(2)]：`R_{arm_j} = \sum_{i=1}^N R_{SM_i}`，`i_{arm_j}^{hist} = (\sum_{i=1}^N v_{SM_i}^{hist})/R_{arm_j}`；其中 `R_{SM_i} = R_{S_{1_i}}(R_{S_{2_i}}+R_{C_i})/(R_{S_{1_i}}+R_{S_{2_i}}+R_{C_i})`，`v_{SM_i}^{hist}(t) = \frac{R_{S_{2_i}}}{R_{S_{1_i}}+R_{S_{2_i}}+R_{C_i}} v_{C_i}(t-\Delta t)`，`R_{C_i} = \Delta t / C_i`。
  - BM 二极管导通判据 [pdf:p3 Eq. (3)]：`v_{D_1} > 0 \Rightarrow v_C < R_{S_2} i_{arm}`，`v_{D_2} > 0 \Rightarrow v_C > (R_{S_1}+R_C) i_{arm}`；当 `R_{S_1}=R_{S_2}=R_{OFF}` 且 `|i_{arm}| < v_C/R_{OFF}` 时进入 HZ 区 [pdf:p3–p4 Sec. III-C, Fig. 5]。
  - ASP 峰值算力与最小步长 [pdf:p5 Sec. IV-C–D]：`6 \times (12+12) \times 0.2 = 28.8` GFLOPS/FPGA（每拍 `Compute v_C & v_D` 含 8 乘 4 加，`Reduction` 含 4 乘 8 加）；400 SM/臂最小步长 `1.0 μs`，500 SM/臂最小步长 `1.25 μs`（设计目标上限 `2.0 μs`）。
- **系统与平台配置** [pdf:p4 Sec. IV-A–C, Fig. 6]：双端 1 GW、±320 kV、70 km 直流电缆，`C = 10 mF`，`L_{arm} = 50 mH`，`R_{start} = 100 Ω`，400/320 kV 1000 MVA（`Z_T = 18%`）变压器，10,000 MVA 交流等效源；OP5030 + 2×OP7020（Virtex 7 `VX458T`，200 MHz）。

| 维度 / 指标 | 配置或方案 A | 配置或方案 B | 来源位置 |
|---|---|---|---|
| FPGA 资源（Virtex 7 VX458T, 200 MHz, 含 PCIe 固件） | **No BCA**：Slices `31,032 (40%)`、Reg `119,012 (19%)`、LUT `70,815 (23%)`、18kb RAM `390 (19%)`、DSP `216 (7%)` | **With BCA**：Slices `42,669 (56%)`、Reg `164,345 (27%)`、LUT `106,758 (35%)`、18kb RAM `468 (23%)`、DSP `228 (8%)` | [pdf:p5 Sec. IV-E, Table I] |
| 仿真配置（Table II） | **Config #1 单速率**：`N=100`（101 电平），`ts_{CPU}=ts_{BCA}=ts_{v_C}=25.00 μs`（EMTP 基准 `25 μs`） | **Config #2 多速率**：`N=500`（501 电平），`ts_{CPU}=25.00 μs`，`ts_{BCA}=5.00 μs`，`ts_{v_C}=1.25 μs`（EMTP 基准 `5 μs`） | [pdf:p6 Sec. V, Table II] |
| 精度对比（对比 EMTP FDM） | Seq. #1（0–0.5 s 启动，101 电平）：整体吻合，HZ 起始处因延迟一步过零检测有轻微电压过冲 | Seq. #2（1.5–1.6 s 单臂 BM）与 Seq. #3（2.0–2.2 s 三相接地故障，501 电平）：高度吻合，Seq. #2 电容总电压差异 `0.48%` | [pdf:p6–p7 Sec. V-A–B, Fig. 9–12] |
| 全闭锁 `R_OFF` 敏感性（Seq. #4, 2.5–2.7 s, Config #1） | `R_OFF = 10 kΩ`（HZ 阈值 `±3.7×10^{-4} pu`）：无振荡但未复现 2.508–2.515 s 电压饱和 | `R_OFF = 100 kΩ`（HZ 阈值 `±3.7×10^{-5} pu`）：复现 EMTP 电压饱和，但因一步延时产生电流/电压振荡 | [pdf:p7–p8 Sec. VI, Fig. 13–14] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图/表/公式定位 | 核心内容与何时值得回查 |
|---|---|---|
| p1 | [pdf:p1 Title, Abstract, Nomenclature, Sec. I] | 论文元数据、完整缩略语表（ASP/BCA/BM/DEM/FDM/HZ/SAF/SSN 等）、高电平 MMC 实时仿真难点与文献综述；核对术语定义与作者单位时回查。 |
| p2 | [pdf:p2 Sec. I, Sec. II, Fig. 1–2, Sec. III-A] | 论文贡献与多速率动机、Fig. 1 三相 MMC 拓扑、Fig. 2 半桥子模块 `R_ON`/`R_OFF`+BE 伴随电路及戴维南等效、CM/BM 三状态定义；核对子模块等效建模时回查。 |
| p3 | [pdf:p3 Sec. III-A–C, Fig. 3–5, Eq. (1)–(3)] | Fig. 3 桥臂 DEM 结构与 Eq. (1)–(2) 诺顿/戴维南公式、Fig. 4 基本模型振荡与过零强制 HZ 对比、Fig. 5 BM 状态平面与 Eq. (3) 导通判据；核对无迭代 BM 算法时回查。 |
| p4 | [pdf:p4 Sec. III-C, Fig. 6–7, Sec. IV-A–C] | `R_OFF` 过大导致 HZ 过窄分析、Fig. 6 INELFE 双端系统参数与 4 CPU+2 FPGA 划分图、Fig. 7 ASP 内部流水与 DSP48E1/80 位 SAF 运算单元结构；核对硬件架构与系统参数时回查。 |
| p5 | [pdf:p5 Sec. IV-C–E, Fig. 8, Table I, Sec. V] | 28.8 GFLOPS 算力推导、1.0/1.25 μs 最小步长、Fig. 8 单/多速率时序图、Table I Virtex 7 VX458T 布局布线资源表、4 段测试序列定义；核对 FPGA 资源与多速率时序时回查。 |
| p6 | [pdf:p6 Table II, Fig. 9–10, Sec. V-A–B, Sec. VI] | Table II 两种配置步长表、Fig. 9–10 101 电平启动与过零局部放大波形（含 HZ 起始过冲）、501 电平多速率 0.48% 差异说明；核对步长配置与过零误差时回查。 |
| p7 | [pdf:p7 Fig. 11–13, Sec. VI] | Fig. 11–12 501 电平 Seq. #2/3 波形对比、Fig. 13 101 电平 Seq. #4（10 kΩ vs. 100 kΩ）全闭锁对比与 HZ 阈值数值；核对多速率故障波形与全闭锁差异时回查。 |
| p8 | [pdf:p8 Fig. 14, Sec. VI–VII, Refs 1–20] | Fig. 14 全闭锁启动段电压饱和与 100 kΩ 电流振荡放大图、`R_OFF` 权衡结论、未来片上迭代求解展望、参考文献 [1]–[20]；核对 DEM 局限性与振荡证据时回查。 |
| p9 | [pdf:p9 Refs 21–23, Biographies] | 参考文献 [21]–[23]（含 SSN [21] 与 SAF [23]）及四位作者简介；追溯 SSN/SAF 引用来源与作者背景时回查。 |
