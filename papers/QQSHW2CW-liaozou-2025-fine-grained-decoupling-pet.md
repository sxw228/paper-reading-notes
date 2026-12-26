# A Fine-Grained Decoupling Method for High-Efficiency Electromagnetic Transient Simulation of Power Electronic Transformers

**作者**：Yifu Liaozou, Ziwei Zhao, Jiajun Luo, Shujun Yao*
**出处**：2025 12th International Forum on Electrical Engineering and Automation (IFEEA), pp. 1268–1277
**年份**：2025
**DOI**：10.1109/ifeea66847.2025.11388503
**Zotero key**：QQSHW2CW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子变压器（PET，以级联 H 桥 CHB-PET 与双有源桥 DAB 为主）因多模块级联与高频开关动作，在电磁暂态（EMT）详细模型仿真中面临矩阵维数高、开关触发导纳矩阵频繁 LU 重分解、步长小与效率低的问题 [pdf:p1–p2 Sec. I]。现有延迟插入法（LIM）需插入额外寄生电感与对地电容，改变系统动态并迫使步长缩至纳秒/亚微秒级；一步延迟分割在开关动作时需退回隐式后向欧拉而丧失并行性；端口单步化简法在复杂中间级（如多有源桥 MAB）时反求历史电流源开销大且需重构解耦方案 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **中心积分逆向半步长解耦**：将梯形积分方程右端的状态量与输入量以中心积分近似为 $u^{n+1/2}\Delta t$，把系统分为两组子系统 $x_1$（$p$ 个）与 $x_2$（$q$ 个），两组相差半步长交替求解，同组内完全并行 [pdf:p2–p3 Sec. II-A, Fig. 3–Fig. 4, Eq. (3)–(5)]。
2. **恒定导纳的 DAB 与 MAB 解耦电路**：以二值电阻表示开关，取电容电压与变压器端口电流为状态变量；在 $G_{\text{eq1}}=G_{\text{eq2}}\approx 0$、$R_{\text{eq1}}=R_{\text{eq2}}=2R_{\text{on}}$ 下，开关通断仅改变受控源系数 $k_u, k_i$，导纳矩阵恒定无需重分解 [pdf:p3–p4 Sec. II-B, Eq. (6)–(10)] [pdf:p6 Sec. IV-A]。同理将多绕组变压器整体作为子系统，推广至四端口 MAB 解耦电路 [pdf:p4 Sec. II-C, Eq. (11)–(12), Fig. 9]。
3. **ISOP 端口化简与闭锁态一体化电路**：对输入串联、输出并联（ISOP）型 CHB-PET 给出 $N$ 级 H 桥串并联等效化简，整机拆分为电压组（$U_1, U_2$）与电流组（$I_1, I_2$）[pdf:p4–p5 Sec. II-D, Sec. III-A, Eq. (13)–(14), Fig. 10–Fig. 12]。针对部分闭锁（仅 DAB 闭锁）与完全闭锁（CHB 与 DAB 均闭锁），提出含二极管桥、辅助开关 $S_1\text{–}S_4$ 及 $\alpha \in \{0,1\}$ 的一体化电路，完全闭锁按 $i_{\text{SM}}$ 符号切换 $k_u=k_i=(-1)^k$，避免模式切换状态转移问题 [pdf:p4–p5 Sec. II-E, Eq. (15), Fig. 13–Fig. 15]。
4. **GPU 并行流程与稳定性分析**：CPU 初始化并经 `cudaMemcpy` 拷入显存，GPU 按半步长循环执行 5 个核函数（Kernel1 更新 $i$，$2N+1$ 线程；Kernel2 更新 $J_{\text{eq}}$，$2N+1$ 线程；$t\leftarrow t+\Delta t/2$；Kernel3 更新 $u$，$2N$ 线程；Kernel4 更新 $U_{\text{eq}}$，$2N+1$ 线程；Kernel5 更新 $R_{\text{eq}}$，$N$ 线程），各核间经全局内存同步 [pdf:p5 Sec. III-B, Fig. 16]。连续系统经 Lyapunov 第二法证 $A^TP+PA<0$；离散系统由状态矩阵特征值模 $|\lambda(A_i)|<1$ 确定稳定步长 [pdf:p6 Sec. IV-B–C, Eq. (16)–(23)]。

