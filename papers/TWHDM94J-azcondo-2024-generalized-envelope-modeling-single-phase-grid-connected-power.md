# Generalized Envelope-Based Modeling of Single-Phase Grid-Connected Power Converters

**作者**：Francisco J. Azcondo, Alberto Pigazo, Christian Brañas, Paula Lamo, F. Javier Díaz, Rosario Casanueva
**出处**：IEEE Transactions on Industrial Electronics（Early Access）
**年份**：2024
**DOI**：10.1109/TIE.2024.3379631
**Zotero key**：TWHDM94J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
低压居民配电网中 ≤3.6 kW 单相（1φ）并网变换器占比不断升高，其外环慢控制（直流电压调节、同步与下垂控制）在并网点（PC）诱发的低频（LF）交互需面向电路的线性时不变（LTI）模型分析 [pdf:p1]。单相系统仅有一组电压与电流测量量，且需抑制二倍工频脉动 [pdf:p1]。现有单相 Park（$dq$）建模依赖 PLL 同步并需 1 个（90°）或 2 个（±120°）辅助电路，无法独立解耦 PLL 动态 [pdf:p1–p2]；动态相量（DP）虽免同步，但固定滑窗 $T = 2\pi/\omega_{\text{DP}}$ 在电网频偏时易产生窗长失配纹波 [pdf:p2]。

### 方法机制
本文提出单相并网变换器广义包络建模（GEM）：
1. **独立参考角坐标**：将交流电压电流表示为时变复相量 $\vec{v}=v_d+jv_q$、$\vec{i}=i_d+ji_q$，SRF 与 RRF 的相对位置仅由独立参考角 $\theta(t)=\int_0^t \omega(\tau)d\tau$ 决定，可与电网相位/频率解耦，从而在无需预知准确电网频率时保留低频动态并实现同步解耦 [pdf:p2]。
2. **交流无源元件与开关单元电路等效**：将复包络代入电容、电感微分方程，仅保留 $\omega(t)$ 旋转坐标系，得到 $d$–$q$ 轴含交叉耦合受控源（$\omega C v_{Cq}$、$\omega C v_{Cd}$、$\omega L i_{Lq}$、$\omega L i_{Ld}$）的等效电路 [pdf:p3]。对容性直流母线开关单元，在 $\ddot{\theta}\approx 0$ 且频率远低于 $f_{\text{sw}}$ 下忽略瞬时功率中 $2\theta(t)$ 振荡项（$p_c, p_s$），由 $\vec{v}=\vec{m}v_o$ 与功率守恒导出直流侧等效电流源 $i_o=(m_di_d+m_qi_q)/2$，使交流双耦合电路直连原直流无源网络，并在直流侧给出非有功功率 $N(t)$ 等效支路 [pdf:p3–p5]。
3. **功率理论一致性**：大信号 GEM 可直接导出 FBD 理论平均电导 $G(t)$、有功/无功率电流及 IEEE Std. 1459 非有功功率 $N(t)$ [pdf:p3–p4]。
4. **验证路径**：以单相无桥图腾柱 PFC 为例，在 PLECS 与 Simulink/MATLAB 中用预计算占空比开环对比开关模型、2 种 $dq$、2 种 DP 与 2 种参考角 GEM，并在 2.5 kW 商业 GaN 评估板（含 ZCD、双环 PI、前馈、抗饱和与软启动）上闭环验证负载阶跃与电网幅值低频变化 [pdf:p4–p8]。

### 精确边界条件
- **已验证范围**：单相无桥图腾柱 PFC 在 230 V rms、50 Hz、390 V 直流母线线性工作区内的开环仿真与闭环实验；覆盖直流负载 $R_{\text{load}}$ 由 340 Ω 阶跃至 220 Ω、电网幅值 185 V↔230 V（0.96 Hz，最大斜率 127.3 V·s⁻¹）变化，以及 EN 50 160 限值内的电网频偏与参考角偏差 [pdf:p1] [pdf:p5–p8]。
- **显式前置条件**：$\ddot{\theta}(t)\approx 0$、关注频率远低于 $f_{\text{sw}}$、忽略 $2\theta(t)$ 振荡项 [pdf:p3–p4]；预计算占空比 Eq. (19) 忽略 $C_d$ 与电网谐波、假设单位功率因数及 $v_o\approx V_o$ [pdf:p5]；闭环实验由 ZCD 边沿周期 $T_{\text{ZCD}}$ 积分生成 $\theta_{\text{ZCD}}(t)$ [pdf:p7]。
- **本文未涵盖或未报告**：不支持 $\omega>\omega_g$ 高频/谐波分析及多频段分离（合并所有 $<\omega_{\text{GEM}}/2$ 成分）[pdf:p6]；负载突变瞬态高频成分超出模型范围 [pdf:p8]；结论提及适用于构网模式，但算例与实验仅覆盖单相图腾柱 PFC（AC–DC 跟网）[pdf:p4–p8]；未报告仿真步长、求解器耗时及闭环下与 $dq$/DP 的定量误差对比。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **参考角与包络** [pdf:p2]：$\theta(t)=\int_0^t \omega(\tau)d\tau$，$x(t)=(\vec{x}e^{j\theta}+\vec{x}^*e^{-j\theta})/2$（$x\in\{v,i\}$，$\vec{v}=v_d+jv_q$，$\vec{i}=i_d+ji_q$）。
2. **交流电容与电感 GEM 方程** [pdf:p3]：
   $i_{Cd}+ji_{Cq}=C\frac{d}{dt}(v_{Cd}+jv_{Cq})+j\omega C(v_{Cd}+jv_{Cq})$，$v_{Ld}+jv_{Lq}=L\frac{d}{dt}(i_{Ld}+ji_{Lq})+j\omega L(i_{Ld}+ji_{Lq})$。
