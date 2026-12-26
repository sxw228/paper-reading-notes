# Multirate linearly-implicit GARK schemes

**作者**：Michael Günther, Adrian Sandu
**出处**：BIT Numerical Mathematics (2022) 62:869–901（Published online: 28 December 2021）
**年份**：2022
**DOI**：10.1007/s10543-021-00898-5
**Zotero key**：Z9HBTD49
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：33 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向快慢多尺度加性/分量分裂初值问题 $y'=f^{\{S\}}(y)+f^{\{F\}}(y)$（快部变化快且廉价、慢部变化慢且昂贵）[pdf:p1–p2 Sec. 1] [pdf:p6–p8 Sec. 3]，刚性分量需隐式基方法保稳定，全隐式法每步解非线性方程组，线性隐式 Rosenbrock(-W) 仅解线性系统 [pdf:p1–p3 Sec. 1]。本文建立统一线性隐式多速率 GARK 框架（MR-GARK-ROS/ROW 及无穷小微步 MRI-GARK-ROS/ROW），囊括既有经典多速率 Rosenbrock(-W) 方法 [pdf:p1 Abstract] [pdf:p31 Sec. 11]。

### 方法机制
1. **统一表征**：慢部宏步 $H$、快部 $M$ 个等微步 $h=H/M$（按 $h_\lambda/H$ 缩放列可拓至非均匀微步，Rem. 3.2），写为宏步 GARK-ROS/ROW 扩展 Butcher 表，覆盖加性（Def. 3.1）与分量分裂（Def. 3.2）；ROS 在 $t_{n-1}$ 单次求精确雅可比，时滞 ROS 允 $O(h)$ 近似，ROW 允任意近似 [pdf:p4 Sec. 2.1] [pdf:p7–p9 Sec. 3]。
2. **阶条件与稳定性**：基于一般 4 阶条件（Thm. 2.1–2.2），对纯多速率且内部一致（Eq. (2.7),(4.2)）格式导出至 4 阶 ROS 与至 3 阶 ROW 耦合条件（时滞 3 阶 ROS 仅增 $b^{\{S\}T}c^{\{S,S\}}=1/2$）[pdf:p5–p6 Sec. 2.1] [pdf:p9–p12 Sec. 4]；导出标量稳定函数 $R(Z)$、刚性精确定义（Def. 5.1）与 $2\times 2$ 稳定矩阵 $M$，单向耦合时基稳定即保整体稳定 [pdf:p12–p14 Sec. 5]。
3. **五类低耦合策略与无穷小微步**：以耦合结构矩阵 $S$ Eq. (6.1) 判定须联立求解的快慢级对（$S=0$ 完全解耦），分析 IMEX、复合首微步、仅首级耦合、完全解耦（破坏 $g$ 内部一致，除非首级显式）与步预测-校正（SPC）[pdf:p14–p25 Sec. 6–8]；提出级间（MRI，Def. 9.1）与预测后（SPC-MRI，Sec. 10）无穷小微步修正快 ODE，允许以任意高精度法与微步序列积分快部 [pdf:p26–p31 Sec. 9–10]。

