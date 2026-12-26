# Towards hydrogen-powered electric aircraft: Physics-informed machine learning based multi-domain modeling and real-time digital twin emulation on FPGA

**作者**：Songyang Zhang, Venkata Dinavahi, Tian Liang
**出处**：Energy, Vol. 322, Article 135451
**年份**：2025
**DOI**：10.1016/j.energy.2025.135451
**Zotero key**：Z67CZFGI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与架构**：针对电气、机械、气动、液压与电化学耦合的氢动力电动飞机（HPA），传统迭代电磁暂态（EMT）实时仿真受限于非线性与延迟，论文提出物理信息机器学习（PIML）建模及 FPGA 实时数字孪生 [pdf:p1–p2 Sec. 1]。因缺实机参数，作者按波音 787（540 V 直流替代 270 V）组装五大子系统：PMSM、电动环控（EECS）、电液作动器（EHSAS）、机电作动器（EMAS）与燃料电池（PEMFCS）[pdf:p2–p3 Fig. 1]。PEMFCS 与储能经 DC-DC 接 540 V 母线，二电平三相逆变器（FOC PI+SPWM）驱动 PMSM，经转轴耦合电磁转矩 Te 与负载转矩 Tl（式 (3) 记 Tm）[pdf:p2–p3 Fig. 1]。
- **混合 ML 与硬件加速**：对比纯数据 FNN、基于物理特征滤波（du/dt、d²u/dt²、极值与过零）的 PFNN 及嵌入物理方程损失的 PINN（连续 PDE 与离散多级 RKM）[pdf:p5–p7 Fig. 7–8, Table 1]。FPGA 落地为混合分配：PMSM（结合 PINN 与 EMT）、EHSAS 与 EMAS（4 阶 RKM 离散 PINN，输出 4 中间级与下一拍状态，用 ReLU）采用 PINN；EECS 与 PEMFCS 采用 FNN；SiC IGBT 器件暂态采用 PFNN（Table 2 印 FTPNN）[pdf:p8–p9 Table 2]、[pdf:p9–p11]。步长按域异构设置：EECS 1 s、EHSAS 1 ms、其余 1 μs；XCVU37P（100 MHz）通过 Ap_fixed、流水线与部分展开折中延迟与资源 [pdf:p8–p9]。
- **边界、未报告项与内部出入**：精度对比全以数值仿真（EMT/FE/RKM/传统 PEMFC）为基准，无实体飞机或物理台架对比 [pdf:p9–p11]。Fig. 10 展示实拍台架 [pdf:p9 Fig. 10]，但正文 Figs. 11–16 均为绘制曲线而非示波器截屏，DAC 通道映射、采样参数与闭环外部接口均未报告 [pdf:p9–p12]。未报告项：各子系统精确层数/神经元数（仅称 1–2 隐藏层、每层 20–50 神经元）[pdf:p8]、Ap_fixed 位宽、HLS 版本与时序功耗 [pdf:p8–p9]、多子系统同片并发实例数与总资源 [pdf:p9]、样本量/学习率/损失权重 [pdf:p8]，及 EMAS 气动矩阵 A/B、LuGre 摩擦参数、FOC PI、开关频率、IGBT 型号与 DC-DC 参数 [pdf:p2–p5]、[pdf:p12]。内部出入：正文称 XCVU37P 含 4,032K BRAM，Table 2 可用量为 4332；正文 EMAS 折中例与 Table 2 数值略异 [pdf:p8–p9]；Fig. 10 框标 DPO 7050 而机壳印 DPO 7054 [pdf:p9]；Fig. 12 压力轴印 GPa，Fig. 16 纵轴印 MPAE(%) [pdf:p10]、[pdf:p12]。

## 2. 关键公式、实验配置与核心量化表

- **核心方程**：PMSM 含短路绕组 dq 方程、Te = 3p[λpm·iq+(Ld−Lq)id·iq]/4 与转子动力学 Eqs. (1)–(4) [pdf:p2–p3]；EECS 气动热力学与客舱温升 dTcab/dt Eqs. (5)–(21) [pdf:p3]；EHSAS 液压 ODE 与 LuGre 摩擦 Lfr(z) Eqs. (22)–(27) [pdf:p3–p4]；EMAS 纵向状态空间 dX/dt=AX+Bδe Eqs. (28)–(31), (53) [pdf:p4]、[pdf:p8]；PEMFCS 电势及过电位/欧姆压降 Eqs. (32)–(36) [pdf:p4–p5]；离散 q 级 RKM-PINN 损失 Eqs. (49)–(52) 及 EMAS 4 阶 5 输出 Eqs. (54)–(59)（含 1D PDE PINN Eqs. (38)–(48) 与 FNN 损失 Eq. (37)）[pdf:p5–p6]、[pdf:p8]。
- **参数与台架**：母线 540 V DC [pdf:p2]；Appendix 核心参数：PMSM 60 kVA/0.3 kV/60 Hz/Ld=Lq=0.689 p.u.，EECS Np=300/Vcab=418 m³/Πc=3.1，EHSAS Jm=2.865e−3 kg·m²/β=1.73e3 Pa/m=16.52 kg，PEMFCS Ncell=400/Tstack=298 K [pdf:p12]。输入归一至 (−1,1)，训练集含域内随机、±1 边界/越界与实系统点，Adam+ReLU 在 Intel Silver 4216 + V100 训练 <10 h [pdf:p8]。台架含 VCU128-ES1（XCVU37P，100 MHz）、TI DAC 34H8、SMA 线、Tektronix DPO 7050（机壳 DPO 7054）及 PC [pdf:p8–p9 Fig. 10]。

