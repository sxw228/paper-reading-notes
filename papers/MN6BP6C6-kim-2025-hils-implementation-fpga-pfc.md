# Study on HILS Implementation of FPGA-Based PFC Circuits Using Sub-Cycle Average Models

**作者**：Tae-Hun Kim, Won-Cheol Hong, Su-Han Pyo, Byeong-Hyeon An, Tae-Sik Park
**出处**：Energies, Vol. 18, Art. 6443
**年份**：2025
**DOI**：10.3390/en18246443
**Zotero key**：MN6BP6C6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：18 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高频交错 Boost PFC 的 Controller–HIL 需步长 Ts 约为开关周期 Tsw 的 1/50–1/100，顺序 CPU 难达亚微秒级 [pdf:p2]；瞬态器件模型开销过高，ADC 开关模型稳定性依赖电导 Gs 且变负载需重调，传统平均模型难覆盖 DCM 与关断态 [pdf:p3–p5]；FPGA 步长与外部 PWM 异步引入占空比误差，而 DIM/IEM 插值开销随开关数剧增 [pdf:p6–p8]。论文旨在低成本 Zybo Z7-10（XC7Z010-1CLG400C）上以 200 ns 固定步长与 < 1 µs 闭环延迟实现两相交错 Boost PFC 实时 HIL [pdf:p1]、[pdf:p3]、[pdf:p15–p17]。
- **方法机制**：
  1. **SCA 低侧斩波器**：在平均模型中嵌入理想二极管支路，以步长内平均开关信号 $\bar{S}$ 刻画瞬时导通方向，统一覆盖 CCM/DCM [pdf:p5–p6 Fig. 5]；交错低侧斩波器计入开关与二极管压降及导通电阻，二极管仅在关断时导通 [pdf:p9–p10 Fig. 9]。
  2. **过零检测与阻断电感**：在前向欧拉积分器前后加入 `== 0` 判定与双级阻断开关，过零时复位积分器并阻断负电流，抑制固定步长 DCM 极性滞后畸变 [pdf:p6]、[pdf:p10 Fig. 10]。
  3. **TAM 异步补偿**：以 Tclk = 20 ns 过采样 PWM（Ts/Tclk = 10），`Averaging Counter` 累计高电平周期并由 `Reset Counter` 在 Ts 末清零，经增益归一化与 `RateTransition` 输出 $\bar{S}\in[0,1]$ [pdf:p8–p9]、[pdf:p11 Fig. 11–12]。
  4. **自动 RTL 与闭环**：在 Simulink R2024b 集成查表正弦源、整流桥、两相 SCA 模型、电容、负载与 DAC 接口，经 32Q22 定点化与 HDL Coder 部署至 XC7Z010-1CLG400C，经 TI DAC8803EVM 对接外部控制器 [pdf:p1]、[pdf:p11–p13 Fig. 13]、[pdf:p13 Fig. 15]。
- **精确边界条件**：
  - **已验证范围**：离线对比 Simscape、双精度浮点与 32Q22 定点模型 [pdf:p12 Fig. 14]；硬件闭环实测两相交错 Boost PFC（60/100 kHz、3 A 未控/受控对比、0.5–8 A 变载、DCM 过零及延迟 811.2 ns）[pdf:p13–p16 Fig. 16–19]。
  - **显式前置条件**：Tclk = 20 ns（50 MHz）、Ts = 200 ns、32Q22 定点、前向欧拉积分；静态两态开关加线性压降/电阻（不解析拖尾电流、反向恢复与瞬态斜率）；查表正弦电源 [pdf:p4]、[pdf:p10–p12]、[pdf:p16–p17]。
  - **本文未涵盖或未报告**：未实验验证半桥/全桥/多单元等其他拓扑（仅文字提及可扩展性）[pdf:p6]；未报告离线定量误差（RMSE/相对误差）及实测 PF、THD 具体值 [pdf:p12–p16]；未报告实体控制器型号、控制参数及电网频率文本值 [pdf:p13]；未分项单列 FPGA 与 DAC 延迟 [pdf:p15–p16]；未做手工优化 RTL 或跨平台实测对比 [pdf:p16–p17]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - ADC（后向欧拉）：导通 $G_s=\Delta t/L_{sw}$、$J_s=-i_s(t-\Delta t)$；关断 $G_s=C_{sw}/\Delta t$、$J_s=G_s v_c(t-\Delta t)$ [pdf:p5 Table 1]。
  - 无校正与 DIM/IEM：无校正 $y(t_2)=y(t_1)+T_s f_{on}(t_2)$ [pdf:p7 Eq. (1)]；线性插值 $y(t_A)=y(t_1)+(y(t_2)-y(t_1))(t_A-t_1)/T_s$ 与 $y(t_B)=y(t_A)+T_s f_{off}(t_B)$，随后 $\acute{y}(t_m)=y(t_A)+(y(t_B)-y(t_A))(t_m-t_A)/T_s$（$m=2$ 为 DIM 式 (4)，$m=3$ 为 IEM 外推式 (5)）[pdf:p8 Eq. (2)–(5)]（原稿称式 (1)、(3) 为 Forward Euler，导数写作 $f_{on}(t_2)$、$f_{off}(t_B)$ [pdf:p7–p8]）。
  - TAM：$\bar{S}((n+1)T_s)=\frac{1}{k}\sum_{i=1}^{k} S((n+i/k)T_s)$，$0\le \bar{S}\le 1$ [pdf:p8 Eq. (6)]（Fig. 11 归一化增益写为 `1/(round(oversampling_ratio)-1)`，对应 Fig. 12 采样比 10 计数 0–9 [pdf:p11 Fig. 11–12]）。
