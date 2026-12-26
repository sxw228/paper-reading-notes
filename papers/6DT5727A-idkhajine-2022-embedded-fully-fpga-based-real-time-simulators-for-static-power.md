# Embedded Fully FPGA-Based Real-Time Simulators for Static Power Converters With Power Switch Characteristics Approximated by Identification

**作者**：Lahoucine Idkhajine, Eric Monmasson
**出处**：IEEE Transactions on Industrial Electronics, Vol. 69, No. 9, pp. 9624–9633
**年份**：2022
**DOI**：10.1109/tie.2021.3112999
**Zotero key**：6DT5727A
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
开关级嵌入式实时（RT）仿真须权衡精度、纳秒步长与有限片上资源 [pdf:p1 Sec. I]。现有方案中，ADC 逐开关变参须在线求逆，多被迫固定导纳阵（百纳秒级）；非线性等效电路须迭代（微秒级）；分段线性法达 50 ns 但 FPGA 面积/时序优化难；查表拟合可低至 12 ns，但复杂拓扑下存储迅速膨胀 [pdf:p1–p2 Sec. I]。本文提出系统辨识变系数传函与全并行 FPGA 架构，实现 50 ns 嵌入式 RT 仿真器 [pdf:p1 Abstract]。

### 方法机制
1. **开关单元分解**：将可控变换器拆为通用开关单元（2 管+2 二极管），单元间按拓扑全并行执行 [pdf:p2–p3 Sec. I–II]。
2. **离线辨识与合并**：对实测或 PSPICE 单管开关暂态波形作 50 ns 采样平均，用 MATLAB System Identification Toolbox 辨识离散传函（拟合阈值 90%），合并为 4 个统一变系数传函 $H_{iT1}, H_{vT1}, H_{iT2}, H_{vT2}$ 并存片上 RAM [pdf:p3–p4 Sec. II-A]。
3. **重配置与后处理**：重配置模块据门极 $S_1, S_2$ 与 $I_L$ 符号判状态，经换流窗口延时后读 RAM 更新系数并翻转单位阶跃；后处理按 $V_{dc}, I_L$ 重缩放标幺输出，并由 $\mathrm{MSB}(I_L)$ 经 MUX 与加减电路推算二极管量 [pdf:p4 Sec. II-B] [pdf:p5 Fig. 6]。
4. **并联 IIR 与流水实现**：按 [19] 将 $N$ 阶传函转为并联二阶/一阶 IIR 加 $K=M-N$ 阶 FIR，使执行时间恒等于单个二阶块 [pdf:p4–p5 Sec. II-C]。手写 RTL，由时序机令传函 2 拍有效（`En1`），随后并行执行后处理与下一拍流水乘法预备，达成 9 周期延迟与 50 ns 步长 [pdf:p5–p6 Sec. II-D]。

### 精确边界条件
- **已验证范围**：单片 XC7A200T-2（200 MHz，25Q18，50 ns）下，以 IGBT PSPICE 数据验证半桥（正/负电流）、全桥及 5/9 电平级联 H 桥，并以 Buck 实测波形（SiC MOSFET）复用同套三阶架构复现单管暂态；结果均经 ChipScope 采集 [pdf:p6–p9 Sec. II-E–IV]。
- **显式前置条件**：面向可控开关单元变换器；开关尺度假定 $V_{dc}, I_L$ 恒定，需预设换流延时与 50 ns 采样平均 [pdf:p3–p4 Sec. II-A–B]。
- **本文未涵盖或未报告**：多电热工况变系数查表、外部控制器 HIL 闭环与数字孪生诊断仅作潜力论述 [pdf:p2 Sec. I] [pdf:p9 Sec. V]；全部验证仅在单一固定工况切换通断系数，无热耦合、外部控制器或 DAC/示波器输出（逆变器为片内开环）。未独立辨识二极管，未测失配、死区、断续导通或故障；多相、NPC 与矩阵变换器仅列在研 [pdf:p9 Sec. V]。未报告 RL 离散方程与单独资源、半桥/5 电平精确资源数（仅柱图 [pdf:p5 Fig. 7]），及 Buck 实测的 $V_{dc}$、电流幅值、仪器与全周期误差 [pdf:p7–p8 Sec. II-F]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **三阶离散传函** [pdf:p9 Appendix]：$H(z)=(b_0+b_1 z^{-1}+b_2 z^{-2}+b_3 z^{-3})/(1+a_1 z^{-1}+a_2 z^{-2}+a_3 z^{-3})$；并联分解见 [pdf:p4 Fig. 4]。
- **13-b PWM 与同步误差** [pdf:p8 Sec. III]：$F_{PWM}=\text{step}\cdot F_{PWM\_clk}\cdot 2^{-13}$，$\text{Res}_{PWM}=\text{step}\cdot T_{PWM\_clk}$，$\varepsilon_{sync}=2 F_{PWM}(\text{Res}_{PWM}+T_{sim})$（$T_{sim}=50$ ns，系数 2 对应单周期两次门极翻转）。

