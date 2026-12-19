# Multi-Rate Mixed-Solver for Real-Time Nonlinear Electromagnetic Transient Emulation of AC/DC Networks on FPGA-MPSoC Architecture

**作者**：Tong Duan, Zhuoxuan Shen, and Venkata Dinavahi
**出处**：IEEE Power and Energy Technology Systems Journal, vol. 6, no. 4, pp. 183–194
**年份**：2019
**DOI**：10.1109/JPETS.2019.2933250
**Zotero key**：HPZ9E4SV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅索引论文事实与证据，不包含课题对比或审稿判断；涉及立论评估或对标时，须回查源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与方案**：含避雷器、变压器饱和与开关瞬态的大规模 AC/DC 电网实时 EMT 仿真中，全网 Newton-Raphson（N-R）迭代耗时高，统一小步长致线性求解器闲置 [pdf:p1–p3 Sec. I–II.A]。论文提出多速率混合求解器（MRMS），在 2× VCU118 + 1× ZCU102 平台上实时仿真双 IEEE 39 节点网与三端 HVDC 系统 [pdf:p2 Sec. I]、[pdf:p6–p7 Sec. IV]。
- **解耦、多速率与复用**：利用相域 FDLM 线路行波时延解耦为 $m$ 个块对角子系统，非线性子系统用 N-R 迭代求解器（NSS），线性子系统用非迭代求解器（LSS）；避雷器用 N-R 结合分段线性步内迭代，变压器用 $\Psi$-$I$ 补偿电流源，同步机用带 $r_0$ 与励磁控制的诺顿模型 [pdf:p3 Eq. (6)–(8)]、[pdf:p5–p6 Sec. III]。各子系统固定分配步长（0.2/5/10/20 μs），跨速率及非整数倍时延历史项由线性插值求得，跨速率 FIFO 按最小系统级步长（5 μs）移位对齐 [pdf:p3 Eq. (11)–(14)]、[pdf:p8 Sec. IV.B]。状态控制器抽离求解器与历史值状态，使同维线性子系统在步内复用同一求解器（$S_1\sim S_6$ 两两复用 6×6，$S_{11}$ 复用 3×3）[pdf:p3–p5 Fig. 2–3]、[pdf:p7–p8 Sec. IV.B]。
- **三板异构映射**：ZCU102 主控板运行 3 座 MMC（$S_{12}\sim S_{14}$），系统级内外环控制映射至 1.2 GHz ARM APU（PS），阀级控制（均压、PD-SPWM）与 5×5 电路映射至 100 MHz PL，经 AXI 互联；两套 IEEE 39 节点网各映射至一块 100 MHz VCU118 从板 [pdf:p6–p8 Fig. 6, V]。板间经 10 Gbps 光纤与 Aurora 64B/66B（每对板 2 lanes，64-bit AXI-4 Stream 含 32-bit 数据与地址）通信 [pdf:p7–p8 Fig. 6]。
- **边界与未报告项**：受 ZCU102 资源限制，仅 MMC C2 第 1 子模块（SM1）用 0.2 μs 器件级模型，其余为系统级等效 [pdf:p5 Sec. III.A]、[pdf:p8 Sec. IV.B.2]。Eq. (15)–(17) 的 $E$ 与 $R$ 无法解析给出、须实验测得，仅作选型原则（$S_{10}$ 取 5 μs 仅演示）[pdf:p4 Sec. II.B]、[pdf:p8 Sec. IV.B.2]。原文未报 N-R 收敛阈值、最大迭代次数与最坏耗时、矩阵数值算法、片内位宽（仅通信段写 32-bit 单精度浮点）、Vivado/HLS 版本、PS-PL AXI 延迟及器件级单独资源/延迟 [pdf:p4 Sec. II.C]、[pdf:p8–p9 Sec. V.A]。
- **原稿微差**：① 摘要/引言称示波器捕获，但 Fig. 7–10 全为软件绘曲线，无示波器实拍、台架照或 DAC 配置 [pdf:p1–p2]、[pdf:p9–p10 Fig. 7–10]；② 正文写 ZCU102 步长 20 μs（MMC）与 0.2 μs（SM1），Table 1 记 `0.2/10/20μs`，未说明 10 μs 模块 [pdf:p8 Sec. IV.B.2, Table 1]；③ Fig. 10(a) 纵轴绘 0~680 kV，箭头标峰值 `1124/-1547 kV`（截断），且无 PSCAD 曲线 [pdf:p10 Fig. 10]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：① 解耦 N-R：$[Y_l+G_{nl}(v^k)]v^{k+1}=i_{eq,l}+i_{eq,nl}(v^k)$，$G_{nl}=[\partial f_i/\partial v_j|_{v^k}]$，判据 $|(v^k-v^{k-1})/v^k|<$ 阈值 [pdf:p2–p4 Eq. (1)–(5)]；② 多速率解耦与线性插值：$v|_t=v|_{t_1}+\frac{t-t_1}{\Delta t_l(j)}(v|_{t_2}-v|_{t_1})$ [pdf:p3 Eq. (6)–(14)]；③ 选型原则：$\min\sum[\alpha E+\beta R]g$，s.t. $E\cdot g\le E_{th,i}$、$\sum_i g\cdot t_k\le\Delta t_j$ [pdf:p4 Eq. (15)–(17)]；④ 10/350 μs 雷电流：$I_{LS}(t)=C I_m(t/\tau_1)^k e^{-t/\tau_2}/[1+(t/\tau_1)^k]$（$C=1.075,k=10,\tau_1=19,\tau_2=485\ \mu\text{s},I_m=10\text{ kA}$）[pdf:p9 Eq. (18)]。
- **算例与基线** [pdf:p6 Fig. 5]、[pdf:p9–p11 Sec. V.B, VII]：双 IEEE 39 节点（每套 10 机/12 变/19 负荷/34 线；100 MVA/230 kV/60 Hz；变压器漏感 0.2 pu、铜损 0.004 pu、拐点 1.17 pu、励磁 2%）+ 三端 HBSM-MMC（C1 定压、C2/C3 定功率；400 kV, $N=16$, 2.5 mF, 2 kHz, 0.0189 H，3×150 km 直流线）+ 6 台避雷器（5 点 0~429.89 kV / 0~200 kA）；SM1 开关时间 0.5/0.55/4.3/0.4 μs。基线：PSCAD（10/20 μs）、SaberRD（0.2 μs）。

