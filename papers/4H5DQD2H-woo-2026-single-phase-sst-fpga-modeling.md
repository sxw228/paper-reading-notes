# System-Level Modeling of Single-Phase Solid-State Transformers for High-Speed, Resource-Efficient FPGA-Based Real-Time Simulation

**作者**：Deokyong Woo, Sungmin Kim
**出处**：The 2026 International Power Electronics Conference (IPEC-Nagasaki 2026 -ECCE Asia-)
**年份**：2026
**DOI**：10.23919/IPEC-Nagasaki2026-EC64663.2026.11597574
**Zotero key**：4H5DQD2H
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多变换器串并联固态变压器（SST）若采用器件级实时仿真，计算开销大且需高端 FPGA；若将多级全桥（FB）作为单一整体电路求解，则开关模式组合数与单条路径上的积分器数量随模块数剧增，限制步长并推高资源占用 [pdf:p1–p3 Sec. I, Sec. III-A]。针对控制器硬件在环（C-HIL）测试，论文提出面向双向单相两级式 SST（AFE + DAB）的高速、低资源系统级行为模式（behavior-mode）FB 建模与分网扩展方法，以在低成本 FPGA 上实现纳秒级步长实时仿真 [pdf:p1–p2 Abstract, Sec. I]。

### 方法机制
1. **FB 双行为模式抽象**：开关视为准理想开关，仅保留电感与电容电磁动态，将 FB 归类为电压模式（受控电压源决定的电感电流 $i_L$）与电流模式（受控电流源决定的电容电压 $v_C$）两类框图 [pdf:p2 Sec. II, Fig. 2–3]。每类路径仅需 1 个积分器，经查找表按开关状态映射模式常数 $M \in \{-1, 0, 1\}$ [pdf:p2–p3 Sec. II, Table I]。
2. **两级 SST 电路分网**：将单单元 SST 解耦为三个独立 FB 子模块——AFE 为 1 个电流模式 FB，DAB 拆为经变比 $N = n_1:n_2$ 耦合的原边电压模式 FB 与副边电流模式 FB [pdf:p3–p4 Sec. III-A–C, Fig. 4]。子模块间仅交换电压电流状态，便于 FPGA 并行流水线化，使整机计算时间接近单个 FB [pdf:p3 Sec. III-A]。
3. **多单元串并联扩展**：AFE 输入串联时叠加各极点电压 $v_{p,\mathrm{AFE}}$ 求解网侧电流 [pdf:p3 Sec. III-B, Fig. 5]；DAB 输出串联时叠加各直流母线电压 $v_{C,\mathrm{DAB}}$ [pdf:p4 Sec. III-C, Fig. 6(a)]；DAB 输出并联时将各输出电流 $i_{\mathrm{out},\mathrm{DAB}}$ 汇流至公共输出电容 [pdf:p4 Sec. III-C, Fig. 6(b)]。
4. **FPGA 定点化与 IP 生成**：在 Simulink 中定点化（分配 18 位小数位），经 Simulink IP core generation tool 生成 Vivado IP 核，并对各子系统启用输出流水线 [pdf:p6 Sec. V-A, Fig. 17]。

### 精确边界条件
- **已验证范围**：
  - 离线仿真（MATLAB Simulink 2025a，40 ns 步长，一阶隐式欧拉法）：① 单 AFE、单 DAB 的 FPGA 模型与 Simulink 电气模型闭环对比 [pdf:p4–p5 Sec. IV-A, Fig. 7, Fig. 9]；② 单单元 SST（1×AFE + 1×DAB）在 0.01 s 启 AFE、0.1 s 启 DAB、0.2 s 投额定负载的闭环运行 [pdf:p5 Sec. IV-B, Fig. 10–11]；③ 3 单元 ISOS SST 在 0.2 s 投额定负载的闭环暂态 [pdf:p5–p6 Sec. IV-B, Fig. 12–14]。
  - FPGA 实测（Xilinx Zynq-7000 XC7Z020 ZedBoard）：仅部署并实测**单台 DAB**（启动、额定稳态、额定负载投切及单移相门极/电感电流波形）[pdf:p5–p8 Sec. V, Fig. 15–20, Table III]。
- **显式前置条件**：
  - 开关为准理想开关，不模拟器件级开关瞬态 [pdf:p2 Sec. I]。
  - **未计入二极管导通模式**（如初始预充电），留待后续扩展 $M$ 解决 [pdf:p3 Sec. II-B]。
  - 硬件实验以恒定 $1000\,\mathrm{V_{dc}}$ 电源替代 AFE，且 DAB 控制器与模型同置于 FPGA PL 端（非外部独立物理控制器）[pdf:p6–p7 Sec. V-A–B, Fig. 16]。
  - 经 PL 端 12 位 SPI 驱动 DAC8420 转模拟量输出，受器件限制 SPI 周期为 $5\,\mu\mathrm{s}$ [pdf:p6 Sec. V-A, Fig. 16]。
