# A High-Stability Real-Time Simulation Model for DC–AC Power Electronic Converters and Digital Twin Applications

**作者**：Mingwang Xu, Wei Gu, Keyan Liu, Fei Zhang, and Wei Liu
**出处**：IEEE Transactions on Industrial Electronics, Vol. 73, No. 5, pp. 6534–6546, May 2026
**年份**：2026
**DOI**：10.1109/tie.2025.3634404
**Zotero key**：HMZB9NFG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大系统变流器实时仿真（RTS）受限于高维时变导纳阵；时延解耦法（[5]、[9]）稳定性弱，无时延隐式法（SSN、UCM）并行度低，预测-校正解耦法（[16]、[17]）牺牲稳定域 [pdf:p1–p2 Sec. I]。现有 RTS 缺物理闭环，数字孪生（DT）偏重 PSO/GA/Kalman 迭代辨识且缺可扩展等效电路 [pdf:p2 Sec. I-C]、[pdf:p6 Table I]。
- **高稳定无时延解耦模型**：用二值电阻建三相两电平 VSC 4 维状态方程 [pdf:p2–p3 Fig. 1, Eq. (1)–(2)]；半步长显式常输入预测中点状态，状态积分用中点法、输入用梯形法，消去中点状态得无迭代递推 [pdf:p3 Eq. (3)–(8)]。开关量 k_j 仅居 A 非对角位、B 为分块对角常阵，使 Y=(Δt/2)B 恒定且交直流解耦，形成交流 Δ 接恒阻 R_eq_L 并历史电流源、直流恒阻 R_eq_C 串历史电压源的伴随电路 [pdf:p3 Fig. 2, Eq. (10)–(15)]。
- **非迭代辨识与 DT-MPC**：梯形离散直接估算电感、直流电容及含已知负载 (L_load, R_load) 的交流电容 [pdf:p4 Sec. II-B, Eq. (17)–(25)]。针对工业 PI 保密，先无传感器估算负载电流，再用 MPC 最小化 αβ 电压误差选开关态 [pdf:p5 Sec. II-C, Fig. 5, Eq. (26)–(27)]。OP4610 采样机数据更新 DT 并判别故障或模型失配；物理与 DT 脉冲共用数字 I/O，物理控制器失效时 DT 接管 PWM [pdf:p5–p6 Fig. 6–7]、[pdf:p12 Sec. V-D]。
- **边界与未报告项**：仅验证三相两电平 VSC；交流电容估算依赖已知恒定负载 [pdf:p4 Eq. (23)]；多变流器精度对比为开环 [pdf:p6 Sec. IV-A]。原文未报告：exp(Δt·A/2) 逼近或预存规模（仅称预存更多常阵与中间变量）[pdf:p8 Sec. IV-B]；KU060 时钟、数据格式、流水级数、HDL 工具链及 R_on/R_off 值；离线软件名；Case 1 直流电容曲线；物理控制器原架构与切换仲裁电路；原文将 [22] 统称 SSN，未单列与 eHS [14] 差异 [pdf:p1 Sec. I-B]、[pdf:p6 Sec. IV-A]、[pdf:p13 Ref. 22]。

## 2. 关键公式、实验配置与核心量化表

- **核心方程与稳定域**：ẋ=[u̇_C, i̇_sa, i̇_sb, i̇_sc]^T；x(t+Δt)=Yu(t+Δt)+Rx(t)+Tu(t)，R=E+Δt·A·exp(Δt·A/2)，T=(Δt/2+Δt(exp(Δt·A/2)−E))B，Y=(Δt/2)B；R_eq_L=(6L−4LΔtR_on)/Δt，R_eq_C=Δt/(2C_dc)（原文 Eq. (10) 中 A 阻性项印刷为 4R_on/3, 2R_on/3）[pdf:p3 Eq. (7)–(15)]。稳定性条件 |1+λΔt·exp(λΔt/2)|<1，稳定域面积较 [5]/[16]/[29] 扩超 20 倍 [pdf:p3–p4 Eq. (16), Fig. 3–4]。辨识式见 Eq. (18)–(25) [pdf:p4 Sec. II-B]；i_L(t)=(2C/Δt)(u_C(t)−u_C(t−Δt))+i_s(t)+i_s(t−Δt)−i_L(t−Δt)，g=(u*_Cα−u_Cα)²+(u*_Cβ−u_Cβ)² [pdf:p5 Eq. (26)–(27)]。
- **测试条件**：① 离线（Sec. IV-A）：PCC 并联 1–100 台，10 kV/0.5 Ω/7 mH/5000 µF，负载 30 Ω（0.3 s 切 20 Ω，0.6 s；测速 1 s），2 kHz，10 µs，开环，i5-12600K/16 GB [pdf:p6–p7 Sec. IV-A]。② RTS（Sec. IV-B）：精度 400 kV/5 mH/4 mF/50 Ω/1 µs；耗时与资源基于 Fig. 8（10 µs，Xilinx KU060）[pdf:p7–p8 Sec. IV-B]。③ DT 实机（Sec. V）：OP4610（Kintex-7 + 6 核 3.8 GHz Ryzen，≤4 槽，64 模拟/128 数字通道）；样机 50 V/1360 µF/5 kHz/5 mH/10 µF，负载 20+jω100 Ω（原表印刷），10 µs [pdf:p8–p9 Table VII]。

