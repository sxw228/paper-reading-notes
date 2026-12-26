# Converter Dynamics Prediction Beyond Training Data Using Heterogeneous-Physics-Informed GNN

**作者**：Ahmed K. Khamis, Mohammed Agamy
**出处**：2025 IEEE Energy Conversion Conference Congress and Exposition (ECCE)
**年份**：2025
**DOI**：10.1109/ecce58356.2025.11259933
**Zotero key**：TPGUAMTS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：预测电力电子变换器在训练分布外（extrapolation）工况下的动态行为。前期基于键合图（BG）的同构 GNN（[6],[14],[15]）将元件与连接结统一为同类型节点，缺乏物理与拓扑分离，超训练范围时精度退化 [pdf:p1–p2 Sec. I] [pdf:p2 Sec. II]。本文提出异构物理信息图神经网络（Hetero-PIGNN），以异构键合图与电路物理损失提升电压增益外推精度 [pdf:p1 Abstract]。
- **方法机制**：
  1. **异构键合图与特征对齐**：电路建为两类节点的有向异构图——元件 CE（$V,I,L,R,C$）与连接结 J（连续 $0,1$-结与开关 $0_s,1_s$-结），按 [20] 线性算法对齐准则编码 [pdf:p1 Fig. 1] [pdf:p2 Sec. II, Fig. 2, Table I] [pdf:p4 Sec. II-A]。CE 为 5 维 one-hot 拼模拟参数值，J 为 2 维 one-hot（Fig. 2、Fig. 3 示意含模拟值 `xx`）[pdf:p2 Fig. 2, Table I] [pdf:p3 Fig. 3]。定义三类边：`(CE,Energy,J)`、`(J,RevEnergy,CE)`、`(J,Wire,J)`；常规边特征 `[1]`，开关结间边为占空比 `[D]`（`1s→0s`）与 $[\bar{D}]$（`0s→1s`）[pdf:p2 Table I] [pdf:p4 Sec. II-C]。
  2. **网络结构**：三类边各经两层异构 `GraphConv`（[21]，ReLU 激活）[pdf:p3 Fig. 5] [pdf:p4 Sec. II-B–C, Eq. (1)]；异构全局平均池化输出 CE 与 J 两路 $d$ 维向量并与边特征拼接 [pdf:p3 Fig. 5] [pdf:p6 Eq. (2)]；三类边各经 2 层全连接边网络（EdgeNet）输出预测 [pdf:p3 Fig. 5] [pdf:p6 Eq. (3)]。
  3. **物理损失**：除 MSE 外，对连续 1-结施 KVL/等流、0-结施 KCL/等压、开关 $1_s/0_s$-结施占空比代数关系，Fig. 5 另标元件边界 $I_s=0, V_{Gnd}=0$ [pdf:p3 Fig. 4–5] [pdf:p6 Sec. II-D, Eq. (4)–(5)]。
- **验证边界与未报告项**：
  - **已验证范围**：仅单个 Buck 变换器仿真数据的静态输出电压跨 $V_s,R,D$ 插值与外推（含轻载高阻非线性抬升）[pdf:p4 Fig. 6] [pdf:p5 Fig. 7] [pdf:p6 Sec. III]。
  - **未报告项**：总损失显式加权式与权重；仿真器、$L/C/f_{sw}$ 及训练集精确界；隐层维度 $d$、batch size、参数量、硬件与耗时；同构 GNN 或消融基线定量值；其他拓扑、时域瞬态波形与实物实验 [pdf:p4–p6 Sec. II-C–D, Sec. III]。
  - **原文内部差异**：① 插值 $R^2$ 正文报 99.82%，Fig. 7(d) 标 0.9993 [pdf:p5 Fig. 7d] [pdf:p6 Sec. III]；② Table I 的 one-hot 列序（`0/0s` 为 `[1,0]`、`1/1s` 为 `[0,1]`，且 `L/C/R` 对应位相反）及未列 J 模拟量与 Fig. 2、Fig. 3 存在差异 [pdf:p2 Fig. 2, Table I] [pdf:p3 Fig. 3]；③ Fig. 5 框内将等流印于 `Zero Junction`、等压印于 `One Junction`，与 Fig. 4(a) 及 Sec. II-D 互换 [pdf:p3 Fig. 4–5] [pdf:p6 Sec. II-D]；④ Sec. II-B 有未解析引用 `Fig. ??` [pdf:p4 Sec. II-B]。

## 2. 关键公式、实验配置与核心量化表

