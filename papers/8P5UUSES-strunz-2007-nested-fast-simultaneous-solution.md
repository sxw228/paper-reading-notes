# Nested Fast and Simultaneous Solution for Time-Domain Simulation of Integrative Power-Electric and Electronic Systems

**作者**：Kai Strunz, Eric Carlson
**出处**：IEEE Transactions on Power Delivery, vol. 22, no. 1, pp. 277–287, Jan. 2007
**年份**：2007
**DOI**：10.1109/TPWRD.2006.876657
**Zotero key**：8P5UUSES
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含电力电子变换器的综合电力-电子系统（储能/补偿、DG、全电船舶、HVdc）在 EMTP 时域仿真中存在解耦与效率两难：断开接口预测电压/电流需极小步长保稳定；迭代补偿加重负担；单块稀疏 LU 在开关变态时须整网重装配与重分解 `[pdf:p1 Sec. I]`。

### 方法机制（GENE：Generation of Electric Network Equivalents）
1. **嵌套父-子同步架构**：基于节点撕裂，父层交集网络不按 Eq. (1)–(2) 求块逆，而由各子划分经 Kron 缩减在端口生成 Norton 微型等值，与支路伴随模型 Eq. (3) 同构 `[pdf:p2–p3 Sec. I–II, Eq. (6)]`。父层以节点分析按 stamping 装配等值与支路，仅解端口电压 `[pdf:p3 Sec. III-A]`。
2. **无解耦交互与自然分网**：每步父仿真解端口电压后向 `M^⊂` 个子仿真下发 `v_t^⊂`；子层解内部电压 `v_d^⊂`（或状态 `x^⊂`）、推进支路并返回 `(Y_N^⊂, j_N^⊂)` `[pdf:p3–p4 Fig. 4–5, Sec. III-B–C]`。无人工延时，保留集总耦合；仅任一 `Y_N^⊂` 变态时父层才重构并重分解缩减交集阵 `[pdf:p3 Sec. III-A]`。时延 ≥ 步长的分布线单步解耦，可建独立父仿真 `[pdf:p4 Sec. III-A]`、`[pdf:p6 Sec. V-B1]`。
3. **状态指示与预计算访问**：非线性支路分段线性近似，混合进制算法（Fig. 14）编码为唯一状态号 `s∈{0,…,S−1}` `[pdf:p4 Sec. III-D]`、`[pdf:p9–p10 App. C.2, Fig. 14]`。仿真前结合最小度排序为全部 `S` 状态稀疏预存子层 LU、等值及传输/耦合阵，按 `s` 寻址 `[pdf:p4–p5 Sec. III-B, III-D]`、`[pdf:p10 App. C.2]`。存储状态数由 `∏ S_m` 降至 `∑ S_m`（两 6 脉动单元 `192+192≪192·192`），变态时子层免重分解且乘法量恒定 `[pdf:p4–p5 Sec. III-D, III-F]`、`[pdf:p10 App. C.4]`。
4. **异构联合仿真**：接口契约仅传 `v_t^⊂↔(Y_N^⊂, j_N^⊂)`，子层算法透明；示范节点父层耦合状态空间子层，用权重平均积分离散状态方程并经 Kron 缩减输出端口等值 `[pdf:p5 Sec. IV]`、`[pdf:p8–p9 App. A–B]`。

### 精确边界、未报告项与原文微差
- **硬件与前提**：实测在单核 PC（Pentium 4 2.4 GHz, 256 MB RAM）串行执行，多子仿真并行需多处理器 `[pdf:p7–p8 Sec. V-B2, V-B4]`；子划分边界由用户手动划定，自动分解为后续工作；免重分解依赖分段线性近似 `[pdf:p8 Sec. VI]`；状态空间子层仅验证于单端口线性无源 4 阶滤波器 `[pdf:p5–p6 Sec. IV-B, V-A]`。
- **未报告项**：两算例无定量误差数值（仅 Fig. 10 波特图与 Fig. 12 波形）`[pdf:p6–p7 Fig. 10, Fig. 12]`；未报告预计算耗时、预存内存字节数、平均单步耗时及父层重分解占比（Table I 仅列最大单步耗时）`[pdf:p7–p8 Table I]`；引用 [11] 追踪开关事件，正文未展开插值流程 `[pdf:p4 Sec. III-A]`、`[pdf:p7 Sec. V-B3]`。
- **原文微差**：(1) Sec. V-B1 称每侧调用 5 个子仿真 `[pdf:p6 Sec. V-B1]`，而 Fig. 11 在 parent A、B 内各绘 6 个子划分（A.1–A.6 与 B.1–B.6，含直流滤波 A.6/B.6）`[pdf:p7 Fig. 11]`；(2) VISTA 全称在 Sec. V 为 `virtual integrator ...` `[pdf:p6 Sec. V]`，在 Sec. VI 为 `virtual infrastructure ...` `[pdf:p8 Sec. VI]`；(3) App. C.2 中 `ν=1` 前文称可饱和平波电抗器 `L_sm` `[pdf:p4 Sec. III-D]`、`[pdf:p9 App. C.2]`，在 `σ_10=2` 示例句写作 `saturable transformer` `[pdf:p10 App. C.2]`。

## 2. 关键公式、实验配置与核心量化表

