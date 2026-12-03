# Multi-FPGA digital hardware design for detailed large-scale real-time electromagnetic transient simulation of power systems

**作者**：Yuan Chen, Venkata Dinavahi
**出处**：IET Generation, Transmission & Distribution, Vol. 7, Iss. 5, pp. 451–463
**年份**：2013
**DOI**：10.1049/iet-gtd.2012.0374
**Zotero key**：JCK2ZZKM

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统基于串行处理器（DSP、PowerPC、多核 x86 CPU）的大规模实时电磁暂态（EMT）仿真依赖输电线传播延迟进行网络空间解耦；当子系统紧耦合或无真实长线路时需插入人工虚拟线路引入频响误差，且存在子系统间通信延迟、划分方案主观及最大子系统负载不均等局限 [pdf:p1–p2 Sec. 1]。此前基于单 FPGA 的 EMT 硬件仿真仅限于小规模系统 [pdf:p2 Sec. 1]。
- **方法机制（功能分解与多 FPGA 映射）**：
  - **功能分解（Functional Decomposition）**：按元件功能而非电网拓扑划分计算，将集中参数 RLCG（PH1）、输电线（PH2）、电机（PH3）、非线性元件（PH4）、断路器（PH5）与母线/网络求解（PH6）分别映射到独立硬件处理模块（PH），无需人工解耦线路即可并发执行 [pdf:p2 Sec. 2.1, Fig. 1]。
  - **详细元件模型与求解**：集中参数 RLCG 与变压器采用梯形积分伴随电路 [pdf:p3 Sec. 2.2.1, Fig. 2a]；输电线与电缆采用相域频变通用线路模型（ULM） [pdf:p3 Sec. 2.2.2, Fig. 2b]；旋转电机采用 8 阶通用电机模型（UM），机械部分等效为 RLC 网络并通过补偿法与网络迭代接口 [pdf:p3–p4 Sec. 2.2.3, Fig. 2c]；非线性元件（电感、避雷器）采用补偿法结合连续或分段 Newton–Raphson（NR）迭代及并行 Gauss–Jordan 消元求解 [pdf:p3–p4 Fig. 2d, Sec. 2.2.4]；断路器建模为理想定时开关 [pdf:p4 Sec. 2.2.5, Fig. 2e]；网络方程在实时计算中以预计算的稀疏逆导纳矩阵 $Y^{-1}$ 与电流注入向量相乘求解（作者同时指出资源充足时实时 LU 分解亦可行） [pdf:p4 Sec. 2.2.6]。全设计采用 IEEE 32 位浮点格式 [pdf:p2 Sec. 1]。
  - **两级并行与深度流水线**：系统级并行指不同功能模块同时运行，模块级并行指如 ULM 收发端及多相同时计算；同类多元件通过 $n$ 级深度流水线复用同一硬件模块，处理 $m$ 个数据耗时 $(n+m)$ 个时钟周期 [pdf:p4–p5 Sec. 2.3, Fig. 3a]。
  - **多 FPGA 互联与分期调度**：将同类模块集中于同一 FPGA、紧密耦合模块置于相邻 FPGA，以降低跨片 I/O 带宽；每个仿真步长 $\Delta t$ 分为 Period I（网络求解 $v_n$）、Period II（UM 与 NR 迭代求补偿电压 $v_c$，同时 ULM 执行部分卷积）和 Period III（RLCG、UM、ULM 更新历史项）三个阶段 [pdf:p5–p8 Sec. 3.1, Fig. 4b]。
