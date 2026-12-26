# Fast Transient Simulation of System-Level Power Delivery Networks via Parallel Waveform Relaxation

**作者**：Alessandro Moglia, Antonio Carlucci, Stefano Grivet-Talocia, Siddharth Kulasekaran, and Kaladhar Radhakrishnan
**出处**：IEEE Transactions on Components, Packaging and Manufacturing Technology, Vol. 15, No. 1, pp. 39–53, Jan. 2025
**年份**：2025
**DOI**：10.1109/tcpmt.2024.3410146
**Zotero key**：2QU5U53K
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：多核处理器版图后系统级 PDN 瞬态 PI 验证需联合求解高维电磁互连宏模型与每核 FIVR 非线性调压环，SPICE 极慢且大规模算例不收敛 [pdf:p1]、[pdf:p12]。本文为应用型论文，将波形松弛（WR）定制于该并行瞬态仿真 [pdf:p1–p2]。
- **方法机制**：
  1. **模块化建模与显式线性化**：PDN 拆为共享 LTI 输入网 $G_1$（板/封装互连及去耦电容，$1+N_cN_p$ 端口）与 $N_c$ 个独立核子系统 $C_k$（低频平均化理想变压器开关 $S_k$、独立 LTI 输出网 $G_{2;k}$、运放控制器 $K_k$ 及带 PWM 延时 $T_k$ 的限幅占空比 $d_k$）[pdf:p2–p3]。定步长 δt 隐式欧拉借 $T_k\ge\delta t$ 使占空比由历史步已知，单步化为常系数线性系统（预做 LU 分解）[pdf:p3–p4]。
  2. **三类 Gauss–Jacobi（GJ）并行 WR**：舍弃串行 Gauss–Seidel，全时域波形并行迭代 [pdf:p6]：**WR-LP** 纵向切断 $G_1$ 与 $C_k$（阻抗约 1 mΩ vs 1 kΩ，无匹配阻抗即准最优）[pdf:p4–p5]；**WR-TP** 横向拆出 $G_1$ 自耦块 $z_{1;kk}$ 与 $C_k$ 联解，互耦由串联源 $w_{1;k}$ 引入 [pdf:p4–p6]；**WR-LPTP($m$)** 外层 TP、内层固定 $m=1,2$ 步 LP [pdf:p5]、[pdf:p9]。
  3. **multi-SIMO 块对角化与实现**：非结构化 $G_1$ 受全矩阵 $A_1$ 尺寸制约使原生 TP 难加速 [pdf:p8]；经 AC 扫频与 IdEM 矢量拟合/无源强制转为 $A_1,B_1$ 块对角 multi-SIMO 形式，解锁 TP、块并行 LP（BLP）和 LPTP 并行度 [pdf:p8–p9]。额定点线性化频域谱半径均 <1（无条件收敛）[pdf:p5]；C + OpenMP 手动分区调用单线程 Intel MKL [pdf:p6]。
