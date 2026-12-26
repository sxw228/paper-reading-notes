# Unified Buffer: Compiling Image Processing and Machine Learning Applications to Push-Memory Accelerators

**作者**：Qiaoyi Liu, Jeff Setter, Dillon Huff, Maxwell Strange, Kathleen Feng, Mark Horowitz, Priyanka Raina, Fredrik Kjolstad
**出处**：ACM Transactions on Architecture and Code Optimization (TACO), Vol. 20, No. 2, Article 26
**年份**：2023
**DOI**：10.1145/3572908
**Zotero key**：BJA95GRI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：26 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
图像与机器学习加速器普遍使用分布式推式存储（push memories），由独立控制器按序推/收数据流而非缓存拉取 [pdf:p1–p3 Sec.1]。其占芯片面积与功耗大头（如 Eyeriss 面积 67%、EIE 93%）且定制程度高，传统编译器难以解耦数据流优化与多后端映射 [pdf:p2–p3 T1]。本文提出**统一缓冲（Unified Buffer, UB）**抽象及硬件原语 **PUB**，统一建模存储、地址生成与控制，将 Halide 编译至多类可重构后端 [pdf:p1–p4 Fig.2]。

### 方法机制
1. **UB 抽象（ISL 多面体模型）**：以端口外部行为定义存储，每端口含迭代域、访问映射与非停顿周期调度 [pdf:p5 Fig.3]。片内以门控周期计数器在外部访存/反压时冻结计数；映射至 ready-valid 缓冲（Buffet）时丢弃周期调度仅留地址模式；隐藏物理容量与布局以解耦前后端 [pdf:p4–p6 Sec.2] [pdf:p17 Sec.6.1]。
2. **PUB 硬件原语**：用单加法器、寄存器与多路器按循环增量递推替代乘法器生成仿射地址/调度 [pdf:p7–p8 Fig.5]；以 4-word 宽取单口 SRAM（512×64b）配聚合器（AGG，8–16 字串转并）与转置缓冲（TB，8–16 字，支持 4×4 转置与并转串）仿真 2 读 2 写，并在 AGG→SRAM 与 SRAM→TB（附 1 周期读延迟寄存器）共享调度器 [pdf:p8–p9 Fig.6]。
3. **三阶段 Halide 编译**：(a) **调度**：扩展 `hw_accelerate`/`stream_to_accelerator`/`store_at`/`compute_at`/`in`/`unroll` 指定分块、层级与展开；单存储限单更新，多更新转 SSA 并融合展开归约 [pdf:p4 Fig.2] [pdf:p10–p11 Sec.4.1]。(b) **缓冲提取**：按融合后最耗时级能否满占用自动选**模板流水线**（增量融合 + II=1 模调度生成行缓冲）或 **DNN 粗粒度流水线**（外层分块双缓冲 + 循环完美化/展平消冲刷）[pdf:p11–p13 Fig.7]。(c) **物理映射**：依次做移位寄存器（SR）优化、图论最优分体（失败则详尽分体）、宽取向量化、线性化、多瓦片链式拼接与层级映射，再经全局/详细 PnR 生成比特流 [pdf:p13–p15 Fig.8]。

