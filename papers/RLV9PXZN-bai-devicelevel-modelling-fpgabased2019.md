# Device-level modelling and FPGA-based real-time simulation of the power electronic system in fuel cell electric vehicle

**作者**：Hao Bai, Chen Liu, Rui Ma, Damien Paire, Fei Gao
**出处**：IET Power Electronics, Vol. 12, Iss. 13, pp. 3479–3487
**年份**：2019
**DOI**：10.1049/iet-pel.2019.0101
**Zotero key**：RLV9PXZN
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：FCEV 动力总成（四相交错 Boost、双向 Boost–Buck、三相逆变器及 PMSM）具有高频（达 100 kHz）与数十纳秒瞬态，传统非线性开关模型需迭代且延迟大。本文建非迭代器件级电热模型，在亚微秒步长下输出 5 ns 分辨率瞬态波形、损耗与结温 [pdf:p1–p2 Sec. 1]。
- **方法机制**：
  1. **网络分区**：母线电容与 PMSM 用显式前向欧拉（FE）离散，凭历史状态解耦三变换器并拆为 8 路并行半桥（HB）（5 路 DC–DC + 3 路 DC–AC）[pdf:p2–p3 Sec. 2.1, Fig. 3]。
  2. **动静分区**：静态模型由手册饱和区线性化得 Norton 电路，无迭代求解全局网络；动态模型在单步长内引入固定延迟，将感性开/关分 5 阶段，以线性与指数段解析重构波形并算损耗 [pdf:p3–p4 Sec. 2.2, Fig. 4–5]。
  3. **流水线 FPGA 与电热解耦**：200 MHz SCTL 部署 1 路网络求解器、1 路控制单元、1 路流水线 TPC（II=1，按 `0..7` 8 周期复用省 DSP48，曲线与 $\ln/e^x$ 查 LUT）、8 路波形生成（II=1，5 ns 分辨率）与 12 路结温模块（4 阶 Cauer 热网 FE 解耦并按 25/125 °C 插值反馈特性）[pdf:p4–p6 Sec. 3, Fig. 6–7]。
- **精确边界**：
  - *已验证*：最小步长 685 ns，实测 1 μs 步长与 5 ns 分辨率；离线比对 SPS（0.4 s）与 Saber（CM100DY-12H 瞬态及 10/20 kHz 结温），完成 10 kHz 控制器 HIL 测试 [pdf:p2 Sec. 1] [pdf:p6–p8 Sec. 3.3–5]。
  - *显式限制*：仅适用硬开关；忽略寄生电感（假定 $L_s/R_g$ 小）；电堆与蓄电池由理想直流源替代；开关规模受片上 LUT/DSP48 限制 [pdf:p2 Sec. 2] [pdf:p3 Sec. 2.2.2] [pdf:p9 Sec. 6]。
  - *未报告*：双向 Boost–Buck 波形与误差；数值字长、SPS/Saber 步长、Table 4 误差定义、Fig. 10 占空比及环温/壳温、控制器是否共板与 DAC/ADC 延迟 [pdf:p6–p8 Sec. 4–5]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 电容：$v_c(t)=v_c(t-\Delta t)+(\Delta t/C)i_c(t-\Delta t)$ [pdf:p2 Eq. (1)]。
  - PMSM：$v_d=R_S i_d+\dot{\lambda}_d-\omega_e\lambda_q$，$v_q=R_S i_q+\dot{\lambda}_q+\omega_e\lambda_d$（$\lambda_d=L_d i_d+\lambda_f,\lambda_q=L_q i_q$），$T_e=1.5p[\lambda_f i_q+(L_d-L_q)i_q i_d]$，$\dot{\omega}_m=(T_e-T_L-F\omega_m-T_f)/J$；$\dot{x}=Ax+Bu$ 按 FE 离散为 $x(t)=x(t-\Delta t)+\Delta t[Ax+Bu]_{t-\Delta t}$ [pdf:p2–p3 Eq. (2)–(8)]。
  - HB 静态：$I=mG_{HB}V+mK_{HB}J$，$m=(G_L+G_{on}^U+G_{on}^L)^{-1}$，由 $i_1$ 与 $g^U,g^L$ 查 4 态表 [pdf:p3 Eq. (9), Table 1]。
  - IGBT 动态：归约为 $x(t)=kt+x_0$ 与 $y(t)=(y_0-u)e^{-t/\tau}+u$ [pdf:p4 Eq. (18)–(19)]；含 $v_{ge}=V_g(1-e^{-t/\tau})+V_{ge0}e^{-t/\tau}$（$\tau=R_g(C_{ge}+C_{cg})$）、$i_c=i_{t0}e^{-t/\tau_{tail}}$、$\Delta t_i=-\tau\ln[(V_g-V_{ge2})/(V_g-V_{ge1})]$ [pdf:p3 Eq. (10)–(14)]，$i_{t0}/I_L=(\alpha\tau_{tail}/\Delta t_{off4})(1-e^{-\Delta t_{off4}/\tau_{tail}})$ 及 $dv_{ce}/dt=(V_{ge(pl)}-V_g)/(R_g C_{cg})$（$v_{ce}=v_{ge}$ 分界取 $C_{cg(s)}/C_{cg(l)}$）[pdf:p4 Eq. (15)–(17)]。
  - 结温插值：$X^{(T_j)}=[(X^{125^\circ C}-X^{25^\circ C})/100](T_j-25)+X^{25^\circ C}$ [pdf:p6 Eq. (20)]。
