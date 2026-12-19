# Small Time-Step FPGA-Based Real-Time Simulation of Power Systems Including Multiple Converters

**作者**：Ramin Mirzahosseini, Reza Iravani
**出处**：IEEE Transactions on Power Delivery, Vol. 34, No. 6, pp. 2089–2099
**年份**：2019
**DOI**：10.1109/TPWRD.2019.2933610
**Zotero key**：5M9U5576
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 问题与方法
多变流器（PEC）电磁暂态实时仿真需亚微秒（<1 μs）步长 [pdf:p1 Sec. I]。ADC 模型引致人工损耗与虚假振荡；短线解耦引入寄生元件，不适于近距多 PEC；显式积分对刚性方程易失稳；二值电阻配隐式积分使导纳矩阵 Y 时变且需迭代判别开关状态 [pdf:p1–p2 Sec. I]。本文提出两项算法与固定硬件 FPGA 架构：
1. **重排改进节点分析（RMNA）**：预求逆 Y⁻¹ 避开 LU 串行回代与除法；将注入拆为独立源 b_s、支路历史电流 b_h、元件历史源 b_c 按依赖和耗时顺次拼接的 b_node，以 H_R=Y⁻¹K 驱动矩阵向量乘（MVM）流式累加，实现任务级并行且硬件与拓扑无关 [pdf:p3 Eq. (7)–(12)]。
2. **开关网络分割（SNP）三阶段**：纯开关网络划为子系统（PECSN），电容电感归外部常参数支路，采用二值电阻开关 [pdf:p4 Fig. 3]。(i) **Stage 1**：节点消去得时不变 Y_Neq、H_eq；假定独立源单步延迟（b_s^{n+1}=b_s^n），H_eqR 并入第 n 步 MVM 提前输出外部等效源 b_eq^{n+1} [pdf:p4–p5 Eq. (14)–(23)]。(ii) **Stage 2**：开关—二极管对按单开关处理，以门极 g^{n+1} 为初猜，经预存 H_SW(g^{n+1}) 求临时电流 i_SWt^{n+1} 一步判别自然换流状态 s^{n+1}，再查 H_C(s^{n+1}) 得端口激励 b_c^{n+1} [pdf:p5–p6 Eq. (24)–(31)]。(iii) **Stage 3**：b_c^{n+1} 回代全局 MVM [pdf:p4 Fig. 3]。
3. **多 PEC 推广与硬件**：假定各 PECSN 开关独立，仅借历史电流跨步交互；消去时其余 PECSN 置零源，多路 PEC 并行并各预存 2⁶ 组矩阵 [pdf:p6–p7 Sec. III-C, IV]。原型用 VC707（VC7VX485T），单精度浮点 Vivado HLS 核配 VHDL 外围，光纤连 RTDS 收发调制波与监测信号；换拓扑仅 MATLAB 重算矩阵经软核下载 [pdf:p6–p8 Fig. 8]。

