# Design of a Hardware in the Loop scheme in DC-DC converters using LabVIEW FPGA

**作者**：M. Heras Cervantes, M.C. García Ramírez, A. C Téllez-Anguiano, F. Martínez Cárdenas, J. Correa Gómez, A. Méndez Patiño
**出处**：2020 IEEE International Autumn Meeting on Power, Electronics and Computing (ROPEC 2020), Ixtapa, Mexico
**年份**：2020
**DOI**：10.1109/ropec50909.2020.9258691
**Zotero key**：UWA8JZ42
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：针对离线仿真无法接入物理电路、且已有实时仿真多停留在纯虚拟闭环的问题，设计基于 LabVIEW FPGA 的硬件在环（HIL）方案，以物理 Buck 变换器验证开/闭环动态调节与实时交互（题名与摘要为英文，正文与图注为西班牙语）[pdf:p1–p2 Sec. I–II]。
- **方法机制**：
  - **HIL 划分**：物理侧为真实 Buck；NI cRIO-9074 采入 $V_{CC}$ 与 $v_C$，在 FPGA 运行数字 PI 与 PWM 发生器经数字口驱动物理开关 $Q$，同时并行运行开环 Buck 实时模型并经模拟口输出至示波器 [pdf:p2 Fig. 1] [pdf:p3–p4 Sec. II-F] [pdf:p4 Fig. 5–6]。
  - **建模与控制**：由 $t_{on}$/$t_{off}$ 两模态建状态空间平均模型，控量为占空比 $d$；为避免 PID 微分项放大噪声，采用矩形积分法离散数字 PI 消除稳态误差 [pdf:p2–p3 Sec. II-A–II-E]。
  - **FPGA 并行架构**：程序含 6 个按步长 $h$ 定时的并行 `while` 循环，分管 PWM（`Mod1/DIO3`）、数字 PI、基础代数项（$v_C/RC$、$i_L/C$、$V_{cc}/L$）、Buck 拓扑实时仿真、Adams-Bashforth 积分与模拟读写（`Mod3/AI0–1`、`Mod2/AO0–1`），并由前面板在线调参 [pdf:p3–p4 Sec. II-F] [pdf:p4 Fig. 3–5]。
