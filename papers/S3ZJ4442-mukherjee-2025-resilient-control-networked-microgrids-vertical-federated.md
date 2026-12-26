# Resilient Control of Networked Microgrids Using Vertical Federated Reinforcement Learning: Designs and Real-Time Test-Bed Validations

**作者**：Sayak Mukherjee, Ramij Raja Hossain, Sheik M. Mohiuddin, Yuan Liu, Wei Du, Veronica Adetola, Rohit A. Jinsiwale, Qiuhua Huang, Tianzhixi Yin, and Ankit Singhal
**出处**：IEEE Transactions on Smart Grid, Vol. 16, No. 2, pp. 1897–1910, March 2025（2024 年 9 月在线发表）
**年份**：2025
**DOI**：10.1109/tsg.2024.3466768
**Zotero key**：S3ZJ4442
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多方共管互联微网中，构网型（GFM）逆变器一次设定值易遭 FDI 攻击致电压越限或失稳 [pdf:p1–p4]。设计受三重制约：① OEM 仅给遮蔽 IP 的黑箱模型（DOE UNIFI v2），动态未知；② 各方拒共享原始量测；③ 微网强耦合，纯去中心化次优 [pdf:p2]、[pdf:p5–p7]。本文系 PESGM 2023 [47] 扩展，完善含同步机与逆变器建模，并新增 OPAL-RT Hypersim 电磁暂态（EMT）实时迁移验证 [pdf:p2–p3]、[pdf:p10–p12]。

### 方法机制
- **分层弹性控制与 POMDP**：在 GFM 一次下垂上叠加弹性层，向受攻设定值注入 $P_i^{res},V_i^{res}$（实验仅针对电压攻击输出 $V_i^{res}$），以局部端电压为观测建无模型连续 POMDP [pdf:p3–p4]。
- **纵向 Fed-RL 与 FedSAC（Alg. 1–2）**：互联微网共用耦合全局环境（$O=\cup_k o_k,u^{res}=\cup_k u_k^{res}$），采用纵向联邦架构 [pdf:p6–p7]。各微网本地训练 SAC，不传原始量测，仅周期上传 Critic 及目标 Critic 参数至中心协调器做 FedAvg，回传覆盖后再以本地数据更新 Actor，兼顾隐私与耦合 [pdf:p6–p8]。
- **稳定训练措施**：① **稳态归一化**：各相电压减稳态值再除以稳态值，缓解分布失配并降迁移误差 [pdf:p7]、[pdf:p12]；② **半程双 Q 切换**：前半程保留 Clipped Double Q，后半程仅选单对 Critic/目标网络聚合更新以消后期震荡 [pdf:p8]；辅以电压观测动作滤波 [pdf:p9]。
- **双平台（Fig. 1）**：离线用 GridLAB-D + HELICS + Gym 建 ResRLCoSIM 训练；实时端在 Hypersim 建控制器对齐的 EMT 模型，经 UDP 与 Python 离线策略闭环测试 [pdf:p5–p6]、[pdf:p10–p11]。

### 精确边界条件
- **已验证范围**：改进 IEEE 123 节点 3 微网（3500 kW），含离线训练/泛化/时域及实时 EMT 多段阶跃攻击验证（表 2.1–2.2）[pdf:p8–p11]。
- **显式前置条件**：① 攻击幅值可行且慢于暂态演化 [pdf:p4]；② GridLAB-D 与 Hypersim 控制器预校准一致，且电压调节属机电/毫秒级尺度 [pdf:p6]、[pdf:p12]；③ 动作配限幅与滤波 [pdf:p4]、[pdf:p9]。
- **本文未涵盖或未报告**：未测 $P_i^{set}$ 攻击与频率恢复，Safe RL 与二次通信故障待后续 [pdf:p4]、[pdf:p8]、[pdf:p12]；实时验证为 Hypersim+Python UDP 协同（无物理功率逆变器），未报 UDP 周期/时延/丢包、推理耗时及实时机硬件 [pdf:p6]、[pdf:p11]；未单列 $Q_i,c,u_{ivld},\zeta$、攻击幅值与节点明细、40 步物理步长、容许带标幺值及 Fig. 8 超调/调节时间 [pdf:p4–p5]、[pdf:p8–p11]；隐私仅限不传原始量测（未评参数反演），基线仅去中心化 SAC [pdf:p7]、[pdf:p9–p10]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与原稿微差
- **GFM 下垂与攻击补偿**（式 (1)–(7)）[pdf:p3–p4]：$\dot{\delta}_i=u_i^\delta,E_i=u_i^V$；$\omega_i^{ref}=\omega_i^{nom}-m_{P_i}(P_i-P_i^{set})$，$V_i^{ref}=V_i^{set}-m_{Q_i}(Q_i-Q_i^{nom})$（$u_i^V$ 经 PI 调 $V_i$）；$X_i^{set}=X_{i-base}^{set}+X_i^{attack}+X_i^{res}\ (X\in\{P,V\})$。
- **奖励**（式 (8)）[pdf:p4–p5]：$r_t=-cu_{ivld}\ (t\le t_a)$；$-\sum_i Q_i\|V_i(t)-V_{i,ss}\|_2\ (t>t_a)$（原图核 L2 下标 2）。
- **FedSAC 更新**（Alg. 2）[pdf:p8]：$y_k=r_k+\gamma(1-d_k)(\min_{i=1,2}Q_{\phi_k^{tar,i}}(o'_k,\tilde{u}_k^{res})-\zeta\log\pi^k(\tilde{u}_k^{res}|o'_k))$；Critic 梯度 $\nabla_{\phi_k^i}|B|^{-1}\sum_{B_k}(Q_{\phi_k^i}-y_k)^2$；目标更新 $\phi_k^{tar,i}=\rho\phi_k^{tar,i}+(1-\rho)\phi_k^i$；联邦平均 $\phi_{fed}^i=m^{-1}\sum_k\phi_k^i$（目标同式）并回写。
- **原稿微差**：Alg. 1 步 8 印作 $\pi_{\phi_k}$（步 1 $\pi_{\theta_k}$）[pdf:p7]；Alg. 2 步 14 梯度印作 $\nabla_{\phi_k^i}$ 且熵项写为 $\zeta\log\pi^k(\tilde{u}_{\theta_k}^{res}(o_k))|o'_k)$、步 15 $\rho$ 在目标项前而正文取 0.005、行 19 `end if` 在行 20 回写前 [pdf:p8]。

