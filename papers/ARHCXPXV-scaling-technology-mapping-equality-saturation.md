# Scaling Program Synthesis Based Technology Mapping with Equality Saturation

**作者**：Gus Henry Smith, Colin Knizek, Daniel Petrisko, Zachary Tatlock, Jonathan Balkind, Gilbert Louis Bernstein, Haobin Ni, Chandrakana Nandi
**出处**：arXiv 预印本（arXiv:2411.11036v2 [cs.PL]）
**年份**：2024
**DOI**：未报告
**Zotero key**：ARHCXPXV

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
现有 FPGA 硬件综合工具（如 Xilinx Vivado 与开源 Yosys）常难以充分利用复杂可编程原语（如 DSP）的全部特性，例如未能将乘加等复合运算打包进单个 DSP，而额外消耗逻辑资源 [pdf:p1 Sec. I]。作者团队此前提出的 Lakeroad 采用草图引导程序合成（sketch-guided program synthesis），通过 SMT 求解器在 DSP 配置空间内搜索映射，但存在两项核心瓶颈 [pdf:p1 Abstract] [pdf:p1 Sec. I]：
1. **依赖人工草图（Problem 1）**：用户须用 Racket 与 Rosette 构建的草图 DSL 编写输出结构草图（sketch）并留出待填参数空洞（holes），对目标器件架构与草图语言均有较高门槛 [pdf:p1 Sec. I] [pdf:p2 Sec. II]。
2. **SMT 求解器可扩展性受限（Problem 2）**：开源 SMT 求解器底层位爆破（bit-blasting）算法在处理大位宽乘法等位级复杂运算时耗时急剧上升，导致 Lakeroad 仅被评估于映射到单个 DSP 的小设计，难以直接编译需要多颗 DSP 的宽位宽设计 [pdf:p1 Sec. I] [pdf:p2 Sec. II] [pdf:p3 Sec. II]。

### 方法机制
本文提出基于等式饱和（equality saturation，简称 eqsat）的开源技术映射工具 **Churchroad**（构建于 `egglog` 框架之上，并将 Lakeroad 作为专用子程序按需调用）[pdf:p1 Sec. I]。其分治映射流程包含四个阶段：
1. **等式重写分解大查询**：将通用算术等式编码为 `egglog` 重写规则，对初始规约（spec）所在 e-graph 执行 `union` 操作，把大位宽乘法展开为等价子表达式并保留在同一等价类（eclass）中，从而将单个难解的多 DSP SMT 查询拆解为多个易解的小查询 [pdf:p3 Sec. II]。
2. **自动推断 DSP 映射候选（消除人工草图）**：通过 `egglog` 模式匹配规则在 e-graph 中检索满足位宽等条件、可能由单颗 DSP 实现的子表达式（如乘法或带移位输入的乘加），并在对应 eclass 中插入 `DSP?` 提议节点 [pdf:p3 Sec. II] [pdf:p4 Sec. II]。
3. **调用 Lakeroad 子程序求解局部映射**：对每个含 `DSP?` 节点的 eclass，自动以同 eclass 中的原算术子表达式作为 spec、以为 `DSP?` 补充配置参数空洞 `p` 后的表达式作为 sketch，向 Lakeroad 发起单 DSP 合成查询；求解成功后将具体 DSP48E2 配置结果插回 e-graph [pdf:p4 Sec. II]。
4. **结构化网表提取**：在每个 eclass 中直接选择符合结构化 Verilog 合法语法的节点（允许模块例化、零扩展或符号扩展、位截取与拼接，排除 `Mul` 等行为级算子），最终转换为结构化 Verilog 输出 [pdf:p4 Sec. II]。

