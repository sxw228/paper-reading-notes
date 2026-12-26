# Modeling Power Electronic Converters Using A Method Based on Long-Short Term Memory (LSTM) Networks

**作者**：Pouria Qashqai, Kamal Al-Haddad, Rawad Zgheib
**出处**：IEEE IECON 2020（PDF 首页仅印 ISBN 978-1-7281-5414-5/20 与 ©2020 IEEE，印刷页 4697–4702）
**年份**：2020
**DOI**：10.1109/iecon43393.2020.9255375
**Zotero key**：EHD7DPIP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 研究问题与现有路线定位
- **核心问题**：智能电网在直流母线信令（DBS）等时变控制下使电力电子变换器（PEC）呈非线性时变特性，固定工作点线性化的小信号模型失效；详细开关模型在大电网中计算负担指数上升，且商用现货变换器手册动态参数匮乏，需大信号黑箱建模 [pdf:p1 Abstract, Sec. I] [pdf:p2 Sec. II]。
- **对比路线局限（作者陈述）**：状态空间平均（SSA）限于高开关频率与小纹波（不适用于谐振变换器或移相 DAB）；广义状态空间平均（GSSA）与多胞体建模（Polytopic）随元件增多复杂度指数膨胀；离散平均（DA）算力重 [pdf:p1 Sec. I] [pdf:p2 Sec. II-A]。神经网络黑箱法中，FF-ANN 无记忆且易过拟合，适于小信号；香草 RNN（VRNN）受梯度消失/爆炸制约，缺长时记忆、暂态建模差 [pdf:p1–p2 Sec. I, Sec. II-B] [pdf:p3 Sec. II-C]。

### 方法机制
1. **端特性采集**：借鉴多胞体黑箱法选取端口变量（Buck 取输入电压 $V_i$、输出电流 $I_o$ 为输入，输出电压 $V_o$、输入电流 $I_i$ 为输出），在多工况记录稳态与暂态响应，相邻工况切换间隔至少 5 倍调节时间 [pdf:p4 Sec. III-A] [pdf:p5 Sec. IV]。
2. **序列预处理**：每连续 5 步输入拼成序列矩阵（$t<5$ 用初始化矩阵填充），对应 5 步输出取均值作目标，并对输入作 Z-score 归一化 [pdf:p4 Sec. III-B, Eq. (9)–(13)]。
3. **五层 LSTM 回归网络**：串行结构为 `Sequence Input` → `LSTM Layer`（按 `last output` 输出末步隐藏状态）→ `Dropout Layer`（防过拟合）→ `Fully Connected Layer`（神经元数等于输出通道数）→ `Regression Layer` [pdf:p3–p4 Sec. II-D, Sec. III-C, Fig. 5–6]。
4. **验证流程**：训练前随机划 15% 数据作验证；训练后在熟悉工况与新工况下，与同训练数据、同隐藏层神经元数的 FF-ANN 和 VRNN 对比 [pdf:p4 Sec. III-D] [pdf:p5 Sec. IV]。

### 验证边界与未报告项
- **验证对象范围**：仅在 MATLAB/Simulink 纯仿真中验证单一同步 DC/DC Buck 变换器（含下垂、PID 调压与限流），未报告其他拓扑、多变换器级联网络仿真或硬件实验 [pdf:p1 Abstract] [pdf:p5 Sec. IV] [pdf:p6 Sec. V]。
- **未报告的实现与指标**：未披露隐藏层神经元数、层数、Dropout 率、FF-ANN/VRNN 详细结构、采样步长、总样本数、优化器/学习率/轮次、硬件平台与耗时；Sec. III-D 称以总 RMSE 评估，但 Sec. IV 无任何 RMSE 或定量误差数值，也无结论提及的“网络规模折衷精度与算力”扫参数据 [pdf:p4 Sec. III-C–D] [pdf:p5 Fig. 8–12] [pdf:p6 Sec. V]。
- **图文时间标度差异**：正文未列出各工况具体电压/电流值；正文称 6 个工况在 $T=0\text{ s}$ 至 $600\text{ ms}$ 内各持续 $100\text{ ms}$，Fig. 12 图注亦印 `t=600ms`，但 Fig. 8–9 横轴为 `0–0.06 s`（每 `0.01 s` 切换）、Fig. 10–11 为 `0–0.1 s`、Fig. 12 放大轴为 `0.057–0.065 s`（阶跃在 `0.06 s`），存在 10 倍标度不一致 [pdf:p5 Sec. IV, Fig. 8–12]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（目视核对原页图还原）
- **VRNN** [pdf:p3 Eq. (1)–(2)]：$h_t=0\;(t=0)$、$h_t=\varphi(h_{t-1},X_t)\;(\text{otherwise})$；$h_t=g(W_{x_t}+U_{h_{t-1}})$（原文将 $X_t,h_{t-1}$ 印为下标，$g$ 为 sigmoid 或 tanh）。
- **LSTM 第 $j$ 单元** [pdf:p3 Eq. (3)–(6)] [pdf:p4 Eq. (7)–(8)]：
  - $h_t^j = o_t^j\tanh(c_t^j)$，$o_t^j = \sigma(W_o[X_t,h_{t-1}]+B_o)^j$；
  - $c_t^j = f_t^j c_{t-1}^j + i_t^j\tilde{c}_t^j$，$\tilde{c}_t^j = \tanh(W_c X_t + U_c h_{t-1})^j$；
  - 含窥孔项：$f_t^j = \sigma(W_f X_t + U_f h_{t-1} + V_f c_{t-1})^j$，$i_t^j = \sigma(W_i X_t + U_i h_{t-1} + V_i c_{t-1})^j$。
