# FPGA Implementation of Nonlinear Model Predictive Control for a Boost Converter with a Partially Saturating Inductor

**作者**：Alessandro Ravera, Alberto Oliveri, Matteo Lodi, Marco Storace
**出处**：Electronics (MDPI), Vol. 14, No. 5, 941
**年份**：2025
**DOI**：10.3390/electronics14050941
**Zotero key**：AAD83HX3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
部分磁饱和小电感可提升功率密度，但饱和导致电感骤降与电流尖峰畸变，恒定电感模型易致电流越限 [pdf:p1 Sec. 1] [pdf:p16 Sec. 4]。前作 [21] 仅在 Simulink 以 64 位浮点、零延迟、`fmincon` 与 `ode45` 仿真了饱和电感 Boost 的 NMPC；本文将其部署至低成本 FPGA（Zynq-7000 XC7Z020），验证微秒级实时控制可行性 [pdf:p2 Sec. 1] [pdf:p12 Table 3]。

### 方法机制
1. **饱和电感与查表模型**：电感等效为非线性无损电感 $L(i)$ 并联 $R_p$ 再串 $R_s$，计入 $R_{MOS}$、$v_D$ 及新增的 $R_D$ [pdf:p2 Fig. 1] [pdf:p17 App. A]。$L(i)$ 用反正切函数描述，离线存 14 组 $(i_j,\lambda_j)$ 拐点于 LUT，线性插值求 $\Gamma$ 与 $\Gamma^{-1}$ [pdf:p3 Sec. 2.1] [pdf:p10 Fig. 8]。
2. **磁链状态与二阶中点法**：各量按 $V_{max}, I_{max}, \Lambda_{max}$ 归一化至 $[0,1]$，状态由电流 $i$ 改为 $x=[\hat{\lambda},\hat{v}]^T$ [pdf:p3 Sec. 2.1]。饱和电流尖峰使显式二阶中点法发散，而 $\hat{\lambda}$ 近似三角波，每周期按 ON/OFF 两段共 4 次 $F$ 求值即可稳定积分；离线预存含周期 $T$ 的常数 $C_1\text{–}C_{10}$ [pdf:p6–p7 Fig. 5] [pdf:p17 App. B]。
3. **MADS 零阶优化与一拍延迟**：每拍反算初始 $\hat{\lambda}(t_k)$ 并设 $V_{in},I_{out}$ 在 $NT$ 内恒定；用仅含加减乘移位比较的 MADS 配合渐进障碍函数约束 $i_L\in[i_{low},i_{high}]$，迭代 $N_{it}$ 次后于 $t_{k+1}$ 施加 $u_{k+1}^*$ [pdf:p5–p6 Fig. 3–4]。
4. **HLS 定点实现**：经 Vitis HLS 2024.2 与 `<ap_fixed>`（输入/输出 12 位无符号纯小数，内部至多 36 位有符号，18 位乘法匹配 DSP），循环流水线化、代价函数内循环全展开，并用 `limit=Nmul` 限制乘法器数 [pdf:p7–p8 Sec. 2.4] [pdf:p12 Table 3]。

