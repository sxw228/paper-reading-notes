# DISC: Exploiting Data Parallelism of Non-Stencil Computations on CGRAs via Dynamic Iteration Scheduling

**作者**：Yue Liang, Di Mou, Dajiang Liu
**出处**：ICCAD ’24 (ACM, October 27–31, 2024, New Jersey, USA)
**年份**：2024
**DOI**：10.1145/3676536.3676734
**Zotero key**：JHNTKSKD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
CGRA 用模调度与多存储体 SPM 实现并行访存，但静态划分仅适于偏移固定的模板计算 [pdf:p1 Sec. 1, Fig. 1]。线性代数与信号处理中的非模板计算含变距访存（如 `A[i][j]` 与 `A[j][i]`）及动态循环边界，易引发存储体冲突 [pdf:p1 Fig. 1]、[pdf:p5 Sec. 3.2]。既有范式均有局限：**SISO**（静态迭代+静态算子，如 ADRES、DARIC、HyCUBE）面积最简（1×），但须保守将 II 增至引用数、每拍单次访存；**SIDO**（静态迭代+动态算子，如 TIA、UE-CGRA）在各 PE 置局部调度器，缺全局视图难消冲突，且开销高（概估 2× 面积，实测 1.56× 面积、2.17× 功耗）[pdf:p1–p3 Sec. 1–2.2, Fig. 2–3]、[pdf:p7 Table 3]。

### 方法机制
论文提出 **DISC**，首次在 CGRA 引入**动态迭代+静态算子（DISO）**范式：集中式动态迭代调度提供全局访存视图，PE 保持静态算子调度控开销 [pdf:p2–p3 Sec. 1, 2.1, Fig. 2]。
- **三引擎与四级流水** [pdf:p4 Fig. 5, Table 1]：**IGE** 含 IVG 与 $N$ 个累加器型 AG，解耦地址与计算；**ISE** 含顺序入/乱序出 IB、ROB（写地址 S/就绪位 R/数据 D）及调度器（RARDM、RAWDM、ISU）；**RCE** 为常规静态 CGRA（多存储体 SPM、mesh-plus PE、配置缓冲、交叉开关、LR/SR）。四级流水：① Fetch（IB/ROB 非满取指并顺序登记 ROB，变长）→ ② Issue（择无冲突无冒险迭代，否则插 bubble，变长）→ ③ Execution（RCE 固定延迟算并乱序写 ROB，固定）→ ④ Write Back（按原序就绪写回 SPM，消 WAW/WAR，冲突延后，变长）[pdf:p4–p6 Sec. 3.1–3.3]。
- **复用与阶梯检测**：**RARDM** 保持 LR 一拍（RAR）、**RAWDM** 由 ROB 乱序前递（RAW）以减冗余访存、提有限 IB 下的无冲突率 [pdf:p4–p5 Sec. 3.2, Fig. 5–7]。编译经 Clang/LLVM IR 拆分地址模式（至 IGE）与 DFG（LR 代读源，RAMP [3] 映射），串行调度单迭代读操作，使流水尾声读地址呈规则阶梯/直线模式存入 **ISU** 共享模式寄存器，逐拍移位比对并仲裁 [pdf:p4 Sec. 2.3]、[pdf:p5–p6 Sec. 3.3–3.4, Fig. 8–9]。

### 精确边界条件
- **已验证范围**：4×4 PEA、8 LSU、8-bank 共 4 KB SPM、$N=8$、IB/ROB 深度 $M=8$（探索 2–32）；SystemC 周期精确仿真（7 非模板核）+ Chisel RTL（45 nm FreePDK、Synopsys DC/PrimeTime）[pdf:p6–p8 Sec. 4.1–4.6]。
- **显式前置条件**：同构循环迭代、单 PEA 静态通路、累加器型 AG 地址、编译期串行化单迭代读操作；引用数 $>N$ 须抬高 MII；模板计算预划分后 ISE 不报冲突并保原序 [pdf:p4 Sec. 3.1]、[pdf:p6 Sec. 3.3–3.4]、[pdf:p8 Sec. 5]。
- **未涵盖或未报告**：未实现/评估 DIDO [pdf:p3 Sec. 2.1]；未报模板核、分支/稀疏间接访存或引用数 $>N$ 实测；无 P&R 版图或流片；未报 7 核矩阵规模、位宽、绝对周期与分核数值表，Table 3 未单列 `DISC w/o reuse` 面积功耗 [pdf:p6–p8 Sec. 4.1–4.6, Table 2–3]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与硬件判定链
- **MII 约束** [pdf:p6 Sec. 3.4]：$\#\text{Memory references} \le N$ 同常规编译；超限时须设为：
  $$\text{MII} = \#\text{Memory references} - N + 1$$
- **门级判定链** [pdf:p4–p6 Fig. 6–8]：RARDM 比对 $L_k^i=L_m^*$ 出低有效 `RAR_Reuse_N`；RAWDM 比对 $L_k^i$ 与 ROB 较早 $(S,R)$ 出低有效 `RAW_Hazard_N`（$R=0$）与 `RAW_Reuse_N`（$R=1$）；ISU 经 AND 屏蔽复用冲突、NOR 出 `Issue_Candidate`，仲裁器结合 `RAW_Hazard_N` 选迭代或 bubble。
- **指标口径** [pdf:p7–p8 Sec. 4.4, 4.6]：性能为延迟倒数，能效为加速比除以功耗，均相对 SISO-CGRA 归一化。

