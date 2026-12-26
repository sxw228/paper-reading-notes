# Revisiting Power Systems Time-Domain Simulation Methods and Models

**作者**：Jose Daniel Lara, Rodrigo Henriquez-Auba, Deepak Ramasubramanian, Sairaj Dhople, Duncan S. Callaway, Seth Sanders
**出处**：IEEE Transactions on Power Systems, Vol. 39, No. 2, pp. 2421–2437（2023 年 8 月在线发表，2024 年 3 月刊出）
**年份**：2024
**DOI**：10.1109/tpwrs.2023.3303291
**Zotero key**：6GGQ3HNF
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高比例逆变器电源（IBR）接入使系统动态由同步机物理过程转向级联控制（调制、PLL、电压/电流/功率环）主导，引发电磁与机电尺度耦合 [pdf:p1–p2 Sec. I, Fig. 1]。传统准稳态相量（QSP）与电磁暂态（EMT）二分法难以刻画各模型的隐含假设与数值属性 [pdf:p3 Sec. II-B] [pdf:p14 Sec. VI]。本文从第一性原理梳理时域仿真的**简化**与**变换**，建立模型分类体系，并以三节点 IBR 算例展示模型差异 [pdf:p1 Abstract] [pdf:p2 Sec. I]。

### 方法机制
1. **两层架构与分类**：仿真含系统模型（设备方程 ẋ=F、网络方程 ẏ=G）与时间步进算法两层 [pdf:p2 Sec. II-A, Eq. (1a)–(1b)]；按网络代数化或保留微分动态分为 QSP（4 类）与 EMT（3 类，波形再分含/不含开关） [pdf:p3 Fig. 2] [pdf:p10 Table I]。
2. **三类数学工具**：
   - **平均化与动态相量**：综述稳态相量及三类动态相量——广义平均/Fourier（任意 k 次谐波）、线性算子时变相量（k=1）与移频分析 SFA（Hilbert 移频至 0 Hz，k=1），微分规则一致 [pdf:p4–p5 Sec. III-A2, Eq. (2)–(9)]。空间矢量分解表明无零序三相信号需正/负频双动态相量无损表达，仅平衡时退化为单正频相量 [pdf:p5–p6 Sec. III-A3, Eq. (10)–(15)]。
   - **参考系变换**：采用 IEEE Std 1110-2019 约定（q 滞后 d、a 对齐 d）的 Park（dq0）变换；平衡时常频旋转坐标系映射为时不变正频相量，设备间互换仅需局部频差 Δω [pdf:p6 Sec. III-B, Eq. (16)–(20)]。IBR 无转子解调机制，依赖母线电压微分估计 Δω_bus，使控制响应敏感于网络假设 [pdf:p6–p7 Sec. III-B, Eq. (21)]。
   - **奇异摄动（SPT）降阶**：以小参数 ε→0 分离快慢状态，在边界层稳定且具孤立根时令 ε=0 得准稳态代数方程，支撑忽略短线电容与导纳矩阵 Y 近似 [pdf:p7 Sec. III-C, Eq. (22)–(25b)]。
3. **网络与设备建模**：线路分长（>200 km）、中（80–200 km）、短（<80 km），由分布 PDE 简化至 Bergeron 延时模型或 9 状态 RLC π 模型；经 Park 得平衡 6 状态时不变 ODE，经 SPT（l/Ω_b, c/Ω_b≈10⁻³）代数化得 index-1 DAE [pdf:p7–p8 Sec. IV-A, Eq. (26a)–(29b)]。同步机经 Park 消去时变电感并用 SPT（Ω_b⁻¹≈10⁻³）略去定子磁链暂态 [pdf:p8–p9 Sec. IV-B, Eq. (30)–(31)]；IBR 级联内环 PI 增益比 k_pv/k_iv、k_pc/k_ic 与滤波器时间常数（约 10⁻³ s）足够小时，可经 SPT 简化为受控电压源串变压器阻抗 [pdf:p9–p10 Sec. IV-C, Eq. (32a)–(32b)]。
4. **数值积分与接口**：分析步长/阶次误差、多尺度刚性（显式 Adams-Bashforth 难稳定，隐式 Newton 线性求解上界 O(n³)）、定步长（时变模型唯一选择）与变步长（时不变模型可用，如 PID 步长控制），及 Norton 电流源（弱网导纳阵近奇异、顺序求解易不收敛）与 Thevenin 电压源接口差异 [pdf:p11–p13 Sec. V-C, Eq. (33a)–(36), Fig. 6]。

