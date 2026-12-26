# An improved control method for unified power quality conditioner with unbalanced load

**作者**：Ashish Patel, H.D. Mathur, Surekha Bhanot
**出处**：Electrical Power and Energy Systems（International Journal of Electrical Power and Energy Systems），Vol. 100, pp. 129–138
**年份**：2018
**DOI**：10.1016/j.ijepes.2018.02.035
**Zotero key**：CG5WUJQN
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本文针对三相三线制统一电能质量调节器（UPQC）在非线性、感性且三相不平衡负载下的功角控制（PAC）与直流母线电压控制提出改进 [pdf:p1 Abstract]、[pdf:p2 Fig. 1]、[pdf:p3 Sec. 2]：
1. **不平衡负载下无功环流与过载**：既有 SRFT 等无功分配 PAC [16] 令串/并联 APF 各承担总无功 $Q_T/2$。因串联 APF 仅能提供三相对称无功（每相 $Q_T/6$），当最小相无功 $Q_{La}$ 满足 $3Q_{La}<Q_T/2$ 时，串联注入无功超过该相需求，迫使并联 APF 吸收多余无功，引发两变流器间无功环流，增大总 VA 负担与损耗 [pdf:p1 Abstract]、[pdf:p3–p4 Sec. 3]。
2. **直流母线二次脉动恶化网侧电流**：并联 APF 补偿不平衡电流时，直流母线电压 $V_{DC}$ 产生二倍频脉动，经 PI 控制器传入 $d$ 轴参考电流 $I_d^*$，导致电源电流残留不平衡与谐波 [pdf:p1 Abstract]、[pdf:p4 Sec. 4.1]。

### 方法机制
1. **改进 PAC 无功分配（[pdf:p4–p5 Sec. 4.2.1, Fig. 4]）**：用单相傅里叶 P–Q 模块测三相有功/无功，算得 $Q_T$、平衡无功 $Q_{Bal}=3\min(Q_{La},Q_{Lb},Q_{Lc})$ 与不平衡无功 $Q_{Unb}=Q_T-Q_{Bal}$。若 $Q_{Unb}\le Q_T/2$，令 $Q_{Sr}=Q_T/2$；若 $Q_{Unb}>Q_T/2$，串联仅承担 $Q_{Sr}=Q_{Bal}$，全部不平衡无功归并联 APF，消除无功环流。由 $Q_{Sr}$ 与 $P_L$ 算需求功角 $\delta_C$，并与由当前电网电压标幺值 $f_S$ 及串联最大补偿比 $f_{Sr,\max}$ 算得的最大允许功角 $\delta_{\max}$ 取小，得 $\delta_F=\min(\delta_C,\delta_{\max})$ [pdf:p3 Eqs. (9)–(10)]、[pdf:p5 Fig. 4]。
2. **串联 APF 的 UVTG 控制（[pdf:p5 Sec. 4.2.2, Fig. 5]）**：三相 PLL 提取 A 相相位 $\omega t$ 叠加 $\delta_F$ 生成三相对称单位矢量，乘期望负载电压幅值 $V_{L,\text{peak}}^*$ 得参考负载电压，与实测负载电压送入电压 PWM 控制器（无需 PI）[pdf:p5 Eq. (30), Fig. 5]。
3. **并联 APF 的 SRFT + 滑动均值控制（[pdf:p4 Sec. 4.1, Fig. 3]）**：Park 变换加低通滤波提取负载 $I_d$；直流电压 PI 输出 $I_{DC}$ 经窗口频率等于二次脉动频率（$\omega=\omega_2$，窗宽 $2\pi/\omega$）的滑动均值（Mean）模块输出 $\bar{I}_{DC}$ 并叠加至 $I_d^*$（$I_q^*=I_0^*=0$），经 Park 逆变换与滞环电流控制器生成开关脉冲 [pdf:p4 Eqs. (24)–(29), Fig. 3]。
4. **不平衡度指标**：定义百分比不平衡度 `%Unb` 量化三相电流不平衡度 [pdf:p7 Eq. (31)]。

