# Real-Time FEM Computation of Nonlinear Magnetodynamics of Moving Structures on FPGA for HIL Emulation

**作者**：Behzad Jandaghi, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 65, No. 10, pp. 7709–7718
**年份**：2018
**DOI**：10.1109/tie.2018.2801843
**Zotero key**：C95T96KI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
既有电机 HIL 多用等效电路/$d$–$q$/空间谐波/磁等效电路或离线 FEM 多维电感表（预处理大且结构变更须重算）[pdf:p1–p2 Sec. I]。运动电机直接跑非线性时步 TLM-FEM 有两瓶颈：机械运动令每步刚度阵改变须重做 LU；阻抗失配致 TLM 迭代多，串行解大量解耦非线性单元耗时高[pdf:p1–p2 Sec. I]。

### 方法机制
1. **TLM 单元解耦**：将 2-D 涡流场三角形单元等效为非线性电导、电容与电流源网络，以无损时延传输线（TLM）解耦非线性与时域项使步内导纳阵 $\mathbf{Y}_0$ 恒定；每轮迭代在发送端解线性网，接收端用 N–R 独立解各单元 $3\times 3$ 非线性方程更新入射波[pdf:p2–p3 Sec. II-A]。
2. **有限位置预计算 LU**：因 $\mathbf{Y}_0$ 与频率、电流/电压及转速无关，仅运动改变刚度阵；采用运动带将气隙静止边离散为 48 个位置（PN），重划气隙等边三角形网格并在 CPU 离线预计算 48 组稀疏 LU 存入 BRAM，在线按 PN 切换 $L/U$，仅算稀疏前代与回代[pdf:p3–p5 Sec. II-B/III-A]、[pdf:p8 Sec. IV-C]。
3. **FPGA 并行流水架构**：XCVU9P 上以 32-b 单精度浮点、非阻塞纯逻辑（0 DSP）纵向并行+横向深度流水实现（延迟：除/开方 28、加/减 12、乘 8、比较 2、RAM/Mux 1 周期）；接收端以 N–R 嵌套 Cramer 法则求解（含 $B^{(e)}=0.6$ 饱和判别），前代/回代按列串行按行并行，6 组双口 BRAM 按 CCS 存 $L/U$，六模块 FSM 经 `cmd`/`dn` 调度[pdf:p4–p6 Sec. III]。

