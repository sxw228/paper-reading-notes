# PoCo: Extending Task-Parallel HLS Programming with Shared Multi-Producer Multi-Consumer Buffer Support

**作者**：Akhil Raj Baranwal, Zhenman Fang
**出处**：ACM Transactions on Reconfigurable Technology and Systems (TRETS), Vol. 18, No. 4, Article 53
**年份**：2025
**DOI**：10.1145/3771938
**Zotero key**：VW2EPBB4
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：33 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
现有任务并行 HLS 框架（TAPA、PASTA）仅支持点对点 SPSC 通道，无法为多任务提供共享片上存储视图 [pdf:p1–p5 Sec. 1–2.1]。MPMC 场景面临四类瓶颈 [pdf:p6–p11 Sec. 2.2]：(1) 多任务直连存储引发组合 MUX/deMUX 与静态 TDM，将任务与存储绑为大模块；按 SPSC 手动拆分需大量中间消费者与双向 FIFO（Shuffle 例需 4 消费者、16 数据 FIFO）[pdf:p6–p8 Fig. 2]；(2) 按峰值静态分配浪费存储，动态共享易致覆写与读写冒险 [pdf:p8–p9 Fig. 3]；(3) 常规双口 SPSC 在不均衡流水线下仅用约 50% 带宽 [pdf:p9–p10 Fig. 4]；(4) 大模块过载单槽或跨 SLR 降频，手动迁出缓冲引入延迟敏感路径 [pdf:p10–p11 Fig. 5]。

### 方法机制
PoCo 基于 PASTA 构建五层 MPMC 框架 [pdf:p22–p23 Fig. 16]：
1. **统一抽象与 API**：用户任务统称 transactor，经 TX/RX FIFO 端口接入共享池；控制头上限 24 bit（8-bit `xcxr`、8-bit `page`、4+4 bit `opcode`）[pdf:p11–p12 Fig. 6]。缓冲按块池（$N$）、页（$M$）、分区（$P$：block/cyclic/complete）、深度（$D$）组织 [pdf:p12–p14 Fig. 7]，以 `mpmcbuffer<...>` 声明并提供 `do_read`/`do_write`/`allocate`/`free` [pdf:p14–p15 Listings 1–3]。
2. **数据通路与页级互斥**：自由运行任务构成 `RQR→DRP→Ω-MIN→IHD/OHD→Ω-MIN→RSG` [pdf:p16–p18 Figs. 8–12]。RQR 分流控制/数据；DRP 添路由标签并向 RSG 发追踪元数据；4 个 $\Omega$-MIN 路由读写请求/响应；每块由 OHD（写）/IHD（读）管 $M$ 个单令牌（`sections=1`）SPSC 页，凭 FS/OS 令牌互斥 [pdf:p17–p18 Sec. 4.1.4]。transactor 切页前须显式释锁以破 Coffman“占有并等待”与“循环等待”死锁 [pdf:p19 Sec. 4.2]。RSG 按 `read>write>free>alloc` 回包，可合并读写追踪保序 [pdf:p17 Sec. 4.1.3]。
3. **动态页管理（CRP+PGM）**：据加速器数据块少小于 4 KiB，在静态片上池内按页动态分配索引 [pdf:p13 Sec. 3.2.3]。CRP 轮询且优先 `free`；PGM 用 $\lceil P/32\rceil$ 个 32-bit 位图配比较器、$4\times 2$ 优先编码器与 256 项查表实现 8 页簇 $O(1)$ 分配，支持跨任务释放；静态索引可裁剪 CRP/PGM [pdf:p19–p20 Fig. 13]。
4. **自动通道切换缓冲（LB/LS）**：RTL 级 Lane-Switch 监测 FS/OS 读脉冲，1 周期内用 T 触发器将双口 BRAM/URAM 切给持牌方吃满带宽；多分区同步切换成 LBB [pdf:p20–p21 Fig. 14]。
5. **源码变换与后端布局**：前端将阻塞 `do_read` 循环拆成并发 TX/RX 双循环掩盖内部延迟 [pdf:p23–p24 Fig. 17]。后端识别唯一含组合网线的 IHD+LBB 联合体，按片上 BRAM/URAM 列生成定制 Pblock 分散布局；将深页拆浅降级联高度，对高 $H$ 级联 URAM 设延迟 $H/2+2$ [pdf:p21–p24 Figs. 15–16]。

