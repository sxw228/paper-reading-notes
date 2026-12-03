# High-Speed Electromagnetic Transient (EMT) Equivalent Modelling of Power Electronic Transformers

**作者**：Jianzhong Xu, Chenxiang Gao, Jiangping Ding, Xianghua Shi, Moke Feng, Chengyong Zhao, Hui Ding
**出处**：IEEE Transactions on Power Delivery, Vol. 36, No. 2, pp. 975–986
**年份**：2021
**DOI**：10.1109/TPWRD.2020.2998498
**Zotero key**：H945MNEB

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子变压器（PET）单相桥臂含数十个高频开关子模块与隔离变压器，仿真步长在微秒级，传统详细模型（DM）存在节点规模大、矩阵重分解与插值开销高的问题；既有面向多端口 MMC（ISOS 结构）的等效建模算法不能直接用于输入串联输出并联（ISOP）型级联 H 桥双有源桥（CHB-DAB）PET [pdf:p1–p2 Sec. I–II]。
- **方法机制**：
  1. **隔离变压器二端口诺顿解耦**：忽略铜损与铁损，保留原副边漏感与励磁电感建立 T 型等效加理想变压器模型 [pdf:p2 Fig. 2]；经梯形法（TR）离散后，利用单步近似 $v_T(t)\approx v_T(t-\Delta t)$ 将互导纳项并入历史电流源 $J_{T1\_\text{HIS}}, J_{T2\_\text{HIS}}$，实现原副边无直接电气连接的背靠背诺顿解耦 [pdf:p3 Sec. III, Eq. (1)–(7)]。
  2. **单 CHB-DAB 内部消元**：非闭锁模式下全控开关用二值电导 $G_{\text{ON}}/G_{\text{OFF}}$ 表示，电容电感按 TR 离散；原副边解耦后分别建立左侧 7 节点与右侧 4 节点导纳方程，分块消去内部节点并将左侧转为戴维南电路、右侧保留诺顿电路 [pdf:p3–p4 Sec. IV-A, Fig. 3–4, Eq. (8)–(11)]。
  3. **ISOP 相桥臂聚合与回代**：同一相 $N$ 个模块输入侧戴维南参数串联累加、输出侧诺顿参数并联累加，整相桥臂压缩为单个二端口子函数接入主网 EMT 求解器；主网求得外部端口量后，反算各模块端口与内部节点电压以更新历史源 [pdf:p4–p5 Sec. IV-B–C, Fig. 5–6, Eq. (12)–(13)]。
  4. **闭锁模式等效**：启动预充电与故障闭锁时，视 DAB 闭锁期间 $C_1$ 与 $C_2$ 间支路断开，并调用 EMT 求解器二极管模型以保留插值精度，构建全闭锁与部分闭锁（CHB 解锁、DAB 闭锁）两套等效电路 [pdf:p5–p6 Sec. IV-D, Fig. 7, Eq. (14)–(16)]。
  5. **稳定性证明**：基于单移相（SPS）单模块简化电路，以储能构造公共二次李雅普诺夫函数（CQLF），证明物理切换系统无源且 BIBO 稳定，并由离散判据 $G^T P G-P<0$ 导出最大允许步长 [pdf:p6–p8 Sec. V, Fig. 8, Eq. (17)–(31)]。