- **可核实边界与未报告项**：
  - **实验实测边界**：在 10-FPGA 开发板（Dini Group DN7020k10，Altera Stratix III EP3SL340）上以 100 MHz 统一时钟完成了 3-FPGA（42 母线/126 节点）与 10-FPGA（420 母线/1260 节点）两个算例 [pdf:p5 Sec. 3] [pdf:p7–p8 Sec. 3.1–3.2] [pdf:p11 Sec. 3.2]。算例 I 仅给出 Bus 2 三相接地故障下 Bus 1 三相电压的示波器实测与 EMTP-RV 离线波形目视对比 [pdf:p8 Sec. 3.1, Fig. 6]。
  - **未报告与待核实项**：全文未报告波形数值误差指标（如 RMSE、最大相对误差）；算例 II（420 母线）未给出波形验证及 10-FPGA 各自的综合资源利用率表与 $f_{\max}$；未在硬件上实现电力电子开关器件模型或多速率（multi-rate）运行（仅在文中声明功能分解天然支持多速率） [pdf:p1–p2 Sec. 1–2.1] [pdf:p7 Table 2] [pdf:p11 Sec. 3.2]；算例 I 正文与 Fig. 4b 写为 8 个 RLCG 模块，而 Fig. 4a 框图标注为 `RLCG Modules x 16`（存在图文标注不一致） [pdf:p5–p7 Sec. 3.1, Fig. 4a, Fig. 4b]；50 μs 下 850/1860 节点的规模上限是基于算例 I 元件比例的解析推算而非实测 [pdf:p11 Sec. 3.3, Fig. 9b–9c]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与变量**：
  - 集中参数离散等效：$i(t)=Gv(t)+i_{\text{hRLCG}(t-\Delta t)}$（$G$ 为等效电导，$i_{\text{hRLCG}}$ 为历史电流） [pdf:p3 Eq. (1)]。
  - ULM 频域有理拟合与时域卷积：$Y_{c,(i,j)}(s)=\sum_{m=1}^{N_p}\frac{r_{Y_c,(i,j)}(m)}{s-p_{Y_c}(m)}+d_{(i,j)}$，$H_{(i,j)}(s)=\sum_{k=1}^{N_g}(\sum_{n=1}^{N_{p,k}}\frac{r_{H,(i,j),k}(n)}{s-p_{H,k}(n)})e^{-s\tau_k}$；时域 $i_k(t)=Gv_k(t)-i_{\text{hline}_k}$，$i_{\text{hline}_k}=Y_c*v_k(t)-2H*i_m(t-\tau)$（$m$ 端对称） [pdf:p3 Eqs. (2)–(5b)]。算例取 $N_p=9$、$N_g=2$、$N_{p,1}=4$、$N_{p,2}=9$ [pdf:p11 Sec. 3.3]。
  - UM 电机与机械方程：$v_{dq0}(t)=-Ri_{dq0}(t)-\frac{2}{\Delta t}\lambda_{dq0}(t)+u(t)+v_{\text{hist}}$，$T_m=J\frac{d\omega}{dt}+D\omega+T_e$ [pdf:p3 Eqs. (6)–(7)]。
  - 非线性补偿与 NR 迭代：$v=v_n-R_{\text{thev}}i$，$v=f(i)$，$J(i^{k+1}-i^k)=v_n-R_{\text{thev}}i^k-f(i^k)$；网络方程 $Yv_n=i$ [pdf:p4 Eqs. (8a)–(10)]。避雷器特性 $i=p(v/V_{\text{ref}})^q$（$q=6, V_{\text{ref}}=8192\text{ V}, p=600\text{ A}$） [pdf:p13 Sec. 7]。
  - 步长分解与 ULM 周期 II 耗时：$\Delta t=t_{p1}+t_{p2}+t_{p3}$，其中 $t_{p1}=t_{\text{NW}}$，$t_{p2}=\max\{t_{\text{ULM}},t_{\text{UM}},t_{\text{NR}}\}_{p2}$，$t_{p3}=\max\{t_{\text{ULM}},t_{\text{UM}},t_{\text{RLCG}}\}_{p3}$；$t_{\text{ULM}}=(34+8\times N_{\text{line}})\times T_f$（$T_f=10\text{ ns}$） [pdf:p11 Eqs. (11)–(13)]。
- **硬件平台与离线基线**：
  - **多 FPGA 平台**：Dini Group DN7020k10，含 10 片 65 nm Altera Stratix III EP3SL340（单片 270,400 组合 ALUT / 340,000 等效 LE、16,272 kbits 块内存、576 个 18-bit 乘法器、12 PLL、1104 用户 I/O；全板 3,380,000 等效 LE、162,720 kbits 内存、5760 个 18-bit 乘法器；相邻片间最多 220 引脚、单端 225 MHz，全局 48-pin MainBus） [pdf:p4–p5 Sec. 2.3, Sec. 3, Fig. 3b]。开发工具为 VHDL + Altera Quartus II，通过 JTAG/USB 下载，经 QSE 接口接 125 MSPS DAC 与示波器采集 [pdf:p5 Sec. 3]。
  - **离线基线**：EMTP-RV，运行于 AMD Phenom II 955（3.2 GHz, 4 核, 16 GB RAM）PC，算例 I 采用 $\Delta t=12\ \mu\text{s}$ [pdf:p8 Sec. 3.1]。
- **核心量化表（单模块资源、算例 I/II 实测与可扩展性）**：

| 指标/配置 | 算例 I（3-FPGA，42 母线） | 算例 II（10-FPGA，420 母线） | 依据来源 |
| --- | --- | --- | --- |
| 电网规模（节点/ULM/UM/RLCG/NR） | 126 / 35 / 10 / 99 / 3 | 1260 / 376 / 100 / 990 / 30 | [pdf:p7–p8 Sec. 3.1–3.2] [pdf:p11 Sec. 3.2] |
| 时钟频率 / 最小实测步长 $\Delta t_{\min}$ | 100 MHz / 11.55 μs | 100 MHz / 36.12 μs | [pdf:p7–p8 Sec. 3.1–3.2] [pdf:p11 Sec. 3.2] |
| 分期耗时 ($t_{p1}$ / $t_{p2}$ / $t_{p3}$) | 0.64 / 6.21（NR 均 3 次迭代）/ 4.70 μs | 论文正文未分项给出 | [pdf:p6 Fig. 4b] [pdf:p8 Sec. 3.1] |
| EMTP-RV 离线单步耗时 | 192 μs（$\Delta t=12\ \mu\text{s}$） | 2120 μs | [pdf:p8 Sec. 3.1] [pdf:p11 Sec. 3.2] |
| 50 μs 步长解析最大节点数 | 850 节点 | 1860 节点 | [pdf:p11 Sec. 3.3, Fig. 9b] |

