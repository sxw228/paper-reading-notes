# Detailed Nonlinear Modeling and High-Fidelity Parallel Simulation of MMC With Embedded Energy Storage for Wind Farm Grid Integration

**作者**：Bingrong Shang, Ning Lin, Venkata Dinavahi
**出处**：IEEE Open Access Journal of Power and Energy, vol. 11, pp. 196–206
**年份**：2024
**DOI**：10.1109/oajpe.2024.3392246
**Zotero key**：BCAW29EC

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：风电出力随机性威胁电网稳定，将嵌入式超级电容储能集成至模块化多电平换流器子模块（MMC-EES）可平抑波动，但高电平 MMC-EES 的全详细非线性 EMT 仿真面临时变大导纳矩阵、双向 DC-DC 高开关频率（5 kHz）要求小步长（2 $\mu$s）、IGBT/二极管非线性牛顿—拉夫逊迭代以及常规 HBSM 与储能子模块 SM-ES 混合带来的异构性挑战，串行 CPU 极易耗时过长 [pdf:p1–p2 Sec. I]；[pdf:p6 Sec. IV]；[pdf:p10 Appendix]。

**方法机制**：
- **MMC-EES 拓扑、储能单体建模与恒功率控制**：每个 SM-ES 在常规半桥子模块（HBSM，开关 $S_1, S_2$ 与电容 $C_{sm}$）两侧并联双向 Buck/Boost DC-DC（高频开关 $S_3, S_4$、电感 $L_{sm}$）及 $N_{sc}$ 节串联超级电容阵列；为保证连续导通模式（CCM）推导出临界电感 $L_{crit}$ [pdf:p2–p4 Sec. II-A, Fig. 1–Fig. 2]。四端直流电网（2 座风场 + IEEE 39 节点交流网）中，风场侧常规 MMC 构网稳压，网侧 MMC-EES 定直流电压并通过子模块内部双环（电容均压/平均控制 + 储能功率均分控制）补偿风电功率缺额或盈余 [pdf:p4–p5 Sec. II-B, Fig. 3–Fig. 4]。
- **V-I 解耦分区与恒定导纳主电路**：利用桥臂电流频率远低于 EMT 仿真频率的特性，引入单步延迟将非线性子模块从 MMC 主电路拆分 [pdf:p5–p6 Sec. III, Fig. 5]。每个 SM-ES 独立构成 5 节点（虚拟地消元后为 4×4 导纳矩阵 $G_{SM}$）非线性子网，电感与电容用传输线模型（TLM）离散，开关（IGBT+反并联二极管）离散为受控电导与伴随电流源并通过牛顿—拉夫逊迭代求解，收敛后才更新历史项 [pdf:p5 Sec. III-A]。拆分后 MMC 主电路各桥臂仅含受控电压源与 TLM 电感，形成恒定导纳矩阵（单站最小 5 维）[pdf:p6 Sec. III-B]。
- **异构融合的 GPU SIMT 核函数设计**：在 NVIDIA Tesla V100（5120 CUDA 核、16 GB HBM2）上用 CUDA C++ 实现多核并行，所有核间交换量驻留全局内存 [pdf:p6–p7 Sec. IV, Fig. 6–Fig. 7]。核函数包括超级电容单体计算 `SC`、阵列等效聚合 `SCsum`、融合 HBSM（2×2）与 SM-ES（4×4）的统一子模块核 `SM`（按线程 ID 偏置访问 SC 内存并分派设备函数）、统一换流站主电路核 `MMC`、内环相移控制 `PSC` 与外环控制 `PQ_Ctrl` [pdf:p7 Sec. IV, Fig. 7]。

