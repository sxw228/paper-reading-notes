# Fine-grained hardware resource optimization and design for FPGA-based real-time simulation of large-scale renewable energy generations

**作者**：Yanfei Li, Zhiying Wang, Xiaopeng Fu, Peng Li, Ligang Zhao, Xiaoshan Wu
**出处**：International Journal of Electrical Power and Energy Systems, Vol. 169, 110754
**年份**：2025
**DOI**：10.1016/j.ijepes.2025.110754
**Zotero key**：TVEYNHN9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与范围**：大规模可再生能源（REG）实时 EMT 仿真分电气与控制侧求解；强非线性发电单元及控制器置于控制侧，其规模与资源消耗高于电气侧 [pdf:p1 Sec. 1]。传统 FPGA 方案凭经验手建控制块，并行不足且换算例须重设计 [pdf:p2–p3]。本文聚焦控制侧浮点算术级优化、流水线架构与自动 HDL 生成；电气求解器沿用前作 [33] [pdf:p3]、[pdf:p5]。
- **方法三环节**：① **算术级建模与调度**：以 Intel FPGA 的 ALM/BMB 量化浮点算术单元、MUX 与 FIFO 需求；反馈环插单步长延时消除迭代不确定性，将浮点操作建为 DAG（边权为输出延迟），用 Floyd-Warshall 求最长路径周期 Tmin [pdf:p3–p4 Sec. 2.1–2.2]。在依赖、Tmin、周期并发上限及跨周期 FIFO 约束下最小化加权资源，经二进制标志与大 M 法线性化求解 INLP，输出单元数、操作起止与指派 [pdf:p5 Sec. 2.3]。② **五模块流水线架构**：含全局控制（Timer+Signal Generator）、数据整合（`LPM_MUX`）、核心计算（`ALTFP_MULT` 等浮点 IP）、数据存储缓冲（`FIFO`）及电气求解模块；同构子系统连续流水输入 [pdf:p5–p6 Fig. 2]、[pdf:p12–p13]。③ **三层嵌套模板自动 HDL 生成**：输入文件含单元总数与每操作 6 项标签（本操作及前驱类型、单元号、起始时刻）；模板分静态（通用 IP）、动态（时序/端口参数）与三层嵌套对象（四模块→实例化单元→信号端口），自动输出 Verilog [pdf:p7–p8 Fig. 4–5]。
- **边界与未报告项**：在单块 Intel Stratix V（EP5SGSMD5K2F40C2）+ PCIe 宿主机上完成数字实时仿真并对比 PSCAD/EMTDC，未做外接控制器 HIL，异构多 FPGA 列为后续工作 [pdf:p8 Fig. 6]、[pdf:p11]。FPGA 变流器用开关函数模型且反馈环插单步长延时（PSCAD 用 Ron/Roff 同步求解），PMSG 用传递函数经受控电流源并网 [pdf:p8–p9]。未报告：优化求解器与耗时、wALM/wBMB 与单位资源常数、浮点位宽、DSP 占用、优化前后单元/MUX/FIFO 数量明细及 HDL 生成/综合耗时 [pdf:p3–p5]、[pdf:p7–p10]。
- **原稿微差**：① 符号表记 FIFO/MUX 常数为 AFIFO/BFIFO/AMUX [pdf:p2]，Eq. (4)–(6) 写 LFIFO/MFIFO/LMUX [pdf:p3]；Eq. (20) 上界写 nl（余处 Nl）[pdf:p5]；Fig. 1 目标写 min∑(RALM+RBMB) 而 Eq. (13) 为加权和 [pdf:p4–p5]。② tEND 在 Eq. (23)–(26) 指 nss 子系统输入结束时刻 [pdf:p5]，在 Table 1 中对应输出完成时刻 tSTA+tLAT [pdf:p6]。③ PV 正文称总 ALM 降 37.0% [pdf:p8]，按 Table 2（77.8%→48.5%）直算为 37.66%（绝对差 29.3%）；摘要与结论称降约 30% [pdf:p1]、[pdf:p11]，对应两算例总 ALM 绝对百分点降幅（PV 29.3%、WT 29.9%）[pdf:p9–p10]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：① 资源需求 [pdf:p3 Eq. (1)–(6)]：RALM = γALM_MUX + γALM_FIFO + ∑ n_i^AU γ_{i,ALM}^AU，RBMB = γBMB_FIFO + ∑ n_j^AU γ_{j,BMB}^AU；γALM_MUX = LMUX ∑ n_m^in N_m，FIFO 消耗与缓冲标志 δ_FIFO 之和成正比。② 最短周期 [pdf:p4 Eq. (7)–(12)]：Floyd-Warshall 更新距离矩阵 DFW（直连取延迟，余 −∞）与路由矩阵 RFW，得 Tmin = max(DFW)。③ 优化与线性化 [pdf:p5 Eq. (13)–(27)]：min f = wALM·RALM + wBMB·RBMB，约束含依赖 δ_AU(tSTA_m,j + tLAT_m) ≤ tSTA_l,i、时限 tSTA_l,i + tLAT_l ≤ Tmin、并发 max_t nPD_t,l ≤ nAU_l 与非零等待 d ≠ 0 ⇒ δ_FIFO = 1；线性化满足 δPD_t = δPD_{t-1} + δSTA_t − δEND_t、∑_t δPD_t = nss 及 |d| ≤ δ_FIFO·M。
- **示例与配置**：① **Park 变换 Ud（11 操作：4 加、5 乘、1 sin、1 cos）**：1 加法器（7 clk，3 路复用含加减）、2 乘法器（5 clk）、1 sin（36 clk）、1 cos（35 clk），总 49 clk；#2 输出 x2 第 8 clk 就绪、#4 第 32 clk 启动，FIFO 缓 24 clk [pdf:p5–p6 Fig. 3, Table 1]。② **算例**：对比手工设计 [30] 与同步长 PSCAD [pdf:p8]。PV-REG 含 15 组 10 kW 光伏（4 mH/10 μF，0.18/4.16 kV，Udc-Q+内环+MPPT），2.70 s PV #4 A 相跌至 0.2 p.u. 持续 0.18 s [pdf:p8–p9]、[pdf:p13]；WT-REG 含 15 台 1.5 MW 直驱 PMSG（105 kg·m²、120 极对、直流 1500 V/55 mF，0.575/34.5/115 kV），1.35 s WTG #4 A 相跌至 0.4 p.u. 持续 0.18 s [pdf:p9–p10]、[pdf:p13]。

