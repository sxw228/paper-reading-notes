# Kron Reduction of Graphs With Applications to Electrical Networks

**作者**：Florian Dörfler, Francesco Bullo
**出处**：IEEE Transactions on Circuits and Systems—I: Regular Papers, Vol. 60, No. 1, pp. 150–163
**年份**：2013
**DOI**：10.1109/tcsi.2012.2215780
**Zotero key**：QHCBGXCQ
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本文从代数图论视角系统分析带自环无向加权图的 Kron 约简（对带自环拉普拉斯矩阵 $Q$ 关于内部节点做 Schur 补得 $Q_{\text{red}}$）的代数、拓扑、谱、有效电阻及摄动灵敏度特性 [pdf:p1 Sec. I]。作者构建统一框架，覆盖电路等值、LSI 芯片约简、电阻抗成像（EIT）、电力潮流灵敏度、智能电网直流监控、暂态稳定评估及马尔可夫链随机补约简，并将约简网络性质映射回原物理网络 [pdf:p1–p2 Sec. I] [pdf:p4–p6 Sec. II-B–G]。

### 方法机制
1. **统一建模与闭包**：$n$ 节点连通无向加权图的带自环拉普拉斯为 $Q=L+\text{diag}(\{A_{ii}\})$，非对角元 $A_{ij}\ge 0$ 为支路电导，对角自环 $A_{ii}\ge 0$ 为并联电导 [pdf:p1–p3]。对边界节点 $\alpha\subsetneq\mathcal{I}_n$（$|\alpha|\ge 2$）与内部节点 $\mathcal{I}_n\setminus\alpha$ 消元得 $Q_{\text{red}}=Q/Q(\alpha,\alpha)$ 与伴随阵 $Q_{\text{ac}}=-Q[\alpha,\alpha)Q(\alpha,\alpha)^{-1}$ [pdf:p1 Eq. (1)–(2)] [pdf:p3 Eq. (4)]。Lemma II.1 证 $Q_{\text{red}}$ 良定且对带自环、严格带自环及无自环拉普拉斯封闭 [pdf:p3–p4]。
2. **增广无环图与迭代约简**：引入接地节点 $n+1$ 将严格带自环 $Q$ 嵌入 $(n+1)\times(n+1)$ 无自环增广阵 $\widehat{Q}$，证增广与约简可交换（Lemma III.1）[pdf:p6–p7 Eq. (13)–(14)]；定义逐节点消元序列 $\{Q^\ell\}$，由商公式证单步与迭代约简等价且自环单调非减（Def. III.2、Lemma III.3）[pdf:p7–p8 Eq. (15)–(17)]。
3. **五大理论模块**：
   - **拓扑（Thm. III.4）**：约简后两边界节点连边当且仅当原图存在纯内部路径；边界带自环当且仅当原带自环或经纯内部路径连至带自环内部节点；连通内部子图消元使其相邻边界成团，含自环时全相邻边界带自环 [pdf:p8–p9]。
   - **谱（Thm. III.5）**：$Q_{\text{red}}$ 与 $Q$ 特征值交错，无自环时 $\lambda_2(L_{\text{red}})\ge\lambda_2(L)>0$；严格带自环时由 Weyl 不等式得自环上下界，揭示自环削弱约简代数连通度 [pdf:p9]。
   - **代数与自环（Thm. III.6）**：$Q_{\text{red}}$ 不可约当且仅当 $Q$ 不可约，边权与自环非减；借 Sherman-Morrison 分解证连通内部子图中单个正自环会削弱全部边界互耦并增大全部边界自环 [pdf:p9–p10]。
   - **有效电阻与均匀等价（Thm. III.8、Lem. III.10、Thm. III.11）**：边界有效电阻 $R_{ij}$ 在约简与增广下不变且自环不增大 $R_{ij}$ [pdf:p10–p11]；给出由 $R$ 直接恢复 $Q^\dagger,\widehat{Q}^\dagger,Q^{-1}$ 及其约简版的非迭代闭式 [pdf:p11]；证理想均匀网络中边界有效电阻均匀与约简边权/自环均匀等价 [pdf:p12]。
   - **摄动灵敏度（Thm. III.14）**：边界摄动线性叠加；内部支路对称秩一摄动导出 $Q_{\text{red}}$ 秩一更新及全网 $R_{k\ell}$ 变化闭式 [pdf:p12–p13 Eq. (37)–(39)]。