**验证边界与未报告项**：
- 精度验证基于 51 电平四端直流系统（2 s 仿真，2 $\mu$s 步长）与 PSCAD 离线结果对比，覆盖风电降出力放电、放电转充电模式切换以及风场突然脱网时 IEEE 39 节点系统频率/电压支撑（对比有无 ESS）[pdf:p7–p10 Sec. V, Fig. 8–Fig. 13]。
- 速度评估覆盖 5 至 401 电平、$N_{sc}=2$ 与 $20$ 的四端直流系统（单核 CPU、OpenMP 多核 CPU 与 V100 GPU）；文中指出该实现为离线加速（5 电平 2 s 仿真 GPU 耗时 45.12 s，401 电平耗时 143.3–196.82 s），未达到实时 [pdf:p10 Sec. V, Table 1]。
- **未报告项**：未报告单步牛顿迭代次数分布与收敛容限、OpenMP 实际使用的线程数、浮点精度（单/双精度）、CUDA 块尺寸 $(x,y)$ 具体配置、IEEE 39 节点交流电网在 GPU/CPU 上的求解划分及耗时占比，以及 5 电平与 51–401 电平对比中 PSCAD 在 51 电平以上因耗时过长未给全表对比 [pdf:p6–p10 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 储能总能量与惯量：$W=\frac{1}{2}C_{ES}V_{ES}^2\times 6N$，$H=(C_{ES}V_{ES}^2\times 6N)/(2P_r)$ [pdf:p3 Eq. (1)–(2)]。
- 超级电容 Gouy–Chapman–Stern 端电压与荷电状态：$V_{ES}=\sum_{i=1}^{N_{sc}} V_{sci}$，$V_{sc}=\frac{r}{\varepsilon}+\frac{2RT}{F}\sinh^{-1}\!\left(\frac{Q_T}{\sqrt{8RT\varepsilon c}}\right)-R_{sc}i_{sc}$，$Q_T=\int_0^t i_{sc}dt$，$\mathrm{SoC}=(\mathrm{SoC}_{init}-Q_T/Q)\times 100\%$ [pdf:p3 Eq. (3)–(6)]。
- CCM 临界电感：$L_{crit}=\frac{V_{ES}^2(V_{Csm}-V_{ES})}{2P_{sm}f_{ES}V_{Csm}}$；风场出力 $P_{wf}=\frac{1}{2}Av^3C_p\rho\eta\cdot N_{wf}$；子模块储能功率参考 $P_{sm}^*=(P^*-V_{dc}I_{dc})/(6N)$ [pdf:p3–p5 Eq. (7)–(13)]。
- SM-ES 求解与 TLM：$v_{SM}=G_{SM}^{-1}J_{SM}$（4×4 导纳阵与伴随电流向量），TLM 特征阻抗 $Z_C=dt/(2C)$、$Z_L=2L/dt$，电容阵列等效电导 $G_{es}=1/\sum_{i=1}^{N_{sc}} R_{sc}$ [pdf:p5 Eq. (14)–(19)]；桥臂等效导纳 $G_{eq}=1/(Z_{Lu/d}+R_{arm})$ [pdf:p6 Eq. (20)–(22)]。
- GPU 线程配置：$N_{SC}^T=(N_{stn}/2)\times 6N\times N_{sc}$，$N_{SCsum}^T=N_{SM}^T=(N_{stn}/2)\times 6N$（$N_{stn}=4$），$N_{PSC}^T=3N_{stn}$，$N_{MMC}^T=N_{PQ\_Ctrl}^T=N_{stn}$ [pdf:p7 Eq. (23)–(24), Sec. IV]。
- 相对误差定义：$\mathrm{Error}=|P_{wf1}^{\mathrm{PSCAD}}-P_{wf1}^{\mathrm{GPU}}|/P_{wf1}^{\mathrm{PSCAD}}\times 100\%$ [pdf:p8 Eq. (25)]。

**实验平台与参数配置**：
- 硬件与步长：NVIDIA Tesla V100（5120 CUDA 核，16 GB HBM2）对比 20 核 Intel Xeon E5-2698 v4 CPU（单核与 OpenMP 多核），仿真步长 2 $\mu$s [pdf:p6–p7 Sec. IV–V]。
- 电路参数：$N_{sc}=2\text{–}20$，$R_{sc}=2.1\text{ m}\Omega$，$C_{sm}=10\text{ mF}$，$L_{sm}=0.03\text{ H}$，$V_{dcref}=200\text{ kV}$，$f_{sm}=1\text{ kHz}$，$f_{ES}=5\text{ kHz}$；51–401 电平 MMC 桥臂电感 $L_{u,d}=50\text{ mH}$，$L_{dc}=200\text{ mH}$；直流线路长 20 km，$r_0=0.05\ \Omega/\text{km}$，$l_0=0.25\text{ mH/km}$，$C_0=0.75\ \mu\text{H/km}$（原文印刷单位）[pdf:p10 Appendix]。

**核心量化结果（原文精确值）**：

1. **51 电平放电工况相对 PSCAD 误差** [pdf:p8 Sec. V, Fig. 10]：风场功率 $P_{wf1}$ 误差 $\le 0.014\%$；直流电压 $V_{dc1}$ 误差 $\le 0.004\%$；电感电流 $I_L$ 误差由初始 1.6% 降至 $t=1.0\text{ s}$ 时 0.4%；子模块电容电压 $V_{Csm}$ 整体误差约 6%（作者归因于近似一致波形的时间轴偏移）。PSCAD 跑 5 电平（每 SM 仅 1 节超级电容）2 s 仿真需 890 s，而 GPU 约 40 s [pdf:p9–p10 Sec. V]。

2. **四端直流系统 2 s 仿真耗时与加速比（$SP_1=t_{CPU1}/t_{CPU2}$，$SP_2=t_{CPU1}/t_{GPU}$）** [pdf:p10 Table 1]：

| MMC 电平 | $N_{sc}=2$: $t_{CPU1}$ / $t_{CPU2}$ / $t_{GPU}$ [s] | $N_{sc}=2$: $SP_1$ / $SP_2$ | $N_{sc}=20$: $t_{CPU1}$ / $t_{CPU2}$ / $t_{GPU}$ [s] | $N_{sc}=20$: $SP_1$ / $SP_2$ |
|---|---|---|---|---|
| 5 | 17.48 / 12.72 / 45.12 | 1.4 / 0.4 | 43.84 / 33.79 / 49.03 | 1.3 / 0.9 |
| 51 | 202.38 / 424.05 / 58.54 | 0.5 / 3.5 | 575.38 / 449.68 / 63.39 | 1.3 / 9.1 |
| 101 | 394.52 / 468.64 / 67.98 | 0.8 / 5.8 | 1126.73 / 517.63 / 75.83 | 2.2 / 14.9 |
| 201 | 743.16 / 567.49 / 89.23 | 1.3 / 8.3 | 2221.2 / 676.23 / 111.95 | 3.3 / 19.8 |
| 401 | 1522.66 / 705.96 / 143.3 | 2.2 / 10.6 | 4486.68 / 1052.73 / 196.82 | 4.3 / 22.8 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位 | 核心内容 | 何时回查 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Abbreviations, Sec. I | 题名、作者、DOI、缩写表及风电波动与 MMC-EES 动机 | 核对元数据与缩写定义 |
| [pdf:p2] | Sec. I, Sec. II-A | 详细模型与平均模型对比、FPGA/GPU 文献评述、MMC 拓扑引入 | 查证异构并行动机与研究定位 |
| [pdf:p3] | Fig. 1–2, Eq. (1)–(8), Sec. II-A | 三相 MMC 拓扑、SM-ES 与超级电容等效电路、GCS 电压与纹波公式 | 核对 SM-ES 电路与超级电容公式 |
| [pdf:p4] | Fig. 3–4, Eq. (9)–(11), Sec. II-B | 含 IEEE 39 节点四端直流拓扑、外环与子模块双环控制框图 | 核对系统接线与控制结构 |
| [pdf:p5] | Eq. (12)–(19), Sec. II-B–III-A | 功率均分式、V-I 解耦说明、SM-ES 4×4 导纳阵与 TLM/开关离散 | 核对 4×4 矩阵元素与离散式 |
| [pdf:p6] | Fig. 5–6, Eq. (20)–(22), Sec. III-B–IV | MMC 分区等效电路、桥臂恒定导纳式、V100 配置与 GPU 流程图 | 核对分区图与 CUDA 执行流程 |
| [pdf:p7] | Fig. 7, Eq. (23)–(24), Sec. IV–V | 四端系统 GPU 多核架构与内存偏置图、线程数公式、放电工况引言 | 核对异构子模块融合核设计 |
| [pdf:p8] | Fig. 8–10, Eq. (25), Sec. V | 放电模式 PSCAD/GPU 波形（功率、直流电压、PCC、SM/SC 状态）及误差图 | 核对放电波形与四项误差上限 |
| [pdf:p9] | Fig. 11–12, Sec. V | 放电转充电模式切换波形、IEEE 39 节点脱网工况文字与 PSCAD 890 s 对比 | 核对充放电切换动态表现 |
| [pdf:p10] | Table 1, Fig. 13, Sec. V–VI, Appendix | 速度对比主表 Table 1、IEEE 39 节点有无 ESS 对比图、结论与参数附录 | 查证全部加速比数据与参数表 |
| [pdf:p11] | Ref. [1]–[30], Biographies | 参考文献与三位作者简介 | 追踪引文 [16][18]–[25][27][29] |
