# Hyper-optimized tensor network contraction

**作者**：Johnnie Gray, Stefanos Kourtis
**出处**：Quantum（Accepted 2021-03-06，CC-BY 4.0；源 PDF 含 arXiv:2002.01935v4 [quant-ph] 11 Mar 2021 边栏）
**年份**：2021
**DOI**：10.22331/q-2021-03-15-410
**Zotero key**：KM5UI4TW
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：22 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：任意拓扑大张量网络精确收缩至少 #P-hard，路径指数级决定时空开销 [pdf:p1–p2 Sec. 1]。线图树分解法（QuickBB、FlowCutter）仅控单步主导代价且忽略边权，未面向整树总代价 C 与最大宽度 W 寻优 [pdf:p2 Sec. 1] [pdf:p4–p5 Tab. 1]。

**方法机制**：
1. **显式收缩树与五类驱动**：将全收缩建模为带入射边集 S 的根二叉树 (B,S) [pdf:p3–p7 Tab. 1]：Optimal（opt_einsum 连通子图 DP）；QuickBB 与 FlowCutter（线图树分解转边消去序，无边权、控主导代价）；Hyper-GN（Girvan–Newman 边介数社团逆序删边，无超边）；Hyper-Greedy（玻尔兹曼贪心，参 α,τ）；Hyper-Par（KaHyPar 递归超图划分，支持超边、边权、块数 k、失衡度 ε 与截止阈值，小子图交 Optimal 或 Hyper-Greedy 补树，可将 COPY 张量代为超边以扩大短割自由度，划后还原 COPY 子图）[pdf:p5–p7 Fig. 3]。
2. **贝叶斯超优化**：对 Hyper-GN、Hyper-Par 边权加噪，对 Hyper-Greedy 玻尔兹曼采样，由 baytune 高斯过程并行随时联合调优驱动与超参，直接最小化整树 W、C 或切片代价 C_s [pdf:p7–p8 Sec. 3.6] [pdf:p17 Sec. 4.7.1]。
3. **五步预处理**：按 {antidiagonal-gauging, diagonal-reduction, column-reduction, rank-simplification, split-simplification} 循环至不动点（判零相对精度 10^-12；Hyper-GN 跳过对角约简；双比特门可选不分解、空间分解或交换分解，默认 χ<4 分解）[pdf:p8–p9 Sec. 3.7] [pdf:p13–p14 Sec. 4.6.1]。
4. **切片与采样**：外移指标集 s_sliced 拆为 d_sliced 个独立子收缩压低宽度至 W_s（随机贪心选切并嵌入贝叶斯环）；混沌电路多比特串采样固定 N_u 均匀比特、开放 N_f 输出指标算条件边际，再按保真度 f,g 估超算耗时 [pdf:p16–p19 Sec. 4.7]。