| 算例（步长） | 方案 | 总 ALM/BMB | 控制 ALM/BMB | 电气 ALM/BMB | f | 控制周期/时间 | 电气/总时间 | 对 PSCAD 误差 |
|---|---|---|---|---|---|---|---|---|
| PV-REG：导纳~400，控制 2,850 节点（9 μs）[pdf:p8–p9] | Proposed | 48.5%/56.4% | 14.0%/0.3% | 34.5%/56.1% | 160 MHz（表未列） | 323 clk/2.02 μs | 8.91/8.91 μs | <0.5%（摘要）；Fig. 8(f) Udc 误差（峰值未报） |
| 同上 | Traditional | 77.8%/56.3% | 43.3%/0.2% | 34.5%/56.1% | 160 MHz（表未列） | 325 clk/2.03 μs | 8.91/8.91 μs | 未单列 |
| WT-REG：导纳 601，控制 6,525 节点（10 μs）[pdf:p9–p10] | Proposed | 58.2%/54.7% | 21.4%/0.5% | 36.8%/54.2% | 155 MHz | 333 clk/2.15 μs | 9.81/9.81 μs | <0.5%（摘要）；Fig. 10(f) 转速误差（极值未报） |
| 同上 | Traditional | 88.1%/54.6% | 51.3%/0.4% | 36.8%/54.2% | 125 MHz | 351 clk/2.81 μs | 12.16/12.16 μs（超时） | 未单列 |

注：电控并行，总耗时由电气侧决定；WT-REG 传统方案因 ALM 88.1% 降频至 125 MHz，致电气侧超 10 μs [pdf:p9–p10 Table 2–3]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节/图表 | 核心事实与回查场景 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. 1 | 题录、摘要（9/10 μs、降约 30%、<0.5%）与控制瓶颈 |
| [pdf:p2] | Nomenclature、Sec. 1 | 符号表（AFIFO/BFIFO/AMUX/nss）与综述；查微差 |
| [pdf:p3] | Sec. 1、Sec. 2.1–2.2 | 贡献、Eq. (1)–(6)（LFIFO/MFIFO/LMUX）、延时与 DAG |
| [pdf:p4] | Fig. 1、Sec. 2.2 | 优化流程图（12 类算术图标）与 Eq. (7)–(12) |
| [pdf:p5] | Sec. 2.3、Sec. 3.1–3.2 | INLP 与线性化 Eq. (13)–(27)（nss 流水）、五模块职责 |
| [pdf:p6] | Fig. 2–3、Table 1 | 五模块互联（2m 乘/3n 加复用）、Park DAG/时序与周期表 |
| [pdf:p7] | Sec. 3.3、Fig. 4 | 6 项标签（Item 1–6）、三层嵌套模板图与 HDL 生成步骤 |
| [pdf:p8] | Fig. 5–6、Sec. 4–4.1 | HDL 流程图、Stratix V+PCIe 实物图、PV 效率与误差归因 |
| [pdf:p9] | Fig. 7–8、Table 2、Sec. 4.2 | 15 PV 拓扑图、Table 2 资源耗时与 PV #2 波形/误差 |
| [pdf:p10] | Fig. 9–10、Table 3 | 15 PMSG 拓扑图、Table 3（125 MHz 超时）与 WTG #1 波形 |
| [pdf:p11] | Sec. 5、Appendix A | 结论、多 FPGA 展望、CRediT、基金号与 GitHub 链接 |
| [pdf:p12] | Appendix A（代码图） | 105 行 Verilog 图（LPM_MUX/ALTFP_MULT/FIFO；纯图） |
| [pdf:p13] | Appendix B–D、Ref. [1] | 四模块 RTL 原理图（Glogal_Control）与 PV/PMSG 参数表 |
| [pdf:p14] | References [2]–[37] | 参考文献（含传统手工设计 [30] 与电气侧前作 [33]） |