### 精确边界条件
- **已验证范围**：Zedboard（XC7Z020，100 MHz）与 Simulink R2023b/Simscape 经 Vitis Model Composer+USB 软硬件联仿（仅 NMPC 上板，ADC/PWM/Boost 在 PC 仿真；p.10 亦称 HIL）[pdf:p8–p10 Fig. 6–9]。默认 50 kHz 验证 $V_{in}$、$I_{out}$ 与 $v_{ref}$ 阶跃均守约束 [pdf:p10–p11 Fig. 9–11]；改用 (7,2,3) 在 $v_{ref}$ 阶跃下验证至 80 kHz 有效、100 kHz 失效 [pdf:p14–p15 Fig. 15]。
- **显式前置条件**：ADC 转换与优化总延迟 $<T$ [pdf:p6 Fig. 4]；预测时域内假设 $V_{in}, I_{out}$ 恒定 [pdf:p5 Sec. 2.2]；变开关频率须更新 $C_1\text{–}C_{10}$ [pdf:p17 App. B]；最大频率与参数结论仅适用本文特定变换器，异型电路须逐案评估 [pdf:p16 Sec. 4]。
- **本文未涵盖或未报告**：无真实 Boost 样机闭环实测与噪声/失配鲁棒性验证 [pdf:p16 Sec. 5]；未在 FPGA 对比 PSO/梯度法 [pdf:p2 Sec. 1]；未计温度效应 [pdf:p1 Sec. 1]；未报告 FPGA 功耗、BRAM、ADC 实测延迟与时序裕量 [pdf:p11 Table 2]；Table 4 扫描组合（含 80 kHz 配置）未单列布局布线资源 [pdf:p13–p14 Table 4]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与原稿微差注记
- **电感与磁链** [pdf:p3 Eq. 1–2]：$L(i)=L_{sat}+\frac{L_{nom}-L_{sat}}{2}\{1-\frac{2}{\pi}\tan^{-1}[\sigma(|i|-I)]\}$，$\lambda\triangleq\Gamma^{-1}(i)=\int L(i)di$；分段归一化状态与电流见 Eq. (3)–(5) 及 App. A (A1)–(A2) [pdf:p3 Eq. 3–4] [pdf:p5 Eq. 5] [pdf:p16–p17 App. A]。
- **代价、约束与复杂度** [pdf:p5–p7 Eq. 6–9]：$J=P\Delta\hat{v}_{k+N}^2+\sum_{j=1}^{N-1}(R\Delta u_{k+j}^2+Q\Delta\hat{v}_{k+j}^2)$；渐进障碍 $V=\sum_{t\in\mathcal{T}}[(\max\{0,-\hat{i}_L(t)+i_{low}/I_{max}\})^2+(\max\{0,\hat{i}_L(t)-i_{high}/I_{max}\})^2]$；每拍 $F$ 调用数 $N_F=8N_{it}N(N_u-1)$（每步 $2(N_u-1)$ 个 poll 点、每次 $4N$ 次；两段递推见 App. B Eq. A3–A12）[pdf:p17 App. B]。
- **原稿口径微差（中性并列）**：Eq. (1) 记 $\sigma,I$，Table 1 记 $\sigma_L,I_L$ [pdf:p3 Eq. 1] [pdf:p9 Table 1]；Eq. (4)(5) 的 $s(u)=1$ 分子印作 $V_{max}V_{in}$（漏 hat）[pdf:p3 Eq. 4] [pdf:p5 Eq. 5]；p.7 正文将 $N,N_u$ 名称对调印作 "control horizon N, prediction horizon Nu"（与 p.4 定义相反）[pdf:p4 Sec. 2.2] [pdf:p7 Sec. 2.3]；Eq. (A10)–(A11) OFF 段印作 $C_5[\hat{v}(t_k)+\hat{V}_{in}(t_k)]$，且 $C_9$ 后分别印作 $\hat{V}_{in}(t_k)$ 与 $\hat{i}_{out}(t_k)$ [pdf:p17 App. B]。

### 实验与系统配置
- **硬件与器件**：Zedboard（XC7Z020-1CLG484C，100 MHz，18 位 DSP），Vitis HLS 2024.2 + Model Composer + Simulink R2023b；Boost 导入 SPICE 网表 Infineon IAUC60N04S6L039 MOSFET、数据手册拟合 IDW30E65D1 二极管与栅极驱动 [pdf:p8–p9 Sec. 3.1]。
- **Table 1 参数** [pdf:p9 Table 1]：Imax=5 A, Vmax=6 V, Λmax=80 µWb, C=100 µF, RMOS=4 mΩ, vD=0.7 V, RD=0.08 Ω, Lnom=35.9848 µH, Lsat=0.5340 µH, σL=1.1704 A⁻¹, IL=2.0973 A, Rs=0.0462 Ω, Rp=1.7722 kΩ, f=50 kHz；P=128, Q=128, R=1（2 的幂）, N=5, Nu=2, u∈[0.2,0.8], iL∈[0,3] A, Nit=7, Nmul=40。

### 核心量化表

**默认配置 (5,2,7, Nmul=40) 与 [21] 对比** [pdf:p11–p13 Table 2–4]

| 阶段 / 方案 | 延迟 / fmax | DSP (%) | FF (%) | LUT (%) | 注记 |
| --- | --- | --- | --- | --- | --- |
| RTL 综合 (T2) | 16.59 µs / 60.2 kHz | 53 (24%) | 17,387 (16%) | 25,802 (48%) | Table 4 同行 FF 印 17,837 |
| P&R (T2) | 16.59 µs / 60.2 kHz | 53 (24%) | 8,791 (8%) | 10,655 (20%) | BRAM/功耗/WNS 未单列 |
| 基准 [21] (T3) | 0 µs / — | — | — | — | 64 位浮点、fmincon、ode45 |
| 本文 FPGA (T3) | 16.59 µs / 60.2 kHz | 见上 | 见上 | 见上 | 定点至 36 位、MADS、中点法；慢基准 ~100 µs |

**参数扫描代表行（Nmul=40，RTL 综合，摘自 Table 4 共 36 行）** [pdf:p13–p14 Table 4]