### 实验配置与基准核
基线为 `SISO-CGRA`（ADRES [16]）、`SIDO-CGRA`（TIA [21]）及消融 `DISC w/o reuse` [pdf:p6–p7 Sec. 4.1, 4.4]。IB 深度 $M=8$ 时除 QR 外趋于收敛（QR 增至 32 仅增 17.9%），故取 $M=8$ [pdf:p7 Sec. 4.2, Fig. 10]。7 个非模板核（表达式见 [pdf:p7 Table 2]）：`Cholesky`/`Solver`（信道估计均衡）、`QR`（信号检测）、`GE`/`LU`/`Strsm`（代数）、`Unique`（[30]）[pdf:p7 Sec. 4.1]。

### 核心量化表

| 架构 | 频率(MHz) | 面积($\text{mm}^2$) | 功耗(mW) | 平均性能(vs SISO/SIDO) | SPM带宽 | 平均能效(vs SISO/SIDO) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| SISO-CGRA [16] | 153.85 | 0.97 | 59.41 | 1.00× / — | 12.5% | 1.00× / — |
| SIDO-CGRA [21] | 153.85 | 1.51 | 128.74 | 未单列 / 1.00× | 31.5% | 未单列 / 1.00× |
| DISC w/o reuse | 未单列 | 未单列 | 未单列 | 2.54× / 1.01× | 31.8% | 未单列 / 1.97× |
| **DISC** | **153.85** | **1.05**(+8.25%) | **65.95**(+11.01%) | **3.57× / 1.41×**(vs无复用1.39×) | **44.6%** | **3.19× / 2.75×** |
| Ideal | — | — | — | — | 46.4% | — |

数据来源：[pdf:p7–p8 Table 3, Sec. 4.3–4.6, Fig. 11–14]（括号内增幅相对 SISO）。
- **频率与面积**：三者频率同受 PE 除法器限制；DISC 相对 SISO 面积增量主因 IB(1.43%)、ROB(1.21%)、IGE(0.80%)、RARDM&RAWDM(2.41%)、ISU(2.26%)，AG 移至 IGE 使 MemCtrl 更省 [pdf:p7 Sec. 4.3, Fig. 11]。
- **动机示例（Cholesky 5 迭代，2-bank/3-LSU）**：SISO(II=3) 15 拍、SIDO 10 拍、DISO 9 拍（仅 CS 1、4 冲突）[pdf:p3 Fig. 4]。
- **原稿口径与笔误**：(1) 面积五项和 8.11% vs 总增幅 8.25% [pdf:p7 Sec. 4.3]；(2) DISC 较无复用报 `1.39×`（`3.57/2.54=1.406`）、较 SISO 能效报 `3.19×`（`3.57/1.1101=3.22`），属均值口径差 [pdf:p7–p8 Sec. 4.4, 4.6]；(3) 笔误：Fig. 5 `Write Bank`（应 `Write Back`）[pdf:p4]、Sec. 3.2(2) 一处 `RAWDM` 印 `RARDM` [pdf:p5]、Fig. 9 `Address Pattens` [pdf:p6]、Fig. 10/12–14 `Slover`（实 `Solver`）[pdf:p7–p8]、Sec. 4.4 一处 `DICS` [pdf:p8]、Fig. 14 纵轴标 `Speedup / mW` 实为相对 SISO 归一化倍数 [pdf:p8]。

## 3. 视觉与证据地图（逐页回查索引）

| 源PDF页 | 关键资产 | 展示核心内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题录、**Fig. 1** | 原题、作者、ICCAD ’24/DOI、摘要、引言；stencil/non-stencil 访存网格 | 核题录及非模板访存差异 |
| [pdf:p2] | **Fig. 2–3** | 贡献与 Sec. 2.1；2×2 调度象限；4×4 CGRA 与静/动态 PE 结构 | 查调度分类与两类 PE 差异 |
| [pdf:p3] | **Fig. 4** | DISO/DIDO、Sec. 2.2–2.3；Cholesky 映射与 SISO(15)/SIDO(10)/DISO(9) 排程 | 看乱序避冲突与插 bubble |
| [pdf:p4] | **Fig. 5–6**、**Table 1** | Sec. 3.1 架构与流水表；DISC 顶层图；RAR 示例与 RARDM 电路 | 核通路与 RARDM（Fig. 6 乱码） |
| [pdf:p5] | **Fig. 7** | Sec. 3.2 复用与冒险；QR 依赖、ROB(S/R/D) 与 RAWDM 电路 | 核 ROB 字段、RAW 前递/RAWDM |
| [pdf:p6] | **Fig. 8–9** | Sec. 3.3–3.4、4.1；读串行化/阶梯模式与 ISU 电路；Clang/LLVM 编译流 | 核 ISU 模式寄存器（Fig. 8 乱码） |
| [pdf:p7] | **Table 2–3**、**Fig. 10–12** | 7 核定义与 45 nm 综合表；IB 敏感性、面积功耗与性能柱图 | 查单核 IB 敏感性与分核加速比 |
| [pdf:p8] | **Fig. 13–14** | Sec. 4.5–4.6、5–6；7 核 SPM 带宽利用率（含 Ideal）与能效柱图 | 查分核带宽上限贴近度与能效 |
| [pdf:p9] | References [1]–[30] | 30 篇参考文献 | 追查 ADRES/TIA/RAMP 等引文 |
