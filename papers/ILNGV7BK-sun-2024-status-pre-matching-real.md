# A status pre-matching method for the real-time simulation of power electronic converters

**作者**：Zonghui Sun, Xizheng Guo, Shinan Wang, Xiaojie You
**出处**：International Journal of Electrical Power and Energy Systems, Vol. 155, 109671
**年份**：2024
**DOI**：10.1016/j.ijepes.2023.109671
**Zotero key**：ILNGV7BK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：FPGA 实时仿真中，电阻开关模型（RSM，以 Ron/Roff 替开关）优于需预分析全模式的理想开关函数（ISF）与高频虚假振荡的伴随离散电路（ADC），但开关状态 σ(k) 与电压 v_sw(k) 耦合，常规迭代需多次迭代、增大步长与开销；电感电流法忽略闭锁易振荡，直接映射法（DMM）难覆盖全模式且受网络耦合制约 [pdf:p1–p2 Sec. 1–2.1]。本文提出状态预匹配法（SPM）及定点 FPGA 实现，无需预分析即可非迭代覆盖全模式与死区 [pdf:p1–p2 Abstract/Sec. 1]。

**方法机制**：
1. **SPM 判据**：对 p 开关桥臂将 v_sw=Nz 逐行除以首列绝对值化为首列 ±1 的 N* 以减半乘法，并行代入 2^p 种 Ron/Roff 组合检验电压符号 sgn[v_sw] 与门极自洽性，唯一满足 S_i=1 者即当前状态；门极仅限域逻辑、不增乘法且含死区 [pdf:p3 Sec. 2.2]。
2. **解耦与免除法**：三相背靠背变换器（3-ph BTBC）于电容 C 拆为子系统 I/II，按前向欧拉（FE）显式更新，状态乘法由 40 次（5×8）降至 18 次（2×6 与 2×3，降 55%） [pdf:p3–p4 Sec. 3.1]；引入 w_i=v_C·Gon、w_v=i_L·Roff 消除除法，得半桥 4 态不等式，六半桥共需 7 次开关乘法 [pdf:p4–p5 Sec. 3.2] [pdf:p6 Sec. 4]。
3. **定点 FPI 架构**：单步依次执行向量组合、状态更新、开关更新、ROM 选择与输出更新，采用定点（FXP）全并行实现（FPI）；基于 Xilinx DSP48 Macro（Tier 模式、25×18 bit）与 Split Module 拆分高低位，分别以 4/2 个 DSP48 完成状态与开关常系数乘法 [pdf:p5–p7 Sec. 4–5]。

**精确边界条件**：
- **已验证范围**：BTBC（10 kHz，不控整流+SPWM）0.1 s/25 ns 离线精度 [pdf:p5 Sec. 3.3] 与 XC7K325T 40–250 MHz FPI 资源（40 MHz 组合对应 25 ns） [pdf:p6–p7 Sec. 4]；100 kHz LLC（58 MHz/17.2 ns）在 AX7325B+14 bit AD9767 DAC 上的示波器实测与资源 [pdf:p6–p7 Sec. 5]。
- **显式前置条件**：SPM 适用于 FE 等显式法 [pdf:p3 Sec. 2.2]；低位（m_L,z_L）须至少比乘法器输入少 1 bit [pdf:p6 Sec. 4]；位宽压缩仅宜用于开关常系数，原文不建议简化跨状态差异大的 M_sub [pdf:p6 Sec. 4]。
- **本文未涵盖或未报告**：BTBC 无 FPGA 示波器波形、无有源整流/死区误差，且 Simulink REF 模型/求解器/步长未报告；LLC 未报告 Ron/Roff 阻值、参考误差与 DAC 比例；Table 4 中 100–250 MHz 流水级数与有效步长未报告；BTBC 状态 51 DSP48、LLC 共 33 DSP48 零项裁剪细则未展开；隐式离散与外接控制器闭环 HIL 未涉及。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **状态空间** [pdf:p2 Eq. (1)–(5)]：ẋ=A^σx+B^σu，y=C^σx+D^σu；x(k)=x(k−1)+h[γẋ(k)+(1−γ)ẋ(k−1)]（γ=0/1/0.5 为 FE/BE/梯形）；i_sw=G_swv_sw，v_sw=[C^σ D^σ][x;u]。
- **通用 SPM** [pdf:p3 Eq. (6)–(14)]：v_sw=Nz（v_sw>0 时 sgn=1 否则 0）；w_pj=N_pjz_j/|N_p1|，sgn[v_sw]=sgn([∑w_1j,…,∑w_pj]^T)；二极管 S_sw=sgn[v_sw]、IGBT S_sw=sgn[v_sw]‖g_sw，并行取唯一 S_i=1 之 σ_hi（注：Eq. (8) 印作 N_1q/N_11 与 N_pq/|N_pq|，与正文及 Eq. (10) 分母 |N_p1| 不一 [pdf:p3 Eq. (8) 与 Eq. (10)]）。
- **BTBC 与半桥** [pdf:p4–p5 Eq. (15)–(28)]：v_C(k)=v_C(k−1)+(h/C)[i_1(k−1)+i_2(k−1)]，x_sub(k)=M_sub^σ(k−1)z_sub(k−1)。令 w_i=v_C·Gon、w_v=i_L·Roff，自然换流：σ_h0:v_C≥|w_v|；σ_h1:w_i≥i_L&&v_C<−w_v；σ_h2:w_i≥−i_L&&v_C<w_v；σ_h3:w_i<|i_L|（对应 Roff/Ron 四组合）；门极 (1,0) 按 w_i≥−i_L 判 σ_h2/σ_h3，(0,1) 按 w_i≥i_L 判 σ_h1/σ_h3，(1,1) 取 σ_h3。误差 e=‖e_s−e_r‖_2/‖e_r‖_2。