4. **跨领域映射**：建立 $L_{\text{red}}$ 与马尔可夫链随机补 $P_{\text{stc}}$ 恒等式（Lem. II.2）[pdf:p4]；阐释 LSI 选留内部节点降填充元、EIT 反演、无损潮流灵敏度、PMU 割集角及摇摆方程同步条件原网映射 [pdf:p4–p6 Sec. II-C–G]。

### 精确边界条件
- **已验证范围**：定理针对实值、对称、非负权、不可约无向带/无自环图（$2\le|\alpha|<n$）严格证明 [pdf:p2–p3 Preliminaries] [pdf:p6 Sec. III]；电力应用涵盖无损纯虚导纳网与线性直流潮流 [pdf:p5–p6]。
- **显式前置条件**：$Q$ 为对称不可约 $M$-矩阵 [pdf:p3]；暂态稳定映射假设无损网、恒电流+并联导纳负荷、一致阻尼 $D_i=D$、$|V_i|\ge V>0$，判据 (12) 另要求发电机间及对地有效电阻均匀 [pdf:p6]；不含伪逆的 $R$–$Q_{\text{red}}$ 显式关系仅限均匀电阻网（区间矩阵求逆定界为 NP-hard）[pdf:p11–p12]；内部摄动要求 $\tilde{Q}=Q+W$ 保持不可约带自环拉普拉斯 [pdf:p12–p13]。
- **本文未涵盖或未报告**：未推广至有向图或一般复数权重（公式繁杂、有效电阻物理意义丧失、非实谱难比较）[pdf:p13 Sec. IV]；未分析中心性、聚类系数与图论距离 [pdf:p13]；未给出割集角 $\theta_{\text{cut}}$ 完整灵敏度推导 [pdf:p5–p6]；未报告求解耗时、数值误差或实验台实测。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
| 出处 | 关键公式 | 含义与变量 |
|---|---|---|
| [pdf:p1 Eq. (1)–(2)] [pdf:p3 Eq. (4)] | $I_\alpha+Q_{\text{ac}}I_\beta=Q_{\text{red}}V_\alpha$，$Q_{\text{red}}=Q[\alpha,\alpha]-Q[\alpha,\alpha)Q(\alpha,\alpha)^{-1}Q(\alpha,\alpha]$ | $Q_{\text{ac}}=-Q[\alpha,\alpha)Q(\alpha,\alpha)^{-1}$ 映射内部电流至边界 |
| [pdf:p3 Eq. (3)] | $R_{ij}=(e_i-e_j)^T Q^\dagger (e_i-e_j)=Q^\dagger_{ii}+Q^\dagger_{jj}-2Q^\dagger_{ij}$ | 有效电阻；$Q^\dagger$ 为 Moore-Penrose 伪逆 |
| [pdf:p4 Eq. (6)–(7)] | $P_{\text{stc}}=D[\alpha,\alpha]^{-1}A_{\text{stc}}$，$L_{\text{red}}=D[\alpha,\alpha](I_\alpha-P_{\text{stc}})$ | 无自环约简与马尔可夫链随机补等价 |
| [pdf:p7 Eq. (15)–(16)] | $Q^\ell_{ij}=Q^{\ell-1}_{ij}-Q^{\ell-1}_{ik_\ell}Q^{\ell-1}_{jk_\ell}/Q^{\ell-1}_{k_\ell k_\ell}$ | 逐节点消元 $k_\ell=n+1-\ell$；增广阵 $\widehat{Q}$ 见 Eq. (13) |
| [pdf:p9 Eq. (18)–(20)] | $\lambda_r(Q)\le\lambda_r(Q_{\text{red}})\le\lambda_r(Q[\alpha,\alpha])\le\lambda_{r+n-|\alpha|}(Q)$ | 谱交错；无自环 $\lambda_2(L)\le\lambda_2(L_{\text{red}})$；自环界 Eq. (19)–(20) |
| [pdf:p9 Eq. (23)] | $Q_{\text{red}}=L/L(\alpha,\alpha)+\text{diag}(\Delta_\alpha)+S$，$A_{\text{red}}[i,i]=\Delta_i+\sum_j Q_{\text{ac}}[i,j]\Delta_{|\alpha|+j}$ | $\Delta_i=A_{ii}$；非负对称阵 $S$ 削弱互耦、增大自环 |
| [pdf:p10–p11 Eq. (27), (36)] | $R_{ij}=(e_i-e_j)^T Q_{\text{red}}^\dagger(e_i-e_j)$；$Q_{ij}^{-1}=\frac{1}{2}(R_{i,n+1}+R_{j,n+1}-R_{ij})$ | 约简与增广保 $R_{ij}$ 不变；伪逆反演见 Eq. (34)–(35) |
| [pdf:p12 Thm. III.11] | 无自环 $r=2/(|\alpha|a)$；带自环 $r=2/(|\alpha|a+b)$，$g=(a+b)/(b(a|\alpha|+b))$ | 均匀电阻 $r,g$ 与均匀约简权 $a,b$ 换算 |
| [pdf:p13 Eq. (38)–(39)] | $\tilde{Q}_{\text{red}}=Q_{\text{red}}+\frac{Q_{\text{ac}}(e_i-e_j)\Delta(e_i-e_j)^T Q_{\text{ac}}^T}{1+\Delta R_{\text{int}}[i,j]}$；$\tilde{R}_{k\ell}=R_{k\ell}-\frac{\Delta\|(e_k-e_\ell)^T Q^\dagger(e_{i+|\alpha|}-e_{j+|\alpha|})\|_2^2}{1+\Delta R_{i+|\alpha|,j+|\alpha|}}$ | 内部边秩一摄动；$\Delta>0\Rightarrow\tilde{R}_{k\ell}\le R_{k\ell}$ |

