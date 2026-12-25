# Real-Time Simulation of Power Electronic Systems Based on Predictive Behavior

**作者**：Chen Liu, Hao Bai, Shengrong Zhuo, Xinyue Zhang, Rui Ma, and Fei Gao
**出处**：IEEE Transactions on Industrial Electronics, Vol. 67, No. 9, pp. 8044–8053
**年份**：2020
**DOI**：10.1109/TIE.2019.2941135
**Zotero key**：YRXGNX4M
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：HPE FPGA HiL 需 <500 ns 步长应对 10–200 kHz 开关 [pdf:p1 Abstract, Sec. I]。传统求解器因开关突变须串行更新开关、网络矩阵与 ODE [pdf:p2 Sec. II, Fig. 1]；Hefer/Hammerstein 含除/开方耗时高，固定时段与查表受限工况或测试数据，TR/BE 隐式法需串行迭代 [pdf:p2–p3 Sec. II]。
- **方法机制**：
  1. **预测值双块并行**：拆开关网络与电路元件两块，经 $t+h,t+2h$ 预测值通信并发校正与预测 [pdf:p2 Fig. 2] [pdf:p5–p6 Sec. V, Fig. 6]。
  2. **分段线性 IGBT 重构**：半桥有源区划 8 段动态算斜率 [pdf:p3 Sec. III-A, Fig. 3]；12 式重组为 Eq. (7)（32 bit，1 乘 3 加，比较器分 IGBT/二极管），按 $2h$ 前推 [pdf:p4 Sec. III-B, Fig. 4] [pdf:p8 Table III]。
  3. **并行预测–校正 ODE**：校正 $y_{t+h}$ 时以 $2h$ 并行预测 $y^p_{t+2h}$，耗时减半达二阶 [pdf:p4 Sec. IV-A, Fig. 5]；推广至 3/4 阶 Adams 及多步矩阵，Lipschitz 连续下证 $O(h^p)$ 预测配 $O(h^{p+1})$ 校正 [pdf:p4–p5 Sec. IV-B–C]。