### 精确边界条件
- **已验证范围**：1.41 MVA 磁浮 SLIM 单极距 2-D 模型（583 节点、1,008 单元、48 PN），XCVU9P 157.77 MHz 达成 2 ms 最小步长[pdf:p6 Sec. IV-A]、[pdf:p8–p9 Sec. IV-C/D]。验证含：DAC–示波器时域阶跃（18.5→26 m/s、69→92 Hz、1541→1386 A）[pdf:p6 Fig. 7]；宽工况力–速曲线（$I_1=1541\text{ A}_{\mathrm{rms}}$ 与 $0.5I_1$，$f_1=92\text{ Hz}$ 至 $0.25f_1$，0–40 m/s 对比 Jmag-Designer）[pdf:p6–p7 Fig. 8]；转差 6–14 Hz 损耗与力曲线（26.82 m/s, 1541 A 对比实测/Jmag-Designer/MATLAB FEM/离线 TLM）[pdf:p7–p8 Fig. 9–10]；磁密/电流密度云图（1541 A, 92 Hz）[pdf:p8 Fig. 11]。
- **显式前置条件**：单极距 2-D $A_z$、反周期 $A=-A'$ 与外边界 $A=0$，忽略横向与纵向端部效应；初级铜耗忽略集肤效应，次级背铁铁耗忽略[pdf:p2 Sec. II-A]、[pdf:p4 Fig. 2]、[pdf:p7 Sec. IV-B]；结构变更须重做离线 LU 预处理[pdf:p8–p9 Sec. IV-C/D]；固定 $\nu_{\mathrm{TLM}}^{(e)}=1000\text{ m/H}$、$T_{\mathrm{TLM}}=0.5\text{ ms}$、$n_{\mathrm{TLM}}=4$、$n_{\mathrm{N\text{-}R}}=3$（容差 $10^{-3}$）[pdf:p9 Sec. IV-D]；互联 μs/ns 步长控制器/变流器时须对 PWM 电压作数字积分[pdf:p9 Sec. IV-D]。
- **本文未涵盖或未报告**：硬件为开环激励经 DAC 接示波器，未联实体变流器/控制器闭环 HIL[pdf:p6 Sec. IV-A]；未验证旋转电机、3-D 或全 21 极距模型[pdf:p7 Sec. IV-B]、[pdf:p9 Sec. V]；未报告定量误差百分比表、各位置 NNZ、CPU 预处理耗时、铁心 $B$–$H$ 材料参数、电磁力显式公式、功耗、64-b 硬件综合及位置数灵敏度量化表[pdf:p4–p9 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **涡流 FEM**[pdf:p2 Eq. (1)–(4)]：$\nabla\cdot\nu\nabla A-\sigma\partial A/\partial t+J_s=0$，$\mathbf{G}(\mathbf{A})\mathbf{A}+\mathbf{C}\partial\mathbf{A}/\partial t=\mathbf{I}$；$G_{ii'}^{(e)}=-\frac{\nu^{(e)}}{4\Delta^{(e)}}(q_iq_{i'}+r_ir_{i'})$，$I_i^{(e)}=\frac{J_s^{(e)}\Delta^{(e)}}{3}$，$C_{ii'}^{(e)}=-\frac{\sigma^{(e)}\Delta^{(e)}}{12}$，$C_{i0}^{(e)}=\frac{4\sigma^{(e)}\Delta^{(e)}}{12}$。
- **TLM 行波与线性网**[pdf:p2–p3 Eq. (5)–(8)]：${}_k^n\mathbf{A}_S={}_k^n\mathbf{A}_S^i+{}_k^n\mathbf{A}_S^r$，${}_k^n\mathbf{I}_S=({}_k^n\mathbf{A}_S^r-{}_k^n\mathbf{A}_S^i)/Z_0$，${}_k^n\mathbf{A}_R={}_k^n\mathbf{A}_S^r+{}_{k+1}^n\mathbf{A}_S^i$，${}_k^n\mathbf{I}_R=({}_k^n\mathbf{A}_S^r-{}_{k+1}^n\mathbf{A}_S^i)/Z_0$；$[\mathbf{Y}_0]\,[{}_k^n\mathbf{A}_S]=[\mathbf{I}_n({}_k^n A_S^i)]+[\mathbf{I}]$，$Y_{0G_{ii'}}^{(e)}=-\frac{\nu_{\mathrm{TLM}}^{(e)}}{4\Delta^{(e)}}(q_iq_{i'}+r_ir_{i'})$，$Y_{0C_{ii'}}^{(e)}=-\frac{\sigma^{(e)}\Delta^{(e)}}{6T_{\mathrm{TLM}}}$，$Y_{0C_{i0}}^{(e)}=\frac{4\sigma^{(e)}\Delta^{(e)}}{6T_{\mathrm{TLM}}}$。
- **接收端 $3\times 3$ 非线性方程**[pdf:p3 Eq. (9)]：$Y_{0G_{ii'}}^{(e)}({}_k^n A_{G_{ii'}}^r-{}_{k+1}^n A_{G_{ii'}}^i)=G_{ii'}^{(e)}({}_k^n A_{G_{12}},{}_k^n A_{G_{23}},{}_k^n A_{G_{31}})({}_k^n A_{G_{ii'}}^r+{}_{k+1}^n A_{G_{ii'}}^i)$（原稿各 $G_{ii'}$ 均带上标 $(e)$）；次级转差频率原稿印作 $sf_s=f_s-V_x/2\pi h$[pdf:p7 Sec. IV-B]。

### 实验与硬件配置
- **样机与网格**：1.41 MVA 工业 SLIM（3.33 m×26.67 cm、1,136 kg、21 极距、气隙 1 cm）[pdf:p6 Sec. IV-A]；单极距 583 节点（NNO）、1,008 单元、48 PN[pdf:p4 Sec. III-A]、[pdf:p8 Sec. IV-B]。
- **硬件与对照**：XCVU9P（157.77 MHz）、约 20,000 行 VHDL、Vivado 实现、JTAG 下载、FMC–DAC–示波器[pdf:p6 Fig. 5]、[pdf:p9 Sec. IV-D]；每 PN 占 6 组 CCS RAM（`val` 32-b×NNZ、`ind` $\log_2^{\mathrm{NNO}}$×NNZ、`ptr` $\log_2^{\mathrm{NNZ}}$×NNO）[pdf:p4–p5 Sec. III-A]。对照含样机实测、Jmag-Designer（ICCG, 64-b）、MATLAB FEM（Gilbert–Peierls LU, 64-b）及离线 TLM（64-b）[pdf:p7–p8 Sec. IV-B]。

### 核心量化表

**表 A：XCVU9P 资源占用（Table I 未单列 DSP，正文说明浮点 IP 纯逻辑 0 DSP）[pdf:p4 Sec. III-A]、[pdf:p8 Table I]**

| 模块 | LUT | LUTRAM | FF | BRAM |
|---|---:|---:|---:|---:|
| Movement / Power supply | 2,726 / 6,097 | 135 / 467 | 3,527 / 10,616 | 2.5 / 5 |
| TLM source / Force | 56,407 / 14,090 | 2,894 / 889 | 90,752 / 19,864 | 20 / 9 |
| Forward/Backward | 14,692 | 118 | 8,657 | 2,064 |
| Next incident / Others | 118,442 / 552 | 7,344 / 20 | 156,611 / 812 | 15 / 0 |
| **Total（占用率）** | **213,006 (18.02%)** | **11,867 (2.01%)** | **290,839 (12.30%)** | **2,115.5 (97.94%)** |

**表 B：最坏位置（PN = 34）延迟（157.77 MHz → 最小步长 2 ms）[pdf:p8 Fig. 13]、[pdf:p9 Table II]**

| 模块 | 单次时钟 | 迭代数 | 每步时钟 |
|---|---:|---:|---:|
| Movement / Power / Force | 565 / 346 / 201 | 1 | 565 / 346 / 201 |
| TLM source / Boundary | 17,605 / 162 | $n_{\mathrm{TLM}}$ | 70,420 / 648 |
| Forward / Backward | 28,849 / 28,877 | $n_{\mathrm{TLM}}$ | 115,396 / 115,508 |
| Next incident potential | 1,796 | $n_{\mathrm{TLM}}\times(n_{\mathrm{N\text{-}R}})$ | 12,464* |
| **Total** | — | — | **315,548 Clks** |

- **时域阶跃实测**[pdf:p6 Fig. 7]：$t=0\text{ s}$（18.5 m/s, 69 Hz, 1541 A）推/悬浮力 26,000 / 11,110 N（图标 11.1 kN）；$t=1\text{ s}$（26 m/s, 92 Hz）28,100 / 19,000 N；$t=2\text{ s}$（1386 A）22,800 / 15,400 N。
- **原稿微差注记**：① Table II Next incident 行 1,796×$(4\times 3)=21,552$ 与表列 12,464 不一致（原文未释，各行之和精确为 315,548 Clks）[pdf:p9 Table II]；② 正文写 $\mathbf{I}_n=2{}_k^n A_S^i$ 未显式乘 $Y_0$，Eq. (6) 分母印作 $Z0$[pdf:p3 Eq. (6)]；③ Fig. 8 正文称 $[0\text{–}40]\text{ m/s}$，横轴画至 60 m/s[pdf:p7 Fig. 8]；④ Fig. 10 题注列 5 法（含 conventional TLM 与 novel RT-TLM），图例印 `Propulsion, {Experimental, Jmag Designer, FEM, RT-TLM, Pre-calculated}` 且共用于悬浮力曲线[pdf:p7 Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产编号 | 展示内容与关键事实 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 标题/摘要/Nomenclature | 全题、作者、IEEE TIE 2018 信息与 DOI、符号表、引言开篇 | 核对元数据与符号 |
| [pdf:p2] | Eq. (1)–(4) | TLM 文献脉络与贡献；2-D 涡流 FEM 方程与单元等效电路 | 核对单元矩阵推导 |
| [pdf:p3] | Fig. 1, Eq. (5)–(9) | TLM 单元解耦电路与格图；行波/$\mathbf{Y}_0$/接收端非线性方程；预计算 LU | 核对解耦原理与公式原貌 |
| [pdf:p4] | Fig. 2 | SLIM 单极距几何与边界；并行度；32-b 纯逻辑 IP 延迟与 CCS | 核对几何边界与流水延迟 |
| [pdf:p5] | Fig. 3, Fig. 4 | 下一入射磁矢势（0.6 饱和判别与 Cramer）及前代/回代架构；六模块 FSM | 核对数据通路与 FSM 调度 |
| [pdf:p6] | Fig. 5, Fig. 6, Fig. 7 | XCVU9P–DAC–示波器平台；1.41 MVA SLIM 样机；五通道实拍阶跃波形 | 核对硬件平台与实拍波形 |
| [pdf:p7] | Fig. 8, Fig. 9, Fig. 10 | 8 工况力–速曲线；损耗–转差曲线；五方法力–转差对比 | 核对曲线贴合度与图例差异 |
| [pdf:p8] | Fig. 11, Table I, Fig. 12–13 | 磁密/电流云图；Table I 资源（BRAM 97.94%）；布局图；PN 周期曲线 | 核对 BRAM 瓶颈与 PN=34 峰值 |
| [pdf:p9] | Table II, 结论, Ref [1]–[15] | 各模块周期（315,548 Clks→2 ms）；多速率 PWM 积分接口讨论与结论 | 核对步长账与多速率前提 |
| [pdf:p10] | Ref [16]–[27], 作者简介 | 参考文献续完与两位作者简历 | 追溯 TLM 基础与前序文献 |
