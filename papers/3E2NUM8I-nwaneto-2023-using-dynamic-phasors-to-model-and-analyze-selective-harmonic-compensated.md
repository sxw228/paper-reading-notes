# Using Dynamic Phasors To Model and Analyze Selective Harmonic Compensated Single-Phase Grid-Forming Inverter Connected to Nonlinear and Resistive Loads

**作者**：Udoka C. Nwaneto, Andrew M. Knight
**出处**：IEEE Transactions on Industry Applications, Vol. 59, No. 5, pp. 6136–6154（2022 IEEE ECCE 会议论文期刊扩展版）
**年份**：2023
**DOI**：10.1109/tia.2023.3282925
**Zotero key**：3E2NUM8I
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
孤岛微电网中，单相构网型逆变器（GFMI）带单相二极管桥式整流器（DBR）与阻性负载时需满足 IEEE Std. 1547 的 5% 电压 THD 限值，常引入选择性谐波补偿器（SHC）[pdf:p1 Sec. I]。电磁暂态（EMT）详细开关（SW）模型在多逆变器系统中耗时过长，而常规相量模型（PM）忽略功率级动态且仅含基波 [pdf:p1–p2 Sec. I] [pdf:p16–p18 Appendix]。本文提出 SHC 单相 GFMI 及负载的动态相量（DP）模型，并首次通过小信号与频域分析证明 DP 与 SW 模型可直接共用同一套控制增益 [pdf:p1 Abstract] [pdf:p2 Sec. I]。

### 方法机制
1. **平均化与 DBR 开关函数**：H 桥代以受控电压源（忽略直流源动态，$v_i=v_i^*$），DBR 等效为含开关函数 $S_v$、$S_c$ 的变换器 [pdf:p3–p4 Sec. III-A]。$L_s\approx 0$ 用双极性方波；$L_s>0$ 计及重叠角 $\mu$，将 $S_v$、$S_c$ 分别建为准方波与梯形波，并合并 $L_{ds}=L_d+L_s$ [pdf:p4–p5 Sec. III-A2]。
2. **DP 映射与双环 SHC**：基于滑动窗时变傅里叶系数映射至 DP 域，交流侧保留奇次 $n=\{1,3,5,7\}$，直流侧保留偶次 $n=\{0,2,4,6\}$ [pdf:p2–p3 Sec. II] [pdf:p5 Sec. III-B]。外环采用基波 PR 并联 3/5/7 次谐波谐振补偿器（HRC），内环为 PI 加 $v_f$ 前馈，DP 域展开为并联外环与 16 个实虚部耦合内环方程 [pdf:p4–p6 Sec. III-A3–B3]。
3. **小信号等价与整定**：将 $R_l$ 与 DBR 等效交流电阻 $R_{td}=\pi^2 R_o/8$ 并联为 $R_{ac}$ [pdf:p6 Sec. IV-A] [pdf:p18 Eq. (A21)]。内外环时间尺度分离下，DP 域 $G_i'(s)$、$G_v'(s)$ 与平均化模型 $G_i(s)$、$G_v(s)$ 形式一致（实虚部耦合由 DP 控制器同步处理而略去），故增益可直接映射 [pdf:p6–p7 Sec. IV-B]。

### 精确边界条件
- **已验证范围**：单台单相 H 桥 GFMI（$V_{dc}=300\ \text{V}$，$V_f^*=127.3\ \text{V}$ 峰值/$90\ \text{V}_{\text{rms}}$，60 Hz，$f_s=20\ \text{kHz}$）带 $R_l$（50 Ω→10 kΩ/开路）与 DBR-$L_d C_o R_o$，覆盖 $L_s\approx 0$ 与 10 mH，含 Simulink 仿真与 TI 实验台验证 [pdf:p7 Table I] [pdf:p9–p16]；附录对比单环下垂控制故障暂态 EMT/DP/PM [pdf:p16–p18]。
- **显式前置条件**：理想恒压直流源（忽略惯性）[pdf:p4] [pdf:p14]；DBR 处 CCM [pdf:p4]；交流截断至 7 次、直流至 6 次 [pdf:p5]；整定忽略延时 $T_d$ 且时间尺度分离 [pdf:p6–p7]；SHC 固定非自适应 [pdf:p10]。
- **本文未涵盖或未报告**：多逆变器并联（未来工作）[pdf:p16 Sec. VII]；三相、DCM 或非阻性线性负载；MATLAB DP 与 SW 的具体 ODE 求解器名未报告；未涉实时仿真器或 FPGA。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **DP 微分与卷积**：$d\langle x\rangle_k/dt=\langle dx/dt\rangle_k-jk\omega\langle x\rangle_k$，$\langle xu\rangle_k=\sum_i\langle x\rangle_{k-i}\langle u\rangle_i$ [pdf:p2–p3 Eq. (1)–(6)]。
- **有感 DBR 模型**：$\mu=\cos^{-1}(1-2\omega L_s\langle i_d\rangle_0/V_f)$，$V_f=2\sqrt{\sum_{n=1,3,5,7}|\langle v_f\rangle_n|^2}$；$\langle S_v\rangle_n$、$\langle S_c\rangle_n$ 分别含 $\cos(n\mu/2)$ 与 $\text{sinc}(n\mu/2)$ 因子；$L_{ds}=L_d+L_s$ [pdf:p4–p6 Eq. (18), (32)–(36)]。原稿 `Eq. (19b)` 与 `Eq. (35)` 输出电压均印作 $(L_d v_d+L_s v_d+i_d R_d L_s)/L_{ds}$ [pdf:p4] [pdf:p6]。
- **小信号与整定**：$G_i'(s)=G_i(s)=(sL_f+R_f)^{-1}$，$G_v'(s)=G_v(s)=R_{ac}/(sC_f R_{ac}+1)$，$R_{ac}=R_l\parallel(\pi^2 R_o/8)$ [pdf:p6 Eq. (41)–(47)] [pdf:p18 Eq. (A21)]。$k_{pi}\approx\omega_{bi}L_f$，$k_{ii}\approx R_f\omega_{bi}$，$k_s=\omega_{bi}/\omega_{bv}\gg 2.5$ 时 $k_{pv1}\approx\omega_{bv}C_f$（$\omega_{bv}$ 独立于 $R_l$、$R_o$）[pdf:p7–p8 Eq. (49)–(55)]；误差指标 $\text{CV(RMSE)}=\text{RMSE}/(x_{\text{SW,max}}-x_{\text{SW,min}})$ [pdf:p10 Eq. (56b)]。

