# Multi-FPGA Solution for Large Power Systems and Microgrids Real Time Simulation

**作者**：Amine Yamane, Syed Qaseem Ali, TejKiran Rangineed, Jean-Nicolas Paquin, Luc-Andre Gregoire, Jean Belanger
**出处**：2019 IEEE Conference on Power Electronics and Renewable Energy (CPERE)，第367–370页
**年份**：2019
**DOI**：10.1109/CPERE45374.2019.8980066
**Zotero key**：TDASIRP2

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
面向含大量母线/元件的现代配电网与高频开关（>10 kHz）电力电子微电网实时电磁暂态（EMT）仿真，单计算单元难以满足大矩阵求解的实时性，且配电网呈集总参数特性，难以普遍利用传输线自然传播延时进行分网解耦 [pdf:p1 Sec. I–II-A]。本文旨在验证一种基于 OPAL-RT 双 FPGA 与处理器在环（PIL）架构的多 FPGA 实时仿真方案，用于大型配电网与微电网控制保护策略的虚拟验证 [pdf:p1 Abstract, Sec. I]。

### 1.2 方法机制
1. **基于理想变压器法（ITM）的多 FPGA 分网与互联**：采用理想变压器解耦法（ITM）[5] 将集总配电网剖分为 4 个子电路，在各解耦点引入依赖仿真步长的寄生负载（snubber）；因 FPGA 仿真步长处于 100 ns 至 5 $\mu$s 量级，ITM 可在仿真精度与数值稳定性间取得折中 [pdf:p1 Sec. II-A]、[pdf:p2 Fig. 1]。两块 Kintex-7 FPGA 板卡间通过小型可插拔（SFP）链路互联，以第一块 FPGA 作为主站向从站 FPGA 发送同步信号 [pdf:p2 Sec. II-C, Fig. 1]。
2. **自动化 FPGA 求解引擎（eHS）**：采用 OPAL-RT 的预编译硬件求解引擎 eHS（自动将 SimPowerSystems 电路转换为二进制数据，避免手工 FPGA 开发流程）[pdf:p1 Sec. II-B]。具体部署为双 OP4520（Kintex-7）板卡运行四核 eHS128 求解器（每卡 2 个 eHS 核，核间通过 `eHS1-eHS2` 功率接口耦合，板间在母线 B3 处经 SFP 功率接口解耦）[pdf:p2 Fig. 1]、[pdf:p4 Fig. 7]。
3. **CPU-FPGA 混合处理器在环（PIL）控制**：微电网中光伏（PV）与储能（BESS）变流器的控制算法运行在 3.5 GHz Intel 处理器上，采样步长 10 $\mu$s，通过 OPAL-RT 插值法（RT-Events）在 FPGA 上生成最高 20 kHz 的门极驱动信号；BESS 支持并网 PQ 控制与离网电压/频率控制（经 PLL 并网同步），PV 两电平逆变器调节直流电压实现最大功率输出 [pdf:p1 Abstract]、[pdf:p2 Sec. III-B]。

