# Ultralow-Latency Hardware-in-the-Loop Platform for Rapid Validation of Power Electronics Designs

**作者**：Dusan Majstorovic, Ivan Celanovic, Nikola Dj. Teslic, Nikola Celanovic, and Vladimir A. Katic
**出处**：IEEE Transactions on Industrial Electronics, Vol. 58, No. 10, pp. 4708–4716
**年份**：2011
**DOI**：10.1109/TIE.2011.2112318
**Zotero key**：HDU7A3A9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：PE 变流器含高频可控开关（IGBT/MOSFET/IGCT/SCR）与二极管，谐波宽且保护紧耦合（IGBT 结温热常数 10–100 µs，近极限数微秒过热）[pdf:p1 Sec. I-A, fn. 1]。20 kHz 载波同步过采样 HIL 需步长 `< 5 µs` [pdf:p2 Sec. I-C]；商用 x86+RTOS 受存储与 I/O 延迟难破 ~10 µs，硬编码 FPGA 又缺通用性 [pdf:p2–p3 Sec. I-A, II-A]。

**方法机制**：提出可编程、可扩展 PE 专用超低延迟（ULL）处理器与工具链，FPGA 上以 1 µs 固定步长同步过采样 [pdf:p1 Abstract] [pdf:p2 Sec. I-C]：
1. **工具链**：上位机含原理图编辑、电路分析/编译、前面板与分析模块（FFT/谐波/结温/RMS/损耗）；硬件仅加载程序与数据即可切换电路，免重综合且兼容 ASIC [pdf:p2–p3 Sec. I-B–C, II-B, Fig. 1]。
2. **分网与扩展**：并行 SPC 阵列独享本地存储解线性子模型；时间关键通路经低延迟 NoC 与静态 SPC 间连线接 I/O、非线性电机求解器、信号发生器、控制/示波/DRAM 回读及跨芯片串行扩展器，非关键通信走 CCRB；支持处理器间、SPC 间与 SPC 内三级扩展 [pdf:p3–p4 Sec. III-A–B, Fig. 3]。
3. **SPC 双核**：含拓扑选择器与线性求解器。选择器为 Moore FSM（参数化 VLIW、去 ALU、起始地址旁路表、单状态寄存器），三相变流器判定约 10 周期 [pdf:p4 Sec. III-C]。离线预计算可达拓扑离散矩阵，以 CRS 及非索引公共区存片上，运行期直接索引 [pdf:p4–p5 Sec. IV–IV-A, Fig. 4]。
4. **混合算术 DPU**：微程序控制同构 DPU 阵列，每 DPU 配双缓冲 SFM 消读停顿；MAC 用 IEEE 754 单精度输入 + 无误差乘 + 宽定点累加消浮点延迟、保结合律，溢出作故障标志；全阵列共享单一 Fix2float 归一化经 MVM bus 写回 [pdf:p4–p5 Sec. IV-A, Fig. 4]。

**精确边界**：
- **已验证**：单 DPU 综合及 32²–256² 稀疏阵（20% 非零元、1–32 DPU）吞吐/延迟 [pdf:p5–p6 Sec. IV-B, Fig. 5–7]；单板原型与工业变频器驱动电机实物并联对比 [pdf:p6–p7 Sec. V, Fig. 8–11]。
- **前置条件**：单步内拓扑时不变且输入分段常数，可达拓扑全量预存 [pdf:p4 Sec. IV]；宽定点累加需先验上界（$10^8$），共享归一化需排程防冲突 [pdf:p5 Sec. IV-A]；器件理想化、电机取静止坐标系且未建共模噪声 [pdf:p6 Sec. V]。
- **未涵盖/未报告**：未测多 FPGA 互联、跨芯片延迟或多变流器系统 [pdf:p3 Sec. III-A] [pdf:p6 Sec. V]；实测为同源门极开环对比，未报闭环 HIL、误差（RMS/MAE）、载波频率、母线电压、负载转矩及 Fig. 9 无源参数 [pdf:p6–p7 Sec. V, Fig. 8–10]；未披露电机求解器实现、编译器细则与最大状态数。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：离散状态空间更新（$x$ 状态、$u$ 输入、$y$ 输出、$A_d,B_d,C_d,D_d$ 矩阵、$T$ 步长）[pdf:p4 Eq. (1)] 及单步 $u(t)$ 分段常数下的精确离散化（`1` 为单位阵，隐含 $A$ 可逆）[pdf:p4 Eq. (2)–(3)]：
$$\begin{bmatrix} x((k+1)T) \\ y(kT) \end{bmatrix}=\begin{bmatrix} A_d(T) & B_d(T) \\ C_d & D_d \end{bmatrix}\begin{bmatrix} x(kT) \\ u(kT) \end{bmatrix},\ A_d(T)=e^{AT},\ B_d(T)=\int_{kT}^{(k+1)T}e^{A[(k+1)T-\tau]}B\,d\tau=[e^{AT}-1]A^{-1}B$$