### 精确边界条件
- **已验证范围**：415 V/50 Hz 三相三线无直流电源 UPQC（$V_{DC}=700\ \text{V}$），带二极管整流非线性、星形阻感线性及 a–c 相间不平衡阻感三类负载；在 Opal-RT OP4510 上验证稳态、25% 三相暂降、25% 三相暂升、不平衡负载突投及 A 相 25% 单相暂降五种工况 [pdf:p5–p9 Sec. 5–6]。
- **显式前置条件**：UPQC 无外部直流电源，暂降/暂升期间串联 APF 交换的有功经直流母线由并联 APF 与电网平衡 [pdf:p9 Sec. 6.6]；Mean 模块频率须匹配直流二次脉动频率 $\omega_2$ [pdf:p4 Eq. (29)]、[pdf:p10 Sec. 7]；$\delta_C$ 与 $\delta_{\max}$ 计算需加限幅防除零 [pdf:p5 Sec. 4.2.1]。
- **本文未涵盖或未报告**：无功率级实物样机测试（全为 Opal-RT 实时仿真及模拟输出示波器录波）[pdf:p5–p6 Sec. 5]；未报告开关频率、滞环带宽、RC 滤波器阻容值、PI 参数 $K_P/K_I$、LPF 截止频率与 PLL 结构 [pdf:p3–p6 Sec. 2, 4–5, Table 1]；未测试电网电压谐波畸变或频偏；未报告 FPGA 资源占用与求解器算法 [pdf:p5–p6 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **变功角与最大功角（[pdf:p3 Eqs. (5)–(11), Fig. 2]）**：$f_S=k'/k$，$f_{Sr}=|V'_{Sra}|/k$（正文定义为 $|V'_{Sr}|/k$），$\delta_{\max}=\cos^{-1}\left[(1+f_S^2-f_{Sr,\max}^2)/(2f_S)\right]$，$\delta=\sin^{-1}(Q_{Sr}/P_L)$，$Q_{Sr,\max}=P_L\sin\delta_{\max}$。
- **环流与 VA 过载判据（[pdf:p3–p4 Eqs. (12)–(23)]）**：$Q_T=Q_{La}+Q_{Lb}+Q_{Lc}$（Eq. (12) 印作 $Q_{lb}$），$Q_{Bal}=3Q_{La}$；当 $3Q_{La}<Q_T/2$ 时 $Q_{Sha}<0$，忽略有功注入得 $VA_{UPQC}=(Q_T/3-Q_{La})+Q_{Lb}+Q_{Lc}>Q_T$。
- **Mean 滤波消二次脉动（[pdf:p4 Eqs. (25)–(29)]）**：误差 $E_{DC}(t)=E_0+E_2\cos(\omega_2 t+\phi_2)$ 经 PI 与窗宽 $2\pi/\omega$ 的 Mean 滤波后，当 $\omega=\omega_2$ 时二次脉动整周期积分为零（注：Eqs. (28)–(29) 积分结果中变量印作 $\omega_2\tau+\phi_2$）。
- **UVTG 与不平衡度（[pdf:p5 Eq. (30)]、[pdf:p7 Eq. (31)]）**：$[U_a,U_b,U_c]^T=[\sin(\omega t+\delta_F),\sin(\omega t+\delta_F-2\pi/3),\sin(\omega t+\delta_F+2\pi/3)]^T$；$\%Unb=\frac{|I_{a,\text{rms}}-I_{b,\text{rms}}|+|I_{b,\text{rms}}-I_{c,\text{rms}}|+|I_{c,\text{rms}}-I_{a,\text{rms}}|}{I_{a,\text{rms}}+I_{b,\text{rms}}+I_{c,\text{rms}}}\times 100$。

### 实验配置
- **实时仿真架构（[pdf:p5–p6 Sec. 5, Fig. 6]）**：MATLAB/Simulink 模型经 RT-Lab 部署至 Opal-RT OP4510；主电路跑在 FPGA 引擎（$T_s=0.5\ \mu\text{s}$），控制算法跑在 CPU 核（$T_s=15\ \mu\text{s}$），经 PCI 总线同步通信；经模拟输出接 Keysight MSO-X 3034A 示波器录波。
- **系统参数（[pdf:p6 Table 1]）**：电网 $415\ \text{V}/50\ \text{Hz}$，$R_S=0.1\ \Omega$（表印 `.1 Ω`），$L_S=0.5\ \text{mH}$；直流侧 $V_{DC}=700\ \text{V}$，$C_{DC}=5500\ \mu\text{F}$；$L_{Sh}=1.0\ \text{mH}$，$L_{Sr}=3.0\ \text{mH}$，串联变压器 $n_T=1$、$S_T=2.5\ \text{kVA}$；Load-1 为二极管整流带 $R_{DC}=20\ \Omega$；Load-2 为星形 $R_Y=8\ \Omega/\text{phase}, L_Y=5\ \text{mH}/\text{phase}$；Load-3 为 a–c 相间 $R_{ca}=8\ \Omega, L_{ca}=40\ \text{mH}$。

### 核心量化结果

| 测试维度 | 方案或工况 | 核心量化结果（原文报告） | 证据定位 |
| :--- | :--- | :--- | :--- |
| 电源电流质量 | 无补偿 / 基线 [16] / 所提控制 | `%Unb`：27.93% / 2.66% / 0.11%；THD：10.51% / 4.38% / 3.59%（注：p6 正文另写 3.77%） | [pdf:p6 Sec. 6.1]、[pdf:p7 Table 2]、[pdf:p10 Sec. 7] |
| UPQC 总 VA 负担（总无功 14.3 kVAr：平衡 4.3 + 不平衡 10.0） | 基线 [16] vs. 所提控制 | 基线：并 9.3 kVAr(12.9 kVA)、串 6.8 kVAr(6.9 kVA)、总 19.8 kVA；所提：并 10.0 kVAr(13.9 kVA)、串 4.3 kVAr(4.4 kVA)、总 18.3 kVA（降 7.6%） | [pdf:p7 Table 3]、[pdf:p8 Sec. 6.1] |
| 稳态功角 | 全负载稳态 | $\delta_{\max}=23.1^\circ$；稳态功角 p6 报告 $6.2^\circ$，p9 报告突投后 $\delta_C$ 由 $3.5^\circ\to 6.0^\circ$ | [pdf:p6 Sec. 6.1]、[pdf:p9 Sec. 6.6, Fig. 17] |
| 三相 25% 暂降 / 暂升 | 全负载 | 暂降：$V_{DC}$ 下冲 32 V(4.6%)，0.15 s 恢复；暂升：$V_{DC}$ 上冲 26 V(3.7%)，0.15 s 恢复 | [pdf:p7 Fig. 12]、[pdf:p8 Sec. 6.2–6.3, Fig. 13] |
| 突投 Load-3 | Load-1&2 $\to$ 全负载 | $V_{DC}$ 下冲 17 V(2.4%)，0.05 s 稳定；$I_S$ 0.07 s 稳定；$V_L/I_L$ 0.01 s 稳定 | [pdf:p8 Sec. 6.4, Fig. 14] |
| A 相 25% 单相暂降 | 全负载 | 维持三相对称恒定负载电压；$V_{DC}$ 下冲极小（未报告具体值） | [pdf:p8–p9 Sec. 6.5, Fig. 15] |

> **原稿口径与笔误注记**：(1) 所提控制下 $I_S$ THD 在 p6 写 3.77%，在 p7 Table 2 与 p10 结论写 3.59%；(2) 稳态功角在 p6 写 6.2°，在 p9 写 6.0°；(3) p2 引言末段误称 Sec. 2 为 “solar PV based UPQC” 且 p8 Sec. 6.5 首句误写 `UPQC_DG`，实际全文为无直流电源 UPQC [pdf:p2 Sec. 1]、[pdf:p3 Sec. 2]、[pdf:p8 Sec. 6.5]、[pdf:p9 Sec. 6.6]；(4) p4 Eq. (24) 印刷为 Park 矩阵转置且正文误引为 `(1)`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 内容要点 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. 1 | 题名、作者、刊期、摘要与引言综述 UPQC、IRPT/SRFT、UVTG 及 PAC | 核对题录身份与摘要宣称 |
| [pdf:p2] | Sec. 1（续）, Fig. 1 | 直流二次脉动与既有 PAC 局限；Fig. 1 三相三线 UPQC 主电路拓扑 | 核查一次接线与两项改进条目 |
| [pdf:p3] | Sec. 2–3, Fig. 2, Eqs. (1)–(17) | UPQC 构成；Fig. 2 三态 PAC 相量图；变功角与分相无功推导 | 复核相量几何与 $\delta_{\max}$ 推导 |
| [pdf:p4] | Sec. 3–4.2, Fig. 3, Eqs. (18)–(29) | VA 过载证明；Fig. 3 并联 APF 框图；Park 变换与 Mean 消脉动推导 | 核查并联框图、Mean 位置及 Eqs. (24)/(28)/(29) |
| [pdf:p5] | Sec. 4.2.1–5, Fig. 4–5, Eq. (30) | Fig. 4 功角估算框图；Fig. 5 串联 UVTG 框图；Opal-RT 联合仿真步长 | 复核 PAC 切换逻辑与 0.5/15 μs 拆分 |
| [pdf:p6] | Sec. 5–6.1, Fig. 6–8, Table 1 | Fig. 6 平台照与架构；Table 1 全套参数；Fig. 7–8 稳态电流/电压录波 | 核对仿真参数与稳态录波 |
| [pdf:p7] | Sec. 6.1, Eq. (31), Table 2–3, Fig. 9–12 | `%Unb` 定义；Table 2–3 主对照表；Fig. 9–11 相位/基线/$I_d^*$ 对比；Fig. 12 暂降 | 引用主量化表与暂降录波 |
| [pdf:p8] | Sec. 6.1–6.5, Fig. 13–14 | 解释 7.6% VA 降幅；暂降/暂升/突投定量指标；Fig. 13–14 动态录波 | 核查动态超调/恢复时间与录波 |
| [pdf:p9] | Sec. 6.5–7, Fig. 15–17 | Fig. 15 单相暂降录波；Fig. 16–17 全工况有功/无功与功角演变曲线 | 核查单相暂降与全工况功率/功角轨迹 |
| [pdf:p10] | Sec. 7, App. A–B, Fig. A.18, Refs | 结论总结；Fig. A.18 源/负载电流频谱柱状图；18 篇参考文献 | 核查频谱与原始参考文献 |
