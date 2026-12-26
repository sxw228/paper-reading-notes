# Highly Parallel Sparse Cholesky Factorization

**作者**：John R. Gilbert, Robert Schreiber
**出处**：RIACS Technical Report 90.39（NASA-CR-188875；Submitted: SIAM Journal on Scientific and Statistical Computing）
**年份**：1990
**DOI**：10.1137/0913067
**Zotero key**：TUDTMNXF
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：46 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与版本**：源 PDF 为 1990-08 RIACS 技术报告（正文首页 1990-03-08，注投稿 SIAM JSSC），与题录 DOI 对应的 1992 年期刊版存在载体差异 [pdf:p1] [pdf:p3] [pdf:p5]。研究分布内存 SIMD 数据并行机（CM-2）能否高效求解任意稀疏实对称正定（SPD）矩阵 Cholesky 分解 A=LL^T，并检验“渐近分析+实测参数”性能模型用于并行算法选型的效度 [pdf:p5] [pdf:p7]。
- **方法机制**：
  1. **五参数模型**：基于“单数据单虚拟处理器（VP）”抽象，以随 VP 比 v 线性缩放的 32 位访存 μ，及归一化浮点 φ、近邻 news!!（ν）、超立方体前缀/广播 scan!!（σ）与通用路由 *pset/pref!!（ρ）建模 [pdf:p11–p15]。
  2. **Router Cholesky**：沿消去树 T(A) 按高度逐层执行左看左发起 cmod/cdiv；因子 L 列主序存于一维 VP 集，列内分段 copy-scan 广播，列间更新与树指针推进依赖 *pset :add 与两次 pref!! [pdf:p16–p20]。
  3. **Grid Cholesky**：在弦图 G*(A) 上执行无新增填充的块 Jess–Kees 重排（Reorder），每阶段同步消去全部单纯顶点并按不可区分关系划为独立单纯团 C，建高 ℏ 团树 [pdf:p10] [pdf:p23–p25]。分离一维 matrix-storage 与二维 factoring-grid（playing field）：每阶段经两次无冲突 *pset 将各活跃极大团 K=C∪adj(C) 主子阵按 first-fit by levels 二维装箱搬入网格，并行做 γ_C 步无主元局部 LU 与舒尔补更新，再用两次 *pset（含 :add 归约）写回 [pdf:p25–p26] [pdf:p30–p32] [pdf:p40–p42]。
  4. **稠密局部核**：对比脉动波前（news!!）与秩 1 更新（行/列 copy-scan，步数与舒尔补阶数 σ_C 无关）；二维模型平均 σ_C≈4γ_C 使秩 1 步数少 11 倍，故选用秩 1 局部 LU 并于阶段末转 Cholesky [pdf:p26–p28] [pdf:p31–p32]。
- **精确边界**：
  - **已验证**：CM-2 *lisp 试点实现，报告数据采自 NASA Ames 8192 核（带浮点协处理器）；稀疏实测详报两个二维五点方网格（Router 50×50、Grid 63×63），另测单稠密阵脉动与秩 1 占比 [pdf:p21] [pdf:p27–p28] [pdf:p34–p35]。
  - **前置条件**：实 SPD 无选主元；排序、符号分解 G*(A)、团树与装箱均串行预处理不计时；v 与网格边长限 2 的幂，试点版各阶段固定最大网格尺寸 [pdf:p9] [pdf:p12] [pdf:p25] [pdf:p31–p32] [pdf:p39]。
  - **未涵盖/未报告**：未报三角回代、并行预处理、核外版及非规则工程稀疏矩阵实测（仅理论推广至二/三维有限元嵌套剖分）；未测 64K 满机，未集成 CMIS/“sideways”向量芯片寄存器优化或动态 VP 比 [pdf:p9] [pdf:p21] [pdf:p29–p30] [pdf:p34] [pdf:p37–p39]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**（⌈x⌉ 为 ≥x 最小 2 的幂，η(X) 非零元数，p 物理核数 [pdf:p8] [pdf:p20]）：
  - Router：T_RC=(c₁ρ+c₂σ+c₃)φμh（μ∝⌈η(L)/p⌉，c₁≈5, c₂≈2, c₃≈4）；k×k 二维嵌套剖分（h=O(k), η(L)=O(k²log k)）时间 O(ρk³log k/p)，性能 O(p/log k)（三维 O(p)）[pdf:p20–p21]。
  - 极大团与稠密核：γ_C=|C|, σ_C=|adj(C)|，A(K,K)=[[X_C,E_C],[E_C^T,Y_C]] 消去得 L_C、E'_C=L_C⁻¹E_C、舒尔补 Y'_C=-E_C^TX_C⁻¹E_C [pdf:p25]。单阶段脉动 c₁νφμ+c₂φμ（c₁≈2(3γ₀+2σ₀)），秩 1 为 c₃σφμ+c₄φμ（c₃≈2γ₀, c₄≤c₂/3）[pdf:p27–p28]。
  - Grid：T_MS=c₅ρφμ_MS ℏ（c₅=4, v_MS=⌈η(L)/p⌉），T_PF=(c₆σ+c₇)∑_{s=0..ℏ} max γ_C φμ_s（c₆=2）；二维路由由 h=3k-1 降至 2log₂k-1，总时间 O((k²log²k/p)ρ+(k³/p)σ)，性能 O(p) [pdf:p23] [pdf:p32–p34]。32k² 固定网格 3k 步下有效率 (829/84)k³/(96k³)=10.3%；动态 VP 比理论上可达单稠密分解的 192% [pdf:p36]。
