# Real-time simulation of large-scale HTS systems: multi-scale and homogeneous models using the T–A formulation

**作者**：Edgar Berrospe-Juarez, Víctor M R Zermeño, Frederic Trillaud, Francesco Grilli
**出处**：Superconductor Science and Technology, Vol. 32, 065003 (14 pp)
**年份**：2019
**DOI**：10.1088/1361-6668/ab0d66
**Zotero key**：DESMS3TW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大型 2G 高温超导（HTS）系统（限流器、电缆、电机、高场磁体）匝数极多，传统 $H$ 方程组有限元全模型（$H$ full）内存与耗时过高，且在小时级慢充放电（低频）下耗时剧增 [pdf:p2 Abstract] [pdf:p13 Appendix B]。本文仅针对超导层磁滞损耗（hysteresis losses，不含常规导体损耗）与电流/磁场分布，将多尺度与均质化法适配至 $T$–$A$ 方程组，在个人电脑上实现慢循环实时仿真（耗时短于物理周期）[pdf:p2 Sec. 1] [pdf:p10 Sec. 5]。
- **方法机制**：
  - **$T$–$A$ 框架与混合阶次**：将薄超导层简化为 1D 线单元，周围视为均质非导电介质；电流矢量势 $T$（2D 下单分量 $T_y$）仅定义于超导层，磁矢量势 $A$ 定义于全域 [pdf:p3–p4 Sec. 2]。传输电流由 1D 端点条件施加，$J_z\delta$ 作为面电流 $K$ 注入 $A$ 方程 [pdf:p4 Fig. 1]。附录 A 试错发现 $T$、$A$ 同阶会在亚临界区产生 $J$ 伪振荡，采用 $T$ 一阶/$A$ 二阶可免后处理平滑消除振荡 [pdf:p12–p13 Appendix A]。
  - **$T$–$A$ 多尺度法（multi-scale）**：将原 $H$ 多尺度法分离的单带（$H$）与线圈（$A$）迭代子模型合并为单模型同步求解，免去多轮动态迭代 [pdf:p6 Sec. 4.1] [pdf:p11–p12 Sec. 6]。仅在分析带材求解 $T$，非分析带材 $J$ 经相邻线性插值后以面电流耦合进 $A$；分析及紧邻带材采用 $A$ 二阶/60 单元，余采用 $A$ 一阶/30 单元并用 Dirichlet 边界衔接；损耗用 PCHIP 插值 [pdf:p8–p9 Sec. 4.3]。
  - **$T$–$A$ 均质化法（homogeneous）**：每饼堆叠等效为各向异性均质块体，$T$ 仅在块体内定义且仅保留 $T_y$（忽略平行场 $B_x$ 对 $T$ 方程的作用）[pdf:p7–p8 Sec. 4.2]。左右侧边施 $T_1,T_2$ 电流条件，上下边施齐次 Neumann 条件；$J_z$ 按厚度比 $\delta/\Lambda$ 缩放为体源项 $J_s$ 注入 $A_z$ 方程；块体沿厚向划 6 个非均匀单元，沿中心线算损耗并经 PCHIP 插值 [pdf:p8–p10 Sec. 4.2, 4.4]。
