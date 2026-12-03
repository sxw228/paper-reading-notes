# Real-Time Modeling Method for Large-Scale Photovoltaic Power Stations Using Nested Fast and Simultaneous Solution

**作者**：Shiwei Xia, Jianzhong Xu, Linhong Guo, Shengwei Li, Haiping Guo
**出处**：IEEE Transactions on Industrial Electronics, Vol. 72, No. 3, pp. 2679–2689
**年份**：2025
**DOI**：10.1109/TIE.2024.3440469
**Zotero key**：L43KXQGH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对大规模光伏（PV）电站电磁暂态（EMT）实时仿真中精度、规模与硬件资源的矛盾，提出基于嵌套快速同步求解（NFSS）的单元/场站两级实时建模与 FPGA 并行实现方法 [pdf:p1 Abstract, Sec. I]。

方法包含三部分：
1. **固定导纳接口与单元级 NFSS**：单 PV 单元含光伏阵列、Boost、两电平 VSC、LC 滤波器及 0.315/35 kV 变压器 [pdf:p2 Fig. 1]。VSC 用开关函数受控源解耦交直流侧，保持交流侧导纳固定并消除外部可见直流内部节点 [pdf:p2–p3 Sec. II, Fig. 2, Eq. (1)]。交流侧（4 外部+6 内部节点）经 NFSS 压缩为四节点诺顿等效电路 [pdf:p3 Sec. III-A, Fig. 3, Eqs. (2)–(5)]；直流侧作为独立子网，Boost 忽略死区后仅 3 种开关组合，采用双阻值（DRV）预存逆矩阵与梯形积分离散 [pdf:p3–p4 Sec. III-B, Fig. 4, Eqs. (6)–(7)]。单元单步求解重排为三步（回代交流内部电压→算 $i_{dc}$ 并求解直流侧→回传 $v_{ab},v_{bc},v_{ca}$ 并更新 $J_{eq}$），作者称其消除了受控源单步延时并实现器件/相间并行 [pdf:p3–p4 Sec. III-C, Fig. 5]。
2. **场站级 NFSS 与内置求解器**：并联 PV 单元直接累加等效导纳与电流源 [pdf:p4 Eq. (8)]；短汇集线路用 $\pi$ 型电路与后向欧拉法离散（抑制开关/故障数值振荡），经 NFSS 压缩为三节点，再与 PV 单元合并的 7 节点子站二次 NFSS 压缩 [pdf:p4–p5 Sec. IV-A, Fig. 7, Eqs. (9)–(10)]。全站经 35/220 kV $\Delta$-Yn 主变接入离散化的无穷大电网，内置求解器仅解 6 阶线性方程 [pdf:p5 Sec. IV-B, Fig. 8, Eqs. (11)–(13)]。
3. **FPGA HLS 并行实现**：在 Xilinx `xc7vx690tffg1927-2` 上基于 C++ HLS 实现：单元三相循环用 `# HLS UNROLL`，场站子站/单元循环用 `# HLS PIPELINE` 配合历史电流数组分区达到 $\text{II}=1$，使 DSP48E 与 BRAM 用量不随规模增长 [pdf:p6–p7 Sec. V, Figs. 9–12]、[pdf:p10 Sec. VI-B]。

