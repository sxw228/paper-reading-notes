# Towards Higher Performance and Robust Compilation for CGRA Modulo Scheduling

**作者**：Zhongyuan Zhao, Weiguang Sheng, Qin Wang, Wenzhi Yin, Pengfei Ye, Jinchao Li, and Zhigang Mao
**出处**：IEEE Transactions on Parallel and Distributed Systems (TPDS), Vol. 31, No. 9, pp. 2201–2219, Sept. 2020
**年份**：2020
**DOI**：10.1109/tpds.2020.2989149
**Zotero key**：8T74QJF5
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向粗粒度可重构架构（CGRA）最内层循环软件流水，模调度（MS）旨在以最小启动间隔（II）将数据流图（DFG）映射至时间扩展资源图（TEC）[pdf:p1–p2 Sec. 1]。现有方法在大规模不规则循环与受限资源下面临三类瓶颈：未协同利用四类片上缓冲（PE 输出寄存器、本地寄存器缓冲 LRB、全局寄存器缓冲 GRB、片上存储缓冲 OMB）；分解式方法在时间映射阶段未感知互连与计算约束，导致空间映射无效搜索；现有分解式空间映射归约为最大团求解（启发式复杂度 $O((|V_m|\cdot N_{pe})^8)$），高约束 DFG 上编译极慢甚至超时 [pdf:p2 Sec. 1]、[pdf:p4–p5 Sec. 3]、[pdf:p16 Sec. 6.4]。

### 方法机制
本文沿用分解策略但反转时空权重：将缓冲分配、互连约束求解与计算约束求解前移至时间映射，使空间映射成为轻量贪心回溯重排搜索 [pdf:p2 Sec. 1]、[pdf:p3 Fig. 2]、[pdf:p6 Sec. 4]。

1. **时间映射（6 步迭代闭环）**[pdf:p6–p11 Sec. 4, Fig. 7]：
   - **时间分配、图平衡与路由路径共享（RPS）**[pdf:p7 Sec. 4.1]：采用生命周期敏感调度 [68] 缩寿命；对 $t(v_i)-t(v_j)>1$ 插入 $t(v_i)-t(v_j)-1$ 个路由节点；合并同生产者同周期路由节点并记共享度 $sl$。
   - **缓冲分配（Alg. 1–4）**[pdf:p7–p10 Sec. 4.2]：按约束将路由路径（或子路径）分配至 LRB/GRB/OMB/PE，最大化消除路由节点数 $|V_m-V_b|$。先筛整条 LRB 路径；再按 $sl$ 降序逐节点扩展 GRB（Alg. 2），在其重叠补路径（OCRP）满足 LRB 约束时停扩；余下路径穷举单路径异构组合（Alg. 3，含 LRB+OMB、OMB+LRB 及跨 PE 扁平补路径 FCRP 的 LRB+LRB）择优；对共享节点的 LRB 路径建连通分量合并分解（Alg. 4），输出 $D_b$ 与同 PE 表（SPT）；若 $\lceil|V_b|/N_{pe}\rceil>II$ 则 $II+1$ 重试 [pdf:p8–p10]。
   - **互连约束求解（ICS，Alg. 5）**[pdf:p10–p11 Sec. 4.3]：检验单节点及同周期 $n$ 节点组合（Mesh/Torus 下 $n\le 5$）的公共前驱/后继约束（Eq. (5)–(6)）；违约束时对原节点重计算或插路由（多输入优先插路由），对路由节点分裂；关键路径增节点则重跑时间映射。
   - **计算约束求解（CCS）**[pdf:p11 Sec. 4.4]：校验 $\forall j\in[0,II), |M_j(V_m)|\le N_{pe}$；超限时移动高松弛节点，否则在关键路径插路由并重启。
