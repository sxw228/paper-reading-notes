# High-Speed EMT Modeling of MMCs With Arbitrary Multiport Submodule Structures Using Generalized Norton Equivalents

**作者**：Jianzhong Xu, Shengtao Fan, Chengyong Zhao, and Aniruddha M. Gole
**出处**：IEEE Transactions on Power Delivery, Vol. 33, No. 3, pp. 1299–1307
**年份**：2018
**DOI**：10.1109/tpwrd.2017.2740857
**Zotero key**：JKF7XR53
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统单端口子模块（HBSM/FBSM）MMC 桥臂内所有子模块（SM）串联同流，可直接串联戴维南等效化简为二端等效 [pdf:p1–p2 I]。具备直流故障阻断与电容自均压能力的多端口 SM（如 8 开关 1 电容两端口 SM）不再满足全臂同流条件，无法直接相加；主 EMT 求解器直接展开建模会因数百级内部节点导致导纳阵过大、分解极慢 [pdf:p1–p3 I–II]。

### 方法机制
基于嵌套快速同步求解（NFSS）与 Schur 补，面向任意 $m$ 端口（$2m$ 接口节点、总计 $n$ 节点）级联 SM 桥臂提出三阶段递归广义诺顿等效 [pdf:p1 I] [pdf:p3–p6 II–III]：
1. **向外消元（Outward Flow）**：先用 Schur 补消去各 SM 内部 $n-2m$ 节点（含电容两端 $n-1,n$），得单 SM $2m$ 端口诺顿等效 [pdf:p3–p4 II-A]；再将左右端口电压电流打包为 $X_L, X_R$，从 Block 1 逐级合并相邻 SM 并用连续条件 $X_{RL}=X_R^k=X_L^{k+1}$ 递归消去公共界面至 Block $N$，重排为 $2m\times 2m$ 桥臂广义诺顿等效 [pdf:p3 II-A] [pdf:p5–p6 III-B–C]。
2. **外网求解与向内回代（Inward Flow）**：六桥臂 $2m\times 2m$ 等效叠加至主 EMT 求解器外网导纳阵对应接口并求解全网及接口电压 [pdf:p3 II-B] [pdf:p6 III-C]；再自 Block $N$ 逆序回代至 Block 1 恢复各 SM 界面量 $X_{RL}$ 与内部电容电压 $V_{IN}$ 以更新下步历史电流源，内外无重叠、每块电压仅算一次 [pdf:p3 II-C] [pdf:p5–p6 III-A–C]。
3. **闭锁模式处理**：启动或直流故障撤除 IGBT 脉冲后退化为二极管网络，以线性插值定位电流过零时刻 $t+\delta t$（$\delta t\le\Delta t$）及防振荡/网格重定位抑制尖峰；两端口 MMC 闭锁时，每桥臂可由 8 二极管与 1 诺顿电路的两端口 SM 等效表示，以逐时步更新全部 SM 电容电压增量 [pdf:p6 III-D]。

