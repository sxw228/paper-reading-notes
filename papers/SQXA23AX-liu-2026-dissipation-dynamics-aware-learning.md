# Dissipation-Based Dynamics-Aware Learning Scheme for Transient Stability Analysis of Networked Black-Box Grid-Forming Inverters

**作者**：Zhong Liu, Jialin Zheng, and Xiaonan Lu
**出处**：IEEE Transactions on Power Electronics, Vol. 41, No. 3, pp. 3165–3170 (Letters)
**年份**：2026
**DOI**：10.1109/tpel.2025.3612948
**Zotero key**：SQXA23AX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

商用构网型（GFM）逆变器因专有控制与参数不可见而呈“黑盒”特性 [pdf:p1 Sec. I]。现有 LSTM/NARX 黑盒建模仅学时序逐点映射而缺状态导数；传统分析中，EAC 仅给二值判据且缺裕度，EMT 属逐工况仿真，LMI、SOS、Brayton-Moser 分别受限于非线性辨识、多项式结构、手工推导及显式导数依赖 [pdf:p1–p2 Sec. I]。本文提出双层耗散型动力学感知学习方案，在无显式模型下定量估计互联黑盒 GFM 系统吸引域（ROA）[pdf:p1–p2 Abstract, Sec. I]：

1. **Level I（动力学感知建模）**：面向自治系统 $\dot{x}=f(x)$，采大扰动实测轨迹，用前馈神经网络（FNN）$f_\theta(x)$ 直接输出状态导数，经 ODE 求解器积分最小化轨迹误差，学得代理向量场供下层调用 [pdf:p2–p3 Sec. III-A, Fig. 1]。
2. **Level II（神经耗散李雅普诺夫综合）**：经“学习—证伪”闭环训练 $V_\theta(x)$：在有界域采样并结合 Level I 向量场最小化李雅普诺夫风险；由 SMT 求解器在排除原点邻域的区域搜索违反 $V>0$ 或 $\dot{V}<0$ 的反例，按固定批量回填重训，直至无反例或达上限并界定 ROA [pdf:p3–p5 Sec. III-B, IV, Fig. 1]。

**边界、假设与未报告项**：
- **降阶与域界**：三母线相角—电压下垂 GFM 环网；因 $\tau_v\gg\tau_a$，仅建快尺度三维相角偏差模型，未含电压慢动态、内环及限流 [pdf:p2 Sec. II]、[pdf:p4 Sec. IV]。限于故障清除后自治 ODE 与 $[-1,1]^3$ 认证域 [pdf:p2 Eq. (5)]、[pdf:p4 Sec. IV]。
- **黑盒与验证**：训练仅用 HIL 轨迹，不用显式参数（参数仅复现基线 [15]）[pdf:p4 Sec. IV]。仅验证单一 3-GFM 系统，Case 1–3 落点均在 ROA 内并收敛，未给 ROA 外部失稳算例 [pdf:p5–p6 Sec. IV, Fig. 6–7]。
- **未报告项**：Level I 轨迹数/时长/采样率、ODE 求解器与步长、Adam 学习率与轮数；Level II 所用 SMT 软件、$\varepsilon$ 值、SGD 学习率、收敛步数、ROA 水平集阈值及与 [15] 面积差；Fig. 4 `Error` 定义；标幺基值；Case 2–3 故障后坐标 [pdf:p2–p6]。另 Fig. 2 平衡相角 $[0,0.9716,-0.7918]$ 与 Fig. 7 标注 $[0.015,0.93,-1.53]$ 不同，原文未解释 [pdf:p4 Fig. 2]、[pdf:p5 Fig. 7]。

## 2. 关键公式、实验配置与核心量化表

