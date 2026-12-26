# Manticore: Hardware-Accelerated RTL Simulation with Static Bulk-Synchronous Parallelism

**作者**：Mahyar Emami, Sahand Kashani, Keisuke Kamahori, Mohammad Sepehr Pourghannad, Ritik Raj, James R. Larus
**出处**：28th ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 4 (ASPLOS '23)
**年份**：2023
**DOI**：10.1145/3623278.3624750
**Zotero key**：ZFMDNBXF
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
周期精确 RTL 软件仿真速率仅约 1–1000 kHz，较硬件慢三数量级以上 [pdf:p1 Abstract]。RTL 虽具细粒度并发，但单周期逻辑浅、任务碎，通用多核因同步栅栏、通信与 i-cache 压力难扩展 [pdf:p1–p2 Sec. 1] [pdf:p6–p7 Sec. 7.1]；FPGA 原型综合需数小时至数天且可观测性差 [pdf:p12 Sec. 9.1]。Manticore 以 Static BSP 与软硬件协同编译，在分钟级编译内释放数百核细粒度并行 [pdf:p2 Sec. 1]。

### 方法机制
1. **Static BSP 与 DAG 切分**：针对单时钟全周期仿真，将网表寄存器拆为当前值（`-`）与次态值（`+`）得 DAG，按汇节点拆分为独立子 DAG 并行求值，单次“计算＋通信”迭代称虚拟周期（Vcycle）[pdf:p2–p3 Sec. 2.1–3.2, Fig. 1–2]。Static BSP 取消运行时栅栏，由编译器静态排程计算与通信，并插 `sleep`（NOp）对齐进入下一 Vcycle [pdf:p3 Sec. 3.1, Fig. 2]。
2. **极简确定性多核微架构**：单向 2D Torus 无缓冲 NoC（dimension-ordered routing，27-bit 载荷＋目标地址位），靠编译器排程防冲突丢包 [pdf:p4 Sec. 5.2, Fig. 3]。单核为 14 级无互锁/无分支预测流水线与 16-bit 数据通路：指令存储器 1 URAM（4096×64，2 周期读），寄存器堆 4 块写镜像 BRAM 构 2048×17（16-bit 值＋溢出位，4 读 1 写），暂存器 1 URAM 重塑为 16384×16（2 周期读＋1 周期重塑）；执行级含硬 DSP ALU 与 16 LUTRAM 构成的 4 输入自定义函数单元（CFU，32×256 真值表，单周期融合按位逻辑链）[pdf:p3–p4 Sec. 4.2, Sec. 5.1] [pdf:p18 Fig. 15]。核间仅靠 `Send rt, rs, tid` 通信，接收端借指令存储器空闲写端口即时转为 `SET` 指令排队，Vcycle 末统一更新 [pdf:p4 Sec. 5.2] [pdf:p15 Sec. A.2] [pdf:p18 Fig. 15]。
3. **全局时钟门控与特权核**：计算核与 NoC 属计算时钟域，控制器、引导加载器、128 KiB 直映写回缓存（4 URAM）与主机接口属同频同相控制时钟域 [pdf:p4–p5 Sec. 5.3, Fig. 3]。仅唯一特权核（Priv）执行 48-bit 片外 DRAM 访存与 `Expect` 异常（`$display`/`$finish`）；触发时控制域经全局时钟缓冲器零逻辑延迟门控计算时钟，全阵列锁步冻结以向编译器屏蔽非确定延迟 [pdf:p3–p5 Sec. 4.2, Sec. 5.3] [pdf:p15 Sec. A.3]。
4. **协同编译器与引导布局**：扩展 Yosys 前端（2K 行 C++）输出 Netlist Assembly，Scala 后端（18K 行）降维至 16-bit Lower Assembly 后执行：① 通信感知划分（最大化拆分后从最短进程迭代合并邻接进程，同内存区与特权指令同核）；② 4 输入 MFFC＋等价归并＋MILP 自定义函数综合；③ 联合流水线冒险与 NoC 占用的抽象周期精确列表调度；④ 线性扫描寄存器分配（复用物理寄存器映射 `-`/`+`）[pdf:p5–p6 Sec. 6, Fig. 4]。针对 U200 三 SLR 与固定 Shell 的 C 形区，引导布局将核均分上下 SLR、NoC 与特权核/缓存置中 SLR 并用跨 SLR 硬寄存器 [pdf:p7 Sec. 7.2] [pdf:p15 Sec. A.5] [pdf:p19 Fig. 16]。

### 精确边界条件
- **已验证范围**：Alveo U200 实现 8×8–16×16 网格，主评估用 15×15（225 核、475 MHz）测 9 个单时钟 Verilog 基准（vta/mc/noc/mm/rv32r/cgra/bc/blur/jpeg）；1×1（500 MHz）测 1–512 KiB FIFO/RAM 停顿开销 [pdf:p7–p10 Sec. 7.2, Sec. 7.5–7.7]。1–324 核扩展曲线由无片外访存下的编译器 VCPL 预测 [pdf:p9–p10 Sec. 7.6.2, Fig. 7]。
- **显式前置条件**：仅限单时钟全周期周期精确仿真；9 基准状态需适配片上 scratchpad（vta 缓冲区缩为 1/4），单核上限 4096 指令（225 核约 900k 指令）；关闭波形转储与多余打印，Verilator 关 timing 开 `-O3` [pdf:p7–p9 Sec. 7.1.3, Sec. 7.4–7.6] [pdf:p12 Sec. 8]。
- **本文未涵盖或未报告**：不支持多时钟域、门级时序、多数 SystemVerilog 与通用 DPI；带外波形调试仅提设想未评估；异构无 scratchpad 阵列与 ASIC 留作未来工作；未与 Nexus/DyVe 定量对比；未报告实测功耗与各基准资源细目 [pdf:p12 Sec. 8, Sec. 9.2] [pdf:p15 Sec. A.3.2] [pdf:p17 Sec. A.7]。

## 2. 关键公式、实验配置与核心量化表

### 关键模型与实验配置
- **VCPL 与并行上限微模型**：无闭式解析方程。虚拟关键路径长度（VCPL）指慢核单 Vcycle 总指令数（含 Send 与 NOp），无片外停顿时 $f_{\text{sim}} = f_{\text{clk}} / \text{VCPL}$ [pdf:p9 Sec. 7.6.2]。通用 CPU 细粒度并行上限微模型（Listing 1）每周期将 $N$ 条指令分至 $P$ 线程并强制 2 次 arrive-await 栅栏，Model 1 用紧凑循环、Model 2 全展开引入 i-cache 压力 [pdf:p6–p7 Sec. 7.1]。
- **硬件平台**：Manticore 部署于 Alveo U200（225 核、475 MHz、18.45 MiB SRAM，800 块 URAM 中缓存占 4、单核占 2，上限 398 核，主机约 800 行 C++ XRT 运行时）[pdf:p5 Sec. 6] [pdf:p7 Sec. 7.2] [pdf:p9 Table 2] [pdf:p17 Table 7]。Verilator v5.006（`-O3`、关 timing）跑于 Core i7-9700K（8 核、4.6–4.9 GHz、14.5 MiB）、Xeon 8272CL（32 核、2.5–3.4 GHz、105.5 MiB）与 EPYC 7V73X（120 核、2.2–3.5 GHz、259.6 MiB）[pdf:p8–p9 Sec. 7.4, Table 2]。云成本按 Azure 小时价估算：D2 v3（$0.115/h）、D16 v4（$0.92/h）、HB120rs v3（$4.68/h）、NP10s（U250，$2.145/h）[pdf:p11 Table 5]。

### 核心量化结果表

**表 A：225 核 Manticore（475 MHz）与 Verilator 性能及编译时间（Table 3 [pdf:p9] 与 Table 8 [pdf:p16]）**

|基准|指令(k)/周期|i7 S/MT (kHz)|EPYC S/MT (kHz)|Manticore (kHz)|对i7 ×S/×MT|对EPYC ×S/×MT|编译 M/V-MT|
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|vta|169/1M|41.3/160.2|32.1/146.9|278.1|6.7/1.7|8.7/1.9|15m29s/26s|
|mc|148/1M|33.9/127.2|29.7/120.8|423.0|12.5/3.3|14.2/3.5|12m57s/16s|
|noc|88/1M|41.4/80.5|32.4/106.0|293.6|7.1/3.6|9.1/2.8|15m14s/36s|
|mm|74/1M|43.9/83.0|31.6/95.2|567.5|12.9/6.8|18.0/6.0|8m38s/2m55s|
|rv32r|43/1M|96.6/141.8|109.2/162.7|221.0|2.3/1.6|2.0/1.4|5m57s/29s|
|cgra|38/1M|152.0/146.2|126.0/167.8|421.5|2.8/2.9|3.3/2.5|7m48s/37s|
|bc|20/2M|599.0/354.4|550.2/370.6|1562|2.6/4.4|2.8/4.2|2m23s/27s|
|blur|12/5M|726.7/362.0|430.5/406.9|1015|1.4/2.8|2.4/2.5|42s/15s|
|jpeg|3/1B|4246/700.7|3627/1239|214.2|0.05/0.31|0.06/0.17|16s/3s|
|Geomean|—|×self 1.19|×self 1.60|—|2.75/2.38|3.35/2.07|—|

注：相对 Xeon（×self 0.79）几何平均加速比 3.37×（S）与 4.16×（MT）[pdf:p9 Table 3]。9 基准中 8 项胜出，仅串行霍夫曼查表受限的 jpeg 落败（并行仅提速约 17%）[pdf:p9 Sec. 7.6.2]。

**表 B：FPGA 频率、资源、消融与云耗时（Table 1 [pdf:p7]、Table 4/Fig. 8–9 [pdf:p10]、Fig. 10/Table 6 [pdf:p11]、Table 7 [pdf:p17]）**

| 维度 | 核心量化值 |
| :--- | :--- |
| **U200 主频（Auto/Guided）** | 8×8: 500/—；10×10: 485/—；12×12: 480/500；15×15: 395/475；16×16: 180/450 MHz |
| **单核资源（U200）** | LUT 545 (0.05%)、LUTRAM 128 (0.02%)、FF 1358 (0.05%)、BRAM 4 (0.19%)、URAM 2 (0.21%)、DSP 1 (0.01%)、SRL 102 (0.02%) |
| **通信感知划分（B vs L）** | Send 减 28.0%（vta）至 94.1%（jpeg）；除 vta 外 VCPL 更低且核数更少（jpeg 4 核、rv32r 56 核） |
| **CFU 收益** | 全核非 NOp 指令减 2.9%（vta）至 17.8%（bc），但各基准端到端 VCPL 降幅均 <10% |
| **全局停顿（1×1, 500 MHz）** | 16Mi Vcycles 下 64 KiB 命中率均 99.99%；512 KiB 时 FIFO 96.87%、随机 RAM 62.49% 且停顿大增 |
| **10B 周期云耗时** | NP10s 全部 1.78–12.97 h；D2 最长 104.52 h（mc），D16 66.97 h（noc），HB120rs 29.17 h（mm） |

### 原稿口径微差注记
- 单核占比：正文写 `<0.021%` [pdf:p7 Sec. 7.2]，附录表实测 URAM 为 `0.21%`（BRAM `0.19%`）[pdf:p17 Table 7]。
- 片上容量：ISA 称 scratchpad 上限 `128KiB` [pdf:p3 Sec. 4.2]，微架构写单 URAM `36 KiB` 重塑为 `16384×16`（32 KiB）[pdf:p4 Sec. 5.1]，框图标注指令/暂存器均 `32KiB` [pdf:p18 Fig. 15]；平台表列 U200 SRAM `18.45 MiB` [pdf:p9 Table 2]，§8 述及约 `14.4 MiB` [pdf:p12 Sec. 8]。
- 其他：§7.9 写 `D2 v4`、Table 5 写 `D2 v3` [pdf:p11]；§9.2 称速率超 `115 kHz` [pdf:p12]，Table 3 最低实测为 `214.2 kHz` [pdf:p9]。

## 3. 视觉与证据地图（逐页回查索引）

|页|章节与图/表/代码|核心内容与直看场景|
|:---:|:---|:---|
|[pdf:p1]|题名、Abstract、§1|6 作者、ASPLOS '23、DOI 与摘要结论|
|[pdf:p2]|§1–§2、Fig. 1|6 项贡献、全周期 vs 事件驱动、网表转 DAG 示意|
|[pdf:p3]|§3–§4、Fig. 2|Static BSP 时序图（compile-time barrier）、确定性原则与 ISA|
|[pdf:p4]|§5.1–§5.3、Fig. 3|6 核 2D Torus 双时钟域框图、14 级流水线与 FPGA 原语映射|
|[pdf:p5]|§5.3、§6–§6.1、Fig. 4|零延迟时钟门控、9 步编译流程框图、DAG 拆分合并策略|
|[pdf:p6]|§6.1–§6.3、§7.1、Listing 1|MFFC＋MILP 综合、列表调度、CPU 并行上限微模型|
|[pdf:p7]|§7.1.2–§7.3、Table 1|Model 1/2 讨论、10–25× 差距估算、U200 主频表与 398 核上限|
|[pdf:p8]|Fig. 5（含表）、§7.3–§7.5|i7/EPYC 1.7K–3.5M 速率曲线与加速比表、9 基准规格|
|[pdf:p9]|Fig. 6、Table 2–3、§7.6|EPYC 扩展图、4 平台参数表、Manticore vs Verilator 主性能表|
|[pdf:p10]|Fig. 7–9、§7.7–§7.8.1、Table 4|1–324 核 VCPL 预测、FIFO/RAM 停顿图、划分 B vs L 消融|
|[pdf:p11]|Fig. 10、§7.8.2–§7.9、Table 5–6|CFU 指令/VCPL 收益图、Azure 单价与 1B/10B 耗时费用表|
|[pdf:p12]|§8、§9.1–§9.3|单时钟/SV/波形/SRAM 局限、与 FireSim/GPU/Nexus/DyVe/ESSENT 对比|
|[pdf:p13]|§9.3–§10、Ref. [1]–[24]|与 Cuttlesim/Raw/Groq 对比、结论与前半参考文献|
|[pdf:p14]|Ref. [25]–[60]|后半参考文献（Hoplite/FireSim/Verilator/Yosys/BSP 等）|
|[pdf:p15]|Appendix §A.1–§A.5|`SET` 转换、Bootloader 倒计时、`$display` 异常、三 SLR 布局|
|[pdf:p16]|Listing 2–3、Table 8、Fig. 11/13|Verilog 转汇编、9 基准图规模与编译时间表、阶段占比、Xeon 扩展|
|[pdf:p17]|Fig. 14（含表）、Fig. 12、Table 7|Model 1/2 加速比与速率区间表、i7 扩展、单核 U200 资源表|
|[pdf:p18]|Fig. 15（整页框图）|单核微架构全图（32KiB 指令/暂存器、2Ki×17 寄存器堆、ALU/CFU）|
|[pdf:p19]|Fig. 16（整页版图）|U200 12×12/15×15/16×16 Auto vs Guided Vivado die-shot 对比|