### 精确边界条件
- **已验证范围**：Vitis/Vitis HLS 2023.2、XRT 2023.2、PASTA v0.0.20240104.2，于 Alveo U50（双 SLR/4 槽）与 U280（三 SLR）获布线后结果 [pdf:p25–p28 Sec. 6]，含 3 项 SPSC 基准、U50 四维扫参（128-bit）、随机流量测试（$T,N\le 32$）与 3 项案例 [pdf:p25–p30 Sec. 6]。
- **显式前置条件**：(1) 仅管静态片上存储池索引，非片外虚存或缓存一致性 [pdf:p13 Sec. 3.2.3]；(2) 控制头上限 24 bit，页等大固定 [pdf:p12 Sec. 3.1]；(3) 死锁预防靠用户释锁规约，无硬件检测 [pdf:p19 Sec. 4.2]；(4) LB 固定 `sections=1`，单页不可并发读写 [pdf:p21 Sec. 4.4]；(5) 多口宽分区受限于跨 SLR LAGUNA 寄存器（$N=64,P=4$ 单口 1,216 bit 布线失败）[pdf:p26–p27 Sec. 6.2.3]；(6) $\Omega$-MIN 在 $A=1$ 极密单路径易冲突，原文建议改用专用 SPSC [pdf:p28 Sec. 6.3.2]。
- **未涵盖或未报告**：未报告功耗、能效、编译耗时及非 AMD 器件移植；案例未单列绝对运行时间/吞吐（仅 Shuffle 给较 PASTA 1.66× 加速比）[pdf:p29 Sec. 6.4.1]；PageRank 在 Table 4 未单列 LOC/接口数 [pdf:p30 Table 4]；广播与变长分配仅讨论未实测 [pdf:p24–p25 Sec. 5.3]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与口径注记
- **最小数据通路延迟** [pdf:p18 Eq. (1)]：$DP\_LATENCY = 3 + 2\lceil\log_2(\max(T,N))\rceil$ 周期（RQR/DRP/RSG 各 1 周期，两级 $\Omega$-MIN 各 $\lceil\log_2(\max(T,N))\rceil$ 周期；首响应后背靠背返回；Fig. 17 记 $L=DP\_DEPTH$ [pdf:p24 Fig. 17]；实板随跨槽流水与仲裁增长 [pdf:p27 Sec. 6.3.1]）。
- **最坏控制通路分配延迟** [pdf:p20 Eq. (2)]：$CP\_LATENCY = 5 + \lceil P/32\rceil$ 周期（有空闲页，PGM 占 $\lceil P/32\rceil+2$ 周期）[pdf:p19–p20 Sec. 4.3.2]。**符号注记**：Eq. (2) 中 $P$ 为总页数 [pdf:p19 Sec. 4.3.2]，而 Sec. 3.2.1/3.3/6.2 中 $P$ 为每页分区数、$M$ 为每块页数 [pdf:p12 Sec. 3.2.1]。
- **URAM 与端口位宽**：高 $H$ 级联 URAM 延迟 $H/2+2$ [pdf:p22 Sec. 4.5.2]。$N=64,P=4,D=1024$（128-bit）单口宽 `2×(128+24)×P=1,216 bit`（原稿将单页 $\log_2(1)$ 误印为 `log2(0)`）[pdf:p26 Sec. 6.2.3]。

