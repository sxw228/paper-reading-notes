# Compensation Method for Parallel and Iterative Real-Time Simulation of Electromagnetic Transients

**作者**：Boris Bruned, Jean Mahseredjian, Sebastien Dennetière, Julien Michel, Marco Schudel, Nicloas Bracikowski
**出处**：IEEE Transactions on Power Delivery, Vol. 38, No. 4, pp. 2302–2310
**年份**：2023
**DOI**：10.1109/TPWRD.2023.3238422
**Zotero key**：I7PMA3DJ

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：在配电网或 HVDC 换流站内部，因缺乏大于仿真步长的线路自然传播时延（line-delay, LD），无法直接基于传输线时延解耦并行；插入人工时延（delay-based, DB / stubline）会引入精度与数值稳定性问题，而传统 BBD 分解在含开关或非线性元件需反复重分解时效率不佳 [pdf:p1 Sec. I]。论文将用于线性网络的补偿法（Compensation Method, CM）扩展为面向非线性网络的迭代补偿法（Iterative CM），用于多核 CPU 实时电磁暂态（EMT）与硬件在环（HIL）仿真 [pdf:p1 Abstract, Sec. I]。

**方法机制**：
1. **BBD 到 SBBD 变换与迭代求解**：通过切割零阻抗导线将网络划分为 $n$ 个子网 $N_1$–$N_n$，以连通矩阵 $\mathbf{S}_i$（切割支路左节点 $+1$、右节点 $-1$）及补偿电流 $\mathbf{i}_m$ 建立 BBD 方程 $\mathbf{Ax}=\mathbf{b}$，并转化为单边带块对角（SBBD）形式，各子网采用稀疏 LU 分解并行求解 [pdf:p2–p3 Sec. II.A, Fig. 1, Eq. (1)–(3)]。每时间步依次执行：开路并行求内部源电压贡献 $\hat{\mathbf{b}}_i$ 与接口开路电压 $\hat{\mathbf{b}}_m$；单位电流注入法并行求边界矩阵 $\mathbf{C}_i$（戴维南阻抗）与接口阻抗 $\mathbf{C}_m$；求解补偿电流 $\mathbf{C}_m\mathbf{i}_m=\hat{\mathbf{b}}_m$；并行电压叠加 $\mathbf{v}_i=\hat{\mathbf{b}}_i-\mathbf{C}_i\mathbf{i}_m$ [pdf:p2 Sec. II.A, Eq. (4)–(7)]。
2. **非线性与开关处理**：非线性元件（如二极管、变压器磁饱和）在工作点线性化为分段诺顿等值并入 $\mathbf{Y}_i,\mathbf{i}_i$，开关以二值电阻（$R_{\text{on}}/R_{\text{off}}$）建模；更新电压 $\mathbf{v}_i$ 后若检测到开关状态或非线性分段变化则重构方程并继续迭代，直至收敛 [pdf:p2–p3 Sec. II.A]。当部分子网为纯线性时，其时间步内戴维南等值不变，可在迭代期间挂起等待 [pdf:p3 Sec. II.A–II.B]。
3. **两级并行与多线程同步**：第一级按线路自然时延（LD）分网，第二级在无自然时延子网内人工选定 CM 切割点；每个子网和补偿任务各映射到一个线程并绑定独立 CPU 核，经共享内存通信 [pdf:p3 Sec. II.B]。迭代同步采用 3 道屏障（Barrier 1 汇集戴维南等值、Barrier 2 广播 $\mathbf{i}_m$、Barrier 3 广播收敛标志 IterFlags），含纯线性子网时增设 Barrier 4 [pdf:p3–p4 Sec. II.B, Fig. 2]。

