# An Equivalent Circuit Method for Modelling and Simulation of Modular Multilevel Converters in Real-Time HIL Test Bench

**作者**：Wei Li, Jean Bélanger
**出处**：IEEE Transactions on Power Delivery, Vol. 31, No. 5, pp. 2401–2409
**年份**：2016
**DOI**：10.1109/tpwrd.2016.2541461
**Zotero key**：KVPMC7K7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
南澳（3 端）、舟山（5 端）及在建罗平、厦门（2 端）MMC-HVDC 投运前需用实时 HIL 验证多厂商控保装置 [pdf:p1]。全开关模型因矩阵频重构难实时求解；平均模型无单 SM 细节；Dommel 等效与代理网络在开关切换时仍需重算 [pdf:p1–p2]。本文提出固定拓扑、保留逐 SM 细节、可在 CPU/FPGA 并行求解的等效电路与多速率法 [pdf:p2]。

### 方法机制
1. **固定拓扑等效与桥臂聚合**：半桥（HB）SM 按 $(k_1,k_2)$ 分投入、旁路、二极管、故障四模式，统一为“双理想二极管（D1/D2）+双可控电压源（$V_{sp}/V_{sn}$）”固定电路 [pdf:p2 Fig. 1–5]、[pdf:p3 Table I]。非故障模式以显式前向欧拉按历史值独立更新电容电压，故障模式放零 [pdf:p2–p3 Eq. (1)–(2), Table II]。合并串联同向二极管后，$N$ 级桥臂化为单组双二极管—双源电路，总源电压为各 SM 之和 [pdf:p3 Fig. 6, Eq. (3)]。各 SM 完全并行，当步门极立即生效（内部闭环留 ≥1 步防代数环）[pdf:p3]。同拓扑可扩展至全桥（FB）与双钳位（DCSM）SM [pdf:p5 Fig. 11]、[pdf:p6 Table III–IV]。
2. **多核 CPU 与 CPU-FPGA 多速率协同**：桥臂与主网解耦，既可多核 CPU 同以 $T_{CPU}$ 并行 [pdf:p3–p4 Fig. 7]，也可 CPU 以 $T_{CPU}$ 解主网、FPGA 以 $T_{FPGA}=250$ ns 解桥臂并经 PCIe 同步 [pdf:p4 Fig. 8]。因电感限流，CPU 下传瞬时 $i_{val}$ 单步保持恒定，FPGA 按 $r=T_{CPU}/T_{FPGA}$ 小步递推电容电压 [pdf:p4 Eq. (4)]；FPGA 回传该步等效电压均值 $\overline{V_{sx\Sigma}}$，使 CPU 单步积分等于 FPGA 小步积分 [pdf:p4 Fig. 9]、[pdf:p5 Eq. (6)–(8)]。I/O 与驱动同置 FPGA，模型至 I/O 延时 $<1$ μs [pdf:p5]。

### 精确边界条件
- **已验证范围**：双端 101 电平 HB-MMC HVDC（仿法西工程，1200 SM）对标 EMTP-RV，验证充电、CCSC 停用 100 ms、单阀闭锁 100 ms、站 2 三相接地（200 ms）及极间直流短路 5 工况 [pdf:p5 Fig. 10]、[pdf:p6–p8 Fig. 12–17]；另引简例 [16] 25 μs 对标 SPS ≤1 μs [pdf:p5–p6]，并用于中国 4 工程 HIL [pdf:p1–p2]、[pdf:p8–p9]。
- **显式前置条件**：单 $T_{CPU}$ 内 $i_{val}$ 恒定且 $r$ 为整数 [pdf:p4]；内部闭环留 ≥1 步延时 [pdf:p3]；实时不缩步迭代，突变点存单步超调（0.005 pu）[pdf:p7 Fig. 13]。
- **本文未涵盖或未报告**：FB 仅列真值表、DCSM 省略，二者无波形耗时 [pdf:p5–p6]；除直流峰值与导通超调外未报 RMSE/最大误差 [pdf:p6–p8]；未报 1200 SM 实测 FPGA 资源、精确时钟、PCIe 延时、实时机 CPU 型号主频、算例 $R_{disc}$、$V_{fd}/V_{fk}$ 及 4 工程实测波形 [pdf:p4–p8]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **SM 电容与桥臂累加**（非故障，故障置 0；$x=p,n$）[pdf:p3 Eq. (1)–(3)]：$V_c=\frac{1}{C_{SM}}\int(k*i_{val}-\frac{v_c}{R_{disc}})dt$ (1)；$V_c(t+T_s)=V_c(t)+\frac{T_s}{C_{SM}}(k i_{val}-\frac{V_c}{R_{disc}})$ (2)；$V_{sx\Sigma}=\sum_{i=1}^N V_{sx-i}$ (3)。
- **FPGA 小步递推**（$r=T_{CPU}/T_{FPGA}$；降频至 $T_{CPU}$ 化为式 (5) 放电均值项）[pdf:p4 Eq. (4)–(5)]：$V_c(t+T_{CPU})=V_c(t)+\frac{T_{FPGA}}{C_{SM}}\sum_{j=0}^{r-1}(k(t+jT_{FPGA})i_{val}(t)-\frac{V_c(t+jT_{FPGA})}{R_{disc}})$ (4)。
- **周期均值、积分守恒与桥臂电流** [pdf:p5 Eq. (6)–(8)]：$\overline{V_{sx\Sigma}}=\frac{1}{r}\sum_{j=1}^r V_{sx\Sigma}(t+jT_{FPGA})$ (6)；$\int_t^{t+T_{CPU}}V_{sx\Sigma}=\overline{V_{sx\Sigma}}T_{CPU}=\sum_{j=1}^r V_{sx\Sigma}(t+jT_{FPGA})T_{FPGA}$ (7)；$i_{val}=\frac{1}{L}\int(v_{dc+}-v_a-v_{mmc})dt$ (8)。

