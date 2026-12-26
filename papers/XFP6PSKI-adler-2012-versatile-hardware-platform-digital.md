# A New Versatile Hardware Platform for Digital Real-Time Simulation: Verification and Evaluation

**作者**：Felix Adler, Andrea Benigni, Hanno Stagge, Antonello Monti, Rik W. De Doncker
**出处**：2012 IEEE COMPEL（PDF 首页页脚版权行 978-1-4244-9373-9/12/$26.00 ©2012 IEEE，页眉未印会议全称）
**年份**：2012
**DOI**：10.1109/compel.2012.6251742
**Zotero key**：XFP6PSKI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题
电力电子系统复杂度与开关频率提升，要求硬件在环（HIL）数字实时仿真平台兼顾低通信延迟与小仿真步长，以准确刻画开关不连续事件 [pdf:p1 Sec. I]。现有 PC 集群受互连延迟制约步长停留在数十微秒，专用 DSP 集群（如 RTDS）难破微秒壁垒且成本高，纯 FPGA 虽低于 1 µs 但缺乏通用编译环境，PC PCI 插卡式混合方案则受总线互连延迟限制 [pdf:p1–p2 Sec. I]。本文提出一种模块化、可扩展、低成本的 DSP+FPGA 混合平台，并以开环 Buck 变换器实测对比验证 1 µs 步长实时仿真与步长内开关（ITS）处理算法性能 [pdf:p2 Sec. I] [pdf:p5 Sec. IV]。

### 1.2 方法与平台架构机制
- **模块化三板架构**：由处理器板、接口板和背板构成，接口通用可互换 [pdf:p3 Fig. 1] [pdf:p4 Sec. III]。处理器板以 600 MHz 浮点 DSP（TigerSHARC TS201）为主核，经总线与链路端口连接 Spartan-6 45T FPGA（承担通信或协处理），DSP 直连背板高速通道 [pdf:p4 Sec. III.A]；接口板由 Spartan-6 25 FPGA 本地管理多路同步 ADC/DAC 与数字 I/O 并可做预处理 [pdf:p4 Sec. III.B]；小型桌面背板可插 2 块处理器板与 2 块接口板，板间直连 DSP 主通道与 FPGA 链路，并由背板本地 FPGA 经 USB 联接宿主机 [pdf:p5 Sec. III.C]。
- **建模与数值积分**：论文综述了伴随电阻节点法与状态空间法的权衡，提及在研的“伴随电阻网络 + 显式状态方程非线性元件”混合自动代码生成工具，但明确声明**未用于**本文算例 [pdf:p2–p3 Sec. II.A]。本文 Buck 算例手工列写三模态分段状态方程并采用前向欧拉显式积分 [pdf:p6 Sec. IV.B–C]。注：原文 [pdf:p3 Sec. II.B] 存在笔误，将前向欧拉误写为“implicit integration methods like Forward Euler”。
- **步长内开关（ITS）算法**：均由接口板 FPGA 以 120 MHz 过采样外部开关信号得到步长内占空比 [pdf:p6 Sec. IV.C] [pdf:p8 Sec. IV.D.2]：
  1. **不连续追踪插值法（Discontinuity tracking）**：按占空比插值确定外部开关切换时刻并执行步长内子步积分；开关关断期间检测电感电流过零，再按过零插值执行中间步长，整步结束后经 DAC 输出 [pdf:p6 Sec. IV.C]。
  2. **平均化法（Averaging，源自 [15]）**：每步长均求解模态 I 与 II 并按外部开关占空比加权，**不计二极管过零**（无模态 III） [pdf:p8 Sec. IV.D.2]。

