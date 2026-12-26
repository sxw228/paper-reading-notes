# Development of a field-programmable gate array-based real-time generic solver for power electronics circuits with arbitrary configurations

**作者**：Yuan Chen, Jiadai Liu, Hui Ding, Yi Zhang
**出处**：High Voltage, Vol. 10, No. 1, pp. 47–55
**年份**：2025
**DOI**：10.1049/hve2.70001
**Zotero key**：9HZNJ357
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
商用多核处理器实时仿真器（如 RTDS）受限于顺序计算机制，小步长通常约 2.5 μs，难以满足 10 kHz 及以上开关频率电力电子系统的数百纳秒级仿真与损耗评估需求 [pdf:p1 Sec. 1]。本文提出基于 FPGA 的通用电力电子实时电磁暂态求解器（GPES），面向任意拓扑（而非 MMC 等专用电路），在 128 节点/256 支路规模下实现高精度亚微秒级实时仿真 [pdf:p1–p2 Sec. 1]。

### 方法机制
1. **常导纳 $LC$ 开关与后向欧拉（BE）离散**：开关导通/关断分别等效为小电感 $L$ 与小电容 $C$，用 BE 构建 Dommel 等效支路；利用 BE 自动消振阻尼特性省去梯形法（TR）关断电容串联阻尼电阻，强制 $G_L = G_C$ 使节点导纳矩阵 $\boldsymbol{G}$ 恒定，仿真前预求逆即可 [pdf:p2 Sec. 2.1, Fig. 1, Eq. (1)]。
2. **支路历史电流直接求解**：电力电子电路节点数常少于支路数，常规节点法 $\boldsymbol{G}^{-1}\boldsymbol{I}_n = \boldsymbol{V}_n$ 汇总节点注入电流耗时；GPES 改用 $N \times B$ 逆支路导纳矩阵 $\boldsymbol{G}_{\mathrm{ib}}$ 直接乘以支路历史电流 $\boldsymbol{I}_{\mathrm{hb}}$ 求节点电压 $\boldsymbol{V}_n$，再递归更新 $\boldsymbol{I}_{\mathrm{hb}}$ [pdf:p2–p3 Sec. 2.2, Eqs. (2)–(5)]。第 $b$ 支路（接节点 $n_1, n_2$）对应的 $\boldsymbol{G}_{\mathrm{ib}}$ 第 $b$ 列由 $\boldsymbol{G}^{-1}$ 第 $n_1$ 列减第 $n_2$ 列离线求得 [pdf:p3 Sec. 2.2]。
3. **两阶段高精度数值策略**：小步长下大电容电导与小电感电导并存导致 $\boldsymbol{G}$、$\boldsymbol{G}^{-1}$ 病态，32 位单精度浮点易严重截断（如 $2000.000005$ 截断为 $2000.0$）[pdf:p3 Sec. 2.3, Fig. 2, Eqs. (6)–(7)]。GPES 在离线准备阶段用 128 位四倍精度浮点（1 符号、15 指数、112 尾数）生成 $\boldsymbol{G}, \boldsymbol{G}^{-1}, \boldsymbol{G}_{\mathrm{ib}}$，FPGA 运行阶段用定制 48 位浮点（1 符号、8 指数、39 小数位），并用 $\boldsymbol{G}_{\mathrm{ib}}$ 直接相乘避免大数相减截断 [pdf:p3–p4 Sec. 2.3, Eq. (8)]。
4. **并行流水 FPGA 架构与接口**：在 Xilinx Virtex-7（VC707 开发板）以 200 MHz 实现网络求解与历史项更新两模块，各含 24 个全并行流水计算单元（CU1–CU24）[pdf:p4–p5 Sec. 3.1–3.2, Fig. 4]。每 CU 含 8 并行乘法器、3 级 7 加法器与 1 累加器，每拍从 BRAM 读 8 组数据流水累加，单拍输出 24 个节点电压 [pdf:p4–p5 Sec. 3.2, Figs. 4–5]。电路经 RSCAD 编译，通过 1.25 步长 Bergeron 传输线与 RTDS 主网解耦，光纤提供 RTDS、AO、DI 和 Aurora 四类接口 [pdf:p4 Sec. 3.1, Fig. 3]。

