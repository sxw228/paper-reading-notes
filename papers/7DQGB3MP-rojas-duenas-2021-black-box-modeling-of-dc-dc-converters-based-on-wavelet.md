# Black-Box Modeling of DC-DC Converters based on Wavelet Convolutional Neural Networks

**作者**：Gabriel Rojas-Dueñas, Jordi-Roger Riba and Manuel Moreno-Eguilaz
**出处**：IEEE Transactions on Instrumentation and Measurement（按 DOI 对应，源 PDF 未印页眉）
**年份**：2021
**DOI**：10.1109/tim.2021.3098377
**Zotero key**：7DQGB3MP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：多电飞机（MEA）商用开关变换器不公开拓扑、参数及导通模式（CCM/DCM），仅端口可测 [pdf:p1–p2 Sec. I] [pdf:p6 Sec. III-A]。本文面向 270 V 转 28 V 隔离降压变换器，提出离线非侵入式小波卷积神经网络（WCNN）黑盒模型，复现稳态均值、开关纹波与负载突变暂态，无需 CCM/DCM 先验 [pdf:p1–p2]。
- **方法机制**：以输入电压 $V_{in}$ 与输出电流 $I_{out}$ 为输入（$V_{in}$ 扰动含暂态信息），以输入电流 $I_{in}$ 与输出电压 $V_{out}$ 为输出 [pdf:p3–p4 Sec. II-C]。实测等步长时序经低通滤波、归一化及 Daubechies 10（db10）多级离散小波变换（DWT）得近似分量 $A_0$ 与细节分量 $D_0,\dots,D_n$ [pdf:p3 Sec. II-B] [pdf:p4–p5 Sec. II-D]；重组为 3-D 张量（$x$: DWT 步数，$y$: $V_{in}/I_{out}$ 分解特征，$z$: 训练实验数，单次预测无 $z$ 轴），输出经逆向重排与逆离散小波变换（IDWT）还原 $I_{in}(t), V_{out}(t)$ [pdf:p4 Fig. 2–Fig. 3]。隐藏层共 6 阶段（Conv1 → Max pooling → Conv2 → Max pooling → FC → RMSE 回归层），配批归一化（BN）与 ReLU，用 Adam 与 $10^{-4}$ L2 正则训练，经贝叶斯优化（BOA，顺序训练 30 个网络）调优滤波器数、宽、高、学习率（LR）与梯度衰减因子（GDF）[pdf:p3–p5 Sec. II-A–D, Fig. 3–4] [pdf:p7 Sec. IV]。
- **验证边界**：仅在单台 500 W 航空模块带 8 路 28 V 恒功率负载（CPL）台架验证；高压名义电压固定 270 V，仅做 28 V 侧负载投切，未测输入电压阶跃（标称 160–420 V）或跨型号迁移；测试集 $I_{in}$ 覆盖 0–1.4 A [pdf:p5–p6 Sec. III] [pdf:p8 Fig. 12]。作者声称换分类层可用于故障诊断并推广至他型变换器，但无实验验证 [pdf:p1–p2]。
- **原文未报告项**：未报告 DWT 分解层数 $n$、单次采样点数/时长、张量与全连接层维度及两层卷积参数是否一致 [pdf:p3–p4] [pdf:p7]；未报告低通滤波类型/截止频率、归一化公式及 Table 5 RMSE 单位 [pdf:p4–p5] [pdf:p7]；Fig. 3 未标 BN/ReLU 位置，未述池化维度与步长/填充 [pdf:p4] [pdf:p7 Table 4]；BOA 及 Table 4 记 500 epochs 而正文终训记 3000 epochs，未单列 BOA 总耗时与单次推理时延 [pdf:p7 Sec. IV]；基线仅给 LSTM-NN（1 层 35 单元、LR 0.04、GDF 0.99、L2 $10^{-4}$）与 WANN 的 Hurst 阈值（>0.5），未详述 NARX/Polytopic 配置；代码数据需邮件联系作者 [pdf:p5] [pdf:p7]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式
- **卷积/激活/ReLU**：$C_k = W_k * x$（Eq. (1)），$Y_k = f(C_k)$（Eq. (2)），ReLU $f(x)=x\;(x\ge 0)$、$0\;(x<0)$（Eq. (6)）[pdf:p3–p4 Sec. II-A & II-C]。
- **批归一化**：$\hat{x}_i = (x_i-\mu_B)/\sqrt{\sigma_B^2+\varepsilon}$（Eq. (3)），$y_i = \gamma\hat{x}_i+\beta$（Eq. (4)）[pdf:p3 Sec. II-A]。
- **多级 DWT（按原文系数）**：$\mathrm{DWT}(j,k)=\frac{1}{2^j}\int f(t)\psi((t-k2^j)/2^j)dt$（Eq. (5)），$\psi$ 为 db10 [pdf:p3 Sec. II-B]。

