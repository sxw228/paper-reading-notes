# Deadline-Deterministic Sparse Matrix Updates with Versioned Factor Banks for Real-Time Distribution Network EMT Simulation

**作者**：Dehu Zou, Wei Gu, Wei Liu
**出处**：Electronics, 15, 3934
**年份**：2026
**DOI**：10.3390/electronics15173934
**Zotero key**：6DIE4586

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：实时配电网 EMT 仿真要求步 $k$ 在 $t_k+h$ 前完成 [pdf:p1 Sec. 1]。针对固定稀疏模式内的已注册电导变更（N 类更新），在事件步执行稀疏重构或全量 CSC 快照会引发尾部超限 [pdf:p2–p3 Table 1, Fig. 1]。模型演化分为 R 更新（仅变右端项/历史状态）、N 更新（变已注册矩阵数值，由 DDSE 管理）与 S 更新（变维数/排序/分区/稀疏模式，须受控停机重初始化）[pdf:p4 Sec. 2.1]。

**DDSE 机制**：
1. **初始化与域归属**：运行前构建不可变下三角对称 CSC 符号 $LDL^\mathrm{T}$ 模式，为模式内标量支路分配直接槽位 $\iota_j$ 与固定 CSC 位置；预分配 64 槽 SPSC 事件环、覆盖层、稠密工作区及三组域归属因子库（Active/Building/Ready），并在各库完成初始分解与全部注册支路逆作用 $p_{j,q}=G_{s,q}^{-1}u_j$ [pdf:p6–p7 Sec. 3.1, Fig. 2]。
2. **事务性前台准入**：经“校验—暂存—提交”原子接收每步 $\le m_{\max}$ 个描述符 $d_j=(\iota_j,\hat{g}_j)$，压实重复与零增量后以有界 SMW 覆盖层提供同阶可见性；耦合矩阵用预分配列主元 Gauss–Jordan 求逆，非有限值、容量/队列超限或主元 $<10^{-12}$ 时整批回滚拒绝 [pdf:p5 Sec. 2.2–2.3]、[pdf:p7–p8 Sec. 3.2, Eq. (9)]。
3. **后台吸收与版本发布**：后台线程合并事件前缀至影子矩阵，选非活动非就绪库执行无主元 $LDL^\mathrm{T}$ 分解并重算逆作用，校验后以 release/acquire 发布 $(q_c,c)$；实时线程在静默步边界仅当 $\mathrm{ready}=1,c=\tau,\mathrm{bank}[q_c].\mathrm{sequence}=c$ 时切换活动库并清零覆盖层秩 [pdf:p8–p9 Sec. 3.3, Eq. (10), Fig. 3]。命题 1–2 与推论 1 证明可见状态等价、发布安全及精确算术求解等价 [pdf:p9–p10 Sec. 3.4]。

**精确边界与未报告项**：作者声明“deadline-deterministic”仅指声明的软硬件、矩阵、事件率与容量包络内前台预分配且容量有界，不构成跨平台 WCET 证明，不外推至未测规模 [pdf:p1 Abstract]、[pdf:p3–p4 Sec. 1]、[pdf:p6 Sec. 2.4]、[pdf:p25 Sec. 7.4]。当前验证限于实对称固定模式、标量秩-1 印记、$m_{\max}=4$、受控核 $n\le 4096$ 及 A/B/C 分区；块/非对称更新、动态选主元与 S 更新未纳入 [pdf:p5 Sec. 2.2]、[pdf:p25 Sec. 7.4]。ADS-RTSim/DDSE 源码与 Case A–C 模型拓扑参数未公开，应用实验无法独立复现 [pdf:p13 Sec. 4.3]、[pdf:p27–p28 Data Availability]；未同平台实测对比局部重分解 [10–12] [pdf:p16 Sec. 5.2]；仅测单一双路 PREEMPT_RT/Linux 平台 [pdf:p25 Sec. 7.4]、[pdf:p27 Sec. 8]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与门限**：节点方程 $G_{s,k}v_{s,k}=i_{s,k}$；低秩可见矩阵 $G_{s,k}=G_{s,q}+U_kC_kU_k^\mathrm{T}$（$\alpha_{j,k}=\hat{g}_{j,k}-g_j^{(q)},r_k\le r_{\max}$）[pdf:p4 Eqs. (1)–(3)]；预计算 $p_{j,q}=G_{s,q}^{-1}u_j$，SMW 求解 $v_{s,k}=x_{0,k}-P_{k,q}(C_k^{-1}+U_k^\mathrm{T}P_{k,q})^{-1}U_k^\mathrm{T}x_{0,k}$ [pdf:p5 Eqs. (4)–(5)]；时限预算 $M_k=\mathbf{1}\{T_k>h\}$，$T_{\mathrm{EMT},k}=T_{\mathrm{models},k}+T_{\mathrm{sparse\,solve},k}+T_{\mathrm{overlay},k}+T_{\mathrm{event\,ctl},k}+T_{\mathrm{bounded\,I/O},k}\le h$ [pdf:p6 Eqs. (6)–(7)]；单库存储 $S_{\mathrm{bank}}=8[\mathrm{nnz}(G)+\mathrm{nnz}(L)+n_s+n_sB_s+B_s+2n_s]$ B [pdf:p7 Eq. (8)]；前台控制界 $C_{\mathrm{ctl},k}\le c_0+c_1m_k+c_2m_k^2+c_3m_kr_k+c_4r_k^2+c_5r_k^3+c_{\mathrm{pub}}$，求解 $O(\mathrm{nnz}(L_q)+n_s+n_sr_k+r_k^2)$，后台 $O(\mathrm{nnz}(G_s))+C_{\mathrm{numfact}}(G_s)+B_sO(\mathrm{nnz}(L_q)+n_s)$，稳定条件 $\rho_d=\lambda_d\mathbb{E}[S_{b,d}]<1$ [pdf:p10–p11 Eqs. (11)–(14)]。门限：残差 $\eta\le 10^{-9}$、相对解差 $\le 10^{-8}$、主元 $\ge 10^{-12}$ [pdf:p6 Sec. 3.1]、[pdf:p17 Eq. (16)]；波形 NRMSE $\varepsilon_{\mathrm{rms}}\le 10^{-5}$、$\varepsilon_{\mathrm{peak}}\le 10^{-4}$、最大点误差 $\le 10^{-4}$、相关系数 $\ge 0.99999$、事件偏差 $\le 100\,\mu\mathrm{s}$ [pdf:p18 Eq. (17)]。

