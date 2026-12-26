# Research on Multi-CPU Cluster Modeling and Real-Time Simulation Analysis of High Proportion Active Distribution Network

**作者**：Keyan Liu, Wanxing Sheng, Dingyu Chen, Songhuai Du, Hua Ye, Juan Su, Yonghua Zhang
**出处**：2017 IEEE 3rd International Conference on Control Science and Systems Engineering (CCSSE), pp. 426–434
**年份**：2017
**DOI**：10.1109/ccsse.2017.8087972
**Zotero key**：YJM2PAT2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例风-光-储（Wind-PV-ES）接入配电网后紧耦合、多节点且含多时间尺度非线性开关，普通 PC 仿真慢、易崩溃且整定困难 [pdf:p1 Sec. I]。本文基于多核 CPU 集群细粒度实时仿真平台，研究网络与控制解耦建模及并行实时仿真 [pdf:p1 Abstract]。
- **方法机制**：
  1. **风-光-储双层建模**：建双馈风机（DFIG）、单二极管光伏与储能电池模型，各 DG 均分为本体控制与并网变流器控制两子系统 [pdf:p2–p3 Sec. II-A]。DFIG 含转速/桨距角控制（常规 0°）与转子/网侧变流器控制（网侧 $Q_{ref}=0$）[pdf:p2] [pdf:p7 Fig. 4]；光伏含 MPPT 与 PLL 外环功率/内环电流控制（常取 $Q_{conv}=0$）[pdf:p2] [pdf:p7 Fig. 5]；储能含电池监测与 U/F 内外环控制 [pdf:p2–p3] [pdf:p8 Fig. 6]。
  2. **分布式参数解耦与分区**：自变电站拆分各馈线并分离电气与控制系统，经行列变换得分块状态方程 [pdf:p3 Eq. (5)–(6)]；用分布式参数模型（支路 $Z_c+R/4$ 与历史注入电流源）将步长末数据交换时延对应至波传播时延 $\tau$，按负载均衡分配至多核并行计算 [pdf:p1] [pdf:p3 Fig. 1]。
  3. **实时编译运行**：在 MATLAB/Simulink 与 SimPowerSystems 建定步长模型，编译下载至 X86 多核目标机执行，机间以 1394 FireWire 或共享内存通信并带 I/O 接口 [pdf:p3 Sec. III]。
- **精确边界条件**：
  - **已验证范围**：8 核 CPU 集群（7 计算核 + 1 通信核）在 50 μs 步长下完成三组零超时场景——IEEE 33 节点接 DG（3 核）、风-光-储微网（4 核）、IEEE 33 节点接多光伏-风机-储能（7 核）[pdf:p4 Table I–III]；对比离线 Simulink 的 0–12 s 并网多暂态及 0–2 s 离网转准同期并网切换 [pdf:p5–p6 Fig. 2–3]。
  - **显式前置条件**：须用定步长求解器 [pdf:p3 Sec. III]。原文指出配电网短线波传播时延小于经典步长，短线直接用分布式参数模块做多核分发受限，且会在同期检测中引入未消除的传输时延误差 [pdf:p3 Sec. II-B] [pdf:p6 Sec. IV-B]。
  - **未涵盖或未报告**：未报告 CPU 型号、内存、商用平台名、积分算法、变流器开关级/平均化假设及网络与 DG 电气/控制参数 [pdf:p2–p4]；未给短线解耦参数规则或时延校正公式 [pdf:p3] [pdf:p6]；虽提及单核与多核对比 [pdf:p6]，未报告单核耗时与加速比；未做外接控保或功放实机 HIL 测试 [pdf:p1] [pdf:p3]。

## 2. 关键公式、实验配置与核心量化表

- **光伏 $U\text{-}I$ 式** [pdf:p2 Eq. (1)–(2)]：$I=N_P^{PV}I_{sc}\{1-C_1[\exp((U-dU)/(C_2N_s^{PV}U_{oc}))-1]\}+dI$；$C_1=(1-I_m/I_{sc})\exp(-U_m/(C_2U_{oc}))$，$C_2=(U_m/U_{oc}-1)/\ln(1-I_m/I_{sc})$，$T_c=T_a+t_cG$，$dI=-\alpha(G/G_{ref})(T_c-T_{ref})+(G/G_{ref}-1)N_P^{PV}I_{sc}$，$dU=\beta dT-R_sdI$（$U_{oc},I_{sc},U_m,I_m$ 为组件电参量，$\alpha,\beta,t_c$ 为温变系数，$G,T_a,R_s,N_s^{PV},N_p^{PV}$ 为辐照/环温/串阻/串并联数；未单列 $T_c,T_{ref},G_{ref},dT$）。
- **储能电动势与 SOC** [pdf:p2 Eq. (3)–(4)]：$E=N_s^{ES}E_0-\frac{K\cdot SOC}{SOC-N_s^{ES}Q_n\int_0^t i(\tau)d\tau}+A\exp(-B\int_0^t i(\tau)d\tau+C_p)$，$SOC=\frac{N_s^{ES}N_P^{ES}Q_n-\int_0^t i(\tau)d\tau}{N_s^{ES}N_P^{ES}Q_n}\times 100\%$，$C_P=C_t(T_b-25)$（$E,E_0,K,C_t,A,B,Q_n,i,T_b,N_s^{ES},N_p^{ES}$ 为电动势/极化/容量/温度/串并联参数）。
- **解耦状态式与注入电流** [pdf:p3 Eq. (5)–(7)]：$\frac{dx}{dt}=Ax+Bu$ 分块（原稿 Eq. (6) 印作状态阵 $\mathrm{diag}(A,B)$、输入阵 $\mathrm{diag}(B_1,B_2)$，正文误称 Eq. (1) 转 Eq. (5)）；$I_{m(t-\tau)}(t)=\frac{-Z_c}{(Z_c+R/4)^2}[v_m(t-\tau)-(Z_c-R/4)i_{km}(t-\tau)]-\frac{R/4}{(Z_c+R/4)^2}[v_k(t-\tau)-(Z_c-R/4)i_{km}(t-\tau)]$（$\tau,Z_c,R$ 为波传播时延/特性阻抗/电阻）[pdf:p3 Fig. 1]。
- **平台配置**：X86 目标机（>3.0 GHz，8 核含 1 通信核，1394 FireWire/共享内存，最短步长 20 μs），Simulink/SimPowerSystems 建模，实测步长 50 μs，离线 Simulink 为基准 [pdf:p3–p6]。

