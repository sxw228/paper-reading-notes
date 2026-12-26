# A Novel Decoupling Control Approach for Improving Dynamic Performance and Stability of Multiple Grid-Connected Converters

**作者**：Yonglei Zhang, Xibo Yuan, Xiaojie Wu
**出处**：IEEE Transactions on Industrial Electronics, Vol. 69, No. 9, pp. 8613–8624
**年份**：2022
**DOI**：10.1109/tie.2021.3116556
**Zotero key**：8ZJNQ5IW
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
$n$ 台并网变流器经升压变压器并联接入弱电网时，等效电网阻抗被放大 $n$ 倍，被控对象为非对角多变量耦合导纳矩阵 [pdf:p1 Sec. I]、[pdf:p3 Eq. (2)]。在常规独立电流环控制下（各机共用相同调节器 $G_{\text{reg}}(s)$），每台变流器电流既受自身环路调节又受他机环路扰动 [pdf:p3 Sec. II]、[pdf:p4 Sec. III-B]：按单机滤波电感 $L$ 整定参数（方法 I）会导致和电流环带宽骤降、低次谐波多且动态慢；按放大后阻抗 $L+nL_g$ 提高增益（方法 II）则引发差电流环失稳与高频交互振荡（即使无 $LC$/$LCL$ 滤波器亦然）[pdf:p1 Sec. I]、[pdf:p4–p5 Sec. III-C, Fig. 3]。本文目标是在不改动硬件电路的前提下，消除多机电流环耦合，同时提升控制带宽与稳定性 [pdf:p1 Abstract]、[pdf:p2 Sec. I]。

