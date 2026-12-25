# ANN-Aided Data-Driven IGBT Switching Transient Modeling Approach for FPGA-Based Real-Time Simulation of Power Converters

**作者**：Qian Li, Hao Bai, Elena Breaz, Robin Roche, Fei Gao
**出处**：IEEE Transactions on Transportation Electrification, Vol. 9, No. 1, pp. 1166–1177（HAL 归档版 hal-04172647v1）
**年份**：2023
**DOI**：10.1109/tte.2022.3201656
**Zotero key**：C5DJZKNP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：二值电阻、ADC 等系统级模型无法刻画 IGBT 开关暂态尖峰、高 di/dt 与 dv/dt 诱发 EMI 及损耗；物理级模型过慢难实时运行 [pdf:p2 Sec. I]。既有数据驱动法中，单工况拟合加插值/LUT 泛化差且 LUT 随维度剧增；联合训练时 RNN 反馈限步长（文献 [12] 为 100 ns），深层 FFNN 延迟过高 [pdf:p3 Fig. 1]。本文提出“系数时变 FFNN”，在 FPGA 以 5 ns 分辨率复现物理级 IGBT 暂态 [pdf:p2–p4 Abstract, Sec. I]。
- **方法机制**：
  1. **时点切片与同构 FFNN**：Python 批驱动 LTspice 仿真半桥硬开关物理 IGBT，按 5 ns 均值截取开通/关断窗口，按离散时点拆成 N 个一维子集，仅映射稳态 [T,Vce,Ic] 至单时点瞬态 [ic,vce]，去除时间输入 [pdf:p3 Fig. 1] [pdf:p4–p6 Eq. (1)–(2)]。各子集训同构 3-5-2 FFNN（tanh/purelin，LM 重训 30 次择优），[-1,1] 归一化系数离线回缩进权值偏置；650 组网络共结构，每组 32 系数存 BRAM [pdf:p6–p7 Fig. 4–Fig. 6, Fig. 8]。
  2. **双 IP 核 5 ns 流水线**：LabVIEW FPGA 200 MHz 部署两并行 IP 核。IP1 据相邻系统步门极切换稳态(s=3)、开通(s=1, index 0–149)或关断(s=2, index 0–499)并锁存 (Vce,Ic)；IP2 按 index 加偏移(+0/+150)读 BRAM 系数，5 路并行计算并查表实现 tanh，首输出延迟 185 ns，此后每 5 ns 输出一点，经选择器切换稳态/暂态 [pdf:p7–p8 Fig. 8, Table I]。
  3. **四相 FIBC 双层多速率**：系统层 IP3 用二值电阻与后向欧拉离散，每相据门极和上拍电感电流符号构 3 态 FSM（含断续态，无迭代），BRAM 预存 3^4=81 个 H(t) 矩阵查表求状态与稳态开关量 [pdf:p9–p10 Fig. 11–Fig. 12]。顶层 SCTL 同步 1 个 IP3（400 ns）与 4 路独立 IGBT（5 ns）[pdf:p10 Fig. 13]。
- **精确边界与未报告项**：数据自厂商校准 LTspice 模型（非实测），Rg、Vg 固定且未计个体离散性 [pdf:p4–p5 Sec. II-A] [pdf:p11 Sec. V]。系统层向器件层单向解耦（暂态不回馈网络方程），器件层仅建 4 支 IGBT、未建二极管暂态模型 [pdf:p9–p10 Fig. 13]。FIBC 仅在 0.6 开环占空比与 20 ℃ 验证，未耦合热网络与外部控制器闭环 HIL [pdf:p11 Sec. IV-C, Sec. V]。未报告：650 网训练总耗时；tanh LUT 表深/位宽/插值及误差；IP1/IP2 小数位分配；Ron/Roff 阻值；Fig. 10 为全集 9225 组统计，未单列 10% 测试集及训练集外（如启动 >125 A）外推误差 [pdf:p7–p11 Sec. III–IV]；照片含 NI 5741，但无示波器模拟输出波形 [pdf:p7 Fig. 7] [pdf:p10 Fig. 14]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：切片 X(M×3), Yj(M×2)，M=9225，开通 N=150(750 ns)/关断 N=500(2500 ns) [pdf:p5–p6 Eq. (1)–(2)]。FFNN：Ynorm=wo·tanh(wh·xnorm+bh)+bo，tanh(n)=2/(1+e^(-2n))-1，wh(5×3),bh(5×1),wo(2×5),bo(2×1)；vnorm=2(v-min)/(max-min)-1=sv+r（回缩至权值偏置）[pdf:p6–p7 Eq. (3)–(5), Fig. 6]。相对 RMS 误差=sqrt(Σ(yj_pro-yj_ref)^2/Σyj_ref^2)×100%；FIBC：x=[iL1..iL4,vC1,vC2]^T, u=[vin]^T, R_Si(Di)∈{Ron,Roff}，原文离散式 x(t)=[(I-A(t)Δtsys)^(-1), Δtsys·B(t)][x(t-Δtsys);u(t)]=H(t)[x(t-Δtsys);u(t)]，ic_st=(RDi·iLi+vCj)/(RSi+RDi)，vce_st=ic_st·RSi [pdf:p8–p9 Eq. (6)–(11)]。
- **配置**：Onsemi FGY160T65SPD-F085(650 V/160 A)；LTspice 最大步长 2 ns、单次 15 μs(5/10 μs 开关，Rg=20 Ω, Vg=0/15 V)；T=20–100 ℃(10 ℃)、IL=5–125 A(5 A)、Vcc=400–600 V(5 V) 共 9225 组；PC(Xeon W-2123 3.6 GHz, 32 GB)单次 LTspice 约 9.4 s，MATLAB 2018 跑 FFNN 为 0.04 s(235×)[pdf:p4–p5 Sec. II-A] [pdf:p7 Sec. II-B]。隐层 5 神经元由开通第 40 子集 MSE 选定，75/15/10% 划分，H=30 [pdf:p6–p7 Fig. 4, Fig. 6]。平台 NI PXIe-7975R(XC7K410T：508,400 Regs, 254,200 LUTs, 1,540 DSP48s, 795 BRAMs)+NI 5741，200 MHz SCTL [pdf:p7–p8 Sec. III-A]。FIBC：L1–L4=500 μH, C1=C2=500 μF, Vin=200 V, RL=20 Ω, 20 kHz 四相 90° 交错，开环 D=0.6, T=20 ℃, 50 ms [pdf:p9–p11 Sec. IV]。