### 精确边界条件
- **已验证范围**：系统级时域仿真理论综述与分类 [pdf:p1–p13]；三节点高压 IBR 网（G1 为 VSM、G2 为下垂控制、π 型线路）在 Bus 1–2 跳闸后 10 s 内，对比 PSCAD 波形 EMT、PSID.jl dq-EMT 与 QSP 轨迹及步数 [pdf:p13–p14 Sec. V-D, Fig. 7–9]。
- **显式前置条件**：动态相量无损反演需滑动窗可积且窄带 B=[(k−1)ϱ,(k+1)ϱ] [pdf:p5 Sec. III-A2]；dq0 时不变性要求三相对称平衡且无谐波 [pdf:p5–p6 Sec. III-A3, III-B] [pdf:p8 Sec. IV-A] [pdf:p11 Sec. V-B2]；QSP 代数网络（2 Hz 误差约 3%）不适用于次同步谐振、控制交互或 >10 Hz 动态 [pdf:p8 Sec. IV-A]；SPT 降阶需边界层稳定、孤立根并由详细模型核验 [pdf:p7 Sec. III-C] [pdf:p15 Sec. VI]。
- **本文未涵盖或未报告**：不提供 IBR 统一建模标准或具体配方 [pdf:p2 Sec. I]；算例未含开关器件通断模型（滤波器侧为理想源） [pdf:p13–p14 Sec. V-D]；正文未列电网/控制器数值参数、计算硬件、墙钟耗时及不平衡故障对比（仅附开源仓库引用） [pdf:p13–p14 Sec. V-D]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **显式系统模型** [pdf:p2 Eq. (1a)–(1b)]：dx/dt = F(x,y,η,t)，dy/dt = G(x,y,ψ,t)（x,η 设备；y,ψ 网络）。
- **动态相量与 SFA** [pdf:p4–p5 Eq. (2)–(4), (7)–(9)]：s(t) = Σ⟨s⟩_k e^{jkϱt}，⟨s⟩_k = (1/T)∫_{T(t)} s(τ)e^{-jkϱτ}dτ，⟨ds/dt⟩_k = d⟨s⟩_k/dt + jkϱ⟨s⟩_k；SFA 移频 ⟨s⟩ = (s + jH{s})e^{-jϱt} 与线性算子法在 k=1 同构。
- **空间矢量、Park 变换与频率估计** [pdf:p5–p6 Eq. (12)–(16), (21)]：s(t) = c(s_+ e^{jω_s t} + s_- e^{-jω_s t})（平衡时 s_-=0）；s_dq0 = C T_p(θ) s_abc；Δω_bus = (d/dt)tan⁻¹(V_{q,bus}/V_{d,bus})。
- **SPT 快慢系统** [pdf:p7 Eq. (22)–(25b)]：ẋ_s = F_s, ẏ_s = G_s；ε ẋ_f = F_f, ε ẏ_f = G_f。
- **对称 π 线路 dq 动力学与 QSP 代数化** [pdf:p8 Eq. (27a)–(29b)]：(l/Ω_b)di_ℓ/dt = [v_1−v_2] − (r+jω_s l)i_ℓ，(c/Ω_b)dv_1/dt = [i_1−i_ℓ] − (g+jω_s c)v_1，(c/Ω_b)dv_2/dt = [i_ℓ−i_2] − (g+jω_s c)v_2；令左端为零得 0 = I(x,v) − Yv。*原稿微差注记*：Eq. (26a) 写 [v_{abc,2}−v_{abc,1}] [pdf:p7]，而 Fig. 3 中 i_ℓ 由 1 至 2 且 Eq. (27a) 写 [v_1−v_2] [pdf:p8]。
- **同步机、IBR 内环与刚性比** [pdf:p9–p10 Eq. (30), (32a)–(32b)] [pdf:p12 Eq. (34)]：Ω_b⁻¹ dψ_dq/dt = e_dq + r_a i_dq − jψ_dq；(k_pv/k_iv)dφ/dt = −φ + k_iv⁻¹(i_cv^ref − jC_fltr v_o)；(k_pc/k_ic)dγ/dt = −γ + k_ic⁻¹(v_cv^ref − jL_fltr i_cv)；σ = [Re(λ_max)/Re(λ_min)](Δt)。

### 仿真模型分类汇总（对应 Table I 原图核对）

| 大类 | 模型子类 | 多频/不平衡 | 网络表达 | 软件成熟度 |
|---|---|---|---|---|
| QSP | Positive Sequence / RMS Balanced / Electromechanical† / Transient Stability† | No | Single Phase | Mature |
| QSP | RMS Unbalanced | No* | Symmetrical Components | Mature |
| QSP | dq0-model with algebraic network | Yes | dq0 | Research |
| QSP | RMS Dynamic Phasor | Yes | abc or dq0 | Research |
| EMT | Waveform / Point-on-Wave / abc-model | Yes | abc | Mature |
| EMT | dq0-model / Fast Time-Varying Phasor | Yes | dq0 | Research |
| EMT | Dynamic Phasor | Yes | abc or dq0 | Research |

注：† 常用于平衡系统，也可按 RMS Unbalanced 拓展；* 序网联结为单相代数求解 [pdf:p10 Table I]。成熟 QSP 工具：PTI PSS/E、GE PSLF、TSAT、PowerWorld；成熟 EMT 工具：PSCAD、EMTP、Simulink、PLECS [pdf:p11 Sec. V-A4, V-B3]。

