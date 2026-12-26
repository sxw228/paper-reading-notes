# FPGA-Based Device-Level Electro-Thermal Modeling of Floating Interleaved Boost Converter for Fuel Cell Hardware-in-the-Loop Applications

**作者**：Hao Bai, Chen Liu, Shengrong Zhuo, Rui Ma, Damien Paire, Fei Gao
**出处**：IEEE Transactions on Industry Applications, Vol. 55, No. 5, pp. 5300–5310（2018 IEEE ITEC 扩展期刊版）
**年份**：2019
**DOI**：10.1109/tia.2019.2918048
**Zotero key**：Y9DDITL4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向燃料电池电动车（FCEV）四相浮地交错升压变换器（FIBC）的控制器硬件在环（HIL）开发，需实时输出系统级电气响应与器件级开关瞬态、损耗及结温；但纳秒级瞬态分辨率与非线性器件迭代在实时仿真中存在算力冲突 [pdf:p1–p2]。

### 方法机制
本文基于两值电阻模型 [pdf:p2 Ref.17] 与简化行为 IGBT 模型 [pdf:p2 Ref.16] 构建 FPGA 双层解耦电热架构 [pdf:p2 Fig.2]：
1. **系统级显式撕裂（500 ns，40 MHz）**：静态开关以戴维南支路（V_S,R_S / V_D,R_D）表征；前向欧拉将步初电感、电容转为受控源，拆分为 4 个同构相子电路（SUB1–4）和 1 个输入/输出子电路（SUB5）并行求解，按 PWM 与电感电流符号判定导通、续流或 DCM 全关断 [pdf:p3 Fig.3–5]，并按离散极点在单位圆内验明 500 ns 稳定 [pdf:p3–p4]。
2. **瞬态参数计算（TPC）与五阶段动态模型（5 ns，200 MHz）**：设 C_ge 恒定、C_cg 两段线性化（C_cg(s)/C_cg(l)）、拖尾用一阶 R_tail-C_tail，将感性开关各分 5 段，借 LUT（e^x、ln x、1/x、转移特性及 I_rr）算段长与斜率 [pdf:p4–p6 Fig.6–7, Fig.11]。40 MHz SCTL 中单套流水线 TPC 分 4 周期输出四相参数 [pdf:p6 Fig.10]；200 MHz 下四相各独占 II=1 流水线动态模块，无迭代每 5 ns 输出 v_ce、i_c 与 P_L=v_ce·i_c [pdf:p6–p7 Fig.12]。
3. **四阶 Foster 热网与电热耦合**：拟合手册曲线建 4 阶 Foster RC 网络（后接硅脂 1 阶+散热器 2 阶至 T_a），后向欧拉算结温 T_j [pdf:p5 Fig.8–9]，经高低标称温度线性插值修正 IGBT 静态与转移特性 [pdf:p5–p6 Eq.(23)]。

### 精确边界条件
- **已验证范围**：四相 FIBC + CM100DY-12H。开环 10 kHz 对标 Simulink/SPS [pdf:p7–p8 Fig.13, Table III]；开关瞬态（R_g=50 Ω）与 0.5 s 结温曲线（5/10/20 kHz，R_g=30 Ω）对标 Saber [pdf:p8 Fig.14–15, Table IV] [pdf:p10]；NI-7975R 同片运行嵌入式 PI 控制器与模型（10 kHz），验证电流阶跃（15↔30 A）、电压阶跃（150↔300 V）、负载扰动（10↔20 Ω，300 V）与相 1/3 开路故障（300 V/10 Ω，5.5 s 后健康相结温达稳态且超 200 °C）[pdf:p8–p9 Fig.16–17]。
- **显式前置条件**：显式欧拉稳定性依赖步长（仅验 500 ns）[pdf:p3–p4]；动态波形为单向驱动分段近似，不回灌步内网络迭代且未计寄生电感 [pdf:p4] [pdf:p8]；温变仅按两点线性插值修正 IGBT 静态/转移特性 [pdf:p5–p6]；I_rr 依赖手册曲线或离线解式 (24) 建 LUT [pdf:p4] [pdf:p9]。
- **本文未涵盖或未报告**：定点字长/位宽；Table II 按子模块或 PI 控制器拆分的资源；500 ns 内系统级周期预算详表；结温对标 Saber 定量误差（仅曲线）；二极管开关瞬态与结温验证；>20 kHz 工况；独立物理控制器或真实功率级样机实测。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **网络** [pdf:p3 Eq.(1)–(6)]：前向欧拉 $i_L^{n+1}=i_L^n+\frac{h}{L}v_L^n$、$v_C^{n+1}=v_C^n+\frac{h}{C}i_C^n$；SUB1–4 解 $v_{ce}^{n+1}, i_d^{n+1}$；SUB5 得 $v_{out}^{n+1}=V_{c1}^{n+1}+V_{c2}^{n+1}-V_{in}$、$i_{in}^{n+1}=I_L^{n+1}-i_{out}^{n+1}$；电容电流/电感电压见式(5)–(6)。
- **动态开关** [pdf:p4–p5 Eq.(7)–(20)] [pdf:p9 Eq.(24)]：门极 $C_{ge}\dot{v}_{ge}=C_{cg}(\dot{v}_{ce}-\dot{v}_{ge})+(V_g-v_{ge})/R_g$；开通 $\Delta t_{on2}=(1+I_{rr}/I_L)\Delta t_{ir}$、$k_{vf1}=(V_{ge(pl)}-V_g)/(R_g C_{cg})$（式(9)–(14)，阶段4切 $C_{cg(l)}$）；$I_{rr}$ 峰值时刻 $t_s$ 由式(24)离线求得；关断拖尾 $i_0/I_L=(\alpha\tau_{tail}/\Delta t_{off4})(1-e^{-\Delta t_{off4}/\tau_{tail}})$、$k_{if}=(1-i_0/I_L)k_{imos}$、$i_c=i_0 e^{-t/\tau_{tail}}$。
- **热网与温补** [pdf:p5–p6 Eq.(21)–(23)]：$Z_{th}(t)=\sum_{i=1}^4 R_i(1-e^{-t/\tau_i})$；后向欧拉 $T_j(t)=T_c(t)+\sum_{i=1}^4[M_i P_L(t)+N_i v_{Cth,i}(t-\Delta t)]$；温补按 $T_{min}\sim T_{max}$ 线性插值。