**精确边界条件**：
- **已验证范围**：6 类基准——随机 k=3,4,5 正则图（各 100 例）、随机平面图（|V|∈[20,200]，35,162 例）、二维方格（OBC 与 PBC，常规与超边）、MCC2020 赛道 2 全部 100 私有 WMC 实例、随机 3-正则图 MAX-CUT 的 p=1–5 层 QAOA（各 10 例），及 Rectangular-7×7、Bristlecone-70、Sycamore-53(*) 电路；开源库 cotengra 兼容 opt_einsum 与 quimb [pdf:p9–p19 Sec. 4]。
- **显式前置条件**：两两收缩至标量、无自环且多重边同步收缩 [pdf:p3 Sec. 2]；路径复用需稀疏结构不变 [pdf:p9 Sec. 3.7]；主结果均不压缩奇异值，仅 Sycamore-53* 全层 fSim 门用 χ=2 交换截断（m=20 保真度估降 ~50%，g~0.5）[pdf:p14–p15 Sec. 4.6] [pdf:p19 Sec. 4.7.3]；采样估算依赖混沌 N_u 边际均匀假设及文献 [65] Summit 核外基准 [pdf:p18–p19 Sec. 4.7.3]。
- **未涵盖或未报告**：未评测批处理与通用多输出索引（仅 4.7.3 用 N_f=6 估算）[pdf:p7 Sec. 3.5] [pdf:p19 Sec. 4.7.3]；中途截断 SVD 等近似收缩留待未来 [pdf:p19 Sec. 5]；未报告搜索与 JAX 编译耗时、CPU 与内存规格、依赖版本及超参区间 [pdf:p9 Sec. 4] [pdf:p17 Sec. 4.7.2]；Table 2 标 * 为前 100 切片外推，195 与 241 天为理论估算而非实跑 [pdf:p18–p19 Tab. 2]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：入射集 s_v=s_{l(v)}⊕s_{r(v)}（叶为关联边集）[pdf:p3 Eq. (1)]；宽度 W=max_vΣ_{e∈s_v}log2 w(e)（空间 O(|V|)2^W），代价 C=Σ_v 2^{vc(v)}，vc=Σ_{e∈s_{l(v)}∪s_{r(v)}}log2 w(e)（内积实、复 FLOPs 为 2C 与 8C），B_space 与 B_time 分别最小化 W 与 C [pdf:p3–p4 Eqs. (2)–(7)]；边介数 g(e)=Σσ_{st}(e)÷σ_{st} [pdf:p5 Eq. (8)]；贪心 cost=size(T_k)-α(size(T_i)+size(T_j))，p∝exp(-cost÷τ) [pdf:p6 Eqs. (9)–(10)]；失衡 |V_i|≤(1+ε)|V|÷k [pdf:p7 Sec. 3.5]；对角、反对角与列约简判零条件为 i_x≠i_y、i_x≠d-i_y、i_x≠c [pdf:p8 Eqs. (11)–(13)]；WMC、QAOA 能量、单振幅及双门空间与交换 SVD [pdf:p12–p14 Eqs. (14)–(21)]；条件边际 p(x_f|x_u)=Z^-1|(⟨x_u|⊗⟨x_f|)|ψ⟩|^2 与 Summit 估算 (8×10^20.17×4000)÷(281×10^15)=195 days（隐含秒转天）[pdf:p18–p19 Eqs. (22)–(23)]。

**实验配置与简化规模**：并行用 4 核；正则与平面图每例搜 5 分钟（Optimal 24 小时），MCC2020 与 QAOA 允 64 次重复（greedy+KaHyPar），随机电路（10 例）与切片各搜 1 小时 [pdf:p9–p17 Sec. 4]。GPU 单精度用 quimb+JAX 跑于 Quadro P2000（5 GB、3.031 TFLOPs、W_s=27），仅计收缩时间，效率为 (8C_s÷time)÷3.031 TFLOPs [pdf:p17–p18 Tab. 2]。简化规模（无超边 V,E 对含超边 Ṽ,Ẽ）[pdf:p15 Sec. 4.6.2]：R7×7(1+40+1) 734,1101 对 790,425；B70(1+40+1) 1036,1554 对 1086,574；S53(m=20) 381,754 对 381,754；S53*(m=20) 754,1131 对 1125,748。

**Table 2 单卡 P2000 单振幅基准全表 [pdf:p18 Tab. 2]**（B70=Bristlecone-70，R7×7=Rectangular-7×7，S53=Sycamore-53；* 为前 100 切片外推；原表加粗 42.6×、6410×、8.16%、431×）：

