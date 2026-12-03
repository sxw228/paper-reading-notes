# A Low Latency Parallel Bus Interface for High-Speed multi-FPGA RT-Simulations

**作者**：Michele Difronzo, Herbert L. Ginn III, Andrea Benigni
**出处**：2021 IEEE Electric Ship Technologies Symposium (ESTS)（无印刷页码，共7页）
**年份**：2021
**DOI**：10.1109/ESTS49166.2021.9512344
**Zotero key**：X94X5Q8F

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
面向电力电子配电系统（PEPDS）的亚百纳秒（<100 ns）级硬件在环实时仿真，当单块 FPGA 计算资源受限时需采用多 FPGA 平台 [pdf:p1 Sec. I]。现有千兆串行收发器（MGT）因串化/解串引入数百纳秒通信延迟，无法满足 <100 ns 步长要求；而前序并行接口原型 [4] 缺少外部系统管理器，难以扩展至 2 块以上 FPGA 且同步可靠性受限 [pdf:p1 Sec. I]。本文提出一种面向高速多 FPGA 实时仿真的低延迟点对点并行总线接口架构 [pdf:p2 Sec. I]。

### 1.2 方法机制
1. **仿真方法与通信需求**：基于延迟型线性多步复合法（LB-LMC）与节点解耦法（ND），线性网络隐式离散并离线求逆电导矩阵 $G$，非线性元件显式离散并并行更新状态；多 FPGA 间通过诺顿端口模型（NPM）每步交换电流注入量（CI，$I_A$ 或 $I_B$），选用 90 bit 自定义定点字长以兼顾精度与速度，要求 FPGA 时钟最小周期满足 3.5 ns 时序收敛 [pdf:p2 Sec. II, Fig. 1]。
2. **三卡主从同步与蛙跳（Leap-Frog）状态机**：引入独立主控 FPGA（FPGA 3，Virtex-7 VC707）作为外部系统管理器，经定制 Fanout FMC 卡与 SMA 屏蔽同轴线向两块从属仿真 FPGA（Virtex UltraScale+ VCU118）并行分发 3.5 ns 主时钟 `main_clk` 与状态信号 `state` [pdf:p2–p4 Sec. III–IV-A, Fig. 2, 5]。`state` 遵循蛙跳时序在仿真引擎执行（35 ns，基于 `sim_clk`）与并行总线通信（35 ns）间交替切换，构成 70 ns 总仿真步长，通信不引入额外跨步延迟 [pdf:p3 Sec. III, Fig. 3]、[pdf:p5 Sec. V-A]。
3. **高速双沿并行总线内部结构**：发送端（TX FSM，由 285 MHz / 3.5 ns `data_clk` 驱动）将 90 bit 电流注入字拆分为 3 个 30 bit 子字，经 ODDR（双倍数据速率输出寄存器，对应 Fig. 2 中 15 bit 物理数据线双沿传输）连同有效标志 `Valid Flag` 和 90° 相移随路时钟 `data_clk_fwd` 通过 FMC HPC1（J2）排线发送至对端 [pdf:p2–p4 Sec. III–IV-A, Fig. 2, 4]。接收端由 `in_data_clk_fwd` 驱动时钟管理器、IDDR 及 RX FSM，按有效标志筛选并重组 90 bit 数据送往仿真引擎；仿真时钟域与总线时钟域间配置跨时钟域（CDC）接口防亚稳态 [pdf:p3 Sec. III, Fig. 4]。

