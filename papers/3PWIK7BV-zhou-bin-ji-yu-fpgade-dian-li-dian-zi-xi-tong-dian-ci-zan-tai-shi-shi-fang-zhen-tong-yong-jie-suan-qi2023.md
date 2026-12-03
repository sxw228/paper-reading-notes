# 基于 FPGA 的电力电子系统电磁暂态实时仿真通用解算器

**作者**：周斌，汪光森，李卫超，王志伟，揭贵生
**出处**：电工技术学报，第 38 卷第 14 期，pp. 3862–3874
**年份**：2023
**DOI**：10.19595/j.cnki.1000-6753.tces.220918
**Zotero key**：3PWIK7BV

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对高频电力电子系统电磁暂态（EMT）实时仿真中 CPU 步长受限（5–10 μs）、FPGA 编程门槛高及现有通用解算器（如 OPAL-RT eHS 采用 DP8 单元）浮点累加关键路径长、小规模拓扑资源利用率低等问题，提出并实现一款基于 FPGA 的通用 EMT 实时仿真解算器 [pdf:p1 引言] [pdf:p3 Sec. 1.3]。

**方法机制**：
- **电路建模与方程重写**：采用基于 LC 等效开关模型与后向欧拉法的固定导纳矩阵节点法（FAMNM），令开关导通等效电感导纳与关断等效电容导纳相等（$G_L = G_C$）以维持节点导纳矩阵恒定 [pdf:p2 Sec. 1.1]。依据模型中的状态量与测量量，通过附录算法 1 将节点方程重写为状态空间矩阵-向量乘（MVM）形式，省略节点电压及无关元件中间量计算，每个开关在状态更新矩阵 $\boldsymbol{T}$ 中占两行（分别对应开关电压与电流） [pdf:p2–p3 Sec. 1.2] [pdf:p10 附录]。
- **离线/在线通用框架与 ROM 拼接**：离线 Matlab 脚本调用 `power_analyze` 提取 Simulink 网表、生成单精度浮点（IEEE-754）矩阵 $[\boldsymbol{T};\boldsymbol{P}]$，按复用次数 $N_{\text{cyc}}$ 分块（块内并行、块间串行，$N_{\text{mac}}=N_{\text{br}}=\lceil N_{\text{tr}}/N_{\text{cyc}}\rceil$）并拼接多工况数据写入 ROM 初始化文件；将 32 位元素拼接为大位宽（如 9×32=288 位）存储，9 个数可由 9 块减至 8 块 18K BRAM（节省 12.5%），单个 Xilinx Block Memory IP 核最大位宽 4608 位对应最大 $N_{\text{br}}=144$ [pdf:p3–p4 Sec. 2.1.1, Fig. 2–4]。在线部分含 $\boldsymbol{x}'$ 更新（含开关状态与历史电流更新）、FPMAC 阵列 MVM、FP2FX（转 Q(10,6) 16 位定点）及 TI DAC 输出 [pdf:p4 Sec. 2.1.2] [pdf:p6 Sec. 3.1]。
- **低延迟单周期浮点累加与 FPMAC**：针对浮点累加关键路径瓶颈，提出双向移位对齐法——累加结果 $r_{\text{fd}}$ 反馈直接进入累加器，仅对符号数乘积 $r_p$ 按指数差左移或右移对齐，使 3 级流水、2 DSP 的乘法器 IP 核取代累加器成为关键路径；代价是 $r_p$ 及后续累加/标准化位宽增加一半 [pdf:p4–p5 Sec. 2.2.1, Fig. 5] [pdf:p6–p7 Sec. 3.1]。单个 FPMAC 流水延迟 10 拍，叠加 ROM 有效 1 拍读延迟，启动延迟 $N_{\text{sp}}=11$ 拍 [pdf:p5 Sec. 2.2.2, Fig. 6–7]。

