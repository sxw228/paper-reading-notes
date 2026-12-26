# Analysis of Transfer Learning for Output Impedance Estimation of Power Electronics Converters

**作者**：Andrea Zilio, Nicola Balasso, Alberto Bregantin, Davide Biadene, Tommaso Caldognetto and Paolo Mattavelli
**出处**：2024 IEEE Energy Conversion Congress and Exposition (ECCE)
**年份**：2024
**DOI**：10.1109/ecce55643.2024.10861445
**Zotero key**：WJ2XGA3M
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

电力电子变换器（EPC）并网小信号稳定性常以输出阻抗判据评估；传统逐工况扫频耗时长、数据量大，常规神经网络（NN）则需大样本且强绑定拓扑与控制参数 [pdf:p1 Sec. I]。本文评估迁移学习（TL）阻抗估计框架：先合并 3 台同拓扑、不同参数的源变换器数据预训练，再用第 4 台目标变换器子集微调，并与从头训练（Scratch）对比 [pdf:p2 Fig. 1, Sec. II] [pdf:p3–p6 Sec. III–V]。网络输入为工况与分析频率 f，输出该频率下的复导纳或阻抗实虚部（单相逆变器仅评幅值）[pdf:p2 Sec. II] [pdf:p6 Sec. V]。

**两种策略** [pdf:p2 Sec. II] [pdf:p4 Sec. III.C–D]：
- **TL1（全网重训练）**：结构不变，更新全部权重，微调学习率由 0.001 降至 0.0001 以加大新数据权重 [pdf:p3 Sec. III.A] [pdf:p4 Sec. III.C]。
- **TL2（替换末端层）**：移除末两层并冻结前序层，新增同结构两层并仅训新增层；不适用于单隐藏层（Mdl4、Mdl5），训练参数更少且可适配输出维度变化 [pdf:p2 Sec. II] [pdf:p4 Sec. III.D]。

**边界与未报告项**：
- **验证边界**：三相两电平并网变流器、闭环 DC-DC Boost、单相全桥逆变器 3 案例均仅验证**同拓扑跨参数迁移** [pdf:p2–p7 Sec. III–V]。虽提及跨拓扑与实验微调，全文无跨拓扑测试、样机扫频、含噪实测、稳定性闭环校验或嵌入式部署 [pdf:p1 Sec. I] [pdf:p2–p7 Sec. III–V]。三相源自 [13] 解析 dq 导纳模型，Boost 来自 MATLAB/Simulink 仿真，单相逆变器正文未写软件、Fig. 14 图注标解析模型 [pdf:p2 Sec. III.A] [pdf:p5 Sec. IV] [pdf:p7 Fig. 14]。
- **原文未报告**：深度学习框架、训练耗时、特征归一化与频率缩放、TL2 微调学习率、随机种子与方差、案例 2 与 3 测试集规模、单相逆变器相位及精确 MSE 或 RMSE 数值表 [pdf:p3–p7 Sec. III–V]。
- **图文差异**：案例 1 正文写“1 and 3 kHz”，Fig. 4、7 横轴约 2 Hz–3 kHz [pdf:p3 Fig. 4] [pdf:p5 Fig. 7]；Fig. 6 图注标 EPC 1 而正文面向 EPC 4 [pdf:p4 Fig. 6]；案例 2 并列 1,200 点与 3,600→400 工况，Fig. 9 纵轴印 Y（图注为 Z），Fig. 11 文写 5%、图注 10% [pdf:p5 Fig. 9] [pdf:p6 Fig. 11]；案例 3 写“10 and 20 kHz”（Fig. 14 轴 10 Hz–20 kHz），文选 Mdl3 但 Fig. 13(b) 图例印 Mdl1、Fig. 13(a) 无 Mdl4 [pdf:p6 Sec. V] [pdf:p7 Fig. 13–14]。

## 2. 关键公式、实验配置与核心量化表

**公式与指标**：全文**无编号数学公式** [pdf:p1–p7]。输出阻抗定义为端口电压与电流频域复比值，三相采用 [13] 的 dq 导纳 Ydd、Ydq、Yqd、Yqq [pdf:p1 Sec. I] [pdf:p2 Sec. III]。训练最小化 MSE；正文提及验证用 RMSE，但全文仅绘对数纵轴 MSE 曲线，无 RMSE 数值 [pdf:p3 Sec. III.A]。

**架构与超参数**：Adam（初学率 0.001，TL1 微调 0.0001）、batch size 64、最大 2,000 epochs、验证损失连续 50 epochs 变化 <0.0001 早停，RTX 3070 Ti 训练 [pdf:p3 Sec. III.A] [pdf:p4 Sec. III.C]。6 种网络按三相 3 输入 8 输出报参数量（案例 2、3 沿用同标称）[pdf:p3 Sec. III.A] [pdf:p5 Sec. IV]：Mdl1（20-15-5, Sigmoid, 511）、Mdl2（30-5, Sigmoid, 311）、Mdl3（40-20-15-5, Sigmoid, 1,411）、Mdl4（49, Sigmoid, 486）、Mdl5（49, ReLU, 486）、Mdl6（60-40-20-15-5, Sigmoid, 3,931）；TL2 仅用于 Mdl1、Mdl3、Mdl6 [pdf:p4 Sec. III.D]。

