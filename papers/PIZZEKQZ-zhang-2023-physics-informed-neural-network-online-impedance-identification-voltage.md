# Physics-Informed Neural Network Based Online Impedance Identification of Voltage Source Converters

**作者**：Mengfan Zhang, Qianwen Xu, and Xiongfei Wang
**出处**：IEEE Transactions on Industrial Electronics, vol. 70, no. 4, pp. 3717–3728
**年份**：2023
**DOI**：10.1109/TIE.2022.3177791
**Zotero key**：PIZZEKQZ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：并网电压源型变流器（VSC）与电网交互易失稳，厂商常隐匿内部控制与参数，需凭端阻抗与广义奈奎斯特判据（GNC）判稳 [pdf:p1 Sec. I]。阻抗随运行点变化，定点测阻难覆盖变工况；多胞体适用窄，灰箱与近解耦依赖已知结构，常规 ANN 多运行点（MOP）模型在在线小样本下易过拟合 [pdf:p1–p2 Sec. I]。

**方法机制（离线物理重构 + 在线迁移学习）**：面向控制与滤波器未知的黑箱目标 VSC，用已知通用 VSC 的部分物理知识与仿真数据分两阶段辨识 [pdf:p2 Sec. II, Fig. 1]：
1. **离线阶段**：推导含通用滤波器（$Y_p, Y_o$）、电流控制器 $G_i$、延时 $G_{del}$ 与 SRF-PLL 的小信号 $dq$ 导纳解析式，分离纯频率项与稳态运行点项 [pdf:p3–p4 Eq. (1)–(18)]。据此重构三层网络：输入 $(f_p, I_d, I_q, V_d, V_q)$；Layer I 仅连 $f_p$ 拟合 $F_1$–$F_5$；Layer II 融合 Layer I 与直连运行点映射 $G$；Layer III 输出幅相 [pdf:p4–p5 Sec. III-A2, Fig. 5]。用 VSC I 仿真数据预训练离线模型 [pdf:p2 Fig. 1]、[pdf:p8 Sec. IV-A]。
2. **在线阶段**：在 PCC 注入运行点电流 5% 的两组独立频率扰动，经 Park 变换与 FFT 提取 $f_p$ 分量并求逆得 $2\times 2$ 导纳 [pdf:p5–p6 Sec. III-B, Eq. (19), Fig. 6–Fig. 7]。在输入边缘分布一致假设 $P(\mathbf{X}_s)=P(\mathbf{X}_t)$ 下，用少量目标实测 $D_t$（$m<n$）微调离线模型 [pdf:p5–p6 Sec. III-B]。