**精确边界与未报告项**：
- 400 MHz 下的 55–230 ns 最小步长（表 4）与 $4.80\ \mu\text{s}$ 规模对比（表 5，按 70% LUT 支持 175 个 FPMAC 且各项指标同时达最大值的假设推算）均为理论估算；实物硬件在环测试（两电平桥式与三电平 NPC）均在统一步长 $1\ \mu\text{s}$、开关等效导纳 1 S 条件下开展 [pdf:p7 Sec. 3.2] [pdf:p8–p9 Sec. 4.2]。
- 实物测试仅对比两电平与三电平 NPC 阻感负载开环波形，未含闭环控制器接入、电机/长输电线模型或非线性饱和元件；工况切换描述中正文同时出现电阻切至 $5\ \Omega$ 与 ROM 含 $3\ \Omega/10\ \Omega$ 两种表述，未作进一步说明 [pdf:p8–p10 Sec. 4.2, Sec. 5]。表 2 与表 3 均对应两电平拓扑但 MVM 资源数（25,672 LUTs/46 DSPs vs 21,508 LUTs/38 DSPs）存在差异，正文未说明统计口径区别（表 3 仅注明未含 FP2FX） [pdf:p6 Sec. 3.1, Table 2–3]。未报告 100 ns 级步长下的实测误差与多 FPGA 扩展机制，且作者将消除 LC 过脉冲、标幺化、在线调参与移植国产 FPGA 列为后续工作 [pdf:p10 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 开关恒定导纳与节点方程：$G_L=G_C$，$\boldsymbol{G}_n\boldsymbol{v}_n=\boldsymbol{i}_n$ [pdf:p2 Eq. (1)–(2)]；向量合并 $\boldsymbol{x}'=\{\boldsymbol{i}_{\text{h\_d}},\boldsymbol{i}_{\text{h\_s}},\boldsymbol{u}\}$，$\boldsymbol{i}_n=\boldsymbol{M}\boldsymbol{x}'$，$\boldsymbol{v}_n=\boldsymbol{G}_n^{-1}\boldsymbol{M}\boldsymbol{x}'$，$\boldsymbol{i}_b=(\boldsymbol{G}_b\boldsymbol{G}_n^{-1}\boldsymbol{M}+\boldsymbol{N})\boldsymbol{x}'$ [pdf:p2 Eq. (3)–(6)]。
- 状态空间 MVM 方程与规模：$[\boldsymbol{x}^{n+1};\boldsymbol{y}^{n+1}]=[\boldsymbol{T};\boldsymbol{P}][\boldsymbol{x}^n;\boldsymbol{u}^{n+1}]$，矩阵行数 $N_{\text{tr}}=N_d+2N_s+N_m$，列数 $N_{\text{tc}}=N_d+N_s+N_u$；$N_{\text{mac}}=N_{\text{br}}=\text{ceil}(N_{\text{tr}}/N_{\text{cyc}})$ [pdf:p3 Eq. (7)–(8)]。
- 开关历史电流与状态判据：$i_{\text{h\_s}}=si_s-\tilde{s}v_s$；二极管 $s^{n+1}=s^n(i_s^n>0)+\tilde{s}^n(v_s^n>0)$；IGBT 反并联二极管 $s^{n+1}=g^{n+1}+s^n(i_s^n\le 0)+\tilde{s}^n(v_s^n<0)$ [pdf:p4 Eq. (9)–(11)]。
- 步长与规模约束：$N_{\text{tp}}=N_{\text{sp}}+N_{\text{cyc}}N_{\text{tc}}$，$T_s=N_{\text{tp}}/f_s$，$N_{\text{cyc}}N_{\text{tc}}\le 400$（$f_s=400\ \text{MHz}, T_s\le 1\ \mu\text{s}$），$T_s=\text{ceil}((N_d+2N_s+N_m)/175)\cdot(N_d+N_s+N_u)/400$ [pdf:p5 Eq. (12)] [pdf:p7 Eq. (13)–(15)]。

**实验平台与基线**：Xilinx ISE 14.7 + VC707 评估板（Virtex-7 `xc7vx485t`）+ TI DAC3484（4 通道、16 位、1.25 GSPS）+ FMC-DAC 转接板；对比基线为 OPAL-RT OP5700（eHS，200 MHz，同芯片）及 Matlab 双精度离线 S 函数 [pdf:p6 Sec. 3.1] [pdf:p7–p8 Sec. 4.1–4.2]。算例参数：$U_{dc}=240\ \text{V}$，$r=1\ \mu\Omega$，$C_1=C_2=4\ \text{mF}$，$L_{a,b,c}=2\ \text{mH}$，$R_{a,b,c}=3\ \Omega$，调制波 50 Hz，开关频率 10 kHz，实测步长 $1\ \mu\text{s}$ [pdf:p8 Table 6]。

**核心量化结果（xc7vx485t 综合评估、最小步长、规模与实测误差）[pdf:p6 Table 3] [pdf:p7 Table 4–5] [pdf:p8–p9 Sec. 4.2]**：

| 评估项 / 测试算例 | 本文解算器 | 对比基线（eHS / 离线） | 备注与来源 |
| :--- | :--- | :--- | :--- |
| 单 FPMAC / 两电平整机（$N_{\text{mac}}=19$） | $F_{\max}=420.698\ \text{MHz}$（2.377 ns）；10,036 Regs / 21,508 LUTs / 38 DSPs / 9 BRAMs | — | 不含 FP2FX，工作频取 400 MHz [pdf:p6 Table 3] |
| 最小 $T_s$：两电平 / 三电平 NPC / 五电平 NPC/H | 55 ns / 85 ns / 130 ns | eHS：210 ns / 245 ns / 300 ns | eHS 为本文 2.136–3.818 倍 [pdf:p7 Table 4] |
| 最小 $T_s$：五电平 MMC（48 开关）/ 九电平 NPC/H（72 开关） | 230 ns / 220 ns | eHS：525 ns / 470 ns | 400 MHz 理论预估 [pdf:p7 Table 4] |
| $T_s=4.80\ \mu\text{s}$ 最大规模（$N_u / N_m / N_s / N_d$） | 166 / 128 / 258 / 56 | eHS：128 / 128 / 144 / 56 | $N_u$ +29.69%，$N_s$ +79.17% [pdf:p7 Table 5] |
| 算例一（两电平桥式，1 μs）a 相电流最大误差 | 约 1.3 A（3.47%） | eHS：1.87%（相对离线） | 工况切换约 1.2 ms 重新贴合 [pdf:p8–p9 Sec. 4.2.1] |
| 算例二（三电平 NPC，1 μs）a 相电流最大误差 | 约 1.4 A（3.08%） | eHS：1.12%（相对离线） | 离线相电压过脉冲峰值 181.2 V（两电平 159.5 V） [pdf:p9 Sec. 4.2.2] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 关键内容与何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 摘要, Sec. 0] | 题名、中摘要、引言 | 论文元数据、400 MHz/100 ns 级声称及与 OPAL-RT eHS 文献对比；核对背景定位时回查。 |
| [pdf:p2 Sec. 1.1–1.2, Eq. (1)–(6)] | Sec. 1.1–1.2, Eq. (1)–(6) | FAMNM 恒定导纳条件、后向欧拉选取理由及节点方程重写推导；核对数学推导时回查。 |
| [pdf:p3 Sec. 1.3–2.1.1, Fig. 1–2, Eq. (7)–(8)] | Fig. 1–2, Eq. (7)–(8) | DP 与 MAC 结构对比、离线/在线通用框架及矩阵分块公式；核对总体架构与分块策略时回查。 |
| [pdf:p4 Sec. 2.1.1–2.2.1, Fig. 3–4, Eq. (9)–(11)] | Fig. 3–4, Eq. (9)–(11) | ROM 多工况组织与大位宽拼接省 12.5% BRAM、开关状态与历史电流判据；核对存储优化与开关逻辑时回查。 |
| [pdf:p5 Sec. 2.2.1–2.2.2, Fig. 5–6, Eq. (12)] | Fig. 5–6, Eq. (12) | 双向移位对齐 FPMAC 内部流水线（10 拍）与 ROM 读时序；核对单周期浮点累加微架构时回查。 |
| [pdf:p6 Sec. 2.2.2–3.1, Fig. 7–8, Table 1–3] | Fig. 7–8, Table 1–3 | `Acc_clr` 时序、两电平电路拓扑、仿真参数与资源/主频评估表；核对资源口径与关键路径时回查。 |
| [pdf:p7 Sec. 3.2–4.1, Table 4–5, Eq. (13)–(15)] | Table 4–5, Eq. (13)–(15) | 多电平拓扑最小 $T_s$ 与 $4.80\ \mu\text{s}$ 规模对比公式及表格；核对与 eHS 理论性能对比时回查。 |
| [pdf:p8 Sec. 4.1–4.2.1, Fig. 9–10, Table 6] | Fig. 9–10, Table 6 | VC707+DAC3484 实物平台、电气参数与两电平 a 相电压过脉冲波形对比；核对实验配置与电压过脉冲时回查。 |
| [pdf:p9 Sec. 4.2.1–4.2.2, Fig. 11–14(a)] | Fig. 11–14(a) | 两电平电流误差（3.47%）、工况切换波形（1.2 ms 恢复）及 NPC 电压/电流波形；核对实测精度时回查。 |
| [pdf:p10 Sec. 4.2.2–5, Fig. 14(b), 附录] | Fig. 14(b), Sec. 5, 算法 1 | NPC 电流细节、结论与未来工作、状态矩阵 $\boldsymbol{T}$ 组织伪代码算法 1；核对算法实现细节时回查。 |
| [pdf:p11 参考文献 8–24] | 参考文献 [8]–[24] | OPAL-RT eHS 系列 [9]–[11] 及 LC 开关过脉冲抑制文献 [21]–[23]；溯源相关工作时回查。 |
| [pdf:p12 参考文献 25–39, 作者简介] | 参考文献 [25]–[39]、作者简介 | 浮点累加文献 [32]–[37] 与 eHS 手册 [39]、作者简介与英文题名；溯源浮点架构与引用手册时回查。 |
| [pdf:p13 英文摘要] | 英文长摘要与关键词 | 英文版技术总结与误差数据复述（3.47% / 3.08%）；核对英文术语表述时回查。 |
