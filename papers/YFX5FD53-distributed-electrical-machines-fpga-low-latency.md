# A Distributed Simulation of Electrical Machines on FPGAs Using Low Latency Communication Protocol

**作者**：Hadil S. Mustafa, John J. Zenor, Kurtis B. Kredo II, Zahrasadat Alavi, Roy E. Crosbie
**出处**：2024 IEEE International Conference on Electrical Systems for Aircraft, Railway, Ship Propulsion and Road Vehicles & International Transportation Electrification Conference (ESARS-ITEC)
**年份**：2024
**DOI**：10.1109/ESARS-ITEC60450.2024.10819883
**Zotero key**：YFX5FD53
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高开关频率电力电子与电机系统的数字实时仿真（DRTS）需要极短步长，商用平台（MATLAB/Simulink、RTDS）成本高且受操作系统与通信延迟制约；单 FPGA 虽可达数十至数百纳秒步长，但在大规模模型下面临逻辑资源、时钟分配与布线时序上限 [pdf:p1 Sec. I]。既有跨 FPGA 方案或受板间延迟与同步限制仅支持多速率仿真，或采用并行接口与定点运算而受引脚位宽制约 [pdf:p1–p2 Sec. I]。本文基于既有链路层协议构建低延迟、高带宽板间通信接口，实现双 FPGA 统一时间步长（unified time frame）的实时分布式仿真，目标在 5 kHz 开关频率下将单步耗时控制在 2 µs 以内以解析变流器三次谐波 [pdf:p2 Sec. I]、[pdf:p4 Sec. V]。

### 方法机制
1. **系统建模与双板划分**：被仿对象为带六脉波 DC-to-AC 内部变流器（internal converter/generator）的理想对称三相感应电机 [pdf:p2 Sec. II, Fig. 1]。系统拆分为两块 AMD Virtex-7 VC707（VX485T）：FPGA1 运行感应电机求解器，FPGA2 运行变流器模型，并支持双板分区（partitioned）与单板独立（solo）模式切换对照 [pdf:p2 Sec. II]、[pdf:p4 Sec. IV, Fig. 7]。
2. **电机求解器与变流器 HLS 流程**：感应电机以常系数线性微分方程表述，沿用课题组前期 HDL 通用 FPGA 求解器；启动时 PC 端 MATLAB/Simulink 经 125 MHz 以太网下发初始矩阵并回收结果比对 [pdf:p2 Sec. II-A, Fig. 2]、[pdf:p4 Sec. IV]。六脉波变流器先在 Mathematica 建模，转 C 后由 Vivado HLS 生成 Verilog HDL，经流水线优化并封装为可移植 IP 核（`converterHLS_0`）[pdf:p2 Sec. II-B]、[pdf:p3 Fig. 3]。
3. **低延迟板间通信与同步机制**：采用 AMD Vivado 2019.2 的 Aurora 8B/10B LogiCORE IP（4 通道、每通道 4 字节、3.125 Gbps 线速率），集成于外部 491.5 MHz 时钟驱动的定制 Tx/Rx 核，总带宽 12.5 Gbps，配置为全双工流模式且关闭流控（streaming duplex, no flow control），两板以 HiTech Global FMC 线缆直连 [pdf:p3 Sec. III]、[pdf:p4 Sec. IV, Fig. 6]。200 MHz 仿真引擎与 491.5 MHz 通信接口间通过 FSM 与 4 个双时钟 BRAM FIFO 同步缓冲，FSM 依次执行复位计数、等待首包有效数据、接收全部向量与初值并置位 Data Ready 标志 [pdf:p3 Sec. III, Fig. 4–Fig. 5]。

### 精确边界条件
- **已验证范围**：
  - 硬件平台为两块 Virtex-7 VC707（VX485T），双板仿真引擎主频 200 MHz，Aurora 通信核主频 491.5 MHz，PC 侧以太网主频 125 MHz [pdf:p4 Sec. IV]。
  - 已完成单 FPGA 独立模式与双 FPGA 分区模式下的 5 kHz 开关频率感应电机-变流器系统实测，通过 Vivado ILA 捕获单步计算周期并声称输出与 MATLAB/Simulink 一致 [pdf:p4–p5 Sec. V, Fig. 9–Fig. 10, Table 1]。
  - 已通过双板简单变流器环回链路（loop-back link）实测定制通信核端到端延迟 [pdf:p3 Sec. III]。
- **显式前置条件**：
  - 被仿感应电机限定为理想对称三相（ideal balanced three-phase），以常系数矩阵线性微分方程描述 [pdf:p2 Sec. II, Sec. II-A]。
  - PC 与 125 MHz 以太网仅用于初始化与结果回收验证，其耗时不计入实时仿真步长闭环 [pdf:p4 Sec. IV]。
  - 以 2 µs 作为 5 kHz 开关频率系统解析三次谐波的实时步长判据 [pdf:p4 Sec. V]。
