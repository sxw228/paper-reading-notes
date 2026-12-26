# On the Use of Real-Time Simulation Technology in Smart Grid Research and Development

**作者**：Christian Dufour, Jean Bélanger
**出处**：IEEE Transactions on Industry Applications, vol. 50, no. 6, pp. 3963–3970, Nov./Dec. 2014（基于 2013 IEEE ECCE 论文 2013-IPCC-776）
**年份**：2014
**DOI**：10.1109/tia.2014.2315507
**Zotero key**：7AIG3J5M
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模分布式电源、储能、电动汽车与通信接入推高电网运行及控保复杂度，传统离线分析难以支撑投运前闭环验证 [pdf:p1 Sec. I]。本文综述 OPAL-RT 与多家高校/科研院所采用实时（RT）仿真器开展的 8 类智能电网研发应用，重点剖析短线路配网无延迟并行电磁暂态（EMT）求解、功率硬件在环（PHIL）闭环试验与超大规模相量模式实时仿真 [pdf:p1 Sec. I] [pdf:p3–p7 Sec. V–XI]。

### 方法机制（覆盖全文 8 类应用）
1. **通信、控保与状态监测 HIL**：KTH 以 RT-LAB/eMEGAsim 经以太网 IEC-61850（GOOSE 跳闸 + IEC 61850-9-2 Sampled Values 采样）测 ABB RED670 与 SEL-487E [pdf:p2 Sec. II]；UFCG 用 TI 处理器与中央 SCA 协调多台 APLC，将全网 PCC 谐波压至 IEEE-519 限值内 [pdf:p2 Sec. III]；L2EP 经 OPC/TCP 将 RT-LAB（ARTEMiS）联接 JADE 多智能体（MAS），以局部优化替代集中式调压 [pdf:p2–p3 Sec. IV]；EPFL 用 GPS-PPS、IEC-61850 与 IEEE C37.118 向 OpenPDC 每 20 ms 汇聚量测并运行卡尔曼滤波状态估计 [pdf:p4–p5 Sec. VI]；KTH 开发 LabView S³DK 广域监测（支持 iOS）与两步频谱模态估计 [pdf:p5 Sec. VII]。
2. **集中参数配网无延迟并行 EMT（ARTEMiS-SSN）**：配网线路极短（主干均约 7.5 km），无法用 Bergeron 自然延迟解耦；除潮流控制可用手动补偿延迟法外，故障暂态须用无延迟 SSN，借虚拟状态空间分组与节点法多核并行 [pdf:p3–p4 Sec. V]。传统 OLTC 每相约 16 开关换挡需重算全局状态矩阵易超时，改用 SSN 外部自定义离散代码直接描述可变变比与漏感；文中提出研发中的双层节点撕裂（SSN SuperGroups），拟在 OLTC 汇集处分核并并行 LU 分解以减通信 [pdf:p4 Sec. V-A–V-B]。
3. **微网与新能源 PHIL**：日本联盟经 10 kW 功放将真实住宅（含 PV/燃料电池）接入 eMEGAsim 微网研究并离网与故障交互，并指出闭环失稳风险 [pdf:p6 Sec. VIII]；G2Elab 构建 PV 控制器 HIL、xPC Target+dSpace 风机对拖台及 RT-LAB 接真实 DFIM 风机的 PHIL 台 [pdf:p6 Sec. IX]；AIT 用 RT-LAB、线性功放、LEM PR30 与理想变压器模型（ITM）/多速率接口（带宽 1 kHz）测试光伏逆变器无功失稳界限 [pdf:p6–p7 Sec. IX]。
4. **超大规模电网 EMT 与相量仿真**：Hydro-Québec 用 Hypersim 在 72 核 SGI 超算 50 μs 仿真魁北克 735 kV 省网及 25 座 DFIG 风电场 [pdf:p7 Sec. X]；OPAL-RT 以显式两步欧拉法与稀疏矩阵分解开发 ePHASORsim，在 10 ms 超实时仿真约 20,000 母线并经 DNP3 测 SCADA [pdf:p7 Sec. XI]。

