# Dropout Kolmogorov–Arnold Networks: A Novel Data-Driven Impedance Modeling Approach for Voltage-Source Converters

**作者**：Moetasem Ali, Yasser Abdel-Rady I. Mohamed
**出处**：IEEE Open Journal of Power Electronics, Vol. 6, pp. 562–582
**年份**：2025
**DOI**：10.1109/ojpel.2025.3556430
**Zotero key**：K4ZDH8U5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：21 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
并网 VSC 交互稳定性分析需多工况宽频导纳模型 [pdf:p1–p2 Sec. I]。白盒解析法受厂商保密限制、实测扫频昂贵 [pdf:p2 Sec. I] [pdf:p5 Sec. II.B]；既有 FNN/LSTM 结构复杂、依赖大样本且缺超参与训练优化器系统对比 [pdf:p1–p3 Sec. I]。

### 方法机制
1. **扫频特征**：对 LCL 滤波三相跟网 VSC（PLL、dq 解耦 PI 电流环、SPWM 与死区，无功率/直流外环）[pdf:p4 Fig. 1–2]，PLECS 在 PCC 注入三相电压扰动经 FFT 提 dq 导纳 [Ydd,Ydq,Yqd,Yqq]。输入 I=[f,V,P,Q]，输出拆实/虚部共 8 列（引 [46] 称较幅相更准）[pdf:p8–p9 Sec. III.E]。
2. **KAN 与 DropKAN**：KAN 去线性权重，在边上配置可学习一元函数（silu+B 样条）[pdf:p6 Fig. 3]。因节点级 Dropout 在 KAN 中非齐次、易越样条有效域且无法排除屏蔽节点参与前后向传播，本文引入 DropKAN [25]：对激活后输出施加伯努利掩码 H_i（仅作用于样条项）并乘 1/(1−u) 保持期望一致，缓解共适应与过拟合 [pdf:p7–p8 Sec. III.B]。
3. **优化与扫描**：用 TF 集成的 Optuna（初寻 100 试验，对比 500 轮）优化 7 项超参（对比 GPyOpt/Hyperopt/Scikit-learn），再以 Adam（对比 Nadam/RMSprop）最小化 MSE [pdf:p8 Sec. III.C–D] [pdf:p13 Sec. IV.B]；训练后连续扫描导纳实部以定位负电导工况 [pdf:p18–p19 Sec. IV.E]。