- **精确边界条件**：
  - **已验证范围**：4 核 Mobile（Intel Core，$N_p=4,N_o=36$，144 端口，50,000 步，$N_T\le4$）与 60 核 Server（Intel Xeon，$N_p=3,N_o=57$，3420 端口，11,000 步，$N_T$ 取 60 的 12 个约数至 60）；各测 Full/ROM/Block-ROM；ε=0.1 mV；双路 24 核（48 线程/CPU）2.65 GHz、1024 GB RAM 服务器 [pdf:p9–p13]。
  - **显式前置条件**：低频平均开关且 $T_k\ge\delta t$；核输出网独立；理想 $V_{dc}$ 与负载电流源（$t<0$ 恒定，直流初始化）；$N_T$ 为 $N_c$ 约数；单机共享内存 CPU（无 GPU/多机）；未用时间窗口化（长时负载建议结合）；无匹配阻抗 [pdf:p3–p4]、[pdf:p6–p7]、[pdf:p12]。
  - **本文未涵盖或未报告**：未报告 δt、$T_k$、$[d_{\min},d_{\max}]$、$V_{dc}$ 与 $V_{ref}$ 值（仅 Fig. 8 显露稳态约 0.75 V、1 μs）；未报告离线转换/降阶/IdEM 拟合耗时、具体 CPU 型号及内存占用；未测开关级纹波；Mobile 全部 WR 慢于 C 串行直接求解 [pdf:p3]、[pdf:p8]、[pdf:p12–p14]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 全局 PDN (1a)–(1k) [pdf:p2–p3]：$G_1$ 为 $E_1\dot{x}_1=A_1x_1+\sum B_{1;k'}i_{1;k'}+B_{dc}V_{dc}$（输出 $v_{1;k}$）；$G_{2;k}$ 由 $v_{2;k},i_{o;k}=-i_{s;k}$ 输出 $i_{2;k},v_{o;k}$；控制器 $e_k=N_kv_{o;k}-V_{ref}$、$\dot{x}_{K,k}=A_{K,k}x_{K,k}+B_{K,k}e_k$、$d_k=\sigma(C_{K,k}x_{K,k};T_k)$；开关 $v_{2;k}=d_kv_{1;k}$、$i_{1;k}=-d_ki_{2;k}$。
  - 离散与迭代：隐式欧拉 (3) 配 $d_k(t_q-T_k)\approx d_k(t_{q-Q_k})$ [pdf:p3]；WR-LP (6) 交替算 $C_k$ 与 $G_1$ [pdf:p4]；multi-SIMO WR-TP (21)–(24) 按块对角 $A_{1;k},B_{1;k}$ 并行推进并同步汇总互耦源 $w_{1;k}^\mu$ [pdf:p8–p9]；LPTP($m$) (12) 嵌套 $m$ 步 LP [pdf:p5]。
  - 并行缩减比：$\rho_{LP}=(T_{C_k}\lceil N_c/N_T\rceil+T_{G_1})/(T_{C_k}N_c+T_{G_1})$ (13) [pdf:p7]；$\rho_{TP}$ (25) 改用 $C_kG_{1;k}$ 与同步 $W_1$，$\rho_{BLP}$ (27) 拆 $G_1$ 为并行 $G'_{1;k}$ 与同步 $G''_{1;k}$ [pdf:p9]。
- **实验配置**：分块核电流阶跃——Server 20 A/核（3 ns 上升，11,000 步）、Mobile 10 A/核（5 ns 上升，50,000 步）；以隐式欧拉直接求解为精度基准，停机条件 $\|v_{o;k}^\nu-v_{o;k}^{\nu-1}\|_\infty<10^{-4}$ V；HSPICE 对 Mobile 耗时 1792 s（最大偏差约 3.3 mV），Server 不收敛 [pdf:p12–p13]。

**表 1：模型维数（Table II，页图核读）[pdf:p12 Table II]**

| 参数 | Server (Full/ROM/Block-ROM) | Mobile (Full/ROM/Block-ROM) |
|---|---|---|
| $N_c/N_p/N_o$ | 60 / 3 / 57 | 4 / 4 / 36 |
| $N_1$；$N_2$；$N_{tot}$ | 6170,68,1086；744,3,744；51170,608,46086 | 450,91,357；420,144,420；2142,679,2049 |

**表 2：单线程→满线程耗时（s）与迭代数（Table III，ε=0.1 mV，页图核读）[pdf:p13 Table III]**

| 方案（`last`） | Server ($N_T=1\to60$) Full / ROM / Block-ROM | Mobile ($N_T=1\to4$) Full / ROM / Block-ROM |
|---|---|---|
| HSPICE / MATLAB / C 直接 | 不收敛 / 760,690,120 / 30.8,7.20,26.4 | 1792 / 30,10.5,26.9 / 3.58,1.33,3.44 |
| WR-LP（`ν`） | 180→34.6 / 7.68→0.93 / 155→5.13；7,7,7 | 37.5→14.0 / 13.4→4.43 / 37.3→9.60；11,11,11 |
| WR-TP（`μ`） | 683→29.7 / 14.7→1.11 / 135→3.48；6,6,6 | 32.2→9.30 / 9.88→2.71 / 21.2→5.40；6,6,6 |
| LPTP(1)（`μ`） | 821→36.9 / 17.4→1.32 / 222→7.26；7,7,10 | 58.8→16.1 / 18.0→4.87 / 45.9→11.7；11,11,13 |
| LPTP(2)（`μ`） | 1358→49.1 / 27.7→1.53 / 306→9.28；6,6,7 | 72.8→19.1 / 22.4→5.82 / 55.3→14.1；7,7,8 |

