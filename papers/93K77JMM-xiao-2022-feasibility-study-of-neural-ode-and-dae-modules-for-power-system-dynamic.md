# Feasibility Study of Neural ODE and DAE Modules for Power System Dynamic Component Modeling

**作者**：Tannan Xiao, Ying Chen, Shaowei Huang, Tirui He, and Huizhe Guan
**出处**：IEEE Transactions on Power Systems（投稿排版稿，无页眉）
**年份**：2022
**DOI**：10.1109/tpwrs.2022.3194570
**Zotero key**：93K77JMM
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例新能源与厂商黑盒控制使机理建模困难，既有代理模型难嵌入时域仿真器同步积分 [pdf:p1–p2 Sec. I-A/B]。本文验证仅凭端口量测构建神经动态元件并集成入机电暂态仿真 [pdf:p2–p3 Sec. I-C, II-B]。
- **建模与训练**：按是否注电流分为控制器（ODE）与电力设备（DAE），分别提出 Neural ODE-E 与含 Neural AE 电流块的 Neural DAE [pdf:p2–p4 Sec. II-A, III-B/C, Figs. 1–2]。针对状态不可测（升维）或区域高维（降维），提出自编码器（AE）隐空间变体：状态与电流仅于 t=0 编码一次于隐空间积分、每步解码，外部量每步编码，加重构损失联合优化 [pdf:p3–p5 Fig. 2(c)(e), Sec. III-D/E]。用伴随灵敏度（与轨迹灵敏度同形）以 −Δt 反向积分求梯度并经 SGD/Adam 更新 [pdf:p3–p5 Sec. III-A/C/E]、[pdf:p11–p12 App. A]。
- **暂态集成**：给出联立（隐式梯形法下经反向传播组雅可比）与交替（仅前向）接口 [pdf:p5–p6 Sec. IV-A/B]；联合训练初值器由潮流推初值 [pdf:p6 Sec. IV-C]；故障跳变保状态连续，以下一时步量测近似跳变并更新电流 [pdf:p6 Sec. IV-D]；端口并联虚拟电纳维系导纳阵对角占优 [pdf:p6 Sec. IV-E]。
- **边界与未报告项**：公开 `Py_PSNODE` [pdf:p2 Sec. I-C]、[pdf:p8 Sec. VI-A]；仅验机电暂态（IEEE-39 4 元件及迁入 2387 母线 `2383wp`），电磁暂态（需显式时间 t）与神经 SDE 仅讨论无算例 [pdf:p6–p8 Sec. V, VI-A]、[pdf:p11 Sec. VII-B]。训练截断于功角差 360° 前，仅稳定域可信，失稳后误差剧增（Fig. 6(c)(d) 3.72 s 后）[pdf:p8–p9 Sec. VI-B/C]、[pdf:p11 Sec. VII-A]；全为无噪仿真数据 [pdf:p6 Sec. V]。**未报告项**：实测为 C++/LibTorch 交替求解+隐式梯形法，无联立算例 [pdf:p6 Sec. IV-B]、[pdf:p8 Sec. VI-A]；未报告训练/推理绝对耗时及仿真加速比（仅称 RK4 耗时约 Euler 的 6 倍）[pdf:p10 Sec. VI-F]；未报告虚拟状态 x̃ 维数、batch 大小 m、权重 w/w^AE、梯度裁剪阈值及励磁 K/T 参数；Sec. VI-G 正文记 2383wp 测 100 场景（37 失稳），Table IV 表题印 800 场景 [pdf:p11 Sec. VI-G, Table IV]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：ODE-E `Ψ(x,z;θ)≐ẋ=f(x,z)`；DAE `Ψ(x,i,v,z;θ)≐ẋ`、`Φ=i−φ(x,v,z;ξ)=0` [pdf:p4 Eqs. (15), (17)]。伴随梯度：`H=λᵀΨ+βᵀΦ`，`∇_θL=∫₀ᵀ(∂Ψᵀ/∂θ)λdt`，`∇_ξL=∫₀ᵀ(∂Φᵀ/∂ξ)βdt`，`λ̇=−∂H/∂x`，`0=∂H/∂i` [pdf:p4 Eqs. (19)–(23)]。AE 映射：`X(0)=enc_x(x(0))`、`I(0)=enc_i(i(0))`、`V/Z(t)=enc_{v/z}(v̂/ẑ(t))`、`x/i(t)=dec_{X/I}(X/I(t))`；单步损失（正文称 weighted MSE，公式为加权 L2 范数）：`L(t_k)=w_xᵀ‖x−x̂‖₂+w_iᵀ‖i−î‖₂+w_x^AE/w_i^AE 重构 L2 项` [pdf:p5 Eqs. (25), (27)–(28)]。集成：初值 `x(0)=h(i,v,z;ζ)`；跳变 `ẑ_i/v̂_i(t⁺)=ẑ_i/v̂_i(t+1)`、`i_i(t⁺)=φ(x_i(t),v̂_i(t⁺),ẑ_i(t⁺);ξ)`；电纳 `i'=i+v·(jB')`（`B'=−50.0`）[pdf:p6 Eqs. (35)–(39)]。
- **配置与基线**：Linux（i7-10700KF、RTX 3090、128 GB RAM）；Python (`torchdiffeq`) 含 Euler/Midpoint/RK4，C++/LibTorch 用隐式梯形法（Δt=0.01 s，T=10 s）[pdf:p8 Sec. VI-A]。MLP 隐层 ELU、输出无激活，配梯度裁剪与 Adam（l_r=0.005，γ=0.7）；Reg 3 隐层，AE 各块 1 隐层，h 2 隐层 [pdf:p7–p8 Sec. V-B/D, VI-B]。IEEE-39（6 阶机、励磁、调速、PSS、感应电机与 PSASP 光伏）测无限幅/限幅 [0.0,3.3] `Exciter_30/33`、母线 31 `PV_31` 及母线 19/20/33/34 `Region`（v_16, i_16-19）[pdf:p6–p7 Sec. V]。随机潮流（机压 0.94–1.06 p.u.、有功上下限、负荷 50%–150%）加扰动生 4000 样本/元件（3200 训/800 测）：`Dataset_A` 为 50% 稳+50% 失稳（360° 前）；`Dataset_B` 全稳（20% 三相短路、80% 发电/负荷 10%–90% 变化）[pdf:p8 Sec. VI-B]。基线为原解析仿真：IEEE-39 测 800 场景（698 稳/102 失稳）；`2383wp`（2383 母线/2892 支路/327 机/1822 负荷；母线 10/18 换励磁、16 换 PV、322 接区域成 2387 母线）测 100 场景（37 失稳）[pdf:p7–p8 Sec. V, VI-B]、[pdf:p10–p11 Sec. VI-G]。Δx 为每步平均绝对误差（p.u.），ΔT_s 为失稳时刻平均偏差（s）[pdf:p9 Table II]。

