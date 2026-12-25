# Multivariable Droop Control of Synchronous Current Converters in Weak Grids/Microgrids With Decoupled dq-Axes Currents

**作者**：Mahdi Ashabani, Yasser A.-R. I. Mohamed, Mojtaba Mirsalim, and Mohammad Aghashabani
**出处**：IEEE Transactions on Smart Grid（Vol. 6, No. 4, pp. 1610–1620）
**年份**：2015
**DOI**：10.1109/tsg.2015.2392373
**Zotero key**：3EZ2PA2B
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：DG 经 VSC 接弱网/阻性微电网（SCR < 2、大功角、阻感相近 [pdf:p3 Table I]）时，有功/无功与 dq 电流强耦合，矢量控制输电受限（引 [19] 在 SCR=1 仅 0.4 p.u.）且 PLL 易失稳，SISO 功率同步或传统下垂存在稳态误差大、孤岛频差与重构问题 [pdf:p1–p3 Sec. I, II-A]。本文提出并/离网通用的多变量同步电流变流器控制，集成无 PLL 自同步、dq 解耦、限流与均分 [pdf:p1 Abstract]、[pdf:p2–p3 Sec. I]。

**方法机制**：
- **极坐标线性化与回路整形**：无滤波电容 RL 假设下，于 dq 轴绕 (δ₀, E₀) 线性化得 (Δδ, ΔE)ᵀ→(Δi_d, Δi_q)ᵀ 雅可比阵 G(s)=(sI−A)⁻¹B [pdf:p3–p4 Eqs. (4)–(15)]；设定对角开环 K(s)G(s) 反解 2×2 控制器 K(s)，由二阶功角通道、一阶幅值通道与互耦项 K₁₂、K₂₁ 解耦 [pdf:p4 Fig. 1, Eqs. (12), (16)–(19)]。
- **d 轴通道与虚拟同步机**：频率–功角–电流三环加 K_p/s 前限幅器（`Current limiter`）[pdf:p5 Fig. 2(a)]；核心等效摇摆方程，借阻尼/同步电流自同步，内部相角 θ 直驱 abc→dq 变换（初始同步后无 PLL）[pdf:p5 Eqs. (20)–(24)]、[pdf:p6 Sec. III]；稳态实现角度–频率协同下垂与孤岛 60 Hz 恒频均分，前馈 K_ff 直接调角 [pdf:p5–p6 Eqs. (25)–(26)]。
- **q 轴通道与混合下垂**：一阶低通加前馈 K_qp，并/离网均保留 E–i_q 下垂；互耦支路将 i_q 引入功角、i_d 引入幅值，输出 E·sin(θ̃) 至 PWM [pdf:p5 Fig. 2(a)]、[pdf:p6 Eqs. (27)–(31)]。