**边界与未报告项**：
- 建模前提：IGBT 与二极管导通电阻相同、忽略死区与导通压降 [pdf:p3 Sec. II]；交流电网为理想电压源串阻抗 [pdf:p5 Sec. IV-B]；主回路步长 2.5 $\mu$s，实时控制由 RTDS（50 $\mu$s 步长）与 1 台 RCP（控制子站 #1 第 1 单元模拟 HIL）实现，PSCAD/EMTDC 离线基准控制步长 2.5 $\mu$s [pdf:p7–p8 Sec. VI-A]。
- 精度定量对比仅在 4 子站 20 单元规模完成；100 单元规模仅展示 PCC 三相接地实时波形及资源/延时，未报告离线精度误差 [pdf:p7–p10 Sec. VI]。
- 150 单元单片上限为基于 LUT/FF 趋势的推算，未给出实测结果 [pdf:p10 Sec. VI-B]；未报告数值格式（浮点/定点位宽）、HLS 版本、单单元/主变额定容量、故障开关电阻及通信延时精确值 [pdf:p6–p10 Sec. V–VI]。正文称故障在 $t=2\text{ s}$ 触发，而 Figs. 14–17 绘图中故障起点标为 $1\text{ s}$ [pdf:p8–p9 Sec. VI, Figs. 14–17]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- VSC 受控源 [pdf:p3 Eq. (1)]：$v_{ab}=(s_a-s_b)v_{dc}+[(1-2s_a)i_a+(1-2s_b)i_b]R_{sw}$（$v_{bc},v_{ca}$ 轮换），$i_{dc}=s_ai_a+s_bi_b+s_ci_c$。
- NFSS 压缩与回代 [pdf:p3 Eqs. (4)–(5)]：$\mathbf{Y}_{eq}=\mathbf{Y}_{11}-\mathbf{Y}_{12}\mathbf{Y}_{22}^{-1}\mathbf{Y}_{21}$，$\mathbf{J}_{eq}=\mathbf{J}_{EX}-\mathbf{Y}_{12}\mathbf{Y}_{22}^{-1}\mathbf{J}_{IN}$，$\mathbf{V}_{IN}=\mathbf{Y}_{22}^{-1}(\mathbf{J}_{IN}-\mathbf{Y}_{21}\mathbf{V}_{EX})$。
- 直流侧与全站求解 [pdf:p4 Eqs. (6)–(7)]、[pdf:p5 Eqs. (12)–(13)]：$\mathbf{V}_{DC}=\mathbf{Y}_{DC}^{-1}\mathbf{J}_{DC}$（$3\times 3$）；全站 6 节点 $\mathbf{V}_{station(6\times 1)}=\mathbf{Y}_{station(6\times 6)}^{-1}\mathbf{J}_{station(6\times 1)}$。
- 误差指标 [pdf:p8 Eqs. (14)–(15)]：$\text{ME}=\max\{|x_i-y_i|\}$，$\text{RE}=\|\mathbf{x}-\mathbf{y}\|_2/\|\mathbf{y}\|_2$。

**实验平台与参数**：`xc7vx690tffg1927-2`（108,300 CLBs、3,600 DSPs、52 MB BRAM）配 I/O 板（JTAG/ILA、AI/AO、DI/DO、Aurora 光纤），联接 RTDS 与 RCP [pdf:p6–p7 Fig. 10]。单单元 $V_{dc}=0.8\text{ kV}$、$f_{boost}=f_{VSC}=2000\text{ Hz}$、$N_{ser}=29$、$N_{par}=656$、$C_{pv}=5000\ \mu\text{F}$、$L_{boost}=250\ \mu\text{H}$、$C_{boost}=32000\ \mu\text{F}$、$L_{VSC}=160\ \mu\text{H}$、$C_{filt}=500\ \mu\text{F}$、$R_{filt}=0.2\ \Omega$；场站 $f_{sys}=50\text{ Hz}$、$R_{sys}=0.65\ \Omega$、$L_{sys}=0.07\text{ H}$、短线路 $0.454\ \Omega$/$0.00195\text{ H}$/$1.4426\ \mu\text{F}$ [pdf:p10 Tables A-I, A-II]。

**20 单元精度对比（相对 PSCAD/EMTDC，步长 2.5 $\mu$s）**：

| 工况 | 设置摘要 | 图中标注 RE | 图中标注 ME | 来源 |
| --- | --- | --- | --- | --- |
| 温光阶跃 | #1/#2 温度 $25\to 30/20\,^\circ\text{C}$；#3/#4 光照 $1000\to 1300/700\text{ W/m}^2$ | $V_{dc}$ 0.105–0.128%；$V_{pv}$ 0.999–1.177%；$I_{pv}$ 0.980–1.176%；$P_{pv}$ 0.051–0.115% | 未标注 | [pdf:p8 Table I, Fig. 13] |
| 直流极间短路 | 子站 #1 第 1 单元（RCP），$0.2\ \Omega$，0.05 s | $V_{dc}$ 0.448%；$V_{pv}$ 1.044%；$P_{pv}$ 0.761% | $V_{dc}$ 1.887%@1.045 s；$V_{pv}$ 3.172%@1.032 s；$P_{pv}$ 3.258%@1.052 s | [pdf:p8 Fig. 14] |
| 汇集支路单相接地 | 子站 #1 近单元侧 A 相，$0.01\ \Omega$，0.05 s | $V_{Ainner}$ 2.552%；$V_{Binner}$ 2.548% | 未标注 | [pdf:p8–p9 Fig. 15] |
| PCC 三相接地 | PCC $0.01\ \Omega$，0.05 s，斩波上限 1.12 kV | $V_{dc}$ 1.701%；$V_{Apri}$ 2.938%；$I_{Agrid}$ 0.155% | $V_{dc}$ 3.819%@1.058 s | [pdf:p8–p9 Fig. 16] |