### 算例配置与核心量化表
本文为纯理论论文，无实验台实测或基准仿真评测，仅以小型算例阐释定理 [pdf:p3 Fig. 1] [pdf:p5–p9 Sec. II–III]：

| 算例对象 | 配置 | 原文量化值 / 结论 | 出处 |
|---|---|---|---|
| 12 节点电路（Fig. 1） | 4 边界、8 内部，初始电导均 1 | 无自环 $\lambda_2:0.39\to 0.69$；单位自环 $\lambda_2:0.39\to 0.29$；约简支路 0.05/0.06/0.08/0.11/0.15/0.21，自环 0.39/0.98/1.73/1.92 | [pdf:p3 Fig. 1] [pdf:p9 Sec. III-B] |
| LSI 芯片（引自 [7]） | 59 端口对称顶层网（Fig. 2） | 全消内部：$59^2$ 维满阵，3481 非零元；留 5 内部节点：$64^2$ 维，1506 非零元 | [pdf:p5] |
| 10 节点图（Fig. 7） | 3 边界、7 内部，初始权均 1 | 7 步消元成完全图且带自环，$\lambda_2(L)=0.30\le\lambda_2(L_{\text{red}})=0.45$ | [pdf:p7–p8] |
| 暂态稳定映射 | $D_i=D$，$|V_i|\ge V>0$ | 谱判据 $\lambda_2(L)>(\sum_{i<j}(P_i-P_j)^2)^{1/2}/V^2+\max_\alpha A_{\text{red}}[i,i]$；电阻判据 $1/R>\max(P_i-P_j)/(2V^2)+\max_\alpha A_{\text{red}}[i,i]$ | [pdf:p6 Eq. (11)–(12)] |

