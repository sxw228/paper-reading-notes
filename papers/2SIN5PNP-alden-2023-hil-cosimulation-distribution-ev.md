# Overview of HIL Co-simulation for Very Large Distribution Systems and Power Electronic Converters with a DC Fast Charging EV Benchmark Study on an IEEE Test Feeder

**作者**：Rosemary E. Alden, Donovin D. Lewis, and Dan M. Ionel
**出处**：2023 IEEE Energy Conversion Congress and Exposition (ECCE)
**年份**：2023
**DOI**：10.1109/ECCE53617.2023.10362436
**Zotero key**：2SIN5PNP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
配电网准稳态时间序列（QSTS）相量域建模与电力电子电磁暂态（EMT）分析分属不同时间尺度；大型开源/公用事业配网模型与实时电力电子 HIL 软件间存在节点规模上限及相量域不计谐波等兼容性壁垒 [pdf:p1 Abstract] [pdf:p1 Sec. I]。

### 方法机制
1. **HIL 综述与工具图谱**：综述 51 篇文献，按大型配网 HIL、微电网/可再生能源/IoT、EV 专用三类归纳 CHIL/PHIL 测试床及协同软件（HELICS、Python、MATLAB、Modelica、C++、COM、SQL） [pdf:p1–p3 Sec. II–III] [pdf:p2 Fig. 1]，并以“节点数 vs 步长”划分五类工具能力边界 [pdf:p4 Fig. 3]。
2. **六步“弱耦合”子区域划定流程**：以公共连接点（PCCs）为核心迭代划定精细仿真子区 [pdf:p4 Sec. IV]：（1）粗步长（`1 s–10 ms`）全网仿真可变负荷，监测周边母线及变电站电压/负荷；（2）识别电压越限或电能质量受影响母线；（3）设 PCCs 包络所有显著受影响母线；（4）细步长（`100–10 µs`）求解子区；（5）在设定容差内将新 PCC 电压与慢速仿真比对；（6）按需扩大子区并重复步骤 4 直至满足容差。

