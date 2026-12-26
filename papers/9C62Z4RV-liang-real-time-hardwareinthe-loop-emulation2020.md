# Real-Time Hardware-in-the-Loop Emulation of High-Speed Rail Power System With SiC-Based Energy Conversion

**作者**：Tian Liang, Qin Liu, Venkata R. Dinavahi
**出处**：IEEE Access, Vol. 8, pp. 122348–122359
**年份**：2020
**DOI**：10.1109/access.2020.3006904
**Zotero key**：9C62Z4RV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向 SiC 功率器件高速铁路（HSR）交流牵引系统，商用 HIL 系统级开关模型忽略纳秒暂态，物理模型需多步牛顿迭代，有限元模型依赖内部几何参数且算力过大；SiC 低寄生电阻与电容还在开关瞬间诱发高频弱阻尼振荡，需兼具纳秒器件暂态与微秒全网仿真的电热模型及硬件架构 [pdf:p1–p3 Sec. I–II]。

### 方法机制
1. **振荡机理**：针对混合 SiC IGBT 模块（CMH1200DC-34S）在 MMC 半桥子模块正/负电流下的两类振荡工况（Scenario 1/2），计及模块寄生电感、杂散电感、结电容与等效电阻，建立反向恢复电流 $I_{rr}$ 注入的等效 RLC 回路 [pdf:p3 Fig. 1]。
2. **基于手册的 Wiener-Hammerstein 电热模型**：含前级线性动态（一阶 RC 近似栅极充放电延迟）、中级时变静态（IGBT/二极管表为结温 $T_{vj}$ 线性插值的电导并联 VCCS，耦合 6 阶 Foster 热网；热网按系统级步长交互并采用手册标准损耗）与后级线性动态（开通分 $t_r$ 一阶电导、三角形峰流 $I_{rr}$、RLC 振荡 3 段；关断分线性下降与 $t_f$ 一阶 VCCS 交点及拖尾叠加 RLC 振荡 2 段，初值系数 $\alpha$ 按电流调为交点百分比），再由归一化损耗拟合经 $V=P/I$ 重构 $V_{CE}$ [pdf:p2–p7 Tables 1–2, Figs. 2–6]。
3. **MPSoC-FPGA“借时”实现**：1×ZCU102 与 2×VCU118 经 QSFP/SFP Aurora 互联（延迟 650 ns）[pdf:p6–p7 Fig. 9]。器件级在 ZCU102 1.3 GHz ARM 核上借 500 ns 充电期预计算开通暂态：静态/一阶步长 100 ns，振荡段复用预存历史电流单点耗时 6 ns 支撑 10 ns 输出；系统级 AT 牵引网与 5 电平 MMC 驱动步长 10 μs [pdf:p6–p7 Sec. IV–V] [pdf:p11 Table 6]。