### 边界、未报告项与原稿微差
- **前提与容量**：外部导纳须恒定（IM 用常参数 VBR 恒定 RL 接口）[pdf:p2 Sec. I] [pdf:p9 Sec. V-B]；独立源单步延迟 [pdf:p5 Sec. III-A]；多 PEC 间须隔离或以储能元件分隔，2L-VSC、NPC 单桥臂适用，MMC 子模块级联不可单拆 [pdf:p6 Sec. III-C]。原型支持 ≤6 PEC（单模块 ≤6 开关）、≤100 节点、n_b=112，步长 0.8 μs（175 MHz）[pdf:p7 Sec. IV] [pdf:p10 Sec. VI]；加 3 台 IM 后 2.55 μs [pdf:p9 Sec. V-B]。
- **未报告项**：R_on/R_off 阻值、积分格式（TR/BE）、ADC 参数、定量误差、System 2 参考软件名、加电机后 FPGA 资源与主频、示波器实拍 [pdf:p2 Sec. II-A] [pdf:p8–p10 Sec. V]。
- **原稿微差**：(1) p6 正文写历史电流模块存 c_v、c_i 且用“2 加法核+1 乘法核”，而 Eq. (4) 为 i_h^{n+1}=c_h i_h^n+c_v v^n，p6 Fig. 4 绘 2 乘法器与 2 减号 [pdf:p2 Eq. (4)] [pdf:p6 Fig. 4]；(2) p7 正文称 Fig. 5 第 1、3 块执行 Eq. (25)、(27)，图内实为 Eq. (30) 与 (25) [pdf:p5–p6 Eq. (25), (30)] [pdf:p7 Fig. 5]；(3) p7 记单 PEC 存 H_C 4×4 与 H_SW 6×6，而 Fig. 3(c) 为 6 开关 4 端口 [pdf:p4 Fig. 3] [pdf:p7 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与流水
- RMNA/Stage 1：`x_node^{n+1}=H_R b_node^{n+1}`（H_R=Y⁻¹K）[pdf:p3 Eq. (11)–(12)]；`[x_node^n; b_eq^{n+1}]=[H_R; H_eqR]b_node^n`，H_eqR=H_eq(C_h+C_v H_R) [pdf:p5 Eq. (22)–(23)]。
- Stage 2：`i_SWt^{n+1}=H_SW(g^{n+1})b_eq^{n+1}`，`s^{n+1}=(i_SWt^{n+1}<0)||g^{n+1}`，`b_c^{n+1}=H_C(s^{n+1})b_eq^{n+1}`，H_C=(Y_Conv−Y_Neq⁻¹)⁻¹，H_SW=M_SW H_C [pdf:p5–p6 Eq. (25)–(31)]。
- 流水条件：τ₁≤τ₄，τ₂≤l₁，τ₃≤l₁+l₂，l₁+l₂+l₃=n_b；实测 τ₁=47、τ₂=29、τ₃=87、τ₄=140 周期，l₁=30、l₂=58、l₃=24、n_b=112，175 MHz 下步长 0.8 μs [pdf:p7 Eq. (35), Fig. 7]。

### FPGA 资源（VC707/VC7VX485T，FP32，175 MHz）[pdf:p6–p7 Table I]
| 模块 | FF | LUT | DSP48E | BRAM | 要点 |
|-|--:|--:|--:|--:|-|
| 1- Ind. Source | 1,532 | 1,928 | 5 | 16 | 1200 点正弦 LUT，1 项/周期 |
| 2- His. Update | 2,021 | 1,568 | 6 | 6 | 系数存 BRAM，1 项/周期 |
| 3- 6 PEC | 11,484 | 10,980 | 30 | 36 | 6 路，单路 ≤6 开关，存 2⁶ 矩阵 |
| 4- MVM | 132,280 | 127,820 | 320 | 200 | 100 路 FPMACC（4 级加+乘），140 周期 |
| Total | 147,317 | 142,296 | 361 | 258 | FF 24.3%/LUT 46.9%/DSP 12.9%/BRAM 12.5% |
| Available | 607,200 | 303,600 | 2,800 | 2,060 | RTDS 接口 100 MHz，FIFO 跨时钟域 [pdf:p7 Fig. 8] |

### 实验算例与现象
| 算例 | 拓扑与参数 | 步长与基线 | 核心观察（未报定量误差） | 证据 |
|-|-|-|-|-|
| System 1（2×2L-VSC） | 370 V 网+2×1:1 Yg/Δ 变+2×VSC（5 kHz, 300 V DC, 10 mF, 400 μH/100 μF；Table II）；m₁=0.4∠60°, m₂=0.4∠0° | DRTS 停 1.2 μs 至 2 μs（RTDS 50 μs）；对比 2 μs PSIM/ADC | Case I 启动：交流吻合，ADC 损耗致直流偏差；Case II（0.1 s 封锁）：SNP 贴合 PSIM，ADC 现直流偏差与过零振荡 | [pdf:p8–p9 Table II, Fig. 9–11] |
| System 2（4 PEC+3 IM） | 60 Hz 27 kV 网（5 线 0.01+j0.05 pu）+5×150 kW 负荷+4×500 kVA VSC（27 kV/600 V, 5 kHz, 1200 V）+3×50 hp IM（27 kV/460 V，VBR；Table III） | 加 3 电机后 2.55 μs；对比离线 Reference | 初压 1200 V 空载起动（m₁,₃=0.4∠30°, m₂,₄=0.4∠45°）：PEC1 电流低于近网 PEC3；IM1 转矩振荡 1.2 s 稳态，与参考吻合 | [pdf:p9–p10 Table III, Fig. 12–14] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 印页 | 定位 | 摘要 |
|--:|--:|-|-|
| [pdf:p1] | 2089 | Abstract, Sec. I | 题录、DOI、动机（ADC 损耗振荡/stub-line/显式失稳） |
| [pdf:p2] | 2090 | Sec. I–II-A, Eq. (1)–(5), Fig. 1 | 对比 [27]–[31]、恒定导纳假设、MNA 与变压器 |
| [pdf:p3] | 2091 | Sec. II-A–III, Eq. (6)–(12) | MNA 串行瓶颈与 RMNA 矩阵 H_R=Y⁻¹K |
| [pdf:p4] | 2092 | Sec. III–III-A, Eq. (13)–(15), Fig. 2–3 | 开关方向（Fig. 2）、自然换流与 SNP 三阶段（Fig. 3） |
| [pdf:p5] | 2093 | Sec. III-A–B, Eq. (16)–(29) | 单步延迟、H_eqR、H_C/H_SW 及与 [27] MPHE 区别 |
| [pdf:p6] | 2094 | Sec. III-B–IV, Eq. (30)–(34), Fig. 4 | 一步开关判别、多 PEC/MMC 边界、VC707、Fig. 4 微差 |
| [pdf:p7] | 2095 | Sec. IV, Eq. (35), Table I, Fig. 5–8 | Fig. 5 微差、FPMACC、Table I、时序（Fig. 7）、架构（Fig. 8） |
| [pdf:p8] | 2096 | Sec. IV–V-A, Table II, Fig. 9–10 | System 1 拓扑/参数与 Case I（ADC 直流偏差） |
| [pdf:p9] | 2097 | Sec. V-A–B, Table III, Fig. 11–12 | Case II 封锁振荡、50 μs 调制波、System 2 参数 |
| [pdf:p10] | 2098 | Sec. V-B–VI, Fig. 13–14, Ref. [1]–[7] | System 2 电流/IM1 起动与结论（6 PEC/100 节点/0.8 μs） |
| [pdf:p11] | 2099 | Ref. [8]–[33], 作者 | 参考文献（ADC/MPHE/VBR [33]）与作者履历 |
