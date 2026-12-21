# Comprehensive Modeling of Large Photovoltaic Systems for Heterogeneous Parallel Transient Simulation of Integrated AC/DC Grid

**作者**：Ning Lin, Shiqi Cao, Venkata Dinavahi
**出处**：IEEE Transactions on Energy Conversion, Vol. 35, No. 2, pp. 917–927
**年份**：2020
**DOI**：10.1109/tec.2020.2966729
**Zotero key**：6VBBGPVG

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
大型光伏（PV）电站经多端柔性直流（MTDC/MMC）接入交流电网时，光伏阵列的非线性超越 $i$–$v$ 特性在局部遮阴、非均匀辐照和温度分布下难以用集总模型准确表征；但将数百万至千万级光伏组件逐一建模并进行电磁暂态（EMT）Newton-Raphson 求解会带来极高的 CPU 计算开销 [pdf:p1 Sec. I]。同时，交直流混联电网包含大量并行度低、异构性强的交流系统元件，单纯依赖时钟频率较低的 GPU 处理整网效率受限 [pdf:p1–p2 Sec. I]。本文提出可扩展 PV 阵列混合建模方法与多速率异构 CPU-GPU 电磁暂态–机电暂态（EMT-dynamic）联合仿真框架 [pdf:p2 Sec. I]。

### 1.2 核心方法与架构机制
1. **可扩展 PV 阵列混合 EMT 模型**：单个 PV 单元基于单二极管等效电路，通过偏导线性化离散非线性二极管并化简为两节点诺顿等效电路 [pdf:p2 Fig. 1, Eq. (1)–(6)]。对 $N_p \times N_s$ 阵列，将其中 $N_{p1}$ 条支路（共 $N_{p1}\times N_s$ 块组件）逐块离散建模并串并联聚合，其余 $N_{p2}=N_p-N_{p1}$ 条支路采用集总模型，二者诺顿参数直接叠加得到阵列等效电导与电流源 [pdf:p2–p3 Fig. 2, Eq. (9)–(12)]。通过程序变量 $N_{p1}$ 在计算效率与个体细节之间折中 [pdf:p3 Sec. II-B]。
2. **交直流系统分层解耦与接口**：系统由 IEEE 39 节点交流电网（10 台 9 阶同步机，二阶梯形法离散 DAE 做机电暂态仿真）、6 端 MMC-MTDC 系统（MMC1–MMC4 为整流站、MMC5–MMC6 为逆变站接 Bus 20 与 Bus 39，子模块以等效电压源从桥臂解耦）以及 4 座各 500 MW 光伏电站组成 [pdf:p3–p4 Fig. 3–4, Sec. III-A–C]。AC/DC 联合仿真采用功率–电压（$S$–$V$）接口：EMT 侧逆变站功率折算为导纳 $Y_{DC}$ 注入交流潮流，交流动态求解返回的节点电压相量 $V_{bus}\angle\theta$ 送回 EMT 侧 [pdf:p5 Fig. 5, Eq. (25)]。MTDC 与数百台 PV 逆变器之间插入耦合电压–电流（$V$–$I$）源，将各 PV 逆变器解耦为独立子电路，电流汇总后注入 MMC 交流侧 [pdf:p5 Fig. 5, Sec. III-D]。
3. **异构 CPU-GPU 多速率并行实现**：高规则性的 PV 阵列与详细 MMC（含相移控制 PSC 的均压与平衡控制）分配至 GPU（CUDA C SIMT 模式），低并行度的 IEEE 39 节点交流网串行运行于单核 CPU [pdf:p5–p6 Sec. IV-A, Fig. 6]。离散与集总 PV 共用同一 CUDA kernel；PV 流程分 6 个 kernel，最大线程数为 $N_{PV}\times(N_{p1}\cdot N_s+1)$，数据存放于 GPU 全局内存 [pdf:p5–p6 Sec. IV-A]。主机与设备通过 `cudaMemcpy` 交互，采用多速率步长：CPU 动态仿真步长 10 ms，为 GPU EMT 步长的 200 倍（对应 $50\ \mu\text{s}$），每 200 个 EMT 步执行一次跨处理器数据交换 [pdf:p6 Sec. IV-B, Fig. 7]。

