# Dynamic equivalent modeling for power converter based on LSTM neural network in wide operating range

**作者**：Yunlu Li, Guiqing Ma, Junyou Yang, Haixin Wang, Jiawei Feng, Yihua Ma
**出处**：Energy Reports（Vol. 7；ICPE 2020 会议特刊）
**年份**：2021
**DOI**：10.1016/j.egyr.2021.01.041
**Zotero key**：3VUS54M4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题与背景
实际场景中受商业机密、厂商退出或老旧设备参数漂移影响，功率变流器内部参数与控制拓扑常未知，依赖完整参数建立微分-代数方程（DAEs）的传统时域建模法难以实施 [pdf:p1–p2 Sec. 1]。文中指出：阻抗频扫法与 Prony 分析属线性小信号模型，仅在单工作点有效、大扰动（如短路）下失效；系统参数辨识属需已知拓扑的灰箱法，改写为高阶线性状态方程后仍限于单工作点；常规 ANN（如 RBFNN）在短时间尺度暂态建模与选型依据上尚不充分 [pdf:p2 Sec. 1]。据此提出面向宽工况与大扰动的 LSTM 黑箱动态等值建模方法 [pdf:p1 Abstract]、[pdf:p2 Sec. 1]。

### 1.2 方法机制与流程
1. **DAE–RNN 映射**：以传统 dq 坐标系功率–电流双闭环并网变流器建立 DAE 并抽象为黑箱非线性状态/输出方程 [pdf:p2–p3 Sec. 2, Fig. 1, Eqs. (1)–(6)]；类比基本 RNN 离散递推方程将其作为离散动态系统拟合黑箱 DAE，并采用 LSTM 单元克服普通 RNN 梯度消失与爆炸问题 [pdf:p3–p4 Sec. 3, Figs. 2–3, Eqs. (7)–(14)]。
2. **端口信号变换**：采集端口三相瞬时电压与电流经 Clarke 变换至 $\alpha\beta$ 坐标系，以 $V_{\alpha\beta}$ 及功率参考 $P^*, Q^*$ 为输入、端口电流 $I_{\alpha\beta}$ 为输出；高采样率利于短时动态建模但增加训练负担，需折中选择 [pdf:p4 Sec. 4.1]。
3. **结构设计与训练**：需先估计变流器状态复杂度，使 LSTM 单元数大于系统状态数，FC 层配置足够神经元拟合非线性，且输入端设归一化层加速训练 [pdf:p4–p5 Sec. 4.2]。仿真采用 2 层 LSTM + 2 层 FC 结构，以 RMSE 为损失、Adam（学习率 0.01）离线训练 [pdf:p5 Sec. 4.3, Sec. 5]、[pdf:p6 Fig. 5]。

### 1.3 验证范围、前提与未报告项
- **已验证范围与前提**：仅在单台 dq 双闭环并网变流器（$\text{SCR}=1$）的 Matlab/Simulink 仿真数据与 TensorFlow 离线测试中验证三相接地短路及 $P^*, Q^*$ 漂移/阶跃工况 [pdf:p2 Fig. 1]、[pdf:p5–p7 Sec. 5, Figs. 4–9]；虽不需内部参数与拓扑，但需外部采集端电压/电流及功率参考 $P^*, Q^*$，需先验估计状态阶数，且宽工况表现依赖训练集对目标电阻与功率区间的覆盖 [pdf:p4–p5 Sec. 4.1–5]。
- **原文未报告项**：（1）变流器与电网具体电气/控制参数（额定值、直流电压、$L_f, R_f, k_{cp}, k_{ci}$、PLL 参数、开关或平均模型类型及电网阻抗值，仅报 $\text{SCR}=1$）[pdf:p2 Sec. 2]、[pdf:p5 Sec. 5]；（2）序列长度 $N$、时间窗切分、batch size、FC 激活函数、具体归一化公式、验证集划分、硬件平台与训练/推理耗时，且 Fig. 5 未单列归一化层 [pdf:p4–p6 Sec. 4.2–5, Fig. 5]；（3）与阻抗频扫、Prony、普通 RNN、RBFNN 等基线的定量对比及物理/HIL 实验 [pdf:p5–p7 Sec. 5]；（4）$i_\beta$ 波形、$Q^*$ 阶跃波形及分算例误差 [pdf:p5–p7 Sec. 5]。
- **图/文标记核对**：（a）p5 正文称迭代 11 000 次、损失为 RMSE（训练约 0.3、测试 0.4，未标单位），而 p6 Fig. 6 横轴为 `0–2000` 次、纵轴标 `Total Loss (MSE)` 且含 `Training loss` 与 `Validating loss` [pdf:p5–p6 Sec. 5, Fig. 6]；（b）p4 拼写为 `PMW`，p5 正文与 Fig. 4 为 `PMU` [pdf:p4–p5 Sec. 4.1, Sec. 5]；（c）p3 Eqs. (9)–(14) 用 $v(t), h(t), g_c(t)$ 及点乘 `·`（p4 说明记为 $\odot$），p4 Fig. 3 图内标为 $x(t), o(t), c_g(t)$ [pdf:p3–p4 Sec. 3, Fig. 3]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量

