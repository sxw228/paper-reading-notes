# PASTA: Programming and Automation Support for Scalable Task-Parallel HLS Programs on Modern Multi-Die FPGAs

**作者**：Moazin Khatti, Xingyu Tian, Ahmad Sedigh Baroughi, Akhil Raj Baranwal, Yuze Chi, Licheng Guo, Jason Cong, Zhenman Fang
**出处**：ACM Transactions on Reconfigurable Technology and Systems (TRETS), Vol. 17, No. 3, Article 42（FCCM 2023 会议版 [30] 的期刊扩展版）
**年份**：2024
**DOI**：10.1145/3676849
**Zotero key**：93TE92M4
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：31 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多裸片 FPGA（如三 SLR 的 Alveo U280）跨裸片互连延时最高达同裸片中等连线 8 倍，且 DDR/PCIe 周边易拥塞，导致大 HLS 加速器降频或布线失败 [pdf:p2–p3 Sec. 1]。商用 HLS 预表征模型无法预知布局后网线延时；TAPA/AutoBridge [24, 25] 仅支持单向 FIFO 流，难覆盖依赖乒乓缓冲与 load-compute-store 的非流式加速器 [pdf:p3 Sec. 1]。

### 方法机制
PASTA 扩展 TAPA/AutoBridge（`https://github.com/sfu-HiAccel/pasta`），支持 FIFO 流与延迟不敏感缓冲通道并存；较 FCCM 2023 [30] 新增 BRAM S2P/T2P 自动择优、`using`/`buffers` API、前端解析/库详述、生产者读缓冲延时分析及默认同 slot 约束，与 HiSpMV/Minimap 评测 [pdf:p5 Sec. 1, Fig. 1]。
1. **缓冲通道 RTL**：由多核双端口存储模块（BRAM/URAM，支持按维 normal/complete/cyclic/block 分区与多 section 乒乓）及双令牌 FIFO（free/occupied sections FIFO）组成 [pdf:p9–p12 Fig. 4–5]。occupied FIFO 沿用 TAPA SRL FIFO；free FIFO 内置复位初始化 FSM、内部 FIFO 与 Relay，复位时屏蔽外部端口直至令牌写满再切 DONE 态，防重复调用阻塞 [pdf:p10–p11 Sec. 3.2.1]。接口仅用 Vitis 兼容的 ap_fifo/ap_memory，生成器按唯一配置去重产 Verilog [pdf:p4 Sec. 1]、[pdf:p12 Sec. 3.2.3]。BRAM 按读写分析择 S2P（单写单读，36/72 位省 2×）或 T2P；URAM 仅 T2P [pdf:p11 Sec. 3.2.2]、[pdf:p19–p20 Sec. 5.1]。
2. **前端 API 与解析**：提供 `buffer<T[...], n_sections, array_partition<...>, memcore<...>>`、`obuffer`/`ibuffer`、`acquire()` RAII `section`（出作用域自动还令牌）及 `using`/`buffers` [pdf:p12–p14 Listing 2–4]。软件仿真用 `base_buffer`/`base_buffers` 虚菱形继承加 `shared_ptr` 共享数据且禁 `ibuffer`/`obuffer` 互转 [pdf:p15–p16 Fig. 6–7]。HLS 端由 Clang/LLVM 8.0 递归遍历 AST 提任务图与 BufferConfig（特判 `ap_uint<N>` 与结构体累加位宽），注 ap_fifo/ap_memory/array_partition pragma，并以访存写 `volatile` 布尔量、令 sink FIFO 写依赖之构造伪依赖防重排 [pdf:p10 Sec. 3.1.1]、[pdf:p16–p18 Fig. 8–9]。
3. **后端布局与流水化**：Alveo U280 按 SLR 与 IO bank 划 6 slot（扣 Static Region/DDR），结合综合报告与存储模型，经两阶段 ILP 求解任务-slot 映射与跨槽路由 [pdf:p7–p8 Fig. 3]、[pdf:p19–p20 Sec. 5.1]。free FIFO 置生产侧（消费侧流水化），occupied FIFO 与存储核置消费侧（生产侧流水化）；FIFO 写侧流水化靠扩深并保原满阈值防溢；存储核生产侧加 l 级流水后若生产者亦读，改 ap_memory 的 latency pragma 并回指重编译 [pdf:p5 Fig. 1]、[pdf:p20–p22 Fig. 11–12]。为防生产者读缓冲致循环 II 变大（Case 2）或非流水循环延时倍增（Case 3），默认约束同 slot 并留开关可分离 [pdf:p21–p22 Sec. 5.2.3]。

