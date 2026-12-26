# System-Level, FPGA-Based, Real-Time Simulation of Ship Power Systems

**作者**：Matthew Milton, Andrea Benigni, Jason Bakos
**出处**：IEEE Transactions on Energy Conversion, Vol. 32, No. 2, pp. 737–747
**年份**：2017
**DOI**：10.1109/tec.2017.2692525
**Zotero key**：SIWDKVNI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：含 100–200 kHz 高频变流器（如 SiC）的舰船电力系统 HIL/PHIL 测试需 <100 ns 步长可扩展实时仿真，商用工具尚不系统支持 [pdf:p1–p2]。作者前作 [26] 提出基于延迟的线性多步复合法（LB-LMC）并于 DSP/CPU 达约 20 µs 步长；本文将其适配至 FPGA，消除 CPU 延迟并实现 50 ns 固定步长可扩展实时仿真 [pdf:p1–p2]。

**方法机制**：
- **LB-LMC 解耦**：源自伴随电阻法（RC），非线性元件建为受控电压源串定阻或受控电流源并定导，固定值并入常系数 $G$；线性网络隐式积分，非线性元件由上步解显式并行更新 [pdf:p2 Fig. 1, Eqs. (1)–(5)]。
- **数据流元件实体**：各非线性元件独立封装为非流水线数据流硬件，步首锁存上步电压与开关信号，单遍并行输出源贡献；开关采用类 [27] 开关函数法 [pdf:p3 Fig. 3] [pdf:p7]。
- **逆矩阵 SOP 与子系统分解**：以离线预求逆 $A=G^{-1}$ 替代 LU 前回代，将 $x(k+1)=Ab$ 展为常量乘积和（SOP），消除除法并全并行求解 [pdf:p2–p4 Fig. 2, Eqs. (6)–(7)]。多端元件解耦使 $G$ 呈块对角并自动拆为独立子系统，抑制 $O(n^2)$ 膨胀（12 节点例由 144 乘/132 加降至 36 乘/24 加）[pdf:p4 Fig. 4–5]。
- **双架构与定点化**：提供单遍组合逻辑 Dataflow 与分时复用子系统的流水线 Multi-Cycle 求解器（三态 FSM：Component Solving→System Solving→Wait）[pdf:p4–p6 Fig. 6–7]。全链路采用 72 位定点替代浮点压低延迟 [pdf:p6] [pdf:p8]。

**精确边界条件**：
- **已验证范围**：Virtex-7 VC707 上完成三套开环算例（5 节点三相 DC/AC、23 节点单母线、54 节点双母线）Dataflow 引擎实现并达 50 ns 实时步长；单/双母线上板示波器暂态演示；双母线独立求解器 Dataflow vs 2 周期 Multi-Cycle（等效 100 ns）对比 [pdf:p7–p10 Table III–IV, Fig. 13–15]。
- **显式前置条件**：$G,A$ 须常系数，改拓扑须离线重算并重建 SOP 硬件；须满足延迟下界 Eqs. (8)–(9)；定点位宽须权衡精度与稳定；显式稳定界沿用 [26]（开关频率主导）[pdf:p2–p4] [pdf:p6–p7]。
- **本文未涵盖或未报告**：无闭环控制或真实外部 HIL/PHIL 实测（全开环）[pdf:p8–p9]；未测 200 kHz，未公开双母线 DC/DC 拓扑/参数/开关频率及电缆 $RL_{CABLE}$、40 MW 负载阻值 [pdf:p7–p8]；未报芯片具体料号、BRAM、功耗、顶层外设资源及 Multi-Cycle 整引擎延迟/资源/误差/上板波形 [pdf:p8–p10]；未说明传统 RC 参考软件名与模拟输出 DAC 规格，无同平台他法对比 [pdf:p8–p9]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 元件显式离散 [pdf:p2 Eqs. (1)–(4)]：$I_i^n(k+1),V_j^n(k+1)=f(v(k),i(k),x^n(k),u^n(k),k)$。
- 逆矩阵 SOP [pdf:p2–p4 Eqs. (5)–(7)]：$Gx(k+1)=b$，$x(k+1)=Ab$（$A=G^{-1}$），$x_m=\sum_r A_{mr}b_r$；单 $n$ 节点块 Dataflow 需 $n^2$ 乘、$n(n-1)$ 加 [pdf:p6]。
- DC/AC 内部方程 [pdf:p3 Fig. 3]：$v_{c1}(k+1)=\frac{\Delta t}{C}(i_p-a_{c1}-b_{c1}-c_{c1})+v_{c1}(k)$（$v_{c2}$ 对称，$i_p=G_{cap}(X_{DC1}-v_{c1}(k))$）；$i_{l1}(k+1)=i_{l1}(k)+\frac{\Delta t}{L}(a-X_{ACout1}(k)-Ri_{l1}(k))$；输出 $b_{DC1,2}=v_{c1,2}(k+1)G_{cap}$，$b_{ACout1\text{–}3}=i_{l1\text{–}3}(k+1)$。
- 步长与误差 [pdf:p7 Eqs. (8)–(9)] [pdf:p8 Eq. (10)]：Dataflow 须 $\Delta t>t_{solver}+t_{comp\_delay}$，Multi-Cycle 须 $\Delta t>n_{sol\_cycles}t_{clk}+t_{comp\_delay}$；50 ms 误差 $\text{error}\%=\|\hat{x}-x\|_2/\|x\|_2\times 100\%$。

