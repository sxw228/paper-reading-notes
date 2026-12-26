# A Versatile Cluster-Based Real-Time Digital Simulator for Power Engineering Research

**作者**：Lok-Fu Pak, M. Omar Faruque, Xin Nie, and Venkata Dinavahi
**出处**：IEEE Transactions on Power Systems, Vol. 21, No. 2, pp. 455–465
**年份**：2006
**DOI**：10.1109/tpwrs.2006.873414
**Zotero key**：6KBUIWBJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：离线电磁暂态工具难以对接实体控制器或保护装置，高频开关多电平多脉波变流器对实时带宽要求极高 [pdf:p1 Sec. I]。本文报道阿尔伯塔大学 RTX-Lab 全 COTS 并行分布式集群实时仿真器，并以三电平 12 脉波矢量控制交流传动验证 10 μs 实时仿真 [pdf:p1 Abstract] [pdf:p1–p2 Sec. I]。
- **方法机制**：
  - **硬件与通信**：集群含 8 个双路 3.0 GHz Intel Xeon 节点（16 颗处理器，共享内存 2.67 Gbps），主从调度；6 台主机（3.0 GHz Pentium IV HT，1 台许可机）经 1 Gbps 以太网接入 [pdf:p2–p3 Sec. II-A–II-B] [pdf:p2 Fig. 2]。节点间配 480 Gbps InfiniBand（24×10 Gbps 双口，PCI-X HCA 30 Gbps）与 FPGA 间 DMA 链路 SignalWire（1.2 Gbps 全双工、200 ns 延迟）；I/O 经 100 MHz Xilinx Virtex-II Pro FPGA（图 3 丝印 XC2VP7）接入，原生分辨率 10 ns，配合插值精度 <1 μs [pdf:p3 Sec. II-C–II-D] [pdf:p3 Fig. 3]。
  - **软件与同步**：目标机用单内核 RedHawk Linux RTOS，XHP（CPU 屏蔽）将一 CPU 专用于确定性求解、另一颗跑 RTOS 抑抖动；主机用 Windows XP、OPAL-RT RT-Lab、MATLAB/SIMULINK（SimPowerSystems、RT-EVENTS、RTW、C/C++ 与 FORTRAN S-function，可接 LabVIEW、Python） [pdf:p3–p4 Sec. III] [pdf:p4 Fig. 4]。同步精度：软件 RTOS 定时器 500 μs、XHP CPU 时钟 <1 μs、含 I/O 必用 FPGA 硬件定时器（亚微秒级）；单子系统按 I/O、计算、采集、等同步 4 阶段运行，双子系统增主从上步收发与从阻塞释放 [pdf:p4–p5 Sec. IV] [pdf:p5 Fig. 5]。
  - **案例建模与优化**：电气网络分三部分——线性电路状态空间（SS）、三电平 12 脉波 IGBT 时标桥（TSB）开关函数一阶反馈、转子坐标系五阶 Park 自定义感应电机（SCIM）二阶反馈 [pdf:p5–p6 Sec. V-A–V-B] [pdf:p6 Fig. 6–Fig. 7]。合并滤波与变压器折算电感消 4 状态并去整流桥缓冲电路，压至 6 维；双反馈缩减 B、C、D 维数；慢动态电机用前向欧拉法（避代数环），其余用 RK4 [pdf:p6–p7 Sec. V-C]。
- **精确边界条件**：
  - **已验证范围**：单节点（10 μs、最大计算 5.35 μs、无超步）与双节点（主线性电路、从电机+变流器+控制器，12 μs）实时仿真，经 FPGA 模拟口接示波器，对比 10 μs PSCAD/EMTDC 稳态、谐波与阶跃暂态 [pdf:p7–p10 Sec. V-E–V-G]。
  - **显式前置条件**：多速率采样率须为最小率整数倍 [pdf:p5 Sec. IV-C]；含物理 I/O 必启用 FPGA 硬件同步 [pdf:p4 Sec. IV]；TSB 不含同步电机封锁门极下的三电平整流工况 [pdf:p6 Sec. V-C]；10 μs 需极简 I/O 且受动态改参超步约束 [pdf:p9 Sec. V-G]。
  - **本文未涵盖或未报告**：未测 3–8 节点扩展、时间并行与实体控制器闭环 HIL [pdf:p1–p2 Sec. I] [pdf:p7–p10 Sec. V]；摘要提多速率，第 V 节仅报统一 10 μs（单节点）与 12 μs（双节点）步长，未单列快慢步长 [pdf:p1 Abstract] [pdf:p7–p10 Sec. V-F–V-G]；未报双节点（4 μs 通信）所用链路（InfiniBand 或 SignalWire）、开 HT 后步长、启用 I/O 通道数、平台成本及 Table III 外的直流电感、电机电气机械参数与 PI 增益 [pdf:p9–p10 Sec. V-G] [pdf:p10 Table III]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 线性 SS 方程 [pdf:p6 Eq. (1)–(2)]：$\dot{x}=Ax+Bu$，$y=Cx+Du$；$x\in\mathbb{R}^6$（$i_{Ldc+},i_{Ldc-},v_{Cdc+},v_{Cdc-},i_{LT1},i_{LT2}$），$u\in\mathbb{R}^{17}$，$y\in\mathbb{R}^{14}$ [pdf:p6 Sec. V-B]。
  - $dq$ 矢量控制 [pdf:p7 Eq. (3)–(4)]：$T_e^*=i_q^*\psi_r\frac{3}{2}\frac{P}{2}\frac{L_m}{L_r}$，$\psi_r^*=L_m i_d^*$（Eq. (3) 写 $P/2$，下文定义 $P$ 为极对数，Table III 载 4-pole） [pdf:p7 Sec. V-D] [pdf:p10 Table III]。
