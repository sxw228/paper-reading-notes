# Power Electronic Converter Based Flexible Transmission Line Emulation

**作者**：Soham Dutta, Sushmit Mazumdar, and Kaushik Basu
**出处**：IEEE Transactions on Industrial Electronics, Vol. 67, No. 8, pp. 6195–6205
**年份**：2020
**DOI**：10.1109/tie.2019.2922940
**Zotero key**：4FG4XQ9E
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
变流器式 PHIL 电网平台中，既有输电线路仿真器（TLE）基于集中 R–L 模型，仅适短线（l<80 km）[pdf:p1–p3]。中长（80–250 km）与长线（>250 km）并联导纳显著，名义 Π 型在故障暂态失真、级联 Π 型算力高；Bergeron 为免插值须令 τ=m1·m2·T_sw，切线须改 F_sw，且中点故障须分段并预存各点故障前状态 [pdf:p3] [pdf:p10]。本文提出固定 F_sw 与 Δt_obs 的中/长线 TLE，覆盖稳态与任意中间点三相对称故障 [pdf:p1–p2]。

### 方法机制
1. **MOC 观测器**：沿 dx/dt=±c 离散分布 R,L,G,C 电报方程（Δx=cΔt_obs,l=nΔx），前步相邻点递推内点与 S.E./R.E. 电流参考；对称工况仅解两相 [pdf:p3–p4 Fig.5]。
2. **定时设计**：Δt_obs=m2·T_sw。综合连续性、采样率与空间分辨率定上界 α=54 μs；最坏算时与非观测耗时 t_f 导出下界 β_z(m2)；叠加 100f_i,max≤F_sw≤F_limit 定出线路无关固定参数 [pdf:p4–p5] [pdf:p6 Fig.7(b)]。
3. **Zynq PL 架构**：PS(Cortex-A9)串行得 β_PS(1)=59 μs>α 不可行，迁至 PL [pdf:p5]。每段经 Op-1a/1b 至 Op-6 四步耗 8 PL 周期(80 ns)，用 14 个 DSP48E1（Op-2/3 6 乘，Op-4/5 4 预加+4 预减乘）、逻辑加法器、M1–M5 及 32-bit 缓存并行解两相，使 β_PL(1)=31 μs [pdf:p5–p6 Fig.6–8]。
4. **功率与控制**：双三相 VSI 共 P–N 母线模拟 S.E./R.E.，电网仿真器经隔离变共母线实现有功环流，AFE 仅补损耗 [pdf:p7 Fig.9]。标幺缩比保波速不变；线路 VSI 用 dq0 PI 电流控(SRF-PLL)，电网 VSI 用电压-电流双环 [pdf:p7–p8 Fig.10–11]。

### 精确边界条件
- **已验证范围**：Simulink MOC 对比 PSCAD FDM/Bergeron/R–L 验证 500 km 稳态（δ_P=0°）与 210 km 故障 [pdf:p7–p8 Fig. 12]。400 V/15 kVA 原型（500 km 缩比线，电网 1 p.u.）实测稳态（δ_P=+15°，4 kW/+3.3 kVAR，对照 Bergeron、R–L 与 PSCAD）[pdf:p8 Fig. 13]、功角阶跃（0°→-15°）与 V_RE 阶跃（0.8→1 p.u.）[pdf:p9 Fig. 15–16]、受端 10 周期三相故障（V_SE 正过零触发）与 174 km 中点故障（定位误差 ±6.2 km）[pdf:p9–p10 Fig. 17–18]。
- **显式前置条件**：三相单回完全换位对称等高线，仅平衡与对称故障 [pdf:p3–p4]；设计域 ±10%、l_max=1000 km、f_i,max=100 Hz、Δx_des=15 km、F_limit=30 kHz、t_f≈20 μs [pdf:p4–p5]；故障时 Ki 缩 5 倍限流 ≤21.65 A [pdf:p7]。
- **未涵盖或未报告**：不对称故障、多回/未换位/频变线及 >100 Hz 暂态 [pdf:p3–p4]；PL 内部定点/浮点格式（仅注缓存 32-bit）[pdf:p6]；实测对 PSCAD 时域误差、隔离变/直流电容/电网滤波/AFE 容量及 Fig. 13(b) Bergeron 硬件细节未报告 [pdf:p7–p10]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **电报方程与 MOC** [pdf:p3–p4 Eq.(1)–(8)] [pdf:p10 App.A]：∂v/∂x+L∂i/∂t+Ri=0，∂i/∂x+C∂v/∂t+Gv=0；内点(1≤j≤n-1)：Vj[k]=C4(Vj-1[k-1]+Vj+1[k-1])+C5(Ij-1[k-1]-Ij+1[k-1])，Ij[k]=C6(Vj-1[k-1]-Vj+1[k-1])+C7(Ij-1[k-1]+Ij+1[k-1])；边界：I_SE[k]=C1V_SE[k]-C2V1[k-1]+C3I1[k-1]，I_RE[k]=-C1V_RE[k]+C2Vn-1[k-1]+C3In-1[k-1]；C1=A/B,C2=A'/B,C3=B'/B,C4=A'/2A,C5=B'/2A,C6=0.5C2,C7=0.5C3；A,A'=√(LC)±(G/2)√(L/C)Δt_obs，B,B'=L±RΔt_obs/2。
- **定时与缩比** [pdf:p4–p5 Eq.(9)–(23)] [pdf:p7]：α=min{Z0,min/(10(Rc)_max),1/(10f_i,max),Δx_des/c_max}；t_comp,PS≈88n·6ns，t_comp,PL≈8n·10ns，t_comp,max=k_z/Δt_obs；β_z=[m2t_f+√((m2t_f)^2+4k_z)]/2；max{β',δ}≤T_sw≤min{α',γ}（δ=33.33,γ=100 μs）；k=Kv/Ki 时 R,L,C,G→kR,kL,C/k,G/k。

