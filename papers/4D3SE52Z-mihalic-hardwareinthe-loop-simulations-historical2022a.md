# Hardware-in-the-Loop Simulations: A Historical Overview of Engineering Challenges

**作者**：Franc Mihalič, Mitja Truntič, Alenka Hren
**出处**：Electronics (MDPI), Vol. 11, No. 15, Article 2462
**年份**：2022
**DOI**：10.3390/electronics11152462
**Zotero key**：4D3SE52Z
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：34 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与范围**：针对安全关键系统、电力电子与电驱研发中原型昂贵、故障测试风险高及周期长等难题，综述 HIL 从航空飞控向汽车、海事、电驱、变换器、电网、轨交与教学演进的路线与案例 [pdf:p1–p2 Sec. 1]、[pdf:p5 Sec. 2]。
- **方法机制与分类**：
  1. **V 模型与功能安全**：将 MIL/SIL→RCP→代码生成→SIL/HIL/PHIL/整车测试嵌入 V 周期，对照 IEC 61508、ISO 26262 及航空事实标准 DO-178C/ED-12C、DO-254/ED-80 的映射 [pdf:p3–p5 Fig. 2–5]。
  2. **闭环与接口分层**：HIL 须具物理与虚拟双向闭环交互，区别于单向驱动 [pdf:p5–p6 Fig. 6]；分控制级 CHIL（无真实能量交换）、功率级 PHIL（含功率接口及电源/吸收器，或以并联 ELE 循环回收功率）与机械级 HIL（加载电机闭环模拟机械负载） [pdf:p6–p7 Fig. 7–8]、[pdf:p13 Fig. 18]、[pdf:p18 Fig. 26]。
  3. **实时加速与电网求解器**：面向微秒级开关动态，采用 CPU+FPGA 加速（dSPACE/Vivado、Speedgoat/Xilinx FPGA、Typhoon 定制求解器、NI LabVIEW FPGA） [pdf:p7 Sec. 2.1.1]、[pdf:p23 Fig. 33]；电网 PHIL 概述相量仿真、节点导纳法 CNA、常导纳矩阵 Pejovic/ADC（免实时求逆与 LU 分解）及电压型 ITM 延时补偿 [pdf:p20–p22 Fig. 29–30]。
- **精确边界条件**：
  - **已验证范围**：引述 81 篇文献（1971–2022）；作者团队唯一原生实测为基于 dSPACE SCALEXIO LabBox 的汽车泵控制器故障注入 HIL [pdf:p28–p29 Sec. 2.6]、[pdf:p31–p34 References]。
  - **显式局限与前提**：PHIL 非即插即用，须加反馈滤波或延时补偿保稳定 [pdf:p20–p22 Sec. 2.4]；HIL 具三项局限——缺标准且集成慢、黑盒测试无法观测控制器内部软件状态与变量、虚拟化不完美（总线长度、端接与反灌电压），且故障用例准备与下载常比执行更耗时 [pdf:p30 Sec. 3]。
  - **未涵盖或未报告**：无统一基准与商业平台横向量化对比；自研泵控制器实验未报告 FPGA 型号、资源占用、仿真步长及泵体电气参数 [pdf:p28–p29 Sec. 2.6]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与符号**：本文无形式化数学推导与编号公式。零散符号含：Simulink–DSP 周期 $T, T_m$ [pdf:p16]；PFC 控制量 $i_i, v_i, v_o$ [pdf:p19 Fig. 27]；ITM 接口量 $V_S, R_S, L_S, I_1, V_1, V_2, I_2, R_H, L_H, V_H$ 与前向延时 $T_d$ [pdf:p22 Fig. 30]；列车牵引力系数 $\mu$ 与超容模式 $\xi$ [pdf:p24–p25 Fig. 35]。
- **原生实验配置（Sec. 2.6 泵控制器 HIL）**：采用 dSPACE SCALEXIO LabBox（Intel i7、FPGA、I/O 及 CAN/LIN 模块），FPGA 跑泵与传感器模型，处理器跑测试序列；实物 PCB 经两根线束接 LabBox 并经 CAN/LIN 连宿主机；ControlDesk 经 CAN 启动 6 步序列，在步 `5.11` 降传感器余弦幅值触发故障，数据可导出 Python 自动评估 [pdf:p28–p29 Fig. 40–42]。
- **核心量化汇总（原文实印数值）**：