| 电路 | time(s) | C_s | C_s/C_best | d_sliced | 效率 |
|---|---:|---:|---:|---:|---:|
| B70 (1+32+1) | 4.18e-1 | 4.91e10 | 1.24× | 2 | 31.0% |
| B70 (1+36+1) | 1.74e1 | 2.06e12 | 1.05× | 2^5 | 31.1% |
| B70 (1+40+1) | 2.77e2 | 3.14e13 | 1.65× | 2^8 | 29.9% |
| R7×7 (1+32+1) | 3.38e-1 | 2.84e10 | 1.49× | 2 | 22.2% |
| R7×7 (1+40+1) | 4.80e1 | 8.12e12 | 1.35× | 2^7 | 44.6% |
| R7×7 (1+48+1) | *9.40e4 | 1.20e16 | 1.33× | 2^18 | 33.7% |
| S53 (m=12) | 5.74e2 | 1.80e14 | 7.51× | 2^9 | 82.6% |
| S53 (m=14) | *4.98e3 | 1.37e15 | 13.6× | 2^12 | 72.8% |
| S53 (m=16) | *8.01e6 | 2.41e18 | 13.0× | 2^22 | 79.4% |
| S53 (m=18) | *8.18e7 | 2.64e19 | 42.6× | 2^24 | 85.2% |
| S53 (m=20) | *9.74e10 | 3.10e22 | 6410× | 2^34 | 84.1% |
| S53* (m=12) | 7.87e2 | 2.42e13 | 1.67× | 2^9 | 8.16% |
| S53* (m=14) | *2.92e3 | 2.53e14 | 2.63× | 2^12 | 22.9% |
| S53* (m=16) | *3.01e6 | 3.43e17 | 7.43× | 2^22 | 30.1% |
| S53* (m=18) | *2.66e7 | 3.62e18 | 11.3× | 2^24 | 36.0% |
| S53* (m=20) | *7.17e9 | 1.50e21 | 431× | 2^32 | 55.3% |

**其余结果**：正则图排序 QuickBB<Hyper-Greedy<FlowCutter<Hyper-GN<Hyper-Par [pdf:p9–p10 Fig. 4]；平面图亚指数且 Hyper-Greedy 最优 [pdf:p10–p11 Fig. 5]；方格 OBC 下 TEBD-Exact 为 W~2L（规范化 W~L），超边更优 [pdf:p11 Fig. 6]；MCC2020 100 例中 63 例化标量、36 例 W<20 且 C<10^8（1 例 W≳100），共解 99 例（赛事最高 69 例均与 ADDMC 核验一致）[pdf:p12 Sec. 4.4]；QAOA p≤4 全程 W_max≲28、C_total≲10^10（N=54,p=4 4 核秒级），p=5 在 N=40–120 现环致峰 [pdf:p13 Fig. 8]；S53 m=20 内存压 ~16,000× 而 FLOP 增 <10× [pdf:p17 Fig. 10]；S53* 取 W_s=32,N_f=6（比特 10,17,26,36,27,18）得 C_s=10^20.17，M=10^6,f=0.002,g~0.5 需 4000 次收缩，按 Summit 281 PFLOPs（68%）或 55% 估 195 或 241 天，提速超 10,000× [pdf:p19 Eq. (23)]。

