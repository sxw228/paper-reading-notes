# Electrothermal Transient Behavioral Modeling of Thyristor-Based Ultrafast Mechatronic Circuit Breaker for Real-Time DC Grid Emulation

**作者**：Ning Lin, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 67, No. 3, pp. 1660–1670
**年份**：2020
**DOI**：10.1109/tie.2019.2905824
**Zotero key**：77AIWIPB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
- 多端 MMC-HVdc 实时 HIL 仿真中，晶闸管（SCR）超快机电式直流断路器（UFMCB）选型依赖瞬态功耗与结温，理想开关无法反映电热动态，而离线器件级工具难以微秒步长实时求解大规模串联非线性器件与电网耦合系统 [pdf:p1 Sec. I]、[pdf:p7 Sec. VI-A]。
- UFMCB 拓扑不对称且含 SCR、MOV 与电弧非线性，不能照搬对称混合断路器分区；高斯消元求解其 5 节点时变矩阵需约 8 µs 步长，限制实时精度 [pdf:p2 Sec. I]、[pdf:p5–p7 Sec. III-B]。

### 方法机制
- **可扩展电热 SCR 模型**：在二极管模型上加门极逻辑（正触发且 $v_{AK}>V_{To}$ 导通，$i_{AK}$ 归零且 $v_{AK}<0$ 超 $t_q$ 关断），导通电导由温度相关四参数解析式拟合，反向恢复由 $R_r$–$L_r$ 控源 $i_{rr}$ 表征；以 VCCS 分离 $R_r$–$L_r$ 并合并 NLD/SCR 逻辑以消去串联内部节点；每步梯形积分算 $P_{SCR}$ 并经 5 级 $R_{th}$–$C_{th}$ 热网求结温 $T_{vj}$ 回写下步参数 [pdf:p2–p3 Sec. II]。
- **UFMCB 建模与解耦**：借 $L_{dc}$ 限流，以耦合源 $V_p$–$J_s$ 将双向 UFMCB 解耦为独立 5 节点子网（$V_p=0$ 不改主网矩阵即可切出）[pdf:p3–p4 Fig. 3]。主支路（MB）负载换流开关（LCS，低压切合故仅计导通损耗，3 级热网）分段线性化合并；UFD 用离散 Mayr 电弧模型并与 LCS/$M_0$ 消去内部节点；四组 MOV 作 11 段线性化 [pdf:p4 Sec. III-A]。
- **RSNR 与 FPGA 流水**：以上步邻节点电压近似未知量，将 5 维矩阵拆为 5 个并行标量方程 [pdf:p4–p5 Fig. 4–5]。在 Xilinx VU9P 上用 Vivado HLS 综合 SCR、MB、MOV、Solver2 与 Update 模块并经 D 锁存器按数据有效衔接；FSM 先等 25 周期覆盖含弧 MB 最大延迟，再仅由 MOV 与 Solver2 固定迭代 3 次后经 Update 输出，总延迟由 756 降至 177 周期，实现 2 µs 步长（4× 加速）[pdf:p6–p7 Fig. 9–10]。
- **混合 MMC 联合保护**：四端对称单极电网由 HBSM 整流与 CDSM 逆变组成，子模块经传输线链路（TLM-link）与桥臂解耦，实现 CDSM 闭锁与 UFMCB 开断/重合闸联合仿真 [pdf:p5–p6 Fig. 6–8]。

