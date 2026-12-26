# Stability Evaluation of Interpolation, Extrapolation, and Numerical Oscillation Damping Methods Applied in EMT Simulation of Power Networks With Switching Transients

**作者**：Huanfeng Zhao, Shengtao Fan, and Aniruddha M. Gole
**出处**：IEEE Transactions on Power Delivery, Vol. 36, No. 4, pp. 2046–2055, Aug. 2021（在线 Aug. 2020）
**年份**：2021
**DOI**：10.1109/tpwrd.2020.3018651
**Zotero key**：8CFI93TR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
商用 EMT 仿真器（EMTP、PSCAD/EMTDC、NETOMAC、ATP、RTDS）常以双值电阻开关与梯形法伴随电路仿真电力电子网络，并叠加线性插值、临界阻尼调整（CDA）与重初始化，以定位开关、应对导数跳变、抑制数值振荡（chatter）并对齐时间网格 [pdf:p1–p2 Sec.I]。前期研究 [15] 仅证集中参数严格无源开关电路（LSPSC）直用梯形法或后向欧拉法（BE）具 BIBO 稳定性，上述策略改变了开关瞬间积分格式，使旧结论失效 [pdf:p2 Sec.I]。本文建立统一框架，评估商用策略及 FIRST、外推法（Extrapolation）的稳定性 [pdf:p1–p3 Sec.I]。

### 方法机制
- **增广开关态 + CQLF**：借状态空间与伴随电路等价性 [16]，将含 s 个开关的系统表为 2ˢ 态开关线性系统（允许非等步长序号），将插值、CDA、FIRST 与外推步等效为新增过渡态 [pdf:p2–p4 Sec.II–III]。以广义储能 E=xᵀVx 为公共二次李雅普诺夫函数（CQLF），依自治渐近稳定推得非自治 BIBO 稳定 [19]–[20]：所有原态与过渡态零输入单步满足 ΔE<0 时，任意开关与有界激励下必 BIBO 稳定 [pdf:p3 Sec.II.B–C]。
- **证明路径与失稳机理**：表 1 线性插值、CDA、半步 BE 与 FIRST 均直接证得 ΔE<0（适用任意满足 GᵢᵀVGᵢ−V≺0 的算法）[pdf:p4–p7 Sec.III–VI.A]；PSCAD 瞬时解插值 [9] 借梯形阵交换律将多次开关链重组为 G_TR 幂次，首尾仅留有限范数因子，保指数与 BIBO 稳定 [pdf:p8–p9 App.]；外推法 [18] 因 k_ex=2−δ∈[1,2] 违反 k<1，可现 ΔE>0 且大步长发散 [pdf:p7–p8 Sec.VI.B–C]。