### 精确边界条件
- **已验证范围**：单相 5 模块 ISOP CHB-PET（10 kV 输入、10 kHz DAB、1 kHz CHB、1 μs 步长）与 PSCAD/EMTDC 详细模型（DM）的稳态、3 类暂态及两阶段闭锁重启精度对比 [pdf:p6–p8 Sec. V-A, Table I, Fig. 17–Fig. 20]；3–100 模块在不同频率（5/20 kHz）与步长（0.5/1 μs）下，C++ 串行/并行等效解耦模型（EDM）与 DM 的耗时对比 [pdf:p8–p9 Sec. V-B, Table II–Table III]。
- **显式前置条件**：假设 $G_{\text{eq}}\approx 0$、$R_{\text{eq}}=2R_{\text{on}}$（计及导通损耗）[pdf:p3–p4 Sec. II-B] [pdf:p6 Sec. IV-A]；步长须满足离散特征值在单位圆内（算例中 H 桥 27 ms、DAB 355 μs 失稳）[pdf:p6 Sec. IV-C]；闭锁重启算例在 3 s 电压跌落闭锁后经 90 ms 延迟并投辅助直流电源预充 10 ms 再重启，以抑制直流母线电压冲击误差 [pdf:p8 Sec. V-A]。
- **本文未涵盖或未报告**：未做 MAB 数值仿真验证 [pdf:p4 Sec. II-C] [pdf:p6–p9 Sec. V]；未报告实测 GPU 具体型号、CUDA 版本、显存配置、线程块划分及数据拷贝耗时占比（Ref. [25] 列 GTX 1080 白皮书但正文未声明实测型号）[pdf:p5–p10 Sec. III-B, Sec. V, Ref. 25]；未含三相拓扑、实时 HIL 实测、开关损耗及相对误差（RE）数学定义式 [pdf:p6–p9 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **通用半步长解耦迭代** [pdf:p3 Eq. (4)–(5)]：$x_i^{n+1}-x_i^n+D_i\frac{x_i^{n+1}+x_i^n}{2}\Delta t \approx \sum_{j\neq i} A_{\beta,ij}x_j^{n+1/2}\Delta t + u_i^{n+1/2}\Delta t$；分组形式为 $x_1^{n+1}=\alpha_1 x_1^n+\beta_1 f_1(x_2^{n+1/2},u_1^{n+1/2})$ 与 $x_2^{n+1/2}=\alpha_2 x_2^{n-1/2}+\beta_2 f_2(x_1^n,u_2^n)$。
- **DAB 解耦与受控源** [pdf:p3–p4 Eq. (6)–(10)]：受控源 $U_{\text{Teq}}=k_u u_C$、$J_{\text{Teq}}=k_i i_T$，简化条件 $G_{\text{eq1}}=G_{\text{eq2}}\approx 0$、$R_{\text{eq1}}=R_{\text{eq2}}=2R_{\text{on}}$。原稿口径注记：Eq. (8) 中 $G_{\text{eq}}, R_{\text{eq}}$ 对角元自带负号而 Eq. (6) 矩阵已写 $-G_{\text{eq}}, -R_{\text{eq}}$；$k_{i2}, k_{u2}$ 分母印刷为 $R_{11}+R_{12}$ [pdf:p3 Eq. (6), Eq. (8)]。
- **串并联化简与闭锁态判据** [pdf:p4–p5 Eq. (13)–(15)]：串联 $N$ 级 $U_{\text{eq}}=\sum_{i=1}^N U_{\text{eq}i}$、完全闭锁 $R_{\text{eq}}^{\text{Cb}}=2R_{\text{on}}N$；部分闭锁 $S_1,S_3$ 断、$S_2,S_4$ 合、$\alpha=1$；完全闭锁 $S_2,S_4$ 断、$S_1,S_3$ 合、$\alpha=0$，且 $k_u=k_i=(-1)^k$（$i_{\text{SM}}>0$ 取 $k=0$，$i_{\text{SM}}<0$ 取 $k=1$）[pdf:p5 Sec. II-E, Fig. 15]。原稿注记：Eq. (13) 写 $R_{\text{eq}}=2iR_{\text{on}}$，Eq. (15) 写 $C_{\text{eq}}=\sum (1/C_i)$ [pdf:p4 Eq. (13)] [pdf:p5 Eq. (15)]。
- **离散状态矩阵** [pdf:p6 Eq. (22)–(23)]：H 桥 $2\times 2$ 矩阵显式含 $L,C,R_{\text{eq}},k_i,k_u,\Delta t$；DAB $4\times 4$ 矩阵元素 $x_1,x_2,a_{11}\text{–}a_{14},b_{11}\text{–}b_{14}$ 正文未展开定义。

### 实验配置与基线
- **软硬件与基线**：EDM 用 Visual Studio 2022 C++ 实现，基线为 PSCAD/EMTDC 详细模型（DM）；CPU 为 Intel Core i7-9700k（8 核、16 GB RAM），GPU 型号未报告 [pdf:p6–p7 Sec. V]。
- **5 模块精度测试参数（Table I）**：步长 1 μs，交流源 10 kV，输入电感 25 mH，高压侧电容 0.01 F，低压侧电容 30 μF，输出负载 20 Ω；CHB/DAB 开关频率 1 kHz / 10 kHz；变压器变比 1:1、$S_{\text{TN}}=10$ MVA、频率 10 kHz、辅助电感 100 μH、绕组额定电压 180 kV [pdf:p7 Table I, Fig. 17]。
- **效率测试与口径注记**：模块数 3–100，仿真时长 0.5 s；Table II 对比 5 kHz 与 20 kHz（未单列步长），Table III 对比 0.5 μs 与 1 μs（10 kHz）[pdf:p8–p9 Sec. V-B, Table II–Table III]。口径注记：Sec. V-B 文字将 SSR/PSR 写为 EDM/DM，而 p9 实算加速比均为 DM/EDM；Table II 与正文峰值加速比标 20 kHz，Fig. 21(b) 图注与子图标为 10 kHz [pdf:p8–p9 Sec. V-B, Table II, Fig. 21]。

### 核心量化结果表

| 验证工况 | 对比指标 | 原文报告数值 | 证据定位 |
|---|---|---|---|
| 离散稳定性（H 桥 / DAB） | 特征值模 $>1$ 失稳步长 | H 桥：27 ms；DAB（1 kHz, 100 μH, 1.5 kV, 0.03 MVA）：355 μs | [pdf:p6 Sec. IV-C] |
| 稳态精度（5 模块） | $I_i, U_1, U_2, U_L$ 最大 RE | 各周期均 $<1\%$ | [pdf:p7 Fig. 18] |
| 暂态精度（5 模块，3 工况） | $U_L$ 最大 RE（短路闭锁/电压跌升/负载阶跃） | 全周期均在 $1\%$ 以内 | [pdf:p7–p8 Fig. 19] |
| 闭锁态精度（5 模块，2 阶段） | $U_L$ 最大 RE（0.1 Ω 短路闭锁与预充重启） | 全周期 $<1.4\%$ | [pdf:p8 Fig. 20] |
| 效率：3 / 100 模块（5 kHz） | DM / EDM 串行 / 并行耗时（ms） | 3 模: 16238 / 2766 / 2922；100 模: 5807242 / 39563 / 9593 | [pdf:p9 Table II] |
| 效率：3 / 100 模块（20 kHz） | DM / EDM 串行 / 并行耗时（ms）及峰值加速比 | 3 模: 19446 / 2496 / 3132；100 模: 9218492 / 38850 / 9471（SSR 237, PSR 973） | [pdf:p9 Table II, Sec. V-B] |
| 效率：3 / 100 模块（0.5 μs） | DM / EDM 串行 / 并行耗时（ms）及峰值加速比 | 3 模: 17172 / 2625 / 3227；100 模: 6205391 / 39047 / 9566（SSR 158, PSR 648） | [pdf:p9 Table III, Sec. V-B] |
| 效率：3 / 100 模块（1 μs） | DM / EDM 串行 / 并行耗时（ms） | 3 模: 9307 / 1486 / 2047；100 模: 3089683 / 19547 / 5250 | [pdf:p9 Table III] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 页面展示内容与视觉核验要点 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题录、Sec. I、Fig. 1 | IFEEA 2025 会议出处与 DOI；Fig. 1 配电网 PET 应用与 ISOP CHB-PET 连接图 | 核对题录与 CHB-PET 拓扑 |
| [pdf:p2] | Sec. I–II-A、Fig. 2–3、Eq. (1)–(2) | Fig. 2 LIM 支路/节点；Eq. (1)–(2) LIM 格式（Eq. (1) 误印 $U_j^{n+1/2}$）；Fig. 3 积分面积对比 | 核查 LIM 方程与中心积分示意 |
| [pdf:p3] | Sec. II-A–B（标题为 `Subsection`）、Fig. 4–8、Eq. (3)–(9) | Fig. 4 半步长并行图（笔误 `n+2/3`）；Fig. 5 与 Fig. 6 完全重复；Fig. 7 与 Fig. 8 完全重复（Fig. 8 误贴 DAB 解耦图）；Eq. (6)–(9) DAB 状态方程 | 复核 DAB 符号微差及原稿重复插图 |
| [pdf:p4] | Sec. II-B–E、Fig. 9–11、Eq. (10)–(14) | Eq. (10) DAB 差分方程；Eq. (11)–(12) 与 Fig. 9 MAB 解耦（Eq. (11) 末行 $i_{T1}$ 笔误）；Fig. 10–11 串并联等效（Fig. 11 图注误写 `Series`） | 核对 MAB 解耦与端口串并联公式 |
| [pdf:p5] | Sec. II-E–III-B、Fig. 12–16、Eq. (15) | Fig. 12 整机解耦分组；Fig. 13 与 Fig. 14 完全重复；Fig. 15 闭锁态一体化电路；Fig. 16 GPU 五核函数并行流程图 | 复核闭锁开关逻辑与 GPU 线程分配 |
| [pdf:p6] | Sec. IV-A–C、Sec. V 始、Eq. (16)–(23) | Sec. IV-A 四条特性；Eq. (16)–(18) Lyapunov 矩阵；Eq. (19)–(23) H 桥/DAB 离散矩阵与失稳步长（27 ms / 355 μs） | 核查稳定性矩阵与步长上界算例 |
| [pdf:p7] | Sec. V-A、Fig. 17–18、Table I | Fig. 17 测试拓扑；Table I 5 模块参数表；Fig. 18(a)–(d) 稳态波形与 RE 曲线 | 核查测试参数与稳态波形细节 |
| [pdf:p8] | Sec. V-A–B、Fig. 19–20 | Fig. 19(a)–(c) 暂态直流电压与 RE；Fig. 20 两阶段闭锁重启与 RE；Sec. V-B 效率设置与 SSR/PSR 文字 | 复核暂态与闭锁重启时序及波形 |
| [pdf:p9] | Sec. V-B、Sec. VI、Table II–III、Fig. 21–22 | Table II–III 3–100 模块耗时全表；Fig. 21–22 加速比雷达图（Fig. 21(b) 标 10 kHz 与 Table II 20 kHz 存在微差） | 核对全规模耗时与加速比口径 |
| [pdf:p10] | Sec. VI 末、致谢、Ref. [1]–[26]、缩略语 | NSFC U23B6008 资助、26 篇参考文献（含 Ref. [25] GTX 1080 白皮书）与 8 项缩略语 | 追溯引文与缩略语定义 |
