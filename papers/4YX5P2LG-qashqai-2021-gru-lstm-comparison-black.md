# GRU and LSTM Comparison for Black-Box Modeling of Power Electronic Converters

**作者**：Pouria Qashqai, Rawad Zgheib, Kamal Al-Haddad
**出处**：IECON 2021 - 47th Annual Conference of the IEEE Industrial Electronics Society
**年份**：2021
**DOI**：10.1109/IECON48115.2021.9589609
**Zotero key**：4YX5P2LG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题与定位
商用现货电力电子变换器（PEC）内部结构与精确手册常不可得，白盒建模依赖电路先验且计算量大 [pdf:p1 Abstract, Sec. I]。现有黑盒法中，二端口法难以刻画高阶动态，动静分离改版仍需部分结构知识，多胞体法以加权等效电路逼近多工作点；神经网络类中，FF-ANN 无记忆能力，VRNN 难学长期依赖且有梯度消失/爆炸问题，前期工作 [20] 证实 LSTM 优于 FF-ANN 与 VRNN，但结构复杂、训练和计算开销较高 [pdf:p1 Sec. I]。本文以门控循环单元（GRU）替代 LSTM 构建黑盒深度神经网络（DNN），其余层与超参数不变，对比两者在全量与 1/1000 小样本下的精度、训练耗时与执行耗时 [pdf:p1–p2 Sec. I–II]、[pdf:p3–p4 Sec. IV]。

### 方法机制
- **信号与预处理**：以变负载闭环同步 DC/DC Buck 为算例，取输入电压 $V_i$、输出电流 $I_o$ 为输入，输出电压 $V_o$（图注 $V_{out}$）、输入电流 $I_i$（图注 $I_{in}$）为目标；按窗口长度 $n=5$（沿用 [20]）构造输入序列，目标取窗口内输出均值，并施以元素级 Z-score 归一化（异于 [20] 的整序列归一化）[pdf:p3 Sec. III-A, III-B]、[pdf:p4 Sec. IV]。
- **四层 DNN 架构**：依次为 Sequence Input Layer（归一化，输出模式 sequence）→ Recurrent Layer（GRU 或 LSTM，100 单元，输出模式 last，激活函数 tanh）→ Fully-connected Layer → Regression Layer [pdf:p2 Fig. 3]、[pdf:p3 Sec. III-C, IV]。
- **仿真闭环**：由 Matlab/Simulink 离散详细开关模型生成数据并作参考，训练后导出至 Matlab/Simulink 评估 [pdf:p1 Abstract]、[pdf:p3–p4 Sec. III-D, IV]。

### 验证边界与未报告项
- **已验证结论**：仅在单个闭环同步 Buck 纯仿真算例上测试四组方案；全量下 GRU 训练耗时、RMSE 与执行耗时均优于 LSTM；1/1000 小样本（最大轮次增至 100 倍）下 LSTM 训练略快，但 GRU 仍具更低 RMSE 与更快执行速度 [pdf:p4–p5 Sec. IV, Table III, Sec. V]。
- **未报告项与口径边界**：① 无硬件实测、其他拓扑或输入电压 $V_i$ 扰动验证 [pdf:p3–p4 Sec. IV]；② 未报告 MATLAB/工具箱版本、训练是否用 GPU、Fig. 5 中 PI/PID 参数及每 100 ms 负载阻值序列 [pdf:p4 Fig. 5, Sec. IV]；③ 未报告参考开关模型自身仿真耗时（无加速比数据），且 1 s 输出生成的 CPU 耗时为 1.90762–2.4051 s，无实时硬件部署验证 [pdf:p3 Sec. III-D]、[pdf:p4–p5 Sec. IV, Table III]；④ 步长 50 µs 下 $t=0\text{–}1\text{ s}$ 训练/验证（70%/30%，20,000 步）、$t=1\text{–}2\text{ s}$ 测试，而 Table III 样本数为 28000 与 28，原文未说明 28000 的构造关系与 1/1000 抽样方式 [pdf:p3 Sec. III-D, Table I]、[pdf:p4 Sec. IV]、[pdf:p5 Table III]；⑤ Table III 仅列综合 RMSE，未分列 $V_{out}$/$I_{in}$ 单通道误差，亦未明写统计时段与是否反归一化 [pdf:p3 Eq. (13)]、[pdf:p5 Table III]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与原文记号
- **LSTM**（未另列 $f_t,i_t,\tilde{c}_t$ 方程）：$h_t=o_t\tanh(c_t)$，$o_t=\sigma(W_o[X_t,h_{t-1}]+B_o)$，$c_t=f_t c_{t-1}+i_t\tilde{c}_t$；依次为输出、单元状态、输出门、遗忘门、新记忆更新门与候选状态，$\sigma$ 为 Sigmoid [pdf:p2 Eq. (1)–(3), Sec. II-A]。
- **GRU**（按原文印刷）：$z_t=\sigma(W_z x_t+U_z h_{t-1}+B_z)$，$r_t=\sigma(W_r x_t+U_r h_{t-1}+B_r)$，$\tilde{h}_t=\sigma(W_h x_t+U_h(r_t\odot h_{t-1})+B_z)$，$h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde{h}_t$（Eq. (6) 印作 $\sigma$ 与 $B_z$，同页 Fig. 2(b) 绘作 tanh 且 Sec. III-C 声明激活为 tanh）[pdf:p2 Eq. (4)–(7), Fig. 2(b)]、[pdf:p3 Sec. III-C]。
- **序列化、归一化与误差**：$X_t=[x_t^1\dots x_t^n]^T$，$t<nT_s$ 取 $X_o^j$，$t\ge nT_s$ 取 $[x_{t-n}^j\dots x_{t-1}^j,x_t^j]$；$Y_t=[Y_t^1\dots Y_t^n]^T$，$t\ge nT_s$ 取 $Y_t^j=\frac{1}{n}\sum_{i=0}^{n}y_{t-i}^j$（索引 $0\text{–}n$ 共 $n+1$ 项、分母印作 $n$）；$Z_t^j=(x_t^j-\mu_t^j)/\sigma_t^j$；$\mathrm{RMSE}=\sqrt{\frac{1}{N}\sum_{j=0}^{n}(y_j-\hat{y}_j)^2}$（求和上限印作 $n$，正文定义总点数为 $N$）[pdf:p3 Eq. (8)–(13)]。

