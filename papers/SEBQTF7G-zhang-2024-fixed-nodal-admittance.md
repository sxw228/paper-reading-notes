# General Linearized Model of Voltage Source Converter With Fixed Nodal Admittance Matrix

**作者**：Fei Zhang, Wei Gu, Yuanshi Zhang, Liwei Wang, Wei Li
**出处**：IEEE Transactions on Power Electronics (Letters), Vol. 39, No. 10, pp. 12143–12148
**年份**：2024
**DOI**：10.1109/TPEL.2024.3409537
**Zotero key**：SEBQTF7G

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：含大量电压源变流器（VSC）的电网电磁暂态实时仿真中，传统二值电阻（$R_{\text{ON}}/R_{\text{OFF}}$）开关模型在每次开关动作后均需重构并求逆节点导纳矩阵（NAM）；L/C 伴随离散电路（ADC）模型虽可保持固定 NAM，但引入虚拟电感/电容会导致虚拟功率损耗与数值振荡，需亚微秒级极小步长；现有开关函数模型依赖前向欧拉等显式积分实现解耦（引入一步时延），且脉冲封锁工况需外加二极管或改动等效电路 [pdf:p1–p2 Sec. I, Fig. 1]。本文提出一种基于改进欧拉法的通用线性化 VSC 固定导纳伴随电路模型 [pdf:p1–p2 Abstract, Sec. I]。

**方法机制**：
1. **端口状态空间建模**：以含直流分裂电容 $C$（上/下电容电压 $v_{\text{cap\_p}}, v_{\text{cap\_n}}$）和交流电感 $L$（三相电流 $i_{sa},i_{sb},i_{sc}$）的两电平 VSC 为对象，以开关状态 $SW_{\text{up}j},SW_{\text{low}j}$ 表达桥臂输出电压与电容电流，建立 5 维状态方程；状态矩阵 $\mathbf{A}$ 仅非对角块含开关状态，输入矩阵 $\mathbf{B}=\text{diag}(1/C,1/C,1/L,1/L,1/L)$ 为恒定对角阵 [pdf:p2 Sec. II.A, Fig. 2, Eq. (1)–(8)]。
2. **改进欧拉离散与无时延恒导纳伴随电路**：对状态方程采用改进欧拉法（先以显式欧拉预测 $\tilde{\mathbf{x}}(k+1)$，再代入梯形格式校正），消去预测值后得到无迭代递推式 [pdf:p2–p3 Sec. II.B, Eq. (9)–(12)]。由于 $\mathbf{G}=\frac{T_s}{2}\mathbf{B}$ 恒定且对角，直流与交流端口自然解耦为诺顿/戴维南伴随电路，等效电阻 $R_{L\_\text{equ}}=2L/T_s$、$R_{C\_\text{equ}}=T_s/(2C)$ 恒定不变，非线性开关效应全部归入历史项 $\mathbf{x}_{\text{his}}(k)$，且无界面一步时延 [pdf:p3 Sec. II.C, Eq. (13)–(18)]。
3. **脉冲封锁与步内插值**：脉冲封锁（pulses-blocked）时所有 IGBT 门极置 0，按上一拍二极管导通状态及电流/端压正负号更新 $SW_{\text{diode}}(k)$ 并直接代入历史项公式；上下二极管全关断（断流高阻态）时置 $i_{j\_\text{his}}=-v_j(k)/R_{L\_\text{equ}}$，无需外加二极管或改动主电路 [pdf:p3 Sec. II.D, Eq. (19)–(20)]。为提升大步长精度，基于 $k-1$ 与 $k$ 时刻参考波 $v_{\text{ref}}$ 和载波 $v_{\text{car}}$ 及其斜率预测步内开关切换时刻，以占空比 $d=T_{\text{on}}/T_s$（单步多次开关则累加导通时间）替代 0/1 开关状态 [pdf:p3–p4 Sec. II.E, Fig. 3, Eq. (21)–(22)]。

