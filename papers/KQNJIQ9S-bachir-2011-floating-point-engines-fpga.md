# Floating-Point Engines for the FPGA-Based Real-Time Simulation of Power Electronic Circuits

**作者**：Tarek Ould Bachir, Christian Dufour, Jean-Pierre David, Jean Mahseredjian
**出处**：International Conference on Power Systems Transients (IPST2011), Delft, the Netherlands, June 14–17, 2011（首页脚注标明为提交至 IPST2011 的会议论文）
**年份**：2011
**DOI**：未报告
**Zotero key**：KQNJIQ9S
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
基于通用处理器（GPP）的 PC 实时仿真器步长难以低于 5–10 µs，标准方法难以准确仿真开关频率高于 5 kHz 的电力电子电路（PEC）[pdf:p1 Abstract] [pdf:p1 Sec. I]。FPGA 片上求解则面临三重约束：状态空间法含 $2^N$ 组方程，片上存储仅容 1–10 个开关，而传统节点分析的理想或高低阻开关每次动作均须重分解矩阵 [pdf:p2 Sec. I]；定点数（FXP）动态范围窄，而商用浮点（FP）加法器延迟累积高、面积大，难以在 100–200 MHz 时钟下实现亚微秒步长 [pdf:p1–p2 Sec. I] [pdf:p3 Sec. II-B]；迭代变量须快速反馈以减少乘加器（MAC）空闲周期 [pdf:p3 Sec. II-B]。

### 方法机制
1. **定常矩阵关联离散电路（ADC）建模**：基于 Tableau 方法与后向欧拉法（BEM，作者指出隐式梯形法 ITM 易引起开关数值振荡），将导通/关断开关分别建模为小电感 $L$ 与小电容 $C$，取 $\Delta t = \sqrt{LC}$（即 $G_c = G_l$），使系统矩阵 $H$ 在所有开关状态下恒定，从而离线预计算并固定存储 $H^{-1}$ [pdf:p2 Sec. II-A] [pdf:p5 Sec. III]。
2. **自定义自对齐高基进位保存（HRCS）浮点 MAC**：以自定义并行 MAC 替代商用 FP 加法器，内部尾数采用 HRCS 格式，累加采用自对齐技术（SAT）与自对齐格式 $\text{SAF}(l, b)$；预累加级将尾数相对公共边界移位，把移位移出累加环关键路径，实现 13 周期延迟与 5 ns 组合时序约束，并提供无舍入（$w_m = 96$）与乘后截断（$w_m = 64$）两种方案 [pdf:p3 Sec. II-B] [pdf:p6 Table I]。
3. **利用 DSP 空余位宽的非标准扩展尾数**：Xilinx Virtex-5 的 DSP 块为 $25 \times 18$ 非对称乘法器，单精度浮点（SFP）$25 \times 25$ 有符号乘法占 2 个 DSP 块并余出 10 位（可构成 $25 \times 35$ 乘法器）；作者将这 10 位附加于迭代变量尾数形成 34 位非标准 SFP，在不增加 DSP 块数下大幅提升精度 [pdf:p4–p5 Sec. II-C]。
4. **多 MAC 簇求解器与历史项直算**：求解器由 $k$ 个 MAC 簇（MC）组成，每簇 $n_i$ 个 MAC 共享 1 个后累加级（SAF 转 SFP）并配独立局部存储 `mem_v` 与 `mem_m`；将 $H^{-1}$ 的行线性组合预存入 `mem_m`，直接以历史项 $b^n$ 为迭代变量而跳过显式求解 $x^n$，并利用 MAC 至少 14 个空闲喂数周期计算对外输出 [pdf:p4 Sec. II-C] [pdf:p6 Sec. III]。