**原稿微差注记**：① Fig. 1(a) 称 7×7(1+40+1) 为 742 个 3 阶张量 [pdf:p2 Fig. 1]，p15 无编号表为 734 对 790 [pdf:p15 Sec. 4.6.2]；② Fig. 6 题注误述左右列为顶点与超边，实图左 OBC、右 PBC 且各含常规与超边曲线，(a) 纵轴误拼 Contraction Wdith [pdf:p11 Fig. 6]；③ p3 写 adiabatic 而 Sec. 4.5 写 Approximate，p12 Eq. (17) 下将 γ̄ 误印 ᾱ [pdf:p3 Sec. 1] [pdf:p12 Sec. 4.5]；④ p1 orders or magnitude、p12 weighed、p18 the the probability 笔误，且 p15 正文 2^4 与 p13 Fig. 8 纵轴 ⟨W_max⟩,⟨C_total⟩ 在文本层失真，已据页图核正 [pdf:p1 Abstract] [pdf:p12–p13 Fig. 7–8] [pdf:p15 Sec. 4.6.4] [pdf:p18 Sec. 4.7.3]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页索引 | 资产、核心内容与建议回查场景 |
|---|---|
| [pdf:p1 Sec. 1] | 题名、摘要、引言：Quantum 注脚+arXiv v4 边栏、>10,000× 声明；核版本 |
| [pdf:p2 Fig. 1] | Fig. 1(a–c) 与 Sec. 1：3 类样例图（742 节点电路、5-正则、平面图）与综述 |
| [pdf:p3 Sec. 2] | Eqs. (1)–(5)：收缩树、入射集、W 与 B_space、C 定义与前置假设 |
| [pdf:p4 Tab. 1] | Fig. 2、Tab. 1、Eqs. (6)–(7)：5 节点图拥塞对比图与五类优化器总表 |
| [pdf:p5 Sec. 3.1–3.3] | Eq. (8)：Optimal、QuickBB、FlowCutter 与 Girvan–Newman 边介数 |
| [pdf:p6 Sec. 3.4–3.5] | Eqs. (9)–(10)：Hyper-Greedy 玻尔兹曼打分与 Hyper-Par 分治建树 |
| [pdf:p7 Fig. 3] | Fig. 3、Sec. 3.5–3.6：COPY 转超边分层割图、ε、KaHyPar 与 baytune |
| [pdf:p8 Sec. 3.7] | Eqs. (11)–(13)+5 图：五步预处理公式与 5 幅文本层漏失内嵌图；必看 |
| [pdf:p9 Sec. 4.1] | Sec. 3.7 末、Sec. 4：循环序、10^-12 精度、复用条件、硬件锚点与 4 核配置 |
| [pdf:p10 Fig. 4] | Fig. 4(a–f)、Sec. 4.2：k=3,4,5 正则图 W、C 曲线（100 例）与平面图配置 |
| [pdf:p11 Fig. 5–6] | Fig. 5–6、Sec. 4.3–4.4：35,162 平面图与方格 OBC/PBC；核 Fig. 6 误注 |
| [pdf:p12 Fig. 7] | Eqs. (14)–(18)、Fig. 7：WMC 36 例超网络 6×6 图、99/100 战绩与 QAOA 式 |
| [pdf:p13 Fig. 8] | Fig. 8、Eq. (19)：QAOA p=5 峰曲线（核乱码纵轴）与单振幅四步流程 |
| [pdf:p14 Sec. 4.6.1] | Eqs. (20)–(21)+2 图：双门分解公式及 2 幅文本层漏失图；3 芯片与 S53* |
| [pdf:p15 Sec. 4.6.2] | 无编号规模表、4.6.3–4.6.4：4 电路规模表、qFlex/PEPs 及 2^4 核正 |
| [pdf:p16 Fig. 9] | Fig. 9(a–f)、Sec. 4.7.1：3 芯片 6 优化器 W、C 曲线（1 小时搜）与切片定义 |
| [pdf:p17 Fig. 10] | Fig. 10、Sec. 4.7.1–4.7.2：S53 m=20 切片 W_s–C_s 散点图与 GPU 配置 |
| [pdf:p18 Tab. 2] | Tab. 2、Eq. (22)：单卡 P2000 16 组基准全表与条件边际采样模型 |
| [pdf:p19 Eq. (23)] | Eq. (23)、Sec. 5：Summit 195 与 241 天估算链、总结、局限与近似展望 |
| [pdf:p20 Refs] | Acknowledgments、Refs [1]–[36]：致谢续行及张量网络与量子优势文献 |
| [pdf:p21 Refs] | References [37]–[61]：随机电路、社团检测、树分解、KaHyPar 与贝叶斯文献 |
| [pdf:p22 Refs] | References [62]–[89]：quimb、cotengra、Summit [65]、MCC2020 与 JAX 文献 |