### 精确边界条件
- **已验证范围**：9 个 Halide 基准（gaussian/harris/upsample/unsharp/camera/laplacian/resnet/mobilenet/gemm）[pdf:p15 T3]；5 类后端（PUB/DP+AG/DP+PEs/Buffet/FPGA BRAM+LUTs）[pdf:p17 T4]；16×32 CGRA（900 MHz）对比 Zynq UltraScale+ 7EV（200 MHz）及 Xeon 4214（2.2 GHz）[pdf:p16–p21 Sec.5–6]。
- **显式前置条件**：PUB 仅支持仿射索引与常量表（模板系数及只读 LUT，LUT 以普通 SRAM 接数据相关读地址）[pdf:p10–p11 T2]；分块/展开须用户 Halide 调度指定 [pdf:p9–p10 Sec.4]；片外依赖双缓冲 ready-valid 全局缓冲屏蔽主存变延迟 [pdf:p6–p16 Sec.2,5]；Buffet 要求全 PE 支持 ready-valid [pdf:p17–p18 Sec.6.1]；满吞吐需内步长 1 或 4×4 转置，最坏跨步降至 4 字/5 周期 [pdf:p9 Sec.3.2]。
- **未涵盖或未报告**：不支持非仿射读地址（`in(x*y)`）与数据相关写地址（`out(bin(x))+=1`），编译器报错 [pdf:p10–p11 T2]；无流片实测（CGRA 为 16-nm 综合 PnR 及门级仿真，FPGA 为 Vivado 报告）[pdf:p16 Sec.5]；未报主机传输耗时、编译开销与多芯片扩展；Fig. 14–15 不含 laplacian/gemm，未单列相对 CPU 的加速倍率 [pdf:p21–p22 Fig.14–15]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与配置
- **仿射递推**（初值 offset）[pdf:p7–p8 Sec.3.1]：$A_{i+1}=A_i+(\text{inc}_y?d_y:\text{inc}_x?d_x:0)$
- **模板约束**（式 1–2）[pdf:p12 Eq.1–2]：$Start(s)>End(p)\ (\forall p)$，$End(s)=Start(s)+L_{ld}+L_{st}+L_{comp}$
- **线性化与链式**（容量 $C$、偏移 $\vec{o}$）[pdf:p15 Sec.4.3]：$\text{MEM}[a_0,\dots,a_{N-1}]\to\text{MEM}[\sum a_i o_i]$，$TileID=\lfloor a/C\rfloor$，$PhysAddr=a\bmod C$
- **平台设置**：16×32 岛式 CGRA（384 个 16b 整数/浮点 PE + 128 个 32 kb MEM；DP 2048×16b，PUB 512×64b），连 16×256 kB（4 MB）双缓冲全局缓冲，Genus/Innovus 16-nm 综合 PnR 至 900 MHz（门级仿真提功耗）；FPGA 为 Zynq UltraScale+ 7EV（同源 C 经 Vitis HLS + Vivado 200 MHz）；CPU 为 Xeon 4214（2.2 GHz，16.5 MB 缓存），三平台同码校验输出 [pdf:p15–p21 Sec.5–6]。

### 核心量化表

**表 A：3×3 卷积下片上存储面积与能耗（Table 5）[pdf:p18 T5]**

| 存储实现 | 面积($\mu\text{m}^2$) | SRAM占比 | 能耗(pJ/次) | SRAM占比 | 口径与对比 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Buffet(文36) | 14.3k | 86% | 3.9 | 84% | 注脚3：不含 AG |
| DP+PEs(文2,29) | 31.1k | 40% | 4.8 | 70% | PE 做地址控制 |
| DP+AG(文21,38) | 16.7k | 74% | 3.6 | 92% | 较上行面积-46%/能耗-25% |
| **PUB(本文)** | **13.7k** | **42%** | **2.5** | **61%** | **较 DP+AG 面积-18%/能耗-31%** |

**表 B：MEM 数、周期（Table 6）与 SR 优化（Table 7）[pdf:p19 T6] [pdf:p21 T7]**

| 应用 | MEM(PUB/DP+AG/Buffet) | 周期(PUB/DP+AG/Buffet) | SR前→后MEM(省) | 增寄存器 |
| :--- | :---: | :---: | :---: | :---: |
| upsample | 1/2/2 | 16399/16383/16401 | 未单列 | — |
| gaussian | 1/2/6 | 4095/4095/4100 | 9→1(89%) | 6 |
| harris | 5/11/23 | 4095/4095/4139 | 67→5(93%) | 30 |
| unsharp | 未单列 | 未单列 | 66→6(91%) | 40 |
| camera | 未单列 | 未单列 | 158→25(84%) | 26 |
| resnet | 80/80/80 | 9807/8739/8751 | 136→81(40%) | 0(广播) |