### 精确边界条件
- **已验证范围**：带输入阻容支路（$R_1, C_1$）的单相 Boost 变换器（2 开关、9 维向量、缩减后 $9 \times 6$ 矩阵 $H^{-1}$）；四套引擎（Design 1–4）在 Virtex-5 XC5VSX50T 上均满足 5 ns 时序约束，达 100 ns（20 周期）步长；负载电压波形与离线 SimPowerSystems 对比吻合，并对比了相对双精度的误差曲线 [pdf:p4 Fig. 6] [pdf:p5 Fig. 7] [pdf:p5 Fig. 8] [pdf:p6 Table I]。
- **显式前置条件**：依赖 ADC 等效开关参数 $\Delta t = \sqrt{LC}$ 保证 $H$ 时不变；SAT 正确性要求 $w_m \ge 2 w_m^{\text{std}}$；34 位非标准尾数零 DSP 增量依赖 $25 \times 18$ 非对称 DSP 乘法器结构 [pdf:p2 Sec. II-A] [pdf:p4 Sec. II-B] [pdf:p4–p5 Sec. II-C]。
- **本文未涵盖或未报告**：未报告 Boost 电路参数值（$E, L, R_1, C_1, R_2, C_2, G_{s1}, G_{s2}$、开关频率与占空比）、SimPowerSystems 步长与版本、Fig. 7 与 Fig. 8 的最大或 RMS 误差数字、板级示波器波形与实测 HIL 闭环误差、FPGA 功耗及更复杂多开关拓扑实测；复杂 PEC 与双精度引擎留作未来工作 [pdf:p5 Sec. III] [pdf:p6–p7 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **BEM 伴随电路与系统方程**：二端元件诺顿等效为 $i_{km}(t) = I_{\text{hist}}(t-\Delta t) + G_{\text{eq}}(v_k(t) - v_m(t))$（原稿印刷为句点 `Ihist(t-\Delta t).Geq(...)`），BEM 下 $G_l = \Delta t / L$、$I_{\text{hist},L} = -i_{km}(t-\Delta t)$，$G_c = C / \Delta t$、$I_{\text{hist},C} = G_c(v_k(t-\Delta t) - v_m(t-\Delta t))$；节点方程 $G_t v_t = i_t$（Eq. 1）扩为定常方程 $H x_t = b_t$（Eq. 2），取 $\Delta t = \sqrt{LC}$ [pdf:p2 Sec. II-A] [pdf:p2 Eq. (1)–(2)]。
- **$\text{SAF}(l, b)$ 与 SAT 加法**：$x_{\text{fp}} = m \cdot 2^{2^l e - b}$（示例 $l=5, b=150, w_m=64$，将 $10.78125$ 映射为 $(4, \text{0x0000 0000 02B2 0000})_{\text{saf}(5,150)}$）；加法输出 $e_r = \max(e_x, e_y)$，$m_r = \text{shift\_right}(m_x, k_x \cdot 2^l) + \text{shift\_right}(m_y, k_y \cdot 2^l)$，其中 $k_x = e_r - e_x$、$k_y = e_r - e_y$ [pdf:p3–p4 Sec. II-B] [pdf:p3 Fig. 4]。
- **Boost 方程与开关更新律（Eq. 3–6）**：$x^{n+1} = [v_E, v_1, v_2, v_3, i_E, i_1, i_2, i_3, i_4]^{n+1,T}$，$b^{n+1} = [0, 0, 0, E, G_{c1} v_1^n, G_{c2} v_3^n, -i_4^n, j_{s1}^{n+1}, j_{s2}^{n+1}]^T$（因前三项为 0，$H^{-1}$ 缩为 $9 \times 6$）[pdf:p5 Eq. (3)]。开关历史源闭合 $j_s^{n+1} = -i^n$、断开 $j_s^{n+1} = G_s v^n$（Eq. 4）[pdf:p5 Eq. (4)]。由高清页图核对（文本层丢失逻辑非上划线），IGBT-二极管对为 $s^{n+1} = c^{n+1} + s^n(i^n \le 0) + \overline{s^n}(v^n < 0)$（Eq. 5），二极管为 $s^{n+1} = s^n(i^n \ge 0) + \overline{s^n}(v^n \ge 0)$（Eq. 6）[pdf:p5 Eq. (5)–(6)]。

### 实验配置与设计对比
采用 Opal-RT RT-XSG 开发、Xilinx ISE 10.1（Intel Core 2 Duo、3 GB RAM Windows PC）综合实现，目标为 ML-506（Virtex-5 XC5VSX50T）；施加 5 ns 组合时序约束（200 MHz），周期预算为 $1$（寻址）$+ 6$（喂数）$+ 13$（$l_{\text{mac}}$）$= 20$ 周期（100 ns）[pdf:p6 Sec. III]。四套设计均用 $k = 4$ 簇、每簇 2 个 MAC（共 8 MAC，可产 16 路输出）：Design (1) 截断 $w_m=64, w_m^{\text{std}}=24$；Design (2) 无截断 $w_m=96, w_m^{\text{std}}=24$；Design (3) 无截断 $w_m=96, w_m^{\text{std}}=34$；Design (4) 截断 $w_m=64, w_m^{\text{std}}=34$ [pdf:p5–p6 Sec. III]。

### 核心量化表（Virtex-5 XC5VSX50T，Table I 与 Fig. 8）

| 指标 | Design (1) | Design (2) | Design (3) | Design (4) | 可用量 |
|---|---|---|---|---|---|
| 参数（$w_m$ / $w_m^{\text{std}}$） | 64 / 24 | 96 / 24 | 96 / 34 | 64 / 34 | — |
| 单 MAC Slices（13 周期） | 372 (5%) | 617 (8%) | 685 (8%) | 464 (6%) | 8,160 |
| 单 MAC DSP 块 | 2 (1%) | 2 (1%) | 2 (1%) | 2 (1%) | 288 |
| 单 MAC 最小组合延迟 / 最高主频 | 4.792 ns / 208.68 MHz | 4.729 ns / 211.46 MHz | 4.938 ns / 202.51 MHz | 4.949 ns / 202.06 MHz | N/A |
| Boost 求解器 Slices（100 ns） | 2,657 (33%) | 4,509 (55%) | 4,397 (54%) | 3,222 (39%) | 8,160 |
| Boost 求解器 DSP / BRAM | 16 (6%) / 7 (5%) | 16 (6%) / 7 (5%) | 16 (6%) / 7 (5%) | 16 (6%) / 7 (5%) | 288 / 132 |
| 求解器最小延迟 / 最高主频 | 4.969 ns / 201.25 MHz | 4.979 ns / 200.84 MHz | 4.973 ns / 201.09 MHz | 4.973 ns / 201.09 MHz | N/A |
| 求解器实际时序延迟 | 5.000 ns | 5.000 ns | 5.000 ns | 5.000 ns | N/A |
| 相对双精度误差量级（Fig. 8） | 约 $10^{-3}$ 级 | 约 $10^{-3}$ 级 | $10^{-4}\text{--}10^{-5}$ | $10^{-4}\text{--}10^{-5}$ | 双精度基准 |

- **权衡与原稿口径微差**：取消输入乘后截断约增 +65% 面积，而输出端转标准 SFP 的舍入对精度影响更大，故 Design (4) 以 39% Slices 获得 $10^{-4}\text{--}10^{-5}$ 级精度 [pdf:p5 Fig. 8] [pdf:p6 Sec. III]。原稿存在四处细微口径差：① p002 导言大纲误写节号为 Sec. III–V（正文实为 I–IV）[pdf:p2 Sec. I]；② p005 正文称 4 支路电流，Eq. (3) 实为 5 支路电流共 9 维 [pdf:p5 Sec. III]；③ p006 对 Design (4) 漏印 “do not” 致误写为 standard SFP（实为 $w_m^{\text{std}}=34$ 非标准格式）[pdf:p6 Sec. III]；④ p006 写 $k=4$ 仅列 $n_1=n_2=2$（共 8 MAC 对应四簇各 2 个）[pdf:p6 Sec. III]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产编号 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I, Fig. 1 | 题名、作者单位、IPST2011 投稿脚注、摘要、GPP 与 FPGA 步长背景及典型 HILS 框图 | 核对会议归属或引用 HILS 框图 |
| [pdf:p2] | Sec. I, Fig. 2, Sec. II-A, Eq. (1)–(2) | FXP 与 FP 对比、状态空间与节点分析对比、开关 L/C 伴随电路图及 BEM 方程 | 核对 ADC 开关伴随模型与 BEM 公式 |
| [pdf:p3] | Fig. 3(a)–(c), Sec. II-B, Fig. 4 | 三级自定义浮点 MAC 位宽与 Option 1/2 数据通路图、SAT 定义与 $\text{SAF}(5,150)$ 编码表 | 复现 MAC 位宽、移位位置与 SAF 转换 |
| [pdf:p4] | Sec. II-B, Fig. 5, Sec. II-C, Fig. 6(a)–(b) | SAT 加法规则、多 MC 求解器框图、Boost 原电路与伴随电路图及 DSP 空余位分析 | 核对存储划分、共享后级与节点电流编号 |
| [pdf:p5] | Fig. 7, Fig. 8, Sec. III, Eq. (3)–(6) | 负载电压波形对比（Fig. 7）、相对双精度误差对数图（Fig. 8，文本层乱码）、$9\times 9$ 矩阵与开关律 | **必看**：核对 Eq. (5)–(6) 上划线 $\overline{s^n}$ 及 Fig. 8 原图曲线 |
| [pdf:p6] | Table I, Sec. III, Sec. IV | 四套设计 Virtex-5 资源与时序表、20 周期调度、隐式历史项预存及面积精度分析 | 核对 Table I 精确数据与原稿微差 |
| [pdf:p7] | Sec. IV, References [1]–[13] | 结论与未来工作（复杂 PEC 与双精度引擎）及 13 篇参考文献（含 [9] [10] [12]） | 追查 ADC 与 SAT 前作书目 |