2. **空间映射（Alg. 6）**[pdf:p11–p13 Sec. 5]：按 BFS 拓扑序（`V_order`）前向贪心映射至 $R_{II}$：按 Eq. (7) 选最高优先级候选 PE 槽并存候选于失败表（FT），依 SPT 绑定同 PE 节点；失败时回溯至前序节点 $v_{bk}$ 擦除其后 FT/映射对并换候选；回溯耗尽则换源节点 BFS 重排（至多 $|V_{order}|$ 次）；仍失败则 $II+1$ 重启 [pdf:p12–p13]。

### 精确边界条件
- **已验证范围**：LLVM/Clang 后端实现本文算法及移植 REGIMap、RAMP（`github.com/cmlasu/ccf`），在 4×4 PE、2D Torus CGRA 模拟器上评测 28 个循环核（17–154 操作，源自 EEMBC/MediaBench/MiBench/MachSuite/PolyBench 及 DSP/Graph/DP/CV），测试 LRB $\in\{2,4,8\}$、GRB $\in\{0,4,8,16\}$，超时上限 1 周；可部署至 HReA [70] [pdf:p13–p16 Sec. 6]。
- **显式前置条件**：面向最内层循环静态模调度；PE 执行定点算术逻辑；LRB 要求生产者与全部消费者同 PE 且异模时刻；OMB 插 store/load 且仅在 $LT(O_i)>4$ 启用，GRB/LRB 需 $LT>2$；ICS 阈值 $\le 5$ 针对 Mesh/Torus [pdf:p3 Sec. 2]、[pdf:p8 Sec. 4.2.1]、[pdf:p10 Sec. 4.3]。
- **本文未涵盖或未报告**：未评测 4×4 外规模或非 Torus 互连；实测基线仅 REGIMap/RAMP（未同平台实测 DRESC/AA-ILP/GraphMinor/Bimodal）；未报告 HReA 实机功耗/面积/频率与端到端加速比；未建模 OMB 容量上限与多体访存冲突 [pdf:p6 Sec. 3.3]、[pdf:p8 Sec. 4.2.1]、[pdf:p13 Sec. 6.1]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **GRB 约束（Eq. (1)–(2)）**[pdf:p8 Sec. 4.2.1]：$N_{req}^i = \lfloor LT(G_i)/II \rfloor + 1$，$\sum_{i=0}^{|GRPs|-1} N_{req}^i \le N_g$，且 $LT(G_i)>2$；其中 $LT(P_i)=J_i+1$ 为路径生命周期，$N_g$ 为 GRB 容量。
- **LRB 约束（Eq. (3)–(4)）**[pdf:p8 Sec. 4.2.1]：$\forall j\in[0,II), |M_j(V_q)| \le \max_{0\le i<N_{pe}} |Succ(PE_i^j)|$，$\lfloor LT(L_i)/II \rfloor + 1 \le N_l$；另须 $|S_l^i|\le II$、$|M_j(S_l^i)|\le 1$ 及 $LT(L_i)>2$（$V_q$ 为与同 PE 集 $S_l^i$ 相连的外部节点集，$N_l$ 为 LRB 容量）。
- **ICS 多节点互连约束（Eq. (5)–(6)）**[pdf:p10–p11 Sec. 4.3]：对任意时刻 $i$、模时刻 $m=i\bmod II$ 及 $n$ 节点组合 $S(i)\in C(T(i),n)$，须满足 $|I_{pred}(S(i))|\le \max_{S_R(m)}|I_{pred}(S_R(m))|$ 且 $|I_{succ}(S(i))|\le \max_{S_R(m)}|I_{succ}(S_R(m))|$；当 $II\le 2$ 时额外满足 $|I_{pred}(S(i))\cup I_{succ}(S(i))|\le \max_{S_R(m)}|I_{pred}(S_R(m))|$（$I_{pred}/I_{succ}$ 为前驱/后继交集）[pdf:p7 Table 2]、[pdf:p11 Eq. (5)–(6)]。
- **空间映射候选 PE 优先级（Eq. (7)）**[pdf:p12 Sec. 5.2]：若 $N_r < N_d$ 则优先级为 $0$，若 $N_r \ge N_d$ 则为 $N_d/N_r$（$N_r$ 为候选槽在 $R_{II}$ 可达的未放置 PE 槽数，$N_d$ 为待映射节点未放置前驱与后继数）。