### 实验配置与平台
- **同步 Buck 电路（引自 [2]）**：输入 48 V；输入滤波 30 µH（串 0.1 Ω）、100 µF；带反并联二极管的同步半桥；输出滤波 0.01 Ω、200 µH、200 µF；双闭环含 $V_{\text{ref}}=24\text{ V}$、外环 PI、±10 A 限幅、电流反馈增益 0.1、内环 PID 与 PWM 驱动 G [pdf:p4 Fig. 5]。
- **仿真与训练超参数**：Discrete 模式，开关频率 10 kHz，步长 50 µs，时长 2 s，负载每 100 ms 切换；$n=5$，循环层 100 单元；优化器 adam，Gradient Threshold 10，Initial Learning Rate 0.0001，piecewise 衰减（每 10 epochs 乘 0.99），MiniBatch Size 256，Shuffle once，Validation Frequency 30；Max Epoch 分别设 100（Full）与 10000（Limited）[pdf:p3 Sec. IV, Table I]、[pdf:p4 Table II, Sec. IV]。
- **计时与硬件**：Intel Xeon E3-1225 v6（4 核 3.30 GHz）、16 GB RAM、Windows 10 64-bit；用 Matlab tic/toc（原文拼作 "tic-tac"）测算由 1 s 输入生成 1 s 输出的 CPU 时间 [pdf:p3 Sec. III-D]、[pdf:p4 Sec. IV]。

### 核心量化对比表（Table III）
[pdf:p5 Table III]

| 指标 | LSTM-Full | GRU-Full | LSTM-Limited | GRU-Limited |
|---|---:|---:|---:|---:|
| Sample Size | 28000 | 28000 | 28 | 28 |
| Max Epoch | 100 | 100 | 10000 | 10000 |
| Training Time (s) | 476 | 348 | 108 | 110 |
| RMSE | 0.4322 | 0.3282 | 0.1976 | 0.1106 |
| Execution Time (s) | 2.4051 | 1.90762 | 2.3774 | 1.9317 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产 | 内容摘要 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 标题/作者、Abstract、Sec. I | 元数据、白/灰/黑盒建模综述及与 [20] 承接 | 核对作者单位、IECON 2021 版权栏 DOI 与引文 |
| [pdf:p2] | Sec. II–III；Eq. (1)–(7)；Fig. 1–3 | LSTM/GRU 方程；FF-ANN/VRNN、门控单元与 4 层 DNN 图 | 核对 Eq. (1)–(7) 原貌（Eq. (6) 与 Fig. 2(b) 激活差异）及 Fig. 3 |
| [pdf:p3] | Sec. III–IV；Eq. (8)–(13)；Fig. 4；Table I | 序列化、Z-score 与 RMSE；数据划分图；仿真三参数表 | 核查 Eq. (8)–(13) 上下标原貌及 Fig. 4 分段示意 |
| [pdf:p4] | Sec. IV；Fig. 5；Table II；Fig. 6–8 | 同步 Buck 拓扑与双闭环参数；9 项超参数表；GRU-Limited/LSTM-Limited/GRU-Full 波形 | 读 Fig. 5 全元件与控制参数、核对 2 s/100 ms/1 s 及检查负载瞬态拟合 |
| [pdf:p5] | Fig. 9；Table III；Sec. V；Ref. [1]–[21] | LSTM-Full 波形；四组性能总表；结论与 21 条文献 | 核对 Table III 精确数值、将 Fig. 9 与 p4 波形对照并查 [2][20][21] |