### 精确边界条件
- **已验证范围**：离线 CPU（PSCAD/EMTDC Professional V4.6，Intel Core i7-6700 3.40 GHz、16 GB RAM、64-bit Win10）[pdf:p7 IV]；仅针对两端口 SM（$m=2, n=6$）MMC 验证双端 300 MW HVDC 精度与单端 $k=48\text{–}576$ 加速比 [pdf:p2 Fig. 2–3] [pdf:p7–p8 IV]。
- **显式前置条件**：开关取二值电导 $G_{ON}/G_{OFF}$（由脉冲及上步电压/电流定态）；电容以伴随诺顿电路 $(G_C, I_{CEQ}(t-\Delta T))$ 表示，式 (4) 假设单 SM 仅含单电容（多储能元件须增历史项）[pdf:p2 II] [pdf:p4 III-A]；“port”为宽松指称，两端口例满足 $I_{P1}+I_{P2}=I_{N1}+I_{N2}$ 而非单端口电流守恒 [pdf:p2 I]；列阵假设存在远端参考地且各消元子块可逆 [pdf:p4–p6 III]。
- **本文未涵盖或未报告**：无 FPGA 或实时仿真器实现与实测 [pdf:p2 I] [pdf:p7–p8 IV]；无 $m\ge 3$ 或多电容 SM 算例 [pdf:p2 II] [pdf:p8 IV-B]；未报告具体 $G_{ON}/G_{OFF}$ 值、电容积分格式、精度算例步长、$L_{ARM}$/换流变/线路参数、调制与均压控制律、递归模块语言与接口开销、瞬态量化误差及含闭锁插值时的加速比 [pdf:p4 III-A] [pdf:p7–p8 IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与标度
- **单 SM 消元与回代**（式 (1)–(9)）[pdf:p4–p5 III-A]：$Y_{SM}V_{SM}=J_{SM}+I_{SM}$（两端口 $6\times 6$ 阵见式 (3)）消去 $V_{IN}$ 得 $Y_{IF}V_{IF}=J_{IF}+I_{IF}$，其中 $Y_{IF}=Y_{11}-Y_{12}Y_{22}^{-1}Y_{21}$、$J_{IF}=-Y_{12}Y_{22}^{-1}J_{IN}$；回代 $V_{IN}=Y_{22}^{-1}(J_{IN}-Y_{21}V_{IF})$。
- **相邻 SM 递归消元与回代**（式 (10)–(19)）[pdf:p5 III-B]：令 $X_L=(V_L^T,I_L^T)^T$、$X_R=(V_R^T,I_R^T)^T$ 整理为 $A_{LL}X_L+A_{LR}X_R=J_L$ 与 $A_{RL}X_L+A_{RR}X_R=J_R$（式 (14)）；结合连续条件 $X_{RL}=X_R^k=X_L^{k+1}$，设 $M_k=[A^k_{RR}; A^{k+1}_{LL}]$（$2m\times 2m$）、$B_k=[A^k_{LR}; A^{k+1}_{RL}]$、$C_k=\mathrm{diag}(A^k_{RL},A^{k+1}_{LR})$，得合并阵 $A^{k\to k+1}=\mathrm{diag}(A^k_{LL},A^{k+1}_{RR})-B_k M_k^{-1}C_k$、合并源 $J^{k\to k+1}=[J^k_L;J^{k+1}_R]-B_k M_k^{-1}[J^k_R;J^{k+1}_L]$ 及回代 $X_{RL}=M_k^{-1}([J^k_R;J^{k+1}_L]-C_k[X^k_L;X^{k+1}_R])$。
- **桥臂等效、节点压缩与复杂度**（式 (20)–(24)）[pdf:p3 II-A] [pdf:p6 III-C] [pdf:p8 IV-B]：将 $A^{1\to N}$ 按电压子块 $P$（$a$ 块）与电流子块 $Q$（含 $-\alpha_{LL}, \alpha_{LR}, -\alpha_{RL}, \alpha_{RR}$）重排得 $Y^{1\to N}_{IF}=Q^{-1}P$、$J^{1\to N}_{IF}=Q^{-1}[J^{1\to N}_L;J^{1\to N}_R]$，叠加至外网 $Y_{EX}V_{EX}=J_{EX}+I_{EX}$ 得 $Y_NV_N=J_N$。单臂节点由 $N(n-m)+m$ 降至 $2m$；耗时拟合 $\text{CT}_{EM}\approx 0.15k+1.8$（线性）与 $\text{CT}_{DM}\approx 0.053k^{2.3}+80$。

### 实验配置与核心量化表
- **算例 A（精度，Fig. 6–9）**：双端两端口 MMC-HVDC，300 MW、$\pm 200\text{ kV}$，每臂 8 SM，$C=480\ \mu\text{F}$，两站 $\text{SCR}=3$；MMC1 控 $V_{dc},V_{ac}$，MMC2 控 $P,V_{ac}$；测稳态（MMC1 A 相上臂第 3 SM）、$t=7.0\text{ s}$ 有功阶跃（300→260 MW）、$t=11.3\text{ s}$ 双极短路并于 $11.303\text{ s}$ 闭锁 [pdf:p7 IV-A]。
- **算例 B（加速，Table I、Fig. 10）**：单端两端口 MMC + $\text{SCR}=3$ 交流网，$k\in\{48,72,144,288,576\}$，步长 $20\ \mu\text{s}$、时长 1 s；DM 全建于 PSCAD，EM 外部递归后以诺顿等效接入 [pdf:p6–p8 IV]。

| 评估项 / 每臂 SM 数 $k$ | 详细模型 DM | 等效模型 EM | 对比结果 / 备注 | 证据页 |
|---|---:|---:|---|---|
| $k=48$（20 μs，1 s） | 456.9 s | 7.9 s | 加速比 57.8× | [pdf:p8 Table I] |
| $k=72$（20 μs，1 s） | 1125.1 s | 10.6 s | 加速比 106.1×（>2 数量级） | [pdf:p8 Table I] |
| $k=144$（20 μs，1 s） | 5122.5 s | 23.5 s | 加速比 217.9× | [pdf:p8 Table I] |
| $k=288$（20 μs，1 s） | 26 722.8 s | 45.2 s | 加速比 591.2× | [pdf:p8 Table I] |
| $k=576$（20 μs，1 s） | 110 235.6 s | 88.5 s | 加速比 1245.6×（>3 数量级） | [pdf:p8 Table I] |
| 节点压缩（$m=2,n=6,N=200$） | 802 节点 | 4 节点 | $N(n-m)+m\to 2m$ | [pdf:p3 II-A] |
| 稳态电容电压误差（$k=8$） | 基准 | 重合 | 峰值误差典型 $<0.2\%$ | [pdf:p7 Fig. 7(b)] |
| 功率阶跃与双极短路闭锁 | 基准 | 难区分 | 3 ms 闭锁清故障；未报误差值 | [pdf:p7 Fig. 8–9] |

### 原稿口径微差注记
- **发表年份**：DOI 含 `2017`、2017-08-17 在线发表，正式刊期为 Vol. 33, No. 3, June 2018 [pdf:p1 Title]。
- **节点增量表述**：Sec. II-A 称每臂使外网阵增 $2m$ 维 [pdf:p3 II-A]；Sec. III-C 又称 $2m$ 接口已属外网故不增节点，并称直接求解新增全部 $N(n-m)+m$ 内部节点 [pdf:p6 III-C]。
- **误引与式 (13) 示意**：Sec. III-C 将向内回代误引为 Sec. II-A（实为 Sec. II-C）[pdf:p3 II-C] [pdf:p6 III-C]；式 (13) 将 $m\times m$ 单位阵示意绘为 $2\times 2$ 分块 $\pm I$ [pdf:p5 Eq. (13)]。
- **误差图细节**：正文报 Fig. 7(b) 峰值误差典型 $<0.2\%$，原图误差分轴（$-0.003\text{–}0.002\text{ p.u.}$）主体在 $\pm 0.002\text{ p.u.}$ 内，可见少量窄尖峰接近 $-0.0025\text{–}-0.003\text{ p.u.}$ [pdf:p7 Fig. 7(b)]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 物理页 | 章节与资产编号 | 展示内容摘要 | 建议直看原页场景 |
|---|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. I、Fig. 1 | 正式题名/作者/卷期/DOI；单端口 MMC 与 HBSM/FBSM（Fig. 1） | 核对元数据与背景 |
| [pdf:p2] | Sec. I–II、Fig. 2–3 | “port”定义；两端口 SM 与伴随电路（Fig. 2）；两端口 MMC（Fig. 3） | 核查 1–6 节点、$G_1\text{–}G_8$ 及级联 |
| [pdf:p3] | Sec. II-A–C、Sec. III-A、Fig. 4–5 | 广义 $m$ 端口伴随电路（Fig. 4）；递归流程图（Fig. 5）；200 SM 例 | 核查电流方向与三阶段流向 |
| [pdf:p4] | Sec. III-A、Eq. (1)–(8) | 导纳分块、两端口 $6\times 6$ 阵 $Y_{SM}$（Eq. 3）、向量与 Schur 补 | 复现单 SM 消元与矩阵元素 |
| [pdf:p5] | Sec. III-A–B、Eq. (9)–(19) | 内部回代（Eq. 9）；接口打包（Eq. 10–14）；合并回代（Eq. 17–19） | 必看原图核对 Eq. (13),(18),(19)（文本层错位） |
| [pdf:p6] | Sec. III-C–D、Sec. IV、Eq. (20)–(24) | 桥臂 $2m\times 2m$ 诺顿等效（Eq. 20–22）、组阵与闭锁插值 | 核对 Eq. (22) 逆阵与闭锁策略 |
| [pdf:p7] | Sec. IV-A、Fig. 6–9 | PC/PSCAD V4.6；双端 HVDC（Fig. 6）；稳态/阶跃/闭锁波形（Fig. 7–9） | 核查 Fig. 7(b) 误差尖峰与波形 |
| [pdf:p8] | Sec. IV-B、Sec. V、Table I、Fig. 10、Refs [1]–[14] | $k=48\text{–}576$ 耗时加速比表（Table I）；双对数拟合（Fig. 10）；结论 | 引用主表加速比与标度拟合 |
| [pdf:p9] | Refs [15]–[24]、作者简介 | 多端口文献 [18]–[21]、Dommel [22]、插值 [24] 及作者履历 | 追溯拓扑与插值原文献 |