- **实验配置**：Table III 参数为 780 $V_{ll}$ rms @ 60 Hz，$R_s=0.0312\ \Omega$、$L_s=5.635$ mH；Y-Y-$\Delta$ 变压器 100 kVA、1000 V、390 V、390 V、漏抗 0.005 pu；直流 $\pm 390$ V、30000 $\mu$F；SCIM 4 极 50 HP 460 $V_{ll}$ [pdf:p10 Table III]。PWM 载波 2.5 kHz，实时与 PSCAD/EMTDC 均取 10 μs；运行 10 s 后录 40.0 ms 稳态（$T_m^*=140$ N·m、$\omega_m^*=160$ rad/s）；$t=10$ s 施 Case 1（$T_m^*:0\to 140$ N·m）与 Case 2（$\omega_m^*:120\to 160$ rad/s） [pdf:p7–p9 Sec. V-F]。
- **精度对比（10 μs，Table I）** [pdf:p9 Table I]：

| 指标 | 实时仿真 | PSCAD | 原稿口径并列注记 |
| :--- | :--- | :--- | :--- |
| 稳态 $V_{ab}$ RMS、Pk-Pk | 436 V、1.61 kV | 439 V、1.59 kV | [pdf:p8 Fig. 9] 屏显 436 V、1.62 kV |
| 稳态 $I_a$ RMS、Pk-Pk | 42.30 A、132 A | 43.95 A、136 A | [pdf:p8 Fig. 9] 屏显 42.3 A、130 A |
| 基波 $V_{ab}$、$I_a$（53 Hz） | 573.80 V、58.71 A | 573.24 V、60.30 A | 谐波 $m_f\pm 4,2m_f\pm 1,2m_f\pm 5$ [pdf:p8] |
| %THD（$V_{ab},I_a$）、V/Hz | 43.58、21.09、8.226 | 44.58、22.89、8.283 | 基波频率均为 53 Hz |
| Case 2 Max $I_a$（$\Delta\omega_m=40$） | 100.0 A | 101.3 A | [pdf:p9 Fig. 14] 屏显 100 A |
| Case 1 $\Delta I_a$（$\Delta T_m=140$） | 35.4 A | 36.6 A | [pdf:p8] 33.5→70.4 A（离线 33.8→69.5 A） |

- **步长耗时（Table II 及 Sec. V-G）** [pdf:p9–p10 Sec. V-G] [pdf:p10 Table II]：

| 配置与任务 | 耗时或步长 | 细节 |
| :--- | :--- | :--- |
| 单节点总步长 | 10.00000000 μs | 计算 5.347666667（文 5.35）、空闲 2.492333333（2.49）、采集 1.000000000 μs |
| 单节点其余 5 项 | 共 1.160000000 μs | 状态 0.232666667、目标请求 0.067666667、主机请求 0.040000000、同步 0.032333333、其他 0.787333333 μs |
| 双节点（默认与 HT） | 12 μs（HT 未报） | 默认主 2.46、从 3.51、通信约 4 μs；双目标开 HT 主 1.91、从 3.47 μs |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 核心内容 | 直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | Abstract、Sec. I | 出版信息、COTS 动机、RTX-Lab 与 10 μs、5.35 μs | 核对题名与 DOI |
| [pdf:p2] | Sec. I–II-A、Fig. 1–2 | 实物照、硬件架构总图与 11 类应用 | 核查硬件拓扑 |
| [pdf:p3] | Sec. II-B–III-A、Fig. 3 | Virtex-II Pro（XC2VP7）板；主机、10 ns I/O 与四链路 | 查证链路与 FPGA |
| [pdf:p4] | Sec. III–IV、Fig. 4 | 软件框图（左栏两节点链路标 Intra-Node）与同步 | 查证软件栈与同步 |
| [pdf:p5] | Sec. IV–V-B、Fig. 5 | 单与双子系统步长时序、延迟、多速率与案例 | 核对主从阻塞时序 |
| [pdf:p6] | Sec. V-B–C、Fig. 6–7、Eq. (1)–(2) | 主电路、三模块耦合与 $6\times 6$ 稀疏图、优化 | 核对主接线与状态 |
| [pdf:p7] | Sec. V-C–F-1、Fig. 8、Eq. (3)–(4) | 矢量控制（磁链块印 $L_m/(1-(L_r/R_r)s)$）与稳态 | 核对控制与划分 |
| [pdf:p8] | Sec. V-F、Fig. 9–12 | 稳态波形、谐波谱（图 4735、文 4736 Hz）、Case 1 | 核对屏显与谐波 |
| [pdf:p9] | Sec. V-F–G、Fig. 13–15、Table I | Case 1 离线、Case 2、Table I 与单双节点耗时 | 核对 Table I 与瓶颈 |
| [pdf:p10] | Sec. V-G–VI、Table II–III | Table II 八项耗时、Table III 参数与文献 [1]–[18] | 核对计时与参数 |
| [pdf:p11] | Ref [19]、作者传记 | 文献 [19] 及四位作者履历与照片 | 确认末页无新图表 |
