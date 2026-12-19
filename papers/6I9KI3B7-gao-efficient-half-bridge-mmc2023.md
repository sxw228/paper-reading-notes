# An Efficient Half-Bridge MMC Model for EMTP-Type Simulation Based on Hybrid Numerical Integration

**作者**：Shilin Gao, Ying Chen, Yankan Song, Zhitong Yu, Yenan Wang
**出处**：IEEE Transactions on Power Systems, vol. 39, no. 1, pp. 1162–1177, Jan. 2024（在线 2023-03-28）
**年份**：2024
**DOI**：10.1109/TPWRS.2023.3262584
**Zotero key**：6I9KI3B7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：含 MMC 电网离线 EMTP 仿真有两瓶颈：① 开关众多推高节点维数；② 传统戴维南等效（TE）模型虽将桥臂化为单支路，但子模块（SM）投切致电导时变，引发主网矩阵频繁 LU 分解 [pdf:p1–p2 I–II-A]。既有 LIM-EMTP 混合法未含临界阻尼调整（CDA），难抑开关与故障振荡 [pdf:p2 I]。
- **方法机制**：开关用两值电阻（R_on/R_off）建模且设 R_onT=R_onD=R_on，覆盖半桥 SM（HBSM）三态：① 单通（R_off→∞，上通 k_1^i=1 接入电容，下通旁路），R_eq1=N·R_on [pdf:p3–p4 Eq. (1)–(4)]；② 双通（n_2 个，k_2^i=1），化简为 R_on/2 与 v_ci/2 [pdf:p4 Fig. 4, Eq. (5)–(10)]；③ 零通/双断（n_0 个，k_2^i=1），两支路同为 R_off 不可忽略，化简为 R_off/2 与 v_ci/2 [pdf:p4–p5 Fig. 5, Eq. (11)–(15)]。电感方程端口量用梯形法、电容项用中点法（取 t−Δt/2），化为二节点诺顿电路；电导 G 不含 K_1，单通下恒定免去频繁 LU 分解 [pdf:p5 Eq. (22)–(25)]；各 SM 电容按中点法由 t−Δt/2 显式推至 t+Δt/2，与桥臂电流以 Δt/2 蛙跳解耦且独立 [pdf:p6 II-E, III-A]。任一元件电导变化时触发两半步后向欧拉 CDA 抑振后回常规步 [pdf:p6–p7 Fig. 6–7, Eq. (32)–(37)]。
- **精确边界与未报告项**：仅适用于 HBSM-MMC；G 恒定依赖 R_onT=R_onD 与全单通，否则 G 仍变 [pdf:p4–p6 II-C–D]；双通求 i_1i(t) 用 v_ci(t−Δt/2) 近似 v_ci(t) [pdf:p6 Eq. (28)–(29)]。算例全在 C++ 桌面端 CloudPSS（i7/32 GB）离线运行 [pdf:p8 IV] [pdf:p12 IV-B1]；分布线分网变小、控制远超电气网（CIGRE 193 电/>1.5 万控节点）或 SM 数增高抬升控制占比时加速比下降 [pdf:p12–p13 IV-B]。稳定性仅定性关联 Δt 与较大 C_sm/L_0，未推步长上界；CDA 后仍振荡建议桥臂电感并大电阻 [pdf:p9 IV-A2]。未报告：R_off 数值、波形定量误差（仅报 MMC2 效率）、单/十 SM 载波频率、i7 型号/线程数、网/控分项耗时 [pdf:p8–p15 IV, App. C–D]。
- **源 PDF 微差**：① Table I 印作 Two legs ON（D1=1,D2=0,v_c>0）、Zero legs ON（D1=0,D2=1），与正文（双通 D1/D2 同通且 v_c<0、零通双断）不符 [pdf:p3 Table I, II-B]；② Eq. (14) 减项印 (N−n_2−n_0)R_on，Eq. (21)/(A10) 中 R_Norton 首项印 Δt/(2L_0) [pdf:p5 Eq. (14), (21)] [pdf:p14 Eq. (A10)]；③ Fig. 6 底部 t<t_max? 的 Y 指向 end [pdf:p6 Fig. 6] [pdf:p7 III-B]；④ Fig. 18 印 C-side [pdf:p10 Fig. 18]；Fig. 19–20 图注 (a)/(b) 与纵轴对调 [pdf:p11 Fig. 19–20]；CIGRE 站 3 阶跃正文 −500→−400 MW、Fig. 22 图注 −500→400 MW、曲线 +500→+400 MW [pdf:p11 IV-A4] [pdf:p12 Fig. 22]。

## 2. 关键公式、实验配置与核心量化表

- **桥臂诺顿** [pdf:p5 Eq. (16), (23)–(25)]：L0·di_arm/dt = v_arm−R_eq·i_arm−K1·v_c−K2·v_ceq（v_ceqi=v_ci/2）；常规步 i_arm(t)=G·v_arm(t)+i_hist(t)，G=Δt/(2L0+R_eq·Δt)，i_hist(t)=G·v_arm(t−Δt)+[(2L0−R_eq·Δt)/(2L0+R_eq·Δt)]·i_arm(t−Δt)−2G·[K1·v_c(t−Δt/2)+K2·v_ceq(t−Δt/2)]。
- **电容更新** [pdf:p6 Eq. (27)–(31)]：上通 v_ci(t+Δt/2)=v_ci(t−Δt/2)+(Δt/C_smi)·i_arm(t)；下通/零通不变；双通先求 i_1i(t)=0.5·[v_ci(t−Δt/2)/R_on−i_arm(t)]，再减 (Δt/C_smi)·i_1i(t)。
- **CDA 半步** [pdf:p7 Eq. (32)–(37)]：两半步沿用同形 G；第一半步 i_hist(t−Δt/2)=[2L0/(2L0+R_eq·Δt)]·i_arm(t−Δt)−G·[K1·v_c(t−Δt/2)+K2·v_ceq(t−Δt/2)]，第二半步首项换 i_arm(t−Δt/2)。

