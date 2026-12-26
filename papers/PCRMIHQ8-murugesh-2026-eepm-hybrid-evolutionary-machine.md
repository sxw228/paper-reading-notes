# EEPM a hybrid evolutionary and machine learning-based approach for efficient ODE integration

**作者**：V. Murugesh, M. Priyadharshini, Getahun Fikadu Tilaye
**出处**：Discover Computing, 29:3
**年份**：2026
**DOI**：10.1007/s10791-025-09800-1
**Zotero key**：PCRMIHQ8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：41 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统算子分裂（Lie–Trotter、Strang–Marchuk）在刚性或强非线性 ODE 中需极小步长；经典扩展处理法（EPM）离线预计算并存储变换矩阵 $P_1(h),P_2(h)$ 代价高，静态矩阵难适应动态突变 [pdf:p1–p5]。本文提出进化扩展处理法（EEPM），将在线进化优化与机器学习步长控制引入分裂处理框架 [pdf:p1] [pdf:p6–p8]。
- **方法机制**：(1) 对 $L=A+B$ 构造处理算子 $\tilde{\Phi}_h=P_1(h)\Phi_h P_2(h)$ [pdf:p6–p7]；(2) 用 GA、DE 或 PSO 经锦标赛选择、矩阵片段交叉与变异（率 0.1）在线更新矩阵，每 $f$ 步（如 5–10 步）触发，满足适应度改变量 $<10^{-5}$、最大代数（如 100）或目标精度即止 [pdf:p7] [pdf:p9–p10] [pdf:p13] [pdf:p25]；(3) 用 2×50 前馈网输入局部误差 $e(t)$ 与变化率 $dy_i/dt$ 等特征输出修正因子 $\alpha$，以 Adam（$\eta=10^{-4}$，10,000 epochs）在线更新权重并缩放步长 [pdf:p8] [pdf:p11–p12] [pdf:p14]。
- **精确边界条件**：
  - **已验证范围**：4 个低维解析基准（1D 简谐振子、1D 指数增长、2D 线性系统、1D Logistic 增长，$t\in[0.1,1.0]$、初始 $h=0.1$）的精度、耗时与峰值内存，及 $A=\text{diag}(-1,\dots,-100)$ 在 $N\in\{10,25,50,75,100\}$ 的耗时扩展性；单机 CPU（i7-12700H、32 GB RAM、Python 3.11、NumPy 1.26）[pdf:p15–p38]。
  - **显式前置条件**：面向光滑初边值与低噪场景；5.7 节指出强噪声、复杂边界、极强刚性与高维稠密存储为主要制约，列举去噪、隐式耦合、稀疏矩阵与并行 HPC 为改进方向 [pdf:p27] [pdf:p29] [pdf:p31]。
  - **本文未涵盖或未报告**：5.5 节提及 Robertson 与 Van der Pol [pdf:p22] [pdf:p24]，全文无方程或图表；未报告 EEPM 实测的分裂格式、EA 变体、种群规模、精确 $f$、TOL、阶数 $p$、步长轨迹与总步数、无解析解时的误差估计器，及 100 维积分区间与精度表；数据与源码未公开 [pdf:p31] [pdf:p38]；未做 PDE 或隐式耦合实测。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 分裂与进化：$\dot{x}=Lx,L=A+B$（Eq.1–2）；$\Phi_{SM}=e^{hA/2}e^{hB}e^{hA/2}$（Eq.4）；$\tilde{\Phi}_h=P_1(h)\Phi_h P_2(h)$（Eq.6）；$\min_{P_1,P_2}\|\tilde{\Phi}_h-e^{hL}\|$（Eq.7）；$\text{Fitness}(T_i)=\sum_{t=0}^n(y_i-y_{exact})^2$（Eq.10,15）；$T_{mut}=T_i+\delta T_i$（Eq.14）；$\rho(h)=\|\tilde{\Phi}_h-e^{hL}\|/\|\Phi_h-e^{hL}\|$（Eq.22）；每 $f$ 步触发进化（Eq.23）[pdf:p6–p10] [pdf:p13]。
  - 步长与代价：并列 $h_{new}=\alpha h_{old}(\text{TOL}/\text{error})^{1/(p+1)}$（Eq.9；Eq.26 印 TOT）与 $h_{new}=h_{old}\alpha$（Eq.12,18）；$W_{new}=W_{old}-\eta\nabla_W L(W)$（Eq.17），亦列 $\alpha=\exp(w^Tz_n)$（Eq.27）；稳定域 $\sum_{EEPM}=\{z\in\mathbb{C}:\|\tilde{\Phi}_h(z)\|\le 1\}$（Eq.24）；$C_{cycle}=C_{EA}+C_{ML}+C_{split}$（Eq.28）[pdf:p8–p14]。
  - 测试方程：简谐 $\ddot{x}+\omega^2x=0$（$\omega=1$，Eq.29–30）；指数 $\dot{x}=\lambda x$（$\lambda=1$，Eq.31–32）；线性 $\dot{x}_1=x_2,\dot{x}_2=-x_1$（Eq.33–34）；Logistic $\dot{x}=rx(1-x/K)$（$r=0.5,K=10$，Eq.35–36）；100 维 $\dot{y}=Ay$（Eq.37）[pdf:p15] [pdf:p17] [pdf:p19] [pdf:p31]。
