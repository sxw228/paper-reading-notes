# Inclusion of Rational Models in an Electromagnetic Transients Program: Y-Parameters, Z-Parameters, S-Parameters, Transfer Functions

**作者**：Bjørn Gustavsen, H. M. Jeewantha De Silva
**出处**：IEEE Transactions on Power Delivery, Vol. 28, No. 2, pp. 1164–1174
**年份**：2013
**DOI**：10.1109/tpwrd.2013.2247067
**Zotero key**：HKDKQIIF
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
变压器、频变网络等值（FDNE）与电缆等线性频变元件常以 Y、Z、S 或传递函数（H）有理模型表征 [pdf:p1–p2 Sec. I–II]。原文指出，等效 RLC 综合受有限精度制约，主流 EMTP 缺用户卷积接口且均无 S 接口，跨参数集转换（如 S 转 Y）易放大实测误差并劣化特定端接精度 [pdf:p1 Sec. I] [pdf:p9 Sec. XI]。本文提出基于固定步长梯形法递推卷积与诺顿（Norton）等值的统一接口，兼容极点-留数与状态空间模型 [pdf:p1 Sec. I] [pdf:p3–p6 Sec. IV–VII]。

### 方法机制
1. **表征与约束**：将 $F(s)\in\{Y,Z,S,H\}$ 写为极点-留数或状态空间式（含 $R_0=D$ 及 $sE$，S 无 $sE$），因式分解得对角 $A$ 与 0/1 选择阵 $B$；须满足对称、实数、稳定/因果与无源约束，$H$ 无对称/无源限制且可按列配私有极点 [pdf:p2–p3 Sec. III, Tables I–II]。
2. **递推与增广**：状态方程用固定步长 $\Delta t$ 梯形法并经状态代换消除当步输入依赖；非零 $E\dot{u}$ 离散后矩阵增广并入两行递推式 [pdf:p3–p4 Sec. IV]。
3. **四类接口**：Y 直构 Norton；Z 由戴维南转 Norton 消内部节点；S 由功率波 $a,b$ 与参考阻抗 $Z_0$ 消去 $a_k$ 导出 Norton，每步由 $v_{k-1}$ 反算 $a_{k-1}$ 更新 $i_{\text{his},k}$；$H$ 不入节点阵，独立递推 [pdf:p4–p5 Sec. V, Table III]。
4. **加速与集成**：利用对角 $A$ 与选择阵 $B$ 免稠密乘；复共轭极点对仅算半数项并实部乘 2 舍虚部（复极点为主模型降算近 50%），或化 2×2 实块阵；按 Dommel 法于 $t=0$ 将恒定 $G_N$ 并入全局阵 $G$，每步解 $v_k=G^{-1}i_k$ 更新历史源 [pdf:p5–p6 Sec. VI–VII, Fig. 5]。

### 精确边界条件
- **已验证范围**：Matlab 固定步长 EMTP 中的三类离线算例：2 端口 RLC（Y/Z/S/H）、345 kV FDNE（Y）、150 m 四芯 8 端口电缆（S）[pdf:p6–p9 Sec. VIII–X]。
- **显式前置条件**：线性元件且满足 Table II 约束（含无源强制，S 无 $sE$）[pdf:p1–p3]；固定步长梯形法 [pdf:p3 Sec. IV]；FDNE 端加稳态电流源维持潮流电压 [pdf:p8 Sec. IX]；$H$ 控受控源引入 1 步时延 [pdf:p5 Sec. V-D]。
- **本文未涵盖或未报告**：Z 无独立工程算例；未涉非线性、变步长与开关插值；未报告耗时、内存及加速实测数据；算例二未报告阶数 $N$、无源细节与定量误差；算例三未报告与 NLT 定量误差及实测时域波形；转写的 PSCAD-EMTDC 元件成文时处测试尾声，未报告测试结果 [pdf:p6–p9 Sec. VII–X]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **S↔Y**（$a=Z_0^{-1/2}v_i,b=Z_0^{-1/2}v_r,b=Sa$）[pdf:p2 Eqs. (7)–(10)]：$S=(I+Z_0^{1/2}YZ_0^{1/2})^{-1}(I-Z_0^{1/2}YZ_0^{1/2})$，$Y=Z_0^{-1/2}(I-S)(I+S)^{-1}Z_0^{-1/2}$。
- **有理模型**（维度见 Table I）[pdf:p2–p3 Eqs. (12)–(13)]：$F(s)=R_0+\sum_{m=1}^N R_m/(s-a_m)+sE=D+C(sI-A)^{-1}B+sE$（$D=R_0$）。
- **递推与增广** [pdf:p3–p4 Eqs. (21), (24)–(25), (31)]：$\alpha=(I-A\Delta t/2)^{-1}(I+A\Delta t/2),\lambda=\mu=(I-A\Delta t/2)^{-1}\Delta t/2$；$x_k=\alpha x_{k-1}+Bu_{k-1},y_k=\tilde{C}x_k+Gu_k$（$\tilde{C}=C(\alpha\lambda+\mu),G=D+C\lambda B$）；$E\neq 0$ 增广：$\tilde{C}\to[\tilde{C}\ I],\alpha\to\mathrm{diag}(\alpha,-I),B\to[B^T\ (-4E/\Delta t)^T]^T,G\to G+2E/\Delta t$。
- **Norton 参数**（Fig. 3）[pdf:p4–p5 Eqs. (33), (36), (41), (43)]：Y：$G_N=G,i_{\text{his},k}=-\tilde{C}x_k$；Z：$G_N=G^{-1},i_{\text{his},k}=G_N\tilde{C}x_k$；S：$G_N=Z_0^{-1/2}(I-G)(I+G)^{-1}Z_0^{-1/2},i_{\text{his},k}=2Z_0^{-1/2}(I+G)^{-1}\tilde{C}x_k,a_{k-1}=(I+G)^{-1}(Z_0^{-1/2}v_{k-1}-\tilde{C}x_{k-1})$。