**表 2-1：XCVU37P（100 MHz）模型资源与延迟（Table 2）** [pdf:p9 Table 2]

| 模型（原文行名） | 步长 | BRAM | DSP | FF | LUT | 延迟 |
|---|---|---:|---:|---:|---:|---:|
| EMT PMSM | 1 μs | 144 | 61 | 5k | 10.3k | 1.26 μs |
| RNN PMSM [20] | 1 μs | 188 | 651 | 11.3k | 49.9k | 0.82 μs |
| FNNs PMSM [21] | 1 μs | 0 | 188 | 29k | 26.5k | 0.84 μs |
| PINN PMSM | 1 μs | 188 | 64 | 3.3k | 8.4k | 0.58 μs |
| FNN EECS | 1 s | 0 | 8 | 0.1k | 0.5k | 5 μs |
| FNN PEMFCS | 1 μs | 0 | 28 | 1.9k | 5.5k | 0.42 μs |
| FTPNN SiC IGBT | 1 μs | 0 | 81 | 2.6k | 121k | 0.82 μs |
| PINN EHSAS | 1 ms | 0 | 62 | 2.2k | 5.2k | 0.69 μs |
| PINN MEAS(EMAS) | 1 μs | 0 | 87 | 5k | 12k | 0.84 μs |
| Available | — | 4332 | 9024 | 2607k | 1304k | — |

- **EMAS 折中与精度**：未优化 ~7,000 周期（70 μs）；全展开 Ap_fixed 12 周期（120 ns，1,138 DSP/23,557 FF/66,295 LUT）；流水线+部分展开 85 周期（0.85 μs，83 DSP/5,026 FF/12,438 LUT）[pdf:p9]。测试集 PINN 总体 MAPE 100 Epoch 内 <1% [pdf:p8 Fig. 9]：EECS（FNN vs FE，3 h，客舱 294.5–295.5 K）起飞动态 MAPE >2%、稳态 <0.02% [pdf:p9–p10]、[pdf:p12]；EHSAS（PINN vs FE，0–20 s，5 s 换向）转矩误差 <1%，t=7 s 过零速现尖峰、稳态 <0.01% [pdf:p9–p10]、[pdf:p12]；PEMFCS（FNN，0.01–1.2 A/cm² 及 H2 1%–99.9%）曲线贴近、浓度扫参略粗糙（未报误差）[pdf:p9–p10]；EMAS（RKM-PINN vs RKM，0–6 s，3 s 阶跃）速度/俯仰误差 <0.1%，δE 动态 MAPE <3%（t≈0 另见初始尖峰）、稳态 <0.01% [pdf:p9–p12]；SiC IGBT（PFNN，Fig. 15 标 540 V/±100 A、−500–2000 ns）捕获通断振荡（未报误差）[pdf:p9]、[pdf:p11]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产 | 内容与直看原页图场景 |
|---|---|---|
| [pdf:p1] | Title/Abstract/Sec. 1 | 题录、作者单位、Energy 卷期与 HPA 背景 |
| [pdf:p2] | Sec. 1–2.1/Eqs. (1)–(2) | 三项创新、540 V 母线与 PMSM 短路绕组方程 |
| [pdf:p3] | Fig. 1–2/Eqs. (3)–(24) | HPA 布局、母线/转轴耦合、逆变器 FOC/SPWM、EECS 图 |
| [pdf:p4] | Fig. 3–5/Eqs. (25)–(35) | EHSAS 安全回路、EMAS 丝杠/飞控轴系、PEMFC 方程 |
| [pdf:p5] | Fig. 6–7/Eqs. (36)–(37) | PEMFC 示意与 FNN/PFNN（数据滤波）/PINN 结构图 |
| [pdf:p6] | Eqs. (38)–(52) | 连续 PDE-PINN 与离散多级 RKM-PINN 损失推导 |
| [pdf:p7] | Table 1/Fig. 8 | EMT/FNN/PFNN/PINN 十项定性评级表与流程对比 |
| [pdf:p8] | Eqs. (53)–(59)/Fig. 9 | EMAS 4 阶 RKM-PINN、数据集与五子系统 MAPE 曲线 |
| [pdf:p9] | Fig. 10/Table 2 | 必看：VCU128-ES1/DAC 34H8/DPO 7050 台架与资源表 |
| [pdf:p10] | Fig. 11–13 | EECS/EHSAS/PMSM 波形与 PEMFC 扫参（查 Fig. 12 GPa） |
| [pdf:p11] | Fig. 14–15/Sec. 6 | 必看：EMAS 波形与 SiC IGBT 540 V/±100 A 振荡图、结论 |
| [pdf:p12] | Fig. 16/Appendix | 必看：误差 MPAE(%) 曲线与稳态放大窗、四大子系统参数 |
| [pdf:p13] | References [17]–[33] | 文献溯源（含 Table 2 基线 [20]–[21] 及原模型） |
