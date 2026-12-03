# Multi-FPGA Communication Interface for Electric Circuit Co-Simulation

**作者**：Michel Lemaire, Daniel Massicotte, Jean Bélanger
**出处**：2020 IEEE Electric Power and Energy Conference (EPEC)（无印刷页码，共6页）
**年份**：2020
**DOI**：10.1109/EPEC48502.2020.9319909
**Zotero key**：ML85K3RJ

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
面向需要亚微秒（<1 $\mu$s）仿真步长的大型电力电子与电力系统（如微网、多电飞机、舰船等）多 FPGA 实时联合仿真，片间通信延迟会引入相移、降低精度甚至引发数值失稳 [pdf:p1 Sec. I]。商用标准高速串行协议（如 Xilinx AURORA）面向高吞吐与易用性而非极低延迟，且内部缓冲带来较大时钟开销 [pdf:p2 Sec. II]、[pdf:p4–p5 Sec. IV]。本文基于 FPGA 内置千兆串行收发器（MGT）设计定制低延迟通信接口，聚焦 32 bit 单精度浮点数据的传输 [pdf:p1 Sec. I]。

### 1.2 方法机制
1. **MGT 底层低延迟裁剪**：选用 Xilinx MGT（由 PCS 与 PMA 组成），通过 Vivado Transceiver Wizard IP 核配置并旁路高延迟缓冲模块 [pdf:p2–p3 Sec. II-A–B, Fig. 1, 3]：
   - **发送端（TX）**：旁路 TX Phase Adjust FIFO，保留 8B/10B 编码器（仅增 1 周期以保障通信可靠性）[pdf:p2 Sec. II-A, Fig. 1]。
   - **接收端（RX）**：旁路延迟最高的 RX Elastic Buffer，保留 Comma Detect and Align 与 8B/10B 解码器以保证对齐与数据完整性 [pdf:p3 Sec. II-B, Fig. 3]。
2. **定制发送接口协议（TX Interface）**：支持 2 个物理异步时钟（仿真侧用户时钟与 MGT 时钟）及最多 3 路 32 bit 并行输入（对应三相电路解耦）[pdf:p2–p3 Sec. II-A]。空闲时发送对齐逗号字；用户握手就绪后启动计数器，3 路数据送入 3 个单周期并行 CRC 模块（各 10 bit）的同时发送 Data #1，随后依次发送拼接的 32 bit CRC 字、Data #2、Data #3 及末尾对齐字，5 个周期完成 3 字加 CRC 发送（Fig. 4 时序图标注 1–6 周期）；提供可选冗余模式（额外增加 4 周期，无误码时总延迟不变）[pdf:p2–p3 Sec. II-A, Fig. 4]。
3. **定制接收接口协议（RX Interface）**：采用流水线并行架构，检测非对齐字后启动计数器，缓存 Data #1 并切分收到的 3×10 bit CRC 码；第 3–5 周期依次将各路 32 bit 数据与对应 10 bit CRC 拼成 42 bit 送入 CRC 校验并写入输出寄存器，共 7 个时钟周期完成 3 路数据输出与就绪应答 [pdf:p4 Sec. II-B, Fig. 6]。

### 1.3 验证范围、前提与未报告项
- **已验证事实**：在 Xilinx Virtex-7 VC707 开发板上通过光纤链路与 Vivado ILA 核，实测了 5 Gb/s 线速率、125 MHz（32 bit 路径）下定制接口的逻辑资源开销、各段传输时钟周期数，并与同速率/同频 AURORA 协议对比 [pdf:p4–p5 Sec. III–IV, Table 1–2]。
- **明确边界**：实验仅用 100 MHz 时钟、每 200 ns 刷新的 4 字节测试数据模拟仿真交互，尚未接入真实多 FPGA 电路联合仿真与解耦精度验证（作者明确列为 Future works）[pdf:p4 Sec. III]、[pdf:p5 Sec. V]。
- **作者声称未实证**：声称 VC707 支持最高 12 Gb/s 线速率，可将当前 5 Gb/s 下的 216 ns 总延迟减半至约 108 ns，但文中未对 12 Gb/s 进行实测 [pdf:p5 Sec. V]。
- **未报告项与原文印刷特征**：未报告光纤长度、测试为单板光纤自环还是双 VC707 互联、可选冗余模式的实测结果及误码率统计；正文提及的 Table 3 实际缺失（仅印有 Table 1 与 Table 2）；p3 与 p5 多处图注编号重复或与正文引用错位（如 p5 4 张 ILA 图印为两个 Fig. 7 与两个 Fig. 8，对应正文 Fig. 7–10）[pdf:p3–p5]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与协议参数
- 本文不含编号数学公式；电路背景定性提及修正节点导纳法（MNA）与 Pejovic 固定导纳矩阵求逆及 CPU 侧 ARTEMIS-SSN/MATE（5–100 $\mu$s 步长）[pdf:p1 Sec. I]。
- **硬件与链路配置**：Xilinx Virtex-7 VC707 开发板，光纤链路，VHDL 编写收发接口，Vivado Transceiver Wizard IP 核配置 MGT，ILA IP 核采集时序；用户仿真侧时钟 100 MHz（每 200 ns 发一次 4 字节数据及发送握手，接收侧用户握手恒置 1）；MGT 线速率 5 Gb/s，32 bit 数据路径时钟 125 MHz（8 ns/周期）[pdf:p4 Sec. III]。

