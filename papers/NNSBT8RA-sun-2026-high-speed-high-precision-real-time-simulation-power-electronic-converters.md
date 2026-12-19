# A High-Speed and High-Precision Real-Time Simulation Method for Power Electronic Converters With Low FPGA Resource Consumption

**作者**：Zonghui Sun, Zhuolan Li, Yanting Niu, Chudong Wang, Yu Zhang（HUST）
**出处**：IEEE Trans. Power Electron., vol. 41, no. 11, pp. 20361–20371, Nov. 2026
**年份**：2026
**DOI**：10.1109/TPEL.2026.3705740
**Zotero key**：NNSBT8RA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：Ron/Roff 模型 PEC 实时仿真中，一阶后向欧拉（BE）法随步长增大误差剧增（200 kHz LLC 于 50 ns 时 iLr 误差 0.55 A / ~7%，vCr 误差 10.62 V / ~4.6%）[pdf:p3 Fig. 2]；标准二阶梯形（T）法含 k 与 k-1 时刻矩阵乘积致存储指数级增长 [pdf:p2–p3 Eq. (4)–(5)]；以单态矩阵 Eq. (6) 联用预测-校正法（PCM）时，因高阻 Roff 使阻断电流允许区间极窄（LLC 副边 H2 仅 iT2∈(-0.008,0.008) A），状态误差会诱发导通/阻断反复跳变与振荡 [pdf:p3–p4 Fig. 3, 5]。既有 PCM [17]–[19] 每半桥需 4 次乘法（或移位加 SAO）及多层逻辑，限制步长 [pdf:p2 Sec. I]、[pdf:p6 Fig. 8]。
- **方法机制**：
  1. **改进梯形法（IT）**：保持单态矩阵存储与 MVM 次数同 BE，按任一半桥臂是否阻断（σh,j(k)==σh0）切换离散算子——全非阻断时采用单态近似 T 矩阵与 u(k)+u(k-1)，任一臂阻断时切至 BE 矩阵与 u(k)，兼顾非阻断区二阶精度与阻断区无振荡 [pdf:p4–p5 Eq. (8)–(12)]。
  2. **无乘法开关辨识与紧凑路径**：半桥按 (Ra,Rb) 分 4 态 σh0(Roff,Roff)、σh1(Roff,Ron)、σh2(Ron,Roff)、σh3(Ron,Ron) [pdf:p5 Fig. 6]。结合线性外推与跃迁校正（σh1/σh2 变化必经 σh0），令 Roff 取 2 的整数倍/幂次（原文 "an integer multiple of 2"），以定点缩放移位电压 vh* 替代 ih·Roff 乘法，化简为单判据 Eq. (20) 并自动检测死区 [pdf:p5–p6 Eq. (13)–(20)]。FPGA 无流水线并行 MVM，时钟上升沿更新状态，组合逻辑经 1 次减法（SO）与 1 次逻辑判断（LO）输出开关态，通路压至 1 MVM+1 SO+1 LO [pdf:p6 Fig. 7–8]。