- **验证与假设**：仅 MATLAB/Simulink 仿真（两台 7 MW VSC），无实物或实时硬件实验 [pdf:p6–p9 Sec. III]；假设无滤波电容（高功率或已阻尼谐振）[pdf:p3 Sec. II-A]、[pdf:p6 Sec. II-C]，直流母线为理想恒压源，主网无穷大 [pdf:p6–p7 Fig. 3, Sec. III]，a_ij/b_ij 依赖标称 (δ₀, E₀, R, L) [pdf:p4 Eq. (19)]；初始预同步未详述，FRT 仅仿三相短路（单相引 [26]），重合闸假设故障已清 [pdf:p7–p9 Sec. III-B–C]。
- **未报告项**：ω_s、PWM/主电路模型、直流电压、Simulink 求解器与步长、限幅阈值、(δ₀, E₀)、K_ff 与 a_ij/b_ij 数值、负荷无功/阻抗模型 [pdf:p6–p7 Sec. III, Table II]；核心基线 [pdf:p5 Fig. 2(b)] 对比仅见工况 A [pdf:p7–p9 Figs. 4–7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式

| 定位 | 关键表达式（按原文） | 说明 |
|---|---|---|
| [pdf:p4 Eqs. (8)–(9), (14)] | L·dΔi_d/dt=−E₀sinδ₀Δδ+cosδ₀ΔE−RΔi_d+ω₀LΔi_q；L·dΔi_q/dt=E₀cosδ₀Δδ+sinδ₀ΔE−RΔi_q−ω₀LΔi_d | G=(sI−A)⁻¹B（Eq. (14) 印刷 B 缺 1/L） |
| [pdf:p4 Eqs. (16)–(19)] | K(s)G(s)=diag(−K_p/(s²+2ξω_ns+ω_n²), −K_q/(s+ω_q))；K₁ⱼ=−K_p(a₁ⱼs+b₁ⱼ)/(s²+2ξω_ns+ω_n²)，K₂ⱼ=−K_q(a₂ⱼs+b₂ⱼ)/(s+ω_q) | a_ij,b_ij 由 (δ₀,E₀,R,L,ω₀) 定（Eq. (19)(g)–(h) 误印 a₁₂,b₁₂，实为 a₂₂,b₂₂） |
| [pdf:p5 Eqs. (20), (23)–(26)] | Δδ₁/Δi_d=−K_p/(s²+K_pK_dK_fs+K_pK_d)；i_d=i_d-set+K_fK_d(ω_set−ω)−K_dδ₁；K_ff=a₁₁/b₁₁ | ω_n=√(K_pK_d)，ξ=0.5K_f√(K_pK_d)，K_p∝1/J；阻尼/同步 −K_fK_dΔω、−K_dΔδ |
| [pdf:p6 Eqs. (27)–(31)] | ΔE₁/Δi_q=−K_q/(s+ω_q)（ω_q=K_qK_v）；i_q=K_v(E_set−E)；K_v=Δi_q-max/ΔE_max；K_qp=(a₂₂/b₂₂)K_q | n=1/K_v（Eq. (29) 写 E₁=E₁⁰−ni_q，E₁⁰=K_vE_set） |
| [pdf:p7 Eq. (32)] | SCR=S_SC/rated dc power，S_SC=E₀²/Z | 计及本地负荷表征微电网总容量 |

### 系统与控制器参数（含页图补提 Table I/II）

- **电缆 60 Hz 阻抗 [pdf:p3 Table I]**：40/185/240/400 mm² 电阻 0.494/0.130/0.099/0.065 Ω/km；600–1000 V 电抗 0.106/0.097/0.095/0.093 Ω/km，15 kV 电抗 0.160/0.140/0.130/0.120 Ω/km。
- **两机电路 [pdf:p6 Fig. 3]、[pdf:p7 Sec. III]**：DG1/DG2 各 7 MW、4140 V（线 rms），RL 滤波 0.1+j0.1885 Ω（0.5 mH），本地负荷 2.5/1.5 MW，经 4.14/13.8 kV 变压器（0.165+j0.61 Ω）接线路；DG1 单回 30+j30 Ω（SCR=1），DG2 双回并联（各 30+j30 Ω，等效 15+j15 Ω，SCR=1.5），经 6 MW 公共负荷连无穷大电网。
- **控制器参数（DG1/DG2 同值）[pdf:p7 Table II]**：K_f=1，K_d=30，K_p=1，K_v=30，K_q=20，K_qp=12（其余未单列）。

### 四工况仿真量化结果

| 工况 | 对比 | 原文定量结果 | 证据页 |
|---|---|---|---|
| **A. 并网阶跃**：i_dset 0.5 s 350→1300 A，后降 1000 A（文 1 s，Fig. 4 示 1.2 s） | 多变量 vs. 核心 [pdf:p5 Fig. 2(b)] | 1300 A 误差 ~0.3% vs. 3.3%；多变量上升 <0.2 s 无超调，核心振荡超调 ~200 A；1000 A 误差 0.5% vs. 2% | [pdf:p7 Sec. III-A, Fig. 4] |
| **B. 故障穿越**：1.84 s DG2 Line 2 末端三相短路，0.16 s 切除（阻抗加倍） | 仅多变量 | 限流于额定值；切除后 0.15 s 收敛；DG2 本地电压 3410→3260 V，满足风电 FRT（0.15 s >0.4 p.u.、0.7 s >0.7 p.u.）[32] | [pdf:p7–p8 Sec. III-B, Fig. 5] |
| **C. 扰动与重合闸**：2.5 s 电网相角 −20°；3.0 s 重合 Line 2 | 仅多变量 | 无 PLL 再同步；i_d2 突变 205 A，频跌 3.5 rad/s，i_q 几乎无扰；3 s 重合致 i_q 明显变化，暂态 <0.3 s 收敛 | [pdf:p8–p9 Sec. III-C, Fig. 6] |
| **D. 意外离网**：4 s 断主网，无孤岛检测与重构 | 仅多变量 | 无切负荷；孤岛 i_d 为 890/885 A（误差 <0.4%），有功 4.66/4.7 MW；频跳 ~3 rad/s（<0.5 Hz），约 2 s 恢复 377 rad/s（60 Hz） | [pdf:p9 Sec. III-D, Fig. 7] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容与回查提示 |
|---|---|---|
| [pdf:p1] | 摘要、Nomenclature、Sec. I | 作者单位、DOI 与符号表（含 Δi_q-max、ΔE_max 前缀） |
| [pdf:p2] | Sec. I（续） | 弱网四类难题、综述与 [25] 差异 |
| [pdf:p3] | **Table I**、Sec. II-A、Eqs. (1)–(5) | 嵌入图 Table I（电缆阻抗）、协同下垂与空间相量模型（必看 Table I） |
| [pdf:p4] | **Fig. 1**、Eqs. (6)–(19)、Sec. II-B | 反馈框图 Fig. 1、dq 线性化与 K(s)（必看 Fig. 1 与 Eq. (14)/(19)） |
| [pdf:p5] | **Fig. 2(a)(b)**、Sec. II-B、Eqs. (20)–(26) | 多变量/核心框图、摇摆类比与阻尼/同步电流（必看极性、限幅、互耦） |
| [pdf:p6] | Sec. II-C、Eqs. (27)–(31)、**Fig. 3**、Sec. III | q 轴通道、无电容说明与两机电路 Fig. 3（必看变压器与负荷节点） |
| [pdf:p7] | **Table II**、Eq. (32)、Sec. III-A、**Fig. 4** | 嵌入图 Table II、SCR 与阶跃波形（必看 Table II 与 1.2 s 阶跃） |
| [pdf:p8] | **Fig. 5**、Sec. III-B、**Fig. 6**、Sec. III-C | 三相短路 FRT 与 −20° 扰动/重合闸（必看限流与 i_q 解耦） |
| [pdf:p9] | **Fig. 7**、Sec. III-C/D、Sec. IV、Refs [1]–[2] | 离网与孤岛波形（i_d、有功、频率）及结论（必看暂态与恢复） |
| [pdf:p10–p11] | Refs [3]–[32]、作者简介 | 参考文献（含 [25]–[27] 及标准）与作者履历 |