### 精确边界条件
- **已验证范围**：全文通过一个运行示例展示完整流程，即将无符号 16 位乘 32 位（取低 32 位结果）乘法器映射到两颗 Xilinx UltraScale+ DSP48E2 原语 [pdf:p1 Sec. II] [pdf:p2 Sec. II] [pdf:p4 Sec. II]；并通过 Rosette 基准脚本测试了 5 种开源 SMT 求解器在不同位宽下验证 Eq. (4) 的超时墙现象 [pdf:p2 Fig. 1] [pdf:p3 Sec. II]。
- **显式前置条件与简化设定**：
  - 实际 DSP48E2 内部移位为 17 位，文中为数字规整在示例与公式中采用 16 位移位 [pdf:p2 脚注 2]；
  - Lakeroad 实际草图同时包含 DSP 端口空洞与参数空洞，文中为简化展示仅保留参数空洞 `p0`、`p1` [pdf:p2 脚注 4]；
  - 算术展开规则与 `DSP?` 提议规则当前由人工编写并作为公理（axioms）预置于规则库中，文中示例规则硬编码了 16 位与 32 位位宽，作者注明 Churchroad 实际规则支持可变位宽 [pdf:p3 Sec. II] [pdf:p4 Sec. II] [pdf:p4 Sec. IV]；
  - 提取阶段仅检查结构化 Verilog 语法合法性，尚未引入面积、时序或功耗代价函数优化 [pdf:p4 Sec. II]。