### 实验配置
- **平台**：NI PXIe + NI-7975R（XC7K410T）+ NI 5741 DAC + PXIe-8135 + Tek MSO2024B；定点，LabVIEW IP Builder + Vivado HLS；系统级 40 MHz（500 ns），器件级 200 MHz（5 ns）[pdf:p6–p8 Fig.16]。
- **参数**：CM100DY-12H 简化模型 V_S=1.30V, R_S=7.4mΩ, V_D=0.65V, R_D=10.6mΩ, C_ge=5nF, C_cg(s)=0.5nF, C_cg(l)=10nF, α=0.5, τ_tail=100ns, τ_rr=50ns, R_g=50Ω(Fig.14)/30Ω(Fig.15) [pdf:p10]。电路共 V_in=72V, f_s=10kHz；开环 R_L=10Ω, L=400μH, C=200μF [pdf:p7]；闭环 L=800μH, C=1mF [pdf:p8]。

### 核心量化表
**表 1：XC7K410T 时序（Table I，cycles）与资源（Table II）** [pdf:p7 Table I–II]（文本层缺表身，核自页图）

| 模块(Table I) | 时钟 | II | 延迟 | 资源(Table II) | 总量 | 已用 | 占比 |
|---|---:|---:|---:|---|---:|---:|---:|
| Network Solution | 40MHz | 2 | 1 | Total Slices | 63550 | 24527 | 38.6% |
| Control Unit | 40MHz | 1 | 0 | Slice Regs | 508400 | 69361 | 13.6% |
| TPC module | 40MHz | 1 | 6 | Slice LUTs | 254200 | 63294 | 24.9% |
| Dynamic(×4) | 200MHz | 1 | 19 | Block RAMs | 795 | 95 | 11.9% |
| Thermal(×4) | 200MHz | 5 | 4 | DSP48s | 1540 | 284 | 18.4% |

**表 2：系统级误差（Table III vs SPS）与瞬态指标（Table IV vs Saber，R_g=50 Ω）** [pdf:p8 Table III–IV]

| 状态量 | 误差 | 开关指标 | FPGA | Saber |
|---|---:|---|---:|---:|
| i_L1/i_L2 | 0.110%/0.108% | t_d(on)/t_r | 143/92 ns | 163/82 ns |
| i_L3/i_L4 | 0.118%/0.113% | t_d(off)/t_f | 1441/419 ns | 1430/391 ns |
| v_C1/v_C2 | 0.020%/0.019% | I_rr | 18.3 A | 20.1 A |
| 最大误差 | <0.12% | P_L(max)^on/off | 23.5/18.0 kW | 24.1/17.7 kW |

> **原稿微差注记**：(1) 正文/附录 B 写 CM100DY-12H [pdf:p7] [pdf:p10]，Fig.9 标题印 CM120DY-12H [pdf:p5]；(2) 式(3)与正文复用 I_L^(n+1) 表单相/四相总电流 [pdf:p3]；(3) 式(11)斜率 k_ir 与式(12)分母 k_i1^on 不一致，Stage 3 正文米勒电压印 V_ge(gl)（式/Fig.7 为 V_ge(pl)）[pdf:p4]；(4) 附录 B 二极管第 3 热容印 C_th3^T、散热器第 1 热容印 C_th^G（对应 Fig.8 之 C_th3^D, C_th1^H）[pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产编号 | 展示内容 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | 题名/摘要/脚注/Sec.I | 书目、ITEC 2018 扩展源流与动机 | 核书目/DOI |
| [pdf:p2] | Fig.1–2, Sec.I–II.A | FIBC 主拓扑与双层电热框图 | 查拓扑/接口 |
| [pdf:p3] | Fig.3–5, Eq.(1)–(6) | 显式撕裂、SUB1–5、DCM 与式(3) | 核电路/矩阵 |
| [pdf:p4] | Fig.6–7, Eq.(7)–(14) | 离线/简化模型、五段示意与开通式 | 查 C_cg/开通 |
| [pdf:p5] | Fig.8–9, Eq.(15)–(22) | 拖尾推导、Foster 热网与拟合表 | 核热网/拟合 |
| [pdf:p6] | Fig.10–11, Eq.(23) | 温补、40MHz 调度与 TPC 硬件图 | 查复用/LUT |
| [pdf:p7] | Table I–II, Fig.12–13 | 时序/资源表、200MHz 流水线与 SPS 对比 | 直看原表/波形 |
| [pdf:p8] | Table III–IV, Fig.14–16 | 误差/开关表、瞬态/结温与 NI 台架 | 直看原表/Saber |
| [pdf:p9] | Fig.17(a)–(d), Eq.(24) | 4 组闭环示波器实拍与 App.A | 核刻度/故障温升 |
| [pdf:p10] | App.B, Ref.[1]–[27] | 电气/热网参数、文献表与一作简介 | 复现参数/核笔误 |
| [pdf:p11] | 其余 5 位作者简介 | Chen Liu 至 Fei Gao 履历 | 查作者背景 |
