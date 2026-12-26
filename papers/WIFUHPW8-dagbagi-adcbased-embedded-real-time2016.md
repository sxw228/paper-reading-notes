# ADC-Based Embedded Real-Time Simulator of a Power Converter Implemented in a Low-Cost FPGA: Application to a Fault-Tolerant Control of a Grid-Connected Voltage-Source Rectifier

**作者**：Mohamed Dagbagi, Asma Hemdani, Lahoucine Idkhajine, Mohamed Wissem Naouar, Eric Monmasson, Ilhem Slama-Belkhodja
**出处**：IEEE Transactions on Industrial Electronics, Vol. 63, No. 2, Feb. 2016
**年份**：2016
**DOI**：10.1109/tie.2015.2491883
**Zotero key**：WIFUHPW8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：将变流器嵌入式实时（RT）仿真器 IP 与数字控制器同片部署于低成本 FPGA，以支撑闭环估计、容错控制与健康监测 [pdf:p1–p2 Sec.I]。矛盾在于开关级动态需亚微秒步长（Ts < 1 μs）而低成本 FPGA 资源受限；本文针对并网三相两电平电压源整流器（VSR）电流传感容错，设计伴随离散电路（ADC）嵌入式 RT 仿真器 [pdf:p1–p2 Sec.I]、[pdf:p4 Sec.IV]。
- **方法机制**：
  1. **四类约束与四阶段流程**：划分时序、模块化、算法与硬件约束，建 5 级 IP 库（Fig. 1，电磁与开关共享坐标变换）及“规格→算法→FPGA 实现与时序面积评估→HIL 与实验”四阶段规范（Fig. 2）[pdf:p3–p4 Sec.II–III]。
  2. **阻尼 ADC 与离线求逆**：6 组 IGBT 与二极管逐器件建模（导通等效 Lsw，关断等效 Csw 串阻尼 Rsw 抑振荡）；后向欧拉离散并令通断电导相等，使 5×5 MNA 矩阵 H 开关状态无关，离线求 H⁻¹ 免在线求逆 [pdf:p6–p8 Sec.IV-2]。
  3. **双仿真器估流容错**：VSR 仿真器由开关信号 S(a,b,c)、实测 Vdc 与 îg 算线电压 vL，RL 仿真器结合 vg 递推 îg；故障时切入直接滑模功率控制（DSMPC）维持 Vdc 稳定与单位功率因数 [pdf:p5–p6 Fig.3–4]、[pdf:p10 Fig.15–16]。
  4. **全硬件定点流水与 A³ 复用**：全模块由硬件数据通路加 FSM 实现（未用 ARM 核），采用标幺定点（控制器 20Q12、仿真器 32Q28），级间插寄存器流水并按 A³ 复用 32 位乘法器折中 DSP 与延时 [pdf:p5–p6 Sec.IV-1]、[pdf:p8–p9 Sec.IV-3]。