### 精确边界条件
- **已验证范围**：单板最大 128 节点、256 支路，步长 200 ns（$\le 24$ 节点/支路）至 1270 ns（满容量）[pdf:p2 Sec. 1]、[pdf:p5 Sec. 3.3, Eq. (9)]；已用 3 套 GPES 协同验证三相 2.25 MW 电力电子变压器（PET，每相 6 级联 FB + 6 DAB，单板 47 节点/102 支路，步长约 0.39 μs）的启动、稳态与直流输出参考 1.0→0.9 p.u. 阶跃动态，并与 RTDS 处理器预测电阻开关模型比对 [pdf:p5–p8 Sec. 4.1–4.2, Figs. 6–13]。
- **显式前置条件**：依赖 $LC$ 开关常导纳假设与数百纳秒下 BE 精度近似 [pdf:p2 Sec. 2.1]；需 RSCAD 离线四倍精度预处理及传输线/短桩线解耦 [pdf:p3–p4 Sec. 2.3, 3.1]、[pdf:p7 Fig. 10]；PET 算例中 DAB 仅做占空比 0.5 两电平移相方波调制，交流侧外环仅稳全桥电容电压、内环 $i_q^*=0$ [pdf:p5–p6 Sec. 4.1]。
- **本文未涵盖或未报告**：未报告处理器对照基线步长与硬件配置；未提供波形定量误差指标（仅并排波形目视对照）[pdf:p7–p8 Figs. 11–13]；未给出 48 位与 32/64 位浮点在 PET 算例的定量精度/资源对比；未展开历史更新模块硬件细节 [pdf:p5 Sec. 3.2]；未报告 PET 的 $LC$ 开关参数值与损耗定量结果；未做外接实物控制器/Aurora 闭环 HIL 实测；未写明 VC707 具体 Virtex-7 芯片型号。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **常导纳 $LC$ 约束（BE）** [pdf:p2 Eq. (1)]：$G_L = \Delta t / L = C / \Delta t = G_C$（$\Delta t$ 为步长，$L, C$ 为通/断等效元件）。
- **逆支路导纳网络方程与历史电流递归** [pdf:p2–p3 Eqs. (2)–(5)]：$\boldsymbol{G}_{\mathrm{ib}}\boldsymbol{I}_{\mathrm{hb}} = \boldsymbol{V}_n$，$\boldsymbol{I}_{\mathrm{hb}}(t) = \boldsymbol{I}_{\mathrm{fctr}}\boldsymbol{I}_{\mathrm{hb}}(t-\Delta t) + \boldsymbol{V}_{\mathrm{fctr}}\boldsymbol{V}_b(t)$（$\boldsymbol{G}_{\mathrm{ib}}\in\mathbb{R}^{N\times B}$ 最大 $128\times 256$，$\boldsymbol{I}_{\mathrm{fctr}}, \boldsymbol{V}_{\mathrm{fctr}}$ 为 BE 支路常系数）。*原稿笔误注记：Eq. (4) 中 $\boldsymbol{G}_{\mathrm{ib}}$ 列标至 255，但 $\boldsymbol{I}_{\mathrm{hb}}$ 末项印作 $I_{\mathrm{hb}127}$（按 256 支路应为 $I_{\mathrm{hb}255}$）[pdf:p3 Eq. (4)]。*
- **步长公式（200 MHz，5 ns/拍）** [pdf:p5 Eq. (9)]：
  $$T_1 = 17 + \operatorname{ceil}\!\left(\frac{N_{\mathrm{bran}}}{8}+1\right)\operatorname{ceil}\!\left(\frac{N_{\mathrm{node}}}{24}\right),\; T_2 = 17 + 2\operatorname{ceil}\!\left(\frac{N_{\mathrm{bran}}}{24}\right),\; T = 5(T_1 + T_2)$$
  *原稿口径微差注记：正文将 `ceil` 述为“nearest integer”，按 128 节点/256 支路得 1270 ns 核验实为向上取整；Sec. 3.2 述 256 支路单节点流水为 $16+256/8=48$ 拍，而 Eq. (9) 常数项为 17 且括号含 $+1$；PET 单相（47 节点/102 支路）代入 Eq. (9) 为 360 ns，Sec. 4.2 报告实际步长约 0.39 μs，原文未解释差值 [pdf:p5 Sec. 3.2–3.3]、[pdf:p8 Sec. 4.2]。*