### 精确边界条件
- **已验证范围**：理论覆盖 s 开关 LSPSC 在表 1 所列 8 类策略下的 BIBO 稳定性 [pdf:p3–p9 Sec.II–App.]；仿真仅验证 1 个单开关直流 RC 电路在 Δt=0.1、86、87 μs 下 FIRST 与外推对比 [pdf:p7–p8 Sec.VI.C]。
- **显式前置条件**：(1) 各开关态严格无源（AᵢᵀV+VAᵢ≺0），基础法以同一正定阵 V 为 CQLF（GᵢᵀVGᵢ−V≺0）[pdf:p3–p5 Sec.II–III]；(2) ΔE<0 为充分条件，ΔE>0 不必然发散 [pdf:p6–p8 Sec.VI]；(3) 瞬时解插值证明设开关落于整数步长（注叠加插值仍可证，未展开）[pdf:p9 App.]；(4) 仿真每次开关重算电容电流初值 [pdf:p7 Sec.VI.C]。
- **本文未涵盖或未报告**：未涵盖非无源/闭环控制、非线性电感、分布参数线路或理想开关高指数（index-2+）DAE [pdf:p6 Sec.V.A]；未分析或仿真 2s-DIRK（XTAP）与二阶插值 [6] [pdf:p1–p2 Sec.I]；未验证多开关变换器；未报告仿真软件、硬件、耗时、量化误差及算例阵 V 取值 [pdf:p7–p8 Sec.VI.C]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **状态空间与 CQLF** [pdf:p3 Eq.(1)–(8)]：dx/dt=Aᵢx+Bᵢu，x(n+1)=Gᵢx(n)+Hᵢu(n)（i=1…2ˢ）；ΔE=xᵀ(GᵢᵀVGᵢ−V)x<0（x≠0）。
- **线性插值** [pdf:p4–p5 Eq.(9)–(21)]：G_TRi=(I−AᵢΔt/2)⁻¹(I+AᵢΔt/2)，G_Int=I+k(G_TRi−I)（k∈(0,1)）；K₁=k(1−k) 得 ΔE<−K₁xᵀ(G_TRi−I)ᵀV(G_TRi−I)x<0；回网格取 k̄=1−k 同构成立。
- **BE、FIRST 与外推** [pdf:p5–p7 Eq.(22),(25)–(27)]：ΔE_BE=xᵀ[(I−AᵢᵀΔt_BE)⁻¹V(I−AᵢΔt_BE)⁻¹−V]x<0；FIRST 取 Δt'=(2−δ)Δt、ε=2−2/(2−δ)∈[0,1]，G_FIRSTi=(I−AᵢΔt'(2−ε)/2)⁻¹(I+AᵢΔt'ε/2) 满足 ΔE_FIRST<0；外推为 I+k_ex(G_TRi−I)，k_ex=2−δ∈[1,2]。
- **瞬时解插值** [pdf:p9 Eq.(A2)–(A10)]：k 次切换后 x(t)=G_TR,mk^nk(I−A_mkΔt/2)⁻¹···G_TR,m1^(n1+1)(I+A_m0Δt/2)G_TR,m0^n0 x(t₀)，‖x(t)‖≤c₃c₂‖x(t₀)‖e^(−λ(t−t₀))。

### 实验配置
V_S=100 V 串联 R=1 Ω、S₁（R_on=10 mΩ，R_off=1 MΩ）与 C=30 μF（R、C 仅标于 Fig. 5）[pdf:p7 Fig.5]。周期 10 Δt（关断 8.3 Δt、导通 1.7 Δt），δ=0.3、ε=0.8235、k_ex=1.7；Δt=0.1、86、87 μs；每次开关重算电容电流；软件未报告 [pdf:p7–p8 Sec.VI.C]。

### 核心量化表

**表 1：LSPSC 各类开关数值策略稳定性结论** [pdf:p2 Fig.3] [pdf:p4–p9 Sec.III–App.]

| 策略（软件） | 机制 / 参数 | 结论 |
|---|---|---|
| 定位：线性插值（PSCAD/NETOMAC） | k∈(0,1)，I+k(G_TRi−I) | ΔE<0，稳定（含 BE）[pdf:p4–p5 III.B] |
| 回网格：线性插值（PSCAD） | k̄=1−k∈(0,1) | ΔE<0，稳定 [pdf:p5 III.C] |
| 抑振：CDA 两半步 BE（EMTP） | 导纳阵同梯形法，免重分解 | ΔE<0，任意步长稳定 [pdf:p5 IV.A] |
| 抑振：线性插值（PSCAD） | 特例 k=0.5 | ΔE<0，稳定 [pdf:p5 IV.B] |
| 重初始化：半步 BE（NETOMAC/EMTP） | 历史项仅取连续状态 | ΔE<0，稳定 [pdf:p6 V.B] |
| 重初始化：瞬时解插值（PSCAD）[9] | 交换律重组+首尾有界因子 | 指数与 BIBO 稳定 [pdf:p8–p9 App.] |
| 回网格：FIRST [17] | ε∈[0,1]，导纳阵与 δ 无关 | ΔE<0，任意步长稳定 [pdf:p6–p7 VI.A] |
| 回网格：Extrapolation [18] | k_ex=2−δ∈[1,2]（k≥1） | 可现 ΔE>0，可发散 [pdf:p7–p8 VI.B–C] |

**表 2：单开关 RC 算例（Fig. 5，δ=0.3，k_ex=1.7）判据与波形** [pdf:p7–p8 Sec.VI.C]

| Δt | Extrapolation G_ext,onᵀVG_ext,on−V | FIRST | 电容电流波形（Fig. 6–8） |
|---|---|---|---|
| 0.1 μs | −1.6757×10⁻⁷≺0 [pdf:p7 VI.C] | ΔE<0 | 稳定重合（0–1×10⁻⁴ s）[pdf:p8 Fig.6] |
| 86 μs | −1.6326×10⁻⁷≺0 [pdf:p8 Eq.(29)] | ΔE<0 | 稳定低精度，外推衰减振荡（0–0.1 s）[pdf:p8 Fig.7] |
| 87 μs | +1.2220×10⁻⁷≻0 [pdf:p8 VI.C] | ΔE<0 | FIRST 稳定，外推发散（0–0.1 s）[pdf:p8 Fig.8] |

> **原稿排印微差**：(1) 引言末连写两遍 Sec. IV 接 V [pdf:p3 Sec.I]，实为 IV 抑振、V 重初始化、VI FIRST/外推 [pdf:p5–p8 IV–VI]；(2) (15) 多 w [pdf:p4 Eq.(15)]，(23) 印 Bᵢ（(24) 为 Bⱼ）[pdf:p6 Eq.(23)]，(25) 漏 ε、(26) 矩阵/标量混写漏转置 [pdf:p7 Eq.(25)–(26)]；(3) III.B 将 BE 引 [12]（IV.A 引 [15]）[pdf:p5 III.B]，V.B 误引 IV.B [pdf:p6 V.B]；(4) (28) 后印 A_on=−(R+R_on)C=−33003.33（漏倒数）[pdf:p7 Eq.(28)]；(5) (A6) 述箭头实为下划线标 (I−A_m1Δt/2)⁻¹，(A9)–(A10) 换下标 k+1、末句印 c₃c₁（实 c₃c₂）[pdf:p9 Eq.(A6)–(A10)]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产索引 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| p1 | [pdf:p1 Fig.1] | 元数据、摘要、引言；Fig. 1 线性插值 | 核对元数据、DOI 与插值定义 |
| p2 | [pdf:p2 Fig.2–3] | Fig. 2 电感电压跳变；Fig. 3 开关流程 | 核对商用软件策略映射 |
| p3 | [pdf:p3 Eq.(1)–(8)] | 导览尾；II 状态空间、无源性与 CQLF | 复核 LSPSC 定义与节号微差 |
| p4 | [pdf:p4 Eq.(9)–(18)] | III.A–B 梯形法、插值阵与耗散证明 | 核对负定放缩与式 (15) |
| p5 | [pdf:p5 Eq.(19)–(22)] | III.C 回网格；IV CDA 与 k=0.5 抑振 | 查证重同步同构、CDA 与 BE |
| p6 | [pdf:p6 Fig.4] | V 导数跳变与重初始化；Fig. 4 轨迹 | 核对错用历史阵与网格跳 |
| p7 | [pdf:p7 Fig.5] | VI.A–C FIRST/外推；Fig. 5 RC 与脉冲 | 取正文未列 R、C 与式 (28) |
| p8 | [pdf:p8 Fig.6–8] | VI.C 86/87 μs 判据；Fig. 6–8 波形；结论 | 核验 86 μs 振荡与 87 μs 发散 |
| p9 | [pdf:p9 Eq.(A1)–(A10)] | Appendix 瞬时解插值交换律重组与界 | 核查瞬时解插值稳定推导 |
| p10 | [pdf:p10 Refs 1–22] | 22 篇参考文献及三位作者传记照片 | 追引 [15]–[16]、[17]、[18]、[9] |
