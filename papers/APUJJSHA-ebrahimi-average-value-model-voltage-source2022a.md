# Average-Value Model for Voltage-Source Converters With Direct Interfacing in EMTP-Type Solution

**作者**：Seyyedmilad Ebrahimi, Juri Jatskevich
**出处**：IEEE Transactions on Energy Conversion, Vol. 38, No. 3, pp. 2231–2234, Sep. 2023（Early Access: Nov. 2022；Letter, PESL-00167-2022）
**年份**：2023
**DOI**：10.1109/tec.2022.3220085
**Zotero key**：APUJJSHA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模 VSC 系统 EMT/EMTP 仿真中，详细开关模型需极小步长；采用平均化模型（AVM）虽略去开关细节，但 PSCAD 等 EMTP 程序常规受控源非迭代接口（间接接口，IDI-AVM）在外部网络与受控源间存在 1 步延迟，大步长下引发数值误差甚至失稳 [pdf:p1–p2 Sec. I–II-A]。

### 方法机制
本文在前作基于查找表的 LCC 直接接口 AVM [4] 基础上，面向解析型 VSC AVM [3] 提出无需查找表、兼顾整流与逆变模式的直接接口 AVM（DI-AVM）[pdf:p1 Sec. I]：
1. **解析关联与直流补偿**：在同步旋转 qd 系下建立直流均值与交流基波量的解析关系，直流侧并联缓冲电阻 Rx 及补偿电流源 icomp(t) = v̄dc(t - Δt)/Rx [pdf:p2 Fig. 2, Eqs. (1)–(5)]。
2. **qd 线性阻抗重构**：代换交直流关系并利用三角恒等式消去开方与反三角函数，得 3×3 线性阻抗阵 Z_VSC^(qd,dc) 及仅依赖上一步直流电压的历史电压项 e_h,VSC^(qd,dc) [pdf:p2 Eqs. (6)–(10)]。
3. **abc–dc 节点联立求解**：经 Park 逆变换得 4×4 端口阻抗阵并求逆化为节点电导形式 G_VSC^(abc,dc)·V = I + i_h,VSC^(abc,dc)，并入全局网络节点方程非迭代同步求解，消除人为一步延迟 [pdf:p3 Fig. 3, Eqs. (13), (17)–(19)]。
4. **无历史项简化形态**：若令 icomp = 0，则历史项为零，DI-AVM 退化为纯阻抗阵（Rx 未补偿），会在交直流变量产生稳态误差，增大 Rx 可减小该误差 [pdf:p3 Sec. II-B]。