### 示例算例配置与核心量化对比
三节点高压网（Bus 1 接 VSM 逆变器 G1，Bus 2 LV 接下垂逆变器 G2 经 T2 至 2 HV，Bus 3 接负荷 D3，π 型线路），10 s 仿真中约 t=0.100 s 触发 Bus 1–2 跳闸；滤波器侧采用理想源，PSCAD 自定义组件对齐 PSID.jl [pdf:p13–p14 Sec. V-D, Fig. 7–9]。

| 模型 | 软件 | 求解器与步长 | 刚性比 σ | 10 s 步数 | 步长范围 | 关键结果 |
|---|---|---|---|---|---|---|
| Waveform EMT | PSCAD | 定步长 5 μs | 未报告 | 2×10⁶ | 固定 5 μs | 基准参考，捕捉高频振荡 [pdf:p14 Fig. 8–9] |
| dq-EMT | PSID.jl | Rodas5（10⁻¹⁴） | 2185 | 31,736（仅 18 步 <1 ms） | 1.7 μs–7 ms | 与波形 EMT 高度吻合 [pdf:p14 Fig. 8–9] |
| Positive Sequence QSP | PSID.jl | Rodas5（10⁻¹⁴） | 105 | 567 | 1 μs–0.1 s | 丢失高频振荡，ω_olc/PLL 偏离 [pdf:p14 Fig. 8–9] |

*原稿口径注记*：正文报告 σ=2185 与 105 时未说明 Eq. (34) 中 Δt 取值口径 [pdf:p12 Eq. (34)] [pdf:p14 Sec. V-D]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. I | 题名、6 位作者机构、DOI、IBR 与同步机动力学差异 | 核对元数据与引言立论 |
| [pdf:p2] | Fig. 1、Sec. I–II-A、Eq. (1a)–(1b) | 10⁻⁷–10⁵ s 动态时间尺度图、符号约定、系统方程 | 引用时间尺度映射与定义 |
| [pdf:p3] | Fig. 2、Sec. II-B、Sec. III-A | 仿真模型分类树（QSP 4 支、EMT 3 支）；简化/变换界定 | 查阅全篇模型分类层级 |
| [pdf:p4] | Sec. III-A1–A2、Eq. (2)–(9) | 稳态相量与三类动态相量定义及微分律（*文本层缺求和/积分号*） | 核对动态相量原始符号 |
| [pdf:p5] | Sec. III-A2–A3、Eq. (10)–(15) | 窄带条件、三相空间矢量正/负频分解及平衡退化 | 核对三相动态相量前提 |
| [pdf:p6] | Sec. III-B、Eq. (16)–(21) | IEEE-1110 Park 矩阵、坐标互换、IBR 母线频率估计 | 核对 Park 约定与频率式 |
| [pdf:p7] | Sec. III-C、Sec. IV-A、Eq. (22)–(26a) | SPT 降阶条件；长/中/短线路、Bergeron 延时与 π 线路首式 | 核对 SPT 与线路前提 |
| [pdf:p8] | Fig. 3、Eq. (26b)–(29b)、Sec. IV-B | π 线路单线图、dq 6 状态方程、QSP DAE 与 >10 Hz 限制 | 核对 Fig. 3 与 Eq. (26a)/(27a) 微差 |
| [pdf:p9] | Fig. 4、Fig. 5、Eq. (30)–(32a)、Sec. IV-C | 同步机与 IBR 框图、定子磁链降阶、REGC_C 与电压 PI | 查阅同步机/IBR 框图与降阶 |
| [pdf:p10] | Table I、Eq. (32b)、Sec. V-A1–A3 | 分类总表 Table I（*嵌入式图表，文本层缺表体*）；电流 PI 与 QSP | 核对 Table I 完整表体与表注 |
| [pdf:p11] | Sec. V-A4、V-B1–B3、V-C | QSP/EMT 软件清单、EMT 三子类、Dommel 法与分区/联立解法 | 查对软件生态与数值解法 |
| [pdf:p12] | Sec. V-C1–C4、Eq. (33a)–(36) | Taylor 误差、刚性比 σ、隐式 O(n³) 复杂度、定/变步长 | 核对刚性比与积分器特性 |
| [pdf:p13] | Fig. 6、Fig. 7、Fig. 8、Sec. V-D | Norton/Thevenin 接口图、三节点拓扑、Bus 1/2 电压暂态 | 核验接口电路与电压波形 |
| [pdf:p14] | Fig. 9、Sec. V-D、Sec. VI | VSM 内部状态（v_d/v_q/ω_olc/ε_pll）波形、刚性比与 10 s 步数 | 核验 VSM 波形与全部定量指标 |
| [pdf:p15] | Sec. VI、Ack.、Ref. [1]–[6] | 结论收束（有效解判据、保护/励磁需波形仿真、软件瓶颈）、文献 [1]–[6] | 核对结论立场与核心引文 |
| [pdf:p16] | Ref. [27]–[59]、作者简介（前 4 位） | 参考文献 [27]–[59]（含 PSID.jl [58]、Rodas5 [59]）及前 4 位履历 | 追踪文献与工具来源 |
| [pdf:p17] | 作者简介（后 2 位） | Duncan S. Callaway 与 Seth Sanders 履历 | 核对作者学术背景 |
