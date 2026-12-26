# Deep Neural Network-based Black-box Modeling of Power Electronic Converters Using Transfer Learning

**作者**：Pouria Qashqai, Kamal Al-Haddad, Rawad Zgheib
**出处**：2022 IEEE Energy Conversion Congress and Exposition (ECCE)
**年份**：2022
**DOI**：10.1109/ecce50734.2022.9947749
**Zotero key**：BJEJF4WW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题与迁移机制
面向商用电力电子变换器（PEC）端口量测黑箱建模，LSTM 与 GRU 深度神经网络（DNN）可刻画稳态与暂态动态，但训练耗时随复杂度剧增 [pdf:p1 Abstract, Sec. I]。本文引入迁移学习（TL），将源变换器循环层参数迁移至参数不同的同类目标变换器，以缩减训练耗时或在同等耗时下提升精度 [pdf:p1 Abstract, Sec. I]、[pdf:p2 Sec. II-A]。

DNN 流水线为：序列输入（$X_t$）→ Z-score 标准化（$(X_t^i-\mu)/\sigma$）→ LSTM 层（Buck 1 层，HPUC 2 层）→ 全连接层 → 回归输出（$Y_t$）[pdf:p2 Fig. 2]、[pdf:p3 Table III]、[pdf:p4 Table VI]。迁移时复制源域 LSTM 权重与偏置作为知识迁移层，目标域全连接层作适配层 [pdf:p1 Fig. 1]、[pdf:p2 Fig. 2, Sec. II-A]。算例含：（1）同步 DC/DC Buck（Buck1→Buck2），在 Full-data 与 1:1000 降采样 Limited-data 下对比训练耗时 [pdf:p3 Sec. III-A]、[pdf:p5 Table VII]；（2）23 电平混合 PUC（HPUC）并网逆变器（12 开关、3 电容、1 直流源，HPUC1→HPUC2），在固定约 6 分钟内对比 RMSE 与执行时间 [pdf:p3 Sec. III-B, Fig. 4]、[pdf:p4 Sec. III-B]、[pdf:p5 Table VIII]。

### 验证边界、未报告项与原文图文核对
- **验证范围与模型族**：全部数据源于 MATLAB/Simulink 详细开关仿真，在单台 PC（Intel Xeon E3-1225 3.30 GHz CPU，16 GB RAM，1 TB SSD）运行，无跨拓扑迁移 [pdf:p1 Abstract]、[pdf:p3 Table II]、[pdf:p4 Table V, Sec. IV]。摘要与引言虽提及 LSTM/GRU，但全文仅实现 LSTM，无 GRU 数据 [pdf:p1 Abstract, Sec. I]、[pdf:p2–p5 Sec. II–IV]。结论段注明最终稿拟补实测信号实验，本版仅含仿真 [pdf:p5 Sec. V]。
- **原文未报告项**：未说明迁移 LSTM 参数在目标训练中冻结或微调，未明示 HPUC 两层 LSTM 具体迁移范围 [pdf:p2 Sec. II-A]、[pdf:p4 Sec. III-B]；未列输入向量 $X_t$ 通道、总样本数、仿真时长、数据划分与最大轮数 [pdf:p3 Sec. III-A]、[pdf:p4 Sec. III-B]；Buck 未报 RMSE 与执行时间，HPUC 未报开关频率、详细仿真耗时及执行时间（4.50–4.65 s）对应物理时长 [pdf:p4 Sec. IV]、[pdf:p5 Tables VII–VIII]；未报软件版本与是否用 GPU [pdf:p4 Sec. IV]。
- **原文排版不一致**：Sec. III-B 将 HPUC 公共/差异参数均引为 Table IV、训练参数引为 Table V，实为 Tables IV–VI [pdf:p4 Sec. III-B]；Fig. 5 图题印 Buck1 after TL，正文述为 Buck2 [pdf:p4 Fig. 5, Sec. IV]；Fig. 6 图题写 Buck1(a) 与 Buck2(b)，图例实为 (a) Buck2 迁移前后、(b) Buck1/Buck2 无 TL 对比 [pdf:p5 Fig. 6]；Table VIII 表题沿用 Buck1/Buck2，内容实为 HPUC1/HPUC2 [pdf:p5 Table VIII]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
源 LSTM 输出门、迁移等价式与 RMSE 指标见 Eqs. (1)–(5) [pdf:p2 Eqs. (1)–(5)]：

$$h_t = o_t \tanh(c_t), \quad o_t = \sigma(W_o [X_t, h_{t-1}] + B_o)$$
$$\tilde{h}_t = \tilde{o}_t \tanh(\tilde{c}_t), \quad \tilde{o}_t = \sigma(W_o [X_t, h_{t-1}] + B_o), \quad \mathrm{RMSE} = \sqrt{\frac{1}{N} \sum_{j=0}^{n} (y_j - \hat{y}_j)^2}$$