### 1.3 验证边界与未报告项
- **已验证范围**：离线仿真而非实时硬件在环（10 s 仿真在 Tesla V100 上耗时 31.4 s–1279 s）[pdf:p9 Table II]。PV 单元（$1\times 1$）与 $2\times 25$ 阵列特性对比 MATLAB/Simulink 离线模型，含温度/辐照非均匀及 $-10\,^\circ\text{C}$、$-20\,^\circ\text{C}$、$20\ \text{W/m}^2$ 极端工况 [pdf:p7–p8 Fig. 8–10]。整网交直流交互对比 DSATools/TSAT，含辐照骤降、日落功率缓降（0.2 MW/s）及 Bus 21 持续 150 ms 三相故障 [pdf:p8–p9 Fig. 11–13]。
- **作者声明与估计项**：表 II 中纯 CPU 10 s 耗时系基于更短仿真时长推算 [pdf:p9 Sec. V-B]；作者称系统级硬件实验不可行，采用商业软件间接验证 [pdf:p7 Sec. V]。
- **未报告项**：未明确给出 MMC 单个桥臂子模块数量 $N$ 与详细直流故障暂态波形，未报告 CUDA 线程块配置（block/grid 尺寸）、全局内存占用量及 `cudaMemcpy` 通信耗时占比，未报告 EMT 侧详细数值精度（单/双精度）及 Newton-Raphson 收敛判据。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **PV 单元单二极管与诺顿等效** [pdf:p2 Eq. (1)–(6)]：光生电流 $I_{ph} = (S_{irr}/S^*_{irr})I^*_{ph}[1+\alpha_T(T_K-T^*_K)]$；二极管指数特性 $i_D(t)=I_s(e^{v_D(t)/V_T}-1)$，线性化等效电导 $G_D=\frac{I_s}{V_T}e^{v_D(t)/V_T}$（注：原文 Eq. (3) 左侧记为 $\partial v_D(t)/\partial i_D(t)$）、等效电流 $I_{Deq}=i_D(t)-G_D v_D(t)$；两节点诺顿等效 $J_{PVeq}=(I_{ph}-I_{Deq})/(G_D R_s+R_s R_p^{-1}+1)$、$G_{PV}=(G_D+R_p^{-1})/(G_D R_s+R_s R_p^{-1}+1)$。
- **可扩展 PV 阵列聚合** [pdf:p3 Eq. (11)–(12)]：$G_{PVary}=G_{PVary}^{N_{p2}}+\sum_{1}^{N_{p1}}\left(\sum_{1}^{N_s} G_{PV}^{-1}(i)\right)^{-1}$，$J_{PVary}=J_{PVary}^{N_{p2}}+\sum_{1}^{N_{p1}}\left[\sum_{1}^{N_s}(J_{PV}(i)G_{PV}^{-1}(i))\cdot\left(\sum_{1}^{N_s} G_{PV}^{-1}(i)\right)^{-1}\right]$。
- **MMC 桥臂与子模块解耦** [pdf:p4 Eq. (19)–(20)]：$v_{SM,k}(t)=i_{SM,k}(t)r_{on}+V_{g,k}(t)\int_{t_1}^{t_2}\frac{i_{SM,k}(t)}{C_{SM,k}}dt$，$v_{arm}(t)=\sum_{k=1}^N v_{SM,k}(t)+i_{arm}(t)Z_{Lu,d}+2v_{Lu,d}^i(t)$（桥臂电感采用传输线模型 TLM）。
- **PV 逆变器直流侧与二极管节点更新** [pdf:p4–p5 Eq. (21)–(24)]：$V_{PV,DC}=(G_C+G_{PVary})^{-1}(I_{PV,DC}+J_{PVary}+2v_C^i(t))$；$v_D(t)=-I_{PV,b}(G_D+R_p^{-1})^{-1}+V_{PV,b}$。
- **AC/DC 联合仿真接口** [pdf:p5 Eq. (25)]：$Y_{DC}=(P_{DC}+jQ_{DC})/V_{Bus}^2$。