- **实验配置**：i7-12700H、32 GB RAM、Python 3.11、NumPy 1.26；耗时内存 10 次运行 [pdf:p31]，现代基线误差 5 次均值 [pdf:p37]。四基准 $t\in[0.1,1.0]$、初始 $h=0.1$；Neural ODE 与 PINN 为 4×50 网（Adam 10k 迭代），EA 种群 50、200 代，RK+RL 复现 Kim (2025) [pdf:p15] [pdf:p24] [pdf:p37]。

**表 2-1：四基准 $t=1.0$ 误差、均耗时与内存（表 3,5,8,9,11–14；“—”未单列）** [pdf:p18] [pdf:p23] [pdf:p30] [pdf:p32] [pdf:p36–p38]

|方法|简谐|指数|线性($x_1,x_2$)|Logistic|耗时(s)|内存(MB)|
|---|---|---|---|---|---|---|
|EEPM|1.1e-9|1.1e-9|1.1e-9|8.0e-10|0.22|8.8|
|EPM|1.09e-8|9.4e-9|9.4e-9|9.9e-9|0.87|52.2|
|Strang-Marchuk|9.12e-8|1.139e-7|1.139e-7|1.137e-7|0.14|5.4|
|Leapfrog|5.054e-7|5.199e-7|5.199e-7|7.199e-7|0.12|5.1|
|Adams-Bashforth|8.268e-7|1.2127e-6|1.2127e-6|1.2191e-6|0.17|6.3|
|BDF|1.6941e-6|2.1893e-6|2.1893e-6|2.2000e-6|0.39|13.4|
|Trapezoidal|3.6941e-6|2.9011e-6|2.9011e-6|3.0071e-6|0.32|11.5|
|RK+RL|2.1e-6|3.8e-7|1.9e-6|4.5e-6|—|—|
|EA-based|3.5e-4|4.1e-5|2.9e-4|5.2e-4|—|—|
|Neural ODE|8.7e-4|9.2e-4|7.9e-4|1.1e-3|—|—|
|PINN|1.2e-2|1.4e-2|1.1e-2|9.8e-2|—|—|

**表 2-2：线性 ODE 扩展耗时（表 15；拟合 $O(n^{1.2})$ vs $O(n^{2.3})$）** [pdf:p31] [pdf:p38]

|维度 $N$|10|25|50|75|100|
|---|---|---|---|---|---|
|EEPM (s)|0.15|0.28|0.52|0.81|1.12|
|EPM (s)|0.22|0.61|1.84|4.32|8.05|

- **原稿口径与排版微差注记**：
  1. Table 8（线性 $x_1$ 误差）[pdf:p30] 与 Table 5（指数误差）[pdf:p23] 全表一致；Table 9 题注仍印 `for x_1` 且末两行同表 5、8 [pdf:p19] [pdf:p32]；Table 3 末行重复 $t=0.1$ [pdf:p18]；解表（表 2、4、6、7、10）实算 $|x_{num}-x_{exact}|$ 与误差表有偏差（如表 4 在 $t=1.0$ 时 BDF、Trapezoidal 差 3.0e-6、4.0e-6，表 5 列 2.1893e-6、2.9011e-6）[pdf:p21] [pdf:p23]。
  2. 5.8 节称 EEPM 耗时优于 EPM 及其他方法（提速 1.8–4.3×）、EPM 内存为其 2.1–5.7×，而表 13 中 Strang-Marchuk、Leapfrog、Adams-Bashforth 均快于 EEPM，表 13、14 实算 EPM 与 EEPM 比值为 3.80–4.39× 与 5.89–6.02× [pdf:p31] [pdf:p37–p38]。
  3. 排印微差：Eq.5 印 $h^2/12$ [pdf:p6]；Eq.26 印 TOT [pdf:p14]；Eq.34 印 $x_2=\sin t$、Eq.35 漏等号 [pdf:p19]；Table 12 写 Logistic 为 $y'=y(1-y)$ [pdf:p37]；Table 1 重复 `Computational efficiency` 行并含 `adapOptimizedch` [pdf:p5]；5.7.2 与 6 节将 EEPM 分别异名展开作 `efficient evaluation polynomial mapping` 与 `Evolutionary sparse finite element particle method` [pdf:p29] [pdf:p33]；Fig.1–5 为未标纵轴量级的 3D 柱状图（正文称“曲线”）[pdf:p20] [pdf:p25] [pdf:p34] [pdf:p37]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|展示内容|直看场景|