| 案例 / 维度 | 平台或方法 | 关键量化指标（原文实印） | 页码 |
|---|---|---|---|
| UAV [7] / 缩比 IRS [22] | 自研（100 I/O）/ 物理缩比 | 首台 > EUR 100,000、次台约 EUR 25,000；缩比 1:10 | [pdf:p2]、[pdf:p7] |
| 牵引电机 [28] / 混动 [29] | SCALEXIO+AutoBox / CarMaker+1600 cm³ 机 | 采样周期 1 ms（Gigalink/EtherCAT）；节油升 15.75% | [pdf:p8–p9] |
| 电池 SOC [31] / Buck [41] | 1.25 kWh 48 V+ANN / 无 FPGA 平台 | 实时 SOC 精度 2%；Buck 步长 1 µs | [pdf:p10]、[pdf:p16] |
| 光伏 Boost [44] | Simulink + DSP（P&O MPPT） | DSP→Simulink 2 路、反向 5 路；固定 2 个 MATLAB 步延时 | [pdf:p16–p17] |
| 电网实时求解器 [51] | 相量 / CNA-EMT / Pejovic-ADC | 轴刻度：相量 $10^{-2}$–$10^{-3}$ s（$10^2$–$10^5$ 三相节点）；EMT $10^{-3}$–$10^{-5.5}$ s（$10^0$–$10^3$）；Pejovic CPU $10^{-5.5}$–$10^{-6}$ s、FPGA $10^{-6}$–$10^{-7.5}$ s（$10^0$–$10^1$） | [pdf:p20–p21] |
| 风机台 [58] / 超容 [60] | 机械+信号级 HIL / 等效电路+DP | 3 MW 全尺寸风机；最高节能率 18.23% | [pdf:p23–p24] |
| 本文泵控制器 [66] | SCALEXIO（i7 + FPGA） | 游标 `112.38` 实印：`i_d=-0.01`，`Pcan_mech=5376.04`，`Sin_amplitude=1.00`，`Cos_amplitude=0.45`，`ERR_ROTOR_BLOCKED_GROUP=1.000`，`error3.data=2048.00`，`test_stage=5.11`（单位未单列） | [pdf:p28–p29] |

- **原稿口径注记**：① Fig. 32 图注误复用 Fig. 29 标题，实图为 3 MW 风机地面 HIL 架构 [pdf:p21 Fig. 29]、[pdf:p23 Fig. 32]；② Fig. 33 实为 NI-PXI LabVIEW FPGA 风电 ADRC-MPPT（正文归 [59]），图注标 `[58]`；Fig. 16 展示 Thetis（正文归 [35]），图注标 `[34]` [pdf:p12 Fig. 16]、[pdf:p23 Fig. 33]；③ Fig. 7 实印两处 `ACTUAT.`（正文述为执行器、物理过程、传感器） [pdf:p6 Fig. 7]；④ [48] 见于引言 `[41–49]` 与文献表，Sec. 2.3 未单引 [pdf:p5]、[pdf:p33]；⑤ 缩略语表 `ESA`/`BCM`/`BESS` 与正文 `EASA`/`boundary condition`/`systems` 有微差 [pdf:p4–p5]、[pdf:p19]、[pdf:p21]、[pdf:p30–p31]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1–p2] | 元数据 / Sec. 1 / Fig. 1 | 题录、摘要、引言、通用 HIL 闭环组成与 UAV 成本 | 核题录与 HIL 信号流 |
| [pdf:p3–p5] | Fig. 2–5 / Sec. 2 | 医疗/dSPACE/功能安全 V 模型；DO-178C 与 ISO 26262 映射 | 核 V 周期与标准流程 |
| [pdf:p6–p7] | Fig. 6–8 / Sec. 2.1.1 | 双向闭环、混合结构、ELE-PHIL、FPGA 工具链与 IRS | 核 PHIL 与 Fig. 7 标签 |
| [pdf:p8–p11] | Fig. 9–15 | EIL、Leicester、RWTH 1 ms、CarMaker、Bosch V、ANN-SOC、14-DOF、PX2 | 核汽车领域实验台 |
| [pdf:p12–p15] | Fig. 16–22 / Sec. 2.1.3–2.3 | Thetis、FHSim、机械级电驱、TER、DE2-115 DTC FPGA-HIL、关节台、变换器框图 | 核海事与电驱分类 |
| [pdf:p16–p18] | Fig. 23–26 | 1 µs Buck、积分法、DSP-Boost、Cuk、FPGA HIL（VHDL/HLS）及 CHIL/PHIL 对比 | 核 2 步延时与 CHIL/PHIL |
| [pdf:p19–p20] | Fig. 27–28 / Sec. 2.4 | 单相 PFC 四类控制；Typhoon 402 五电平 CHB-MLI；Pejovic/ADC | 核 PFC/CHB 与 ADC |
| [pdf:p21] | Fig. 29 | 电网实时求解器（相量/CNA-EMT/Pejovic CPU 与 FPGA）步长–节点图 | 核求解器步长与规模 |
| [pdf:p22] | Fig. 30–31 | 电压型 ITM-PHIL 延时电路、直流微网、OPAL-RT/RTDS 联合仿真 | 核 ITM 接口与直流微网 |
| [pdf:p23] | Fig. 32–33 | 3 MW 风机地面 HIL 与 NI-PXI LabVIEW FPGA 风电 ADRC-MPPT | 核风机台与图注错位 |
| [pdf:p24–p27] | Fig. 34–39 / Sec. 2.5–2.6 | 超容列车电路、$\mu$–$\xi$ 映射、电车再生制动、桥阻尼、Speedgoat 与磁悬浮教学台 | 核轨交与教学双机 |
| [pdf:p28–p29] | Fig. 40–42 / Sec. 3 | 本文泵控制器 SCALEXIO、PCB 实拍与 ControlDesk 8 通道故障波形 | 核原生硬件与游标值 |
| [pdf:p30–p34] | Sec. 3 / Abbr. / Refs | HIL 局限、基金（P2-0028）、缩略语表（AC–WLU）与参考文献 [1–81] | 核局限、微差与溯源 |
