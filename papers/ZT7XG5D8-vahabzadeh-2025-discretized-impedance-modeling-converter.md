# Discretized Impedance-Based Modeling of Converter-Interfaced Energy Resources for State-Variable-Based Real-Time EMT Simulators

**作者**：Taleb Vahabzadeh, Seyyedmilad Ebrahimi, and Juri Jatskevich
**出处**：IEEE Open Journal of Power Electronics
**年份**：2025
**DOI**：10.1109/OJPEL.2024.3525019
**Zotero key**：ZT7XG5D8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：状态变量型（SV-based，如 Simscape Electrical、PLECS、OPAL-RT、Typhoon HIL）EMT 仿真受高状态数与固定步长制约 [pdf:p1–p2 Sec. I]。开关模型需极小步长；常规平均值模型（AVM）因单步长接口延迟受限发散；既有导纳法（ABM）以电流源/诺顿接感性外网需加虚拟缓冲支路，不减状态且增大刚性与误差 [pdf:p2–p3 Sec. I]、[pdf:p4–p6 Sec. III]。
- **方法机制（DIBM）**：面向两电平 SPWM 恒定 $V_{dc}$ 跟网型 VSC [pdf:p3–p7 Sec. II–III, Fig. 5]：
  1. **拉氏域导纳**：将滤波器与线性内环（RL+$dq$ PI、LCL+$\alpha\beta$ PR）化为端口导纳矩阵 [pdf:p3–p4 Sec. II, Fig. 1–3]。
  2. **梯形离散**：代入 $s\leftarrow\frac{2}{\Delta t}\frac{z-1}{z+1}$ 并逆 $z$ 变换，拆出常值电导与历史电流源，经伪逆 $[K_s]^\dagger$/$[T_{\alpha\beta}]^\dagger$ 映回 $abc$ 域 [pdf:p5–p6 Sec. III-A–B]。
  3. **戴维南接口**：对 $abc$ 电导求逆得常值阻抗 $Z_{abc}$ 与历史电压源 $e_{abc}(t)$，以耦合电阻和受控电压源与外网无延迟联立，省去缓冲支路并消去滤波器与内环状态 [pdf:p6–p7 Sec. III-C, Fig. 4, Table 1]。
  4. **非线性与延迟**：仅线性部分等效；PLL、坐标变换、功率外环与限流饱和留在时域离散式或标准 EMT 元件，免全局线性化与每步更新阻抗 [pdf:p12 Sec. V-B, Fig. 15]；$1.5T_s$ 数字控制延迟 $e^{-Ts}$ 可用 Padé 或时域元件建模 [pdf:p13 Sec. V-C]。
- **验证范围与边界**：
  - **已验证工况**：Simscape Electrical 与 OPAL-RT 5700（固定步长 `ode4`）验证 7 母线 20 VSC 阶跃、Bus 1 短路及 CPU 占用 [pdf:p7–p11 Sec. IV]，另以含混合 $\alpha\beta/dq$ 变换和 15 A 限流的单机 LCL-PR 验证故障切模式 [pdf:p12–p13 Sec. V-B]。
  - **假设与局限**：① 基于 AVM，不含高频开关纹波与开关暂态 [pdf:p13–p14 Sec. V-D]；② $V_{dc}=1$ kV 刚性恒定，无直流侧动态 [pdf:p7 Sec. IV]；③ 端口折叠隐藏内部变量（如 $v_{c,abc}$），适用于系统级而非元件设计 [pdf:p14 Sec. V-D]；④ 仅覆盖跟网型两电平 VSC，未验证构网型或多电平 [pdf:p3 Sec. II]。
  - **未报告项**：OPAL-RT 5700 CPU 型号/核数及 HIL I/O；Table 2 未单列开关模型 CPU 占用；$F_v$、PLL 参数及单机限流算例的故障/电网阻抗；Padé 仅做频域对比（Fig. 18），未报时域误差 [pdf:p7–p15 Sec. IV–V, App. D]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - **$dq$-PI+RL** [pdf:p3–p4 Eq. (1)–(8)]：$i_{dq}=A_{dq}v_{dq}+B_{dq}i_{dq}^{ref}$，$A_{dq}=\frac{s(F_v-1)}{D}I_2$，$B_{dq}=\frac{-sk_p-k_i}{D}I_2$，$D=s^2L_f+s(r_f-k_p)-k_i$（离散 Eq. (B1) [pdf:p14]）。
  - **$\alpha\beta$-PR+LCL** [pdf:p4 Eq. (9)–(16)]：$G_{PR}=\frac{s^2k_{PR1}+s(k_{PR2}+2\omega_ck_{PR1})+k_{PR1}\omega_0^2}{s^2+2\omega_cs+\omega_0^2}$，联立 LCL 得 5 阶导纳（连续 Eq. (A1)–(A2) [pdf:p14]；离散 Eq. (C1)–(C3) [pdf:p15]）。
  - **戴维南接口** [pdf:p5–p6 Eq. (17)–(34)]：$G_{dq}^{PI}=\frac{a_0}{c_0}I_2$、$G_{\alpha\beta}^{PR}=\frac{q_0}{w_0}I_2$ 映回 $abc$ 求逆得 $Z_{abc}^X=[G_{abc}^X]^{-1}$、$e_{abc}^X=-Z_{abc}^Xh_{abc}^X$，$v_{PCC,abc}=Z_{abc}^Xi_{VSC,abc}+e_{abc}^X$；电流参考由瞬时功率式求得 [pdf:p5 Eq. (21)]、[pdf:p6 Eq. (28)]。
  - **积分与延迟**：电感 $1/(j\omega L)$ 在 $0$–$0.5$ p.u. 对比欧拉、梯形与 2 阶 Gear，仅梯形全频段零相移且 A-稳定 [pdf:p11–p12 Table 3–4, Eq. (35), Fig. 14]；$T=1.5T_s$（$T_s=5$ µs）下 1/2 阶 Padé 匹配至 10/100 kHz [pdf:p13–p14 Eq. (36), Fig. 18]。