### 精确边界条件
- **已验证范围**：器件级在开通 168–1206 A、关断 192–1200 A 对标 SaberRD，并与 Si 模块作 10 s 结温对比 [pdf:p7–p9 Figs. 10–13]；系统级在 27.5 kV AT 牵引网与 3 kV MMC 驱动下对标 PSCAD/EMTDC 5 处列车位置线压、变流器波形及 FFT，经 DAC 示波器输出 [pdf:p6–p10 Figs. 7–14, Table 3]。
- **显式前置条件**：振荡区预存历史电流要求 $I_C$ 对 $Q_{rr}$ 影响甚微 [pdf:p7 Sec. V]；$\omega\approx 1/\sqrt{LC}$ 需 $R\ll 2\sqrt{L/C}$ [pdf:p5 Eq. 13]；稳态忽略二极管电容 [pdf:p4 Sec. II-C]。
- **本文未涵盖或未报告**：无物理 IGBT 双脉冲实测或外接实物控制器闭环；京沪全线（1318 km、27 变电所、26 分区所）未全线硬件展开 [pdf:p6 Sec. III-A] [pdf:p11 Table 4]；未报告 FPGA 主频、位宽、资源绝对数、ZCU102 内 ARM/PL 详细切分、器件级并行子模块数、式 (16)–(17) 拟合系数及电机铭牌参数。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（依高清页图核对，修正文本层丢失的 $\Omega$ 与 $\Delta t$）
- **振荡与充电** [pdf:p3 Eqs. 1–5]：$\omega\approx 1/\sqrt{L_s'C_{oes}(V_R)}$，$L_s'=L_{C1}+L_{E1}+L_S+L_{C2}$，$R_{Gon}=R_{Int}+R_{Ext(ON)}=1.3\,\Omega$，$X_G=R_{Gon}+1/(j\omega C_{ies})$，$R_{eq}=|(X_G j\omega L_{E1})/(X_G+j\omega L_{E1})+R_{ON2}|\approx 1.5\,\Omega$，$C_{eq}=T_d/(2.2R_{Geq})$。
- **静态、动态与损耗重构** [pdf:p4–p5 Eqs. 6–8, 12–17]：$g_{ON}(T_{vj}),v_{ON}(T_{vj})$ 按高低两温线性插值，$i_{ON}=v_{ON}g_{ON}$；振荡解 $i=I_0e^{-\delta t}\cos(\omega t)$（$I_0=I_{rr}=4Q_{rr}f_{osc},\delta=R/2L$）；一阶 $1/(\tau S+1)$ 双线性离散得 $h(t)=(\Delta t+\Delta t z^{-1})/[\Delta t+2\tau+(\Delta t-2\tau)z^{-1}]$；归一化损耗 $P_{ON}$（线性/二次/衰减余弦）与 $P_{OFF}$（两线性加指数振荡）分段积分后由 $V=P/I$ 重构电压。

### 实验配置与关键参数
- **平台与器件**：1×ZCU102（A53 四核+R5 双核，ARM 1.3 GHz）+2×VCU118+DAC+示波器，Aurora 650 ns [pdf:p6–p7 Sec. IV–V]。CMH1200DC-34S：$L_{E1,2}=10$ nH，$L_{C1,2}=20$ nH，$L_S=100$ nH，$C_{oes}=1.17$ nF，$R_{eq}=1.5\,\Omega$，$Q_c(1/2\text{ mod})=2.5\,\mu$C，$I_{rr}=100$ A [pdf:p11 Table 7]；6 阶热阻 $R_{th}^i$（原表 [K/kw]）=0.0096/0.1893/0.4044/0.3967/16/10，$\tau_{th}^i$=0.1/5.8/60.2/351.2/3000/45000 ms [pdf:p4 Table 2]。
- **牵引网**：27.5 kV 接触网、3 kV/10 mF 直流母线、2000 Hz 载波、PR $K_P=0.7,K_R=0.4$；AT 线自阻抗 $Z_C=0.119+j0.752,Z_F=0.204+j0.885,Z_R=0.162+j0.671\,\Omega$/km（全表见 Table 8）[pdf:p6 Sec. III] [pdf:p11 Table 8]。

### 核心量化表（据高清页图 Table 3–6 及正文核录）

| 维度 | 指标 | 数值结果 | 来源 |
|---|---|---|---|
| 器件误差 | $i_{on}$/$v_{on}$/$i_{off}$/$v_{off}$ 均值 | 0.17%/4.32%/1.02%/3.72%（vs SaberRD） | [pdf:p11 Table 5] |
| 器件时序 | 一阶/振荡/单点耗时 | 100 ns/10 ns/6 ns（168 A 延 472 ns、1206 A 458 ns < 500 ns） | [pdf:p7 Sec. V] [pdf:p11 Table 6] |
| 10 s 结温 | SiC vs Si 结温范围 | SiC $\le 41\,^\circ$C；Si 40–43 °C（约 3 倍） | [pdf:p7–p8 Fig. 12] |
| 系统精度 | 步长/线压误差/均值 | 10 μs；0.07‰–6.12‰（峰 Loc.7–Pos.7）；均值 0.217%（vs PSCAD） | [pdf:p9 Table 3] [pdf:p11 Table 6] |
| MMC/FFT | 臂电容；成形/电机 THD | 上 727–742 V(2.022%)/下 726–741 V(2.024%)；THD 24.633%/11.166%（PSCAD 25.354%/11.805%，50 Hz，4/8 kHz 谐波） | [pdf:p9–p10 Fig. 14] |
| 板卡资源 | BRAM/DSP/FF/LUT | ZCU102(T1) 21.81/45.83/26.17/90.92%；VCU118-1(T2+S1) 0.07/46.67/29.01/67.47%；VCU118-2(T3+T4+S2) 0.14/63.56/35.08/88.55% | [pdf:p11 Table 4] |

> **原稿口径注记**：① 正文称 1 变电所下 1 上行 1 下行两列车，Table 4 实列 3 板 4 列车（T1–T4）与 2 车站 [pdf:p9 Sec. V] [pdf:p11 Table 4]；② 摘要/结论称器件级 10 ns，正文与 Table 6 细分为一阶 100 ns、振荡 10 ns（单点 6 ns）[pdf:p1 Abstract] [pdf:p7 Sec. V] [pdf:p11 Table 6]；③ Si 型号正文印 FD1000R171E4、Fig. 12 印 FD1000R17IE4，正文误称 Fig. 10(c) 为关断电流（实为开通重构电压），反向恢复电荷混用 $Q_{rr}$ 与 $Q_c$ [pdf:p5 Eq. 12] [pdf:p7–p8 Figs. 10–12] [pdf:p11 Table 7]；④ 全文 8 表皆为嵌入图片，文本层缺失全部表内数值。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 资产编号 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名、Abstract、Sec. I | 题名、作者、基金、摘要与引言 | 核题录、DOI 与摘要口径 |
| [pdf:p2 引言] | Sec. I–II | 三类电/两类热模型综述、W-H 构型 | 核建模选型与定义 |
| [pdf:p3 振荡表1] | Fig. 1、Table 1、Eqs. 1–5 | 两类振荡回路、手册表（图）、充电式 | **必看**：读 Table 1 与 $\Omega$ |
| [pdf:p4 静态热网] | Fig. 2–4、Table 2、Eqs. 6–11 | 充放电、诺顿静态、6 阶热路与表（图） | **必看**：读 Table 2 热阻 |
| [pdf:p5 动态建模] | Fig. 5、Eqs. 12–17 | 分段动态、振荡解、双线性与损耗积分 | **必看**：核 Fig. 5 与 $\Delta t$ |
| [pdf:p6 拓扑框图] | Fig. 6–8、Sec. III–IV | 电压重构、京沪 AT 网、5 电平 MMC、平台 | **必看**：查接线与 650 ns |
| [pdf:p7 平台借时] | Fig. 9、Sec. IV–V | ZCU102+双 VCU118 实拍、ARM 借时算账 | 核实拍与 472/458 ns |
| [pdf:p8 器件对比] | Fig. 10–12 | 四档电流 SaberRD、损耗、Si/SiC 结温 | **必看**：核拟合与型号 |
| [pdf:p9 实拍表3] | Fig. 13、Table 3、Sec. V | 器件示波器 vs SaberRD、线压误差表（图） | **必看**：读 Table 3 与 13b |
| [pdf:p10 系统波形] | Fig. 14(a)-(i) | 系统示波器 vs PSCAD 9 组波形与 FFT | **必看**：核基波与 THD |
| [pdf:p11 核心诸表] | Table 4–8、Sec. VI、Refs 1–12 | 资源/误差/延迟/器件/网参表（图）、结论 | **必看**：读 Table 4–8 |
| [pdf:p12 文献简介] | Refs 13–42、作者简介 | 其余 30 篇文献（含作者团队前作）与简历 | 追引文献与作者脉络 |