### 精确边界条件
- **已验证范围**：纯理论推导与代数系数构造，含内部一致阶条件、线性稳定性式、4 组 $M=2$ 两级耦合模板（Ex. 6.1–6.4）[pdf:p15–p18 Sec. 6] 与 4 组显式系数族（Ex. 7.1, 7.2, 10.1, 10.2）[pdf:p21 Ex. 7.1–7.2] [pdf:p30–p31 Ex. 10.1–10.2]。
- **显式前置条件**：(1) 仅保证宏步点 $t_n$ 达阶 $p$，不要求微步内部同阶 [pdf:p7 Fn. 1]；(2) 阶条件限纯多速率、内部一致与 $\le 4$ 阶 [pdf:p8–p10 Sec. 3–4]；(3) 复合首微步与首级耦合仅首微步快向慢反馈，依赖快对慢弱影响经验前提 [pdf:p17–p18 Rem. 6.2]；(4) MRI 要求慢节点非递减且修正快 ODE 高精度积分 [pdf:p26–p27 Sec. 9] [pdf:p29 Rem. 10.1]。
- **本文未涵盖或未报告**：(1) 无数值算例、收敛阶验证、稳定域图、加速比或耗时实测，方法优化、实现（引 [39]）与数值测试留待后续论文 [pdf:p31 Sec. 11]；(2) 未展开各类 ROW 4 阶耦合条件（均以 Remark 指向由 Eq. (2.6d) 类推）[pdf:p12 Rem. 4.2] [pdf:p21 Rem. 7.1] [pdf:p31 Rem. 10.2]；(3) 未给出各系数族自由参数的稳定性优化取值，未分析非线性稳定性与微步误差控制 [pdf:p21 Ex. 7.1] [pdf:p29–p31 Sec. 10]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与记号
- **GARK-ROS/ROW**（$\beta^{q,m}=\alpha^{q,m}+\gamma^{q,m}$，原文上标带花括号）[pdf:p4 Eq. (2.1)–(2.3)]：$k^q=hf^q(1_s\otimes y_{n-1}+\sum_m\alpha^{q,m}\otimes_d k^m)+(I\otimes hL^q)\sum_m\gamma^{q,m}\otimes_d k^m$，$y_n=y_{n-1}+\sum_m b^{mT}\otimes_d k^m$。
- **内部一致与求和** [pdf:p10 Eq. (4.2),(4.4)]：$\frac{1}{M}\sum_\lambda c^{S,F,\lambda}=c^{S,S}$，$c^{F,S,\lambda}=\frac{\lambda-1}{M}1^F+\frac{1}{M}c^{F,F}$（$g$ 仅留 $\frac{1}{M}$ 项）；$\alpha^{F,S,\Sigma_k}:=\sum_{\lambda=1}^M(\lambda-1)^k\alpha^{F,S,\lambda}$。
- **稳定性、耦合阵与 SPC-MRI** [pdf:p13–p14 Eq. (5.2)] [pdf:p28–p29 Eq. (10.1)–(10.2)]：$R(Z)=1+b^T(I-ZB)^{-1}Z1_s$，$S:=(|\alpha^{S,F}|+|\gamma^{S,F}|)^T\times(|\alpha^{F,S}|+|\gamma^{F,S}|)$；SPC-MRI 积 $v'=f^F(v+\mu^T(\theta/H)\otimes_d k^S)+L^F(\nu^T(\theta/H)\otimes_d k^S)$，$y_n=v(H)+b^{ST}\otimes_d k^S$。

### 实验配置
原文未报告任何数值算例、测试基准、软件或硬件参数 [pdf:p31 Sec. 11]。

### 核心理论量化与显式方法汇总表

| 类别 | 耦合与求解结构 | 剩余耦合条件数（内部一致，基同阶） | 自由度/特征 | 页码 |
|---|---|---|---|---|
| 纯 MR-GARK | 视 $\alpha,\gamma$ 稀疏块 | ROS: 2 阶 0、3 阶 2、4 阶 10；ROW: 2 阶 0、3 阶 8；时滞 +1 | $t_{n-1}$ 单次雅可比 | [pdf:p10–p12 Sec. 4] |
| 复合首微步 | 首微步 $S_{i,i}\neq 0$，余单向；同对角元 1 复合+1 快 LU | ROS: 3 阶 2、4 阶 10；ROW: 3 阶 8 | (7.1a) +$Ms(2s-3)$；(7.1c) +$s^2-2s$ | [pdf:p19–p21 Sec. 7] |
| 预测-校正 SPC | 全系统预测取 $k^S$ + $M$ 微步快校正（阵可满） | 一般 ROS3:1/ROS4:4/ROW3:4（时滞自动）；伸缩 1/2/2 | 秩-1 $v_1^T=2b^T\beta$ 达 3 阶；$K=2$ 达 ROS4 | [pdf:p22–p25 Sec. 8] |
| MRI-GARK | 慢级间 $s^S$ 段快 ODE（等价 $M=s^S$ IMEX） | ROS3: 2；ROW3: 3 | 节点非递减，$r_\lambda,q_\lambda$ 耦合 | [pdf:p26–p28 Sec. 9] |
| SPC-MRI | 预测宏步 + 单段快 ODE（$\gamma^{F,F}=0,\nu=0$） | ROS3: 1、ROS4: 4（线性含一致 6 条）；ROW3: 2（$\mu_1 t$ 共 3 条） | 慢嵌入权 $\hat{b}^S$ 估宏步误差 | [pdf:p28–p31 Sec. 10] |