| 模块 | 核心公式 | 说明与定位 |
|---|---|---|
| 伴随/等值 | `Y_B v_B=j_B+i_B`；`Y_N^⊂ v_t^⊂=j_N^⊂+i_t^⊂` | 支路与微型等值端口同构 `[pdf:p2–p3 Eq. (3), (6)]` |
| 节点子层 | `L_dd^⊂ U_dd^⊂ v_d^⊂=j_d^⊂−Y_de^⊂ v_e^⊂−Y_dt^⊂ v_t^⊂`；`Y_N^⊂=Y_tt^⊂−T_td^⊂ Y_dt^⊂`；`j_N^⊂=j_t^⊂−T_td^⊂ j_d^⊂−Y_{jN,ve}^⊂ v_e^⊂` | `T_td^⊂ Y_dd^⊂=Y_td^⊂`，`Y_{jN,ve}^⊂=Y_te^⊂−T_td^⊂ Y_de^⊂` `[pdf:p4 Eq. (7)–(8)]`、`[pdf:p9 Eq. (C.8)–(C.11)]` |
| 状态空间 | `P^⊂ x^⊂+Q^⊂ v_t^⊂=η_x^⊂`；`Y_N^⊂=D^⊂−T_CP^⊂ Q^⊂`；`j_N^⊂=−T_CP^⊂ η_x^⊂` | `T_CP^⊂ P^⊂=C^⊂`；步长 `τ`，`w=1` 梯形、`w=0` 后向欧拉 `[pdf:p5 Eq. (9)–(15)]`、`[pdf:p8–p9 Eq. (A.1)–(B.7)]` |
| 状态/乘法 | `S=∏ P_ν^{φ_ν}`；GENE `N_d^2+2N_d N_t` vs. 纯撕裂 `(N_d^3−N_d)/3+N_d^2+N_d^2 N_t+N_d N_t^2+2N_d N_t` | 6 阀+1 饱和电抗 `2^6·3^1=192`；满阵变态 GENE 消去 `N_d^3` `[pdf:p4 Sec. III-D]`、`[pdf:p9–p10 Eq. (C.12), App. C.4]` |

- **算例 1**：4 阶高通滤波器（`R_1=83.00 Ω, R_2=50.00 Ω, L_1=15.10 mH, L_2=9.69 mH, C_1=6.57 μF, C_2=78.90 μF`），`x^⊂=(i_L1,i_L2,v_C1,v_C2)^T`，`τ=50 μs, w=1`；`10^0–10^4 Hz` 波特图吻合解析解，极高频略偏 `[pdf:p6 Sec. V-A, Fig. 8–10]`。
- **算例 2（CIGRE HVdc）**：50 Hz 源、整流 345.00/211.25 kV、逆变 206.56/230.00 kV、500 kV/1360 km 分布直流线、阀缓冲 `R_sn=6000 Ω, C_sn=40 nF`；分 parent A、B，每侧交集 5 单相节点 `[pdf:p6–p7 Sec. V-B1, Fig. 11]`。平台：VISTA、DJGPP v2、单核 P4 2.4 GHz、256 MB RAM `[pdf:p6–p7 Sec. V, V-B2]`。波形：EMTP（DCG EPRI v3.a，无插值，`10 μs`）vs. GENE（含 [11] 追踪，`100 μs`），0–40 ms 内 `v_V1, i_V1` 吻合 `[pdf:p7 Sec. V-B3, Fig. 12]`。

| CIGRE HVdc 方案（单核 P4 2.4 GHz） | 最大单步耗时 | 说明 |
|---|---|---|
| GENE（嵌套父-子+最小度+子层预存） | `30 μs` | `τ>30 μs` 单核达实时/超实时 `[pdf:p7–p8 Table I]` |
| minimum degree（parent A、B 各单块） | `39 μs` | 单块稀疏排序基线 `[pdf:p8 Table I]` |
| full-matrix（无稀疏与最小度优化） | `300 μs` | 全矩阵基线 `[pdf:p8 Table I]` |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位 | 摘要与回查要点 |
|---|---|---|
| `[pdf:p1]` | 标题–Sec. I | 元数据、动机、单块最小度与节点撕裂 |
| `[pdf:p2]` | Sec. I–II, Fig. 1–2, Eq. (1)–(4) | 边界块对角、支路导纳张量、交集与 stamping |
| `[pdf:p3]` | Sec. II–III-A, Eq. (5)–(6), Fig. 3–5 | 逆变交流子划分、父层 6 步、端口契约 |
| `[pdf:p4]` | Sec. III-A–D, Fig. 6–7, Eq. (7)–(8) | 非嵌套 Step 2、6 脉动桥、子层方程、192 状态 |
| `[pdf:p5]` | Sec. III-D–IV-B, Eq. (9)–(15) | 状态数对比、效率分析、状态空间 Kron 缩减 |
| `[pdf:p6]` | Sec. V–V-B1, Fig. 8–10 | 4 阶滤波器参数/波特图、“5 子仿真”正文 |
| `[pdf:p7]` | Sec. V-B1–4, Fig. 11–12 | CIGRE 拓扑（A.1–A.6/B.1–B.6）微差、阀波形 |
| `[pdf:p8]` | Table I, Fig. 13, Eq. (A.1)–(A.3) | 耗时表、单核限制、结论、电感权重积分 |
| `[pdf:p9]` | App. B–C.2, Eq. (B.4)–(C.12) | 状态离散、节点 Kron 缩减、状态编码与总数 |
| `[pdf:p10]` | Fig. 14–15, App. C.2–C.4 | 状态索引伪代码、`s=134`、子层 6 步、乘法量 |
| `[pdf:p11]` | Ref. [11]–[25], 作者简介 | 后半参考文献（[11]、[12]、[25]）与简介 |
