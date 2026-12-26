# Neural Controlled Differential Equations for EMT-Level Surrogate Modeling of Grid-Forming Inverters

**作者**：Jiagang Qu, Yong Tao, Dan Wang, Enyi Li, Jingjing Qi, and Ding Wang
**出处**：arXiv preprint (arXiv:2607.16258v1 [cs.LG], 28 Jun 2026)
**年份**：2026
**DOI**：10.48550/arXiv.2607.16258
**Zotero key**：PXQN7NA7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：千台级储能电站构网型（GFM）逆变器交互分析中，详细 EMT 仿真仅适用于数十台级且厂商不公开控制参数 [pdf:p1 S1]；既有 Neural ODE 代理绑定固定采样率与求解器、难刻画多速率分层控制，刚性长时推演易发散 [pdf:p2 S1]。
- **方法机制**：
  1. **受控路径**：以功率不变 Park 变换并网电流 $x=i_{dq0}$（3 维）为状态，外环参考电压幅值/相角与电容端电压 $u=[A,\phi,v_{dq0}]$（5 维）为输入 [pdf:p4 S2.1] [pdf:p9 S5.3]，由离散观测插值构造连续路径 $X(t)$ 驱动 Neural CDE [pdf:p4–p5 S2.2–3]。
  2. **仿射双路径与扩维**：一阶泰勒展开分离自治项 $f_\theta$ 与控制项，组合慢路径 $dX_1=u\,dt$（外环下垂/VSM）、快路径 $dX_2=du$（内环电磁瞬变）与残差 $h_\theta(x,u)$，并结合 Augmented Neural CDE 隐状态扩维突破微分同胚限制 [pdf:p5–p6 S3–4.1] [pdf:p8 S5.1]。
  3. **网络与正则**：$f_\theta,g_\theta^{(1)},g_\theta^{(2)}$ 共享 2 层 256 宽 tanh 主干配独立线性头，$h_\theta$ 为单层线性层 [pdf:p8 S5.1]；以离散流雅可比近似 $A_\theta\approx I+\Delta t J_\theta$ 惩罚谱半径超界 $\mathcal{L}_{stab}$ [pdf:p6–p7 S4.2]。
  4. **部分可观评测**：1 kHz 下用 Hilbert 包络衰减率定义阻尼评分 $S_{damp}$ [pdf:p7 S4.3]，以对数误差正增长率定义 Stability Score [pdf:p10 S5.4]。
- **精确边界条件**：
  - **已验证范围**：单台对称运行 ANPC 变流器离线 EMT 数据集（90 条约 5.1 s 轨迹，含负荷/电网/参考变化），100→1 kHz 抽取后验证 $dq$/$abc$ 电流与 6 s 多扰动推演 [pdf:p8–p12 S5.2–5.4] [pdf:p14 S5.6]。
  - **显式前置条件**：直流母线恒压；电压前馈双闭环避免内环饱和 [pdf:p3 S2.1]；LCL 的 $L_2$ 并入线路电感等效为 LC [pdf:p8–p9 S5.2]；抗混叠滤波并标幺化 [pdf:p7–p8 S5.1]；1 kHz 下裸 LC 高频谐振被抑制，仅学习低频闭环有效动力学 [pdf:p7 S4.3] [pdf:p14 S5.6]。
  - **未涵盖或未报告**：未做多机互联或 EMT 闭环耦合，未报墙钟加速比 [pdf:p14 S5.6]；未涵盖不对称故障、直流波动与内环饱和；原文未报告 EMT 软件、开关频率/调制、控制器参数、滤波截止频率、路径具体插值法（仅称线性或三次样条）、扩维维数、$\mathcal{L}_{stab}$ 权重/名义 $\Delta t$ 与单独消融、计算硬件 [pdf:p5–p9 S3–5.3]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：$dx=f_\theta(x)dt+\sum_{i=1}^2 g_\theta^{(i)}(x)dX_i+h_\theta(x,u)dt$，$dX_1=u\,dt,dX_2=du$ [pdf:p5 Eq.11–12]；$A_\theta\approx I+\Delta t J_\theta$，$\mathcal{L}_{stab}=\mathbb{E}[\max(0,\rho(A_\theta)-1)]$ [pdf:p6 Eq.14–15]；$z=i_g+j\mathcal{H}[i_g]$，$S_{damp}=1-|\frac{\sigma_{CDE}-\sigma_{EMT}}{\sigma_{EMT}}|$ [pdf:p7 Eq.16–17]；$\text{Stab}=1-\frac{1}{T-\Delta t}\int_0^{T-\Delta t}[\log\frac{e(t+\Delta t)+\varepsilon}{e(t)+\varepsilon}]_+ dt$ [pdf:p10 Eq.18]。
- **实验配置**：ANPC 三电平，$V_{dc}=2000$ V，$C_{dc}=1$ mF，$L_1=180$ µH，$L_2=36$ µH，$C_f=40$ µF，$V_g=1000$ V(线 RMS)，$f_g=50$ Hz，$R_l=30$ mΩ，$L_l=0.5$ mH [pdf:p9 T2]。72/9/9 划分，10 µs 抽取至 1 ms（5101 点），基准 245 A/1000 V，ACF/PSD/AEP 定步长；AdamW(lr $10^{-3}$,wd $10^{-4}$)、10k epochs、窗口 26 samples、AGC+norm+value 裁剪；训练 RK4、推理 DOPRI5(rtol $10^{-4}$,atol $10^{-6}$)；消融约 $2.0\times 10^5$ 参(差 ≤3%) [pdf:p8–p9 T1,S5]。

