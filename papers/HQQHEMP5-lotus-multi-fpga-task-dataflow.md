# Lotus: A Multi-FPGA Task Dataflow Architecture to Accelerate Cycle-Level Simulation

**作者**：Fares Elsabbagh, Joel S. Emer, Daniel Sanchez
**出处**：2026 ACM/IEEE 53rd Annual International Symposium on Computer Architecture (ISCA), pp. 1783–1796
**年份**：2026
**DOI**：10.1109/ISCA66397.2026.00129
**Zotero key**：HQQHEMP5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：多 FPGA 仿真器因空间映射和跨片逐周期延迟（数百 ns）仅跑数 MHz（单片 ~1/100 速），且编译耗时数天至数周、规模受片数限制并局限于 RTL [pdf:p1] [pdf:p3]。多核 CPU 仿真受同周期同步限制（RepCut 仅数十线程）；ASH（256 核仿真）与 Manticore（225 核单 FPGA）受动态图/投机状态或全局门控时钟限制难跨片扩展 [pdf:p1–p3]。

**方法机制**：
1. **时间映射与多 FPGA 架构**：电路编码为静态同步数据流（SDF）图（0/1 周期边对应导线/寄存器），每周期求值；多片独立 HBM FPGA 含多 Tile（RISC-V 核+私有 L2+Task Unit），以时间复用与异步 Token 掩盖跨片延迟 [pdf:p2–p4]。
2. **ISA、静态任务单元与存储**：RV32IM 新增 `stream_outputs`（≤2 输出）与 `finish_task`；任务静态映射到固定 Tile，Task Unit（Input/Dispatcher/Output）按 `taskId` 索引静态表（不溢出内存），以奇偶双版本重叠相邻周期；仅 Tile 内支持 DeNovo 共享内存（写通 L1+任务末自失效），跨 Tile 仅经 Token（≤2 值或顺序 Token）通信 [pdf:p4–p5] [pdf:p7]。
3. **优先级与选择性执行**：以 `taskId` 为静态优先级（越小越高），全流水化分层位图支持每周期入/出队 [pdf:p5–p6]。用 CMB 保守同步：4 级流水比对奇偶输入，无变化且无副作用/非空顺序 Token 时跳过并发 null Token；仅增 ~1% Tile 逻辑，Task Unit 逻辑较 ASH 省 17× [pdf:p3] [pdf:p6]。
4. **原型与编译**：8×U55C 跨 2 服务器经 QSFP28 1:4 光分支线建 7 链路全互联（200 ns、350 GB/s）；片内 4-Tile 汇聚共享 HBM 与 25×25 蝶形交换机，Aurora 配滑动窗口重传/流控；手工布局+RapidWright 复刻突破 Vivado 270 MHz/64 Tile 上限 [pdf:p6–p7]。C++ DSL（`In/Out/InOut`、`Partial*`、`Reg`/`Wire`）经五 Pass：PaToH 分层划分（同周期边同片、共享内存同 Tile）、通信分配（溢出内存+代码复用）、顺序边、优先级、粗化与时间展开；另含 RepCut CPU 后端与 Verilator 前端 [pdf:p8–p10]。

**精确边界与未报告项**：68-Tile STA 闭合于 340 MHz，比特流实测可跑 470 MHz，留 15% 余量以 400 MHz 评测 [pdf:p7]。Verilator 前端仅达仿真器 0.15×–0.21× [pdf:p10–p11]。未实测商业仿真器，用 FireAxe 2-FPGA 精确模式 800 kHz 外推至 10–60 片并按单 U55C 线性估片数（略去互连开销）[pdf:p10]。Multicore 路由高于 RTL，其余 DSL 基准按 RTL 手写 [pdf:p10]。各基准编译秒数（仅称“in seconds”）[pdf:p13]、结温/电压及商业机实测功耗未报告。

## 2. 关键公式、实验配置与核心量化表

- **示例与指标**：$y[n]=a\cdot x[n-1]+b\cdot y[n-1]$ [pdf:p2 Fig. 1]；单片加速比 = 相对仿真器加速比 × 缩片倍数；工作量缩减 = 选择性执行前后指令比 [pdf:p10]。
- **原型与配置**：8×U55C 共 544 Tiles、2,176 核（400 MHz，~900 GIPS，>200B tasks/s），$86K（FPGA $37K+互连 $1,200+服务器 $48K）[pdf:p2] [pdf:p6]。单片（Table I）：68 Tiles（4 核/Tile，4 级 RV32IM，4 KB L1 I/D）；16 GB HBM2（17 端口）；25×25 交换机+8×25 Gbps Aurora；128 KB 4 路 L2；Task Unit 1024 任务、8K 输入/输出表，上限 15 值/63 输出/255 输入 Token [pdf:p7]。CPU：双路 64 核 EPYC 7763（128 线程、2.45 GHz、1 TB），扫线程取优 [pdf:p6] [pdf:p10]。

