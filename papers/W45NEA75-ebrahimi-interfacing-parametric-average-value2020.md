# Interfacing of Parametric Average-Value Models of LCR Systems in Fixed-Time-Step Real-Time EMT Simulations

**作者**：Seyyedmilad Ebrahimi, Navid Amiri, and Juri Jatskevich
**出处**：IEEE Transactions on Energy Conversion, Vol. 35, No. 4, pp. 1985–1988, Dec. 2020（Letter）
**年份**：2020
**DOI**：10.1109/tec.2020.3028266
**Zotero key**：W45NEA75
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
线换相整流器（LCR）的参数化平均值模型（PAVM）用连续受控源替代开关电路以加速电磁暂态（EMT）仿真，但既有接口在固定步长离线/实时 EMT 中的数值刚性此前未受分析 [pdf:p1]：
- **CS 接口 [1]**：直流侧含电感 $L_{dc}$ 时需以时间常数 $\tau$ 的低通滤波器（LPF，等效并联 $R_x=L_{dc}/\tau$）或数值微分算压降；减 $\tau$ 提精度但增刚性并限步长 [pdf:p2–p4]。
- **VS 接口 [5]**：可直连感性交直流侧，但需调用平坦函数 $w_i(z_d)$ 的反函数 $z_d(w_i)$，引入极高增量增益（10³~10⁵）与极大特征值，使显式固定步长受限于 1.5 μs 或改用变步长隐式求解器 [pdf:p2–p4]。

受电机接口补偿法 [6] 启发，本文提出补偿电压源（CVS）接口，改善特征值以在同等计算开销与低误差下支持至 400 μs 固定步长 [pdf:p1]、[pdf:p3–p4]。

### 方法机制
PAVM 在同步旋转 $qd$ 坐标系下，以动态阻抗 $z_d$ 的查表函数 $w_i, w_v, \varphi$ 关联交流平均量与 6 脉波周期 $1/(6f)$ 的直流平均量；感性交流侧由受控电压源 $\bar{v}_d, \bar{v}_q$ 接口 [pdf:p2]。CS 正向查表低增益（~3.5×10⁻⁴），刚性受 LPF 参数 $\tau$ 制约 [pdf:p2–p3]；VS 逆查表致极大特征值，受显式 ODE 稳定域（$\Delta t\cdot\lambda$ [7]）所限 [pdf:p2–p3]。

所提 **CVS**（Fig. 2(c)）交直流侧均对外呈受控电压源，同时兼容感性与容性直流侧 [pdf:p3]。直流侧由正向查表电流源 $\bar{i}'_{dc}$ 并联 $R_x$ 与补偿电流源 $i_{comp}$ 构成：① 避开逆函数，保持 10⁻⁴~10⁻³ 低增益与小特征值 [pdf:p2–p3]；② 以上步电压构造 $i_{comp}$ 消除 $R_x$ 稳态误差，故 $R_x$ 无需很大即可折中精度与刚性 [pdf:p3]；③ $z_d$ 同取上步电压 $\bar{v}_{dc}(t-\Delta t)$ 解耦代数环（Fig. 2(c) 两处 $z^{-1}$） [pdf:p2–p3]。因一步延迟，CVS 误差随步长近似线性增长，而 CS 误差在稳定区内近恒定且由 $\tau$ 主导 [pdf:p4]。

