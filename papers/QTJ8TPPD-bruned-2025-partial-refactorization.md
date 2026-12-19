# Partial Refactorization Techniques for Electromagnetic Transient Simulations

**作者**：Boris Bruned, Anas Abusalah, Jean Mahseredjian, Sébastien Dennetière, Omar Saad
**出处**：IEEE Transactions on Power Delivery, Vol. 40, No. 4, pp. 1795–1801
**年份**：2025
**DOI**：10.1109/TPWRD.2025.3574482
**Zotero key**：QTJ8TPPD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与基线**：含逆变器电网 EMT 仿真以改进增广节点分析（MANA）与伴随电路解稀疏非对称 $Ax=b$，非线性元件经牛顿法诺顿等效更新 $A$ [pdf:p1–p2 Sec. I–II]。EMTP 中 KLU/MKLU 经 AMD 重排后行部分选主元左看 G-P 分解 [pdf:p1–p2 Sec. I–II, Alg. 1]。开关与非线性迭代使 LU 重分解成瓶颈 [pdf:p1 Sec. I] [pdf:p2 Sec. III.A]。重分解沿用符号分析、主元置换 $P_p$ 与稀疏模式，在 $A''$ 上行无选主元 G-P 分解，MKLU 增主元校验并在失效时回退完整分解 [pdf:p2 Alg. 2]：KLU（Refact）算全列，MKLU 原法（RefactChg [6]）自最小变更列 $n_{chg}$ 算至末列 [pdf:p2 Eq. (8)–(9)]。
- **路径法（RefactPath/RefactPathPre）**：由无选主元下三角求解知，$U_{jk}\neq 0$ 时列 $k$ 依赖列 $j$ [pdf:p3 Alg. 3]。建 $U$ 消去图 $G_U=(V_U,E_U)$（$U_{ij}\neq 0\Rightarrow(i,j)\in E_U$），对 $A''$ 更新列 $k$ 做 DFS 得可达列集 $C_k$，取并得最小列集 [pdf:p3 Eq. (10)–(11)]。$U$ 用 CSR 存储加速按行 DFS；相较 CSC 格式 $L$ 对称法 [12]，本法适于 $G_L\neq G_{U^T}$ 非对称因子 [pdf:p3 Sec. III.B]。原阵变更元 $(i,j)$ 经 $j'=Q^{-1}(j)$ 映至 $U$ 列；因 $G_U$ 依赖 $P_p$，完整分解后须重算路径 [pdf:p3–p4 Sec. III.B]。RefactPathPre（Alg. 4–5）预算全量路径；RefactPath（Alg. 6）按需渐进缓存 [pdf:p4 Alg. 4–6]。
- **块三角法（RefactChg+BTF）**：符号分析对 $A$ 行 BTF 置换；对称稀疏模式与传输线时延解耦子网使 $A_{BTF}$ 化为 $m$ 个对角块 $A_{ii}$ [pdf:p4 Eq. (13)–(14)]。每时步仅对更新子块行 RefactChg，串行降填充减列数，不依赖主元且可并行 [pdf:p4 Sec. III.C] [pdf:p7 Sec. V]。
- **边界与未报告项**：仅单机 CPU 离线串行，未报并行或实时硬件数据 [pdf:p1–p2 Sec. I] [pdf:p4 Sec. IV]。未披露主元阈值、RefactPath+BTF、总耗时加速比、WCET 与内存；Table VII 仅两例 [pdf:p2 Sec. III.A] [pdf:p6 Table V–VII]。主元失效率近 20% 时路径频繁重建，RefactPath 增益接近或略低于 BTF；无传输线时 BTF 退为单块失效，RefactPath 仍有效 [pdf:p6 Sec. IV]。完整分解局部化留待后续 [pdf:p6–p7 Sec. IV–V]。
- **原稿微差**：[pdf:p3 Sec. III.B, Fig. 1–2, Eq. (12)] 正文给列 1 路径 {4,8,10}、列 2 路径 {6,7,9}（Fig. 2 高亮 1,4,8,10 与 2,6,7,9），Eq. (12) 印 {4,6,7,8,10}，漏 9 且缺起始列 1,2；终止条件印 “no diagonal non-zeros”，与非对角遍历有出入。另 [pdf:p5 Sec. IV] 统述 $t=1$ s 施 100 ms 故障，T0-DM 时长标 1 s，未说明 [pdf:p6 Table V]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：MANA $Ax=b$（增广 $[Y_n,A_c;A_d,A_x][v_n;x_x]=[i_n;b_x]$），$A=LU,Lx'=b,Ux=x'$ [pdf:p2 Eq. (1)–(5)]；重排 $A'=PAQ,A''=P_pA'$ [pdf:p2 Eq. (6)–(7)]；列集 $C_{Ref}=[[1,n]]$、$C_{Chg}=[[n_{chg},n]]$ [pdf:p2 Eq. (8)–(9)]、$C_k=\text{Reach}_{G_U}(k)$、$C_{Path}=\bigcup C_k$ [pdf:p3 Eq. (10)–(11)]；BTF $A_{BTF}=P_{BTF}AQ_{BTF}=\text{diag}(A_{ii})$ [pdf:p4 Eq. (13)–(14)]；$e\%=100\|\tilde{f}-f\|_2/\|f\|_2$（相对 Refact，测功率/直流电压）[pdf:p5 Eq. (15)]。
- **配置**：Threadripper PRO 5995WX @ 2.70 GHz，EMTP-MKLU，潮流初始化 [pdf:p1 Sec. I] [pdf:p4–p5 Sec. IV]。步长：IEEE-39 20 μs、T0-DM 10 μs（1 s），余 6 例 50 μs（2 s）；$t=1$ s 施 100 ms 故障；Table I 列 5 方案 [pdf:p4–p5 Sec. IV, Table I]。

