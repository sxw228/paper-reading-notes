# Real-Time Modeling and Simulation of Electric Vehicle Battery Charger on FPGA

**作者**：Hao Bai, Huan Luo, Chen Liu, Damien Paire, Fei Gao
**出处**：2019 IEEE ISIE（首页印 ©2019 IEEE、pp. 1536–1541，会议简称据 DOI 核对）
**年份**：2019
**DOI**：10.1109/isie.2019.8781109
**Zotero key**：FRVFRSGX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
EV 充电器由 AC/DC 整流、PFC Boost 与高频 DC/DC 谐振级构成 [pdf:p1 Fig. 1]。LLC 谐振级常在谐振频率以上实现 ZVS（数百 kHz）；为抑步长间开关事件（ITS）误差，步长须小于开关周期 1/100（数十 ns），超出 CPU 能力 [pdf:p1 Sec. I]。本文针对全波整流 + PFC Boost + LLC 拓扑构建 15 ns 步长 FPGA 求解器 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **统一元件与半桥（HB）模型**：变压器为含漏感 $L_{l1},L_{l2}$、电阻 $R_1,R_2$、励磁电感 $L_m$ 及匝比 $n:1$ 的 T 型电路，由 $C_r,L_{l1},L_m$ 组成谐振腔 [pdf:p2 Fig. 3]。开关与二极管等效为 $V_{on},R_{on}$ 串联（线性化计导通损耗；MOSFET 取 $V_{on}=0$）[pdf:p2 Fig. 4]。PFC（禁上管）与 LLC 副边桥（禁双可控管）均归约至通用 HB，按 $I_L$ 方向与门极查表求解 [pdf:p2–p3 Table I]。
2. **显式 FE 解耦并行**：对 $i_{T1},i_{T2},i_{Lb},v_{Cdc},v_{Co}$ 用前向欧拉（FE）离散，步长初据上拍状态并行更新并作为独立源注入，解耦为 **8 个并行子电路** [pdf:p3 Fig. 5–6]：Sub1（输入二极管桥）、Sub2–6（5 个 HB：1 PFC + 2 LLC 原边 + 2 LLC 副边）、Sub7（$C_r$ 伴随电路）与 Sub8（$L_o$ 伴随电路及 $v_{bat}$–$R_{bat}$ 支路）。
3. **SCTL 硬件架构**：用 LabVIEW FPGA（无 HDL）单周期定时循环（SCTL）与 Shift Registers，标幺化定点单周期串联完成“FE 积分 → 8 子电路并行（HB 用 case） → 全局更新”，锁定 15 ns 步长 [pdf:p4–p5 Fig. 8]。