- **单模块与 3-FPGA 资源利用率**：单模块中 ULM 消耗最大（44,610 ALUT 16.49%、96 DSP 16.67%、707.27 kbits 4.35%），其次为 UM（24,679 ALUT 9.12%、88 DSP 15.27%、870.74 kbits 5.35%）与 NR（11,729 ALUT 4.33%、16 DSP 2.78%、217.39 kbits 1.33%） [pdf:p4 Table 1]。算例 I 三片 FPGA 总逻辑利用率与 $f_{\max}$ 分别为：FPGA0（5 ULM）96% / 100.4 MHz（DSP 83%）、FPGA1（6 UM + 2 NR）80% / 136.9 MHz（DSP 97%）、FPGA2（16 N/W + RLCG + Switch + Control）35% / 170.8 MHz（Pins 52%） [pdf:p5 Sec. 3.1] [pdf:p7 Table 2]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表/公式定位 | 核心内容摘要与回查触发条件 |
| --- | --- | --- |
| [pdf:p1] | Title, Abstract, Sec. 1 | 论文题名、作者、DOI、摘要及传统多处理器实时 EMT 仿真背景；核对文献元数据与商用仿真器背景时回查。 |
| [pdf:p2] | Sec. 1, Sec. 2.1–2.2, Fig. 1 | 传统线路解耦四点局限、功能分解概念与 Fig. 1（PH1–PH6 结构）；核对功能分解定义与 32 位浮点声明时回查。 |
| [pdf:p3] | Sec. 2.2.1–2.2.3, Fig. 2(a–e), Eqs. (1)–(7) | RLCG、ULM、UM、非线性与开关离散等效电路及核心数学方程；核对 ULM 拟合式或 UM 补偿接口框图时回查。 |
| [pdf:p4] | Sec. 2.2.4–2.3, Eqs. (8a)–(10), Table 1 | NR 迭代与网络求解方程、EP3SL340 器件规格及 Table 1 单模块精确资源表；核对各功能模块 ALUT/DSP/内存占比时回查。 |
| [pdf:p5] | Sec. 2.3, Sec. 3–3.1, Fig. 3(a–b) | 四级流水线示意、DN7020k10 10-FPGA 开发板实拍（22×7.5 in.）及 3-FPGA 模块分配原则；核对硬件板卡参数与跨片布局准则时回查。 |
| [pdf:p6] | Sec. 3.1, Fig. 4(a–b) | 3-FPGA 互联架构图（含 `RLCG Modules x 16` 标注）与时空调度图（含 Period I–III 各模块精确微秒耗时）；核对步长分解明细时回查。 |
| [pdf:p7] | Sec. 3.1, Table 2, Fig. 5 | 3-FPGA 综合资源利用率与 $f_{\max}$ 表、42 母线（改良 IEEE 39 节点）单线图及元件流水线映射；核对 3-FPGA 瓶颈资源与拓扑时回查。 |
| [pdf:p8] | Sec. 3.1–3.2, Fig. 6(a–b), Fig. 7 | Bus 2 故障下 Bus 1 电压示波器与 EMTP-RV 波形对比（20→15 kV）、420 母线 10× 互联单线图及元件清单；核对故障暂态对比与算例 II 规模时回查。 |
| [pdf:p9] | Sec. 3.2, Fig. 8(a–b) | 10-FPGA 硬件架构图与算例 II 元件分配图（注：本页大图因图像接口 token 上限未能直接目视展开，核对 10-FPGA 内部连线与分期细节需直接回查源 PDF）。 |
| [pdf:p10] | Sec. 3.3, Fig. 9(a–c) | 各模块耗时随流水元件数线性变化曲线、3/10-FPGA 最小步长-节点数曲线及 FPGA 数量-规模-步长 3D 曲面；核对扩展性曲线趋势时回查。 |
| [pdf:p11] | Sec. 3.2–3.3, Sec. 4, Eqs. (11)–(13) | 算例 II 实测步长（36.12 μs vs 2120 μs）、步长解析公式、ULM 阶数参数、50 μs 下 850/1860 节点结论及全文总结；核对性能解析式时回查。 |
| [pdf:p12] | Sec. 5–7, Fig. 10 | NSERC 致谢、34 篇参考文献及附录输电线杆塔几何尺寸图（30 m/28 m/6 m，相间距 4.87 m）；核对参考文献或线路杆塔几何时回查。 |
| [pdf:p13] | Sec. 7 (Appendix), Table 3 | 35 条 ULM 线路长度分类、UM 同步机电气/机械参数（Table 3）、避雷器非线性公式与负荷/变压器参数；复现算例 I 仿真参数时回查。 |