### 1.3 验证范围、前提与未报告项
- **已验证事实**：在 2 块 OP4520（Kintex-7）FPGA（步长 2.5 $\mu$s）与 1 颗 3.5 GHz Intel CPU（控制步长 10 $\mu$s）构成的平台上，实时仿真了 210 母线配电网及接入 B18 母线的 PV+BESS 微电网，并将 Bus 3 三相接地故障（ABC-G）与 Test 3（微网主断路器合闸后有功功率参考阶跃、无功参考 0 Var）的实时波形与 MATLAB/SimPowerSystems（SPS）离线基准模型波形叠加比对 [pdf:p2–p4 Sec. III, Fig. 2–7]。
- **作者声称与实证差距**：摘要与 Sec. II-C 将“评估 ITM 解耦接口引入的损耗（losses）”列为验证准则与主要贡献之一，但全文未给出接口损耗的数学表达式或定量测量值，仅通过离线基准波形重合图做定性验证 [pdf:p1 Abstract, Sec. II-C]、[pdf:p2–p3 Sec. III]。
- **未报告项**：未报告任何定量误差指标（如 NRMSE 或最大相对误差）；未报告 ITM 缓冲器（snubber）参数取值；未报告 SFP 链路实测通信延迟、线速率与协议；未报告 Kintex-7 的 LUT/FF/DSP/BRAM 资源占用率；正文列出的 Test 1（并网切离网）与 Test 2（切负荷）未展示结果曲线；SPS 离线基准所用的仿真步长与求解器类型亦未报告 [pdf:p2–p3 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 公式与模型电气参数
- 本文不含编号数学公式；方法部分以文字与系统框图描述 ITM 解耦、eHS 求解与 PIL 控制机制 [pdf:p1–p2 Sec. II–III]。
- **配电网与微电网拓扑参数（Table I, Fig. 6–7）**：
  - 上游电网：63 kV、50 Hz、2500 MVA 电源经 36 MVA（63 kV/20.5 kV）主变接入母线 B1–B2 [pdf:p4 Fig. 7]。
  - 微电网（接于 B18 母线）：BESS 含等效电池电路、10 kHz / 700 V 两电平 VSC、1 MVA（200 V/440 V）变压器及滤波器；PV 含等效光伏电路（最大功率 250 kW @ 1000 W/m²）、10 kHz / 250 V 两电平 VSC、250 kVA（250 V/440 V）变压器及滤波器；微网母线带 0.5 pu/50 kVA 与 1 pu/50 kVA 两组负荷 [pdf:p2 Sec. III-B]、[pdf:p4 Fig. 6]。

### 2.2 实验平台与核心量化结果表

| 配置 / 测试维度 | 原文明确数值与配置细节 | 证据来源 |
| :--- | :--- | :--- |
| FPGA 硬件与求解器 | 2 块 OP4520（Dual Kintex-7 FPGA），共 4 个 eHS128 求解器核，板间 SFP 链路互联（主从同步） | [pdf:p2 Sec. II-C, Fig. 1, Table I] |
| 配电网规模（Table I） | 210 条三相母线、208 条三相 RL 支路、124 个三相 RL 负荷、5 组三相断路器电路（分 4 个子电路） | [pdf:p2 Table I, Fig. 1]、[pdf:p4 Fig. 7] |
| 仿真与控制步长 | FPGA 1 与 FPGA 2 步长均为 2.5 $\mu$s；CPU（3.5 GHz Intel）DER 控制器步长 10 $\mu$s；RT-Events 插值门极频率最高 20 kHz | [pdf:p1 Abstract]、[pdf:p2 Table I, Sec. III-B] |
| 配电网故障验证（Fig. 2） | Bus 3 发生 ABC-G 三相接地故障，比对 `Va_Bus_3`（pu/20 kV）与 `Ia_Bus_3`（pu/36 MVA）实时 eHS 与离线 SPS 波形（目视重合，未报数值误差） | [pdf:p2 Sec. III-A, Fig. 2] |
| 微电网 Test 3 验证（Fig. 3–5） | 主断路器合闸后施加有功参考阶跃（无功参考 0 Var），比对 BESS 直流电压/电流、有功/无功（pu/50 kVA）及 B18 A 相电压（PU）/电流（A）实时与离线基准波形（目视重合，未报数值误差） | [pdf:p3 Sec. III-B, Fig. 3–5] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位（章节 / 图表 / 公式） | 内容摘要与回查触发条件 |
| :---: | :--- | :--- |
| [pdf:p1] | 首页元信息、Abstract、Sec. I–II（印页 367） | 核对题名、Opal-RT 作者群、2019 IEEE CPERE 出处、ITM 解耦与 eHS 引擎说明时回查。 |
| [pdf:p2] | Sec. II-C 续、Fig. 1、Sec. III-A–B、Table I、Fig. 2（印页 368） | 核对双 OP4520/四核 eHS128 硬件图、210 母线规模表、2.5 $\mu$s/10 $\mu$s 步长及 Bus 3 故障波形时回查。 |
| [pdf:p3] | Sec. III-B 续、Fig. 3–5、Sec. IV、References [1]–[11]（印页 369） | 核对微网 Test 1–3 定义、Test 3 电池/功率/B18 波形比对图及结论表述时回查。 |
| [pdf:p4] | Fig. 6（微电网电路）、Fig. 7（210 母线配电网分区图）（印页 370） | 核对 PV/BESS 10 kHz VSC 与变压器额定参数、63 kV/20.5 kV 主变及 B3 处 SFP/eHS1-eHS2 解耦位置时回查。 |
