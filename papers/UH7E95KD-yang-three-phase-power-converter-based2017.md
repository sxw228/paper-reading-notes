# Three-Phase Power Converter-Based Real-Time Synchronous Generator Emulation

**作者**：Liu Yang, Jing Wang, Yiwei Ma, Jingxin Wang, Xiaohu Zhang, Leon M. Tolbert, Fei (Fred) Wang, and Kevin Tomsovic
**出处**：IEEE Transactions on Power Electronics, Vol. 32, No. 2, pp. 1651–1665
**年份**：2017
**DOI**：10.1109/tpel.2016.2553168
**Zotero key**：UH7E95KD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向 CURENT 输电级硬件测试平台（HTB），用模块化三相 VSI 在 PHIL 架构下高保真实时模拟同步发电机（SG），解答三问：① 选用何种接口算法（IA）；② 计及嵌入闭环的变流器动态时如何设计控制以减误差；③ 如何在有效频段量化评估精度并定位主误差源 [pdf:p1–p2 摘要与 Sec. I]。

### 方法机制
1. **电压型 ITM 与四阶 SG 模型**：以阻抗型 Nyquist 判据表明时延相位滞后主导电压型 ITM 稳定性；HTB 采用 10 kHz 开关频率并将仿真与控制同周期写入本地 DSP，消除商用实时仿真器通信时延，闭环带宽达 2 kHz（覆盖六阶 SG 频段），无需低带宽开环改进 IA [pdf:p3–p4 Sec. II]。因 SG 为 HTB 唯一电压源且电流控 VSI 无法空载启动，故取电压型 ITM；忽略定子变压器电动势并设 ω_r=1 p.u.，初版采用四阶双轴 SG 模型，在转子 dq 系集成下垂、AGC、调速器、汽轮机、AVR 与 PSS [pdf:p4 Sec. II]。
2. **负载无关单环 PI 与电流前馈**：VSI 端口满足 v_dq=G_v u_dq-Z_c i_dq，模拟器等效阻抗 Z_p=G_v Z_g+Z_c，要求 >100 Hz 频段内 G_v≈1 且 Z_c→0 [pdf:p5 Sec. III]。因 L_f 极小（0.5 mH，0.065 p.u.），忽略 L_f、R_f 后对象与负载无关，统一单环 PI 适配多数 RL 负载；为免增大 PI 恶化 Z_pdd 相位与 Z_pdq 幅值，增设经 5 kHz 滤波 F_I 的电流前馈 (L_fc s+R_fc)，大幅压低 Z_cdd、Z_cqq 幅值（但使 Z_cdd 相位偏离 -90°~90° 无源区，部分容性负载下更易失稳）[pdf:p5–p7 Sec. III]。
3. **幅相联合 L2 频域误差模型**：针对参考与输出比对无法暴露闭环偏差、原 TFP 仅评幅值的不足，在 0–200 Hz 按 dq 轴分别计算闭环传函 G_p 与原系统 G_o 的幅值/相位相对 L2 误差 A_ER、P_ER，并检验其对 AVR 开环裕度的扰动 [pdf:p8 Sec. IV]、[pdf:p10–p12 Sec. IV]。

