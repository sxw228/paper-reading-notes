# Data-driven model discovery and model selection for noisy biological systems

**作者**：Xiaojun Wu, MeiLu McDermott, Adam L. MacLean
**出处**：PLOS Computational Biology, Vol. 21, No. 1, e1012762
**年份**：2025
**DOI**：10.1371/journal.pcbi.1012762
**Zotero key**：C5Q8DJWV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：29 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：生物时序常含高测量噪声、采样稀疏且未达稳态；标准 SINDy 依赖有限差分导数，高噪下易失效且难融先验 [pdf:p1–p3]。本文针对部分已知的混合动力系统，提出神经网络去噪插值与稀疏回归结合的两步发现及无偏选择框架 [pdf:p1]。
- **方法机制**：① 将 ODE 拆为已知项 g(x) 与未知网络 NN(x)（无先验时 g=0），训练轨线按窗长 w、步幅 1 滑窗并打乱为批大小 b [pdf:p3–p5]；② **阶段一**：用 torchode（Dopri5）从批首点积分，PyTorch 与 Adam 按批 MSE 训 10 epochs，在 (w,b,lr) 网格取验证集全时段 MSE 最低者 [pdf:p4–p6]；③ **阶段二**：用最优混合模型以更细步长 Δt 插值生成 X̂，经 PySINDy 多样本 STLSQ 求解 NN(X̂)=Θ(X̂)Ξ 并重构方程，在 (Δt,基库,α) 网格取验证集 AICc 最低者 [pdf:p4–p6]。
- **精确边界**：**已验证范围**：① Lotka-Volterra（LV，0.1%–20% 加与乘性噪声及备选组，对比 Base、Base-known、Weak、Pure NN、Hybrid）[pdf:p8–p14]；② Repressilator（对称 3 阶与非对称 2 阶阻尼，0.1%–20% 噪声）[pdf:p14–p20]；③ scRNA-seq A549+TGF-β 上皮-间充质转化（EMT，GSE147405）三状态拟时序及 11 组外部样本外推 [pdf:p6–p7] [pdf:p20–p22]。**显式前置条件**：仅限零均值独立高斯外在噪声，未处理时间相关、非对称或有色噪声及内在随机反应 [pdf:p2] [pdf:p4–p5] [pdf:p23]；稀疏回归须预设基库与固定 λ [pdf:p9] [pdf:p16]；EMT 依赖扩散拟时序（DPT）12 分箱与截断高斯增强，原文指真实时间轴分辨率不足 [pdf:p6–p7] [pdf:p20]；LV 跨法对比超参数量不等，可能偏向 NN 类方法 [pdf:p13]。**未涵盖或未报告**：未涉及随机微分方程或马尔可夫过程推断；未报告硬件与耗时（仅述网格开销随超参指数增长）[pdf:p23]；NN 激活函数、EMT 隐层尺寸及外部附件（S1–S16 Table、S1–S5 Fig）正文未单列 [pdf:p9] [pdf:p16] [pdf:p24–p26]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：混合系统与 STLSQ 为 x'=g(x)+NN(x)，Ξ̂=argmin ||NN(X̂)-Θ(X̂)Ξ||₂²+α||Ξ||₂²，f(x)=g(x)+Θ(x)Ξ̂ [pdf:p3–p5]；合成噪声（原文第二参未带平方）为加性 N(X_jk^true, ε·mean(X_·k^true)) 与乘性 N(X_jk^true, ε·X_jk^true) [pdf:p4–p5]；AICc=n·ln(RSS/n)+2k+2(k+1)(k+2)/(n-k-2)，RSS=Σ||X^(i)-X_pred^(i)||₂² [pdf:p6 Eq 3]。
- **三系统与 EMT 方程**：LV 为 x1'=αx1-βx1x2、x2'=γx1x2-δx2（先验 g=(αx1,-δx2)）[pdf:p8–p9]；Repressilator 为 x1'=β/(1+x3ⁿ)-γx1 轮换（先验 g_i=-x_i）[pdf:p15–p16]；EMT 先验 g_i=-x_i（Eq 9），最优 hill_3_poly_1 模型（Fig 7D）为 x1'=-0.739x1-0.527/(1+x1³)-0.780x2-0.770/(1+x2³)+0.525x3+1.550/(1+x3³)，x2'=2.796x1+4.764/(1+x1³)-0.160x2-0.766/(1+x2³)-1.897x3-4.394/(1+x3³)，x3'=-3.167x1-3.424/(1+x1³)+2.286/(1+x2³)-0.033x3+2.541/(1+x3³)（先验 -x3 被 +0.967x3 抵消）[pdf:p20–p22]。
- **实验配置**：工具链为 SciPy LSODA、PyTorch、torchode（Dopri5）、Adam、PySINDy 及 scanpy、ComBat、Leiden(0.4)、DPT（5 根中位数、12 分箱），代码在 GitHub（maclean-lab 的 model-discovery）[pdf:p1] [pdf:p4–p7]。三例均 200 训、50 验、50 测轨线，通用网格 w∈{5,10}、b∈{5,10,20}、lr∈{0.001,0.01,0.1}、α∈{0.05,0.1,0.5,1,5,10}：① LV：{1.3,0.9,0.8,1.8}，x0=[0.4425,4.6281]，训 [0,4] 测 [0,20]（Δt=0.1），单隐层 8 单元，Δt_SR∈{0.05,0.1}，库 poly_max_2 与 poly_2_3，λ=0.1 [pdf:p9–p10 Table 1]；② Repressilator：β=10、γ=k=1、n=3，x0=[1,1,1.2]，训 [0,10] 测 [0,30]（Δt=0.2），双隐层各 8 单元，Δt_SR∈{0.1,0.2}，库 hill_1、hill_2、hill_3、hill_max_3，λ=1.0，非对称组 n=2、β=(7,6,8) [pdf:p16–p17 Table 4] [pdf:p20]；③ EMT：拟时序训 [1,9] 测 [1,13]（Δt=1），混合基库（S13 Table），另测 11 组外部样本 [pdf:p20] [pdf:p22] [pdf:p25]。
- **核心量化表（LV 五法正确拓扑最低 AICc；A=加性，M=乘性，Base-k=Base-known，n/a=未恢复）**[pdf:p13 Table 3]：