### 精确边界条件
- **已验证范围**：Alveo U280（3 SLR+HBM）上 6 基准 32 个 PE 点（Rodinia HLS 四项与 HiSpMV/Minimap）经 Vivado P&R 与上板实测（SpMV 160 PEs 仅 PASTA 布通）；Pathfinder/SpMV 混用 FIFO 与缓冲，前 4 项计算受限、后 2 项访存受限 [pdf:p22–p26 Table 2]。
- **显式前置条件**：须手写静态粗粒度任务图与 Vitis HLS C++ 任务体；依赖 Clang/LLVM 8.0 及 TAPA/AutoBridge；不优化模块内高逻辑延时路径（如 NW 2 PEs ~220 MHz）[pdf:p6 Sec. 2.1]、[pdf:p16 Sec. 4.4.3]、[pdf:p26 Sec. 6.3]。
- **未涵盖/未报告**：未报 Vitis/Vivado 版本、ILP 求解器、主机规格、绝对耗时、功耗、LUTRAM 缓冲及第二块板卡实测；级联高度仅测 Minimap 单基准（未注 PE 数）且无明确规律 [pdf:p12 Sec. 4.1]、[pdf:p25–p27 Table 2–3]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
设维数 n、尺寸 D={d1..dn}、section 数 s、位宽 w，分区因子 f(i)∈{1(normal), d_i(complete), cyclicf(i), blockf(i)}（Eq. (2) 简写 f_i），核数 c=∏f_i，总条目 t=s∏d_i，单核深度 d_p=t/c=s∏(d_i/f_i) [pdf:p11 Eq. (1)–(2)]。单核需 ⌈d_p/D_p⌉×⌈w/W⌉ 物理 bank [pdf:p11 Sec. 3.2.2]、[pdf:p19 Sec. 5.1]：URAM（288 Kb，仅 T2P）固定 W=72, D_p=4,096，需 ⌈d_p/4,096⌉×⌈w/72⌉ [pdf:p19 Sec. 5.1.1]；BRAM（36 Kb，2×18K 或 1×36K，宽 1–72、深 512–32,768，S2P 36/72 位省 2×）按最小面积建模 [pdf:p19–p20 Table 1, Fig. 10]。生产侧加 l 级流水使写滞后 l、读等待增 2l 周期 [pdf:p21 Sec. 5.2.2]。

### 实验配置与基线
Alveo U280（3 SLR、HBM、6-slot）；除 SpMV 目标 235 MHz（保正确性）外其余 300 MHz；默认最大级联高度 16 [pdf:p12 Sec. 3.2.2]、[pdf:p25 Sec. 6.2]。基线：KNN/k-means/Pathfinder/NW 为纯 Vitis HLS；SpMV/Minimap 为 PASTA 关频率优化 [pdf:p25 Sec. 6.2]。512-bit MAXI 接单 HBM 于 225 MHz 满带宽 [35, 36]，SpMV/Minimap 预期增益按 225 MHz 折算 [pdf:p26 Sec. 6.4]。

### 核心量化结果（Alveo U280，Table 2 与子实验）
| 基准(通道/瓶颈) | PE 点 | Base/PASTA (MHz) | 频率增益(峰) | 实测增益 | 最高点 PASTA 资源(%) |
|---|---|---|---|---|---|
| KNN(Buf/计算) | 2..12(6) | 295→184(低181)/299→238 | 1.01–1.42×(10PE:183→259) | 1.01–1.40× | 12PE: LUT 57.93, BRAM 73.54, DSP 29.83 |
| k-means(Buf/计算) | 2..12(6) | 300→150/300→216 | 1.00–1.54×(8PE:177→273) | 1.01–1.55× | 12PE: LUT 58.56, FF 47.10, DSP 54.41 |
| Pathfinder(混/计算) | 2..12(6) | 258→174(低166)/265→237 | 1.03–1.47×(10PE:166→244) | 1.04–1.43× | 12PE: LUT 19.01, BRAM 57.47, DSP 0.04 |
| NW(Buf/计算) | 2..12(6) | 220→154/225→215 | 1.00–1.40×(12PE:154→215) | 1.00–1.42× | 12PE: LUT 33.80, BRAM 72.62, DSP 0.04 |
| SpMV(混/访存) | 32..160(5) | 235→119;160失/235→209 | 1.00–1.89×(128PE:119→225) | 1.00–1.81× | 160PE: LUT 47.65, BRAM 73.66, URAM 50.00 |
| Minimap(Buf/访存) | 4,6,7(3) | 207→177(低173)/254→234 | 1.23–1.35×(6PE:173→234) | 1.04–1.24× | 7PE: LUT 70.60, FF 39.19, BRAM 57.17 |