**FPGA 资源与延时（100 MHz，`xc7vx690tffg1927-2`）** [pdf:p10 Table II]：

| 指标 | 20 单元 | 100 单元 | 对比 |
| --- | --- | --- | --- |
| 延时 | 111（1.11 $\mu$s） | 198（1.98 $\mu$s） | +87 周期 |
| BRAMs | 268（18.23%） | 268（18.23%） | +0.0% |
| DSP48E | 1,642（45.61%） | 1,642（45.61%） | +0.0% |
| LUT | 135,886（31.37%） | 239,394（55.26%） | +23.89% |
| FF | 146,785（16.94%） | 493,137（56.92%） | +39.98% |

单流水线下每增 1 子站延时 +3 周期、每增 1 单元 +1 周期；2.5 $\mu$s 步长可支持最高 20 kHz 开关频率 [pdf:p9–p10 Sec. VI-B]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素 | 何时回查 |
| --- | --- | --- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者、卷期（Vol. 72, No. 3, Mar. 2025, p. 2679）、Abstract、Sec. I | 核对元数据、DOI 与摘要声称 |
| [pdf:p2 Sec. II, Figs. 1–2] | Sec. I 续、Sec. II、Fig. 1（电站/单元拓扑）、Fig. 2（固定导纳接口） | 核对两级汇集结构与开关建模对比 |
| [pdf:p3 Sec. III-A–B, Figs. 3–4] | Eq. (1)、Eqs. (2)–(5)、Fig. 3（交流侧 NFSS）、Fig. 4（直流侧电路） | 核对受控源方程、节点编号与矩阵维数 |
| [pdf:p4 Sec. III-C–IV-A, Figs. 5–6] | Eqs. (6)–(8)、Fig. 5（单元三步求解）、Fig. 6（汇集网络） | 核对 $\mathbf{Y}_{DC}$ 符号与单元无延时重排流程 |
| [pdf:p5 Sec. IV-A–B, Figs. 7–8] | Eqs. (9)–(13)、Fig. 7（子站 NFSS）、Fig. 8（全站 6 节点电路） | 核对 $\mathbf{Y}_{Brh}$ 分块符号与全站求解式 |
| [pdf:p6 Sec. IV-C–V-A, Figs. 9–10] | Fig. 9（全站流水线求解）、Fig. 10（FPGA/RTDS/RCP 平台） | 核对全站数据流与硬件接口连接 |
| [pdf:p7 Sec. V-B–VI-A, Figs. 11–12] | Fig. 11–12（HLS 伪代码）、Sec. VI-A（测试配置） | 核对 HLS 指令与 50 $\mu$s 控制步长说明 |
| [pdf:p8 Sec. VI-A, Table I, Figs. 13–14] | Eqs. (14)–(15)、Table I、Fig. 13（温光波形）、Fig. 14（直流故障波形） | 核对误差公式、温光表与图内 RE/ME |
| [pdf:p9 Sec. VI-A–B, Figs. 15–18] | Fig. 15（支路单相接地）、Fig. 16（20 单元 PCC 故障）、Fig. 17–18（100 单元波形） | 核对故障误差与 100 单元实时波形 |
| [pdf:p10 Sec. VI-B–VII, Table II, Tables A-I–A-II] | Table II（FPGA 资源/延时）、Sec. VII、附录参数表、Refs. [1]–[9] | 核对资源表、150 单元推算与附录参数 |
| [pdf:p11 Refs. 10–31] | Refs. [10]–[31]、作者简介 | 核对参考文献与作者信息 |