### 实验配置摘要
- **平台与基线**：Intel Core i5 3.60 GHz；LLVM/Clang 后端实现本文算法及移植 REGIMap [52]、RAMP [55] [pdf:p13 Sec. 6.1]。
- **CGRA 参数**：4×4 PE（$N_{pe}=16$），2D Torus 互连（四邻域+自身）；LRB $\in\{2,4,8\}$、GRB $\in\{0,4,8,16\}$；单核编译上限 1 周 [pdf:p13–p15]。
- **28 核测试集（Table 3 嵌入式图片表核录）**[pdf:p14 Table 3]：操作数 OPs 17–154（最大 `strassen` 154、`mvt` 146、`harris` 116、`fft` 92），路由路径 RPs 0–14（最大 `karatsuba2` 14、`md5` 11、`fft` 8），高度数节点（Degree$\ge 4$）0–10（最大 `harris` 10、`karatsuba2` 10、`dfs1` 7）。

### 核心量化表（补录自 Table 4 嵌入式图片表）[pdf:p15 Table 4]

| 指标 | 对比对象 | LRB=2, GRB=0 | LRB=2, GRB=4 | LRB=4, GRB=4 | LRB=8, GRB=4 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 平均性能 (MII/II) | REGIMap vs Our | 0.84 vs 0.95 | 0.84 vs 0.96 | 0.89 vs 0.97 | 0.89 vs 0.98 |
| 平均性能 (MII/II) | RAMP vs Our | 0.93 vs 0.95 | 0.93 vs 0.99 | 0.94 vs 0.98 | 0.94 vs 0.98 |
| 编译成功率（1 周内） | REGIMap / RAMP / Our | 89.3% / 85.7% / 100% | 89.3% / 85.7% / 100% | 89.3% / 92.9% / 100% | 89.3% / 92.9% / 100% |
| 平均编译时间 (s) | REGIMap vs Our | 3062 vs 11.29 | 3061 vs 6.10 | 230 vs 9.02 | 220 vs 9.04 |
| 平均编译时间 (s) | RAMP vs Our | 5540 vs 14.15 | 5536 vs 5.85 | 9563 vs 8.69 | 8165 vs 8.71 |