**表 1：5 组算例配置与核心实测**（CloudPSS，默认 Δt=10 μs，基线 TE [16]）[pdf:p8–p15 Sec. IV]

| 算例与页码 | 规模与参数 | 工况与实测事实 |
|---|---|---|
| 单 HBSM [pdf:p8–p9] | 1 kV，L0=10 mH，C=1 mF，R_on=5 mΩ，d=0.5 | 0.05 s 闭锁（0.0827–0.0846 s 零通，忽略失真）；0.11 s 断 S，CDA 消振 |
| 10-HBSM [pdf:p8–p9] | 2 kV，N=10，L0=10 mH，C=1 mF，R_on=5 mΩ | 0.017–0.025 s 双通（忽略失真）；0.11 s 断 S，CDA 消 Bus 1 振荡 |
| 两端 HVDC [pdf:p10–p11] [pdf:p14] | 1000 MVA，640 kV，N=76，L0=50 mH，C=2.8 mF | 零充 0.08 s 解锁（20 万步 G 变 159 次，恒定 **99.9205%**）；初压 8.421 kV 恒定 **100%**；效率 TE **98.988%** vs 所提 **98.999%**；50/100 μs 吻合 1 μs |
| CIGRE 四端 [pdf:p11–p13] [pdf:p15] | 4 站 400 kV（800/1200/800/200 MW），N=200；193 电/>1.5 万控节点 | 1.5 s 站 3 阶跃，各站有功与站 1 直流电压吻合 TE、复现下垂压降 |
| 西南电网 [pdf:p11–p13] | 10,594 单相节点（134 机/1442 线/1124 变/1676 负荷 + MMC），无解耦 | 1.5–1.55 s ZM 母线 C 相接地，**4 次 CDA 半步**（无 CDA 不可仿），吻合 TE |

**表 2：CPU 耗时与加速比**（i7/32 GB，10 μs，3 s）[pdf:p12 Table IV]

| 系统 | TE (s) | 所提 (s) | Speedup |
|---|---:|---:|---:|
| 两端 HVDC | 44.29 | 29.12 | 1.52 |
| 四端 HVDC | 184.41 | 158.62 | 1.16 |
| 大规模电网 | 2688.23 | 274.65 | 9.79 |

**表 3：两端 HVDC 不同 SM 数耗时 (s)**（10 μs，原表未单列加速比）[pdf:p13 Table V]

| 模型 | N=30 | N=50 | N=76 | N=100 | N=120 |
|---|---:|---:|---:|---:|---:|
| TE | 30.64 | 36.47 | 44.29 | 52.38 | 61.03 |
| 所提 | 17.08 | 22.31 | 29.12 | 36.93 | 45.46 |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位与回查要点 |
|---:|---|
| [pdf:p1] | 首页/I：元数据、DOI、离线 EMT 两瓶颈 |
| [pdf:p2] | I–II-B：LIM 综述、[25] 缺 CDA、三贡献 |
| [pdf:p3] | Fig. 1–3/Table I/Eq. (1)–(4)：MMC/HBSM 拓扑、Table I 微差 |
| [pdf:p4] | Fig. 4–5/Eq. (5)–(12)：双通/零通诺顿推导、R_onT=R_onD |
| [pdf:p5] | II-D/Eq. (13)–(25)：核心推导（时变 vs 恒电导诺顿） |
| [pdf:p6] | II-E–III-B/Fig. 6：三态电容更新、蛙跳与主流程图 |
| [pdf:p7] | III-C–D/Fig. 7/Eq. (32)–(37)：CDA 两半步公式与流程 |
| [pdf:p8] | IV-A1–A2/Fig. 8–10/Table II：CloudPSS、单 SM 参数/波形 |
| [pdf:p9] | IV-A2/Fig. 11–14/Table III：有无 CDA 振荡、10-SM/稳定性 |
| [pdf:p10] | IV-A3/Fig. 15–18：两端拓扑、99.9205% 恒定与纹波 |
| [pdf:p11] | IV-A3–A5/Fig. 19–21：效率 98.988%/98.999%、50/100 μs |
| [pdf:p12] | IV-A5–B1/Fig. 22–23/Table IV：四端/西南网、4 次 CDA、Table IV |
| [pdf:p13] | IV-B–V/Fig. 24/Table V：故障波形、控制占比、Table V |
| [pdf:p14] | App. A–D/Fig. 25/Table VI：Eq. (A3)–(A10)、TE 图与两端参数 |
| [pdf:p15] | App. D/Table VII–VIII/Ref. [1]–[31]：CIGRE 参数、前 31 文献 |
| [pdf:p16] | Ref. [32]–[49]/作者简介：CloudPSS/PSASP/LIM 文献与履历 |