### 精确边界条件
- **已验证范围**：① ±200 V/60 Hz 单只 SCR 导通与反向恢复（对标 Simplorer）[pdf:p3 Fig. 2]；② 120 kV 单端开断、合闸与反向开断的端压流、SCR 功耗/结温、LCS 三型 IGBT 结温与 UFD 电弧灵敏度（HIL 示波器对标 Simplorer/PSCAD）[pdf:p7–p9 Fig. 11–14]；③ 51 电平 ±100 kV、400 MW/链四端混合 MMC 电网极间故障、潮流转移、CDSM 闭锁与 160 ms 重合闸再开断（对标 PSCAD）[pdf:p9–p10 Fig. 15–16]。
- **显式前置条件**：温度系数仅在 25/125 °C 线性插值；初温与环境温度 $T_e=25$ °C 且无外部冷却；LCS 仅计导通损耗，MOV 为 11 段线性化，每步固定 3 次 N–R 迭代且仅 MOV 参与；解耦依赖 $L_{dc}$ 限流；本文实验为开环 HIL 模式 [pdf:p2–p4 Sec. II–III]、[pdf:p7 Sec. V]。
- **本文未涵盖或未报告**：未接外部控保硬件做闭环 HIL 或 PHIL 实测，未含实测线缆参数 [pdf:p7 Sec. V]、[pdf:p10 Sec. VII]；未报告 FPGA 主频（MHz）、数制位宽及 DAC/示波器型号；Table I 未单列四端 MMC 整网资源与 MMC 步长；未给波形误差指标（如 RMSE）；Appendix 未列 5STF 28H2060 的 125 °C 系数 [pdf:p6 Table I]、[pdf:p10 Appendix]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **SCR 电热** [pdf:p2–p3 Eq.1–8]：$v_{AK}=A+Bi_{AK}+C\sqrt{i_{AK}}+D\ln(i_{AK}+1)$，$G_{AK}=i_{AK}/v_{AK}$；$L_r=(R_r/\ln 10)[t_{rr}-I_{rrm}(dI_r/dt)^{-1}]$，$i_{rr}=K(i_D-I_{Leq})/(G_{Lr}+R_r^{-1})$；$Z_{th}=\sum_{i=1}^5 R_{th(i)}(1-e^{-t/\tau_i})$，$T_{vj}=\sum_{i=1}^5[P_{SCR}+I_{his(i)}(t-\Delta t)]/(R_{th(i)}^{-1}+2C_{th(i)}/\Delta t)$。
- **UFD 电弧与 MB** [pdf:p4 Eq.16–19]：$g(t+\Delta t)=g_0\exp((b/\tau_M)[Z(t)+(i^2/(gP_M)-1)\Delta t])$；$G_{MB}=G_{UFD}(G_{LCS}+G_{v0})/(G_{UFD}+G_{LCS}+G_{v0})$，$I_{MBeq}=G_{MB}I_{veq}/(G_{LCS}+G_{v0})$。
- **RSNR 与 TLM-link** [pdf:p5–p6 Eq.24–28]：$U_0=(\sum J_{eqi}+\sum G_iU_i)/\sum G_i$；$G_{arm}=(N_LZ_0+Z_{Lu,d})^{-1}$，$J_{arm}=G_{arm}(2\sum v_p^i+2v_{Lu,d}^i)$；CDSM 闭锁 $i_F=e^{\alpha t}[-\alpha\beta C_bV_{dc}(0^-)\sin(\beta t)+I_{dc}(0^-)\cos(\beta t)]$。

### 实验配置
- **平台**：Xilinx VU9P（Vivado HLS C/C++）；离线对标 ANSYS/Simplorer 与 PSCAD/EMTDC [pdf:p6–p7 Sec. V–VI]。
- **120 kV 单端系统**：80 Ω 负载，$L_{dc}=100$ mH（1 Ω 寄生）；每组 60 只串联 SCR（ABB 5STF 28H2060 $I_{TSM}=46.5$ kA vs 5STF 05D2425 $I_{TSM}=7.0$ kA），LCS 为 3×3 ABB 5SNA 0650J450300（对比 0800J/1300K）；100 ms 时 1 Ω 接地故障，50 µs 触发；UFD $\tau_M=0.6$ µs，$P_M=100$–$1000$ kW [pdf:p7–p8 Sec. VI-A]、[pdf:p10 Appendix]。
- **四端 200 kV 电网**：51 电平 MMC（$V_{dc}=\pm 100$ kV，交流 135 kV/60 Hz，$C_{SM}=5$ mF，$L_{u,d}=50$ mH，$C_{b1,2}=100$ µF），HBSM 整流（STN2/4）+ CDSM 逆变（STN1/3），初态 ±2 kA/400 MW、$P_{ex}=0$；STN2 侧装 $B_1$（$V_{M0/M11/M12/M2}=18.33/11.67/133.33/300$ kV）；$t=5$ s 近 STN1 永久极间故障，160 ms 重合闸 [pdf:p6 Fig. 8]、[pdf:p9–p10 Sec. VI-B]。

### 核心量化表

**表 A：UFMCB FPGA 资源与延迟（取自 Table I 页图，原文本层缺失表体）[pdf:p6 Table I]、[pdf:p7 Sec. V]**

| 模块 | LUT | FF | DSP48 | 周期 | 备注 |
| :--- | ---: | ---: | ---: | :---: | :--- |
| GauElim (Solver1) | 20,580 | 11,606 | 68 | 242 | 高斯消元 |
| RSNR (Solver2) | 2,149 | 1,776 | 31 | 49 | 本文 RSNR |
| SCR (×4) | 2,496 | 1,366 | 18 | 10 | 级联电热 |
| MB | 1,205 | 494 | 9 | 12–25 | 含弧峰值 |
| Update | 2,043 | 1,605 | 26 | 5 | 电流/$V_p$ |
| MOV (×4) | 2,375 | 0 | 0 | 0 | 11 段并行 |
| **UFMCB (Solver1)** | **28,699 (2.43%)** | **15,071 (0.64%)** | **121 (1.77%)** | **756** | ~8 µs |
| **UFMCB (Solver2)** | **10,268 (0.87%)** | **5,241 (0.22%)** | **84 (1.23%)** | **177** | **2 µs (4×)** |
| VU9P 总量 | 1,182,240 | 2,364,480 | 6,840 | — | 拼 `Avaiable` |

