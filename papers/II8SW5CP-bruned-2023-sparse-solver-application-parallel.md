# Sparse solver application for parallel real-time electromagnetic transient simulations

**作者**：B. Bruned, J. Mahseredjian, S. Dennetière, A. Abusalah, O. Saad
**出处**：Electric Power Systems Research, Vol. 223, 109585（IPST 2023）
**年份**：2023
**DOI**：10.1016/j.epsr.2023.109585
**Zotero key**：II8SW5CP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题与方法
面向电力电子化电网实时硬件在环（HIL）电磁暂态（EMT）计算瓶颈，本文将改良直接稀疏求解器 MKLU 编译为静态库集成至 HYPERSIM，替代代码生成、无主元且无填充元缩减的传统求解器 GenCode，并结合并行解耦缩短步长、保持数值稳定[pdf:p1 Sec. 1]、[pdf:p3 Sec. 2.4, Table 1]。

- **方程与稀疏 LU**：HYPERSIM 用经典节点分析法与伴随电路（无 MANA），非对称稀疏导纳矩阵 $Y_n$ 以 Yale（CSC）存储，经符号分析、左视 LU 分解与前代回代求解[pdf:p2 Sec. 2–2.2]。
- **填充元缩减与主元**：因 $Y_n$ 稀疏结构固定，符号分析用局部重排（AMD、COLAMD）或嵌套剖分（Metis）降填充元；开关大跨度电阻下缩放未必有益；分解用部分选主元与主元有效性检验，主元失效时转入完全分解[pdf:p2 Sec. 2.1–2.3]。
- **部分重分解**：左视分解仅重分解最小变化列 $n_{\text{chg}}$ 至末列 $n$：（1）**RefactVar**（GenCode）分块排布固定与时变节点，仅重分解时变块、无填充元缩减；（2）**RefactChg** 全矩阵重排后再按 $n_{\text{chg}}$ 部分重分解；（3）**RefactVarOpt**（本文提出）先分块再仅对固定块重排以折衷冲突[pdf:p2–p3 Sec. 2.3]、[pdf:p3 Table 1]。
- **并行解耦**：线路时延法（LD）按传播时延大于步长的线路解耦并自动映射任务；补偿法（CM）无 stubline 误差，分三步同步求解：步 1 并行求子网戴维南等效（MKLU 或 GenCode），步 2 串行求稠密割口补偿电流（用仅输出非零运算的 GenCode 而非 LAPACK），步 3 并行叠加补偿电流[pdf:p3 Sec. 2.4, Fig. 1]。

### 边界、局限与未报告项
- **边界与局限**：测试限于 HYPERSIM 与 OP5031 多核 Xeon E5 3.2 GHz Linux 目标机[pdf:p3–p6 Sec. 3]；部分重分解须覆盖 $n_{\text{chg}}$ 至 $n$ 全列（分解路径法留待后续）[pdf:p3 Sec. 2.3]、[pdf:p7 Sec. 4]；子网缩至 77×77 时填充元缩减增益萎缩并被 GenCode 低函数调用开销抵消[pdf:p5 Sec. 3.2]。
- **未报告项**：主元有效性阈值与判据、总重分解步数与换主元明细、双桥步长与失稳波形、Fig. 8、9、12 微秒统计表、Fig. 13 定量误差[pdf:p5–p6 Sec. 3.2–3.4]。
- **原文细节差异**：Xavier 联用 CM4 与 MKLU 相对串行 GenCode 实时加速比正文记 3.5（Table 4 实测 121/35≈3.46），结论写 3.9[pdf:p3–p4 Sec. 3.1, Table 4]、[pdf:p6 Sec. 4]；GHOST 的 Fig. 3 标 Proc 2 为 239 nodes，Table 3 记 238[pdf:p4 Table 3, Fig. 3]；Appendix 二极管印为 R_open=10⁻³ Ω、R_close=10⁶ Ω、C_snubber=10⁻⁶ Ω，R_src=1.5 缺单位[pdf:p7 Appendix]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**[pdf:p2 Eq. (1)–(6)]：$Y_n v_n=i_n$，$Y_n=L_n U_n$，$L_n x_n=i_n$，$U_n v_n=x_n$（非线性元件每迭代步更新线性化诺顿等效，$i_n$ 含伴随历史电流）；重排 $\tilde{Y}_n=P_n Y_n Q_n$；分块 $Y_n=\begin{bmatrix} Y_f & Y_{fv} \\ Y_{vf} & Y_v \end{bmatrix}$（$Y_f$ 固定，$Y_v$ 时变）。