- **DAB 传输功率** [pdf:p6 Eq. (10)]：$P_{\mathrm{DAB}} = \frac{v_{\mathrm{in}}v_{\mathrm{out}}n_{\mathrm{tr}}}{2\pi f_{\mathrm{sw}} L_{\mathrm{DAB}}}\varphi(1-|\varphi|/\pi)$（$L_{\mathrm{DAB}}=L_{\mathrm{lk}}+L_{\mathrm{aux}}$，$\varphi$ 为原副边方波移相角）；$N_{\mathrm{sm}}$ 台并联 DAB 载波移相 $180^\circ/N_{\mathrm{sm}}$ 时主导谐波为 $2.0 N_{\mathrm{sm}} f_{\mathrm{sw}}$ [pdf:p6 Sec. 4.1]。

### 实验与仿真配置
- **硬件与软件**：Xilinx Virtex-7（VC707），Vivado 综合实现，200 MHz，24 CU，RSCAD 编译 [pdf:p4–p5 Sec. 3.1–3.3]。
- **病态算例（Fig. 2）**：$C=1000\ \mu\text{F}$、双 $L=0.1\text{ H}$、$\Delta t=0.5\ \mu\text{s}$，对应 $G_L=5.0\times 10^{-6}\text{ S}$、$G_C=2000.0\text{ S}$ [pdf:p3 Fig. 2, Eqs. (6)–(8)]。
- **PET 算例（Sec. 4）**：3 套 GPES（每相 1 块）经 SS-to-GPES / SS-to-SS 传输线与 RTDS Sub-Step 解耦 [pdf:p7 Fig. 10]。电网 10 kV (LL, rms)、50 Hz、$Z_s=3.5\,\Omega+j\omega\cdot 0.1\text{ mH}$；AC–DC 每相 6 级联 FB（1.5 kV、4700 μF/FB，200 Hz 单极性双频正弦 PWM，PI 均压，2.25 MW）；DAB 每相 6 路（1.5 kV、50 μF/DAB，1.0 kHz 移相方波 PWM，变压器 1.5 kV:1.5 kV、0.125 MW、1.0 kHz、漏抗 36.7%，2.25 MW，负载 $1\,\Omega$）[pdf:p5 Sec. 4.1]、[pdf:p8 Sec. 4.2]。基线为 RTDS 处理器预测电阻开关模型 [pdf:p8 Sec. 4.2]。

### 核心量化结果表

**表 A：VC707 FPGA 资源利用率（200 MHz，24 CU，48 位定制浮点）** [pdf:p5 Table 1]

| 资源项 | 已用数量 | 可用总量 | 利用率（%） |
|---|---:|---:|---:|
| LUT | 281,196 | 303,600 | 92.62 |
| LUTRAM | 4,457 | 130,800 | 3.41 |
| FF | 155,623 | 607,200 | 25.63 |
| BRAM | 622 | 1,030 | 60.39 |
| DSP | 1,263 | 2,800 | 45.11 |
| IO | 82 | 700 | 11.71 |
| GT | 9 | 28 | 32.14 |
| BUFG | 6 | 32 | 18.75 |

**表 B：GPES 规模与步长汇总** [pdf:p1–p2 Sec. 1]、[pdf:p5 Sec. 3.3, Eq. (9)]、[pdf:p8 Sec. 4.2]