### 实验配置
- **系统**：改进 IEEE 123 节点 3 微网（3500 kW），每微网 600 kW GFM、350 kW GFL、600 kVA 柴油/同步机；1% $P\text{-}f$、5% $Q\text{-}V$ 下垂；GFM 节点 51/105/80，GFL 42/101/76 [pdf:p8]、[pdf:p11]。
- **训练与平台**：$m=3$，局部观测为本微网 GFM+GFL 三相归一化电压（$|o_k|=6$），动作 1 维（$V_i^{res}$）；Actor/Critic 均 2×64 ReLU（Stable-Baselines）；lr 0.0003，buffer $10^6$，batch 256，$\rho=0.005$，$\gamma=0.99$；40 步/回合、15,000 步、7 场景，第 100 步起每 10 步聚合 [pdf:p7–p9]。离线 ResRLCoSIM（GridLAB-D+HELICS+Gym）；实时 Hypersim（[62] 解耦，50 μs EMT）+ Python UDP [pdf:p5–p6]、[pdf:p9–p11]。

### 核心量化表

**表 2.1：离线四工况回合奖励对比（Table I，文本层漏提整表，按原图补录）[pdf:p10]**

|工况|Federated SAC|Decentralized SAC|
|---|---|---|
|Case 1|-286.22|-583.60|
|Case 2|-298.25|-450.13|
|Case 3|-369.71|-698.83|
|Case 4|-285.44|-546.87|

注：各工况攻击幅值与节点原文未单列；回报越近 0 偏差越小 [pdf:p4–p5]、[pdf:p10]。

**表 2.2：多阶段验证结果汇总**

|阶段|工况与规模|现象|未单列项|页码|
|---|---|---|---|---|
|离线训练|7 场景；15,000 步；多 seed|3 智能体收敛；FedSAC 回报全程高于去中心化 SAC|seed 数、耗时|[pdf:p8–p9]|
|离线测试|300 未见场景 + 2 组 4 s 攻击|高回报集中、低尾少；无控越限，FedSAC 拉回容许带|恢复率、幅值、调节时间|[pdf:p9–p10]|
|实时 EMT|50 μs，约 180 s；20/70/120 s 攻 2 或全 3 台|全 3 台 70–120 s 降压无控失稳；FedSAC 抑暂态并保电压有界|UDP 周期/时延、超调/误差|[pdf:p11–p12]|

## 3. 视觉与证据地图（逐页回查索引）

|页码|核心资产|内容与直看场景|
|---|---|---|
|[pdf:p1]|题头、摘要、脚注、I-A|原题、10 作者（前三同贡、PNNL RD2C）、卷期 pp. 1897–1910|
|[pdf:p2]|I-A（续）|RL/MARL/Fed-RL 综述、两科学问题、会议版 [47] 扩展|
|[pdf:p3]|I-B、II-A/B、式 (1)–(5)|三点贡献、GFM 相量与下垂式 (1)–(3)、攻击式 (4)–(5)|
|[pdf:p4]|II-B/C、式 (6)–(8)|弹性式 (6)–(7)、攻击两假设、POMDP 与奖励式 (8)（核 L2）|
|[pdf:p5]|II-C、III-A/B|多方隐私界定、ResRLCoSIM Gym 接口、sim-to-real 挑战|
|[pdf:p6]|Fig. 1(a)(b)、III-B/IV|ResRLCoSIM 与 Python–Hypersim（UDP）双框图、纵向 Fed-RL|
|[pdf:p7]|Fig. 2(a)(b)、Alg. 1|123 节点三微网/DER/攻击拓扑、Critic 聚合框架、Alg. 1|
|[pdf:p8]|Alg. 2、IV/V-a/b|FedSAC 伪代码、半程双 Q、123 节点与下垂、SAC 超参|
|[pdf:p9]|Fig. 3(a)–(c)、Fig. 4|多 seed 训练、FedSAC vs. 去中心化、300 场景直方图、S1 GFM|
|[pdf:p10]|Fig. 5–7、Table I|S1 GFL 与 S2 波形、Table I 回报；必看原图（文本漏表）|
|[pdf:p11]|Fig. 8(a)–(d)、VI-A/B|Hypersim 50 μs EMT 实时三相 RMS 波形；必看失稳抑制|
|[pdf:p12]|VI-C、VII、Refs [1]–[24]|迁移机理（归一化+毫秒级尺度）、结论、未来工作、致谢|
|[pdf:p13]|Refs [25]–[63]、简介 1–3|关键引用（[47]、[52]、[62]、[63]）及前三位作者履历|
|[pdf:p14]|作者简介 4–10|后七位作者（Yuan Liu 至 Ankit Singhal）履历与 PNNL/UNIFI 背景|