### 1.3 精确边界条件
- **已验证范围**：单处理器板（仅用单颗 TS201 DSP 运行仿真，**未启用 FPGA 协处理**）+ 单接口板桌面配置；开环 Buck 变换器（50 kHz 与 10 kHz、50% 占空比 PWM）；1 µs 固定步长下由 CCM 经负载跌落进入 DCM 的瞬态，并与硬件实测及离线仿真对比 [pdf:p5 Sec. IV.A] [pdf:p7 Sec. IV.D.1] [pdf:p8 Sec. IV.D.2]。
- **显式前置条件**：采用开环控制以排除闭环积分器校正对采样与算法误差的掩盖 [pdf:p5 Sec. IV.A]；FPGA 120 MHz 过采样外部开关信号 [pdf:p6 Sec. IV.C]；硬件对比中外部开关源与负载跌落触发无时钟同步 [pdf:p7 Sec. IV.D.1]。
- **本文未涵盖或未报告项**：10 处理器板集群交换背板与自动并行代码生成工具均在开发中未实测 [pdf:p2 Sec. II.A] [pdf:p5 Sec. III.C]；未测试多板并行通信延迟、闭环 HIL、复杂多变流器或 FPGA 协处理加速 [pdf:p5 Sec. IV.A] [pdf:p8 Sec. V]；硬件与算法精度对比均未给出 RMSE 或最大误差等量化指标，仅做波形叠加定性比对 [pdf:p6 Fig. 7] [pdf:p7 Fig. 8–9]；未报告成本、功耗、FPGA 资源占用率、端到端 I/O 延迟及离线仿真软件/步长设置；[pdf:p8 Sec. IV.D.2] 提出的“外部平均化 + 内部过零插值”混合算法仅作建议未实现。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与状态矩阵
以电感电流 $i$ 和电容电压 $v$ 构成状态向量 $x = (i \;\; v)^T$，Buck 变换器各模态统一写为状态方程 [pdf:p6 Eq. (3)]：
$$\dot{x} = A \cdot x + B$$
其中模态 I（开关导通、二极管关断）展开为 [pdf:p6 Eq. (1)–(2)]：
$$\frac{di}{dt} = \frac{1}{L}(-i \cdot R_s - v + V_{in} - V_s), \quad \frac{dv}{dt} = \frac{1}{C}\left(i - \frac{1}{R_l}v\right)$$
变量定义：$V_{in}$ 为输入电压，$R_s$ 为开关导通电阻，$V_s$ 为硬件变换器中与开关串联的内部二极管压降（未在 [pdf:p5 Fig. 2] 中绘出），$V_f$ 为续流二极管正向压降，$R_l \in \{R_{nom}, R_{ol}\}$ 为负载电阻 [pdf:p6 Sec. IV.B] [pdf:p6 Table III]。

| 开关模态 | 器件状态 | 矩阵 $A$ | 矩阵 $B$ | 来源 |
| :--- | :--- | :--- | :--- | :--- |
| 模态 I | 开关导通 | $\begin{pmatrix} -R_s/L & -1/L \\ 1/C & -1/(R_l C) \end{pmatrix}$ | $\begin{pmatrix} (V_{in}-V_s)/L \\ 0 \end{pmatrix}$ | [pdf:p6 Table III] |
| 模态 II | 开关关断、二极管导通 | $\begin{pmatrix} 0 & -1/L \\ 1/C & -1/(R_l C) \end{pmatrix}$ | $\begin{pmatrix} -V_f/L \\ 0 \end{pmatrix}$ | [pdf:p6 Table III] |
| 模态 III | 开关与二极管均关断 | $\begin{pmatrix} 0 & 0 \\ 0 & -1/(R_l C) \end{pmatrix}$ | $\begin{pmatrix} 0 \\ 0 \end{pmatrix}$ | [pdf:p6 Table III] |

### 2.2 硬件平台规格与口径注记
| 模块 | 核心硬件规格（原文数值） | 口径注记 | 来源 |
| :--- | :--- | :--- | :--- |
| 处理器板 | TigerSHARC TS201 DSP（600 MHz，每周期 ≤4 指令或 6 浮点运算，3.6 GFLOPS，24 Mibit 片内存储，64 位总线至 SDRAM/FPGA，2 链路端口至 FPGA）；Spartan-6 45T FPGA（>43,000 逻辑单元，含千兆收发器）；32 Mibyte SDRAM；8 Mibyte FLASH；扩展 I/O（8 路 I²C 连 DSP、8 路连 FPGA、4 路 LVDS、16 位总线、2 路千兆收发器） | DSP 主通道高达 3.2 Gbit/s（4 位串行）；FPGA 有 4 路 1 位串行链路 | [pdf:p3 Fig. 1b] [pdf:p4 Table I] |
| 接口板 | Spartan-6 25 FPGA（>24,000 逻辑单元）；8 Mibit FLASH；32 kibit EEPROM；16 路数字 I/O；8 路 14 位同步 ADC（≤50 MHz，9 级流水，±10 V）；8 路 14 位同步 DAC（≤2.5 MHz，±10 V） | 数字 I/O 电压正文 [pdf:p4 Sec. III.B] 写 `3.3 V to 24 V`，[pdf:p5 Table II] 写 `0 V - 24 V` | [pdf:p4 Sec. III.B] [pdf:p5 Table II] |
| 小型背板 | 可插 2 处理器板 + 2 接口板；板载 FPGA 提供 USB 宿主机连接 | [pdf:p3 Fig. 1a–b] 仅示 1 处理器板 + 1 接口板简化配置 | [pdf:p3 Fig. 1] [pdf:p5 Sec. III.C] |