- **本文未涵盖或未报告**：
  - 未在 FPGA 上实现并实测 AFE、单单元完整 SST 或多单元 ISOS/ISOP SST（留待未来工作）[pdf:p5 Sec. V]。
  - 未在离线仿真或实验中验证 DAB 输出并联（如 ISOP）工况 [pdf:p4–p5 Sec. III-C, Sec. IV-B]。
  - 未报告离线对比或硬件实测的定量误差指标（如 RMSE/最大相对误差），仅作波形定性一致陈述 [pdf:p5 Sec. IV-A] [pdf:p7 Sec. V-B]。
  - 未报告 BRAM 占用、总定点字长文字说明（仅 Fig. 17 端口可见 28 位总线）、控制器单独资源、同算例既有文献定量对比及多级联 SST 跨子系统流水线对精度的影响 [pdf:p6–p7 Sec. V-A, Fig. 17, Table III]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与模式映射
- **电压模式 FB**（输入状态 $v_{in1}, v_{in2}$，输出状态 $i_L, i_{in}$）[pdf:p2 Sec. II-A, Fig. 2(a), Fig. 3(a)]：
  $$i_L(t) = \frac{1}{L}\int_0^{T_c} \bigl(M \cdot v_{in1}(t) - v_{in2}(t)\bigr)\,dt, \quad i_{in}(t) = M \cdot i_L(t) \qquad \text{[pdf:p2 Eq. (1)–(2)]}$$
- **电流模式 FB**（输入状态 $i_{in1}, i_{in2}$，输出状态 $v_C, v_p$）[pdf:p2 Sec. II-B, Fig. 2(b), Fig. 3(b)]：
  $$v_C(t) = \frac{1}{C}\int_0^{T_c} \bigl(M \cdot i_{in1}(t) - i_{in2}(t)\bigr)\,dt, \quad v_p(t) = M \cdot v_C(t) \qquad \text{[pdf:p2 Eq. (3)–(4)]}$$
  注：原文 Eq. (1) 与 Eq. (3) 被积函数印刷时未加外层括号，积分上限写作 $T_c$；原文 Sec. II-B 正文将 $i_{\mathrm{out}}$ 取值误印为 $+i_{\mathrm{out}}, -i_{\mathrm{out}}, 0$，依 Fig. 3(b) 与 Eq. (3) 实为 $M \cdot i_{in1}$ [pdf:p2 Sec. II-B, Fig. 3(b)]。
- **开关状态与模式常数 $M$ 映射表**（Table I）[pdf:p3 Table I]：

| 开关输入 $(S_1, S_2, S_3, S_4)$ | $(1, 0, 1, 0)$ | $(1, 0, 0, 1)$ | $(0, 1, 0, 1)$ | $(0, 1, 1, 0)$ |
|---|---|---|---|---|
| 模式常数 $M$ | $0$ | $1$ | $0$ | $-1$ |

### 实验与仿真配置
- **离线仿真平台与求解器**：MATLAB Simulink 2025a；一阶隐式欧拉法（first-order implicit Euler），步长 $40\,\mathrm{ns}$；AFE 采用 SOGI-PLL + 直流母线电压外环 + 比例谐振（PR）电流内环 + PWM；DAB 采用直流母线电压闭环 + 单移相（SPS）调制（控制器具体参数原文未报告）[pdf:p4–p5 Sec. IV, Fig. 8]。
- **硬件实时仿真平台**：Xilinx Zynq-7000 AP SoC（`XC7Z020 ZedBoard`）；Vivado IP 核由 Simulink 自动生成，定点小数位 18 位，子系统启用输出流水线；PS 提供 $25\,\mathrm{MHz}$ Fabric Clock 驱动 DAB 模型与控制器、$10\,\mathrm{MHz}$ Fabric Clock 驱动两路 12 位 SPI（周期 $5\,\mu\mathrm{s}$），经 DAC8420 送 Teledyne LeCroy 示波器采集 [pdf:p6–p7 Sec. V-A, Fig. 15–17]。

### 核心量化表

**表 A：单相双向 SST 电路与测试规格（摘自 Table II 与 Fig. 12）**[pdf:p4 Table II] [pdf:p5 Fig. 12]

