# Admittance-Based Modeling for Electromagnetic Transient and Stability Analysis of Power-Electronic-Based Energy Conversion Systems

**作者**：Taleb Vahabzadeh, Arash Safavizadeh, Seyyedmilad Ebrahimi, Juri Jatskevich
**出处**：IEEE Transactions on Energy Conversion, Vol. 39, No. 3, pp. 1879–1890
**年份**：2024
**DOI**：10.1109/tec.2024.3373794
**Zotero key**：2HRFCGK4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含高比例电压源型变流器（VSC）的新能源系统在传统节点分析型电磁暂态程序（EMTP，如 PSCAD、RTDS）中存在三类瓶颈 [pdf:p1–p2 Sec. I]：详细开关模型受离散事件与插值限制，步长须 <5 μs 且计算极慢 [pdf:p1] [pdf:p8–p9 Table II–III]；经典动态平均值模型（AVM）经受控源接入非迭代 EMTP，引入一步长接口延迟（含控制延迟），可用步长限于 10–50 μs 且保留大量内部节点 [pdf:p1–p2]；直接接口 AVM（DI-AVM）虽消延迟但引入时变电导矩阵且不减节点，文献 [32] 导纳法仅适用于 MATLAB 状态空间而非 EMTP 节点方程 [pdf:p2]。此外，频域阻抗稳定性分析需另从时域仿真提取运行点 [pdf:p2]。

### 方法机制
本文提出面向 EMTP 的导纳建模方法（ABM-EMTP），将整个 VSC 子系统（AVM、LCL 滤波器与 PR 电流环）压缩为 PCC 处仅 3 节点的诺顿等效电路，并兼顾频域稳定性分析 [pdf:p2–p6 Sec. I–IV]：
1. **拉氏域导纳矩阵**：针对两电平跟网型 SPWM-VSC、LCL 滤波器及静止 αβ 系 PR 电流控制器，推导 5 阶连续传递函数 A(s)、B(s)，建立输出电流 i_2,αβ 对 PCC 电压 v_PCC,αβ 与电流参考 i_2,αβ^ref 的线性关系 [pdf:p2–p3 Sec. II]。
2. **梯形法离散与诺顿嵌入**：以 s=(2/Δt)(z-1)/(z+1) 离散化 A(s)、B(s) 并逆 Z 变换为常值电导矩阵 G_αβ^ABM 与历史电流项 h_αβ^ABM(t) [pdf:p3–p4 Sec. III-A]。针对非线性功率外环电流参考，用三点平滑线性预测器估计当前步 ĩ_2,αβ^ref(t) 避免迭代与单步硬延迟 [pdf:p4 Eq. (18)–(20)]。经 Clarke 伪逆转回 abc 系后形成 3 节点耦合电阻与受控电流源诺顿电路，直接并入全网节点方程 G·V(t)=h(t) 同步求解 [pdf:p4–p5 Sec. III-A–B]。
3. **复 αβ 域稳定性分析**：利用时域 EMTP 瞬时运行点，将功率参考线性化并转至复 αβ 系得 2×2 复导纳 Y_VSC,αβ^c(s)，同母线多台 VSC 矩阵相加聚合为 Y_load^c(s)，结合电网复阻抗 Z_grid,αβ^c(s) 构造回比矩阵 L(s)，由广义奈奎斯特判据（GNC）特征值裕度识别失稳及 2ω_0-ω 频率耦合振荡 [pdf:p5–p6 Sec. IV] [pdf:p9–p10 Sec. V-C]。

