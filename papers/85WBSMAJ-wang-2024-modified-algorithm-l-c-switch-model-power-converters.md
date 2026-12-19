# A Modified Algorithm for the L/C-based Switch Model of Power Converters in Real-Time Simulation Based on FPGA

**作者**：Can Wang, Qinsheng Wang, Haowen Weng, and Xuewei Pan
**出处**：IEEE Transactions on Industry Applications, Vol. 60, No. 5, pp. 7030–7037
**年份**：2024
**DOI**：10.1109/TIA.2024.3407031
**Zotero key**：85WBSMAJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与定位**：系统级 HIL 实时仿真常采用固定导纳 L/C-based associated discrete circuit（ADC）模型以避免重构导纳矩阵，但引入虚拟功率损耗（virtual power loss）与开关振荡，且随开关频率升高恶化 [pdf:p1 Sec. I]。本文在 ICEMS 2023 会议版（ref [26]）基础上剖析数值损耗根源，并给出低开销 FPGA 复用架构与资源评估 [pdf:p1 脚注] [pdf:p2 Sec. I]。
- **损耗机理**：以两电平 VSC 桥臂为例，关断切开通瞬间，常规 ADC 递推式代入 $(\alpha=0,\beta=1)$ 与前拍零电流得 $I_h(t)=0$，与稳态 $i_L(t)$ 相差开通初始误差 $i_L(t)$；开通切关断产生误差 $-Y_s U_{dc}(t)$ [pdf:p3 Sec. III-A]。多步收敛直接引发虚拟损耗与振荡，仅调 $L_{switch}/C_{switch}$ 无法根除 [pdf:p3 Sec. III-A]。
- **IEM 算法**：仅在开关切换时刻 $t$，用邻接滤波电感/电容在 $t-\Delta t$ 的电流或电压近似当前稳态值，直接覆写开关历史电流源 $I_h(t)$ 以跳过收敛过程 [pdf:p3–p4 Sec. III-B]。算法依赖小步长下无源元件近似独立源假设，要求 $L_f \gg L_{switch}$ 且 $C_f \gg C_{switch}$ [pdf:p4 Eq. (14)]。
- **FPGA 复用架构**：采用 6 状态单精度浮点 FSM（每浮点单元耗 2 DSP48 及若干 LUT） [pdf:p4 Sec. III-C]。State 3 并行流水计算 $B I_{temp}^n$ 与 $C I_{temp}^n$；将减法拆为乘 $-1$ 加加法，其余步及 IEM 项（$h_{on}I_b^n, h_{off}V_b^n$）排入 State 2/4/5/6 复用 State 3 空闲乘加器，关键路径仅含单浮点单元，使 IEM 仅增 State 6 共 1 周期且 DSP48/BRAM 零增加 [pdf:p4–p5 Sec. III-C, Fig. 5–6, Table II–III]。
- **验证边界与未报告项**：
  - **已验证对象**：XC7K325T 平台验证两电平 VSC、三电平 VSC（ref [28] T-type）与 Boost（Sec. IV-B/Fig. 12 亦称 DC chopper），以 MATLAB/Simulink SimPowerSystems 理想开关为基准 [pdf:p5–p7 Sec. IV]。
  - **前提约束**：面向系统级理想开关，要求各开关导通/关断存在满足 Eq. (14) 的串联/并联无源支路 [pdf:p1 Sec. I] [pdf:p4 Sec. III-B] [pdf:p6 Sec. IV-A]；未涵盖自然换流死区、器件开关损耗或无邻接大容量无源元件拓扑。
  - **原文未报告项**：FPGA 时钟频率、单步耗时、支路数 $b$、$L_{switch}/C_{switch}$（或 $Y_s$）数值、负载参数、三电平/Boost 电路参数、Table V 对应拓扑与载波频率，以及波形误差定量指标 [pdf:p4–p7 Sec. III-C–IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - **ADC 系数（Table I，后向欧拉形式）**：L / Switch on 取 $Y_b=\Delta t/L$（$\Delta t/L_{switch}$）、$\alpha=0,\beta=1$；C / Switch off 取 $Y_b=C/\Delta t$（$C_{switch}/\Delta t$）、$\alpha=-1,\beta=0$ [pdf:p2 Table I]。
  - **并行求解与递推**：$I_h(t)=\alpha Y_b V_b(t-\Delta t)+\beta I_b(t-\Delta t)$ [pdf:p2 Eq. (1)]；$I_{temp}=I_h+I_s$，$V_b=B I_{temp}$（$B=-A^T Y_n^{-1} A$）与 $I_b=C I_{temp}$（$C=Y_b B+E$）并行计算 [pdf:p2 Eq. (3), (6)–(7)]；$I_h(t+\Delta t)=(\alpha+\beta)I_b(t)-\alpha I_{temp}(t)$ [pdf:p2 Eq. (8)]。
  - **IEM 修正**：关断 $I_h(t)=h_{off} V_{b\_modified}(t-\Delta t)$、导通 $I_h(t)=h_{on} I_{b\_modified}(t-\Delta t)$（$h_{on}$ 取决于串联支路方向，$h_{off}$ 取决于并联支路方向与 $Y_s$） [pdf:p4 Eq. (13)]；两电平上下臂关断取 $-Y_s U_{dc}(t-\Delta t)$，导通上臂 $+i_L(t-\Delta t)$、下臂 $-i_L(t-\Delta t)$ [pdf:p4 Eq. (12)]；约束 $L_f \gg L_{switch}, C_f \gg C_{switch}$ [pdf:p4 Eq. (14)]。
- **平台与参数**：Xilinx Kintex-7 XC7K325T（ALINX 板卡 + USB 下载器 + DA 模块 + 示波器）；Table IV：$V_{dc}=700$ V，$V_{ac}=220$ V（RMS），$f=50$ Hz，$L_f=1.5$ mH，$C_f=60$ $\mu$F，$C_{dc}=10000$ $\mu$F，载波 10 kHz，步长 $1$ $\mu$s [pdf:p5 Sec. IV, Fig. 7, Table IV]。

| 指标 | 条件 / 备注 | 无 IEM（常规 ADC） | 有 IEM（本文） | 来源 |
|---|---|---|---|---|
| FSM 周期数 | State 1–6：1, 1, $b+1$, 1, 1, 1 | $b+5$（据“仅增 1 周期”） | $b+6$（+1 cycle） | [pdf:p5 Table II] |
| Register / LUT | XC7K325T 两电平（总 407600 / 203800） | 15753 (3.9%) / 23731 (11.6%) | 15782 (3.9%, +29) / 24457 (12.0%, +726) | [pdf:p5 Table III] |
| RAM / DSP48 | XC7K325T 两电平（总 445 / 840） | 31 (7.0%) / 128 (15.2%) | 31 (7.0%, +0) / 128 (15.2%, +0) | [pdf:p5 Table III] |
| 步长虚拟损耗 | 500 ns / 1 $\mu$s / 1.5 $\mu$s（拓扑未注明） | 19.84% / 33.21% / 42.84% | 0.10% / 0.19% / 0.27% | [pdf:p7 Table V] |
| 载波频率扫描 | 2–20 kHz，3 拓扑（仅曲线图） | 随频率升至约 50%–75% | 全部 <0.3% 且近似平坦 | [pdf:p7 Fig. 12] |

- **口径注记**：① Sec. IV-A/Fig. 11 称 `Boost converter`，Sec. IV-B/Fig. 12 称 `DC chopper`/`Dc chopper converter` [pdf:p6–p7 Sec. IV]；② Fig. 11(d)(f) CH1 档位同为 `2V` 且幅值相近，但纵轴分标 `vs(260V/div)` 与 `vs(650V/div)` [pdf:p7 Fig. 11]；③ Fig. 8(a)(b) 横轴分标 `20ms/div`（3 大格）与 `10ms/div`（6 格），均示约 60 ms [pdf:p5 Fig. 8]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 定位 | 内容摘要 | 回查场景 |
|---|---|---|---|
| [pdf:p1] | 题录、摘要、脚注、Sec. I | 完整题录（含 ICEMS 2023 扩展来源）、HIL 定位与虚拟损耗综述。 | 核对题录、基金与引文 [1]–[23]。 |
| [pdf:p2] | Sec. I–II、Fig. 1、Table I、Eq. (1)–(8) | 既有 ADC 评述、等效电路、离散系数与 $V_b/I_b$ 并行矩阵算法。 | 核对离散系数与 $B/C/I_h$ 公式。 |
| [pdf:p3] | Fig. 2–4、Sec. III-A/B、Eq. (9)–(11) | 常规流程图、两电平桥臂 ADC 模型、初始误差推导与 IEM 示意。 | 核对初始误差推导及收敛原理。 |
| [pdf:p4] | Eq. (12)–(14)、Sec. III-C、Fig. 5–6 | IEM 方程与约束、6 状态 DSP 复用 FSM（Fig. 5 紫/蓝/橙图例及 State 2–6 左侧文字未印出）及 State 3 流水线。 | 复现 6 状态流（含 $I_h^{n+1/2}\to I_h^{n+1}$）与 DSP 复用。 |
| [pdf:p5] | Table II–IV、Sec. IV-A、Fig. 7–8 | 周期表、XC7K325T 资源、平台照片、变流器参数与两电平输出电压。 | 核对资源增量、平台与基准参数。 |
| [pdf:p6] | Fig. 9–10、Sec. IV-A/B | 两电平与三电平 VSC 理想开关/IEM/无 IEM 开关波形及局部放大。 | 核查开关振荡与 IEM 抑制效果。 |
| [pdf:p7] | Fig. 11–12、Table V、Sec. IV-B/V、Ref. [1]–[7] | Boost 波形、2–20 kHz 损耗曲线与 0–0.3% 插图、步长损耗表及结论。 | 核对频率/步长敏感性及 Fig. 11 标注。 |
| [pdf:p8] | References [8]–[29] | 完整参考文献，含前作 [26]、State 3 流水线 [27] 与 T-type [28]。 | 追溯前作 [26] 及文献 [24]–[29]。 |
