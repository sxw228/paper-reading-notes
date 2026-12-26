# InfiniBand-Based Real-Time Simulation of HVDC, STATCOM, and SVC Devices with Commercial-Off-The-Shelf PCs and FPGAs

**作者**：Christian Dufour, Simon Abourida, Jean Bélanger, Vincent Lapointe
**出处**：IEEE IECON 2006（页脚版权号 1-4244-0136-4/06/$20.00 ©2006 IEEE，印刷页码 5325–5331，未印会议全称；DOI 标明 iecon.2006）
**年份**：2006
**DOI**：10.1109/iecon.2006.347675
**Zotero key**：M73ERFX2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
HVDC、SVC、STATCOM 等电力电子密集型复杂电网在控保研发与投运前，需通过硬件在环（HIL）开展数千次稳态与暂态测试，以暴露控制与电网的交互失稳 [pdf:p1 Sec. I]。本文介绍基于商业现货（COTS）多核多 CPU PC、InfiniBand 互联、Xilinx FPGA 板卡与 Opal-RT RT-LAB 平台的电力网络实时仿真器 [pdf:p1 Abstract] [pdf:p1 Sec. I]。

### 方法机制
1. **软件算法工具链**：基于 MathWorks Simulink 与 SimPowerSystems（SPS），集成四套 Opal-RT 工具 [pdf:p1–p2 Sec. II-A]：
   - **ARTEMIS**：SPS 实时化插件，预计算系统方程，采用矩阵指数 L-稳定高阶逼近求解器（如 5 阶 `(3,2)Padé` 的 ARTEMIS-art5）抑制数值振荡并提升大步长精度；通过 Bergeron 输电线固有延时或单步长等电感短截线（stubline，替代变压器副边电感）解耦网络状态空间方程，实现多核及集群并行 [pdf:p2 Sec. II-A-1]。
   - **RTeDRIVE**：提供 IGBT、MOSFET、GTO 专用插值电压源逆变器模型（图 8 称 TSB），用于驱动与 STATCOM 建模 [pdf:p2 Sec. II-A-2] [pdf:p4 Fig. 8]。
   - **RT-Events**：对 kHz 级载波 PWM 调制器采用类似插值法，解决定步长下过零事件难以精确定位的问题 [pdf:p2 Sec. II-A-3]。
   - **Xilinx System Generator（XSG）**：允许无需 HDL 知识在 Simulink 中对 Opal-RT FPGA 卡进行仿真、定制高速 I/O、实现触发脉冲单元、基于封锁脉冲的限流保护及电机驱动部署 [pdf:p1 Abstract] [pdf:p2–p3 Sec. II-A-4] [pdf:p7 Sec. V]。
2. **硬件与通信架构**：采用 2、4、8 或 16 路多 CPU 及双核 Intel（Pentium、Xeon）或 AMD（Opteron）PC，运行 QNX 或 RedHawk Linux；机内走共享内存，跨 PC 走 Mellanox InfiniBand，并规划支持 PathScale InfiniPath [pdf:p1 Abstract] [pdf:p3 Sec. II-B]。支持多款商用 I/O 卡，高频电力电子场景优选 Opal-RT FPGA I/O 卡 [pdf:p3 Sec. II-B]。
3. **人机与自动化测试**：支持 Opal-RT TestManager 与 NI TestStand 自动建例出报告；提供基于 LabVIEW 运行时引擎的 TestDrive 界面，支持在线点选信号绑定示波器、事件触发同步显示波形、动态改参及 Python 别名脚本批跑 [pdf:p3 Sec. II-C] [pdf:p6 Sec. IV]。

### 精确边界条件
- **已验证范围**：300 Hz 5 次谐波滤波器频响精度对比 [pdf:p2 Fig. 1–Fig. 2]；单极 12 脉动 HVDC、48 脉动 GTO STATCOM、24 晶闸管 SVC、两区域四机 Kundur 系统 4 个实时仿真算例 [pdf:p3–p5 Sec. III] [pdf:p7 Table I]；TestDrive 的 HVDC 故障与阻抗调参演示 [pdf:p6 Sec. IV]；RT-LAB 双 PC 间 InfiniPath 通信实测 [pdf:p7 Conclusion]。
- **显式前置条件**：多核/集群并行依赖 Bergeron 线或单步长 stubline 解耦 [pdf:p2 Sec. II-A-1] [pdf:p5 Sec. III-C]；SVC 的 3 段分段线性 MOV 与 HVDC 逆变侧运行时可调谐振 RLC 均在 SPS 外建模 [pdf:p3 Sec. III-A] [pdf:p5 Sec. III-C]；作者明确声明，因 Xeon 与 Opteron 存在架构速度差，无法仅凭表 I 判定 InfiniBand 相对共享内存的通信优劣 [pdf:p7 Conclusion]。
- **本文未涵盖或未报告**：无双极 HVDC 实测算例（仅列为最终目标）[pdf:p1 Sec. I]；四个电网算例均未报告真实控制器闭环 HIL 波形、状态变量维数、Xeon 集群节点数及除 Kundur 外的核分配 [pdf:p3–p5 Sec. III] [pdf:p7 Table I]；Sec. V 的 FPGA PMSM 驱动仅转述文献 [8]，未给 FPGA 型号、资源占用、主频或新波形 [pdf:p7 Sec. V]；未给各算例定量数值误差（STATCOM 仅在图 8 波形目视对比 5 µs 参考解，Kundur 未展示相量参考曲线）[pdf:p4 Fig. 8] [pdf:p5 Sec. III-D]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
ARTEMIS 求解器采用的 L-稳定 5 阶矩阵指数逼近公式 `(3,2)Padé`（按源 PDF 页图像素核准；文本层提取顺序错乱）[pdf:p2 Eq. (1)]：
$$R(hA) = \frac{I + \frac{2}{5}hA + \frac{1}{20}(hA)^2}{I - \frac{3}{5}hA + \frac{3}{20}(hA)^2 - \frac{1}{60}(hA)^3}$$
其中 $A$ 为连续状态空间矩阵，$h$ 为离散时间步长，$I$ 为单位矩阵 [pdf:p2 Sec. II-A-1]。