- **GFM 下垂与潮流（基线基准，训练不可见）** [pdf:p2 Eq. (1)–(4)]：$\tau_a\dot{\delta}'+\delta'=m_a(P^*-P)$、$\tau_v\dot{E}'+E'=n_v(Q^*-Q)$；$P_k-G_{kk}E_k^2-\sum_{i\neq k}E_kE_iY_{ki}\cos(\delta_{ki}-\varphi_{ki})=0$、$Q_k+B_{kk}E_k^2-\sum_{i\neq k}E_kE_iY_{ki}\sin(\delta_{ki}-\varphi_{ki})=0$（$\delta'_k=\delta_k-\delta^*_k,E'_k=E_k-E^*_k,\delta_{ki}=\delta_k-\delta_i$；$\tau_a,\tau_v$ 为滤波常数，$m_a,n_v$ 为下垂增益，$G_{kk},B_{kk},Y_{ki},\varphi_{ki}$ 为导纳项与阻抗角）。
- **Level I/II 核心公式** [pdf:p2 Eq. (5)–(8)]、[pdf:p3 Eq. (9)–(11)]：$\dot{x}=f(x)$；FNN $f_\theta(x)=W^{(L)}\sigma(\cdots\sigma(W^{(1)}x+b^{(1)})\cdots)+b^{(L)}$；$L_1$ 损失 $\ell=\|\hat{x}-x\|_1=\sum_{i=1}^N|\hat{x}_i-x_i|$，梯度 $g_k=\nabla_\theta\ell_k$；耗散条件 $V(0)=0,\forall x\neq 0:V(x)>0,\nabla_xV\cdot f(x)<0$；风险 $\mathcal{L}(\theta)=\frac{1}{N}\sum_{i=1}^N(\max(-V_\theta(x_i),0)+\max(0,\dot{V}_\theta(x_i)))+V_\theta^2(0)$；SMT 约束 $\Phi(x)=(\sum_{i=1}^n x_i^2\ge\varepsilon)\wedge(V(x)\le 0\vee\nabla_xV_\theta\cdot f(x)\ge 0)$。
- **3-GFM 参数（标幺值，补自 Fig. 2）** [pdf:p4 Fig. 2, Sec. IV]：$[x_1,x_2,x_3]=[\delta'_1,\delta'_2,\delta'_3]$；$m_a=m_v=0.2,E^*=1,\tau_a=[1.2,1,0.8],\tau_v=[12,10,16],\delta^*=[0,0.9716,-0.7918]$；线路 $(R_{12},X_{12})=(1.2,1.1),(R_{13},X_{13})=(1.5,1.36),(R_{23},X_{23})=(1.47,1.16)$。
- **平台与超参数**：Typhoon HIL（6 核；Fig. 3 示 HIL404×3/HIL604、3 块外置 DSP #1–#3、上位机与示波器）；Colab T4 GPU 训练 [pdf:p4 Sec. IV, Fig. 3]。Level I `3-50-3`（`tanh`，Adam，**1925 s**）；Level II `3-8-1`（`tanh`，SGD，$[-1,1]^3$ 采 $N=1000$，每轮 SMT 增补 **10** 反例，上限 **5000** 轮，认证 **182 s**）[pdf:p4–p5 Sec. IV]。

| 项目 | 工况 / 基线 | 定量结果与结论 | 来源 |
|---|---|---|---|
| Level I 精度 | 4 组随机大扰动 vs. HIL 真值 | 误差标注 **0.0003、0.0009、0.0005、0.0002**（范数未定义），轨迹吻合 | [pdf:p4 Fig. 4] |
| Level II ROA | 本文黑盒 vs. 显式模型法 [15] | 182 s 通过 SMT 认证；3 切片满足 $V>0,\dot{V}<0$，ROA 与 [15] 形态接近 | [pdf:p4–p5 Fig. 5–6] |
| HIL Case 1 | Lines 1–2/1–3/2–3 三相 $Z_f=0.08\,\Omega$，$t\in[5.0,5.5]\,\text{s}$ | 落点 $[-0.20,-0.29,-0.41]$（红圆，ROA 内）；$\delta_{1,2,3},I_1$ 平稳恢复 | [pdf:p5 Sec. IV, Fig. 6–7] |
| HIL Case 2 | Lines 1–2/2–3 三相 $Z_f=0.08\,\Omega$，$t\in[5.0,5.5]\,\text{s}$ | 落点在 ROA 内（洋红星，坐标未报告）；$\delta_{1,2,3},I_1$ 稳定收敛 | [pdf:p5–p6 Sec. IV, Fig. 6–7] |
| HIL Case 3 | Lines 1–2/2–3 三相直接接地，$t\in[5.0,6.0]\,\text{s}$ | 落点在 ROA 内（蓝三角，坐标未报告）；$\delta_{1,2,3},I_1$ 稳定恢复 | [pdf:p5–p6 Sec. IV, Fig. 6–7] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 关键内容与证据 | 直看原页场景 |
|---|---|---|---|
| [pdf:p1 Abstract, Sec. I] | 题名、Abstract、Sec. I 前半 | 出版元数据与动机，评述 LSTM/NARX 及 EAC/EMT/LMI/SOS/Brayton-Moser 局限 | 核对题录、日期与引言 |
| [pdf:p2 Sec. I–III-A] | Sec. I 后半、Sec. II–III-A、Eq. (1)–(8) | GFM 下垂与潮流方程，Level I 自治描述、FNN 向量场、$L_1$ 损失与梯度 | 核对 Eq. (1)–(8) 符号 |
| [pdf:p3 Sec. III-A–III-B] | Fig. 1、Sec. III-B、Eq. (9)–(11) | **Fig. 1**：双层框架总图（相图收敛 + $V_\theta$ 曲面与 SMT 反例闭环）；Eq. (9)–(11) | 查验双层数据流与 SMT 流程 |
| [pdf:p4 Sec. III-B, IV] | Fig. 2–5、Sec. IV 前半 | **Fig. 2**：3-GFM 拓扑与标幺参数；**Fig. 3**：HIL404×3/HIL604+3 DSP；**Fig. 4**：4 组误差；**Fig. 5**：$V,\dot{V}$ 曲面 | **必看**：Fig. 2 参数、Fig. 3 硬件、Fig. 4 误差、Fig. 5 标度 |
| [pdf:p5 Sec. IV] | Fig. 6–7、Sec. IV 中段 | **Fig. 6**：3 切片 ROA（本文 vs. [15] 及 3 落点）；**Fig. 7**：Case 1–3 相角与 $I_1$ 波形 | **必看**：ROA 贴合度、落点裕度及 Fig. 7 稳态标注 |
| [pdf:p6 Sec. IV–V, Ref.] | Sec. IV 尾段、Sec. V、Ref. [1]–[15] | Case 3 细节、结论与 15 篇引文（含 Neural ODE [14]、Neural Lyapunov [13][15]） | 核对 Case 3、结论与前置引文 |