**平台与实验**：IEIT NF5270M6（2×Xeon 8358，64 核关 SMT，2.60 GHz，125 GiB，2 NUMA，24×1 GiB 大页），Ubuntu 22.04 / Linux 5.15.0-1032-realtime（PREEMPT_RT），核 4–63 隔离，DPDK 23.11.1、METIS 5.1.0、KLU 1.3.8 [pdf:p12 Table 2]。受控核（95 次/950 万步，$h=100\,\mu\mathrm{s}$，5 重复）用带状严格对角占优矩阵（$1\le|i-j|\le 4$，$n=256/1024/4096$）对比 K0（步内吸收）、K1（CSC 快照+后台）、K2（DDSE）、K3（仅覆盖层）、K4（KLU 数值重分解），另设 $n=1024/4096$ 累积变更协议（99 批/396 变更，$r_{\max}=256$）[pdf:p14–p15 Eq. (15), Table 4]。应用矩阵（55 次/2.026 亿步，5 重复）含 A100（$100\,\mu\mathrm{s}$，9 子系统/$\sum n_s=366$/$n_{s,\max}=129$/405 支路/三库 0.715 MiB）、B50（$50\,\mu\mathrm{s}$，16/480/39/1332 支路/1.027 MiB）、C50（$50\,\mu\mathrm{s}$，16/1026/78/3444 支路/5.374 MiB），覆盖 E0（持续）、E1（每 10 ms 1 次）、E2（本地/远端每 100 ms 4 次）、E3（物理故障）[pdf:p13 Table 3]、[pdf:p16 Sec. 5.3]。

| 实验 | 对比项 | 核心实测值 | 失限/失败 | 定位 |
| --- | --- | --- | --- | --- |
| 受控切换 $n=4096$ | K0/K4 vs. K1/K2/K3 | Max Event: 484.413/192.274 vs. 77.640/68.094/68.062 µs；p99: K2 54.275 vs. K3 63.968 µs | K0/K4 各 495；K1–K3 为 0 | [pdf:p19 Table 6] |
| 受控累积 $1024/4096$ | K2 vs. K3 ($r_{\max}=256$) | 接受: K2 99/99、K3 64/99；中位 p99: K2 15.003/64.247 vs. K3 156.130/771.959 µs；归零 $\le 361/514$ 步 | K2 0；K3 失限 53.036%/94.002% | [pdf:p19–p20 Fig. 6] |
| 描述符缩放 K2 | 提交 p99 vs. $\mathrm{nnz}(G)$ | 最高 p99 1201.32 ns（门限 2000 ns）；斜率均值 0.004005 ns/nnz（95% CI $[-0.008228,0.016239]$） | 0/0 | [pdf:p18 Sec. 6.1] |
| 应用 E0 / E3 | A100 / B50 / C50 | E0 Max: 57.697/13.505/14.731 µs；E3 Max: 54.548/11.212/21.360 µs；最小 1 s 裕度 28.640 µs | 2.026 亿步全 0/0 | [pdf:p21 Table 7] |
| 服务与 NUMA | E1 本地 / E2 本地 / 远端 | HWM 均 1；发布 Max 250.350/250.036/250.225 µs；构建 Max 248.415/225.791/220.428 µs；4-desc 准入 1.837 µs | 全额发布，0 失败 | [pdf:p17 Table 5]、[pdf:p22 Table 8] |
| 波形与残差 | A100(72)/B50(6)/C50(12) | NRMSE $1.212\times10^{-6}$/$9.038\times10^{-15}$/$5.502\times10^{-12}$；Max-Point $1.339\times10^{-5}$/$9.647\times10^{-13}$/$6.738\times10^{-10}$；初始化残差 $\le 1.527015\times10^{-16}$ | 时刻偏差全 0 µs | [pdf:p22–p23 Table 9, Fig. 8] |