- **本文未涵盖或未报告**：
  - 未报告多算例评测集上的映射覆盖率、编译时间分布或与 Vivado、Yosys、ABC 等工具的量化对比结果 [pdf:p1–p4]；
  - 未报告生成网表在真实 FPGA 综合布局布线后的 LUT、DSP 资源消耗、最高工作频率或时序结果 [pdf:p1–p4]；
  - 未报告实验所用宿主机 CPU、内存型号及各 SMT 求解器与 Rosette、egglog、Lakeroad 的具体软件版本号 [pdf:p2–p4]；
  - 与 Yosys、ABC 等更多工具的协同编排以及重写规则的自动正确性生成被列为未来工作 [pdf:p4 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与符号定义
以无符号输入 $a \in \{0,1\}^{16}$、$b = b_1 \mathbin{++} b_0 \in \{0,1\}^{32}$（其中 $b_1 = b_{16}^{31}$、$b_0 = b_0^{15}$，$++$ 表示位拼接，$x_i^j$ 表示截取第 $i$ 至 $j$ 位，$\gg 16$ 表示逻辑右移 16 位）为例 [pdf:p1–p2 Sec. II]：
- **输入规约（Eq. 1）**：$\mathrm{SPEC}(a, b) := a \times b$（即 $a \times (b_1 \mathbin{++} b_0)$）[pdf:p2 Eq. (1)]。
- **双 DSP 草图（Eq. 2）**：$\mathrm{SKETCH}(p_0, p_1, a, b) := \text{let } b_1, b_0 := b_{16}^{31}, b_0^{15};\; \mathrm{DSP0} := \mathrm{DSP}(p_0, a, b_0);\; \mathrm{DSP1} := \mathrm{DSP}(p_1, a, b_1, \mathrm{DSP0})\; \text{in } \mathrm{DSP1}_0^{15} \mathbin{++} \mathrm{DSP0}_0^{15}$ [pdf:p2 Eq. (2)]。
- **整体程序合成查询（Eq. 3）**：$\exists p_0, p_1.\; \forall a, b.\; \mathrm{SPEC}(a, b) = \mathrm{SKETCH}(p_0, p_1, a, b)$ [pdf:p2 Eq. (3)]。
- **展开后的验证断言（Eq. 4）**：$\forall a, b.\; a \times b = (a \times b_1 + (a \times b_0) \gg 16)_0^{15} \mathbin{++} (a \times b_0)_0^{15}$ [pdf:p2 Eq. (4)]。
- **Churchroad 拆分后的两个局部合成查询**：针对 eclass 1 的 $\exists p.\; \forall a, b.\; a \times b_0 = \mathrm{DSP}(p, a, b_0)$，以及针对 eclass 2 的 $\exists p.\; \forall a, b.\; a \times b_1 + (a \times b_0) \gg 16 = \mathrm{DSP}(p, a, b_1, a \times b_0)$ [pdf:p4 Sec. II]（概念示意形式亦见 [pdf:p3 Sec. II]）。

**原稿口径微差注记**：在 `egglog` 的 `DSP?` 提议规则代码段中，第二条乘加移位规则写作 `(Add (Mul arg0 arg1) (Shl arg2 const))`，使用了左移记号 `Shl` [pdf:p3 Sec. II]；而 Eq. (4)、乘法展开 `egglog` 规则、e-graph 图示及 eclass 2 合成查询中均使用右移 `Shr`（$\gg 16$）[pdf:p2 Eq. (4)] [pdf:p3–p4 Sec. II]。

### 实验配置与核心量化结果
| 测试项与对象 | 实验条件与基线 | 核心量化结果 | 证据出处 |
| --- | --- | --- | --- |
| Eq. (4) 位宽缩放 SMT 验证测试 | 在 Rosette 中固定 `bw` 扫描位宽（`hbw = bw / 2`），对比 `bitwuzla`、`z3`、`cvc5`、`yices`、`stp` 五种求解器，超时阈值 10 s | 小位宽下求解时间接近 0 s；在约 12 位附近多数求解器（`z3`、`cvc5`、`yices`、`stp`）急剧爬升至 10 s 超时线，`bitwuzla` 稍晚亦在 15–18 位区间触顶超时（图面未标精确离散数值） | [pdf:p2 Fig. 1] [pdf:p3 Sec. II] |
| Churchroad 端到端技术映射 | 目标器件 Xilinx UltraScale+（DSP48E2）；示例为 16 位乘 32 位无符号乘法器（低 32 位输出）；基于 `egglog` 与 Lakeroad | 自动生成 2 颗 DSP48E2 级联结构化 Verilog，无需人工草图；端到端总编译时间约 4 秒 | [pdf:p1–p2 Sec. II] [pdf:p4 Sec. II] |
| `DSP?` 提议规则位宽约束 | `egglog` 规则内嵌约束（针对 UltraScale+ DSP 形态） | 乘法规则要求输出位宽 $\le 48$、两输入位宽均 $\le 17$；乘加移位规则列出输出位宽 $\le 48$、第三操作数位宽 $\le 36$（中间项以省略号略去） | [pdf:p3 Sec. II] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产编号 | 展示内容摘要 | 建议直看场景 |
| --- | --- | --- | --- |
| 1 | [pdf:p1] 题名、Abstract、Sec. I、Sec. II 开头、脚注 1 | arXiv 预印本标识（`arXiv:2411.11036v2 [cs.PL] 19 Nov 2024`）、8 位作者与邮箱、Lakeroad 两项瓶颈定义、Churchroad 总体思路与 16×32 位乘法器 Verilog 规约代码 | 核对版本出处、作者列表与示例 Verilog 原始接口定义 |
| 2 | [pdf:p2] Sec. II、Eq. (1)–(4)、Fig. 1、左栏无编号 2-DSP 结构图、脚注 2–4 | Eq. (1)–(4) 数学定义；2 颗 DSP48E2 级联位宽与 `[15:0]` 截取框图；双 DSP Verilog 草图示例；Fig. 1 五种 SMT 求解器随位宽变化的求解时间曲线（超时 10 s）；17 位内部移位与端口空洞简化说明 | 直看 Fig. 1 曲线趋势与 2-DSP 级联接线位宽，核对脚注 2、3、4 简化边界 |
| 3 | [pdf:p3] Sec. II、Rosette 验证代码、两条 `egglog` 代码段、右栏无编号 e-graph 重写图 | Rosette 位向量验证源码；拆分后单 DSP 合成查询示意；16×32 乘法展开 `egglog` 规则及重写前后 e-graph 虚线框等价类图示；两条 `DSP?` 提议规则代码（含 `Shl` 记号微差） | 核对 Rosette 验证脚本实现、e-graph 虚线框结构及 `egglog` 规则语法与 `Shl`、`Shr` 微差 |
| 4 | [pdf:p4] Sec. II 结尾、Sec. III、Sec. IV、Acknowledgements、左栏无编号含 `DSP?` 的 e-graph 图 | 标注 eclass 1 与 eclass 2 的 `DSP?` 提议 e-graph；两步 Lakeroad 局部查询公式；结构化 Verilog 提取策略与约 4 秒端到端耗时；相关工作（硬件验证、草图合成、位爆破优化、PolySAT、Haploid 等）与未来工作 | 直看含 `DSP?` 提议节点的 e-graph 编号对应关系，核对提取机制、耗时与相关工作脉络 |
| 5 | [pdf:p5] References [1]–[24] | 完整 24 条参考文献（含 Yosys、Lakeroad ASPLOS '24、egg、egglog、Rosette、PolySAT、Haploid 等） | 追查 Lakeroad、egglog 及 SMT 位爆破相关引文原始出处 |
