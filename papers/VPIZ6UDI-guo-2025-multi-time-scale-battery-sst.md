# Multi-Time-Scale Electromagnetic Modeling of a Battery-Integrated Solid-State Transformer

**作者**：Zhonglin Guo, Liangzi Li, Zhijie Liu, Ke-Jun Li, Kaiqi Sun, Jing Feng
**出处**：IEEE Transactions on Industry Applications, Vol. 61, No. 5, pp. 7903–7915, Sep./Oct. 2025
**年份**：2025
**DOI**：10.1109/TIA.2025.3554126
**Zotero key**：VPIZ6UDI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **拓扑**：针对电池集成固态变压器（BISST）多级变换与电池动态耦合致电磁暂态（EMT）高维耗时问题，提出模块化三端口储能 SST（MBISST）及三时间尺度解耦 EMT 方法 [pdf:p1–p2 Sec. I–II]。MBISST 互联 MVAC/MVDC/LVDC：三相并联接 MVDC，上下桥臂串联子模块并串桥臂电感，中点接 MVAC；单子模块含级联 H 桥、直流电容、隔离 DAB（$L_s$、$n:1$ 变压器）和电池，副边并联 LVDC；电池经 $L_{B1},L_{B2}$ 复用 DAB 原边 H 桥作双向 Boost，每子模块 12 开关、1 变压器，无额外电池开关 [pdf:p2–p3 Figs. 2–4, Table I]。
- **调制与三分区**：级联侧 2 kHz CPS-PWM 控 MVAC/MVDC [pdf:p3 Eq. (1)]；DAB 用 10 kHz DCPS，原边 $D_B\in[0.45,0.55]$ 控电池电流（对移相增益影响 0.98–1.00 p.u.，窄范围需小步长分辨），副边 50% 占空比调移相 $D_\varphi\in[-0.5,0.5]$ 控 LVDC，分 Mode I–IV [pdf:p4–p5 Figs. 5–6]。单子模块离散模型含 5 历史电流源（4 电感+1 电容）、$\Gamma$ 变压器与电压源电池（9×9 矩阵 Eq. (8)），引入 $I_1,I_{1\_DAB},I_6$ 拆为三分区 [pdf:p5–p6 Fig. 7, Eqs. (8)–(11)]：10 μs 级联侧（用 $V_1(t-\Delta T)$ 戴维南等效降 3 维，求 $I_{arm},I_1$）；0.1 μs 电池与 DAB 原边（子模块独立，消 $V_4$ 后由 5 维降 4 维 Eq. (20)，占主耗时）；0.5 μs 高频级与 LVDC（含 $V_1$，诺顿并联，纯阻负载 1 维，更新 $V_1,I_6$）[pdf:p6–p8 Eqs. (12)–(14), (20)]。
- **同步与电池简化**：Simulink 以 0.1 μs 基础步长串行运行（未并行），靠触发子系统同步，0.5 μs 最多滞后 5 步更新 0.1 μs 状态；跳变电压 $V_6,V_7$ 用 0.5 μs 开关信号异或翻转极性作线性预测校正 Eq. (15)（不能消调制误差）[pdf:p6–p7 Fig. 8, Eq. (15)]。电池由 5 分量模型 Eq. (16) 冻结 SOC（声称可离线后算）、合并 $E_{nl}$ 并用 $I_B(t-\Delta T)$ 递推 $i^*$，使 $V_B$ 在 0.5 μs 独立求解并解耦 $V_6,V_7$ [pdf:p7–p8 Eqs. (16)–(20), Fig. 9]。
- **边界与未报告项**：多时间尺度模型仅 PC 离线运行，未上板 FPGA；第 V 节 HIL 为 VC707 FPGA（250 ns）跑 **2 子模块** 详细模型与 OPAL-RT RCP 闭环，再对比 PC 离线仿真 [pdf:p6 Sec. III-B]、[pdf:p10 Fig. 14]。假设 $I_{B1}=I_{B2}=I_B/2$、SOC 恒定、$D_B\in[0.45,0.55]$ [pdf:p4–p5 Sec. II]、[pdf:p7 Sec. III-C]。未报告单时间尺度基线步长、仿真 $n$/$L_s$/电池参数、RCP 周期及 HIL 定量误差 [pdf:p8 Table IV–V]、[pdf:p10–p11 Sec. V]。
- **源 PDF 微差**：① p2 称扩展自 `[28]` 又写 `Compared to [30]`，作者 2023 IAS 会议论文实为 `[30]`（`[28]` 为他人文献）[pdf:p1–p2 Sec. I]、[pdf:p12 Refs]；② CPS-PWM 范围 p5/Fig. 6 为 $(-1,1)$，p6 印 `(01)`；占空比 p5 为 0.45–0.55，p6 一处印 `[0.45,0.5]` [pdf:p5–p6 Sec. II–III]；③ p4 Mode III 印 `−0.5≤D_φ<(1−2D_1)/2`（缺负号），Eq. (4) 写 $E_{B0}$ 文释写 $E_0$，Table II 第 2–3 行均印 `i_L(t_2)` [pdf:p4 Sec. II-B]；④ p11 场景 3 称输出电压参考由 48 V 增 40% 至 57.6 V（实际 48→57.6 V 为 +20%），Fig. 15(b)/16(b) 2.5 s 后约 53–54 V [pdf:p10–p11 Sec. V, Table VI]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：桥臂 $U_{ju,jl}=D_{ju,jl}\sum_{i=1}^N U_{ju,jlC,i}$，$D_{ju,jl}=D\mp d\sin(2\pi f_W t+\theta_j)$ [pdf:p3 Eq. (1)]；电池支路 $(L_B/2)\dot{I}_B=E_{B0}-D_B U_C-I_B R_B$，$D_1=0.5-|D_B-0.5|$，$k=nU_{dcL}/U_C$ [pdf:p4 Eqs. (4)–(6)]；DAB 功率 $P_{dcL}=\frac{nU_{dcL}U_C D_1|D_\varphi|}{L_s f_s}$（$|D_\varphi|\le\frac{1-2D_1}{2}$）或 $\frac{nU_{dcL}U_C[1-(1-2|D_\varphi|)^2-(1-2D_1)^2]}{4L_s f_s}$ [pdf:p4 Eq. (7)]；接口 $V_2-V_3=K_{1\_23eq}V_1(t-\Delta T)-I_{arm}R_{23eq}$，$I_9=I_{9eq}+G_{910eq}V_9$，$I_6=G_{68}(V_8-V_6(t-\Delta T))-J_{68H}$，$V_{6,7}^*=V_{6,7}s(S_{1,2})$（$s(x)=-2(x(t)\oplus x(t-\Delta T))+1$）[pdf:p6–p7 Eqs. (12)–(15)]；电池 $V_B=E_{nl}-R_i i_B+Ae^{-B\cdot it}-K^*_{dsc/chg}i^*$，$i^*=\frac{i^*(t-\Delta T)+k_{fil}\Delta T I_B(t-\Delta T)}{1+k_{fil}\Delta T}$（$k_{fil}$ 取响应时间 $1/3$）[pdf:p7 Eqs. (17)–(19)]。
- **配置**：仿真（Simulink/Solver Profiler，i7-10700 @ 2.90 GHz / 24 GB，10 s，1/2/4/8 s 扰动）：LVDC 750 V、MVAC 2.4 kV、MVDC 6 kV、桥臂电感 5 mH、子模块/LVDC 电容各 5 mF、8 子模块/相（共 24）、DAB 10 kHz、级联 2 kHz [pdf:p8 Table IV]。HIL（VC707 250 ns 2 子模块详细模型 + OPAL-RT RCP，对比 PC 仿真）：输入 96 V、输出 48 V、输出/子模块电容各 4 mF、负载 5 Ω、电池/辅助/桥臂电感 0.2/0.1/2 mH；1.5 s 负载→4 Ω，2.0 s 电池电流 5→7 A（+40%），2.5 s 电压参考→57.6 V 并调电池电流 [pdf:p10–p11 Table VI]。