### 2.2 实验台架与超参数
- **被测模块（Table 1）**：Vicor `DCM3714xD2K31E0yzz`，输入 160–420 V，输出 27.86–28.14 V（纹波 220 mV），500 W / 17.86 A，700 kHz，效率 90%–93.7% [pdf:p6 Table 1]。
- **供电与 8 路 CPL（Table 2）**：50 Hz 整流至 270 V；28 V 母线并接 4 类各 2 台（串功率管由 PC+MCU 投切）：Buck（TI `TPS40200EVM-002`, 3.3 V/8.25 W/200 kHz/1.5 Ω）、Buck-Boost（Vicor `PI3741-01-EVAL1`, 48 V/150 W/750 kHz/30 Ω）、Forward（Maxim `MAX17599`, 5 V/40 W/350 kHz/0.68 Ω）、Flyback（TI `LM5161PWPBKEVM`, 12 V/12 W/300 kHz/16 Ω）[pdf:p6 Fig. 6–7, Table 2]。
- **采集与样本**：Tektronix MDO3024（200 MHz, 2.5 GS/s）、TCP0030A×2（0.001–20 A, 120 MHz）与 THDP200×2，Python 同步采集；1000 组负载突变（训 500/验 250/测 250），每组 5 向量（$t,V_{in},I_{in},V_{out},I_{out}$），采样率 2.5 MHz [pdf:p6–p7 Sec. III-B]。
- **训练参数（Table 3–4）**：MATLAB Deep Learning Toolbox + RTX 2080 Super；Adam，Mini-batch 128，验证间隔 15 epochs，L2 $10^{-4}$，Pool 5，BOA 期 500 epochs（30 组），终训 3000 epochs；BOA 最优：滤波器 11（1–15）、宽 3（1–15）、高 10（1–15）、LR 0.02661（0.001–0.1）、GDF 0.8006（0.8–0.99）[pdf:p7 Table 3–4]。

### 2.3 测试集核心量化对照（Table 5 与 Fig. 9–12）
| 方法 | RMSE ($I_{in}$) | RMSE ($V_{out}$) | $R^2$ ($I_{in}$) | $R^2$ ($V_{out}$) | Time elapsed |
|---|---|---|---|---|---|
| Proposed WCNN | 0.0093 | 0.0077 | 0.9965 | 0.9956 | 515 s |
| CNN without DWT | 0.0094 | 0.0082 | 0.9958 | 0.9931 | 1332 s |
| LSTM-NN | 0.0136 | 0.0130 | 0.9854 | 0.9684 | 4092 s |
| WANN | 0.0184 | 0.0145 | 0.9720 | 0.9706 | 205 s |
| NARX NN [17] | 0.0202 | 0.144 | 0.9748 | 0.9680 | 9503 s |
| Polytopic [13] | 0.217 | 0.198 | 0.9669 | 0.9651 | 57 s |

- **波形与回归**：Table 5 见 [pdf:p7 Table 5]；270 V 稳态（13–16 μs）下 WCNN/CNN 复现 ~700 kHz 纹波，余 4 法仅近均值 [pdf:p7 Fig. 9]；264.2→148.8 W 暂态（原文记 load connection；0–70 ms 及 10–20 ms 放大）下 WCNN/CNN 紧贴 $V_{out}$ 超调（>28.4 V）与 $I_{in}$ 跌落恢复 [pdf:p7–p8 Fig. 10–11]；测试集回归斜率 $m=1.0003$（$I_{in}$, 0–1.4 A）与 $m=0.9996$（$V_{out}$, 27.6–28.4 V）[pdf:p8 Fig. 12]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 内容概要 | 直看原页场景 |
|---|---|---|---|
| p1 | Title, Abstract, Sec. I | 原题、作者/UPC 单位、基金与建模背景 [pdf:p1] | 核首页题名与署名 |
| p2 | Sec. I–II-A, Fig. 1 | 现有方法局限、WCNN 目标与 CNN 示意 [pdf:p2] | 查引言与 CNN 框架 |
| p3 | Sec. II-A–C, Eq. (1)–(5) | 卷积、激活、BN 与 db10 多级 DWT 公式 [pdf:p3] | 核 Eq. (5) 系数 $\frac{1}{2^j}$ |
| p4 | Sec. II-C–D, Eq. (6), Fig. 2–3 | 时序转 3-D 张量、WCNN 框图与 ReLU [pdf:p4] | 复现张量轴与层序 |
| p5 | Sec. II-D, III-A, Fig. 4–5 | 训练/BOA 流程、基线及 MEA 配电拓扑 [pdf:p5] | 核训练闭环与拓扑 |
| p6 | Sec. III-A–B, Table 1–2, Fig. 6–7 | 采集框图、台架实拍与主模块/CPL 参数 [pdf:p6] | 核接线、探头与负载 |
| p7 | Sec. III-B, IV, Table 3–5, Fig. 8–9 | 样本划分、BOA 表/损失面、Table 5 与稳态纹波 [pdf:p7] | 查敏感面与 700 kHz 纹波 |
| p8 | Sec. IV–V, Fig. 10–12, Refs [1]–[16] | 暂态波形、测试集散点斜率 $m$ 与结论 [pdf:p8] | 核暂态超调与散点 |
| p9 | Refs [17]–[38], Biographies | 参考文献 [17]–[38] 与作者履历 [pdf:p9] | 追基线出处与作者 |
