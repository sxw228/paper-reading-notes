# Multi-rate State-Variable-Interfaced Decoupling Simulation Strategy for Large-Scale Power Electronics Systems

**作者**：Han Xu, Zhengming Zhao, Yangbin Zeng, Jialin Zheng, Bochen Shi, Weicheng Liu, Haoyu Wang, Wenhao Xie
**出处**：2023 IEEE Energy Conversion Congress and Exposition (ECCE)
**年份**：2023
**DOI**：10.1109/ecce53617.2023.10362779
**Zotero key**：PTBC8Z25
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：大规模电力电子仿真耗时源于高维状态空间单步计算代价高及两类点数激增机理：（1）变量变化率空间不均，单速率步长受最快变量制约；（2）大量开关引发密集离散开关事件，传统算法须在非光滑点全系统停步重启 [pdf:p1–p2 Sec. I, Sec. II-B]。既有延迟插入与多速率法常因接口低阶近似（如前向欧拉）而整体阶次低；原状态变量接口解耦法（SVID）虽借接口泰勒展开获高阶精度，仍为单速率架构 [pdf:p1–p2 Sec. I]。

**方法机制（MSVID）**：
1. **电容接口解耦**：沿用 SVID 分区策略，选取移除支路及节点后可令电路不连通的电容组成电容子系统（cap subsystems），其余划为普通子系统，以电容电压与子系统输出互为双向接口；接口不作步内常值假设，而以当前或历史高阶时间导数表征为时变源 [pdf:p2 Sec. II-A, Fig. 1]。
2. **异步多速率泰勒积分**：在线性系统下，相邻子系统交替传递 $r$ 阶接口导数，递推 $0$ 至 $p+1$ 阶状态导数 [pdf:p2–p3 Sec. II-B, Eq. (3)–(4)]。每步取当前时间最落后的最慢子系统 $i$，由相邻子系统上一时刻 $t_{\text{pre},j}$ 导数的泰勒近似估算 $t_{\text{cur},i}$ 处接口导数，按局部截断误差定局部步长 $\Delta t_{m,i}$ 并单独推进 [pdf:p3–p4 Sec. II-B, Eq. (5)–(7), Fig. 2]。该方法无需变化率先验知识，空间均匀时自动退化为单速率 [pdf:p4–p5 Sec. II-D]。
3. **图距离导数修正**：将子系统视作超节点、接口交换视作连边。若子系统 $i$ 于 $t_m$ 发生开关事件且与 $j$ 图距离为 $d(i,j)$，由式 (3)–(4) 归纳可得 $x_j^{(r)}(t_m^+)=x_j^{(r)}(t_m^-)$（$r=0,\dots,d(i,j)-1$），仅 $d(i,j)$ 阶及以上突变 [pdf:p3–p4 Fig. 3, Sec. II-C]。远离事件源的子系统无需全员停步，可保留未受影响阶次导数 [pdf:p4 Sec. II-C]。

**验证范围、前提与未报告项**：
- **验证范围与前提**：仅在 2 MW 四端口固态变压器（SST，87 子模块、554 开关，0.1 s）上作 PC 离线仿真，对比 SVID 与一款商业软件 [pdf:p4–p5 Table I, Sec. III]。导数递推基于线性系统假设；电感与电容虽均可分区，文中仅用电容分区 [pdf:p2 Sec. II-A–II-B]。
- **原文未报告项**：商业软件名称/版本/求解器；MSVID 与 SVID 实现语言、内存及是否并行；泰勒阶数 $p$ 取值；SST 元件参数、开关模型、开关频率、控制算法、总状态维数 $n$ 及子系统维数；定量误差指标（仅图 5 叠图并声明满足 1e-3 容限）；开关后导数修正与跨速率回退完整算法；多速率与导数修正消融拆解；Table I 商业软件最大步长 1e-3 与图 5/Sec. III-B 参考步长 1e-7 s 的对应关系 [pdf:p4–p5 Table I, Fig. 5, Sec. II-C, Sec. III-B]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与变量**（沿用原文符号）：
- **分区状态方程**（$1 \le i \le N_1$ 为普通子系统，$N_1+1 \le j \le N_1+N_2$ 为电容子系统）[pdf:p2 Eq. (1)–(2)]：
  $$x_i^{(1)}=A_i x_i+B_i u_i+\sum_{k\in N(i)}E_{i,k}v_k,\; y_i=C_i x_i+D_i u_i;\quad x_j^{(1)}=\sum_{k\in N(j)}E_{j,k}y_k,\; v_j=C_j x_j$$
  $x_i,x_j$ 为状态向量，$y_i,v_j$ 为接口变量，$N(\cdot)$ 为相邻下标集，$u_i$ 为输入，$A_i\text{–}E_{j,k}$ 为系统矩阵。
- **高阶导数递推**（对式 (1)–(2) 求 $r$ 阶导数，$r=0,\dots,p$）[pdf:p3 Eq. (3)–(4)]：
  $$x_i^{(r+1)}=A_i x_i^{(r)}+B_i u_i^{(r)}+\sum_{k\in N(i)}E_{i,k}v_k^{(r)},\; y_i^{(r)}=C_i x_i^{(r)}+D_i u_i^{(r)};\quad x_j^{(r+1)}=\sum_{k\in N(j)}E_{j,k}y_k^{(r)},\; v_j^{(r)}=C_j x_j^{(r)}$$