- **平台与配置**：NI PXI-e 1078 + NI-7975R（XC7K410T），LabVIEW FPGA + IP Builder HLS（无 HDL），200 MHz，Tek MSO2024B 录波 [pdf:p4 Sec. 3] [pdf:p8 Sec. 5]。目视 Fig. 2 交错 Boost 4 相各 1 下管 IGBT（含反并联二极管）+ 1 上管二极管，加 Boost–Buck 2 管与逆变器 6 管共 12 颗 IGBT（对应 `Gate[0..11]` 与 12 路结温），抽象为 8 路 HB [pdf:p2 Fig. 2–3] [pdf:p5–p6 Fig. 6a, Sec. 3.3]。CM100DY-12H 与 Cauer 参数见附录 [pdf:p9 Sec. 9.1]。HIL（Table 6）：L=800 μH、C=1 mF、$f_s$=10 kHz、$V_{fc}$=100 V、$V_{dc}$=500 V、n=3000 rpm、$T_e$=87 N·m；Boost 双环 PI，PMSM 转速 PI + 滞环 bang-bang；测空载 5000 rpm/s 启动、3000 rpm 下 300 N·m/s 加载至 60 N·m 及 0↔60 N·m 阶跃 [pdf:p8 Sec. 5, Fig. 11–12, Table 6]。

**表 1：FPGA 时序与 XC7K410T 资源（200 MHz，Table 2–3；未单列分摊）** [pdf:p6–p7 Table 2–3]

|模块|II(cyc)|延迟(cyc)|资源|总量|已用|占比(%)|
|-|-|-|-|-|-|-|
|Network solver|67|66|total slices|63,550|35,026|55.1|
|Control unit|1|2|slice registers|508,400|102,556|20.2|
|TPC module|1|40|slice LUTs|254,200|91,698|36.1|
|Waveform gen.|1|19|block RAMs|795|95|11.9|
|Junction temp.|5|4|DSP48s|1,540|704|45.7|

**表 2：网络误差（0.4 s，Table 4）与瞬态指标（Table 5）** [pdf:p7 Table 4–5]

|变量|误差(%)|变量|误差(%)|指标|FPGA|Saber|
|-|-|-|-|-|-|-|
|$i_a$|0.36|$i_b$|0.35|$t_{d(on)}$ (ns)|86|98|
|$i_c$|0.38|$i_{L1}$|2.36|$t_r$ (ns)|56|50|
|$i_{L2}$|1.73|$i_{L3}$|2.10|$t_{d(off)}$ (ns)|1126|1135|
|$i_{L4}$|2.01|$v_{dc}$|0.11|$t_f$ (ns)|183|175|
|$\omega_m$|0.81|$T_e$|1.79|$P_{L(on)}^{max}$ (kW)|40.8|42.5|
|电池侧|原表未单列|结温|原表未单列|$P_{L(off)}^{max}$ (kW)|30.2|29.6|

- **原稿注记**：(1) Fig. 11 标题误印为 `Transient waveforms`（实为控制器图）[pdf:p8 Fig. 11]；(2) Sec. 4 与 Sec. 5 用两套 PMSM 参数（$R_S$: 2.875 vs. 0.05 Ω，p: 8 vs. 4）[pdf:p9 Sec. 9.2]；(3) Sec. 3.2.4 结温句印作 `of the diode`（前句述 IGBT）[pdf:p6 Sec. 3.2.4]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看场景|
|-|-|-|-|
|[pdf:p1]|Sec. 1, Fig. 1|题录、摘要与 FCEV 框图|核对题录与整车架构|
|[pdf:p2]|Sec. 2.1, Fig. 2–3, Eq. (1)–(6)|主电路、8 路 HB 与电容/PMSM|核对 Boost 二极管与 HB|
|[pdf:p3]|Sec. 2.2, Fig. 4, Tab. 1, Eq. (7)–(14)|FE、Norton、开关表与阶段 1–2|复现 $G_{HB}/K_{HB}$ 与查表|
|[pdf:p4]|Sec. 2.2–3.1, Fig. 5, Eq. (15)–(19)|阶段 2–5、离线模型与 5 阶段图|核对 $C_{cg}$ 与瞬态分界|
|[pdf:p5]|Sec. 3.1–3.2, Fig. 6a–e|顶层、200 MHz 时序与子模块|核对流水线、TPC 与 LUT|
|[pdf:p6]|Sec. 3.2–4.2, Fig. 7, Eq. (20), Tab. 2|Cauer 热网、插值与延迟表|核对 685 ns 延迟与热网|
|[pdf:p7]|Sec. 4.3–5, Tab. 3–5, Fig. 8–9|资源表、SPS/Saber 对比|核对尖峰/拖尾与资源数|
|[pdf:p8]|Sec. 5–6, Fig. 10–12, Tab. 6|结温、控制器与 HIL 波形|核对纹波、环路与刻度|
|[pdf:p9]|Sec. 6–9 (Appendix)|局限、文献与器件/热网/PMSM 参数|提取参数与限制边界|
