# Artificial Intelligence Aided Black-Box Modeling of Three-Phase Single-Stage Photovoltaic Inverter Systems

**作者**：Yuxi Men, Junhui Zhang, Xiaonan Lu, Tianqi Hong
**出处**：IEEE Transactions on Industry Applications, Vol. 61, No. 2, pp. 3317–3328（2023 IEEE ECCE 会议论文扩展版）
**年份**：2025
**DOI**：10.1109/tia.2025.3532415
**Zotero key**：3PR5MK85
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高渗透率光伏等逆变器型电源（IBR）接入配电网时，厂商通常不公开电力电子变换器（PEC）的拓扑、元件与控制参数，导致白箱建模困难且在大规模系统中计算负担重 [pdf:p1–p2 Sec. I]。本文提出基于非线性自回归外生输入神经网络（NARX NN）的离线数据驱动黑箱建模方法，仅利用端口输入/输出测量数据预测三相单级光伏逆变器及多逆变器系统的动态响应 [pdf:p1 Abstract] [pdf:p5 Sec. IV]。

### 方法机制
1. **黑箱路线选择**：综述 PEC 线性（LTI、CLLSS、多面体）与非线性（Hammerstein–Wiener、NARX、ANN）黑箱方法，选用融合历史输出反馈与多层前馈网络的 NARX NN 以兼顾时序记忆与强非线性耦合 [pdf:p3 Sec. II]。
2. **验证基准模型**：针对三相单级光伏逆变器（LCL 滤波、本地负荷、PCC 线路及交流电网），建立含一次（下垂+PI 电压电流双闭环）、二次（PI 消除频率/幅值稳态误差）、三次（并网 PCC 功率 PI 调节）控制及 PLL 的 25 阶大信号平均模型，连同 Simulink 开关模型验证黑箱输出 [pdf:p3–p5 Sec. III] [pdf:p7 Sec. V.A]。
3. **离线 NARX NN 流程**：定位为可迁移离线系统分析模型，无需部署于逆变器实时控制板 [pdf:p5 Sec. IV]。三相交流实测经 PLL 转至 $dq$ 轴以提升训练效率，按需降采样并归一化至 $[-1, 1]$，预测后反归一化 [pdf:p6 Sec. IV] [pdf:p8–p9 Sec. V.B]。网络隐层采用 $\mathrm{tansig}(\cdot)$ 激活，输出层线性映射，由 Levenberg–Marquardt（LM）算法离线迭代优化权重 $\mathbf{W}$ 与偏置 $\mathbf{b}$ [pdf:p5–p6 Sec. IV]。超参数从单隐层少神经元（如 5 个）与 1 步延迟起步，按场景试错调优，并结合多样化暂态数据集与 $k$ 折交叉验证抑过拟合 [pdf:p6–p7 Sec. IV]。

