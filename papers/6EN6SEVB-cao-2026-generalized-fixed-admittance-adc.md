# A Generalized Fixed-Admittance ADC Model for Two-Level Converters in EMT Simulation

**作者**：Yang Cao, Wei Gu, Mingwang Xu, Hangyu Yang, Shuaixian Chen, Fei Zhang, Wei Liu
**出处**：IEEE Transactions on Power Electronics, Vol. 41, No. 4, pp. 6464–6479
**年份**：2026
**DOI**：10.1109/tpel.2025.3634392
**Zotero key**：6EN6SEVB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
实时 EMT 仿真中，双电阻（Ron/Roff）因高频矩阵求逆呈 O(K³) 复杂度，拓扑专用 SSM 难泛化；固定导纳 L/C-ADC 虽降至 O(K²)，却存在杂散谐波尖峰、虚拟功率损耗及尖峰诱发的状态误判，而既有参数化重初始化 ADC（G-ADC、CI-ADC、IEM）仅限互补导通，无法仿真 DCM 与桥臂闭锁等非互补状态 [pdf:p1–p3] [pdf:p5] [pdf:p8]。

### 方法机制
提出面向两电平（TL）变流器的广义半桥 ADC（GHB-ADC）模型 [pdf:p1–p2]：
1. **GHB 模块化固定导纳建模**：将配对开关组 S1、S2（含双向 V/D 器件及压降 v_fw）与支路电感 L 封装为独立无耦合的 GHB 单元，统一构建半桥、全桥、VSC、Boost/Buck/Boost-Buck、LCR、PET 与 MMC 子模块，全程保持节点导纳矩阵恒定 [pdf:p3] [pdf:p6]。
2. **多状态谱半径优化与最优导纳**：基于滤电容单步压差 Δu 恒定假设（误差 O(h²)，App. A）[pdf:p4] [pdf:p14]，按状态转移矩阵谱半径最小化确定历史电流源系数：互补导通取 ρ(A1)=0 且稳态误差更小的解析解，同时关断取 α=-1, β=0（ρ(A3)=√(k1+k2)<1）[pdf:p5–p6]；平衡稳态误差阶 O(G_L/G_sw)+O(G_sw/G_C) 得最优导纳 G_opt=√(ΣC_dc/L) [pdf:p5] [pdf:p9]。
3. **接口状态判别与初始开关误差校正（ISEC）**：依据接口储能/电源状态量（i_L, u_dc1, u_dc2, u_ac）连续性直接判别导通与闭锁态，避开开关尖峰误判 [pdf:p7]；切换瞬时 ISEC 仅在 GHB 内按 KCL/KVL 重初始化上步开关与电感历史量为目标态理想稳态值，不改外部接口量与导纳矩阵且独立于步长，首步切换误差降至 O(G_L/G_sw)+O(G_sw/G_C) [pdf:p7–p9]。

### 精确边界条件
- **已验证范围**：PSCAD 离线测试 Boost（CCM/DCM、50% 跌落，0.2 μs）、LCR+VSC（0.1 μs、100 ns 死区、S1 丢脉冲）、20 子系统光伏集群（10 μs、A 相接地与辐照跌落）及 0.01×–100× G_sw 灵敏度 [pdf:p9–p12]；三相 VSC 物理实验与 HIL 对照（2 μs，40→30 V 阶跃）[pdf:p12–p13]；自研 C++ CPU 与 XCKU060 FPGA 单 VSC 求解器（1 μs）[pdf:p13–p14]。
- **显式前置条件**：仅适用基于 GHB 的两电平拓扑且接口连储能元件或电压源 [pdf:p3] [pdf:p7]；依赖电容单步压差恒定及 G_L<<G_sw<<G_C [pdf:p4–p5] [pdf:p14]；显式排除桥臂直通故障 [pdf:p4]；简化推导默认 v_fw=0（公式保留 v_fw）[pdf:p3] [pdf:p7–p8]。
- **本文未涵盖或未报告**：多电平 ADC 建模留作后续 [pdf:p14]；未含器件级非理想开关轨迹与物理损耗 [pdf:p1–p2] [pdf:p13]；20 子系统未上 FPGA 实测 [pdf:p11] [pdf:p13]；FPGA 数制/位宽、以太网时延、Table V CPU 型号及 Table III 相对误差分母定义原文未报告 [pdf:p10] [pdf:p13–p14]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **开关 ADC 与稳态条件**（Eq. (2)–(3) [pdf:p2–p3]）：`i_sw^n = G_sw(u_sw^n-v_fw)+I_his^n`，`I_his^n = α_sw G_sw(u_sw^(n-1)-v_fw)+β_sw i_sw^(n-1)`，`G_sw=h/L_sw=C_sw/h`；稳态需 `α_on≠-1, β_on=1, α_off=-1, β_off≠1`。
- **GHB 三态参数**（Table I、Eq. (8)(14)(16)(24) [pdf:p4–p6]）：设 `G_L=h/(2L_s)`、`k_i=G_swi/(G_sw1+G_sw2+G_L)`、`k_L=1-k_1-k_2`：
  - S1=1,S2=0：`α_sw1=(k2+√k2-k_L)/k1, β_sw1=1, α_sw2=-1, β_sw2=√k2/(√k2+1)`（ρ(A1)=0）；
  - S1=0,S2=1：`α_sw1=-1, β_sw1=√k1/(√k1+1), α_sw2=(k1+√k1-k_L)/k2, β_sw2=1`；
  - S1=0,S2=0：`α_sw1=α_sw2=-1, β_sw1=β_sw2=0`（ρ(A3)=√(k1+k2)；对比 L/C-ADC：BE 为 √k2 与 √(k1+k2)，TR 均为 1 [pdf:p5–p6]）。