| 算例 / 规格 | 节点数 | 支路数 | 报告步长 | 备注 |
|---|---:|---:|---:|---|
| 最小步长上限 | $\le 24$ | $\le 24$ | 200 ns | 含六脉波三相整流器（6 节点/14 支路）[pdf:p5 Sec. 3.3] |
| 单相 PET（单板） | 47 | 102 | 约 0.39 μs | 6 FB + 6 DAB；Eq. (9) 算得 360 ns [pdf:p8 Sec. 4.2] |
| 单板最大容量 | 128 | 256 | 1270 ns | 满规模最大步长 [pdf:p5 Sec. 3.3] |
| 处理器 RTDS 参照 | 未单列 | 未单列 | 约 2.5 μs | 引言所述商用多核处理器典型小步长 [pdf:p1 Sec. 1] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节 / 资产 | 展示内容 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1 Sec. 1] | 题名、Abstract、Sec. 1 | 论文元信息、商用 RTDS（~2.5 μs）瓶颈与 FPGA 综述 | 核对出处（High Voltage 2025）、作者单位与动机 |
| [pdf:p2 Sec. 2.1–2.2] | Sec. 1、2.1–2.2、Fig. 1、Eqs. (1)–(3) | GPES 四特征、$LC$ 开关 Dommel 图与 $\boldsymbol{G}_{\mathrm{ib}}$ 方程 | 回查 BE 省去阻尼电阻依据与 $\boldsymbol{G}_{\mathrm{ib}}$ 起点 |
| [pdf:p3 Sec. 2.2–2.3] | Sec. 2.2–2.3、Fig. 2、Eqs. (4)–(7) | 展开式 (4)（$I_{\mathrm{hb}127}$ 笔误）、式 (5)、病态算例 Fig. 2 与 128/48 位浮点 | 核查 48 位位宽（1+8+39）、Fig. 2 参数与式 (4) 笔误 |
| [pdf:p4 Sec. 3.1–3.2] | Sec. 2.3、3.1–3.2、Eq. (8)、Figs. 3–4 | $\boldsymbol{G}_{\mathrm{ib}}$ 数值 (8)、系统接口框图（Fig. 3）与 24 CU 架构（Fig. 4） | 核查光纤接口布局与单 CU 8 乘 7 加 1 累加器结构 |
| [pdf:p5 Sec. 3.3, Table 1] | Sec. 3.2–3.3、4–4.1、Fig. 5、Table 1、Eq. (9) | CU1 流水时序（Fig. 5）、资源表（Table 1）、步长式 (9) 与 PET 参数 | 核对 LUT 92.62% 瓶颈、步长式与 PET 额定参数 |
| [pdf:p6 Sec. 4.1, Figs. 6–8] | Sec. 4.1、Figs. 6–8、Eq. (10) | PET 主拓扑与 FB/DAB（Fig. 6）、DAB 波形（Fig. 7）、等效电路（Fig. 8）与功率式 (10) | 核对 PET 接线、DAB 移相功率与 $dq$/均压控制 |
| [pdf:p7 Sec. 4.2, Figs. 9–11] | Sec. 4.1–4.2、Figs. 9–11 | 电容均压双路径（Fig. 9）、三 FPGA 解耦互联（Fig. 10）、启动对比波形（Fig. 11） | 回查多 FPGA 传输线解耦布局与启动暂态一致性 |
| [pdf:p8 Sec. 4.2, Figs. 12–13] | Sec. 4.2、Sec. 5、Figs. 12–13 | 稳态 AC 侧与 18 路 FB 电容电压（Fig. 12）、1.0→0.9 p.u. 阶跃动态（Fig. 13） | 回查稳态波形、均压收敛与动态跟踪对照 |
| [pdf:p9 Sec. 5, Refs] | Sec. 5、声明、ORCID、Refs [1]–[22] | 结论收尾、数据声明、22 条参考文献与引用格式 | 核查引文谱系与标准引用格式 |