**表 1（Table II–III）** [pdf:p5 Table II–III]（Rnon/Lnon 阻感，ZnO 避雷器，SW 开关，TH 晶闸管，SM/ASM 电机）：

|算例|$n$,$nnz$|BTF(最大)|Rnon,Lnon,ZnO|SW,TH|SM,ASM|
|---|---|---|---|---|---|
|IEEE-39|499,1711|26(60)|-,87,-|-,-|10,-|
|WP-grid|1393,5073|23(240)|15,63,12|235,12|2,5|
|400kV-Fr|1516,6322|47(76)|-,126,-|78,-|62,-|
|IEEE-118|3786,16908|12(1275)|-,519,-|107,-|69,-|
|HVDC-BM5|4228,15264|12(828)|346,-,-|1133,96|2,2|
|T0-AVM|5105,27863|37(672)|30,564,-|457,-|72,10|
|T0-DM|5093,26681|28(687)|270,564,-|504,-|72,10|
|Celtic|27652,173296|428(1261)|-,840,-|48,-|40,0|

**表 2（Table IV–VI）** [pdf:p5 Table IV] [pdf:p6 Table V–VI]（RefactChg 基准；$\varepsilon$ 极小；余三法 $e\%=0$；$S$ 对 RefactChg=1）：

|算例|Solver,Total(s)|Iter|Ref%|FactNb(Fact%)|e%BTF|S(Ref,BTF,Path)|
|---|---|---:|---:|---|---:|---|
|IEEE-39|2.19,6.71|1.15|32.36|4($\varepsilon$)|0|0.94,1.12,1.25|
|WP-grid|6.63,35.05|2.06|64.59|2975(4.04%)|2.96e-8|0.73,1.10,1.41|
|400kV-Fr|7.13,23.45|1.83|33.63|4($\varepsilon$)|1.74e-9|0.96,1.17,1.47|
|IEEE-118|19.67,79.16|1.52|50.08|4($\varepsilon$)|0|0.93,1.14,1.70|
|HVDC-BM5|38.27,125.47|3.64|37.45|17657(19.90%)|4.9e-2|0.83,1.14,1.15|
|T0-AVM|33.51,109.33|2.04|41.64|49(0.08%)|4.39e-9|0.90,1.34,1.64|
|T0-DM|551.29,748.11|6.42|87.63|242390(21.69%)|1.56e-8|0.95,1.38,1.33|
|Celtic|254.45,327.43|1.96|99.59|60(0.04%)|2.03e-9|0.93,2.80,3.01|

- **Table VII 与小结**：相对 RefactPath=1，RefactPathPre 在 HVDC-BM5 为 0.57、T0-DM 为 0.53 [pdf:p6 Table VII]。BTF 全例 $e\%<5\times 10^{-2}\%$ 且波形重合 [pdf:p5–p6 Fig. 4–5]；RefactPath 在 7/8 例最快（Celtic 3.01×，BTF 2.80×），仅 T0-DM 略低于 BTF [pdf:p6 Table V–VI]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|印刷页|定位|回查要点|
|---|---:|---|---|
|[pdf:p1]|1795|题名、DOI、Sec. I|作者单位（RTE、PGSTech、Polytechnique Montreal、Hydro-Québec）与 [1]–[13]。|
|[pdf:p2]|1796|Sec. II–III.A、Eq. (1)–(9)、Alg. 1–2|MANA、AMD/主元置换、Alg. 1–2 与 Refact/RefactChg。|
|[pdf:p3]|1797|Alg. 3、Sec. III.B、Eq. (10)–(12)、Fig. 1–2|下三角依赖、$G_U$/DFS 图示及 Eq. (12) 漏 9 微差。|
|[pdf:p4]|1798|Alg. 4–6、Sec. III.C–IV、Eq. (13)–(14)、Table I|路径算法、BTF、Table I、CPU 与前 3 算例。|
|[pdf:p5]|1799|Fig. 3、Sec. IV、Eq. (15)、Table II–IV|Celtic 图（400/225/90/63 kV）、配置及 Table II–IV。|
|[pdf:p6]|1800|Fig. 4–5、Table V–VII、Sec. IV|HVDC-BM5 与 Celtic 波形、Table V–VII 及边界。|
|[pdf:p7]|1801|Sec. IV–V、Ref. [1]–[21]|局部完整分解展望、结论与 21 篇文献。|