**验证范围与未报告项**：
- **验证覆盖**：4 组工业级算例，均基于 OP5031 多核 Intel Xeon E5（3.2 GHz）Linux 实时仿真机（非 FPGA），包括：① GHOST 663 节点配网微网（线性，对比 SEQ/DB/CM）[pdf:p4–p5 Sec. III.A]；② IFA2000 LCC-HVDC（线性含换相开关，离线与 SIL，对比 LD 与桥级/极级 LD+CM）[pdf:p5–p6 Sec. III.B]；③ Eleclink MMC VSC-HVDC（非线性开关二极管，离线/SIL 及实物控保装置 HIL）[pdf:p6–p7 Sec. III.C.1]；④ IFA2000 双大型变压器合闸磁饱和（两点分段非线性，实物控保 HIL）[pdf:p7–p8 Sec. III.C.2]。
- **前提、边界与未报告项**：CM 切割点由人工选定 [pdf:p3 Sec. II.B]；CM 切分可能增大子网导纳矩阵条件数（如 IFA2000 Sellindge 侧原条件数 $10^{23}$ 导致桥级 CM 数值失稳，需在 Proc 2、3 切割点附近串联 $10^{-10}\ \Omega$ 小电阻稳定）[pdf:p5–p6 Sec. III.B]；未涉及防发散/防卡死迭代策略（指出 EMTP 已有相关技术但不在本文范围）[pdf:p2 Sec. II.A]；未报告单步具体迭代次数统计、HIL 实测绝对误差 $e\%$（仅离线报告）、以及所涉开关 $R_{\text{on}}/R_{\text{off}}$ 取值 [pdf:p3 Sec. II.A]、[pdf:p6–p8 Sec. III.C]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **BBD 与 SBBD 并行求解** [pdf:p2 Eq. (2)–(7)]：$\mathbf{Y}_i\hat{\mathbf{b}}_i=\mathbf{i}_i$，$\mathbf{Y}_i\mathbf{C}_i=\mathbf{S}_i^T$，$\mathbf{C}_m\mathbf{i}_m=\hat{\mathbf{b}}_m$，$\mathbf{v}_i=\hat{\mathbf{b}}_i-\mathbf{C}_i\mathbf{i}_m$；两子网特例下 $(Z_{\text{th}1},v_{\text{th}1})=(\mathbf{S}_1\mathbf{C}_1,-\mathbf{S}_1\hat{\mathbf{b}}_1)$，$\hat{\mathbf{b}}_3=v_{\text{th}2}-v_{\text{th}1}$，$\mathbf{C}_3=Z_{\text{th}1}+Z_{\text{th}2}$ [pdf:p3 Eq. (8)–(11)]。
- **相对误差定义** [pdf:p3 Eq. (12)]：$e\%=100\times(\|\tilde{\mathbf{f}}-\mathbf{f}\|_2/\|\mathbf{f}\|_2)$（以 SEQ 或纯 LD 为参考）。

**硬件平台配置**：Arch1 为 OP5031 64-bit Linux（32 核，双 Xeon E5 3.2 GHz 16 核）；Arch2 为 OP5031 32-bit Linux（32 核，同 CPU）；Arch3 为 OP5031 32-bit Linux（16 核，双 Xeon E5 3.2 GHz 8 核）配 IO 板连接实物控保副本 [pdf:p5 Sec. III.A]、[pdf:p6 Sec. III.B–III.C]。

