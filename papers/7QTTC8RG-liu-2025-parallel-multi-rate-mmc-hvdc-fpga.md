# Parallel multi-rate simulation scheme for modular multilevel converter-based high-voltage direct current with accurate simulation of high-frequency characteristics and field programmable gate array-based implementation

**作者**：Chongru Liu, Yanqi Hou, Haoyun Dong, Yipeng Lv, Xinyan Wang, Chenbo Su
**出处**：High Voltage, Vol. 10, No. 1, pp. 17–31
**年份**：2025
**DOI**：10.1049/hve2.12418
**Zotero key**：7QTTC8RG

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 研究问题
本文针对四端真双极半桥 MMC-HVDC 实时电磁暂态仿真，解决多速率并行解耦导致的换流器高频阻抗与高频谐振失真问题 [pdf:p1 Abstract] [pdf:p2–p3 Sec. 1]。作者指出：ADPSS 换流变等效传输线在大步长下并联电容偏大；RTDS 接口变压器引入延时且一次侧需接阻尼支路，干扰高频谐振分析；RTLAB 阀间交互每大步长仅一次；传统均值多速率交互引入高频相角滞后 [pdf:p2 Sec. 1] [pdf:p4 Sec. 2.1] [pdf:p6 Sec. 2.3]。

### 方法机制
1. **三级分网解耦** [pdf:p3–p5 Sec. 2.1–2.2, Fig. 1–3]：① 换流站间利用直流输电线行波解耦（背靠背工况用平波电抗或小电抗加电容等效）；② 交直流间在换流变压器处采用混合分析与高斯消元无误差解耦，以二次侧三相电流 $I_T$（真双极含正负极）为联络变量，消元求联络层后并行求解交流大步长与直流小步长子网；③ 换流器内部以桥臂电抗器加小对地电容（小步长下 < nF 级）构造等效传输线，隔离时变桥臂使接入换流变直流侧的子网具固定导纳。
2. **双通道数据同步** [pdf:p4 Sec. 2.1] [pdf:p6 Sec. 2.3–2.4, Fig. 4–5]：④ 联络层按小步长 $\Delta t$ 运行，异步时刻对交流节点注入电流线性插值，同步时刻交互同步值而非区间均值以消除高频相位滞后；⑤ 控制系统与一次系统按控制周期 $T_c$ 同步采样，触发脉冲经人工链路延时 $T_d$ 后送入一次系统。
3. **FPGA 阵列架构** [pdf:p6–p8 Sec. 3.1–3.3, Fig. 6–8]：单端真双极一次系统与控制器集成于同一块 Xilinx VC707（100 MHz，内部无通信延时；板间经 2 Gbps Aurora 互联）。阀计算按单臂 $N \le 256$ SM 设 4 条并行流水线（每条 64 SM），采用 64 位定点（32 位整数 + 32 位小数）与端口浮/定点 IP 转换；电路计算拆为 6 个子模块，基于浮点 IP 与收发计数器实现四则运算并行逻辑复用；控制器定点并行实现，采用双调排序网络分时复用 6 桥臂（相邻臂数据流间隔 $\ge 4$ 时钟）。四端平台由 4 块仿真 VC707 + 1 块同步/以太网转发 VC707 构成。

