# An Event-Driven Parallel Acceleration Real-Time Simulation for Power Electronic Systems Without Simulation Distortion in Circuit Partitioning

**作者**：Jialin Zheng, Zhengming Zhao, Yangbin Zeng, Shiqi Ji, and Liqiang Yuan
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 12, pp. 15626–15640
**年份**：2022
**DOI**：10.1109/TPEL.2022.3191877
**Zotero key**：BPS56KS3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高频大规模 PES HIL 须满足 $T_s\le T_c$ [pdf:p2 Eq.(1)]。FTS 以微秒/亚微秒步长采样异步 PWM，算量高且依赖 FPGA/GPU [pdf:p1–p3]；ADC 简化开关有虚拟损耗与参数敏感性 [pdf:p1]；LIM 改动态，常规储能显式解耦引入单步延迟致高频失真且仅适定步长 [pdf:p2]。

**方法机制**：
1. **ED-HIL**：每周期 $T_c$ 仅同步一次（sync-event）且调制波恒定，仿真器采样调制波并模拟载波比较预判全周期开关事件；兼容定/变/多频（$T_c,2T_c$），驱动变步长变阶数求解器（VES，限最高阶）[pdf:p3–p4 Fig.2–3]。
2. **PACP 分割与导数复用**：仅以直连变换器的并联电容或串联电感作耦合系统（不拆 LC 滤波器），受控源对偶解耦，不简化开关并结合半符号方程减矩阵更新 [pdf:p4–p5 Fig.4]，[pdf:p7]。分段按 LTI 递推 $0..p$ 阶导数、依 LTE 调步长与阶数，复用子系统输出导数与耦合状态导数互更，将耦合量作高阶时变处理，零额外算量消单步延迟失真 [pdf:p5–p7]。任一开关更新导数，子系统仅在本子系统开关时积分 [pdf:p6]，[pdf:p10]。
3. **MIMD 同步**：单 CPU 多核上，Process 0（Core 0）算耦合系统并调度，余核并行算子系统；原子锁两层同步（`r_start`/`r_end` 对齐导数阶次，`k_start`/`k_end` 按最慢核对齐步进）；子系统超核数时按状态数合并均衡负载 [pdf:p6–p8 Fig.5–6]。

**精确边界**：
- **已验证**：PC（i7-10700、16GB RAM、实时Linux）+ Zynq AC7Z035（~5Gb/s PCIe）跑 100kW 四端口 MMAB（32开关、20kHz）HIL，对照 DSIM、三端口软开关实物及 OP5700 [pdf:p8–p12]；并联三相两电平 DC/AC（PI）在 5kHz 达 1050 元件，周期 ≥40μs（≤25kHz）超商用 FPGA [pdf:p11–p13 Fig.14–15,Table II]。
- **显式限制**：需读调制波（可能小改微控制器）[pdf:p4]；PCIe 延迟 12–15μs，最高频限 50kHz（周期 ≥20μs），>50kHz 时 FPGA 更优 [pdf:p12–p13]；限单 CPU 共享内存 [pdf:p6]；加速比受拓扑制约，最重核超时须简化模型 [pdf:p13]；MMAB 忽略 HFT 杂散参数，未复现母线振荡 [pdf:p10–p11]。
- **未报告**：$p_{\max}$、LTE 容差、实时 Linux 版本、OP5700 步长与 FPGA 资源占比、DSIM 硬件与 Table I 误差基准；成本仅计芯片报价，不含整机与软件 [pdf:p4–p5]，[pdf:p8–p13]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：$T_s=M/v\le T_c, M=\sum_{i=1}^n m_i$ [pdf:p2–p3 Eq.(1)–(3)]；电容 $i_A-i_B=C\dot{x}_C$、电感 $v_A-v_B=L\dot{x}_L$，耦合 $w_i=w_j=x_k, w_k=y_{i,j}(\alpha)$ [pdf:p4–p5 Eq.(4)–(7),(13)]；递推 $x_k^{(r+1)}=G_k w_k^{(r)}$，$x_i^{(r+1)}=A_i x_i^{(r)}+B_i u_i^{(r)}+E_i w_i^{(r)}$，$y_i^{(r)}=C_i x_i^{(r)}+D_i u_i^{(r)}+F_i w_i^{(r)}$，复用 $w_i^{(r)}=x_k^{(r)}, w_k^{(r)}=y_i^{(r)}$ [pdf:p5–p6 Eq.(10)–(21)]；LTE $\varepsilon_k\approx\frac{x_n^{(p+1)}}{(p+1)!}\Delta t_n^{p+1}$ [pdf:p5 Eq.(19)]；积分原稿实印 $x(t_{n+1})=x(t_n)+\sum_{r=0}^p\frac{x_n^{(r)}}{r!}\Delta t_n^r$ 及同形式 $w_i(t_{n+1})$ [pdf:p5–p6 Eq.(14),(22)]。