### 方法机制（和差坐标多变量解耦控制）
在前期和差（Summation Difference, SD）坐标变换建模 [23] 基础上，本文直接在 SD 坐标系内执行闭环电流控制 [pdf:p2 Sec. I]、[pdf:p5–p6 Sec. IV-A]：
1. **正向 SD 变换**：以 $n\times n$ 矩阵 $T_{\text{SD}}$ 将各机电流参考值与采样值映射为 1 个和电流 $i_{\text{sum}}=\sum_{k=1}^n i_k$（并网总电流）与 $n-1$ 个差电流 $i_{1mk}=i_1-i_k$（机间耦合）[pdf:p3 Eqs. (3)–(4)]、[pdf:p6 Fig. 4]，从而将原非对角对象严格对角化为和通道 $Y_{\text{sum}}(s)=1/(Z_L+nZ_g)$ 与 $n-1$ 个相同差通道 $Y_{\text{dif}}(s)=1/Z_L$ [pdf:p4 Eq. (7)]。
2. **独立单变量控制**：对和电流与各差电流分别做 $abc/dq$ 变换（相位 $\theta$ 由采样 $u_{gab},u_{gbc}$ 的 PLL 提供），独立配置 PI 调节器与交叉解耦项：和环采用 $PI_{\text{sum}}$（按 $L+nL_g$ 整定，解耦项 $\omega(L+nL_g)$），差环采用 $PI_{\text{dif}}$（按 $L$ 整定，解耦项 $\omega L$）[pdf:p6 Fig. 4, Eq. (14)]。任意台数 $n$ 均可仅用经典单变量控制理论整定 [pdf:p1 Abstract]、[pdf:p6 Sec. IV-A]。
3. **逆 SD 变换与实现架构**：各通道 $dq/abc$ 输出经逆矩阵 $T_{\text{ISD}}$ 还原为各机参考电压 $u_1\text{–}u_n$ 并送入 SVPWM [pdf:p4 Eq. (5)]、[pdf:p6 Fig. 4, Eq. (13)]。同地安装且台数不大时用单台 DSP/FPGA 集中控制；异地分散安装时采用主从架构（主控和电流、从控差电流）加 EtherCAT/高速光纤（数十 Mbps）以保证单控制周期同步完成 [pdf:p7 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：4 台 2 kW 三相两电平 L 型滤波并网变流器实验样机（强弱网 $L_g=5\text{ mH}$、等效 $20\text{ mH}$，单 DSP 集中控制），验证稳态电流/THD、各机不等功率运行（直流电压 310/320/340/360 V）及无功电流阶跃动态 [pdf:p7–p10 Sec. V-A, V-B, Figs. 6–12]；仿真验证 $L_g=1\text{–}6\text{ mH}$ 变化动态与 30° 电网相位跳变恢复 [pdf:p9–p10 Sec. V-C, V-D, Figs. 13–14]。
- **显式前置条件**：(1) 各机滤波电感 $Z_L$ 须相同或非常接近（作者明言不一致时当前无法解耦）[pdf:p3 Sec. II]、[pdf:p11 Sec. VI-4]；(2) 电网呈感性弱网阻抗，机间电缆阻抗并入各自 $Z_L$ [pdf:p2–p3 Sec. II]；(3) 各机控制周期与延时（$1.5T_s$）一致，且算法/通信须在单周期 $T_s$ 内完成 [pdf:p4–p5 Sec. III-B, III-C]、[pdf:p7 Sec. IV-C]。
- **本文未涵盖或未报告**：未实验/仿真验证 $LC$/$LCL$ 滤波器（仅定性提及可加阻尼环）、异构滤波器参数、主从实际通信延时、三相不平衡负序环、单相 PR 改造及共直流母线零序环流抑制 [pdf:p6 Sec. IV-A]、[pdf:p10–p11 Sec. VI]；未报告仿真软件、PLL 参数、实验积分增益 $k_i$ 数值与 DSP 实测耗时 [pdf:p8–p10 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿笔误注记
- **自然坐标耦合模型** [pdf:p3 Eqs. (1)–(2)]：$u_{\text{pcc}}(s)=\bigl(\sum_{k=1}^n u_k/Z_L + u_g/Z_g\bigr)/\bigl(n/Z_L+1/Z_g\bigr)$；$I(s)=Y(s)(U(s)-u_g(s)E)$，对角元 $Y_1=\frac{Z_L+(n-1)Z_g}{Z_L(Z_L+nZ_g)}$，非对角元 $Y_2=\frac{-Z_g}{Z_L(Z_L+nZ_g)}$。
- **SD 正/逆变换与解耦对象** [pdf:p3–p4 Eqs. (3)–(7)]：$T_{\text{SD}}$ 首行全 1，第 $k$ 行（$k\ge 2$）仅第 1 列为 1、第 $k$ 列为 $-1$；逆矩阵 $T_{\text{ISD}}=\frac{1}{n}[a_{ij}]$，首行与首列全 1，其余对角元 $1-n$、非对角元 1。变换后得对角模型 $I_{\text{SD}}(s)=\mathrm{diag}(Y_{\text{sum}},Y_{\text{dif}},\dots,Y_{\text{dif}})\cdot[u_{\text{sum}}-nu_g,u_{1m2},\dots,u_{1mn}]^\text{T}$，其中 $Y_{\text{sum}}=1/(Z_L+nZ_g)$，$Y_{\text{dif}}=1/Z_L$。
- **调节器整定式** [pdf:p5 Eqs. (11)–(12)]、[pdf:p6 Eqs. (13)–(14)]：常规方法 I 为 $k_{p\text{I}}=L/(3T_s), k_{i\text{I}}=R_L/(3T_s)$；方法 II 为 $k_{p\text{II}}=(L+nL_g)/(3T_s), k_{i\text{II}}=(R_L+nR_g)/(3T_s)$（延时 $1.5T_s$）；所提 SD 解耦控制为 $k_{p\_\text{sum}}=(L+nL_g)/(3T_s), k_{p\_\text{dif}}=L/(3T_s)$（未单列 $k_i$ 式），各机参考电压 $U=T_{\text{ISD}}U_{\text{SD}}$。
- **原稿排版/引用笔误中性注记**：[pdf:p4 Eq. (6)] 中间步存在印刷笔误（输入末行印作 $u_n-u_n$，展开首行印作 $(Y_1+nY_2)(\dots+nu_g)$，末行印作 $(Y_1+Y_2)(u_1+u_n)$），但 [pdf:p4 Eq. (7)] 结论正确；[pdf:p4] 正文误引 “(1)” 与 “(7) into (6)”（实对应 (2) 与 (8) 代入 (7)）；[pdf:p6 Fig. 4] 差环绘有 $u_{gd}$ 前馈且和环标作 $u_{gd}$；[pdf:p7 Sec. V-A] 误指 “Fig. 4(b)”（实为 Fig. 6(b)）；[pdf:p8 Table III] 右栏符号列错位（1.8 mH 滤波电感印作 `Zg`，470 μF 直流电容印作 `L`）；[pdf:p8 Sec. V-B] 称 $k_{p\_\text{sum}}=130, k_{p\_\text{dif}}=20$ 由 “(8)” 算得（实对应 Eq. (14)，理论值为 145.3 与 12）。

### 实验平台与系统参数（核验自 Table II & Table III 原图）
- **硬件样机**：4 台并联 2 kW 三相两电平变流器，IPM 为 PM50RL1A120（1200 V / 50 A）；单片 TMS320F28377D DSP（24 路 PWM、14 路采样；每机 1 直流压 + 2 电流传感器，公共 2 交流压传感器）[pdf:p7–p8 Sec. V-A, Table III]。
- **电气参数**：三相电网 190 V；直流电压 320 V（不等功率实验设 310/320/340/360 V），直流电容 470 μF，每台 50 Ω 直流负载；滤波电感标称 2×1 mH、饱和后实测 $L=1.8\text{ mH}$（2×0.9 mH），Bode 参数 $Z_L=63\text{ m}\Omega+j(\omega\times 1.8\text{ mH})$；电网电感 $L_g=5\text{ mH}$（4 机等效 20 mH），Bode 参数 $Z_g=96\text{ m}\Omega+(\omega\times 5.0\text{ mH})$（原表漏印 $j$）；开关与控制频率 $f=20\text{ kHz}$（$T_s=50\ \mu\text{s}$）[pdf:p5 Table II]、[pdf:p7–p9 Sec. V-A, V-B, Table III]。

### 核心定量对比表（Bode + 4 机实验 + 仿真）
| 工况 / 方法 | 比例增益 | Bode 带宽 / 相位裕度 | #1 机 A 相 THD | 振荡与动态响应 | 定位 |
|---|---|---|---|---|---|
| 常规 Case I（方法 I） | $k_p=12$ | 和环 591.7 rad/s（均稳定） | 5.34% | 无高频振荡，低次谐波多；$i_q$ 阶跃（0→−10 A）近 10 ms | [pdf:p5 Fig. 3(a)]、[pdf:p8–p9 Figs. 7–8, 10] |
| 常规 Case II（折中） | $k_p=20$ | 原文未报告 | 4.50% | 低次谐波仍较多；$i_q$ 阶跃响应近 10 ms | [pdf:p8–p9 Sec. V-B, Figs. 7–8, 10] |
| 常规 Case III（高增益） | $k_p=28$ | 方法 II 差环失稳（未报值） | 7.17%（Fig. 8(c) 标值） | 出现约 3.3 kHz 高频交互振荡；$i_q$ 阶跃近 10 ms | [pdf:p5 Fig. 3(b)]、[pdf:p8–p9 Figs. 7–8, 10] |
| **所提 SD 解耦控制** | $k_{p\_\text{sum}}=130,\ k_{p\_\text{dif}}=20$ | 和/差环一致：14,951 rad/s，61.4° | **2.87%** | 1–10 kHz 无振荡（仅 20 kHz 开关次附近）；$i_q$ 阶跃 $\le 3\text{ ms}$ | [pdf:p6–p7 Fig. 5]、[pdf:p8–p9 Figs. 9–10] |
| 仿真（变 $L_g$ / 相位跳变） | 所提 vs 常规 | — | 原文未报告 | $L_g=1\text{–}6\text{ mH}$ 响应快于常规；30° 相位跳变 20 ms 内恢复 | [pdf:p9–p10 Sec. V-C, V-D, Figs. 13–14] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与核心资产 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名、Abstract、Sec. I | 元数据、弱网放大效应与 MIMO/阻抗法综述 | 核对作者、基金、日期与问题界定 |
| [pdf:p2 Table I/Fig. 1] | **Table I**（图）、**Fig. 1**、Sec. I–II | 四类现有方法对比（Table I）；$n$ 机并联一次电路（Fig. 1）；与 [23] 区别 | 核查 Table I（文本层空）与一次拓扑 |
| [pdf:p3 Eqs. (1)–(4)] | Sec. II–III-A、**Eqs. (1)–(4)** | PCC 电压式 (1)、耦合导纳矩阵 (2)、$T_{\text{SD}}$ (3) 及和/差电流定义 (4) | 核对 $Y_1,Y_2$ 与 $T_{\text{SD}}$ 结构 |
| [pdf:p4 Eqs. (5)–(10)] | Sec. III-A–III-C、**Eqs. (5)–(10)**、**Fig. 2** | $T_{\text{ISD}}$ (5)、SD 对角化 (6)–(7)、常规控制 SD 闭环框图（Fig. 2）与传函 (8)–(10) | 核实 Eq. (6) 原稿笔误与常规控制矛盾 |
| [pdf:p5 Table II/Fig. 3] | **Table II**（图）、**Eqs. (11)–(12)**、**Fig. 3** | Bode 参数（Table II）；常规两类整定式 (11)–(12)；方法 I/II Bode 图（Fig. 3） | 核查 Table II（文本层空）与 Bode 曲线 |
| [pdf:p6 Fig. 4] | **Fig. 4**、**Eqs. (13)–(14)**、Sec. IV-A | 所提 SD 解耦控制框图（Fig. 4）、逆变换 (13)、PI 比例增益式 (14) | 核查 Fig. 4 解耦项、前馈标号与 SVPWM |
| [pdf:p7 Figs. 5–6] | **Fig. 5**、**Fig. 6**、Sec. IV-B–V-A | 所提法 Bode 图（Fig. 5）；矢量控制类比；单机/主从通信架构；样机照（Fig. 6） | 核对 Fig. 5 重合曲线与样机硬件布局 |
| [pdf:p8 Fig. 7/Table III] | **Fig. 7**、**Table III**（图）、Sec. V-A–V-B | 常规三工况 A 相电流波形（Fig. 7）；实验参数表（Table III）；增益选取 | 核查 Table III（文本层空且符号错位）与 3.3 kHz 振荡 |
| [pdf:p9 Figs. 8–10] | **Fig. 8**、**Fig. 9**、**Fig. 10**、Sec. V-B–V-C | 常规三工况频谱（Fig. 8）；所提法稳态波形与频谱（Fig. 9）；$i_q$ 阶跃对比（Fig. 10） | 核对 Fig. 8(c) 7.17% THD、Fig. 9 与 Fig. 10 |
| [pdf:p10 Figs. 11–14] | **Fig. 11**–**Fig. 14**、Sec. V-C–VI | 所提法动态（Fig. 11）与不等功率波形（Fig. 12）；变 $L_g$（Fig. 13）与 30° 跳变仿真（Fig. 14） | 核查不等功率稳态、变 $L_g$ 与相位跳变恢复 |
| [pdf:p11 Sec. VI–VII] | Sec. VI、Sec. VII、References [1]–[23] | 不平衡/单相/共母线/异构滤波器讨论、结论与 23 篇参考文献 | 核查适用边界、未来工作与 [23] 引文 |
| [pdf:p12 Biographies] | Authors' Biographies | 三位作者学术履历与研究方向 | 核对作者机构与背景 |