**表 1：超参与闭环误差（l_r=0.005, γ=0.7；列示 Δx/ΔT_s(s)，2383wp 各行 ΔT_s=0.00 s）** [pdf:p8–p11 Tables I–IV]

| 元件(量) | 框 | N_r/n_d/E | 39-A(Eu) | 39-B(Eu) | 39-B(RK4) | 2383-B(Eu)Δx |
|---|---|---|---:|---:|---:|---:|
| Exciter_30(E_fd) | Reg | 200/64/50 | 1.86e-1/4.71e-3 | 2.27e-1/4.90e-3 | 1.96e-1/4.02e-3 | 2.40e-2 |
| Exciter_30(E_fd) | AE | 200/16/400 | 3.81e-2/5.88e-4 | 4.94e-2/1.08e-3 | 5.78e-2/6.86e-4 | 6.20e-3 |
| Exciter_33(E_fd) | Reg | 400/64/200 | 1.28e-2/8.82e-4 | 1.56e-2/7.84e-4 | 1.52e-2/8.82e-4 | 6.69e-3 |
| Exciter_33(E_fd) | AE | 200/32/200 | 7.37e-3/3.92e-4 | 7.84e-3/4.90e-4 | 8.28e-3/3.92e-4 | 2.59e-3 |
| PV_31(P_pv) | Reg | 400/64/200 | 1.76e-1/1.78e-2 | 1.57e-1/2.01e-2 | 1.54e-1/1.89e-2 | 5.80e-2 |
| PV_31(P_pv) | AE | 400/64/200 | 1.54e-1/1.51e-2 | 1.43e-1/1.75e-2 | 1.44e-1/1.67e-2 | 3.27e-2 |
| Region(P_L) | Reg | 800/64/400 | 3.24e-1/5.57e-2 | 3.75e-1/7.09e-2 | 3.63e-1/6.25e-2 | 1.49e-1 |
| Region(P_L) | AE | 800/64/400 | 2.73e-1/4.12e-2 | 3.27e-1/5.84e-2 | 3.25e-1/4.50e-2 | 1.12e-1 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与资产 | 要点与看图场景 |
|---|---|
| [pdf:p1 Title, Sec. I] | 作者/清华/NSFC/first submitted 脚注；动机与综述 |
| [pdf:p2 Sec. I–II, Eqs. (1)–(5)] | PINN/Koopman、贡献、`Py_PSNODE`、两类元件与全网 DAE |
| [pdf:p3 Fig. 1–2, Eqs. (6)–(11)] | 必看：元件总览、5 类模块框图与缺失符号 |
| [pdf:p4 Sec. III, Eqs. (12)–(23)] | 必看：ODE-E/DAE 优化与伴随梯度（Ψ,Φ,φ,λ,β,θ,ξ） |
| [pdf:p5 Pseudo-code 1, Eqs. (24)–(31)] | 看图：AE 编解码、伪代码、L2 损失、求解法 |
| [pdf:p6 Fig. 3, Eqs. (32)–(39)] | 必看：雅可比、初值器、跳变、B'=−50、IEEE-39 图 |
| [pdf:p7 Fig. 4, Eqs. (40)–(41)] | 必看：励磁限幅框图、三案例接口与 MLP 层数 |
| [pdf:p8 Table I, Sec. VI-A/B] | 平台、C++/LibTorch、Dataset_A/B、Table I |
| [pdf:p9 Table II, Fig. 5–6] | 必看：Table II、Fig. 5 柱图、Fig. 6 限幅/3.72 s 失稳 |
| [pdf:p10 Fig. 7–8, Table III] | 必看：Fig. 7/8 波形、Table III 粗体、RK4 6× 耗时 |
| [pdf:p11 Table IV, Sec. VI-G–VIII] | 看图：Table IV（800 vs 100）、失稳/EMT、Eqs. (42)–(48) |
| [pdf:p12 App. A, Refs. 1–36] | Eqs. (49)–(50) 证明收尾与 36 篇文献 |
