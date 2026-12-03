# Decoupled Detailed Equivalent Model for Parallel and Multi-Rate EMT-Type Simulation of Modular Multilevel Converter With Battery Energy Storage

**作者**：Walid Hatahet, Hengyu Li, Liwei Wang, Wei Li
**出处**：IEEE Transactions on Power Delivery, Vol. 41, No. 2, pp. 740–756, April 2026
**年份**：2026
**DOI**：10.1109/TPWRD.2025.3648650
**Zotero key**：ZCTMZQ9T

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：集成电池储能（BESS）的 MMC 含大量子模块（SM）及高频 DC-DC 斩波器。传统耦合详细等效模型（C-DEM）用梯形法离散化与二值电阻（$1\text{ m}\Omega$ / $1\text{ M}\Omega$）表征 IGBT，全桥子模块（FBSM）需每步求解 $4\times 4$ 时变电导节点方程并频繁 LU 重分解，且 SM 与电池（BS）侧开关频率悬殊 [pdf:p1 Sec. I]、[pdf:p3 Sec. II-A, Eq. (1)]。
- **方法机制**：
  1. **解耦详细等效模型（D-DEM）**：以开关函数 $S\in\{1,-1,0\}$（FBSM）和 $G\in\{1,0\}$（BS 侧半桥斩波器）替代二值电阻，用显式前向欧拉法离散 $v_{C_{SM}}$，将 SM 与 BS 侧解耦为两个 $1\times 1$ 电压方程，保持网络与 SM 电导矩阵恒定 [pdf:p3–p4 Sec. II-B, Fig. 2(d), Eq. (2)–(7)]。解锁与闭锁模式均经反并联二极管按电流方向切换 $V_p/V_n$ 等效源，并求和 $N_{cell}$ 个 SM 形成桥臂等效电路；HBSM 推导作者称类似而略去 [pdf:p3–p4 Sec. II-B, Fig. 3, Eq. (8)–(12)]。
  2. **多速率仿真**：CPU 以大步长 $\Delta t_L$（默认 $20\ \mu\text{s}$）解网络与 SM 侧，GPU 以小步长 $\Delta t_S$（默认 $5\ \mu\text{s}$）每大步迭代 $n=\Delta t_L/\Delta t_S$ 次解 $C_{SM}$ 与 BS 侧 [pdf:p2 Sec. I]、[pdf:p4–p5 Sec. II-C, Fig. 4–5]。CPU→GPU 传递的 $i_{x,j}$ 与 $S$ 在 $\Delta t_L$ 内零阶保持（ZOH），GPU→CPU 回传 $\Delta t_L$ 内平均桥臂电压 $\overline{V_{\alpha,x,j}}$ [pdf:p5 Fig. 5–6, Eq. (13)–(14)]。
  3. **开关插值（SI）与电池模型**：在 $[t,t+\Delta t_S]$ 内线性求交调制波 $m_{BS}$ 与载波 $c_{BS}$ 得 $t_{z,BS}$ 与占空比 $d_{BS}$，以平均电容电流与扩展开关函数 $\hat{G}\in\{0,1,d_{BS}\}$ 补偿步内开关 [pdf:p5–p6 Sec. II-D, Fig. 7, Eq. (15)–(24)]；同理在 $\Delta t_L$ 下用于 SM 侧移幅 PWM（含三次谐波注入）及 NLM 量化边界求交 [pdf:p6–p7 Fig. 8]、[pdf:p12–p14 Sec. V-C–D, Fig. 19–22]。电池采用 Shepherd 模型 [pdf:p7 Sec. II-E, Eq. (25)–(26)]。
  4. **CPU-GPU 并行**：CPU 负责初始化、调制合成、网络求解与桥臂电流；GPU 用 6 个 CUDA stream 启动 6 个核函数（每臂 1 线程块、每 SM 1 线程，$\text{blockDim}=32\times 2^m\le 1024$），配合映射锁页内存与并行归约 [pdf:p7–p8 Sec. III-A–B, Fig. 9–10, Eq. (27)]、[pdf:p14 Sec. V-E]。
