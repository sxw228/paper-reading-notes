# Verified Numerical Semantics and Code Extraction for Simulink

**作者**：Yuzhen Qi, Shuling Wang, Xiangyu Jin, Xiong Xu, and Naijun Zhan
**出处**：IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, Vol. 45, No. 12, pp. 7544–7557（ESWEEK-TCAD Special Issue；曾于 CODES+ISSS 2024 报告）
**年份**：2026
**DOI**：10.1109/tcad.2026.3727374
**Zotero key**：64XQ9PQ7
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
Simulink 广泛用于安全关键嵌入式控制系统建模、仿真与代码生成，但缺乏官方形式化语义：原生仿真无 ODE 误差上界，代码生成器无形式化正确性保证 [pdf:p1 Sec. I]。现有精确语义（含 [10]）难以扩展且手工证明开销大；现有数值语义（如 HySon、RCRS）缺乏机械化误差证明或仅用固定步长欧拉法 [pdf:p1–p2 Sec. I]。本文在 Isabelle/HOL 中提出 Simulink 验证数值语义并自动提取可执行 SML 代码，建立混合图与分层条件子系统相对精确语义的全局误差上界 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **语法与子集**：沿用 [10] 块图语法 `Diag := B`，涵盖离散块 `dB`、连续块 `cB`（计算块 `isC=true` 与积分器 `isC=false`）及三类子系统（`Atomic`/`Enab`/`Trig`），满足良构性 `wf(Diag)`，支持 12 类模块 [pdf:p4–p5 Sec. III, Table I]。
2. **仿射算术与已验证 ODE 求解器**：适配 Immler [15] 在 Isabelle/HOL 中的 ODE 求解器（含 Picard–Lindelöf 证明），以 `aform`/`aform_err` 包络截断余项与舍入误差 [pdf:p5–p6 Sec. IV]。单步经 Picard 后不动点认证步长、`rk2` 步叠加拉格朗日余项、按 `rtol`/`atol` 调步长；本文扩展互转函数、分支合并 $\oplus_n$ 与全区间记录 `step_inter_afe` [pdf:p6–p7 Sec. IV]。
3. **时间管道语义**：将轨迹提升为时间管道 $\tilde{h}:\mathbb{R}^+\to(\text{Var}\to\text{aform\_err})$ [pdf:p7 Sec. V]。离散图按拓扑序分阶段算输出（`dDig-O`）与更新状态（`dDig-S`）；条件子系统用上下确界可能谓词（$\tilde{En}_{u/d}$、$\tilde{Res}_{u/d}$、$\tilde{Trig}_{u/d}$）及新鲜噪声合并算子 $\mathcal{M}$ 将非确定分支合流为单一过近似管道 [pdf:p7–p9 Fig. 2, Sec. V-A]。连续与混合图用 `getODE(B)` 整体求解积分器，再按 `Diag-0`/`Diag-ivl` 协调各组件执行 [pdf:p9 Sec. V-B–C] [pdf:p11 Fig. 3]。
4. **Isabelle 实现与代码提取**：以自递归 `exeDL_oe_att`、带阶数 `conflu` 及 `solus` 实现可执行语义，用 `schematic_goal` 生成 `ode_fas`/`s_fas`/`o_fas`，经 `export_code` 提取 SML 程序，中心点作轨迹、$\tilde{\sup}/\tilde{\inf}$ 取误差界 [pdf:p9–p11 Sec. VI, Fig. 4]。

