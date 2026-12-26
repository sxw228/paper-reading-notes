# Physics Informed Neural Network—Estimated Circuit Parameter Adaptive Modulation of DAB

**作者**：Saikat Dey, Ayan Mallik
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 10, pp. 14821–14841
**年份**：2025
**DOI**：10.1109/tpel.2025.3574873
**Zotero key**：AF87BKAC
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：21 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
现有 DAB 三重移相（TPS）优化调制（闭式解、LUT、ANN）大多假设电感与电阻恒定 [pdf:p1–p2]。温升、气隙与老化会导致集总电感 Lt 与电阻 Rt 漂移，使非自适应 TPS 丧失 ZVS 并增大电流应力 [pdf:p2]；高频电流采样昂贵易受噪，无损解析反算 L 误差 5%–20%，纯数据 ANN 样本大且少与调制闭环 [pdf:p2] [pdf:p4]。

### 方法机制
采用“离线解析综合 + 在线并行 NN-in-loop 自适应”定频 TPS 总损耗优化 [pdf:p3]：
1. **非理想频域模型（NIFDM）**：对变压器建含寄生电容 (Cip,Cis,Cps)、漏感、励磁电感与交流电阻的 T 网络，串联计入 Rds,on、ESR 与绕组/走线电阻，经星-三角/三角-星变换求奇次谐波电流与有功 [pdf:p4–p5]；叠加死区 Td 内 Coss 谐振换流电压谐波，统算导通、v–i 交叠、不完全 ZVS 残压 Coss 及磁芯损耗 [pdf:p5–p8]。
2. **参数敏感多项式综合**：MATLAB 多初值 fmincon 最小化总损耗 PDAB,loss（满足输出功率约束），生成 852,390 组最优解；以原边归算集总 Lt=Lp+(np/ns)²L's、Rt=Rl,p+(np/ns)²Rl,s 用 Penrose 伪逆拟合前馈占空比 (δp*,δs*) 的 4 阶 4D 多项式，外移相 φ 由电压闭环 PI 生成 [pdf:p9–p10]。
3. **轻数据 PINN 与并行在环**：2 隐层（64 节点、ReLU）MLP 联合 NIFDM 物理功率模型，以“参数 MSE + λ·物理功率 MSE”（λ=0.8）在 5,000 组混合样本（1,000 硬件+4,000 仿真）训练 [pdf:p11–p13]；在线时 DSP 独立执行 PI 与多项式，每 30 s 经 10 kHz 滤波、16 位定点编码与 FT232H SPI 桥同 PC 端 Keras 模型交互更新 (Lt,Rt) [pdf:p14–p15]。

### 精确边界条件
- **已验证范围**：2 kW/100 kHz 定频 GaN 平面磁件 DAB；固定 Vin=160 V、V'out∈[80,150] V（标称 115 V）、双向 [−2,2] kW；实机短接 Lp,2=3.2 μH 模拟 Lp 降 60%（Lt 降 30% 至 0.7Lt,nom），单/双管并联及串阻变 Rt；测试集 Lt∈[2.5,22.5] μH [pdf:p13–p18]。
- **显式前置条件**：定频且 Lm ≫ Lp,Ls（约 100 倍），仅辨识集总 (Lt,Rt)，不分离原/副边电感或单项电阻 [pdf:p9] [pdf:p11]；参数慢时变（30 s 轮询） [pdf:p15]；定频与非线性 Coss 下升降压轻中载过渡带存在不完全 ZVS 区 [pdf:p8] [pdf:p11] [pdf:p16]；DSP 总环路 18 μs 超过 10 μs 开关周期，采用降采样控制 [pdf:p14]。
- **未涵盖或未报告**：PINN 未嵌入 MCU/FPGA 独立运行（依赖 PC 与 USB-SPI）；未做 Lm/母线电容估计、变 Vin 验证、在线增量学习及 30 s 窗口内 Lt 突变暂态波形；未报告 NIFDM 最高谐波阶数 m、死区 Td 具体值及温升实测 [pdf:p5–p6] [pdf:p14–p15] [pdf:p20]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **NIFDM 与死区修正**（式(1)–(20) [pdf:p4–p6]）：Vp,k=(4Vin/kπ)cos(kδp)∠0°、Vs,k=(4Vo/kπ)cos(kδs)∠−kφ；寄生网络星-三角/三角-星得 (Z''1,Z''2,Z''3) 求电流与 Pp,ac,Ps,ac；死区换流 x''+x/(CossLeq)=Veq/(CossLeq)（Leq=Lp+Lm∥Ls，Veq=Vin−[Lm/(Lm+Ls)]VTH），以死区电压谐波修正桥臂电压。
- **损耗与 PINN 损失**（式(21)–(36) [pdf:p7–p13]）：Pcond=|Pp,ac|−|Ps,ac|；PSW=Psw,v-i+PSW,Coss，单臂残压 ΔV 耗散 Ediss=Eoss(ΔV)+ΔQS1BVin−[Eoss(Vin)−Eoss(Vin−ΔV)]；磁芯损耗 Pcore=0.00353·fsw^1.42·Bm^2.88·Tc·Vcore (mW)（R 材）；PDAB,loss=Pcond+PSW+Pcore，Ps,out=|Ps,ac|−Pmag−PSW|s，Pp,in=Pp,ac+PSW|p；Lcustom=[MSE(Lt)+MSE(Rt)]+λ[MSE(Pp,in)+MSE(Ps,out)]（λ=0.8） [pdf:p13]。

