# Direct Interfacing of Dynamic Average Models of Line-Commutated Rectifier Circuits in Nodal Analysis EMTP-Type Solution

**作者**：Sina Chiniforoosh, Hamid Atighechi, Juri Jatskevich
**出处**：IEEE Transactions on Circuits and Systems—I: Regular Papers, Vol. 61, No. 6, pp. 1892–1902, June 2014
**年份**：2014
**DOI**：10.1109/tcsi.2013.2290830
**Zotero key**：H3W376GN
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：EMTP 节点求解（G·V_n = I_h）中，电网换相整流器开关模型反复改变拓扑，需更新重分解矩阵 G 并做开关插值 [pdf:p1–p2]。既有动态平均值模型（AVM）多在 qd 系写为状态空间与非线性受控源，难以直接并入 abc 相诺顿/戴维南网络；既有间接接口（IIAVM）靠一步延迟（t−Δt）解耦交直流侧，大步长下引发相移与振荡 [pdf:p1–p2] [pdf:p4–p5]。本文提出直接接口 AVM（DIAVM），导出标准诺顿/戴维南等值矩阵实现与 EMTP 外网联立求解 [pdf:p1] [pdf:p5–p7]。
- **方法机制**：
  1. **基准状态空间 AVM**：采用文献 [22] 三相六脉波 Mode 1（换相+导通两子区间）快平均模型并令触发角为零（二极管整流器），在 v̄_ds ≡ 0 的变流器 qd 系下以 ī_dc 为状态建立直流状态方程与非线性交流电流代数方程 [pdf:p3 Sec. II-A]。
  2. **梯形离散与 IIAVM**：隐式梯形法离散直流方程得诺顿电导 1/R_eq 与历史源 i_h,dc [pdf:p4 Sec. II-B]；IIAVM 用 t−Δt 解算受控源并做 abc↔qd 变换，每相并接稳定电阻 r_z 与补偿源 i_comp_x [pdf:p4–p5 Sec. II-C]。
  3. **步长内线性化与直接接口（DIAVM）**：在 t−Δt 对交流侧四个非线性项 f_1–f_4 求偏导线性化（令 S=(ī_dc/v̄_qs)|_{t−Δt}），代入离散直流方程消去 ī_dc [pdf:p5–p6 Sec. II-D]。借变流器角 φ_c 得任意 qd 系 3×3 矩阵 G_avm-qd [pdf:p6]；结合电源电角 θ_e 逆变换至物理 abc 相坐标，得 4×4 诺顿等值 G_avm-abc·V_n = I_br − I_h-abc，左乘逆矩阵得四端口戴维南等值 [pdf:p6–p7]。阻抗偏角小时 φ_c 可用电源同步角近似，高精度需求时可用预测-校正算法 [pdf:p7]。
- **精确边界条件**：
  - **已验证范围**：单套三相六脉波前端二极管整流器（无直流电容），零初值上电与两次负载阶跃（0–0.06 s）；50 μs 对比 PSCAD/EMTDC 详细开关模型，500/1000 μs 以 50 μs DIAVM 为参考对比 IIAVM 与 DIAVM 波形 [pdf:p7–p9]。
  - **显式前置条件**：连续导通 Mode 1、触发角为零、频带低于纹波频率（60 Hz 六脉波为 360 Hz）；戴维南形式需 G_avm-abc 可逆，矩阵元素随 S 与电角时变 [pdf:p1] [pdf:p3] [pdf:p5–p7]。
  - **本文未涵盖或未报告**：无硬件样机实测（Sec. IV 明确聚焦电路理论接口而非硬件新模型）[pdf:p8–p9]；未含非零触发角晶闸管、DCM、多重换相重叠、三相不平衡及多变流器网算例；未报告误差数值（RMSE/相移量）、CPU 耗时、加速比、矩阵更新/求逆开销及超 1000 μs 稳定极限；未给出 φ_c 预测-校正公式，未披露 Sec. III 所选 φ_c 方式 [pdf:p7–p9]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿微差注记（上划线示快平均）
- **基准 AVM**：dī_dc/dt = [(3√3/π)v̄_qs − (r_dc + 3L_ac·ω_e/π)ī_dc − v̄_C]/(L_dc + 2L_ac)；μ = cos⁻¹(1 − (√2·L_ac·ω_e/√3)(ī_dc/v̄_qs))；ī_qs = (−2/π)L_ac·ω_e(ī_dc²/v̄_qs) + (2√3/π)ī_dc；ī_ds = (√3/π)ī_dc·sinμ − [3/(2πL_ac·ω_e)]v̄_qs(sinμ − μ) [pdf:p3 Eqs. (2), (8), (13)–(14)]。
- **离散与 IIAVM**：ī_dc = [(3√3/π)v̄_qs − v̄_C]/R_eq + i_h,dc，R_eq = R_rec + 2L_rec/Δt，R_rec = r_dc + 3L_ac·ω_e/π，L_rec = L_dc + 2L_ac [pdf:p4 Eqs. (17)–(20)]；IIAVM 接口 r_z = 2L_avm/Δt，L_avm = 0.06(L_ac + 0.05L_dc)，i_comp_x(t) = V_x(t−Δt)/r_z [pdf:p5 Eqs. (23)–(25)]。
- **DIAVM 直接接口**：线性化得 ī_qs = A·v̄_qs + B·ī_dc、ī_ds = C·v̄_qs + D·ī_dc [pdf:p5–p6 Eqs. (35)–(39)]，代入直流方程消元得 A'–D' 及 i_h,q, i_h,d [pdf:p6 Eqs. (40)–(43)]；任意 qd 系为 3×3 矩阵 G_avm-qd·V_n = I_br − I_h-qd [pdf:p6 Eqs. (45)–(48)]；物理 abc 相（θ_1 = θ_e − φ_c，θ_{2,3} = θ_1 ∓ 2π/3）为 4×4 诺顿等值 G_avm-abc·V_n = I_br − I_h-abc 与戴维南等值 V_n = G_avm-abc⁻¹·I_br − e_h-abc（V_n = [v̄_C, v_as, v_bs, v_cs]ᵀ，I_br = [ī_dc, i_a, i_b, i_c]ᵀ，逐元式见原文）[pdf:p6–p7 Eqs. (49)–(61)]。
- **原稿微差注记**：(1) Eq. (8) 印为 √2·L_ac·ω_e/√3 [pdf:p3]，而 Eqs. (32)–(34)、(38)–(39) 根号项 √(−S² + √3·S/(L_ac·ω_e)) 及分子对应 2/√3 [pdf:p5–p6]；(2) 方程写 v̄_C，Fig. 3–4 与 Fig. 8–10 标 v̄_dc/v_dc（算例 `w/o dc C`）；Fig. 2 标 (r_th,L_th)、(r_ac,L_ac) 及合并 (r_s,L_s)，Eqs. (2)–(14) 写作 L_ac；负载在 Fig. 2 记 R_L、Sec. III 记 R_load [pdf:p3–p4] [pdf:p7–p9]。

