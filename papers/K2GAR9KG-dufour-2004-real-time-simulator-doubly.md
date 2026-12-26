# A Real-Time Simulator for Doubly Fed Induction Generator based Wind Turbine Applications

**作者**：Christian Dufour, Jean Bélanger
**出处**：2004 35th Annual IEEE Power Electronics Specialists Conference (PESC), Aachen, Germany, pp. 3597–3603
**年份**：2004
**DOI**：10.1109/pesc.2004.1355112
**Zotero key**：K2GAR9KG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向兆瓦级及中大功率双馈感应发电机（DFIM/DFIG）风电机组的控制器快速原型开发与硬件在环（HIL）测试，PC 架构实时仿真器受限于 I/O 访问与处理器间通信延迟（原文指出 PCI/原文误印作 CPI 总线频率未随处理器同步提升），典型实时步长仅在 10–50 μs 量级 [pdf:p1] [pdf:p3]。当逆变器工作在 kHz 级 PWM 开关频率时，传统无补偿离散定步长仿真无法以亚微秒精度采样 IGBT 门极切换事件，导致电机磁链积分失真、电流畸变及直流母线电压出现虚假振荡 [pdf:p1] [pdf:p3] [pdf:p7]。

### 方法机制
1. **双模式事件插值与时间戳桥（Time Stamped Bridge, TSB）**：
   - **全数字实时仿真模式**：内部数字控制器与风电本体同在仿真器内运行，采用 RT-Events 工具箱在定步长内传播正弦—三角载波比较等过零时间信息，并由 Time Stamped Bridge 据此生成时间补偿后的逆变器输出电压 [pdf:p3 Fig. 5]。
   - **外部控制器 HIL 模式**：外部真实控制器经光纤与光耦接入高频 FPGA 计数卡，计数卡以 100 MHz 时钟（10 ns 分辨率）在每个仿真步长内计数（例如 50 μs 步长对应最大计数 5000）；门极跳变时锁存计数值并换算为归一化时间戳比例（如 3125/5000 = 0.625）送入 Pentium 侧的 Time Stamped Bridge 完成步内插值补偿 [pdf:p3–p4 Fig. 6]。
2. **双 CPU + FPGA 实时平台架构**：在 RT-LAB 平台上使用双 2.4 GHz Pentium Xeon 主机与 Windows XP 控制台（经 10/100 Mbps 以太网互联）[pdf:p4 Fig. 7]。CPU1 与 CPU2 通过共享内存交互：全数字模式下分别求解内部数字控制器与 DFIM 电力网络方程；HIL 模式下，负责主电路方程的 CPU 同时控制基于 Xilinx Virtex-II Pro（原文拼作 VITEX II Pro）的 Opal FPGA 板卡，以 10 ns 分辨率采集外部 PWM 门极信号并生成电压/电流模拟量（经 D/A）及增量式编码器信号 [pdf:p4 Fig. 7]。
3. **DFIM 本体与背靠背矢量控制建模**：电网、变压器与 7.5 kW 双馈感应电机采用 SimPowerSystems 建模，两台背靠背 PWM 逆变器采用 Time Stamped Bridges 建模 [pdf:p2 Fig. 2] [pdf:p4–p5]。电机采用静止坐标系 Park 模型与前向欧拉（Forward Euler）离散化；针对 SimPowerSystems 默认 Y 接且定转子变比为 1 的假设，在转子端对电压与电流做变比缩放，并改写模块以支持锁定转速（禁用机械方程）[pdf:p5]。控制系统沿用 Pena 等人的双矢量控制结构，分为电网侧直流母线电压控制与转子侧定子磁链定向有功/无功解耦控制 [pdf:p5–p6]。

