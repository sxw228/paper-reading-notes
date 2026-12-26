# High-Performance Computing Based EMT Simulation: Power Grid with IBRs

**作者**：Phani R V Marthi, Suman Debnath, Steven Hahn, Harry Hughes, Rahul Mishra, Jongchan Choi
**出处**：2025 IEEE Conference on Technologies for Sustainability (SusTech)
**年份**：2025
**DOI**：10.1109/sustech63138.2025.11025731
**Zotero key**：6GJIM4B2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子高渗透电网需采用含单台逆变器动态的高保真电磁暂态（EMT）模型，以复现 NERC 报告中输电故障期逆变器型电源（IBR）部分降出力等快动态，弥补相量域暂态稳定（TS）仿真的不足 [pdf:p1 Abstract, Sec. I]。针对高保真 IBR 电网 EMT 仿真慢、难扩展的问题，本文在多核 CPU 上将数值离散、线性求解与高性能计算（HPC）代码优化集成于 ORNL 的 RE-INTEGRATE 框架并开展扩展性验证 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **电网与 IBR 多速率高保真建模**：主网以 IEEE 39-bus 为基准，将 10 台机位之一替换为单座光伏 IBR 电站，其余同步机等效为带源阻抗电压源，变压器用经典模型，线路用 Bergeron 模型，PQ 负荷用等效 R/L 表示 [pdf:p2 Fig. 1(a)]、[pdf:p3 Sec. II-A]。IBR 电站含 5 点 PV 阵列、DC-DC Boost、三相两电平逆变器、LCL 滤波器、480 V/34.5 kV/230 kV 升压变、场内集电配电网及三层控制器（PPC、外环、内环），支持多速率步长（正文示例主电路 μs 级、逆变器控制 100 μs 级、功率控制 ms 级；Fig. 1(d) 标为 PPC ms–s、内外环 10s–100s μs）[pdf:p2 Fig. 1(b)–(d)]、[pdf:p3 Sec. II-B]。
2. **数值离散、缩阶与插值**：IBR 逆变器动态采用数值刚性混合离散化+一阶积分，系统动态采用 DAE 聚类聚合+一阶积分 [pdf:p3 Sec. III-A]；场内配电网用梯形法等二阶积分结合舒尔补对带边块对角矩阵缩阶求逆 [pdf:p2–p3 Sec. I, Sec. III-B]；逆变器嵌入事件驱动插值算法以在大步长下定位开关时刻 [pdf:p4 Sec. III-C]；主网经梯形法离散并按 KCL 拼装为 $Ax=b$，依输电线传播时延解耦 [pdf:p2 Sec. I]、[pdf:p4 Sec. III-D]。
3. **代码迁移与 11 项 HPC 优化**：先用自动化工具将遗留 PSCAD/FORTRAN 代码转入模块化 OOP C++（如 `pv_hardware`、`pv_dcdc_control`、`pv_dcac_control`）[pdf:p4 Sec. IV]，再按重要性实施 11 项优化：(1) 合并重复矩阵运算，`std::array` 引用/`std::span` 值传递代 C 数组，列主序连续存储以调 BLAS/LAPACK；(2) 常态不变的 $A$ 仅初始化做一次 LU 分解，预存对角元倒数以乘代除；(3) 预建连续数组再传 `std::span` 构造对象（如 `distribution_grid`、`agg_transformer`）减少拷贝；(4) OpenMP 实现跨电站/跨逆变器数据与任务并行；(5) 输电线及历史步移位寄存器尺寸前移至编译期；(6) IEEE 39-bus 划为 3 区并行求解；(7) 针对矩阵尺寸改进 LAPACK `DGETRS`（内存优化与矩阵-向量乘）；(8) 引入 CMake 切换 BLAS/LAPACK 并开 CUDA 选项；(9) 引用代指针、0-indexing 代 1-indexing；(10) 增配集成测试与公有成员单元测试；(11) 在内部 GitLab（`code.ornl.gov`）建仓管理 [pdf:p4–p6 Sec. IV]。