### 算例配置（OP5031 Xeon E5 3.2 GHz Linux 目标机）
| 算例与工况 | 步长；时长 | 系统与并行 | 最大维数（固定块，nz） |
|---|---|---|---|
| Xavier（619 节点，63、20 kV；单相接地）[pdf:p3–p4 Table 3, Fig. 2, 4] | 50 μs；1 s（离线+实时） | 64 位 32 核；SEQ、CM2、CM4 | SEQ 619（nz=1855）；CM2 318；CM4 186 |
| GHOST（663 节点，115、13.8、0.48 kV；孤岛）[pdf:p3–p4 Table 3, Fig. 3, 5] | 100 μs；90 s（离线+实时） | 64 位 32 核；SEQ、CM5（4 网+1 控） | SEQ 663（nz=3421）；CM5 238 |
| IFA2000 SIL（双 6 脉动 LCC；$t>6.4$ s 投入）[pdf:p5 Sec. 3.2, Fig. 6–7] | 30 μs；10 s（SIL） | 32 位 32 核；LD（4 核）、LD+CM（6 核） | LD 125（固定 33，nz=481）；LD+CM 77（固定 21） |
| 双 6 脉动桥（86.6 kV，两 Yg-Y 变，0.01 Ω、0.1 H）[pdf:p5–p7 Fig. 10, Sec. 3.3, Appendix] | 未报告 | CM 拆为 Task 1、2（3 割口） | 未报告 |
| IFA2000 HIL（接控制与保护复刻品；1000 MW，40 ms 故障）[pdf:p6 Sec. 3.4, Fig. 11] | 40 μs；1 s（HIL） | 64 位 16 核；LD（3 核） | Sellindge（Proc 1）131（固定 30） |

### 核心量化结果（基线均为同并行 GenCode）
$\overline{\Delta t}$、$\overline{\Delta t}_{RT}$（μs）为离线平均步耗与无连续超步最小实时步长，$\overline{S}$、$\overline{S}_{RT}$ 为对应加速比；GenCode 列为 Δt/ΔtRT，MKLU（RefactChg）列为 Δt/S/ΔtRT/SRT[pdf:p3–p4 Sec. 3.1, Table 4–5]：

| 算例与并行 | GenCode | +AMD | +COLAMD | +Metis |
|---|---|---|---|---|
| Xavier SEQ | 117.1/121 | 91.7/1.28/96/1.26 | 91.5/1.28/97/1.25 | 92.8/1.26/97/1.25 |
| Xavier CM 2 | 61.4/64 | 52.1/1.18/57/1.12 | 50.6/1.21/57/1.12 | 51.6/1.19/56/1.14 |
| Xavier CM 4 | 35.3/37 | 32.7/1.08/35/1.06 | 33.4/1.06/35/1.06 | 33.1/1.07/35/1.06 |
| GHOST SEQ | 64.5/68 | 60.4/1.07/63/1.08 | 59.9/1.08/63/1.08 | 59.3/1.09/61/1.12 |
| GHOST CM 5 | 32/38 | 30.7/1.04/36/1.06 | 30.6/1.05/36/1.06 | 31.4/1.02/36/1.06 |

- **线性网**：仅填充元缩减 Xavier 实时最高提速 26%；MKLU+CM 相对串行 GenCode 实时加速比 Xavier 达 **3.5**（结论写 3.9），GHOST 达 **1.9**；三种重排相近，后文统一用 AMD[pdf:p3 Sec. 3.1]、[pdf:p6 Sec. 4]。
- **IFA2000 SIL**[pdf:p5 Sec. 3.2, Fig. 8–9]：LD（4 核）启动前 GenCode 略快；启动后（$t>6.4$ s）`MKLU+RefactChg` 比 GenCode 提速 **50%**，唯一远低于 30 μs 且无超步，期间因主元失效触发 **3 次**完全重分解；LD+CM（6 核）运行期仅提速 **5%**。
- **主元稳定性与 HIL**[pdf:p6 Sec. 3.3–3.4, Fig. 12–13]：双桥 CM 下 GenCode 失稳，MKLU 多次换主元稳定；IFA2000 3 核 LD 实时 HIL 中 `MKLU+RefactChg` 比 GenCode 提速 **14%**，故障期直流电压与 GenCode 重合。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容索引与建议直看场景 |
|---|---|---|
| [pdf:p1] | 元数据、Abstract、Sec. 1 | EPSR 223 (109585)、IPST2023 注记与三项贡献；核对署名与引言原话 |
| [pdf:p2] | Sec. 2–2.3、Eq. (1)–(6) | 节点方程、LU、重排、缩放与主元、RefactChg 与分块；核对公式与漏印符号上下文 |
| [pdf:p3] | Sec. 2.4、3.1、Fig. 1、Table 1 | LD/CM 并行、静态库集成、CM 三步电路（Fig. 1）、求解器表（Table 1）；直看 Fig. 1 |
| [pdf:p4] | Table 2–5、Fig. 2–5 | 并行定义、矩阵维数、配网/微网割口（Fig. 2–3）、AMD 稀疏图与 nz（Fig. 4–5）、完整耗时表；直看割口与稀疏形态 |
| [pdf:p5] | Sec. 3.2、Fig. 6–10 | IFA2000 解耦（Fig. 6）、Sellindge nz=481（Fig. 7）、SIL 耗时（Fig. 8–9）、双桥割口（Fig. 10）；直看 30 μs 裕度与 3 次尖峰 |
| [pdf:p6] | Sec. 3.3–3.4、4、Fig. 11–13 | 主元稳定性、HIL 架构（Fig. 11）、HIL 耗时（Fig. 12）、直流电压对比（Fig. 13）、结论；直看 I/O 映射与 40 μs 裕度 |
| [pdf:p7] | Sec. 4 尾句、CRediT、Appendix、Refs | 后续方向、数据声明、Fig. 10 参数（Appendix）、26 篇文献；复现时核对原印参数与单位 |
