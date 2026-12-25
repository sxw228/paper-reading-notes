# Techno-Economical Assessment of AC and DC Power Distribution Architectures for Data Centers

**作者**：Yiming Chen, Santiago Grijalva, Lukas Graber, Younes Seyedi
**出处**：2022 North American Power Symposium (NAPS)
**年份**：2022
**DOI**：10.1109/NAPS56150.2022.10012148
**Zotero key**：J6TWXZQG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：数据中心持续扩张（引文预计 2030 年耗电占全球 13%），传统 LVAC 设备多、线缆重、级数多且停电代价高；既有 DC 研究多割裂评估效率与可靠性，MVDC 因缺可靠 DC CB 与低价 DC/DC 少见系统评估 [pdf:p1–p2 Sec. I–III]。

**方法机制**：构建 10 年期技术经济框架，统一核算资本、运行、失负荷与设备损坏成本 [pdf:p1 Sec. I]、[pdf:p3 Sec. III-B]。以概率 N-2 故障后 OPF（遍历双故障，含 ATS 重构）算 LOLE 与可用率并折算失负荷成本 [pdf:p2–p3 Sec. III-A–B]；以动作时间权重 $k_{CB}$ 与影响系数 $k_{c_i,e}$ 量化暂态损坏及超快混合式 DC CB 降损 [pdf:p2–p3 Sec. II–III]；按串联效率算含制冷电费，并评估 GaN 替代 Si DC/DC 收益 [pdf:p2 Sec. II]、[pdf:p5 Sec. IV-B–C]。