### 实验配置
- **系统参数** [pdf:p5 Fig. 10]、[pdf:p6 Table V]：50 Hz/400 kV 电网；换流变 1000 MVA、400/320 kV（$Y_g/\Delta$）、18%；$R_c=1$ kΩ；桥臂电感 48.9 mH；MMC 1000 MVA、100 HB SM/桥臂、$C_{SM}=3.3$ mF；直流电缆 ±320 kV、70 km。站 1 控 PQ，站 2 控直流压/无功，含 CCSC 与 VBC [pdf:p6]。
- **求解器与硬件** [pdf:p4]、[pdf:p6]、[pdf:p8]：CPU 模型用 Simulink + RT-LAB Artemis（状态空间，$T_{CPU}=30$ μs，4 核）；FPGA 模型加 Virtex-7（Blockset/ISE，$T_{FPGA}=250$ ns，$r=120$，PCIe 同步；大容量提 VC707）；基准用 EMTP-RV 详细等效模型（梯形/后向欧拉+牛顿迭代，30 μs/半步 15 μs，i5 2.6 GHz）。

### 核心量化表
| 指标项 | 对象 / 条件 | 实测 / 报告值 | 来源 |
|---|---|---|---|
| CPU #1/#3 | Station 1/2（600 SM/站） | CPU 35 μs / FPGA 9 μs（6 核 300 SM/核可实时） | [pdf:p8 Table VI] |
| CPU #2/#4 | Controller 1/2 | 均 18 μs（底层移 FPGA 后高层低至 8 μs） | [pdf:p8 Table VI] |
| 离线基准 | EMTP-RV（i5 2.6 GHz） | 仿真 3.5 s 耗 142 s（慢于实时 40 倍） | [pdf:p8] |
| FPGA 资源 | Virtex-7，12×256 SM | Reg 14%，LUT 22%，Mem 14%（非本算例） | [pdf:p4] |
| 容量/延时 | VC707（含底层） | >6000 SM（同等 CPU >10 核）；I/O <1 μs | [pdf:p5]、[pdf:p8] |
| 导通精度 | 0.22746 s，a 相上臂 | 30 μs 超调 0.005 pu（1 步）；基准 15 μs | [pdf:p6–p7 Fig. 13] |
| 直流短路 | 站 2 短路（400 μs 闭锁/2 周期跳） | 峰值 CPU 6.12 vs 参考 6.14 pu（差 0.33%）；FPGA 未单列 | [pdf:p8 Fig. 17] |
| 简例 [16] | 单 MMC 理想源 | 25 μs 匹配 SPS ≤1 μs 全开关模型 | [pdf:p5–p6] |

**真值表与原稿微差**：HB 四模式 $(V_{sp},V_{sn},k)$ 为 Insert $(V_c+V_{fd},V_c-V_{fk},1)$、Bypass $(V_{fk},-V_{fd},0)$、Diode $(V_c+V_{fd},-V_{fd},1/0)$、Fault $(V_{fk},-V_{fk})$ [pdf:p3 Table I–II]；FB 给 5 类 10 组（$k\in\{-1,0,1\}$）[pdf:p6 Table III–IV]。微差：① [pdf:p2 Fig. 4(c)] 故障负电流图绘串联 $V_c$，而正文称放零且 [pdf:p3 Table I] 为 $(V_{fk},-V_{fk})$，Table II 未列故障 $k$；② [pdf:p6 Table III] 中 FB negative insert (0/1/1/0) 印为 $(-V_c+2V_{fk},-V_c+2V_{fd})$，且未列直通故障；③ [pdf:p7] 正文称 Fig. 13 红/蓝点为星号，图例红线实为圆圈。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 视觉资产与关键内容 | 建议直看场景 |
|---|---|---|
| [pdf:p1] | 题名、作者、元数据；Abstract；Section I（4 工程与综述） | 元数据与建模路线 |
| [pdf:p2] | **Fig. 1–4**（HB 四模式等效）；**Fig. 5**（通用 SM） | 极性与 Fig. 4(c) 原图 |
| [pdf:p3] | **Table I–II**（HB 表）；**Fig. 6**（桥臂聚合）；**Eq. (1)–(3)** | 欧拉式与 HB 表 |
| [pdf:p4] | **Fig. 7–9**（架构与均值）；**Eq. (4)–(5)**；资源示例 | 多速率同步与资源 |
| [pdf:p5] | **Fig. 10**（主接线/故障点）；**Fig. 11**（FB/DCSM）；**Eq. (6)–(8)** | 主接线与式 (6)–(8) |
| [pdf:p6] | **Table III–IV**（FB 表）；**Table V**（参数）；求解器配置 | FB 映射与参数表 |
| [pdf:p7] | **Fig. 12–15**（充电、导通放大、CCSC、单阀闭锁） | 0.005 pu 超调与波形 |
| [pdf:p8] | **Fig. 16–17**（三相接地/直流短路）；**Table VI**；Section VI–VII | 故障波形与 4 核耗时 |
| [pdf:p9] | Section VII 尾；Acknowledgment；References [1]–[17]；作者简介 | 文献 [13]–[17] 与单位 |
