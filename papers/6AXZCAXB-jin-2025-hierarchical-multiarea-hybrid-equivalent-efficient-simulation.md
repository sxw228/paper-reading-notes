# A Hierarchical Multiarea Hybrid Equivalent for Efficient Simulation of Scalable Power Electronics Systems

**作者**：Cheng Jin, Kangli Liu, Zhendong Ji, Pengyu Wang, Hao Jin, and Jianfeng Zhao
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 11, pp. 16790–16808, Nov. 2025
**年份**：2025
**DOI**：10.1109/TPEL.2025.3586035
**Zotero key**：6AXZCAXB

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **具体问题**：传统分网与作者前期单层多区域混合等值（MAHE）在大规模复杂拓扑电力电子 EMT 仿真中，随串联回路和并联节点增多，连接矩阵 $\sum M_j G_j M_j^T$ 维数 $n$ 激增，求逆复杂度达 $O(n^2)\text{–}O(n^3)$ [pdf:p1 Sec. I]、[pdf:p12 Sec. VII]。
- **分层分网树**：将分区分为含电气元件、无内部结构的**电路分区**（叶节点，借串联电流 $i_{sj}$ 或并联电压 $u_{pj}$ 耦合）和不含元件的容器型**连接分区**（非叶节点，区分封闭耦合 enclosed 与开放耦合 open，边界串/并联模式可转换）[pdf:p2 Sec. II-A–II-B, Figs. 1–2]。系统组织为 N 叉树，根连接分区耦合全封闭；增减重复实例不改变树结构，支持参数化扩展 [pdf:p2–p3 Sec. II-C, Figs. 3–4]。
- **HMAHE 求解机制**：
  1. **电路分区**：经置换矩阵 $S_j$ 按内部/串联/并联重排节点方程并隐去内部节点，互换 $u_{pj}, i_{pj}$ 将串联保持阻抗（戴维南）、并联转为导纳（诺顿），经关联矩阵 $P_j, Q_j$ 映射至上级 [pdf:p3–p4 Sec. III-A–III-B, Eqs. (1)–(11), Fig. 5]。
  2. **连接分区四步递归**：依次执行封闭变换（$C_k$ 隐去封闭耦合）→ 逆变换（开放方程转回阻抗式）→ 混合变换（$S_k$ 按上级视角重排并恢复串阻抗/并导纳线性可加性）→ 映射变换（$P_k, Q_k$ 映射至 $k+1$ 层），直至根连接分区 [pdf:p5–p7 Sec. IV-A–IV-D, Eqs. (14)–(29), Figs. 6–11]。
  3. **根求解与回代**：根部由 KVL/KCL 零和直接求顶层变量，再自顶向下回代至各连接与电路分区求全部节点电压 [pdf:p4–p5 Eqs. (12)–(13)]、[pdf:p7–p8 Sec. IV-E–V, Eqs. (30)–(36)]。