|---|---|---|---|
|[pdf:p1]|首页,Sec.1|题名、作者、DOI、摘要与关键词|核元信息|
|[pdf:p2]|Sec.1|算子分裂与 EPM 瓶颈、动机|查引言|
|[pdf:p3]|Sec.1–2|混合策略、章节导览、EPM|查结构|
|[pdf:p4]|Sec.2.1–2.2|EPM 局限与 EEPM 复杂性|查问题|
|[pdf:p5]|Table 1|EEPM 改进与 EPM 对比表|核重复行|
|[pdf:p6]|Eq.1–5|算子分裂、Strang、BCH|核 Eq.5|
|[pdf:p7]|Eq.6–7|处理算子与 EA 五步流程|核流程|
|[pdf:p8]|Eq.8–9|含 $\alpha$ 步长与在线步骤|核步长式|
|[pdf:p9]|Eq.10–12|适应度($y_{exact}$)、$e(t)$、锦标赛|核适应度|
|[pdf:p10]|Eq.13–15|交叉、变异(0.1)、终止条件|核 EA 算子|
|[pdf:p11]|Eq.16–17|2×50 网络、Adam(10k)|核网络|
|[pdf:p12]|Eq.18–20|实时步长与 $C_{pre},C_{EA}$|核代价式|
|[pdf:p13]|Eq.21–24|误差比、周期更新与稳定域|核稳定域|
|[pdf:p14]|Eq.25–28|$\lambda_{eff}$、Eq.26(TOT)、Sec.5|核 Sec.4.4|
|[pdf:p15]|Eq.29–30|简谐模型与 Table 2–3 述|核简谐|
|[pdf:p16]|Table 2|简谐振子横排数值解表|核解表|
|[pdf:p17]|Eq.31–32|指数模型与 Table 4–5 述|核指数|
|[pdf:p18]|Table 3|简谐误差表(末行重复0.1)|核表3|
|[pdf:p19]|Eq.33–36|2D 线性与 Logistic 原式|核原式|
|[pdf:p20]|Fig.1|简谐 3D 误差图与 Logistic|核 Fig.1|
|[pdf:p21]|Table 4|指数增长横排数值解表|核解表|
|[pdf:p22]|Sec.5.5|收敛率讨论(提 Robertson)|查未附表|
|[pdf:p23]|Table 5|指数增长横排误差表|核表5|
|[pdf:p24]|Sec.5.6|现代求解器对标协议超参|核基线|
|[pdf:p25]|Fig.2|指数 3D 误差图与 Table 12|核 Fig.2|
|[pdf:p26]|Table 6|线性 $x_1$ 横排数值解表|核解表|
|[pdf:p27]|Sec.5.6–5.7|现代对比总结与噪声局限|查噪声|
|[pdf:p28]|Table 7|线性 $x_2$ 横排数值解表|核解表|
|[pdf:p29]|Sec.5.7|去噪、复杂边界(异名)开销|查约束|
|[pdf:p30]|Table 8|线性 $x_1$ 误差表(同表5)|核表8|
|[pdf:p31]|Sec.5.8|刚性局限、CPU 平台、Eq.37|核平台|
|[pdf:p32]|Table 9|线性误差表(题注 `for x_1`)|核表9|
|[pdf:p33]|Sec.6|结论与展望(含 EEPM 异名)|查结论|
|[pdf:p34]|Fig.3–4|线性 $x_1,x_2$ 3D 柱状图|核 Fig.3–4|
|[pdf:p35]|Table 10|Logistic 横排数值解表|核解表|
|[pdf:p36]|Table 11|Logistic 横排误差表|核表11|
|[pdf:p37]|Fig.5,Tab.12–13|Logistic 图、现代误差与耗时|核精度|
|[pdf:p38]|Tab.14–15,Fig.6|内存表与 $N=10\text{--}100$ 扩展|核内存|
|[pdf:p39]|Refs 1–26|声明、日期与文献1–26|查日期|
|[pdf:p40]|Refs 27–60|参考文献 27–60|查引文|
|[pdf:p41]|Refs 61–85|文献 61–85 与出版声明|查引文|