### 硬件与关键算例配置
- **平台规格**：单机为 2.2 GHz 双核双 Opteron PC（4 核，RT-LAB 8.0）；集群为 3.6 GHz 双 Xeon PC 配 Mellanox InfiniBand（节点数未报告）[pdf:p3 Sec. III-A] [pdf:p4 Sec. III-B] [pdf:p7 Table I]。Opal-RT FPGA I/O 卡具 10 ns 数字 I/O、1 µs D/A、2 µs A/D [pdf:p3 Sec. II-B]。PathScale InfiniPath 标称 0 字节半程延迟低至 1.3 µs，RT-LAB 双 PC 实测通信耗时 5 µs，较同类 Mellanox InfiniBand 快一倍 [pdf:p3 Sec. II-B] [pdf:p7 Conclusion]。
- **5 次谐波滤波器（Fig. 1–Fig. 2）**：网侧 $R=37.7\ \Omega, L=10\ \text{mH}$，300 Hz 滤波器 $R=1.27\ \Omega, L=107.42\ \text{mH}, C=2.62\ \mu\text{F}$；$T_s=100\ \mu\text{s}$ 时 ARTEMIS-art5 阻抗曲线与 $10\ \mu\text{s}$ SPS-Tustin 一致，而 $100\ \mu\text{s}$ SPS-Tustin 谐振点偏至 299 Hz [pdf:p2 Sec. II-A-1] [pdf:p2 Fig. 1–Fig. 2]。
- **HVDC（Fig. 3–Fig. 5）**：单极 12 脉动（1000 MW、500 kV、2 kA），300 km 分布参数线，双侧 0.5 H 平波电抗器（$Q=150, R=1\ \Omega$）、600 MVAR 交流滤波器及 1200 MVA 换流变（$Z=0.25\ \text{pu}$ 与 $0.24\ \text{pu}$）；测试 0.3 s（18 周波@60 Hz）直流故障 [pdf:p3 Sec. III-A] [pdf:p3 Fig. 3]。*口径微差*：正文写 500 kV/5000 MVA/60 Hz 至 345 kV/10 000 MVA/50 Hz，而 Fig. 3 逆变侧 345 kV 50 Hz 标 `5000 MVA nom.`（Fig. 13 `Z Graph.vi` 滑块范围为 $1\times 10^9$–$1\times 10^{10}$）[pdf:p3 Sec. III-A] [pdf:p3 Fig. 3] [pdf:p6 Fig. 13]。
- **STATCOM（Fig. 6–Fig. 8）**：48 脉动 GTO VSI（4 组 3 电平桥、双 3 mF 直流电容、48 路脉冲），接入 500 kV 60 Hz 三母线网（BUS1 8500 MVA/300 MW、BUS2 6500 MVA/200 MW、BUS3 9000 MVA，线路 75/180/200 km）；BUS3 三相接地故障下 Fig. 8 对比 5 µs SPS、40 µs SPS 与 40 µs TSB [pdf:p4 Sec. III-B] [pdf:p4 Fig. 6–Fig. 8]。
- **SVC（Fig. 9–Fig. 10）**：735 kV（6000 MVA）经 333 MVA（$X=15\%$）735 kV/16 kV 变接 1 组 TCR（109 Mvar）和 3 组 TSC（各 94 Mvar），共 24 只晶闸管，用 stubline 多 CPU 解耦；TSC 异相误触发无 MOV 时电容过压可达 3 pu，并对比 3 段分段线性晶闸管 MOV 限压效果 [pdf:p5 Sec. III-C] [pdf:p5 Fig. 9–Fig. 10]。
- **Kundur（Fig. 11–Fig. 12）**：两区域 4 机经双回 230 kV 220 km 线及两端 25 km 线互联，负荷 967 MW 与 1767 MW，预故障输送功率 413 MW（Fig. 12 印作 `413 WM`）；4 核分担为 2 核解耦电网、1 核全部机端控保与稳定器、1 核宿主机 TCP/IP 通信；测联络线中点 8 周波三相故障 [pdf:p5 Sec. III-D] [pdf:p5 Fig. 11–Fig. 12]。