- **沙漏调度与 C 引擎**：自底向上**剥叶法**与自顶向下**香槟塔法**在根部拼合为沙漏模型，结合区域折叠聚合独立同构分区 [pdf:p8–p10 Sec. VI-A–VI-B, Figs. 12–15]。C 语言独立引擎分四部分：解析标记文件建树；电路仿真（步 ③–⑦）用 Intel MKL `cblas_dgemv_batch()`/`cblas_dgemm_batch()`；控制仿真（步 ③、⑧–⑪）用 OpenMP fork-join 并每步同步；结束导出 MAT 文件 [pdf:p10–p12 Sec. VI-C, Figs. 16–18]。
- **验证边界与未报告项**：
  - **已实测**：24 核离线 CPU、$1\ \mu\text{s}$ 步长、双端 MMC-HVDC（每侧 1–32 台）与两级式光伏电站群（1–32 座电站/2–64 套系统）的启动至稳态精度（7 s）与耗时（0.5 s）[pdf:p12–p18]。小规模时（如 MMC 每侧 <4 台）因多核同步开销，并行加速比 <1.0，单核更快 [pdf:p15 Fig. 28]、[pdf:p18 Fig. 39]。
  - **细节核对**：案例 1 正文写电路分区 1–6/8–13 各含 4 个子模块，图 19 标 `Duplicate: 2`，对应表 I 每桥臂 $N=8$ [pdf:p12–p13]；Eq. (19) 印刷下标为 $H_k^1\text{–}H_k^8$，图 7 与 Eq. (20) 取开放行 $H_k^9\text{–}H_k^{16}$ [pdf:p5–p6]。
  - **未报告项**：commercial software 1（状态空间）与 2（MNA）的具体软件名/版本；OS、编译器、MKL 版本、内存与线程配置；开关模型阻值与预计算矩阵存储开销；MAPE0/1/2 各自对应的两两对比定义；故障工况及实时/HIL/FPGA 部署均未报告 [pdf:p12–p18]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：电路分区 $u_j = Z_j(h_j + y_j)$ 变换为 $[u_{sj}, i_{pj}]^T = B_j[e_{sj}, e_{pj}]^T + G_j[i_{sj}, u_{pj}]^T$（$G_j^1 = SZS_j^5 - SZS_j^6(SZS_j^9)^{-1}SZS_j^8, G_j^4 = (SZS_j^9)^{-1}$）[pdf:p3–p4 Eqs. (1)–(8)]；根分区直接求解 $[i_{sk}^{\text{root}}, u_{pk}^{\text{root}}]^T = -[\sum M_k G_k M_k^T]^{-1}\sum [e_{sk}^{\text{root}}, e_{pk}^{\text{root}}]^T$ [pdf:p8 Eqs. (35)–(36)]；$\text{MAPE} = \frac{100\%}{n}\sum_{t=1}^n |A_t - F_t|/|A_t|$ [pdf:p13 Eq. (37)]。
- **平台与参数**：2× Intel Xeon E5-2680 2.50 GHz（24 核），耗时取 4 次均值，$\Delta t = 1\ \mu\text{s}$ [pdf:p12]、[pdf:p14]。案例 1：$u_{abc1}=u_{abc2}=1920\text{ V}, u_{\text{bus}}=4800\text{ V}, N=8, C_{sm}=5000\ \mu\text{F}, u_{sm}=600\text{ V}, L_a=20\text{ mH}, R_a=4\ \Omega, L_s=10\text{ mH}, C_{\text{cable}}=50\ \mu\text{F}, R_{\text{cable}}=2\ \Omega$；NLM、送端下垂（$k_{p1}=0.4, k_{p2}=25.2122$）、受端 PI（$i_{d2}^{\text{ref}}=40\text{ A}, k_{p3}=25.0871, k_{i3}=3152.53$）[pdf:p12 Tables I–II]。案例 2：每套含 5 组 PV+Boost（$i_{pv}=5\text{ A}, u_{pv}=620\text{ V}, f_{s1}=10\text{ kHz}$）与 1 台 DC/AC（$u_{dc}=1000\text{ V}, f_{s2}=10\text{ kHz}$），每站 2 套并入 380 V 网 [pdf:p15–p16 Tables III–IV]。

