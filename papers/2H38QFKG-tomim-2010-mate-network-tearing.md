# MATE Network Tearing Techniques for Multiprocessor Solution of Large Power System Networks

**作者**：Marcelo A. Tomim, José R. Martí, Tom De Rybel, Lei Wang, Michael Yao
**出处**：IEEE PES 2010 会议论文（源 PDF 首页与页眉未印完整会议名称，页脚版权号 `978-1-4244-6551-4/10/$26.00 ©2010 IEEE`）
**年份**：2010
**DOI**：10.1109/pes.2010.5590110
**Zotero key**：2H38QFKG
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模电力系统网络求解归结为稀疏线性方程组 $Ax=b$（节点分析 $Yv=i$）的求解 [pdf:p1–p2 Sec. I–II]。单核稀疏直接 LU 分解已成熟，但在通用多处理器/商用现货（COTS）集群上，电网拓扑不规则导致细粒度并行 LU/逆因子法在前后代回代阶段易随处理器数增加而饱和 [pdf:p1 Sec. I]。本文综述基于支路撕裂的多区域戴维南等值（MATE）通用并行算法，建立面向不同软硬件平台的性能解析模型，并在大规模实际电网上评估其相对串行与并行稀疏求解器的加速表现 [pdf:p1 Abstract]、[pdf:p2 Sec. I]。

### 方法机制
1. **混合改进节点分析（Hybrid MNA）支路撕裂**：通过移除割集联络线将网络划分为 $p$ 个独立子网 $\mathbb{S}_k$ 与联络线集 $\mathbb{L}$ [pdf:p1 Sec. I]、[pdf:p2 Fig. 1]。各子网保持节点导纳阵 $Y_k$，联络线电流 $i^l$ 作为附加未知量并用支路阻抗阵 $Z_0^l$ 建模（无磁耦合时为对角阵，存在互感耦合时可为满阵），由关联阵 $P_k$ 描述联络线与子网节点的注入/流出关系 [pdf:p2 Eq. (2)–(3)]。
2. **两阶段并行求解**：对联络线电流行做高斯消元得到多区域戴维南等值系统 [pdf:p2 Eq. (4)]。第一阶段，各子网在联络线开路时并行计算自身多节点戴维南等值 $(Z_k^l, e_k^l)$，汇交联络线求解器叠加求得联络线电流 $i^l$ [pdf:p1 Abstract]、[pdf:p3 Eq. (5)–(9)]；第二阶段，各子网收到 $i^l$ 后独立并行回代更新节点电压 $v_k$ [pdf:p3 Eq. (10)]。MATE 并非替代稀疏技术，而是将子网稀疏求解与联络线稠密求解结合 [pdf:p3 Sec. II]、[pdf:p6 Sec. VI]。
3. **性能解析模型与适用场景**：将总耗时 $T_{MATE}$ 拆为最大子网并行时间 $T_P$、串行联络线时间 $T_S$ 与通信时间 $T_C$，并以串行稀疏求解时间 $T_{SPARSE}$ 归一化为 $f_{thv}, f_s, f_c$ [pdf:p3 Eq. (11)–(24)]。当每步重分解（$N_f=N_s$）时，多节点戴维南等值开销（与最大子网边界节点数 $b_{max}$ 相关）显著拉低效率；当 $N_f \ll N_s$ 且忽略串行与通信开销时，理论加速比趋近 $p/2$、效率趋近 50% [pdf:p4 Sec. III]。据此，文中讨论了三类适用场景：拟静态并行暂态仿真（EMTP/暂态稳定）、仅交换等值以隐藏内部模型参数的分布式异构建模、以及快慢子网分速率更新的多速率时域仿真 [pdf:p4 Sec. IV]。

