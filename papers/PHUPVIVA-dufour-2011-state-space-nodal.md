# A Combined State-Space Nodal Method for the Simulation of Power System Transients

**作者**：Christian Dufour, Jean Mahseredjian, Jean Bélanger
**出处**：IEEE Transactions on Power Delivery, Vol. 26, No. 2, pp. 928–935
**年份**：2011
**DOI**：10.1109/TPWRD.2010.2090364
**Zotero key**：PHUPVIVA

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **针对问题**：电磁暂态（EMT）仿真中，纯状态空间法（如 SimPowerSystems）自动综合全局矩阵耗时长、对大规模网络与非线性元件同步求解困难，且在实时仿真预计算开关组合矩阵时面临组合爆炸（耦合开关数大时内存不可实现）；纯节点分析法（如 EMTP/MANA）虽适合大网稀疏求解，但通常与状态空间建模互斥 [pdf:p1 Sec. I]。
- **方法机制**：
  1. **状态空间-节点混合（SSN）分组等效**：将任意规模电路元件聚簇为若干状态空间组（也可包含纯节点组），用梯形积分（数值积分器替换）离散每组状态方程，并将外部节点注入与内部源分离，把节点接口变量写成“历史项 + 端口矩阵×未知端口量”的伴随等效形式 [pdf:p1–p2 Sec. II-A, Eq. (1)–(7)]。按端口激励/响应类型分为 V-type（Norton 导纳等效）、I-type（Thevenin 阻抗等效）与 Mixed-type（混合型），并可统一映射组装至全局节点导纳矩阵 `Y_N` 或改进增广节点分析（MANA）方程 `A_N x_N = b_N` 中同步求解 [pdf:p2 Sec. II-A, Eq. (8)–(12)]。
  2. **同步步进与并行流程**：算法经相量法稳态初始化后，每步按“更新开关置换→更新各组历史项与端口等效→按需更新全局矩阵→稀疏 LU 求解全局节点电压→各组回代更新状态变量”循环（Step 1–9）；其中各状态空间组的方程更新与回代（Step 3–6、Step 8）可并行分配至独立 CPU 核心 [pdf:p3 Sec. II-B, Eq. (13)–(15)]。
  3. **开关组合缩减与非线性同步迭代**：按组独立维护开关置换可大幅压缩预存矩阵数量；在 MANA 框架下，可将线性区域划入状态空间组、将理想开关及分段线性非线性元件（如变压器励磁电感）保留在缩减后的 MANA 方程中同步迭代更新雅可比矩阵，避免传统延时电流注入法的精度与稳定性缺陷 [pdf:p3 Sec. II-C]、[pdf:p6–p7 Sec. IV, Eq. (16)–(17)]。
- **验证范围与前提**：方法在独立程序及 Simulink SimPowerSystems（SPS）中实现，离线对照基线为 EMTP-RV（MANA）与 SPS，覆盖 4 个算例（500 kV 简单 RLC、1000 MW 12 脉波 HVDC、225 kV 断路器测试网、12.5 kV 含非线性变压器配网）[pdf:p3–p7 Sec. III–IV]。硬实时测试仅在单台 3.2 GHz Xeon i7 四核 PC（RT-LAB v10 / RedHat Linux）上对 HVDC 与断路器算例完成，且不含 I/O 设备 [pdf:p5–p6 Sec. III-D, Table I]。
- **未报告事实与声明边界**：四个验证算例均仅给出波形叠加图，未报告定量误差指标（如 RMSE 或最大相对误差）[pdf:p4–p7 Sec. III–IV]；非线性迭代算例仅在 50 μs 离线仿真中验证，文中仅称 SSN 有潜力将迭代非线性求解引入实时应用，并未实测实时步长或每步迭代次数 [pdf:p6–p7 Sec. IV–V]；12.5 kV 非线性配网完整参数未列出（注明可索取）[pdf:p6 Sec. IV]；未报告内存占用数值与硬件 I/O 延迟 [pdf:p6 Sec. III-D]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与变量**：
  - 状态空间组离散伴随等效 [pdf:p2 Eq. (1)–(7)]：对第 `k` 种开关/分段置换 `\dot{x} = A_k x + B_k u, y = C_k x + D_k u` 用梯形法离散并分离内部源 `u_i` 与外部节点量 `u_n`，得 `y_{n,t+\Delta t} = y_{k,hist} + W_{k_n} u_{n,t+\Delta t}`，其中 `W_{k_n} = C_{k_n}\hat{B}_{k_n} + D_{k_{nn}}`。
  - 混合型组与全局同步方程 [pdf:p2 Eq. (8)–(10), Eq. (12)]：`[v^I; i^V] = [v_{k,hist}; i_{k,hist}] + [W_{II}, W_{IV}; W_{VI}, W_{VV}][i^I; v^V]`，重排为节点形式并组装进 `i_{N,t+\Delta t} = Y_N v_{N,t+\Delta t}` 或 MANA 方程 `b_{N,t+\Delta t} = A_N x_{N,t+\Delta t}`（直接插入 Eq. (8) 上半部分，避免求逆）。
  - 相量稳态初始化与非线性励磁支路 [pdf:p3 Eq. (13)–(15)]、[pdf:p6 Eq. (16)–(17)]：令 `s=j\omega, H=(sI-A_k)^{-1}` 求 `t=0` 实部初值；分段线性磁链-电流 `\phi_{L_t} = K^{(j)} i_{L_t} + \phi_0^{(j)}` 经梯形法化为 `i_{L_t} = \frac{\Delta t}{2K^{(j)}} v_{L_t} + \frac{1}{K^{(j)}}(\phi_{L_h} - \phi_0^{(j)})`，在 MANA 中迭代更新 `A_N`（雅可比阵）与 `b_N`。