### 精确边界条件
- **已验证范围**：
  - 简单斩波电路算例：100 V 电源、1 mH/0.1 Ω 负载、10 kHz 斩波频率、10 μs 步长下，对比无补偿离散 SimPowerSystems 与 RT-Events/TSB 占空比—负载电流曲线 [pdf:p3 Fig. 3–4]。
  - 7.5 kW（7.5 kVA）DFIM 全数字闭环实时仿真（使用内部数字控制器、无外部 HIL I/O）：在 2 kHz PWM 载波、50 μs 仿真步长下，完成 2 s 内由超同步到亚同步（转差率 -0.25 至 +0.25）过同步速测试 [pdf:p6–p7 Fig. 11–12]，以及额定有功下 1.9 s 时关闭时间戳功能的直流母线电压对比测试 [pdf:p7 Fig. 13]。
  - 实时算力基准：在 RT-LAB QNX（双 CPU 2.4 GHz Pentium 4 Xeon、无 I/O）上测得最小实时步长 20 μs [pdf:p7 Table 1]。
- **显式前置条件**：
  - DFIM 电机参数、网格与控制器框架基于 Pena [1]，仅调整补偿器增益、将 PWM 载波统一为 2 kHz，且移除 Pena 原系统中的转子侧串联电感 [pdf:p4–p5]。
  - 直流母线功率平衡推导忽略谐波，假设电源电压幅值恒定且 $d$ 轴对齐电网电压使 $v_q = 0$ [pdf:p5]；转子侧控制方程基于定子磁链恒定假设 [pdf:p6]。