**表 1：FPGA IP 核与 FIBC 资源/时序（XC7K410T @ 200 MHz）** [pdf:p8 Table I] [pdf:p10 Sec. IV-B]

|单元|格式/步长|II/延迟|Regs|LUTs|DSP48s|BRAMs|
|---|---|---|---|---|---|---|
|IP1(状态)|32b/5ns|1/0|0(0%)|410(0.2%)|0(0%)|0(0%)|
|IP2(FFNN)|32b/5ns|1/36|13,674(2.7%)|4,821(1.9%)|128(8.3%)|37(4.7%)|
|IP3(网络)|40b标幺/400ns|34/33|2,347(0.5%)|4,474(1.8%)|61(4.0%)|4(0.4%)|
|FIBC整机|混合/双层|—|69,381(13.6%)|56,542(22.2%)|575(37.3%)|257(32.3%)|

**表 2：IP3 标幺定点位宽权衡（1 符号+1 整数位，相对 64b 浮点 iL1 MAE）** [pdf:p9–p10 Table II]

|位宽|Regs|LUTs|DSP48s|BRAMs|延迟|iL1 MAE|
|---|---|---|---|---|---|---|
|30b|2,083(0.4%)|3,743(1.5%)|61(4.0%)|4(0.4%)|32|4.12E-3|
|40b(用)|2,347(0.5%)|4,474(1.8%)|61(4.0%)|4(0.4%)|33|6.04E-6|
|50b|2,744(0.5%)|4,467(1.8%)|111(7.2%)|7(0.9%)|37|7.24E-9|
|64b|3,298(0.6%)|5,067(2.0%)|162(10.5%)|7(0.9%)|45|2.51E-10|

**表 3：器件与四相 FIBC 相对 LTspice 模型 RMS 误差** [pdf:p8 Fig. 9–Fig. 10] [pdf:p11 Table III]

|对象|项 1|项 2|项 3|项 4|
|---|---|---|---|---|
|单管 X516=[20,501.17,80.18]|开ic:0.438%|开vce:0.836%|关ic:1.733%|关vce:0.589%|
|单管 9225 组(<5%占比)|开ic:94.6%|开vce:100%|关ic:86.2%|关vce:92.5%|
|FIBC 50 ms(Table III)|iL1:3.6570%|vC1:0.532%|ic1:4.1783%|vce1:1.2574%|

## 3. 视觉与证据地图（逐页回查索引）

|物理页|定位与内容|回查场景|
|---|---|---|
|[pdf:p1]|HAL 封面(TTE 2023, 9(1), 1166–1177, DOI)|核对题录与中名|
|[pdf:p2]|Abstract, Abbreviations, Sec. I|核对署名与动机|
|[pdf:p3]|Sec. I, Fig. 1(三种切片范式对比)|核查按时点切片|
|[pdf:p4]|Sec. I–II, Fig. 2(流程、半桥、波形簇)|核查电路与延迟|
|[pdf:p5]|Sec. II-A, Eq. (1), Fig. 3(批采集流程)|复现采集链路|
|[pdf:p6]|Sec. II-B, Eq. (2)–(4), Fig. 4–6|核查隐层与回缩|
|[pdf:p7]|Sec. II–III, Eq. (5), Fig. 7–8(台架/IP1-2)|核查状态与寻址|
|[pdf:p8]|Sec. III, Table I, Eq. (6), Fig. 9–10|核对资源/直方图(右下误标(a))|
|[pdf:p9]|Sec. IV, Eq. (7)–(11), Fig. 11–12, Table II|核查拓扑与定点|
|[pdf:p10]|Sec. IV-B–C, Fig. 13–14(FSM/50 ms 波形)|核查同步与暂态|
|[pdf:p11]|Sec. IV-C–V, Table III, Refs [1]–[19]|核对误差与局限|
|[pdf:p12]|Refs [20]–[26], Biographies(无附录)|追查引文 [23][24]|
