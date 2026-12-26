# A Zero-knowledge ANN-based Waveform and Critical Parameter Calculator for Resonant Converters

**作者**：Ziheng Xiao, Yu Jiang, Yongbin Jiang, Yi Tang
**出处**：IECON 2023 - 49th Annual Conference of the IEEE Industrial Electronics Society
**年份**：2023
**DOI**：10.1109/iecon51785.2023.10312704
**Zotero key**：HQWT4KH3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题与定位
谐振变换器具有多工作模态、非线性切换和分段正弦波形，稳态波形与关键参数分析耗时且依赖专业建模能力 [pdf:p1 Sec. I]。传统频域分析（FDA）计算简便但精度低；时域分析（TDA）精度高但需划分工作区并求解超越方程，对数学与编程要求高 [pdf:p1–p2 Sec. I, Fig. 2]。本文提出零知识人工神经网络（ZANN）计算器，直接由谐振网络超参数与运行工况预测稳态波形和关键参数，无需区域分类或模态推导，并以对称 CLLC 变换器验证 [pdf:p1–p2 Abstract, Sec. I–II]。

### 1.2 三阶段方法机制
1. **归一化与定标律**：对称 CLLC 含 $S_1\sim S_8$ 及 $L_{r1}, C_{r1}, L_{r2}, C_{r2}, L_m$，对称条件给出 $L_{r1}=n^2 L_{r2}$（原文印作 $C_{r2}=n^2 L_{r1}$），电感比 $k=L_m/L_{r1}$ 为唯一超参数 [pdf:p2 Sec. II, Fig. 3]。经 Eq. (1)–(2) 归一化，不同电压、频率与功率等级可比例缩放（如仅频率加倍时 $L,C$ 减半；仅功率加倍时 $L$ 减半、$C$ 加倍）[pdf:p2 Sec. II]。
2. **离线扫参采数**：选定 $k$ 后，三层循环扫描归一化开关频率 $F$、占空比 $d$ 与输出功率 $P$，仿真归一化谐振槽并每周期均匀采 100 点，记录电压电流波形、有效值、峰值与 ZVS-on 条件 [pdf:p3 Sec. III-A, Fig. 4]。
3. **双分支单隐层 ZANN**：Fig. 5 为两条并行独立前馈网络，共用 4 维输入 $[F,d,k,P]$，经仿射归一化至 $[-1,1]$、10 神经元 $\tanh$ 隐层、线性输出层及仿射反归一化 [pdf:p3–p4 Sec. III-B, Fig. 5, Eq. (3)–(6)]：波形分支（Output1，$50\times 7=350$ 维）利用半周对称性输出正半周期 50 点 $\times 7$ 量（正文列 $I_{r1}, I_{r2}, I_m, V_{r1}, V_{r1}$ [原文重印], $V_{AB}, V_{CD}$）；参数分支（Output2，13 维）正文显式列 11 项（$I_{RMS\text{-}S1}\sim I_{RMS\text{-}S4}, I_{RMS1}, I_{RMS2}, V_{RMS1}, V_{RMS2}, V_{Peak1}, V_{Peak2}, M$），声明共 13 项，总输出 363 维 [pdf:p3–p4 Sec. III-B]。