### 精确边界条件
- **已验证范围**：PLECS 仿真 30 kW/30 kVAr LCL 跟网 VSC，f∈[1,400] Hz（对数 20 点）、V∈[0.9,1.1] pu、P,Q∈[−1,1] pu（调制比≤1.0、变流器侧电流<110% 额定）[pdf:p9 Sec. IV]；含 1600/800 点、输入 P/Q 加 0.001/0.0001 pu 噪声测试 [pdf:p10 Fig. 7–8] [pdf:p16 Fig. 17]，及 [19] 开源实验校验 R-L VSC 数据（InvNet，1084 OPs）跨系统对比 [pdf:p18 Sec. IV.D]。
- **显式前置条件**：扫频维持 (V,P,Q) 不变的小信号稳态与恒定 Vdc=700 V [pdf:p5 Table 2] [pdf:p9 Fig. 5]；需离线仿真或实测覆盖目标域，作者注明 Optuna 未必普适所有系统 [pdf:p13 Sec. IV.B]。
- **本文未涵盖或未报告**：无自建样机硬件扫频 [pdf:p9 Sec. IV]；未含构网 VSC、直流电压外环、弱网多机耦合及 >400 Hz（含 1 kHz 谐振点）[pdf:p5 Table 2] [pdf:p9 Sec. IV]；未做闭环广义奈奎斯特判稳或阻抗重塑验证（列为未来工作）[pdf:p19 Sec. IV.E]；未报告样条网格 J 与阶数 T_b、FNN/LSTM/KAN 完整超参与参数量、800 点定量 MSE/耗时及 V/Q 维 3D 曲面 [pdf:p6 Sec. III.A] [pdf:p11 Sec. IV.A]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与配置
- **解析导纳** [pdf:p4–p5 Sec. II]：Id_ref=0.816 P/Vg、Iq_ref=0.816 Q/Vg（式 1，Vq=0）；计延时 G_delay、G_id、解耦环 I_de、PLL 传函 G_PLL、扰动阵 G_PLLi/G_PLLd 与开环导纳 Y_ool（式 2–8），闭环导纳（式 9）Y_out=[I−G_delay G_id I_de]⁻¹[G_delay G_id(G_PLLd+I_de G_PLLi)+Y_ool]。
- **KAN/DropKAN** [pdf:p6–p7 Sec. III.A–B]：KAN(x)=(Φ_{L-1}∘…∘Φ_0)x（式 13）；KΦ_{j,i}=w_k silu(x_i)+w_v∑c_q B_q(x_i)（式 14–16，w_v=1，w_k Xavier，c_q~N(0,0.1²)，参数 O(N²L(J+T_b))）。DropKAN（式 19–21）：x'_{new_{l+1,j}}=[1/(1−u)]∑H_i Φ_{j,i} x_i，Φ_{j,i}=w_k b(x_i)+H_i w_v spline(x_i)；MSE=(1/n)∑(y_ip−y_i)²（式 22）[pdf:p9 Sec. III.G]。
- **参数与平台** [pdf:p5 Table 2] [pdf:p9–p10 Sec. IV]：400 V/50 Hz/30 kW/30 kVAr/Vdc=700 V；LCL：L1=7 mH(22.3 mΩ)、L2=1 mH(80 mΩ)、C=100 μF、Rd=21.5 mΩ、f_res=1 kHz；fs=10 kHz，Ts=100 μs；PLL 150 rad/s/60°(1.36 rad²·V/s，302.19 rad³/s)；电流环 τ=1.4 ms(5 V/A，500 V/A·s)。PLECS + Python 3.11.9/TF/Optuna，i7-13700 CPU(2.10 GHz)，1000 轮。

### 核心量化表
表 2-1 四网络对比（1600 点，Table 3 [pdf:p11 Table 3]，括号按 DropKAN=100%）

| 指标 | FNN | LSTM | KAN | DropKAN |
|---|---|---|---|---|
| 训练(s) | 55.6(119.82%) | 61.8(133.18%) | 48.5(104.52%) | 46.4(100%) |
| 预测(s) | 0.127(125.74%) | 0.254(251.48%) | 0.117(115.84%) | 0.101(100%) |
| 层数 | 5(250%) | 3(150%) | 3(150%) | 2(100%) |
| MSE | 0.0098(137.52%) | 0.0093(130.5%) | 0.0085(119.28%) | 0.007126(100%) |

表 2-2 优化器交叉结果（层/MSE，Table 4–5 [pdf:p15 Table 4] [pdf:p18 Table 5]）

| 优化器 | Adam 超参(LR/衰轮/衰率/函数/Drop/Batch) | Adam | Nadam | RMSprop |
|---|---|---|---|---|
| GPyOpt | 0.01/197/0.9/[5,5,26]/[0.02,0.07,0.01]/256 | 3/0.0073 | 3/0.0081 | 1/0.0082 |
| Hyperopt | 0.01414/128/0.7684/[15,25,3]/[0.05,0.03,0.01]/64 | 3/0.007712 | 3/0.0085 | 1/0.0087 |
| Scikit-learn | 0.00595/37/0.72544/[10,24,20]/[0.01,0.08,0.05]/512 | 3/0.007682 | 3/0.0082 | 3/0.0078 |
| Optuna | 0.00762/72/0.65332/[9,28]/[0.01,0.01]/512 | 2/0.007126 | 2/0.0077 | 1/0.0075 |