- **本文未涵盖或未报告**：
  - 全文实验与 Table 1 算力测试均在全数字内部控制器模式下完成，未报告连接真实外部风电控制器时的 HIL 实测波形、I/O 接入后步长开销及 FPGA 逻辑资源占用 [pdf:p6–p7]。
  - 摘要与引言提及 ARTEMIS 工具箱，但正文中 DFIM 算例未具体说明 ARTEMIS 的建模细节或参数 [pdf:p1] [pdf:p4–p5]。
  - 原文未给出 7.5 kW DFIM 的具体电阻、电感与极对数数值表（仅注明沿用 Pena [1]），亦未报告与离线精细参考波形的定量误差百分比 [pdf:p4–p7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **双馈电机转差功率分配** [pdf:p2 Eq. (1)–(2)]：
   $$P_R = \text{slip} \cdot P_S, \qquad P_{\text{mech}} = (1 - \text{slip}) \cdot P_S$$
2. **直流母线网侧变换器 $dq$ 动态与功率平衡** [pdf:p5 Eq. (4)–(8)]：
   $$V_{dq} = R i_{dq} + L \frac{d i_{dq}}{dt} + L \begin{bmatrix} 0 & -\omega_e \\ \omega_e & 0 \end{bmatrix} i_{dq} + V_{dql}$$
   $$P = 3(v_d i_d + v_q i_q), \quad Q = 3(v_d i_q + v_q i_d), \quad \theta_e = \int \omega_e dt = \tan^{-1}\!\left(\frac{v_\beta}{v_\alpha}\right), \quad E i_{os} = 3 v_d i_d$$
   （注：原文 Eq. (6) 中无功公式字面写为 $Q = 3(v_d i_q + v_q i_d)$ [pdf:p5]。）
3. **定子磁链定向转子侧控制方程** [pdf:p6 Eq. (10)–(13)]：
   $$v_{dr} = R_r i_{dr} + \sigma L_r \frac{d i_{dr}}{dt} - \omega_{\text{slip}} \sigma L_r i_{qr}, \qquad v_{qr} = R_r i_{qr} + \sigma L_r \frac{d i_{qr}}{dt} + \omega_{\text{slip}}\!\left(\frac{L_m}{L_s}\lambda_{ds} + \sigma L_r i_{dr}\right)$$
   $$T_e = -1.5 P \frac{L_m}{L_s}\lambda_{ds} i_{qr}, \qquad \omega_{\text{slip}} = \omega_e - \omega_r, \qquad \sigma = 1 - \frac{L_m^2}{L_s L_r}$$
4. **离散电流 PI 控制器** [pdf:p6 Eq. (9) Eq. (14)]：
   - 直流母线侧电流 PI（采样周期 500 μs）：$G(z) = 47(z - 0.96)/(z - 1)$
   - 转子侧电流 PI（采样周期 500 μs）：$G(z) = 20(z - 0.985)/(z - 1)$

### 实验配置与参数口径
- **软件工具链**：RT-LAB 6.2、RT-Events v2.0、SimPowerSystems Blockset v2.3（Simulink）与 Real-Time Workshop [pdf:p1] [pdf:p7 Refs. 3–5]。
- **硬件目标机**：双 CPU 2.4 GHz Pentium 4 Xeon PC + Windows XP 控制台；第 IV 节硬件框图介绍 RT-Linux（图注 RT-LAB RLX）与 Opal FPGA 板卡（Xilinx Virtex-II Pro、100 MHz / 10 ns 计数与 D/A），而第 VIII 节实测算力表运行在 RT-LAB QNX 操作系统上且未启用外部 I/O [pdf:p4 Fig. 7] [pdf:p7 Table 1]。
- **电气与控制参数**：7.5 kW（7.5 kVA）DFIM；网侧变压器短路阻抗标注 $X = 20\%$，直流母线侧馈电变压器变比 1:4（原文称变比 4）[pdf:p2 Fig. 2] [pdf:p4] [pdf:p6]；直流母线电压整定目标 550 V，外环 Laplace 建模 PI 增益 $K_p = 3, K_i = 1$（采样周期 50 μs）[pdf:p6]；定子有功/无功外环 Laplace 建模 PI 增益 $K_p = 15, K_i = 100$（采样周期 50 μs）[pdf:p6]；全部 DFIM 测试中 PWM 载波频率 2 kHz、仿真步长 50 μs（采样频率 20 kHz 为载波频率 10 倍）[pdf:p5] [pdf:p7]。
- **原稿口径微差注记**：Test 2 正文描述为“恒定有功（1 pu）与无功，转子侧逆变器载波 2 kHz”，而 Fig. 13 图内标注为 $P = -1.0\text{ pu}$、$Q = 0.1\text{ pu}$（$S = 7.5\text{ kVA}$）、`DC-link PWM carrier: 2 kHz`；此外正文称直流母线调节至 550 V，而 Fig. 13 中开启时间戳时的稳态直流母线电压曲线位于约 551.6 V 附近，1.9 s 关闭时间戳后在约 548.5–554.5 V 间大幅抖动 [pdf:p6] [pdf:p7 Fig. 13]。

### 核心量化表（汇总源文 Table 1 与各测试工况）

| 项目 / 测试场景 | 关键配置与条件 | 源文报告数值 / 观测现象 | 证据定位 |
|---|---|---|---|
| 最小实时步长（Table 1） | 双 CPU 2.4 GHz Pentium 4 Xeon，RT-LAB QNX，无外部 I/O | 20 μs | [pdf:p7 Table 1] |
| 本体计算耗时（Table 1） | DFIM、电网、背靠背逆变器（单 CPU） | 14 μs | [pdf:p7 Table 1] |
| 控制器计算耗时（Table 1） | 内部双矢量数字控制器（另一 CPU） | 11 μs | [pdf:p7 Table 1] |
| 简单斩波器精度对比 | 100 V / 1 mH / 0.1 Ω，10 kHz 斩波，10 μs 步长 | 无补偿 SPS 呈明显阶梯失真；TSB 与占空比呈线性关系 | [pdf:p3 Fig. 3–4] |
| Test 1：过同步速运行 | $P = -0.4\text{ pu}, Q = 0.1\text{ pu}$，2 kHz 载波，50 μs 步长，2 s 扫转差 -0.25 至 +0.25 | TSB 转子电流与定子功率平滑；无补偿 SPS 出现显著纹波与毛刺 | [pdf:p6–p7 Fig. 11–12] |
| Test 2：直流母线电压控制 | $P = -1.0\text{ pu}, Q = 0.1\text{ pu}$，2 kHz 载波，50 μs 步长，1.9 s 关闭时间戳 | 开启时间戳电压平稳；关闭后立刻出现剧烈数值振荡（虚假失稳） | [pdf:p7 Fig. 13] |
| HIL 时间戳分辨率 | 100 MHz FPGA 计数卡（50 μs 步长最大计数 5000） | 10 ns 边沿采样与模拟/编码器生成分辨率 | [pdf:p3–p4 Fig. 6] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 物理页 | 印刷页码 | 页面资产与核心内容 | 建议直看原图场景 |
|---|---|---|---|
| [pdf:p1] | 3597 | 题名、作者与单位、摘要、关键词、Section I 引言（HIL 需求、10 μs 步长与亚微秒开关采样矛盾、全文结构） | 核对作者拼写（Jean Bélanger）、会议名称及原文“CPI bus”印误 |
| [pdf:p2] | 3598 | Section II 变速风电原理、Fig. 1（风速 5–12 m/s 涡轮功率曲线与最大捕获点）、Eq. (1)–(2)、Fig. 2（DFIM 背靠背风电主电路拓扑）、Section III 开头 | 查 Eq. (1)–(2)（文本层缺失）及 Fig. 2 变压器阻抗 $X=20\%$ 与 1:4 变比标注 |
| [pdf:p3] | 3599 | Section III-A/B（RT-Events 与时间戳数字 I/O）、Fig. 3（简单斩波电路）、Fig. 4（10 kHz 斩波占空比—负载电流对比曲线）、Fig. 5（Simulink/RT-Events/TSB 互联框图） | 直看 Fig. 4 阶梯失真对比曲线与 Fig. 3 斩波电路参数（文本层单位 μs 多处乱码为 ps） |
| [pdf:p4] | 3600 | Fig. 6（100 MHz FPGA 计数卡 10 ns 时间戳采样时序与 3125/5000=0.625 示意图）、Section IV（RT-LAB 硬件配置）、Fig. 7（RT-LAB RLX 双 Xeon + 共享内存 + Opal FPGA 架构图）、Section V 开头 | 直看 Fig. 6 时间戳映射流程与 Fig. 7 双 CPU/共享内存/FPGA 信号流向 |
| [pdf:p5] | 3601 | Section V-C（DFIM 静止坐标系 Park 模型与前向欧拉离散化）、Section VI-D（直流母线控制）、Eq. (3)–(8)、Fig. 8（直流母线及网侧馈电等效电路）、Fig. 9（CPU1 直流母线控制器与 CPU2 本体连接框图） | 核对 Eq. (4)–(8) 矩阵形式与 Fig. 8–9 完整控制框图（文本层公式与图内符号严重缺损） |
| [pdf:p6] | 3602 | Eq. (9)（直流侧电流 PI）、Section VI-E（转子侧定子磁链定向控制）、Fig. 10（转子 PWM 矢量控制框图）、Eq. (10)–(14)、Section VII-F（Test 1 过同步速）、Fig. 11（转子三相电流与 A 相 TSB/SPS 局部放大对比） | 核对 Eq. (10)–(14) 完整表达式、Fig. 10 解耦前馈项及 Fig. 11 局部放大纹波形态 |
| [pdf:p7] | 3603 | Fig. 12（扫转差过程定子有功/无功 TSB 与 SPS 对比）、Section VII-G（Test 2 直流母线控制）、Fig. 13（1.9 s 关闭时间戳前后直流母线电压对比）、Section VIII 与 Table 1（RT-LAB QNX 实时步长与耗时表）、参考文献 [1]–[7] | 核对 Fig. 12–13 波形细节与图内工况标注，以及 Table 1 精确数值（文本层 11 μs 错位且 μs 乱码） |