- **配置与参数** [pdf:p7–p8 Sec. IV, Fig. 6–7]、[pdf:p15 App. D]：Simscape Electrical 与 OPAL-RT 5700（`ode4`），基准 1 µs AVM。7 母线 20 VSC：网侧（Bus 1）400 Vrms、$j0.377$ Ω、60 Hz；4 台 $dq$-PI DER（Bus 4/6 各 2，初值 10 kW/0 kVAR）：1 kV、15 kVA、$L_f=5$ mH、$r_f=0.2$ Ω、$f_{sw}=10$ kHz、$k_p=33.29$、$k_i=433$；16 台 $\alpha\beta$-PR CPL（Bus 5/7 各 8，初值 5 kW/0 kVAR）：1 kV、10 kVA、$L_1=1$ mH、$L_2=57$ µH、$C=30.7$ µF、$r_{1,2,c}=0.1/0.05/0.3$ Ω（式记 $r_3$）、$k_{PR1}=0.4183$、$k_{PR2}=4600$、$\omega_{0,c}=377/0.5$ rad/s、$f_{sw}=5$ kHz；线路 $z_{12,13,23}=50+j189$ mΩ，$z_{17,24,25,36}=j3.8$ mΩ；负载 $z_{load1,7}=20\parallel j150.8$ Ω，$z_{load2,3,5}=20\parallel -j2650$ Ω。工况：① 0.6 s 阶跃（0.1 s CPL +1 kW；0.4 s DER +5 kW）[pdf:p7 Sec. IV-A]；② Bus 1 0.3 Ω 三相接地（150 ms 起 100 ms）[pdf:p8 Sec. IV-B]；③ 15 A 限流单机（5 kW/0 VAR，150 ms 故障 100 ms，限流 10.6 A RMS/2 kW）[pdf:p12 Sec. V-B]。
- **核心量化表**（状态数 [pdf:p7 Table 1]；误差 [pdf:p8–p10 Fig. 9–10, 12]、[pdf:p13 Fig. 17]；OPAL-RT CPU [pdf:p10 Table 2]、[pdf:p11 Sec. IV-C]）：

| 模型 | 状态 | 10 µs | 25 µs | 50 µs | 80 µs | 200 µs | 500 µs | 1000 µs | 误差与稳定边界（$v_{1a}$ 2-范数） |
|---|---|---|---|---|---|---|---|---|---|
| 开关 | 271 | — | — | — | — | — | — | — | 小步长基准（Table 2 未报 CPU） |
| AVM | 271 | 过载 | 过载 | 过载 | 93.5% | 无效 | 无效 | 无效 | $>80$ µs 骤降；85 µs 三工况均发散 |
| DIBM | 43 | 过载 | 79.5% | 38.4% | 25.6%（3.6×，引言称达 4×） | 9.6% | 3.8% | 2% | 200 µs 贴合；500 µs $<2\%$；稳至 500–1000 µs |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产 | 内容与回查指引 |
|---|---|---|
| [pdf:p1–p2] | 首页、Sec. I | 题录、DOI、SV/NA 机理及 AVM/DI-AVM/ABM 局限 |
| [pdf:p3–p4] | Fig. 1–3、Eq. (1)–(16) | 两电平 VSC、$dq$-PI/LCL-PR 框图与连续导纳 |
| [pdf:p5–p6] | Fig. 4、Eq. (17)–(34) | 梯形离散、历史源、功率外环与戴维南接口 |
| [pdf:p7] | Fig. 5、Table 1、Sec. IV | DIBM 流程图、状态数原表（271/271/43）与 `ode4` |
| [pdf:p8] | Fig. 6–7、Sec. IV-A–B | 7 母线 20 VSC 单线图与 PC/OPAL-RT 5700 实拍 |
| [pdf:p9–p10] | Fig. 8–12、Table 2 | 阶跃/故障波形（5–200 µs）、2-范数误差与 CPU 表 |
| [pdf:p11] | Fig. 13–14、Table 3–4 | 电感 4 种积分法则解析表（Eq. 35）与零相移图 |
| [pdf:p12–p13] | Fig. 15–17、Eq. (36) | 15 A 限流框图、故障波形与 $1.5T_s$ Padé 式 |
| [pdf:p14] | Fig. 18、Sec. V-D–VI、App. A–B | 1/2 阶 Padé 频响、局限结论与 Eq. (A1)–(B1) |
| [pdf:p15–p16] | App. C–D、Refs [1]–[43] | Eq. (C1)–(C3)、算例全参数、引文与作者简介 |