**验证范围与未报告项**：
- **验证覆盖**：在 OP4610XG 实时仿真机（AMD Ryzen 3.8 GHz CPU + Xilinx Kintex-7 FPGA）上实现模型，配合 imperix B-Box 3.0 控制器通过 IO 板搭建闭环 $PQ$ 控制 HIL 平台 [pdf:p4 Sec. III, Fig. 4]；对比离线 IGBT/二极管详细模型（参考）与外加二极管的开关函数模型 [11]，覆盖 20 μs 开环（0–0.5 s 电容充电、0.5–1 s 脉冲使能、1 s 脉冲封锁）、50 μs 步内插值对比 1 μs/50 μs 详细模型、闭环 HIL 功率阶跃（$-1$ 至 $-0.5$ p.u.）以及 5–40 台 VSC 规模加速比测试 [pdf:p4–p5 Sec. III, Fig. 5–8]。
- **前提、边界与未报告项**：推导未计入开关导通电阻 $R_{\text{on}}$（采用理想 0/1 开关函数）[pdf:p2 Sec. II.A]；虽宣称适用于不同/多电平 VSC 拓扑，但全文推导与实验仅基于两电平 VSC，未给出多电平拓扑实测算例 [pdf:p2–p4 Sec. I–III]；未说明模型在 OP4610XG 上具体部署于 CPU 还是 FPGA，亦未报告单步实测耗时（μs）、FPGA 资源占用、闭环 HIL 定量误差及大规模 40 台 VSC 测试的具体步长与拓扑连接方式 [pdf:p4–p5 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **状态空间与改进欧拉递推** [pdf:p2–p3 Eq. (6)–(14)]：$\mathbf{x}(k+1)=\mathbf{G}\mathbf{u}(k+1)+\mathbf{x}_{\text{his}}(k)$，其中 $\mathbf{G}=\frac{T_s}{2}\mathbf{B}$，$\mathbf{x}_{\text{his}}(k)=\mathbf{M}\mathbf{x}(k)+\mathbf{N}\mathbf{u}(k)$，$\mathbf{M}=T_s\mathbf{A}(\mathbf{I}+\frac{T_s}{2}\mathbf{A})+\mathbf{I}$，$\mathbf{N}=\frac{T_s}{2}(\mathbf{I}+T_s\mathbf{A})\mathbf{B}$。
- **恒定伴随等效电阻** [pdf:p3 Eq. (17)–(18)]：$R_{L\_\text{equ}}=\frac{2L}{T_s}$，$R_{C\_\text{equ}}=\frac{T_s}{2C}$。
- **脉冲封锁判据与断流历史电流** [pdf:p3 Eq. (19)–(20)]：$SW_{\text{diode}}(k)=1$ 当 $(SW_{\text{diode}}(k-1)=1 \land I_{\text{diode}}>0)$ 或 $(SW_{\text{diode}}(k-1)=0 \land V_{\text{diode}}>0)$；上下管均关断时 $i_{j\_\text{his}}=-v_j(k)/R_{L\_\text{equ}}$。
- **步内插值占空比输出** [pdf:p3–p4 Eq. (21)–(22)]：$d=T_{\text{on}}/T_s$，$v_{\text{con}j}(t)=d_{\text{up}j}(t)v_{\text{dc\_p}}(t)-d_{\text{low}j}(t)v_{\text{dc\_n}}(t)$。

**测试系统参数（Table I）与硬件配置**：实时仿真机 OP4610XG（AMD Ryzen 3.8 GHz CPU + Xilinx Kintex-7 FPGA），控制器 imperix B-Box 3.0；系统参数：$T_s=20\ \mu\text{s}$，额定功率 $P=300\text{ kW}$，直流电压 $V_{\text{dc}}=3\text{ kV}$，交流线电压有效值 $V_{\text{ac}}=1.5\text{ kV}$，交流电感 $L=15\text{ mH}$，直流电容 $C=3.3\text{ mF}$，载波频率 $f_{\text{car}}=5\text{ kHz}$ [pdf:p4 Sec. III, Table I]。

| 测试项目 / 对比维度 | 工况与步长 | 对比对象 | 核心定量/定性结果 | 位置 |
| :--- | :--- | :--- | :--- | :--- |
| 开环无插值精度 | 20 μs，5 kHz，充电/使能/封锁三阶段 | 详细模型 vs 开关函数模型 [11] vs 本文模型 | 稳态相对 2-范数误差 < 0.6%，较开关函数模型更接近详细模型 | [pdf:p4 Sec. III, Fig. 5] |
| 开环步内插值精度 | 本文 50 μs vs 详细模型 1 μs / 50 μs | 详细模型（1 μs 与 50 μs） | 本文 50 μs 插值波形接近 1 μs 详细模型，50 μs 详细模型误差大 | [pdf:p4–p5 Sec. III, Fig. 6] |
| 闭环 HIL 测试 | $PQ$ 控制，5 s 时功率 $-1\to -0.5$ p.u. | 离线详细模型 | 波形吻合，微小差异归因于控制器与仿真机间通信时延 | [pdf:p4–p5 Fig. 4, Fig. 7] |
| 多 VSC 仿真加速比 | 5 / 10 / 20 / 30 / 40 台 VSC | 详细模型（基准 1）、开关函数模型 | 40 台 VSC 时约比开关函数模型快 8 倍、比详细模型快 100 倍 | [pdf:p4–p5 Sec. III, Fig. 8] |
| 方法定性对比（Table II） | L/C ADC vs 开关函数 vs 本文 | 固定 NAM / 封锁模式 / 消虚拟损耗 / 效率 | L/C ADC：√ / √ / × / ☆；开关函数：With delay / Extra diodes / √ / ☆☆；本文：√ / √ / √ / ☆☆☆ | [pdf:p5 Table II] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心元素 | 内容摘要与回查触发条件 |
| :--- | :--- | :--- |
| p1 | Title, Abstract, Sec. I, Fig. 1 | 元数据、二值电阻/L-C ADC/开关函数法局限综述及单开关 L/C ADC 示意图（Fig. 1）[pdf:p1]。核对作者、基金及 ADC 对比背景时回查。 |
| p2 | Sec. I, II.A–II.B, Fig. 2, Eq. (1)–(11) | 4 项贡献、两电平 VSC 拓扑与固定导纳伴随电路（Fig. 2）、状态矩阵 $\mathbf{A},\mathbf{B}$ 及改进欧拉推导 [pdf:p2]。复现 $\mathbf{A},\mathbf{M},\mathbf{N}$ 矩阵时必查。 |
| p3 | Sec. II.B–II.E, Fig. 3, Eq. (12)–(21) | 解耦伴随方程、恒定电阻 $R_{L\_\text{equ}}/R_{C\_\text{equ}}$、脉冲封锁二极管判据与断流历史电流及步内插值示意图（Fig. 3）[pdf:p3]。复现封锁与插值算法时必查。 |
| p4 | Sec. II.E, Sec. III, Table I, Fig. 4–5 | 占空比输出公式、OP4610XG+B-Box 3.0 HIL 框图（Fig. 4）、Table I 参数（原 PDF 为嵌入图）及 20 μs 开环三阶段波形（Fig. 5）[pdf:p4]。核对 Table I 精确参数时必查。 |
| p5 | Sec. III, Sec. IV, Table II, Fig. 6–8 | 50 μs 插值波形（Fig. 6）、Table II 方法对比表（嵌入图）、闭环 HIL 阶跃波形（Fig. 7）、5–40 台 VSC 加速柱状图（Fig. 8）及结论 [pdf:p5]。核对 Table II 与加速比时必查。 |
| p6 | References [2]–[11] | 参考文献列表（含 Dommel [2]、L/C ADC [4]–[6]、插值开关函数 [7] 及 Simulink 基准 [11]）[pdf:p6]。追溯基线文献时回查。 |