### 2.3 实验参数、工况与核心量化结果
- **电路参数**（硬件与仿真共用）[pdf:p7 Table IV]：$V_{in}=51\text{ V}$，$V_f=1.5\text{ V}$，$V_s=0.45\text{ V}$，$R_s=0.18\;\Omega$，$R_{nom}=16.6\;\Omega$，$R_{ol}=3.32\;\Omega$，$C=110\;\mu\text{F}$，$L=27\;\mu\text{H}$（实验二 10 kHz 工况为保持相近 $di/dt$ 改用 $L=100\;\mu\text{H}$ [pdf:p8 Sec. IV.D.2]）。
- **实验一（硬件对比）**[pdf:p5 Sec. IV.A] [pdf:p7 Sec. IV.D.1]：单 TS201 DSP（无 FPGA 协处理）+ 单接口板，步长 1 µs，外部 50 kHz / 50% PWM，$R_{ol}\to R_{nom}$ 负载跌落由 CCM 进入 DCM。离线、硬件与实时仿真在 [pdf:p6 Fig. 7] 总体吻合；放大可见四类偏差来源：实测电流在 DCM 存在偏置、实时仿真电流受 DAC 输出级影响有振铃（需补偿网络）、外部开关源与负载触发不同步致纹波相位差、参数偏差与接口板输出偏置致上升电压略有差异 [pdf:p7 Sec. IV.D.1]。
- **实验二（ITS 算法对比）**[pdf:p7 Table V] [pdf:p8 Sec. IV.D.2]：1 µs 步长、FPGA 120 MHz 过采样，测 50 kHz（$27\;\mu\text{H}$）与 10 kHz（$100\;\mu\text{H}$）共 4 组仿真。CCM 段两算法几乎一致；DCM 段平均化法因漏检二极管过零，10 kHz 误差小而 50 kHz 误差大（未报数值误差）[pdf:p7 Fig. 8–9]。DSP 时钟周期对比如下：

| 指标（600 MHz DSP，1 µs 步长） | 不连续追踪插值法 | 平均化法 | 备注 | 来源 |
| :--- | :---: | :---: | :--- | :--- |
| 每步总周期（Total cycles per time-step） | 326 | 273 | 大头为 DSP 访问 FPGA 开销（可用 DMA 等片上并行削减） | [pdf:p7 Table V] [pdf:p8 Sec. IV.D.2] |
| 算法本体周期（Cycles spent in algorithm） | 111 | 66 | 差 45 周期；随系统规模增大平均化法预期加速更明显 | [pdf:p7 Table V] [pdf:p8 Sec. IV.D.2] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 主要章节与视觉资产 | 展示内容摘要 | 建议直看源页场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、作者、Abstract、Sec. I 前半 | 论文身份、2012 IEEE 版权行；步长内/步长间通信分类及 PC 集群延迟局限 | 核对作者机构、版权号与导论分类 |
| [pdf:p2] | Sec. I 后半、Sec. II.A 前半 | DSP/FPGA/混合平台对比；本文定位；节点法与状态空间法权衡及在研自动代码生成工具说明 | 核实“自动代码生成未用于本文实验” |
| [pdf:p3] | Fig. 1a–b、Sec. II.A 后半、Sec. II.B–C | 桌面实机照与三板内部互联框图；积分讨论（含 Forward Euler 笔误）与 MITS 算法综述 | **必看原图**：查清 DSP/FPGA/ADC/DAC/串行链路拓扑 |
| [pdf:p4] | Sec. II.C 后半、Sec. III.A–B、Table I | 文献 [15] 平均化原理；模块化理念；处理器板与接口板详述；Table I 处理器板参数 | 核对 TS201、Spartan-6 45T 及接口板 3.3–24 V 正文口径 |
| [pdf:p5] | Fig. 2–4、Table II、Sec. III.C、Sec. IV.A | Buck 拓扑、仿真与硬件台架照；Table II 接口板参数（0–24 V）；小型/大型背板架构；开环验证设计 | **必看原图**：确认 Buck 负载切换接线与 Table II 参数 |
| [pdf:p6] | Fig. 5–7、Eq. (1)–(3)、Table III、Sec. IV.B–C | 示波器实拍与三曲线叠加图（-0.2 至 0.8 ms）；三模态状态矩阵；120 MHz 过采样与插值流程 | **必看原图**：核对 Table III 完整矩阵与 Fig. 7 叠加细节 |
| [pdf:p7] | Fig. 8–9、Sec. IV.D.1、Table IV、Table V | 50 kHz 与 10 kHz 两算法波形对比；四类偏差归因；Table IV 电路参数；Table V DSP 周期数 | **必看原图**：核验 DCM 下 50/10 kHz 平均化法误差及两核心表 |
| [pdf:p8] | Sec. IV.D.2、Sec. V、References [1]–[15] | 平均化实现细节、10 kHz 换 100 µH 说明、混合过零改进建议、DSP-FPGA 访问开销分析与结论 | 核查平均化忽略二极管过零细节、开销归因与参考文献 |