### 精确边界条件
- **已验证范围**：在 UBC 16 节点单核 PC 集群上，对 WECC 导纳矩阵（14,327 节点、47,541 非零元）执行 $N_s=1000$ 步固定导纳、时变电流注入求解；测试 $N_f \in \{1, 100, 500\}$、2–14 分区（3–15 处理器）相对串行 SuperLU 的加速比与效率，以及 $N_f=1$、1–8 处理器下与 SuperLU DIST 的耗时对比 [pdf:p4–p5 Sec. V, Fig. 2–3, Table I–II]。
- **显式前置条件**：需先用图划分工具切分网络（本文用 METIS 多级递归二分）[pdf:p4 Sec. V]；当前实现设独立联络线求解进程，至少需 3 个处理器（2 子网 + 1 联络线求解器），总处理器数为 $p+1$ [pdf:p3 Eq. (12)]、[pdf:p5 Table II 脚注]；高加速前提为拟静态网络（$N_f \ll N_s$）[pdf:p4 Sec. III–IV]、[pdf:p5 Fig. 2]。
- **本文未涵盖或未报告**：未含非线性元件迭代、同步机微分方程联立或频繁开关拓扑重构的完整暂态端到端实测 [pdf:p4–p5 Sec. V.A]；未报告仿真步长 $\Delta t$、物理时长与实时截止时间；未报告开源库具体版本与编译选项；8 处理器及以上 SuperLU DIST 因报错无对比数据（`N/A`）[pdf:p5 Table II]；异构分布式建模与多速率仿真仅引用 [29]、[30] 讨论，无本文实测 [pdf:p4 Sec. IV.B–C]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **MATE 方程与两阶段求解** [pdf:p2–p3 Eq. (1)–(10)]：原始方程 $Yv=i$（式 1）；混合 MNA 块方程为 $Y_k v_k + P_k i^l = i_k$、$\sum_k P_k^T v_k - Z_0^l i^l = 0$，其中 $P_k(i,j)\in\{+1,-1\}$ 对应联络线 $j$ 对母线 $i$ 注入或流出电流（式 2–3）；多节点戴维南等值 $Z_k^l = P_k^T Y_k^{-1} P_k$、$e_k^l = P_k^T Y_k^{-1} i_k$，总等值 $Z^l = Z_0^l + \sum_k Z_k^l$、$e^l = \sum_k e_k^l$（式 5–8）；先解 $Z^l i^l = e^l$（式 9），再并行回代 $Y_k v_k = i_k - P_k i^l$（式 10）。
- **性能模型与极限** [pdf:p3–p4 Eq. (11)–(26)]：加速比 $\mathcal{S}_{MATE}=T_{SPARSE}/T_{MATE}$，效率 $\mathcal{E}_{MATE}=\mathcal{S}_{MATE}/(p+1)$（式 11–12）；串行基准 $T_{SPARSE}=N_f T_{fact}(\mathbb{S})+N_s T_{solv}(\mathbb{S})$（式 13，原稿 [pdf:p3] 正文误将 $N_f$ 述为 triangular solutions，据式 13 及上下文实为因子分解次数）。MATE 耗时 $T_{MATE}=T_P+T_S+T_C$（式 14–17），展开为 $T_{comp}^{thv}(\mathbb{S}_{max})=N_f T_{fact}(\mathbb{S}_{max})+(N_f b_{max}+N_s)T_{solv}(\mathbb{S}_{max})$、$T_{comp}^v(\mathbb{S}_{max})=N_s T_{solv}(\mathbb{S}_{max})$、$T_{comp}^i(\mathbb{L})=N_f T_{fact}(\mathbb{L})+N_s T_{solv}(\mathbb{L})$（式 18–20）。归一化形式原稿印为 $\mathcal{S}_{MATE}=1/(1+f_{thv}+f_s+f_c)$，其中 $f_{thv}=(N_f b_{max}+N_s)T_{solv}(\mathbb{S}_{max})/T_{SPARSE}$、$f_s=T_S/T_{SPARSE}$、$f_c=T_C/T_{SPARSE}$（式 21–24；原稿注记：式 21 分母首项印为 1 而未显式含 $1/p$，但 [pdf:p4 Sec. III Case b)] 与 [pdf:p6 Sec. VI] 均给出 $N_f \ll N_s$ 时理论加速比为 $p/2$、效率约 50%；且 Case b 标题原稿误印为 $N_f \ll N_i$）。当 $N_f=N_s$ 时得 $f_{thv}=(b_{max}+1)/(T_{fact}(\mathbb{S})/T_{solv}(\mathbb{S})+1)$，由 $T_{fact}(\mathbb{S})/T_{solv}(\mathbb{S})\ge 1$ 推出 $0 < f_{thv} < (b_{max}+1)/2$（式 25–26）。

### 实验配置与基线
- **测试算例**：WECC 系统导纳矩阵 14,327 节点、47,541 非零元 [pdf:p4 Sec. V]（[pdf:p1 Abstract] 泛称约 15,000 节点与 17,000 支路，[pdf:p2 Sec. I]、[pdf:p6 Sec. VI] 称约 15,000 母线）。
- **软硬件平台与基线**：UBC 电力工程实验室 16 节点单机架 PC 集群（单核 AMD Athlon 64 2.5 GHz + Dolphin SCI 互连）；采用 SuperLU [31]（子网稀疏求解及串行基线）、LAPACK [32]（联络线稠密求解）、NMPI [33]（SCI 上 MPI）、METIS [34]（图划分），并与并行求解器 SuperLU DIST [36] 对比 [pdf:p4–p5 Sec. V]、[pdf:p6 Sec. VI]。