### 实验要点（仅录原文精确值）
- **LB（U280 vs PASTA）** [pdf:p25 Sec. 6.1]：BRAM 降 3%（KMeans-8）、13%（Minimap-6）、50%（HiSpMV-8），均值 22% [pdf:p32 Sec. 8]（Fig. 18(a) 无标值）；8×64-bit 双口（1,024-bit）LS 占 98 LUTs、33 FFs。
- **布局与深页拆分（U50）** [pdf:p21–p22 Sec. 4.5]：4×4（60% 槽 BRAM，目标 333 MHz）同槽 290 vs 独立 305 MHz；2×4×128-bit（40% 槽 BRAM）由 2×8,192 改 8×2,048，主频 237→305 MHz、LUT 17.8%→19.5%（+1.7%）[pdf:p22 Fig. 15]；深 4,096（8 级联拆 $4\times 2$）提频约 1.3× [pdf:p26 Sec. 6.2.4]。
- **缩放与随机流量（U50，128-bit，400 MHz 目标）** [pdf:p25–p28 Sec. 6.2–6.3]：$M=1\text{–}16$ 均 FF 1.86%；$T=N=4$ 基准 LUT：RQR 32、DRP 21、RSG 581、RAX 1,356、WAX 1,259 [pdf:p27 Fig. 20(a)]；$T=64$ 时 DRP 增约 9×，仲裁网 LUT/FF 增至 19.53×/60.81×（总 FF 约 1%）[pdf:p26–p27 Fig. 20(c)]；随机流量（1,024 请求/transactor）$A=1$ 时有效带宽仍高静态调度约 20% [pdf:p28 Sec. 6.3.2]。

**表 A：案例布线后结果（原稿 Table 3）** [pdf:p29 Table 3]

| 应用(板卡) | 工具 | LUT% | FF% | BRAM% | URAM% | DSP% | MHz |
|---|---|---:|---:|---:|---:|---:|---:|
| Shuffle(U50) | Vitis 2023.2* | 25.81 | 16.76 | 63.43 | 0 | 15.75 | failed |
| Shuffle(U50) | TAPA [14] | 26.03 | 18.96 | 63.50 | 0 | 15.75 | 52 |
| Shuffle(U50) | PASTA [17] | 26.31 | 19.38 | 63.50 | 0 | 15.75 | 144 |
| Shuffle(U50) | PoCo | 29.10 | 20.04 | 63.50 | 0 | 15.75 | 218 |
| GraphTraversal(U280) | AutoBridge [15] | 25.83 | 13.07 | 64.49 | 2.08 | ~0 | 168† |
| GraphTraversal(U280) | PoCo | 26.16 | 14.87 | 64.49 | 2.08 | ~0 | 232 |
| PageRank(U280) | ReGraph [7] | 44.76 | 39.30 | 29.22 | 93.33 | ~0 | 214 |
| PageRank(U280) | PoCo | 57.92 | 45.66 | 32.40 | 93.33 | ~0 | 191‡ |

> 注：`*` 综合后结果。Shuffle 深 16,384（单 SLR 127% BRAM），PoCo 频率为 TAPA 4.2×、PASTA 1.5×，实测加速 1.66× [pdf:p29 Sec. 6.4.1]。GraphTraversal 16×256 页（`EarlyBlockPlacement`+`AggressiveExplore`）；`†` Table 3 记 168 MHz，正文与 Fig. 23(a) 记 169 MHz [pdf:p29–p30 Fig. 23]。PageRank 省 CRP/PGM，释锁最慢 12 周期；`‡` Table 3 记 191 MHz，正文记 193 MHz（低 ReGraph 21 MHz）[pdf:p29 Sec. 6.4.3]。

**表 B：编程便捷性（原稿 Table 4，矢量同型通道计 1 接口）** [pdf:p30 Table 4]