- **精确边界条件**：
  - **已验证范围**：20 kVA 三相两电平 VSR（Vdc*=200 V 整流与 190 V 二极管整流）、fsw_max=20 kHz、Ts=500 ns 在 XC7Z020（100 MHz）上的离线仿真、ChipScope 闭环 HIL 与 5 步实验（投切载与传感切换）[pdf:p4–p5 Sec.IV-1]、[pdf:p8–p10 Sec.IV-2–4]。
  - **显式前置条件**：Ts ≤ (100·fsw_max)⁻¹、Ts ≤ τmin/10、Tc < Ts [pdf:p3–p4 Fig.2]；Eq. 6 恒电导约束 [pdf:p8 Eq.6]；外部故障切换信号与已知 RL、电压传感 [pdf:p4–p6 Fig.3]、[pdf:p10 Sec.IV-4]。
  - **本文未涵盖或未报告**：故障检测算法（显式排除，实验人工切换）[pdf:p4 Sec.IV]、[pdf:p10 Sec.IV-4]；死区建模、参数变化与在线辨识、ARM 软件 MPC（后续工作）[pdf:p5 Sec.IV-1]、[pdf:p11 Sec.V]；ADC 参数解析整定（手工整定）[pdf:p8 Sec.IV-2]；估计电流定量误差（RMSE、MAE、THD；Fig. 2 仅标 5% 容差，正文仅波形叠加）[pdf:p4 Fig.2]、[pdf:p8–p10 Fig.9–16]；fmax、BRAM、功耗、HIL 被控对象仿真器板卡与资源、PI 增益、滞环带宽及实测开关频率 [pdf:p5–p6 Table I]、[pdf:p9 Sec.IV-3–4]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - RL 后向欧拉 [pdf:p6 Eq.1]：$i_{gk}[k]=a_1(v_{gk}[k]-v_{Lk}[k])+a_2 i_{gk}[k-1]$（$a_1=\frac{T_s}{T_s R+L}$，$a_2=\frac{L}{T_s R+L}$，$k\in\{a,b,c\}$）。
  - ADC 恒电导 [pdf:p7–p8 Eq.2–3,6]：$G_{\text{ON}}=\frac{T_s}{L_{sw}}$，$G_{\text{OFF}}=\frac{C_{sw}}{R_{sw}C_{sw}+T_s}$，$R_{sw}=\frac{L_{sw}}{T_s}-\frac{T_s}{C_{sw}}$。
  - MNA 与更新律 [pdf:p7 Eq.4–5 Fig.6c]：$x[k]=[v_0,v_{La},v_{Lb},v_{Lc},i_{dc}]^T=H^{-1}b[k]$；ON 态 $J_m[k]=-i_m[k-1]$、$i_m[k]=G_m v_m[k]+i_m[k-1]$；OFF 态 $J_m[k]=G_m v_m[k-1]$、$i_m[k]=G_m v_m[k]-J_m[k]$（6 组器件）。
  - 实时判据 [pdf:p4 Fig.2]：$T_s\le(100 f_{sw}^{\max})^{-1}$，$T_s\le\tau_{\min}/10$，$T_c=\text{latency}\cdot f_{clock}^{-1}<T_s$。
- **实验配置**：电网 230 V、50 Hz→自耦变→RL（0.8 Ω、20 mH）→20 kVA 两电平 VSR→直流电容（1100 μF、800 V）→接触器与负载（100 Ω、2.5 A）[pdf:p4–p5 Sec.IV-1]、[pdf:p10 Fig.13]。ZedBoard XC7Z020（53,200 LUT、106,400 FF、13,300 Slice、220 DSP48E1、560 KB RAM、双 12 位 1 MSPS XADC），100 MHz；外置多路开关分 3 对采 6 路（iga,b,c, vga,b, Vdc），转换 1.18 μs、周期 2 μs [pdf:p5–p6 Fig.5]。三速率：DSMPC 50 μs（Tustin PI、CORDIC tan⁻¹、dq 滞环）、XADC 2 μs、双仿真器 500 ns；基准 563 V 与 4 A；ADC 参数 Rsw=7.5 Ω、Lsw=160 μH、Csw=1.6 nF；离线 MATLAB Simulink，HIL 用 ChipScope [pdf:p5–p9 Sec.IV]。

| 模块（XC7Z020，100 MHz） | 延时 | 耗时 | DSP48E1 | LUT | FF | 周期 | 证据 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| VSR 仿真器 | 28 | 280 ns | 180 (81.81%) | 3,982 (7.5%) | 6,410 (6.02%) | 500 ns | [pdf:p6 Table I]、[pdf:p9] |
| 三相 RL 仿真器 | 15 | 150 ns | 4（1×32位乘） | 2 (0.003%) | 15 (0.014%) | 500 ns | [pdf:p6 Sec.IV-1] |
| 仿真器串行合计 | 43 | 430 ns | — | — | — | 500 ns | [pdf:p9 Fig.11] |
| DSMPC 关键路径 | 42 | 420 ns | 7 (3.18%) | 1,336 (2.51%) | 1,034 (0.97%) | 50 μs | [pdf:p5–p6 Table I] |
| ├ 子模块（Table I） | PI 8、θdq 20、abc-dq 16、扇区 1、滞环 4、表 2 | 80、200、160、10、40、20 ns | 未单列 | 未单列 | 未单列 | 50 μs | [pdf:p6 Table I] |
| XADC 控制标度 | 未报告 | 转换 1.18 μs | 未单列 | 39 (0.07%) | 197 (0.18%) | 2 μs | [pdf:p6 Sec.IV-1] |
| **整系统总计** | — | 满足约束 | **84.54%**（/220） | **11%** | **9%** | Slice **19.68%** | [pdf:p6 Table I]、[pdf:p9] |