- **精确边界条件**：
  - **已验证范围**：10 V/5 V、5 W、20 kHz CCM 物理 Buck 与 cRIO-9074 实测，含 50% 占空比满载开环与 50%↔100% 功率（10 Ω↔5 Ω，50 ms 切换）双向负载阶跃闭环 [pdf:p4–p6 Sec. III] [pdf:p5–p6 Fig. 7–12]。
  - **显式前置条件**：CCM 与理想平均模型（$A_{on}=A_{off}$、$B_{off}=0$）；采样率受平台 ADC/DAC 速率制约，作者指出换高速模块会增加成本 [pdf:p2–p3 Sec. II-C] [pdf:p4 Sec. III] [pdf:p6 Sec. IV]。
  - **本文未涵盖或未报告**：Sec. III 仅给物理 Buck 实测波形（Fig. 7–12），未给实时模型与实物同屏对比或误差；未给输入电压扰动波形；未披露功率器件、传感器、cRIO I/O 模块型号及 FPGA 资源、位宽与单步延迟；正文未单列闭环实验的 $K_p$、$K_i$、$T_s$、$h$（仅 Fig. 4 界面可见一组值）；未涉及其他拓扑或高功率 PHIL 功放链路 [pdf:p4 Fig. 4–5] [pdf:p5–p6 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与原稿注记**：
  - 状态空间平均模型（$x=[i_L,v_C]^T$，$t_{on}=v_C/V_{cc}=d$，$t_{off}=1-d$，$A_{on}=A_{off}$，$B_{off}=0$，$u=1$）：$\dot{x}=A_{on}x+B_{on}d$，$A_{on}=[0,\,1/L;\;1/C,\,-1/(RC)]$，$B_{on}=[V_{cc}/L;\;0]$。注：Eq. (2)、Eq. (3) 与 Eq. (7) 矩阵 $(1,2)$ 项原文均印为正号 $1/L$；Eq. (8) 印作 $y=Cx$ 与 $y=[1,0;\;0,1]$（省右侧 $x$）[pdf:p2 Eq. (1)–(2)] [pdf:p3 Eq. (3)–(8)]。
  - 数字 PI 控制律（矩形积分，采样周期 $T_s$，$e(k)=v_{ref}-v_C$，输出 $d$）：$u(k)=K_p e(k)+(T_s/T_i)\sum_{i=1}^{k}e(i)=K_p e(k)+K_i\sum_{i=1}^{k}e(i)$。注：Eq. (9)–(10) 右端均写作 $(K_p+K_i/s)e(s)$（正文称 Eq. (9) 含 $e(t)$），连续与离散积分增益均记 $K_i$ [pdf:p3 Eq. (9)–(12)]。
- **实验与平台配置**：
  - **平台**：NI cRIO-9074（400 MHz 处理器、128 MB DRAM、512 MB 存储、2M 门 FPGA），LabVIEW FPGA 框图标明 Adams-Bashforth 积分；Tektronix 示波器录波 [pdf:p3–p4 Sec. II-F] [pdf:p4 Fig. 5–6] [pdf:p5 Fig. 7]。
  - **Fig. 4 界面可见值**（正文未单列，未标单位项保留原数）：$L$=1.800537109375E-3、$C$=4.70001E-5、$R_L$=4.7、$V_{cc}$=10.3233、Periodo=48 µs、H=1 µs、$V_{ref}$=5、$K_p$=0.2、$K_i$=0.00099182 [pdf:p4 Fig. 4]。
  - **物理 Buck**：CCM，$V_{CC}$=10 V，$V_C$=5 V，$P_o$=5 W，$f$=20 kHz，$\Delta V$=0.5 V$_{pp}$，$\Delta I$=0.5 A$_{pp}$；MOSFET 每 50 ms 投切并联双 10 Ω 电阻（5 Ω 满载 / 10 Ω 半载）[pdf:p5 Sec. III]。
- **核心量化结果表**：

| 工况 | 观测量 | 正文报告值 | 示波器屏显 MEDIDAS 读数 | 证据页 |
|---|---|---|---|---|
| 开环（$d=50\%$ 满载） | $v_C$、$V_{ak}$ | 均值 3.88 V，20 kHz | CH1 均 3.88 V、最大 3.96 V；CH2 20.00 kHz、周期 50.00 µs、正宽 24.60 µs | [pdf:p5 Fig. 7] |
| 开环（$d=50\%$ 满载） | $i_L$、$V_{ak}$ | 均值 812 mA，纹波 122 mA$_{pp}$ | CH1 均 812 mA、最大 968 mA；CH2 20.00 kHz、正宽 24.67 µs | [pdf:p5 Fig. 8] |
| 闭环 50%→100% | $v_C$ 瞬态 | 150 µs 跌至 4.2 V，最大 5.52 V，约 1.5 ms 稳于 5 V | CH1 最大 5.52 V、均 5.03 V、最小 4.16 V | [pdf:p5 Fig. 9] |
| 闭环 100%→50% | $v_C$ 瞬态 | 200 µs 达 6.08 V，600 µs 跌至 4.24 V，约 2.7 ms 稳于 5 V | CH1 最大 6.08 V、均 5.06 V、最小 4.24 V | [pdf:p5 Fig. 10] |
| 闭环 50%→100% | 主开关 PWM | 占空比约 60%→80%，维持 20 kHz | CH1 20.00 kHz、正/负宽 26.61/23.39 µs | [pdf:p6 Fig. 11] |
| 闭环 100%→50% | 主开关 PWM | 占空比约 70%→30%，正文称 20 kHz | CH1 19.61 kHz、正/负宽 32.43/18.56 µs | [pdf:p6 Fig. 12] |

- **图注与屏显口径微差**：Fig. 9–10 图注仍写 50% 占空比与 CH2 5 V/div @ 25 µs/div，实为闭环阶跃且屏显 CH1/CH2 均为 2.00 V/div、时基 500 µs/div [pdf:p5 Fig. 9–10]；Fig. 11–12 图注写 CH1 输出电压 2 V/div、CH2 $V_{GS}$ 5 V/div @ 25 µs/div，实测屏显为 CH1 10.0 V/div（主开关 PWM）、CH2 2.00 V/div（负载投切触发）、50.0 µs/div [pdf:p6 Fig. 11–12]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I（前半） | 英文题名/摘要、ROPEC 2020 页眉；西语引言与 [1]–[8] | 核对元数据、双语体例与综述 |
| [pdf:p2] | Sec. I（后半）、Sec. II-A–II-C、Fig. 1、Eq. (1)–(2) | [8]–[14] 与目标；物理 Buck 与 FPGA HIL 框图；$t_{on}$ 方程 | 核查 HIL 边界与 Eq. (2) 符号 |
| [pdf:p3] | Sec. II-C–II-F、Fig. 2、Eq. (3)–(12) | 电压 PI 框图；平均模型与矩形积分数字 PI；LabVIEW 概述 | 核对平均模型、PI 公式与符号 |
| [pdf:p4] | Sec. II-F（续）、Sec. III、Fig. 3–6 | 流程图、LabVIEW 界面、6 并行 `while` 框图（Adams-Bashforth）与验证图 | 核查并行结构、积分法与界面值 |
| [pdf:p5] | Sec. III（主体）、Fig. 7–10 | Buck 规格与 50 ms 阶跃电路；开/闭环电压电流实拍与 MEDIDAS | 核验实测波形与 Fig. 9–10 刻度差 |
| [pdf:p6] | Sec. III（尾）、Sec. IV、Fig. 11–12、Ref. [1]–[15] | 双向阶跃 PWM 占空比实拍；结论（ADC/DAC 速率与成本限制）与文献 | 核验占空比屏显、刻度差及局限 |
