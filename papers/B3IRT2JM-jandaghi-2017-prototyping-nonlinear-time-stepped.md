# Prototyping of Nonlinear Time-Stepped Finite Element Simulation for Linear Induction Machines on Parallel Reconfigurable Hardware

**作者**：Behzad Jandaghi, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 64, No. 10, pp. 7711–7720
**年份**：2017
**DOI**：10.1109/tie.2017.2698402
**Zotero key**：B3IRT2JM
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：二维非线性时步 FEM 分析单边短初级直线感应电机（LIM）耗时长，瓶颈在每步与每次牛顿-拉夫逊（NR）迭代求解稀疏线性方程组 [pdf:p1 Sec. I]。不同于非零元位置固定的常规 FPGA 求解器，LIM 铁心饱和与运动使矩阵稀疏模式与数值持续变化，故提出时变稀疏直接求解器与 FPGA 加速原型 [pdf:p1–p2 Sec. I]。
- **方法机制**：
  - **场离散与运动**：磁矢位 $A$ 经向后欧拉与一阶三角形伽辽金离散，气隙运动带法逐时间步重划网格 [pdf:p2 Fig. 1]；单极距配反周期与齐次 Dirichlet 边界，NR 求非线性并积分算电磁力 [pdf:p2–p3 Sec. II-A]。
  - **左视 Gilbert–Peierls 求解器**：为避双端口 BRAM 行列置换，保留边界节点使雅可比 $J_g$ 稀疏、对角占优且非对称 [pdf:p3 Sec. II-B]。BRAM 存完整 $J_g$（便于装配与原地存 $U+L-I$），配 6 辅助数组：SNZL 与 SNZU（首非零元，$1\times N$）、NNZL 与 NNZU（列非零元数，$1\times N$）、NZRL 与 NZRU（行号，$1\times NNZ$）[pdf:p3–p4 Sec. II-B]。每步仅首轮 NR 在 S4_0 识别非零元与注入元，后续迭代复用辅助数组完成 LU、前代与回代 [pdf:p4 Fig. 2]、[pdf:p8 Sec. III]。
  - **流水并行 RTL**：VHDL、32 位单精度浮点、7 态 FSM（S0–S6，S4 含 5 子态）[pdf:p4–p5 Sec. II-C–II-D]。横向流水对齐延迟，纵向并行独立循环 [pdf:p5 Fig. 3]；单元 $3\times 3$ 累加受双端口 BRAM 限占 9 周期加写回 7 周期，节拍 16 周期 [pdf:p4 Sec. II-C]。
- **精确边界条件**：
  - **已验证范围**：21 极工业 LIM 的 1 极距二维模型（547 节点、986 单元）映射至 Virtex-7 XC7VX485T，在满半载、多滑差及 5 档步长下对比 JMAG-Designer 场、波形、力与耗时，满载电动区 6–14 Hz 滑差叠试验台实测力 [pdf:p6–p8 Sec. III]。
  - **显式前置条件**：单极距反周期忽略纵向端部效应 [pdf:p3 Sec. II-A]；片上 BRAM 存完整 $J_g$ 限约千节点规模 [pdf:p9 Sec. III]；周期按 NR 3 迭代（容差 $10^{-3}$）计 [pdf:p8 Sec. III]；单步 49.2 ms 大于步长（10 μs–1 ms），属离线加速原型，实时 HIL 列为未来工作 [pdf:p1 Abstract]、[pdf:p9 Sec. IV]。
  - **未涵盖与未报告**：无 3-D、21 极整机及外扩 RAM 或部分重配置实现 [pdf:p6–p9 Sec. III]；Table IV 未单列 DSP；未报板卡型号、ISE 与 JMAG 版本、JMAG 容差与线程、通信耗时、功耗、$B\text{–}H$ 点数与插值、实测定量误差及是否含主元选取 [pdf:p3–p8 Sec. II–III]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：涡流方程 $\nabla\cdot(\frac{1}{\mu}\nabla A^{t+\Delta t})-\sigma\frac{A^{t+\Delta t}-A^t}{\Delta t}+J_s^{t+\Delta t}=R$，插值 $A=\sum_{i=1}^3\frac{p_i+q_ix+r_iy}{2D}A_i$ 经伽辽金积分得单元矩阵 [pdf:p2 Eqs. (1)–(7)]；全局与 NR 式 $S_gA^{t+1}=b_g$、$A^{t+1}_{i+1}=A^{t+1}_i-J_g^{-1}(S_gA^{t+1}_i-b_g)$、$J_gX=S_gA^{t+1}_i-b_g$ 与雅可比 $J(n,k)=S(n,k)+\frac{2}{D\nu^2}\frac{\partial\nu}{\partial B^2}(\sum_l S(n,l)A_l)(\sum_l S(k,l)A_l)$ [pdf:p3 Eqs. (8)–(17)]；电磁力 $F_p=\frac{1}{\mu_0}\sum_l B_xB_y\mathrm{d}l$、$F_l=\frac{1}{\mu_0}\sum_l(B_x^2-B_y^2)\mathrm{d}l$（原文照录）[pdf:p3 Eqs. (15)–(16)]；滑差 $sf_s=f_s-\frac{v_x}{2h}$ [pdf:p7 Eq. (20)]；92 Hz 满载全场相对误差：磁密 1.97%、涡流 2.64% [pdf:p6 Eqs. (18)–(19)]。