**三案例参数表（TABLE I–III，前 3 台预训练、第 4 台微调）**：

| 案例与共同参数 | 参数 | 源 1 | 源 2 | 源 3 | 目标 4 |
|---|---|---|---|---|---|
| 三相并网（TABLE I）[pdf:p2]<br>fsw=10 kHz, Vg,rms=380 V, Cdc=2000 μF, Vdc=1140 V | Pn (kW)<br>BW CC, DVC, PLL (Hz) | 300<br>1000, 25, 5 | 500<br>750, 15, 5 | 100<br>2000, 25, 10 | 800<br>600, 15, 2 |
| Boost（TABLE II）[pdf:p5]<br>Vin=12 V, Vo,nom=30 V, fs=100 kHz | L (μH), C (μF)<br>BWc (kHz), φc (°)<br>BWv (kHz), φv (°) | 20, 47<br>30, 80<br>3, 60 | 32, 65.8<br>30, 60<br>3, 70 | 16.6, 30<br>25, 70<br>2.5, 60 | 28, 30<br>30, 70<br>3.5, 70 |
| 单相逆变器（TABLE III）[pdf:p6]<br>fsw=100 kHz, Vdc,nom=400 V, Vg,nom=230 V, Cdc=3 mF | L (μH), C (μF)<br>BWc (kHz), φc (°)<br>BWv (kHz), φv (°) | 340, 5.7<br>10, 80<br>10, 70 | 408, 5.2<br>5, 70<br>15, 60 | 309, 6.3<br>6, 60<br>12, 80 | 374, 7.4<br>30, 70<br>8, 80 |

**实验条件与曲线对比（精确 MSE 未列表）**：

| 案例 | I/O 范围与数据规模 | 模型与微调比例 | 曲线核心结果 |
|---|---|---|---|
| 三相并网 [pdf:p2–p5] | P, Q∈[0,1] p.u., 20 对数频点；8 维 dq 导纳；单台 8,000 点（400 工况）减 36% 至 256，预训练 768，测试 64 | TL1 用 Mdl4、Mdl5；TL2 用 Mdl1；5%–75%（Fig. 7 用 10%） | Fig. 5–6：TL1 < TL2 < Scratch，小样本优势大；Fig. 7（P=0.45, Q=0.22 p.u.）Ydd 相近，Yqq 以 TL1 最准 [pdf:p4–p5] |
| Boost [pdf:p4–p6] | Io∈[0.1,0.6] A, Vo,ref∈[20,30] V, f∈[10 Hz, 30 kHz]；Z 实虚部；文列 1,200 点与 3,600→400 工况 | Mdl3（较 Mdl6 折中）；5%–75%（Fig. 11 文写 5%、图注 10%） | Fig. 10：TL1 略优 Scratch，**TL2 误差高于 Scratch 与 TL1**；Fig. 11（注 DCM 21.2 V, 0.40 A；CCM 23.2 V, 0.11 A）幅频 TL1 最佳 [pdf:p5–p6] |
| 单相逆变器 [pdf:p6–p7] | Idc∈[0.5,20] A, Vdc∈[350,450] V, 图轴 10 Hz–20 kHz；仅幅值 \|Z\|（dB）；625 工况减 64% 至 225 | 文选 Mdl3（Fig. 13(b) 图例 Mdl1）；5%–75%（Fig. 14 用 5%） | Fig. 13(b)：TL1 < TL2 < Scratch；Fig. 14（422 V, 1.2 A；376 V, 19.2 A）Scratch 在 100 Hz 附近失真显著，TL1 准确跟踪 [pdf:p6–p7] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心资产 | 内容与直看源页图场景 |
|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 署名单位、ECCE 2024 边栏与 DOI；回查卷页（1841–1847）与引言原文 |
| [pdf:p2] | Fig. 1–2, TABLE I, Sec. II–III | TL 流程、TL1/TL2 定义、三相及控制框图、TABLE I；核对信号流与表值 |
| [pdf:p3] | Sec. III.A–B, Fig. 3–4 | Mdl1–Mdl6 与超参数、EPC 1 缩减 MSE 及 Bode 图；看 >50% 拐点与相位 |
| [pdf:p4] | Fig. 5–6, Sec. III.C–D, Sec. IV 始 | TL1/TL2 细则、Scratch 与 TL 随比例 MSE 曲线；看 5%–75% 差与 Fig. 6 注 |
| [pdf:p5] | Fig. 7–9, TABLE II, Sec. IV 续 | EPC 4 Bode、Boost 双环 PI 限幅图、TABLE II、DC4 缩减 MSE；核电路与纵轴 |
| [pdf:p6] | Fig. 10–12, TABLE III, Sec. V | DC4 三法 MSE 与 Bode、单相全桥及控制框图、TABLE III；看 TL2 负迁移曲线 |
| [pdf:p7] | Fig. 13–14, Sec. VI, Ack., Ref. | INV4 幅值 MSE 与 5% 幅频图、结论、NEST 致谢与 13 文献；看 100 Hz 拟合 |
