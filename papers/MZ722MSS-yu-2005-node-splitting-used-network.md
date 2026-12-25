# Node-splitting Approach Used for Network Partition and Parallel Processing in Electromagnetic Transient Simulation

**作者**：Chengyan Yue, Xiaoxin Zhou, Ruomei Li
**出处**：2004 International Conference on Power System Technology - POWERCON 2004
**年份**：2004
**DOI**：10.1109/icpst.2004.1460032
**Zotero key**：MZ722MSS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力系统闭环实时仿真（继电保护、HVDC 控制器测试等）中，EMTP/EMTDC 为离线程序，TNA 规模受限，早期 DSP/工作站数字仿真器成本高、规模小 [pdf:p1 Sec. I]。既有加速法各有短板：预存全开关组合 $[G]^{-1}$ 在多开关系统中不可行；长输电线行波解耦法并行效率高但受长线位置约束；MATE（结合 MNA 与多节点戴维南等值）仍须撕裂边界集中参数元件 [pdf:p1–p2 Sec. II]。
- **节点分裂法机制**：基于 MATE 思路，将子系统间任意边界母线分裂为两个同电位点，引入联络电流 $i_\alpha,i_\beta,i_\gamma$ 与 0/1 关联矩阵 $p_{AB}$ 等建立各子系统节点方程，联立边界等电位约束并消去节点电压，得到联络电流对称缩减方程 [pdf:p2–p3 Sec. III, Figs. 1–2, Eqs. (1)–(8)]。单步求解先串行求联络电流，再代回各子系统并行求解电压 [pdf:p3 Sec. III]。
- **混合策略与平台**：因求联络电流含串行步骤、增加通信量并拉低效率，作者提出混合策略——有长输电线处优先长线解耦，无长线处采用节点分裂法；已实现于中国电科院（CEPRI）基于 Linux PC Cluster 的实时仿真器 ADPSS [pdf:p3 Sec. III]。
- **验证边界与实测结论**：
  - 仅在改进 IEEE 14 节点系统（16 母线、48 三相节点、50 μs 步长、10 s 暂态）上验证 1/2/4 进程仿真 [pdf:p3–p5 Sec. IV]。
  - 串行（13.87 s）及 Ethernet 均未达 10 s 实时限（Ethernet 4 子系统慢于串行）；Myrinet 4 子系统下仅长线解耦与混合法低于 50 μs/步，纯节点分裂法既非实时亦慢于串行；子系统由 2 增至 4 时 Myrinet 并行效率由 80% 降至 45% [pdf:p5 Sec. IV-B, Tables I–II]。