- **验证边界与未报告项**：
  - 精度测试在 PSCAD/EMTDC 离线完成，为 10 kV AC / 3 kV DC 三相 PET，每相仅 3 个 CHB-DAB、纯阻性直流负载 [pdf:p8–p9 Sec. VI-A–B, Table I]；效率测试在单相 PET（Intel i3-4170 3.70 GHz、4 GB RAM、PSCAD V4.6、$\Delta t=1\,\mu\text{s}$、时长 $0.5\text{ s}$）完成 [pdf:p9–p10 Sec. VI-C]。
  - 作者声称可推广至其他 PET 拓扑与实时仿真，但未做 MMC-PET/非 ISOP 验证及 FPGA/RTDS 实时测试 [pdf:p2 Sec. II] [pdf:p10 Sec. VII]；未计变压器损耗与铁芯饱和 [pdf:p2 Sec. III]；精度算例（Sec. VI-B）未在 Table I 列出步长与开关 $R_{\text{ON}}/R_{\text{OFF}}$ [pdf:p8–p9]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 变压器导纳矩阵与解耦历史源 [pdf:p3 Eq. (4), (7)]：$Y_T=\frac{\Delta t}{2}\begin{bmatrix}L_1+L_m & L_m/N\\L_m/N & L_2+L_m/N^2\end{bmatrix}^{-1}$，令 $G_{T1}=Y_{T11}, G_{T2}=Y_{T22}$，并将互导纳乘 $v_T(t-\Delta t)$ 归入 $J_{T1\_\text{HIS}}, J_{T2\_\text{HIS}}$。
  - 分块消元与相聚合 [pdf:p4–p5 Eq. (10), (12)]：$(Y_{11}-Y_{12}Y_{22}^{-1}Y_{21})V_{\text{EX}}=(J_{\text{EX}}-Y_{12}Y_{22}^{-1}J_{\text{IN}})+i_{\text{EX}}$（原文 Eq. (10) 右端漏印逆号），$V_{\text{IN}}=Y_{22}^{-1}(J_{\text{IN}}-Y_{21}V_{\text{EX}})$；$R_{\text{seq}}=\sum R_{\text{seq}}^i$，$V_{\text{seq}}=\sum V_{\text{seq}}^i$，$G_{\text{peq}}=\sum G_{\text{peq}}^i$，$J_{\text{peq}}=\sum J_{\text{peq}}^i$。
  - 离散稳定性 [pdf:p7–p8 Eq. (27), (30)–(31)]：$G=(I-\frac{\Delta t}{2}(A_{ii}-M_D))^{-1}(I+\frac{\Delta t}{2}(A_{ii}+M_D))$；在 $f=1\text{ kHz}$、$L_T=100\,\mu\text{H}$、$V_{T1N}=V_{T2N}=1.5\text{ kV}$、$S_{TN}=0.03\text{ MVA}$、$I_M=0.4\%$、$X_S=0.088\text{ pu}$、$R_{\text{ON}}=0.01\,\Omega$、$R_{\text{OFF}}=10^6\,\Omega$ 下得 $\Delta t_{\max}=1.15\times 10^5\,\mu\text{s}$ [pdf:p8 Sec. V-C]。
- **测试系统参数（Table I）[pdf:p8 Table I]**：CHB 侧 $f_{\text{sys}}=50\text{ Hz}$、$f_{\text{sw1}}=200\text{ Hz}$、$C_{\text{out\_AC-DC}}=4700\,\mu\text{F}$、$L_{\text{AC}}=0.06\text{ H}$、$V_{\text{L-Lrated}}=10\text{ kV}$、$V_{\text{o1Rated}}=3\text{ kV}$、$P_{\text{oRated}}=2.25\text{ MW}$、$N_{\text{CHB-DAB}}=3$；DAB 与负载侧 $f_{\text{sw2}}=1000\text{ Hz}$、$S_{\text{tr}}=0.25\text{ MVA}$、$V_{\text{tr1}}=V_{\text{tr2}}=3\text{ kV}$、$X_{\text{trPU}}=0.376\text{ p.u.}$、$V_{\text{o2Rated}}=3\text{ kV}$、$C_{\text{out\_DAB}}=50\,\mu\text{F}$、$R_{\text{load}}=4\,\Omega$。
- **核心量化对比（基线：PSCAD/EMTDC 详细模型 DM）**：

