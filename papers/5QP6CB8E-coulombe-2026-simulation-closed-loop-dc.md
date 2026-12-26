# Simulation of a closed-loop dc-dc converter using a physics-informed neural network-based model

**作者**：Marc-Antoine Coulombe, Maxime Berger, Antoine Lesage-Landry
**出处**：Electric Power Systems Research, Vol. 252, Art. 112408
**年份**：2026
**DOI**：10.1016/j.epsr.2025.112408
**Zotero key**：5QP6CB8E
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与基线**：面向电力电子 EMT 时域仿真，提出物理信息双向 LSTM（BiLSTM-PINN），预测闭环电流控制 dc-dc Boost 变换器在不同参数、工作点及参考电流阶跃下的输入、输出平均电流波形 [pdf:p1 Abstract]、[pdf:p2 Sec. 1]。对照基线为同数据集训练的物理信息 FCNN（λ=0.2）与纯数据 BiLSTM（λ=0）[pdf:p1 Abstract]、[pdf:p4 Table 2]。
- **建模与机制**：对象为电流经滤波 G_f 与 PI 控制器 G_c(s) 调占空比 d(t) 的 Boost 电路 [pdf:p2 Fig. 1, Sec. 2]。数据真值采用直流平均法将开关级替换为受控源，建闭环大信号平均模型，并以图上代数法整定 PI [pdf:p2–p3 Sec. 2]、[pdf:p3 Fig. 2]、[pdf:p7 Appendix]。模型以 18 维 x_t（t；常量 L,C,R,R_s,V_g,K_p,K_i,f_s,f_c；初值 V(0),Δv(0),I_L(0),Δi_L(0)；阶跃 I_step,t_step；时变 i_ref,t, d_t）预测 2 维平均电流 y_t=[⟨i⟩_Ts, ⟨i_out⟩_Ts]（同时间尺度）[pdf:p3 Sec. 3, Eq. (7)]。BiLSTM 聚合前向（x_{t-k}→x_t）与反向（x_{t+k}→x_t）隐状态相加输出 ŷ_t，并在 RMSE 损失上叠加无损功率平衡项 L_PBE [pdf:p2 Sec. 1]、[pdf:p3–p4 Sec. 3, Fig. 3]。
- **精确边界与未报告项**：仅基于无损大信号平均模型训练测试，未在详细开关模型验证，不含高频纹波及 S,D_1 非理想特性 [pdf:p2 Sec. 1]、[pdf:p6–p7 Sec. 5]。数据剔除约 10% 非 CCM、PI 不可行或 |d|=0.9 饱和样本，不涵盖饱和、保护与容错；扰动近 |I_L(0)|（样本稀疏）且终值趋零时误差放大并引发超调、下冲离群 [pdf:p4 Sec. 4.1]、[pdf:p5–p6 Sec. 4.2, Fig. 6]、[pdf:p7 Sec. 5]。假定全参数、初态及全时程 i_ref,t, d_t 已知，BiLSTM 需未来 k 步输入（非因果）[pdf:p3 Sec. 3]、[pdf:p4 Fig. 3]。结论口头称删 K_p,K_i 影响不显著但无消融表 [pdf:p7 Sec. 5]。计算耗时对比与鲁棒性留作未来工作；部署模型系离线并行训练后按测试 RMSE 择优 [pdf:p2 Sec. 1]、[pdf:p4 Sec. 4.1]、[pdf:p7 Sec. 5]。隐藏层数、激活函数、归一化、训练硬件与耗时未报告；数据不可共享 [pdf:p3–p4 Sec. 3–4.1]、[pdf:p7 Data availability]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**（d'=1-d）：
  - 稳态初值：M(D)=V/V_g=1/(1-D)，I_L=V/((1-D)R)，Δi_L=DV_g/(2f_sL)，Δv_C=DV/(2f_sRC) [pdf:p3 Eq. (1)–(4)]。
  - 平均方程：L d⟨i⟩_Ts/dt = ⟨v_g⟩_Ts - d'⟨v⟩_Ts，C d⟨v⟩_Ts/dt = d'⟨i⟩_Ts - ⟨v⟩_Ts/R [pdf:p3 Eq. (5)–(6)]。
  - PI 整定：G_c(s)=(sK_p+K_i)/s；取 K'_i=1，α=K_i/K_p=ω_φm/tan(∠G_c(ω_φm)+90°)，K'_p=1/α，由 |G'_c(ω_φm)|_dB 得 K_i=10^((-|G|_dB-|G'_c|_dB)/20)，K_p=K_i/α [pdf:p2 Sec. 2]、[pdf:p7 Appendix]。
  - 损失与误差：L=L_RMSE+λL_PBE；L_RMSE=sqrt((1/n)Σ(ŷ_t-y_t)²)，L_PBE=(1/n)Σ|P_in,t-P_out,t|，P_in,t=d'_t⟨v⟩_Ts,t⟨i⟩_Ts,t，P_out,t=⟨v⟩_Ts,t⟨i_out⟩_Ts,t；总绝对误差 e=e_input+e_output [pdf:p3–p4 Eq. (10)–(14)]、[pdf:p5 Sec. 4.2]。