- **实验平台与核心量化汇总**：实时平台为 RT-LAB v10（3.2 GHz Xeon i7 Quad-core PC, RedHat Linux, 无 I/O）[pdf:p5–p6 Sec. III-D, Table I]。

| 算例 | 系统与分组配置 | 步长与平台 | 基线与核心定量/定性结果 | 来源位置 |
|---|---|---|---|---|
| 三相概念网络 | 两网络经 2 开关与 2 个 PI 段互联，拆为 2 组 | 理论分析 | 状态数由 `m` 变为每组 `(m+3)/2`，`Y_N` 为 `3×3`，预存矩阵由 `2^6=64` 降至 `2×2^3=16` | [pdf:p3 Sec. II-C, Fig. 1] |
| 简单 RLC 投切 | 500 kV 交流源（Group 1, I-type）+ RLC 支路（Group 2, V-type），0.05 s 合闸 | 离线 `5 μs`、`50 μs`（不连续点用半步长后向欧拉） | 与 EMTP-RV（MANA）开关电流波形一致 | [pdf:p3–p4 Sec. III-A, Fig. 2–4] |
| 12 脉波 HVDC | 1000 MW（500 kV/60 Hz 至 345 kV/50 Hz），300 km 分布参数线；整流侧 4 组 SSN（V/I/I/V），逆变侧 SPS | 离线 `25 μs`；硬实时最坏步长 `10 μs`（3 核：整流 SSN/逆变 SS/控制） | 与 SPS 波形高度吻合（直流电流因理想晶闸管与 SPS 内部开关细节及 25 μs 采样抖动存在微小差异） | [pdf:p4–p6 Sec. III-B, Sec. III-D, Fig. 5–8, Table I] |
| 断路器测试网 | 225 kV / 50 Hz 短线 PI 段，2 断路器（各 3 开关）+ 4 故障点（各 4 开关），拆为 5 组 SSN（SS1 混合型，共 9 节点） | 离线 `25 μs`（F3 相间故障 100–150 ms）；硬实时最坏步长 `21 μs`（1 核） | 预存矩阵由 `2^{22}`（不可实现）降至最大单组 `2^7`；与 SPS 波形一致 | [pdf:p4–p6 Sec. III-C–D, Fig. 9–10, Table I] |
| 非线性配网 | 12.5 kV，2 台 1500 kVA 饱和变压器（CusTx1/2），3 组线性 SS + 其余开关与非线性在 MANA 同步迭代 | 离线 `50 μs`（XFMR 4 Ω 接地故障 20–133 ms，BR 133 ms 分闸、203 ms 重合） | 与 EMTP-RV 相电流波形一致，所有步长解点均落在分段线性磁链-电流特性上 | [pdf:p6–p7 Sec. IV, Fig. 11–14] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图/表/公式定位 | 核心内容与何时值得回查 |
|---|---|---|
| p1 | [pdf:p1 Title, Abstract, Sec. I–II] | 论文元数据、状态空间法与节点分析法对比、分组/补偿文献回顾、SSN 总体思想；核对研究动机与作者单位时回查。 |
| p2 | [pdf:p2 Sec. II-A, Eq. (1)–(12)] | 梯形离散伴随等效推导、V-type/I-type/Mixed-type 分组定义、全局 `Y_N` 与 MANA 组装公式；核对 SSN 核心数学推导时回查。 |
| p3 | [pdf:p3 Sec. II-B–C, Eq. (13)–(15), Fig. 1–2, Sec. III-A] | 9 步求解算法、并行步骤划分、相量稳态初始化 Eq. (13)–(15)、Fig. 1 开关组合缩减示例、Fig. 2 简单 RLC 电路参数；核对算法步骤与矩阵缩减时回查。 |
| p4 | [pdf:p4 Fig. 3–4, Sec. III-B–C] | Fig. 3–4 简单 RLC 电流对比及放大图、12 脉波 HVDC 四组 SSN 划分、225 kV 断路器网 PI 参数与 `2^{22}→2^7` 组合缩减；核对电路参数与晶闸管抖动说明时回查。 |
| p5 | [pdf:p5 Fig. 5–10, Sec. III-D] | Fig. 5 HVDC 单线与分组图、Fig. 6–8 HVDC 直流/交流电流对比、Fig. 9 断路器测试网单线图（含线路长度与 SS1–SS5）、Fig. 10 CT1 故障电流、实时平台与多核分配；核对拓扑与实时配置时回查。 |
| p6 | [pdf:p6 Table I, Fig. 11–13, Sec. IV, Eq. (16)–(17)] | Table I 硬实时步长表（10 μs/3 核、21 μs/1 核）、Fig. 11 12.5 kV 非线性配网单线图、Fig. 12 磁链-电流特性、Fig. 13 变压器相电流对比、Eq. (16)–(17) 非线性离散迭代公式；核对硬实时数据与非线性方程时回查。 |
| p7 | [pdf:p7 Fig. 14, Sec. V, Refs 1–24] | Fig. 14 磁链-电流轨迹叠加验证、非线性缩减雅可比阵效率讨论、全文结论与全部 24 篇参考文献及第一作者简介；核对非线性收敛证据与参考文献时回查。 |
| p8 | [pdf:p8 Biographies] | 第二、第三作者（Jean Mahseredjian, Jean Bélanger）简介；核对作者背景时回查。 |
