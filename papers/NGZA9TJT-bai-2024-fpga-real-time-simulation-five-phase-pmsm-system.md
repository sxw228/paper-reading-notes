# FPGA-Based Real-Time Simulation of Five-Phase PMSM System for Fault Tolerant Controller-HIL Applications

**作者**：Hao Bai, Nan Wang, Tianxing Li, Ruiqing Ma, Fengming Ai, and Gang Huang
**出处**：IEEE Transactions on Industry Applications, Vol. 60, No. 6, pp. 8451–8463（早期版于 2022 SPIES）
**年份**：2024
**DOI**：10.1109/tia.2024.3439490
**Zotero key**：NGZA9TJT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
商用实时仿真器缺少五相永磁同步电机（FPMSM）模型库；五相系统变量多、变换阶次高、含 10 开关且三次谐波不可忽略，CHIL 还需开路故障注入以测容错控制，难以兼顾精度与纳秒级步长 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **延迟插入解耦**：依替代定理在逆变器与 FPMSM 接口处对电压、电流各插一拍延迟，拆分耦合方程为单步并行求解的两子系统 [pdf:p3–p4 Fig. 1–2]。
2. **双空间 FPMSM 映射**：针对 Y 接对称隐极 FPMSM，保留基波与三次谐波，经五维 Clark、Park 变换映射至 $d_1$-$q_1$（$\omega$）与 $d_3$-$q_3$（$3\omega$）系并以前向欧拉递推；FPGA 端用定点标幺制与三角函数 LUT，在单周期定时循环（SCTL）中分 6 模块实现 [pdf:p4–p6 Sec. II-C, Fig. 6]。
3. **并行逆变器模型**：以二值电阻表征开关与二极管（避开 7 节点 $2^{10}$ 态导纳矩阵）；显式积分母线电容得每步电压源解耦直流源与 5 半桥，电流源并接吸收电阻抑过零振荡；按 PWM 与电流方向判 4 态（ON/OFF、OFF/ON、ON/ON 直通、OFF/OFF 闭锁），查预计算 $G^{-1}$ 点积输出相电压与直流电流并反馈电容积分 [pdf:p5–p7 Fig. 4, Fig. 7]。
4. **开路故障注入**：逆变换得 $i_{abcde}$ 后将故障相置零，再正向变换更新 $d_1 q_1,d_3 q_3$ 电流供转矩与下一步历史项，故障相半桥同步闭锁 [pdf:p7 Fig. 8]。

### 精确边界条件
- **已验证范围**：① XC7K410T 66.7 ns 步长对标 SPS（FPMSM #1 滞环电流阶跃，仅 $i_{q1}$ 激励）[pdf:p7–p8 Fig. 9, Table III]；② FPMSM #1 配 cRIO-9038 完成正常、A 相与相邻两相开路 6 组动态 CHIL 测试 [pdf:p9–p10 Fig. 12–14]；③ FPMSM #2 与 SiC MOSFET 样机完成正常与 A 相开路稳态实测及 CHIL 波形对比 [pdf:p10–p11 Fig. 15–17]。
- **显式前置条件**：Y 接对称隐极、线性集总参数五相半桥驱动 PMSM；略偶次、五次及更高次谐波、饱和、铁耗与温升；故障限于隔离后相开路 [pdf:p3–p5 Sec. II-A–C]。
- **本文未涵盖或未报告**：未报开关二值阻值、吸收电阻、母线电容与直流电阻、定点位宽与标幺基准、LUT 深度、SPS 步长、滞环带宽、开关频率与容错控制律 [pdf:p5–p10 Sec. II-D–IV-F]；Table II、IV 仅列单电感 $L_S$，未单列 $L_{d1,q1,d3,q3},\psi_{m1,m3},B$ [pdf:p7 Table II] [pdf:p10 Table IV]；未测 $i_{d3,q3}\neq 0$、短路与传感器故障；样机对比无定量误差，未测两相开路与动态瞬态（Fig. 16–17 仅示 $i_b$–$i_e$）；6 相、9 相推广仅定性讨论 [pdf:p8 Sec. III-F] [pdf:p11 Sec. IV-F]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿注记
- **解耦与电机方程**（$\delta=2\pi/5$，步长 $h$）[pdf:p4–p5 Eq. (4)–(14)]：
  - $x_i^{n+1}=\hat{A}_{ii}x_i^n+\hat{B}_{ii}u_i^{n+1}+\hat{A}_{im}i_{abcde}^n$，$x_m^{n+1}=\hat{A}_{mm}x_m^n+\hat{B}_{mm}u_m^{n+1}+\hat{A}_{mi}v_{abcde}^n$ [pdf:p4 Eq. (4)]。
  - $U_s=R_s i_s+d\varphi_s/dt$，$\varphi_s=[L_{ls}i_{5\times5}+L_{m1}(\delta)+L_{m3}(\delta)]i_s+\varphi_m$；经系数 $2/5$ 的 Clark 与含 $\theta,3\theta$ 的 Park 矩阵得 $d_1,q_1,d_3,q_3$ 电压方程 Eq. (10) 及欧拉式 Eq. (11)；转矩 $T_e=\frac{5}{2}P(\Psi_{m1}i_{q1}+3\psi_{m3}i_{q3})$，运动式 $\omega_m^{n+1}=(h/J)(T_e-T_L-B\omega_m^n)+\omega_m^n$ [pdf:p4–p5 Eq. (5)–(14)]。
