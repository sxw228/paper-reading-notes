# Real-Time Hardware in the Loop Simulation Methodology for Power Converters Using LabVIEW FPGA

**作者**：Leonel Estrada, Nimrod Vázquez, Joaquín Vaquero, Ángel de Castro, Jaime Arau
**出处**：Energies, 13(2), 373 (MDPI)
**年份**：2020
**DOI**：10.3390/en13020373
**Zotero key**：MFJSD3FJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：商用 HIL 平台（RTDS、OPAL-RT、Typhoon、dSPACE）售价数万美元；低成本 FPGA 方案多依赖 VHDL，非专家门槛高且文献细节不足 [pdf:p1–p3 Sec. 1]。本文提出面向无 VHDL 经验者的五步 LabVIEW FPGA（LabVIEW 2018）HIL 仿真法，以 Buck 和三相 VSI 对照 PSIM v9.0 与实物验证 [pdf:p1 Abstract] [pdf:p3 Sec. 1–2]。
- **方法机制（五步法 + 四模块架构）**：(1) **设计**：定规格与无源参数 [pdf:p4–p5 Tables 1–4]；(2) **逐状态建模**：按基尔霍夫定律列方程，Buck 含 $R_{DS(ON)},V_D,R_L,ESR$ 分 3 态（CCM 用前 2 态），VSI 设理想开关与无阻电感，按 8 开关矢量 $V_0$–$V_7$ 与共模电压建模 [pdf:p5–p7 Sec. 2.2]；(3) **前向欧拉离散**：省资源得百纳秒步长，预计算 $h/L,h/C,1/R$ 免除法 [pdf:p7–p9 Sec. 2.3]；(4) **定点离线仿真**：用 FXP 仿真定字长，若 FPGA 实测步长不符或指标未达则回退更新 [pdf:p3 Fig. 1] [pdf:p8–p10 Sec. 2.4]；(5) **FPGA 流水线**：用 SubVI、单周期 DSP 块与移位寄存器建 4 并行模块——M1（SCTL 求解与 DIO）、M2（DAC 输出，$v_o$ 乘 0.5）、M3（`ticks` 测 `Loop Rate`）、M4（片内 PWM，仅标于 Fig. 12）[pdf:p10–p12 Fig. 8–12]。
- **已验证范围**：在 NI cRIO-9067（Zynq-7020，40 MHz）配 NI-9401 与 NI-9262 上完成 40 kHz Buck 启动/稳态三方对比（150 ns、MAE、4 µs DAC 延迟）[pdf:p13–p16 Fig. 13–18] 及 10 kHz VSI 稳态（750 ns）与调制度 0.5→0.9 阶跃对比 [pdf:p14–p17 Fig. 16] [pdf:p16–p17 Fig. 19–20]。
- **显式前置条件**：开关数增多会放大方程数、编程量、硬件资源与步长，可能超 FPGA 容量或增大欧拉误差 [pdf:p18 Sec. 4]；VSI 限理想开关对称 RL 负载 [pdf:p6 Sec. 2.2.2]；换用 MyRIO 因 DAC 较慢，开关频率限 $\le 20$ kHz [pdf:p17 Sec. 3]。
- **未涵盖或未报告**：两拓扑 FPGA 资源利用率（LUT/FF/DSP/BRAM）；VSI 定量误差、FPGA 框图、定点位宽及调制细则；实物器件型号、PSIM 步长与 MAE 窗口；闭环数字控制器接入测试、MyRIO 实测、高阶积分对比及多板互联 [pdf:p13–p18 Sec. 3–4]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式与定点**：前向欧拉 $y_{k+1}=y_k+f(t_k,y_k)h$ [pdf:p7 Eq. (9)–(11)]。Buck 三态差分式（对应 Eq. 1–3）[pdf:p5–p6 Eq. (1)–(3)] [pdf:p8 Eq. (12)–(14)]：态 1 $i_L^+ = i_L + \frac{h}{L}[V_s-i_L(R_L+R_{DS(ON)})-v_o]$；态 2 $i_L^+ = i_L - \frac{h}{L}(i_LR_L+v_o+V_D)$（原式下标印 $V_{D(K)}$），前两态共用 $v_C^+ = v_C + \frac{h}{C}(i_L-v_o/R)$、$v_o=\frac{R}{R+ESR}(i_LESR+v_C)$；态 3 $i_L^+=0$、$v_C^+=v_C-\frac{h}{C}\frac{v_o}{R}$、$v_o=\frac{v_CR}{R+ESR}$（上标 $+$ 表 $k+1$ 拍）。VSI：$\frac{di_x}{dt}=\frac{v_{xn}-v_X}{L_x}$，$v_{xn}=s_jV_{DC}-V_{Nn}$，$V_{Nn}=\frac{(s_1+s_2+s_3)V_{DC}}{3}$ [pdf:p6 Eq. (4)–(8)] [pdf:p7 Table 5]。Fig. 8 显示 Buck DSP 块为 32/33 位定点（`<+,32,3>`, `<+,32,5>`, `<+/-,32,5>`, `<+/-,32,6>`, `<+/-,33,7>`）[pdf:p11 Fig. 8]。
- **实验参数**：LabVIEW 2018 对比 PSIM v9.0，Zynq-7020 @ 40 MHz [pdf:p1 Abstract] [pdf:p13 Sec. 3]。Buck：40 kHz, $V_s=20/24/28$ V, $P_o=2$–$20$ W, $V_o=12$ V, 纹波 1%, 效率 85%；实测 $C=10$ µF, $L=500$ µH, $R_L=0.75\ \Omega$, $R_{DS(ON)}=0.04\ \Omega$, $V_D=0.1$ V, $ESR=2\ \Omega$；面板实填 $V_s=24$ V, $1/R=0.095$, $h/L=0.0003$, $h/C=0.015$, 占空比 50%（实时 `Duty=500, Period=1000`）[pdf:p4 Table 1] [pdf:p10 Fig. 7b] [pdf:p13 Table 6] [pdf:p13 Fig. 13]。VSI：10 kHz, $V_{DC}=250$ V, $P_o=50/250/500$ W, 截止频率 750/800/850 Hz, $L_x=7$ mH, $R_x=35\ \Omega$ [pdf:p5 Table 2] [pdf:p5 Table 4]。

