# Multirate Analysis Method for a Power Electronic System by Circuit Partitioning

**作者**：Toshiji Kato, Kaoru Inoue, Takayuki Fukutani, Yoshinori Kanda
**出处**：IEEE Transactions on Power Electronics, Vol. 24, No. 12 (Dec. 2009)
**年份**：2009
**DOI**：10.1109/tpel.2009.2030959
**Zotero key**：SGWQSPGM
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子（PE）系统并存快、慢变子电路，变化率时空不均，属多速率而非刚性系统 [pdf:p1–p2 Sec. I, II-A, Fig. 1]。常规全电路单步长（含全局变步长）受最快子电路制约，且断点（BP，开关/二极管突变）迫使全电路同步缩步至 $h_{\min}$ [pdf:p1–p2 Sec. I, II-C]。
- **显隐混合分网（FE + BE）**：对选定串联电感 $L$ 或并联电容 $C$ 施加显式前向欧拉（FE），转为电流源 $J_n^L$（消非对角耦合，RHS 注 $\mp J_n^L$）或电压源 $V_n^C$ 解耦子电路 [pdf:p2 Sec. II-B, Fig. 2–3]。子电路内其余储能元件用隐式后向欧拉（BE，1 阶 BDF）化伴随电导与电流源，开关/二极管取 ON–OFF 电导，各自列写 MNA 方程 [pdf:p1–p3 Sec. I, II-C]、[pdf:p5–p6 Sec. IV, Fig. 12(c)]。
- **异步步进与局部 BP**：各子电路独立选步，每步推进下一时刻最早者；时间错位处先线性外推下步值、再线性插值补齐缺失点更新 $J_n^L$ 或 $V_n^C$ [pdf:p2–p3 Sec. II-B, Fig. 4]、[pdf:p6–p7 Sec. IV, Fig. 13]。仅含 BP 元件的子电路局部缩步同步断点，其余子电路仅在 $x_{n+1}$ 与预测 $\hat{x}_{n+1}$ 误差超限时缩步重算 [pdf:p1 Sec. I]、[pdf:p2–p3 Sec. II-C, Fig. 5–6]。
- **自动分网与限制**：串联电感将非电感置单位电导、候选电感置 $J=1$ A 源，找电流 1 A 串联节点切分 [pdf:p3–p4 Sec. III-A, Fig. 7–8]；并联电容建节点连接表并归并除两端外 $N-2$ 个节点连通分组（含直连支路）识别并联路径 [pdf:p4–p5 Sec. III-B, Fig. 9–11]。避免切出除地外仅 1 节点的过小子电路（如不同时切输出 $LC$ 滤波器两元件）[pdf:p5 Sec. III-C]。
- **验证边界与未报告项**：3 算例均为单进程离线仿真，无硬件实验与并行实现 [pdf:p5–p10 Sec. IV–V]。FE 仅条件稳定，未给 $h_{\max}(L,C,R)$ 解析稳定界 [pdf:p2 Sec. II-B]、[pdf:p7 Sec. IV]。算例 III 中逆变器（sub2/sub3）BP 经 $v_{\text{dc}}$ 单向触发 DC–DC（sub1）缩步，反之不然 [pdf:p9–p10 Sec. V-B–C, Fig. 22]。未报告项：仿真器语言、线性求解器、CPU 型号、绝对秒数、误差参数 $A$、算例 I 器件参数（引 [19]）、算例 II 控参（引 [41]）与算例 III 全部 RLC/滞环参数；SABER [43] 无法分离文件 I/O 未报 CPU 比 [pdf:p5–p10 Sec. IV–V, Table I–III]。

## 2. 关键公式、实验配置与核心量化表

- **FE 解耦** [pdf:p2 Eq. (1)–(4)]：$v^L=L\,di^L/dt$，$i_{n+1}^L=i_n^L+(h/L)v_n^L=J_n^L=J_{n-1}^L+G^L v_n^L$（$G^L=h/L$）；$v_{n+1}^C=V_n^C=V_{n-1}^C+(1/G^C)i_n^C$（$G^C=C/h,h=t_{n+1}-t_n$）。
- **BDF 误差与步长（BE 取 $k=1$）** [pdf:p3 Eq. (5)–(6), Fig. 6]：$E_r=\frac{h}{t_{n+1}-t_{n-k}}|x_{n+1}-\hat{x}_{n+1}|$，$h_{\text{new}}=h(Ah/(T_T E_r))^{1/k}$（$A$ 为总长 $T_T$ 允许绝对误差）；若 $h>h_{\min}$ 且 $E_r>(A/T_T)h$ 则循环更新 $h\leftarrow h\cdot Ah/(E_r T_T)$ 至达标或触及 $h_{\min}$。
- **算例 I 母线电压与 MNA** [pdf:p6 Eq. (7)–(10)]：$V_{n+1}^C=V_n^C+(h_{n+1}/C_1)(\hat{i}_{1n}^C+i_{2n}^C)$（先解 sub1 7 阶 MNA，变量 $v_1\text{–}v_5,i_S,i_1^C$，Eq. (7)）；$V_{n+2}^C=V_{n+1}^C+(h_{n+2}/C_1)(i_{1n+1}^C+\hat{i}_{2n+1}^C)$（再解 sub2 4 阶 MNA，变量 $v_6\text{–}v_8,i_2^C$，Eq. (8)），带帽项为插值电流。
- **算例配置（$h_{\min}=0.1$ μs，$h_{\max}=1.0$ μs）**：
  - **算例 I（AC–DC，引 [19]）**：50 Hz 源 + 全桥整流 + 25 kHz Buck–Boost；对 $C_1$ 用 FE 拆 2 子电路（7+4 阶），仿 5 周期（末周期 0.08–0.10 s）[pdf:p5–p8 Sec. IV, Fig. 12–15]。
  - **算例 II（IEEJ 基准 II，引 [41]）**：主/控混合（$V_{\text{dc}}=100$ V，$L=2.5$ mH，$R=1$ Ω，$E=50$ V，含 CS/LPF/$K_p$/脉冲与三角波比较器）；对 $L$ 用 FE 拆 sub1/sub2 [pdf:p8 Sec. V-A, Fig. 16–18]。
  - **算例 III（级联系统）**：DC–DC（$v_{\text{dc}}=80$ V）经 $C$ 接双滞环单相（S-PWM，$i_{L2}$ 50 Hz/8 A）与单滞环三相 PWM 逆变器（3-PWM，$i_L^{u,v,w}$ 200 Hz/14.1 A）；对 $C$ 用 FE 拆 sub1–sub3 [pdf:p8–p10 Sec. V-B–C, Fig. 19–22]。