| (N,Nu,Nit) | 延迟 (µs) | DSP (%) | FF (%) | LUT (%) | 工程角色与边界 |
| --- | --- | --- | --- | --- | --- |
| (4,2,3) | 6.00 | 68 (31%) | 18,203 (17%) | 24,252 (48%) | 最低延迟；N=4 预测过短失效 [pdf:p15 Fig. 14] |
| (5,2,7) | 16.59 | 53 (24%) | 17,837 (16%) | 25,802 (48%) | 50 kHz 默认配置（Table 2 FF 为 17,387） |
| (7,2,3) | 9.66 | 79 (35%) | 24,316 (22%) | 34,597 (65%) | 50–80 kHz 有效；100 kHz N/f=70 µs 失效 [pdf:p15 Fig. 15] |
| (10,3,7) | 34.96 | 75 (34%) | 28,060 (26%) | 42,721 (80%) | 中大规模扫描代表行 |
| (15,2,7) | 45.08 | 72 (32%) | 31,774 (29%) | 53,661 (100%) | LUT 达 XC7Z020 100% 上限 |
| (15,3,7) | 50.43 | 78 (35%) | 34,933 (32%) | 57,182 (107%) | 最大延迟且 LUT 超容量 |

- **瞬态与灵敏度**：Vin 阶跃调节 ~1.3 ms，Iout 首次阶跃（0.5→0.8 A）调节 ~0.5 ms 并贴 3 A/0 A 边界防 DCM，vref 阶跃（3.3→5→2.7 V）调节 <1 ms [pdf:p10–p11 Sec. 3.1]；Nit=2 振荡、>7 无显著改善 [pdf:p12 Fig. 12]；Nmul>40 后延迟稳于 ~16.5 µs 而资源续增 [pdf:p13 Fig. 13]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 核心展示内容 | 建议直看场景 |
| --- | --- | --- | --- |
| 1 | [pdf:p1 Sec. 1] | 标题、作者、MDPI 元数据、摘要与引言 | 核对身份与背景 |
| 2 | [pdf:p2 Fig. 1] | 含 L(i)‖Rp、Rs, RMOS, RD 的 Boost 电路图 | 查证饱和电感拓扑 |
| 3 | [pdf:p3 Eq. 1–4] | 反正切电感、14 点 LUT、归一化与状态方程 | 核对归一化与 Eq. 4 |
| 4 | [pdf:p4 Fig. 2] | 稳态电感电压、三角波磁链与尖峰电流 | 理解饱和电流畸变 |
| 5 | [pdf:p5 Fig. 3] | Eq. (5)–(7) 反算/代价/障碍与 Nu=3 MADS | 查证 MADS 与约束式 |
| 6 | [pdf:p6 Fig. 4] | 一拍延迟时序图与 Eq. (8) 显式中点法 | 核对总延迟 <T 约束 |
| 7 | [pdf:p7 Fig. 5] | ode45 与磁链/电流中点法对比、Eq. (9) 与 HLS | 查证电流发散与指令 |
| 8 | [pdf:p8 Fig. 6] | Nmul pragma、定点位宽与联仿系统框图 | 确认 FPGA 边界与模型 |
| 9 | [pdf:p9 Table 1] | Fig. 7 Zedboard 联仿实物照与全套系统参数 | 核对平台与参数真值 |
| 10 | [pdf:p10 Fig. 8–9] | 14 拐点 λ–i 曲线；Vin 阶跃（底轴印 Vin [A]） | 查证饱和偏离与启动 |
| 11 | [pdf:p11 Table 2] | Fig. 10–11（含 3 A 尖峰放大）与综合/P&R 表 | 核对饱和波形与主指标 |
| 12 | [pdf:p12 Table 3] | 与 [21] 差异表及 Fig. 12 不同 Nit 对比波形 | 评估硬件化折中 |
| 13 | [pdf:p13 Fig. 13] | 延迟/资源随 Nmul 曲线与 Table 4(上) N=4,5 | 查证 Nmul=40 与 FF 微差 |
| 14 | [pdf:p14 Table 4] | Table 4(下) N=6–15 综合表与频率边界分析 | 查证 80 kHz 与 LUT 界 |
| 15 | [pdf:p15 Fig. 14–15] | N=4 vs 5 及 50–100 kHz 对比波形（含放大） | 核实失效波形特征 |
| 16 | [pdf:p16 Sec. 4–5] | 讨论局限、结论、MAGSAT 资助与 App. A (A1) | 核对适用边界与原式 |
| 17 | [pdf:p17 App. B] | Eq. (A2)、常数 C1–C10 与中点法 (A3)–(A12) | 复现中点法并核微差 |
| 18 | [pdf:p18 Ref. 1–25] | 文献 1–25（饱和建模与前作 [8]–[11],[21],[25]） | 追溯前作与辨识出处 |
| 19 | [pdf:p19 Ref. 26–39] | 文献 26–39（MADS、Vitis 手册与 Infineon） | 核对工具链与器件手册 |