- **汇总与消融**：本文在 28 核上成功率 100%（REGIMap 固定失败 3 核 `fft`/`harris`/`unstructured`；RAMP 在 LRB=2 失败 4 核，LRB=4/8 仍失败 `harris`/`md5`），成功核上性能提升 5.4%–14.2%、平均编译加速 ×24–×1099 [pdf:p1–p2 Sec. 1]、[pdf:p14–p16 Sec. 6.2–6.5]。GRB 扫描（LRB=2, GRB=0/4/8/16）示无 GRB 时性能仍达 94%，耗时随 GRB 减小上升 [pdf:p15 Fig. 13]。时空退化分解示仅 `karatsuba2` 在空间映射后性能再降 [pdf:p15 Fig. 12]。
- **原稿口径微差注记**：Sec. 6.5 [pdf:p16–p17] 写 LRB=2 时 REGIMap（3061 s）与 RAMP（5536 s）对比本文均耗时 14 s、加速比 ×219 与 ×595；而 Table 4 [pdf:p15] 中 3061/5536 对应 `LRB=2, GRB=4`（本文 6.10/5.85 s），`LRB=2, GRB=0` 为 3062 vs 11.29 s、5540 vs 14.15 s。另 Alg. 6 第 36 行印刷左值为 `FT ← Erase_MP_Behind_Node(v_bk, MP)` [pdf:p12]，正文语义为擦除 `MP`；Table 3 与 Fig. 11/14 存在个别核名后缀差异（如 `autocr1`/`auctor1`、`dijstra`/`dijstra3`），正文 p16 称 RAMP 失败含 `unstructured2` 而 Fig. 11a 红框标 `unstructured`。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 内容摘要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 标题/摘要/Sec. 1 | 元信息、背景、模调度与 II 定义、核心结论 | 核对元信息与总指标 |
| [pdf:p2] | Sec. 1–2 | 集成/分解式 5 大痛点与本文 4 项贡献 | 回查动机与贡献原文 |
| [pdf:p3] | Sec. 2 / Fig. 1–3 | CGRA/PE 结构、分解流程对比、四级缓冲层级 | 核对硬件与缓冲互连 |
| [pdf:p4] | Sec. 2–3.1 / Fig. 4, Table 1 | 单路径 10 种组合路由、14 种映射器对比表 | 查同类分类与组合缓冲 |
| [pdf:p5] | Sec. 3.1–3.2 | 集成式与分解式评述、$O(N^8)$ 复杂度引述 | 回查基线机制与局限 |
| [pdf:p6] | Sec. 3.3–4 / Fig. 5–7 | DFG 变换例、2×2 无 GRB 例、时间映射框图 | 看时间映射闭环案例 |
| [pdf:p7] | Sec. 4.1–4.2.1 / Table 2, Def. 4.1 | 全文符号表、时间分配/图平衡/RPS、路径定义 | 核对记号与修改规则 |
| [pdf:p8] | Sec. 4.2.1–4.2.2 / Eq. (1)–(4), Alg. 1 | GRB/LRB/OMB 约束、子路径定义、缓冲分配主算法 | 复现缓冲约束与目标 |
| [pdf:p9] | Sec. 4.2.2–4.2.4 / Alg. 2, Def. 4.3–4.4, Fig. 8 | GRB 细粒度分配、OCRP/FCRP、LRB 合并分解图 | 核对 GRB 与补路径 |
| [pdf:p10] | Sec. 4.2.4–4.3 / Alg. 3–5 | 组合缓冲穷举、LRB 合并分解、ICS 伪代码 | 核对三段核心伪代码 |
| [pdf:p11] | Sec. 4.3–5.1 / Eq. (5)–(6), Fig. 9–10 | 多节点 ICS 公式、重计算/插路由、FT/SPT 示例 | 理解 ICS 与回溯状态 |
| [pdf:p12] | Sec. 5.1–5.2 / Eq. (7), Alg. 6 | PE 优先级公式、时空映射与回溯重排主伪代码 | 核对空间映射与 L36 |
| [pdf:p13] | Sec. 5.3–6.2 | 空间映射走查、LLVM 框架、4×4 Torus、28 核 | 核对实验平台与参数 |
| [pdf:p14] | Sec. 6.2.1 / Table 3, Fig. 11 | 图片表 Table 3（28 核特征）、逐核 MII/II 图 | 查单核规模与失败核 |
| [pdf:p15] | Sec. 6.2.1–6.3 / Table 4, Fig. 12–13 | 图片表 Table 4（主结果总表）、退化与 GRB 图 | 直看主表与消融趋势 |
| [pdf:p16] | Sec. 6.4–6.5 / Fig. 14 | 逐核编译时间对数柱图、编译鲁棒性与失败根因 | 查耗时量级与失败因 |
| [pdf:p17] | Sec. 6.5–7 / Ack / Ref [1]–[28] | 编译时间总结、结论、致谢与前段参考文献 | 核对正文与表 4 微差 |
| [pdf:p18] | Ref [29]–[72] | 中段参考文献（ADRES/EPIMap/REGIMap/RAMP 等） | 追溯相关编译器文献 |
| [pdf:p19] | Ref [73]–[75] / 作者简介 | 末段参考文献与 7 位作者简介（SJTU/Nvidia） | 核对页码与作者背景 |