- **数据集与超参数**（MATLAB R2024a Update 6 Simulink）[pdf:p4 Sec. 4.1, Table 1–2]、[pdf:p8 Ref. 30]：
  - 数据：565,950 工况，滤除约 10% 后按 80/20 划分训练与测试；t∈[0,0.03] s，步长 25 μs（250×10^-7 s），弃前 0.01 s。扫描(步进)：C∈[1000,7000] μF(1000)、L∈[1,7] mH(1)、R∈[1,500] Ω(10)、V∈[200,400] V(10)、V_g∈[100,200] V(10)；固定：R_s=30 mΩ、f_s=70 kHz、f_c=5 kHz、f_φm=255 Hz、φ_m=50°、d∈[-0.9,0.9]；均匀扰动 t_step∈[0.011,0.021] s、I_step∈[-I_L(0),+I_L(0)] [pdf:p4 Table 1]。
- **超参数**（HyperOpt TPE 30 次，ADAM，35 epochs，按 FCNN 与 BiLSTM 列）：Batch [128,300]→294, 207；LR [1e-4,1e-2]→6e-4, 1e-3；隐藏单元 [100,500]→304, 165；k [10,25]→—, 25；Weight decay [1e-5,1e-2]→9e-3, 7e-4；λ [0,1]→FCNN 0.2、BiLSTM 0、BiLSTM-PINN 0.2 [pdf:p4 Table 2]。
- **20% 测试集全指标（Table 3）**[pdf:p5 Sec. 4.2, Table 3]：中位 RMSE 上 BiLSTM-PINN（0.0256 A）与 BiLSTM（0.0509 A）较 FCNN（0.2311 A）分别低约 9 倍与 4.5 倍，标准差低约 2.6 倍与 1.7 倍 [pdf:p1 Abstract]、[pdf:p5 Sec. 4.2]。Settling max、Peak 与 Peak time 中 BiLSTM 低于 BiLSTM-PINN；Overshoot 与 Undershoot 因近零终值离群仅报中位数 [pdf:p5 Table 3]。

| 指标（均值±标准差；中位） | FCNN | BiLSTM | BiLSTM-PINN |
|---|---|---|---|
| RMSE (A) | 0.3793±0.7367；0.2311 | 0.1161±0.4236；0.0509 | 0.0593±0.2782；0.0256 |
| Rise time (s) | 0.0004±0.0009；0.0000e-5 | 7.7094e-5±0.0004；0.0000e-5 | 3.5621e-5±0.0003；0.0000e-5 |
| Transient time (s) | 0.0036±0.0037；0.0022 | 0.0034±0.0032；0.0024 | 0.0022±0.0021；0.0015 |
| Settling time (s) | 0.0020±0.0026；0.0010 | 0.0016±0.0023；0.0007 | 0.0019±0.0031；0.0003 |
| Settling min (A) | 0.3131±0.9630；0.1892 | 0.1205±1.5329；0.0438 | 0.0685±0.9676；0.0281 |
| Settling max (A) | 0.5400±1.6805；0.2034 | 0.0747±0.3949；0.0277 | 0.1131±0.8193；0.0299 |
| Overshoot (%) | —；7.4707 | —；1.8219 | —；1.7154 |
| Undershoot (%) | —；0.0000e-5 | —；0.0000e-5 | —；0.0000e-5 |
| Peak (A) | 0.5373±1.6714；0.2034 | 0.0741±0.3933；0.0277 | 0.1100±0.7640；0.0299 |
| Peak time (s) | 0.0027±0.0031；0.0008 | 0.0017±0.0029；0.0002 | 0.0029±0.0037；0.0005 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 要点 | 直看原页场景 |
|---|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. 1 | 作者单位、卷期 DOI、摘要倍率与综述 | 核对作者、DOI 与日期 |
| [pdf:p2] | Fig. 1；Sec. 1–2 | Boost 闭环拓扑（S,D_1,G_f,G_c）；平均模型边界与不评耗时 | 核查连接、采样点与未画 R_s |
| [pdf:p3] | Fig. 2；Eq. (1)–(10) | 大信号平均电路、稳态与平均方程、18 维 x_t、复合损失 | 核对受控源与 x_t 排布 |
| [pdf:p4] | Fig. 3；Eq. (11)–(14)；Table 1–2 | BiLSTM 框图、PBE 损失、参数扫描与调优表 | 核对非因果结构与 Table 1–2 |
| [pdf:p5] | Fig. 4；Table 3 | RMSE 离群（FCNN>30 A，BiLSTM-PINN 约 20 A）与箱体；stepinfo 表 | 核对离群尺度与 Table 3 |
| [pdf:p6] | Fig. 5–6；Sec. 4.2–5 | 中位（+83%,-36%）与离群（-99%,-98%）电流波形 | 目视检查跟踪、尖峰与近零过冲 |
| [pdf:p7] | Sec. 5、Funding、Appendix | 局限、OPAL-RT 资助、数据声明、PI 推导与 Refs. 1–22 | 核对 Appendix 公式与资助声明 |
| [pdf:p8] | Refs. 23–30 | PyTorch、FINN-L、HyperOpt、教材与 MATLAB R2024a [30] | 追查软件版本与文献出处 |