| 表源 [pdf:p4] | 分区（Over-runs=0） | CPU 占用 | max/min (μs) | 原文注记 |
|---|---|---:|---:|---|
| Table I (3 核) | IEEE 33 节点网 | 15.36% | 40.86/7.11 | 正文称最大 40、差 33 μs [pdf:p5] |
| Table I | 电气 / 控制系统 | 4.58% / 5.86% | 3.18/2.09；15.13/2.79 | 电气差约 1 μs [pdf:p5] |
| Table II (4 核) | 双馈风机 | 29.71% | 23.62/4.67 | 正文称差约 21 μs [pdf:p5] |
| Table II | 储能 / 光伏 / 微网 | 9.56% / 8.35% / 2.31% | 12.24/3.94；12.55/3.59；3.62/0.99 | 微网占用最低 |
| Table III (7 核) | IEEE 33 主馈线 | 16.54% | 27.21/3.55 | 主馈线 |
| Table III | 光伏与部分馈线(×4) | 21.66% / 69.29% / 29.43% / 9.24% | 23.91/4.26；47.67/6.80；43.47/7.11；12.79/4.13 | 最高 69.29%（正文写 69.28%），因断路器与过零检测 [pdf:p4] |
| Table III | 储能 / 双馈风机 | 13.99% / 26.79% | 14.26/3.64；25.30/2.16 | 风机差 23.14 μs |

- **精度与偏差** [pdf:p6 Sec. IV-B]：风-光-储并网稳态误差 $\le 1\%$；光伏三相电压约 1 p.u.，多核现略超 1 毛刺；风电与储能暂态局部幅值超 Simulink（原文称“最大超过 1”，误差较大）；DG 离网转并网同期检测中 Simulink 于 1.2 s 合闸，多核延至 1.5 s 后 [pdf:p6 Fig. 3(c)]。
- **原稿微差**：[pdf:p3 Sec. III] 首段称 QNX、次段称 Linux；[pdf:p2–p3] 将 DFIG/PV/ES 控制图错引为 Fig. 3/4/5，实对应 [pdf:p7 Fig. 4–5] 与 [pdf:p8 Fig. 6]；[pdf:p4 Table II–III] 储能印作 `Energy Energy Storage`；[pdf:p8 Sec. V] 结论首句含无关残句（direct AC-AC converter for electronic power transformer...）。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 页面内容概述 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Abstract、Sec. I | 元数据、会议版权、配电网仿真瓶颈综述 | 核对作者/出处与背景界定 |
| [pdf:p2] | Sec. II-A、Eq. (1)–(4) | DFIG/PV/ES 控制与光伏/储能数学公式 | 复核 Eq. (1)–(4) 与 Eq. (3) 分母 |
| [pdf:p3] | Sec. II-B、Fig. 1、Eq. (5)–(7)、Sec. III | 分块状态式、含中文“开关”解耦图、注入电流与平台 | 查 Fig. 1 接线、Eq. (7) 与 OS 口径 |
| [pdf:p4] | Sec. IV-A、Table I–III | 50 μs 步长三场景 3/4/7 分区占用与耗时表 | 引用跨栏 Table III 原始数据 |
| [pdf:p5] | Sec. IV-A 尾、IV-B 头、Fig. 2(a)–(f) | 0–12 s 风-光-储并网多核与 Simulink 波形 | 查启动振荡、电压毛刺与量纲 |
| [pdf:p6] | Fig. 3(a)–(e)、Sec. IV-B 讨论 | 0–2 s DG 离网转并网对比波形与误差归因 | 查 Fig. 3(c) 1.2 s vs 1.5 s 偏移 |
| [pdf:p7] | Fig. 4、Fig. 5 | DFIG 与光伏整体控制框图（红框划分子系统） | 核对一次拓扑与控制信号流向 |
| [pdf:p8] | Fig. 6、Sec. V、Acknowledgment、Ref. [1]–[11] | 储能控制框图、结论（含残句）、基金号与前 11 文献 | 核储能控制、残句与资助编号 |
| [pdf:p9] | References [11]（续）–[19] | 其余参考文献（OPAL-RT/COTS 及 DG 建模） | 追溯实时仿真器与 DG 建模出处 |
