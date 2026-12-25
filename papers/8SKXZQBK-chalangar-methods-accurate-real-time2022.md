# Methods for the Accurate Real-Time Simulation of High-Frequency Power Converters

**作者**：Hossein Chalangar, Tarek Ould-Bachir, Keyhan Sheshyekani, Jean Mahseredjian
**出处**：IEEE Transactions on Industrial Electronics, Vol. 69, No. 9, pp. 9613–9623
**年份**：2022
**DOI**：10.1109/TIE.2021.3114706
**Zotero key**：8SKXZQBK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：100–200 kHz 多变换器 FPGA 实时仿真（RTS）需数十纳秒固定步长 [pdf:p1]。ADC 精度不足；阻性开关模型（RSM）受限于全组合预存矩阵容量与二极管隐式导通导致的变次数步内迭代 [pdf:p1–p2]。前作直接映射法（DMM）缺通用证明、自动构表与多变换器扩展 [pdf:p2]。

**方法机制**：
1. **通用 DMM 与构表**：给定受控开关组合 σc，二极管极性不等式定义各可行组合 σfd 的过原点凸锥；提取无关超平面 W^σc，符号向量 p^σc 唯一判定凸锥，证明无迭代满射 f^σc=φ^σc(p^σc) [pdf:p3]。离线用 Algorithm 1（MPT 3.0 的 FME）去冗余并生成 W^σc、TCAM 与 RAM，在线查表输出 σfd [pdf:p3–p4]、[pdf:p8 Fig. 6]。
2. **解耦与 FPGA 实现**：子电路以 MANA 与 Backward Euler 预计算 F_k^σk [pdf:p4]、[pdf:p10 Table VIII]。DMM-SDD 一步延时交换接口量、DMM 消局部迭代 [pdf:p3]、[pdf:p5]；DMM-NTT 将子电路化为诺顿等效求全局接口方程，接口量绑定状态取自前步避全局迭代（relaxed NTT），子电路内用 DMM 避局部迭代 [pdf:p2 Fig. 1(c)]、[pdf:p3–p5]。硬件用标幺 35 位定点（32 位小数）与点积 MVMi，分串行双级与并行单级（约 2 倍 BRAM 换小步长）[pdf:p6–p8]。

**精确边界**：
- **验证范围**：EVBC(直流母线拆 2 子电路，离线 50 ns 对 EMTP，FPGA 75–175 ns)及 100 kHz RBC(单网络，FPGA 100 ns)[pdf:p5–p10]。
- **前置条件**：固定阻值 RSM 且全组合有恰当树 [pdf:p4]；Stage 2 的 19 组合假定 vo>0 [pdf:p6]；DMM-NTT 避全局迭代须接口量绑定状态取自前步 [pdf:p3]；ESU 在 IBC 失效，附加 CCM(二极管与控管互补)假设且开环 [pdf:p5–p6]。
- **未报告项**：未接外部控制器做闭环 HIL(仅 DAC 接示波器)[pdf:p9]；未报告 FME 耗时、超 2 子电路或多端口 NTT 开销、RBC 时钟与绝对资源数，及 Table VI 具体架构与步长 [pdf:p4]、[pdf:p8–p9]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **DMM** [pdf:p3 Eq. (1)–(8)]：f^σc:z↦σd，v_d=Q^σ z，S(σd)Q^σ z<0（S 对角元 ON=-1、OFF=+1）；凸锥 C^σc(σd)={z|S(σd)Q^σ z<0}；p^σc=sgn(W^σc z)，f^σc=φ^σc(p^σc)；单相整流 {0,6,9,15} 见 [pdf:p3 Eq. (9)]、[pdf:p4 Table I]。
- **NTT 与子电路** [pdf:p4–p5 Eq. (10)–(19)]：w_k^out=w_k^h-H_k^σk w_k^in，全局消元 H_red^σ w^if=w_red^h，w_k^h=Γ_k^σk z_k；MANA 化简为 [x_k(t),y_k(t)]^t=F_k^σk z_k(t)；母线 v_dc=(g1^σ1+g2^σ2)^(-1)(i1^h+i2^h) [pdf:p5 Eq. (19)]。

**平台与拓扑**：ZC706(XC7Z045,等效 K325T)+TI DAC3484(4ch,16-Bit,1.25-GSPS)，EVBC 时钟 320 MHz [pdf:p8–p9 Fig. 7]。
- **EVBC（Fig. 2, Table II）** [pdf:p5–p6]：Stage 1 含 vac=240V/60Hz, Rs=2Ω, Ls=1mH, d1–d4, 100kHz 两相 IBC（L1=L2=386μH, s1–s2, d5–d6）, Cdc=1mF（16 组合, W1 32×6, F1 4×6）；Stage 2 含 50% 逆变 s3–s8, 三相 LLC（Lr=20μH, Lm=60μH, Cr=30nF, fr1=205/fr2=102kHz）, n=16/3 变压器, d7–d12, Co=1mF, RL=25Ω（19 组合, W2 30×11, F2 10×11）；Roff/Ron=10^5/10^-3 Ω。0–0.4s 序列含启动（200kHz）、0.14–0.15s 短路、0.21–0.22s LLC a-b 故障及 0.33–0.40s 降频 150kHz；MVM 尺寸见 [pdf:p7 Fig. 5]。
- **RBC（Fig. 9）** [pdf:p9]：100kHz，vg=150V, Lg=1mH, Cs=0.32nF, Cr=3.2nF, Lr=32μH, Co=0.1mF, RL=250kΩ（图标）；2 控管 4 二极管，10 组合，W^σc 14×6, F^σ 5×6。