**表 A：消融（T3）[pdf:p13 T3] 与容量/分支敏感性（T4–T5）[pdf:p13–p14 T4–5]**

|表|变体 / 配置|参数量|MSE(×10⁻⁵)|Stability|
|---|---|---:|---:|---:|
|T3|Neural ODEs|200,451|6.0726|0.8220|
|T3|Standard Neural CDEs|203,026|3.8649|0.8374|
|T3|Affine Neural CDEs|203,026|3.5407|0.8385|
|T3|Dual Control Pathway|206,881|2.7681|**0.8463**|
|T3|With Residual Module|203,053|3.0909|0.8440|
|T3|Dual Control + Residual|206,908|**2.6853**|0.8449|
|T4|in-256×4 / 256-out|—|4.3863|0.8348|
|T4|in-256×3 / 256×2-out|—|3.6181|**0.8402**|
|T4|in-256×2 / **256×3-out**|—|**3.5407**|0.8385|
|T4|in-256 / 256×4-out|—|3.7068|0.8386|
|T5|Baseline (Opt)|—|2.6853|0.8449|
|T5|+1L Base / +1L Fast|—|2.6620 / 2.8141|0.8489 / **0.8518**|
|T5|+1L Slow / +1L Res|—|2.8668 / **2.5204**|0.8432 / 0.8492|
|T5|+2L Base / +2L Res|—|2.9092 / 2.6606|0.8499 / 0.8429|

- **物理一致性与原稿微差**：$S_{damp}=0.85$；步长 10 µs→1 ms（步数减约 2 数量级）[pdf:p14 S5.6]。微差注记：① Fig. 2 图题为 $dq$ 电流，但 6 子图纵轴印 $i_a,i_b$ 且无横轴刻度 [pdf:p10 F2]；② S5.5 称 `+1L Slow` 略提精度且第 2 层饱和(<1% 增益)，而 T5 中 `+1L Slow`(2.8668) MSE 高于 Baseline(2.6853)，`+2L Base/Res` 均高于 +1L [pdf:p13–p14 T5]；③ Fig. 1 为 LC+$L_g$，T2 为 LCL 并把 $L_2$ 并入 $L_l$ [pdf:p3 F1] [pdf:p8–p9 T2]；窗口 26 samples、单轨迹 5.1 s，Fig. 4 横轴 1–6，S5.6 称“显著长于训练轨迹”[pdf:p8–p9 S5] [pdf:p12 F4] [pdf:p14 S5.6]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|内容与直看场景|
|---|---|---|
|[pdf:p1 首页]|Title,Abs,S1|美的研究院作者、arXiv:2607.16258v1、千台痛点；核版本|
|[pdf:p2 引言]|S1|GNN/RNN/PINN/NODE 综述、三项局限、贡献 1；核动机|
|[pdf:p3 框图]|Fig. 1,S2.1|GFM 主电路(LC/PCC/$L_g$)与双闭环框图；直看控制结构|
|[pdf:p4 定义]|Eq. 1–6,S2|$i_{dq0}$ 与 $(A,\phi,v_{dq0})$ 定义、NODE/CDE 式；核变量|
|[pdf:p5 核心]|Eq. 7–12,S3|仿射分解、泰勒展开与双路径+残差 CDE；核 Eq. 11–12|
|[pdf:p6 正则]|Eq. 13–15,S4|Augmented CDE、多时间尺度与 $\mathcal{L}_{stab}$；核近似前提|
|[pdf:p7 阻尼]|Eq. 16–17,S4–5|1 kHz 部分可观、Hilbert 包络与 $S_{damp}$；核高频界|
|[pdf:p8 超参]|Table 1,S5.1–2|训练超参表、四子网络、245 A/1000 V 基准；核超参|
|[pdf:p9 参数]|Table 2,S5.2–4|ANPC 电气参数、90 轨迹(72/9/9)与抽取；核电路数据|
|[pdf:p10 波形]|Fig. 2,Eq. 18|Case 1–6 $dq$ 电流(轴印 $i_a,i_b$)与 Stability；看轴微差|
|[pdf:p11 波形]|Fig. 3|Case 1–6 $abc$ 电流($t\in[1.9,2.4]$)对比；看三相贴合|
|[pdf:p12 推演]|Fig. 4,S5.4–5|$t\in[1,6]$ $i_d,i_q$ 多阶跃推演与消融解读；看有界偏移|
|[pdf:p13 消融]|Table 3–4,S5.5|消融表、Trunk-Base 分配表与分支增益文字；核数值|
|[pdf:p14 敏感]|Table 5,S5.6–6|分支扩展表；$S_{damp}=0.85$、步长潜力与结论；核 T5 微差|
|[pdf:p15 结论]|S6,Refs 1–9|结论与未来方向(全 LC 状态与能量约束)、文献 1–9；查展望|
|[pdf:p16 文献]|Refs 10–20|参考文献 10–20(NODE/CDE/Jacobian 正则)；追查出处|
