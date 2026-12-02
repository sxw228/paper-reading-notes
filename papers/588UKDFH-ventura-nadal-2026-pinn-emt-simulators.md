# Physics-Informed Neural Network Models for EMT Simulators

**作者**：Ignasi Ventura, Nicolae Darii, Petros Aristidou, Mohammad Kazem Bakhshizadeh, Rahul Nellikkath, Benjamin Vilmann, Spyros Chatzivasileiadis
**出处**：arXiv 预印本（arXiv:2511.23046v3 [eess.SY]，2026-07-25）
**年份**：2026
**DOI**：10.48550/arXiv.2511.23046
**Zotero key**：588UKDFH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **具体问题**：高比例 IBR 电网 EMT 仿真在控制求解面临两项痛点：共享控制模型需保护 IP（加密隐藏方程会拖慢求解）；商业求解器常插入单步延迟打破闭环以避免 Newton-Raphson 迭代，但在快变暂态下易致错误运行点与数值失稳 [pdf:p1 Sec. I]、[pdf:p3 Sec. II-C2]。
- **方法机制**：沿用 Dommel 伴随电路与分区 EMT 架构（网控分离、接口保留单步延迟），以全连接 MLP 代理特定控制模块 [pdf:p3–p5 Sec. II-C–III-D]。训练结合仿真数据 MSE 损失 $L_u$ 与微分方程残差物理损失 $L_p$（需 $\sigma$ 可微），以权重 $\alpha$ 组合 [pdf:p4 Sec. III-B, Eq. (4)–(7)]；推理采用含 $\Delta t$ 乘子的单步显式残差递推保证 $\Delta t=0$ 一致性 [pdf:p5 Sec. III-C, Eq. (8)]。PSCAD/EMTDC 通过自定义组件与 Fortran 脚本加载权重/偏置并逐时步矩阵求解 [pdf:p8 Sec. V-A]。
- **实验测得 vs. 作者声称**：
  - **实验测得**：在自研 Python EMT 求解器（附录与 PSCAD 对标 [pdf:p10 Fig. 14]）中，替代闭环 SRF-PLL 的 $\mathrm{NN}_{\mathrm{PLL}}$ 在 $\Delta t=100\,\mu\text{s}$ 电压跌落下稳定（延迟法失稳）且比 Newton-Raphson 快 60% [pdf:p6–p7 Fig. 7]；3 s 四事件（$\Delta t=50\,\mu\text{s}$）误差 $\le 0.3\%$、快 2 倍 [pdf:p7 Fig. 8]；2 min 百事件平均快 40% [pdf:p7–p8 Fig. 9]。开环有功控制 $\mathrm{NN}_{P^*}$ 同工况误差 $\le 2\%$，但平均耗时为 6 方程顺序求解的 1.5 倍 [pdf:p7–p8 Sec. IV-E, Fig. 10]。PSCAD 单机时域与 1 Hz–1 kHz 导纳扫频吻合，耗时比默认延迟法慢 20%–80%；IEEE 39 节点替换 2 台风机 PLL 时耗时差异可忽略 [pdf:p8–p9 Sec. V-B–V-D, Fig. 11–Fig. 13]。
  - **作者声称（未独立量化）**：NN 仅公开架构与固定权重/偏置，具备更高 IP 保护能力与跨平台可移植性 [pdf:p1 Abstract]、[pdf:p4 Sec. II-D2]；未来可基于实测数据建模 [pdf:p9 Sec. VI-4]。