*注：Server Block-ROM 至 $N_T=30$ 近理想扩展（LP 5.99 s、TP 5.15 s）；其余 $N_T=2,4,10,15$ 见原表 [pdf:p13]。*

- **原稿口径与编码注记**：文本层缺 Table I–III 表内数据 [pdf:p3]、[pdf:p12–p13] 及 p4 的 Ω [pdf:p4]。微差：Fig. 8 图注为上 LP 下 TP，但两子图标题均印 `WR-LP waveforms` [pdf:p13]；Sec. V-A 称 Server 需 5–7 次迭代，Table III 实列 Block-ROM 下 LPTP(1) 为 10 次 [pdf:p13]；p7 误将核方程引为 (6b)（实为 (6a)）[pdf:p4]、[pdf:p7]；Fig. 6 题注 `LPTP(n)` vs 正文 `LPTP(m)` [pdf:p10]、[pdf:p12]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产 / 章节 | 内容与建议直看场景 |
|---|---|---|
| [pdf:p1] | 题名、Sec. I | 题录、资助、PDN 仿真难点（核对作者/DOI/2025-01 刊期） |
| [pdf:p2] | Fig. 1、Sec. II | PDN 拓扑划分图与式 (1a)–(1b)（核查 LP/TP 虚线与端口方向） |
| [pdf:p3] | Table I、Sec. II-A | 变量表（缺文本层）、(1c)–(3)（核读 Table I 与平均开关假设） |
| [pdf:p4] | Sec. III-A/B | WR-LP（1 mΩ/1 kΩ）与 TP (4)–(9)（核查 Ω 符号与无匹配依据） |
| [pdf:p5] | Fig. 2、Sec. III-C/D | WR-LP 电路、(10)–(12) 与谱半径（核查红松弛源与 LPTP 索引） |
| [pdf:p6] | Fig. 3、Sec. IV-A/B | WR-TP 电路、窗口化、GJ 与 OpenMP+MKL（核查蓝互耦源与边界） |
| [pdf:p7] | Fig. 4、Alg. 1 | WR-LPTP 电路、LP 伪代码与 $\rho_{LP}$（核查解耦、同步与 (6b) 错引） |
| [pdf:p8] | Fig. 5、Sec. IV-C | 非结构化 vs multi-SIMO 矩阵与 IdEM（核查块对角化结构） |
| [pdf:p9] | Alg. 2、Sec. IV-D/E | WR-TP 伪代码、BLP 与 $\rho_{TP}/\rho_{BLP}$（核查互耦同步开销） |
| [pdf:p10] | Fig. 6、Sec. V | Server 60 核 3×3 扩展与误差图（核查 Block-ROM 30 线程拐点） |
| [pdf:p11] | Fig. 7、Sec. V | Mobile 4 核 3×3 扩展与误差图（核查 LPTP(1) 慢收敛与 TP 最优） |
| [pdf:p12] | Alg. 3、Table II | LPTP($m$) 伪代码、维数表与 HSPICE（核读 Table II 与测试配置） |
| [pdf:p13] | Fig. 8、Table III | Server 波形、耗时与迭代总表（核读 Table III、0.75 V 波形与误印） |
| [pdf:p14] | Sec. V-B、VI、Ref. | Mobile 小结、结论与文献 [1]–[29]（核查三数量级结论与 [23]–[26]） |
| [pdf:p15] | Ref. [30]–[39]、简介 | MKL/IdEM 文献与五位作者简历（核查工具来源 [33]、[39] 与背景） |
