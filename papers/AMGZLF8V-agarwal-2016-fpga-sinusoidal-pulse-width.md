# FPGA based Sinusoidal Pulse Width Modulated Frequency Converter

**作者**：Anshul Agarwal, Vineeta Agarwal, Irfan Ahmad Khan
**出处**：1st IEEE International Conference on Power Electronics, Intelligent Control and Energy Systems (ICPEICES-2016)
**年份**：2016
**DOI**：10.1109/icpeices.2016.7853078
**Zotero key**：AMGZLF8V
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
针对单相直接交流-交流频率变换器（FC）未调制工况谐波高的问题，基于 Xilinx Spartan-3E FPGA 与 VHDL 实现正弦脉宽调制（SPWM），在升/降频宽范围内降低输出电压与电流总谐波畸变率（THD），并经仿真与样机分析调制深度 $m$、载波频率 $f_c$ 与输出频率 $f_o$ 的影响 [pdf:p1 Abstract]、[pdf:p3 Sec. V]。

### 方法机制
1. **八开关直接变频电路**：单相源经 8 只反并联 IGBT 构成四组双向开关桥（$S_{1a}/S_{1b}$–$S_{4a}/S_{4b}$）于 O–A 端带 R-L 负载；每管并联 RC 缓冲抑压，配高速限流熔断器作毫秒级短路保护 [pdf:p1 Fig. 1]、[pdf:p2 Sec. II]。
2. **自然采样 SPWM**：正弦参考波 $V_r$（幅值 $A_r$、频率 $f_r$）与定幅高频三角载波 $V_c$（幅值 $A_c$、$f_c > f_r$）比较，$V_r > V_c$ 时生成触发脉冲，借 $m = A_r/A_c$ 调脉宽并抑低次谐波 [pdf:p2 Sec. III]、[pdf:p2 Fig. 2]。
3. **FPGA 数字化实现**：可逆计数器生成“W”形三角载波；MathCAD 预计算的半周期 65 点对称整数正弦表（1–20）存入 Xilinx 内部 ROM 并由地址指针读出；比较器输出与脉冲发生器、输入 $V_i$ 过零检测器（ZCD）原/反相信号经两级与门合成多路 SPWM 信号 [pdf:p2–p3 Sec. IV]、[pdf:p3 Fig. 5]、[pdf:p3 Fig. 7]。