| 噪声 | Base | Base-k | Weak | PureNN | Hybrid |
|---|---:|---:|---:|---:|---:|
| A 0.1% | -309 | -309 | n/a | **-433** | -369 |
| A 0.5% | -299 | -297 | n/a | n/a | **-365** |
| A 1% | -283 | -280 | n/a | -300 | **-368** |
| A 5% | -178 | -175 | -195 | -39 | **-216** |
| A 10% | -105 | -104 | -113 | **-147** | -146 |
| A 20% | **-26** | -28 | n/a | n/a | n/a |
| M 0.1% | -298 | -296 | n/a | -332 | **-372** |
| M 0.5% | -254 | -249 | n/a | -318 | **-393** |
| M 1% | -215 | -209 | **-334** | -81 | -208 |
| M 5% | n/a | n/a | -179 | n/a | **-137** |
| M 10% | n/a | n/a | n/a | n/a | **-59** |
| M 20% | n/a | n/a | n/a | n/a | n/a |

- **跨算例结果**：LV 中 Hybrid 10/12 组恢复正确拓扑，A 与 M ≤5% 最低 AICc 全正确（β∈[0.836,0.935]、γ∈[0.761,0.846]），10% 含正确振荡候选（Fig 3G–H），备选组最低 AICc 正确达 10% [pdf:p10–p13]；Repressilator 中 Base 无噪（λ=0.5）即入伪 1 与 2 阶项，Hybrid 最低 AICc 全正确达 A 1%、M 5%（β∈[9.464,10.560]），A 5% 与 10%、M 10% 在 Top 10 含正确振荡模型（Fig 6G–H），20% 现正确抑制环（Eq 8），非对称组 ≤1% 正确 [pdf:p15–p20]；EMT 中 Base 失效，Pure NN 的 AICc 略优但在 t∈[5,7] 现过拟合凹陷，Hybrid 有效衰减率 x1∈[0.5,0.9]、x2∈[0.2,0.7]、x3≈0，样本外 4/11 组 MSE<0.04 [pdf:p20–p22]。
- **原稿微差注记**：① Table 3 加粗照录原表，正文称 Hybrid 7/12 占优，但 M 5% 行 Weak -179 低于加粗 Hybrid -137，A 20% 行 Base-k -28 低于加粗 Base -26 [pdf:p13 Table 3]；② LV 备选参数 p11 写 {1.3,0.9,0.8,1.8}（x0=[2.5,0.7]），p24 S1 Fig 写 {2.1,1.2,0.7,1.1} [pdf:p11] [pdf:p24]；③ 判据 p10 不要求参数高精度，p17 印作 We did require...although...，且引 (S6–S10 Tables) 而 p25 中 Repressilator Top 10 为 S8–S12 Table [pdf:p10] [pdf:p17] [pdf:p25]；④ p18 Table 5 M 20% 行 x1' 印作 -1.887/(1+x2²)+9.666/(1+x2²)-x1（两分母均 1+x2²）[pdf:p18 Table 5]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容摘要 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页 | 题名、作者、出处、代码、摘要 | 核出处入口 |
| [pdf:p2] | 正文 | 随机与 ODE 边界、SINDy 综述 | 查方法定位 |
| [pdf:p3] | Eq 1 | 符号约定与混合系统定义 | 核 Eq 1 |
| [pdf:p4] | Fig 1 | A–D 流程、STLSQ、加性噪声 | 核框图公式 |
| [pdf:p5] | Eq 2 | 乘性噪声、Dopri5 与 STLSQ | 核积分回归 |
| [pdf:p6] | Eq 3 | 两步选择、AICc 与 scanpy | 核 AICc |
| [pdf:p7] | 正文 | DPT 12 分箱与截断高斯增强 | 查增强约束 |
| [pdf:p8] | Fig 2, Eq 4 | LV 拓扑、波形与超参对照 | 核超参对照 |
| [pdf:p9] | Table 1, Eq 5 | LV 网格表与单隐层结构 | 复现网格 |
| [pdf:p10] | 正文 | LV 数据划分与噪声分析 | 核样本外推 |
| [pdf:p11] | Table 2 | LV 12 组 ODE（绿标已知） | 查 LV 系数 |
| [pdf:p12] | Fig 3 | A–H LV 方程与 [0,20] 外推 | 读 3G–H |
| [pdf:p13] | Table 3 | LV 五法 12 组 AICc 对比 | 核跨法微差 |
| [pdf:p14] | Fig 4 | A–D 四法 1% 下导数对比 | 比导数误差 |
| [pdf:p15] | Fig 5, Eq 6 | Repressilator 与 Base 失败 | 查失败方程 |
| [pdf:p16] | Eq 7 | 参数、λ 困境与双隐层结构 | 核阈值机理 |
| [pdf:p17] | Table 4, Eq 8 | Repressilator 网格与 Eq 8 | 复现网格 |
| [pdf:p18] | Table 5 | Repressilator 12 组 ODE | 核末行印刷 |
| [pdf:p19] | Fig 6 | A–H Repressilator 与外推 | 读 6G–H |
| [pdf:p20] | Eq 9 | 非对称组与 EMT 设置 | 查 EMT 设 |
| [pdf:p21] | Fig 7 | A–E EMT 拟合与 7D 方程 | 读 7D 方程 |
| [pdf:p22] | 正文 | EMT 解释、4/11 外推与讨论 | 查外推 MSE |
| [pdf:p23] | 正文 | 去噪、AICc、开销与局限 | 查局限扩展 |
| [pdf:p24] | S1–S5 Fig | 结语、S1–S5 图注与 S1 表 | 核 S1 参数 |
| [pdf:p25] | S2–S13 Tab | 附表目录与 S13 EMT 基库 | 查附表基库 |
| [pdf:p26] | 附表文献 | S14–S16、贡献与 Ref 1–10 | 查分工引文 |
| [pdf:p27] | 文献 | Ref 11–33（Weak、UDE 等） | 溯基线文献 |
| [pdf:p28] | 文献 | Ref 34–56（AICc、EMT） | 溯 EMT 源 |
| [pdf:p29] | 文献 | Ref 57–69（SR3、噪声等） | 溯扩展文献 |