### 边界条件、验证范围与未报告项
- **误差边界**：(a) 隐式梯形积分等效短路传输线在 $f = 3000\text{ Hz}$、$\Delta T = 50\ \mu\text{s}$ 时引入约 8% 高频幅值误差 [pdf:p9 Sec. 4.1]；(b) 大步长交流网纯阻性时小步长高频特性无附加误差，含电感/电容/受控元件时异步步解无法反馈至大步长动态元件等值源，导致端口高频阻抗随交流电感增大而偏差加剧，作者称该误差难以量化、留待后续研究 [pdf:p9–p10 Sec. 4.2] [pdf:p13 Sec. 5.4.2] [pdf:p14 Sec. 6]。
- **验证范围**：四端真双极半桥 MMC-HVDC（244 SM/臂，$\pm 500\text{ kV}$），含启动动态、半额定稳态、500–5000 Hz 扫频及 $N-1$ 故障 2550 Hz 谐振 [pdf:p10–p13 Sec. 5]。
- **未报告项**：浮点具体位宽（单/双精度）、直流故障与闭锁工况精度、FPGA 实测最高频率（仅声称可达 200 MHz）、RTDS 相对 PSCAD 的量化 RMSE 数值、以及 FPGA 仿真器实测所用的 $\Delta T/\Delta t$ 显式步长值 [pdf:p10–p12 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **换流变混合方程与高斯消元解耦**（YNd11，变比 $n$，二次侧漏感 $L_T$） [pdf:p5 Eq. (1)–(5)]：
  $$\begin{bmatrix} Y_{11} & 0 & M_{13} \\ 0 & Y_{22} & M_{23} \\ M_{31} & M_{32} & \frac{2L_T}{\Delta t}E \end{bmatrix}\begin{bmatrix} V_{ac} \\ V_{dc} \\ I_T \end{bmatrix} = \begin{bmatrix} I_{ac} \\ I_{dc} \\ -V_{LH} \end{bmatrix}$$
  $$v_{LHA}(t) = -i_{2A}(t-\Delta t)\frac{4L_T}{\Delta t} - v_{LHA}(t-\Delta t)$$
  $$\left(\frac{2L_T}{\Delta t}E - M_{31}Y_{11}^{-1}M_{13} - M_{32}Y_{22}^{-1}M_{23}\right)I_T = -V_{LH} - M_{31}Y_{11}^{-1}I_{ac} - M_{32}Y_{22}^{-1}I_{dc}$$
  求得 $I_T$ 后并行求解 $Y_{11}V_{ac} = I_{ac} - M_{13}I_T$ 与 $Y_{22}V_{dc} = I_{dc} - M_{23}I_T$。
- **高频正序阻抗与梯形积分步长修正**（$L = L_T + L_{\text{arm}}/2$） [pdf:p8–p9 Eq. (6)–(10)]：
  $$Z_{\text{MMC}}(s) = \frac{sL\frac{\tan(\omega\Delta T/2)}{\omega\Delta T/2} + G_{\text{delay}}(s)G_{\text{PI}}(s)}{1 - G_{\text{delay}}(s)},\quad G_{\text{delay}}(s) = e^{-s(\frac{\pi}{6\omega}+T_d)}$$

### 实验配置与核心量化结果
测试系统：MMC1/2/4 定 $P/Q$、MMC3 定 $V_{dc}/Q$，每臂 244 SM、$\pm 500\text{ kV}$；MMC1/2 为 3000 MW（1700 MVA、$L_{\text{arm}}=0.05\text{ H}$、$C_{\text{SM}}=0.015\text{ F}$），MMC3/4 为 1500 MW（850 MVA、0.1 H、0.008 F），直流线 49.6–208.4 km [pdf:p10 Sec. 5] [pdf:p11 Table 2]。基线：PSCAD/EMTDC V5.0.0（$2\ \mu\text{s}$，3.10 GHz 20 核 CPU、128 GB RAM）；RTDS（RSCAD 5.012，4×NovaCor + VC707 MMC Support Unit V2，$50\ \mu\text{s}/2\ \mu\text{s}$，阻尼支路 $31117.647\ \Omega$ 与 $244.397\ \Omega$/$102.292\text{ nF}$） [pdf:p10 Sec. 5.1] [pdf:p11 Table 3]。

| 指标 | 所研 FPGA 平台（VC707, 100 MHz） | 基线（PSCAD / RTDS） | 源页 |
| :--- | :--- | :--- | :--- |
| 单端硬件规模 | 1 块 VC707 完成单端真双极主系统+控制（$\le 256$ SM/臂） | RTDS 需 3 块 VC707 单元仅完成 MMC4 正极阀计算+均压 | [pdf:p8 Sec. 3.3] [pdf:p10 Sec. 5.1] |
| 单片资源总占用 | LUT 50.61%、Register 22.90%、BRAM 22.35%、DSP 84.37% | 未报告 RTDS 单片占比 | [pdf:p9 Table 1] |
| 计算耗时与步长 | 主系统 1.69 μs（阀 0.80 μs + 最大子系统 0.89 μs）；控制周期 < 10 μs（均压 8.21 μs + 其余 1.44 μs）；200 MHz 理论最小步长 < 1.4 μs | RTDS 最小步长 1.4 μs；1 s 仿真运行时间：PSCAD 1630 s，FPGA/RTDS 均 1 s | [pdf:p8 Sec. 3.3] [pdf:p9 Table 1] [pdf:p10 Sec. 5.1] |
| 启动/稳态 RMSE | 相对 PSCAD 的 MMC4 正极桥臂电流 RMSE：启动 0.0269 kA，半额定稳态 0.012 kA | 作者称误差小于 RTDS（未给 RTDS 数值） | [pdf:p11–p12 Sec. 5.2–5.3, Fig. 12–13] |
| 高频扫频与谐振 | $T_d=300\ \mu\text{s}$ 扫频（500–5000 Hz）吻合 Eq. (10)；$t=4.5\text{ s}$ 交流 $N-1$ 故障复现 2550 Hz 谐振，与 PSCAD 一致 | RTDS 扫频及故障谐振频率/幅值均明显偏离理论与 PSCAD | [pdf:p12–p13 Sec. 5.4–5.5, Fig. 14–17] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与核心图表/公式 | 何时回查 |
| :---: | :--- | :--- |
| [pdf:p1 Title/Abstract] | 题名、作者、基金（2022YFB2402700）、Abstract、Sec. 1 开头 | 核对元数据、卷期（High Voltage 2025;10:17–31）与摘要 |
| [pdf:p2 Sec. 1] | Sec. 1 网络分网综述与 ADPSS/RTDS/RTLAB 局限分析 | 核对商用平台解耦与均值交互缺陷的原文论述 |
| [pdf:p3 Fig. 1–2] | Sec. 2.1 总体方案；Fig. 1（四端真双极拓扑）、Fig. 2（①–⑤方案框图） | 核对四端拓扑与五处解耦/数据通道图示 |
| [pdf:p4 Sec. 2.1] | Sec. 2.1 续：解耦精度、同步值交互与控制延时同步原理 | 核对臂电抗附加电容量级与通道 ④⑤ 机理 |
| [pdf:p5 Eq. (1)–(5)] | Sec. 2.2 换流变解耦；Fig. 3（YNd11）、Eq. (1)–(5) | 复现关联矩阵 $M_{13}/M_{31}/M_{23}/M_{32}$ 与高斯消元公式 |
| [pdf:p6 Fig. 4–5] | Sec. 2.3–2.4 同步时序（Fig. 4–5）；Sec. 3 硬件与 Sec. 3.1 开头 | 核对多速率插值与控制周期 $T_c/T_d$ 时序图 |
| [pdf:p7 Fig. 6] | Sec. 3.1 FPGA 一次求解器（4 流水线 64 位定点 + 6 单元浮点复用）、Fig. 6 | 核对主系统硬件框图与 2 Gbps Aurora 接口 |
| [pdf:p8 Fig. 7–8] | Sec. 3.2 控制器（Fig. 7 双调排序）；Sec. 3.3 平台（Fig. 8）；Sec. 4 Eq. (6)–(7) | 核对 5×VC707 阵列架构与 YNd11 $\pi/6$ 延时修正 |
| [pdf:p9 Table 1] | Sec. 4.1 步长误差 Eq. (8)–(10)；Table 1（12 模块资源/时钟表）；Sec. 4.2 Fig. 9 | 查取各模块 LUT/Reg/BRAM/DSP 占比与精确时钟数 |
| [pdf:p10 Fig. 10] | Sec. 4.2 感性网络推导、Fig. 10；Sec. 5.1 时空性能对比、Sec. 5.2 开头 | 核对 $v_1(\Delta T)=5v_s(\Delta T)/9$ 推导与基线软硬件配置 |
| [pdf:p11 Table 2–3] | Sec. 5.2 RMSE；Table 2（四端全参数）、Table 3（阻尼支路）、Fig. 11（RTDS） | 查取四端 MMC/直流线参数（含 $\pm 500\text{ kV}$）与 RTDS 单元占用 |
| [pdf:p12 Fig. 12–14] | Sec. 5.3 稳态、Sec. 5.4.1 步长扫频；Fig. 12–14 | 比对启动/稳态波形与 500–5000 Hz 阻抗幅相扫频曲线 |
| [pdf:p13 Fig. 15–17] | Sec. 5.4.2 Fig. 15；Sec. 5.5 Fig. 16–17、Table 4（串补交流网）；Sec. 6 开头 | 核对 $L=0/0.01\text{ H}$ 扫频偏差与 2550 Hz 故障谐波频谱 |
| [pdf:p14 Sec. 6] | Sec. 6 结论、致谢、利益冲突、数据可用性、ORCID、参考文献 [1]–[31] | 核对 3 条结论与主要参考文献 |
| [pdf:p15 Refs] | 参考文献 [32]–[35] 与官方引用格式 | 核对高频阻抗基准文献 [34] 与引文格式 |