### 精确边界条件
- **已验证范围**：MATLAB/Simulink 仿真（理想开关，$f_i = 50$ Hz）覆盖未调制 150 Hz 基线及升/降频三类单因素扫描（$f_o$ 为 10 Hz–2 kHz）[pdf:p3–p5 Sec. V]；实验验证 $m = 1, f_c = 2$ kHz 下 6 频点（16.66 Hz–2 kHz）的电压与电流 THD [pdf:p5–p6 Sec. VI]、[pdf:p6 Table I]。
- **显式前置条件**：单相 50 Hz（1 kVA、220 V 额定功率级）、线性 R-L 负载、ZCD 过零同步；仿真假设 IGBT 理想 [pdf:p1–p2 Sec. II]、[pdf:p6 Sec. VI]。
- **本文未涵盖或未报告**：Spartan-3E 芯片型号、工具版本、时钟 $f_{\text{clock}}$、位宽 $q$、资源占用、最高主频、死区与换流保护；样机实物图、实际测试电压、功率/效率、开关损耗量化值（Sec. VII 仅定性称正比于 $f_c$）、驱动隔离、探头变比（Fig. 23 Ch1 3.36 Vpp）、FFT 采样率与谐波上限；闭环控制、动态瞬态、三相及非线性负载 [pdf:p2–p7 Sec. IV–VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与参数
- **RC 缓冲** [pdf:p2 Eq. (1)–(2)]：$C=(10\,\mathrm{VA}/V_i^2)(60/f_i)$（μF），$R=2\sigma(L_c C)^{0.5}$。按 1 kVA、220 V、50 Hz 选 $C=0.24$ μF；取 $\sigma=0.6, L_c=2$ mH，原文给 $R\approx 100$ Ω（直接代入算术值约 26.3 Ω，原文与 Fig. 1 均标 100 Ω）[pdf:p1 Fig. 1]。
- **SPWM 与开关角** [pdf:p2 Eq. (3)–(5)]：$y=m\sin\omega_o t$，$x-\pi/(2m_f)=-y\pi/(2m_f)$（$m=A_r/A_c, m_f=f_c/f_r$）；奇偶交点 $x\pm(\pi/2m_f)m\sin\omega_o t-2j/(2m_f)=0$（$+$/$-$ 分属 $P_i^{\text{th}}$/$P_{i+1}^{\text{th}}$，原稿末项分子作 $2j$ 未带 $\pi$）。
- **交点、脉宽与导通时间** [pdf:p2 Eq. (6)–(8)]：$p_i=\pm[(\pi/2m_f)\sin(j\pi/m_f)]m+j\pi/m_f$，$W_j=P_{i+1}-P_i$，$T_{on}=\sum_{j=1}^{n}\{[x-(\pi/2m_f)m\sin\omega_o t-2j/(2m_f)]-[x+(\pi/2m_f)m\sin\omega_o t-2j/(2m_f)]\}$。
- **载波时钟** [pdf:p3 Eq. (9)]：$f_{\text{clock}}=f_c(2^q-1)\times 2$（$q$ 为计数器位宽）。

### 实验与仿真配置
单相 220 V / 50 Hz 输入、1 kVA 功率级，8 只 STGW45NC60VD IGBT 配 0.24 μF / 100 Ω 缓冲及高速熔断器，R-L 负载（500 Ω, 500 mH）[pdf:p1–p2 Sec. II]；Spartan-3E FPGA + PC（VHDL + MathCAD 65 点正弦 ROM）[pdf:p3 Sec. IV-B]、[pdf:p5 Sec. VI]；MATLAB/Simulink 仿真；Tektronix TDS2014 DSO 采波 + MATLAB FFT 算 THD [pdf:p3 Sec. V]、[pdf:p5–p6 Sec. VI]。

### 核心量化结果

**主结果对照表（$m=1, f_c=2$ kHz, $f_i=50$ Hz，原稿 Table I）** [pdf:p6 Table I]

| $f_o$（相对 $f_i$） | 模式 | V-THD 仿 | V-THD 实 | I-THD 仿 | I-THD 实 |
|---|---|---|---|---|---|
| ×3（150 Hz） | 升频 | 8% | 12.6% | 1.2% | 4.1% |
| ×10（500 Hz） | 升频 | 7.7% | 10.4% | 1% | 3.7% |
| ×20（1 kHz） | 升频 | 7.3% | 8.1% | 0.9% | 3.1% |
| ×40（2 kHz） | 升频 | 5.8% | 6.6% | 0.8% | 2.1% |
| /2（25 Hz） | 降频 | 0.8% | 2.1% | 0.2% | 1.4% |
| /3（16.66/16.6 Hz） | 降频 | 0.6% | 1.8% | 0.1% | 1.1% |

**补充仿真扫描（Table I 未单列项）** [pdf:p3–p5 Sec. V]：
- **未调制基线**（150 Hz）：仿真 V-THD 约 60%（硬件值未单列）[pdf:p4 Fig. 9]。
- **变 $m$**（$f_c=2$ kHz）：150 Hz 时 $m=0.4\to 1$，V-THD 约 $14\%\to 8\%$ [pdf:p4 Sec. V-A]；25 Hz 时 $m=0.6\to 1$，V-THD 约 $1.9\%\to 0.8\%$ [pdf:p4–p5 Sec. V-D]。
- **变 $f_c$**（$m=1$）：$f_c$ 由 2 增至 5 kHz 及更高，150 Hz 维持约 8%、25 Hz 维持 0.8% [pdf:p4 Sec. V-B]、[pdf:p5 Sec. V-E]。
- **极值平台**：升频 $f_o\ge 2$ kHz 后仿/实 V-THD 分别恒为 5.8%/6.6%；降频 10 Hz 仿真 V-THD 仍 0.6%（实测未报，低于 16.66 Hz 近似不变）[pdf:p4 Sec. V-C]、[pdf:p5–p6 Sec. V–VI]。

> **原稿口径微差**：① Abstract 称实验得未调制与调制 FC 的 THD，但正文仅列未调制 150 Hz 仿真值（约 60%），未给实测数据 [pdf:p1 Abstract]、[pdf:p6 Sec. VI]。② Fig. 8–19 刻度 `0–0.1` 而轴标印 `Time (ms)`/`(mS)`，依 50/25/10 Hz 波形实为秒（`0–0.1 s`），与 Fig. 20 刻度 `0–100` `time (ms)` 不一 [pdf:p3–p5 Fig. 8–20]。③ $f_i/3$ 在图注与结论写 `16.6 Hz`，Sec. VI 正文写 `16.66 Hz` [pdf:p5 Fig. 18]、[pdf:p6 Sec. VI]、[pdf:p7 Sec. VII]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与视觉资产 | 页面内容要点 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 摘要、Sec. I–II、Fig. 1 | 元信息、摘要 THD、8-IGBT 反并联接线与缓冲图 | 核对原题、主电路与负载参数 |
| [pdf:p2] | Sec. II–IV-A、Eq. (1)–(8)、Fig. 2 | 缓冲/SPWM/开关角与脉宽公式、SPWM 示意图 | 核对文本层缺失公式与 Eq. (2) 口径 |
| [pdf:p3] | Eq. (9)、Sec. IV-B–V、Fig. 3–8 | 时钟公式、采样/ROM 图、65 点 LUT、FPGA 框图、未调制电压 | 查验 LUT 原值与 ZCD+与门框图 |
| [pdf:p4] | Sec. V-A–D、Fig. 9–15 | 未调制 THD、升频变 $m$/$f_c$/$f_o$ 与降频 $m=0.6$ 仿真 | 查验稳态 THD 曲线与轴标单位 |
| [pdf:p5] | Sec. V-D–F、Sec. VI、Fig. 16–20 | 降频仿真、150 Hz 电流 THD（Fig. 20）、硬件测试与升频数据 | 核对唯一仿真电流图与实验链路 |
| [pdf:p6] | Sec. VI–VII、Fig. 21–24、Table I | DSO 波形与 FFT、图片版 Table I（6 频点 THD）、误差归因 | 必看核对文本层空白 Table I 与 Fig. 23 |
| [pdf:p7] | Sec. VII、References [1]–[17] | 结论（16.6 Hz–2 kHz FFT）与 17 篇参考文献 | 追查同团队 Delta 调制文献 [14]、[17] |