| 项 / 来源 | 表达式 | 含义与备注 |
|---|---|---|
| 异构卷积 [pdf:p4 Eq. (1)] | $x'_i=\sigma(W_1 x_i+W_2\sum_{j\in\mathcal{N}(i)}e_{j,i}x_j)$ | $\sigma$ 为 ReLU，$e_{j,i}$ 为边特征 |
| 异构池化 [pdf:p6 Eq. (2)] | $z=(\frac{1}{\|\mathcal{V}_{CE}\|}\sum_{v\in\mathcal{V}_{CE}}x_v)\oplus(\frac{1}{\|\mathcal{V}_J\|}\sum_{v\in\mathcal{V}_J}x_v)\oplus e_{j,i}$ | $\mathbb{R}^{N\times d_{in}}\mapsto\mathbb{R}^{2\times d}$ [pdf:p3 Fig. 5] |
| 边网络 [pdf:p6 Eq. (3)] | $Y=W_2\sigma(W_1 z+b_1)+b_2$ | 2X FC，$Y\in\mathbb{R}^{1\times Y}$，MSE 监督 |
| 1-结/0-结 [pdf:p6 Eq. (4)–(5)] | $\sum_{i=1}^n e_i=\sum_{j=1}^m e_j$（KVL）；$\sum_{i=1}^n f_i=\sum_{j=1}^m f_j$（KCL） | Fig. 4a 补标 $I_1=I_2=I_3$、$V_1=V_2=V_3$ [pdf:p3 Fig. 4a] |
| 开关结 [pdf:p3 Fig. 4b] | $1_s$: $I_1=D_1I_2+D_2I_3, V_2=D_2V_1, V_3=D_1V_1$；$0_s$: $V_3=D_1V_1+D_2V_2, I_2=D_2I_3, I_1=D_1I_3$ | 仅图内可见；Fig. 5 另标 $I_s=0,V_{Gnd}=0$ [pdf:p3 Fig. 5] |

| 实验维度 | 论文报告值 / 事实 | 定位 |
|---|---|---|
| 验证拓扑与图规模 | Buck 变换器；Fig. 3 含 12 节点（7 CE：`Vs`, `Is`×2, `Vgnd`, `L`, `C`, `R`；5 J：`1s`×2, `0s`, `1`, `0`）；Table I 列 9 节点类、7 边类 | [pdf:p2 Table I] [pdf:p3 Fig. 3] |
| 数据集与划分 | 主仿真集 13,000 图（70% 训练、30% 测试）；独立外推验证集 10,000 点（覆盖训练上下界之外） | [pdf:p6 Sec. III] |
| 训练配置与基线 | Adam，学习率 0.02，10,000 epochs，MSE 损失；隐层维度/权重/耗时/定量基线均未报告 | [pdf:p6 Sec. III] |
| 插值结果 | $R^2=99.82\%$（正文）/ $0.9993$（Fig. 7d）；切片：$V\in\{30,65,100,135\}\text{V}$，$R\in\{28,42,56,70,84\}\Omega$，$D\in\{0.3,0.65,0.99\}$ | [pdf:p5 Fig. 7a–d] [pdf:p6 Sec. III] |
| 外推结果 | $R^2=99.67\%$；全外推区误差 $<10\%$（略低估）；切片：$V\in\{30,50,80\}\text{V}$，$R\in\{2,56,80\}\Omega$，$D\in\{0.25,0.45,0.95\}$ | [pdf:p4 Fig. 6] [pdf:p5 Fig. 7e–h] [pdf:p6 Sec. III] |
| 曲线扫描（Fig. 6） | $D\in\{0.15,0.45,0.80\}$，$R\in[0,100]\Omega$，$V\in\{30,40,50,60\}\text{V}$ 下插值实线与外推虚线对比 | [pdf:p4 Fig. 6] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 内容摘要 | 建议直看原页图场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I, Fig. 1 | 元数据与 ECCE 2025 出版信息；Fig. 1 对比 RLC 电路的同构与异构键合图 | 核对元数据与同构 vs 异构最简示意 |
| [pdf:p2] | Sec. I–II, Fig. 2, Table I | 综述 BG-GNN 与 PIGNN；Fig. 2 节点拼接特征矩阵；Table I 节点/边特征表 | 核对特征维度、占空比边及 one-hot 编码顺序 |
| [pdf:p3] | Fig. 3, Fig. 4(a)–(b), Fig. 5 | Buck 12 节点异构键合图与向量、连续/开关结物理方程、Hetero-PIGNN 全架构 | **必看原图**：Fig. 3 向量、Fig. 4b 开关结方程、Fig. 5 维度与边界框仅图内完整 |
| [pdf:p4] | Fig. 6, Sec. II-A–C, Eq. (1) | 输出电压跨 $R/V/D$ 插值与外推曲线；外推四准则 [20] 与 `GraphConv` Eq. (1) | 观察低阻与高阻轻载区虚线外推偏差形态 |
| [pdf:p5] | Fig. 7(a)–(h) | 左栏插值误差直方图与拟合散点（$R^2=0.9993$）；右栏外推误差直方图与散点（$R^2=0.9967$） | 核对各工况误差偏斜方向及高电压区低估趋势 |
| [pdf:p6] | Sec. II-C–D, Eq. (2)–(5), Sec. III–IV | 池化/边网络/KVL/KCL 公式、Buck 数据集与训练超参、$R^2$ 与 $<10\%$ 误差结论 | 核对公式符号定义与 Sec. III 实验原文 |
| [pdf:p7] | Acknowledgment, References [1]–[21] | NSF 资助号（2228873）及全部 21 篇引文（含前期工作 [6],[14],[15] 与 [20],[21]） | 追溯同构 BG-GNN 与外推理论引文 |