- **预处理与归一化** [pdf:p4 Eq. (9)–(13)]：$X_t^j=X_o^j\;(t<5)$ 或 $[x_{t-4}^j,\dots,x_t^j]\;(t\ge 5)$，$X_t=[X_t^1,\dots,X_t^n]^T$；$Y_t^j=\frac{1}{5}\sum_{i=0}^{4}Y_{t-i}^j$，$Y_t=[Y_t^1,\dots,Y_t^n]^T$；$Z_t^j=(x_t^j-\mu_t^j)/\sigma_t^j$。

### 仿真配置与参数表（含 Fig. 7 原图补提值）

| 维度 | 配置 / 参数 | 证据 |
| :--- | :--- | :--- |
| 平台 | MATLAB/Simulink 开关模型；MATLAB Deep Learning Toolbox | [pdf:p1 Abstract] [pdf:p5 Sec. IV] |
| 额定与控制 | $f_s=10\text{ kHz}$（SPWM），$V_i=48\text{ V}$，$V_{\text{ref}}=24\text{ V}$，下垂增益 $0.1$，电流限幅 $\pm 10\text{ A}$，含 PI、PID 环节 | [pdf:p5 Table I, Fig. 7] |
| 主电路元件 | 输入侧 $0.1\;\Omega$、$30\;\mu\text{H}$、并联 $100\;\mu\text{F}$；同步上下管（$G,G\_\text{not}$）；输出侧 $0.01\;\Omega$、$200\;\mu\text{H}$、并联 $200\;\mu\text{F}$ | [pdf:p5 Fig. 7] |
| 端口与数据 | 输入 $V_i,I_o$、输出 $V_o,I_i$；5 步序列窗口、5 步输出均值；15% 验证集 | [pdf:p4 Sec. III] [pdf:p5 Sec. IV] |
| 基线对照 | Switching Model 真值对比 FF-ANN、VRNN、LSTM；同数据与同隐藏层神经元数（数值未报告） | [pdf:p5 Sec. IV] [pdf:p6 Sec. V] |

### 波形定性对比（原文无量化误差表）

| 工况与波形 | FF-ANN | VRNN | LSTM | 证据 |
| :--- | :--- | :--- | :--- | :--- |
| 熟悉工况 $V_o,I_i$（`0–0.06 s`） | 稳态贴合真值 | 稳态贴合，暂态跃变差 | 稳态与暂态贴合真值 | [pdf:p5 Fig. 8–9] |
| 新工况 $V_o,I_i$（`0–0.1 s`） | `0.06 s` 后稳态偏离（$V_o$ 偏低） | 稳态跟随真值，暂态差 | 稳态与暂态均跟随 | [pdf:p5 Fig. 10–11] |
| `0.06 s` 新工况 $I_i$ 放大（`0.057–0.065 s`） | 漏掉阻尼振荡且新稳态持续偏置 | 新稳态回归，暂态呈滞后平滑上升、漏掉振荡峰谷 | 跟踪新稳态与主振荡相位；首峰略低于真值且后续振荡幅值衰减 | [pdf:p5 Fig. 12] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产 | 核心呈现内容 | 建议直看原页图的场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | 首页、Abstract、Sec. I | 作者单位、ISBN 脚标、大信号建模动机与文献综述 | 核对元数据与传统建模分类 |
| [pdf:p2] | Sec. I 续、Sec. II-A–B、Fig. 1–3 | 多胞体加权图（Fig. 1）、FF-ANN（Fig. 2）、RNN 展开（Fig. 3） | 查看多胞体与基础神经网络框图 |
| [pdf:p3] | Sec. II-C–D、Eq. (1)–(6)、Fig. 4–5 | VRNN 展开（Fig. 4）、LSTM 四门结构（Fig. 5）与 Eq. (1)–(6) | 文本层乱码，核对 Eq. (1)–(6) 与门控连线必看 |
| [pdf:p4] | Sec. II-D 续、Sec. III、Eq. (7)–(13)、Fig. 6 | 遗忘/输入门 Eq. (7)–(8)、序列与 Z-score Eq. (9)–(13)、网络框图（Fig. 6） | 文本层乱码，核对 Eq. (7)–(13) 与五层结构必看 |
| [pdf:p5] | Sec. IV、Table I、Fig. 7–12 | Buck 电路与下垂控制（Fig. 7）、Table I、熟悉/新工况及放大波形（Fig. 8–12） | 核对 Fig. 7 独有阻感容与控制环、Fig. 12 振荡细节及 `0.06 s`/`600 ms` 差异必看 |
| [pdf:p6] | Sec. V、References [1]–[21] | 网络规模折衷结论；21 篇参考文献 | 追查 [9]–[15] 黑箱基线或 [16]–[21] RNN/LSTM 文献 |