### 2.2 实验硬件、系统参数与基线配置
- **主测试平台**：64 位操作系统，80 核 Intel Xeon CPU E5-2698 v4，192 GB 内存，NVIDIA Tesla V100 GPU；辅助对比平台为 12 核 Intel Xeon CPU E5-2620，16 GB 内存，NVIDIA GTX 1080 GPU [pdf:p7 Sec. V]、[pdf:p8 Sec. V-A]。
- **对比基线**：精度基线为 MATLAB/Simulink（PV 模型）与 DSATools/TSAT（AC/DC 动态）；速度基线为同平台单核 CPU 与 80 核 OpenMP 多核 CPU（MC-CPU）[pdf:p7–p9 Sec. V]。
- **PV 系统参数**：4 座电站共 2000 MW，单台 1 MW 逆变器配 $200\times 25$ 块 1STH-215-P 组件；附录参数 $S^*_{irr}=1000\ \text{W/m}^2$，$\alpha_T=0.1017\%/^\circ\text{C}$，$T^*_K=273.15\ \text{K}$，$I_{0s}=2.9259\times 10^{-10}\ \text{A}$，$V_{T0}=1.5125\ \text{V}$，$I^*_{ph}=7.8649\ \text{A}$，$R_s=0.39383\ \Omega$，$R_p=313.3991\ \Omega$ [pdf:p4 Sec. III-C]、[pdf:p10 Appendix]。

### 2.3 核心量化结果
- **精度与建模差异**：$2\times 25$ 阵列同时变温变辐照时，实际出力与均匀低辐照下限最小差值 0.6 kW [pdf:p7 Fig. 9(c)]；全网 1000 万组件服从正态分布（$\mu=1000\ \text{W/m}^2, \sigma=100$）时，单站实际出力约 430 MW，而均匀集总模型超 530 MW（相差约 100 MW）[pdf:p8 Sec. V-B]。对比 DSATools/TSAT，Case 1 与 Case 2 全网 10 台同步机最大频率绝对误差分别为 21.0 mHz 与 17.1 mHz，最大功角误差分别不超过 $-1.3^\circ$ 与 $-1.1^\circ$（均出现在三相故障时刻）[pdf:p9 Fig. 13, Sec. V-B]。
- **10 s 仿真耗时与加速比（Table I：仅 2000 MW PV 电站；Table II：完整 AC/DC 电网）** [pdf:p8 Table I]、[pdf:p9 Table II]：

| $N_{p1}:N_{p2}$ | 等效电路数 | 仅 PV: GPU (s) | 仅 PV: CPU / MC-CPU (s) | 仅 PV: Sp1 / Sp2 | 整网: CPU-GPU (s) | 整网: CPU / MC-CPU (s) | 整网: Sp1 / Sp2 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1:199 | $4.48\times 10^5$ | 18.7 | 224 / 34.7 | 12 / 1.9 | 31.4 | 238 / 53.0 | 7.6 / 1.7 |
| 10:190 | $8.8\times 10^5$ | 47.3 | 2320 / 373 | 49 / 7.9 | 67.3 | 2340 / 403 | 35 / 6.0 |
| 50:150 | $2.8\times 10^6$ | 223 | 11502 / 2231 | 52 / 10 | 274 | 11575 / 2360 | 42 / 8.6 |
| 100:100 | $5.2\times 10^6$ | 482 | 22642 / 4226 | 47 / 8.8 | 564 | 22759 / 4344 | 40 / 7.7 |
| 150:50 | $7.6\times 10^6$ | 946 | 31486 / 10386 | 33 / 11 | 1054 | 31614 / 10547 | 30 / 10 |
| 199:1 | $9.952\times 10^6$ | 1139 | 39292 / 13800 | 34 / 12 | 1279 | 39492 / 14011 | 31 / 11 |