- **最优导纳与 ISEC**（Eq. (17)(25)(34)–(39) [pdf:p5] [pdf:p7–p9]）：`G_sw = G_opt = √(ΣC_dc/L)`；稳态与 ISEC 首步误差同阶 `O(G_L/G_sw)+O(G_sw/G_C)`；状态判别用 i_L^(n-1) 与接口压差示性函数，ISEC 仅重初始化 GHB 内部 6 个上步历史量。

### 实验与仿真配置
- **Case A（Boost，Table II）**：E/r=48 V/0.001 Ω，C=64 μF，L=16 μH，R_load=10 Ω，D/f_C=0.5/20 kHz；PSCAD 步长 0.2 μs、2.5 ms（1.5–2.0 ms 跌落 50%）[pdf:p9–p10]。
- **Case B（LCR+VSC，Table II）**：V_ac=380 V/50 Hz，C=8 mF，L_in/L_s=5/2 mH，R_load=2 Ω，M=0.8，f_M/f_C=50 Hz/100 kHz；步长 0.1 μs、死区 100 ns、0.1 s（0.048–0.068 s 丢 S1 脉冲）[pdf:p10–p11]。
- **Case C（20 光伏集群，App. B）**：1–10 号（45 kW）与 11–20 号（85 kW）PV+Boost+VSC（10 kHz）经 0.4/10 kV 变压器并 10 kV 电网；步长 10 μs、2 s（0.7–0.8 s A 相接地，1.2–1.4 s 辐照 1000→800→1000 W/m²）[pdf:p10–p11] [pdf:p15]。
- **实验/HIL/FPGA（单三相 VSC，App. C）**：E_dc/r_dc=100 V/0.001 Ω，C_dc=1.36 mF，L_s=5 mH，R_load=20 Ω，L_f/C_f=0.1 mH/0.01 mF，5 kHz；HIL 用 OP4610XG（Ryzen 3.8 GHz+Kintex-7）+ Imperix B-BOX RCP 3.0（2 μs）；效率用自研 C++ 与 XCKU060（200 MHz，1 μs，CPU 以太网发控）[pdf:p12–p15]。

### 核心量化表

**相对 Ron/Roff 最大相对误差（%，Table III [pdf:p10]）**

| 算例 | 指标（L/C → GHB） | 其余指标（L/C → GHB） |
|---|---|---|
| A | P_load 10.7→0.50；i_L 12.3→0.53；u_load 4.50→0.32 | i_D 12.0→0.48；P_loss 0.37→0.001 |
| B | i_L 42.9→0.23；u_dc 10.4→0.41；i_a 35.1→0.55 | u_D1 35.3→0.52；P_loss_S1 7.99→0.001 |
| C | P1 165.7→2.57；Q1 44.9→1.18；u_pv1 52.3→3.80 | i_a1 144.1→2.91；P13 144.9→2.81；P_grid+ 198.8→1.94 |

**PSCAD 1 s 耗时与加速比（Table IV [pdf:p12]）及单 VSC 单步耗时（Table V [pdf:p13]）**

| 算例 / 平台 | L/C-ADC | GHB-ADC | 对比模型 |
|---|---|---|---|
| Case A（0.2 μs, 20/100 kHz） | 13.06/13.58 s（0.942/0.999×） | 14.91/16.26 s（0.825/0.834×） | Ron/Roff: 12.31/13.56 s |
| Case B（0.1 μs, 20/100 kHz） | 99.23/104.97 s（1.134/1.251×） | 105.90/110.74 s（1.071/1.186×） | Ron/Roff: 113.44/131.34 s |
| Case C（10 μs, 5/10 kHz） | 214.57/215.13 s（3.920/6.966×） | 231.62/232.73 s（3.631/6.439×） | Ron/Roff: 841.06/1498.57 s |
| 单 VSC（CPU / FPGA μs/步） | 1.371 / 0.340 | 1.414 / 0.360 | CPU: G 1.490, CI 1.465, Ron/Roff 6.946；FPGA: G 0.475[22], CI 0.477[32] |