**实验配置与拓扑**：ML506（Virtex5 VSX50T），2 SPC × 4 DPU/SPC，ULL 核 200 MHz，集成 MicroBlaze（默认时钟，TCP/IP）与定制 A/D I/O 板；I/O 总线标称 8 板（单板 64/64 DI/DO、24/8 AO/AI）；步长 1 µs [pdf:p4 Sec. III-A] [pdf:p6 Sec. V]。ABB ACS150 控制器同源驱动实物（功率级 + 1/4 hp 电机）与仿真器 [pdf:p6 Sec. V, Fig. 8]。Fig. 9 映射：① Signal generator：AC_a/b/c；② SPC1：Lga/b/c → 六脉冲二极管桥 → Ldc、Rdc、Rcdc–Cdc；③ SPC2：经 I/O 接 Gate signals 的两电平 IGBT+二极管逆变桥 → Laf/b/c 与 Y 型 Raf/b/c–Caf/b/c；④ Machine solver：Lam/b/c 与异步电机 [pdf:p7 Fig. 9]。

**表 A：综合、FPGA 资源（Table I）与实测延迟** [pdf:p5–p6 Sec. IV–V, Table I]

| 对象 | 指标/资源 | 数值 | 备注与定位 |
|---|---|---|---|
| 累加器 | 最小位宽 | 58 b（符号+27 b/$10^8$+30 b/$10^{-9}$） | 匹配单精度留 2 数量级裕度 [pdf:p5 Sec. IV-A] |
| 单 DPU | 频率/延迟/资源 | >250 MHz / 6+5 cyc (44 ns) / 270 slices, 2 DSP | Virtex5 -1，64 b（MSB_A=31, LSB_A=-32）；LUT/FF 未单列 [pdf:p5–p6 Sec. IV-B] |
| 整系统 | Slices/BRAM/DSP | 30074/32640 (92%), 117/132 (89%), 40/288 (14%) | 含 MicroBlaze 未拆；通用 HDL 致 DSP 低 [pdf:p6 Table I] |
| HIL 实测 | 步长/回环延迟 | 1 µs / 1–2 µs（实印 $t_{\text{latency}}=1.17\ \mu\text{s}$） | 与变频器通断时间相当 [pdf:p6 Sec. V] [pdf:p7 Fig. 11] |

**表 B：异步电机参数（Table II 原条目）** [pdf:p6 Table II]

| 参数项 | 数值与单位 | 参数项 | 数值与单位 |
|---|---|---|---|
| Type | Induction machine（正文 1/4 hp） | Model | Marathon Electric 56H17T2011 A |
| Number of poles | 2 (1 pair) | Stator resistance Rs | 36.99 ohms |
| Rotor resistance Rr | 28.59 ohms | Stator leakage reactance Xs | 36.30 ohms ($\omega=2\times50\times\pi$) |
| Rotor leakage reactance Xr | 17.13 ohms | Mutual reactance Xm | 680.75 ohms |

**原稿口径微差**：① 摘要/结论称 1 µs 步长与延迟 [pdf:p1 Abstract] [pdf:p7 Sec. VI]，实测回环 1–2 µs [pdf:p6 Sec. V]、Fig. 11 实印 1.17 µs [pdf:p7 Fig. 11]，44 ns 与 Fig. 7 不含选择器及 I/O 延迟 [pdf:p6 Sec. IV-B]；② 单 DPU 综合 >250 MHz/64 b，整系统 200 MHz；③ Sec. IV-A 称 CRS 引自 Ref. 24 [pdf:p4 Sec. IV-A]，而 Ref. 24 实为 10 µs PMSM 论文 [pdf:p8 Ref. 24]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, I–I-A, fn. 1 | 元数据、DOI、摘要、IGBT 热常数 | 核机构（Typhoon RTDS）与脚注 |
| [pdf:p2] | I-A–C, II-A, Fig. 1 | HIL 需求、`< 5 µs` 论据、工具链图 | 查 Fig. 1 软硬件接口 |
| [pdf:p3] | II-A–B, III-A, Fig. 2–3 | 10 µs 瓶颈、算力-延迟图、总架构 | 核片上模块与延迟定位 |
| [pdf:p4] | III-A–C, IV–IV-A, Fig. 4, Eq. (1)–(3) | I/O 上限、三级扩展、FSM、求解器、公式 | 核 Fig. 4 DPU/SFM/Fix2float |
| [pdf:p5] | IV-A–B, Fig. 5–7 | MAC 精度、32²–256² 效率/算力/耗时图 | 查写回瓶颈与步长下界 |
| [pdf:p6] | IV-B, V–VI, Fig. 8, Table I–II | DPU 综合、实验台、资源/电机表（纯图） | 必看 Table I/II（文本缺失） |
| [pdf:p7] | VI, Fig. 9–11, Ref. 1–2 | ACS150 映射电路、波形、1.17 µs 图 | 核拓扑、毛刺与实印延迟 |
| [pdf:p8] | Ref. 3–45, Bio (1) | 参考文献、一作简介 | 查 [17]、Ref. [24] 与 [41] |
| [pdf:p9] | Bio (2)–(5) | 其余四位作者履历 | 核 ABB/Typhoon RTDS/MIT |
