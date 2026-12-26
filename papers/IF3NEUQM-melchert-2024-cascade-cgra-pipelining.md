# Cascade: An Application Pipelining Toolkit for Coarse-Grained Reconfigurable Arrays

**作者**：Jackson Melchert, Yuchen Mei, Kalhan Koul, Qiaoyi Liu, Mark Horowitz, Priyanka Raina
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, Vol. 43, No. 10, pp. 3055–3067
**年份**：2024
**DOI**：10.1109/tcad.2024.3390542
**Zotero key**：IF3NEUQM
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
CGRA 需在编译期自动流水线化以达到高时钟频率，才能在性能与能效（EDP）上接近 ASIC [pdf:p1 Sec. I]。耦合式 CGRA 编译器将映射、调度、布局布线（PnR）与流水线化联合求解，搜索空间大、编译慢且难扩展 [pdf:p1 Sec. I]；解耦式编译器仅做与线延迟无关的 PnR 前流水线化，未计入 CGRA 较高的互连跳延迟（单开关盒 ~0.14 ns，PE 核 ≤0.8 ns，超 5 跳互连即成瓶颈）[pdf:p3 Sec. III] [pdf:p5–p6 Sec. V-C2]，而 PnR 后直接插寄存器会破坏调度并触发“调度—PnR”循环甚至不收敛 [pdf:p1 Sec. I] [pdf:p3 Sec. III]。

### 方法机制
Cascade 基于 AHA 解耦框架（含 archipelago、clockwork、MetaMapper、garnet、cgra_pnr 等子仓）构建端到端开源编译工具链 [pdf:p2 Footnote 1] [pdf:p6 Fig. 6]：

1. **自动时序建模与应用 STA**：扩展 Canal 枚举 PE/MEM 块内显著数据与时钟路径，由商用 STA（如 PrimeTime）在带寄生参数的布局后网表提取最坏延迟（区分块尺寸、方向与时钟偏斜）[pdf:p5 Sec. V-A, Fig. 5]，供自研 DAG 应用 STA 工具在 PnR 后数据流图求关键路径 [pdf:p5 Sec. V-B]。
2. **PnR 后流水线化与无循环增量重调度**：PnR 后用应用 STA 追踪关键路径，仅启用现有路由上未使用的开关盒（SB）可配置寄存器（四方向 16-bit 与 1-bit 轨道均有）打断长路径，不重跑 PnR，并用类 STA 周期遍历完成分支延迟匹配 [pdf:p3 Sec. III-A, Fig. 2]。首轮编译设全部计算延迟为 0，待 PnR 后确定实际计算核延迟与全局 flush 到达周期，仅增量更新 MEM 块控制器（地址/使能生成器）延迟寄存器与起始周期，保持映射与 PnR 不变 [pdf:p3–p4 Sec. III-B]。
3. **寄存器资源吸收**：针对非关键路径分支匹配寄存器，提出两项独立方法 [pdf:p4 Sec. IV]：(a) 将规约等核改为非平衡链式结构，将链式寄存器吸收进 MEM 块起始输出周期偏移 [pdf:p4 Fig. 3]；(b) 对无法吸收进 MEM 块的长链，每 $N=10$ 个一组将 PE 内寄存器堆配置为可变长移位寄存器 [pdf:p4 Fig. 4]。
4. **端到端流水线 Pass**：含计算流水线化（开启全部 PE 输入寄存器）[pdf:p5 Sec. V-C1]、广播树形流水线化 [pdf:p5–p6 Sec. V-C2, Fig. 7]、详细布局代价指数惩罚（$\alpha \in [1, 30]$）[pdf:p6 Sec. V-C3]、低展开度复制（局部无展开 PnR 再跨阵列复制）[pdf:p6 Sec. V-C4]，以及硬件可定制时的全局 flush 广播硬化（沿列硬连线并按行插寄存器）[pdf:p6–p7 Sec. V-C5, Fig. 8]。
5. **稀疏应用扩展**：针对 ready-valid 握手接口，在计算、广播与 PnR 后流水线化中以互连 FIFO 替代单寄存器，同步打断 data/ready/valid 三路路径（布局优化与低展开复制不变）[pdf:p6–p7 Sec. V-D]。