- **精确边界**：
  - **已验证**：AC–DC–AC 牵引拓扑在 XC7K410T 上以标幺化定点 + LabVIEW SCTL 达 **25 ns**，对比 Simulink 0–0.04 s 开环 [pdf:p6–p8 Sec. VI]。
  - **前置与代价**：忽略反向恢复与互连寄生、设 $t_{d\_on},t_{d\_off}$ 恒定、要求 $h$ 小且导数 Lipschitz 连续 [pdf:p3 Sec. III-A] [pdf:p5 Sec. IV]；预测通路使 DSP48s 翻倍，限制规模 [pdf:p6 Sec. V] [pdf:p8 Sec. VII]。
  - **未涵盖/未报告**：无高功率实物、闭环 CHIL 与示波器实测；未报 Simulink 求解器/步长、定点小数位宽、标幺基准、$i_a$ 相对 Simulink 精确误差、3/4 阶 Adams 实测与同平台串行对照；载波 2000 Hz，未测 10–200 kHz、故障、负载阶跃与热耦合 [pdf:p1 Sec. I] [pdf:p7–p8 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - *IGBT 节点与斜率* [pdf:p3 Eq. (1)–(3)]：8 段节点 $t_0..t_7$ 由 $t_{d\_on},t_{d\_off},I_0/\dot{I}_{ce},V_{dc}/\dot{V}_{ce}$ 定；$\dot{I}_c(\tau_1)=[g_m(V_g-V_{th})-I_0]/(R_gC_{ge}+g_mL_\sigma)$，$\dot{V}_{ce}(\tau_2)=(V_{th}-V_{g+}+I_L/g_m)/(R_gC_{cg})$，$\dot{I}_c(\tau_3)=[g_m(V_{g-}-V_{th})-I_0]/(R_gC_{ies}+g_mL_\sigma)$，$\dot{V}_{ce}(\tau_4)=(V_{th}-V_{g-}+I_L/g_m)/(R_gC_{cg})$ [pdf:p1 Nomenclature]。
  - *统一开关式* [pdf:p4 Eq. (7)]：$I_c=I_{c0}+A_x+B_xh$，$V_{ce}=V_{ce0}+C_x+D_xh$（8 段系数见 [pdf:p8 Table III]）。
  - *并行 FE–BE 与误差* [pdf:p4 Eq. (10)] [pdf:p5 Eq. (14, 17)]：$y^p_{t+2h}=y_n+2hf(t,y_t)$，$y_{t+h}=y_n+hf(t,y^p_{t+h})$；$y^*_{t+h}=\sum_{i=1}^k\alpha_iy^*_{t+(1-i)h}+h\sum_{i=1}^k\beta_if^*_{t+(2-i)h}$，$|Y_{t+h}-y_{t+h}|\le|R_{t+h}|+hL_fB_0|R^p_{t+h}|=O(h^{p+1})$。
  - *案例方程* [pdf:p6 Eq. (18)–(23)]：$L_{s1}\dot{i}_{s1}=u_{s1}-R_{s1}i_{s1}-U_{AB}$，$C_d\dot{U}_{cd}=i_{dc}-i_{dc1}$，$L_{fx}\dot{i}_x=u_x-R_{x1}i_x$（$x=a,b,c$），并行离散见 Eq. (19, 21, 23)。
- **配置与拓扑**：Fig. 7 为单相交流源 $U_{s1}$ 串 $L_{s1},R_{s1}$ + H 桥（$T_1$–$T_4$）+ $C_d$ + 三相逆变（$S_1$–$S_6$，FZ1200R33KF2C）+ 星形 RL 负载 [pdf:p6 Fig. 7]；FPGA 拆 4 块以 $t+2h$ 预测值互联 [pdf:p7 Fig. 8]。平台：NI PXIe-8135 + PXIe-7975R（XC7K410T）+ NI 5741（200 MHz），SCTL **25 ns** [pdf:p7 Fig. 9]。激励：$U_{s1}=3600$ V/50 Hz，逆变开环 PWM（2000 Hz，$m=0.4$），整流无脉冲，对照 Simulink（0–0.04 s）[pdf:p7–p8 Sec. VI-C]。

|XC7K410T [pdf:p7 Table I]|Total|Used|%|参数 [pdf:p7 Table II]|Value|
|---|---|---|---|---|---|
|Total Slices|633550（文 63550）|20329|32%|$V_{g\pm}$ / $g_m$|$\pm 15$ V / 219 S|
|Slice Registers|508400|45509|9%|$C_{ies}$ / $C_{res}$|220 nF / 3.5 nF|
|Slice LUTs|254200|54366|21.4%|$t_{d\_on}$ / $t_{d\_off}$|280 ns / 160 ns|
|Block RAMs|795|91|11.4%（原 11,4%）|$L_{s1}$ / $R_{s1}$|2 mH / 0.039 ohm（原 omh）|
|DSP48s|1540|210|13.6%|$C_d$ / $L_{fa,fb,fc}$ / $R_{a1,b1,c1}$|3.01 mF / 2 mH / 10 ohm|

|物理量 [pdf:p7–p8 Sec. VI-C]|vs. Simulink 绝对误差|相对误差|预测 vs. 校正偏差|图号|
|---|---|---|---|---|
|网侧电流 $i_{s1}$（`isl`）|< 50 A（二极管差）|2%|< $2\times 10^{-3}$ A|[pdf:p8 Fig. 10(a,e,i)]|
|直流电压 $u_{cd}$|6 V|< 0.5%|< $5\times 10^{-6}$ V|[pdf:p8 Fig. 10(b,f,j)]|
|相电流 $i_a$|原表未单列（见图）|未单列|< $5\times 10^{-8}$ A|[pdf:p8 Fig. 10(c,g,k)]|
|S1 瞬态与 $V_{an}$|原表未单列|未单列|未单列|[pdf:p8 Fig. 10(d,h,l)]|

- **原稿微差**：Table I Total Slices 印 633550（正文 63550 合 20329/32%）；Table II 误题 `UNITS FOR MAGNETIC PROPERTIES` 且电感全印 `L_fa` [pdf:p7 Table I–II]；结论误作 `ac–dc–dc`（余处 `ac–dc–ac`）[pdf:p8 Sec. VII]；Eq. (1) $t_6,t_7$ 起点印 $t_1$，Eq. (3) $\tau_3/\tau_4$ 与 Fig. 3(c)/Table III 对调，Eq. (4)–(5) $[t_5,t_6]$ 含 $I_c$ 变化而表 III 置 $[t_6,t_7]$ [pdf:p3 Eq. (1)–(5)] [pdf:p8 Table III]；Eq. (19) 误引 (9) [pdf:p6 Sec. VI-A]；Fig. 10 题注重复 `Simulation results comparison` [pdf:p8 Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|元数据、Abstract、Nomenclature、Sec. I|题名/作者/DOI、符号与 HiL 需求|核对题录与符号|
|[pdf:p2]|Sec. II、Fig. 1–2|串行与预测并行框图|对比寄存器与预测流|
|[pdf:p3]|Sec. III-A、Fig. 3、Eq. (1)–(5)|半桥电路、8 段波形与斜率|核对分段与公式印刷|
|[pdf:p4]|Sec. III-B、IV-A、Fig. 4–5、Eq. (6)–(11)|32 bit 硬件与串/并行时序|核对乘加与 $2h$ 前推|
|[pdf:p5]|Sec. IV-B–C、V、Eq. (12)–(17)|4 阶 Adams、多步矩阵与误差|复核矩阵与定理证明|
|[pdf:p6]|Sec. V、VI-A、Fig. 6–7、Eq. (18)–(23)|流程图、AC–DC–AC 拓扑与离散式|核对并发与节点标注|
|[pdf:p7]|Sec. VI-B–C、Fig. 8–9、Table I–II|四子块图、FlexRIO 与资源/参数|核对预测流与原表|
|[pdf:p8]|Sec. VI-C、VII、Fig. 10、Table III|12 幅对比波形与 8 段系数表|直看 Fig. 10(g) 与表 III|
|[pdf:p9–p10]|References [3]–[39]、作者简介|参考文献与 6 位作者履历|追踪 [13]–[19,36–39]|