### 硬件与算例配置
- **FPGA 平台**：Xilinx Artix-7 XC7A200T-2（AC701，13 Mb RAM、269,200 FF、134,600 LUT、740 DSP48E），200 MHz，25Q18，25-b 乘法器 IP 5 周期流水（默认每乘法器占 2 DSP48E）；单单元 56 系数占 1.4 Kb（0.011%）RAM，延迟 9 周期（45 ns），步长 50 ns [pdf:p5–p7 Sec. II-C–D]。
- **算例参数**：半桥 PSPICE 为 STGW15M120DF3 IGBT（$V_{dc}=600$ V，$I_L=40$ A，100 kHz）[pdf:p3 Sec. II-A]；Buck 实测为 CMF20120D SiC MOSFET（$R=25\ \Omega, L=3$ mH，500 kHz）[pdf:p7 Sec. II-F]；全桥与 5/9 电平逆变器带 $R=5\ \Omega, L=15$ mH、$V_{dc}=600$ V、200 Hz 开环正弦参考：全桥 0.5 pu、100 kHz PWM（163.84 MHz，step=5，30.5 ns）[pdf:p8 Sec. III]；5/9 电平 0.9 pu、10 kHz 层叠 PWM（81.92 MHz，step=1）[pdf:p9 Sec. IV]。

### 核心量化表

| 拓扑（数据源） | 单元 | 频率/分辨率 | 精度指标 | FF / LUT / DSP48E | 证据页 |
|---|---:|---|---|---|---|
| 半桥（PSPICE IGBT） | 1 | 100 kHz / 50 ns | 全周期均值误差：$i_{T1}$ 0.066%，$v_{T1}$ 0.3%（FPGA=Simulink） | RAM 1.4 Kb；余项仅柱图 | [pdf:p4 Sec. II-A] [pdf:p7 Sec. II-E] |
| Buck（实测 SiC） | 1 | 500 kHz / 50 ns | 辨识拟合度 91.87%–98.92%；全周期误差未报 | 复用半桥架构 | [pdf:p7–p8 Sec. II-F] |
| 全桥（PSPICE） | 2 | 100 kHz / 1 μs | 负载电流均值误差 0.6%；$\varepsilon_{sync}=1.61\%$ | 4,318 / 2,418（2%）/ 122（16%） | [pdf:p8–p9 Sec. III] |
| 5 电平 H 桥（PSPICE） | 4 | 10 kHz / 1 μs | 与 9 电平合报平均拟合误差 < 2% | 未列精确值（仅柱图） | [pdf:p5 Fig. 7] [pdf:p9 Sec. IV] |
| 9 电平 H 桥（PSPICE） | 8 | 10 kHz / 1 μs | 与 5 电平合报平均拟合误差 < 2% | 13,640 / 7,689（6%）/ 470（64%） | [pdf:p9 Sec. IV] |

**辨识拟合度**（56 系数见图片表 [pdf:p9–p10 Appendix]）：PSPICE 组（$b_0=0$）$i_T$ ON/OFF 96.18%/99.09%，$v_T$ ON/OFF 99.26%/97.57% [pdf:p9]；实验 SiC 组（$b_2=b_3=0$）$i_T$ ON/OFF 91.87%/96.18%，$v_T$ ON/OFF 98.92%/96.99% [pdf:p10]。

**原稿微差**：① 正文称均为 $M=N=3$ [pdf:p5 Sec. II-C]，但图片表中 PSPICE 组 $b_0=0$、实验组 $b_2=b_3=0$，且两节均编号 `1)` [pdf:p9–p10]；② 图号错引：[pdf:p7 Sec. II-E] 将 Simulink 结果误引 `Fig. 4`（实为 [pdf:p4 Fig. 5]），[pdf:p9 Sec. III] 将全桥框图误引 `Fig. 8`（实为 [pdf:p7 Fig. 11]）；③ 2,418 / 7,689 LUT 原文标“2% / 6% of available slices”（占总 LUT 1.80% / 5.71%）[pdf:p9]；[pdf:p7 Fig. 12] 标 `31867×2^-18=0.1256pu`（算术 0.1216 pu）。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 展示内容与关键事实 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 标题/摘要/Sec. I | 题录、作者单位、DOI、摘要及 ADC/非线性综述 | 核对元数据与综述 |
| [pdf:p2] | Sec. I（续） | 分段线性/查表对比、变系数并联 IIR 及 3 条贡献 | 查贡献声明与定位 |
| [pdf:p3] | Sec. II / Fig. 1–2 | 总流程图、半桥拓扑与 4 传函框图、IGBT 参数 | 查流程与端口定义 |
| [pdf:p4] | Fig. 3–5 / Sec. II-A–C | 辨识窗口延时、并联分解框图、Simulink 对比 | 查延时与定点对比 |
| [pdf:p5] | Fig. 6–7 / Sec. II-C–D | FPGA 架构、200 MHz 时序图、MUX 后处理与资源柱图 | **必看**：核排程与资源 |
| [pdf:p6] | Fig. 8–10 / Sec. II-D | 半桥波形、SiC 实测对比、延迟细账与总资源 | 核波形与 9 拍延迟 |
| [pdf:p7] | Fig. 11–12 / Sec. II-D–F | 全桥框图、全桥波形与误差图、SiC 工况与 DSP 规则 | 查误差图与 DSP 规则 |
| [pdf:p8] | Fig. 13 / Sec. II-F–III | 9 电平拓扑/并行框图、5/9 电平波形、PWM 误差式 | 查多电平框图与公式 |
| [pdf:p9] | Sec. III–V / Appendix 表 1 | 全桥/9 电平资源与误差、结论、PSPICE 系数图片表 | **必看**：文本缺表 1 |
| [pdf:p10] | Appendix 表 2 / Ref. | 实验 SiC 系数图片表、文献 [1]–[26] 与作者简介 | **必看**：文本缺表 2 |