其中 $X_t$ 为输入序列，$h_t, c_t, o_t$ 为隐状态、细胞状态与输出门，$W_o, B_o$ 为权重与偏置，$\sigma$ 为激活函数；波浪号表目标域等价量（原文 Eq. (4) 右端仍印 $W_o, B_o, X_t, h_{t-1}$，未列遗忘门、输入门与 $c_t$ 更新式；Eq. (5) 同印 $N$ 与 $n$）；标准化按 $(X_t^i-\mu)/\sigma$ 执行 [pdf:p2 Fig. 2, Eqs. (1)–(5)]。

### 仿真电路与训练配置
- **共有训练设置**：Adam、梯度阈值 1、初始学习率 0.01、分段衰减因子 0.9、每 epoch 打乱 [pdf:p3 Table III]、[pdf:p4 Table VI]。
- **同步 DC/DC Buck**：步长 50 μs、输入 100 V、参考 48 V、开关 10 kHz；外环电压 PI（±10 A 限幅）+ 内环电流 PID（0.1 增益）+ 互补 PWM 接可变负载 [pdf:p3 Fig. 3, Table I]。元件：Buck1（R1=0.1 Ω, L1=30 μH, R2=0.01 Ω, L2=200 μH, C1=100 μF, C2=200 μF），Buck2（0.2 Ω, 40 μH, 0.03 Ω, 400 μH, 50 μF, 300 μF）[pdf:p3 Table II]。网络：LSTM1=10、FC1=10、验证频率 50、耐心 10；Full-data 衰减周期 10、MiniBatch 128；Limited-data（1:1000）周期 100、MiniBatch 8 [pdf:p3 Sec. III-A, Table III]。
- **23 电平 HPUC 逆变器**：步长 20 μs、网侧峰值 170 V、基频 60 Hz [pdf:p4 Table IV]。元件：HPUC1（Rs=0.2 Ω, Ls=1000 μH, C1–C3=2500 μF, Vdc=200 V），HPUC2（0.1 Ω, 500 μH, 2100 μF, 160 V）[pdf:p4 Table V]。网络：LSTM1=20、LSTM2=18、FC1=17、衰减周期 5、MiniBatch 512、验证频率 10、耐心 70，预设固定训练约 6 min [pdf:p4 Sec. III-B, Table VI]。

### 核心量化表

**表 1：Buck 训练耗时（Table VII [pdf:p5]；RMSE 与执行时间未报告）**

| 模式 | 设置 | 时间(s) | 对比 |
|---|---|---:|---|
| Buck1 Full-data | 全数据，源域 | 48.21 | — |
| Buck1 Limited-data | 1:1000，源域 | 246.78 | — |
| Buck2 Full-data | 全数据，无 TL | 121.92 | 基线 |
| Buck2 Full-data TL | 全数据，TL | 84.24 | -30.9% |
| Buck2 Limited-data | 1:1000，无 TL | 601.68 | 基线 |
| Buck2 Limited-data TL | 1:1000，TL | 169.03 | -71.9% |

**表 2：HPUC 固定训练时间结果（Table VIII [pdf:p5]）**

| 指标 | HPUC1 | HPUC2 Pre-TL | HPUC2 Post-TL | 对比 Pre-TL |
|---|---:|---:|---:|---|
| Training Time | 361 s | 360 s | 363 s | 约 6 min |
| Execution Time | 4.65 s | 4.50 s | 4.50 s | 0% |
| RMSE | 6.045 | 6.6 | 3.38 | -48.8% |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I、Fig. 1 | ECCE 2022 DOI 页眉；背景；传统与迁移学习对比图 | 核对作者单位（ÉTS/IREQ）、版权与迁移层级 |
| [pdf:p2] | Fig. 2、Sec. II-A、Eqs. (1)–(5) | LSTM 迁移架构（标准化/迁移层/适配层）；输出门与 RMSE 式 | 核对文本层乱码的 $(X_t^i-\mu)/\sigma$ 与原公式符号 |
| [pdf:p3] | Fig. 3、Sec. III-A/B、Tables I–III、Fig. 4 | Buck 主电路与双闭环控制；Buck 参数表；HPUC 三频区拓扑 | 核对文本层缺失的 Buck 控制回路、HPUC 拓扑与表单位 |
| [pdf:p4] | Sec. III-B、Tables IV–VI、Fig. 5、Sec. IV | HPUC 参数/训练表；Buck 0–0.2 s 及 t=0.14 s 波形；PC 配置 | 核对 Fig. 5 暂态曲线及图题与正文（Buck1/Buck2）差异 |
| [pdf:p5] | Fig. 6、Tables VII–VIII、Fig. 7、Sec. V、Refs [1]–[2] | Buck 训练 RMSE 曲线；Buck/HPUC 结果表；HPUC2 波形；结论 | 核对 Fig. 6 图例错位、Table VIII 错印题、Fig. 7 与仿真边界 |
| [pdf:p6] | References [2]–[14] | 参考文献续页（前作 [6][10]、HPUC [12]、TL 综述 [13]） | 追溯前期 LSTM/GRU 黑箱建模与 HPUC 拓扑来源 |
