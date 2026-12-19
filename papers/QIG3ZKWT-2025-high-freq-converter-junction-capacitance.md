# Method for the Real-Time Simulation of High Switching Frequency Power Electronic Converter Considering Switch Junction Capacitance

**作者**：Zonghui Sun, Xizheng Guo, Shinan Wang, Yue Li, Yule Wang, Yongjie Yin, and Xiaojie You
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, Vol. 13, No. 1, pp. 1256–1268
**年份**：2025
**DOI**：10.1109/JESTPE.2024.3494026
**Zotero key**：QIG3ZKWT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高频变换器 FPGA 实时仿真中，ADC 模型虚拟损耗大；R_ON/R_OFF 模型忽略开关暂态，无法判别软/硬开关（SSOP/HSOP）或优化死区，且自然换流器件需迭代判别，推高资源与步长 [pdf:p1 Sec. I]。文献 [19] 在后向欧拉（BE）下并联结电容，但列为状态变量致维数激增、取值受对角占优约束脱离器件参数且仍需迭代 [pdf:p2 Sec. I–II]。本文提出计及结电容的降维非迭代 BE 建模与 FPGA 实现，在全桥 LLC 上实现 30 ns、250 kHz 验证 [pdf:p1 Abstract]。
- **四环节机制**：
  1. *线性电荷等效结电容*：针对 LLC 中 MOSFET 关断沟道电流归零的“特殊模式”，以 C_oss=C_gd+C_ds 表征结电容，并用单周期等电荷常值电容 C_Q,eq(V_DS) 替代变容 C_oss(v)（手册曲线双指数拟合积分）[pdf:p2 Eq. (1)–(3)]；硬件对标按 [26] 将变压器 C_W 折算入 C_sw [pdf:p7–p9 Sec. V.B]。
  2. *BE 伴随离散与降维方程*：BE 离散 i_Csw 得电导 G_Csw=C_sw/Δt 并联历史电流源 j(k)=G_Csw·v_sw(k−1)，再与 R_sw 合并为 R*_sw，结电容不入状态向量（LLC 8 维降 4 维）[pdf:p3 Fig. 2, Eq. (4)–(8)] [pdf:p6]。利用 j_a−j_b 差值结构与独立电容节点 KCL，压缩得方程 (15)，LLC 状态更新乘法由 (9) 的 72 次、(10) 的 52 次降至 40 次（降 44.4%/23.1%）[pdf:p4 Eq. (14)–(15)] [pdf:p6 Table I]。
  3. *半桥解耦非迭代判别*：半桥 4 态 σ_h0–σ_h3 按门极分强迫 σ_hc 与自然换流 σ_hd [pdf:p4 Eq. (16)–(17)]；归一化矩阵 N*(k) 使符号判定乘法减半，得 (i*_h,v_h) 唯一四分区 [pdf:p4–p5 Eq. (18)–(24), Fig. 3]；两步线性外推加历史电流差预测 i*^p_h、v^p_h 得 σ^p_hd，依自然换流必经封锁态 σ_h0 按 (27) 校正（预测态变即置 σ_h0，否则沿用上拍），取消迭代并解耦桥臂 [pdf:p5 Fig. 4, Eq. (25)–(27)]。单步顺序执行更新状态→更新 x(k)→更新开关电压三阶段 [pdf:p5–p6 Fig. 5]。
  4. *定点 FPGA 架构*：XC7K325T 上状态/电压/输入为 50 位定点 (50,35)，矩阵元素 25 位 (25,23)；DSP48（tier 25×18）拆三段算 50×25（耗 3 块），固定 u_s 时状态更新 36 次乘法用 108 DSP48，无流水线最高 33 MHz、步长 30 ns [pdf:p6–p7 Sec. IV.B, Fig. 7]。