- **前提、局限与未报告项**：测试对象为 CIGRE C4.49 聚合 IV 型风机，网侧用平均受控电压源、恒定直流电压、理想调制、忽略机侧变流器 [pdf:p6 Sec. IV-A]。超训练域外推精度骤降；固定参数变动须纳入 NN 输入；I/O 在 5–10 变量时精度高，维度增加精度下降；稳态在平衡点附近小幅振荡，无法达严格零梯度平衡 [pdf:p5 Sec. III-E]、[pdf:p9 Sec. VI-1, VI-3]。未报告 $\mathrm{NN}_{\mathrm{PLL}}/\mathrm{NN}_{P^*}$ 各自精确层数/神经元数/I/O 清单、数据集规模 $D_u/D_p$、$\alpha$ 取值、$\mathrm{NN}_{P^*}$ 训练时长、绝对挂钟耗时、稳态振荡幅值、IP 抗反演测试及 GPU/HIL 实测 [pdf:p5–p9 Sec. III-F–VI]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：DAE $F(\dot{X},\dot{Y},X,Y,\eta,t)=0$（$X=[x;r], Y=[y;u]$）与集总 $R,L,C$ 方程 [pdf:p2 Eq. (1)–(2c)]；电网节点方程 $Gv(t)=i(t)-I_{km}(t-\Delta t)$ [pdf:p3 Eq. (3)]；MLP $z_{k+1}=\sigma(W^{k+1}z_k+b^{k+1})$，$L_u=\frac{1}{D_u}\sum\|z^{(i)}-\hat{z}^{(i)}\|_2^2$，$L_p=\frac{1}{D_p}\sum\|\frac{d}{dt}\hat{z}^{(j)}-g(\hat{z}^{(j)})\|_2^2$，$\min L_u+\alpha L_p$ [pdf:p4 Eq. (4)–(7)]；单步递推 $\hat{y}_t,\hat{u}_t=y_{t-\Delta t}+\Delta t\cdot\mathrm{NN}(\Delta t,y_{t-\Delta t},u_{t-\Delta t},X_{t-\Delta t},X_t)$ 与 3 隐藏层推理 [pdf:p5 Eq. (8)–(9d)]。
- **配置与参数**：2–3 层、48–72 神经元、`tanh`、Adam + 衰减学习率、$10^6$ epochs；输入域 $\Delta t\in[0,\Delta t_{\max}]$、$v_{a,b,c}\in[-1.2V_{\mathrm{nom}},1.2V_{\mathrm{nom}}]$、$\theta_{\mathrm{pll}}\in[0,2\pi)$；A100 GPU 训练（$\mathrm{NN}_{\mathrm{PLL}}$ 耗时 12 h），i7-1355U @ 1.70 GHz / 16 GB RAM CPU 推理，开源于 GitHub [pdf:p5 Sec. III-D, III-F]、[pdf:p9 Sec. VI-2]、[pdf:p10 Ref. 20]。WT 参数（CIGRE C4.49）：$S_b=100\text{ MW}$，$V_g=100\text{ kV}$，$f_0=50\text{ Hz}$，$T_s\in[1\text{–}100]\,\mu\text{s}$，$K_{\mathrm{pll}}=(25,300)$，$K_{\mathrm{pc}}=(0.5,30)$，$K_{\mathrm{cc}}=(0.1,20)$，$r_c,L_c=(0.005,0.1)$，$r_f,C_f=(0.0757,0.00184)$，$r_{Lg},L_g=(0.005,0.1)\text{ pu}$ [pdf:p6 Table I]。