> **原稿口径微差**：① 分项合计 191 DSP（86.82%）、5,359 LUT（10.07%）、7,656 FF（7.20%），且 [pdf:p9 Sec.IV-3] 另述 VSR 用 44 个 32 位乘法器执行 88 次乘法（折 176 DSP），而整系统报告及 Table I 为 84.54% DSP（约 186）、11% LUT、9% FF、19.68% Slice [pdf:p5–p6 Table I]、[pdf:p9 Sec.IV-3]。② [pdf:p9 Sec.IV-3] 述 Fig. 10 误引式 (3)（实为 Eq. 5）；Eq. 5 首元印作 3(Gt+GD) [pdf:p7 Eq.5]；[pdf:p8 Sec.IV-2] 称 Fig. 9 含 vga 但原图仅绘 Vdc 及图例标 Emulated 与 Estimated 的电流；[pdf:p9 Sec.IV-4] Step 1 述负载断开，而 Fig. 14 标有 "Load Connection" [pdf:p10 Fig.14]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1 首页] | 题名、Abstract、Nomenclature、Sec.I | 题名、6 作者、DOI、符号表与引言 | 核对题录与立论背景 |
| [pdf:p2 综述] | Sec.I（续） | 行为模型与 ADC 综述、HIL 成本瓶颈 | 查证 ADC 定位与动机 |
| [pdf:p3 IP库] | Fig.1、Sec.II | **Fig. 1** 5 级 IP 库；四类约束详述 | 核查 IP 分层与步长依据 |
| [pdf:p4 流程] | Fig.2、Sec.III、IV-1 | **Fig. 2** 四阶段流程与约束式；主电路参数 | 直读 5% 容差与规格 |
| [pdf:p5 控制] | Fig.3–4、IV-1(a)(b) | **Fig. 3** 含故障切换总框图；**Fig. 4** DSMPC | 核查接线与控制器资源 |
| [pdf:p6 表I] | Table I、Fig.5、Eq.1 | **Table I** 图片表；**Fig. 5** XADC；Eq. 1 | **必看**：Table I 无文本层 |
| [pdf:p7 ADC] | Fig.6–7、Eq.2–5 | **Fig. 6** VSR 与 ADC 更新；**Fig. 7** RL A³；Eq. 5 | **必看**：查 Fig. 6c 与 Eq. 5 |
| [pdf:p8 离线] | Eq.6、Fig.8–9 | 恒电导 Eq. 6、ADC 参数；开关与投载波形 | 核对参数与 Fig. 9 微差 |
| [pdf:p9 HIL] | Fig.10–12、IV-3–4 | **Fig. 10** x[k] A³ 与 FSM；**Fig. 11** 时序；HIL | **必看**：查 430 ns 排程 |
| [pdf:p10 实验] | Fig.13–17、IV-4(b), V | **Fig. 13** 实验台；**Fig. 14–17** 实测与开关波形 | **必看**：查实验台与瞬态 |
| [pdf:p11 结论] | Sec.V（续）、Refs 1–32 | 结论、后续工作（死区、辨识、ARM MPC）与文献 | 核对边界及核心参考文献 |
| [pdf:p12 简历] | Authors' Biographies | 6 位作者照片与简历 | 核实作者背景与单位 |
