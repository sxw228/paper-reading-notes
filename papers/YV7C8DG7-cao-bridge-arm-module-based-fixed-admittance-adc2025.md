# A Bridge-Arm-Module-Based Fixed-Admittance ADC Model for Converters in EMT Simulation

**作者**：Yang Cao, Xiaodong Yuan, Huachun Han, Mingwang Xu, Fei Zhang, Wei Gu
**出处**：IEEE Transactions on Power Delivery, Vol. 40, No. 6, pp. 3307–3322
**年份**：2025
**DOI**：10.1109/TPWRD.2025.3608898
**Zotero key**：YV7C8DG7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

1. **核心问题**：EMT 实时仿真难兼顾变流器精度与效率 [pdf:p1 Sec. I]。RON/ROFF 在 m 载波周期、N 桥臂模块（BAM）下至少需 2mN 次 K 维导纳矩阵求逆（O(2mN·K³)）；L/C-ADC 仅 1 次求逆（O(K³)），但收敛慢与切换不连续引发虚假尖峰与虚拟功率损耗 [pdf:p1–p3 Fig. 1–3]。G-ADC [28]、CI-ADC [29] 依赖恒电容电压或互补态假设，在闭锁、待机、信号丢失等非互补态误差大 [pdf:p2–p3 Sec. I, III]、[pdf:p7 Sec. III-D]。
2. **核心机制**：
   - **BAM 参数化模型与最优参数**：以半桥 BAM（S1/S2、Cdc、Lac）为单元，L/C 梯形法离散，开关用含 (αi,βi) 与恒导纳 Geq,i 的 Norton 等效 [pdf:p3–p4 Fig. 4, Eq. (3)]。由 Z 变换终值定理得理想稳态条件（ON：β=1, α≠−1；OFF：α=−1, β≠1）[pdf:p3–p4 Eq. (4)–(7)]；令互补态状态矩阵谱半径 ρ(A1)=0（A1²=O，对比 L/C-ADC BE √k1、TR 1），选稳态误差更小的一组解，并均衡 kL/kC 得独立于外电路的最优开关电导 [pdf:p4–p6 Fig. 5, Eq. (8)–(31)]。
   - **非互补态、改进判定与 CRI**：双关断态结合 L/C-ADC（α=−1, β=0），Boost/VSC 用接口电感电流、端口电压、历史态与门极构建逻辑判定抑制尖峰误判 [pdf:p6 Eq. (32)–(34)]；状态切换时交叉重初始化（CRI）据 KVL/KCL 与稳态项 utemp 重置开关和电感历史值并重算 Iinj，将切换误差压至稳态阶且不增求逆 [pdf:p6–p8 Fig. 6–7, Eq. (35)–(40)]。
3. **验证边界、未报告项与客观微差**：
   - **边界与局限**：离线验 Boost、三相整流、两级光伏，实物与 HIL 验 CVCF 三相逆变器；Fig. 4 中 Buck/Boost-Buck/Cuk 与 MMC 子模块仅示意未测 [pdf:p4 Fig. 4]、[pdf:p7–p14 Sec. IV–V]。作者明示无法独立仿真非互补态须结合 L/C-ADC，通用状态预测仍待研究 [pdf:p3 Sec. III-A]、[pdf:p6 Sec. III-C]、[pdf:p13 Sec. VI]。
   - **未报告项**：Kintex-7 410T FPGA 资源（LUT/FF/DSP/BRAM）、时钟频率、单步周期/最小步长、HIL 定量误差表及实物器件型号均未报告 [pdf:p12–p14 Sec. V, Appendix B]。
   - **源 PDF 微差**：[pdf:p3 Eq. (3)] 定义 α 为电压系数、β 为电流系数，而 [pdf:p4 Eq. (9)] 下文与 [pdf:p5 Fig. 5] 反向称 β1 为电压系数、α2 为电流系数；[pdf:p5 Eq. (14)] 印为 i1^n/Geq,1（对照 Eq. (12),(15) 为历史量 i1^(n−1)/Geq,1），[pdf:p7 Eq. (39)] 印为 Geq, 缺下标；[pdf:p10 Sec. IV-C] 误指 Case C 参数在 Appendix B，实在 [pdf:p14 Appendix A-3]；[pdf:p13 Fig. 20(a)] 实验时基 4 ms/div，仿真 (c)(e) 为 5 ms/div。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：开关离散 ij^n=Geq,j·uj^n+αj·Geq,j·uj^(n−1)+βj·ij^(n−1)，Geq,L=h/(2Lac)，Geq,C=2Cdc/h [pdf:p3 Eq. (3)]。S1 ON/S2 OFF 最优参数：α1=(k2+√k2−kL)/k1, β1=1, α2=−1, β2=√k2/(1+√k2)（另一互补态互换下标；双关断 α=−1, β=0），ki=Geq,i/(Geq,1+Geq,2+Geq,L) [pdf:p4–p6 Eq. (13),(25)–(26),(32)]。简化电导 Geq,1=Geq,2=((√2−1)/√2)·√(Cdc/Lac)，误差 εx1^n=O(h/√(Lac·Cdc)) [pdf:p6 Eq. (28)–(31)]。CRI 据 S1^n/S2^n、u1/u2/uL 与 utemp 重算历史电压并置 i1_CRI=S1^n·iL^(n−1)、i2_CRI=−S2^n·iL^(n−1) [pdf:p7 Eq. (37)–(40)]。