### 精确边界条件
- **已验证范围**：开源 Isabelle/HOL 仓库（Gitee）及 PID、水箱、车辆悬架 3 个案例的有限时域收敛/安全验证 [pdf:p9 Footnote 1] [pdf:p11–p13 Sec. VII]。
- **显式前置条件**：基本采样时间归一化为 1；无代数环；子系统仅含离散块（含连续块子系统须展平，Table I 标 `*` 项不可入子系统）；向量场满足 Lipschitz 条件；条件与跳变仅在采样点 $n$ 求值 [pdf:p3–p5 Sec. II–III, Table I] [pdf:p9 Sec. V-A]。
- **本文未涵盖或未报告**：不支持导数块、可变传输/时间延迟、复杂子系统及采样点间零交叉 [pdf:p5 Sec. III] [pdf:p9 Sec. V-A]；未实现 C 代码生成（仅导出 SML） [pdf:p13 Sec. VIII]；未报告宿主机硬件、SML 编译器版本、各案例 `optns`（`p`/`rtol`/`atol`）具体数值及 Simulink 对比求解器配置 [pdf:p11–p13 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与语义规则
- **仿射形式与误差归并** [pdf:p5–p6 Sec. IV-A]：$\hat{x}=x_0+\sum_{i=1}^{n}x_i\varepsilon_i$（$|\varepsilon_i|\le 1$），$\text{aform\_err}:=\text{aform}\times\mathbb{R}$；互转 $\text{af\_to\_afe}(\hat{x})=(\hat{x},0)$、$\text{afe\_to\_af}(n,(\hat{x},a))=\hat{x}+a\varepsilon_n$。注：[pdf:p6 Sec. IV-A] 乘法 $\tilde{a}\tilde{\times}\tilde{b}$ 原文元组缺逗号且末尾写作 $e_a b_0+e_b a_0$（未加绝对值）。
- **分支线性合并与管道合流** [pdf:p6 Sec. IV-A] [pdf:p8 Sec. V-A]：$\tilde{x}\oplus_n\tilde{y}=\tilde{0.5}\tilde{\times}(\tilde{x}\tilde{+}\tilde{y})\tilde{+}0.5\varepsilon_n\tilde{\times}(\tilde{x}\tilde{-}\tilde{y})$（$n>\max(\deg(\tilde{x}),\deg(\tilde{y}))$），满足 $\text{set}(\tilde{x}\oplus_n\tilde{y})\supseteq\text{set}(\tilde{x})\cup\text{set}(\tilde{y})$；管道合流 $\mathcal{M}$ 取新鲜阶数 $d=1+\max(\text{Deg}(\tilde{h}_1(n)),\text{Deg}(\tilde{h}_1(n-1)),\text{Deg}(\tilde{h}_2(n)),\text{Deg}(\tilde{h}_2(n-1)))$。
- **ODE 认证与余项包络** [pdf:p6 Sec. IV-B]：$Q_h(X)=X_0+[0,h]\cdot f(X)$，$Q_h(C)\subseteq C$，$X_1=\text{rk2}_h(X_0)\hat{+}\text{rk2-remainder}_h(X_0,C)\ni\phi(x_0,h)$。
- **推理规则** [pdf:p7 Fig. 2] [pdf:p11 Fig. 3]：离散 11 条（`dB-O/S`、`dDig-O/S/dDig`、`Atomic`/`Enabled`/`Triggered`、`dB/dS/dDig-ivl`）与连续/混合 6 条（`Cal`/`Cal-ivl`、`Integ-0`/`Integ-ivl`、`Diag-0`/`Diag-ivl`）。注：[pdf:p9 Sec. V-A] 正文将 $\tilde{En}_u/\tilde{En}_d$ 误写为含 `sre`，而 [pdf:p7 Fig. 2] 与 [pdf:p8 Sec. V-A] 定义不含 `sre`。

### 实验配置与受支持 Simulink 子集
- **Table I 支持模块（原图补录）** [pdf:p5 Table I]：Sources（Constant, Clock*, Sine*, Pulse Generator*, Chirp Signal*）；Continuous（Integrator* 含 reset/saturation/external IC/state port, State-Space*, First Order Hold*）；Discontinuities（Saturation, Coulomb & Viscous Friction, Dead Zone, Relay(discrete)）；Discrete（Discrete PID Controller, Unit Delay, Zero-Order Hold）；Logical/Relational Operators；Math（Add, Bias, Gain, MinMax, Abs, Product, Sqrt, Square, Sign, Sine Wave Function）；Signal Routing（Switch, Multiport Switch）；Signal Attributes（IC*）；UDF（Fcn）；Extras（Fahrenheit/Celsius 互转）；Subsystems（Atomic, Enabled(held/reset), Triggered(rising/falling edge), Hierarchical）；Data Types（实数标量/向量）。`*` 项不可置于子系统内。
- **平台与参数**：Isabelle/HOL 导出 SML 编译运行；宿主机、编译器版本及 `optns` 数值原文未报告 [pdf:p10–p13 Sec. VI–VII]。

### 核心量化结果汇总
| 案例（规模与特征） | 时域 | 墙钟 | 运行 | 关键验证结果与误差包络 | 来源 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 离散 PID（`Diag`，1 积分器 + 原子 PID） | $[0,15]$ | 12.7 s | 0.571 s | $b(10)\in[0.98519,0.98545]$（中心 $0.98532$，误差 $\le 0.00013$，二进数 $(2066365)_{21}$）；$[10,12]$ 偏离 1 $\le 0.113$，$[12,15]$ $\le 0.063$；替代 [10] 近千行手工证明 | [pdf:p11–p12 Sec. VII-A, Fig. 6–7] |
| 水箱控制（`Diag_WT`，31 块：1 积分器、2 触发、1 使能复位、1 嵌套原子） | $[0,60]$ | 12.3 s | 0.791 s | 溢出计数 $m$ 精确计算且 $\max m=4<5$；$a(20)\in[13.49989,13.50004]$，$a(50)\in[0.9997,1.0001]$，全局 $a(t)\in[0.9997,13.50004]$（4 s 延迟致超 13 达 $0.50004$） | [pdf:p12 Sec. VII-B, Fig. 8–9] |
| 车辆悬架（29 块含 4 积分器，双阶跃） | $[0,7]$ | 81 s | 68.59 s | $t=1$ 俯仰力矩阶跃（$0\to 100$）：$[1,3]$ 峰值 $t\approx 1.4716$，$k\le 0.00129<0.01$；$t=5$ 路面阶跃（$0\to 0.01$）：$q\in[-0.82777,-0.80715]$，$|q|<0.83<1$ | [pdf:p13 Sec. VII-C, Fig. 10–12] |

**车辆悬架分时段 ODE 性能（Table II 原图补录）** [pdf:p13 Table II, Sec. VII-C]：
| 区间 `[i-1,i]` | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Steps` | 39 | 52 | 41 | 50 | 55 | 181 | 52 |
| `AvgPic` | 44.9 | 37.6 | 31.7 | 38.7 | 35.7 | 24.5 | 37.2 |
| `Total (s)` | 0.893 | 2.552 | 2.112 | 4.183 | 5.929 | 32.105 | 20.513 |

注：Table II 七段耗时之和为 68.287 s，正文总运行时间 68.59 s（墙钟 81 s），区间 6（路面阶跃）正文约计 32.1 s；仿射噪声符号随步数线性增长叠加每步数十次 Picard 迭代，导致总耗时近似二次增长 [pdf:p13 Sec. VII-C]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 页面核心内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1 首页] | 题名、摘要、Sec. I | 元数据、TCAD 2026 卷期与 CODES+ISSS 2024 说明、动机与概述 | 核对题名/出处/摘要 |
| [pdf:p2 Sec. I] | Sec. I、Contributions、Related Work | 四项贡献、与 HySon/RCRS/HCSP/Immler 对比 | 核对相关工作定位 |
| [pdf:p3 Fig. 1] | Fig. 1、Sec. II-A–B、Thm 1 | PID 闭环框图（Fig. 1）、Simulink 概念、Picard–Lindelöf 定理 | 核对 PID 拓扑与前提 |
| [pdf:p4 Sec. III] | Sec. II-B、Sec. III | 欧拉/RK4 阶数、BNF 语法、PID 元组示例、`wf(Diag)` | 核对语法与良构性 |
| [pdf:p5 Table I] | Table I、Sec. IV-A | **Table I 支持子集（文本空白，须看原图）**、仿射算术与 `aform_err` | 核对模块清单与 `*` 约束 |
| [pdf:p6 Sec. IV] | Sec. IV-A–B | `aform_err` 乘法、互转、合并 $\oplus_n$、自适应 RK2 与 `step_inter_afe` | 核对 $\oplus_n$ 与乘法笔误 |
| [pdf:p7 Fig. 2] | Fig. 2、Sec. V-A | **Fig. 2 离散语义 11 条规则（全图）**、时间管道 $\tilde{h}$ 定义 | 核对离散与子系统规则 |
| [pdf:p8 Sec. V-A] | Sec. V-A（续） | 离散图两阶段执行、上下确界谓词、合并算子 $\mathcal{M}$ 与阶数 $d$ | 核对分支合流与阶数 |
| [pdf:p9 Sec. V–VI] | Sec. V-A–C、VI-A、Fn. 1 | `(enabled)` 合流、零交叉限制、混合图调度、Gitee 开源地址 | 核对零交叉限制与仓库 |
| [pdf:p10 Sec. VI] | Sec. VI-A–B | **4 段 Isabelle 源码（`union_approx`/`conflu`/`exeDL_oe_att`/`solus`，文本空白）** | 核对 Isabelle 实现代码 |
| [pdf:p11 Fig. 3–4] | Fig. 3–4、Sec. VI-B、VII-A、Thm 2 | **Fig. 3 混合语义 6 规则**、**Fig. 4 提取脚本**、Theorem 2 | 核对 `Diag-ivl` 与导出脚本 |
| [pdf:p12 Fig. 5–9] | Fig. 5–9、Sec. VII-A–B | SML 片段（Fig. 5）、PID 曲线与放大（Fig. 6–7）、水箱图与结果（Fig. 8–9） | 核对包络缩放与 `Diag_WT` 笔误 |
| [pdf:p13 Table II] | Fig. 10–12、Table II、VII-C、VIII | 悬架图与曲线（Fig. 10–12）、**Table II 分时段性能（文本空白）**、结论 | 核对 Table II 与二次增长 |
| [pdf:p14 Refs] | Ack.、Refs [1]–[21]、Bio | LLM 润色声明、21 篇参考文献、作者简介 | 追溯前作 [10]/[15] |
