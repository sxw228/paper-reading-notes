# Block Latency Insertion Method (Block-LIM) for Fast Transient Simulation of Tightly Coupled Transmission Lines

**作者**：Tadatoshi Sekine, Hideki Asai
**出处**：2009 IEEE International Symposium on Electromagnetic Compatibility (ISEMC)（PDF 首页页脚仅印 ISBN 978-1-4244-4267-6 与 ©2009 IEEE，印刷页码 253–257）
**年份**：2009
**DOI**：10.1109/isemc.2009.5284611
**Zotero key**：NNQJ9I74
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与既有局限**：高速高密度 LSI 芯片与封装提取网表含海量寄生 RLC 及电磁耦合互感与支路电容（互容），使 SPICE 类矩阵仿真器耗时极大 [pdf:p1 Sec. I]。基本延迟插入法（LIM）基于类 FDTD 蛙跳格式，但属标量公式，仅适用于单方程单未知数拓扑，无法直接处理引入多变量耦合的互感、互容与受控源 [pdf:p2 Sec. II–III]。文献 [1] 的 $2\times2$ 矩阵求逆互感等效法仅支持两自感间单个互感；文献 [1] 的电容伴随模型串联插入小电感经文献 [5] 证实与交错 FDTD 型 LIM 不兼容，文献 [5] 亦仅限两节点间单个互容 [pdf:p1 Sec. I]。
- **Block-LIM 机制**：针对两个以上耦合元件的线性网络提出块矩阵版 LIM [pdf:p1 Sec. I]、[pdf:p3–p4 Sec. III–IV]：
  1. **支路块**：聚合两两互感耦合的 $n_b$ 条支路（共 $(n_b^2-n_b)/2$ 个互感 $M_{p,q}$），建立稠密矩阵 $\mathbf{L}_{ab}$ 驱动的半步离散块 KVL 方程 Eq. (7)，以直接法（如 LU 分解）同步求解块内电流；非耦合支路仍用标量 Eq. (3) [pdf:p3 Sec. III-A, Fig. 2(a)]。
  2. **节点块**：聚合两两互容耦合的 $n_n$ 个节点（共 $(n_n^2-n_n)/2$ 个互容 $C_{p,q}$），构造对称矩阵 $\mathbf{C}_a$ 并解块 KCL 方程 Eq. (10) 同步更新节点电压 [pdf:p3–p4 Sec. III-B, Fig. 2(b)]。
  3. **传输线纵向分块**：将多导体紧耦合传输线建模为支路块与节点块交替串联网络，在块边界纵向划分（vertical partitioning），对各块独立交替推进 Eq. (7) 与 Eq. (10) [pdf:p4 Sec. IV, Fig. 3]。
- **前提与代价边界**：网络须满足线性 LIM 拓扑（每支路含电感、每节点有对地电容，缺省时插小电感或对地电容）；无互感/互容时退化为标量 Eq. (1)、(2) [pdf:p2 Sec. II]、[pdf:p3–p4 Sec. III]。支路块 $\mathbf{L}_{ab}$ 完全稠密，单块分解复杂度 $O(n_b^3/3)$ [pdf:p3 Sec. III-A]；算例每块矩阵阶数等于线数（元素数为线数平方）[pdf:p5 Sec. V]。
- **验证范围与未报告项**：仅验证 5 分段、16–128 线均匀线性紧耦合传输线并与 HSPICE 对比 [pdf:p4–p5 Table I, Fig. 4, Sec. V]。原文未报告：稳定性判据与步长上限推导（仅引 [7]）；求解器语言、恒定块矩阵是否一次 LU 分解复用、节点块分解开销与内存占用；测试硬件、HSPICE 版本与步长/容差；波形定量误差（仅 128 线目视叠加）及 16/32/64 线波形；线长、远端端接，以及受控源或非线性器件公式与算例 [pdf:p1–p5]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **基本 LIM 标量更新**（$E_{ab}$ 左负右正、$i_{ab}$ 由 $a\to b$；$H_a$ 流入、$M_a$ 条支路电流 $i_{ak}$ 流出；Eq. (1) 电阻项取 $i_{ab}^n$，Eq. (2) 电导项取 $v_a^{n+1/2}$）[pdf:p2 Sec. II, Fig. 1, Eq. (1)–(4)]：
  $$i_{ab}^{n+1}=\frac{-\Delta t R_{ab}+L_{ab}}{L_{ab}}i_{ab}^n+\frac{\Delta t}{L_{ab}}(v_a^{n+1/2}-v_b^{n+1/2}+E_{ab}^{n+1/2}) \quad (3)$$
  $$v_a^{n+1/2}=\frac{C_a}{\Delta t G_a+C_a}v_a^{n-1/2}+\frac{\Delta t}{\Delta t G_a+C_a}(-\sum_{k=1}^{M_a} i_{ak}^n+H_a^n) \quad (4)$$
  固定步长下基本 LIM 单步复杂度 $O(N_b+N_n)$；直接法 SPICE 典型单步 $O(N^2)$ 加预分解 $O(N^3/3)$ [pdf:p2 Sec. II]。
