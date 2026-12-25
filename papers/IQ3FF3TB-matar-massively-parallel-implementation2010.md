# Massively Parallel Implementation of AC Machine Models for FPGA-Based Real-Time Simulation of Electromagnetic Transients

**作者**：Mahmoud Matar, Reza Iravani
**出处**：IEEE Transactions on Power Delivery, Vol. 26, No. 2, pp. 830–840 (Apr. 2011)
**年份**：2011
**DOI**：10.1109/TPWRD.2010.2086499
**Zotero key**：IQ3FF3TB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：GPP/DSP/集群实时仿真器受限于步长、频带与精度，难以仿真高频开关变换器驱动交流电机 EMT [pdf:p1 Sec. I]。本文扩展前期 FPGA 框架，面向 SM、PMSM、IM 与 DFAM 提出纳秒步长并行建模与硬件架构 [pdf:p1 Sec. I–II]。

**建模与小步长解耦**：
- **dq0 常系数化**：相对每步须重构求逆时变导纳矩阵的相域（PD）与 VBR 模型，旋转 dq0 模型使离散系数矩阵恒定，软件离线求逆并固化于 FPGA，免除在线求逆；若计磁饱和，改取磁链为状态变量配分段线性近似 [pdf:p2 Sec. II]。
- **单步延迟接口**：电机作受控电流源接入 abc 网络，用上一步机端电压求解 [pdf:p2 Sec. II]。常规微秒步长（<50 μs 或加端接电阻）视其为失稳隐患；本文压至 500 ns，将其转化为电机与网络解耦并行的分区机制 [pdf:p2 Sec. II]。
- **后向欧拉与三项解耦**：用间断点两步阻尼的后向欧拉离散 [pdf:p3 Sec. II]，借纳秒步长远小于电机时间常数：(1) 取消转速/转角预测-校正，直接用 $\omega(t-\Delta t)$、$\theta(t-\Delta t)$ 求解电气与变换（机械每步更新）；(2) 机电间加单步延迟实现解耦；(3) 用 $u(t-\Delta t)$ 近似 $u(t)$ 解除 dq 电流耦合，化为常系数矩阵-向量乘法 [pdf:p3 Sec. II–III]。

**三级并行 FPGA 架构**：(i) 子系统级（电气/机械并行）；(ii) 方程级（$n$ 条 SOP 分配至并行 PE）；(iii) 运算级（PE 内并行乘法器与加法器树）[pdf:p4 Sec. IV, Fig. 1]。电气含 abc-dq0、dq0 求解、dq0-abc 及 1,440 项 Sin&Cos LUT（占 ~1%）；机械含转矩与转速/位置模块 [pdf:p4 Sec. IV, Fig. 1]。PE 配本地寄存器，单向点对点静态互连消除访存与动态开销，单全局时钟（CLK/RST）同步，VHDL 与 35 位有符号 Q14.20 定点实现 [pdf:p4–p5 Sec. IV]。