- **精确边界条件**：
  - **已验证范围**：① 2D 1/4 对称跑道线圈（原 10 饼×200 匝，建模 5 饼×100 匝）：11 A/50 Hz 单周期以 $H$ full 校 $T$–$A$ full（含 25–150 单元与阶次对比），及 11 A/3 h 慢循环（1 h 升+30 min 平台+1 h 降+30 min 平台）以 $T$–$A$ full 校多尺度与均质化模型 [pdf:p4–p7 Sec. 3] [pdf:p10–p11 Sec. 5]；② 附录 B Benchmark #3（20 匝堆叠）在 $0.5 I_c=150$ A、$5\times10^{-5}$–50 Hz 对比 $H$ 与 $T$–$A$ 全模型 [pdf:p13–p14 Appendix B]。
  - **显式前置条件**：① 限于大宽厚比 1D 近似有效且平行场渗入可忽略的导体（$J_c(\mathbf{B})$ 含 $B_\parallel,B_\perp$，但不适用于长螺线管等平行场主导结构）[pdf:p4 Sec. 2] [pdf:p12 Sec. 6]；② 仅计超导层磁滞损耗，忽略常规导体损耗及铁磁材料（磁导率取 $\mu_0$）[pdf:p2 Sec. 1] [pdf:p5 Sec. 3.1]；③ 实时性指小时级慢循环耗时 < 3 h [pdf:p10 Sec. 5]；④ 降阶以轻微精度换提速 [pdf:p12 Sec. 6]。
  - **本文未涵盖或未报告**：① 未做 3D 建模与实物实验（以已有文献实验验证的 $H$ full [20, 37] 与 $T$–$A$ full 作基准）[pdf:p5 Sec. 3.1] [pdf:p10 Sec. 5]；② 未涵常规导体损耗、铁磁非线性与平行场主导器件 [pdf:p4 Sec. 2] [pdf:p12 Sec. 6]；③ 伪振荡数学成因原文声明未知，且 COMSOL 5.3 无法运行 $T$ 二阶/$A$ 一阶 [pdf:p12 Appendix A]；④ 未报告各模型具体 DOF、峰值内存、求解器步长/容差及 3 h 慢循环下 $H$ full 耗时 [pdf:p5 Sec. 3.3] [pdf:p10 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**（按原图核验）：控制方程 $\nabla^2\mathbf{A}=-\mu\mathbf{J}$、$\nabla\times\rho\nabla\times\mathbf{T}=-\partial\mathbf{B}/\partial t$ [pdf:p4 Eq.(1)–(2)]；2D 退化与边界 $\partial_x(\rho_{\text{HTS}}\partial_x T_y)=\partial_t B_y$、$J_z=\partial_x T_y$、$I=(T_1-T_2)\delta$、$\mathbf{n}\times(\mathbf{H}_1-\mathbf{H}_2)=\mathbf{K}$（$K=J_z\delta$）[pdf:p4 Eq.(3)–(6)]；本构 $\rho_{\text{HTS}}=(E_c/J_c)|J/J_c|^{N-1}$、$J_c(\mathbf{B})=J_{c0}(1+\sqrt{k^2 B_\parallel^2+B_\perp^2}/B_0)^{-\alpha}$ [pdf:p5 Eq.(7)–(8)]；指标 $Q_{\text{av}}=\frac{2}{P}\int_{P/2}^P\int_\Omega E\cdot J\,d\Omega dt$、$er_q=|(Q_{H\_\text{av}}-Q_{TA\_\text{av}})/Q_{H\_\text{av}}|\times100\%$、$R^2=1-\sum(J_H-J_{TA})^2/\sum(J_H-\overline{J_H})^2$ [pdf:p6 Eq.(9)–(10)]；均质化条件 $\partial T_y/\partial\mathbf{n}=0$、$J_s=(\delta/\Lambda)J_z$、$\nabla^2 A_z=-\mu_0(\sigma_0 E_z+J_s)$（$\sigma_0=0$）[pdf:p8 Eq.(11)–(13)]。
- **配置**：COMSOL 5.3，MacBookPro（i7-4578U 3 GHz 4 核，16 GB RAM）[pdf:p5 Sec. 3.3]。跑道线圈（Table 1）：单元胞 4.45 mm×293 μm，超导层 4 mm×1 μm，$E_c=10^{-4}$ V/m，$N=38$，$J_{c0}=2.8\times10$ A/m²（原表字面，见注记），$B_0=0.04265$ T，$k=0.29515$，$\alpha=0.7$，$\rho_a=1\ \Omega\text{m}$ [pdf:p5 Table 1]。离散：$H$ full 沿宽 100 非均匀单元；$T$–$A$ full 均匀 60 单元；多尺度 30 分析带材（每饼 `{25,66,88,96,99,100}`，60/30 单元）；均质化 5 块体（60×非均匀 6 单元）[pdf:p5 Fig. 2] [pdf:p8–p9 Fig. 7–8]。Benchmark #3（Table B1）：20 匝，内径 10 cm，宽 12 mm，厚 1 μm，间距 250 μm，$I_c=300$ A，$N=25$，沿宽 60 单元 [pdf:p13–p14 Table B1]。

**表 1：50 Hz/11 A 单周期 $H$ full 与 $T$–$A$ full 阶次对比（Table A1，宽 60 单元）[pdf:p13 Table A1]**

| 模型 | 平均损耗 (W m⁻¹) | 相对误差 (%) | $J$ 分布 $R^2$ | 耗时 |
|---|---:|---:|---:|---:|
| $H$ full（基准） | 127.2389 | — | — | 31 h 32 min |
| $T$–$A$ full（$T$ 1 阶/$A$ 1 阶） | 126.0212 | 0.96 | 0.8905 | 02 h 46 min |
| $T$–$A$ full（$T$ 2 阶/$A$ 2 阶） | 126.3897 | 0.67 | 0.9884 | 09 h 01 min |
| $T$–$A$ full（$T$ 1 阶/$A$ 2 阶） | 128.0560 | 0.64 | 0.9922 | 03 h 14 min |

**表 2：3 h 慢循环（11 A）三种 $T$–$A$ 模型对比（Table 2）[pdf:p11 Table 2]**

| 模型 | 积分损耗 (J m⁻¹) | 相对误差 (%) | $J$ 分布 $R^2$ | 耗时 |
|---|---:|---:|---:|---:|
| $T$–$A$ full（基准） | 0.8832 | — | — | 9 h 04 min |
| $T$–$A$ multi-scale | 0.8807 | 0.28 | 0.9888 | 1 h 13 min |
| $T$–$A$ homogeneous | 0.9025 | 2.18 | 0.9573 | 0 h 37 min |

- **补充量化**：① 网格敏感性（Fig. 3，50 Hz/11 A）[pdf:p6 Fig. 3]：25/40/50/60/75/90/100/120/150 单元对应耗时 1.4/2.4/2.6/3.2/6.2/11.8/15.7/24.7/39.2 h，60 单元达 $er_q<1\%$、$R^2>0.99$，150 单元超 $H$ full 耗时 [pdf:p6 Sec. 3.3]。② 低频耗时（Fig. B2）[pdf:p13–p14 Fig. B2]：$5\times10^{-5}$–50 Hz 下 $T$–$A$ full 单周期稳定约 300 s，$H$ full 在 $5\times10^{-5}$ Hz 增至 36.6 h。
- **原稿口径微差与注记**：① Table 1 中 $J_{c0}$ 字面印为 `2.8 × 10 A m⁻²`（无上标）[pdf:p5 Table 1]；② 均质化 3 h 损耗相对误差，正文写 `2.23%` [pdf:p10 Sec. 5]，Table 2 列 `2.18%`（按表值算得 `2.185%`）[pdf:p11 Table 2]；③ Appendix A 正文称二阶/二阶 $R^2$ 小于一阶/一阶 [pdf:p12 Appendix A]，Table A1 实为 `0.9884` 对 `0.8905` [pdf:p13 Table A1]；④ Sec. 3.3 末 `figure 5` 实指 Fig. 4 [pdf:p6 Sec. 3.3] [pdf:p7 Fig. 4]；Fig. 10 第 2/3 列顶标印为 `T-A Homogeneous` 与 `T-A Multi-scale`，与下方实际图、图例及图注（第 2 列 multi-scale、第 3 列 homogeneous）顺序相反 [pdf:p11 Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 封面] | IOPscience 封面 | 刊名、原题、引用格式与下载戳记 | 核对版本与物理页 +1 偏移 |
| [pdf:p2 印p.1] | 题名/摘要、Sec. 1 | 作者单位、DOI、摘要及磁滞损耗定义 | 核对元数据与损耗口径 |
| [pdf:p3 印p.2] | Sec. 1–2 | 既有模型脉络、结构与 1D 近似假设 | 溯源方法演进与前提 |
| [pdf:p4 印p.3] | Sec. 2–3.1；Fig. 1、Eq.(1)–(6) | $T$–$A$ 域/边界图、方程与平行场边界 | 核对公式符号 $\delta$ 与适用边界 |
| [pdf:p5 印p.4] | Sec. 3.1–3.3；Fig. 2、Table 1、Eq.(7)–(8) | 几何网格、参数表、本构式及硬件 | 核验网格及 Table 1 原稿印刷 |
| [pdf:p6 印p.5] | Sec. 3.3、4.1；Fig. 3、Eq.(9)–(10) | 25–150 单元误差/$R^2$/耗时曲线 | 查验 60 单元拐点与耗时 |
| [pdf:p7 印p.6] | Fig. 4、Sec. 4.1–4.2 | $t=15$ ms 下 $H$/$T$–$A$ full 场/电流与损耗 | 核验全模型空间场吻合度 |
| [pdf:p8 印p.7] | Sec. 4.2–4.3；Fig. 5–6、Eq.(11)–(13) | 多尺度插值、均质化块体图与方程 | 核对插值与 $\delta/\Lambda$ 缩放 |
| [pdf:p9 印p.8] | Sec. 4.3–4.4；Fig. 7–8 | 多尺度混合阶次网格、均质化 6 单元网格 | 查验区域衔接与加密布局 |
| [pdf:p10 印p.9] | Sec. 4.4、5；Fig. 9 | 3 h 电流曲线与三模型瞬时损耗、建模对比 | 核验 3 h 波形与瞬时损耗 |
| [pdf:p11 印p.10] | Fig. 10、Table 2、Sec. 6 | 三模型 $t=1.5$ h 云图、总损耗与性能总表 | 必看：核对主表与 Fig. 10 列标错位 |
| [pdf:p12 印p.11] | Sec. 6、致谢、Appendix A | 局限总结、致谢与伪振荡试验正文 | 核对局限声明与 $R^2$ 正文口径 |
| [pdf:p13 印p.12] | Appendix A/B；Fig. A1、Table A1 | 四模型 $J_n$ 与 3 饼 96 带 $J$ 振荡、Table A1 | 必看：核对伪振荡消除与表数据 |
| [pdf:p14 印p.13] | Appendix B、Ref.[1–25]；Fig. B1–B2、Table B1 | Benchmark #3 频率-损耗/耗时曲线与参数表 | 核验低频耗时差异 |
| [pdf:p15 印p.14] | References [26–50] | 参考文献 [26]–[50] | 追引原始文献出处 |