### 精确边界条件
- **已验证范围**：PSCAD v5 与 RTDS NovaCor（RSCAD v1.21，2 授权核）下 22 台两电平 VSC（16 台恒功率 DER 与 6 台恒功率负载 EL/CPL 经 RL 电缆汇至同一 PCC，对称电压源加并联 LC 电网）的 0.76 s 功率阶跃暂态与失稳算例；PSCAD 完成 1–500 μs 误差扫描与 5–400 μs 耗时基准，RTDS 测得最小/最大可运行步长；两运行点完成 GNC 特征值预测与 FFT 频谱对照 [pdf:p6–p10 Sec. V]。
- **显式前置条件**：两电平跟网型 SPWM 平均模型（不含开关纹波）；假设 DER 直流电容足够大、V_dc 恒定且直流侧解耦；三相对称电网；所有 DER 与 EL 共用同构 LCL 与 PR 电流环；GNC 限于运行点小信号线性化 [pdf:p2–p3] [pdf:p6]。
- **本文未涵盖或未报告**：未涉及直流母线动态、锁相环（PLL）动态、构网型（GFM）控制、三电平/MMC 拓扑、不平衡或故障限流工况及实物 HIL 测试；RTDS 核利用率原文未报告（文称 RTDS 不提供，改以最小/最大步长表征）[pdf:p9 Sec. V-B]；结论指出 EMTP 内自动频域稳定性分析尚待后续研究 [pdf:p10 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **αβ 域 5 阶导纳模型**：i_2,αβ = diag(A(s),A(s))·v_PCC,αβ + diag(B(s),B(s))·i_2,αβ^ref，A(s)=(∑n_vk·s^k)/(∑d_k·s^k)、B(s)=(∑n_ik·s^k)/(∑d_k·s^k)（k=0..5），系数由 LCL 与 PR 参数显式给出 [pdf:p3 Eq. (8)–(10)] [pdf:p10–p11 App. B]。
- **abc 域离散诺顿方程**：i_2,abc(t) = G_abc^ABM·v_PCC,abc(t) + h_abc^ABM(t)，常值电导矩阵 G_abc^ABM = (b_v0/3a_0)·[2,-1,-1; -1,2,-1; -1,-1,2]（逆变器方向下 G_αβ^ABM 为负），历史项 h_abc^ABM(t)=[T_αβ]†·h_αβ^ABM(t) 含前 5 步历史值及三点预测参考 ĩ_2,αβ^ref(t) = (5/4)i_2,αβ^ref(t-Δt) + (1/2)i_2,αβ^ref(t-2Δt) - (3/4)i_2,αβ^ref(t-3Δt) [pdf:p4 Eq. (12)–(23)] [pdf:p5 Eq. (24)]。
- **复 αβ 小信号导纳与多机 GNC**：Y_VSC,αβ^c(s) = [A(s), (K_α+jK_β)B(s); (K_α-jK_β)B(s-j2ω_0), A(s-j2ω_0)]，同母线多机聚合 Y_load^c(s)=∑Y_VSC,i^c(s)，特征方程 det[λI - Z_grid,αβ^c(s)Y_load^c(s)]=0 [pdf:p6 Eq. (29), (32)–(34)] [pdf:p11 App. D]。

### 实验与仿真配置
- **22-VSC 算例（Fig. 4）**：16 台 DER（额定 15 kVA）+ 6 台 EL/CPL（额定 45 kVA）经 4 条支路电缆（L_line=0.1 mH, r_line=10 mΩ）汇至 PCC；电网 400 V 线电压有效值、60 Hz，L_g=3 mH, r_g1=0.3 Ω, C_g=30 μF, r_g2=0.3 Ω；VSC 参数 V_dc=1 kV, L_1=1 mH, L_2=57 μH, C=30.7 μF, r_1=0.1 Ω, r_2=0.05 Ω, r_3=0.3 Ω, f_sw=10 kHz；PR 参数 k_p=0.4183, k_i=4600, ω_c=0.5 rad/s, ω_0=377 rad/s [pdf:p6–p7] [pdf:p11 App. F]。
- **暂态工况与平台**：初态 CPL 19 kW / 1 kVAR、DER 5 kW / 3 kVAR；t=0.1, 0.4, 0.7 s 阶跃增 CPL 7 kW、DER 2 kW，总长 0.76 s；参考解为 1 μs AVM，P_DER1 累计 2-范数误差算至 0.7 s [pdf:p6–p8 Sec. V-A]。离线 PSCAD v5（i5-11500 @ 2.70 GHz，C+Fortran 自定义）；实时 RTDS NovaCor（RSCAD v1.21，2 授权核，CBuilder 实现）[pdf:p6] [pdf:p8 Sec. V-B]。

### 核心量化表
| 模型 | 活动节点数 [pdf:p7 Table I] | 最大步长量级 [pdf:p8 Table II] | PSCAD 5 μs CPU/单步 [pdf:p9 Table III] | PSCAD 50 μs CPU/单步 [pdf:p9 Table III] | PSCAD 200 μs CPU/单步 [pdf:p9 Table III] | PSCAD 400 μs CPU/单步 [pdf:p9 Table III] | RTDS 最小/最大步长 [pdf:p9 Table IV] |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Detailed Switching | 191 | <5 μs | 1358.7 s / 8939 μs | Not Valid | Not Valid | Not Valid | 原文未报告 |
| Classical AVM | 147 | ~10–50 μs | 9.338 s / 61.43 μs | 1.091 s / 71.78 μs | Not Valid | Not Valid | 18.6 μs / 37 μs |
| Proposed ABM-EMTP | 15 | ~400–500 μs | 2.199 s / 14.47 μs | 0.222 s / 14.62 μs | 0.059 s / 15.52 μs | 0.032 s / 16.84 μs | 3.24 μs / 654 μs |

- **频域稳定性与 FFT 对照**：Case (I)（CPL 33 kW / DER 9 kW）-180° 频率 185.97 Hz（-12.6 dB）与 -65.97 Hz（-12.9 dB），正增益裕度稳定；Case (II)（CPL 40 kW / DER 11 kW）为 201.25 Hz（0.16 dB）与 -81.25 Hz（0.1 dB），负增益裕度失稳，满足 2×60-201.25=-81.25 Hz；时域 PCC 电压 FFT 峰值在 201.17 Hz 与 81.17 Hz [pdf:p9–p10 Fig. 10–11]。
- **原稿口径微差**：引言称加速高达 620 倍/6 倍、步长达 600 μs [pdf:p2]；实测表值对应 PSCAD 5 μs 较开关模型约 618 倍、较 AVM 约 4–5 倍，RTDS 最小步长降 5.7 倍，PSCAD ~1% 误差步长达 ~400 μs（Table II 标 ~400–500 μs），RTDS 最大步长 Table IV 为 654 μs vs. AVM 37 μs（正文写 ~650 μs vs. ~30 μs）[pdf:p8–p10]。正文 p8 末句与 p9 左栏误将 RTDS 表指为 Table III（实为 Table IV）；Fig. 7 图内 `See Fig. 7(a)/(b)` 实指 Fig. 8(a)/(b) [pdf:p8–p9]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 展示内容与关键证据 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 题录、摘要、Sec. I | 论文正式发表信息（IEEE TEC 2024）、摘要与详细开关/AVM 瓶颈 | 核对作者机构与发表信息 |
| [pdf:p2] | Sec. I 续、Sec. II、Eq. (1) | DI-AVM 与 [32] 对比、4 步流程与 3 条贡献声明、Clarke 变换 | 核对引言加速与步长声明口径 |
| [pdf:p3] | Fig. 1(a)–(c)、Eq. (2)–(11) | 并网 VSC 架构、电网 LC 阻抗、VSC-AVM+LCL+PR 框图与 5 阶导纳 | 核查一次电路与正方向约定 |
| [pdf:p4] | Fig. 2、Eq. (12)–(23) | 离散递推式、三点预测器 Eq. (19)、3 节点耦合电阻-电流源诺顿图 | 核查离散系数与负电导接口 |
| [pdf:p5] | Fig. 3、Eq. (24)–(26) | ABM-EMTP 流程图、节点矩阵嵌入 Eq. (24)、复 αβ 导纳变换 | 核查建模流程与矩阵嵌装 |
| [pdf:p6] | Eq. (27)–(34)、Sec. IV–V | 复导纳 Y_VSC,αβ^c、电网复阻抗、多机聚合与 22-VSC 假设 | 核查线性化推导与直流恒压假设 |
| [pdf:p7] | Fig. 4–6、Table I | 22-VSC 单线图、实验台照、节点数表（图嵌表）、5 μs 暂态波形 | 核查拓扑分组、Table I 与波形 |
| [pdf:p8] | Fig. 7–9、Table II | 50 μs 波形与放大图、P_DER1 2-范数误差曲线、步长量级表（图嵌表） | 对比 50 μs 误差与曲线拐点 |
| [pdf:p9] | Table III–IV、Sec. V-B–C | PSCAD 耗时表、RTDS 最小/最大步长表（均图嵌表）、Case (I)/(II) 设定 | 核对全部性能基准原始数值 |
| [pdf:p10] | Fig. 10–11、Sec. VI、App. A–B | 特征值伯德图、PCC 电压失稳 FFT 频谱、结论与 d_0–d_5 展开式 | 核对频域幅相裕度与 FFT 峰值 |
| [pdf:p11] | App. B–F、Ref. [1]–[17] | n_vk, n_ik（注：n_v2 原文写 -ω_0 L_1 C）、离散系数与全套算例参数 | 复现离散系数与 22-VSC 参数 |
| [pdf:p12] | Ref. [18]–[40]、作者简介 | 团队前期 DI-AVM/ABM 文献 [18], [20]–[22], [32] 与作者履历 | 追溯前期工作脉络与引文 |
