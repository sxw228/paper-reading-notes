# Matrix Low-dimensional Qubit Casting Based Quantum Electromagnetic Transient Network Simulation Program

**作者**：Qi Lou, Yijun Xu, Wei Gu
**出处**：IEEE Transactions on Quantum Engineering（已录用作者版 / Early Access）
**年份**：2026
**DOI**：10.1109/TQE.2026.3712782
**Zotero key**：EY822HYI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含高频开关电力电子器件的量子电磁暂态仿真（QEMTP）中，HHL 深度大怕噪声（RLC 需 7b、102 层），仅无噪声模拟 [pdf:p1 Sec.I]；VQLS 存三瓶颈 [pdf:p1–p2 Sec.I]：(1) N=2^n 导纳阵 Pauli 投影 O(N^4)，10b NumPy 超 7 h [pdf:p3–p4 Rem.1]；(2) 单次代价并行电路 2n4^(2n)（n=7 超 10^9）[pdf:p7 Rem.3]；(3) 二值开关致拓扑频变重映射，此前算例不含电力电子器件 [pdf:p2 Sec.I]。

### 方法机制
MLQC-QEMTP（Alg.1）含三机制 [pdf:p2 Sec.I]：
1. **MLQC 预处理（Sec.IV-A）**：补单位阵扩至 2^n 维 G̃ [pdf:p3 Eq.3]，经 GKD 重排 SVD 拆为 R 对低维阵（2^⌈n/2⌉、2^⌊n/2⌋）Kronecker 积，低维投影再合并；由 Thm.1 满秩无损，复杂度 O(N^4)→O(RN^2)（最坏 O(N^3)，模块化网 R≪N）[pdf:p5–p6 Rem.2]。
2. **实值约简（Sec.IV-B）**：Thm.2 证实对称阵对奇数个 σ_Y 基投影为 0，δ_ii'j、β_ii' 恒实，Hadamard 免 S 门虚部电路，无损减半电路并缩减对称块基空间 [pdf:p4 Fig.4]、[pdf:p6–p7 Thm.2]。
3. **固定导纳开关 FASM（Sec.IV-C）**：恒导纳 Y_sw 并联历史电流源等效开关 [30]，通断仅改右端历史电流，G̃ 恒定、预处理仅一次 [pdf:p7 Fig.6]；步内用 Ry+CZ ansatz、局部代价、参数移位梯度、态层析与迭代残差补偿 [pdf:p3–p4 Sec.III]、[pdf:p7 Alg.1]。

### 精确边界条件
- **已验证范围**：预处理测 2–10b（4–1024 维）随机实对称满秩阵 [pdf:p8 Table I]、n=9 秩截断 [pdf:p8 Fig.7] 及 10–70 台光伏变流器（83–563 维、7–10b、R=5–8）[pdf:p10–p12 Table IV]；完整时域经 statevector 验于 Buck（4 维/2b）与全桥（8 维/3b）[pdf:p9–p11 Sec.V]。
- **显式前置条件**：实值约简需 G̃ 实对称 [pdf:p6 Thm.2]；主文误差相对 FASM 经典 EMTP，FASM 开关瞬间误差与交叉初始化补偿（约 10^-5）留待后续 [pdf:p9 Sec.V-B]、[pdf:p12 App.B]；Sec.VI 声明非端到端加速，受态制备（一般 O(N)，高效 QRAM O(log N)）、全层析（≥O(N/ε_tom)）、代价采样（O(N^4)）、贫瘠高原及云通信制约；当前超 4b 难可靠仿真，10 变流器网约简后单次仍需 11,385,992 电路 [pdf:p10–p11 Sec.VI]。
- **本文未涵盖或未报告**：未上真实 NISQ 硬件，未测硬件/散粒噪声 [pdf:p9 Sec.V-B]；未报 CPU/GPU 型号、Buck 开关频率与 L,C,R,r 值、时域墙钟耗时 [pdf:p8–p10 Sec.V]；未解多秩 GKD 耦合子方程（Eq.36）独立分解 [pdf:p8–p9 Sec.V-A]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **EMTP/QEMTP** [pdf:p2–p3 Sec.II]：Gv=i_inj+I_his=i (1)；G̃=diag(G,I) (3)；G̃|v⟩=|i⟩ (5–6)。
- **VQLS 与补偿** [pdf:p3–p4 Sec.III]：G̃=Σc_ig_i，c_i=2^-n Tr(G̃g_i) (8–9)；C_L=1/2−(1/2n)(Σc_ic_i'*δ_ii'j)/(Σc_ic_i'*β_ii') (11a)；∂L/∂α_i=[L(α_i+π/2)−L(α_i−π/2)]/2 (13)；Δi^(k)=î−G̃ṽ^(k-1)，G̃Δv^(k)=Δi^(k)，||Gṽ^(k)−î||_2≤ε (14–16)。
- **MLQC/约简/FASM** [pdf:p5–p9 Sec.IV–V]：GKD min||Ḡ̃−Σvec(B_r)vec(C_r)^T||_F (19)；Ĝ=ΣΓ_r⊗Z_r=Σc_kg_k (21–23)；2^n<N_{c≠0}≤ΣC_n^{2i}3^{n-2i} (30)；N_red=nN_{c≠0}^2 (31)；I_h=αY_sw U(t−Δt)+βI(t−Δt) (32)，α_on≠1,β_on=−1,α_off=1,β_off≠−1 (33)；ε=||G̃−Σ2c_iG̃_i||_F/||G̃||_F (34)；ε_r=||(v−v*)/v*|| (37)。

