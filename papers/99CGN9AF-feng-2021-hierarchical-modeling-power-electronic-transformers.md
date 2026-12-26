# Hierarchical Modeling Scheme for High-Speed Electromagnetic Transient Simulations of Power Electronic Transformers

**作者**：Moke Feng, Chenxiang Gao, Jiangping Ding, Hui Ding, Jianzhong Xu, and Chengyong Zhao
**出处**：IEEE Transactions on Power Electronics, Vol. 36, No. 9, pp. 9994–10004
**年份**：2021
**DOI**：10.1109/tpel.2021.3061421
**Zotero key**：99CGN9AF
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题
级联 H 桥-双有源桥型电力电子变压器（CHB-DAB-based PET）由三相相单元（PL）构成，每相含数十个输入串联-输出并联（ISOP）级联功率模块（PM）[pdf:p1 Sec. I]。在 PSCAD/EMTDC 中，详细模型（DM）因节点极多、微秒步长、每步超高阶导纳矩阵求逆及高频开关过零插值回溯，耗时过高 [pdf:p1–p2 Sec. I] [pdf:p9 Sec. III-C]。平均值模型不能仿真故障暂态；文献 [20] 解耦等效模型（EM2）因单步长历史电压近似导致内部波形延迟且需严格端口特性；文献 [22] 广义诺顿法不适用含高频隔离变压器的模块 [pdf:p2 Sec. I] [pdf:p10 Sec. III-D]。

### 1.2 方法机制
本文提出五步分层无近似 EMT 建模方案 [pdf:p2–p6 Sec. II]：
1. **双端口变压器伴随电路**：将辅助电感 $L_e$、漏感 $L_1, L_2$ 与励磁电感 $L_m$ 合并为 T 型耦合电路，梯形离散为四节点广义诺顿等效（$G_{T11}, G_{T12}, G_{T22}, J_{T1\_HIS}, J_{T2\_HIS}$），无单步长解耦近似 [pdf:p2–p3 Sec. II-A]。
2. **PM 内部消元与预计算**：正常互补调制下电容钳位使二极管受控，12 开关组以二值电导 $G_{on}/G_{off}$ 建模 [pdf:p3 Sec. II-B]。以节点 ② 为参考，将 $9\times 9$ 导纳矩阵 $G_{PM}$ 分块舒尔补消去 6 个内节点（⑤–⑩），得四节点等效 $(G_{EQ}, I_{EQ})$ [pdf:p3–p4 Sec. II-B]。离线预计算正常 64 态（$2^6$）与部分闭锁 4 态（$2^2$）共 68 态的静态矩阵 $G_{EQ}, G_{12}, G_{22}^{-1}$，远少于 PLECS 独立开关枚举的 $2^{24}=16777216$ 态 [pdf:p5–p6 Sec. II-B]。
3. **相邻 PM 递归消元**：每对相邻 ISOP 模块构成 5 节点（$4\times 4$ 矩阵），消去 1 个共享内节点后保持四节点形态；二叉树两两递归合并为整相 EC-1-M，仅向外部系统叠加 $4\times 4$ 导纳矩阵 [pdf:p5 Sec. II-C]。
4. **闭锁工况建模**：部分闭锁关断 $S_5\text{–}S_{12}$ 并设变压器与辅助电感储能瞬时归零（4 态可预计算）；全闭锁因二极管不可控导通不可预计算，另备附加 PL 等效（左为带二极管桥 $D_1\text{–}D_4$ 串联戴维南等效 $R_{seq}, V_{seq}$，右为并联诺顿等效 $G_{peq}, J_{peq}$），检测信号后切入 [pdf:p5–p6 Sec. II-D]。
5. **逆向回代与拓展**：主求解器解出 PL 外部电压后，用预存 $G_{22}^{-1}, G_{21}$ 逆向恢复 PM 内外部电压电流并更新历史电流源 [pdf:p6 Sec. II-E]。文中给出 CLLC 谐振 PM 导纳矩阵（$G_{11}$ 为 $3\times 3$，$G_{22}$ 为 $8\times 8$），仅改预计算输入矩阵即可复用后续流程 [pdf:p6–p7 Sec. II-F]。