**实验拓扑（Fig.7(a)、9、14 及 Table III–IV）**：MMAB 100 kW 四端口（单口 50 kW），8 H 桥 32 颗 SiC MOSFET（CAS120M12BM2）经 4 台 1:1 HFT（Ls=42 μH）接 20 kHz 母线，Coi=1 mF、Lg=2 μH [pdf:p8–p9]，[pdf:p13 Table IV]；4 个 Co 分 5 子系统（C1/3/4/5 各 1 外侧 H 桥，C2 含 4 高频 H 桥与 4 HFT）及耦合核 C6 [pdf:p9 Fig.9]。Table III（单位未单列，由图为 V）：I 3 s 负载突变（V1/3/4=700, V2=666.7）；II 三端口软开关（V1–3=500, d1..3=0.0/0.2/0.1）；III 功率分配（V1–4=700，电网口 30→40 kW、一负载口 10→20 kW、余两口 10 kW）[pdf:p10–p13]。规模基准：并联三相两电平 DC/AC（6 开关+三相电感+Vdc），规模计开关+电容+电感数 [pdf:p11–p12 Fig.14–15]。

**表 1：3 s 动态对比（Table I 原值；括号为 Fig.11(b) Min/Max，周期 50 us）** [pdf:p10–p11]

| 指标 | PACP(6 核) | DSIM(1 核) |
|---|---|---|
| Points | C1:400974;C2:542216;C3:449997;C4:400974;C5:449997;C6:542216 | 1056340 |
| Time/Cycle(us) | C1:10.5(5.6/16.2);C2:40.0(34.7/46.1);C3:10.8(5.2/14.9);C4:10.3(4.8/15.5);C5:9.6(7.8/13.8);C6:5.5(4.9/7.3) | 139.5(123.2/152.6) |
| Error(iLs5/Co1) | 5.48e-6 / 4.32e-5 | 1.30e-7 / 7.85e-5 |

**表 2：硬件成本与规模（Table II 原值及正文补充）** [pdf:p12–p13]

| 指标 | Proposed PACP | Commercial RT |
|---|---|---|
| Platform/Cost | CPU(i7-10700)/$323.00 | FPGA(Virtex7 485t)/$5,244.00 |
| Scale(5/20 kHz) | 1050 / 255 | 344(≤144 开关) / 225 |
| Max fs(kHz) | 50 | 100 |
| Adv./Disadv. | Larger Scale, Lower Cost | Higher Switching Freq. |

**原稿口径微差**：① 分区正文称 5 部分 5 核，Fig.9/Table I/Fig.11 为 6 核（含 C6）[pdf:p9–p11]；② Table II 报价 $323/$5,244（1/16，同摘要/结论），正文作 $300/$6000（20 倍）[pdf:p1]，[pdf:p11]，[pdf:p13]；③ Scenario II 移相比正文 0.1/0.3/0.2，Table III 为 0.0/0.2/0.1（相对差同）[pdf:p10]，[pdf:p13]；④ 正文称 Port 1/4 接交流源、控制器 Zynq AC7Z035 [pdf:p8]，Fig.7(a) 源在 Port-I/III、Fig.8 标 Zynq Ultrascale [pdf:p9]，Table III 末行名 Port III 符 V4 [pdf:p13]；⑤ Eq.(14)/(22) 实印 r=0，Fig.6(a) `Eq(1)-(6)` 错位，p6 现 `atomic clocks`、p8 现 `PTAC`，Fig.11(a) C2 柱高于 C6 而表同 542216 [pdf:p5–p8]，[pdf:p10–p11]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1–p2] | Sec.I–II,Fig.1 | 元数据、加速与失真综述、周期约束 | 核元数据与Fig.1(a) |
| [pdf:p3–p4] | Sec.II–III,Fig.2–4 | VES/FTS、变多频ED-HIL、分割电路 | 查多载波与Fig.4 |
| [pdf:p5–p6] | Sec.III–IV,Eq.7–22 | 耦合状态空间、LTI递推与导数复用 | 核推导与Eq.14/22 |
| [pdf:p7–p8] | Sec.IV–V,Fig.5–6 | 双层原子锁流程图、共享内存时序 | 核分支与Fig.6错位 |
| [pdf:p9] | Sec.V-B,Fig.7–9 | MMAB拓扑、实物/OP5700照、6核 | 核接线与C1–C6映射 |
| [pdf:p10] | Sec.V-B,Fig.10,Tab.I | PACP/DSIM波形(cv.1–8)与Table I | 核Table I与稀疏点 |
| [pdf:p11] | Sec.V-C,Fig.11–12 | Table I柱图(Min/Max,50us)与实验 | 核耗时裕度与振荡 |
| [pdf:p12] | Sec.V-D,Fig.13–15 | OP5700对比、DC/AC拓扑与周期曲线 | 查40μs交点与延迟 |
| [pdf:p13] | Sec.V–VI,Tab.II–IV | Table II成本规模、边界、结论附录 | 核Table II–IV微差 |
| [pdf:p14–p15] | Refs[1]–[38],Bios | 38篇文献(DSED[8]–[10],[38])履历 | 追溯DSED团队引文 |