**单 VSC 的 FPGA 资源对比（Table VI [pdf:p13]）**

| 器件（年份/F_max） | 模型 | FFs | LUTs | BRAMs | DSPs |
|---|---|---:|---:|---:|---:|
| XC7K410T（2019/未报） | L/C [22] / G-ADC [22] | 51874(10.2%)/53350(10.5%) | 48374(19.0%)/50734(20.0%) | 91(11.4%)/91(11.4%) | 157(10.2%)/211(13.7%) |
| XC7K325T（2024/50MHz） | L/C [24] / IEM [24] | 15753(3.9%)/15782(3.9%) | 23731(7.0%)/24457(7.0%) | 31(7.0%)/31(7.0%) | 128(15.2%)/128(15.2%) |
| XCKU060（2025/200MHz） | L/C（本文）/ GHB（本文） | 6565(1.0%)/7173(1.0%) | 11014(3.3%)/12401(3.7%) | 4(0.2%)/4(0.2%) | 102(3.7%)/111(4.0%) |

**原稿口径微差与异常注记**：Sec. VI-B 称 GHB-ADC 为“BRAM-free design”[pdf:p14]，而 Table VI 实报 XCKU060 上 L/C 与 GHB 的 BRAMs 均为 4（0.2%）[pdf:p13]。另见多处微差：Fig. 2 图注 (a)/(b) 写 Current/Voltage，图面纵轴实为 u_sw/i_sw [pdf:p3]；Fig. 6 框图仍标 BAM [pdf:p6]；Table II Case B 的 R_load 标作 Dc side 而 Fig. 12 实接交流侧 [pdf:p10–p11]；交叉引用 p8 写 (29) 实指 (30)、p9 写 (32)(36) 实指 (32)(38)、p9 写 Table III 实指 Table II [pdf:p8–p10]；实验稳态相电压 39.4 V vs HIL 40 V [pdf:p13]，结论称尖峰降超 96.0%、虚拟损耗降超 99.7% [pdf:p14]。Table I–VI 与 App. B/C 均为嵌入图致文本层缺失，p5/p6 根号存在乱码/漏印，已据页图像素核正 [pdf:p5–p6] [pdf:p10] [pdf:p12–p13] [pdf:p15]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容与建议直看场景 |
|---:|---|---|
| [pdf:p1] | Title, Abs., Sec. I-A | 题录、资助号、EMT 实时模型复杂度动机；核元数据 |
| [pdf:p2] | Sec. I-B–II-A, Eq. (1)–(2) | ADC 三类综述、贡献、理想开关与参数化方程；查文献定位 |
| [pdf:p3] | Fig. 1–3, Eq. (3)–(5) | 开关 V-I/等效电路、尖峰损耗示意、GHB 电路；核 Fig. 2 标签 |
| [pdf:p4] | Sec. III-A, Eq. (6)–(11) | KCL/KVL、压差恒定假设、直通排除、A1 特征式；复现递推 |
| [pdf:p5] | Fig. 4, Eq. (12)–(19) | ρ(A1) 稳定域图、互补最优解、G_opt、A3 方程；核乱码公式 |
| [pdf:p6] | Fig. 5–6, Table I, Eq. (20)–(24) | ρ(A3) 图、三态参数嵌入表 Table I、适用拓扑（标 BAM） |
| [pdf:p7] | Fig. 7, Eq. (25)–(30) | 状态转移图、接口判别通式与 Boost 例、理想内变量 |
| [pdf:p8] | Eq. (31)–(38) | 切换初值误差、ISEC 重初始化通式与误差阶证明 |
| [pdf:p9] | Fig. 8–9, Eq. (39), Sec. V-A | GHB-ADC 仿真总流程图、Boost 电路图、统一最优导纳 |
| [pdf:p10] | Table II–III, Fig. 10 | Case A/B 参数表、误差汇总表、Boost DCM 对比（含 max=0.068 W） |
| [pdf:p11] | Fig. 11–14, Sec. V-C–D | G_sw 灵敏度、LCR+VSC 误判波形（max=0.054 W）、光伏集群图 |
| [pdf:p12] | Fig. 15–17, Table IV | 光伏集群波形、PSCAD 耗时表、实验/HIL/FPGA 实拍与稳态波 |
| [pdf:p13] | Fig. 18, Table V–VI | 40→30 V 阶跃示波器波（注意纵轴刻度差异）、耗时与资源表 |
| [pdf:p14] | Fig. A1, Sec. VII, Eq. (A.1)–(A.5) | FPGA 架构（BRAM-free 处）、结论降幅、App. A 电容误差证明 |
| [pdf:p15] | Eq. (A.6), App. B–C, Ref. [1]–[22] | Case C 与实验参数嵌入表（文本层空白页）、前半参考文献 |
| [pdf:p16] | Ref. [23]–[32] | 参考文献 [23]–[32]（CI-ADC、IEM、LCR 基准等）；追对标出处 |