- **本文未涵盖或未报告**：
  - 原文未报告具体数值积分算法、步长离散化格式及变流器开关建模细节（如理想开关/ADC 模型），也未在正文显式说明定/浮点数值格式（仅在端口图与 ILA 截图中可见 64-bit 总线与十六进制数据）[pdf:p2–p3 Sec. II, Fig. 3]、[pdf:p5 Fig. 9–Fig. 10]。
  - 原文未报告感应电机与变流器的具体电路参数、矩阵 $\boldsymbol{A}, \boldsymbol{B}, \boldsymbol{C}$ 维度与数值（引用前期文献 [3]）[pdf:p2 Sec. II-A]。
  - 原文未给出与 MATLAB/Simulink 对比的波形叠加图或任何量化精度误差指标（如 RMSE、最大相对误差等）[pdf:p4 Sec. V]。
  - 原文未报告 FPGA1/FPGA2 的资源利用率（LUT/FF/BRAM/DSP）与功耗，未实测 3 块及以上 FPGA 扩展或多速率（multi-rate）运行，未涉及外接真实控制器的硬件在环（HIL）闭环测试 [pdf:p4–p5 Sec. IV–VI]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
感应电机状态方程以一般向量形式与常系数线性形式给出 [pdf:p2 Sec. II-A, Eq. (1)–(2)]：

$$\dot{\boldsymbol{x}} = \boldsymbol{f}(\boldsymbol{x}, \boldsymbol{u})$$

$$\dot{\boldsymbol{x}} = \boldsymbol{A}\boldsymbol{x} + \boldsymbol{B}\boldsymbol{v} + \boldsymbol{C}\boldsymbol{p}$$

- $\boldsymbol{x}$：$22 \times 1$ 状态向量；$\boldsymbol{u}$：$8 \times 1$ 输入向量（含电机机械转矩与定子电压）[pdf:p2 Sec. II-A]。
- $\boldsymbol{A}, \boldsymbol{B}, \boldsymbol{C}$：常系数矩阵；$\boldsymbol{v}, \boldsymbol{p}$：输入向量（具体展开见原文引用的 [3]）[pdf:p2 Sec. II-A]。注：PDF 文本层将 Eq. (2) 误提为 `AAAA+BBBB+CCCC`，以原图公式为准 [pdf:p2 Eq. (2)]。

### 实验配置与基线
- **硬件与工具链**：2 块 AMD Virtex-7 VC707（VX485T）开发板 + HiTech Global FMC 互联线缆 + 外部 491.5 MHz 时钟模块 + PC（MATLAB/Simulink，125 MHz 以太网）；开发工具为 AMD Vivado Design Suite 2019.2、Vivado HLS、Mathematica [pdf:p2 Sec. II-B]、[pdf:p3 Sec. III]、[pdf:p4 Sec. IV]。
- **接口与位宽配置**：变流器 HLS IP 核（`converterHLS_0`）输入含 `ila[63:0]`、`ilb[63:0]`、`vd_i[63:0]`，输出含 `va[63:0]`、`vb[63:0]`、`vc[63:0]`、`vd_o[63:0]` 及对应 `ap_vld` 握手信号 [pdf:p3 Fig. 3]；通信侧接收 FIFO 为 16-Element 128-bit（输出至 FSM 为 128-bit），发送 FIFO 为 16-Element 256-bit（输出至 FPGA2 为 128-bit），仿真引擎与以太网侧缓冲数据总线为 64-bit [pdf:p3 Fig. 5]。
- **对比基线与实时目标**：单 FPGA 独立模式（solo）作为硬件时序基线，MATLAB/Simulink 作为功能验证参考；变流器开关频率 5 kHz，实时步长目标 2 µs [pdf:p2 Sec. II]、[pdf:p4 Sec. IV–V]。

### 核心量化结果表（时序与通信指标）

| 测试模式 / 指标 | 单步总耗时 (µs / 周期@200 MHz) | Data Ready 开销 (µs / 周期) | 变流器仿真 (µs / 周期) | 感应电机仿真 (µs / 周期) | 板间通信延迟 (µs / 周期) | 来源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 通信核环回测试（双板） | 原文未报告 | 原文未报告 | 原文未报告 | 原文未报告 | 0.530* / 106 周期 | [pdf:p3 Sec. III] |
| 单 FPGA 独立模式（One FPGA） | 0.855 / 171 周期 | 0.125 / 25 周期（12+13） | 0.525 / 105 周期 | 0.205 / 41 周期 | N/A | [pdf:p4 Sec. V]、[pdf:p5 Table 1] |
| 双 FPGA 分区模式（Two FPGAs） | 1.39 / 278 周期 | 0.125 / 25 周期 | 0.525 / 105 周期 | 0.205 / 41 周期 | 0.535（表）/ 0.53（文） | [pdf:p4 Sec. V]、[pdf:p5 Table 1] |
| Aurora 8B/10B 链路配置 | 4 lanes × 4 Bytes/lane，单通道 3.125 Gbps，总带宽 12.5 Gbps，通信核时钟 491.5 MHz，流模式无流控 | — | — | — | — | [pdf:p3 Sec. III] |

