# Stardust: Compiling Sparse Tensor Algebra to a Reconfigurable Dataflow Architecture

**作者**：Olivia Hsu, Alexander Rucker, Tian Zhao, Varun Desai, Kunle Olukotun, Fredrik Kjolstad
**出处**：Proceedings of the 23rd ACM/IEEE International Symposium on Code Generation and Optimization (CGO '25), pp. 628–643
**年份**：2025
**DOI**：10.1145/3696443.3708918
**Zotero key**：35GUSIX4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
稀疏可重构数据流架构（Sparse RDA，如 Capstan）以空间并行与流水化单元加速稀疏张量代数，但现有接口（硬件配置或 Spatial）紧耦合推送式（push）存储，仅专家可用 [pdf:p1 Sec. 1] [pdf:p2 Sec. 1]。SAM 的 Custard 止步于抽象流式 IR，Spatial 仍需手写多级存储分配、批量搬运与位向量扫描 [pdf:p2 Sec. 1] [pdf:p3–p4 Sec. 3]。本文在 TACO 内新增 **Stardust** 编译路径，实现从张量索引记法、格式语言与调度语言经 Spatial 与 SARA 到 Capstan 的端到端编译 [pdf:p4 Sec. 4] [pdf:p5 Fig. 5]。

### 方法机制
Stardust 解耦数据放置与计算映射（用户指定粗粒度抽象，编译器推导细粒度绑定与降级）[pdf:p2 Sec. 1] [pdf:p4–p5 Sec. 4]：
1. **抽象存储与格式扩展**：将 Spatial 多级存储抽象为 `offChip` 与 `onChip` [pdf:p5 Sec. 5.1]；用户标注张量区域并用 `precompute` 在 CIN 插入临时张量 `where` 节点，显式控制主/加速器搬运粒度 [pdf:p5–p6 Sec. 5.2] [pdf:p6 Fig. 7]。
2. **两步物理存储映射**：按维度拆分为 values、coordinates、positions 子数组 [pdf:p6 Sec. 6.1]。**存储固定分析**遍历 CIN，按从严到宽规则将子数组绑定至 Dense 与 Sparse DRAM、Dense 与 Sparse SRAM（动态重排防 bank 冲突）、Bit Vectors（双压缩维协同迭代）、FIFO（顺序且严配生命周期）或 Register [pdf:p6–p7 Sec. 6.2]。**存储生命周期分析**按作用域规则（值在最内层索引、坐标在对应层、位置在上一层）插入分配、`load` 与 `store` 及 FIFO 值提升 [pdf:p7–p8 Sec. 6.3] [pdf:p14 Algorithm 1]。
3. **抽象计算与调度扩展**：将加速器原语建模为后端函数，新增 `map`（映射至后端模式）、`accelerate`（组合多步 `precompute` 与 `map`）与 `environment`（全局并行因子等参数）[pdf:p8–p9 Sec. 7] [pdf:p9 Table 2]。
4. **协同迭代重写与降级**：对剩余 `∀` 节点构造迭代器收缩集 $I=\mathcal{T}_1\circ\dots\circ\mathcal{T}_n$（$\circ\in\{\cup,\cap\}$），经格式集合代数重写为单稠密、单压缩或双压缩位向量协同迭代，生成 `Foreach`、`Reduce`、`MemReduce` 及位向量 `Scan`（AND 或 OR）；每层位向量生成两套扫描器（先计非零建位置数组，再配合 Sparse SRAM 原子写值数组）[pdf:p9–p10 Sec. 8] [pdf:p10 Table 3]。

### 精确边界条件
- **已验证范围**：Capstan 周期精确仿真器（Ideal Net & Mem、Ramulator 4 通道 DDR4-2133、1800 GB/s HBM-2E）上评测 10 个内核（5 个 2D、5 个 3D），含 SuiteSparse、Facebook 3D 与合成数据 [pdf:p10–p12 Sec. 9] [pdf:p13 Table 8]。
- **显式前置条件**：存储固定不检查数组尺寸，按单单元最大容量分配，依赖用户分块 [pdf:p7 Sec. 6.2]；极高稀疏度（>99%，密度低于约 5%）下位向量遍历存在稠密空间常数因子开销 [pdf:p11 Sec. 9.1] [pdf:p13 Appendix A]；使用 Shuffle Network 时外层并行上限为 16 [pdf:p11 Sec. 9.2] [pdf:p12 Sec. 9.3]。
- **未涵盖或未报告**：无自动调度器，需手写调度与环境参数 [pdf:p12 Sec. 9.3]；除 SpMV 外无其余 9 内核手写 Capstan 基线 [pdf:p12 Sec. 9.4]；未报告实片/FPGA 实测、面积/功耗/编译耗时与绝对时间 [pdf:p11–p12 Sec. 9]；未自动复制 SpMV 输入向量规避 Shuffle 争用 [pdf:p12 Sec. 9.3]；Algorithm 1 省略结果张量分配与写回 [pdf:p14 Appendix B]。

## 2. 关键公式、实验配置与核心量化表

### 关键形式化定义与重写规则
- **CIN 语法** [pdf:p3 Fig. 1]：`a::=T_i*`，`e::=a|c|e+e|e*e`，`A::=a=e|a+=e`，`S::=∀i* S | A | S;S | S where S | S s.t. r*`。
- **调度变换** [pdf:p6 Table 1] [pdf:p8–p9 Sec. 7] [pdf:p9 Table 2]：`precompute(e,i*,iw*,T)` 将 `∀i* A` 改写为 `∀i* A[T(i*)/e] where ∀iw* T(iw*)=e[iw*/i*]`；`map(S,backend,f,c)` 改写为 `f(tensors(S),V,c) s.t. map(backend,f)`；`accelerate` 组合输出/全输入片上 `precompute` 与 `map`；`environment(var,c)` 附加 `s.t. var=c`。
- **迭代重写**（U 稠密、C_n 压缩、B_n 位向量）[pdf:p10 Table 3]：`lowerIter[U]⇒Foreach/Reduce`；`lowerIter[C1]⇒Foreach`（结果先转 B1）；`U∪_→U`、`C1∩U→C1`；`C1◦C2⇒` 转 B1,B2 并降级为位置扫描器加 `Scan(...or/and...)`。

### 实验配置与基线
- **Capstan 与仿真**：200 PCU（6 级流水、16 向量道）、200 PMU（16 bank、1R1W）、80 MC、16 Shuffle [pdf:p11 Sec. 9.2]。周期精确仿真含 Ideal Net & Mem、Ramulator 4 通道 DDR4-2133 与 1800 GB/s HBM-2E [pdf:p11 Sec. 9.1]。
- **基线**：CPU 为 4 路 128 线程 Xeon E7-8890 v3（2494 MHz，1024 GiB，GCC 7.4.0 OpenMP）；GPU 为 AWS p3.2xlarge V100 SXM-2（84 SM，1328 MHz，16,160 MiB，NVCC 10.0.0，不计主/卡传输，冷缓存单次迭代；因 TACO GPU 后端不支持稀疏输出，结果为全稠密含主机零初始化开销）[pdf:p10–p11 Sec. 9.1] [pdf:p12 Sec. 9.4]；手写基线为原论文 Spatial SpMV（Capstan/Plasticine HBM-2E）[pdf:p12 Sec. 9.3]。
- **格式与数据**：2D 用 CSR（MatTMul 用 CSC），3D 中 InnerProd 与 Plus2 用类 CSR、其余 CSF [pdf:p11 Sec. 9.1]。含 SuiteSparse 3 矩阵（`bcsstk30` $28924^2$、`ckt11752_dc_1` $49702^2$、`Trefethen_20000` $20000^2$）、Facebook 3D（$1591\times63891\times63890$，密度 $1.14\times10^{-7}$）及 Plus3（$800^2$）与 InnerProd、Plus2（$200^3$）的 1%、10%、50% 随机数据 [pdf:p13 Table 8]。

### 核心量化表
表注：资源取 Table 6（`*` 标瓶颈，总量 200 PCU、200 PMU、80 MC、16 Shuf）；运行时间取 Table 7（相对编译版 Capstan HBM-2E=1.00，全数据集几何平均，越大越慢）[pdf:p10 Table 4] [pdf:p11 Table 6] [pdf:p12 Table 7]。

| 内核 | 表达式（粗体稀疏） | LOC入-出 | Par; PCU, PMU, MC, Shuf | Ideal | DDR4 | V100 | CPU |
|---|---|---:|---|---:|---:|---:|---:|
| SpMV | y_i=Σ_j **A**_ij x_j | 10-44 | 16; 44, 41, 35, **16*** | 0.77 | 12.13 | 3.15 | 27.90 |
| Plus3 | A_ij=**B**_ij+**C**_ij+**D**_ij | 8-91 | 8; 55, 100, **58***, 8 | 0.24 | 10.07 | 41.89 | 236.40 |
| SDDMM | **A**_ij=Σ_k **B**_ij C_ik D_jk | 17-62 | 12; **163***, 90, **61***, 0 | 0.78 | 8.33 | 18,259.50 | 220.28 |
| MatTMul | y_i=Σ_j α**A**^T_ji x_j+βz_i | 13-50 | 16; 47, 66, 36, **16*** | 0.75 | 12.31 | 3.59 | 376.52 |
| Residual | y_i=b_i-Σ_j **A**_ij x_j | 9-48 | 16; 43, 65, 36, **16*** | 0.75 | 12.06 | 3.54 | 384.08 |
| TTV | **A**_ij=Σ_k **B**_ijk c_k | 13-73 | 16; 93, 91, **67***, **16*** | 0.49 | 4.92 | 232.85 | 335.99 |
| TTM | **A**_ijk=Σ_l **B**_ijl C_kl | 11-83 | 12; **161***, 89, **70***, 0 | 0.57 | 9.80 | 284.47 | 8.47 |
| MTTKRP | A_ij=Σ_kl **B**_ikl C_jk D_jl | 15-86 | 8; **140***, 70, **58***, 0 | 0.44 | 7.76 | 6.77 | 398.72 |
| InnerProd | α=Σ_ijk **B**_ijk **C**_ijk | 11-115 | 8; 53, **155***, **80***, 0 | 0.35 | 3.28 | 2.76 | 178.34 |
| Plus2 | **A**_ijk=**B**_ijk+**C**_ijk | 6-163 | 1; 10, 23, 14, 2 | 0.42 | 1.72 | 381.38 | 59.22 |
| **gmean** | 10 内核几何平均 | — | — | **0.52** | **7.09** | **41.31** | **138.07** |

- **手写对照与原稿微差**：手写 Capstan HBM-2E SpMV 为 **0.65**（编译版为其 0.65×），手写 Plasticine 为 **8.72** [pdf:p2 Sec. 1] [pdf:p12 Table 7]；手写 SpMV 52 行 Spatial，Stardust 输入 10 行，正文标减少 76% [pdf:p12 Sec. 9.3]。原稿微差：Table 4 SDDMM 写 D_jk 而 Sec. 3 与 Fig. 6 写 D_kj [pdf:p3 Sec. 3] [pdf:p10 Table 4]；Table 5 SDDMM 调度指 Fig. 4（用户输入见 Fig. 6），Plus3 写 `C(i,j)*D(i,j)` [pdf:p11 Table 5]；Fig. 8c CSR 标反 `{d1: compressed, d2: uncompressed}` [pdf:p7 Fig. 8c]；Sec. 6.3 引 Fig. 4 行号 23、32、38 与图中 21、30、36 偏移 [pdf:p4 Fig. 4] [pdf:p8 Sec. 6.3]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节/资产 | 内容与回查场景 |
|---:|---|---|
| [pdf:p1] | Title, Abstract, Sec. 1 | CGO '25 题录、摘要主结果（+9 内核，138× CPU、41× GPU）；核对身份 |
| [pdf:p2] | Sec. 1–2.1 | Custard 与 Spatial 缺口、push 内存挑战、四大贡献与 TACO；查定位 |
| [pdf:p3] | Fig. 1–2, Sec. 2.2–3 | CIN 语法（Fig. 1）、Capstan 架构（Fig. 2）与 SDDMM 动机；查拓扑 |
| [pdf:p4] | Fig. 3–4, Sec. 3–4 | SDDMM C 代码（Fig. 3）与 37 行 Spatial（Fig. 4）；比对内存管理 |
| [pdf:p5] | Fig. 5–6, Sec. 4–5.2 | Stardust 总图（Fig. 5）、SDDMM 输入（Fig. 6）与抽象存储；查 API |
| [pdf:p6] | Table 1, Fig. 7, Sec. 5.2–6.1 | `precompute` 定义（Table 1）、两种 SDDMM 搬运 CIN（Fig. 7） |
| [pdf:p7] | Fig. 8, Sec. 6.2–6.3 | CSR 四联图（Fig. 8）、7 类存储固定与三条作用域规则；查绑定 |
| [pdf:p8] | Sec. 6.3, Sec. 7 | FIFO 值提升、分配与 `load`/`store` 及 f_mul 映射推导 |
| [pdf:p9] | Table 2, Fig. 9, Sec. 7–8 | `accelerate` 公式、调度表（Table 2）与 Spatial 模式（Fig. 9） |
| [pdf:p10] | Table 3–4, Sec. 8–9.1 | 协同迭代重写（Table 3）、双扫描器与 10 内核 LOC 表（Table 4） |
| [pdf:p11] | Table 5–6, Fig. 10, Sec. 9.1–9.2 | 调度表（Table 5）、资源表（Table 6）、带宽图（Fig. 10）与配置 |
| [pdf:p12] | Table 7, Sec. 9.3–10 | 全平台运行时间表（Table 7）、SpMV 手写对比与 GPU 归因 |
| [pdf:p13] | Table 8, Sec. 10–12, App. A | 数据集表（Table 8）、相关工作（SPU、ExTensor、Mosaic）与合成数据 |
| [pdf:p14] | Algorithm 1, App. B, Ref [1] | 完整存储插入算法 `LowerWithMemInsert`（Algorithm 1） |
| [pdf:p15] | References [2]–[29] | 前半段文献（SAM、TACO、Spatial、Plasticine、Capstan 等） |
| [pdf:p16] | References [30]–[42] | 后半段文献（DISTAL、SparseTIR、SARA 等）与录用日期 |