### 实验配置（Table III–V [pdf:p11–p16]）
- **2 kW 样机（Table V [pdf:p16]）**：V1=160 Vdc，V'out=80–150 Vdc，fsw=100 kHz，5.12×7.28×1.1 in [pdf:p15]；原边 GS66516T（650 V/60 A/25 mΩ，2 并，Si8271）、副边 EPC2215（200 V/42 A/8 mΩ，2 并，NCP51820AMNTWG）；C1/C2=40/35 μF，Cb1/Cb2=10/12 μF（250 V）；变压器 n1:n2=7:5，Lm=770 μH，漏感 0.24/0.123 μH（2×FR4808EC R 材）；电感 Lp=2.15+3.2=5.35 μH（2×0R43618EC，AWG14 Litz）、L's=2.65 μH（1×0R43618EC，AWG10 Litz），Lt,nom=11.024 μH。
- **控算台架**：TMS320F28379D（100 MHz）+ FT232H SPI（10 kHz，95 ms/15 B，30 s 轮询）+ i7-12900KF/32 GB（Keras TF 2.6）；MLP 7-64-64-2（总参 15,240：可训 4,994/不可训 256/优化器 9,990，Adam lr=0.001，L2=0.01，Dropout=0.1，Batch=64，230 epochs）；配 Preen 电源、Chroma 负载、Hioki PW3337 功率计 [pdf:p11–p15]。

### 核心量化表

| 维度 | 工况 / 对象 | 核心量化结果 | 出处 |
|---|---|---|---|
| NIFDM 精度 | 200 W 单点；全工况均值 | 单点 0.43%（较 ILM 降 16.2%）；摘要 <5% / 正文 5.8% 与 4.6% | [pdf:p1] [pdf:p6] [pdf:p11] |
| 多项式权衡 | 4 阶 vs 3/2 阶；方差；耗时 | 折损 0.04%（3 阶 0.16%/2 阶 0.39%）；方差 3.1%/2.7%；4 阶 7.7 μs，总环 18 μs | [pdf:p10] [pdf:p14] |
| PINN vs ANN | 5,000 样本测试；纯 ANN | PINN MAE：Lt 2.7%/Rt 3.1%（训/验 MSE 1.23%/1.44%）；纯 ANN 5.9%/11%，需 ≥20k 样本 | [pdf:p13–p14] |
| 在环辨识 | 变载变参实测（Fig. 24） | PINN 均/最大误：Lt 0.87%/4.3%、Rt 1.4%/9.2%；解析法 [11] Lt 均误 10% | [pdf:p18–p19] |
| 理论增益 | NIFDM 100 V 变 Lt / Rt | 变 Lt 最大 Δη=4.2%（Rt=40 mΩ）；变 Rt 最大 Δη=0.6%（Lt=5 μH） | [pdf:p10–p11] |
| 全工况实测 | Lt=0.7Lt,nom（Fig. 20） | 均升 1.4%、最高 3.2%；峰值 98.3%（摘要）/ 标称 115 V 峰值 98.2%（正文） | [pdf:p1] [pdf:p16–p17] |
| 双向与定点 | −2 至 +2 kW；1.4/0.7 kW | 双向峰升 4%（120/100/140 V：4%/3%/2.3%）、均升 1.8%；100 V 97.55%→98.07%；140 V 96.1%→96.87% | [pdf:p16–p18] |