### 实验配置
- **环境**：Origin Quantum Cloud（PyQPanda 3.8.3.4，东南大学大数据中心）、NumPy 1.26.4、scikit-sparse 0.4.14、SciPy 1.14，statevector；github.com/QiLou-SEU/MLQC_Based_QEMTP [pdf:p8–p9 Sec.V]。
- **算例**：随机阵 n=2–10（R=N；n≤8 均 100 次，n≥9 均 10 次）[pdf:p8 Sec.V-A]；Buck（50 V、D=0.8、25 μs、0.14 s；Table II α_on=−1−√2,β_on=−1,α_off=1,β_off=1−√2,Y_sw=√(C/L)；ε=10^-7、3 层、CG seed 42、gtol<10^-5）[pdf:p9 Sec.V-B]；全桥（400 V RMS、4 mF、0.5 mH、100→50 Ω、2.5 kHz SPWM、10 μs；ε_set=10^-10、5 层、CG seed 42、gtol<10^-7）[pdf:p9 Sec.V-C]；光伏（10–70 单元，900 V、0.5 Ω、2.5 kHz、8 mF、1 mH，仅评预处理）[pdf:p10–p12 Sec.V-C]。

### 核心量化表

**表 1：MLQC 预处理加速（Table I [pdf:p8 Table I]、Table IV [pdf:p12 Table IV]）**

|基准|维/b/秩|MLQC(s)|误(10^-15)|Pauli(s)|误(10^-16)|加速比|
|---|---|---:|---:|---:|---:|---:|
|随机|4/2b/4|0.00608|0.214|0.00033|0.731|0.055×|
|随机|512/9b/512|9.09756|2.30|819.257|9.44|90.052×|
|随机|1024/10b/1024|109.721|2.93|15552.6|13.3|141.746×|
|光伏10|83/7b/5|0.01626|0.462|0.77769|2.77|47.819×|
|光伏70|563/10b/8|0.74544|0.730|65.5578|7.47|87.946×|

注：Table I 8–256 维加速 2.43–35.69×，Table IV 20–60 单元秩 6、加速 71.34–86.34×，误差皆 10^-15 级 [pdf:p8 Table I]、[pdf:p12 Table IV]。

**表 2：开关算例精度与削减（Table III 及正文 [pdf:p9–p10 Table III]）**

|算例|VQLS(10^-9)|MLQC(10^-9)|单次|迭代×修|每步(10^3)|1ms(10^6)|
|---|---:|---:|---:|---:|---:|---:|
|DC-DC|0.1177|0.09987|128|~70×3|26.88|1.072(0.14s约150.53M)|
|AC-DC|8.9428|4.8341|2,700|~300×4|3,240|324(全程未报)|

> **原稿微差**：(1) Fig.7（n=9）红虚线降向 0（误差）、橙实线升至 ~150 s（时间），图例标反且正文误称时间随 R 降；R=512 ~150 s 与 Table I 9.098 s 存量级差 [pdf:p8 Fig.7]。(2) 全桥阶跃正文 0.02 s [pdf:p9 Sec.V-C]，Fig.11(b) 0.025 s [pdf:p11 Fig.11]。(3) Eq.(8) 下限印 i=0 [pdf:p3 Eq.8]；Eq.(22) 基上限及重数印 2^⌈n/2⌉,2^⌊n/2⌋ [pdf:p5 Eq.22]；Eq.(34) 含因子 2 与 G̃_i [pdf:p8 Eq.34]；光伏 10 单元 7b 1193 项给出 22,771,984=2(7+1)×1193^2（含 β_ii'）[pdf:p10 Sec.V-C]，异于 Eq.(31) [pdf:p7 Eq.31]；Table III DC-DC 1 ms 印 1.072（40×26.88k=1.0752×10^6）[pdf:p10 Table III]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|关键资产|核验要点|直看场景|
|---|---|---|---|
|[pdf:p1]|题名、DOI、Sec.I|已录用作者版；HHL/VQLS 瓶颈|核版本立意|
|[pdf:p2]|Fig.1、Eq.(1)–(2)|RLC 等效；贡献与非端到端声明|查贡献方程|
|[pdf:p3]|Fig.2、Eq.(3)–(10)|6b 3 层 Ry+CZ；10b 投影>7 h|查扩维线路|
|[pdf:p4]|Fig.3–4、Eq.(11)–(16)|Bloch 球；Hadamard 含 S 门|查代价测试|
|[pdf:p5]|Eq.(17)–(23)、Thm.1|NKD/GKD、MLQC、O(RN^2)|核 MLQC|
|[pdf:p6]|Fig.5、Thm.2、Eq.(24)–(30)|MLQC 框图；Y 门偶数原理|查框图证明|
|[pdf:p7]|Fig.6、Alg.1、Eq.(31)–(33)|FASM 等效；算法 1 伪代码|复现全流程|
|[pdf:p8]|Table I、Fig.7、Eq.(34)–(36)|4–1024 维表；n=9 图与仓库|查主表微差|
|[pdf:p9]|Table II、Eq.(37)|FASM 阻尼；Buck/全桥配置|查配置口径|
|[pdf:p10]|Fig.8–10、Table III|拓扑、Buck 波形误差、表 III|核拓扑表III|
|[pdf:p11]|Fig.11–12、Sec.VI|全桥波形(0.025 s)；光伏；边界|核阶跃边界|
|[pdf:p12]|Table IV、App.A–B、Fig.13|光伏表；NKD SVD；FASM 误差|查工程网表|
|[pdf:p13]|References [7]–[35]|HHL/VQLS、Van Loan、FASM|溯源对比文|
