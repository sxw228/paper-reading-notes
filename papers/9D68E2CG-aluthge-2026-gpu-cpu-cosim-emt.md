# GPU-CPU Co-Simulation for Fast Solution of Electromagnetic Transients

**作者**：Devin Aluthge, Shaahin Filizadeh, Ian Jeffrey, Dharshana Muthumuni
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 13, pp. 977–987
**年份**：2026
**DOI**：10.1109/oajpe.2026.3751531
**Zotero key**：9D68E2CG

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高比例逆变型电源（IBR）接入使电磁暂态（EMT）仿真中开关事件频发，导致节点电导矩阵 $G$ 频繁改变并触发重复分解，严重拖慢大规模商业 CPU EMT 仿真；而全 GPU 原生重构商业仿真软件中历经数十年验证的发电机、变压器与保护控制模型库工程代价过高 [pdf:p1–p2 Sec. I]、[pdf:p4 Sec. III]。

**方法机制**：
1. **商用 CPU 仿真器与 GPU EMT 求解器协同分区**：保留商业软件 PSCAD/EMTDC 在 CPU 端求解常规电网部分，将含大量高频开关 IBR 的计算密集子网（含器件计算、控制计算及该子网完整节点方程 $Gv=i$）整体卸载至 GPU；GPU 侧采用对称正定（SPD）节点导纳构型（将电压源等效为直流电流源并联 0.001 Ω 电阻的诺顿模型），以启用计算与存储更省的 Cholesky 分解 [pdf:p2–p3 Sec. I]、[pdf:p5 Sec. III, Fig. 2]。
2. **基于 Bergeron 传输线的低通信耦合接口**：利用边界传输线行波传播时延 $\tau=\sqrt{LC}$ 实现 CPU 与 GPU 子网电气解耦；CPU 端以 $\Delta$-Y 电阻组（$R_Y, R_\Delta$）配受控电流源接入，GPU 端直接写入电导矩阵 $G_{\text{Tx}}=R_{\text{Tx}}^{-1}$ 并由额外 GPU kernel 更新右端项；接口在共享内存下并行计算正/负/零序模态电流并用循环缓冲区实现时延注入，每步仅需在 CPU-GPU 间传输边界 2 座母线（Bus 2、Bus 25）的三相电压共 6 个标量，避免整网向量搬运 [pdf:p6–p8 Sec. III-A–C, Fig. 3–5]。
3. **混合稀疏-稠密 Schur 补局部重分解策略**：将 GPU 电导矩阵 $G$ 划分为非开关块 $G_{11}$ 与开关块 $G_{22}$；初始化时用 cuDSS 对 $G_{11}$ 仅做一次稀疏 Cholesky 分解 $G_{11}=L_{11}L_{11}^T$ 并计算 $L_{21}=G_{12}^TL_{11}^{-T}$，开关变位时仅更新并用 cuSOLVER 稠密分解 Schur 补 $S=G_{22}-L_{21}L_{21}^T$；当开关规模增大导致稠密分解立方开销超过全稀疏重分解时，保留 cuDSS 全稀疏重分解路径切换使用 [pdf:p3–p5 Sec. II, Algorithm 1]、[pdf:p8 Sec. III-C]。