**实验配置**：Vivado HLS 2015.4（C++ 引擎）+ Vivado（VHDL 顶层），Virtex-7 VC707；200 MHz 主时钟分频为 50 ns 引擎时钟；`ap_fixed` 72 位定点（43 位小数）[pdf:p8 Fig. 11]。50 ms RTL 仿真对比 50 ns C++ 双精度 LB-LMC 与 500 ps 传统 RC（EMTP）[pdf:p8]。DC/AC 参数（Table I 无单位）：$V_{DC}=12000$（12 kV 输入，Fig. 8 为双分压源/电容）、$C_{DC\_Bus}=0.001$、$L_{Filter}=0.0001$、$C_{Filter}=1.0\text{e-}6$、$R_{Load}=7.0$，开关频率 100 kHz [pdf:p7 Fig. 8, Table I]。

**表 A：三模型规模、误差与 50 ns Dataflow 引擎结果**（不含外设；括号为 VC707 占比）[pdf:p7–p9 Table II–III]

| 模型 | 规模与子系统块 | vs C++ (%) | vs RC (%) | 步长/延迟 (ns) | DSP | LUT | FF |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3-Ph Inverter | 1×DC/AC；5 节点 (5×1) | 85.97e-06 | 1.0034 | 50.0 / 42.8 | 170 (6.1%) | 3943 (1.3%) | 893 (0.1%) |
| Single-Bus | 3×DC/AC，40 MW；23 节点 (2×7+9×1) | 0.0087 | 0.6545 | 50.0 / 48.3 | 712 (25%) | 32558 (11%) | 3637 (0.6%) |
| Dual-Bus | 6×DC/AC+2×DC/DC，40 MW；54 节点 (2×16+22×1) | 0.0141 | 0.5221 | 50.0 / 48.7 | 1884 (67%) | 87525 (29%) | 8932 (1.5%) |

**表 B：双母线独立系统求解器对比**（50 ns 时钟；Multi-Cycle 2 周期复用 16 节点块、1 节点块并行，等效步长 100 ns）[pdf:p9–p10 Table IV]

| 架构 | Cycles | DSP | LUT | FF |
| --- | --- | --- | --- | --- |
| Dataflow | 0 | 724 (26%) | 54172 (18%) | 0 (0%) |
| Multi-Cycle | 2 | 466 (17%) | 36349 (12%) | 3830 (0.6%) |

**原稿口径微差**：Table II 定点最大误差 0.0141%，正文称“around 0.1 percent and below” [pdf:p8]；Fig. 12 图题印“three phase inverter”，正文称实取单母线第 2 台变流器母线与 A 相电压 [pdf:p8]；Fig. 5 两直流源均标 $V_{DC1}$、三电流源均标 $I_{L1}$，Sec. VIII-A 末句引 Fig. 5 印“AC/DC converter” [pdf:p4] [pdf:p7]；Table IV 正文称 DSP/LUT 降约 33–36%（按表值算 DSP 降 35.6%、LUT 降 32.9%）[pdf:p9–p10]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页码 | 章节与资产 | 内容摘要 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 元数据、Abstract、Sec. I | 题名、作者、ONR 基金号、DOI、摘要与 HIL/PHIL 综述 | 核对元数据与背景 |
| [pdf:p2] | Sec. I–II、Fig. 1、Eqs. (1)–(5) | LB-LMC 源等效图与显式/隐式混合求解方程 | 核查解耦机理 |
| [pdf:p3] | Fig. 2–3、Sec. III、Eq. (6) | LU 流程图、DC/AC 元件完整离散方程框图与逆矩阵式 | 必看高清：Fig. 3 |
| [pdf:p4] | Fig. 4–5、Eq. (7)、Sec. IV | 12 节点块分解乘加账、SOP 展开与 DC/AC 等效图 | 核对分解算术节省 |
| [pdf:p5] | Sec. IV–V、Fig. 6–7 | Multi-Cycle 机制、引擎互连框图与三态 FSM | 核查引擎与 FSM |
| [pdf:p6] | Sec. VI–VII-C | FPGA 并行、定点 vs 浮点权衡与 $O(n^2)$ 复杂度 | 核查定点与扩展性 |
| [pdf:p7] | Sec. VII-D–VIII、Eqs. (8)–(9)、Fig. 8–9、Table I | 步长约束、DC/AC 拓扑、无单位参数表与单母线拓扑 | 核对拓扑与参数 |
| [pdf:p8] | Fig. 10–12、Sec. IX-A–B、Table II、Eq. (10) | 双母线拓扑、VC707 顶层图、配置、误差表与波形 | 核对双母线与误差 |
| [pdf:p9] | Table III、Sec. IX-C–F、Fig. 13–15 | 50 ns 延迟资源主表、单/双母线上板暂态与振铃波形 | 必看高清：主表与波形 |
| [pdf:p10] | Table IV、Sec. IX-F–X、Refs | 独立求解器对比表、结论与 27 篇文献 | 核对多周期面积权衡 |
| [pdf:p11] | 作者简介 | 三位作者履历与照片 | 核对作者背景 |