3. **开关单元与功率/电导** [pdf:p3–p4]：
   $\vec{v}=\vec{m}v_o$，$i_o=(m_di_d+m_qi_q)/2$，$G=(v_di_d+v_qi_q)/(v_d^2+v_q^2)$，$N=(-v_di_q+v_qi_d)/2=(-m_di_q+m_qi_d)v_o/2$。
4. **PFC 调制与预计算占空比** [pdf:p5]：
   $1-d=m\,\text{sign}(\pi-\bmod(\theta_{\text{ZCD}}/2\pi))$，$\vec{m}=\big[(1/V_o-V_o(R_{Ld}+R_L+R_{\text{meas}})/(V_g^2 R_{\text{load}}))-j\omega V_o(L_d+L)/(V_g^2 R_{\text{load}})\big]\vec{v}_g$。

### 实验与仿真配置
- **开环仿真（Table I）**：PLECS 与 Simulink/MATLAB；$L=5\text{ mH}$、$R_L=5\,\Omega$、$C=1.41\text{ mF}$、$R_{\text{load}}=340\,\Omega$（阶跃至 $220\,\Omega$）、$V_o^{\text{ref}}=390\text{ V}$、$f_{\text{sw}}=100\text{ kHz}$、$V_{g,\text{rms}}=230\text{ V}$、$f_0=50\text{ Hz}$、无 EMI 滤波器 [pdf:p4–p5]。对比开关模型、$DQ_{\text{nom}}$（$\omega_0$）、$DQ_{\text{PLL}}$（$K_{\text{SOGI}}=\sqrt{2}$、$K_{P,\text{PLL}}=11.5$、$K_{I,\text{PLL}}=66.125$、$T_{\text{settling}}=0.8\text{ s}$）、$DP_{\text{simple}}$（AC 1 阶、DC 0 阶）、$DP_{\text{full}}$（增 DC 2 阶）及 $\text{GEM}_{1/2}$（EN 50 160 频偏由 0.005 pu 白噪声经 2.5 Hz 二阶低通滤波生成）[pdf:p4–p6]。
- **闭环实验（Fig. 11、Table III）**：Transphorm TDTTP-2500P100 2.5 kW GaN PFC 评估板（含 EMI 滤波器），$L=500\,\mu\text{H}$、$R_{\text{meas}}+R_L=10\,\Omega$、$C=1.41\text{ mF}$、$R_{\text{load}}=340\,\Omega$（120 Ω 与 220 Ω 1.5 kW 电阻切换至 220 Ω）、$V_{g,\text{rms}}=230\text{ V}$、$f_g=50\text{ Hz}$、$f_{\text{sw}}=100\text{ kHz}$、$V_o^{\text{ref}}=390\text{ V}$；$K_{P,v}=1335$、$K_{I,v}=7851$、$K_{P,i}=0.0581$、$K_{I,i}=631.4$、RMS 滤波 $f_{\text{cutoff}}\approx 4.5\text{ Hz}$、$V_{g,\text{th}}=4.32\text{ V}$；配 Pacific 345AMXT-UPC32 交流源、Keysight N2783B 电流探头、Pintek DP-200pro 差分探头、DSOX3024T 200 MHz 示波器 [pdf:p7–p8]。

### 核心量化结果表

| 工况 / 维度 | 指标项 | 论文报告结果 | 出处 |
|---|---|---|---|
| 开环负载阶跃（340→220 Ω） | GEM 有功功率 $P$ 稳态偏差 | $<0.3\%$（无纹波，$\text{GEM}_1$ 与 $\text{GEM}_2$ 一致） | [pdf:p6] |
| 开环负载阶跃（340→220 Ω） | GEM 视在功率 $S$ 偏差 | 增至 $1.4\%$（因忽略电流高频谐波） | [pdf:p7] |
| 开环负载阶跃（340→220 Ω） | GEM 平均电导 $G$ 稳态偏差 | $<0.15\%$ | [pdf:p7] |
| 开环多模型对比 | $dq$ 与 DP 表现 | $DQ$ 纹波/误差最大（受 PLL 影响）；$DP_{\text{full}}$ 跟踪 $2\omega_g$ 但频偏纹波大于 $DP_{\text{simple}}$ | [pdf:p6–p7] |
| 方法结构对比（Table II） | 形态 / 辅助电路 / DC 比 / 频段 | $dq$：电路、AC/DC 各 3 路、$1/3$、$[0,\omega_{\text{RRF}}/2)$；DP：解析、无、$2$、$[0,N\omega_{\text{DP}})$；GEM：电路、无、$1$、$[0,\omega_{\text{GEM}})$ | [pdf:p6] |
| 方法功能对比（Table II） | 同步 / 解耦 / 上游 / 频偏 / 高频 | $dq$：需同步、不解耦、无上游、中、可扩多 RRF；DP：需同步、可解耦、无上游、较好、可扩谐波；GEM：免同步、可解耦、支持、最优、不支持 $\omega>\omega_g$ | [pdf:p6] |
| 闭环负载阶跃（340→220 Ω） | 直流跌落与响应时间 | GEM 预测跌落 $4.85\text{ V}$、响应 $295\text{ ms}$；实测响应 $260\text{ ms}$（实测跌落未单列） | [pdf:p8] |
| 闭环幅值变化（185↔230 V） | 0.96 Hz（127.3 V·s⁻¹）跟踪 | GEM 准确跟踪交直流包络及外环耦合纹波（定量误差未报告） | [pdf:p8] |