- **实验配置**：CM-2（满配 65536 核×65536 bit、16 维超立方体、每 32 核共享向量浮点与 transposer 芯片），报告采自 NASA Ames 8192 核，*lisp 32 位浮点，Sparspak 嵌套剖分串行预处理 [pdf:p11–p12] [pdf:p15] [pdf:p21] [pdf:p29] [pdf:p35]。
- **核心量化表**：

| 类别 | 项目或算例 | 原文实测或理论值 | 定位 |
|---|---|---|---|
| Table 1 | μ、φ(÷μ)、ν(÷φ)、σ(÷φ) | 4.77·v μs、7、2、16–20 | [pdf:p15] |
| Table 1 ρ | pset无冲突、pset :add(≈4与≈100冲突)、pref多冲突 | 64、108、203、430（÷φ） | [pdf:p15] |
| 稠密占比 | 脉动(News、Ctx、Mul、Div、M-S)；秩1(Scan、News、Mul、Div、M-S) | 30.4、43.5、7.1、9.1、10.1%；79.7、5.5、2.7、7.1、4.8% | [pdf:p27–p28] |
| Router | 50×50(n=2500,η(A)=7400,η(L)=48608,h=144,1.735M flops,v=8) | 实测 53s(路由≈41s)；预测 39s(ρ=200)+1.5s | [pdf:p21] |
| Grid | 63×63(n=3969,η(A)=11781,η(L)=85416,ℏ=11,3.659M flops,v=16,256×512) | 实测 6.13s(网 4.09s: scan 3.12、NEWS 0.15、算 0.82; 存 2.04s)；Move 12%、Factor 67%、Update 21%；预测 4.0s+1.5–4.7s | [pdf:p34–p35] |
| 速率 | Grid 对 Router；8K 实测、64K 外推、64K 峰值 | 快约 20×；0.597、4.77 Mflops、27 Gflops（差~5000×） | [pdf:p37–p38] |
| Table 2 | 阶段 ℏ 至深层 ℏ-2r、ℏ-2r-1 | R(s)=1..2^(2r+1)，∑(γ_C+σ_C)² 自 k² 稳于 25k²、24.5k² | [pdf:p33] |