| 应用 | PASTA LOC | PoCo LOC | PASTA 接口 | PoCo 接口 |
|---|---:|---:|---:|---:|
| Bandwidth Testing | 1,097 | 160 | 12 | 2 |
| Shuffle | 1,571 | 649 | 22 | 14 |
| GraphTraversal | 1,364 | 454 | 47 | 15 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产与内容 | 建议直看 |
|---|---|---|
| [pdf:p1 Sec. 1] | 题名/摘要：出处与总指标 | 核题录口径 |
| [pdf:p2 Sec. 1] | HLS/TAPA/PASTA 与 SPSC 局限 | 查动机背景 |
| [pdf:p3 Sec. 1] | MPMC 四挑战与五层方案 | 速览框架 |
| [pdf:p4 Sec. 2.1] | 贡献与 PASTA 令牌机制 | 查 FS/OS |
| [pdf:p5 Fig. 1] | PASTA 通道与 U50 四槽 | 看 $2X$ 延迟 |
| [pdf:p6 Fig. 2] | Table 1 术语与 Shuffle 对比 | 看 16 FIFO |
| [pdf:p7 Sec. 2.2.1] | 组合 MUX 与静态 TDM | 查调度瓶颈 |
| [pdf:p8 Sec. 2.2.2] | transactor 与复用冲突 | 查互斥动机 |
| [pdf:p9 Fig. 3–4] | 动态偏移与双口 50% 空转 | 看时序图 |
| [pdf:p10 Fig. 5] | 多 SLR 布局与紫线敏感路径 | 看迁出风险 |
| [pdf:p11 Fig. 6] | 四挑战总结与 24-bit 端口 | 核 `rx/tx` |
| [pdf:p12 Sec. 3.2] | 四维布局与访问器层次 | 查寻址位宽 |
| [pdf:p13 Fig. 7] | 块池后端与 4 KiB 粒度 | 看 `sections=1` |
| [pdf:p14 Table 2] | Listing 1 模板声明与术语 | 缺码看图 |
| [pdf:p15 Listings 2–3] | T1/T2 的 API 用法代码 | 缺码查实参 |
| [pdf:p16 Fig. 8–9] | 顶层架构与 RQR 框图 | 看总览配色 |
| [pdf:p17 Fig. 10–11] | DRP 与 RSG 仲裁图 | 核 RSG 逻辑 |
| [pdf:p18 Eq. (1)] | Fig. 12 $\Omega$-MIN 与延迟式 | 核 Eq. (1) |
| [pdf:p19 Fig. 13] | 死锁规约、CRP 与 PGM | 看查表结构 |
| [pdf:p20 Eq. (2)] | Fig. 14 控制延迟与 LS 电路 | 核 Eq. (2)/LS |
| [pdf:p21 Sec. 4.5.1] | LS 时序与 290→305 MHz | 查布局收益 |
| [pdf:p22 Fig. 15] | 深/浅页关键路径与 URAM | 看白线/LUT |
| [pdf:p23 Fig. 16] | Listing 4 工具流与读循环 | 缺码看流程 |
| [pdf:p24 Fig. 17] | Listings 5–6 双循环与约束 | 核 Listing 6 |
| [pdf:p25 Fig. 18] | 环境、LB 柱图与深度缩放 | 看 SPSC 对比 |
| [pdf:p26 Fig. 19] | $M/P/N$ 缩放与跨 SLR 瓶颈 | 看 $N=64$ 缺口 |
| [pdf:p27 Fig. 20] | 组件 LUT 与仲裁倍率 | 核基准倍率 |
| [pdf:p28 Fig. 21–22] | 有效带宽与案例任务图 | 看静态基线 |
| [pdf:p29 Table 3] | 三案例布线结果与分析 | 核微差口径 |
| [pdf:p30 Table 4] | Fig. 23 热力图与 LOC 表 | 看热点/接口 |
| [pdf:p31 Sec. 7–8] | 相关工作与结论开篇 | 查文献定位 |
| [pdf:p32 Sec. 8] | 结论与 Refs [1–16] | 核收口口径 |
| [pdf:p33 Refs] | Refs [16–27] 与审稿日期 | 溯源文献 |
