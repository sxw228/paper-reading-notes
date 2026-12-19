# Real-Time Simulation Method for High-Frequency Power Electronic Converters With Blocking Mode

**作者**：Zonghui Sun, Yu Zhang, and Zhuolan Li
**出处**：IEEE Transactions on Industrial Electronics（Early Access）
**年份**：2025
**DOI**：10.1109/TIE.2025.3589443
**Zotero key**：8TC6G8FU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高频桥式变换器（BHPECs）用 R_ON/R_OFF 模型做 FPGA 实时仿真，需 1/50–1/100 开关周期步长过采样门极，并在 DCM 与谐振过程识别阻断模式以消过零/谐振振荡 `[pdf:p1–p2 Sec. I]`。既有非迭代法中，[38] 前向欧拉易振荡，[37] 全网求逆耦合各臂且无死区，[30] 后向欧拉（BE）解耦但每步两次矩阵向量乘（MVO）`[pdf:p2–p3 Sec. I–II]`。
- **方法机制**：① **半桥臂四模式**：按自然换流（g_a=g_b=0）与强迫换流划分 σ_h0（阻断）、σ_h1（负）、σ_h2（正）、σ_h3（短路）`[pdf:p2–p3 Fig. 1, Eq. (4)–(6)]`。② **修正状态 σ*(k)**：强迫臂取 σ_hc,j(k)，自然臂暂用 σ_hd,j(k-1)，使稳态及仅门极变化步预测态即真值 `[pdf:p3–p4 Eq. (8)–(10)]`。③ **单步冻结+2Δt 单 MVO 校正**：标志向量 flag 调度 Δt/2Δt 矩阵，每步仅 1 次 MVO 求 x^c(k)；检测到自然状态变化则置 flag=1、冻结 x(k)=x(k-1) 并修正 σ_hd(k)，下步切 2Δt 矩阵补偿单步延迟 `[pdf:p4–p5 Eq. (11)–(19), Fig. 2–3]`。④ **FPGA 优化**：50 MHz（Δt=20 ns）定点实现中，用移位加法（SAO）替 Eq. (4) 常阻乘法，常值输入预乘入矩阵省乘加单元 `[pdf:p5–p6 Sec. IV, Fig. 4]`。
- **边界与未报告项**：理想开关忽略寄生参数，无法复现开关电压振荡所致暂态电流振荡 `[pdf:p8]`；单 MVO 合并假设相邻两小步不连续自然换流 `[pdf:p4]`；预存 4 组矩阵使存储量翻倍，索引按开关数 n 呈 2^n 增长 `[pdf:p5]`（附录借全桥对称 R_d1=R_d4,R_d2=R_d3 化简 `[pdf:p9–p10]`）。仅验开环 SLR/LLC，精度仅比 Simulink 与 [30]（原文注 [36]、[37] 与 [30] 相近 `[pdf:p6]`）。未报告 Simulink 求解器/步长、实际存矩阵数、最大频率/时序裕量、DAC 对齐滤波及闭环/多机验证。
- **原稿微差**：① Sec. IV 称矩阵与 x^c 在 `always@(posedge clk)` 更新、σ^c_hd/flag/σ_hd 用 `always@(*)` `[pdf:p5]`，Fig. 4(a) 将 `x^c(k)` 标为 `always@(*)`、矩阵/`x(k)`/变量存储标为 `always@(posedge clk)` `[pdf:p6]`。② Sec. V 正文将 v_o 误写为 C_r 电压 `[pdf:p6–p7]`，图表/附录均标 C_o `[pdf:p6–p10]`。③ Eq. (9) 中 n 为半桥臂数（4^{j-1}）`[pdf:p3]`，Sec. IV/Fig. 4(a) 中 n 为开关数（0…2^n-1）`[pdf:p5–p6]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - BE 离散：ẋ=A^σ x+B^σ u，y=C^σ x+D^σ u；x(k)=F^σ x(k-1)+H^σ u(k)，F^σ=[I-Δt A^σ]^-1，H^σ=Δt F^σ B^σ `[pdf:p2 Eq. (1)–(3)]`。
  - 自然判据：σ_hd 取 σ_h0（v_h≥|i_h R_OFF|）、σ_h1（v_h<-i_h R_OFF 且 v_h≥i_h R_ON）、σ_h2（v_h<i_h R_OFF 且 v_h≥-i_h R_ON）、σ_h3（v_h<-|i_h R_ON|）`[pdf:p3 Eq. (4)]`。
  - 单 MVO 校正：σ*(k)=Σ 4^{j-1}σ*_{h,j}(k)；x^c(k)=P^{σ*}x(k-1)+Q^{σ*}u(k)，flag(k-1)=0 取 (F^{σ*},H^{σ*}) 否则取 (F^{σ*}_{2Δt},H^{σ*}_{2Δt})（F^σ_{2Δt}=[I-2Δt A^σ]^-1，H^σ_{2Δt}=2Δt F^σ_{2Δt}B^σ）。单臂 flag(k)=1 当且仅当 flag(k-1)=0 且 σ^c_hd(k)≠σ_hd(k-1)；x(k) 按 flag(k)=0 取 x^c(k) 否则 x(k-1)；σ_hd(k) 在 σ^c_hd(k)=σ_hd(k-1) 或 σ_hd(k-1)=σ_h0 取 σ^c_hd(k) 否则 σ_h0 `[pdf:p3–p4 Eq. (9)–(19)]`。SLR/LLC 矩阵见附录 `[pdf:p9–p10 Eq. (20)–(23)]`。
- **平台与参数**：
  - **硬件**：ALINX AX7325B（XC7K325TFFG900-2：203800 LUTs/407600 FFs/445 BRAMs/840 DSP48s），Vivado 定点，50 MHz，Δt=20 ns，14-bit DAC AD9767 `[pdf:p5]` `[pdf:p7 Fig. 7]`。
  - **共参**：开环，L_r=14 μH，C_o=330 μF，D=0.5，R_ON=1 mΩ，R_OFF=100 kΩ `[pdf:p6]` `[pdf:p8]`。
  - **SLR(DCM)** `[pdf:p6 Fig. 5, Table I]`：C_r=40 nF，R_o=100 Ω，v_in=200 V，P=400 W，f_r=212 kHz，f_S=100 kHz，t_d=300 ns；x=[i_Lr,v_Cr,v_o]^T，u=v_in；状态/输入 40-bit(1+11+28)，矩阵 34-bit(1+1+32)。
  - **LLC(n=17:3)** `[pdf:p7–p8 Fig. 9, Table II, Fig. 11]`：理想变压器，L_m=75 μH，C_r=29 nF，R_o=5 Ω，v_in=400 V，P=1 kW，f_r=251 kHz，f_S=200 kHz，t_d=250 ns；x=[i_Lr,i_Lm,v_Cr,v_o]^T，u=v_in；状态/输入 37-bit(1+9+27)，矩阵 29-bit(1+1+27)；样机 G3R30MT12J/IPB060N15N5。

**表 A：20 ns 精度验证** `[pdf:p7–p9 Sec. V–VI]`

|场景|基线|最大绝对误差|备注|
|---|---|---|---|
|SLR 离线(100 kHz)|Simulink/[30]|\|e(i_Lr)\|<0.09 A; \|e(v_Cr)\|<0.08 V|稳态与 [30] 相近 `[pdf:p7 Fig. 6]`|
|SLR 短路 RTS|Simulink|原文未报告|无振荡/过冲/时序错 `[pdf:p7 Fig. 8]`|
|LLC 离线(200 kHz)|Simulink/[30]|\|e(i_Lr)\|<0.14 A; \|e(i_Lm)\|<0.12 A; \|e(v_Cr)\|<4.7 V; \|e(v_o)\|<0.0097 V|换流单步尖峰；10(h) 轴 8–10×10^-3 V `[pdf:p8 Fig. 10]`|
|LLC RTS vs 硬件|200 kHz 样机|\|e(i_Lr)\|<1.8 A|参数偏差及忽略寄生振荡 `[pdf:p8 Fig. 12]`|

**表 B：时序与资源对比（原 Table III）** `[pdf:p9 Table III]`

|方法|电路|离散|f_S|Δt|LUTs|DSP48s|BRAMs|FFs|FPGA|
|---|---|---|---|---|---|---|---|---|---|
|本文|SLR|BE|100 kHz|20 ns|3447(1.69%)|36(4.29%)|0|239(0.06%)|XC7K325|
|本文|LLC|BE|200 kHz|20 ns|2593(1.27%)|68(8.10%)|0|984(0.24%)|XC7K325|
|[29]|SLR|ZR|10 kHz|100 ns|64821(25.50%)|74(4.80%)|91(11.40%)|43722(8.60%)|XC7K410|
|[30]|LLC|BE|250 kHz|25 ns|3791(1.85%)|116(13.81%)|0|329(0.08%)|XC7K325|
|[36]|LLC|BE|500 kHz|25 ns|1095(0.54%)|88(10.48%)|22(4.94%)|1697(0.42%)|XC7K325|

## 3. 视觉与证据地图（逐页回查索引）

|页|定位|核心事实与回查点|
|---|---|---|
|`[pdf:p1]`|Title/Sec. I|元数据、DOI、门极过采样与阻断模式背景|
|`[pdf:p2]`|Sec. I–II, Fig. 1|非迭代综述 [27]–[38]；BE Eq. (1)–(3)；四模式 Fig. 1|
|`[pdf:p3]`|Sec. II–III|判据 Eq. (4)–(6)；[30] Eq. (7)；σ*(k) Eq. (8)–(10)|
|`[pdf:p4]`|Sec. III, Fig. 2|单步冻结+2Δt 单 MVO Eq. (11)–(19)；换流轨迹 Fig. 2|
|`[pdf:p5]`|Sec. III–IV, Fig. 3|流程图 Fig. 3；存储量；XC7K325T 与 Verilog 约束|
|`[pdf:p6]`|Fig. 4–5, Table I|FPGA/SAO Fig. 4（核时钟微差）；SLR 拓扑与参数|
|`[pdf:p7]`|Fig. 6–9, Sec. V-B|SLR 误差 Fig. 6；实验台 Fig. 7；短路 Fig. 8；LLC 拓扑 Fig. 9|
|`[pdf:p8]`|Table II, Fig. 10–12|LLC 参数；误差 Fig. 10(尖峰/10(h) 轴)；样机实验 Fig. 11–12|
|`[pdf:p9]`|Table III, Sec. V-C/VI|资源对比 Table III；结论；SLR 矩阵 Eq. (20)–(21)|
|`[pdf:p10]`|Appendix, Ref. [1]–[29]|LLC 矩阵 Eq. (22)–(23)；文献 [1]–[29]|
|`[pdf:p11]`|Ref. [30]–[42], Bio|文献 [30]–[42](含前作 [30]、[38])；作者简介|
