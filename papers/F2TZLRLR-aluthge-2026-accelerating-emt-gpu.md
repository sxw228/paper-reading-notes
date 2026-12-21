# Accelerating electromagnetic transient simulations using graphical processing units

**作者**：Devin Aluthge, Ian Jeffrey, Shaahin Filizadeh, Dharshana Muthumuni
**出处**：Electric Power Systems Research, Vol. 252, Article 112314 (IPST 2025 Special Issue, online Oct. 2025)
**年份**：2026
**DOI**：10.1016/j.epsr.2025.112314
**Zotero key**：F2TZLRLR

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
大规模逆变器型电源（IBR）接入导致电网惯量下降与高频开关器件激增，传统电磁暂态（EMT）仿真在频繁改变导纳矩阵 $Y(t)$ 时需反复重分解，单核/串行求解与分布式并行（受限于每步子网通信开销）均面临严重计算瓶颈 [pdf:p1–p2 Sec. 1–2]。本文评估并对比多种 CPU 与 GPU 稀疏线性方程求解算法（包括 cuSOLVER、NVIDIA cuDSS、Woodbury 公式、补偿法及串行 KLU），选定最优 GPU 求解器构建**完全运行于 GPU 端（不依赖长线路时延拆分子网）**的 EMT 仿真原型 [pdf:p1–p2 Sec. 1–2]、[pdf:p6 Sec. 5]。

### 1.2 核心方法与算法评估机制
1. **稀疏求解器横向筛选**：在 $81\times 81$（单相 IEEE 39 节点含 $\pi$ 型线/变压器/发电机内部节点）与 $10\,000\times 10\,000$ 合成导纳矩阵上对比 Eigen/Sparse、PARDISO、MATLAB、cuSOLVER（CPU/GPU）与 cuDSS [pdf:p2–p3 Sec. 3, Table 1]。结果表明 cuSOLVER 的 GPU 实现在 $81\times 81$ 矩阵上反而慢于 CPU 主机版（1.2 ms vs 84 μs），故被淘汰；而 NVIDIA cuDSS 在开关事件不改变矩阵非零结构时可复用符号分解，单次数值分解加前代/回代在 $10\,000\times 10\,000$ 矩阵上仅需 0.030 ms（30 μs）[pdf:p3 Sec. 3, Table 1]。
2. **GPU 上三种拓扑变化加速策略对比**：在 $2200\times 2200$ 至 $42\,100\times 42\,100$ 的对称正定稀疏近块对角合成矩阵（25 条联络支路，上子块含 $k=400$ 处矩阵项变化以模拟 100 处网络开关）上，相对串行 KLU 对比 cuDSS（Cholesky 数值分解）、Woodbury 公式（cuBLAS + cuSOLVER 稠密 LU，显式存储 $Y^{-1}$ 与 $C=Y^{-1}U$）和两子网补偿法 [pdf:p3–p4 Sec. 3.1–3.2, Algorithm 1, Fig. 1]。cuDSS 取得最高加速比（在 $42\,100$ 维下超过 150 倍）；Woodbury 受限于 $k\times k$ 稠密矩阵 $(I+V^T Y^{-1}U)$ 的 $O(k^3)$ 分解瓶颈（即便未计入预计算 $Y^{-1}U$ 耗时），补偿法则因需额外串行求解联络方程而加速比最低 [pdf:p4 Sec. 3.2, Fig. 1]。
3. **全 GPU EMT 仿真引擎（Algorithm 2）**：基于 cuDSS Cholesky 分解实现全 GPU 驻留仿真，避免每步主机–设备传输 [pdf:p1 Sec. 1]、[pdf:p4–p5 Sec. 4.1, Algorithm 2]。初始化时一次性将数据拷贝至 GPU 并执行符号与初始数值分解；每步长内依次在 GPU 上调用独立 CUDA kernel 并行更新无动态电流源、同步机（常规模型，按 $t_1$ 释放转子机械动态）、无源元件（$\pi$ 型线路、LRC 负荷与变压器互感）历史电流并组装右端项，线程块大小按 CUDA warp 倍数调度 [pdf:p4–p5 Sec. 4.1, Algorithm 2]。发生故障或拓扑变化时仅执行 cuDSS 数值重分解并前代/回代求节点电压，最后后处理更新当前支路电流 [pdf:p4–p5 Algorithm 2]。