### 核心量化表

**表 1：WECC 系统 METIS 多级递归二分统计（转录自 Table I）** [pdf:p4 Table I]

| Subs. | Links | $\mu(\text{nodes/subs.})$ | $\sigma(\text{nodes/subs.})$ | $\mu(\text{border nodes})$ | $\sigma(\text{border nodes})$ |
|---:|---:|---:|---:|---:|---:|
| 2 | 46 | 7163.5 | 0.50 | 41.00 | 3.00 |
| 4 | 71 | 3581.7 | 0.43 | 32.50 | 7.02 |
| 6 | 134 | 2387.8 | 1.34 | 39.83 | 18.13 |
| 8 | 137 | 1790.9 | 0.33 | 29.63 | 11.64 |
| 10 | 152 | 1432.7 | 0.64 | 27.00 | 8.26 |
| 12 | 189 | 1193.9 | 0.28 | 27.00 | 8.47 |
| 14 | 199 | 1023.4 | 0.89 | 24.21 | 9.01 |

**表 2：$N_f=1, N_s=1000$ 下 SuperLU DIST 与 MATE 耗时对比（转录自 Table II）** [pdf:p5 Table II]

| 处理器数 | SuperLU DIST [s] | MATE [s] | 备注（原表脚注与口径） |
|---:|---:|---:|---|
| 1 | 4.60 | — | 串行 SuperLU 耗时；MATE 至少需 3 处理器 |
| 2 | 37.6 | — | MATE 至少需 3 处理器（2 子网 + 1 联络线求解器） |
| 3 | 39.3 | 4.6 | — |
| 4 | 38.4 | 2.6 | — |
| 5 | 36.0 | 1.8 | — |
| 6 | 32.6 | 1.4 | — |
| 7 | 30.3 | 1.2 | 正文报 MATE 最高快 26 倍 [pdf:p5–p6]（表内舍入值比 $30.3/1.2=25.25$ 倍） |
| 8 | N/A | 1.1 | `N/A` 表示 SuperLU DIST 程序返回错误 |

- **其他关键实测结论**：15 处理器（14 分区）下 MATE 较串行稀疏求解器获 7 倍加速 [pdf:p1 Abstract]、[pdf:p2 Sec. I]；$N_f=1$ 时 Fig. 2 实测加速比与效率紧贴 $p/2$ 与 50% 极限，而 $N_f=100, 500$ 明显退化 [pdf:p5 Fig. 2]；Fig. 3 表明 14 分区时联络线求解与通信之和（$T_{comm}^i+T_{comp}^i$）已与子网等值及电压更新耗时（$T_{comp}^{thv}+T_{comp}^v$）同量级导致饱和，且解析预测（虚线）与实测（实线）吻合 [pdf:p5 Fig. 3]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 题名/作者/WECC 7 倍加速摘要；综述细粒度并行 LU/逆因子法 [2]–[7] 与节点撕裂 BBDF [8]–[10] | 核对作者单位与历史并行算法加速数据 |
| [pdf:p2] | Sec. I–II、Fig. 1、Eq. (1)–(4) | Diakoptics/MATE 沿革；Fig. 1 三区域四联络线撕裂图；混合 MNA 块矩阵 (2)、关联阵 (3)、消元块矩阵 (4) | 回查 Fig. 1 拓扑与 Eq. (2)/(4) 分块结构 |
| [pdf:p3] | Sec. II–III、Eq. (5)–(24) | 戴维南等值与两阶段求解 (5)–(10)；加速比/效率 (11)–(12)、时间分解 (13)–(20)、归一化因子 (21)–(24) | 复核性能模型推导、式 (13) $N_f$ 口径及式 (21) 形式 |
| [pdf:p4] | Sec. III–V、Eq. (25)–(26)、Table I | $N_f=N_s$ 与 $N_f \ll N_s$ 极限；三类应用；16 节点集群与开源软件栈；Table I WECC 划分统计 | 核对 Table I 指标与集群软硬件配置 |
| [pdf:p5] | Sec. V–VI、Fig. 2–3、Table II | Fig. 2 加速比/效率曲线；Fig. 3 预测/实测耗时及 5 项占比柱图；Table II SuperLU DIST 与 MATE 耗时对比 | 观察饱和拐点、耗时占比演化与 Table II 数据 |
| [pdf:p6] | Sec. VI–VII、Ref. [1]–[36] | $p/2$ 加速与 50% 效率及 26 倍对比总结；BCTC/Powertech/CAPES/NSERC 致谢；36 篇参考文献 | 追溯 MATE 早期文献 [18]–[24] 与工具来源 [31]–[36] |