- **原稿笔误注记**：(1) [pdf:p4 Eq. (5)] 右下块印作 $\mathbf{0}_{|\alpha|}$（应 $\mathbf{0}_{n-|\alpha|}$）；(2) [pdf:p6 Sec. II-G] 右栏将左栏度条件 (9) 与谱条件 (10) 编号互换；(3) [pdf:p7 Eq. (14)] 右下求和上限印作 $n$（应 $i\in\alpha$），右栏误称 Thm. III.4 在 Sec. III-A3（实为 III-B）；(4) [pdf:p8 Lem. III.3] 交换图倒数第二项印作 $Q^{n-|\alpha|+1}$（应 $n-|\alpha|-1$）；(5) [pdf:p12] Thm. III.11 带自环条款标号 1)、2) 但正文引作 3)、4)，Lem. III.13 后误将 Thm. III.11 证明印作 Thm. III.14，分块阵中 $\mathbf{1}_n$ 实为 $\mathbf{1}_{n\times n}$。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Sec. I，Eq. (1)–(2) | 元数据、电路分块电流平衡与 Schur 补定义 | 核对元数据与基础约简式 |
| [pdf:p2] | Sec. I 续、Preliminaries | 综述、贡献、子矩阵记号与 $Q$ 定义 | 查子矩阵括号分块记号 |
| [pdf:p3] | Sec. II-A、Eq. (3)–(4)、Fig. 1、Lem. II.1 | 有效电阻、12 节点约简图、存在与闭包引理 | 直看 Fig. 1 电导值与证明 |
| [pdf:p4] | Eq. (5)、Sec. II-B（Lem. II.2, Eq. 6–7） | 无自环闭包、马尔可夫链随机补、LSI 背景 | 核对随机补与 Eq. (5) 笔误 |
| [pdf:p5] | Fig. 2–3、Sec. II-D–F | LSI 59/64 维稀疏图、EIT、潮流与割集角 | 直看 Fig. 2 稀疏对比 |
| [pdf:p6] | Fig. 4–5、Sec. II-G（Eq. 8–12） | New England 电网、PMU 等值、同步判据映射 | 核对 Eq. (8)–(12) 及笔误 |
| [pdf:p7] | Sec. III-A、Fig. 6–7、Eq. (13)–(16)、Lem. III.1 | 增广图交换图、10 节点 7 步演化、逐节点消元 | 直看 Fig. 7 拓扑演化 |
| [pdf:p8] | Lem. III.3、Eq. (17)、Sec. III-B、Thm. III.4 | 迭代商性质、拓扑演化定理与 Fig. 7 谱值 | 核对变团条件与交换图笔误 |
| [pdf:p9] | Thm. III.5–6（Eq. 18–23）、Lem. III.7 | 谱交错与自环界、Fig. 1 谱值、自环分解 | 核对谱界与自环分解式 |
| [pdf:p10] | Eq. (26)、Sec. III-C、Thm. III.8、Fig. 8、Lem. III.9 | 有效电阻不变性与交换图、Fig. 8 对比、正则化 | 直看 Fig. 8 电阻单调性 |
| [pdf:p11] | Thm. III.8 证明、Lem. III.10（Eq. 34–36） | 有效电阻不变性证明、由 $R$ 反演 $Q^\dagger,\widehat{Q}^\dagger,Q^{-1}$ | 查有效电阻反演阻抗闭式 |
| [pdf:p12] | Thm. III.11、Rem. III.12、Lem. III.13、Eq. (37) | 均匀电阻等价、均匀完全图伪逆、边界摄动 | 核对均匀换算与引用笔误 |
| [pdf:p13] | Thm. III.14（Eq. 38–39）、Sec. IV、Ref. [1]–[18] | 内部边秩一摄动灵敏度、有向/复权局限 | 核对摄动公式与局限边界 |
| [pdf:p14] | References [19]–[48]、作者简介 | 完整参考文献续表与作者履历 | 追溯引文出处 |