> **原稿口径微差注记**：(1) Fig. 2(a) 右电容支路电流误标为 $i_{Cd}$（Eq. (8) 应为 $i_{Cq}$）[pdf:p3]；(2) p6 正文将 $DQ_{\text{PLL}}$ 误印为 $DP_{\text{pll}}$、将 $DQ_{\text{nom}}$ 误印为 $DQ_{\text{simple}}$ [pdf:p6]；(3) Fig. 7、8、12 图注将负载阶跃写作 $R_L$（实际为 $R_{\text{load}}$）[pdf:p5–p6] [pdf:p8]；(4) Table II 频段列 GEM 标 $[0,\omega_{\text{GEM}})$，同表末行标 `< ω_GEM/2` [pdf:p6–p7]；(5) Table II 对 DP 标注 AC synchronization Required，而 p2 正文称 DPs do not require grid synchronization [pdf:p2] [pdf:p6]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 关键资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、Section I | IEEE TIE 2024 Early Access（CC BY 4.0），单相 ≤3.6 kW 并网变换器低频交互背景与 $dq$ 建模局限 | 核对题录、作者单位与研究动机 |
| [pdf:p2] | Eq. (1)–(5)、Fig. 1、Section II.A | DP 滑窗定义 Eq. (1)；Fig. 1 示 SRF（$\alpha$–$\beta$）与独立参考角 $\theta(t)$ 定义的 RRF（$d$–$q$）相量关系 | 回查 GEM 坐标系与 $\theta(t)$ 几何定义 |
| [pdf:p3] | Fig. 2(a)–(c)、Eq. (6)–(14)、Section II.B–C | 交流电容、电感与开关单元大信号 GEM 等效电路；功率展开与 FBD 理论一致性推导 | 复现 GEM 等效电路（注意 Fig. 2(a) 笔误） |
| [pdf:p4] | Fig. 3、Fig. 4(a)–(c)、Eq. (15)–(17)、Section III.A | 无桥图腾柱 PFC 拓扑（Fig. 3）；$dq$、$DP_{\text{simple}}$ 与 $DP_{\text{full}}$ 等效电路（Fig. 4）；$G(t)$ 与 $N(t)$ | 对比 $dq$、DP 与 GEM 电路拓扑复杂度 |
| [pdf:p5] | Fig. 5、Fig. 6、Table I、Eq. (18)–(19)、Section III.B | 图腾柱 PFC 的 GEM 全电路（Fig. 5）；电网频偏与 $\text{GEM}_{1/2}$ 角偏曲线（Fig. 6）；Table I 参数与预计算占空比 | 复现开环仿真电路、参数与频偏设置 |
| [pdf:p6] | Fig. 7–9、Table II、Section III.C | 开环负载阶跃 $v_g$、$i_g$、$v_o$（Fig. 7）与 $P$、$S$、$G$（Fig. 8）波形；幅值变化仿真（Fig. 9）；三类方法 14 维对比（Table II） | 核查 GEM 与 $dq$、DP 纹波、误差与选型对照 |
| [pdf:p7] | Fig. 10、Fig. 11、Section III.D、Section IV | 整流交流量双环 PFC 控制器框图（含 ZCD 与前馈，Fig. 10）；2.5 kW GaN PFC 实验台实物照（Fig. 11） | 核对闭环控制结构、ZCD 参考角与实验仪器 |
| [pdf:p8] | Table III、Fig. 12–13、Section IV.A–B、Section V | 闭环参数（Table III）；负载阶跃（Fig. 12）与幅值 0.96 Hz 变化（Fig. 13）示波器实拍叠 GEM 虚线包络；结论 | 核验实验波形重合度、量程刻度与 4.85 V/295 ms 结论 |
| [pdf:p9] | 参考文献 [7]–[39]、第一作者简介 | $dq$、DP、包络建模、FBD 与 IEEE 1459 及评估板引文；Francisco J. Azcondo 简历 | 追踪引文脉络（[13]、[23]、[31]、[39]） |
| [pdf:p10] | 作者简介（续） | 其余 5 位作者学术履历 | 核对作者背景（纯文本页） |