- **泰勒推进与步长估算**（式 (6) 按原文排印，未含 $1/(p+1)$ 次方根；$tol_i$ 为容限，单速率取全局最小 $\Delta t_m$）[pdf:p3 Eq. (5)–(6)]：
  $$x_i(t_{m+1})=x_i(t_m)+\sum_{k=1}^{p}x_i^{(k)}(t_m)\frac{(t_{m+1}-t_m)^k}{k!},\quad \Delta t_{m,i}=\frac{tol_i(p+1)!}{\|x_i^{(p+1)}\|_\infty}$$
- **异步接口导数近似**（$v_j^{(r)}$ 同理，无矩阵向量乘法）[pdf:p3 Eq. (7)]：
  $$y_j^{(r)}(t_{\text{cur},i})\approx \tilde{y}_j^{(r)}(t_{\text{cur},i})=\sum_{k=r}^{p}\frac{y_j^{(k)}(t_{\text{pre},j})(t_{\text{cur},i}-t_{\text{pre},j})^{k-r}}{(k-r)!},\quad j\in N(i)$$

**算例配置与图 5–6 观察**：
- **2 MW 四端口 SST**：经 20 kHz HF-AC Link 互联四端口——HVDC 10 kV（3×5 SMs PISO，15 SM，图 4 第三块印为 `HVDC 2`）、LVDC ±375 V（3×5 SMs PIPO，15 SM）、HVAC 10 kV（A/B/C 三相×14 SMs SIPO，42 SM）、LVAC 380 V（3×5 SMs PIPO，15 SM，接输出 a/b/c/n 的 LVAC Inverter），共 87 SM、554 开关 [pdf:p1 Abstract]、[pdf:p4 Fig. 4]、[pdf:p5 Sec. III-A]。
- **分区与平台**：解耦为 46 个电容子系统 + 25 个普通子系统（共 71 个）；运行于 3.1 GHz Intel Core i5-10500 CPU PC [pdf:p5 Sec. III-B]。
- **波形与点数对比**：图 5 对比 HVAC A 相电流 $i_{ga}$ 与 LVDC 输出电压 $u_{LD}$（0–0.1 s 及 0.05–0.05001 s 放大窗），三者吻合并满足 1e-3 相对误差容限（商业软件参考步长 1e-7 s）[pdf:p4 Fig. 5]、[pdf:p5 Sec. III-B]。图 6(a) 标明点数逐级约 ÷5、÷2；图 6(b) 示 71 子系统分布，MSVID 多数远低于单速率、仅少数快变子系统接近单速率 [pdf:p4 Fig. 6]、[pdf:p5 Sec. III-B]。

**核心量化结果（Table I）**[pdf:p4 Table I]：

| 指标 | MSVID | SVID | Commercial Software |
| :--- | :--- | :--- | :--- |
| 相对误差容限 | 1e-3 | 1e-3 | 1e-3 |
| 最大步长（表 I 原值，未标单位） | 1e-3 | 1e-3 | 1e-3（图 5/正文注参考为 1e-7 s） |
| 仿真时长 | 0.1 s | 0.1 s | 0.1 s |
| CPU 耗时 | 13.399 s | 44.589 s | 1 h 2 min |
| 归一化 CPU 耗时 | 1 | 3.33 | 277.61 |
| 计算点数（MSVID 为各子系统均值） | 17623 | 78571 | 179086 |
| 归一化计算点数 | 1 | 4.46 | 10.16 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 页面展示内容 | 建议直看原页图的场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | Title、Abstract、Sec. I（前） | 清华 8 位作者、ECCE 2023 页眉/基金号、仿真瓶颈及 SVID 局限 | 核对署名、通信作者标星与出版 DOI |
| [pdf:p2] | Sec. I（后）–II-B、Fig. 1、Eq. (1)–(2) | 3 点贡献、背靠背全桥经母线电容拆为 Subsystem 1/2 与 Cap system 1 图、状态方程 | 核对 Fig. 1 受控源接口连接及 Eq. (1)–(2) 下标 |
| [pdf:p3] | Sec. II-B（续）、Fig. 2–3、Eq. (3)–(7) | 单/多速率三阶段推进图、5 节点距离 $d=1\text{–}4$ 导数不变图、递推/推进/步长/近似式 | 核对 Fig. 2 步进时序、Fig. 3 距离判定及 Eq. (6)–(7) 排印 |
| [pdf:p4] | Sec. II-B（尾）–II-D（前）、Fig. 4–6、Table I | 2 MW 四端口 SST 拓扑与 4 类 SM/逆变器电路、效率表、$i_{ga}$/$u_{LD}$ 波形、点数柱状图 | 核对 Fig. 4 端口电压/SM 拓扑、Fig. 5 放大波形、Fig. 6(b) 分布与 Table I |
| [pdf:p5] | Sec. II-D（后）、Sec. III–V [1]–[12] | 无先验速率讨论、46+25 分区与 i5-10500 平台、`1e-7s` 参考步长、结论与 12 篇文献（[1] 重复） | 核对硬件平台、分区说明及文献 [5]–[12] 原引文 |
