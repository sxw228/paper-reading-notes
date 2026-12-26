# Physics Informed Deep Learning (Part I): Data-driven Solutions of Nonlinear Partial Differential Equations

**作者**：Maziar Raissi, Paris Perdikaris, and George Em Karniadakis
**出处**：arXiv 预印本（arXiv:1711.10561v1，Preprint submitted to Journal Name；Zotero 题录绑定其后续合并版 J. Comput. Phys. 2019 DOI）
**年份**：2017
**DOI**：10.1016/j.jcp.2018.10.045
**Zotero key**：IUNFWK5C
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：22 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **版本与范围**：本附件源 PDF 为 2017-11 两部曲预印本 Part I（22 页），仅涵盖固定参数非线性 PDE 的**数据驱动正问题求解**，不含 Part II 逆问题（无 Navier-Stokes、KdV）[pdf:p1]、[pdf:p3–p4]、[pdf:p20]。
- **核心痛点**：物理系统采样昂贵，小数据下常规深度网络缺鲁棒性与收敛保证；既有物理引导高斯过程（GP）[5–10] 须作时间局部线性化（限离散时间、强非线性受限），且贝叶斯先验限制表征并引发脆弱性 [pdf:p2–p3]。
- **两类 PINN 机制**：以深度网络近似潜解 u(t,x)，借自动微分（AD）对输入求导构造共享参数的物理残差网络，免网格离散与线性化 [pdf:p3–p5]、[pdf:p7]：
  1. **连续时间模型（Sec. 2）**：定义残差 f := u_t + N[u]，最小化初边值 MSE 与 LHS 内点残差 MSE_f；复数解用实/虚部双输出并加周期值与导数项 MSE_b [pdf:p4–p6]、[pdf:p10–p11]。N_f=0 退化为纯数据网络 [pdf:p8 Footnote 1]；高维下 N_f 指数增长构成瓶颈 [pdf:p11–p12]。
  2. **离散时间模型（Sec. 3）**：施用 q 级隐式 Runge-Kutta（RK），以 x 为输入的多输出网络同步预测 q 个中间级与末解 [u^{n+c_1},...,u^{n+c_q},u^{n+1}]，经 AD 反推 q+1 个初时刻投影并与 t^n 数据及全级边界构成 SSE = SSE_n + SSE_b [pdf:p12–p14]、[pdf:p17–p18]。仅末层参数随 q 线性增长，故可用至 q=500 的 A 稳定隐式 RK（理论误差 O(Δt^{2q})），免内点配置并支持大步长单步预测 [pdf:p14 Footnote 2]、[pdf:p16]。
- **边界与未报告项**：仅测 3 个 1+1D 无噪声正问题；Sec. 3 实验全为单步预测（未做多步递推）[pdf:p5–p19]。作者明示：非凸优化无全局收敛保证 [pdf:p6]；不替代经典数值求解器 [pdf:p20]；尚无不确定性量化（UQ）[pdf:p20]。原文未报告：L-BFGS 迭代/容差、初始化、多种子方差、离散两例激活函数、q=500 系数表精度，及除连续 Burgers（Titan X ~60 s）外的训练耗时、显存与经典求解器速度对比 [pdf:p6–p19]。

## 2. 关键公式、实验配置与核心量化表

- **公式与实现**：一般 PDE 为 u_t + N[u] = 0（x∈Ω⊂R^D, t∈[0,T]），f := u_t + N[u] [pdf:p4 Eq. (1)–(2)]；连续损失为 MSE = MSE_u + MSE_f（Burgers）[pdf:p5–p6 Eq. (4)] 或 MSE_0 + MSE_b + MSE_f（Schrödinger，MSE_b 约束周期 h 与 h_x）[pdf:p10 Eq. (6)]。离散 q 级 RK 投影为 u_i^n := u^{n+c_i} + Δt∑_{j=1}^q a_{ij}N[u^{n+c_j}]、u_{q+1}^n := u^{n+1} + Δt∑_{j=1}^q b_jN[u^{n+c_j}]，强加 u^n = u_j^n，SSE = SSE_n + SSE_b 覆盖全 q+1 级 [pdf:p12–p14 Eq. (7)–(12)]、[pdf:p17–p18 Eq. (14)]。全算例用 TensorFlow（`tf.gradients`）+ 全批量 L-BFGS，开源于 GitHub `maziarraissi/PINNs` [pdf:p4–p6]、[pdf:p20]；Burgers 对照解析解 [14]（较 GP [9] 低约两数量级，未列 [9] 数值），另两例由 Chebfun 谱+RK4 生成真值 [pdf:p7]、[pdf:p11]、[pdf:p18]。

### 四组主算例配置与结果