### 精确边界条件
- **已验证范围**：(1) Simulink 三相单级光伏逆变器（三层分层控制，孤岛与并网切换）仿真，对比开关与 25 阶平均模型 [pdf:p7–p8 Sec. V.A]；(2) NREL 工业 20 kW GFL 光伏逆变器与 30 kW 储能逆变器电压阶跃硬件实测 [pdf:p7–p9 Sec. V.B]；(3) 多厂商硬件台 GFM1 逆变器在电网电压幅值、频率（含失稳脱网）及相位跳变下的实测 [pdf:p9–p11 Sec. V.C]。
- **显式前置条件**：训练集需充分覆盖稳态与目标暂态工况，否则暂态/故障预测精度下降 [pdf:p7 Sec. IV]；各场景需独立试错确定隐层数、神经元数与延迟步长 [pdf:p6 Sec. IV] [pdf:p9–p11 Sec. V.C]；三相交流实测需经 PLL 转换至 $dq$ 坐标系 [pdf:p8–p9 Sec. V.B–C]。
- **本文未涵盖或未报告**：仿真主电路元件值、PI 增益、下垂系数、$\omega_c$ 与开关频率 [pdf:p4–p5 Sec. III] [pdf:p7 Sec. V.A]；采样率与降采样倍数、训练/验证集划分比例、$k$ 折具体折数、训练与推理耗时、硬件算力配置，以及验证时采用开环（串并联）抑或闭环（并联）递归模式均原文未报告 [pdf:p6–p11 Sec. IV–V]。未展示 $v_q$ 预测、三相不平衡故障、开关高频纹波、跨未见工况外推，亦未与 HW/LSTM/RNN 等方法同台定量对比或部署于实时控制器 [pdf:p5 Sec. IV] [pdf:p7–p11 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
1. **分层控制与 25 阶平均模型** [pdf:p4–p5 Eq. (1)–(11)]：一次控制含 LPF 功率（截止频率 $\omega_c$）、下垂 $\omega_{\mathrm{inv}}=\omega^*-m_p(P-P^*)$ 与 $v_{od}^*=E^*-n_q(Q-Q^*)$（$v_{oq}^*=0$）、相角差 $\delta=\int(\omega_{\mathrm{inv}}-\omega_{\mathrm{com}})\mathrm{d}t$ 及带解耦项的电压/电流 PI 环 [pdf:p4 Eq. (1)–(4.2)]；二次/三次控制为 PI 补偿，PCC 电压经虚拟大电阻 $R_v$ 表示为 $v_{\mathrm{pcc}dq}=R_v(i_{odq}-i_{Ldq}-i_{\mathrm{pcc}dq})$，配合 PLL 与主电路（$L_f,C_f,L_c,L_L,L_{\mathrm{pcc}}$）状态方程构成 25 阶非线性模型 $\dot{x}=g(x)$，用龙格–库塔法求解 [pdf:p4–p5 Eq. (5.1)–(11)] [pdf:p7 Sec. V.A]。
2. **NARX NN 与评价指标** [pdf:p5–p7 Eq. (12)–(18)]：
   - 映射与前向：$y_t = f(u_t,\dots,u_{t-d_u}, y_{t-1},\dots,y_{t-d_y})$；第 $n$ 隐层 $\mathbf{z}^n = \mathbf{W}^n\mathbf{a}^{n-1}+\mathbf{b}^n$，$\mathbf{a}^n=\mathrm{tansig}(\mathbf{z}^n)$；输出 $\hat{\mathbf{y}}=\mathbf{W}^{n+1}\mathbf{a}^n+\mathbf{b}^{n+1}$ [pdf:p5–p6 Eq. (12)–(15)]。
   - 指标（$\mathbf{Y},\tilde{\mathbf{Y}},\bar{\mathbf{Y}}$ 为实测、估计与均值向量，$N$ 为样本数，误差目标 $<5\%$）[pdf:p7 Eq. (16)–(18)]：
     $$\mathrm{MSE}=\frac{1}{N}\|\mathbf{Y}-\tilde{\mathbf{Y}}\|^2,\ \mathrm{NMSE}=\frac{\|\mathbf{Y}-\tilde{\mathbf{Y}}\|^2}{\|\mathbf{Y}-\bar{\mathbf{Y}}\|^2},\ \mathrm{FD}=(1-\sqrt{\mathrm{NMSE}})\cdot 100\%$$

### 实验配置
- **仿真（MATLAB/Simulink）**：0–10 s 孤岛模式（$t_1=4$ s 投入二次控制）；25–50 s 并网三次控制（$t_2=30$ s 有功/无功参考升至 0.05 p.u.，$t_3=40$ s 降回 0）[pdf:p7–p8 Sec. V.A]。
- **单逆变器实测（NREL）**：60 Hz 电网电压 0.875–1.1 p.u.（步长 0.025 p.u.）阶跃；20 kW 商业 GFL 光伏逆变器受直流源限制测 75%/50%/25% 光照（500 s）；30 kW 商业储能逆变器测 100%/75%/50%/25% 有功设定双向电流（1200 s）[pdf:p7–p9 Sec. V.B]。
- **多逆变器硬件台（称 1-MW 级）**：277/480 V 母线含 GFM1（250 kVA）、GFL 储能（125 kVA）、GFM2（125 kVA，均配可控电池模拟器与 $\Delta$-Y 变压器）、柴油发电机、750 kVA 负载箱与 540 kVA 电网模拟器（RTDS 控压、笔记本调度），取 GFM1 端数据测试三类扰动 [pdf:p2 Sec. I] [pdf:p9 Sec. V.C]。

### 核心量化表（按正文各算例汇总；原文未单列汇总表）

| 算例与工况 | 输入/输出 | 坐标与单位 | 隐层（神经元） | 延迟 | MSE | NMSE | FD | 源页 |
|---|---|---|---|---|---|---|---|---|
| 仿真：三相单级光伏（分层控制） | $i_{\mathrm{pcc}}$/$v_{\mathrm{pcc}}$ | p.u. | 3 层（10-15-10） | 2 步 | $3.7\times10^{-9}$ | $5.5\times10^{-5}$ | 99.3% | [pdf:p7–p8 Sec. V.A] |
| 实验 1a：20 kW 光伏电压阶跃 | $i_d$/$v_d$ | $dq$（V） | 2 层（10-10） | 2 步 | 1.1146 | 0.0018 | 95.8% | [pdf:p8–p9 Sec. V.B] |
| 实验 1b：30 kW 储能电压阶跃 | $i_d$/$v_d$ | $dq$（V） | 2 层（6-6） | 2 步 | 1.5425 | 0.0022 | 95.4% | [pdf:p8–p9 Sec. V.B] |
| 实验 2a：GFM1 电压幅值 $+0.01\sim+0.05$ p.u. | $i_d$/$v_d$ | $dq$（p.u.） | 3 层（20-20-20） | 5 步 | $1.6\times10^{-8}$ | $1.9\times10^{-3}$ | 95.6% | [pdf:p9–p10 Sec. V.C] |
| 实验 2b：GFM1 频率 $+0.1\sim+0.4$ Hz（含脱网） | $i_d$/$v_d$ | $dq$（p.u.） | 1 层（5） | 2 步 | $8.3\times10^{-6}$ | $6.4\times10^{-5}$ | 99.2% | [pdf:p10 Sec. V.C] |
| 实验 2c：GFM1 相位 $+5^\circ, +10^\circ$ | $i_d$/$v_d$ | $dq$（p.u.） | 3 层（20-20-20） | 3 步 | $4.6\times10^{-7}$ | $5.4\times10^{-4}$ | 97.7% | [pdf:p10–p11 Sec. V.C] |

> **原稿口径注记**：(1) 所有算例均归一化至 $[-1,1]$ 训练；实验 1a/1b 按实际电压（V）算 MSE，其余按标幺值算 MSE [pdf:p7–p11 Sec. V]；(2) 实验 1b 正文原印 `FD = 95.4` 漏 `%` 号 [pdf:p9 Sec. V.B]；(3) 仿真算例未注明 $i_{\mathrm{pcc}}/v_{\mathrm{pcc}}$ 分量维数 [pdf:p7 Sec. V.A]；(4) p002 称 `1-MW test system`，p009 Fig. 7 标注各单元为 540/750/250/125/125 kVA 另加未标容量柴发 [pdf:p2 Sec. I] [pdf:p9 Fig. 7]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 页面展示内容摘要 | 建议直看源页的场景 |
|---|---|---|---|
| [pdf:p1] | 标题、摘要、Sec. I、脚注 | 题名、作者（Purdue、UGA）、ECCE 2023 扩展声明、DOI、光伏拓扑与分层控制背景。 | 核对出处、DOE SETO 资助与会议版关系。 |
| [pdf:p2] | Sec. I（续） | 白箱/黑箱建模对比、NARX NN 思路与三大贡献（含 1-MW 台架概述）。 | 核对作者显式声称的贡献边界。 |
| [pdf:p3] | Sec. II、Sec. III.A | PEC 黑箱方法综述（LTI、CLLSS、多面体、HW、NARX、ANN）与分层控制概述。 | 查照黑箱分类脉络与各方法优缺点。 |
| [pdf:p4] | **Fig. 1**、Eq. (1)–(6) | 三相单级光伏主电路与三层分层控制框图；一次/二次控制与功率方程。 | 核对主电路接线、控制框图与 Eq. (1)–(6) 符号。 |
| [pdf:p5] | Eq. (7.1)–(12)、Sec. III.B–C、Sec. IV | 三次控制、PLL、主电路方程与 25 阶状态向量；离线定位与 NARX 映射。 | 核对 25 维状态定义与离线建模原文。 |
| [pdf:p6] | **Fig. 2**、Eq. (13)–(15)、Sec. IV | NARX NN 流程图与神经元/延迟/权重详图；前向公式、LM 训练与归一化。 | 核对网络延迟结构与超参数试错策略。 |
| [pdf:p7] | Eq. (16)–(18)、Sec. IV–V.B | MSE/NMSE/FD 范数公式、交叉验证讨论；仿真结果与 NREL 20 kW 光伏条件。 | 核对 Eq. (16)–(18) 范数符号（文本层缺失）。 |
| [pdf:p8] | **Fig. 3**、**Fig. 4**、**Fig. 5**、Sec. V.B | 仿真三模型 6 组响应对比；光伏与储能电压阶跃 $i_{dq}/v_{dq}$ 实测与 $dq$ 变换。 | 目视核对仿真重合度与阶跃数据集波形。 |
| [pdf:p9] | **Fig. 6**、**Fig. 7**、Sec. V.B–C | 光伏/储能 $v_d$ 拟合对比；多逆变器台一次接线与额定容量；GFM1 幅值扰动配置。 | 核对台架真实容量（正文未全列）与拟合表现。 |
| [pdf:p10] | **Fig. 8**、**Fig. 9**、Sec. V.C | GFM1 幅值跳变与频率跳变（含 $+0.4$ Hz 失稳脱网）实测及拟合（图注误拼 "Gird"）。 | 核对 GFM1 暂态振荡与跳闸归零跟踪效果。 |
| [pdf:p11] | **Fig. 10**、Sec. V.C、Sec. VI、Ref. [1]–[13] | GFM1 相位跳变及局部放大拟合（FD=97.7%）；全文结论与前 13 篇文献。 | 核对相位跳变振荡拟合精度与结论原述。 |
| [pdf:p12] | Ref. [14]–[36]、作者简介 | 参考文献 [14]–[36]（含 NREL [33]–[35] 与台架 [36]）及作者履历。 | 追溯公开实测数据集与硬件实验台出处。 |
