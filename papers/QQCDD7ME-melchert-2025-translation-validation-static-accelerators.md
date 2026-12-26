# Automated Translation Validation of a Compiler for Statically Scheduled Accelerators

**作者**：Jackson Melchert, Caleb Terrill, Aron Ricardo Perez-Lopez, Clark Barrett, Priyanka Raina
**出处**：Formal Methods in Computer-Aided Design (FMCAD) 2025（pp. 198–208）
**年份**：2025
**DOI**：10.34727/2025/isbn.978-3-85448-084-6_26
**Zotero key**：QQCDD7ME
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向静态调度粗粒度可重构阵列（CGRA）的加速器应用编译器包含多阶段异构降级流程（Halide 经数据流 IR、计算映射、存储映射、布局布线、流水化至比特流生成）[pdf:p1 Sec. I] [pdf:p3 Fig. 2]。传统 RTL 仿真覆盖率受限、速度慢且缺陷难以定位 [pdf:p1 Sec. I]。现有面向软件编译器或 HLS（由 C 生成 Verilog）的翻译验证无法直接复用：本文目标编译器将应用映射到既有硬件、以数据流图替代控制流图，且各阶段间存在调度与流水化引入的周期偏移 [pdf:p2 Sec. II]。

### 方法机制
本文以开源 AHA CGRA 编译器为案例 [pdf:p2 Sec. III-A]，提出全流程自动化形式化翻译验证框架，包含三项核心机制：

1. **全阶段统一 SMT 符号表示** [pdf:p3–p4 Sec. IV]：
   - **应用规范（Halide）**：Halide-to-Hardware 拆分计算核与循环嵌套。计算核目标为 CoreIR（语义基于 SMT-LIB），遍历数据流图生成位向量 SMT 项并将边转为等式；循环嵌套经新增 Halide 后端输出 Python 脚本，调用基于 smt-switch 的 Pono 构建符号迁移系统（STS）[pdf:p3 Sec. IV-A]。
   - **PE 数据流图**：处理单元（PE）由 PEak 描述，直接利用 PEak 的 SMT 形式化解释生成 STS 并为内部寄存器创建状态变量 [pdf:p3 Sec. IV-B]。
   - **PE 与 MEM 完全映射图**：流式存储单元（MEM）由 Lake 描述，先生成 Verilog 再由 Yosys 转 SMT-STS，按拓扑序拼接 PEak 与 Yosys 表示 [pdf:p4 Sec. IV-C]。
   - **布局布线（PnR）与流水化**：静态配置后的互连多路选择器（SB、CB、RMUX）等价于连线，编码为 SMT 等式；流水寄存器（REG）编码为单周期延迟状态迁移 [pdf:p4 Sec. IV-D]。
   - **配置后 CGRA Verilog**：未配置互连含组合逻辑环，Yosys 无法直接转换；先由 Yosys 展平化简 CGRA RTL 输出 Verilog，利用比特流地址映射将配置寄存器替换为常量，再重入 Yosys 做常量传播与化简并导出 SMT-STS [pdf:p4 Sec. IV-E]。

2. **结合静态调度的五阶段翻译验证** [pdf:p4–p5 Sec. V]：
   - 在相邻编译阶段间插入 5 项有界模型检测（BMC）等价性检查：计算映射、存储映射、布局布线、流水化与比特流生成验证 [pdf:p3 Fig. 2] [pdf:p4 Sec. V]。
   - 存储映射验证中，依据 Halide 调度顺序将无时序多维像素数组展平为一维并在 STS 内建查找表（LUT），结合输入输出展开因子约束周期流 [pdf:p5 Sec. V-B]。
   - 静态调度加速器在编译期即可确定确切延迟，故输出等价查询自动引入编译器给出的周期偏移 $l$ [pdf:p5 Sec. V-B–V-E]。