| 实例 | 框架/基方法 | 级/阶 | 自由参数与关键系数 | 页码 |
|---|---|---|---|---|
| Ex. 7.1 隐-隐 | 伸缩复合首微步 ROS | 3 / (2)3 | 满时滞 3 阶；2 参 $\gamma,\beta_{2,1}$；$b=[\frac{1}{6},\frac{4}{6},\frac{1}{6}]^T$，$\hat{\beta}=\frac{M-1}{\beta_{2,1}}$，$\hat{\alpha}=\frac{\beta_{2,1}+\gamma}{\beta_{2,1}}$ | [pdf:p21 Ex. 7.1] |
| Ex. 7.2 隐-显 | 首步隐，后 $M-1$ 步快显 | 3 / (2)3 | 同 Ex. 7.1，改 $\hat{\alpha}=\frac{3(M+1)(\beta_{2,1}+\gamma)-\beta_{2,1}-M}{3M\beta_{2,1}}$ | [pdf:p21 Ex. 7.2] |
| Ex. 10.1 Rodas | SPC-MRI，基 Rodas [17] | 6 / ROS4+ROW3 | 12 系数 8 约束留 4 参 $\theta_1\text{–}\theta_4$（Eq. (10.7) 16 位式）；$\theta_3=\theta_4=0$ 去末级 | [pdf:p30–p31 Ex. 10.1] |
| Ex. 10.2 ROS34PW2 | SPC-MRI-ROW [23] | 4 / ROW3 | $\mu(t)=\mu_1 t$ 满 Eq. (10.9) 3 条件，留 1 参 $\theta$（4 维数值见 p31） | [pdf:p31 Ex. 10.2] |