**精确边界与未报告项**：
- **验证边界**：仅验证单质量块 PMSM（Cases I–II）与 IM（Cases III–IV，含 ADC、无步长内校正三电平 VSC）[pdf:p5–p8 Sec. V]。SM、DFAM、多质量块（$n>1$）与磁饱和仅列公式或提及，未综合测试 [pdf:p2 Sec. II]、[pdf:p5 Sec. V]、[pdf:p9–p10 Appendices B–C]。
- **原文未报告**：未细分 ALUT/寄存器/DSP/存储块数量（仅报电机占 4% 总 LE、LUT ~1% [pdf:p4–p5 Sec. IV–V]）及 Case IV 总资源；未报主频与周期数（仅报时序分析单步 44 ns）[pdf:p5 Sec. V]、[pdf:p8 Sec. V]；未报 DAC 规格及 Fig. 2 电压-物理量换算比 [pdf:p5–p6 Sec. V-A]；未报 $T_m$ 设定、端接电阻阻值及转矩/转速/线电压各自精确误差（仅报电流误差上界）[pdf:p5–p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

**关键公式（原页图核对）**：
- 连续方程 [pdf:p2 Eqs. (1)–(2)]：$v_{dq0}=Ri_{dq0}+L\dot{i}_{dq0}+u$；$J\ddot{\theta}+D\dot{\theta}+K\theta=T_m-T_e$。
- 机电耦合（极对数 $P$）[pdf:p3 Eqs. (3)–(4)]：$T_G=\frac{3}{2}P(\lambda_d i_q-\lambda_q i_d)$；$\omega=\dot{\theta}_G$。
- 后向欧拉与 $u(t)\approx u(t-\Delta t)$ 解耦式 [pdf:p3 Eqs. (5)–(9)]：
  $i_{dq0}(t)=(R+\frac{L}{\Delta t})^{-1}[v_{dq0}(t)+\frac{L}{\Delta t}i_{dq0}(t-\Delta t)-u(t-\Delta t)]$
  $\omega(t)=(\frac{J}{\Delta t}+K\Delta t+D)^{-1}[T_m-T_e+\frac{J}{\Delta t}\omega(t-\Delta t)-K\theta(t-\Delta t)]$
- SOP 与相对误差 [pdf:p4 Eq. (10)]、[pdf:p5 Eq. (11)]：$Y(i)=\sum_{j=1}^n A(i,j)X(j)$；$\text{error}\%=\|a-b\|_2/\|a\|_2\times 100$（$a$ 基准，$b$ FPGA）。
- 附录矩阵：App. A 为系数 $2/3$ 的 dq0 变换 [pdf:p9 Eqs. (12)–(13)]；App. B 含 SM（7 维）、PMSM（5 维，$\lambda_{\text{magnet}}=[\lambda_m,0,0,\lambda_m,0]^T$；Eq. (B12) 中 $u$ 误印 7 维）、IM/DFAM（6 维）的 $R,L$ 矩阵 [pdf:p9–p10 Eqs. (B1)–(B22)]；App. C 为 $n$ 质量块三对角 $K,D$ 矩阵 [pdf:p10 Eqs. (C1)–(C6)]。

**配置**：Stratix III `EP3SL150F1152C2`，Quartus II v8，VHDL，Q14.20，$\Delta t=500\text{ ns}$；基准 MATLAB Simulink（双精度 RK4、500 ns）；四案例均单质量块、零初值启动 [pdf:p5–p6 Sec. IV–V]。

**电机参数（自原页嵌入图提取）** [pdf:p5 Tables I–II]：

| PMSM（Table I） | 数值 | IM（Table II） | 数值 |
|---|---|---|---|
| 容量 / 相电压 | 6 kVA / 110 V、60 Hz | 容量 / 线电压 | 16 kVA / 380 V、60 Hz |
| d / q 轴电感 | 10.5 mH / 8.5 mH | 定子 / 转子漏感 | 4 mH / 2 mH |
| 定子电阻 | 2.875 Ω | 定子 / 转子电阻 | 0.435 Ω / 0.816 Ω |
| 永磁磁链 / 极对数 | 0.175 Wb / 8 | 互感 / 极对数 | 69.31 mH / 2 |
| 惯量 / 阻尼 | 0.001 kg·m² / 0.01 N·m/(rad/s) | 惯量 / 阻尼 | 0.089 kg·m² / 0.2 N·m/(rad/s) |

**案例与性能汇总** [pdf:p4–p9 Sec. IV–V, Figs. 2–16]：

| 案例 | 工况（零初值启动） | 耗时 | 资源 | 电流误差 | 证据图 |
|---|---|---|---|---|---|
| Case I | PMSM 电动，110 V、60 Hz（0–0.08 s） | 44 ns | 4% LE（含 1% LUT） | <0.2% | Fig. 2、Figs. 3–5 |
| Case II | PMSM 发电，40–60 ms 三相短路 | 44 ns | 同上 | <0.2% | Figs. 6–8 |
| Case III | IM 电动，40–60 ms 三相短路 | 44 ns | 同上 | <0.2% | Figs. 9–11 |
| Case IV | 三电平 NPC VSC（双 200 V、2 kHz SPWM、ADC、无步长内校正）+ IM（0–0.1 s） | ~44 ns | 未报 | <0.4% | Fig. 12、13–16 |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 内容摘要 | 建议回查原页场景 |
|---|---|---|---|
| [pdf:p1] | 首页、Sec. I–II | 题名、作者、TPWRD 2011/DOI；动机与 4 类电机。 | 核对卷期/DOI 与范围。 |
| [pdf:p2] | Sec. II、Eqs. (1)–(2) | PD/VBR 与 dq0；单步延迟接口；方程 (1)–(2)。 | 核对 (1)–(2) 与饱和说明。 |
| [pdf:p3] | Sec. II–IV、Eqs. (3)–(9) | 耦合 (3)–(4)、后向欧拉 (5)–(7)、解耦式 (8)–(9)。 | 核对逆矩阵与 Eq. (9)。 |
| [pdf:p4] | Sec. IV、Fig. 1、Eq. (10) | 两单元六模块框图；1,440 项 LUT；SOP (10)。 | 核对 Fig. 1 端口流向。 |
| [pdf:p5] | Sec. IV–V、Eq. (11)、Tables I–II | 静态互连、Q14.20；误差 (11)；表 I–II；44 ns/4% LE。 | **必看**：表 I–II 文本缺失。 |
| [pdf:p6] | Sec. V-A–B、Figs. 2–6 | 示波器 Fig. 2（2 V/200 mV/10 ms 每格）；Figs. 3–6。 | 查 Fig. 2 标度与量化误差。 |
| [pdf:p7] | Sec. V-B–D、Figs. 7–11 | Case II（7–8）；Case III 短路（9–11）。 | 查 40–60 ms 短路暂态。 |
| [pdf:p8] | Sec. V-D、Figs. 12–15 | 三电平 NPC+IM 拓扑（12）；ADC 与 44 ns；Figs. 13–15。 | 查 Fig. 12 拓扑与 Fig. 14。 |
| [pdf:p9] | Fig. 16、Sec. VI、App. A–B | 转速（16）；结论；变换 (12)–(13) 与矩阵 (B1)–(B21)。 | **必看**：附录矩阵缺失。 |
| [pdf:p10] | Eq. (B22)、App. C、Refs | 电感 (B22)；$n$ 质量块 (C1)–(C6)；文献 [1]–[28]。 | 核对 (B22)、(C1)–(C6)。 |
| [pdf:p11] | 作者简介 | Matar 与 Iravani 履历及方向。 | 核对作者单位。 |