- **验证边界与未报告项**：
  - 精度仅在两端 $\pm 320\text{ kV}$ MMC-HVDC（$N_{cell}=10$）对照 Simulink $1\ \mu\text{s}$ 详细模型（与 PSCAD/EMTDC 核对 RRMSE $<0.01\%$）验证 [pdf:p8 Sec. IV]；效率测试 $N_{cell}\in\{10,40,200,400\}$、仿真 $1\text{ s}$，均为离线加速（GPU 耗时 $9.70\text{–}14.01\text{ s}$）[pdf:p11 Table I]。稳定性分析仅基于单相 1-SM/臂、$\Delta t_L=2\Delta t_S$ 且忽略 $\Delta t_L^2,\Delta t_L^3$ 的线性化模型 [pdf:p14–p15 Sec. V-F]。
  - **未报告项**：完整电路/电池/控制器参数表（$C_{SM},L_{arm},L_{BS},R_{BS}$、精确开关频率、Shepherd 常数）、Intel i7 具体型号、浮点精度、CUDA/VS 版本、PCIe 传输耗时占比、$N_{cell}>10$ 精度数据、AC 故障/BESS 阶跃/NLM 的 RRMSE 数值，以及 Sec. V-E 缓存策略（LRU/LFU/FIFO）实测指标 [pdf:p7–p14 Sec. III–V]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：$v_{C_{SM}}(t+\Delta t)=v_{C_{SM}}(t)+\frac{\Delta t}{C_{SM}}i_{C_{SM}}(t)$ [pdf:p3 Eq. (4)]；解锁 $v_{SM}=Sv_{C_{SM}},v_{BS}=Gv_{C_{SM}},i_{C_{SM}}=Si_{SM}+Gi_{BS}$ [pdf:p4 Eq. (5)–(7)]；FBSM 闭锁 $V_{p,SM}=v_{C_{SM}},V_{n,SM}=-v_{C_{SM}},V_{p,BS}=v_{C_{SM}},V_{n,BS}=0$，$i_{C_{SM}}=|i_{SM}|+i_{BS}\ (i_{BS}>0)$ 或 $|i_{SM}|\ (i_{BS}<0)$ [pdf:p4 Eq. (8)–(10)]；平均桥臂电压 $\overline{V_{\alpha,x,j}}(t+\Delta t_L)=\frac{1}{n}\sum_{k=1}^{n}V_{\alpha,x,j}(t+k\Delta t_S)$ [pdf:p5 Eq. (14)]（原文 Eq. (13) 印刷系数为 $\Delta t_S/C_{SM}$ 且含 $1/n$；稳定性推导中 $\Delta t_L=2\Delta t_S$ 的 Eq. (31) 则按含 $t_k$ 的三点均值 $\frac{1}{3}[v_C(t_k)+v_C(t_k+\Delta t_S)+v_C(t_k+2\Delta t_S)]$ 展开 [pdf:p15 Eq. (31)]）；开关插值 $t_{z,BS}=\frac{\Delta t_S}{1-r_{BS}}+t$，$d_{BS}=t_{on,BS}/\Delta t_S$，$i_{C_{SM},avg}=d_{BS}i_{BS}+d_{SM}i_{SM}$，$v_{BS}=\hat{G}v_{C_{SM}}$ [pdf:p6 Eq. (16)–(24)]；Shepherd 电池模型 [pdf:p7 Eq. (25)–(26)]；稳定性近似条件 $\lambda_{1,2}=\left|1-\frac{\Delta t_L}{4(L/R)}-\frac{\Delta t_L}{2CR_b}\right|<1$ [pdf:p15 Eq. (36)]；误差指标为 RRMSE [pdf:p12 Eq. (28)]。
- **实验配置与基线**：Intel-i7（16 GB RAM）+ NVIDIA RTX-2060（1920 CUDA cores，6 GB GDDR6，1750 MHz），C/CUDA C（Visual Studio 编译）[pdf:p7 Sec. III-A]、[pdf:p11 Sec. IV-G]。测试工况：稳态 6 模型对比、$t=0.7\text{–}0.8\text{ s}$ 三相/单相 AC 故障、$t=0.8\text{ s}$ DC 短路闭锁、$t=0.9\text{ s}$ BESS 有功 $100\to 200\text{ MW}$（$i_{BS}:55\to 110\text{ A}, i_{dc}:645\to 483\text{ A}$）、$t=1.1\text{ s}$ AC 有功 $500\to 250\text{ MW}$（$i_{grid-1}:1225\to 620\text{ A}$）[pdf:p8–p11 Sec. IV-A–F, Fig. 12–17]。