### 精确边界条件
- **已验证范围**：MATLAB M-function 开环对比 Simulink/SPS [pdf:p3–p4 Sec. III]；NI PXIe-7975R 完成 15 ns 编译并演示 PFC 与 100 kHz LLC 片上闭环波形 [pdf:p4–p5 Sec. IV–V]。
- **前置条件**：显式 FE 须满足离散状态空间矩阵特征值在单位圆内（文中称 15 ns 稳定）[pdf:p3 Sec. II-C]；开关仅计导通损耗，不含开关瞬态 [pdf:p2] [pdf:p6]。
- **原文未报告项**：Eq. (2) 展开式、Sub7/Sub8 离散式及最大稳定步长；Table II 缺 $R_1,R_2,C_o,L_o,v_{bat},R_{bat}$、开关 $V_{on}/R_{on}/R_{off}$ 与额定功率；SPS 步长与误差定义；闭环控制器参数、DAC 延迟、实时误差、PF/THD 及动态阶跃；Table IV 是否含控制器与 I/O；无外部物理控制器（控制器同驻 FPGA）[pdf:p5 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与开关判据
- **变压器方程** [pdf:p2 Eq. (1)]：
  $$\begin{bmatrix} v_{T1} \\ v_{T2} \end{bmatrix} = \begin{bmatrix} L_{l1}+L_m & L_m/n \\ L_m/n & L_{l2}+L_m/n^2 \end{bmatrix} \frac{d}{dt} \begin{bmatrix} i_{T1} \\ i_{T2} \end{bmatrix} + \begin{bmatrix} R_1 & 0 \\ 0 & R_2 \end{bmatrix} \begin{bmatrix} i_{T1} \\ i_{T2} \end{bmatrix}$$
  变量：$v_{T1},v_{T2}$ 为端口电压，$i_{T1},i_{T2}$ 为流入电流，其余为漏感、绕组电阻、励磁电感与匝比 [pdf:p2 Fig. 3]。
- **FE 离散式** [pdf:p3 Eq. (2)]：$\boldsymbol{i}(n+1)=\boldsymbol{i}(n)+f(\boldsymbol{i}(n),\boldsymbol{u}(n))$，原稿未展开 $f(\cdot)$ [pdf:p3]。
- **HB 查表** [pdf:p3 Table I]：按 $I_L<0$（$PWM^U\in\{1,0\}$）与 $I_L>0$（$PWM^L\in\{1,0\}$）4 态赋值 $(V_{on}^U,R_{on}^U,V_{on}^L,R_{on}^L)$，关断取 $(0,R_{off})$，二极管续流取 $-V_{on}^{Diode\_U}$ 或 $-V_{on}^{Diode\_L}$。

### 实验配置与参数
- **离线验证**：MATLAB M-function（FE, 15 ns）对比 Simulink SPS（TBE），开环 PFC 50 kHz（占空比 0.5）、LLC 160 kHz [pdf:p3 Sec. III]。Table II 参数：$V_S$(rms)=220 V、$V_S$(Freq)=50 Hz、$L_b$=500 μH、$C_{dc}$=1 mF、$C_r$=40 nF、$L_{l1}$=25 μH、$L_{l2}$=1 μH、$L_m$=150 μH、$n$=1.5（其余原表未单列）[pdf:p3 Table II]。
- **FPGA 平台**：NI FlexRIO PXIe-7975R（XC7K410T：25×18 DSP48、28,620 kbits BRAM），LabVIEW SCTL（40 MHz 派生 66.67 MHz，15 ns），标幺化 25 位定点（23 位小数）[pdf:p4–p5 Sec. IV]。闭环实验中控制器同驻 FPGA，LLC 100 kHz，Tektronix 示波器录模拟输出（PFC 10.0 ms/div，LLC 4.00 μs/div；500 mV/div 对应 250 V/div 或 25 A/div）[pdf:p5 Fig. 9–10]。

### 核心量化表

**离线开环平均误差（相对 SPS）** [pdf:p4 Table III]

| States | $i_{Lb}$ | $v_{dc}$ | $v_{Cr}$ | $i_{T1}$ | $i_{T2}$ | $v_{out}$ |
|---|---|---|---|---|---|---|
| Errors | 0.036% | 0.016% | 1.02% | 0.91% | 1.00% | 0.22% |

**FPGA 资源占用（PXIe-7975R / XC7K410T，66.67 MHz，15 ns）** [pdf:p5 Table IV]

| Device | Used | Total | Percentage |
|---|---|---|---|
| Total Slices | 17743 | 63550 | 27.9% |
| Slice Registers | 44277 | 508400 | 8.7% |
| Slice LUTs | 45560 | 254200 | 17.9% |
| Block RAMs | 106 | 795 | 13.3% |
| DSP48s | 43 | 1540 | 2.8% |

### 原稿口径微差注记
- **FPGA 型号**：Sec. I 称 PXIe-7975R 载 `XC7K70T` [pdf:p2]，Sec. IV-A 与 Table IV 总量对应 `XC7K410T` [pdf:p4–p5]。
- **LLC 频率**：离线开环 `160 kHz` [pdf:p3]，片上闭环 `100 kHz` [pdf:p5]。
- **图面细差**：正文时钟 `66.67 MHz` [pdf:p5]，Fig. 8 标 `66.7 MHz` [pdf:p4]；Fig. 6 漏写 $C_o$，正文与 Fig. 5/8 均含 $C_o$ [pdf:p3–p4]；Fig. 7(f) 标题印 `Voltagc/Currcnt (Vcc/V, Icc/A)`（正文为 `Vsw/Isw`），Fig. 8 印 `PMW`/`Swith State` [pdf:p4]。
- **HIL 口径**：摘要与 Sec. V 称 HIL，但控制器同驻 FPGA，无外接物理控制器 [pdf:p1] [pdf:p5]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I, Fig. 1 | 元数据、©2019 IEEE（p. 1536）、ITS 步长、充电器框图 | 核对单位、1/100 步长引用与三级概貌 |
| [pdf:p2] | Sec. I–II-A, Eq. (1), Fig. 2–4 | XC7K70T 口径、主电路（Fig. 2）、变压器、开关与 HB | 核对器件连接、变压器极性与 $I_L$ 方向 |
| [pdf:p3] | Sec. II-A–III, Eq. (2), Table I–II, Fig. 5–6 | HB 表、Eq. (2)、8 子电路（Fig. 5）、流程图、参数表 | 核对 Sub1–Sub8 伴随标法、Table I 与缺项 |
| [pdf:p4] | Sec. III–IV-B, Table III, Fig. 7–8 | 开环波形（Fig. 7）、误差表、XC7K410T/SCTL、硬件框图 | 查验 Fig. 7 重合度与 Fig. 8 寄存器/case 结构 |
| [pdf:p5] | Sec. IV-B–VI, Table IV, Fig. 9–10 | 25 位定点、66.67 MHz、资源表、PFC 与 LLC/ZVS 示波图 | 核对 Table IV、示波器标度与 ZVS 钳位 |
| [pdf:p6] | Sec. VI, Ack, Refs [1]–[16] | 结论与未来方向、H2020 PANDA 致谢及 16 篇文献 | 追踪解耦 [12]–[15]、谐振 HIL [10]–[11] 与 SCTL [16] |