辅助平台 NVIDIA GTX 1080 在上述 6 种 $N_{p1}:N_{p2}$ 下的仅 PV 耗时分别为 31.2 s、152.3 s、686.8 s、1348 s、2035 s、2675 s [pdf:p8 Sec. V-A]；在 199:1 整网算例下耗时 2886 s，仍快于 80 核 CPU 的 14011 s [pdf:p9 Sec. V-B]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心图表/公式定位 | 何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Sec. I] | 标题、作者、摘要、Sec. I 引言 | 核对问题动机、1000 万组件规模声明及作者单位与发表信息 |
| [pdf:p2 Sec. II] | Sec. II-A–B、Fig. 1（PV 单元等效电路与 EMT 模型）、Fig. 2（可扩展阵列拓扑）、Eq. (1)–(7) | 核对单二极管诺顿化简推导与 Eq. (3) 原文电导符号写法 |
| [pdf:p3 Sec. II–III] | Sec. II-B、Eq. (8)–(12)、Sec. III & III-A、Fig. 3（IEEE 39 节点 + 6 端 MMC + 4 座 PV 电站）、Eq. (13)–(14) | 核对混合阵列聚合公式与交直流全网拓扑及故障点（Bus 21）位置 |
| [pdf:p4 Sec. III] | Sec. III-A–C、Eq. (15)–(21)、Fig. 4（PV 逆变器聚合与 $d$-$q$ MPPT 控制框图） | 核对 9 阶同步机状态变量、MMC 子模块与 TLM 桥臂解耦式及单台逆变器配置 |
| [pdf:p5 Sec. III–IV] | Sec. III-C–D、Eq. (22)–(25)、Fig. 5（$S$-$V$ 与 $V$-$I$ 耦合接口图）、Sec. IV-A | 核对机电–电磁接口及 MTDC–PV 逆变器解耦原理与 CUDA 线程数公式 |
| [pdf:p6 Sec. IV] | Sec. IV-A–B、Fig. 6（CPU-GPU 联合仿真软件与 6 级 PV Kernel 架构）、Fig. 7（多速率执行流程图） | 核对 GPU kernel 划分、全局内存数据流与 200 倍多速率同步逻辑 |
| [pdf:p7 Sec. V-A] | Sec. V & V-A、Fig. 8（单组件 $i$-$v$/$P$-$v$ 曲线）、Fig. 9（$2\times 25$ 阵列变温/变辐照曲线） | 核对测试硬件配置及与 Simulink 对比的 $i$-$v$/$P$-$v$ 拟合精度 |
| [pdf:p8 Sec. V-A–B] | Sec. V-A–B、Fig. 10（低温与低辐照极端工况曲线）、Table I（仅 PV 10 s 仿真速度对比） | 核对 Table I 原始数据、GTX 1080 耗时及正态辐照下 430 MW vs 530 MW 差异 |
| [pdf:p9 Sec. V-B] | Sec. V-B、Fig. 11（辐照跌落与切负荷响应）、Fig. 12（日落+三相故障动态）、Fig. 13（频率/功角误差）、Table II（整网速度对比） | 核对 Table II 整网加速比、TSAT 误差极值及切负荷场景参数 |
| [pdf:p10 Sec. VI] | Sec. VI 结论、Appendix（1STH-215-P 组件参数）、References [1]–[29] | 核对 PV 物理参数表与参考文献来源 |
| [pdf:p11 Biographies] | 作者简介（Ning Lin, Shiqi Cao, Venkata Dinavahi） | 仅需核对作者背景信息时回查 |