| 模块 | 定位 | 核心公式与变量 |
|---|---|---|
| 变流器 dq DAE | [pdf:p2 Eqs. (1)–(4)] | $\dot{x}_{u,dq}=k_{ci}(i_{L,dq}^*-i_{L,dq})$；$u_{i,dq}=k_{cp}(i_{L,dq}^*-i_{L,dq})+x_{u,dq}\mp\omega_n L_f i_{L,qd}$；$\dot{i}_{L,dq}=(-R_f i_{L,dq}+u_{i,dq}-u_{o,dq}\pm\omega_n L_f i_{L,qd})/L_f$；$i_{L,d}^*=\frac{2P^*}{3u_{o,d}},\;i_{L,q}^*=-\frac{2Q^*}{3u_{o,d}}$（$k_{cp},k_{ci}$ 电流环 PI；$L_f,R_f$ 滤波；$\omega_n$ 角频率） |
| 黑箱 DAE / RNN | [pdf:p3 Eqs. (5)–(8)] | DAE：$\dot{x}_{con}=f(x_{con},u,p),\;y=g(x_{con},u,p)$；RNN：$s(t)=\phi(Ux(t)+Ws(t-1)+b_s),\;o(t)=\sigma(Vs(t)+b_o)$（$\phi=\tanh,\;\sigma=\text{sigmoid}$） |
| LSTM 单元 | [pdf:p3 Eqs. (9)–(14)] | $z(t)=\psi_z(W_{zx}v(t)+W_{zh}h(t-1)+b_z)$，$z\in\{g_c,i_g,f_g,o_g\}$（$g_c$ 用 $\phi$，其余用 $\sigma$）；$s(t)=g_c(t)\cdot i_g(t)+s(t-1)\cdot f_g(t)$；$h(t)=\phi(s(t))\cdot o_g(t)$（逐元素乘 p4 记 $\odot$） |
| 训练损失 | [pdf:p5 Eq. (15)] | $\text{RMSE}=\sqrt{\frac{1}{N}\sum_{i=1}^N (y_i-o_i)^2}$（$y_i$ 实测电流，$o_i$ 网络输出，$N$ 序列长度） |

### 2.2 仿真配置、网络架构与核心结果

