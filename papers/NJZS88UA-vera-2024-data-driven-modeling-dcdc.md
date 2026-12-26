# Data-Driven Modeling of DC–DC Power Converters

**作者**：Edgar D. Silva-Vera, Jesus E. Valdez-Resendiz, Gerardo Escobar, Daniel Guillen, Julio C. Rosas-Caro, Jose M. Sosa
**出处**：Electronics（MDPI, Vol. 13, No. 19, Art. 3890）
**年份**：2024
**DOI**：10.3390/electronics13193890
**Zotero key**：NJZS88UA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：20 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高阶/多级 DC–DC 变换器解析建模复杂 [pdf:p1–p2 Sec. 1]。文章对比了 SSAM、EHD、动态相量与 HSS 四类解析建模方法 [pdf:p3–p4 Sec. 2, Table 1]，提出一种黑箱数据驱动辨识方法：无需先验拓扑与器件参数，仅采占空比输入与电感电流/电容电压序列，构造离散线性状态空间模型 (A, B, C, D) [pdf:p1 Abstract]、[pdf:p2–p3 Sec. 1]、[pdf:p8 Sec. 4]。

**方法机制（核表示 + Hankel-SVD + Shift-and-Cut）** [pdf:p5–p8 Sec. 3, Fig. 1]：
1. **持续激励检验**：拼接输入 u（占空比 d）与输出 y 得 ω=[u; y]，按窗长 L=length(u)+N（N 为状态数）组建 Hankel 矩阵 H_L(u) 与 H_L(ω)；检验 H_L(u) 行满秩确认 L 阶持续激励，否则重采 [pdf:p5–p6 Fig. 1, Eq. (1)–(8)]。
2. **SVD 湮灭子提取**：将差分关系写为核表示 R(σ)ω=0，对 H_L(ω)=UΣV^T 作 SVD，取零奇异值对应左奇异块 U_2 得系数矩阵 R=[R_0,...,R_{L-1}] [pdf:p6–p7 Eq. (4)–(13)]。
3. **Shift-and-Cut 实现**：构造辅助状态 x_1..x_{L-1} 与递推方程，分块 R_i=[R'_i, R''_i]（R''_i 方阵），反解输出方程并组装 (A, B, C, D) [pdf:p7–p8 Eq. (14)–(21)]。

**验证范围、前提与未报告项**：
- **纯仿真验证**：仅在 PSIM 离线仿真中测试 LC 输入 Boost、SEPIC、二次 Buck 三拓扑 [pdf:p8–p17 Sec. 4–5]；无样机实测、闭环控制或嵌入式/FPGA 部署。
- **理想化前提**：以平均化模型为辨识与对比基准，排除开关纹波与小信号扰动 [pdf:p9–p10 Sec. 4]；量测假设无噪声，作者注明噪声将引入估计偏置、实际需信号调理 [pdf:p10 Sec. 4]。
- **工况与模式**：固定 V_in 与阻性负载，未测负载突变或输入扰动 [pdf:p8–p9 Sec. 4]；SEPIC 限 d≥0.5 维持升压模式 [pdf:p11–p12 Sec. 4.2]；仅二次 Buck 含电感寄生电阻，另两拓扑未报告 [pdf:p13 Sec. 4.3]。
- **阶次与瞬态**：Boost 由 4 阶降至 2 阶，初始振荡更强且收敛更慢 [pdf:p9–p11 Sec. 4.1]；SEPIC 与二次 Buck 隐藏状态增多起高频滤波作用，阶跃验证瞬态几乎被衰减、跳变瞬间误差峰达 10% [pdf:p12 Sec. 4.2]、[pdf:p15–p17 Sec. 5]。
- **未报告项与印刷差异**：未报告样本数 T、SVD 截断阈值、计算耗时、RMSE 归一化式、数值矩阵 (A,B,C,D) 及二次 Buck 中心占空比 [pdf:p5–p14 Sec. 3–4]。目视原页核出：Table 2 表题误作 quadratic boost（实为 Quadratic Buck）[pdf:p9 Table 2]、[pdf:p13 Sec. 4.3]；Fig. 6 实为 SEPIC 电路但图注误作 LCL boost [pdf:p11 Fig. 6]；4.2 节正文误写 I_{L1}=y_1 且多图下标作 I_{L2}, I_{L3}, V_{C2} [pdf:p11–p17 Fig. 7–17]；Fig. 5, 7, 8, 11–15, 17 横轴印为 Time [min]（0–0.5），与毫秒级激励及 Fig. 4, 10, 16 的 Time [s] 存在差异 [pdf:p10–p17 Fig. 4–17]。

## 2. 关键公式、实验配置与核心量化表

**核心公式与矩阵维度**：
- **核表示与 SVD**：(σf)(t):=f(t+1)，R(σ)ω=R_0ω+R_1σω+...+R_{L-1}σ^Lω=0；U^T H_L(ω)=[β; 0]，R=U_2（p×q，p=length(y), q=length(y)×L）[pdf:p6–p7 Eq. (6)–(14)]。
- **状态空间**：x(k+1)=Ax(k)+Bu(k)，y(k)=Cx(k)+Du(k) [pdf:p8 Eq. (19)]。A 为下移单位块伴随矩阵，末块列 [-A_0,...,-A_{L-2}]^T，A_i=-R''_i(R''_{L-1})^{-1}；B_i=A_i R'_{L-1}-R'_i（i=0..L-2）[pdf:p8 Eq. (20)]。输出 Eq. (18) 为 y=(R''_{L-1})^{-1}x_{L-1}-(R''_{L-1})^{-1}R'_{L-1}u，Eq. (21) 记 C=(R''_{L-1})^{-1}, D=(R''_{L-1})^{-1}R'_{L-1}（两式 D 符号原文未统一）[pdf:p8 Eq. (18), (21)]。
- **矩阵维度**：Boost A_{1d}(2×2) vs A_{1m}(4×4) [pdf:p10–p11 Eq. (22)–(23)]；SEPIC A_{2d}(9×9) vs A_{2m}(6×6) [pdf:p12 Eq. (24)–(25)]；二次 Buck A_{3d}(16×16) vs A_{3m}(7×7) [pdf:p13–p14 Eq. (26)–(27)]。

**PSIM 仿真配置（公共：V_in=200 V, R_L=22 Ω, 开关/辨识采样 100 kHz；阶跃验证 10 kHz, Δd=0.01/50 ms）** [pdf:p8–p15 Sec. 4–5, Table 2]

| 拓扑 | 无源参数（Table 2） | 寄生 | 观测 y | 辨识期 d 激励 |
|---|---|---|---|---|
| Boost | L_in=L_1=100 µH, C_in=C_1=10 µF | 未报告 | V_o, I_{L1} | 62.5 ms 指数变 0.4→0.55→0.4（5–9 kW）[pdf:p10 Sec. 4.1] |
| SEPIC | L_in=L_1=L_2=100 µH, C_in=4.7 µF, C_1=C_2=10 µF | 未报告 | V_o, I_{L1}, I_{L2} | 前 100 ms 恒 0.5，后每 100 ms 变 0.06 [pdf:p11–p12 Sec. 4.2] |
| Quad. Buck | L_in=L_1=1 mH, L_2=350 µH, C_in=C_1=C_2=10 µF | R_{Lx}=0.4 Ω | V_{C1}, V_o, I_{L1}, I_{L2} | 每 100 ms 指数变 Δd=±0.12（中心值未报告）[pdf:p13 Sec. 4.3] |

**核心定量表：物理 vs 数据驱动模型特征值与时间常数（Table 3）** [pdf:p9 Table 3]

| 指标 | Boost 物理 | Boost 数据 | SEPIC 物理 | SEPIC 数据 | Q-Buck 物理 | Q-Buck 数据 |
|---|---|---|---|---|---|---|
| λ_1 | 0.0015±1.4604j | 0.9992±0.0081j | 0.001±1.4747j | 0.4614±0.6092j | 0.0037±1.3806j | 0.1925±0.7621j |
| λ_2 | 0.0212±0.3417j | — | 0.0159±0.3742j | 0.6853±0.3472j | 0.0087±0.6818j | 0.4198±0.2802j |
| λ_3 | — | — | 0.006±0.7241j | 0.4741±0.0971j | 0.0104±1.0622j | 0.4705±0.6676j |
| τ_1 | 21.66 µs | 6.37 µs | 15.04 µs | 8.29 µs | 51.34 µs | 74.89 µs |
| τ_2 | 92.33 µs | — | 82.34 µs | 13.15 µs | 139.25 µs | 143.25 µs |

**误差汇总（分拓扑单变量均值原文未单列）**：辨识期平均偏差电流约 2%（结论述 1%–3%）、电压约 4% [pdf:p1 Abstract]、[pdf:p17–p18 Sec. 6]；阶跃验证期三拓扑稳态平均 RMSE 均 <1%，占空比跳变瞬态峰值误差最高达 10% [pdf:p15–p18 Sec. 5–6]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与资产 | 内容摘要与建议回查场景 |
|---|---|
| [pdf:p1–p2 Sec. 1] | 题录、摘要误差、六代分类与传统/NN 建模综述 |
| [pdf:p3–p4 Sec. 2, Table 1] | 两项贡献、SSAM/EHD/动态相量/HSS 对比表（Table 1） |
| [pdf:p5 Sec. 3, Fig. 1] | 两阶段辨识框图（Fig. 1，含持续激励判据）与 Eq. (1)–(2) |
| [pdf:p6–p7 Sec. 3, Eq. (3)–(16)] | 核表示、Hankel 矩阵、SVD 湮灭子 U_2=R 与 shift-and-cut |
| [pdf:p8 Sec. 3–4, Eq. (17)–(21)] | (A,B,C,D) 伴随矩阵（查 Eq. 18/21 中 D 符号）、PSIM 公共条件 |
| [pdf:p9 Fig. 2, Table 2–3] | 黑箱测点图（Fig. 2）、元件表（Table 2）、特征值/时间常数表（Table 3） |
| [pdf:p10 Sec. 4–4.1, Fig. 3] | 平均化/无噪声假设、LC Boost 电路（Fig. 3）与 Eq. (22) |
| [pdf:p11 Fig. 4–6, Eq. (23)] | Boost 波形/RMSE、A_{1d}/A_{1m}、SEPIC 电路（Fig. 6 误标 boost） |
| [pdf:p12 Sec. 4.2, Eq. (24)–(25), Fig. 7] | SEPIC 9×9 矩阵 A_{2d} 与辨识波形（Fig. 7 初始瞬态消除） |
| [pdf:p13 Fig. 8–9, Eq. (26)] | SEPIC RMSE（Fig. 8）、二次 Buck 含 R_{Lx} 电路（Fig. 9）与 Eq. (26) |
| [pdf:p14 Eq. (27), Fig. 10–11] | 二次 Buck 16×16 矩阵 A_{3d}、辨识波形（Fig. 10）与 RMSE（Fig. 11） |
| [pdf:p15 Sec. 5–5.2, Fig. 12–13] | 阶跃验证设置（10 kHz）、Boost 验证波形与 10% 瞬态峰 |
| [pdf:p16 Fig. 14–16] | SEPIC 验证波形/RMSE（Fig. 14–15）、二次 Buck 波形（Fig. 16，瞬态衰减） |
| [pdf:p17 Fig. 17, Sec. 6] | 二次 Buck 验证 RMSE（Fig. 17）、结论误差汇总与作者贡献 |
| [pdf:p18–p20 Ref. 1–47] | 资助号、符号表、参考文献 [1]–[47]（含 [40,43,47]）与声明 |