3. **带自动状态约束的符号起始状态** [pdf:p6 Sec. VI]：
   - 从复位态验证 64×64 图像块需展开 BMC 至少 4096 周期，引发状态爆炸与内存耗尽 [pdf:p6 Sec. VI] [pdf:p6 Sec. VII-A]。
   - 本文允许 BMC 从任意符号起始状态切分并行验证，并利用静态调度信息自动生成同步约束：强制各内存片周期计数器从同一符号初值起步，并将地址生成器、调度与维度计数器约束为统一缓冲区抽象下该周期的唯一有效值，从而排除不可达状态与伪反例 [pdf:p6 Sec. VI]。

### 精确边界条件
- **已验证范围**：在 AHA 编译器上针对 20 个基准（12 小测试 + 8 大应用）、64×64 像素 16 位输入块完成全部 5 阶段验证 [pdf:p6 Table I] [pdf:p6 Sec. VII]；在 fast corner 5 个阶段注入 11 类缺陷并全部检出 [pdf:p7–p8 Sec. VII-C1]；在开发超 6 年的 AHA 编译器中发现 7 处未知真实缺陷（PE 规范实现错配 1 处、ROM 写使能硬件配置缺陷 1 处、流水化重调度缺陷 5 处）[pdf:p8–p9 Sec. VII-C2]。
- **显式前置条件**：目标加速器须完全静态调度且编译期可提供精确数据流顺序与延迟 [pdf:p2 Sec. III-A] [pdf:p5 Sec. V-B] [pdf:p6 Sec. VI]；正确配置的 CGRA 互连无组合逻辑环 [pdf:p4 Sec. IV-E]；信任 Halide 编译器、Yosys、SMT 求解器及第 IV 节各 IR 至 SMT 转换本身的正确性 [pdf:p5–p6 Sec. V-E]；BMC 展开界须足以覆盖全部输出周期 [pdf:p6 Sec. V-E]。
- **本文未涵盖或未报告**：未涉及动态调度或数据依赖控制流加速器；未对翻译验证工具链本身做机械化健全性证明 [pdf:p5–p6 Sec. V-E]；未报告多线程并行扩展曲线或峰值内存具体字节数（仅报告关闭符号起始状态时超 252 GB 上限）[pdf:p6 Sec. VII-A]；未在正文列逐基准精确秒级耗时表（仅在文本给范围并在柱状图可视化）[pdf:p7 Sec. VII-B] [pdf:p7–p8 Fig. 3–7]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与形式化定义
- **符号迁移系统（STS）与有界模型检测（BMC）** [pdf:p2–p3 Sec. III-B]：
  - 系统定义：$\mathcal{S} := \langle X, I, T \rangle$，其中 $X$ 为有限状态变量集合，$I(X)$ 为初态 SMT 公式，$T(X, X')$ 为状态迁移关系，$X@n$ 表示第 $n$ 步变量拷贝。
  - 界为 $k$ 的 BMC 违例查询公式（可满足即存在长度为 $k$ 的反例）：
    $$I(X@0) \wedge \left(\bigwedge_{i=0}^{k-1} T(X@i, X@(i+1))\right) \wedge \neg P(X@k)$$
- **计算映射验证查询** [pdf:p4 Sec. V-A]：输入集 $\mathbf{I}_c$、输出集 $\mathbf{O}_c$ 及映射后对应信号 $i_m, o_m$。每步展开附加输入约束 $\forall i \in \mathbf{I}_c.\, i = i_m$，检验属性 $\exists o \in \mathbf{O}_c.\, o \neq o_m$（可满足即不等价；BMC 界由映射图输入到输出传播周期分析确定）。
- **存储映射验证查询** [pdf:p5 Sec. V-B]：循环嵌套多维数组输入集 $\mathbf{I}_h$、输出集 $\mathbf{O}_h$，输入与输出流展开因子 $u, v$，当前周期 $c$，编译期调度偏移 $l$。
  - 输入约束：$\forall j \in [0, u).\, \forall i \in \mathbf{I}_h.\, i[c \cdot u + j] = i_{m,j}^c$
  - 输出属性（按原文记法）：$\forall j \in [0, v).\, \exists o \in \mathbf{O}_h.\, o[c \cdot v + j] \neq o_{m,j}^{c+l}$
- **布局布线、流水化与比特流生成验证查询** [pdf:p5 Sec. V-C–V-E]：源端信号集 $\mathbf{I}_m, \mathbf{O}_m$ 与目标端对应信号 $i_p, o_p$，编译期偏移 $l$。
  - 输入约束：$\forall i \in \mathbf{I}_m.\, i^c = i_p^c$；输出属性：$\exists o \in \mathbf{O}_m.\, o^c \neq o_p^{c+l}$（流水化与比特流阶段沿用同式并替换为对应阶段变量）。

### 实验配置
- **基准与硬件**：20 个基准（Table I：12 小测试 1–8 PE、1 MEM、延迟 1–5 周期；8 大应用 2–63 PE、1–12 MEM、延迟 3–464 周期），64×64、16 位输入块，16×32 CGRA [pdf:p6 Table I] [pdf:p6 Sec. VII]。
- **求解与算力**：Pono 模型检测器 + Boolector 后端；32 核 2.5 GHz Intel CPU、252 GB 内存 [pdf:p6 Sec. VII]。
- **符号表示规模**：20 基准 SMT 规模从数行至约 200,000 行；最简应用 conv_1_2 的计算核为数行、循环嵌套 61 行、PE 与 MEM 映射 1,284 行、PnR 与流水化 1,265 行、CGRA Verilog 为 4,598 行 [pdf:p10–p11 Appendix]。

### 核心量化表

| 评估维度 | 阶段或测试对象 | 核心定量结果（源稿原文报告值） | 证据定位 |
|---|---|---|---|
| 起始状态消融 | 存储映射、PnR、流水化、比特流 | 关闭时即便最简应用亦超 252 GB 内存失败；启用后 20 基准全通过 | [pdf:p6 Sec. VII-A] |
| 验证耗时 | 计算映射验证 | 全部基准：1–20 秒 | [pdf:p7 Sec. VII-B1] [pdf:p7 Fig. 3] |
| 验证耗时 | 存储映射验证 | 小测试：1–3 分钟；大应用：2–375 分钟 | [pdf:p7 Sec. VII-B2] [pdf:p7 Fig. 4] |
| 验证耗时 | 布局布线验证 | 小测试：约 1 分钟；大应用：1–108 分钟 | [pdf:p7 Sec. VII-B3] [pdf:p7 Fig. 5] |
| 验证耗时 | 流水化验证 | 小测试：1 分钟；大应用：1–61 分钟 | [pdf:p7 Sec. VII-B4] [pdf:p7 Fig. 6] |
| 验证耗时 | 比特流生成验证 | 小测试：8–9 分钟；大应用：9–159 分钟（Yosys 符号化主导） | [pdf:p7 Sec. VII-B5] [pdf:p8 Fig. 7] |
| 注入缺陷（fast corner） | 计算映射（无验证编译 3 分钟） | 算子错配 49 秒；PE 三输入加法进位卡 0 为 35 秒；PE 延迟误设 0 为 81 秒 | [pdf:p8 Sec. VII-C1] |
| 注入缺陷（fast corner） | 存储映射（无验证编译 2 分钟） | 静态调度早启 1 周期 3 分 12 秒；地址计数器 5 位缩 4 位溢出 3 分钟 | [pdf:p8 Sec. VII-C1] |
| 注入缺陷（fast corner） | 布局布线（无验证编译 2 分钟） | 组合通路误插 1 周期寄存器 5 分 50 秒；CB 配置路由错轨 5 分 55 秒 | [pdf:p8 Sec. VII-C1] |
| 注入缺陷（fast corner） | 流水化（无验证编译 6.5 分钟） | 新增流水寄存器未计入调度 7 分 11 秒；单寄存器误旁路 7 分 06 秒 | [pdf:p8 Sec. VII-C1] |
| 注入缺陷（fast corner） | 比特流生成（无验证编译 1 分钟） | 比特流单比特翻转 171 分钟；互连配置寄存器 16 位缩 15 位 19 分钟 | [pdf:p8 Sec. VII-C1] |
| 真实未知缺陷 | 开源 AHA 编译器（开发超 6 年） | PE 乘取中 16 位零/符号扩展错配（1.5 分钟）；ROM 写使能遗留缺陷（4 分 12 秒）；流水化重调度缺陷 5 处（小应用数秒） | [pdf:p8–p9 Sec. VII-C2] |

*原稿口径微差注记*：（1）Table I 含 20 基准，但 Fig. 3–7 左侧将 compare、minmax、shift 标为 scomp、sminmax、sshift（Fig. 3 中 arithmetic 写 arith），右侧大应用仅绘 7 项，未单列 conv_1_2 [pdf:p6 Table I] [pdf:p7–p8 Fig. 3–7]。（2）Sec. VII 称映射到固定 16×32 CGRA，Sec. VII-B5 解释 Yosys 耗时增长时亦提及更大应用需更大 CGRA [pdf:p6 Sec. VII] [pdf:p7 Sec. VII-B5]。（3）Fig. 2 图注称新验证检查为橙色框，页图实际为浅灰底黑框配深蓝图标 [pdf:p3 Fig. 2]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 本页核心内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 论文元信息、DOI、CC-BY 4.0、研究动机、三项贡献与 20 应用总览 | 核对官方题名、FMCAD 2025 出处与 DOI |
| [pdf:p2] | Sec. II、Fig. 1、Sec. III-A–B | 区分软件、HLS、ILA 与本工作；Fig. 1 CGRA 架构（PE、MEM、IO、SB、CB）；STS 定义 | 查证 CGRA 静态互连结构与 STS 元组 |
| [pdf:p3] | Fig. 2、Sec. III-B、Sec. IV-A–B | Fig. 2 编译流水线与 5 个验证检查点；BMC 查询公式；CoreIR、Pono、PEak 编码 | 理解全流程框架图与 BMC 基础公式 |
| [pdf:p4] | Sec. IV-C–E、Sec. V–V-A | Lake 经 Yosys 转 SMT、PnR 编码、CGRA 展平与常量化去组合环；计算映射查询式 | 复现 Yosys 去组合环流程或计算映射公式 |
| [pdf:p5] | Sec. V-B–E | 多维数组展平与 LUT、带 $u, v, l$ 的存储映射公式；PnR、流水化、比特流公式与假设 | 核对带 $u, v, l$ 精确公式及信任边界 |
| [pdf:p6] | Sec. VI、Table I、Sec. VII–VII-B | 符号起始状态与计数器自动约束；Table I 20 基准资源与延迟；平台配置与 252 GB 消融 | 查证 20 基准真值、252 GB 消融与硬件环境 |
| [pdf:p7] | Fig. 3–6、Sec. VII-B1–B5 | 计算映射、存储映射、PnR、流水化 4 阶段耗时柱状图与各阶段范围分析 | 查看耗时构成比例及核对基准名微差 |
| [pdf:p8] | Fig. 7、Sec. VII-C1–C2、Sec. VIII | Fig. 7 比特流验证耗时；fast corner 11 项注入缺陷；AHA 2 项真实缺陷细节 | 核对 Yosys 占比、注入与真实缺陷细节 |
| [pdf:p9] | Sec. VIII–IX、Refs [1]–[30] | 5 处流水化重调度真实缺陷、结论、致谢及 AHA 与验证开源链接、前 30 条文献 | 查证开源仓库 URL 与核心相关文献 |
| [pdf:p10] | Refs [31]–[38]、Appendix A–D | 剩余文献；conv_1_2 计算核、循环嵌套（61 行）、PE 与 MEM 映射（1,284 行）SMT 片段 | 核查实际位向量 SMT 表达式形态与规模 |
| [pdf:p11] | Appendix D–F | conv_1_2 PnR 与流水化（1,265 行）及展平 CGRA Verilog（4,598 行）SMT 片段 | 观察互连寄存器与展平 RTL 符号化复杂度 |