注记与原稿口径微差（中性并列）：
- 环回测试原文仅报 106 周期（@200 MHz），表中 0.530 µs 为按 5 ns/周期折算；单 FPGA 正文将 0.125 µs（25 周期）细分为 data ready 开销 12 周期与 converter data receive 开销 13 周期 [pdf:p3 Sec. III]、[pdf:p4 Sec. V]。
- 双 FPGA 板间通信延迟在正文两处写作 0.53 µs，在 Table 1 中写作 0.535 µs（与 278 − 171 = 107 周期 @200 MHz 一致）[pdf:p4 Sec. V]、[pdf:p5 Table 1]。
- 正文称计入通信开销后步长较 2 µs 目标快 1.54 倍（按 2 / 1.39 计算为 1.44 倍），并称该通信协议可用于单步 ≤ 860 ns 的多 FPGA 仿真系统 [pdf:p4 Sec. V]。
- p005 两张 Vivado ILA 波形图（Fig. 10 在上、Fig. 9 在下）中，Fig. 10（图注称电机求解器）光标读数跨度为 38 至 143（105 周期），Fig. 9（图注称变流器计算）光标读数跨度为 151 至 192（41 周期），与正文给出的电机 41 周期、变流器 105 周期存在交叉微差；此外 PDF 文本层残存一条原文页面未显示的 `Figure 11` 文本，实际页面仅有 Fig. 9 与 Fig. 10 [pdf:p4 Sec. V]、[pdf:p5 Fig. 9–Fig. 10]。
- 其余原稿编校细节：p004 正文将 Virtex7 拼为 `Vertix7`；p002–p003 引文编号 [13]–[15] 与 p006 参考文献列表存在顺延错位（Mathematica 实为 [16]、Vivado HLS 实为 [14]，文献表未单列 Aurora 8B/10B 手册）[pdf:p2–p4 Sec. II–V]、[pdf:p6 References]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 资产编号与章节 | 展示内容摘要 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者、Abstract、Sec. I | 论文完整题名、五位作者与 CSU Chico 单位、ESARS-ITEC 2024 页眉与 DOI、ONR 资助注记、DRTS 与多 FPGA 仿真综述 | 核对出处、DOI 与课题组前期脉络 [1]–[10] |
| [pdf:p2 Sec. I–II] | Sec. I–II、Fig. 1–2、Eq. (1)–(2) | 六脉波变流器-三相感应电机电路及双板划分框图（Fig. 1）、状态方程（Eq. 1–2）、Simulink 验证界面（Fig. 2）、HLS 流程 | 核对 Eq. (2) 原图公式、双板划分边界与 Simulink 接口 |
| [pdf:p3 Sec. III] | Fig. 3–5、Sec. III | 变流器 HLS 核端口图（Fig. 3）、Aurora 8B/10B 参数与环回 106 周期测值、同步 FSM（Fig. 4）、4-FIFO 跨时钟域架构（Fig. 5） | 核对 64-bit HLS 接口、FSM 逻辑与 128/256-bit FIFO |
| [pdf:p4 Sec. IV–V] | Fig. 6–8、Sec. IV–V | 定制 Tx/Rx + Aurora RTL 图（Fig. 6）、双 VC707 模块映射（Fig. 7）、完整测试台实物照（Fig. 8）、单/双板周期分解与 5 kHz/2 µs 分析 | 核对硬件实物配置、时钟分工与单步周期分解 |
| [pdf:p5 Table 1, Sec. VI] | Fig. 10、Fig. 9、Table 1、Sec. VI | 两张 Vivado `hw_ila_1` 波形截图（Fig. 10 标尺 38–143、Fig. 9 标尺 151–192）、单/双 FPGA 时序表（Table 1）、结论与致谢 | 核对 Table 1 与正文延迟口径微差及 ILA 光标周期数 |
| [pdf:p6 References] | References [3]–[19] | 完整参考文献（含 McLeod 组早期 FPGA 仿真、Vivado HLS、Virtex-7、Mathematica 及 PCIe/互联文献） | 追查 [3] 求解器出处与正文引文编号顺延错位 |
