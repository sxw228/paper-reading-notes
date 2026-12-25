# High-Order Exponential Integrator with Network Decoupling for Numerically Efficient Simulation of Large-Scale Power Electronic Systems

**作者**：Jared Paull, Hengyu Li, Liwei Wang, Wei Li
**出处**：2025 IEEE 16th International Symposium on Power Electronics for Distributed Generation Systems (PEDG)
**年份**：2025
**DOI**：10.1109/pedg62294.2025.11060303
**Zotero key**：CCUFEVWP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题与既有局限
- **维数瓶颈**：MMC、SST、级联 H 桥等含数百至数千储能与开关；$N$ 状态求解复杂度 $O(N^3)$，均分 $k$ 子系统可降至 $O(N^3/k^2)$ [pdf:p1 Sec. I]。
- **既有方法局限**：经典分网（延迟/多速率/补偿/降阶）近似接口储能，大步长或低惯性误差大 [pdf:p1 Sec. I]；泰勒 DSED 状态变量接口解耦（SVID）[7] 绝对稳定域受限，遇寄生或小储能刚性须缩步长 [pdf:p1–p2 Sec. I]；前作指数积分（EI）DSED [8] 具 L-稳定性，但离线预计算全部拓扑与步长的 φ-函数随开关数指数增长 [pdf:p2–p3 Sec. I–II]。

### 1.2 方法机制
1. **事件驱动变步长（DSED）**：数字控制调制波经零阶保持（ZOH）后在周期初解析预算全部开关时刻，取相邻事件间隔为变步长 $h$，免开关插值 [pdf:p2 Sec. II-A, Fig. 1]。
2. **可变阶 EI 与预计算**：分段线性方程展开为矩阵指数与高阶 φ-函数级数，以第 $(p+1)$ 项作误差估计并逐阶增项至达标；离线按 $T_{s,\min}$ 至最短控制周期以 $T_{s,\min}$ 步进预计算各拓扑 φ-函数 [pdf:p2–p3 Sec. II-B, Eq. (1)–(5)]。EI 内在 L-稳定、无 A-稳定法振荡，刚性网络可保大步长 [pdf:p2 Sec. II-B] [pdf:p4–p5 Sec. IV–V]。
3. **并联电容高阶解耦**：以并联电容拆分独立子系统与耦合电容（称可扩至串联电感，本文仅推并联电容）：子系统以电压源 $v_{c,m}$ 代电容，电容侧以电流源 $i_1,\dots,i_k$ 代注入电流 [pdf:p3 Sec. III, Fig. 2]。经联合微分递推求接口高阶导数后各块独立推进 [pdf:p3–p4 Sec. III, Eq. (6)–(13)]。$\ell$ 开关预计算拓扑上限由 $2^\ell$ 降至 $k\times 2^{\ell/k}$，理想无寄生开关常仅 $k$ 种（全同模块可按 [15] 续减）[pdf:p4 Sec. III–IV]。

### 1.3 验证边界与未报告项
- **验证与前提**：60 模块三相 ISOP 结构 DAB-SST（每相 20 级），仿真 0.5 s，MATLAB 脚本在 CPU 运行并对比 Simulink/Simscape Electrical [pdf:p4–p5 Sec. IV, Fig. 3–4, Table I]。前提为预知全部可行拓扑、$T_{s,\min}$ 步长网格及 ZOH 开关时刻 [pdf:p2–p3 Sec. II]。
- **未报告项**：电网电压/频率、额定功率、电容值、变比与 $L_{lk}, R_1, L_m, R_2$、$R_{DC}$、开关频率、控制参数及开关模型未报告；$T_{s,\min}$、最大步长、截断阶 $p, p_1, p_2$、分块明细及主机 CPU/内存/MATLAB 版本未报告；精度仅波形叠加无 RMSE/最大误差；未与 SVID [7] 或强刚性工况对比；虽称适于多线程 CPU/GPU/FPGA，但未做并行或实时硬件验证 [pdf:p3–p5 Sec. II–IV]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
| 编号 | 表达式（依原文记号） | 变量与依赖 | 位置 |
|---|---|---|---|
| Eq. (1)–(2) | $\dot{x}=A_k x+B_k u,\ y=C_k x+D_k u$；$x(t+h)=e^{A_k h}x(t)+\int_t^{t+h} e^{A_k(t-\tau)}B_k u(\tau)d\tau$（核依原文印刷） | $k$ 拓扑号；$h$ 变步长 | [pdf:p2 Sec. II-B] |
| Eq. (3)–(5) | $x(t+h)=e^{A_k h}x(t)+\sum_{j=1}^p φ_j(A_k h)h^j B_k u^{(j-1)}(t)$；$\varepsilon\approx φ_{p+1}(A_k h)h^{p+1}B_k u^{(p)}(t)$ | $φ_j$ 预计算项；$p$ 截断阶；$\varepsilon$ 误差估计 | [pdf:p2 Sec. II-B] |
| Eq. (6)–(8) | $\dot{x}_s=A_s x_s+B_s u_s+E_s v_c$；$\dot{v}_{c,m}=E_{c,m}i$；$y_s=C_s x_s+D_s u_s+F_s v_c$ | $v_c=[v_{c,1},\dots,v_{c,r}]^T$；$i=[i_1,\dots,i_k]^T$；$y_s$ 接口电流 | [pdf:p3 Sec. III] |
| Eq. (9)–(10) | $x_s(t+h)=e^{A_s h}x_s+\sum_{j=1}^{p_1} φ_j(A_s h)h^j B_s u_s^{(j-1)}+\sum_{j=1}^{p_2} φ_j(A_s h)h^j E_s v_c^{(j-1)}$；$v_{c,m}(t+h)=v_{c,m}+\sum_{j=1}^p\frac{h^j}{j!}E_{c,m}i^{(j-1)}$ | 截断阶 $p_1, p_2, p$；各块独立求解 | [pdf:p3 Sec. III] |
| Eq. (11)–(13) | $x_s^{(i)}=A_s x_s^{(i-1)}+B_s u_s^{(i-1)}+E_s v_c^{(i-1)}$；$y_s^{(i)}=C_s x_s^{(i-1)}+D_s u_s^{(i-1)}+F_s v_c^{(i-1)}$；$v_{c,m}^{(i)}=E_{c,m}i^{(i-1)}$ | 先 (11) 再 (12)，汇总后算 (13)（(12) 阶次按原文） | [pdf:p4 Sec. III] |