### 精确边界条件
- **已验证范围**：① 双 VSI 背靠背 15 kVA/208 V 硬件实验（Inverter 1 为电压控 SG，Inverter 2 为电流源/ZIP 负载），验证前馈减跌落及 SG 模拟器与 Simulink 原系统稳态/暂态对比 [pdf:p6–p10 Fig. 15–19]；② Simulink 开关模型单机合闸与低阻重载仿真 [pdf:p8 Fig. 17–18]、[pdf:p11 Fig. 22]；③ 0–200 Hz 频域误差扫描与 AVR 开环 Bode 对比 [pdf:p10–p12 Table II–IV 与 Fig. 24]。
- **显式前置条件**：① HTB 变流器 75 kVA、10 kHz、L 滤波，装共模电感，**禁流零序电流**（仅支持正/负序含相间短路）[pdf:p2 Sec. I]、[pdf:p4 Sec. II]、[pdf:p6 Table I]；② 忽略磁链微分与转速偏差，采用无次暂态四阶 SG [pdf:p4 Sec. II]；③ 假定不过调制、谐波已滤、死区已补（主非理想项为 Δt），面向电网 RL 或中低频高阻负载 [pdf:p3 Sec. II]、[pdf:p5 Fig. 10]；④ 频域评估定励磁/定转速，AVR 评估假定机械时间常数远大于电气动态 [pdf:p11–p12 Sec. IV]。
- **本文未涵盖或未报告**：未涵盖三相短路实机测试（Future Work）、六/七阶 SG 实测、零序/单相接地故障、容性失稳实测、多 SG 并列实验及物理 SG 对标 [pdf:p2 Sec. I]、[pdf:p4 Sec. II]、[pdf:p7 Fig. 14]、[pdf:p9 Sec. IV]、[pdf:p12 Sec. V]；原文未报告 DSP 型号与离散算法、PI 比例增益 K_p、电压滤波 F_V 参数、L_fc 单位、Fig. 19 中 ZIP 负载参数与 DSP 采样率及 Table II–IV 跨表固定基准 [pdf:p5–p6 Sec. III]、[pdf:p8–p11 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **电压型 ITM**（式(1)）：i_L/V_s=(1/Z_L)e^{-sΔt}/(1+(Z_s/Z_L)e^{-sΔt})，G_LP=(Z_s/Z_L)e^{-sΔt} [pdf:p3 式(1)]。
- **四阶 SG 阻抗与励磁**（式(2)–(3)）：u_d=dψ_d/dt-ψ_qω_r-R_a i_d，u_q=dψ_q/dt+ψ_dω_r-R_a i_q；Z_gdd=Z_gqq=R_a，Z_gdq=-(X'_q T'_{q0}s+X_q)/(T'_{q0}s+1)，Z_gqd=(X'_d T'_{d0}s+X_d)/(T'_{d0}s+1)，G_gfd=0，G_gfq=1/(T'_{d0}s+1) [pdf:p4 式(2)–(3)]。
- **VSI 闭环增益与阻抗**（式(4)–(10)）：v_dq=G_v G_gf E_f-(G_v Z_g+Z_c)i_dq；简化对象 v_dLPF/d_d≈(V_dc/2)e^{-sΔt}F_V。记 D=1+(V_dc/2)G_PI F_V e^{-sΔt}，则 G_vd=G_vq=(V_dc/2)G_PI e^{-sΔt}/D，-Z_cqd=Z_cdq=(e^{-sΔt}-1)ω_r L_f/D；无前馈 Z_cdd=Z_cqq=(L_f s+R_f)/D，带前馈 Z_cdd=(L_f s+R_f-(L_fc s+R_fc)F_I e^{-sΔt})/D [pdf:p5–p6 式(4)–(10)]。
- **幅相 L2 误差与 AVR**（式(11)–(16)）：G_p=G_v G_gf/(G_v Z_g+Z_c+Z_L)，G_o=G_gf/(Z_g+Z_L)，ER_TFP=|(G_p-G_o)/G_o|；A_ER=(||A_p-A_o||_2/||A_o||_2)×100%，P_ER=(||P_p-P_o||_2/||P_o||_2)×100%；线性化 u_t=(U_d0/U_t0)u_d+(U_q0/U_t0)u_q，AVR 为 K_A/(T_e s+1)（K_A=200, T_e=0.01）[pdf:p10 式(11)–(14)]、[pdf:p12 式(15)–(16)]。

### 实验与仿真配置
900 MVA/20 kV 按同标幺缩比至 15 kVA/208 V（Table I）：R_a=0.0025、X_l=0.2、X_d=1.8、X_q=1.7、X'_d=0.3、X'_q=0.55 p.u.，T'_{d0}=8.0 s、T'_{q0}=0.4 s；V_dc=400 V、L_f=0.5 mH (0.065 p.u.)、R_f=0.02 Ω、f_sw=10 kHz，F_I 截止 5 kHz [pdf:p6 Table I]。硬件实验（Fig. 15）两共母线 VSI（L_1=L_2=0.5 mH）经 3.2 mH、0.155 Ω 线路互联，示波器 5.00 kS/s（10k 点）、DSP 10 kHz、LabVIEW 10 Hz；Simulink 合闸仿真（Fig. 17）t=2 s 投 1.5 mH (0.2 p.u.)+1 Ω (0.35 p.u.) 负载；Fig. 19 对比仿真中负载逆变器用平均模型；误差频段 0–200 Hz [pdf:p7–p11 Fig. 15–22]。

### 核心量化表

**表 1：0–200 Hz SG 模拟幅相相对误差（整合 Table II/III/IV，原表未印 `%`）** [pdf:p11 Table II–IV]

| 组别 | 扫描条件 | A_ERd | A_ERq | P_ERd | P_ERq |
|---|---|---:|---:|---:|---:|
| II | K_i=10（无前馈） | 0.25 | 10.25 | 50.36 | 57.41 |
| II | K_i=30（无前馈） | 1.11 | 3.79 | 7.17 | 7.32 |
| II | K_i=50（无前馈） | 0.52 | 1.59 | 8.12 | 10.34 |
| II | K_i=30（带前馈） | 0.72 | 2.37 | 2.5 | 3.42 |
| III | Δt=150 μs | 0.72 | 2.37 | 2.5 | 3.42 |
| III | Δt=400 μs | 1.73 | 5.54 | 4.96 | 8.77 |
| III | Δt=800 μs | 2.53 | 4.67 | 25.25 | 36.26 |
| IV | 3.2Ω(1.11p.u.)/5.2mH(0.68p.u.) | 0.42 | 0.81 | 4.39 | 3.45 |
| IV | 2.2Ω(0.69p.u.)/4.2mH(0.55p.u.) | 0.56 | 1.28 | 5.09 | 4.17 |
| IV | 1.2Ω(0.43p.u.)/3.2mH(0.42p.u.) | 1.11 | 3.79 | 7.17 | 7.32 |

**表 2：稳定裕度、屏显实测与极端工况量化索引** [pdf:p3 Fig. 5]、[pdf:p7 Fig. 16]、[pdf:p11–p12 Fig. 22–24]

| 验证项 | 工况 | 显式量化结果 | 页 |
|---|---|---|---|
| ITM 时延裕度 | Z_s=0.1s+1.2, Z_L=0.2s+1 | 0.5 ms：Gm=1.02 dB, Pm=50.6°；1 ms：Gm=-0.596 dB, Pm=-59.1° | [pdf:p3 Fig. 5] |
| 前馈示波器 | Case 1(0) vs Case 2(0.5e-3) | 线电压 RMS：198.9 V vs 199.1 V；Case 2 电压暂降更小 | [pdf:p7 Fig. 16] |
| 低阻重载误差 | R_L=0.2 Ω, L_L=3.2 mH | Sys II 显著偏离 Sys I，计算幅值误差 171% | [pdf:p11 Fig. 22b] |
| AVR 开环裕度 | (a)3Ω,2mH；(b)2Ω,0 | (a) G_ot 55dB/77.9° vs G_pt 55.8dB/77.8°；(b) 55.2dB/78.2° vs 56.5dB/78.1° | [pdf:p12 Fig. 24] |

> **原稿口径微差**：① Table II 第 4 行与 III 首行全同、II 第 2 行与 IV 末行全同，跨表固定参数未在表注单列；② 按 15 kVA/208 V 基准 2.884 Ω，Table IV 中 2.2 Ω 印作 0.69 p.u.、1.2 Ω 印作 0.43 p.u.（理论约 0.76/0.42 p.u.），上表照录原稿；③ p5 引 [42] 说明 0.01 s/100 Hz，p11 同句误引 [44]；式(8) 编号排至 p6，式(9) Z_cdd、Z_cdq 未冠负号；p10 一处将 phase response 印作 frequency response，p12 末段将 TFP 印作 TPF [pdf:p5–p6 式(8)–(9)]、[pdf:p10–p12 Table II–IV 与 Sec. V]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题录/摘要/I | 题名、8 位作者、DOI、PHIL 与传统模拟综述 | 核对元数据与立题背景 |
| [pdf:p2 Fig. 1] | Fig. 1, I–II | HTB 硬件/控制室架构图、75 kVA 缩比与零序约束 | 核查 HTB 架构与零序边界 |
| [pdf:p3 Fig. 2–5] | Fig. 2–5, (1) | PHIL 框图、电压/电流型 ITM、0.5/1 ms Bode 图 | 查 ITM 电路与 Gm/Pm 标值 |
| [pdf:p4 Fig. 6–7] | Fig. 6–7, (2)–(3) | 电压输入 SG 框图、含 AVR/PSS/AGC 总框图与四阶式 | 复核 SG 闭环与四阶模型 |
| [pdf:p5 Fig. 8–11] | Fig. 8–11, (4)–(8) | VSI 结构、dq 模型、300% 过载简化 Bode 图、式(8) 矩阵 | 核对对象简化频段与耦合 |
| [pdf:p6 Table I] | Table I, Fig. 12–13 | 15 kVA 参数表、Z_p 变 K_i Bode、前馈 d 轴框图、(9)–(10) | 核对主参数、无源区与前馈 |
| [pdf:p7 Fig. 14–16] | Fig. 14–16 | 变 L_fc/R_fc Bode、双 VSI 实验接线、Case 1/2 示波器/DSP | 回查线路阻抗与屏显 RMS |
| [pdf:p8 Fig. 17–18] | Fig. 17–18, III–IV | Simulink 合闸负载图、Case I/II 波形、误差方法综述 | 核对仿真负载与闭环失真 |
| [pdf:p9 Fig. 19] | Fig. 19 | 实测与原系统仿真 6 子图对比（频率、有功、v_dq、i_dq） | 检查负载突加实测吻合度 |
| [pdf:p10 Fig. 20–21] | Fig. 20–21, (11)–(14) | SG 模拟闭环框图、d 轴 Bode 对比、A_ER/P_ER 公式 | 复核扩展 TFP 与相频差异 |
| [pdf:p11 Table II–IV] | Table II–IV, Fig. 22 | 增益/时延/负载三误差表、正常与 0.2 Ω 电流波形 | 精查全表数据与 171% 偏差 |
| [pdf:p12 Fig. 23–24] | Fig. 23–24, (15)–(16), V | AVR 框图、线性化式、两负载 G_ot/G_pt Bode 与结论 | 核对 AVR 裕度与短路展望 |
| [pdf:p13 Refs] | Refs [2]–[46] | 模拟电网、RTDS、PHIL 接口与 HTB 前期系列文献 | 追引 HTB [27]–[34] 与 [38] |
| [pdf:p14 Refs/简介] | Refs [47]–[54], 简介 | TFP 文献 [50]–[52]、线路模拟 [54] 及前 6 作者简历 | 追引 TFP 出处与作者背景 |
| [pdf:p15 简介] | 简介（续） | Fei (Fred) Wang 与 Kevin Tomsovic 简历与照片 | 核对项目负责人背景 |