- **均值**：32 点均频 +25%（峰 +89%）、预期 +24%、实测 +22%；平均资源 >25% 的大点对应 +46%/+45%/+42% [pdf:p26–p27 Sec. 6.3–6.4]。预期与实测差：计算受限均 1%（峰 5%），访存受限均 6%（峰 9%，实测偏低）[pdf:p26 Sec. 6.4]。
- **资源/模型/开销/级联**：P&R 资源与基线均差 0.18%（峰 2.65%）[pdf:p27 Sec. 6.5]；240 组 BRAM 建模均差 0.35 bank，6 基准 100% 准 [pdf:p20 Sec. 5.1.3]；布局规划均耗 7 min（P&R 15–24 h），最大占比 SpMV-64PE 9%（30 min）[pdf:p27 Sec. 6.6]；Minimap 级联 1/2/3/4/5/16 对应 242.5/233.3/218.1/227.9/229.3/234 MHz [pdf:p27 Table 3]。
- **原稿微差**：(1) p26 称“32 design points on both boards”，但全文与 Table 2 仅 U280 单板 32 点（SpMV 160 PEs 基线布线失败）[pdf:p25–p26 Table 2]；(2) Listing 1–4 为嵌图（文本层空），且 Listing 1 声明 `store_c_stream` 传 `load_c_stream` [pdf:p6 Listing 1]，Listing 3/4 注释及 p14 写 `float[2][4]` 而声明为 `float[20][40]`，Listing 4 `obuffer_t`/`ibuffer_t` 右侧均写 `buffer<...>` [pdf:p13–p14 Listing 3–4]；(3) Fig. 12 文写路由 s1→s2→s4，图中 FS 经 slot 3、MC/OS 经 slot 2 [pdf:p22 Fig. 12]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产与内容 | 回查场景 |
|---|---|---|
| [pdf:p1] | 题名/作者/摘要/DOI（TRETS 2024） | 核出处署名 |
| [pdf:p2] | CCS/Sec. 1：多裸片与 SLR crossing（8×） | 查背景动机 |
| [pdf:p3] | Sec. 1：HLS 延时、TAPA 局限与五挑战 | 核立题挑战 |
| [pdf:p4] | Sec. 1：缓冲抽象、前后端概述与贡献(1) | 速览全貌 |
| [pdf:p5] | Fig. 1/Sec. 1–2：6 步流程与 FCCM 五增量 | 看流程回指 |
| [pdf:p6] | Fig. 2/Listing 1(图)/Sec. 2.1：向量加 | 核 invoke 码 |
| [pdf:p7] | Fig. 3/Sec. 2.2：U280 视图与 6-Slot 建模 | 核分槽坐标 |
| [pdf:p8] | Sec. 2.2.4–2.3：两阶段 ILP 与 RTL 拼接 | 查 ILP 输出 |
| [pdf:p9] | Fig. 4/Sec. 3–3.1.1：双 FIFO 令牌缓冲抽象 | 看乒乓流转 |
| [pdf:p10] | Fig. 5/Sec. 3.1.1–3.2.1：通道端口级框图 | 核端口信号 |
| [pdf:p11] | Eq. (1)–(2)/Sec. 3.2：复位 FSM 与核深公式 | 核公式原式 |
| [pdf:p12] | Listing 2(图)/Sec. 3.2.3–4.1：buffer 声明 | 核模板语法 |
| [pdf:p13] | Listing 3–4(图)/Sec. 4.1–4.2：RAII/buffers | 核 API 微差 |
| [pdf:p14] | Sec. 4.2–4.4：释令牌与 buffers 三种传参 | 查传参校验 |
| [pdf:p15] | Fig. 6/Sec. 4.4.1–4.4.2：软件仿真菱形继承 | 核 C++ 类图 |
| [pdf:p16] | Fig. 7–8/Sec. 4.4.2–4.4.3：buffers 与 AST | 看 AST 变换 |
| [pdf:p17] | Sec. 4.4.3–4.4.4：BufferConfig 六项提取 | 核位宽解析 |
| [pdf:p18] | Fig. 9/Sec. 4.4.4–5：HLS 结构体与伪依赖 | 核防重排法 |
| [pdf:p19] | Sec. 5.1–5.1.2：六元组、URAM/BRAM 建模 | 核存储公式 |
| [pdf:p20] | Table 1/Fig. 10/Sec. 5.1.3–5.2.2：BRAM 表 | 查表与误差 |
| [pdf:p21] | Fig. 11/Sec. 5.2.2–5.2.3：流水 2l/Case 1–3 | 核同槽策略 |
| [pdf:p22] | Fig. 12/Sec. 5.2.4–6.1：跨 slot 布局流水图 | 看 FS/OS/MC |
| [pdf:p23] | Fig. 13–14/Sec. 6.1(1)–(3)：六基准任务图 | 核基准拓扑 |
| [pdf:p24] | Fig. 15/Sec. 6.1(4)–(6)：32 点频率柱图 | 看扩缩趋势 |
| [pdf:p25] | Table 2/Sec. 6.2–6.3：32 点资源/频率主表 | 查单点数据 |
| [pdf:p26] | Sec. 6.3–6.4：执行时间、225 MHz 与均值 | 核 25%/46% |
| [pdf:p27] | Table 3/Sec. 6.5–7：级联表/0.18%/7 min | 查级联耗时 |
| [pdf:p28] | Sec. 7 Related Work：四类相关工作对比 | 查文献定位 |
| [pdf:p29] | Sec. 7–8/Ref [1]–[14]：结论与开源链接 | 核结论出处 |
| [pdf:p30] | Ref [15]–[33]（TAPA/AutoBridge/FCCM 23） | 追前序工作 |
| [pdf:p31] | Ref [34]–[47]（HiSpMV/HBM）与录用日期 | 追基准依据 |