### 2.2 算例配置与基线
- **拓扑**：三相 ISOP-SST，每相 20 级联全桥（MVAC–MVDC 均压）配 20 个移相 DAB（MVDC–LVDC，变压器含 $L_{lk}, R_1, L_m, R_2$），共 60 模块，副边并联至 $v_{LVDC}$ 与 $R_{DC}$ [pdf:p4 Sec. IV, Fig. 3]。
- **条件与基线**：时长 0.5 s，变步长容限 $10^{-4}$；精度参考为 Simulink/Simscape Electrical 0.1 μs 梯形+后向欧拉解；效率基线为同平台变步长 ode45、ode23t、ode15s [pdf:p4–p5 Sec. IV, Table I]。

### 2.3 核心量化表（60 模块 SST，0.5 s 仿真）
| 对比项 / 求解器 | 原文数值 | 口径备注 | 位置 |
|---|---|---|---|
| 未解耦拓扑数 | $>12^{60}$ | 60 模块全局开关组合 | [pdf:p4 Sec. IV] |
| 解耦后预计算拓扑数 | 60 | 全同模块可按 [15] 续减 | [pdf:p4 Sec. IV] |
| EI（不含预计算） | 54.14 s | MATLAB 脚本 CPU 耗时 | [pdf:p5 Table I] |
| EI（含预计算） | 54.22 s | 预计算差值 0.08 s | [pdf:p5 Table I] |
| Simulink ode45 | 1764.97 s | 原文报告 32 倍加速（32-fold） | [pdf:p4 Sec. IV] [pdf:p5 Table I] |
| Simulink ode23t | 6217.40 s | 加速高于 ode45 组 | [pdf:p4 Sec. IV] [pdf:p5 Table I] |
| Simulink ode15s | 7914.78 s | 基线中耗时最长 | [pdf:p5 Table I] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容 | 建议直看原页图场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 元数据（横排作者 Jared Paull, Hengyu Li, Liwei Wang, Wei Li；PEDG 2025 页眉）、复杂度与分网/SVID 综述 | 核对双栏作者序、机构（UBC/OPAL-RT）与出处/DOI |
| [pdf:p2] | Sec. I–II, Fig. 1, Eq. (1)–(5) | 前作 EI [8] 瓶颈、ZOH 开关事件变步长图（Fig. 1）、φ-函数展开与误差估计（Eq. (1)–(5)） | 核对 Fig. 1 载波-调制波交点步长及 Eq. (2) 积分核记号 |
| [pdf:p3] | Sec. II–III, Fig. 2, Eq. (6)–(10) | $T_{s,\min}$ 预计算边界、并联电容解耦等效源（Fig. 2）、解耦方程与 EI 离散更新（Eq. (6)–(10)） | 核对 Fig. 2 电流/电压参考方向与 Eq. (9)–(10) 阶数记号 |
| [pdf:p4] | Sec. III–IV, Eq. (11)–(13), Fig. 3 | 导数递推（Eq. (11)–(13)）、$2^\ell\to k\times 2^{\ell/k}$ 与 $12^{60}\to 60$、60 模块 SST 电路（Fig. 3）及基线 | 必看：Fig. 3 变压器等效元件与变量；核对文本丢失指数的 $12^{60}$ 与 $2^\ell$ |
| [pdf:p5] | Sec. IV–V, Fig. 4, Table I, Ref. [1]–[15] | 4 通道波形（Fig. 4a–d：$i_{sec,a}^1, i_{prim,a}^1, v_{an}, v_{LVDC}$）、耗时（Table I）、结论与文献 | 必看：核查 Fig. 4 时间窗（0.7–1.4 ms 与 34–50 ms）、纵轴刻度及 Table I 原值 |