### 精确边界条件
- **已验证范围**：单台 6 脉波 LCR 简化交直流算例（参数源自 [4]） [pdf:p3–p4]；宽负载（Fig. 4–5 横轴低于 10 Ω 至 100 Ω）特征值与增益扫描 [pdf:p3]；0.3 s 启动及轻载阶跃暂态（0.2–400 μs 步长，参考解为 0.1 μs VS-PAVM） [pdf:p4]；1.5 μs 步长下离线 PC 与 Opal-RT OP5700 的 Case (I)–(IV) 耗时实测 [pdf:p4]。
- **显式前置条件**：感性交流侧（$qd$ 受控电压源接口）；参数函数须预先查表存储（预设熟悉 [1]–[5]） [pdf:p1–p2]；显式固定步长满足 $\Delta t\cdot\lambda$ 在稳定域内 [pdf:p3]。
- **本文未涵盖或未报告**：未与详细开关模型对比误差 [pdf:p4]；未定量验证含直流电容 $C_{dc}$ 算例（Appendix 无 $C_{dc}$） [pdf:p3–p4]；未含触发角调节、交流谐波/不对称、内部故障或多变流器电网算例 [pdf:p1]；未给特征值-增益解析式（原文称通常无解析解）或 $R_x$ 解析整定式 [pdf:p3]；Table I 未单列 Case (V)/(VI)，未报大步长实时 CPU 占用或实拍波形；III.B 暂态积分规则未单列（仅 III.C 指明 ODE3） [pdf:p2]、[pdf:p4]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（按源 PDF 页图补正文本层缺失符号）
- **参数函数与 $z_d$** [pdf:p2 Eqs. (1)–(3)]：$w_i=\bar{i}_{dc}/\|\bar{\mathbf{i}}_{qd}\|$，$w_v=\|\bar{\mathbf{v}}_{qd}\|/\bar{v}_{dc}$，$\varphi=\tan^{-1}(\bar{v}_d/\bar{v}_q)-\tan^{-1}(\bar{i}_d/\bar{i}_q)$，$z_d=\bar{v}_{dc}/\|\bar{\mathbf{i}}_{qd}\|$。
- **CS 与 LPF** [pdf:p2 Eqs. (4)–(6)]：$\bar{i}_{dc}=w_i(z_d)\|\bar{\mathbf{i}}_{qd}\|$，$\bar{v}_q=w_v(z_d)\bar{v}_{dc}\cos\delta$，$\bar{v}_d=w_v(z_d)\bar{v}_{dc}\sin\delta$，$\delta=\tan^{-1}(\bar{i}_d/\bar{i}_q)+\varphi(z_d)$；电感压降 $\frac{L_{dc}s}{\tau s+1}\bar{i}_{dc}$（等效并联 $R_x=L_{dc}/\tau$）。
- **VS**（$[w_i(z_d)]^{-1}=z_d(w_i)$） [pdf:p2 Eq. (7)]：$\bar{v}_{dc}=z_d(w_i)\|\bar{\mathbf{i}}_{qd}\|$。
- **CVS** [pdf:p3 Eqs. (8)–(10)]：$\bar{v}_{dc}=R_x(\bar{i}'_{dc}+i_{comp}-\bar{i}_{dc})$，$i_{comp}(t)=\bar{v}_{dc}(t-\Delta t)/R_x$，$\bar{i}'_{dc}=w_i(z_d)\|\bar{\mathbf{i}}_{qd}\|$（$z_d$ 取 $\bar{v}_{dc}(t-\Delta t)$；交流侧用 Eqs. (5)–(6)）。
- **2-范数误差** [pdf:p4 Eq. (11)]：$\|e_x\|_2=\|x_{ref}-x\|_2/\|x_{ref}\|_2$，$\|x\|_2=\sqrt{\sum_k |x_k|^2}$。

### 实验配置
- **电路参数**（Appendix [4]） [pdf:p3–p4]：三相 60 Hz 源 $|\mathbf{e}_{abcs}|=81.6$ V，$R_{ac}=0.75$ Ω，$L_{ac}=6.83$ mH；直流滤波 $R_{dc}=0.63$ Ω，$L_{dc}=12.38$ mH，接 $\bar{e}_{dc}$。
- **算例与平台** [pdf:p3–p4]：(I)/(II) CS（$\tau=5\times 10^{-4},\ 1\times 10^{-4}$）、(III) VS、(IV)–(VI) CVS（$R_x=20,\ 10,\ 50$ Ω）。暂态零初值 $\bar{e}_{dc}=45$ V 启动，$t=0.15$ s 阶跃至 100 V，长 0.3 s，基准为 0.1 μs VS-PAVM。性能测试于 $\Delta t=1.5$ μs、ODE3 在离线 Intel Core i7-4510U @ 2.00 GHz PC 与实时 Opal-RT OP5700 执行。

### 核心量化表（正文结论与 Table I 实测）

| 算例 | 参数 | 增益 $\|G\|$ [pdf:p2–p3] | 最大步长 [pdf:p4] | 离线耗时 [pdf:p4 Table I] | OP5700 [pdf:p4 Table I] | 特征值与误差规律 [pdf:p3–p4] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| (I) CS [1] | τ=5×10⁻⁴ | ~3.5×10⁻⁴ (10⁻⁴~10⁻³) | 400 μs | 7.9 μs | 59% | 特征值居中；误差近恒定、高于 (II) |
| (II) CS [1] | τ=1×10⁻⁴ | 10⁻⁴~10⁻³ | 90 μs | 7.9 μs | 59% | 减 τ 降误差但增刚性，上限 90 μs |
| (III) VS [5] | 逆查表 | ~3×10³ (10³~10⁵) | 1.5 μs | 7.4 μs | 63% | 误差极低，极大特征值限步长 |
| (IV) CVS | Rx=20 Ω | ~3.5×10⁻⁴ (10⁻⁴~10⁻³) | 400 μs | 7.9 μs | 61% | 特征值小，兼顾精度与大步长（适 RTDS 200–250 μs super-step [8]）；误差近线性增 |
| (V) CVS | Rx=10 Ω | 10⁻⁴~10⁻³ | 未单列（Fig. 7 至 400 μs） | 未单列 | 未单列 | 特征值最小，误差高于 (IV) |
| (VI) CVS | Rx=50 Ω | 10⁻⁴~10⁻³ | 200 μs | 未单列 | 未单列 | 特征值高于 (IV)，上限 200 μs（稳定区误差低于 (IV)） |

- **口径与提取注记**：Table I 表头 `(IV) CVS Proposed` 未复注 $R_x=20$ Ω 且未单列 (V)/(VI) [pdf:p3–p4]；$\tau$ 原文无单位记为 5×10⁻⁴、1×10⁻⁴ [pdf:p3–p4]；文本层丢失 p4 整个 Table I 数据及 p2–p4 多处公式符号，均按页图校回。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节 | 资产 | 展示内容与直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、Abstract、Sec. I | Fig. 1 | 通用 LCR 系统图（AC 源/阻抗/电机、开关模型 vs PAVM、可选 $R_{dc}, L_{dc}, C_{dc}$）；核 Letter 元数据与拓扑 |
| [pdf:p2] | Sec. II、II.A–B | Fig. 2(a)–(c)、Fig. 3、Eqs. (1)–(7) | CS/VS/CVS 电路与查表框图（含 $R_x$、逆查表、两处 $z^{-1}$）及 $w_i(z_d)$ 增益；核接线与受损公式 |
| [pdf:p3] | Sec. II.B–C、III–III.A | Eqs. (8)–(10)、Fig. 4、Fig. 5(a)–(b) | 6 组方案 $|\lambda_{\max}|$ 对 $z_d$ 双对数图，及 $|G|$ 对 $z_d$、$|\lambda_{\max}|$ 对 $|G|$ 映射；查特征值谱 |
| [pdf:p4] | Sec. III.B–C、IV、Appendix、Refs. | Fig. 6(a)–(b)、Fig. 7、Eq. (11)、Table I | 参考波形 $i_a, i_{dc}$、0.2–400 μs 误差曲线与上限、Table I 及 Appendix 参数；复核缺失的 Table I |