**已验证边界、前提与未报告项**：
- **验证范围**：基于改进 IEEE 39 节点系统（Bus 30 替换为 100–1000 台独立两电平逆变器，Bus 37 替换为恒流源，GPU 侧含 Bus 30、37、25、2 与 IBRs，经 3 条传输线连至 CPU 侧 Bus 1、3、26），在 10 s 仿真时长、Bus 12 于 $t=8\text{ s}$ 发生 0.04 s 三相接地短路故障工况下与全 PSCAD/EMTDC 对比，相对平方误差 $<1\%$ [pdf:p5–p6 Sec. III, Fig. 1]、[pdf:p8–p10 Sec. IV]。
- **已知局限与适用前提**：耦合接口严格依赖分区边界存在具有物理传播时延的传输线，若直接切分无时延的刚性母线则 Bergeron 接口不再直接适用 [pdf:p6 Sec. III-A]；GPU 侧采用 Cholesky 要求子网电导矩阵保持 SPD（理想电压源需做诺顿等效或改用 LU/$LDL^T$）[pdf:p5 Sec. III]；在 1612×1612 矩阵（200 IBRs、每台 5×5 块）测试中，Schur 补仅在活跃开关 IBR 数量少于交叉点（图 6 标注约 12 台）时快于全稀疏重分解，超过后全稀疏重分解更优 [pdf:p9 Sec. IV-B, Fig. 6]。
- **未报告项**：未报告具体 EMT 仿真步长 $\Delta t$、逆变器开关频率、宿主 CPU 型号与内存配置、PSCAD 版本号及单步耗时分解；引言提及提供公开 GitHub 仓库但正文与参考文献中未给出具体链接；未验证实时仿真达标情况（10 s 仿真最快耗时 180 s，为离线加速）[pdf:p3 Sec. I]、[pdf:p8–p9 Sec. III-C, Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与变量**：
- **分块节点方程与 Schur 补**：将 $Gv=i$ 分块为 $G = [G_{11}, G_{12}; G_{12}^T, G_{22}]$、$v=[v_1; v_2]$、$i=[i_1; i_2]$，消去 $v_1$ 得 $Sv_2 = i_2 - G_{12}^TG_{11}^{-1}i_1$，$S = G_{22} - G_{12}^TG_{11}^{-1}G_{12} = G_{22} - L_{21}L_{21}^T$，其中 $G_{11}=L_{11}L_{11}^T$、$L_{21}=G_{12}^TL_{11}^{-T}$ [pdf:p3–p4 Sec. II, Eq. (2)–(11)]。
- **Bergeron 接口电阻与反射递推**：模态电阻 $Z = \sqrt{L/C} + R/4 = Z_c + R/4$，$z_m=(Z_0-Z_P)/3$，$z_s=(Z_0+2Z_P)/3$，$G_{\text{Tx}}=R_{\text{Tx}}^{-1}$ 对应 CPU 侧 $R_Y = 1/(g_s+2g_m)$、$R_\Delta = -1/g_m$；波传播时延 $\tau=\sqrt{LC}$，反射系数 $h=(Z_c-R/4)/(Z_c+R/4)$，延迟注入电流 $I_k(t)=\frac{1+h}{2}[-\frac{1}{Z}v_m(t-\tau)-h i_{mk}(t-\tau)]+\frac{1-h}{2}[-\frac{1}{Z}v_k(t-\tau)-h i_{km}(t-\tau)]$（$I_m(t)$ 对称）[pdf:p6–p7 Sec. III-A–B, Eq. (12)–(22)]。

**软硬件配置**：
- **软件栈**：CPU 端商用 PSCAD/EMTDC（通过同步协同仿真接口耦合）；GPU 端自研 CUDA EMT 求解器，结合 NVIDIA cuDSS（稀疏直接 Cholesky 分解）与 cuSOLVER（稠密 Schur 补分解）[pdf:p3–p5 Sec. II–III]。
- **硬件**：GPU 为 NVIDIA RTX 4060（CPU 型号未报告）[pdf:p8 Sec. III-C]。

**核心量化结果表**：

| 测试项 / 规模 | 对比基准（商用 PSCAD/EMTDC） | 本文 CPU-GPU 协同仿真 | 加速比 / 误差结论 | 证据定位 |
| --- | --- | --- | --- | --- |
| 100 IBRs（全稀疏重分解，10 s 仿真） | 270 s | 180 s | 1.50× | [pdf:p8 Table 1, Sec. IV-A] |
| 200 IBRs（基线，10 s 仿真） | 802 s | 180 s | 4.45× | [pdf:p8 Table 1, Sec. IV-A] |
| 300 IBRs（全稀疏重分解，10 s 仿真） | 1315 s | 180 s | 7.30× | [pdf:p8 Table 1, Sec. IV-A] |
| 1000 IBRs（大规模扩展，10 s 仿真） | 12300 s | 285 s | **43.2×** | [pdf:p8–p9 Table 1, Sec. IV-A] |
| Schur 补 vs 全稀疏（1612×1612 矩阵，200 IBRs 总容） | 全稀疏重分解 ≈ 180 s（恒定） | 5 台活跃 IBR 时 ≈ 178 s；活跃数 > 约 12 台后慢于全稀疏（200 台时 >300 s） | 仅局部小规模开关（≲12 台）占优 | [pdf:p9 Sec. IV-B, Fig. 6] |
| 精度验证（单机负荷突变与全网三相短路） | PSCAD/EMTDC 独立逆变器与全 39 节点模型 | 单机负荷电导 0.0001→0.003 S；全网 Bus 12 于 $t=8\text{ s}$ 故障 0.04 s（测 Bus 1 与 Bus 12 电压） | 全步长相对平方误差 **<1%** | [pdf:p9–p10 Sec. IV-C, Fig. 7–8] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 图表 / 公式定位 | 页面核心内容与回查价值 |
| --- | --- | --- |
| [pdf:p1] | Title, Abstract, Sec. I, Eq. (1) | 论文元信息、资助（NSERC、MHI、MITACS）、IBR 频繁重分解痛点与节点方程引入 |
| [pdf:p2] | Sec. I (cont.) | CPU 并行（KLU/OpenMP）与既有 GPU/异构 EMT 研究综述、商业模型库复用的协同仿真动机 |
| [pdf:p3] | Sec. I (cont.), Sec. II, Eq. (2) | 三大贡献、cuDSS 稀疏求解、SPD Cholesky 动机与电导矩阵 $G_{11}/G_{22}$ 分块定义 |
| [pdf:p4] | Sec. II (cont.), Sec. III, Eq. (3)–(11) | Schur 补推导、块分解式、稠密填充与立方复杂度分析及 PSCAD 耦合动机 |
| [pdf:p5] | Algorithm 1, Sec. III (cont.) | 含 Schur 补的 GPU EMT 完整伪代码（Algorithm 1）、IEEE 39 节点分区与 0.001 Ω 诺顿等效说明 |
| [pdf:p6] | Fig. 1, Fig. 2, Fig. 3, Sec. III-A, Eq. (12)–(14) | 39 节点 CPU/GPU 边界图、两电平逆变器诺顿电源图、$\Delta$-Y 传输线接口电路图与模态电阻公式 |
| [pdf:p7] | Fig. 4, Fig. 5, Sec. III-A–B, Eq. (15)–(22) | Bergeron 等效电路、循环缓冲区两步读写示意图、$R_Y/R_\Delta$ 与行波时延电流递推全式 |
| [pdf:p8] | Table 1, Sec. III-B–C, Sec. IV-A | 每步仅传 6 标量的通信说明、RTX 4060 硬件与 100–1000 IBRs 耗时/加速比主表（Table 1） |
| [pdf:p9] | Fig. 6, Sec. IV-A–C | 1000 IBR 43.2× 分析、Schur 补与全稀疏重分解交叉点图（Fig. 6，标注约 12 IBRs）与精度算例设置 |
| [pdf:p10] | Fig. 7, Fig. 8, Sec. IV-C, Sec. V, References [1]–[8] | 单机逆变器验证波形（Fig. 7）、Bus 1/Bus 12 故障电压对比波形（Fig. 8）、结论与前 8 篇文献 |
| [pdf:p11] | References [9]–[22], Biographies | 参考文献（含前序工作 [9][14] 与 cuDSS/cuSOLVER）及四位作者简介 |