### 1.3 验证边界与未报告项
- **验证范围**：仅在 1 台 3 kW、480 V、$f_r=83.9$ kHz 近似对称 CLLC 样机测试 3 组稳态正向工况，副边未用同步整流（仅体二极管导通）[pdf:p4–p6 Sec. IV, Table II]。其他拓扑仅声明可调超参数复用，无实验结果 [pdf:p6 Sec. IV]。
- **误差机理**：理想仿真忽略寄生参数与损耗，故 Case 1 在 $v_{AB}=0$ 时未捕捉 MOSFET 寄生电容与谐振电感引起的 $v_{CD}$ 高频振荡，且电容容差改变电流斜率、器件损耗与压降使预测增益和峰值偏高；Case 2 近训练集边界，反归一化放大开关切换瞬间电流误差；Case 3 跳变沿数据对输入敏感，致预测 $v_{CD}$ 沿边振荡 [pdf:p4–p6 Sec. IV, Fig. 7–9]。
- **未报告项**：采数仿真工具及 $(F,d,P,k)$ 扫参范围步长；训练框架、优化器与学习率；20% 测试集离线误差；与 FDA/TDA 同工况定量精度和耗时对比；$V_{r1}, V_{r2}, I_m$ 与 ZVS-on 实测验证 [pdf:p3–p6]。另表 III–V 开关管电流 RMS 实验值系由实际占空比和谐振电流 RMS 换算得出，非直接测管电流 [pdf:p6 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式
- **归一化基值** [pdf:p2 Eq. (1)]：$V_{Base}=V_{in}$，$Z_{Base}=\sqrt{L_{r1}/C_{r1}}$，$I_{Base}=V_{Base}/Z_{Base}$，$f_{Base}=1/(2\pi\sqrt{L_{r1}C_{r1}})$，$\theta_{Base}=2\pi f_{Base}t$。
- **归一化元件方程** [pdf:p2 Eq. (2)]：$I_C(\theta)=Z_C\frac{dV_C(\theta)}{d\theta}=(2\pi f_{Base}Z_{Base}C)\frac{dV_C(\theta)}{d\theta}$，$V_L(\theta)=Z_L\frac{dI_L(\theta)}{d\theta}=\frac{2\pi f_{Base}L}{Z_{Base}}\frac{dI_L(\theta)}{d\theta}$。
- **ZANN 映射与损失** [pdf:p3–p4 Eq. (3)–(6)]：$x_i\leftarrow inputgain(i)(x_i-inputoffset(i))+inputbias(i)$ [pdf:p3 Eq. (3)]；$z=\sum_{i=1}^n w_ix_i+b=W^TX+b$（$\tanh$ 激活）与 $Loss=\|\hat{Y}-Y\|^2$ [pdf:p3 Eq. (4)–(5)]；$y_i\leftarrow (y_i-outputbias(i))/outputgain(i)+outputoffset(i)$ [pdf:p4 Eq. (6)]。

### 2.2 训练与硬件实验配置
- **训练与推理**：18,000 组 32-bit 浮点样本（4 输入 / 363 输出），70%/10%/20% 划分；Intel i7-3770 CPU + 8 GB RAM，收敛误差 $10^{-6}$、上限 1000 epochs，训练约 10 h [pdf:p4 Sec. III-B]；在线推理并绘图均耗 135 ms（100 次均值）[pdf:p6 Sec. IV]。
- **样机规格（Table I）**：MOSFET C3M0021120K（1.2 kV, 21 mΩ）；DSP TMS320F28377D（90 MHz），死区 300 ns（计入死区重算占空比）；直流电容 EKXG401ELL330ML20S（33 μF/400 V，4 串 2 并）与 F862BZ564K310ZV054（560 nF/560 V，4 串）；谐振电容 BFC238350473（47 nF/550 V MMKP，原 6 并、副 13 并）；外加电感 B82559B3222A027/B82559A6472A024（原 4.7 μH、副 2.2 μH）；HFT 为 EE70 磁芯、18T/12T、600 股利兹线，$L_{lk}\approx 7.3\ \mu$H、$L_m\approx 64.7\ \mu$H，$f_r=83.9$ kHz [pdf:p4 Table I]。LeCroy 示波器以 20 μs 窗存 500,000 点 `.csv` 对照 [pdf:p4 Fig. 6]。

### 2.3 三工况实验量化汇总（Table II–V）
工况（Table II，正文误作“four cases”）[pdf:p4 Table II]：**Case 1**（480 V, 120 kHz, $d=0.6$, 50 Ω）；**Case 2**（480 V, 100 kHz, $d=1$, 50 Ω）；**Case 3**（240 V, 80 kHz, $d=1$, 20 Ω）。下表汇总计算值/实测值/误差 [pdf:p5–p6 Table III–V]：

| 参数项 | Case 1 | Case 2 | Case 3 |
|---|---|---|---|
| 电压增益 | 0.86 / 0.84 / 2.3% | 0.96 / 0.94 / 2.1% | 1.06 / 1.02 / 3.9% |
| $I_{r1}$-RMS (A) | 11.19 / 10.76 / 3.9% | 13.03 / 13.15 / -1.0% | 9.33 / 9.30 / < 0.1% |
| $I_{r2}$-RMS (A) | 6.99 / 7.31 / **-4.3%** | 7.19 / 6.94 / **3.6%** | 9.67 / 9.63 / < 0.1% |
| $S_1$-RMS (A) | 6.35 / 6.21 / 2.5% | 7.65 / 7.73 / -1.0% | 6.33 / 6.31 / < 0.1% |
| $S_5$-RMS (A) | 4.57 / 4.73 / -3.8% | 4.69 / 4.55 / 3.1% | 6.65 / 6.62 / **< 0.1%** |
| $S_1$-Peak (A) | 19.1 / 17.7 / **7.9%** | 23.9 / 21.9 / 9.1% | 13.9 / 12.3 / **12.9%** |
| $S_5$-Peak (A) | 10.3 / 11.1 / -7.8% | 9.9 / 8.5 / **16.4%** | 13.9 / 13.8 / 0.1% |

注：粗体与原表一致；Case 3 各项 RMS 误差原表均印 `< 0.1%`。三工况下 RMS 最大误差 $<5\%$（4.3%），峰值最大误差 $<20\%$（16.4%）[pdf:p5–p6 Table III–V, Sec. IV]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 页面内容 | 建议直看原页图的场景 |
|---|---|---|---|
| p1 | Abstract, Sec. I, Fig. 1–2 | IECON 2023 题录；典型全桥谐振拓扑（Fig. 1）；FDA/TDA/ANN 对比图（Fig. 2） | 核对 Fig. 2 方法属性勾选与输入输出框图 [pdf:p1] |
| p2 | Sec. I–III, Fig. 3, Eq. (1)–(2) | 对称 CLLC 电路与等效模型（Fig. 3）；归一化基值与微分方程 Eq. (1)–(2) | 核对 Eq. (1)–(2) 分数式及 Fig. 3(b) 变量参考方向 [pdf:p2] |
| p3 | Sec. III-A/B, Fig. 4–5, Eq. (3)–(5) | 扫参伪代码与流程（Fig. 4）；双分支 ZANN 架构（Fig. 5）；Eq. (3)–(5) | 核对 Fig. 5 双分支独立结构及 Fig. 4 伪代码印制 [pdf:p3] |
| p4 | Sec. III-B/IV, Eq. (6), Fig. 6, Table I–II | 反归一化 Eq. (6) 与训练配置；3 kW 样机实拍（Fig. 6）；Table I–II | 核对 Fig. 6 实验链路与 Table I 器件串并联参数 [pdf:p4] |
| p5 | Sec. IV, Fig. 7–9, Table III–IV | Case 1–3 的 $v_{AB},v_{CD},i_{r1},i_{r2}$ 实测/预测波形（Fig. 7–9）；Table III–IV | 检视 Fig. 7 寄生振荡、Fig. 8 切换沿偏差与 Fig. 9 沿边振荡 [pdf:p5] |
| p6 | Table V, Sec. IV–V, Ref. [1]–[15] | Case 3 误差表（Table V）；误差机理与 135 ms 耗时；结论与 15 篇参考文献 | 核对 Table V 原始印制值及作者前期文献 [5],[10] [pdf:p6] |