| Table 1 [pdf:p8] | VCU118-1(未复用) | VCU118-2(复用) | 变化 | ZCU102 |
|---|---|---|---|---|
| LUT | 867,134 (73.3%) | 769,148 (65.1%) | −11.3%（报） | 253,798 (92.6%) |
| FF / BRAM | 1,027,012(43.4%)/640(29.6%) | 914,041(38.7%)/624(28.9%) | 未单列 | 452,780(82.6%)/416(45.6%) |
| DSP | 6,748 (98.6%) | 5,864 (85.7%) | −13.1%（报） | 2,490 (98.8%) |
| Time-step | 5/10/20 μs | 5/10/20 μs | — | 0.2/10/20 μs |

| Table 2 子系统 [pdf:p8] | μs | Table 2 模块/求解器 [pdf:p8–p9] | μs |
|---|---|---|---|
| $S_1\sim S_6$(6×6)/$S_7$(9×9) | 5.1~5.6/7.6 | Aurora(15×32b+RAM;光纤<3周期) | 0.95 |
| $S_8$(12×12)/$S_9$/$S_{10}$(5μs) | 11.2/4.2/3.2 | Line/XFMR/Gen/Arrester | 2.35/2.15/1.05/4.65 |
| $S_{11}$(避雷器)/$S_{12}\sim S_{14}$ | 9.8/14.2 | 3×3迭代 vs 线性 3/5/6/9/12维 | 4.1 vs 0.71/1.67/1.81/4.47/7.75 |

- **精度指标** [pdf:p9–p10 Fig. 7–10]：① 稳态直流电压（0.2 s 达 400 kV）较 PSCAD 20 μs 偏差 `<3%`，2.2/3.0 s 潮流阶跃偏差略大；② SM1 开关 $i_{c,on}, v_{ce,off}$ 较 SaberRD 偏差 `<2%`；③ 3 s 线 4–14 C 相雷击无避雷器峰值（电压/电流）：PSCAD 10 μs `464.9 kV/-3.861 kA`、20 μs `421.1 kV/-3.517 kA`、MRMS `454.8 kV/-3.778 kA`，有避雷器未报误差百分比；④ 8 s 直流线 40–42 故障（仅 MRMS）峰值 `1124/-1547 kV`、`1101/-2665 MW`，闭锁约 1 s 恢复。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位 | 回查要点 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I | 题名、作者、DOI 及“示波器捕获”声明 |
| [pdf:p2] | Sec. I–II.A、Fig. 1、Eq. (1)–(3) | MRMS 三特征、解耦 Fig. 1、N-R 方程 |
| [pdf:p3] | Sec. II.A、Eq. (4)–(14)、Fig. 2 | 块对角解耦、插值、复用时序 Fig. 2 |
| [pdf:p4] | Sec. II.B–C、Eq. (15)–(17)、Fig. 3 | 步长优化局限、数据流与状态控制 Fig. 3 |
| [pdf:p5] | Sec. III.A–C、Fig. 4(a)–(g) | MMC/FDLM/同步机/变压器/避雷器合图 |
| [pdf:p6] | Fig. 5、Sec. III.D、IV.A–B | 双 39 节点+三端 HVDC 拓扑与故障点 |
| [pdf:p7] | Fig. 6、Sec. IV.B.1–2 | ZCU102(PS/PL)+双 VCU118 与 Aurora 帧 |
| [pdf:p8] | Sec. IV.B.2–3、V.A、Table 1–2 | FIFO、资源 Table 1(步长微差)与时延 Table 2 |
| [pdf:p9] | Sec. V.A–B、Fig. 7–8、Eq. (18) | Aurora 0.95 μs、Fig. 7–8 与雷电流公式 |
| [pdf:p10] | Fig. 9–10、Sec. V.B 续 | 雷击峰值 Fig. 9、直流故障 Fig. 10(截断) |
| [pdf:p11] | Sec. VI–VII、Ref. [1]–[26] | 结论与 Appendix 全套参数 |
| [pdf:p12] | Ref. [27]–[35]、作者简介 | Aurora/IEC/IEEE 文献与作者履历 |