**配置要点**：离线于 C++ 平台 ADS-RTSim（i7-12700H 14 核 2.30 GHz），精度基准为 PSCAD RON/ROFF，耗时均在 ADS-RTSim 跑 100 次 1 s 取均值，Sec. IV 统一 Geq,sw=√(C/(2L)) [pdf:p7–p8 Eq. (41)]、[pdf:p11–p12 Sec. IV-D]。三算例：A Boost（40 V, 2 μs, 10 kHz，闭锁/跌零，另扫 0.5–50 μs 与 1/100×–100× Geq,sw）；B 三相整流（381 V, 10 μs, 5 kHz，闭锁/接地/S1 丢信号）；C 两级光伏（400 V, 2 μs, 5 kHz，启动/接地/辐照跌落）[pdf:p8–p10]、[pdf:p14 Appendix A]。实物与 HIL 测 CVCF 三相逆变器（100 V, Cdc=1.36 mF, Ls=5 mH, 5 kHz, 死区 1 μs）：OP4610XG（Ryzen 3.8 GHz + Kintex-7 410T FPGA 承担全电气计算）+ imperix B-Box RCP 3.0，步长 1 μs；BAM-ADC 取 0.153 S，L/C-ADC 测 [32] 推荐 0.025 S 与同值 0.153 S [pdf:p12–p13 Eq. (42)]、[pdf:p14 Appendix B]。两模型无超时完成 HIL，稳态相电压 ~39 V 与实物一致；40→30 V 阶跃下同电导 L/C-ADC 的 Ploss1 标尺达 8 kW/div（BAM-ADC 为 400 W/div）[pdf:p13–p14 Fig. 20–22]。

**离线量化结果**（误差/误判相对 RON/ROFF，非状态量仅比尖峰；RON/ROFF 耗时 2/10 μs 为 470.3/1156.4/1712.6 与 97.6/998.3/1136.3 ms [pdf:p11 Table I]、[pdf:p12 Table II–III]）：

| 指标 | BAM-ADC | L/C-ADC | CI-ADC | G-ADC |
|---|---:|---:|---:|---:|
| A(%) iL/iload/uV/Ploss | 1.865/1.128/1.391/3.208 | 33.441/26.626/100.118/416.001 | 84.208/58.634/1.457/3.226 | 84.345/58.661/30.006/65.68 |
| B(%) Pload/ia/uax/Ploss | 0.801/1.210/0.755/2.813 | 40.718/53.782/54.810/111.664 | 42.922/128.942/0.816/4.759 | 43.586/129.046/26.276/152.941 |
| C(%) Pgrid/upv/ia | 1.265/1.684/2.214 | 65.593/11.319/115.652 | 313.546/27.821/346.002 | 314.256/27.776/346.155 |
| C(%) uS1/iS1/Ploss | 0.030/0.094/0.233 | 73.815/543.064/1388.490 | 0.027/0.297/0.525 | 43.115/298.629/827.422 |
| 误判(%) A/B/C | 0.048/0.330/0.269 | 4.124/2.725/13.277 | 21.230/10.735/5.761 | 21.232/10.755/5.783 |
| 耗时(ms,2μs) A/B/C | 55.2/233.9/482.2 | 54.1/229.3/453.1 | 56.8/244.1/491.5 | 58.6/247.9/500.2 |
| 耗时(ms,10μs) A/B/C | 12.9/52.9/102.6 | 12.8/50.3/99.9 | 13/55.2/111.3 | 13.3/56.3/112.8 |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 回查要点 |
|---|---|---|
| [pdf:p1] | 首页、Sec. I | 卷期 3307–3322、基金、降阶与 ADC 背景 |
| [pdf:p2] | Sec. I–II、Fig. 1–2 | 求逆耗时对比、L/C-ADC 等效图 |
| [pdf:p3] | Sec. II–III-B、Fig. 3、Eq. (1)–(5) | 尖峰/虚拟损耗示意、BAM 离散式 |
| [pdf:p4] | Sec. III-B–C、Fig. 4、Eq. (6)–(13) | BAM 电路与多拓扑、状态方程 |
| [pdf:p5] | Sec. III-C、Fig. 5、Eq. (14)–(25) | 谱半径等高线、两组 ρ(A1)=0 解 |
| [pdf:p6] | Sec. III-C–D、Eq. (26)–(35) | 最优电导与误差界、Boost/VSC 判定 |
| [pdf:p7] | Sec. III-D–IV、Fig. 6、Eq. (36)–(40) | 切换误差示意、CRI 与校正误差 |
| [pdf:p8] | Sec. IV–IV-A、Fig. 7–8、Eq. (41) | CRI 流程图、统一电导、Boost 拓扑 |
| [pdf:p9] | Sec. IV-A–B、Fig. 9–11 | Case A 波形与电导灵敏度扫描 |
| [pdf:p10] | Sec. IV-B–D、Fig. 12–14 | 步长扫描、三相整流拓扑与波形 |
| [pdf:p11] | Sec. IV-D、Fig. 15–17、Table I | Case B/C 波形、精度表 Table I |
| [pdf:p12] | Sec. IV-D–V、Fig. 18–19、Table II–III | Case C 开关、误判/耗时表、实验台 |
| [pdf:p13] | Sec. V–VI、Fig. 20–21、Eq. (42) | 实验电导、实物与 HIL 示波图、局限 |
| [pdf:p14] | Fig. 22、Appendix A–B | HIL 虚拟损耗实拍、全量参数表 |
| [pdf:p15] | Refs [1]–[32]、作者（1–3） | 文献 [14][15][28][29][32] 与履历 |
| [pdf:p16] | 作者简介（4–6） | 后三位作者履历与尾页 |