### 精确边界条件
- **已验证范围**：60–700+ 节点配网 EMT（25–85 μs，1–4 核）；643 三相母线省网 EMT（50 μs，72 核）；约 20,000 母线相量仿真（10 ms）；工业协议与 4–10 kW PHIL 台架 [pdf:p2–p7 Sec. II–XI]。
- **显式前置条件**：(1) 补偿延迟法仅限潮流控制，**故障暂态禁用**，须用无延迟 SSN [pdf:p3 Sec. V]；(2) AIT 1 kHz 带宽适用于毫秒级慢动态 PQ，滤波参数未知时用 ITM/多速率接口 [pdf:p6 Sec. IX]；(3) ePHASORsim 仅限**无需快速 EMT** 的广域控制 [pdf:p7 Sec. XI]；(4) 少于负荷数的 APLC 达标须选址合理且协同 [pdf:p2 Sec. III]。
- **本文未涵盖或未报告**：无编号公式与独立性能表；除 `[6]` 误差 `<0.002%` 与 `THD<5%` 外，未报波形误差、继保与 TCP 时延及状态估计精度；SSN SuperGroups 尚在规划，未报加速比与通信开销 [pdf:p4 Sec. V-B]；未报 ePHASORsim 20,000 母线算例的硬件与拓扑 [pdf:p7 Sec. XI]；电网实时求解均跑在 CPU/超算，未涉 FPGA 电网 EMT 求解（仅 Fig. 7 被测 PMU 含 NI FPGA）[pdf:p5 Fig. 7]。

## 2. 关键公式、实验配置与核心量化表

### 算法与平台配置
全文**无编号公式**，核心数值机制含 ARTEMiS-SSN 虚拟分区+节点法并行、OLTC 外部离散代码与规划中 SuperGroups 双层撕裂 [pdf:p4 Sec. V]，ePHASORsim 显式两步欧拉+稀疏矩阵分解 [pdf:p7 Sec. XI]，ITM/多速率 PHIL 接口 [pdf:p6 Sec. IX]，卡尔曼滤波与两步频谱辨识 [pdf:p5 Sec. VI–VII]。仿真器含 RT-LAB/eMEGAsim、ePHASORsim、Hypersim，另提及 RTDS、xPC Target 与 dSpace [pdf:p2–p7 Sec. II–XI]。

### 核心量化表（合并正文与高清插图指标）

| 案例 / 机构 | 平台与机制 | 规模与一次参数 | 步长 / 带宽 | 算力 / 外设 | 关键指标 | 来源 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| KTH 保护 | eMEGAsim + 61850-9-2 | 500 MVA 机、20/380/6.3 kV 变、4.9 MVA 电机、OLTC 负荷 | 未报 | ABB RED670、SEL-487E | 差动/过流验证 | [pdf:p2 Fig. 2] |
| UFCG 滤波 | RTDS；RT-LAB | 配电线 `LS` 与多 `PCC` | 未报 | TI 处理器 + SCA | THD `<5%`（IEEE-519） | [pdf:p2 Fig. 3] |
| L2EP MAS | RT-LAB + ARTEMiS | 63/20 kV 变、3 风电（PVC）、3 负荷 | 未报 | OPC/TCP + JADE（3 WGA） | 局部协同调压 | [pdf:p3 Fig. 4] |
| 配网延迟 [6] | RT-LAB 补偿延迟 | 210 母线/线（68 km/均 7.5 km）、121 负荷、63/20 kV 36 MVA OLTC | 50 μs | 多核 CPU（核数未报） | P/Q `<0.002%`（禁故障） | [pdf:p3–p4 Sec. V] |
| 同模型 SSN | SSN（13 组/18 节点） | 650 节点、~400 状态、750 量测 | `<85 μs` | 多核 PC（核数未列） | 无延迟与 stub lines | [pdf:p4 Sec. V-B] |
| 放射大配网 | SSN（6 节点/6 组） | `>700` 节点（短 $\pi$ 线 980 L-C 状态） | `<65 μs` | 3.33 GHz Xeon，4 核 | 无延迟与 stub lines | [pdf:p4 Sec. V-B] |
| EPFL 估计 | eMEGAsim + 61850/C37.118 | IEEE 13 节点不平衡配网+动态负荷 | 20 ms | GPS-PPS、NI FPGA PMU、OpenPDC | 卡尔曼状态估计 | [pdf:p5 Fig. 7] |
| KTH WAMPAC | eMEGAsim + S³DK | 北欧高校广域 PMU 网 | 1 Hz；100 s 窗 | SEL PMU/PDC、iOS | 告警与 AR/MA 辨识 | [pdf:p5 Fig. 8–9] |
| 日本 PHIL | eMEGAsim + PHIL | 60 节点；154/66 kV 24 MVA+6.6 kV 30 kVA 变+18 街区+真住宅 | 25 μs（图） | Core i7 3.3 GHz（1/12 核）；10 kW 功放 | 并离网与故障研究 | [pdf:p6 Fig. 10] |
| AIT 光伏 | RT-LAB（ITM/多速率） | EN61000-3-3 低阻+高阻双节点+2×4 kVA 单相逆变器 | 1 kHz | 线性功放 + LEM PR30 | 无功振荡/失稳界限 | [pdf:p6–p7 Fig. 12] |
| 魁北克全网 | Hypersim | 643 三相母线、34 水电、1 汽轮、1 多端直流、25 DFIG、7 SVC、6 调相机、167 线、150 饱和变 | 50 μs | SGI 超算，72 核 | 全省网 EMT 仿真 | [pdf:p7 Sec. X] |
| 相量仿真 | ePHASORsim（两步欧拉） | ~20,000 母线量级 | 10 ms 超实时 | 硬件未报；DNP3 接 SCADA | 仅无快速 EMT 场景 | [pdf:p7 Sec. XI] |