**表 2-1 拓扑（Table I）与耗时比（Table V）** [pdf:p3 Table I]、[pdf:p8 Table V]

| 拓扑 | [22] | [31] | [32] | MBISST | 子模块 | 详细 | 多尺度 | 单尺度 |
|---|---|---|---|---|---|---|---|---|
| 端口/变/管 | 3/2/10 | 3/1/14 | 2/1/10 | 3/1/12 | 1 | 45.76 | 70.10 | 89.33 |
| 成本/调制 | high/移相 | high/脉宽 | med/脉宽 | low/脉宽 | 3 | 342.17 | 82.99 | 112.94 |
| — | — | — | — | — | 24 | 6564.08 | 361.12 | 643.75 |

**表 2-2 精度与 HIL 对比** [pdf:p8–p11 Sec. IV–V]

| 对比量 | 基线 | 结果 | 定位 |
|---|---|---|---|
| LVDC 电压 / MVAC 电流 | 单尺度 | 最大误差约 2.3%（毛刺）/ 0.6% | [pdf:p8–p9 Figs. 10–11] |
| 电池电压与电流 | 单尺度 | 最大误差 2.4% | [pdf:p9 Fig. 13] |
| 电容电压 & 2 子模块 HIL | 单尺度 / VC707 | 宏观与开关频段吻合（未报误差） | [pdf:p9–p11 Figs. 12, 15–17] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心定位与回查点 |
|---|---|
| [pdf:p1 首页] | 题名/Sec. I/脚注：TIA 2025 元数据与 2023 IAS 来源 |
| [pdf:p2 Sec. I–II] | Figs. 1–2：BISST/MBISST 拓扑；核查 `[28]`/`[30]` 微差 |
| [pdf:p3 Sec. II] | Figs. 3–4/Table I/Eqs. (1)–(2)：12 开关复用与拓扑对比 |
| [pdf:p4 Sec. II-B] | Fig. 5/Tables II–III/Eqs. (3)–(7)：DCPS 功率与 Mode III/Table II 微差 |
| [pdf:p5 Sec. II–III] | Figs. 6–7/Eqs. (9)–(11)前：调制范围与 9 节点 3 步长电路 |
| [pdf:p6 Sec. III] | Eqs. (8), (11)–(14)：9×9 矩阵、戴维南/诺顿与范围微差 |
| [pdf:p7 Sec. III] | Fig. 8/Eqs. (15)–(19)：触发时序、$V_6/V_7$ 校正与 SOC 简化 |
| [pdf:p8 Sec. III–IV] | Fig. 9/Eq. (20)/Tables IV–V/Fig. 10：交互框图、4×4 矩阵与耗时表 |
| [pdf:p9 Sec. IV] | Figs. 11–13：电流/电容/电池对比与 2.3%/0.6%/2.4% 误差 |
| [pdf:p10 Sec. V] | Figs. 14–15/Table VI：VC707+RCP HIL 与 250 ns FPGA 归属 |
| [pdf:p11 Sec. V–VI] | Figs. 16–17：离线波形、开关电压与场景 3 微差 |
| [pdf:p12 Sec. VI] | Sec. VI/Refs [1]–[36]：结论与文献；追溯 `[28]`/`[30]` |
| [pdf:p13 Refs] | Refs [37]–[38]/简介：末尾文献与山东大学等作者履历 |
