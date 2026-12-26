# EagerlyElastic: Correct-by-Construction Eager Execution in Dynamically-Scheduled HLS

**作者**：Shun Katsumi*, Emmet Murphy*, Lana Josipović
**出处**：Proceedings of the 2026 ACM/SIGDA International Symposium on Field Programmable Gate Arrays (FPGA '26), pp. 103–113
**年份**：2026
**DOI**：10.1145/3748173.3779196
**Zotero key**：VUIJ38A8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
动态调度 HLS 生成的弹性电路（elastic circuits）依靠握手协议自适应控制流与访存依赖，但条件分支仍是数据路径延迟与循环流水重入的关键瓶颈 [pdf:p2 Abstract] [pdf:p4 Sec. 2.1]。处理器急切执行（eager execution）需复制整条流水线，代价过高；既有弹性电路值预测方案引入带标签令牌（tagged tokens）及自定义未验证的预测、状态保存与回滚单元，既难验证边缘情况，又破坏自动缓冲兼容性，并导致显著 LUT 开销与频率退化 [pdf:p2 Sec. 1] [pdf:p5 Sec. 3.3]。

### 方法机制
EagerlyElastic 利用高性能弹性电路原本采用的门控函数提交式（commit-based）控制流（Fork 与互斥 Suppressor 实现发散分支，Mux 实现汇合控制流），仅通过局部电路重写下移抑制器并微调既有控制单元，在不复制计算单元、不增自定义单元、不引入带标签令牌的前提下启用急切执行 [pdf:p3 Fig. 1] [pdf:p4 Sec. 2.1–2.2] [pdf:p5 Sec. 3.2]。

1. **离线形式验证（构造即正确）**：每条重写规则含初始子电路、输入到达约束上下文（context）与变换后子电路；以手写 SMV 离线在 ElasticMiter 下经符号模型检验一次性证明等价性，综合期复用即可保证全局正确 [pdf:p6 Sec. 3.5] [pdf:p9 Sec. 6]。
2. **8 条核心重写规则**：
   - **Rewrite A（直通与发散分支）**：将抑制器下移越过无副作用、单令牌进出的单元（算术、逻辑、Fork 及兼容 Load），使条件分支双侧并行急切执行并在 Store 前提交或丢弃；遇嵌套分支时抑制器穿过 Fork 汇聚至底部 [pdf:p6–p7 Sec. 4.1–4.2, Fig. 3]。
   - **Rewrite B 与 C（汇合 Mux）**：不复制下游计算单元而令多路急切执行顺序穿过 Mux。Rewrite B 用交替布尔环路（Init. F、NOT、Mux、Fork）彻底解除选择端依赖，双侧均继续急切；Rewrite C 仅令一侧（A）绕过选择端提前穿过，另一侧（B）仍等条件为 False 且在下游抑制器配 True 常量永不抑制 [pdf:p6 Fig. 3] [pdf:p7–p8 Sec. 4.3]。
   - **Rewrite D（可无限重施的循环急切重入）**：启动及每次循环退出（C 为 False）时放行 1 个令牌跳过选择端提前重入循环；抑制器经 Rewrite A 穿过循环体回到循环头后，初始子电路重现，故可无限重施，每施一次提前启动迭代数加 1，直至消除分支瓶颈 [pdf:p7 Fig. 4] [pdf:p8 Sec. 4.4]。
   - **Rewrite E、F、G、H（复杂汇合）**：正文说明 E、F 预处理多出口循环抑制器以匹配 Rewrite D，G、H 使急切执行穿过循环内嵌或串联 if 语句（H 用于已施 Rewrite B 处替代 G） [pdf:p8 Sec. 4.5, Fig. 5] [pdf:p9 Sec. 5]。另有未详述的辅助重写，用于合并重复控制逻辑与底部抑制器 [pdf:p9 Sec. 4.6]。
3. **在线流程与参数选择**：作为 MLIR pass 集成于开源动态 HLS 编译器 Dynamatic [pdf:p9 Sec. 6]。默认 `Eager` 序列最大化急切执行，循环重入次数 $n$ 借用既有弹性电路吞吐率分析对比打破分支依赖前后的吞吐率自动确定；另在部分算例展示以 C 替 B 的 `Custom` 序列 [pdf:p9–p10 Sec. 5, 7.1]。

### 精确边界条件
- **已验证范围**：8 条规则经 ElasticMiter 证毕（2.7–60.0 s） [pdf:p10 Table 2]；13 类基准（含展开版共 15 组）经 ModelSim 2020.1 软件协仿与 Vivado 2025.1（Kintex-7，7 ns）布局布线验证；Benchmark 6 在 AMD Zynq UltraScale+ ZU7EV 上板实测 [pdf:p10 Sec. 7.1]。首页附三枚 ACM 工件 V1.1 徽章，开源工件 DOI `10.5281/zenodo.17703725` [pdf:p2 Abstract]。
- **显式前置条件**：电路须采用抑制器与 Mux 的提交式弹性控制流，且匹配初始子电路及上下文约束；Rewrite A 不适用于 Store 与 Dynamatic 乱序 LSQ 对应的 Load [pdf:p5 Sec. 3.2] [pdf:p6–p7 Sec. 3.5, 4.1] [pdf:p8 Sec. 4.5]。
- **未涵盖或未报告**：默认序列不具汇流性，不跨入其他嵌套循环、不优化多入口循环，缺自动设计空间决策（如自动选 B 或 C） [pdf:p9 Sec. 5]；不加速非分支数据预测（如 Benchmark 9） [pdf:p10 Sec. 7.2]；未直接实测对比 Vivado HLS，未报告 Kintex-7 具体型号后缀、BRAM/URAM、ZU7EV 板级频率与功耗、MLIR 编译耗时及辅助重写详情 [pdf:p9 Sec. 4.6] [pdf:p10 Sec. 7.1] [pdf:p11 Table 3]。

## 2. 关键公式、实验配置与核心量化表

### 重写序列、吞吐率关系与规则约束
- **默认 `Eager` 序列**（`*` 重复至不可用，`|` 无优先级任选，$n$ 为循环急切重入次数；仅 Rewrite D 跨回边，故 $n$ 有限时必终止） [pdf:p9 Sec. 5]：
  $$A^*\;E^*F^*\;(D(A\mid G)^*)^n\;(B(A\mid G\mid H)^*)^*$$
- **吞吐率放大**：分支瓶颈未消除前，重入 $n$ 次使循环吞吐率增至 $(n+1)$ 倍（Fig. 2 中 Circuit 2A/2B/2C 为 0.25/0.5/0.75）；消除后增 $n$ 无增益，嵌套循环反而变慢 [pdf:p4 Fig. 2] [pdf:p11 Sec. 7.2, Fig. 7]。
- **8 条规则上下文与 ElasticMiter 证明耗时（Table 2）** [pdf:p6 Fig. 3] [pdf:p8 Fig. 5] [pdf:p10 Table 2]：A（`#A==#B==#C`，无副作用单进单出，6.1 s）、B（`#A==#B==#C`，双侧过 Mux，22.0 s）、C（`#A==#C` 且 `#B==#(C==False)`，单侧过 Mux，26.4 s）、D（同 C 约束，循环重入，17.0 s）、E（`#A==#B`，3.0 s）、F（`#A==#C`，2.7 s）、G（`#A==#B==#C==#D`，过非急切 Mux，5.3 s）、H（`#A==#B==#C`，过已急切 Mux，60.0 s）。

### 实验配置与核心量化结果
基线为 Dynamatic 标准弹性电路 `Stand.` [7] 与值预测 `Pred.` [14]（手动定插点、最近值预测及 FIFO 大小；公开版不支持多点预测，缺 1b、7、8a、8b、13 项）；功耗为仿真向量驱动综合后估算，其余为布局布线后值 [pdf:p9–p10 Sec. 7.1–7.2]。摘要报告选定核上相对 `Stand.` 平均加速 3.2×，LUT 1.2×，FF 1.3× [pdf:p2 Abstract]；相对 `Pred.` 在全部可比核上 LUT 更少、动态功耗更低且实际加速更高，10 核中 7 核 FF 更少 [pdf:p10 Sec. 7.2]。下表摘录 Table 3 核心代表组（其余 4 组 Eager 相对 Stand. 加速：3. Fixed Point Dump 3.0×、4. Newton 1.5×、8a. Bisection 2.6×、11. If Float Bal. 1.4×；全 15 组明细见原表） [pdf:p11 Table 3]：

| 基准 | Stand. / Eager Time (µs) | Eager / Pred. 加速 | Stand. / Eager CP (ns) | Stand. / Eager LUT | Stand. / Eager FF | DSP | Stand. / Eager Power (mW) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1a. Single Loop | 12.1 / 3.0 | 4.0× / 3.5× | 4.8 / 5.9 | 295 / 417 | 294 / 392 | 3 | 9 / 9 |
| 1b. Single Loop 160× | 171.3 / 43.0 | 4.0× / — | 8.2 / 8.7 | 47747 / 67916 | 44591 / 58448 | 480 | 361 / 504 |
| 2. Nested Loop | 27.7 / 7.4 | 3.8× / 2.6× | 5.4 / 6.5 | 384 / 637 | 338 / 650 | 3 | 12 / 18 |
| 5. Subdiagonal | 9.4 / 0.9 | 10.4× / 8.5× | 6.6 / 7.4 | 1015 / 1770 | 865 / 1530 | 2 | 14 / 39 |
| 6. Golden Ratio | 165.3 / 129.0 | 1.3× / 0.9× | 9.0 / 9.9 | 3155 / 3232 | 3031 / 3059 | 4 | 54 / 72 |
| 7. Collision | 38.3 / 6.4 | 6.0× / — | 6.4 / 6.4 | 441 / 628 | 390 / 642 | 6 | 16 / 23 |
| 8b. Bisection 16× | 108.7 / 58.2 | 1.9× / — | 14.8 / 12.2 | 88786 / 87063 | 83698 / 83268 | 224 | 513 / 472 |
| 9. Sparse | 29.4 / 29.6 | 1.0× / 0.9× | 6.4 / 6.4 | 871 / 906 | 701 / 734 | 2 | 24 / 25 |
| 10. Sparse Transf. | 19.3 / 10.6 | 1.8× / 1.1× | 6.8 / 7.0 | 1072 / 1304 | 982 / 1558 | 2 | 21 / 34 |
| 12. If Float Unbal. | 21.7 / 13.9 (Custom 12.1) | 1.6× (1.8×) / 1.4× | 7.8 / 8.1 (7.7) | 2071 / 2106 (2060) | 1989 / 1971 (1968) | 6 | 35 / 51 (52) |
| 13. KMP (10 str.) | 93.1 / 81.9 | 1.1× / — | 8.1 / 7.9 | 51710 / 49525 | 90311 / 77625 | 0 | 289 / 250 |

- **辅助实验与原稿微差**：Fig. 6 表明不加缓冲时重写本身随 $n$ 面积增幅极小，主要开销来自高性能缓冲；Fig. 7 给出 $n$ 扫描周期与 LUT 帕累托前沿 [pdf:p10–p11 Sec. 7.2, Fig. 6–7]。原稿微差：① Fig. 5 右下角框注写 `Rewrite F and Rewrite G` 用于多出口循环，而正文 Sec. 4.5、Sec. 5 序列 `E* F*` 与 Table 1（Benchmark 7、8）均将多出口对应至 E 与 F、G 与 H 对应无关 Mux [pdf:p8 Fig. 5, Sec. 4.5] [pdf:p9 Sec. 5] [pdf:p10 Table 1]；② Sec. 6 将 ElasticMiter 误引为 `[8]`（实际为 `[9]`） [pdf:p9 Sec. 6] [pdf:p12 References]；③ Sec. 5 称仅在一个基准展示 `Custom`，Table 3 实际在 Benchmark 11（1.2×）与 12（1.8×）均列出 [pdf:p9 Sec. 5] [pdf:p11 Table 3]；④ 摘要 3.2×、1.2×、1.3× 未单列均值口径及是否排除 Benchmark 9 [pdf:p2 Abstract]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 印刷页 | 原文资产与章节 | 核心内容 | 建议直看场景 |
| --- | --- | --- | --- | --- |
| [pdf:p1] | 封面 | ETH Library 封面页 | 题名、作者、2026、ETH 链接、CC BY 4.0、ACM DOI | 核对版本来源与仓储元数据 |
| [pdf:p2] | 103 | 首页、Abstract、Sec. 1 | 正式题名、共同一作、FPGA '26 出处、3 枚 ACM 徽章、3.2× 摘要 | 核对题录、徽章与总体口径 |
| [pdf:p3] | 104 | Fig. 1、Sec. 1 尾 | if 语句（1A–1D）与 do-while（2A–2C）7 幅电路演化图 | 直观理解抑制器下移的急切形态 |
| [pdf:p4] | 105 | Fig. 2、Sec. 2.1–3.1 | Circuit 2A–2C 调度甘特图（吞吐率 0.25/0.5/0.75）与核心洞察 | 核查循环提前重入的时序因果 |
| [pdf:p5] | 106 | Sec. 3.1–3.4 开头 | 对比 If-Conversion、值预测 [14] 局限、弹性控制流与 SpecHLS | 查证与既有 HLS 推测工作边界 |
| [pdf:p6] | 107 | Fig. 3、Sec. 3.5、4.1 | Rewrite A–D 电路图与上下文；ElasticMiter 与 Rewrite A 边界 | 核对 A–D 精确连线与上下文 |
| [pdf:p7] | 108 | Fig. 4、Sec. 4.1–4.3 | Rewrite D 与 A 交替作用于循环头 4 步图；LSQ 限制、B/C 机理 | 核查 D 无限重施与 LSQ 限制 |
| [pdf:p8] | 109 | Fig. 5、Sec. 4.4–4.5 | Rewrite E–H 电路图与上下文；重入细节与适用范围极限 | 核对 E–H 连线及 Fig. 5 字母微差 |
| [pdf:p9] | 110 | Sec. 4.6、5、6、7.1 | 辅助重写、默认重写序列公式、MLIR+Dynamatic 实现与基线 | 核对序列公式、终止性与 `Custom` |
| [pdf:p10] | 111 | Table 1、2、Sec. 7.1–7.2 | 13 基准表、A–H 证明耗时表、Vivado/ZU7EV 配置与分析 | 核对基准特征、证明耗时与工具版 |
| [pdf:p11] | 112 | Table 3、Fig. 6、7、Sec. 8 | 15 组完整 QoR 表、缓冲归因折线、$n$ 扫描与帕累托图、结论 | 查证精确 QoR 数值与 $n$ 扫描趋势 |
| [pdf:p12] | 113 | References [1]–[41] | 41 篇完整参考文献 | 追查 ElasticMiter [9] 与 [14][15] |