- **附加测试**：①含噪(P/Q 加 0.001/0.0001 pu) DropKAN MSE=0.008<无噪 KAN(0.0085)[pdf:p16 Fig. 17]；②[19] R-L VSC(1084 OPs)：DropKAN(1层) vs. FNN(5层) MSE 1.07e-4 vs. 6.4e-4(16.7%)，训练 5m15s vs. 12m42s(41.33%)[pdf:p18 Fig. 21]；③无源性(Table 6)：Ydd 无负电导，Yqq 125 处负电导，最负 −0.0072 S(83.33 Hz, V=0.9, P=0.2, Q=−0.6 pu)，Top-10 中 16.67 Hz 占 4 处(P=0)[pdf:p19 Table 6]。
- **口径微差**：①划分 Sec. III.F 称 70%/15%/15%(Fig. 5 图例 1119/239/241，合 1599)[pdf:p9 Fig. 5]，Sec. IV.A 又称测试集 30%[pdf:p11 Sec. IV.A]；②Sec. V 将表 3 FNN 超出 DropKAN 的 19.82%/25.74%/150%/37.52% 直称降幅(以 FNN 为分母实为 16.55%/20.47%/60.0%/27.29%)[pdf:p19 Sec. V]；③含噪 MSE 0.008 称增 14.3%(相对 0.007126 为 12.26%)，Fig. 14 末轮训练/验证损失 0.0094/0.0074[pdf:p13 Sec. IV.B] [pdf:p16 Sec. IV.B]；④Sec. III.B 称 u=0 排除、u=1 保留，而式 19 缩放 1/(1−u) 且 Drop=[0.01,0.01][pdf:p7 Sec. III.B] [pdf:p15 Table 4]；⑤全 6 表为嵌入图(文本层缺数据)，正文多处残留“data-driven models data-driven models”笔误(疑替换 black-box 所致)[pdf:p2–p4 Sec. I–II]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与内容摘要（直看场景） |
|---|---|
| [pdf:p1 首页] | 题名/Abstract/Sec. I 元数据与背景 |
| [pdf:p2 引言] | 状态空间 vs. 阻抗法与 ML 综述 |
| [pdf:p3 表1] | Table 1 定性图嵌表与三贡献 |
| [pdf:p4 图1–2] | VSC+LCL 扫频、GFL 控制框图与式 1 |
| [pdf:p5 表2] | Table 2 参数图嵌表与解析式 2–9 |
| [pdf:p6 图3] | 三层 KAN 结构、样条激活与式 10–16 |
| [pdf:p7 图4] | 三层 DropKAN 结构与掩码式 17–21 |
| [pdf:p8 节3] | 四超参/三训练优化器与 I/O 维度 |
| [pdf:p9 图5] | (V,P,Q) 分布(1119/239/241)与工况 |
| [pdf:p10 图6–8] | 工作流、1600/800 点训练损失曲线 |
| [pdf:p11 表3] | Fig. 9 3D 导纳面与 Table 3 图嵌表 |
| [pdf:p12 图10–11] | Adam 误差 3D 图与 4 工况 Yqq 拟合 |
| [pdf:p13 图12] | 四网络 Yqq 频域对比与 LR 讨论 |
| [pdf:p14 图13] | 八维归一化与实际误差 PDF 图 |
| [pdf:p15 表4] | Table 4 超参图嵌表、Fig. 14–15 |
| [pdf:p16 图16–18] | 批大小、含噪、Nadam/RMSprop 曲线 |
| [pdf:p17 图19–20] | Nadam/RMSprop 八维误差 3D 曲面 |
| [pdf:p18 表5] | Table 5 图嵌表与 Fig. 21 跨系统对比 |
| [pdf:p19 表6] | Table 6 Yqq 负电导表与全文结论 |
| [pdf:p20 文献] | References [5]–[49]（含 [19][24][25]） |
| [pdf:p21 作者] | 两位作者履历与照片 |