### 原稿排版口径微差注记（像素核实）
- 求和项印 $b^{\{F,\lambda\}T}\otimes_F k^{\{F,\ell\}}$（上标 $\lambda$ 非 $\ell$ 且缺 $1^{\{F\}}$）[pdf:p9 Eq. (3.7a)]；末行将 ROS2 条件误引 `(2.6b)`（应 `(2.5b)`）[pdf:p10 Sec. 4.2]。
- 末段误印 `MGARK-ROS method (2.7)`（实 `(3.7)`），Def. 5.1 中 $B$ 末行在 $\{S\}$ 块而等价式印 $\delta^T_{s^F}\beta^{F,S,M}$、$\delta^T_{s^F}\beta^{F,F,M}$ [pdf:p13 Sec. 5]。
- ROS3 次式漏 $\tilde{\beta}$ 波浪号，ROW3 第 4、8 式将 $\tilde{\gamma}$ 误印 $\tilde{\beta}$，ROS4 引导语误写基方法 `order three` [pdf:p20 Sec. 7]。
- $y_{n-1}$ 与 $\alpha^{S,S}$ 间漏 `+` 且换行双 `+` [pdf:p22 Eq. (8.1b)]；右乘向量印 $1^F$（对比次页 $1^S$）[pdf:p29 Eq. (10.5)]。PDF 文本层普遍丢波浪号、横线、$\Sigma_k$ 与 $\Delta c$，复核须直看原图。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产定位 | 核心内容与直看场景 |
|---|---|---|
| [pdf:p1] | 题名/Abstract | 题名、作者、DOI 与框架总览 |
| [pdf:p2] | Sec. 1, (1.1) | 加性分裂与多速率/GARK 综述 |
| [pdf:p3] | Sec. 1–2.1 | ROS/ROW 动机、贡献与结构 |
| [pdf:p4] | Sec. 2.1, (2.1)–(2.3) | GARK-ROS/ROW、$\otimes_d$ 与表 |
| [pdf:p5] | Rem. 2.1, Thm. 2.1–2.2, (2.4)–(2.6a) | ROS 1–4 阶与 ROW 1 阶 |
| [pdf:p6] | (2.6b)–(2.7), Rem. 2.2, (3.1) | ROW 2–4 阶 13 式与内部一致 |
| [pdf:p7] | Def. 3.1, (3.2)–(3.3a), Fn. 1 | 加性 MR-GARK 与定阶边界 |
| [pdf:p8] | (3.3b), Rem. 3.1–3.3, (3.4)–(3.6) | $\gamma$ 表、$\tilde{y}$ 与分量分裂 |
| [pdf:p9] | Def. 3.2, (3.7), Sec. 4 | 分量分裂（核 (3.7a) 笔误） |
| [pdf:p10] | (4.1)–(4.4), Sec. 4.1–4.2, Fn. 2 | 时滞 3 阶、一致与 $\Sigma_k$ |
| [pdf:p11] | Rem. 4.1, (4.5)–(4.6i) | ROS 3 阶、时滞与 4 阶前 9 式 |
| [pdf:p12] | (4.6j), Sec. 4.3, (4.7), (5.1) | 4 阶末式、ROW3 8 式与测试 |
| [pdf:p13] | Sec. 5, (5.2)–(5.4), Def. 5.1 | $R(Z)$、刚性精确（核笔误） |
| [pdf:p14] | Sec. 5–6, (6.1) | 稳定矩阵 $M$ 与耦合阵 $S$ |
| [pdf:p15] | Ex. 6.1, (6.2), Sec. 6.1, (6.3) | 两级模板、$S$ 展开与 IMEX |
| [pdf:p16] | Sec. 6.2, (6.4), Ex. 6.2 | 复合首微步表与 LU 开销 |
| [pdf:p17] | Rem. 6.1–6.2, Sec. 6.3, Ex. 6.3 | 复合 $S$、首级耦合与反馈边界 |
| [pdf:p18] | Sec. 6.4, Ex. 6.4, Sec. 6.5 | 完全解耦互补表与 SPC 引入 |
| [pdf:p19] | (6.5), Sec. 7, (7.1) | SPC 表、伸缩复合与自由度 |
| [pdf:p20] | (7.2), Sec. 7 条件 | 复合首微步 3–4 阶（核 3 误） |
| [pdf:p21] | Rem. 7.1, Ex. 7.1–7.2 | 4 阶末 3 式与 (2)3 阶系数表 |
| [pdf:p22] | Sec. 8, (8.1)–(8.2) | SPC 预测-校正（核 (8.1b) 误） |
| [pdf:p23] | Sec. 8.1.3–8.2, (8.3)–(8.5) | 一般 SPC 3–4 阶与伸缩起始 |
| [pdf:p24] | Sec. 8.2, (8.6)–(8.9) | 伸缩 SPC 3 阶与秩-1 显式解 |
| [pdf:p25] | Sec. 8.2.2–8.2.3, (8.10) | 伸缩 SPC 4 阶与 $K=2$ 矩阵 |
| [pdf:p26] | Sec. 9, Def. 9.1, (9.1) | MRI-GARK 与级间快 ODE |
| [pdf:p27] | (9.2), IMEX 表, Sec. 9.1 | RK 等价表与 MRI 内部一致 |
| [pdf:p28] | Sec. 9.1–10, Rem. 9.1, (10.1) | MRI 3 阶与 SPC-MRI ODE |
| [pdf:p29] | (10.2)–(10.5), Rem. 10.1 | SPC-MRI 更新、误差估与 $\bar{\mu}$ |
| [pdf:p30] | Sec. 10.1, (10.6)–(10.7), Ex. 10.1 | SPC-MRI ROS4 与 Rodas 系数 |
| [pdf:p31] | Sec. 10.2, (10.8)–(10.9), Ex. 10.2, Sec. 11 | ROW3、ROS34PW2 与结论 |
| [pdf:p32] | OpenAccess, Ref. [1]–[21] | 开源许可与前半文献 [3,13–21] |
| [pdf:p33] | Ref. [22]–[42], Note | 后半文献 [23,25–34,39] |