**表 B：器件级与四端电网 HIL 观测 [pdf:p7–p10 Sec. VI]**

| 工况与指标 | HIL / 正文数据 | 对标与说明 |
| :--- | :--- | :--- |
| 120 kV 开断压流 | 峰 4.4 kA；$v_{M2}$ 标 174.2 kV（正文 ~170 kV） | 与 Simplorer 重合 [pdf:p8 Fig. 11] |
| 120 kV SCR 功耗 | SCR1 2.0/4.2/5.87/6.77 kW；SCR2 7.17 kW | PSCAD 随 $r_{SCR}$ 达 171.5/186.9 kW [pdf:p8 Fig. 11] |
| 120 kV 开断结温 | 28H2060 ~27 °C；05D2425 ~41 °C；LCS <50 °C | 选 05D2425 与 0650J450300 [pdf:p8 Fig. 12] |
| 120 kV 合闸结温 | 05D2425 正文 30 °C（图 13 约 29 °C） | 仅 SCR1/SCR11 导通 [pdf:p9 Fig. 13] |
| UFD 电弧灵敏度 | 理想/1000 kW 时 >40 °C；100 kW 为 35 °C | 102–102.5 ms 分流 UFD–$M_0$ [pdf:p9 Fig. 14] |
| 四端 200 kV 保护 | STN1 $V_{dc1}\to 0$、$V_{C1}\approx 4.05$ kV；STN3 ~4 kA/800 MW | $B_1$ 峰 5.8 kA，160 ms 重合闸 [pdf:p9–p10 Fig. 15–16] |

- **原稿口径微差**：① 式 8 未写 $+T_e$，图 1c、正文与图 12–14 均以 $T_e=25$ °C 为基准 [pdf:p2–p3 Fig. 1]；② $M_2$ 电压单端约 170 vs 174.2 kV，四端 Appendix 300 vs 正文近 290 vs 图 16b 291.8/291.9 kV [pdf:p8 Fig. 11]、[pdf:p10 Fig. 16]；③ 05D2425 合闸正文 30 vs 图 13b ~29 °C，开断正文 41 vs 图 12b 顶刻度 40.0 °C [pdf:p8–p9 Fig. 12–13]；④ 图 15c 功率极值 HIL 639/-315 MW vs PSCAD 647/-298 MW [pdf:p9 Fig. 15]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与定位 | 资产编号 | 展示内容与关键数据 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1 首页] | 标题/摘要/Sec. I | 题名、作者、IEEE TIE 67(3) 2020、DOI 与背景 | 核对元数据与动机 |
| [pdf:p2 模型] | Fig. 1, Eq.1–3 | 单器件与 VCCS 级联 SCR、5 级热网及通态/反恢式 | 查 SCR 消节点与热网 |
| [pdf:p3 拓扑] | Fig. 2–3, Eq.4–8 | 单器件对标、双向 UFMCB 拓扑与 $V_p$–$J_s$ 接口 | 查 UFMCB 接线与解耦 |
| [pdf:p4 方程] | Eq.9–20 | LCS/MOV 线性化、Mayr 电弧离散式与 MB 诺顿等效 | 复现电弧与伴随式 |
| [pdf:p5 分解] | Fig. 4–5, Eq.21–25 | RSNR 星形等效、5 节点 UFMCB 域分解与迭代式 | 核对 5 节点邻接 |
| [pdf:p6 表格] | Fig. 6–8, **Table I**, Eq.26–29 | MMC/TLM-link、四端电网；**Table I** 资源延迟（缺文本层） | 必看页图取 Table I |
| [pdf:p7 架构] | Fig. 9–10 | FPGA 硬件架构（D 锁存器闭环）与 FSM（25+3×49+5） | 核实 177 周期排程 |
| [pdf:p8 实测] | Fig. 11–12 | 120 kV 开断示波器实拍对标：端压流、SCR 功耗与结温 | 核验标值与选型 |
| [pdf:p9 电网] | Fig. 13–15 | 合闸温升、UFD 电弧灵敏度与四端电网故障转移 | 核查电弧分流与图 15c |
| [pdf:p10 参数] | Fig. 16, Sec. VII, Appendix | CDSM 闭锁与 160 ms 重合闸、结论与全套参数 | 查复现参数与重合闸 |
| [pdf:p11 文献] | Ref.14–31, 作者简介 | 参考文献（ABB 手册 Ref.26/28、Mayr Ref.29 等）与简介 | 追溯手册与前置文献 |