- **配置与参数**：Simulink R2024b + HDL Coder（参考 Simscape）；Zybo Z7-10（XC7Z010-1CLG400C）+ TI DAC8803EVM + 实体控制器（型号未报告）[pdf:p1]、[pdf:p12–p13]。主电路（Table 4）：vac = 220 Vrms，L1 = 480 µH，L2 = 440 µH，C = 0.15 µF，vF_D = vF_SW = 0.8 V，ROn_D = ROn_SW = 1000 µΩ；HIL 工况 Vdc = 380 V，负载 0.5–8 A（稳态 3 A），60/100 kHz [pdf:p13 Table 4]、[pdf:p13–p15]。

|指标（XC7Z010-1CLG400C）|数值 / 结果|来源与备注|
|---|---|---|
|Slice LUTs / Registers|16,480/17,600（93.64%） / 4,279/35,200（12.16%）|含查表正弦源、DAC 与自动 HDL [pdf:p12 Table 2]、[pdf:p16–p17]|
|DSPs / BRAM Tiles|68/80（85.00%） / 0.5/60（0.83%）|[pdf:p12 Table 2]|
|时序约束 / 路径延迟|20 ns（50 MHz） / 16.58 ns|同步作 PWM 采样周期 Tclk [pdf:p11]、[pdf:p13 Table 3]|
|Slack / 最大估算频率|3.413 ns / 60.29 MHz|[pdf:p13 Table 3]|
|步长 Ts / 端到端延迟|200 ns / 811.2 ns（正文称 < 1 µs）|32Q22 定点；延迟含步长与 DAC [pdf:p11]、[pdf:p15–p16 Fig. 19]|

- **原稿口径微差注记**：摘要仅提 60 kHz [pdf:p1]，正文第 4 节与 Fig. 18 实测涵盖 60/100 kHz [pdf:p13–p15]；Table 4 两相电感不等（480/440 µH）且电容为 0.15 µF，正文未解释 [pdf:p13 Table 4]；Fig. 16(a) `Theta` 标 `[1V/div]` 而右轴分度 1.5 V（Fig. 16(b) 标 `[1.5V/div]`），Fig. 17–18 `Irec` 测自 DAC 标 `[4V/div]`/`[1V/div]`（Fig. 16 标 `A/div`）[pdf:p14–p15 Fig. 16–18]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|章节与资产|内容摘要|直看场景|
|---|---|---|---|
|[pdf:p1]|Abstract、Sec. 1|元数据、DOI、60 kHz PFC 与 Zybo 概述|核题录与摘要|
|[pdf:p2]|Sec. 1、Fig. 1|Controller–HIL 框图；Ts 步长与 PFC 背景|查 HIL 接口图|
|[pdf:p3]|Sec. 1–2.1|XC7Z010 选型、200 ns 目标；瞬态/静态分类|查模型权衡|
|[pdf:p4]|Sec. 2.1–2.2、Fig. 2|瞬态（拖尾/反向恢复/尖峰）与静态波形对比|查开关抽象图|
|[pdf:p5]|Sec. 2.2、Fig. 3–4、Table 1|ADC 电路与后向欧拉表；半桥平均波形|查 ADC 参数表|
|[pdf:p6]|Sec. 2.2–2.3、Fig. 5|含二极管半桥 SCA 电路；DCM 与采样误差|查 SCA 与 DCM|
|[pdf:p7]|Sec. 2.3、Fig. 6–7、Eq. (1)|采样延迟图；无校正 Eq. (1)；DIM/IEM 时序|查插值时序图|
|[pdf:p8]|Sec. 2.3.1–2.3.3、Eq. (2)–(6)|DIM、IEM 与 TAM 平均开关信号公式|核公式与 $\bar{S}$|
|[pdf:p9]|Sec. 2.3.3、Fig. 8、Sec. 3.1|TAM 校正 PWM/电流示意；交错 PFC 引言|查 TAM 原理图|
|[pdf:p10]|Sec. 3.1–3.3、Fig. 9–10|交错 PFC 电路/SCA/Simulink；过零阻断模型|审斩波与过零|
|[pdf:p11]|Sec. 3.3–4、Fig. 11–12|TAM 计数器与采样比 10 仿真；32Q22 配置|核增益与计数|
|[pdf:p12]|Sec. 4、Fig. 13–14、Table 2|HDL Coder 流程；离线三模型对比；资源表|查波形与资源|
|[pdf:p13]|Sec. 4、Table 3–4、Fig. 15|时序摘要；Zybo+DAC 台架照；主电路参数表|核参数与台架|
|[pdf:p14]|Sec. 4、Fig. 16–17|60 kHz HIL：3 A 未控/受控及 0.5–8 A 变载|核 60 kHz 波形|
|[pdf:p15]|Sec. 4、Fig. 18|100 kHz HIL：3 A 稳态与 0.5–8 A 变载；延迟|核 100 kHz 波形|
|[pdf:p16]|Sec. 4–5、Fig. 19|DCM 区间 IL1/PWM 及光标延迟 811.2 ns|核 811.2 ns 光标|
|[pdf:p17]|Sec. 5–6、声明|LUT 占用归因（查表正弦源/自动 HDL）与结论|查资源与结论|
|[pdf:p18]|References [1]–[17]|17 篇文献（ADC、SCA、DIM/IEM、TAM 等）|追 SCA/TAM 原文|