> **原稿口径微差注记**：(1) `[6]` 模型先记 `210 buses/210 lines/121 loads` [pdf:p3 Sec. V]，后记 `650 nodes/~400 states/750 measurements` [pdf:p4 Sec. V-B]，未明示三/单相换算口径；(2) 正文称 Fig. 3 含 `Nc` 但图面未印 [pdf:p2 Sec. III]；(3) 结论写 `phase-mode`，与 Sec. XI `Phasor-Mode` 微差 [pdf:p7 Sec. XII]；(4) Ref. `[11],[12],[27]` 未在正文引用 [pdf:p8 Refs]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| 1 | 元数据、Sec. I、**Fig. 1** | 2013 ECCE 脚注、8 类应用总览、智能配网图 [pdf:p1 Fig. 1]。 | 核对出处与全文框架。 |
| 2 | Sec. II–III、**Fig. 2–3** | 61850-9-2 测 RED670 一次图；APLC/SCA 框图 [pdf:p2 Fig. 2–3]。 | 查保护参数与 `Nc` 微差。 |
| 3 | Sec. IV–V（起）、**Fig. 4** | L2EP 63/20 kV 接 JADE 架构；延迟法禁故障论述 [pdf:p3 Fig. 4]。 | 查 MAS 与延迟法边界。 |
| 4 | Sec. V-A–VI、**Fig. 5–6** | 63/20 kV 36 MVA OLTC 图；双层撕裂（SuperGroup #1: 6 Groups/5 Nodes；#2: 4 Groups/3 Nodes）；SSN 步长 [pdf:p4 Fig. 5–6]。 | **SSN 核心页**：查无延迟步长、OLTC 代码与双层撕裂。 |
| 5 | Sec. VI–VII、**Fig. 7–9** | NI FPGA+GPS-PPS+OpenPDC+IEEE 13 节点闭环；S³DK（1 Hz）与频谱辨识（100 s 窗）[pdf:p5 Fig. 7–9]。 | 查 GPS 打标与 S³DK。 |
| 6 | Sec. VIII–IX、**Fig. 10–12** | 日本 PHIL 接线与硬件框（60 节点、25 μs、Core i7 1 核）；DFIM+DCM 风电；AIT 双 4 kVA 光伏 [pdf:p6 Fig. 10–12]。 | **PHIL 核心页**：查 25 μs/单核指标与阻抗回路。 |
| 7 | Sec. IX–XII、**Fig. 13** | 魁北克 735 kV 与 Gaspé 风电图；Hypersim 72 核清单；ePHASORsim 说明与结论 [pdf:p7 Fig. 13]。 | 查超大网 EMT 与相量参数。 |
| 8 | Refs [1]–[30]、作者简介 | 30 篇引文（SSN `[7],[26]`、Hypersim `[10]`、ePHASORsim `[24],[25]`）与作者履历 [pdf:p8 Refs]。 | 追索合作实验室与求解器文献。 |