### 实验与仿真配置
- **参数（Table I–II）**：$R_f=0.2\ \Omega$，$L_f=3.1\ \text{mH}$，$C_f=20\ \mu\text{F}$，$R_s=0$，$L_s=10\ \text{mH}$，$R_d=1\ \Omega$，$L_d=30\ \text{mH}$，$C_o=470\ \mu\text{F}$，$R_o=25\ \Omega$，$R_l=50\ \Omega$，$V_f^*=127.3\ \text{V}$，$V_{dc}=300\ \text{V}$，$\omega=377\ \text{rad/s}$，$f_s=20\ \text{kHz}$；控制 $k_{pi}=77$，$k_{ii}=0$（$\omega_{bi}=25\ \text{krad/s}$，$\phi_{mi}=90.1^\circ$），$k_{pv1..7}=0.2$，$k_{rv1,3,5,7}=100,50,30,20$，$\omega_{cv1..7}=3.14\ \text{rad/s}$（$\omega_{bv}=10.5\ \text{krad/s}$，$\phi_{mv}=50^\circ$；$\omega_{cvn}=10$ 时 $\phi_{mv}=15.9^\circ$）[pdf:p7–p8 Table I–II, Sec. V-A]。
- **平台与步长**：HP Envy（i5-7200U @ 2.50 GHz），MATLAB/Simulink（Simscape SW 步长 $0.5\ \mu\text{s}$；MATLAB 脚本 DP 步长 $0.5\ \text{ms}$ 与 $0.5\ \mu\text{s}$；时长 0.4 s，$t=0.2\ \text{s}$ 时 $R_l$ 阶跃 50 Ω→10 kΩ）[pdf:p9 Sec. V-B–C]。实验台用 TI TIDM-HV-1PH-DCAC（死区 $0.2\ \mu\text{s}$）、TMS320F28377D、Semikron AN-8005 改装 DBR 与 Keysight PA2203A [pdf:p13–p14 Sec. VI]。

### 核心量化结果表

#### 表 2-1：DP 相对 SW 模型的 CV(RMSE) 与加速比 [pdf:p11 Table III–IV] [pdf:p13 Table V–VI]
| 工况与模型 | 步长 | $v_f$ | $i_T$ | $i_s$ | $v_d$/$v_d'$ | $i_d$ | $v_o$ | CPU 耗时 | 加速比 |
|---|---|---|---|---|---|---|---|---|---|
| $L_s\approx 0$ SW | $0.5\ \mu\text{s}$ | — | — | — | — | — | — | 1115.30 s | 1.0× |
| $L_s\approx 0$ DP | $0.5\ \mu\text{s}$ | 0.81% | 3.07% | 3.67% | 2.40% | 2.35% | 1.65% | 4.39 s | 254.1× |
| $L_s\approx 0$ DP | $0.5\ \text{ms}$ | 0.83% | 3.07% | 3.63% | 2.75% | 2.35% | 1.65% | 0.34 s | 3280.3× |
| $L_s=10\ \text{mH}$ SW | $0.5\ \mu\text{s}$ | — | — | — | — | — | — | 1122.80 s | 1.0× |
| $L_s=10\ \text{mH}$ DP | $0.5\ \mu\text{s}$ | 0.57% | 2.39% | 2.84% | 6.29% | 2.09% | 0.80% | 4.76 s | 235.9× |
| $L_s=10\ \text{mH}$ DP | $0.5\ \text{ms}$ | 0.56% | 2.44% | 2.83% | 7.26% | 2.11% | 0.80% | 0.36 s | 3118.9× |