| 测试算例与类型 | 平台与步长 | 对比方法与核数 | 加速比 / 实时性能 | 数值精度 $e\%$ | 位置 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| GHOST 663 节点配网（线性） | Arch1，离线 100 μs / 实时最小无超步 | SEQ(2核) vs DB(5核) vs CM(5核) | 离线均步 65/24/32 μs；稳态实时 68/29/38 μs；暂态实时 246/46/115 μs；暂态加速比 DB 5.35×、CM 2.14× | PV RMS 电压：CM $5.44\times10^{-4}\%$ vs DB $2.35\%$ | [pdf:p5 Table I, Fig. 4–5] |
| IFA2000 LCC-HVDC（线性开关） | Arch2，30 μs，±272 kV，200 MW | LD(4核) vs 极级 LD+CM(6核) vs 桥级 LD+CM(10核) | LD 实时超步；LD+CM 无超步；桥级比极级快 15%、比 LD 快 47% | 离线桥级 LD+CM 直流电压 $0.17\%$ | [pdf:p5–p6 Sec. III.B, Fig. 6–9] |
| Eleclink MMC-HVDC（非线性 SIL） | Arch2，10 μs，±320 kV，500 MW | Iter. LD(5核) vs Iter. LD+CM(7核) | Iter. LD 连续超步；Iter. LD+CM 10 μs 无超步，性能提升 40% | 离线直流电压 $0.013\%$（无迭代出现振荡） | [pdf:p6–p7 Sec. III.C.1, Fig. 10–12] |
| Eleclink MMC-HVDC（非线性 HIL） | Arch3 + 控保副本，30 μs，1000 MW，150 ms 故障 | Iter. LD(3核) vs Iter. LD+CM(5核) | 实时 HIL 性能提升 40% | 直流电压波形与 Iter. LD 一致（未报告 $e\%$） | [pdf:p6–p7 Sec. III.C.1, Fig. 13–16] |
| IFA2000 变压器合闸（磁饱和 HIL） | 控保副本，40 μs，300 MW，三相 128/129/119 ms 合闸 | Iter. LD(5核) vs Iter. LD+CM(8核) | 40 μs 无超步，性能提升 40% | 波形与 Iter. LD 一致；无迭代时出现虚假过电压 | [pdf:p7–p8 Sec. III.C.2, Fig. 17–21] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心元素 | 内容摘要与回查触发条件 |
| :--- | :--- | :--- |
| p1 | Title, Abstract, Sec. I | 元数据、无自然时延场景下 LD/DB/BBD 局限及迭代 CM 研究定位 [pdf:p1]。核对作者单位与引言综述时回查。 |
| p2 | Sec. II.A, Fig. 1, Eq. (1)–(7) | 导线切割多子网图（Fig. 1）、BBD/SBBD 矩阵推导及 7 步迭代求解流程 [pdf:p2]。复现算法矩阵步骤时必查。 |
| p3 | Sec. II.A–II.B, Sec. III, Eq. (8)–(12) | 两子网戴维南对应关系、开关二值电阻与线性子网挂起机制、多核屏障同步及 2-范数误差公式 [pdf:p3]。核对同步逻辑时回查。 |
| p4 | Sec. III.A, Fig. 2–3 | 迭代 CM 三任务三屏障流程图（Fig. 2）与 GHOST 663 节点配网 5 核切割图（Fig. 3）[pdf:p4]。核对同步屏障与配网节点数时必查。 |
| p5 | Sec. III.A–III.B, Table I, Fig. 4–7 | GHOST 性能表（Table I，原 PDF 为嵌入图）、PV 电压/无功波形（Fig. 4–5）及 IFA2000 桥级/极级切割图（Fig. 6–7）[pdf:p5]。核对 Table I 精确值时必查。 |
| p6 | Sec. III.B–III.C.1, Fig. 8–11 | IFA2000 直流电压与最重核耗时（Fig. 8–9）、Eleclink MMC 切割图与有无迭代直流电压对比（Fig. 10–11）[pdf:p6]。核对条件数稳定电阻与迭代消振时回查。 |
| p7 | Sec. III.C.1–III.C.2, Fig. 12–17 | Eleclink SIL/HIL 耗时与波形、RTE 实时仿真实验室照片（Fig. 13）、Eleclink 与 IFA2000 变压器合闸 HIL 映射图 [pdf:p7]。核对 HIL 核数分配时必查。 |
| p8 | Sec. III.C.2, Sec. IV, Appendix, Fig. 18–21 | 变压器合闸直流电压、核耗时及有无迭代交流过电压对比（Fig. 18–21）；结论及附录（CM 与 BBD/MATE/SSN 理论联系）[pdf:p8]。核对磁饱和迭代效应与方法关联时必查。 |
| p9 | References [10]–[30] | 参考文献列表（含 Dommel [11]、Tinney [12]、MATE [27]、SSN [28] 及作者前作 [15]）[pdf:p9]。追溯理论来源时回查。 |