### 单 FPGA 资源（Table II）[pdf:p7]
|组件|LUTs|Regs|BRAMs|URAMs|DSPs|
|---|---:|---:|---:|---:|---:|
|FPGA整片|860K(66%)|956K|1236(61%)|544(57%)|1092(12%)|
|Tile|9.3K|9.3K|24*|15*|16|
|Core(4/tile,单核)|1474|1027|2|—|4|
|L2/TU/Other|688/1914/801|1268/2249/1626|1.5/5.5/—|4/4/—|—|

*微差：[pdf:p7 Table II] Tile 行 24 BRAM/15 URAM 与子组件和（15/8）及 68-Tile 整片（1236/544=68×8）不符；[pdf:p10 Sec. VI] 引 FireAxe [42] 后将同引 [42] 写作 FireSim；[pdf:p13 Sec. VII-F] 8 FPGA 420 W 注 55 W/片（420/8=52.5 W）。*

### 基准规模与主结果（Table III–IV，kHz）[pdf:p9–p10]
|基准|Tasks/Edges/指令每周期|Lotus|CPU|Emu(片)|vsCPU|vsEmu|缩片|单片|
|---|---|---:|---:|---|---:|---:|---:|---:|
|NTT|11264/51200/381955|2474|493|800(60)|5.01×|3.09×|7.50×|23.20×|
|MatMult|33664/345856/1042365|1452|253|800(30)|5.72×|1.82×|3.75×|6.81×|
|Cores|24576/143360/374720|953|70|800(10)|13.56×|1.19×|1.25×|1.49×|
|Multicore|43008/382924/1131892|485|46|800(15)|10.42×|0.61×|1.88×|1.14×|
|**DSL gmean**|4 项几何平均|1135.84|142.37|800(22.80)|7.98×|1.42×|2.85×|4.05×|
|Vl-NTT|37234/126004/918596|116|4.3|800(60)|27.24×|0.15×|7.50×|1.09×|
|Vl-Chronos|42499/250389/2803555|165|2.9|800(11)|57.10×|0.21×|1.38×|0.28×|
|**Vl-gmean**|2 项几何平均|138.78|3.52|800(25.69)|39.44×|0.17×|3.21×|0.56×|

- **消融、扩展与功耗**：发射占比 NTT 52%、MatMult 45%、Cores 42%；选择性执行使 Multicore 降工作量 3.29×、空闲 60%、提速 2.31×，Cores 1.08×，NTT/MatMult 1.00× [pdf:p10–p11 Fig. 12]。1→8 片 MatMult 略超线性、Multicore 4 片后回落；规模 ×4 速降 ~4×，×1/4 提速 1.3×–3.8× [pdf:p11–p12 Fig. 13–14]。36×8 核（288 核/片、2:1 汇聚）使 NTT 达 3.2 MHz（+28%）、MatMult +6%，但降 Cores/Multicore [pdf:p12]。粗化+展开使 NTT(2×)/MatMult(4×) 提速 3.0×/3.4×，Cores(2×) +5% [pdf:p11–p12 Fig. 15]；Hier 较 Rand 提速 3.3×–10.3×，Multicore 较 Flat 跨片边 0.57%→0.49% 提速 1.7× [pdf:p12–p13 Fig. 16]；优先级在 Verilator 最高近 1.9× [pdf:p13 Fig. 17]。NTT 整机 1,050 W，8 FPGA 420 W [pdf:p13]。

## 3. 视觉与证据地图（逐页回查索引）

|页码|章节与图表|回查内容|
|---|---|---|
|[pdf:p1]|Abstract, Sec. I|指标摘要、仿真器瓶颈|
|[pdf:p2]|Sec. I–II-A, Fig. 1|贡献、ASH 差异、SDF 示例|
|[pdf:p3]|Sec. II-B–C|Verilator/RepCut/ASH/Manticore|
|[pdf:p4]|Sec. II-C, III-A, Fig. 2–3|架构总图、代码与新指令|
|[pdf:p5]|Sec. III-B–C, Fig. 4–5|Task Unit 流水、静态表、双版本|
|[pdf:p6]|Sec. III-C–D, IV, Fig. 6–7|分层位图、CMB、8-FPGA 实物|
|[pdf:p7]|Sec. IV–V, Fig. 8, Table I–II|布局、配置/资源表、340→400 MHz|
|[pdf:p8]|Sec. V-A–C, Fig. 9–10|DSL 代码、五 Pass、划分约束|
|[pdf:p9]|Sec. V-C–D, VI, Fig. 11, Table III|粗化展开、CPU 后端、基准规模|
|[pdf:p10]|Sec. VI–VII-A, Table IV, Fig. 12|主性能表、FireAxe 基线、周期分解|
|[pdf:p11]|Sec. VII-A–B, Fig. 13–15|多片扩展、规模缩放、粗化消融|
|[pdf:p12]|Sec. VII-B–E, Fig. 16|36×8 配置、Rand/Flat/Hier|
|[pdf:p13]|Sec. VII-E–F, VIII, Ack.|优先级消融、功耗与结论|
|[pdf:p14]|References [1]–[44]|44 篇引文溯源|