- **边界、未报告项与原稿核对**：
  - 面向状态空间法建模的半桥型 PEC，验证覆盖 LLC、CLLLC、DAB 三种单变换器 [pdf:p6–p9]。仅 LLC 含功率级样机实测对比（误差归因于忽略寄生参数），CLLLC（含输出短路）与 DAB 实时仿真仅对标 Simulink 参考模型 [pdf:p7–p9 Fig. 11, 14, 17]。
  - 未报告项：Ron/Roff 具体阻值（仅 Fig. 5(c) 示 vo/Roff≈0.008）、DAB 死区时长、CLLLC 短路故障时刻与故障电阻 [pdf:p4 Fig. 5(c)]、[pdf:p8–p9 Sec. IV-B–C]。
  - 原文微差：① 正文称 LLC/CLLLC/DAB 状态更新需 20/36/6 次乘法，仅对 DAB 说明输入预乘入矩阵后硬件需 4 次，Table VIII 按每乘法 2 DSP48 实占 32/60/8 个（对应 16/30/4 次），LLC/CLLLC 未单列预乘说明 [pdf:p7–p10]；② Eq. (21) 左侧记 δ%，右侧实为绝对 RMSE，表内以 A/V 报告 [pdf:p6–p9]；③ Table VIII 中 [15] 在 XC7K325 印为 88(10.84%)（按 840 计为 10.48%）[pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：ẋ=Aσx+Bσu，σ={σh,1,…,σh,n} [pdf:p2 Eq. (1)–(2)]；IT 更新 x(k)=Pσx(k-1)+Qσz(k)，非阻断取 M_A*σ=(I-ΔtAσ/2)⁻¹(I+ΔtAσ/2)、M_B*σ=(I-ΔtAσ/2)⁻¹(ΔtBσ/2)、z=u(k)+u(k-1)，阻断取 Fσ=(I-ΔtAσ)⁻¹、Hσ=ΔtFσBσ、z=u(k) [pdf:p3–p5 Eq. (6)–(12)]；外推 ip_h(k)=2ih(k-1)-ih(k-2)、vp_h(k)=2vh(k-1)-vh(k-2)，Eq. (20) 据 (ga,gb)、vp_h(k)<0 及 vh*(k-1) 与 ip_h(k),ih(k-1) 判 σh(k) [pdf:p5–p6 Eq. (16), (20)]；δ%=√(∑(fModel-fRef)²/n) [pdf:p7 Eq. (21)]。
- **平台与位宽**：XC7K325TFFG900-2（AX7325B）、PLL 100 MHz（10 ns）、TMS320F28335 门极、Verilog/Vivado 默认策略、Simulink 基线 [pdf:p7 Fig. 10]、[pdf:p9 Sec. IV-C]。Table II：状态/输入 35 bit（1 符+9 整+25 小），矩阵 25 bit（1 符+1 整+23 小）[pdf:p6]。
- **算例参数与离线绝对 RMSE（10/20/50 ns，Table I/III–VII）**：
  - LLC [pdf:p3]、[pdf:p6]：x=[iLr,iLm,vCr,vo]T；Lr=14μH,Lm=75μH,Cr=29nF,Co=330μF,Ro=5Ω,n=17:3,vin=400V,fs=200kHz,td=250ns；RMSE：iLr 0.0459/0.0918/0.2192A，vCr 0.7436/1.4992/3.7382V。
  - CLLLC [pdf:p8]：x=[iLr1,iLr2,iLm,vCr1,vCr2,vo]T（iLr2非独立）；Lr1=50μH,Lr2=0.4μH,Lm=80μH,Cr1=20nF,Cr2=400nF,Co=200μF,Ro=2Ω,n=8:1,vin=200V,fS1–4=200kHz,td=200ns；RMSE：iLr1 0.0147/0.0294/0.0772A，iLm 0.0116/0.0231/0.0562A，iLr2 0.1207/0.2402/0.6040A，vCr2 0.1721/0.3420/0.8602V。
  - DAB [pdf:p8–p9]：x=[iLp,vo]T；Lp=20μH,Co=1000μF,Ro=50Ω,n=1,vin=200V,fs=100kHz，SPS 占空比 0.32，初值 525V；RMSE：iLp 0.1262/0.1251/0.6323A，vo 0.0112/0.0084/0.2792V。

**Table VIII 资源对比（除 [20] 为 XC7K410 外均 XC7K325；本文 IT/BE 除 LUT 外一致）[pdf:p10]**

|法|拓扑(法)|Δt/fs|LUTs|DSP48|BRAM|FFs|
|---|---|---|---|---|---|---|
|[15]|LLC(BE)|25ns/500k|1095|88|22|1697|
|[17]|LLC(BE)|25ns/250k|3791|116|0|329|
|[18]|LLC(BE)|20ns/250k|2593|68|0|984|
|[19]|LLC(BE)|30ns/250k|8903|139|20|1782|
|[20]|LLC(BE)|50ns/92k|27298|1237|8|27298|
|本文|LLC(IT/BE)|10ns/200k|1782/1784|32|1|2064|
|本文|CLLLC(IT/BE)|10ns/200k|2763/2776|60|1|2142|
|本文|DAB(IT/BE)|10ns/100k|1526/1526|8|1|1992|

- **时序与 Table IX**：10 ns WNS：LLC 0.49 ns、CLLLC 0.207 ns、DAB 2.848 ns [pdf:p9]；较 [18]（20 ns, 68 DSP48），LLC 步长降 50%、DSP48 降 52.9% [pdf:p10]。Table IX：[15][20] 限全桥，[17]–[19] 与本文适半桥；仅 [15] 不支持死区；本文同具低复杂度/低存储/高精度/低延迟/死区支持 [pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

|页|原文定位|回查要点|
|---|---|---|
|p1|题名/摘要/Sec. I|元数据、NSFC 51977092、Ron/Roff 耦合背景 [pdf:p1]。|
|p2|Sec. I–II/Eq. (1)–(2)|DMM/PCM 综述、4 项贡献与连续状态方程 [pdf:p2]。|
|p3|Fig. 1–2/Table I/Eq. (3)–(7)|LLC 参数、BE/T 衰减图与简化 T 矩阵 [pdf:p3]。|
|p4|Fig. 3–5/Sec. III-A/Eq. (8)|Eq. (6)+PCM 振荡及 vo/Roff≈0.008 机理 [pdf:p4]。|
|p5|Fig. 6/Eq. (9)–(19)/Sec. III-B|IT 分段矩阵、半桥 4 态、预测与跃迁校正 [pdf:p5]。|
|p6|Fig. 7–8/Eq. (20)/Table II–III|无乘法判据、PCM 路径、位宽与 LLC RMSE [pdf:p6]。|
|p7|Sec. IV-A/Fig. 9–11/Eq. (21)|LLC 离线图、RMSE、实物照与实测 iLr [pdf:p7]。|
|p8|Sec. IV-B/Fig. 12–14/Table IV–VI|CLLLC/DAB 参数、CLLLC 误差与短路 HIL [pdf:p8]。|
|p9|Sec. IV-C–D/Fig. 15–17/Table VII|DAB 波形、三模型 WNS 与预乘说明 [pdf:p9]。|
|p10|Table VIII–IX/Sec. IV-D–V|全量资源表、定性对比与 50%/52.9% 降幅 [pdf:p10]。|
|p11|Sec. V/Refs [1]–[26]|26 篇文献（含 [17]–[19] 与 [25]–[26]）[pdf:p11]。|