| 算例（模型） | PDE 与初边值 | 真值与采样 | 网络 / 激活 | 相对 L2 误差与耗时 | 证据 |
|---|---|---|---|---|---|
| 1D Burgers（连续） | u_t+uu_x-(0.01/π)u_{xx}=0，x∈[-1,1],t∈[0,1]；u(0,x)=-sin(πx)，零 Dirichlet | 解析解；N_u=100,N_f=10k（LHS） | 9层×20（3,021参）/ tanh | **6.7e-4**；Titan X ~60 s；解像 t≈0.4 激波 | [pdf:p5–p8] |
| 1D Schrödinger（连续） | ih_t+0.5h_{xx}+\|h\|²h=0，x∈[-5,5],t∈[0,π/2]；h(0,x)=2sech(x)，周期 | Chebfun 256模态+RK4（Δt=π/2·1e-6）；N_0=50,N_b=50（图2标150点）,N_f=20k | 5层×100（双输出）/ tanh | **1.97e-3**；耗时未报告 | [pdf:p10–p12] |
| 1D Burgers（离散 RK） | 同上 Burgers；t=0.1→0.9 单步（Δt=0.8） | 解析解；N_n=250，q=500（0.8^{1000}≈1e-97） | 4隐藏层×50（501输出）/ 未报告 | **8.2e-4**；单步跨激波；耗时未报告 | [pdf:p13–p15] |
| 1D Allen-Cahn（离散 RK） | u_t-0.0001u_{xx}+5u³-5u=0，x∈[-1,1],t∈[0,1]；u(0,x)=x²cos(πx)，周期 | Chebfun 512模态+RK4（Δt=1e-5）；t=0.1 处 N_n=200，Δt=0.8,q=100 | 4隐藏层×200（101输出）/ 未报告 | **6.99e-3**；解像双陡峭内层；耗时未报告 | [pdf:p17–p19] |

### Burgers 敏感性扫描关键值（Table 1–4，相对 L2 误差）

- **Table 1（连续，9×20，N_u×N_f）**[pdf:p9 Table 1]：最差 (20,7k)=**1.2e+0**，最优 (200,10k)=**4.9e-4**；N_u=100 随 N_f=2k–10k 为 6.6e-2/2.7e-1/7.2e-3/6.8e-4/2.2e-3/6.7e-4。
- **Table 2（连续，N_u=100,N_f=10k，层×宽 10/20/40）**[pdf:p9 Table 2]：2层 7.4e-2/5.3e-2/1.0e-1；4层 3.0e-3/9.4e-4/6.4e-4；6层 9.6e-3/1.3e-3/6.1e-4；8层 2.5e-3/9.6e-4/5.6e-4。
- **Table 3（离散，q=500,Δt=0.8，层×宽 10/25/50）**[pdf:p16 Table 3]：1层 4.1e-2/4.1e-2/1.5e-1；2层 2.7e-3/5.0e-3/2.4e-3；3层 3.6e-3/1.9e-3/9.5e-4。
- **Table 4（离散，4×50，q×Δt）**[pdf:p17 Table 4]：Δt=0.2/0.4/0.6/0.8 下，q=1（梯形）3.5e-2/1.1e-1/2.3e-1/3.8e-1；q=2（4阶GL）5.4e-3/5.1e-2/9.3e-2/2.2e-1；q≥32 稳于 3.8e-4–1.2e-3（q=32: 7.4e-4/5.2e-4/4.2e-4/7.0e-4；q=500: 4.1e-4/3.8e-4/4.2e-4/8.2e-4），(16,0.4)=7.6e-2、(100,0.6)=1.8e-2 跳变。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 核心内容 | 直看原页场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract | Part I 原题、作者、arXiv:1711.10561v1 | 核实实为 2017 Part I 预印本 |
| [pdf:p2–p3] | Sec. 1–1.1 | 小数据动机、GP [5–10] 局限与 PINN 框架 | 查 GP 局限与正/逆问题原话 |
| [pdf:p4–p5] | Eq. (1)–(4), Code | 一般方程、连续残差、Burgers 与 TF 代码 | 复核 `tf.gradients` 代码 |
| [pdf:p6–p7] | Sec. 2.1 | MSE 展开、L-BFGS、无全局收敛与激波分析 | 查优化设置与 GP [9] 对比 |
| [pdf:p8] | Fig. 1, Fn. 1 | 连续 Burgers 云图、3 剖面、Titan X 60 s | 目视检验激波梯度与点分布 |
| [pdf:p9] | Table 1–2, Sec. 2.2 | 连续 Burgers 表 1–2；Sec. 2.2（拼 Shrödinger） | 查 Table 1 全 36 格波动 |
| [pdf:p10–p11] | Eq. (5)–(6), Sec. 2.2 | Schrödinger 双输出、周期损失、高维瓶颈 | 复核 MSE_b 导数项与离散动机 |
| [pdf:p12] | Fig. 2, Eq. (7) | Schrödinger 云图与 3 剖面（150 点）；RK Eq. (7) | 目视核对尖峰与 150 点排布 |
| [pdf:p13–p14] | Eq. (8)–(12), Fn. 2 | RK 投影、离散 SSE、末层复杂度与 1e-97 | 推导离散映射与参数增长注 |
| [pdf:p15] | Fig. 3, Sec. 3.1 | 离散 Burgers t=0.10/0.90 单步激波对比 | 目视检查大步长激波拟合 |
| [pdf:p16] | Table 3, Sec. 3.1 | 离散 Burgers 表 3；低级 RK 与 A 稳定性 | 核查架构规律与刚性稳定性 |
| [pdf:p17–p18] | Table 4, Eq. (13)–(14) | (q,Δt) 表 4；Allen-Cahn 与 Chebfun 配置 | 查 Table 4 全 36 格及 SSE_b |
| [pdf:p19] | Fig. 4, Sec. 4 | Allen-Cahn 云图与 t=0.10/0.90 双内层对比 | 目视评估双过渡层一致性 |
| [pdf:p20–p22] | Sec. 4, Ref. [1]–[24] | 不替代经典求解器、Part II 预告、UQ 与 24 文献 | 查定位边界原话与引文 |