### 实验配置与核心量化表
拟合用松弛稀疏 Vector Fitting（VF）[pdf:p6] [pdf:p8–p9]；算例一代码公开于 SINTEF VECTFIT 站点 [pdf:p10 Sec. XI]。

| 算例 | 频段与阶数 | 工况与步长 | 基线 | 量化结果 | 证据 |
|---|---|---|---|---|---|
| 一：5 节点 2 端口 RLC | 10 Hz–100 kHz（501 点）；Y/Z 10 阶含 $R_0,sE$；S（$Z_0=\mathrm{diag}(100,200)\Omega$）与 $H=-Y_{21}/Y_{22}$ 11 阶仅 $R_0$ | 端 1 经 5 Ω 阶跃、端 2 开路；$\Delta t=10\mu$s，5 ms | PSCAD 集总梯形法 | 端 1 电流偏差 $<10^{-13}$ A；端 2 电压偏差 $<2\times 10^{-12}$ V | [pdf:p6–p8] |
| 二：345 kV FDNE（Y） | 母线 100 扫频 1 Hz–2 kHz（20 Hz 步长）；阶数未报告；端加稳态电流源 | 母线 104 A 相接地（0.10–0.21 s）；$\Delta t=50\mu$s | 行波线（最长 200 km）+ 负荷详细模型 | 波形吻合，2 kHz 上限难复现高频分量；误差与耗时未报告 | [pdf:p7–p8] |
| 三：150 m 四芯电缆（S） | 9 kHz–50 MHz 实测 8×8 $S$（$Z_0=50\Omega$）；$N=200$ 阶 + 谱摄动无源强制 | 导体 1 阶跃、2–4 接地，受端（5–8）开路；$\Delta t=0.01\mu$s，20 μs | 同模型经 (10) 转 $Y$ 后 NLT 反演 | $V_5$–$V_8$ 与 $I_1$–$I_4$ 与 NLT 吻合；误差与耗时未报告 | [pdf:p9] |

### 原稿印式与口径并列注记
- **印式**：Eq. (15) 印 $A_m=(1/a_m)I$（Eq. (14) 为 $I/(s-a_m)$）；Table II Y/Z 无源栏印 $\lambda(Y+Y^H)<0$；Eq. (29) 印 $x'_k=x_k+(2E/\Delta t)u_k$（随后 Eq. (30) 对应减号代换）[pdf:p3–p4]；Fig. 4 图注印 “Thevenin equivalent for (26).”而 Z 戴维南式为 Eqs. (34)–(35) [pdf:p4] [pdf:p6 Fig. 4]。
- **母线口径**：Sec. IX 称 27-bus（22 线），Fig. 16 等值区标 “12bus system”（保留网 100–111），Sec. XII 称 “12-bus system”[pdf:p7–p8 Fig. 16] [pdf:p10 Sec. XII]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产 | 展示内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | Sec. I | 题名、作者、DOI、引言与 S 接口动机 | 核元信息与立意 |
| [pdf:p2] | Sec. II–III-A, Figs. 1–2, Eqs. (1)–(14) | 端口/行波图；Y/Z/S/H、S↔Y、有理式 | 查方向与 S↔Y 式 |
| [pdf:p3] | Sec. III–IV-A, Tables I–II, Eqs. (15)–(25) | 维度/约束表、私有极点、正则梯形法 | 查约束、系数与印式 |
| [pdf:p4] | Sec. IV-B–V-C, Fig. 3, Eqs. (26)–(42) | 非正则增广、Norton 图、Y/Z/S 接口 | 查 S Norton 与 Eq. (29) |
| [pdf:p5] | Sec. V-C–VII, Table III, Eqs. (43)–(49) | S 更新表、H 接口、复共轭/实块降算 | 复现 S 时序与降算 |
| [pdf:p6] | Sec. VII–VIII-C, Figs. 4–7, Eq. (50) | 戴维南图、EMTP 框图、RLC 电路、Y 拟合 | 查 RLC 参数与流程图 |
| [pdf:p7] | Sec. VIII-C–IX, Figs. 8–13 | Z/S/H 拟合、激励图、端 1 电流与误差 | 核 $<10^{-13}$ A 误差 |
| [pdf:p8] | Sec. VIII-C–IX, Figs. 14–19 | 端 2 电压与误差；电网拓扑、Y 拟合与故障波 | 核 12-bus 与 2 kHz 截断 |
| [pdf:p9] | Sec. X–XI, Figs. 20–24 | 电缆 S 拟合、接线、仿真 vs NLT、跨集讨论 | 核 50 MHz 拟合与 NLT |
| [pdf:p10] | Sec. XI–XII, Refs. [1]–[29] | 代码链接、五条结论、致谢、29 篇文献 | 查代码入口与原引 |
| [pdf:p11] | Author Biographies | 两作者履历后半部 | 仅履历核对 |