## 3. 视觉与证据地图（逐页回查索引）

| 定位 | 回查指征 |
| --- | --- |
| [pdf:p1 Title, Abstract, Sec. 1] | 元数据、DOI 及 deadline-deterministic 边界定义 |
| [pdf:p2 Sec. 1, Table 1] | R/N/S 划分与五类稀疏更新策略对比表 |
| [pdf:p3 Sec. 1, Fig. 1] | 通用异步与 DDSE 前台时限路径对比图、三项贡献 |
| [pdf:p4 Sec. 2.1–2.2, Eqs. (1)–(3)] | 伴随节点方程、R/N/S 分类与低秩可见矩阵 |
| [pdf:p5 Sec. 2.2–2.3, Eqs. (4)–(5)] | 压实规则、$r_{\max}$ 选型、SMW 求解与数值拒绝 |
| [pdf:p6 Sec. 2.4, Sec. 3.1, Eqs. (6)–(7)] | 失限指标、步时限预算、初始化 6 步与 $LDL^\mathrm{T}$ 门限 |
| [pdf:p7 Sec. 3.1–3.2, Eqs. (8)–(9), Fig. 2] | 单库存储式、双 NUMA 归属图与描述符定义 |
| [pdf:p8 Sec. 3.2–3.3, Eq. (10)] | 准入 6 步事务、后台吸收与步边界发布条件 |
| [pdf:p9 Sec. 3.3–3.4, Fig. 3, Prop. 1] | 三库状态机图、可见状态等价性命题及证明 |
| [pdf:p10 Sec. 3.4–3.5, Fig. 4, Prop. 2, Cor. 1, Eq. (11)] | 发布安全/求解等价、算子映射图与事件控制界 |
| [pdf:p11 Sec. 3.5–3.6, Sec. 4.1, Eqs. (12)–(14)] | 求解/后台复杂度、域稳定条件与 40.3× 裕度 |
| [pdf:p12 Sec. 4.1–4.3, Table 2] | 硬件/OS/DPDK 配置表、NUMA 映射与 Case A–C |
| [pdf:p13 Sec. 4.3, Sec. 5.1, Table 3] | A100/B50/C50 规模、内存、初始化耗时表与步长依据 |
| [pdf:p14 Sec. 5.1–5.2, Fig. 5, Eq. (15)] | 证据映射图与带状严格对角占优受控矩阵 |
| [pdf:p15 Sec. 5.2, Table 4] | K0–K4 切换与累积协议、下三角/KLU 非零元表 |
| [pdf:p16 Sec. 5.2–5.4] | 局部重分解不排序声明；E0–E3 应用工况与故障时刻 |
| [pdf:p17 Sec. 5.4–5.5, Table 5, Eq. (16)] | TSC 计时边界、管理/服务开销表与残差公式 |
| [pdf:p18 Sec. 5.5, Sec. 6.1, Eq. (17)] | 波形门限、通道数、分配审计与描述符缩放回归 |
| [pdf:p19 Sec. 6.2, Table 6] | K0–K4 五重复完整对比表与累积协议定量分析 |
| [pdf:p20 Sec. 6.2–6.3, Fig. 6] | 受控核四联图（事件步/p99.99/持久 p99/秩再生） |
| [pdf:p21 Sec. 6.3–6.4, Table 7] | E0/E3 持续与故障时限表、E2 配对放置置信区间 |
| [pdf:p22 Sec. 6.4–6.5, Tables 8–9, Fig. 7] | 异步服务/NUMA 表图与同阶波形等价性主表 |
| [pdf:p23 Sec. 6.5, Sec. 7.1, Fig. 8] | 波形门限占比图、C50 复现性、初始化残差与讨论 |
| [pdf:p24 Sec. 7.1–7.3] | 多版本缓冲区分、容量再生、局部重分解与 Bergeron-$\pi$ 兼容 |
| [pdf:p25 Sec. 7.3–7.5] | 迭代补偿限制、规模重认证、部署包络与 ADS-RTSim |
| [pdf:p26 Sec. 7.5, Sec. 8, Fig. 9] | ADS-RTSim 机柜/FPGA/HIL 工程架构图与结论开篇 |
| [pdf:p27 Sec. 8, Suppl., Funding, Data Avail.] | 未来工作、补充材料清单、国网资助与专有数据声明 |
| [pdf:p28 COI, Abbrev., Refs 1–16] | 利益冲突、缩写表与参考文献 1–16 |
| [pdf:p29 Refs 17–32, Disclaimer] | 参考文献 17–32（含同平台 [21]）与免责声明 |