**实验配置**：
- **平台**：AX7325B（XC7K325TFFG900-2：203,800 LUT、407,600 FF、445 BRAM、840 DSP48）、四通道 14 bit AD9767 DAC、Tektronix 示波器、Vivado/Simulink [pdf:p5–p7 Sec. 3.3–5]。
- **BTBC**：L_rec=L_inv=5 mH，C=1000 μF，R_load=20 Ω，V=220 Vrms/50 Hz，f_S1-6=10 kHz，Ron=10^-3 Ω，Roff=10^5 Ω [pdf:p4 Table 1]；定点（符+整+小）M 30(1+4+25)、z 40(1+9+30)、Roff/Gon 18(1+17+0)，拆分 z_H=z[39:24],z_L=z[23:0],m_H=m[29:17],m_L=m[16:0] [pdf:p6 Sec. 4/Table 3]。
- **LLC**：n=1.5，L_r=25 μH，C_r=40 nF，L_m=150 μH，C_o=1000 μF，R_o=30 Ω，u_S=600 V，100 kHz，Ron/Roff 未报告；x=[i_Lr,i_Lm,v_Cr,v_o]^T（20 状态+4 开关乘），58 MHz/17.2 ns；定点 M 30(1+4+25)、z 40(1+14+25)、Roff/Gon 16(1+15+0) [pdf:p7 Sec. 5/Table 5–6]。

**核心量化**：
- **BTBC 离线精度（0.1 s/25 ns，Table 2）** [pdf:p5 Sec. 3.3/Table 2]：e/最大绝对误差：i_reca 0.0042%/<1e-3 A、i_inva 0.0047%/<1e-3 A、v_C 0.0001%/<2.5e-3 V、v_ao 0.0001%/<5e-4 V。

| 方案 | 拓扑 | 步长 | LUTs | FFs | BRAMs | DSP48s | FPGA | 格式 |
|---|---|---|---|---|---|---|---|---|
| 本文 | BTBC(10k) | 25 ns | 5192(2.55%) | 259(0.06%) | 12(2.70%) | 65(7.74%) | XC7K325 | FXP(40,30)/(30,25) |
| 本文 | LLC(100k) | 17.2 ns | 1356(0.67%) | 204(0.05%) | 5(1.12%) | 33(3.93%) | XC7K325 | FXP(40,25)/(30,25) |
| [7] | BTBC | 36 ns | 116670(38%) | 68920(11%) | 1202kb(3%) | 762(27%) | XC7VX485 | Single FP |
| [13] | LLC | 25 ns | 1095(0.5%) | 1697(0.4%) | 22(4.9%) | 88(10.48%) | XC7K325 | FXP(32,29)/(25,22) |

- **Table 4 与实测**：BTBC 40 MHz 65 DSP48 含开关 14(1.67%)、状态 51(6.07%)；100/200/250 MHz 时 LUT 5380/5432/5502（原稿均印 2.55%）、FF 527(0.13%)/1033(0.25%)/1422(0.35%)，BRAM 12(2.7%) 与 DSP48 65(7.74%) 不变 [pdf:p6 Sec. 4] [pdf:p7 Table 4] [pdf:p8 Table 7]。[13] LLC 为 500 kHz [pdf:p2 Sec. 1]；本文 LLC 示波器（Fig. 11）半周期 Δt=5.0000 μs（100 kHz），DAC 端 i_Lr(Ch1) 峰 1.92 V、i_Lm(Ch2) 峰 660 mV（1.00 V/div） [pdf:p7 Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与资产 | 展示内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 题头、Abstract、Sec. 1 | 题名、作者、DOI；ISF/ADC/RSM 综述 | 核对元数据与准则 [9] |
| [pdf:p2] | Sec. 1–2.2、Eq. (1)–(5)、Fig. 1–2 | DMM 局限；离散化；状态机与迭代流 | 核对开关极性与迭代 |
| [pdf:p3] | Sec. 2.2–3.1、Eq. (6)–(14)、Fig. 3 | 通用 SPM（Eq. (8) 印错）；BTBC 拓扑 | 核对推导与 Eq. (8) |
| [pdf:p4] | Sec. 3.1–3.2、Table 1、Eq. (15)–(21)、Fig. 4 | Table 1；电容解耦图；N→N* 化简 | 核对参数与解耦推导 |
| [pdf:p5] | Sec. 3.2–4、Eq. (22)–(28)、Table 2、Fig. 5 | 免除法判据；Table 2；Fig. 5 波形 | 核对不等式与误差曲线 |
| [pdf:p6] | Sec. 4–5、Fig. 6–7、Table 3 | Fig. 6 求解器；Fig. 7 乘法；Table 3 | 核对数据流与位宽 |
| [pdf:p7] | Sec. 4–6、Fig. 8–11、Table 4–6 | Fig. 8 互连；Table 4–6；Fig. 9–11 | 核对微架构、Table 4、屏显 |
| [pdf:p8] | Sec. 6、Table 7、Refs [1]–[15] | Table 7 跨文献对比；结论与参考文献 | 核对总表与书目 |