| 所属单元 | 参数名称 | 1 单元（1 Cell） | 3 单元 ISOS（3 Cell） |
|---|---|---|---|
| 交流电网 | 电网电压 $V_g$（原文印作 Gird Voltage） | $600\,\mathrm{V_{rms}}$ | $1800\,\mathrm{V_{rms}}$ |
| AFE 变换器 | 开关频率 $f_{sw,\mathrm{AFE}}$ / 滤波电感 $L_g$ | $2\,\mathrm{kHz}$ / $5\,\mathrm{mH}$ | $2\,\mathrm{kHz}$ / $5\,\mathrm{mH}$ |
| AFE 变换器 | 直流电容 $C_{\mathrm{AFE}}$ / 母线电压 $V_{C,\mathrm{AFE}}$ | $2.2\,\mathrm{mF}$ / $1000\,\mathrm{V_{dc}}$ | $2.2\,\mathrm{mF}$ / $1000\,\mathrm{V_{dc}}$（单单元） |
| DAB 变换器 | 开关频率 $f_{sw,\mathrm{DAB}}$ / 变压器变比 $N$ | $5\,\mathrm{kHz}$ / $1$ | $5\,\mathrm{kHz}$ / $1$ |
| DAB 变换器 | 串联电感 $L_{\mathrm{DAB}}$ / 输出电容 $C_{\mathrm{DAB}}$ | $200\,\mu\mathrm{H}$ / $320\,\mu\mathrm{F}$ | $200\,\mu\mathrm{H}$ / $320\,\mu\mathrm{F}$ |
| DAB 变换器 | 直流母线电压 $V_{C,\mathrm{DAB}}$ | $1000\,\mathrm{V_{dc}}$ | $1000\,\mathrm{V_{dc}}$（总输出 $3000\,\mathrm{V_{dc}}$） |
| 负载 | 负载电阻 $R_{\mathrm{Load}}$ | $10\,\Omega$ | $33.3\,\Omega$（Fig. 12 标注 $300\,\mathrm{kW}$） |

**表 B：XC7Z020 ZedBoard 上单台 DAB 变换器资源占用与时序结果（摘自 Table III 与 Sec. V-A / VI）**[pdf:p7 Sec. V-A, Table III] [pdf:p8 Sec. VI]

| 指标项 | 实测消耗 / 数值 | 器件总量 / 口径说明 | 占比 / 备注 |
|---|---|---|---|
| Slice LUTs | 959 | 53,200 | 1.803% |
| Slice Registers | 451 | 106,400 | 0.424% |
| DSPs | 6 | 220 | 2.727% |
| BRAM | 原文未报告 | Table III 未单列 | — |
| 积分器最大数据路径延迟 | $30.93\,\mathrm{ns}$ | Sec. V-A 精确值；Sec. VI 概括为约 $30\,\mathrm{ns}$ | 对应 $25\,\mathrm{MHz}$ 时钟（$40\,\mathrm{ns}$ 步长） |
| DAC/SPI 输出刷新周期 | $5\,\mu\mathrm{s}$ | 受 DAC8420 限制，12 位 SPI，10 MHz 时钟 | 仅用于示波器观测 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产编号 | 展示内容摘要 | 建议直看源页场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I; Fig. 1 | 题名、作者、IPEC-Nagasaki 2026 出处、资助与实时仿真时序图（Slack Time/Overrun） | 核对论文身份与实时仿真超时定义 |
| [pdf:p2] | Sec. I 续, Sec. II-A–B; Eq. (1)–(4), Fig. 2–3 | 器件级与系统级定位；电压/电流模式 FB 电路图（Fig. 2）、单积分器框图（Fig. 3）及方程 | 核对双模式端口定义与 Eq. (1)/(3) 原始记法 |
| [pdf:p3] | Sec. II-B 续, Sec. III-A–C; Table I, Fig. 4–5 | 开关-$M$ 真值表（Table I）；单相 SST 主电路与解耦模型（Fig. 4）；串联 AFE 分网（Fig. 5，正文误引 Fig. 5(a)） | 核对二极管模式缺失声明与 AFE/DAB 解耦画法 |
| [pdf:p4] | Sec. III-C 续, Sec. IV–IV-A; Table II, Fig. 6–8 | DAB 串/并联分网（Fig. 6）；SST 参数表（Table II）；离线对比搭接（Fig. 7）与控制框图（Fig. 8） | 核对 1/3 Cell 参数原值、40 ns 步长与控制结构 |
| [pdf:p5] | Sec. IV-A 续, Sec. IV-B, Sec. V 引言; Fig. 9–12 | AFE/DAB 离线对比波形（Fig. 9）；单单元 SST 框图与波形（Fig. 10–11）；3 单元 ISOS 拓扑（Fig. 12） | 核对离线波形吻合细节与 3 单元 $3000\,\mathrm{V_{dc}}/33.3\,\Omega\,(300\,\mathrm{kW})$ 标注 |
| [pdf:p6] | Sec. V-A; Fig. 13–16 | 3 单元 ISOS 框图与暂态波形（Fig. 13–14）；ZedBoard 台架照（Fig. 15）与时钟/SPI 架构（Fig. 16） | 核对 3 单元波形、25/10 MHz 时钟与 SPI-DAC 链路 |
| [pdf:p7] | Sec. V-A 续, Sec. V-B; Table III, Fig. 17–19 | Vivado IP 核图（Fig. 17）；XC7Z020 资源表（Table III）；DAB 启动与负载投切实拍波形（Fig. 18–19） | 核对 Vivado 端口位宽、30.93 ns 延迟、资源与实测波形 |
| [pdf:p8] | Sec. VI, References; Fig. 20 | DAB 稳态门极与电感电流实拍波形（Fig. 20）；结论（约 30 ns 延迟）与 10 篇参考文献 | 核对 SPS 稳态实测波形及参考文献 |