- **边界、未报告项与微差**：适用桥式拓扑，要求 i_h、v_h 连续且 MOSFET 处“特殊模式” [pdf:p2] [pdf:p5]。局限：(27) 可致提前/滞后 1 拍入封锁态 [pdf:p5]；有限步长致 (29) 开关电流呈阶梯 [pdf:p8–p9]；死区非 30 ns 整倍（140 ns）时拐点有偏，整倍（180 ns）时一致 [pdf:p9–p10]；未计杂散电感致硬开关振荡缺失 [pdf:p10–p11]。未报：仅验两台 LLC，未报 BRAM 矩阵条数与寻址、基线 [8] 位宽、Simulink 求解器/步长及实时对比实测的二范数误差值 [pdf:p7–p10]。原稿微差：① Sec. V.A 称 Fig. 8(b) 为 i_Lm，实际为 v_Cr，且图注写 (Exp) 而图例为 Ref [pdf:p7–p8]；② Fig. 11(j) 图例 v_Cr 而图注印 v_Lr [pdf:p9]；③ FF6MR12KM1P 375 V 结电容在 Sec. V.A/Table IV 为 2.11 nF，附录为 2.2 nF [pdf:p7] [pdf:p11]；④ Eq. (21) 印 i_h(k)，实际用 i*_h(k) [pdf:p4–p5]；⑤ Sec. IV.B 称 DSP48 较 [8] 约增 5%，Table II 实数 139(16.55%) vs 88(10.48%)，差 6.07 百分点（+51 块）[pdf:p7]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：C_Q,eq=(1/V_DS)[(a/b)(e^(bV_DS)−1)+(c/d)(e^(dV_DS)−1)] [pdf:p2 Eq.(3)]；R*_ON/OFF=(R_ON/OFF/G_Csw)/(R_ON/OFF+1/G_Csw)，x(k)=M^σ_A x(k−1)+M^σ_B u(k)+M*^σ_1 v_1(k−1)+M*^σ_2 v_2(k−1)（LLC 详式见附录）[pdf:p3–p4] [pdf:p11]；i*^p_h=G_Csw[v_swa(k−1)−v_swb(k−1)]+2i_h(k−1)−i_h(k−2)，e=‖ξ_s−ξ_r‖_2/‖ξ_r‖_2，i_sw(k)=G_Csw[v_sw(k)−v_sw(k−1)]+v_sw(k)/R_sw(k) [pdf:p5] [pdf:p7–p8]。
- **硬件与样机（AX7325B/XC7K325T + AD9767 14-bit 125-MSPS DAC）** [pdf:p6–p9 Table III–IV, VI–VII] [pdf:p11]：
  - *32 kHz(10kW,375V)*：L_r=3μH, L_m=450μH, C_r=8μF, C_o=650μF, R_o=9Ω, n=1.25；FF6MR12KM1P(8.5mΩ, C_sw=2.11/2.2nF)+DSEP2X61-12A(6.2mΩ, 48pF), R_off=100kΩ；C_W=1525.5pF 折算后 C_sw=3.67nF。
  - *250 kHz(400W,200V)*：L_r=14μH, L_m=75μH, C_r=29nF, C_o=330μF, R_o=5Ω, n=17/3；NTBG020N120SC1(20mΩ, C_sw=750pF)+IPB060N15N5(6.2mΩ, 48pF), R_off=100kΩ；C_W=840pF 折算后 C_sw=1.32nF。
- **FPGA 资源（Table II，总量 203,800 LUT/840 DSP48/445 BRAM/407,600 FF）**：本文(33MHz,30ns) 8,903(4.37%)/139(16.55%)/20(4.49%)/1,782(0.44%)；文献 [8] 1,095(0.54%)/88(10.48%)/22(4.94%)/1,697(0.42%) [pdf:p7 Table II]。
- **精度与实测**：30kHz/10kW/死区 700ns/0.01s 离线二范数误差（Table V）：i_Lr 0.12%、v_Cr 0.14%、v_sw1 0.37%、i_sw1 0.57% [pdf:p8]。30ns 实时实测：30kHz/10kW SSOP(700ns 死区，含误差图)[pdf:p9 Fig. 11]；200kHz/320W(SSOP 死区 250/暂态 150ns；HSOP 140/120ns)；250kHz/280W(SSOP 300/240ns；HSOP 180/180ns)[pdf:p9–p10 Fig. 13]。

|方法|拓扑|步长|离散|频率|Table VIII 特征 [pdf:p10]|
|---|---|---|---|---|---|
|[8]|LLC|25ns|BE|500kHz|无暂态；未计死区|
|[25]|SLR|100ns|ZR|10kHz|无暂态；不识封锁态致振荡|
|[13]|Boost|5/25ns|FE双级|40kHz|器件级非实时；FE不稳定|
|[14]|Boost|5/400ns|BE系统|20kHz|不识半桥封锁态致振荡|
|[16]|Ac-dc-ac|25ns|预测校正|2kHz|计算量大；稳定性无保证|
|[17]|Dc-dc-ac|50ns|BE+FE|10kHz|FE致模型不稳定|
|[18]|DAB|5ns|FE|40kHz|FE致模型不稳定|
|[19]|3-ph Inv|80ns|2nd BE|200kHz|计算量大；需迭代；非真实参数|
|本文|LLC|30ns|BE|250kHz|可模拟暂态；低资源；高硬件精度|

## 3. 视觉与证据地图（逐页回查索引）

|页|印刷页|定位与回查指引|
|---|---|---|
|[pdf:p1]|1256|元数据/基金；Sec.I（ADC与R_ON/R_OFF问题）|
|[pdf:p2]|1257|[15]–[20]述评；Sec.II、Eq.(1)–(3)（C_Q,eq拟合）|
|[pdf:p3]|1258|Fig.1–2（状态机/半桥BE等效）；Eq.(4)–(12)|
|[pdf:p4]|1259|Sec.III.B–C、Eq.(13)–(22)（方程15/N*/Eq.21微差）|
|[pdf:p5]|1260|Fig.3–4（四分区与封锁路径）；Eq.(23)–(27)|
|[pdf:p6]|1261|Fig.5–7（流程图/LLC/DSP48拆位）；Table I|
|[pdf:p7]|1262|Table II资源、Table III–IV(32kHz参数)、Sec.IV.B–V.B|
|[pdf:p8]|1263|Fig.8离线图、Table V、Table VI–VII、Fig.9–10、Eq.(29)|
|[pdf:p9]|1264|Fig.11(30kHz实测/误差，j微差)、Fig.12样机照|
|[pdf:p10]|1265|Fig.13(200/250kHz SSOP/HSOP与拐点/振荡)；Table VIII|
|[pdf:p11]|1266|Sec.V.C、VI；Appendix（LLC矩阵/拟合参数/2.2nF微差）|
|[pdf:p12]|1267|References [3]–[26]与前3位作者简介|
|[pdf:p13]|1268|后4位作者简介（无正文）|