### 精确边界条件
- **已验证范围**：在 Opal-RT 上基于 `ePHASORSIM` 对 IEEE 8500-node 馈线（`12 MW` 峰值住宅配网）开展 `0.5 s` 直流快充接入初始仿真，监测接入点、变电站及两条邻近母线暂态响应，以论证扰动局部性与子区解耦可行性 [pdf:p3 Fig. 2] [pdf:p4–p5 Sec. V]。
- **显式前置条件**：`0.5 s` 内全网其余负荷恒定（稳态量测为分钟级）；快充站按无软启动 `4 ×` 额定浪涌最坏工况设定 [pdf:p4 Sec. V]；长时程扩展需高效住宅负荷模型并计及日内与季节峰荷 [pdf:p4 Sec. IV]。
- **本文未涵盖或未报告项**：无形式化数学推导；未定义步骤 5 的 PCC 容差阈值与收敛判据 [pdf:p4 Sec. IV]；算例仅展示 `ePHASORSIM` 初始仿真，未报告步骤 4–6 的 `100–10 µs` EMT 闭环子区联仿、实际步长、子区节点数、物理 CHIL/PHIL 硬件接入、计算耗时/资源占用及全网误差基准对比 [pdf:p4–p5 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
本文无形式化数学推导，全篇无编号方程 [pdf:p1–p6]。

### 实验配置与拓扑核查
- **平台与模型**：Opal-RT 运行 `ePHASORSIM`（机型与步长未报告） [pdf:p4 Sec. V]。Fig. 2 显示 RT-LAB/Simulink 含采集子系统（`OpComm Acq = 1`，监测接入点、变电站、近/远邻近母线及分接头）与求解器（输入 `SW1/SW2`、`EV_charge_p`、`pf = 0.99`、`[1x16]` `Taps`） [pdf:p3 Fig. 2]。
- **拓扑与扰动**：IEEE 8500-node 馈线，Fig. 2 标示变电站（红星）、4 处线路标号（含 `M1026907`、`M1047303`）、绿虚线建议子区（含 `Voltage regulator`）、快充接入点及两处紫星邻近母线 [pdf:p3 Fig. 2] [pdf:p5 Fig. 6]。扰动为升级变压器处无软启动投入快充站（参照 [51]），无对照组 [pdf:p4 Sec. V]。

### 核心量化表

**表 1：IEEE 8500-node 直流快充算例配置与结果** [pdf:p3 Fig. 2] [pdf:p4–p5 Sec. V]

| 参数 / 指标 | 数值与单位 | 说明与出处 |
|---|---|---|
| 测试馈线 / 峰荷 | IEEE 8500-node / `12 MW` | Opal-RT `ePHASORSIM` 住宅配网 [pdf:p4 Sec. V] |
| 快充模块 / 额定值 | `2 × 200 kW` / `400 Vrms`, `380 Arms` | UFC 200 基准；Fig. 2 标 `pf = 0.99` [pdf:p4 Sec. V] |
| 浪涌 / 仿真窗口 | `4 ×` 额定，`t = 0.05 s` 启动，总长 `0.5 s` | 其余负荷恒定；Fig. 5/6 至 `0.30`/`0.25 s` [pdf:p4–p5] |
| 接入点最低电压 | `245 V`（由 `395 V` 跌落），`0.62 p.u.` | 启动电压越限 [pdf:p4 Fig. 4] |
| 浪涌后稳态电压 | `0.87 p.u.` | 超出当前 LTC 分接头调压能力 [pdf:p5 Sec. V] |
| 主变电站响应 | 电压无显著影响；功率 `3.70–3.80 MW` | 未报精确增量，支持解耦 [pdf:p5 Fig. 5] |
| 邻近近/远母线 | 近端同周期恢复；远端 `9` 周期 `< 0.95 p.u.` | 近端近调压器，远端近末端 [pdf:p5 Fig. 6] |
| 步长 / 子区 / 误差 | 原文未报告 | 建议步长：粗 `1 s–10 ms`，细 `100–10 µs` [pdf:p4 Sec. IV] |

**表 2：综述代表性 HIL 基准与工具能力谱** [pdf:p1–p4 Sec. II–IV] [pdf:p4 Fig. 3]

| 来源 / 工具类 | 规模 / 功率 | 步长 / 尺度 | 平台与场景 |
|---|---|---|---|
| PNNL [3] / Al Jajeh [5] | 配网 PV / 中压微网 | `1 s` / `60 µs` | GridLAB-D+PHIL / Opal-RT+RPi CHIL [pdf:p1 Sec. II] |
| Dong [7] / CURRENT [8] | `400 kV` `8 GVA` / WECC–ERCOT | 亚毫秒（FPGA）/ 亚微秒–数天 | 光伏电容 CHIL / 综合 HTB [pdf:p1–p2 Sec. II] |
| Padullaparti [10] | `11 MW`（`65` 节点 EMT） | `100 µs` | OpenDSS+Opal-RT+Python LTC/VR CHIL [pdf:p2 Sec. II] [pdf:p4 Sec. IV] |
| 快充 [27]–[29] / 大网 [47]–[49] | 小网 `50–360 kW` / `11k, 4k, 1.1k` 节点 | 高分辨 EMT / EMT–相量 | RSCAD / 子网 eMEGASIM+余部相量 [pdf:p3–p4 Sec. III] |
| Fig. 3 五类工具谱 | 开源/相量 `10–10k+`；专 EMT ≤`2k`；耦合 ≤`500` | `1 h–1 s` / `1 s–10 ms` / `10 ms–10 µs` / `50–10 µs` / `10 µs–10+ ns` | OpenDSS / ePHASORSIM / Hypersim / eMEGASIM / eFPGASIM [pdf:p4 Fig. 3] |

### 原稿口径注记
- **适用规模**：Sec. I 写 `2k+ nodes` [pdf:p1 Sec. I]，Sec. IV 写 `500+ nodes` [pdf:p4 Sec. IV]。
- **Fig. 4 量值**：Sec. V 称接入 `2 × 200 kW`（`400 Vrms`）且 Fig. 2 插图纵轴至 `500 kW` [pdf:p3 Fig. 2] [pdf:p4 Sec. V]，而 Fig. 4 纵轴仅 `0–200 kW`，电压标 `395 V → 245 V`（`0.62 p.u.`，对应峰值，未说明是否单相/单模块） [pdf:p4 Fig. 4]。
- **文献年份**：正文将 [4] 写 `2017`、[21] 写 `2021` [pdf:p1 Sec. II] [pdf:p3 Sec. III]，文末分别印 `2018` 与 `2022` [pdf:p5–p6 References]。
- **Fig. 1 排布**：图注自上而下先列 Padullaparti (2021) 后列 Wang (2021)，目视左栏实为 Wang (2021) 在上、Padullaparti (2021) 在下 [pdf:p2 Fig. 1]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I–II（前） | 题录、ECCE 2023 页眉/DOI、背景、贡献及 [1]–[7] 综述 | 核对元数据及 `2k+` 节点弱耦合原话 |
| [pdf:p2] | Fig. 1、Sec. II（续）–III（前） | 三类 HIL 测试床架构拼图（7 篇文献）、CURRENT/NREL 平台与 PHIL 综述 | 查验实验室框图连接与 Fig. 1 排布 |
| [pdf:p3] | Fig. 2、Sec. III（续） | 8500-node 拓扑、绿虚线子区、紫星监测点、Opal-RT 框图与功率插图；EV/大网综述 | 核查标号线路、子区边界与 Simulink 端口 |
| [pdf:p4] | Fig. 3、Fig. 4、Sec. III（尾）–V（前） | 五类工具图谱（Fig. 3）、六步 PCC 流程（Sec. IV）、快充接入点波形（Fig. 4） | 查验工具能力谱、六步原文与 Fig. 4 纵轴 |
| [pdf:p5] | Fig. 5–6、Sec. V（续）–VI、Ref. [1]–[12] | 变电站（Fig. 5）与邻近母线波形（Fig. 6）、结论、致谢与前 12 篇文献 | 核验变电站无感与远端 9 周期 `< 0.95 p.u.` |
| [pdf:p6] | Ref. [13]–[51] | 后半参考文献（HIL 综述、EV 快充、EMT-QSTS、大配网与 [51]） | 追溯 51 篇文献题录与发表年份 |