注：原稿 `p013` Sec. V-D4 误引 “Table IV”（实为 `Table VI`）；$L_s\approx 0$ 时 $v_d$ 偏移 8–10 V，$L_s=10\ \text{mH}$ 时 $v_d'$ 误差最大系电感折算所致 [pdf:p10–p11] [pdf:p13]。

#### 表 2-2：仿真与实验的 $i_T$ / $v_f$ THD 对比 [pdf:p10 Fig. 8–9] [pdf:p12 Fig. 11–12] [pdf:p14–p16 Fig. 16–18, 21–23]
| 工况与阶段 | SW ($i_T$/$v_f$) | DP ($i_T$/$v_f$) | 实验至 7 次 | 实验至 40 次 |
|---|---|---|---|---|
| $L_s\approx 0$ 阶跃前 | 28.09% / 1.95% | 28.73% / 0.12% | 26.90% / 4.424% | 未报告 |
| $L_s\approx 0$ 阶跃后 | 41.49% / 2.04% | 42.74% / 1.19% | 44.05% / 6.77% | 43.81% / 6.84% |
| $L_s=10\ \text{mH}$ 阶跃前 | 12.75% / 0.45% | 17.06% / 0.07% | 11.48% / 1.13% | 未报告 |
| $L_s=10\ \text{mH}$ 阶跃后 | 18.52% / 0.47% | 25.36% / 1.18% | 17.38% / 1.88% | 17.40% / 2.05% |

注：截屏与正文存轻微舍入微差（`Fig. 18`: 43.801%/6.842%，`Fig. 21`: 11.481%/1.128%，`Fig. 23`: 17.396%/2.051%）；直流源电流 $L_s\approx 0$ 阶跃前后为 1.47/0.89 A，$L_s=10\ \text{mH}$ 阶跃前 1.31 A；$L_s=10\ \text{mH}$ 阶跃前 $i_T$ 1/3/5/7 次有效值：DP 为 4.66/0.70/0.32/0.21 A，实测 4.40/0.47/0.16/0.09 A [pdf:p13–p16]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 核心证据与直看场景 |
|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 题录、ECCE 2022 扩展版声明、5% THD 背景 |
| [pdf:p2] | Sec. I–II, Eq. (1)–(2) | 综述、三项贡献、DP 滑动平均定义 |
| [pdf:p3] | Fig. 1, Eq. (3)–(6), Sec. III | SW 与平均化电路/控制框图、DP 性质 |
| [pdf:p4] | Sec. III-A, Eq. (7)–(20) | 平均化方程、DBR 开关函数、$\mu$ 与 `Eq. (19b)` |
| [pdf:p5] | Sec. III-A3–B2, Eq. (21)–(34) | 时域 PR+HRC/PI 与 DP 域功率级方程 |
| [pdf:p6] | Sec. III-B3, IV, Eq. (35)–(47) | DP 控制器 16 方程、小信号等价与 `Eq. (35)` |
| [pdf:p7] | Fig. 2–3, Table I–II, Eq. (48)–(51) | 小信号框图、参数表（文本缺）、内环 Bode |
| [pdf:p8] | Fig. 4–5, Sec. V-A2, Eq. (52)–(55) | 外环整定式、$\omega_{cvn}$ 与 $R_l$ 变化 Bode |
| [pdf:p9] | Fig. 6–7, Sec. V-B–C1 | $R_o$ Bode、仿真配置、$L_s\approx 0$ 6 路波形 |
| [pdf:p10] | Fig. 8–9, Sec. V-C2–C3, Eq. (56) | $L_s\approx 0$ 谐波柱图与 THD、CV(RMSE) 定义 |
| [pdf:p11] | Table III–IV, Sec. V-C4, V-D1 | $L_s\approx 0$ 误差/加速比表（正文误引 Fig. 6） |
| [pdf:p12] | Fig. 10–12, Sec. V-D2 | $L_s=10\ \text{mH}$ 6 路波形与阶跃前后谐波柱图 |
| [pdf:p13] | Table V–VI, Fig. 13, Sec. V-D3–VI | $L_s=10\ \text{mH}$ 误差/加速比表、实验台照 |
| [pdf:p14] | Fig. 14–18, Sec. VI-A | $L_s\approx 0$ 实测波形与 7/40 次谐波截屏 |
| [pdf:p15] | Fig. 19–22, Sec. VI-B | $L_s=10\ \text{mH}$ 实测波形与 7 次谐波截屏 |
| [pdf:p16] | Fig. 23–24, Sec. VII, App. 1 | 40 次谐波截屏、结论边界、附录下垂框图 |
| [pdf:p17] | Fig. 25, App. 1, Eq. (A1)–(A15) | PM 四假设、dq/相量/DP 方程与故障波形 |
| [pdf:p18] | Fig. 26, Eq. (A16)–(A21), Ref [1]–[10] | 理想源故障对比、$R_{td}=\pi^2 R_o/8$ 与引文 |
| [pdf:p19] | Ref [11]–[35], Biographies | 其余参考文献与作者简介 |
