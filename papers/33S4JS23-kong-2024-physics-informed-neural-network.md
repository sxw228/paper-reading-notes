# A Physics-informed Neural Network Method for LC Parameter Estimation in Three-Phase Inverter

**作者**：Jie Kong, Dao Zhou, Xing Wei, Huai Wang
**出处**：2024 IEEE 10th International Power Electronics and Motion Control Conference (IPEMC2024-ECCE Asia)
**年份**：2024
**DOI**：10.1109/ipemc-ecceasia60879.2024.10567996
**Zotero key**：33S4JS23
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **研究问题**：面向双极性 SPWM 调制的三相全桥 DC/AC 逆变器（带星形三相 $RL$ 负载），在不增加额外硬件电路的前提下，利用少量采样数据非侵入式联合辨识直流母线电容 $C$ 与交流侧三相电感 $L_a, L_b, L_c$，用于控制优化与器件退化监测 [pdf:p3 Abstract, Sec. I–II.A]。该文将团队此前用于 Buck 变换器的隐式 Runge-Kutta PINN 参数辨识方法 [13] 拓展至更高阶物理方程、更多开关模态与更多待辨识参数的三相逆变器 [pdf:p3 Sec. I]、[pdf:p8 Sec. IV]。
- **方法机制**：
  1. **动态建模**：根据三相桥臂电压电流平衡与直流母线电容关系建立微分方程，改写为三相电感电流 $i_a, i_b, i_c$ 与直流输入电流 $i_{in}$ 的微分算子 $\mathcal{N}[u;\lambda]$，待辨识参数 $\lambda=\{L_a, L_b, L_c, C\}$ [pdf:p4 Sec. II.A–II.B, Fig. 1, Eq. (1)–(2)]。
  2. **PINN 与隐式 Runge-Kutta（IRK）离散**：数据驱动部分采用 7 层 × 50 神经元全连接网络（网格搜索选定），输入初值电流 $i_a(t_n), i_b(t_n), i_c(t_n), i_{in}(t_n)$、上管开关状态 $S_a, S_b, S_c$ 与开关间隔 $\Delta t$，输出区间 $[t_n, t_{n+1}]$ 内不可观测的 $q=20$ 阶隐状态 $u(t_{n+c_i})$；物理模块经 IRK 反向/正向方程映射回区间起止电流预测值 $\hat{u}(t_n), \hat{u}(t_{n+1})$，以物理约束压缩解空间 [pdf:p4–p5 Sec. II.B, Fig. 2–3, Eq. (3)–(4)]。
  3. **采样与联合优化**：采用峰-峰值（开关切换时刻）采样，将采样率降至 $6f_{sw}$ [pdf:p5 Sec. III, Fig. 3(a)]；以四路电流起止时刻平方误差和构成总损失 $E(\Theta)$，采用 Adam 接 L-BFGS 联合优化网络参数 $\{w,b\}$ 与电路参数 $\theta$（即 $\lambda$）[pdf:p4–p6 Sec. II.B, Eq. (5), Fig. 4]。