### 精确边界条件
- **已验证范围**：GF 12 nm 32×16 CGRA（384 PE + 128 MEM + 4 MB 缓存，上限 1 GHz）布局后 SDF 门级仿真 [pdf:p5 Sec. V-C1] [pdf:p7 Sec. VI, Fig. 9]；5 个密集应用、4 个稀疏应用（70% 稀疏度，Tensor TTV 扫 0%–99%）[pdf:p8–p9 Sec. VI-C–VI-D] 及同平台 ADRES/DRESC、HyCUBE-like、Plasticine-like 对比 [pdf:p9–p10 Sec. VI-E]。
- **显式前置条件**：仅限静态配置互连（不含动态 NoC）[pdf:p10 Sec. VII-B]；需单周期多跳任意块互连、SB 可配置寄存器（稀疏需互连 FIFO）与 MEM 周期级调度可调 [pdf:p1 Sec. I] [pdf:p7 Sec. V-D]；寄存器吸收需寄存器堆，广播硬化需硬件可变权 [pdf:p4 Sec. IV] [pdf:p6 Sec. V-C5]。
- **本文未涵盖或未报告**：无流片实测；未单列 SB 寄存器、FIFO 与硬化 flush 面积开销；未报告稀疏应用与 SOTA 基线编译时间；未测大于 512 块阵列；未涵盖动态互连与不可静态调度控制流密集应用。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **STA 到达时间** [pdf:p3 Eq. (1)]：$\text{arrival}[N] = \text{delay}[N] + \max(\text{arrival}[\text{predecessors}[N]])$，寄存器等打断节点置 0，逆拓扑遍历 DAG 求关键路径 [pdf:p2–p3 Sec. II-D]。
- **详细布局代价** [pdf:p6 Eq. (2)]：$\text{Cost}_{\text{net}} = (\text{HPWL}_{\text{net}})^{\alpha}$，全局布局用共轭梯度最小化总 HPWL，详细布局退火阶段遍历 $\alpha \in [1, 30]$ 惩罚长线 [pdf:p6 Sec. V-C3]。
- **硬件与仿真配置**：GF 12 nm 工艺 32×16 阵列（384 PE，6 入 2 出，核延迟 ≤0.8 ns；128 MEM，6 入 6 出；单 SB 跳延迟 ~0.14 ns；4 MB 全局缓存；最高 1 GHz）[pdf:p5 Sec. V-C1–V-C2] [pdf:p7 Fig. 9] [pdf:p9 Sec. VI-E]。SDF 门级仿真周期搜索粒度 0.05 ns，STA 在 >500 MHz 区间平均误差 13%（偏保守）[pdf:p7 Sec. VI-A, Fig. 9]。寄存器堆吸收 $N=10$ [pdf:p4 Sec. IV]。密集基准帧尺寸：Gaussian 6400×4800、Unsharp 1536×2560、Camera 2560×1920、Harris 1530×2554、ResNet-18 单层 conv5_x（均含硬化 flush）[pdf:p8 Sec. VI-C]；稀疏基准来自 SAM [7]，默认稀疏度 70% [pdf:p8 Sec. VI-D]。

### 核心量化表

**表 A：寄存器吸收（Fig. 10）与 5 个密集应用未流水线→Cascade 流水线化（Table I, Fig. 12–13）** [pdf:p7 Fig. 10] [pdf:p8 Table I, Fig. 12–13]

| 密集应用 | 寄存数：未流/吸前→吸后 | 频率 (MHz) | 时间 (ms/frame) | 功耗 (mW) | 编译 (s) | EDP 降幅 | 硬化 flush 再降时 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Gaussian | 10 / 114→38 | 103→610 | 22.6→3.66 | 156→841 | 1072→560 | -86% | -31% |
| Unsharp | 46 / 1006→117 | 66→606 | 21.4→1.75 | 139→1072 | 580→970 | -95% | -32% |
| Camera | 49 / 222→222 | 47→457 | 28.3→2.96 | 318→678 | 716→2549 | -98% | -53% |
| Harris | 32 / 147→97 | 30→571 | 70.6→1.90 | 85→614 | 555→805 | -99% | -41% |
| ResNet | 8 / 460→16 | 57→457 | 31.7→3.96 | 119→304 | 543→1122 | -96% | -56% |

注：寄存器吸收降幅 0%–97% [pdf:p7 Sec. VI-B]；软件流水线总降时 84%–97%（仅计算流水线降 35%–81%，PnR 期间/之后再降 48%–85%），EDP 降 86%–99%（平均 95%）[pdf:p8 Sec. VI-C, Fig. 11–12]。

**表 B：4 个稀疏应用仅计算流水线→全软件流水线（Table II, Fig. 16，70% 稀疏度）** [pdf:p9 Table II, Fig. 16]

| 稀疏应用 | 频率 (MHz) | 运行时间 ($\mu$s) | 功耗 (mW) | EDP 降幅 |
|---|---:|---:|---:|---:|
| Vector Elementwise Add | 305→870 | 0.77→0.28 | 187→410 | -72% |
| Matrix Elementwise Mul | 435→909 | 0.41→0.20 | 246→432 | -60% |
| Tensor MTTKRP | 300→625 | 34.9→14.3 | 194→333 | -71% |
| Tensor TTV | 260→833 | 10.0→3.87 | 170→394 | -81% |

注：仅评估布局优化与 PnR 后流水线化（广播与低展开无收益），运行时间降 52%–71%，EDP 降 60%–81%，相对加速比不随稀疏度（0%–99%）变化 [pdf:p8–p9 Sec. VI-D, Fig. 14–16]。

**表 C：SOTA 分类与同平台实测对比（Table III, Sec. VI-E, Fig. 17–18）** [pdf:p9–p10 Sec. VI-E] [pdf:p11 Table III]