### 精确边界条件
- **已验证范围**：单台两电平 SPWM VSC（1620 Hz）交直流系统（代表 HVDC Light 整流/逆变侧）；t = 50 ms 由整流 200 MW（δ = -25°, M = 0.5）阶跃至逆变 240 MW（δ = 25°, M = 0.7）；步长覆盖 1–1000 μs 误差曲线及 10/1000 μs 波形对照 [pdf:p1 Fig. 1] [pdf:p3–p4 Sec. III]。
- **显式前置条件**：AVM 仅适用于慢于开关频率的动态 [pdf:p1 Sec. I]；交流侧为对称三相戴维南等效电路，电压相对中性点定义，仅含基波与直流均值 [pdf:p1 Fig. 1, Sec. II]；节点构造以端口阻抗阵可逆为前提，且电导阵与历史源每步随 (θs, δ, M) 更新 [pdf:p3 Eqs. (18)–(19)]。
- **本文未涵盖或未报告**：未报告算例仿真软件、数值积分格式及详细开关模型（Fig. 4）步长 [pdf:p3 Sec. III]；未单列 DI-AVM 算例所用 Rx 值及选取准则（仅带缓冲 IDI-AVM 注明 Rx = 10 Ω），未给出 icomp = 0 变体曲线 [pdf:p3–p4 Sec. II-B, III]；未报告运行耗时、加速比、每步矩阵重构开销或实时硬件实测执行时间 [pdf:p4 Table I]；算例为 M, δ 开环阶跃，未涵盖闭环控制/PLL 动态、多换流器/多电平拓扑、不对称故障及过调制工况 [pdf:p1 Sec. II] [pdf:p3 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **IDI-AVM 与缓冲补偿** [pdf:p2 Eqs. (1)–(5)]：
  `v_abc^1 = K(θs)^(-1) v̄_qd`，`v̄_qd = (1/2) M [cosδ, sinδ]^T v̄_dc`；
  `ī'_dc = (3/4) M cosφ ||ī_qd||`，`ī_qd = K(θs) i_abc^1`，`φ = atan(ī_d/ī_q) - δ`；
  `v̄_dc = Rx (ī'_dc + icomp - ī_dc)`，`icomp(t) = v̄_dc(t - Δt)/Rx`。
- **qd 线性阻抗矩阵与历史项** [pdf:p2 Eqs. (6)–(10)]：
  `[v̄_qd; v̄_dc] = Z_VSC^(qd,dc) [ī_qd; ī_dc] + e_h,VSC^(qd,dc)`，其中 `e_h^qd = (1/2) M [cosδ, sinδ]^T v̄_dc(t - Δt)`，`e_h^dc = v̄_dc(t - Δt)`；分块阵 `Z_VSC^(qd,dc) = [Z_qd, Z_qd,dc; -Z_dc,qd, -Z_dc,dc]` 的 3×3 显式元素按行为：
  - 行 1：`(3/8) M^2 Rx cos^2(δ)`、`(3/16) M^2 Rx sin(2δ)`、`-(1/2) M Rx cos(δ)`
  - 行 2：`(3/16) M^2 Rx sin(2δ)`、`(3/8) M^2 Rx sin^2(δ)`、`-(1/2) M Rx sin(δ)`
  - 行 3：`(3/4) M Rx cos(δ)`、`(3/4) M Rx sin(δ)`、`-Rx`
- **abc–dc 端口变换与节点电导形式** [pdf:p2–p3 Eqs. (11)–(19)]：
  记 `c(α) = [cosα, cos(α-2π/3), cos(α+2π/3)]^T`，则 `Z_VSC^(abc,dc) = [Z_abc, Z_abc,dc; -Z_dc,abc, -Z_dc,dc]`，其中 `Z_abc = K(θs)^(-1) Z_qd K(θs) = (1/8) M^2 Rx (A0 + A2)`（`A0` 对角 1、非对角 -0.5；`A2` 为含 `cos(2θs - 2δ + k·2π/3)` 的对称阵 [pdf:p3 Eq. (13)]），`Z_abc,dc = -(1/2) M Rx c(θs - δ)`，`Z_dc,abc = -(1/2) M Rx c(θs - δ)^T`，`e_h^abc = (1/2) M c(θs - δ) v̄_dc(t - Δt)`。节点电导方程为：
  `G_VSC^(abc,dc) [v_abc^1; v̄_dc] = [i_abc^1; ī_dc] + i_h,VSC^(abc,dc)`，其中 `G_VSC^(abc,dc) = (Z_VSC^(abc,dc))^(-1)`，`i_h,VSC^(abc,dc) = G_VSC^(abc,dc) e_h,VSC^(abc,dc)` [pdf:p3 Eqs. (18)–(19)]。

### 实验配置
- **系统参数** [pdf:p1 Fig. 1] [pdf:p4 Appendix]：`|e_abc|_line^rms = 100 kV`，`fe = 60 Hz`，`rac = 1.5 Ω`，`Lac = 37.14 mH`，`rdc = 5.99 Ω`，`Ldc = 84 mH`，`Cdc = 74.25 μF`，`Edc = 200 kV`。
- **模型与工况** [pdf:p3–p4 Sec. III]：两电平 SPWM 开关模型（1620 Hz，步长未报告）；Reference AVM（IDI-AVM，0.1 μs）；IDI-AVM（无缓冲及 Rx = 10 Ω 补偿缓冲）；Proposed DI-AVM（Rx 未单列）。初态整流 200 MW（δ = -25°, M = 0.5），t = 50 ms 阶跃至逆变 240 MW（δ = 25°, M = 0.7）。

### 核心量化表

**表 1：不同换流器模型最大可用步长量级（据源 PDF p4 Table I 视觉还原）** [pdf:p4 Table I]

| 换流器类型 / 模型 | 不启用开关插值 | 启用开关插值 | 对应系统 |
| :--- | :--- | :--- | :--- |
| VSC 开关模型 | Δt < 0.01 μs | Δt ~ 20–50 μs | 本文 VSC 系统 |
| LCC 开关模型 | Δt < 0.5 μs | Δt ~ 100–150 μs | 前作 [4] LCC 系统 |
| VSC/LCC 的 IDI-AVM | Δt ~ 200–250 μs | 无需插值（No interpolation needed） | 本文与前作 [4] |
| VSC/LCC 的 DI-AVM | Δt ~ 1000–2000 μs | 无需插值（No interpolation needed） | 本文与前作 [4] |

**表 2：暂态波形与 2-范数误差验证摘要** [pdf:p3–p4 Figs. 4–6]

| 图号 | 对比模型与步长 | 核心观测 |
| :--- | :--- | :--- |
| Fig. 4 [pdf:p3] | 开关模型（步长未报告）；Ref AVM（0.1 μs）；IDI/DI-AVM（10 μs） | 10 μs 下三组 AVM 重合，准确跟踪直流均值与交流基波分量 |
| Fig. 5 [pdf:p4] | (I) Ref AVM（0.1 μs）；(II) 无缓冲 IDI（400 μs）；(III) 带缓冲 IDI（Rx=10 Ω, 1000 μs）；(IV) DI-AVM（1000 μs） | 无缓冲 IDI 在 400 μs 畸变/失稳；带缓冲 IDI 在 1000 μs 稳定但暂态失真；DI-AVM 在 1000 μs 稳定且紧贴参考曲线 |
| Fig. 6 [pdf:p4] | Δt ∈ [1, 1000] μs 电流 2-范数误差（%）：(I) 无缓冲 IDI；(II) 带缓冲 IDI；(III) DI-AVM | 无缓冲 IDI 逾数百微秒误差超 10% 并中断；带缓冲 IDI 过 10 μs 急增、100–300 μs 间逾 10%；DI-AVM 全程远低于 5% 线（未列数值点） |

> **原稿口径注记**：① Fig. 5 与 Fig. 6 罗马数字映射不同（Fig. 5 的 (I) 为 Ref、(IV) 为 DI-AVM；Fig. 6 的 (I) 为无缓冲 IDI、(III) 为 DI-AVM）[pdf:p4 Figs. 5–6]；② 源 PDF 文本层缺失 p4 Table I 全部单元格，表 1 据 p4 原图还原 [pdf:p4 Table I]；③ 式 (15) 左侧写作 (2/3) K(θs)^(-1) Z_dc,qd 而右侧为 1×3 行向量转置，且式 (9)/(12) 分块带负号，复现时须联查式 (9)(12)(15) 核对符号与维度 [pdf:p2 Eqs. (9), (12), (15)]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 展示内容与关键证据 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1 首页] | 题名/作者/摘要、Sec. I–II、**Fig. 1** | 两电平 VSC 交直流一次图（戴维南源、PLL、控制器、直流支路）；一步延迟界定与相对 LCC [4] 的解析化定位 | 核对正式卷期与在线出版年份差异、一次拓扑与变量正方向 |
| [pdf:p2 Sec. II] | Sec. II-A/B、**Fig. 2**、**Eqs. (1)–(12), (14)–(16)** | 常规 IDI-AVM 框图（含 Rx/icomp 补偿支路）；qd 与 abc–dc 阻抗及历史电压推导（含 Eq. (9) 线性化结果） | 复现解析推导、核对 Eq. (9)(12)(15) 符号与转置维度 |
| [pdf:p3 Sec. III] | Sec. II-B/III、**Fig. 3**、**Fig. 4**、**Eqs. (13), (17)–(19)** | DI-AVM 耦合电导与历史电流源接口图；通栏 Z_abc 式 (13) 与节点式 (18)–(19)；无历史项讨论；10 μs 四通道暂态图 | 核对 DI-AVM 信号流、查验式 (13) 矩阵元与小步长吻合度 |
| [pdf:p4 Table I] | Sec. III–IV、Appendix、Refs、**Fig. 5**、**Fig. 6**、**Table I** | 大步长暂态波形（含放大插图）；1–1000 μs 2-范数误差曲线；VSC/LCC 最大步长表（文本层缺失）；系统参数与 7 篇文献 | 直读 Table I 单元格、评估大步长误差曲线、提取 Appendix 参数 |