- **原稿微差**：(1) Table 1 实测 σ=16–20、ν=2 [pdf:p15]，Sec. 4.2.3 写 σ≈3ν（称 scan 慢 3–4 倍）[pdf:p28]；(2) Sec. 4.4 存储时间 O(k²log²k/p) [pdf:p34]，Sec. 4.6 写固定机路由 O(log²k) [pdf:p36]；(3) Sec. 4.1.1 定义 ℏ 为阶段数减 1 [pdf:p24]，Sec. 4.5 写 ℏ=11 stages [pdf:p34]，Sec. 4.6 求和写 ∑_{s=1..h} max γ_C（Sec. 4.4 为 s=0..ℏ）[pdf:p33] [pdf:p36]；(4) Sec. 3.3 称模型见 Sec. 2.3.1，实位 Sec. 2.3.2 [pdf:p14] [pdf:p20]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 节/资产 | 摘要与直看点 |
|---|---|---|
| [pdf:p1] | 封面 | RIACS TR 90.39(Aug 1990,NASA-CR-188875)，核版本 |
| [pdf:p2] | 空白 | 封面背面空白 |
| [pdf:p3] | 扉页 | 题名、作者与 USRA、NASA、DARPA 资助 |
| [pdf:p4] | 空白 | 扉页背面空白 |
| [pdf:p5] | 首页 | 1990-03-08、PARC & RIACS 署名与摘要 |
| [pdf:p6] | S1.1 | 关键词、AMS 与数据并行通信挑战 |
| [pdf:p7] | S1.1–1.3 | 块操作适用性、两大目标与大纲 |
| [pdf:p8] | S1.3、S2 | ⌈x⌉(2的幂)、|S|、η(X)，核原图防乱码 |
| [pdf:p9] | S2.1–2.2 | Cholesky、串行预处理假设与 G(A) |
| [pdf:p10] | S2.2、Prop.1 | G*(A)、弦图、单纯团与命题 1 |
| [pdf:p11] | S2.2.1、2.3 | 消去树 T(A)；CM-2 硬件与 VP |
| [pdf:p12] | S2.3–2.3.1 | Gray 码、*lisp、news!!、scan!! |
| [pdf:p13] | S2.3.1 | copy-scan、分段扫描与 pref!! |
| [pdf:p14] | S2.3.1–2.3.2 | *pset :add 与五参数定义，核希腊字母 |
| [pdf:p15] | **Table 1** | CM-2 五参数表(含 φ=7)，必看高清图 |
| [pdf:p16] | S3.1、伪码 | Sequential-Cholesky 与左看右看定义 |
| [pdf:p17] | S3.1、伪码 | Router-Cholesky 伪代码与左发起机理 |
| [pdf:p18] | S3.2 | 列主序与 8 个 pvar(原图含 j!!) |
| [pdf:p19] | S3.2、代码 | cdiv、cmod 代码与 next-update!! |
| [pdf:p20] | S3.2–3.3 | cmod 续码与 T_RC 公式，核 c₁–c₃ |
| [pdf:p21] | S3.3–3.4 | 二三维渐近阶与 50×50 53s 实测预测 |
| [pdf:p22] | S3.4–3.5 | 实测残差、路由瓶颈与四变体比较 |
| [pdf:p23] | S4、4.1.1 | Grid 概述(3k-1→2log₂k-1)，核原图 |
| [pdf:p24] | S4.1.1、伪码 | Reorder 伪码、团树高 ℏ 与点 Jess–Kees |
| [pdf:p25] | S4.1.2、伪码 | 分块 A(K,K)、舒尔补与 Grid-Cholesky |
| [pdf:p26] | S4.2–4.2.1 | 多稠密 LU 与脉动 3γ_C+2σ_C 步 |
| [pdf:p27] | S4.2.1–4.2.2 | 脉动公式、5 项占比与秩 1，核缺失式 |
| [pdf:p28] | S4.2.2–4.2.3 | 秩 1 公式、5 项占比与 σ≈3ν 微差 |
| [pdf:p29] | S4.2.3 | 1/60 效率、Ho–Johnsson 与向量芯片 |
| [pdf:p30] | S4.2.3、4.3 | “sideways” 布局与 grid-factor 代码 |
| [pdf:p31] | S4.3.1–4.3.2 | 双 VP 集 pvar(原图含 grid-j!!) |
| [pdf:p32] | S4.3.2、4.4 | first-fit by levels 装箱与 T_MS |
| [pdf:p33] | **Table 2** | 二维模型各层团规模与 T_PF，必看高清 |
| [pdf:p34] | S4.4–4.5 | Grid 总时间(OCR 缺损)与 63×63 参数 |
| [pdf:p35] | S4.5–4.6 | 63×63 6.13s 细分、预测与三阶段占比 |
| [pdf:p36] | S4.6 | 10.3% 五因子、192% 率与 O(log²k) 微差 |
| [pdf:p37] | S4.6、S5 | 20× 加速、0.597/4.77 Mflops 与结论倍率 |
| [pdf:p38] | S5 | 5000× 峰值差、CMIS 与前两展望 |
| [pdf:p39] | S5、附录 | 核外与并行预处理展望、附录存储 pvar |
| [pdf:p40] | 附录、代码 | factoring-grid pvar 与搬入函数头 |
| [pdf:p41] | 附录、代码 | 对称双 *pset 与写回函数前半 |
| [pdf:p42] | 附录、代码 | :add 归约与单阵秩 1 函数头 |
| [pdf:p43] | 附录、代码 | 令牌初始化、扫描与 news!! 推进 |
| [pdf:p44] | 附录、文献 | 四令牌数学语义与文献 [1]–[6] |
| [pdf:p45] | 文献 | 文献 [7]–[17](Gilbert, Jess–Kees 等) |
| [pdf:p46] | 文献 | 文献 [18]–[19](Cray Y-MP 与 Zmijewski) |