| 编译器 / 架构 | 连接与流水线灵活性 | 原文规模 / 频率 | 同平台对比结论 |
|---|---|---|---|
| EPImap [6] / Nowatzki [20] / Zhao [25] | 仅邻接；穷尽流水线 | 16 / 16 / 64 块；未报告 | 仅分类对比，未同平台实测 |
| DRESC [17] (ADRES [18]) | 邻接+行列；穷尽流水线 | 64 块；100 MHz | 复杂多扇出/多端口块无法完成 PnR 与匹配 |
| HyCUBE [9] | 任意块；可配置寄存器 | 16 块；704 MHz | 扩至 32×16 时 Cascade 时间低 47%–95%、EDP 优 59%–85% |
| Sara [24] (Plasticine [21]) | 任意块；穷尽 FIFO | 420 块；1000 MHz | 稀疏时间在 10% 内，Cascade 省电 21%–36%；Split-FIFO 省电 13%–39% |
| Cascade（本文） | 任意块；可配置寄存器 | 512 块；450–1000 MHz | 兼顾高灵活性与 512 块大阵列扩展 |

### 原稿口径微差中性注记
- **密集加速倍数**：摘要/引言/结论称关键路径降 8–34×、EDP 降 7–190× [pdf:p1 Abstract] [pdf:p11 Sec. VIII]；Table I 实测 SDF 频率升 5.9×–19.0×、时间降 84%–97%（6.2×–37.2×），Fig. 12 标 EDP 降 86%–99% [pdf:p8 Table I, Fig. 12]。
- **稀疏对比基线**：摘要/引言/结论表述为相对“无流水线编译器”关键路径降 3–5.2×、EDP 降 2.5–5.2× [pdf:p1 Abstract] [pdf:p11 Sec. VIII]；Sec. VI-D 与 Table II 明确稀疏默认启用输入 FIFO 计算流水线且不可关闭，实测相对“仅计算流水线”频率升 2.08×–3.20×、时间降 52%–71%、EDP 降 60%–81%（2.5×–5.26×）[pdf:p8–p9 Sec. VI-D, Table II, Fig. 16]。
- **频率与功耗区间**：Table III 记 Cascade 频率 450–1000 MHz，Table I/II 实测为 457–909 MHz [pdf:p8 Table I] [pdf:p9 Table II] [pdf:p11 Table III]；Sec. VI-E 记 Cascade 较 Plasticine 省电 21%–36%，Split-FIFO 区间 13%–39%（下限低于 21%，对应 Fig. 18 Vector Element Add 约 0.87 柱高）[pdf:p10 Sec. VI-E, Fig. 18]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 印刷页 | 资产 | 内容与直看场景 |
|---|---:|---|---|
| [pdf:p1] | 3055 | Abstract, Sec. I | 元数据、动机、贡献 1–2 与摘要宣称口径 |
| [pdf:p2] | 3056 | Sec. I–II, Fig. 1, Fn. 1 | 子仓分工；Fig. 1 CGRA 拓扑与关键路径；编译与调度背景 |
| [pdf:p3] | 3057 | Eq. (1), Sec. III, Fig. 2 | Eq. (1) STA 递推；Fig. 2 Post-PnR 插寄存器与分支匹配 |
| [pdf:p4] | 3058 | Sec. III-B–V, Fig. 3–4 | 增量重调度；Fig. 3 MEM 吸收与 Fig. 4 寄存器堆移位吸收 |
| [pdf:p5] | 3059 | Sec. V-A–V-C2, Fig. 5 | Fig. 5 Canal+STA 时序建模流；PE(0.8 ns)/SB(0.14 ns)延迟 |
| [pdf:p6] | 3060 | Sec. V-C2–V-D, Eq. (2), Fig. 6–7 | Fig. 6 Cascade 编译流；Fig. 7 广播树；Eq. (2) HPWL 代价 |
| [pdf:p7] | 3061 | Sec. V-D–VI-B, Fig. 8–10 | Fig. 8 硬化 flush；Fig. 9 STA 散点与版图；Fig. 10 吸收柱值 |
| [pdf:p8] | 3062 | Sec. VI-C–D, Table I, Fig. 11–13 | **必看原图**（Table I 嵌入式表缺失文本）：密集实测、EDP 与硬化广播 |
| [pdf:p9] | 3063 | Sec. VI-D–E, Table II, Fig. 14–16 | **必看原图**（Table II 嵌入式表缺失文本）：稀疏实测、稀疏度曲线与 EDP |
| [pdf:p10] | 3064 | Sec. VI-E–VII-B, Fig. 17–18 | Fig. 17–18 与 HyCUBE/Plasticine/Split-FIFO 对比；互连分类 |
| [pdf:p11] | 3065 | Sec. VII-B–VIII, Table III, Fig. 19 | **必看原图**（Table III 嵌入式表缺失文本）：分类表、三角图与结论 |
| [pdf:p12] | 3066 | References [1]–[19] | 参考文献 [1]–[19]（纯文本页） |
| [pdf:p13] | 3067 | References [19]–[25], Bios | 参考文献 [19]–[25] 与作者简介（纯文本页） |