- **支路块与节点块更新**（由连续/离散 Eq. (5)–(6) 与 Eq. (8)–(9) 整理）[pdf:p3–p4 Sec. III, Eq. (5)–(10)]：
  $$\mathbf{L}_{ab}\mathbf{i}_{ab}^{n+1}=(-\Delta t\mathbf{R}_{ab}+\mathbf{L}_{ab})\mathbf{i}_{ab}^n+\Delta t(\mathbf{v}_{ab}^{n+1/2}+\mathbf{e}_{ab}^{n+1/2}) \quad (7)$$
  $$(\Delta t\mathbf{G}_a+\mathbf{C}_a)\mathbf{v}_a^{n+1/2}=\mathbf{C}_a\mathbf{v}_a^{n-1/2}+\Delta t(-\mathbf{i}_a^n+\mathbf{h}_a^n) \quad (10)$$
  其中 $\mathbf{R}_{ab}=\mathrm{diag}(R_m)$、$\mathbf{G}_a=\mathrm{diag}(G_m)$；$\mathbf{L}_{ab}$ 对角元 $L_m$、非对角元 $M_{p,q}$ ($p<q$)；$\mathbf{C}_a$ 对角元 $\alpha_m=\sum_{k=1}^{m-1}C_{k,m}+C_m+\sum_{k=m+1}^{n_n}C_{m,k}$、非对角元 $-C_{p,q}$；$\mathbf{v}_{ab}=[v_{am}-v_{bm}]^T$、$\mathbf{e}_{ab}=[E_m]^T$、$\mathbf{i}_a=[\beta_m]^T$（$\beta_m=\sum_{k=1}^{M_m}i_{m,k}$）、$\mathbf{h}_a=[h_m]^T$（标量记 $H_m$）[pdf:p3–p4 Sec. III]。

### 仿真配置与量化表 [pdf:p4 Table I]、[pdf:p5 Sec. V, Fig. 4]
- **测试参数**：16/32/64/128 条紧耦合线，固定 5 分段（5 支路块 + 6 节点块）；支路 $R=0.1\ \Omega$、$L=1.0$ nH、$E=0$ V、互感 $M=0.03$ nH；节点 $G=0$ S、$C=0.01$ pF、$H=0$ A、互容 $C_{p,q}=1.0$ fF；全线近端接 50.0 Ω（远端未报告）；顶线左端加梯形脉冲（幅值 1 V、升降 0.1 ns、脉宽 1.0 ns）；$\Delta t=1.0$ ps，4,000 步（4.0 ns）；基线为 HSPICE [pdf:p5 Sec. V]。

| 线数 | 元件数 | HSPICE CPU (s) | Block-LIM CPU (s) | 正文加速比 |
|---:|---:|---:|---:|---|
| 16 | 1,673 | 5.21 | 0.70 | Table I 未单列 |
| 32 | 6,161 | 33.84 | 2.16 | Table I 未单列 |
| 64 | 23,585 | 434.48 | 7.79 | 55× [pdf:p5 Sec. V] |
| 128 | 92,225 | 6,717.68 | 30.06 | 220× [pdf:p5 Sec. V] |

- **128 线波形**：Fig. 4(a)–(d) 为 0–4 ns 驱动线与第 2 条受扰线近/远端电压，Block-LIM（实线）与 HSPICE（虚线）视觉吻合，无定量误差 [pdf:p5 Sec. V, Fig. 4]。原图驱动线近、远端纵轴刻度达 0–4 V（平台超 5 V）与 0–6 V，与正文 1 V 脉冲描述有标度差异（原文未说明）；受扰线近端串扰约 ±0.01 V，远端在 −0.04 V 至 0.06 V 振铃 [pdf:p5 Fig. 4]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页（印刷页） | 章节与核心资产 | 内容提要 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1]（p. 253） | 标题、作者、Abstract、Sec. I | 题名、静冈大学作者与 ISBN；封装寄生痛点及 [1]、[5] 局限。 | 核对元数据、ISBN（文本层有旧页码 315 残影）及引言对 [1]、[5] 限定。 |
| [pdf:p2]（p. 254） | Fig. 1、Sec. II、Eq. (1)–(4)、Sec. III | LIM 支路/节点拓扑；离散 KVL/KCL、Eq. (1)–(4) 与复杂度。 | 核对 Fig. 1 源极性与电流方向、Eq. (1)–(4) 电阻/电导项时间层索引。 |
| [pdf:p3]（p. 255） | Fig. 2、Sec. III-A、Eq. (5)–(7)、Sec. III-B | 全互感支路块与全互容节点块；支路块矩阵、Eq. (5)–(7) 与 $O(n_b^3/3)$。 | 核对 Fig. 2 互感/互容拓扑及 $\mathbf{R}_{ab},\mathbf{L}_{ab},\mathbf{v}_{ab}$ 展开。 |
| [pdf:p4]（p. 256） | Sec. III-B、Eq. (8)–(10)、Fig. 3、Table I、Sec. IV | 节点块 $\mathbf{G}_a,\mathbf{C}_a,\alpha_m,\beta_m$ 与 Eq. (8)–(10)；Fig. 3 分块；Table I。 | 核对 $\mathbf{C}_a$ 符号与求和界、Fig. 3 块边界及 Table I 原值。 |
| [pdf:p5]（p. 257） | Fig. 4、Sec. V、Sec. VI、Ref. [1]–[7] | 128 线近/远端叠加波形；算例参数与 55×/220× 加速比；7 篇文献。 | 核对 Fig. 4 重合度、驱动线 0–6 V 标度与正文 1 V 差异及远端振铃。 |