**表 1：算例 I 末半周期极值与 CPU 比（不含 I/O）** [pdf:p8 Table I]

| 方法 | $v_{C1}$[V] max(min) | $v_{C2}$[V] max(min) | $i_r$[A] max | CPU 比 |
|---|---|---|---|---|
| fixed ($h=0.1$ μs) | 52.77 (48.54) | 26.88 (24.41) | 2.917 | 1.000 |
| fixed (SABER) | 52.77 (48.54) | 26.88 (24.41) | 2.915 | — |
| variable | 52.69 (48.37) | 26.82 (24.30) | 2.967 | 0.148 |
| variable (SABER) | 52.66 (48.36) | 26.81 (24.30) | 2.967 | — |
| proposed multirate | 52.80 (48.60) | 26.88 (24.42) | 2.901 | 0.135 |

注：多速率法 $v_{C1},v_{C2}$ 更近定步长参考，作者归因于 BE 与 FE 误差异号抵消 [pdf:p7 Sec. IV]。

**表 2：算例 II、III CPU 比与子电路步数** [pdf:p10 Table II, Table III]

| 算例与方法 | CPU 比 | 步数（sub1→sub3） |
|---|---|---|
| II fixed / variable | 1 / 0.365 | 100,000 / 47,266 |
| II multirate (proposed) | 0.214 | 22,868 \| 21,006 |
| III fixed / variable | 1 / 0.614 | 100,000 / 61,203 |
| III proposed | 0.233 | 46,398 \| 10,225 \| 14,306 |

注：Fig. 22 窗（0.02224–0.02235 s）$h_1\text{–}h_3$ 在 7、1、3 步达 $h_{\min}$；sub2/sub3 步数降为定步长 10%/14% [pdf:p9–p10 Sec. V-B–C, Fig. 22]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与资产 | 展示内容 | 直看原页场景 |
|---|---|---|
| [pdf:p1 Sec. I, II-A] | 摘要、多速率/局部 BP 动机与三算例 | 核对单位与综述 |
| [pdf:p2 Fig. 1–3, Eq. (1)–(4)] | 多速率、显隐分网、电感 FE 印记与电容式 | 核对 Fig. 3 印记 |
| [pdf:p3 Fig. 4–6, Eq. (5)–(6)] | 插值、异步 BP、步长流图与误差式 | 核对 Fig. 4、6 |
| [pdf:p4 Fig. 7–8] | 串联电感分网与 $J=1$ A 自动检测例 | 核对 Fig. 8 电流 |
| [pdf:p5 Fig. 9–11] | 并联电容分网、连接表、归并与限制 | 核对 Fig. 10–11 |
| [pdf:p6 Fig. 12, Eq. (7)–(10)] | 算例 I 电路/伴随图、7/4 阶 MNA 与 $V^C$ | 核对 Fig. 12、Eq. (7)–(8) |
| [pdf:p7 Fig. 13–15] | 异步时序、算例 I $v_{C1},i_r,v_{C2}$ 波形 | 核对 Fig. 13–15 |
| [pdf:p8 Table I, Fig. 16–18] | 算例 I 表（嵌入图）、IEEJ 参数与步长比 | 核对 Table I、Fig. 16/18 |
| [pdf:p9 Fig. 19–20] | 算例 III 级联电路图与 0.02–0.04 s 波形 | 核对 Fig. 19–20 |
| [pdf:p10 Table II–III, Fig. 21–22] | 算例 III 放大波形/步长比与 II/III 表 | 核对 Table II–III、Fig. 22 |
| [pdf:p11–p12 Ref., Bios] | 文献 [1]–[43] 及作者简介 | 追溯 [18]–[22]、[35]–[40] |