**精确边界**：
- **已验证范围**：16 MW 单层算例（80,000 ft²，4 机房×4 MW，3N/2 冗余），10 年静态对比 Conv. AC（基准）、LVDC、MVAC、MVDC 与 MVDC (WBG) 五案 [pdf:p1 Sec. I]、[pdf:p3–p6 Sec. IV]。
- **显式假设**：仅计 N-2 故障（单重不失负荷，忽略 N-3 及以上）；不计 PSU 故障；UPS 上游故障视为永久，UPS 仅切换期暂供；忽略外部故障对线缆/CB 损坏及下游故障对变换器上游影响；平均 IT 负荷取 50%（8 MW）；效率串联连乘 [pdf:p2 Sec. III-A]、[pdf:p4–p5 Sec. IV-B–C]。
- **未涵盖/未报告**：不含土建安装、占地与贴现率；因缺数据忽略超快 DC CB 的保险/培训/PPE 节省；未报 OPF 潮流形式与求解器、GaN DC/DC 拓扑、硬件实测及电磁暂态仿真 [pdf:p3–p5 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **N-2 OPF** [pdf:p2 Eq. (1)–(6)]：$\min f=\sum_{c_i\neq c_j}\pi_{c_i}\pi_{c_j}(\sum_n c_{gn}P_{Gn}^{c_i,c_j}+\mathrm{VOLL}\cdot L^{c_i,c_j})$，受潮流 $g^{c_i,c_j}(P^{c_i,c_j})=0$（断链、电源置零、ATS 增删支路）、有功平衡 $\sum_n P_{Gn}^{c_i,c_j}=\sum_n P_{Dn}^{c_i,c_j}+L^{c_i,c_j}$ 及发电/负荷/支路限值约束；$\pi_{c_i}\pi_{c_j}$ 双故障概率，$c_{gn}$ 发电成本，$L^{c_i,c_j}$ 失负荷，$\mathrm{VOLL}$ 失负荷价值。
- **四项成本** [pdf:p3 Eq. (7)–(11)]：$C^{CP}=\sum_e C_e^{CP}$；$C^{LL}=\sum_t\sum_{c_i\neq c_j}\pi_{c_i}\pi_{c_j}\mathrm{VOLL}\cdot L^{c_i,c_j}$；$C^{ED}=\sum_t\sum_e E(E_e^{Damage})C_e^{CP}$，$E(E_e^{Damage})=\sum_{c_i}\lambda_{c_i}k_{CB}k_{c_i,e}$（$\lambda_{c_i}$ 故障率）；$C^{OP}=\sum_t c_U(1+k_{cl})P^{load}/\eta$（$c_U$ 电价，$k_{cl}$ 制冷系数，$\eta$ 总效率）。

**拓扑与参数（目视核对）**：16 MW（400×200 ft，4 机房×400 机柜×10 kW，100 kW/负荷点，3N/2 冗余 24 MW UPS，双市电+柴油机）[pdf:p3–p4 Sec. IV-A]：
- **LVAC/LVDC**：12.7 kVac 主变降 480 Vac 接 12×2 MW UPS（单机房 216 节点/258 支路）。LVAC 经双变换 UPS（380 Vdc）-> 480/208 V PDU 与地板缆至 12 Vdc PSU（4 级）；LVDC 去逆变直出 380 Vdc 经顶部母线槽供 PSU（2 级）[pdf:p2–p4 Fig. 1–3]。
- **MVAC/MVDC/(WBG)**：12.7 kVac 直入 4×6 MW UPS（10 kVdc；全 4 机房 345 节点/428 支路）。MVAC 经机房外 12.7 kV/208 V 变与套管接母线槽（3 级）；MVDC 经 10 kV/380 V DC/DC 阵与母线槽供 PSU（2 级），WBG 案以 GaN 替 Si DC/DC [pdf:p2 Fig. 1]、[pdf:p4 Fig. 4–5]。
- **参数**：均价（$/MW，100 ft 铜缆）含常规 DC/DC 120k、GaN/整流/逆变 80k、AC/DC CB 5k/10k、AC/DC 母线槽 56k/40k [pdf:p4 Table I]；可靠性引 [2]、[17] [pdf:p4 Table II]；VOLL $480\text{k \$/MWh}$，修复费 50%，内部 $k_{c_i,e}=0.5$，外部线路/CB 0、下游线路 0.10、下级变换器 0.02、余 0；常规/超快 DC CB $k_{CB}=1/0.5$；$P^{load}=8$ MW、$c_U=0.075$ $/kWh、$k_{cl}=0.6$，10 年 [pdf:p1 Sec. I]、[pdf:p4–p5 Sec. IV-B]。

**核心量化结果（10 年，16 MW，未注明单位为 $M）** [pdf:p5–p6 Table III–VII]：

| 指标 | Conv. AC | LVDC | MVAC | MVDC | MVDC (WBG) |
|---|---|---|---|---|---|
| Capital (Diff%) | 18.3632 (0) | 15.0784 (-17.89%) | 14.4747 (-21.18%) | 14.8721 (-19.01%) | 13.5921 (-25.98%) |
| Availability (%) | 99.999963 | 99.999990 | 99.999962 | 99.999988 | 原表未单列 |
| Load Loss (Diff%) | 0.2513 (0) | 0.0647 (-74.25%) | 0.2536 (+0.92%) | 0.0782 (-68.88%) | 未单列 (-68.88%) |
| Damage (Diff%) | 1.3004 (0) | 1.1200 (-13.87%) | 1.5974 (+22.84%) | 0.7697 (-40.81%) | 0.7469 (-42.56%) |
| System Efficiency | 78.00% | 84.75% | 79.59% | 83.02% | 84.75% |
| Operational (Diff%) | 107.81 (0) | 99.22 (-7.97%) | 105.65 (-2.00%) | 101.29 (-6.05%) | 99.22 (-7.97%) |
| Total Diff ($M, %) | 基准 127.73 | -12.2394 (-9.58%) | -5.7454 (-4.59%) | -10.7154 (-8.39%) | -14.0853 (-11.06%) |

注：Sources 均 7.2000，MVAC 外部损坏 0.9655 居首 [pdf:p5 Table III, V]；级效率 MainTx 98%（LV）、Rect 94%、Inv 96%（AC）、2nd 98%（MVDC 96%、LVDC 无）、PSU AC 90%/DC 92% [pdf:p6 Table VI]。

**图表与口径注记**：Fig. 6 示 DC CB 更贵但 UPS 更省、MV 降铜耗，MVDC 变换器突出而 WBG 收缩；Fig. 7 示无快速 DC CB 时 LVDC 损坏最高，启用后 DC 三案大降、AC 不变（无精确值）[pdf:p5–p6 Fig. 6–7]。微差：① Table IV 未单列 WBG，Table VII 沿用 MVDC 值（-0.1731），Table II 未列 GaN 可靠性 [pdf:p4–p6 Table II, IV, VII]；② Table VI 差值 -8.58/-2.15/-6.52/-8.58 较 Table VII（-8.5876/-2.1562/-6.5205/-8.5876）呈截断 [pdf:p6 Table VI–VII]；③ 基准 $127.73M（四表和 127.7249），按 127.73 计 MVAC 应 -4.50%（印 -4.59%）、WBG 应 -11.03%（印 -11.06%）[pdf:p5–p6 Sec. IV-C, Table VII]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Sec. I–II | 会议/DOI 边注、ARPA-E 资助、背景与级数 | 核元数据、资助号与概述 |
| [pdf:p2] | Fig. 1、Sec. II–III-A、Eq. (1)–(6) | 四类配电单线图、N-2 OPF 公式 | 核电压等级、分色与 OPF 符号 |
| [pdf:p3] | Sec. III-B、Eq. (7)–(11)、Fig. 2 | 四项成本公式、16 MW 布局与 LVAC 拓扑 | 核成本定义与 LVAC 216 节点接线 |
| [pdf:p4] | Fig. 3–5、Table I–II | LVDC/MVAC/MVDC 拓扑、单价与可靠性表 | 核替代案拓扑与全部输入参数 |
| [pdf:p5] | Fig. 6、Table III–V | 损坏/运行参数、资本堆叠图、Table III–V | 看 Fig. 6 占比，核三表与基准额 |
| [pdf:p6] | Fig. 7、Table VI–VII、Ref. [1]–[17] | 快速 DC CB 降损图、Table VI–VII、文献 | 看 Fig. 7 降损、核表微差与文献 |