**原稿口径微差与排印注记**：① V'out 网格正文写 80–150 V，Fig. 9 与 11×41×9×5×7×6=852,390 对应 90–140 V [pdf:p9–p10]；② NN 输入 Fig. 13 为 7 特征 (Pin,Pout,Ploss,Vout,δp,δs,φ)（合 Table III），p12 列 8 项，p14 为 7 个 SPI 原始量 [pdf:p12] [pdf:p14]；③ 训练时间 Table IV 标 13 s、正文近 30 s [pdf:p13]；④ 定点更新正文称 RMS 降 8.5%/5%，Fig. 21/22 图内实标 ip,RMS/i's,RMS 为 11.13/15.29→10.83/14.85 A 与 6.65/9.48→6.39/9.05 A [pdf:p17–p18]；⑤ 排印：式(9)缺根号 [pdf:p5]，式(16) ω0 作 1/√(LeqVeq)、式(17)缺因子 2、式(18)作 max、式(20)下标作 p [pdf:p6]，式(29)乘子作 ΔVi 且多处式号引用偏移 [pdf:p8–p9] [pdf:p13]，p15 误印 "three-winding TAB"，p19 Table VI 标题误印同 Table V [pdf:p15] [pdf:p19]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产 / 章节 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | 题名/摘要/Sec. I | TPEL Vol.40 No.10 题录、摘要指标与 TPS 三类实现 |
| [pdf:p2] | Sec. I 续 | 参数漂移机理、三类辨识综述与四项研究缺口 |
| [pdf:p3] | Fig. 1 / Sec. II-A | 离线综合与在线在环总框图、四大贡献与章节映射 |
| [pdf:p4] | Fig. 2–3 / Table I | DAB 拓扑时序、ILM 电路、5 模式功率流图片表 |
| [pdf:p5] | Fig. 4 / 式(3)–(11) | 寄生网络四步变换图、谐波电流与有功式（含式(9)） |
| [pdf:p6] | Fig. 5–6 / 式(12)–(20) | 死区换流电路与叠加波形、谐振方程与修正谐波 |
| [pdf:p7] | Fig. 7–8 / Table II | 200 W 波形验证、开关时刻图片表、ZVS 残压模型 |
| [pdf:p8] | 式(27)–(34) / Sec. III | Coss 与 R 材磁芯损耗、总损耗与端口功率方程 |
| [pdf:p9] | Fig. 9 / Sec. III | 多初值优化与多项式流程图（核对 90–140 V 网格） |
| [pdf:p10] | Fig. 10–11 / Sec. III | δp/δs 3D 拟合曲面、Δη 3D 图、DSP 7.7 μs 权衡 |
| [pdf:p11] | Fig. 12 / Sec. IV-A | 标称 Lt 软开关/不完全 ZVS 云图、5,000 混合数据集 |
| [pdf:p12] | Fig. 13–14 / Table III | PINN 框图、相关性热图、MLP 参数图片表 |
| [pdf:p13] | Table IV / Fig. 15 / 式(36) | NN 超参数图片表（13 s vs 30 s）、收敛曲线、λ=0.8 |
| [pdf:p14] | Fig. 16–17 / Sec. V | 测试集散点、PINN vs 纯 ANN、PC-DSP 在环框图 |
| [pdf:p15] | Fig. 18–19 / Sec. V–VI | SPI 95 ms 抓包（3EAD=160.45 V）、2 kW 样机实物照 |
| [pdf:p16] | Table V / Sec. VI | 2 kW 样机完整 BOM 图片表、Lp 旁路降感机制 |
| [pdf:p17] | Fig. 20–22 | 三场景效率云图、降压 1.4 kW/升压 0.7 kW 实拍波形 |
| [pdf:p18] | Fig. 23 / Sec. VI | 双向 −2 至 +2 kW 效率曲线、在环与解析误差对比 |
| [pdf:p19] | Fig. 24 / Table VI | 在环追踪 10 子图、13 篇文献对比图片表（表题重复） |
| [pdf:p20] | Sec. VII / Ref.[1]–[35] | 结论总结、致谢、参考文献 [1]–[35] |
| [pdf:p21] | Ref.[36]–[41] / 作者简介 | 参考文献 [36]–[41]、作者简介（终页码 14841） |