### 精确边界条件
- **已验证范围**：离线多核 CPU 三组算例——IEEE 39-bus+单座 125 MW IBR（0.1 s）、960 座 IBR（120,000 台逆变器，128 核，0.05 s）、3900-bus（57,900 状态，2 ms，墙钟 116.02 s），步长均为 1 μs [pdf:p5 Fig. 3–5]、[pdf:p6 Sec. V]。
- **显式前置条件**：单次 LU 分解假设常态下 $A$ 不变（仅故障/扰动时变化）[pdf:p4 Sec. IV]；非 IBR 同步机简化为带源阻抗电压源，PQ 负荷为定 R/L [pdf:p3 Sec. II-A]；线路解耦依赖 Bergeron 时延 $\tau$ [pdf:p2–p3]；算法与代码转换细节依托 [11], [17], [22] [pdf:p3–p4]。
- **本文未涵盖或未报告**：未报告 CPU 型号、内存、节点数、编译器及 BLAS/LAPACK 库实现；未报告算例 (a)/(b) 墙钟耗时与加速比，未报告算例 (c) 核数、子网互联及是否含 IBR；仅展示稳态波形或终端步数，未报告故障暂态与参考仿真器定量误差；CMake 提及 CUDA 选项但无 GPU 实测结果 [pdf:p5–p6 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **Bergeron 线路时域历史电流源**（端口 $k,m$，时延 $\tau$）[pdf:p3 Fig. 2, Eq. (1)–(2)]：
  $$i_m(t-\tau) = \frac{1+H}{2}\left\{-\frac{v_k(t-\tau)}{Z} - H i_{k,m}(t-\tau)\right\} + \frac{1-H}{2}\left\{-\frac{v_m(t-\tau)}{Z} - H i_{m,k}(t-\tau)\right\} \quad (1)$$
  $$i_k(t-\tau) = \frac{1+H}{2}\left\{-\frac{v_m(t-\tau)}{Z} - H i_{m,k}(t-\tau)\right\} + \frac{1-H}{2}\left\{-\frac{v_k(t-\tau)}{Z} - H i_{k,m}(t-\tau)\right\} \quad (2)$$
  其中诺顿接口阻抗 $Z = Z_0 + R/4$，$R$ 为线路总电阻，$H = (Z_0 - R/4)/(Z_0 + R/4)$（$Z_0$ 原文未单列定义）[pdf:p3 Sec. II-A]。
- **离散主网方程**：$Ax = b$，常态初始化一次 LU 分解，由改进 `DGETRS` 与对角元倒数预乘求解 [pdf:p4–p5]。刚性混合离散、DAE 聚类、舒尔补与插值解析式本文未给出，见 [11], [22] [pdf:p3–p4]。

### 实验配置
- **软硬件**：RE-INTEGRATE（C++ OOP、CMake、OpenMP、BLAS/LAPACK、定制 `DGETRS`）跑于多核 CPU；仅算例 (b) 给出 128 核，硬件细节原文未报告 [pdf:p1]、[pdf:p4–p6]。
- **系统规模**：单套 IEEE 39-bus 含 10 机位、12 变压器（9 升压+3 联络）、34 条 Bergeron 线路、19 个 R/L 负荷、579 状态、划为 3 并行区 [pdf:p3]、[pdf:p5–p6]；单座 IBR 额定 125 MW，含 125 台 1 MW 逆变器、25 聚合变、1 配电网、5 馈线 [pdf:p6 Sec. V-A]。

### 核心量化表

| 算例 | 系统与规模 | 逆变器 / 状态数 | 步长 / 时长 | 核数 | 墙钟耗时 | 呈现证据与观测特征 | 误差 / 加速比 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Use case a [pdf:p6] | IEEE 39-bus + 1 座 125 MW IBR | 125 台 1 MW / 总状态数未报告 | 1 μs / 0.1 s | 原文未报告 | 原文未报告 | [pdf:p5 Fig. 3]：0.05–0.1 s 三相电流（±1 kA 轴）、三相电压（±300 kV 轴）、有功 $P_{\text{ac,HV}}$（0–200 MW 轴）稳态波形 | 原文未报告 |
| Use case b [pdf:p6] | 960 座 IBR（额定 125 MW、运行 100 MW） | 120,000 台 1 MW / 总状态数未报告 | 1 μs / 0.05 s | 128 cores | 原文未报告 | [pdf:p5 Fig. 4]：0.02–0.05 s 单站三相电流（±4 kA 轴）与三相电压（±40 kV 轴）稳态波形 | 原文未报告 |
| Use case c [pdf:p6] | 3900-bus（IEEE 39-bus ×100） | 逆变器数未报告 / 57,900 状态 | 1 μs / 2 ms（2000 步） | 原文未报告 | 116.02 s | [pdf:p5 Fig. 5]：终端每 100 步打印至 1900/2000，末行报 `0.002s` 耗时 `116.02s` | 原文未报告 |

> **原稿口径微差注记**：(1) [pdf:p5 Fig. 3] 像素显示 (a) 纵轴/图例为三相电流 `Current, kA`、(b) 为三相电压 `Voltage, kV`、(c) 为有功 `Power (MW)`，与嵌入图题及 [pdf:p6 Sec. V-A] 正文记“(a) 电压、(b) 电流”恰好对调。(2) [pdf:p5 Fig. 5] 图题及 [pdf:p6 Sec. V-C] 称“Real-time GUI screenshot”，实为黑底命令行输出（末行印 `3900 busesfor 0.002s ... took 116.02s`）。(3) 历史电流源在 [pdf:p3 Eq. (1)–(2)] 记小写 $i_m, i_k$，在 [pdf:p3 Fig. 2] 记大写 $I_m, I_k$；[pdf:p4 Sec. III-D] 印作 `parallel register is inserted by KCL`；[pdf:p7 References] 中 `[19]` 与 `[20]` 完全重复。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 资产编号 | 展示内容摘要 | 建议直看原页场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | 无图表（题名、摘要、Sec. I、脚注） | 首页题名、6 位 ORNL 作者两行三列排布与部门、SusTech 2025 出处与 DOI、摘要及 NERC 动机 | 核对作者顺序、ORNL 部门、会议出处与 DOE 声明 |
| [pdf:p2] | Fig. 1(a)–(d)；Sec. I 续 | IEEE 39-bus 单线图（9 同步机+1 PV 电站）、IBR 230/34.5/0.48 kV 布局、PV+Boost+逆变器+LCL 电路、三层控制器框图 | 核查 IBR 接入位置、逆变器元件符号及多速率步长 |
| [pdf:p3] | Fig. 2；Eq. (1)–(2)；Sec. II–III-B | IEEE 39-bus 元件数与简化模型；Bergeron 诺顿等值图与公式 (1)–(2)；IBR 离散与舒尔补概述 | 核对 Bergeron 公式与图内符号大小写、39-bus 元件清单 |
| [pdf:p4] | 无图表（Sec. III-C–D、Sec. IV 项 1–5） | 事件驱动插值、$Ax=b$ 拼装、代码转换工具与 OOP 类；HPC 优化第 1–5 项 | 复查单次 LU 条件、`parallel register` 原文与内存优化 |
| [pdf:p5] | Fig. 3(a)–(c)（**位图嵌入，文本层缺失**）；Fig. 4(a)–(b)；Fig. 5；Sec. IV 项 6–10 | 三组算例全部结果图（Fig. 3 轴标与图题对调、Fig. 4 960 站单站波形、Fig. 5 终端耗时）；优化第 6–10 项 | **必看原页**：文本层漏 Fig. 3；核验轴标反转与 Fig. 5 终端原文 |
| [pdf:p6] | 无图表（Sec. IV 项 11、Sec. V–VI、致谢、Ref. [1]–[14]） | Git 建仓（项 11）；Use case a/b/c 定量参数与 116.02 s 耗时；结论与前 14 条文献 | 核对 125 MW、120,000 逆变器、128 核、57,900 状态与耗时 |
| [pdf:p7] | 无图表（Ref. [14] 续–[27]） | 参考文献 [14] 续至 [27]，含 ORNL 前期方法文献 [11]–[20], [22], [27]（[19] 与 [20] 重复） | 追溯刚性离散 [11],[15]、插值 [22]、转换工具 [17] 与 39-bus [26] |