| 项目 | 原文设定 / 报告指标与曲线结果 | 定位 |
|---|---|---|
| 平台、拓扑与采样 | Matlab/Simulink 仿真 + TensorFlow 训练测试；单机 dq 变流器并网（$\text{SCR}=1$），端口 PMU 采样 `2 kHz` | [pdf:p2 Fig. 1]、[pdf:p5 Sec. 5, Fig. 4] |
| 输入输出与数据集 | 输入 $V_{\alpha\beta},P^*,Q^*$、输出 $I_{\alpha\beta}$；三相接地短路 30 组（`1 Ω ~ 40 Ω`，20 训/10 测）+ 随机 $P^*,Q^*$ 30 组（`0 kW ~ 5 kW`，20 训/10 测） | [pdf:p4 Sec. 4.1]、[pdf:p5 Sec. 5] |
| 网络完整层级 | Input $\rightarrow$ LSTM (16 Units) $\rightarrow$ LSTM (32 Units) $\rightarrow$ FC (32 Units) $\rightarrow$ FC (16 Units) $\rightarrow$ Output | [pdf:p5 Sec. 5]、[pdf:p6 Fig. 5] |
| 优化器与总精度 | Adam（学习率 `0.01`），正文称迭代 `11 000` 次、训练 RMSE 约 `0.3`、测试 RMSE `0.4`（单位未标，无基线对照）；Fig. 6 `Total Loss (MSE)` 在 0–1000 次振荡、1500–2000 次趋稳 | [pdf:p5 Sec. 4.3, Sec. 5]、[pdf:p6 Fig. 6] |
| 2 $\Omega$ / 8 $\Omega$ 短路 | 2 $\Omega$ 短路持续 `0.1 s`（约 15.0–15.1 s）及 8 $\Omega$ 短路，观测 $i_\alpha$（14.9–15.5 s，$\pm 50\text{ A}$）；拟合曲线整体贴合，峰谷处有可见细微偏差；分算例误差未报告 | [pdf:p5–p6 Sec. 5]、[pdf:p6 Fig. 7]、[pdf:p7 Fig. 8] |
| 有功功率阶跃 | $P^*$ 于 `15 s` 由 `2 kW` 阶跃至 `3 kW`，观测有功（14–17 s，约 2000–3100 W）与 $i_\alpha$（14.9–15.5 s，$\pm 10\text{ A}$ 标度）；超调与电流幅值紧跟实测；分算例误差未报告 | [pdf:p6–p7 Sec. 5, Fig. 9] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与核心资产 | 页面内容要点 | 建议直看原页图的场景 |
|---|---|---|
| [pdf:p1 Title, Abstract, Sec. 1] | 完整题名、六位作者与单位、Energy Reports / ICPE 2020 出处、DOI、摘要与引言开篇 | 核对署名顺序、通讯作者及特刊出版信息 |
| [pdf:p2 Sec. 1–2, Fig. 1, Eqs. (1)–(4)] | 现有方法综述；双闭环并网变流器框图（Fig. 1）与 dq 轴 DAE 公式 | 核对 Fig. 1 控制/PLL/$L_f,R_f$ 拓扑及耦合项正负号 |
| [pdf:p3 Sec. 2–3, Fig. 2, Eqs. (5)–(14)] | 抽象黑箱 DAE、单 RNN 单元框图（Fig. 2）及 RNN/LSTM 前向公式 | 核对 $z^{-1}$ 反馈结构与 LSTM 权重下标 |
| [pdf:p4 Sec. 3–4, Fig. 3] | LSTM 单元框图（Fig. 3）与变量说明；Clarke 变换数据构造与结构准则 | 核对 Fig. 3 符号与 p3 公式差异及 `PMW` 拼写 |
| [pdf:p5 Sec. 4–5, Eq. (15), Fig. 4] | RMSE、Adam、并网仿真图（Fig. 4，$\text{SCR}=1$）、2 kHz 采样、样本划分与总 RMSE | 核对 Fig. 4 故障/PMU 位置及文本层缺失的 `Ω` 单位（`1 Ω ~ 40 Ω`、`2 Ω`） |
| [pdf:p6 Sec. 5, Figs. 5–7] | 6 层网络结构图（Fig. 5）、训练/验证损失曲线（Fig. 6）、2 $\Omega$ 短路 $i_\alpha$ 波形（Fig. 7） | **核心必看页**：补查文本层缺失的 Fig. 5 单元数、核对 Fig. 6（MSE/0–2000）与正文差异及 Fig. 7 峰谷拟合 |
| [pdf:p7 Sec. 5–6, Figs. 8–9, Refs. 1–2] | 8 $\Omega$ 短路（Fig. 8）、有功阶跃（Fig. 9(a)–(b)）、结论、基金致谢与文献 [1]–[2] | 核对 Fig. 8–9 坐标刻度与贴合度及资助编号 |
| [pdf:p8 Refs. 3–14] | 其余 12 篇参考文献（结构保持等值、阻抗频扫、Prony、微电网辨识与 ANN/LSTM） | 回溯作者所引阻抗与黑箱建模文献 |