| $N_{cell}$ | C-DEM 5µs (CPU, s) | D-DEM 5µs (CPU, s) | D-DEM 20&5µs (CPU, s) | D-DEM 20&5µs (CPU-GPU, s) | CPU/CPU-GPU 加速比 | 来源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | 119.81 | 83.50 | 48.48 | 9.70 | 4.99 | [pdf:p11 Table I] |
| 40 | 345.98 | 162.20 | 127.70 | 10.30 | 12.40 | [pdf:p11 Table I] |
| 200 | 1634.87 | 628.06 | 583.88 | 12.64 | 44.27 | [pdf:p11 Table I] |
| 400 | 3110.78 | 1121.70 | 1109.20 | 14.01 | 79.23 | [pdf:p11 Table I] |

- **其余量化指标**：CPU 端 D-DEM $5\ \mu\text{s}$ 较 C-DEM 加速 $1.42\times$–$2.77\times$，D-DEM $20\&5\ \mu\text{s}$ 加速 $2.47\times$–$2.81\times$ [pdf:p11 Sec. IV-G]。桥臂电流 RRMSE（Table III）：稳态均值 $0.35\%$（$0.32\%\text{–}0.44\%$）、有功阶跃均值 $0.45\%$（$0.40\%\text{–}0.52\%$）、DC 故障均值 $0.31\%$（$0.26\%\text{–}0.35\%$）[pdf:p12 Table III]。有功阶跃外推对比（Table II）：$10\&5\ \mu\text{s}$ ZOH/线性/二次为 $0.34\%/0.38\%/0.37\%$；$20\&5\ \mu\text{s}$ 为 $0.45\%/0.55\%/0.53\%$；$40\&5\ \mu\text{s}$ 为 $0.73\%/0.92\%/0.92\%$ [pdf:p12 Table II]。三次谐波注入（$\Delta t_L=100\ \mu\text{s},\Delta t_S=5\ \mu\text{s}$，Table IV）：SM 侧开/关 SI 均值 $0.12\%$（$0.10\%\text{–}0.15\%$）/ $0.25\%$（$0.23\%\text{–}0.28\%$）[pdf:p13 Table IV]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节定位 | 图/表/公式清单 | 回查适用场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I | 摘要加速比（2.81×、79×）、DOI 与作者单位 | 核对元数据与研究动机 |
| [pdf:p2] | Sec. I, II-A | 文献评述 [19]–[33]、四项贡献列表 | 核对既有文献对比声明 |
| [pdf:p3] | Sec. II-A, II-B | Fig. 1, Fig. 2(a)–(d), Eq. (1)–(4) | 核对 C-DEM/D-DEM 电路与降阶 |
| [pdf:p4] | Sec. II-B, II-C | Fig. 3(a)–(b), Eq. (5)–(12) | 核对解锁/闭锁方程与桥臂等效 |
| [pdf:p5] | Sec. II-C, II-D | Fig. 4–6, Eq. (13)–(15) | 核对多速率划分、数据流与均值回传 |
| [pdf:p6] | Sec. II-D | Fig. 7(a)–(e), Eq. (16)–(24) | 核对 BS 侧开关插值与 $\hat{G}$ 公式 |
| [pdf:p7] | Sec. II-D–E, III-A–B | Fig. 8, Fig. 9, Eq. (25)–(26) | 核对移幅 PWM、Shepherd 与 CUDA 映射 |
| [pdf:p8] | Sec. III-B, IV, IV-A | Fig. 10, Fig. 11, Eq. (27) | 核对 CUDA 流程、锁页内存与测试网 |
| [pdf:p9] | Sec. IV-A–C | Fig. 12(a)–(d), Fig. 13(a)–(d) | 核对 6 模型稳态与三相 AC 故障波形 |
| [pdf:p10] | Sec. IV-C–E | Fig. 14–16 | 核对单相故障、DC 闭锁与 BESS 阶跃 |
| [pdf:p11] | Sec. IV-F–G | Fig. 17, Table I, Fig. 18 | 核对 AC 阶跃、核心耗时表与效率曲线 |
| [pdf:p12] | Sec. IV-G, V-A–C | Table II, Table III, Eq. (28) | 核对 RRMSE、外推与三工况误差表 |
| [pdf:p13] | Sec. V-C–D | Fig. 19–21, Table IV | 核对三次谐波注入与 NLM 插值原理 |
| [pdf:p14] | Sec. V-D–F | Fig. 22–24 | 核对 NLM 波形、显存策略与稳定性电路 |
| [pdf:p15] | Sec. V-F, VI | Eq. (29)–(36) | 核对四步离散推导与特征值稳定条件 |
| [pdf:p16] | Sec. VI, Ref., Bio | 参考文献 [1]–[37]、一作简介 | 追溯 [34]–[37] 原始来源 |
| [pdf:p17] | Biographies | 后三位作者简介 | 核对作者履历与所属机构 |