| 平台与算例 | 替代 vs. 基线 | 步长与工况 | 精度 / 稳定性 | 相对速度 | 定位 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 自研求解器（单机） | $\mathrm{NN}_{\mathrm{PLL}}$ vs. NR/延迟 | $\Delta t=100\,\mu\text{s}$，大电压跌落（4 s） | 延迟失稳；$\mathrm{NN}_{\mathrm{PLL}}$ 与 NR 重合 | 比 NR 快 60% | [pdf:p6–p7 Fig. 7] |
| 自研求解器（单机） | $\mathrm{NN}_{\mathrm{PLL}}$ vs. NR | $\Delta t=50\,\mu\text{s}$，3 s 四事件（$P^*:0.2\to0.66$，$V_{\mathrm{ref}}:0.97\to1.01$，跌落 $0.965\to0.8$ 25 ms，$20^\circ$ 跳变） | 误差 $\le 0.3\%$ | 快 2 倍（+100%） | [pdf:p7 Fig. 8] |
| 自研求解器（单机） | $\mathrm{NN}_{\mathrm{PLL}}$ vs. NR | 2 min，100 随机事件（4 类扰动） | 误差 $10^{-3}\text{ pu}$ 量级 | 平均快 40% | [pdf:p7–p8 Fig. 9] |
| 自研求解器（单机） | $\mathrm{NN}_{P^*}$ vs. 6 方程顺序 | 同上 2 min、100 随机事件 | 误差 $\le 2\%$ | 耗时增至 1.5 倍 | [pdf:p7–p8 Fig. 10] |
| PSCAD（单机时域） | $\mathrm{NN}_{\mathrm{PLL}}$ vs. 默认延迟 | $\Delta t=50\,\mu\text{s}$，3 s 大幅 $P^*/V$ 阶跃 | $|v_{dq}|,P_{\mathrm{inj}}$ 轨迹吻合 | 慢 20%–80% | [pdf:p8 Fig. 11] |
| PSCAD（单机频域） | $\mathrm{NN}_{\mathrm{PLL}}$ vs. 默认 PLL | $P_{\mathrm{inj}}^0=50.28\text{ MW},V_{\mathrm{pcc}}^0=100\text{ kV}$，1 Hz–1 kHz（800 频点） | $Y_{dd},Y_{dq},Y_{qd},Y_{qq}$ 重合 | 未报告 | [pdf:p8 Fig. 12] |
| PSCAD（IEEE 39） | 节点 32/38 换 2 WT（余 8 源） | 节点 32 大幅 $P^*/V$ 阶跃（3 s） | $V_{\mathrm{pcc}},P_{\mathrm{inj}}$ 几乎一致 | 耗时差异可忽略 | [pdf:p8–p9 Fig. 13] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 原文定位 | 核心内容与回查指引 |
| :--- | :--- | :--- |
| p1 | Title, Abstract, Sec. I | 题名、单位、基金、arXiv:2511.23046v3（25 Jul 2026）及 IP/延迟背景 [pdf:p1]。 |
| p2 | Sec. I–II-B, Eq. (1)–(2c) | RMS PINN 综述、三项贡献、DAE Eq. (1) 与 $R,L,C$ 方程 Eq. (2) [pdf:p2]。 |
| p3 | Sec. II-C–II-D, Fig. 1–2, Eq. (3) | Dommel 伴随电路 Fig. 1、节点方程 Eq. (3)、闭环/延迟对比 Fig. 2 [pdf:p3]。 |
| p4 | Sec. II-D–III-C, Fig. 3–4, Eq. (4)–(7) | 网控接口 Fig. 3、NN 框图 Fig. 4、MLP Eq. (4) 与 PINN 损失 Eq. (5)–(7) [pdf:p4]。 |
| p5 | Sec. III-C–IV, Fig. 5, Eq. (8)–(9d) | 单步递推 Eq. (8)、模块化框架 Fig. 5、输入域/超参/硬件与 Eq. (9) [pdf:p5]。 |
| p6 | Sec. IV-A–IV-D, Table I, Fig. 6 | CIGRE C4.49 参数 Table I、WT 控制框图与 $\mathrm{NN}_{\mathrm{PLL}}/\mathrm{NN}_{P^*}$ 边界 Fig. 6 [pdf:p6]。 |
| p7 | Sec. IV-D–IV-E, Fig. 7–9（图） | 延迟失稳 Fig. 7、四事件容差 Fig. 8、百事件 $\mathrm{NN}_{\mathrm{PLL}}$ 误差箱线图 Fig. 9 [pdf:p7]。 |
| p8 | Sec. IV-E–V-D, Fig. 9（注）, Fig. 10–12 | $\mathrm{NN}_{P^*}$ 误差 Fig. 10、PSCAD/Fortran 集成、时域 Fig. 11 与频域 Bode Fig. 12 [pdf:p8]。 |
| p9 | Sec. V-D–VII, Fig. 13 | IEEE 39 节点 Fig. 13、维度/12 h 训练/稳态振荡讨论及全文结论 [pdf:p9]。 |
| p10 | Sec. VII, Appendix, Fig. 14, Refs [1]–[36] | 自研求解器与 PSCAD 对标 Fig. 14 及参考文献（开源仓库 [20]）[pdf:p10]。 |