**核心量化结果**：

EVBC 离线 %2-norm error（Δt=50 ns，对 EMTP）[pdf:p6 Table III]：

|Method|SDD iL1|SDD ira|SDD ima|SDD vo|NTT iL1|NTT ira|NTT ima|NTT vo|
|-|-|-|-|-|-|-|-|-|
|ESU|6.6|3.9|6.7|2|6.6|3.7|8.9|2|
|DMM|1.3e-2|4.7e-3|1.2e-2|1.3e-4|1.4e-8|9.5e-9|1.2e-8|2.8e-9|

EVBC 运算量与 K325T（320 MHz）步长及资源 [pdf:p8 Table IV–V]：

|Item|ESU-SDD|DMM-SDD双|DMM-SDD单|DMM-NTT双|DMM-NTT单|
|-|-|-|-|-|-|
|Mult+Add=Tot|223+200=423|667+588=1255|未单列|673+609=1282|未单列|
|Power(GOP/s)|5.640|10.040|未单列|7.325|未单列|
|Step(ns)|75|125|75|175|100|
|LUTs|1787(0.8%)|4784(2.3%)|6485(3.18%)|5118(2.5%)|6513(3.14%)|
|Registres|5572(1.3%)|14119(3.4%)|16182(3.9%)|14223(3.4%)|16835(4.1%)|
|BRAMs|36.5(8.2%)|74.5(16.7%)|142(31.9%)|78.5(17.6%)|143.5(32.2%)|
|DSP Blocks|156(18.5%)|428(50.9%)|476(56.6%)|448(53.3%)|480(57.1%)|

- **FPGA 实测与 RBC** [pdf:p9 Table VI–VII]：EVBC(版本未单列) %2-norm error 为 iL1 2.04e-2、ira 9.63e-3、ima 8.51e-3、vo 8.65e-3(Fig. 8 测 ira=200.000 kHz)；RBC(100 ns, 209 op=114 Mult+95 Add)误差 ig 8.25e-3、ir 8.03e-3、vCs 5.6e-2、vCr 2.22e-2、vo 9.12e-3，K325T 占比 LUT 1.1%、Reg 1.6%、BRAM 6.5%、DSP 25.7%(绝对数未单列)。
- **文献对比** [pdf:p10 Table VIII]：[9]36 ns/50 kHz(BE,无二极管/变步长)；[14]100 ns/10 kHz(预测校正,依赖拓扑)；[15][16]50/100 ns、100/50 kHz(LIM,禁单管监测/需先验)；[17]15 ns/160 kHz(FE,缺全模式)；[18]25 ns/500 kHz(BE,特定拓扑)；本文 75 and 100 ns/200 kHz(BE,资源较高)。
- **原稿口径微差**：(1)正文称 ESU 误差“below 5%”，Table III 中 iL1(6.6%)、ima(6.7%/8.9%) 超 5% [pdf:p6]；(2)Table V 中 DMM-NTT 单级 LUT(6513) 高于 DMM-SDD(6485)，占比反印 3.14%/3.18%；Table IV 算力按双级折算 [pdf:p8]；(3)RBC 正文称 ir=99.935 kHz，Fig. 10 实印 99.939 kHz [pdf:p9–p10]；(4)Eq. (17) 中 H 符号与转置异于 Eq. (10)；摘要 75–175 ns，Table VIII 仅列 75 and 100 ns [pdf:p1]、[pdf:p4–p5]、[pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图|
|-|-|-|-|
|[pdf:p1]|元数据、Sec. I|题名、作者、DOI、综述|核对元数据与引文|
|[pdf:p2]|Sec. I–II、Fig. 1|4 项贡献、三类框图|核查 relaxed NTT|
|[pdf:p3]|Sec. III、Eq. (1–9)|DMM 证明与整流例|复核 Eq. (1–8)|
|[pdf:p4]|Table I、Alg. 1、Eq. (10–15)|TCAM、FME、NTT/MANA|核对 Alg. 1 与式|
|[pdf:p5]|Fig. 2、Table II、Eq. (16–19)|EVBC 参数与诺顿式|核查边界与 Eq. (17)|
|[pdf:p6]|Fig. 3、Table III|16/19 邻接图与误差|核对 5% 微差|
|[pdf:p7]|Fig. 4–5|EVBC 波形与数据通路|查故障偏差与 MVM|
|[pdf:p8]|Table IV–V、Fig. 6|算力、TCAM 与资源表|核查 LUT 占比异常|
|[pdf:p9]|Fig. 7–9、Table VI–VII|平台与 EVBC/RBC 实测|核查实物与表 VI–VII|
|[pdf:p10]|Table VIII、Fig. 10|对比表、RBC 截屏、结论|核对 99.939 kHz|
|[pdf:p11]|Refs [16–31]、简介|参考文献与作者履历|追溯 [10][18][24][31]|