| 算例与测试 | 规模 / 变量 | 基线结果 | HMAHE 结果 | 加速比 / 误差说明 | 出处 |
| --- | --- | --- | --- | --- | --- |
| 案例 1 精度 (7s) | $u_{\text{bus}}$（约 4660 V） | CS1 / CS2 | MAPE0/1/2: 0.0004%/0.0003%/0.0003% | 下垂偏差 2.92% | [pdf:p13 Fig. 22] |
| 案例 1 精度 (7s) | $u_{\text{cup}}$ / $u_{\text{cdown}}$ | CS1 / CS2 | 0.0017%/0.0018%/0.0011% 与 0.0026%/0.0023%/0.0012% | 开关纹波一致 | [pdf:p14 Fig. 24] |
| 案例 1 精度 (7s) | 受端 $i_{d2}$ | CS1 / CS2 | MAPE0/1/2: 0.0250%/0.0240%/0.0277% | $i_{abc1}, i_{abc2}$ 波形重合 | [pdf:p14 Figs. 23–26] |
| 案例 1 效率 (0.5s) | 每侧 4 台 MMC | CS1: 4833 min | 单核 5.01 min；多核 9.49 min | 相对 CS1：964× / 509× | [pdf:p15 Sec. VII-B] |
| 案例 1 效率 (0.5s) | 每侧 32 台 MMC | CS2: 264.89 min | 单核 32.52 min；多核 12.19 min | 相对 CS2：8.14× / 21.73× | [pdf:p15 Sec. VII-B] |
| 案例 2 精度 (7s) | $u_{dc}$ / $u_{pv}$（1 站=2 套） | CS1 / CS2 | $u_{dc}$: 0.0212%/0.0183%/0.0086%；$u_{pv}$: 0.0249%/0.0241%/0.0146% | 含 10 kHz 纹波放大 | [pdf:p17 Figs. 35–36] |
| 案例 2 效率 (0.5s) | 4 座电站（8 套） | CS1: 871 min | 单核 2.61 min；多核 2.54 min | 相对 CS1：333.71× / 342.91× | [pdf:p18 Sec. VIII-B] |
| 案例 2 效率 (0.5s) | 32 座电站（64 套） | CS2: 291.25 min | 单核 18.23 min；多核 3.79 min | 相对 CS2：15.97× / 76.84× | [pdf:p18 Sec. VIII-B] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页码 | 章节与核心图表/公式 | 何时值得回查 |
| --- | --- | --- |
| [pdf:p1] | 首页元信息、Abstract、Sec. I | 核对卷期页码（Vol. 40, No. 11, pp. 16790–16808）与问题动机 |
| [pdf:p2] | Sec. II；Fig. 1–3（电路/连接分区与分网树） | 查分区定义、开放/封闭耦合与 MMC 分网树 |
| [pdf:p3] | Sec. II-C、III-A；Fig. 4；Eq. (1)–(7) | 查戴维南/诺顿上推示意及节点置换分块 |
| [pdf:p4] | Sec. III-A–III-C；Fig. 5；Eq. (8)–(12) | 查电路分区混合等值矩阵 $B_j, G_j$ 与 $P_j, Q_j$ |
| [pdf:p5] | Sec. III-C、IV-A；Fig. 6；Eq. (13)–(19) | 查封闭置换 $C_k$ 及 Eq. (19) 下标印刷差异 |
| [pdf:p6] | Sec. IV-B–IV-C；Fig. 7–9；Eq. (20)–(26) | 查开放耦合逆变换、视角重排 $S_k$ 与混合式 |
| [pdf:p7] | Sec. IV-D–IV-E；Fig. 10–11；Eq. (27)–(29) | 查连接分区 $P_k, Q_k$ 及多层递归总框图 |
| [pdf:p8] | Sec. IV-E、V、VI-A；Eq. (30)–(36) | 查回代公式、根分区直接求解与剥叶法 |
| [pdf:p9] | Sec. VI-A–VI-B；Fig. 12–14（沙漏模型） | 查剥叶、香槟塔及沙漏分批图解 |
| [pdf:p10] | Sec. VI-B–VI-C；Fig. 15（批量队列） | 查区域折叠、MKL 批量 BLAS 函数与四阶段流程 |
| [pdf:p11] | Fig. 16（程序总流程图，步 ①–⑫） | 查电路/控制双沙漏循环与同步点 |
| [pdf:p12] | Sec. VI-C、VII；Fig. 17；Table I–II | 查 OpenMP 说明与案例 1 完整参数表 |
| [pdf:p13] | Sec. VII-A；Fig. 18–22；Eq. (37) | 查案例 1 拓扑、MAHE/HMAHE 对比与 $u_{\text{bus}}$ MAPE |
| [pdf:p14] | Sec. VII-A–VII-B；Fig. 23–27 | 查案例 1 全部波形、MAPE 与 1–32 台耗时曲线 |
| [pdf:p15] | Sec. VII-B、VIII；Fig. 28；Table III | 查案例 1 耗时/加速比数据与案例 2 电路参数表 |
| [pdf:p16] | Sec. VIII–VIII-A；Table IV；Fig. 29–32 | 查案例 2 控制参数表、拓扑与沙漏图 |
| [pdf:p17] | Sec. VIII-A–VIII-B；Fig. 33–37 | 查案例 2 波形及 $u_{dc}, u_{pv}$ 的 MAPE 值 |
| [pdf:p18] | Sec. VIII-B、IX；Fig. 38–39；Ref. [1]–[12] | 查案例 2 耗时/加速比数据与全文结论 |
| [pdf:p19] | Ref. [13]–[30]、六位作者简介 | 查前作 [20][21] 等参考文献与作者信息 |