- **整应用面积与消融**：9 应用下 PE 增计数器较未改 PE 省 **67%**，PUB 较 DP+优化 PE 平均总面积减 **2.2×**（SRAM -3.3×、控制器 -4.5×、计算 PE 不变）[pdf:p19 Fig.11]；ResNet 8 组层（8×8 通道）加循环完美化+展平较仅双缓冲升占用率约 **10%**，4-wide SP 因宽取填充较 1-wide DP 低约 **10%** [pdf:p20–p21 Fig.13]。
- **系统对比与微差**：7 应用 geomean 上 CGRA 较 FPGA 每像素时间快 **4.7×**、能效高 **3.5×**，时间优于 Xeon 4214（倍率未单列）[pdf:p1–p22 Fig.14–15]。微差：(1) resnet MEM 在 T6 为 80，T7 优化后为 81 [pdf:p19–p21 T6–7]；(2) Fig. 11 正文称“三种”架构，图绘 4 柱 [pdf:p19 Fig.11]；(3) Fig. 13 正文称比 3 版本并另述双口，图列 4 柱 [pdf:p20–p21 Fig.13]；(4) T3 列 9 应用，Fig. 14–15 仅 7 应用（无 laplacian/gemm）且 Fig. 15 upsample 缺 CPU 柱 [pdf:p15–p22 Fig.14–15]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与直看场景 |
| :--- | :--- | :--- |
| [pdf:p1 1] | 首页 | 元数据、共同一作、TACO 2023 与核心结论 |
| [pdf:p2 2] | Sec.1 | Pull vs Push 差异与分布式控制难点 |
| [pdf:p3 3] | T1,F1 | 5 加速器存储占比；CPU/CGRA 架构对比 |
| [pdf:p4 4] | F2,贡献 | brighten-blur 三步编译流与 PUB/SR 映射 |
| [pdf:p5 5] | F3,Sec.2 | 5 端口 UB 多面体规范（迭代域/访问/调度） |
| [pdf:p6 6] | Sec.2–3 | 非停顿计数、ready-valid 与 Buffet 退化 |
| [pdf:p7 7] | F4,Sec.3.1 | DP-SRAM 控制（ID/AG/SG）与单加法器递推 |
| [pdf:p8 8] | F5,F6 | 仿射优化、8×8 降采样例与 PUB 共享框图 |
| [pdf:p9 9] | Sec.3.2–4 | 4×4 转置注脚、4 字/5 周期最坏吞吐与 SG 共享 |
| [pdf:p10 10] | T2,Sec.4.1 | 5 类访存矩阵（原图含 $\sum_{i=0}^2$，文本漏符） |
| [pdf:p11 11] | Sec.4.1–4.2 | LUT 处理、多更新转 SSA 与两类流水特征 |
| [pdf:p12 12] | F7,Eq.1–2 | 模板融合与 DNN 粗粒度调度决策流及约束式 |
| [pdf:p13 13] | Sec.4.2–4.3 | 双缓冲、循环完美化/展平与物理映射三瓶颈 |
| [pdf:p14 14] | F8,Sec.4.3 | 物理映射四变换（SR/分体/向量化/链式） |
| [pdf:p15 15] | T3,Sec.5 | 9 基准清单、线性化/TileID 式与 FPGA 流程 |
| [pdf:p16 16] | F9,Sec.5–6 | 16×32 CGRA 与 PE 微架构、16-nm/200 MHz 配置 |
| [pdf:p17 17] | T4,F10 | 5 后端×4 编译器矩阵与多后端代码生成分叉图 |
| [pdf:p18 18] | T5,Sec.6.2 | 3×3 卷积 4 存储面积能耗（含 Buffet 注脚 3） |
| [pdf:p19 19] | T6,F11 | 4 应用 MEM/延迟表与 9 应用总面积分解柱图 |
| [pdf:p20 20] | F12,F13 | 5 应用 unroll 红区曲线与 ResNet 8 层消融 |
| [pdf:p21 21] | T7,Sec.6.4 | 5 应用 SR 节省表与 Xeon 4214 系统对比设置 |
| [pdf:p22 22] | F14,F15 | 7 应用能效与时间柱图（upsample 缺 CPU 柱） |
| [pdf:p23 23] | Sec.7–8 | 相关工作（Plasticine/SARA/HLS/DNN）与结论 |
| [pdf:p24 24] | Refs5–22 | 参考文献（Eyeriss/SODA/Clockwork/Exo 等） |
| [pdf:p25 25] | Refs23–42 | 参考文献（Halide/Buffets/Plasticine/Simba） |
| [pdf:p26 26] | Refs43–57 | 参考文献（ISL/AutoSA 等）与 2022 审稿时间线 |