### 2.2 核心量化结果汇总

1. **VC707 逻辑资源占用（Table 1）** [pdf:p4 Table 1]：

| 通信模块 | LUTs | Slice Registers | 备注 |
| :--- | :---: | :---: | :--- |
| Transmitter interface | 203 | 195 | 占 VC707 总资源 < 1% |
| Receiver interface | 142 | 437 | 占 VC707 总资源 < 1% |
| MGT with interface | 598 | 912 | 含 MGT 核及收发接口 |

2. **定制协议与 AURORA 延迟对比及分段实测（Table 2 & Sec. III）** [pdf:p4 Sec. III–IV, Table 2]、[pdf:p5 Fig. 7–8, Sec. V]：

| 指标 / 传输段 | AURORA 协议 (clk) | 本文定制协议 (clk) | 对应时间 / 备注 |
| :--- | :---: | :---: | :--- |
| M1：MGT TX → MGT RX（无接口，经光纤与 PCS） | 24 | 17 | 旁路缓冲节省 7 周期（125 MHz 下 17 clk = 136 ns） |
| M2：单 4 字节字 TX 接口输入 → RX 接口输出 | 48 | 24 | 较 AURORA 延迟减半 |
| 3 路数据全链路（TX 接口输入 → RX 接口输出） | 未报告 | 27 | 正文 Sec. V 报总延迟 216 ns（ILA 光标 128–154） |
| TX 接口输入 → MGT TX 输入（4 字含 CRC） | 未报告 | 6 | 正文称 Fig. 9（p5 印为下侧 Fig. 8，光标 223–228） |
| MGT RX 输出 → 用户读出（RX 握手恒置 1） | 未报告 | 8 | 正文称 Fig. 10（p5 印为底部 Fig. 7，光标 2–9） |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位（章节 / 图表 / 公式） | 内容摘要与回查触发条件 |
| :---: | :--- | :--- |
| [pdf:p1] | 首页元信息、Abstract、Sec. I Introduction | 核对题名、作者（UQTR & OPAL-RT）、2020 IEEE EPEC 出处、DOI 及 MNA/亚微秒背景时回查。 |
| [pdf:p2] | Sec. II、Sec. II-A、Figure 1（MGT TX 结构） | 核对 LVDS/SerDes/MGT/AURORA 综述、TX Phase Adjust FIFO 旁路及 UG476 TX 结构图时回查。 |
| [pdf:p3] | Sec. II-A 续、Sec. II-B、Figure 2–5（原注错序） | 核对 TX/RX 接口端口图、3 路并行 CRC 发送流程图（Fig. 4）及 MGT RX 结构图（Fig. 3）时回查。 |
| [pdf:p4] | Figure 6（RX 流水线算法）、Sec. III–IV、Table 1–2 | 核对 7 周期 RX 校验流水线、VC707 实验参数、资源表 Table 1 及 AURORA 对比表 Table 2 时回查。 |
| [pdf:p5] | ILA 波形图（印作 2×Fig. 7, 2×Fig. 8）、Sec. V、文献 [1]–[7] | 核对四段延迟 ILA 抓数光标、216 ns/108 ns 结论说明及未做真实电路联合仿真边界时回查。 |
| [pdf:p6] | 参考文献 [7] 续及 [8]–[13] | 核对 Xilinx UG476 [12]、并行 CRC [13] 及 MGT 低延迟前序文献 [10–11] 时回查。 |