| 验证场景 | 条件 | EM vs. DM 量化结果 | 证据页 |
| :--- | :--- | :--- | :--- |
| 启动过程 | $0\text{–}0.115\text{ s}$ 全闭锁，$0.115\text{–}0.165\text{ s}$ CHB 解锁，$0.165\text{ s}$ DAB 解锁 | $V_{\text{o1\_phA\_SM\_1}}$ 最大相对误差 $1.58\%$；$V_{\text{o2}}$ 为 $7.36\%$ | [pdf:p8–p9 Fig. 10] |
| 稳态运行 | $t=1.1\text{ s}$ 闭环 PWM 稳态 | LVDC 输出电压最大相对误差 $<4\text{‰}$ | [pdf:p9 Fig. 11] |
| LVDC 短路闭锁 | $t=1.2\text{ s}$ 极间故障（$0.005\,\Omega$），$1.205\text{ s}$ 全闭锁 | LVDC 电压与 A 相交流电流最大相对误差 $<1\%$ | [pdf:p9 Fig. 12] |
| 单相变模块数 $N$ | $f_{\text{DAB}}=5\text{ kHz}$，$\Delta t=1\,\mu\text{s}$，时长 $0.5\text{ s}$ | $N=3$: $13.244/2.340\text{ s}$（$5.66\times$）；$N=10$: $119.014/6.194\text{ s}$（$19.21\times$）；$N=20$: $897.895/11.497\text{ s}$（$78.10\times$）；$N=40$: $3146.852/22.526\text{ s}$（$139.70\times$）；$N=60$: $13050.404/33.556\text{ s}$（$388.91\times$） | [pdf:p10 Table II, Fig. 13(a)] |
| 单相变开关频率 | $N=10$，$\Delta t=1\,\mu\text{s}$，时长 $0.5\text{ s}$ | $1\text{ kHz}$: $61.198/6.053\text{ s}$（$10.11\times$）；$5\text{ kHz}$: $119.014/6.194\text{ s}$（$19.21\times$）；$10\text{ kHz}$: $179.651/6.177\text{ s}$（$29.08\times$） | [pdf:p10 Table III, Fig. 13(b)] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表/公式 | 内容与回查用途 |
| :---: | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I | 元数据、研究背景与五步建模概述；核对作者单位与资助时回查 |
| [pdf:p2] | Sec. I–III, Fig. 1–2 | CHB-DAB PET 拓扑（Fig. 1）与变压器三态等效图（Fig. 2）；核对 ISOP 结构时回查 |
| [pdf:p3] | Sec. III, Eq. (1)–(8) | 变压器 TR 离散解耦（Eq. (1)–(7)）与左侧 $7\times 7$ 导纳阵（Eq. (8)，含 $G_c$ 笔误）；复现矩阵时必查 |
| [pdf:p4] | Sec. IV-A–B, Fig. 3–4, Eq. (9)–(11) | CHB-DAB 伴随电路（Fig. 3）、分块消元（Eq. (9)–(10)）、右侧 $4\times 4$ 阵（Eq. (11)）与二端口等效（Fig. 4）；核对节点编号时必查 |
| [pdf:p5] | Sec. IV-B–D, Fig. 5–7, Eq. (12)–(13) | 相桥臂聚合与回代（Fig. 5, Eq. (12)–(13)）、非闭锁流程（Fig. 6）与闭锁电路（Fig. 7）；实现子函数接口时必查 |
| [pdf:p6] | Sec. IV-D, Sec. V-A, Fig. 8, Eq. (14)–(21) | 全/部分闭锁参数（Eq. (14)–(16)）与稳定性简化电路及回路方程（Fig. 8, Eq. (17)–(21)）；核对闭锁式与推导前提时回查 |
| [pdf:p7] | Sec. V-A–C, Eq. (22)–(30) | 四阶状态矩阵（Eq. (22)–(23)）、储能 CQLF 连续证明（Eq. (24)–(26)）与离散转移阵 $G$（Eq. (27)–(30)）；审查稳定性证明时必查 |
| [pdf:p8] | Sec. V-C, Sec. VI-A–B, Fig. 9, Table I, Eq. (31) | $\Delta t_{\max}=1.15\times 10^5\,\mu\text{s}$ 算例与判据（Eq. (31)）、测试系统图（Fig. 9）及参数表（Table I）；复现算例时必查 |
| [pdf:p9] | Sec. VI-B–C, Fig. 10–12 | 启动（Fig. 10）、稳态（Fig. 11）与 LVDC 故障（Fig. 12）DM/EM 对比波形、相对误差与测试机配置；核对波形贴合度时回查 |
| [pdf:p10] | Sec. VI-C, Sec. VII, Table II–III, Fig. 13 | 变模块数（Table II）与变频率（Table III）CPU 耗时/加速比、对数曲线（Fig. 13）与结论；引用精确加速比时必查 |
| [pdf:p11] | References [1]–[26], Biographies | 26 篇参考文献与前 5 位作者简介；追溯前置文献时回查 |
| [pdf:p12] | Biographies | 通信作者 Chengyong Zhao 与 Hui Ding 简介；核对作者背景时回查 |