### 硬件配置与核心量化表
- **Table IV** [pdf:p7–p8]：VSI 15 kVA/400 V_rms、DC 800 V、L_f=6 mH、SKM50GB12T4（IGBT 半桥）、ACPL-339J、Zynq XC7Z010-1CLG400C、F_sw=20 kHz、Δt_obs=50 μs(m2=1)；电流环 BW 500 Hz、PM~80°。±10% 域 Z0,min=485 Ω、c_min/max=2.26/2.76×10^5 km/s [pdf:p4]。

|Table III(500km)[pdf:p7]|实际线路|TLE缩比值|
|---|---|---|
|功率/电压/电流|50 MVA/132 kV_rms/218.7 A|15 kVA/400 V_rms/21.65 A|
|L / C|2.16 mH/km / 7.512 nF/km|66.13 μH/km / 245.4 nF/km|
|R / G|105.8 mΩ/km / 1.05e-8 mho/km|3.24 mΩ/km / 3.43e-7 mho/km|
|波速 c|2.483×10^5 km/s|2.483×10^5 km/s|

|Table I PL资源[pdf:p6]|Avail.|Used|Util.|
|---|---|---|---|
|LUTs / Registers|17600 / 35200|1931 / 1674|10.97% / 4.76%|
|F7 mux / BRAM|8800 / 60|396 / 8|4.50% / 13.33%|
|DSP48E1 / IO|80 / 100|14 / 12|17.5% / 12%|

|Table II(两相,`*`PS)[pdf:p6]|MoC|Bergeron(App.B)|
|---|---|---|
|Mul / Add|12+8(n-1) / 9+12(n-1)|20(n-1)+20 / 192(n-1)+16|
|Move/Cmp/Shift|9+8n / 2n / 0|4n(n+1) / n / 96(n-1)|
|Time* / Mem|(588n+102)ns / 8(n+1)×32b|(4n^2+313n-272)ns / 4n(n+1)×32b|

- **图面标值**：稳态 δ_P=+15° 时 V_SE,a–i_SE,a 相角在所提法、Bergeron 及两级 PSCAD 均标 39.6°，R–L 标 16.5°；稳态频谱基波 10.93、THD 2.29% [pdf:p8 Fig. 13]；V_RE 阶跃基波 10.84、THD 13.89% [pdf:p9 Fig. 16(c)]。
- **原稿口径微差**：(a) Eq.(11) 得 α=54 μs，Sec.III-A 写 T_sw≤56 μs（选 50 μs 均在内）[pdf:p5–p6]；(b) Eq.(12) 仅乘加得 (528n+48)ns，Tab.II 含 Move/Cmp 为 (588n+102)ns [pdf:p5–p6]；(c) Sec.III-B 写 j=0..n-1 需 8n 周期，Fig.6/8 含 j=n [pdf:p6]；(d) Sec.V-A/B 对 Fig.13/15/16 子图指代与图注错位（实际：13(a–c)实测/(d–e)PSCAD/(f)FFT；15(a)/16(a)PSCAD/(b)所提法实测/(c)R–L 或 FFT）[pdf:p8–p9]；(e) Sec.V 称对照 FDM，Fig.15–17(a) 图注写 Bergeron [pdf:p8–p9]。

## 3. 视觉与证据地图（逐页回查索引）

|页码|章节与资产|展示内容|建议直看场景|
|---|---|---|---|
|[pdf:p1]|Abstract/Nomen./Sec.I|题录、DOI、符号表、HIL/PHIL|查符号与出处|
|[pdf:p2]|Sec.I–II; Fig.1–2|HIL/PHIL、TLE 总架构、5 贡献|查闭环接口|
|[pdf:p3]|Sec.II; Fig.3–4,Eq.(1)–(3)|500 km 模型对比、电报方程、边值|查模型偏差|
|[pdf:p4]|Sec.II–III; Fig.5,Eq.(4)–(10)|MOC 网格、递推式、上界约束|查索引与设计域|
|[pdf:p5]|Sec.III–B; Eq.(11)–(23)|α/β_z、PS/PL 算时、T_sw 区间|核 59/31 与 54/56|
|[pdf:p6]|Sec.III-B–C; Fig.6–8,Tab.I–II|PL 时序/DSP、可行域、资源/复杂度|必看:架构与 Tab.I/II|
|[pdf:p7]|Sec.IV; Fig.9–12,Tab.III|主电路、缩比表、控制与仿真|必看:拓扑与 Tab.III|
|[pdf:p8]|Sec.IV-C–V-A; Fig.13–14,Tab.IV|稳态/FFT、样机图、器件表|必看:Tab.IV/Fig.13|
|[pdf:p9]|Sec.V-B–C; Fig.15–18|阶跃、受端及 174 km 故障波形|必看:实测与图注|
|[pdf:p10]|Sec.VI,App.A–B; Fig.19,Eq.(24)–(26)|结论、C1–C7、Bergeron 复杂度|核系数与 CORDIC|
|[pdf:p11]|Refs [6]–[28],Biographies|参考文献与作者简介|溯源 [21]–[24],[27]|