### 核心量化结果汇总表

| 算例 / 指标 | 目标硬件平台 | 报告步长 / 耗时 | 原稿口径说明与出处 |
| --- | --- | --- | --- |
| 12 脉动单极 HVDC | 2.2 GHz 双核双 Opteron PC（RT-LAB 8.0） | 15 µs（摘要称 `< 15 µs`） | 摘要写 under 15-microsecond；正文与表 I 写 15 µs [pdf:p1 Abstract] [pdf:p3 Sec. III-A] [pdf:p7 Table I] |
| 48 脉动 GTO STATCOM | 2.2 GHz 双核双 Opteron PC | 27 µs | ARTEMIS/RTeDRIVE 实时仿真 [pdf:p4 Sec. III-B] [pdf:p7 Table I] |
| 48 脉动 GTO STATCOM | 3.6 GHz 双 Xeon 集群 + Mellanox InfiniBand | 42 µs | 节点数原文未报告 [pdf:p4 Sec. III-B] [pdf:p7 Table I] |
| 24 晶闸管 SVC | 2.2 GHz 双核双 Opteron PC（RT-LAB 8.0） | 14 µs / 15 µs | Sec. III-C 写 14 µs；Table I 写 15 µs [pdf:p5 Sec. III-C] [pdf:p7 Table I] |
| Kundur 两区域四机系统 | 2.2 GHz 双核双 Opteron PC（4 核分工） | 18 µs | 2 核电网 + 1 核控保 + 1 核 TCP/IP [pdf:p5 Sec. III-D] [pdf:p7 Table I] |
| InfiniPath 标称延迟 | PathScale InfiniPath 适配卡 | 低至 1.3 µs（0 字节半程） | 原文引述硬件标称值 [pdf:p3 Sec. II-B] |
| 双 PC 通信实测时间 | RT-LAB + InfiniPath（对比 Mellanox） | 5 µs（快一倍） | Mellanox 同类值隐含约 10 µs，原文未单列 [pdf:p7 Conclusion] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 主要章节与视觉资产 | 展示核心内容 | 建议直看源 PDF 场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 题名、作者、Abstract、Sec. I、Sec. II-A（起） | 论文元信息、5 条实时仿真器设计目标与工具链总览 | 核对作者机构、摘要 `< 15 µs` 表述与 IEEE 2006 页脚 |
| [pdf:p2] | Sec. II-A-1 至 II-A-4；Eq. (1)；Fig. 1–Fig. 2 | `(3,2)Padé` 公式、5 次谐波滤波器 SPS 图与 295–305 Hz 阻抗频响对比 | 核对 Eq. (1) 真实分式（文本层乱序）、查 Fig. 1 元件值与 Fig. 2 频偏 |
| [pdf:p3] | Sec. II-B、II-C、Sec. III、Sec. III-A（起）；Fig. 3 | COTS 多核/InfiniBand 硬件、FPGA I/O 指标、TestDrive 介绍、HVDC 拓扑图 | 查 Fig. 3 换流变与电抗器标注、对照 10 000 MVA 与 5000 MVA nom. 差异 |
| [pdf:p4] | Sec. III-A（续）、Sec. III-B；Fig. 4–Fig. 8 | HVDC 直流故障双侧波形（Fig. 4–Fig. 5）；STATCOM 拓扑、三母线系统与故障对比波形（Fig. 6–Fig. 8） | 查看 HVDC 恢复波形及 Fig. 8 三曲线（5 µs SPS、40 µs SPS、40 µs TSB）差异 |
| [pdf:p5] | Sec. III-C、Sec. III-D；Fig. 9–Fig. 12 | 735 kV SVC 主电路与 TSC 误触发 MOV 波形（Fig. 9–Fig. 10）；Kundur 拓扑与 8 周波故障波形（Fig. 11–Fig. 12） | 核实 SVC 14 µs 步长与 MOV 限压、查 Kundur 4 核划分与机电振荡波形 |
| [pdf:p6] | Sec. IV；Fig. 13–Fig. 15；Python 脚本片段 | TestDrive 五大特点、`Z Graph.vi`（Fig. 13）、信号分配主窗（Fig. 14）、`HVDC Control`（Fig. 15）与脚本示例 | 查看 LabVIEW 运行时界面交互布局、触发显示与原稿脚本语法 |
| [pdf:p7] | Sec. V、Conclusion、Table I、References [1]–[11] | XSG 无 HDL 编 FPGA（引述 [8]）、Table I 步长汇总、Xeon 与 Opteron 对比局限、InfiniPath 5 µs 结果与文献 | 核对 Table I（SVC 15 µs vs. p5 14 µs）、确认通信对比局限原话及追引 [5]–[11] |