**表 1：离线 MRE/THD（Table II–III）与 1 µs RTS MRE（Table IV）** [pdf:p7–p8 Table II–IV]

| 模型 | 离线 MRE（启/稳1/稳2/暂） | THD | RTS（U_dc/I_a） |
| --- | --- | --- | --- |
| Detailed | — | 2.35% | — |
| [5] | 2.39/2.42/2.30/2.39% | 0.12% | 未报告 |
| [9] | 0.91/1.67/1.69/1.68% | 0.09% | 未报告 |
| [16] | 0.85/1.51/1.49/1.62% | 2.31% | 0.88%/0.18% |
| [22] | 1.13/0.35/0.35/0.83% | 0.091% | 0.22%/0.07% |
| **本文** | **0.81/1.43/1.41/1.55%** | **2.32%** | **0.60%/0.11%** |

**表 2：10 µs 单步耗时与 KU060 资源（Table V–VI）** [pdf:p8 Table V–VI]

| 指标 | 本文 | [16] | [22] | Detailed |
| --- | --- | --- | --- | --- |
| PC（1/100 台） | 18.2/1953.2 µs | 18.1/1821.9 µs | 18.5/2298.8 µs | 14.9/4398.9 µs |
| KU060（1 台） | **0.28 µs** | 0.22 µs | 0.65 µs | — |
| LUT/DSP/RAM/FF | **16.3/8.0/10.5/5.2%** | 14.6/7.1/9.9/4.2% | 20.0/13.7/11.4/10.5% | — |

**表 3：OP4610 实机 7 工况（Table VIII 及正文）** [pdf:p9–p12 Sec. V]

| 工况 | 关键观测值 | MRE（Table VIII） |
| --- | --- | --- |
| C1 | A 相 L_f(5 mH)/C_f(10 µF) 在线监测；时延 ~800 µs | L 4.1%，C 2.2% |
| C2 | A 相上桥臂导通电流：DT 0.8 A，RTS 0.604 A | 0.8 vs 0.604 A |
| C3 | U_dc 100→50 V 阶跃，A 相出口电流 | 5.2%（样机 vs DT） |
| C4 | 电压参考 13→5→10 V：DT 14.2/6.3/11.1 V，RTS 13.1/5.2/10.3 V | 3.8%（样机 vs DT） |
| C5 | A 相负载短路：0.002 s 内 <10%，B 相峰峰值 ~34 V(1.7×) | A 3.9%/B 3.4%（DT vs RTS） |
| C6 | A 相电容短路：B 相压 DT 37 V(>80%,前 20.3 V)/RTS 1.9×(37.8/19.7 V)；出口流 DT 2.3×(1.91/0.82 A)/RTS 2.5×(1.81/0.73 A)；桥臂流 DT 2.4×(2.02/0.83 A)/RTS 2.5×(1.82/0.72 A) | 压 A 4.0%/B 3.4%，出口 3.4%，桥臂 6.8% |
| C7 | 物理控制器停发脉冲，DT 接管 PWM，恢复 ~0.005 s | 未单列 |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节、资产与内容 | 回查场景 |
| --- | --- | --- |
| [pdf:p1] | 题录、Abstract、Sec. I-A–B：元数据与两类 RTS 综述 | 核对署名日期 |
| [pdf:p2] | Sec. I-B–C、II-A、Fig. 1：DT 综述与三相 VSC 主电路 | 核对变量极性 |
| [pdf:p3] | Sec. II-A、Fig. 2、Eq. (2)–(16)：离散推导与伴随电路 | 核对 Eq. (10)/(15) |
| [pdf:p4] | Sec. II-A–B、Fig. 3–4、Eq. (17)–(25)：稳定域与辨识 | 比对稳定域图 |
| [pdf:p5] | Sec. II-C、III-A、Fig. 5–7：DT-MPC 与 OP4610 架构 | 核对 I/O 流向 |
| [pdf:p6] | Sec. III-B、IV-A、Table I、Fig. 8：平台表与 PCC 拓扑 | 核对解耦边界 |
| [pdf:p7] | Sec. IV-A–B、Fig. 9–11、Table II–III：6 模型对比 | 查暂态与耗时 |
| [pdf:p8] | Sec. IV-B、V、Fig. 12、Table IV–VI：1 µs 波形与 KU060 | 核对资源耗时 |
| [pdf:p9] | Sec. V-A、Fig. 13–15、Table VII：台架、参数与 C1–C2 | 查连线与标度 |
| [pdf:p10] | Sec. V-B、Fig. 16–20：C2 RTS 与 C3–C4 阶跃对比 | 对比三类波形 |
| [pdf:p11] | Sec. V-C、Fig. 21–25：C5–C6 短路故障 DT/RTS 波形 | 核对过压过流 |
| [pdf:p12] | Sec. V-C–D、VI、Table VIII、Fig. 26：MRE 表与 C7 接管 | 查脉冲切换图 |
| [pdf:p13] | Ref. 8–31：参考文献 8–31 | 核对 [16]/[22]/[29] |