### 算例参数与验证结果表
| 项目 / 步长 | 配置、对比模型与参考基准 | 原文结论（未报告定量误差与耗时） | 依据 |
|---|---|---|---|
| 算例与平台 | V_rms=208 V（未注线/相）、f_e=60 Hz、r_th=r_ac=0.05 Ω、L_th=45 μH、L_ac=50 μH、r_dc=0.5 Ω、L_dc=1.33 mH、无电容；Detailed：PSCAD/EMTDC，AVM：MATLAB EMTP 求解 | 零初值合闸；0.02 s 时 R_load 2→1 Ω，0.04 s 回 2 Ω（0–0.06 s） | [pdf:p7] [pdf:p9] |
| 50 μs | Detailed、IIAVM、DIAVM；观测 i_dc, v_dc, i_as | 两 AVM 均收敛且与详细开关模型平均轨迹吻合，曲线重合 | [pdf:p7–p8 Fig. 8] |
| 500 μs | IIAVM、DIAVM；Ref 为 50 μs DIAVM；含 v_dc, i_as 放大 | IIAVM 精度退化且 i_as 现明显相移；DIAVM 紧贴 Ref | [pdf:p7–p8 Fig. 9–10] |
| 1000 μs | IIAVM、DIAVM；Ref 为 50 μs DIAVM；观测 i_as 全景与放大 | IIAVM 相移进一步增大；DIAVM 无相移且落于 Ref 上 | [pdf:p7–p8 Fig. 11] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 标题、摘要、Sec. I 前 | 题名、作者、出处、DOI；EMTP 开关开销与 AVM 频带（60/360 Hz） | 核对元数据与引言 |
| [pdf:p2] | Sec. I 后、II；Fig. 1、Eq. (1) | 嵌入开关 Fig. 1(a) 与外接 AVM Fig. 1(b)；三项贡献；Eq. (1) | 查架构对比与贡献 |
| [pdf:p3] | Sec. II-A；Fig. 2–3、Eqs. (2)–(14) | 整流器 Fig. 2、AVM 电路 Fig. 3；Mode 1 方程与 Eq. (8) | 复现 AVM 与 Eq. (8) |
| [pdf:p4] | Sec. II-B、II-C 前；Fig. 4、Eqs. (15)–(22) | 离散电路 Fig. 4、方程 (17)–(21)；IIAVM 延迟解耦与 Eq. (22) | 核对历史源与 IIAVM |
| [pdf:p5] | Sec. II-C 后、II-D 前；Fig. 5、Eqs. (23)–(36) | IIAVM 电路 Fig. 5 及 Eqs. (23)–(25)；DIAVM 线性化 Eqs. (26)–(36) | 核对 r_z 与偏导系数 |
| [pdf:p6] | Sec. II-D 中；Fig. 6、Eqs. (37)–(50) | 系数 A–D, A'–D'；qd 接口 Fig. 6 与 3×3 矩阵 (45)–(48) | 核对 qd 接口矩阵 |
| [pdf:p7] | Sec. II-D 后、III；Fig. 7、Eqs. (51)–(61) | abc 4×4 诺顿/戴维南 Eqs. (51)–(61) 与 Fig. 7；φ_c；仿真设置 | 复现 abc 矩阵代码 |
| [pdf:p8] | Sec. III 尾、IV 开篇；Fig. 8–11 | 50 μs Fig. 8、500 μs Fig. 9–10、1000 μs Fig. 11 波形对比 | 目视判读相移精度 |
| [pdf:p9] | Sec. IV、V、Appendix、Refs [1]–[11] | 电路理论接口定位（非硬件新模型）、动态相量评述；Appendix 参数 | 核对参数与边界 |
| [pdf:p10] | Refs [12]–[46]、前两位作者简介 | 文献 [12]–[46]（前作 [38] 与 Task Force）及前两位作者简介 | 追溯前作与接口文献 |
| [pdf:p11] | Ref [47] 尾、第三作者简介 | 文献 [47] 尾与 J. Jatskevich 履历（UBC 教授、Task Force 主席） | 确认尾页与背景 |