### 1.3 精确边界条件
- **已验证范围**：PSCAD/EMTDC V4.6.1 离线仿真；精度测试为三相 CHB-DAB PET（3 PMs/相，10 kV MVac / 3 kV LVdc，2.25 MW 阻性负载），覆盖启动、稳态、LVdc 极间短路及恢复 [pdf:p7–p9 Sec. III-A–B]；效率测试为单相 PET（3–61 PMs @ 5 kHz；1–10 kHz @ 11 PMs，$\Delta t=1\,\mu\mathrm{s}$）[pdf:p9–p10 Sec. III-C–D]。
- **显式前置条件**：变压器忽略铜损、铁损与饱和（计及绕组电阻与电容 ESR 时扩维即可）[pdf:p2 Sec. II-A] [pdf:p5 Sec. II-B]；正常态依赖互补驱动与死区排除直通态 `(11)`，以二值电导替代开关瞬态 [pdf:p3 Sec. II-B] [pdf:p5 Sec. II-B]；部分闭锁设变压器与辅助电感储能瞬时清零 [pdf:p6 Sec. II-D]；仅适用 EMT 仿真 [pdf:p2 Sec. I]。
- **本文未涵盖或未报告**：CLLC 仅推导矩阵，无仿真精度或耗时结果 [pdf:p6–p7 Sec. II-F]；未报告 HIL/实时仿真器部署；Sec. III-C 未报告单次耗时测试的总仿真物理时长；Table I 未单列 $L_m, L_e, G_{on}/G_{off}$ 与 PWM 载波频率；未验证有源直流负载闭锁 [pdf:p7–p10 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式与原稿注记
- **变压器梯形离散** [pdf:p3 Eqs. (1)–(4)]：$[v_{T1}, v_{T2}]^T = \mathbf{L}\frac{d}{dt}[i_{T1}, i_{T2}]^T$，$L_{11}=L_e+L_1+L_m$，$L_{12}=L_{21}=L_m/N$，$L_{22}=L_m/N^2+L_2$；$G_T = \frac{\Delta t}{2\Gamma}\begin{bmatrix} L_{22} & -L_{12} \\ -L_{12} & L_{11} \end{bmatrix}$，$\Gamma=L_{11}L_{22}-L_{12}^2$，$J_{T\_HIS}(t)=G_T v_T(t-\Delta t)+i_T(t-\Delta t)$。CLLC 将 $L_{r1}, L_{r2}$ 并入 $L_{11}, L_{22}$ [pdf:p7 Eqs. (17)–(20)]。
- **舒尔补消元与回代** [pdf:p4 Eqs. (6), (10)–(14)]：$V_{IN}=G_{22}^{-1}(I_{IN}-G_{21}V_{EX})$，$G_{EQ}=G_{11}-G_{12}G_{22}^{-1}G_{21}$，$I_{EQ}=I_{EX}-G_{12}G_{22}^{-1}I_{IN}$；参考节点 ② 互导纳按行和零确定 [pdf:p4 Eq. (14)]。
- **全闭锁 PL 参数** [pdf:p6 Eq. (16)]：$R_{seq}=M(R_{C1}+2R_{on})$，$V_{seq}=\sum_{i=1}^M(V_{C1}^i+I_{arm}R_{C1})$，$G_{peq}=R_{C2}/M$，$J_{peq}=\sum_{i=1}^M(I_{C2}^i+V_L/R_{C2})$，$R_{C1}=\Delta t/(2C_1)$，$R_{C2}=\Delta t/(2C_2)$（历史量为 $t-\Delta t$ 时刻值）。
- **原稿笔误注记**：Sec. II-B `JCi_HIS (i = 12)` 漏逗号 [pdf:p3 Sec. II-B]；Eq. (8) $I_{PM}$ 第 5 行印作 $J_{C2\_HIS}$（按 Fig. 4(b) 节点 ⑥ 应为 $C_1$）[pdf:p4 Eq. (8)]；Eq. (15) $G_{AB}$ 的 (1,3)/(1,4) 与 (3,1)/(4,1) 不对称且正文误引 Sec. II-A（实为 II-B）[pdf:p5 Eq. (15)]；Eq. (16) $G_{peq}$ 写作 $R_{C2}/M$ [pdf:p6 Eq. (16)]；Table IV 标题误印 "DM AND EM"（实为 EM 与 EM2），Table V 标题未列 DM 但表含 4 列 [pdf:p10 Table IV–V]。

### 2.2 实验平台与测试参数（Table I）[pdf:p8–p9 Sec. III]
- **平台**：PSCAD/EMTDC V4.6.1；Intel Core i7-10710U @ 1.10/1.61 GHz [pdf:p9 Sec. III-C]。
- **电气参数**：$f_{sys}=50$ Hz，$V_{L\text{-}Lrated}=10$ kV，$V_{o1Rated}=V_{o2Rated}=3$ kV，$P_{oRated}=2.25$ MW，$S_{tr}=0.25$ MVA，$V_{tr1}=V_{tr2}=3$ kV，$X_{trPU1}=X_{trPU2}=0.188$ p.u.，$C_{out\_AC\text{-}DC}=4700\,\mu$F，$C_{out\_DAB}=50\,\mu$F，$R_{load}=4\,\Omega$ [pdf:p8 Table I]。
- **控制与时序（3 PMs/相）**：CHB 用内外环、多载波移相 SPWM 与电容电压排序均压；DAB 用单移相方波控制 [pdf:p8 Sec. III-A]。0–0.5 s 全闭锁启动；0.5–1.0 s 部分闭锁；1.0–2.5 s 解锁（2.3 s 稳态）；2.5 s LVdc 极间短路，2.505 s 全闭锁；2.6 s 清除，2.605 s 部分解锁，3.0 s 完全解锁 [pdf:p8 Sec. III-B]。

### 2.3 核心量化结果表

**表 1：精度验证 MRE（三相 3 PMs/相，基准 DM）**[pdf:p8–p10 Sec. III]

| 工况 / 对比 | 观测量 | MRE | 时刻 / 备注 |
| :--- | :--- | :--- | :--- |
| 启动稳态（Fig. 13） | $V_{PhA\_SM1}$ / $V_{DC}$ | 1.08% / 1.55% | 1.71 s / 1.01 s [pdf:p8 Fig. 13] |
| 极间短路（Fig. 14） | $V_{PhA\_SM1}$ / $V_{DC}$ / $I_{DC}$ | 0.1% / 2.34% / 未标值 | 2.60 s / 2.50 s [pdf:p8 Fig. 14] |
| 故障恢复（Fig. 15） | $V_{PhA\_SM1}$ / $V_{DC}$ / $I_{AC}$ | 1.27% / 2.06% / 0.67% | 4.99 s / 3.00 s / 3.86 s [pdf:p9 Fig. 15] |
| vs EM2 [20]（Fig. 18–19） | 有功 $P$（EM vs EM2） | 0.44% vs 0.52% | 内部波形 EM2 延迟 [pdf:p10 Fig. 18–19] |

**表 2：单相 PET 模块数 CPU 耗时（5 kHz，$\Delta t=1\,\mu\mathrm{s}$，Table II & IV）**[pdf:p9–p10 Table II, IV]

| PMs | DM (s) | EM (s) | 加速比 | EM2 [20] (s) |
| :---: | :---: | :---: | :---: | :---: |
| 3 | 13.69 | 7.13 | 1.92 | 1.77 |
| 7 | 44.74 | 13.38 | 3.34 | 3.52 |
| 11 | 99.08 | 19.27 | 5.14 | 4.95 |
| 21 | 691.55 | 33.98 | 20.35 | 8.98 |
| 41 | 2077.68 | 63.47 | 32.73 | 17.34 |
| 61 | 6626.38 | 94.06 | 70.45 | 24.75 |

**表 3：单相 11 PMs 变压器频率 CPU 耗时与加速比（$\Delta t=1\,\mu\mathrm{s}$，Table III）**[pdf:p9 Table III]

| 频率 (kHz) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| DM (s) | 47.34 | 59.75 | 71.42 | 83.77 | 96.13 | 106.89 | 118.44 | 129.42 | 140.64 | 153.11 |
| EM (s) | 18.94 | 18.81 | 18.88 | 19.09 | 19.27 | 19.22 | 19.11 | 19.28 | 19.05 | 19.34 |
| 加速比 | 2.50 | 3.18 | 3.78 | 4.39 | 4.99 | 5.56 | 6.20 | 6.71 | 7.38 | 7.92 |

（口径微差：11 PMs / 5 kHz 在 Table II 中 DM=99.08 s、加速比 5.14，在 Table III 中 DM=96.13 s、加速比 4.99，EM 均为 19.27 s [pdf:p9 Table II–III]。Table V 五星总评（系统精度/内部精度/速度/工况/电路适用性）：DM 5/5/1/5/5★，Average 3/0/5/3/3★，EM 5/5/4/5/5★，EM2 5/4/5/5/4★ [pdf:p10 Table V]。）

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与核心资产 | 展示内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| `[pdf:p1]` | Abstract, Sec. I, Fig. 1 | 元数据、CHB-DAB PET 三相 ISOP 与 PM 拓扑 | 核对元数据与 $S_1\text{–}S_{12}$ 编号 |
| `[pdf:p2]` | Sec. I, II-A, Fig. 2 | 文献综述及 PM→PL→PET 三层框图 | 查分层流程与对比基线 |
| `[pdf:p3]` | Sec. II-A–B, Fig. 3–5, Eqs. (1)–(5) | 变压器等效、PM 伴随电路、电容钳位机理 | 核对极性与节点 ①–⑩ |
| `[pdf:p4]` | Sec. II-B, Fig. 6, Eqs. (6)–(14) | $G_{PM}$ 展开、舒尔补消元、PM 四节点等效 | 复现 $G_{PM}$ 与查 Eq. (8) 笔误 |
| `[pdf:p5]` | Sec. II-B–D, Fig. 7–8, Eq. (15) | 64 态预计算、相邻 PM 递归消元、闭锁拓扑 | 查递归合并与闭锁路径 |
| `[pdf:p6]` | Sec. II-D–F, Fig. 9–11, Eq. (16) | 全闭锁 PL 等效、逆向回代、CLLC 伴随电路 | 查全闭锁模型与 CLLC 节点 |
| `[pdf:p7]` | Sec. II-F, III-A, Fig. 12, Eqs. (17)–(23) | CLLC 矩阵 $G_{11}, G_{12}, G_{22}$、测试系统单线图 | 复现 CLLC 矩阵与一次接线 |
| `[pdf:p8]` | Sec. III-A–B, Table I, Fig. 13–14 | 系统参数表、启动与短路 DM vs EM 波形 | 核对 Table I 与短路 MRE |
| `[pdf:p9]` | Sec. III-B–C, Fig. 15–16, Table II–III | 恢复波形、模块数/频率耗时表与加速曲线 | 核对 3–61 PMs 与 1–10 kHz 表 |
| `[pdf:p10]` | Sec. III-D–E, IV, Fig. 17–19, Table IV–V | 频率曲线、EM/EM2 内部波形、耗时与星级表 | 查 Fig. 19 延迟与 Table IV/V |
| `[pdf:p11]` | Sec. IV, References [1]–[27] | 结论收尾与 27 篇参考文献 | 追引 [20][21][22] 前期工作 |