- **实验配置**：LIM 长 3.33 m、宽 26.67 cm、重 1136 kg、气隙 1 cm、21 极、$0.762+j1.187$ MVA、PF 0.54、效率 78%、铝耗 87.1 kW、铜耗 59.98 kW、杂散耗 0.87 kW、铝电导率 $3.25\times 10^7$ S/m、优度因数 67.78；速 26.82 m/s、满载 1541 $\text{A}_{\text{RMS}}$（4 支路）、53–123 Hz（滑差 -35 至 +35 Hz）[pdf:p5 Table I]、[pdf:p6–p8 Sec. III]。XC7VX485T 经 ISE 映射（延迟除 20、加减 7、乘 5、BRAM 读 1 周期）；基线为 i7-2600（3.4 GHz）同网格 JMAG-Designer（64 位、ICCG）；导轨试验台 load cells 测力、10 kHz 闭环控 10 mm 气隙（实测 94–102 Hz）[pdf:p4–p8 Sec. II–III]。
- **核心量化表**（据 [pdf:p8 Table II–IV]）：

| FSM（3 迭代） | 首迭代 Clks | 2与3迭代 | 资源（总量） | 占用 | 占比 |
|---|---:|---:|---|---:|---:|
| S0运动、S5力、S6复位 | 512、739、21 173 | — | BRAM（37 080 kb） | 12 742 kb | 34% |
| S1饱和、S2方程、S3边界 | 434、16 443、76 023 | 各×2 | Regs（607 200） | 24 294 | 4% |
| S4 小计 | 3 548 564 | 2 477 019×2 | LUTs（303 600） | 27 291 | 8% |
| S4_0、S4_1、S4_2 | 1 071 545、2 352 627、58 328 | 0、×2、×2 | Slices（75 900） | 8 741 | 11% |
| S4_3前代、S4_4回代 | 33 543、32 521 | 各×2 | LUT-FF pairs | 20 059 | 67% |
| 单步总计 | 8 803 726 | 49.2 ms @ 178.9 MHz | IOBs（700）、DSP | 83、未单列 | 11%、— |

| 步长 (s) | 1e-3 | 5e-4 | 1e-4 | 5e-5 | 1e-5 | 汇总与极值 |
|---|---:|---:|---:|---:|---:|---|
| 1 s JMAG (s) | 480 | 960 | 4 740 | 9 450 | 47 320 | 平均加速 9.73×、时钟 5.59 ns [pdf:p1 Abstract] |
| 1 s FPGA (s) | 49.2 | 97.9 | 487.4 | 974.0 | 4 870.3 | 单步平均 49.2 ms [pdf:p1 Abstract] |
| 加速、误差(%) | 9.75、1.97 | 9.80、1.83 | 9.72、1.80 | 9.70、1.80 | 9.71、1.77 | 推力≤30 kN、悬浮≤70 kN、零滑差 50 N [pdf:p6–p7 Sec. III] |

- **原稿微差**：Fig. 3–4 公式号（至 Eq. (22)）与正文（力 Eqs. (15)–(16)、最高 Eq. (20)）错位，Fig. 4 `Algorithm 1 line .` 留空、`Drichlet` 拼误 [pdf:p5 Fig. 3–4]；p004 印 `size(Jb)` 余作 `Jg` [pdf:p4 Sec. II-B]；Table IV LUTs 标 8%（实 8.99%），LUT-FF pairs 67% 未列分母 [pdf:p8 Table IV]；Table I 长 3.33 m、21 极与 p008 滑差 6–14 Hz 对应 94–102 Hz（同步 88 Hz）微差 [pdf:p5 Table I]、[pdf:p8 Sec. III]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产定位 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. I | 题录、指标（9.73×、49.2 ms、5.59 ns）与综述 | 核元数据与问题背景 |
| [pdf:p2] | Fig. 1、Eqs. (1)–(7) | 单极距、边界、运动带网格与单元矩阵 | 核网格与单元公式 |
| [pdf:p3] | Sec. II-A–II-B、Eqs. (8)–(17) | NR 雅可比、力积分与 6 辅助数组 | 核雅可比、力式与边界 |
| [pdf:p4] | Fig. 2、Alg. 1、Sec. II-B–II-D | 注入元映射、LU 伪代码与 16 周期 II | 追 LU 寻址与节拍 |
| [pdf:p5] | Fig. 3–4、Table I | 流水并行通路、7 态 FSM 与 LIM 表 | 核寄存器与旧编号微差 |
| [pdf:p6] | Fig. 5、Eqs. (18)–(19) | 92 Hz 磁密矢量、电流、磁密云图与误差 | 对比场分布与精度 |
| [pdf:p7] | Fig. 6–7、Eq. (20) | Scope 波形、四象限力曲线与试验台 | 核满半载与实测范围 |
| [pdf:p8] | Table II–IV、Sec. III | 10 kHz 闭环、周期、加速与资源表 | 精核 8,803,726 Clks |
| [pdf:p9] | Sec. III–IV、Refs [1]–[24] | 千节点上限、外扩、结论（HIL 未来） | 核规模、HIL 与致谢 |
| [pdf:p10] | Refs [25]–[40]、Biographies | 后半参考文献与作者履历 | 追引文与课题组脉络 |