- **原稿印刷注记**：Eq. (7) 中 $L_{m1}(\delta)$ (5,4) 印 $\cos 2\delta$、$\varphi_m$ 三次谐波首行印 $\cos\theta$ [pdf:p4 Eq. (7)]；Eq. (10) 第 4 行缺系数 3，Eq. (11) 左首项印 $I_{d1}^{n+1}$ 且第 2、4 行耦合与磁链项均印正号 [pdf:p5 Eq. (10)–(11)]；Fig. 1–2 接口以线电压 $V_{ab}$–$V_{de}$ 与相电流表征（Fig. 2 标至 $I_d$），正文写作 $v_{abcde},i_{abcde}$ [pdf:p3–p4 Fig. 1–2]。

### 实验配置
- **硬件**：NI-7935（XC7K410T）+ NI-5741（16 通道、1 MS/s、16-bit），LabVIEW 2019 SP1 + Vivado（i7-1260P 编译 28 min 5 s）；控制器 cRIO-9038（50 kS/s，双闭环），示波器 DL850 [pdf:p5–p9 Sec. III-A–IV-B]。
- **电机**：FPMSM #1：$R_S=0.05$ Ω，$L_S=0.000795$ H，$J=0.011$ kg·m²，3000 r/min，$n_p=4$，30 kW，560 V [pdf:p7 Table II]；FPMSM #2：$R_S=0.05408$ Ω，$L_S=0.001227$ H，$J=0.00002$ kg·m²，2000 r/min，$n_p=4$，650 W，96 V，配 SiC 逆变器、旋变、减速器、转矩传感器与磁粉制动器 [pdf:p10 Table IV, Fig. 15]。

### 核心量化表

| 类别 | 指标或场景 | 报告数值 | 出处与注记 |
|---|---|---|---|
| 实时步长 | 最小周期与编译 | 66.7 ns（无违例）；28 min 5 s | [pdf:p7 Sec. III-E] |
| XC7K410T | Slices、Reg、LUT | 13,729（21.6%）、24,568（4.8%）、39,569（15.6%） | [pdf:p7 Table I]；总量 63,550、508,400、254,200；Total 与 Used 列头对调 |
| XC7K410T | BRAM、DSP48 | 8（1.0%）、302（19.6%） | [pdf:p7 Table I]；总量 795、1,540 |
| 离线 vs. SPS | $i_a$–$i_e$ 与 $T_e$ 均误 | 0.946%、0.948%、0.942%、0.941%、0.925%；0.299% | [pdf:p8 Table III]；$i_{q1}$ 10→40 A，误差式未报 |
| CHIL #1–#2 | 正常突载与升速 | #1（30→50 N·m）：25.65→42.74 A；#2 稳态：42.10 A | [pdf:p9–p10 Fig. 12]；50 N·m 稳态微差 |
| CHIL #3–#4 | A 相开路突载升速 | #3：35.89→59.88 A；#4：59.88→59.91 A（$i_a=0$） | [pdf:p9–p10 Fig. 13]；1000→1700 r/min |
| CHIL #5–#6 | 相邻两相开路 | 正文未单列；图内嵌标注两组不对称峰值 | [pdf:p10 Fig. 14] |
| 样机 #7–#8 | 正常与 A 相开路 | 500 r/min、0.9 N·m 波形一致；无定量误差 | [pdf:p10–p11 Fig. 16–17]；仅示 $i_b$–$i_e$ |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产定位 | 展示内容与直看场景 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I | 题录、TIA 60(6) 与 2022 SPIES 溯源、66.7 ns 摘要 |
| [pdf:p2] | Sec. I–II-A | 并行解耦综述（NTT/SSN、延迟插入）与三项贡献 |
| [pdf:p3] | Sec. II-A–B、Fig. 1、Eq. (1)–(3) | 多相拓扑与延迟解耦图；核线电压接口 |
| [pdf:p4] | Fig. 2–3、Eq. (4)–(7)、Sec. II-C | 解耦时序、双空间几何与电感阵；核 Eq. (7) |
| [pdf:p5] | Eq. (8)–(14)、Sec. II-D、III-A | Clark/Park、欧拉式与逆变器解耦；核 Eq. (10)–(11) |
| [pdf:p6] | Fig. 4–6、Sec. III-B–C | 逆变器子电路、LabVIEW 流程与 FPMSM 六模块 |
| [pdf:p7] | Fig. 7–8、Table I–II、Sec. III-D–E | 逆变器 SCTL、故障注入、资源与 FPMSM #1（图像表） |
| [pdf:p8] | Fig. 9、Table III、Sec. III-F–IV | FPGA vs. SPS 波形、误差表（图像表）与多相扩展 |
| [pdf:p9] | Fig. 10–12、Sec. IV-A–D1 | CHIL 流程、平台照与正常 #1–#2 波形 |
| [pdf:p10] | Fig. 13–15、Table IV、Sec. IV-D2–F1 | 开路波形、FPMSM #2（图像表）与样机照 |
| [pdf:p11] | Fig. 16–17、Sec. IV-F2–V、Refs [1]–[11] | 样机对比波形（仅示 $i_b$–$i_e$）及结论 |
| [pdf:p12] | Refs [12]–[35]、作者简介（前 4） | 文献（含 [29] 会议版、[35] 开关判别）与简介 |
| [pdf:p13] | 作者简介（后 2） | Fengming Ai、Gang Huang 简介（尾页 8463） |