- **验证范围、前提与原文未报告项**：
  - **已验证范围**：在标称 $200\text{ V}/50\text{ Hz}/2\text{ kHz}$、设计功率 $5\text{ kW}$ 的三相逆变器上完成 5 种测量扰动仿真与 PLECS RT Box 2 硬件多级负载实验（小样本 $360\times 3$ 点/状态变量，同一实测数据集重复训练 10 次）[pdf:p5–p8 Sec. III, Table I–II, Fig. 4–7]。
  - **模型前提**：各桥臂上下管严格互补（未计死区及开关/二极管压降）；Eq. (2) 的 $\mathcal{N}[i_{in};\lambda]$ 隐含 $U_{in}$ 恒定以消去 $v_{dc}$；仅辨识 $L_a, L_b, L_c, C$，未将电容 ESR、电阻 $R_a, R_b, R_c$ 或电源内阻 $R_L$ 纳入未知集 [pdf:p4 Sec. II.A–II.B, Eq. (1)–(2)]。
  - **原文未报告项**：未与纯神经网络、最小二乘或观测器等基线做同条件定量对比；未报告激活函数、学习率、初值设定、IRK 系数 $(a_{ij},b_j,c_j)$ 数值格式、CPU 训练耗时、软件框架、RT Box 2 实际采样率，以及电源内阻 $R_L$ 和外接阻性负载阻值（Table I 所列 $R_a,R_b,R_c$ 仅毫欧量级）[pdf:p4–p7 Sec. II–III, Table I]；硬件实验未覆盖元件真实老化/多组 $L,C$ 标称值变化及在线实时更新 [pdf:p7–p8 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心数学公式

- **逆变器动态方程** [pdf:p4 Eq. (1)]：
  $$L_k \frac{di_k}{dt} + R_k i_k = v_{KN} + v_{NO}\ (k\in\{a,b,c\},\ K\in\{A,B,C\}),\quad v_{NO} = -\frac{1}{3}(v_{AN}+v_{BN}+v_{CN})$$
  $$C \frac{dv_{dc}}{dt} = i_{in} - (S_a i_a + S_b i_b + S_c i_c),\quad U_{in} = R_L i_{in} + v_{dc},\quad v_{KN} = S_k v_{dc}$$
- **物理算子**（$f := u_t + \mathcal{N}[u;\lambda] = 0$）[pdf:p4 Eq. (2)]：
  $$\mathcal{N}[i_k;\lambda] = \frac{1}{L_k}[R_k i_k - (v_{KN}+v_{NO})],\quad \mathcal{N}[i_{in};\lambda] = \frac{1}{C R_L}[i_{in} - (S_a i_a + S_b i_b + S_c i_c)]$$
- **$q$ 阶 IRK 反向/正向离散方程**（$q=20,\ c_i\in[0,1]$，p4 正文误印 $t_{n+1}=t_n+c_i\Delta t$，Fig. 3(b) 示为 $t_n+c_i\Delta t$）[pdf:p4–p5 Eq. (3)–(4), Fig. 3(b)]：
  $$u_i(t_n) = u(t_{n+c_i}) + \Delta t\sum_{j=1}^{q}a_{ij}\mathcal{N}[u(t_{n+c_j});\lambda],\quad u_i(t_{n+1}) = u(t_{n+c_i}) + \Delta t\sum_{j=1}^{q}(a_{ij}-b_j)\mathcal{N}[u(t_{n+c_j});\lambda]$$
- **总损失函数**（$\Theta=\{w,b,\theta\}$）[pdf:p5 Eq. (5)]：
  $$E(\Theta) = \sum_{u\in\{i_a,i_b,i_c,i_{in}\}}\sum_{n}\left[(u(t_n)-\hat{u}(t_n))^2 + (u(t_{n+1})-\hat{u}(t_{n+1}))^2\right]$$

### 实验配置与核心量化结果（Table I–II 与硬件测试）

- **逆变器规格与 LCR 离线实测真值（Table I）**：$U_{in}=200\text{ V}$，$f_o=50\text{ Hz}$，$f_{sw}=2\text{ kHz}$，最大设计功率 $5\text{ kW}$；$C=717.3\ \mu\text{F}$，$L_a=3.79\text{ mH}$，$L_b=3.83\text{ mH}$，$L_c=3.74\text{ mH}$；$R_a=60.3\text{ m}\Omega$，$R_b=63.5\text{ m}\Omega$，$R_c=55.3\text{ m}\Omega$（仿真与样机参数一致）[pdf:p5–p6 Sec. III, Table I]、[pdf:p7 Sec. III]。
- **训练与硬件平台**：7 层 × 50 神经元 DNN，$q=20$，采样率 $6f_{sw}$；Adam 200,000 epoch + L-BFGS 70,000 epoch，运行于 Intel Core i5-1135G7 @ 2.40 GHz CPU（耗时未报告）；硬件采用 PLECS RT Box 2 控制兼采集、传感器线性标定，每状态变量仅 $360\times 3$ 样本 [pdf:p4–p7 Sec. II.B–III, Fig. 4, Fig. 6]。

| 验证场景 / 扰动条件 | Mean (%) | $L_a$ (%) | $L_b$ (%) | $L_c$ (%) | $C$ (%) | 设定与关键现象 | 证据页 |
|---|---:|---:|---:|---:|---:|---|---|
| 仿真：Clean data | 0.45 | 0.19 | 0.84 | 0.64 | 0.12 | 无噪声；约 50,000 迭代起向真值收敛 | [pdf:p6 Table II, Fig. 4] |
| 仿真：ADC error | 0.73 | 0.26 | 0.94 | 0.76 | 0.94 | 12 位 ADC 幅值量化；对电流斜率与 $RC$ 影响小 | [pdf:p6–p7 Sec. III, Table II] |
| 仿真：Random noise | 0.96 | 0.76 | 0.52 | 0.51 | 2.03 | 10 倍 ADC 幅度随机噪声 | [pdf:p6 Table II] |
| 仿真：Sync error | 5.38 | 0.10 | 16.95 | 0.61 | 4.46 | $i_b, i_{in}$ 加 $[0,20]\ \mu\text{s}$ 同步延时；$L_b$ 最敏感 | [pdf:p6–p7 Sec. III, Table II] |
| 仿真：ADC-Sync-10 noise | 5.80 | 0.54 | 16.35 | 0.48 | 5.81 | 三类误差同时叠加 | [pdf:p6 Table II] |
| 硬件实验（重复 10 次） | 未报告 | 最大 14.7 | 同左 | 同左 | 最大 5.2 | 分相误差未单列；Fig. 7 显示 10 次稳定但电感整体正偏，归因于采样率受限引入同步误差 | [pdf:p7–p8 Sec. III–IV, Fig. 7] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 物理页 | 资产定位 | 核心事实内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1 Cover] | AAU VBN 仓储封面 | 题名、作者、IPEMC2024-ECCE Asia（pp. 3957–3962）、DOI 与录用作者稿声明 | 核对正式题录、卷页与版本属性 |
| [pdf:p2 Blank] | 仓储下载戳空白页 | 仅顶行 VBN 下载时间戳，无正文 | 确认物理页码偏移（正文始于 p3） |
| [pdf:p3 Sec. I–II.A] | 论文首页、Abstract、Sec. I–II.A | 摘要、背景综述、相对前作 Buck PINN [13] 的扩展挑战及双极性 SPWM 介绍 | 核对作者单位与引言定位 |
| [pdf:p4 Fig. 1, Eq. (1)–(4)] | Fig. 1、Eq. (1)–(4)、Sec. II.A–II.B | 三相全桥拓扑（含 $U_{in}, R_L, U_{dc}, VT_1\text{–}VT_6, L/R_{a,b,c}, O, N$）、动态方程与 IRK 离散式 | 核查电路节点方向与 Eq. (1)–(4) 符号 |
| [pdf:p5 Fig. 2–3, Eq. (5)] | Fig. 2–3、Eq. (5)、Sec. II.B–III | PINN 8 输入/8 输出结构图、SPWM 切换采样与 $q$ 阶 IRK 步进图、总损失与 $6f_{sw}$ 说明 | 核对网络节点映射与开关区间离散方式 |
| [pdf:p6 Table I–II, Fig. 4–5] | Table I–II、Fig. 4–5、Sec. III | 样机参数表、5 种扰动误差表、Adam+L-BFGS 收敛曲线、多级负载下 $i_a$ 预测追踪波形 | 核查优化阶段切换收敛形态与负载电流阶跃幅值 |
| [pdf:p7 Fig. 6, Sec. III] | Fig. 6(a)(b)、Sec. III 续 | 误差机理分析、5 kW 硬件台实拍（标示 RT Box、逆变器、母线电容、传感板与 RL 负载）及 30 s $i_a/v_{dc}$ 录波与放大图 | 目视检查实验台器件布置与实测波形纹波/阶跃质量 |
| [pdf:p8 Fig. 7, Sec. IV] | Fig. 7、Sec. III–IV、Refs [1]–[15] | 10 次实验辨识散点图（$L_{a,b,c}, C$）、同步误差补偿展望、结论与 15 篇参考文献 | 核查 Fig. 7 电感正偏趋势、重复稳定性及前作 [13] |