**验证边界与未报告项**：
- **验证范围**：① PI+L 滤波 VSC I 迁移至同结构异参数黑箱 VSC II，对比常规双隐藏层 ANN [pdf:p6–p9 Sec. IV-A]；② 迁移至 LCL+主动阻尼 VSC [pdf:p8–p10 Sec. IV-B]；③ VSC II 弱网 2 工况 GNC 预测与硬件实测 [pdf:p9–p11 Sec. IV-C]。
- **方法边界**：文中“PINN”仅据解析导纳对网络层间连接做先验稀疏重构，损失函数未加方程残差项 [pdf:p4–p5 Sec. III-A2, Fig. 5]；频段限 1–100 Hz（在线上限 101 Hz），曲面仅展 $I_d$ 单维 [pdf:p8–p10 Sec. IV]。
- **原文未报告项**：各层神经元数、激活与损失函数、优化器与超参、迁移是否冻结层、训练与推理耗时、阻尼系数 $H_{i1}$ 与 $K_{pwm}$、算例 B 样本数与间隔、“$<1\%$”误差指标定义及在线闭环耗时；实验未含 LCL 主动阻尼 [pdf:p4–p11 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **延时与 PLL** [pdf:p3 Eq. (1)–(3)]：$G_{del}=e^{-1.5T_s s}$；$\Delta\theta=G_{PLL}\Delta V_q$，$G_{PLL}=(s k_{p\text{-}pll}+k_{i\text{-}pll})/[s^2+(s k_{p\text{-}pll}+k_{i\text{-}pll})V_d]$。
- **导纳与分离重构** [pdf:p3–p4 Eq. (10)–(18)]：$Y_{tcl,dq}^m=(I^m+T_{dq}^m)^{-1}Y_{to,dq}^m-G_{cl,dq}^m Y_{PLL}^m$（Fig. 4、Eq. (9) 记 $G_{I,PLL}^m$），改写为 $Y_{dq}^m=(O_{dq}^m-P_{dq}^m V_{dq}^m-Q_{dq}^m I_{dq}^m)(R_{dq}^m)^{-1}$；如 $Y_{dd}=F_1-V_q F_2-V_d F_3-I_q F_4-I_d F_5=G[\cdot]$，幅相为 $\mathrm{Mag}[G]$、$\mathrm{Ang}[G]$。
- **双扰动测阻** [pdf:p5–p6 Eq. (19)]：$Y_{dq}^m=[V_{d1}\ V_{d2};\ V_{q1}\ V_{q2}]^{-1}[I_{d1}\ I_{d2};\ I_{q1}\ I_{q2}]$（原文右下角误印 $I_{q1}$，应为 $I_{q2}$）。

**表 A：VSC I（源域）与 VSC II（目标域）参数（提自图片 Table I）** [pdf:p6 Table I]、[pdf:p9 Sec. IV-B]

| 参数 | 含义 | VSC I | VSC II |
|---|---|---|---|
| $V_{dc}$ | 直流电压 | 700 V | 700 V |
| $f_{sw}$ / $f_0$ | 开关 / 基频 | 20 kHz / 50 Hz | 10 kHz / 50 Hz |
| $L_f$ / $R_{Lf}$ | 逆变电感 / 寄生电阻 | 1 mH / 0.3 mΩ | 3 mH / 0.9 mΩ |
| $K_{p\_i}$ / $K_{i\_i}$ | 电流 PI 比例 / 积分 | 10.5 / 5900 | 31.4 / 16449 |
| $K_{p\_pll}$ / $K_{i\_pll}$ | PLL 比例 / 积分 | 1.2 / 257 | 1.4 / 324 |
| $L_2$ / $C$（算例 B） | LCL 网侧电感 / 电容 | —（L 型） | 3 mH / 5 μF（余同 VSC II；$H_{i1}, K_{pwm}$ 未报） |

**表 B：算例配置、精度对比与实验验证（含图片 Table II）** [pdf:p6–p11 Sec. IV, Table II, Fig. 9–Fig. 21]

| 验证项 | 数据与实验条件 | 量化结果与图轴特征 | 证据页 |
|---|---|---|---|
| 离线预训练 | VSC I 校验仿真；$f_p\in[1,100]$ Hz（1 Hz），$I_d\in[20,70]$ A（1 A） | 生成离线模型 $Y_{\text{VSC-I}}$ | [pdf:p6–p8 Fig. 9–Fig. 10] |
| 算例 A：所提法 | VSC II 实测 $f_p\in[1,101]$ Hz（5 Hz）、$I_d\in[20,70]$ A（5 A），记 200 点；验证 0.1 Hz/0.1 A | 误差 **$<1\%$**；Fig. 13 幅值 $[-1,1]$ dB（$Y_{qq}$ $\pm0.04$ dB）、相 $\pm0.6^\circ$ | [pdf:p7–p9 Fig. 11–Fig. 13] |
| 算例 A：常规 ANN | 同 200 点训练随机双隐藏层 ANN 得 $Y_{\text{VSC-II-O}}$ | 未报均值；Fig. 14 放大（$Y_{dd}$ 相超 $1^\circ$，$Y_{dq}$ $[-1,0]$ dB，$Y_{qd}$ $[-2,0]$ dB） | [pdf:p8–p9 Fig. 14] |
| 算例 B：LCL 阻尼 | 复用 VSC I 离线模型迁移；图轴 $f\in[1,100]$ Hz、电流 $[0,20]$ A（点数未报） | 误差 **$<1\%$**；Fig. 18 幅值 $[-1,1]$ dB（$Y_{dq}$ $\pm0.5$ dB）、相 $[-1,1]^\circ$（$Y_{qq}$ $\pm0.5^\circ$） | [pdf:p9–p10 Fig. 17–Fig. 18] |
| 算例 C：硬件实验 | VSC II，dSPACE DS1007+Chroma 61845，$L_g=18$ mH；Table II（$I_d,I_q,V_d$）：a（18 A, 0 A, 311 V）、b（15 A, 8 A, 311 V） | 预测 a 不稳（NO，包围 $(-1,0)$）、b 稳（YES）；Fig. 21（250 V/div, 10 A/div, 10 ms/div, 10 MS/s）：a 振荡、b 稳态 | [pdf:p9–p11 Table II, Fig. 19–Fig. 21] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产定位 | 核心内容 | 直看原页场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. I | 题名、作者、DOI 与综述 | 核元数据与引文 [1]–[11] |
| [pdf:p2] | Fig. 1、Sec. II | 两点贡献与离线+在线框图 | 核两阶段数据流 |
| [pdf:p3] | Fig. 2–4、Eq. (1)–(10) | VSC 电路、控制与矩阵框图 | 核符号与 Eq. (9)–(10) |
| [pdf:p4] | Sec. III-A、Eq. (11)–(18) | 闭环导纳与分离重构式 | 核 Eq. (13)–(16) 展开 |
| [pdf:p5] | Fig. 5–8、Eq. (19) | 重构 ANN、测阻流程、PI-VSC | 必看 Fig. 5 旁路结构 |
| [pdf:p6] | **Table I（图）**、Fig. 9 | VSC I/II 参数与 VSC I 曲面 | 必看 Table I（文本缺失） |
| [pdf:p7] | Fig. 10–12 | VSC I 模型、200 点散点与曲面 | 看稀疏采样与还原 |
| [pdf:p8] | Fig. 13–15 | 误差曲面对比与 LCL 拓扑 | 必看 Fig. 13/14 误差轴 |
| [pdf:p9] | Fig. 16、**Table II（图）** | LCL 主动阻尼框图、稳定性表 | 必看 Table II（文本缺失） |
| [pdf:p10] | Fig. 17–20 | LCL 误差、Nyquist 图与台架 | 核 Fig. 19 包围与接线 |
| [pdf:p11] | Fig. 21、Sec. V、Refs | 工况 a/b 波形、结论与引文 | 核 Fig. 21 刻度与波形 |
| [pdf:p12] | Biographies | 三位作者履历与方向 | 核作者背景时回查 |