- **作者声称与未报告项**：
  - 作者称全部 3 种算例（5 种情形）中母线电压、发电机电功率、功角及角速度 4 组量的串并行结果“完全相同”，但仅给出电功率与 Bus6/11 A 相电压波形叠加图，未提供功角/角速度图或定量误差（如最大误差、RMSE），图注亦未指明 Parallel 曲线对应的分网版本 [pdf:p4 Sec. IV-A, Figs. 4–5]。
  - 原文未报告：避免直接求 $G^{-1}$ 构造 Eq. (8) 的具体推导（受篇幅所限未展开）[pdf:p3 Sec. III]；开关或故障致导纳变化时的矩阵更新机制与开销；CPU 型号、核数、内存、通信库与带宽；算例线路长度与参数；Case 2 分网算法；Table I 表题未注通信介质（由 7.71 s 对应 Table II 可知为 Myrinet）；Table II 4 子系统列未明文标出对应纯长线解耦，亦未单列节点分裂与混合法在 Ethernet 下的耗时 [pdf:p3–p5 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式（三子系统 A、B、C 与边界母线 $[\alpha],[\beta],[\gamma]$）

- **子系统方程** [pdf:p3 Eqs. (1)–(3)]：$G_A V_A+p_{AB}i_\alpha-p_{AC}i_\gamma=h_A\ (1)$，$G_B V_B-p_{BA}i_\alpha+p_{BC}i_\beta=h_B\ (2)$，$G_C V_C+p_{CA}i_\gamma-p_{CB}i_\beta=h_C\ (3)$。其中 $G$ 为电导矩阵，$V$ 为电压向量（原文称 voltage phasors），$h$ 为等效电流源，$p$ 为 0/1 关联矩阵 [pdf:p3 Sec. III]。
- **等电位约束** [pdf:p3 Eqs. (4)–(6)]：$p_{AB}^T V_A=p_{BA}^T V_B\ (4)$，$p_{BC}^T V_B=p_{CB}^T V_C\ (5)$，$p_{CA}^T V_C=p_{AC}^T V_A\ (6)$。
- **增广与缩减方程** [pdf:p3 Eqs. (7)–(8)]：联立 (1)–(6) 为对称分块方程 (7) 并消去电压得对称缩减方程 (8)：
  $$\begin{bmatrix}p_{AB}^T G_A^{-1}p_{AB}+p_{BA}^T G_B^{-1}p_{BA}&-p_{BA}^T G_B^{-1}p_{BC}&-p_{AB}^T G_A^{-1}p_{AC}\\ -p_{BC}^T G_B^{-1}p_{BA}&p_{BC}^T G_B^{-1}p_{BC}+p_{CB}^T G_C^{-1}p_{CB}&-p_{CB}^T G_C^{-1}p_{CA}\\ -p_{AC}^T G_A^{-1}p_{AB}&-p_{CA}^T G_C^{-1}p_{CB}&p_{AC}^T G_A^{-1}p_{AC}+p_{CA}^T G_C^{-1}p_{CA}\end{bmatrix}\begin{bmatrix}i_\alpha\\ i_\beta\\ i_\gamma\end{bmatrix}=\begin{bmatrix}p_{AB}^T G_A^{-1}h_A-p_{BA}^T G_B^{-1}h_B\\ p_{BC}^T G_B^{-1}h_B-p_{CB}^T G_C^{-1}h_C\\ p_{CA}^T G_C^{-1}h_C-p_{AC}^T G_A^{-1}h_A\end{bmatrix}\ (8)$$
- **并行指标** [pdf:p5 Eqs. (9)–(10)]：加速比 $S(p)=T_{\text{1 CPU}}/T_{p\text{ proc}}$；并行效率 $E(p)=[S(p)/p]\times 100\%$。

### 实验配置与基准算例 [pdf:p3–p4 Sec. III–IV, Fig. 3]

- **平台**：ADPSS（PC Cluster、Linux、节点 CPU 2.1 GHz、Myrinet / Ethernet）。
- **算例**：基于 IEEE 14 节点系统 [10] 删除 Bus2–3、Bus2–4、Bus4–5 线，新增 Bus15（连 Bus6）与 Bus16（连 Bus9），调 Bus3/4 负荷与稳态；共 48（16×3）节点、48（16×3）支路、5 电源（Bus1 恒压源，Bus2/3/6/8 详细 Park 发电机）、3 变压器、12 负荷；5 条线（Bus6–15、7–9、9–16、10–11、13–14）为分布参数模型，余 11 条为 PI 模型。
- **工况**：Bus5 三相接地故障 0.1 s（波形显示约 3.0–3.1 s），步长 50 μs，总时长 10 s（200,000 步）。**Case 1**：串行；**Case 2**：沿 Fig. 3 线 "A" 分 2 子系统；**Case 3**：沿三条虚线 "B" 分 4 子系统，含 3 版本：① 仅长线解耦（Bus10–11、13–14、6–15、7–9、9–16）、② 仅节点分裂（Bus6、11、13、9）、③ 混合法（节点分裂 Bus6 + 其余 4 条长线解耦）。

### 核心量化表（10 s 暂态、步长 50 μs）

**Table I：Case 3（4 子系统）三种并行方法耗时对比**（Myrinet）[pdf:p5 Table I]

| 并行方法 | 总耗时 | 单步平均耗时 |
|---|---|---|
| Long transmission line decoupling | 7.71 s | 38.55 μs |
| Node-splitting | 17.62 s | 88.1 μs |
| Mixed method | 8.81 s | 44.05 μs |

**Table II：跨通信网络与子系统数耗时及 Myrinet 并行性能**（4 子系统 Myrinet 7.71 s 对应长线解耦）[pdf:p5 Table II]

| 通信 / 指标 | Serial (Case 1) | 2 Subsystems (Case 2) | 4 Subsystems (Case 3) |
|---|---|---|---|
| Ethernet | 13.87 s | 11.24 s | 23.996 s |
| Myrinet | 13.87 s | 8.667 s | 7.71 s |
| Speedup (Myrinet) | 未单列 | 1.6 | 1.8 |
| Efficiency (Myrinet) | 未单列 | 80% | 45% |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节 | 资产 | 核心内容 | 建议直看原页图场景 |
|---|---|---|---|---|
| [pdf:p1] | Title, Sec. I–II | 无 | 题名、CEPRI 作者、POWERCON 2004 出处；实时仿真背景与三类加速法 | 核对首页题录与背景引文 |
| [pdf:p2] | Sec. II–III | Figs. 1–2 | 预存 $[G]^{-1}$、DIAKOPTICS、长线解耦与 MATE；三子系统边界与节点分裂图 | 核对 Fig. 2 联络电流方向与下标 |
| [pdf:p3] | Sec. III–IV | Eqs. (1)–(8) | 节点分裂方程与缩减方程 (8)；混合策略与 ADPSS；改进 14 节点修改 | **强建议**：文本层缺 Eqs. (7)–(8)，需看原图核对矩阵 |
| [pdf:p4] | Sec. IV | Figs. 3–5 | 改进 14 节点单线图及线 A/B；4 台机 $P_e$ 与 Bus6/11 电压对比曲线 | 核对 Fig. 3 切分位置及波形标度 |
| [pdf:p5] | Sec. IV–VII | Eqs. (9)–(10), Tables I–II | 加速比/效率、Table I–II 计时与效率、结论、10 篇文献与作者简介 | **强建议**：文本层表错位丢列，需看原图核对数值 |
| [pdf:p6] | Sec. VII | 无 | Xiaoxin Zhou 简介收尾与 Ruomei Li 完整简介（余页空白） | 仅核查作者背景时查看 |