### 1.3 验证边界与未报告项
- **已验证范围**：离线仿真而非实时仿真（2000 节点德州合成电网 $50\ \mu\text{s}$ 步长实测单步耗时 $510\ \mu\text{s}$）[pdf:p6 Sec. 4.4]。精度验证仅在 5 节点单机–单电流源测试系统（Fig. 2）上与 PSCAD/EMTDC 对比了故障起止与恢复电压波形；IEEE 39 节点与 2000 节点德州合成电网（15 618×15 618 单一导纳矩阵，306 台同步机、125 个电流源）给出了耗时对比 [pdf:p4–p6 Sec. 4.2–4.4, Fig. 3]。IEEE 39 节点与 2000 节点耗时测试中，GPU 侧每步强制执行数值重分解以表征“每步均有开关动作”的最坏情况，而 PSCAD/EMTDC 在拓扑不变时跳过矩阵更新 [pdf:p5–p6 Sec. 4.3–4.4]。
- **未报告项**：IEEE 39 节点与 2000 节点系统未给出与 PSCAD 的定量波形误差或误差曲线，且未建立详细励磁/调速器（AVR/governor）、铁芯磁化饱和或实际高频开关电力电子变流器（IBR）模型 [pdf:p5 Sec. 4.3]、[pdf:p6 Sec. 5]；未报告 cuDSS 版本号、CUDA 版本、显存占用及单步各 kernel 耗时分解，且明确将实际高比例 IBR 电网仿真留作未来工作 [pdf:p6 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **EMT 网络节点方程** [pdf:p2 Eq. (1)]：$Y(t)v(t)=i(t)$，其中 $Y(t)$ 为实值伴随电路导纳矩阵，$v(t)$ 为节点电压向量，$i(t)$ 为动态元件注入与历史电流向量。对称正定（SPD）时 Cholesky 分解为 $Y=LL^T$ [pdf:p2 Sec. 2.2]。
- **Woodbury 矩阵修正公式** [pdf:p2 Eq. (2)]：$(Y+UV^T)^{-1}=Y^{-1}-Y^{-1}U(I+V^T Y^{-1}U)^{-1}V^T Y^{-1}$，其中 $Y\in\mathbb{R}^{n\times n}$，$U,V\in\mathbb{R}^{n\times k}$，$I\in\mathbb{R}^{k\times k}$，$k$ 处矩阵项修改构造内矩阵复杂度 $O(kn)$、求逆复杂度 $O(k^3)$ [pdf:p2 Sec. 2.3]。

### 2.2 实验硬件、算例与基线配置
- **硬件平台**：CPU 为 14 核 2.1 GHz Intel Core i7 + 32 GB RAM；GPU 为 NVIDIA Tesla V100-PCIE-16 GB [pdf:p4 Sec. 4]。
- **时间步长与统计口径**：EMT 算例步长 $\Delta t = 50\ \mu\text{s}$；Table 1 仅计求解时间（不含数据传输），Sec. 4.3 耗时仅计仿真运行期（不含初始化与编译开销）[pdf:p3 Sec. 3]、[pdf:p5 Sec. 4.3]。
- **精度对比算例（Fig. 2）**：120 MVA / 13.8 kV / 60 Hz 同步机、100 MVA 13.8/115 kV 变压器、230 kV $\pi$ 型线、RL 负荷与 10 kA 电流源；节点 4 可变电阻在 $t=75\ \text{s}$ 由 $1\ \text{M}\Omega$ 切换至 $0.1\ \text{m}\Omega$，并在 $t=76\ \text{s}$ 恢复 [pdf:p5 Sec. 4.2, Table 2]。

### 2.3 核心量化结果

**表 A：Table 1 线性求解器单次求解耗时精选（不含数据传输）** [pdf:p3 Table 1]

| 求解算法与执行端 | $81\times 81$ 耗时 | $10\,000\times 10\,000$ 耗时 |
| :--- | :--- | :--- |
| cuDSS（不含符号分解，GPU） | 0.022 ms | 0.030 ms |
| cuDSS（含符号分解，GPU） | 0.089 ms | 5216 ms |
| cusolverSpDcsrlsvchol（GPU） | 1.2 ms | 5000 ms |
| cusolverSpDcsrlsvcholHost（CPU） | 0.084 ms | 4.25 min |
| cusolverSpDcsrlsvluHost（CPU） | 0.088 ms | 12.73 min |
| MATLAB Backslash（CPU） | 0.102 ms | 1302 ms |
| PARDISO SPD / 结构对称（CPU） | 未报告 | 9000 ms / 18 000 ms |
| Eigen/Sparse（CPU） | 6 ms | 未报告 |

**表 B：完整 EMT 电网算例性能对比（GPU cuDSS 每步数值重分解 vs PSCAD/EMTDC）** [pdf:p5–p6 Sec. 4.3–4.4]

| 算例系统 | 导纳矩阵规模 | 仿真时长 / 步长 | GPU cuDSS 耗时 | PSCAD/EMTDC 耗时 | 加速比 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| IEEE 39 节点（三相） | 未报告（单相为 $81\times 81$） | 101 s / $50\ \mu\text{s}$ | 220 s | 260 s | 1.18×（原文未直接写倍数） |
| 德州 2000 节点合成电网 | $15\,618\times 15\,618$（单子网） | 5 s / $50\ \mu\text{s}$ | 51 s（$510\ \mu\text{s}$/步） | 2016 s（20.16 ms/步） | 39.5× |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心图表/公式定位 | 何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Sec. 1] | 标题、作者、摘要、Sec. 1 引言、期刊与会议注脚 | 核对 IPST 2025 特刊背景、研究动机及对既有 GPU/并行 EMT 文献的评述 |
| [pdf:p2 Sec. 2–3] | Sec. 2.1–2.4（KLU、Cholesky、Woodbury、补偿法）、Eq. (1)–(2)、Sec. 3 引言 | 核对 Woodbury 稀疏修改矩阵 $U,V$ 构造示例与复杂度分析 |
| [pdf:p3 Sec. 3] | Table 1（17 行求解器耗时对比）、Sec. 3.1–3.2（Woodbury 显式存逆与 $30\,000$ 维 10× 结论、合成矩阵参数） | 核对 Table 1 全量求解耗时及 cuDSS 符号/数值分解拆分细节 |
| [pdf:p4 Sec. 3–4] | Algorithm 1（Woodbury GPU 实现）、Fig. 1（相对串行 KLU 的加速比曲线）、Fig. 2（5 节点双源测试电路）、Sec. 4 & 4.1 | 核对三种 GPU 策略在 2200–42 100 维上的加速比趋势与测试硬件配置 |
| [pdf:p5 Sec. 4] | Algorithm 2（全 GPU EMT 仿真伪代码）、Table 2（5 节点系统电气参数）、Sec. 4.2–4.4 | 核对 GPU kernel 执行顺序、IEEE 39 节点 220 s vs 260 s 对比与最坏情况说明 |
| [pdf:p6 Sec. 4–5] | Fig. 3（节点 3 故障起止与恢复电压波形与 PSCAD 对比）、Sec. 4.4（德州 2000 节点 39.5× 结果）、Sec. 5 结论、Ref. [1]–[6] | 核对 15 618 维单子网加速结果、精度对比图及局限与未来工作声明 |
| [pdf:p7 References] | References [7]–[36] | 核对 cuDSS、KLU、德州合成电网与 GitHub 矩阵生成代码引用 [31] |