| 维度 | 对象 | 实测 / 规格 | 基线 / 备注 | 证据 |
|---|---|---|---|---|
| 求解步长 | Buck / VSI | 150 ns（6 周期）/ 750 ns | 40 MHz 流水线 SCTL | [pdf:p13–p14 Sec. 3] |
| 输出延迟 | Buck HIL vs 实物 | 4 µs（光标 $\Delta t=4.000$ µs） | DAC 转换时间 | [pdf:p15–p16 Fig. 18] |
| 精度 MAE | Buck $i_L$ / $v_o$ | 0.0434 A / 0.243 V（RTS） | 0.152 A / 0.251 V（PSIM） | [pdf:p14 Table 7] |
| 误差 / 资源 | VSI MAE；FPGA 资源 | 原文未报告 | VSI 仅波形；无资源表 | [pdf:p13–p18 Sec. 3–4] |
| 硬件单价 | cRIO-9067 / NI-9262 / NI-9401 | $3,611 / $1,372 / $355 | 合计 $5,338 USD | [pdf:p17 Table 8] |

> **原稿微差**：(1) DAC 正文印 `NI6292` [pdf:p13 Sec. 3]，Table 8 印 `NI-9262` [pdf:p17 Table 8]；(2) 正文称离线 $h=200$ ns [pdf:p9 Sec. 2.4]，Fig. 7(b) `h/C=0.015000`、`h/L=0.000299`、`Period=166` 对应 150 ns [pdf:p10 Fig. 7b]；(3) Table 6 测得 $V_D=0.1$ V [pdf:p13 Table 6]，Fig. 7(b)/13 面板 `VD(k)`/`-Vd` 为 `0`；(4) 正文称 0.5 增益缩电容电压，Fig. 10 为 `Vo(k)` [pdf:p12 Fig. 10]；(5) Fig. 2(b) 右侧电阻重名 `R_C` [pdf:p4 Fig. 2b]，Fig. 4 `iL(k)<=0` 的 `Yes`/`No` 与 Eq. (13)/(14) 物理态互置 [pdf:p8 Fig. 4]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产 | 内容 | 回查要点 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract | 题录、作者单位与摘要 | 软件版本 |
| [pdf:p2] | Sec. 1 | 商用与低成本文献综述 | 既有方案边界 |
| [pdf:p3] | Sec. 1–2, Fig. 1 | NI RIO 与五步流程图 | 步长/定点闭环 |
| [pdf:p4] | Fig. 2, Table 1 | 电路图与 Buck 规格 | 右侧 `R_C` 印字 |
| [pdf:p5] | Tables 2–4, Eq. (1)–(2) | VSI/无源表与 Buck 态 1–2 | 无源与寄生参数 |
| [pdf:p6] | Eq. (3)–(8) | Buck 态 3 与 VSI 方程 | 理想假设与推导 |
| [pdf:p7] | Table 5, Eq. (9)–(11), Fig. 3 | 8 矢量表与前向欧拉 | 矢量映射 |
| [pdf:p8] | Eq. (12)–(14), Fig. 4 | Buck 差分式与流程图 | `iL(k)<=0` 分支 |
| [pdf:p9] | Fig. 5–6, Sec. 2.4 | 离散框图与主流程 | 常量与 200 ns |
| [pdf:p10] | Fig. 7, Sec. 2.5 | 离线框图与面板 | 实填值与 `VD=0` |
| [pdf:p11] | Fig. 8–9 | DSP 块与流水线时序 | 32/33 位定点 |
| [pdf:p12] | Fig. 10–12 | DAC、周期计与主 VI | `Mod4/AO0` 与 M4 |
| [pdf:p13] | Table 6, Fig. 13 | 实测表、硬件与面板 | `Loop Rate=6`, `NI6292` |
| [pdf:p14] | Fig. 14–15, Table 7 | Buck 曲线与 MAE 表 | 唯一量化误差表 |
| [pdf:p15] | Fig. 16–17 | VSI 曲线与 Buck 示波器 | 稳态与刻度 |
| [pdf:p16] | Fig. 18–19 | 4 µs 光标与 VSI 阶跃 | `Δ4.000µs` 实测 |
| [pdf:p17] | Fig. 20, Table 8 | 纹波、MyRIO 与价格 | 单价与 20 kHz |
| [pdf:p18] | Sec. 4, Refs [1]–[9] | 局限、展望与引文 | 多开关局限 |
| [pdf:p19] | Refs [10]–[26] | 后 17 引文与版权 | 定点 [23][26] |