### 1.3 验证范围、前提与未报告项
- **已验证事实**：在 1 块 Virtex-7 VC707 + 2 块 Virtex UltraScale+ VC118 平台上完成了两项实验：（1）全双工 90 bit LFSR 确定性数据互传与 Vivado ILA 实时误码监测（70 ns 总步长中 35 ns 用于通信）；（2）2 台全开关状态空间 DAB 变换器构成的直流微网在 70 ns 步长下双卡解耦仿真与单卡整体仿真示波器波形比对，以及 Vivado RTL 35 ns 窗口可扩展性分析 [pdf:p4–p7 Sec. IV–V]。
- **前提与边界**：两块从属 FPGA 的 `sim_clk` 须由外部主控 `main_clk` 派生以保证时序收敛（不同于单卡基准的 300 MHz 内部时钟）；尽管单次计算耗时为 35 ns，因计入 35 ns 通信阶段，实际数值积分与实时执行步长为 70 ns [pdf:p5 Sec. IV-C]、[pdf:p7 Sec. V-B]。
- **作者声称未实证**：声称外部系统管理器易于扩展至 2 块以上 FPGA 且保持同等性能，但文中架构与实测上限均为 2 个子系统（2 块 US+） [pdf:p2 Sec. I]、[pdf:p7 Sec. V-B, VI]。
- **未报告项**：并行总线接口自身占用的 FPGA 资源（LUT/FF/BRAM/MMCM）；通信测试的总运行周期数或长时间误码率统计（仅给出 ILA 窗口局部截屏）；双卡与单卡 DAB 波形对比的定量误差指标（如 NRMSE/绝对误差，仅作滤波后示波器曲线目视一致描述）；Fig. 12 中各测试点具体 LUT/DSP 百分比数值 [pdf:p5–p7 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **LB-LMC 连续与显式离散状态更新** [pdf:p2 Eq. (1)–(5)]：
  $$\frac{di}{dt}=f(v,i,x_{in},u_{in},t),\quad \frac{dv}{dt}=g(v,i,x_{jn},u_{jn},t)$$
  $$I_{in}(k+1)=f(v(k),i(k),x_{in}(k),u_{in}(k),k),\quad V_{jn}(k+1)=g(v(k),i(k),x_{jn}(k),u_{jn}(k),k)$$
  $$Gx(k+1)=b(v(k),i(k),I_{in}(k),V_{jn}(k),k)$$
  变量：$v,i$ 为系统节点电压与支路电流向量，$x_{in},u_{in}$ 为第 $i$ 个非线性元件内部状态与输入，$G$ 为离线求逆的固定电导矩阵，$b$ 为源贡献向量 [pdf:p2 Sec. II]。

### 2.2 实验硬件与测试算例参数
- **硬件配置**：主控 Virtex-7 VC707（200 MHz 系统时钟，经 SFP 光纤与 Aurora 8b/10b 接收主机触发信号）；从属 2 块 Virtex UltraScale+ VC118（通过 J2 FMC HPC1 蓝色排线互联）；观测端采用 4 通道 TI-DAC34H84（32 bit 1.8 V DDR-LVDS，经 FMC LPC 柔性排线接 US+#1 的 J22，70 ns `dac_ref_clk` 及 90° 相移时钟）连接示波器；JTAG/USB 经 Vivado ILA 抓数 [pdf:p3–p5 Sec. IV–V-A, Fig. 5–8]。
- **时钟与通信参数（Table I）** [pdf:p5 Table I]：`data_clk` = 285 MHz（周期 3.5 ns）；`sim_clk` = 35 ns；总实时仿真步长 = 70 ns（35 ns 计算 + 35 ns 通信）；字长 90 bit（3×30 bit 子字）。
- **船用直流微网 DAB 算例参数（Table II）** [pdf:p6 Sec. V-B, Fig. 9–10, Table II]：基于 ORTiS [9–11] 与 Vivado C++ 开环移相控制（PSC）构建全开关状态空间 DAB 模型；$V_g=12\text{ kV}$，$V_0=1\text{ kV}$，$R_g=1\text{ m}\Omega$，电缆 $R=1\text{ m}\Omega, L=1\ \mu\text{H}$，$R_{11},R_{22}=0.8\ \Omega$，$C_1,C_2=540\ \mu\text{F}$，变压器 $L_1,L_2=150\ \mu\text{H}$、匝比 $N=12$，开关频率 $f_{sw}=60\text{ kHz}$，移相角 $\varphi=60^\circ$。

### 2.3 核心量化结果汇总

| 测试项 | 配置 / 条件 | 核心量化结果 | 证据来源 |
| :--- | :--- | :--- | :--- |
| LFSR 全双工通信测试 | 285 MHz（3.5 ns）`data_clk`，35 ns 通信窗口，90 bit 字长 | 示波/ILA 窗口（sample 1998–2003）`ErrorDetector_debug = 0`，`ErrorCounter_debug = 0`，70 ns 总步长无额外延迟 | [pdf:p5 Sec. V-A, Table I, Fig. 8] |
| DAB 双卡 vs 单卡验证 | 2 台 DAB（Subnetwork A/B），70 ns 步长，测 DAB #2 变压器 $V_p,V_s,I_p,I_s$ | 示波器滤波后波形重合（作者定性称误差可忽略，未报数值误差） | [pdf:p6 Sec. V-B, Fig. 10–11] |
| Vivado RTL 可扩展性 | 固定 35 ns 执行窗口，在图 10 微网中递增每子网 DAB 数量（测点 1,2,3,8,9） | LUT 与 DSP 占比随 DAB 数量线性增长，单块 US+ 上限为 9 台 DAB（受 DSP 逼近上限限制）；双子系统最高支持 144 个开关器件（8 开关/台） | [pdf:p6–p7 Sec. V-B, Fig. 12] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位（章节 / 图表 / 公式） | 内容摘要与回查触发条件 |
| :---: | :--- | :--- |
| [pdf:p1] | 首页元信息、Abstract、Sec. I Introduction | 核对题名、作者、2021 IEEE ESTS 会议出处、DOI 及 MGT/传统并行总线局限论述时回查。 |
| [pdf:p2] | Sec. I 续、Sec. II、Eq. (1)–(5)、Fig. 1–2、Sec. III | 核对 LB-LMC 离散公式、节点解耦诺顿端口图 Fig. 1 及三卡总体架构图 Fig. 2（15 bit 线标）时回查。 |
| [pdf:p3] | Sec. III 续、Fig. 3–4、Sec. IV-A、Fig. 5 | 核对 35 ns/70 ns 蛙跳时序图、并行总线 ODDR/IDDR 内部结构图及实物照片 Fig. 5 时回查。 |
| [pdf:p4] | Sec. IV-A 续、Sec. IV-B–C、Fig. 6–7 | 核对 FMC/SMA/SFP 硬件连线及单卡基准（Fig. 6）与双卡多 FPGA 平台（Fig. 7）完整连线图时回查。 |
| [pdf:p5] | Sec. IV-C 续、Sec. V-A、Table I、Fig. 8、Sec. V-B | 核对时钟参数表 Table I、LFSR 通信测试流程及 Vivado ILA 零误码截屏 Fig. 8 时回查。 |
| [pdf:p6] | Sec. V-B 续、Fig. 9–12、Table II | 核对 DAB 全开关电路、微网拓扑、仿真参数表 Table II、示波器波形 Fig. 11 及资源曲线 Fig. 12 时回查。 |
| [pdf:p7] | Sec. V-B 续、Sec. VI Conclusions、References [1]–[11] | 核对单卡 9 台 DAB / 144 开关上限结论、ONR 基金号及 ORTiS/LB-LMC 参考文献时回查。 |
