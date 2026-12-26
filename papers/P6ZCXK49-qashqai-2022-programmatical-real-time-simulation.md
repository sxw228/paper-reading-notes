# A Programmatical Method for Real-time Simulation of Black-box LSTM-based Models of Power Electronic Converters in Hypersim

**作者**：Pouria Qashqai, Rawad Zgheib, Kamal Al-Haddad
**出处**：2022 IEEE 1st Industrial Electronics Society Annual On-Line Conference (ONCON)
**年份**：2022
**DOI**：10.1109/oncon56984.2022.10126710
**Zotero key**：P6ZCXK49
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：商用电力电子变换器（PEC）多缺数据手册，需靠端口量测建黑箱模型；相对多胞型、FF-ANN 及易梯度消失的 RNN，LSTM 借记忆与遗忘门可建模非线性时变 PEC 的大小信号动态 [pdf:p1 Abstract, Sec. I] [pdf:p2 Sec. II]。OPAL-RT Hypersim 支持导入 Simulink 模型，但 MATLAB R2021a 的 `Stateful Predict` 模块不兼容 Hypersim 且因非专用代码开销大；既有基础模块手工重建法仅面向分类且需人工搭图填参 [pdf:p1–p2 Sec. I, Sec. III-A]。
- **两阶段程序化转换与部署**：
  1. **框图自动生成**：沿用前期回归黑箱 DNN（输入 → 标准化 → LSTM → 全连接 → 回归输出）[pdf:p2 Fig. 1]。初始化步长 $T_s$、序列长度 $S_L$ 与预热时长 $W_t = S_L \times T_s$ 后，调用 `add_block`/`add_line` 生成四级链路：`inputBlock` → `buffer`（`Data_stack`）→ `Warmup` → `Network` [pdf:p2–p3 Sec. III-B1, Eq. (5), Fig. 3]。`Warmup` 对比时钟与 `Warmup time`（`u > 0`），预热期输出初值 `Init`，期满切通缓冲信号 [pdf:p3 Fig. 5]；`Network` 用增益、加法、3 个 Sigmoid、2 个 `tanh`、2 个单位延迟环、3 个逐元素乘法及全连接增益/偏置展开单层 LSTM 回归模型（无分类层）[pdf:p3 Sec. III-B2, Fig. 4]。
  2. **缓冲脚本与参数提取**：按输入数 $n$ 自动生成 `Data_stack` 移位变量 `save_input1..n` [pdf:p3 Fig. 6]；从预训练 `net` 第 2 层（LSTM）与第 3 层（全连接）提取权重和偏置，按 `NumHiddenUnits` 切分为 `i/f/g/o` 四门参数，并设末步选择向量 `Last_result` [pdf:p3 Fig. 7]。
  3. **Hypersim 导入**：由 `hyperlink.tlc` 与 `hyperlink.grt.tlc` 编译导出 C 代码、二进制及 `*.def` 文件，经 Hypersim 的 Simulink 工具箱导入执行实时仿真 [pdf:p4 Sec. IV]。
- **验证边界、原文出入与未报告项**：
  - **已验证范围**：仅验证单台双环闭环（外环 `PI(z)` + 限幅 + 内环 `PID(z)` + PWM）带时变电阻负载的同步 DC/DC Buck 变换器，在 Simulink 离线与 Win10 PC 端 Hypersim 实时下的波形跟踪 [pdf:p4 Sec. IV, Fig. 8–11] [pdf:p5 Fig. 12]。
  - **实现与图文注记**：Fig. 7 固定索引 `net.Layers(2,1)/(3,1)`（单 LSTM + 单全连接），Fig. 6 示例窗长为 5，未实测多层 LSTM 或 GRU [pdf:p3 Fig. 6–7]。手工方案在 p1 引为 [19]、p2 引为 [23]（`HyunkiShin/LSTM2Simulink`）[pdf:p1–p2 Sec. I, Sec. III-A]；p2 Eq. (1)–(4) 仅列精简式且 (2)(4) 右端一致，而 p3 Fig. 4/7 实际实现四门结构 [pdf:p2 Eq. (1)–(4)] [pdf:p3 Fig. 4, Fig. 7]；p4 正文称 Fig. 10 为等效电路、Fig. 11 为其波形，实际 Fig. 10 为 Simulink 等效模型波形，Fig. 11–12 为 Hypersim 实时波形 [pdf:p4 Sec. IV, Fig. 10–11] [pdf:p5 Fig. 12]。
  - **原文未报告项**：`NumHiddenUnits`、两路输入物理量、$\mu/\sigma$ 嵌入方式、数据集与训练超参数、定量误差指标（RMSE/MAE）、Hypersim 单步耗时与超步统计、实时目标硬件测试及与 `Stateful Predict` 实测耗时对比 [pdf:p2–p5]。

## 2. 关键公式、实验配置与核心量化表

- **公式与参数切片**：
  - 标准化：$(X_t^k - \mu)/\sigma$ [pdf:p2 Fig. 1]；预热时长：$W_t = S_L \times T_s$ [pdf:p3 Eq. (5)]。
  - 原文 Eq. (1)–(4)（照录）：$h_t = o_t \tanh(c_t)$、$o_t = \sigma(W_o [X_t, h_{t-1}] + B_o)$、$\tilde{h}_t = \tilde{o}_t \tanh(\tilde{c}_t)$、$\tilde{o}_t = \sigma(W_o [X_t, h_{t-1}] + B_o)$；注 $h_t, o_t$ 为输出、$\tilde{c}_t$ 为隐态，未单列其余门与单元态式 [pdf:p2 Eq. (1)–(4)]。
  - 权重切片（记 $H=\text{NumHiddenUnits}$）：`LSTM_W`/`LSTM_R`/`LSTM_b` 按行等分 4 段对应 `i`（`1:H`）、`f`（`H+1:2H`）、`g`（`2H+1:3H`）、`o`（`3H+1:4H`）；`Last_result` 仅末元为 1、余为 0 [pdf:p3 Fig. 7]。

### 算例配置与平台参数表

| 类别 | 项目 | 原文数值 / 规格 | 证据 |
|---|---|---|---|
| Buck 仿真 | 步长 / 输入 / 参考输出 / 开关频率 | 50 µs / 100 V / 48 V / 10 kHz | [pdf:p4 Table I] |
| Buck 元件 | $R_1, L_1, C_1$ / $R_2, L_2, C_2$ | 0.1 Ω, 30 µH, 100 µF / 0.01 Ω, 200 µH, 200 µF | [pdf:p4 Table I] |
| 等效模型 | 输入数 / 窗长 / `Init` / 层级 | 2 路 / $S_L=5$ / `[2x5]` / 单 LSTM + 单 FC | [pdf:p3 Fig. 3–7] |
| 编译与平台 | 编译库与接口 / 宿主机 | `hyperlink.tlc`, `hyperlink.grt.tlc`, `*.def`；Win10、SSD、Xeon E3-1225 V6 3.3 GHz、16 GB DDR5 2400 MHz | [pdf:p4 Sec. IV] |

### 仿真与实时验证观测表

| 图号与阶段 | 观测变量与坐标范围 | 原文结论与量化披露 | 证据 |
|---|---|---|---|
| Fig. 9（MATLAB `predict`） | $V_{\text{out}}, V_{\text{out}}^*$ 与 $I_{\text{in}}, I_{\text{in}}^*$；0–3 Epoch（5 s/Epoch） | 与详细开关模型几乎一致；未报误差值 | [pdf:p4 Fig. 9] |
| Fig. 10（Simulink 等效） | $V_{\text{out}}, V_{\text{out}}^*$（0–80 V）；$I_{\text{in}}, I_{\text{in}}^*$（-30–30 A）；0–15 s | 复现稳态与阶跃动态；未报偏差值 | [pdf:p4 Fig. 10] |
| Fig. 11（Hypersim 10 ms） | `UCM1 Out1`（47.6–48.6 V）、`Out2`（12.65–12.95 A）；0–0.1 s | 稳态平滑跟踪；未报步长耗时与超步 | [pdf:p4 Fig. 11] |
| Fig. 12（Hypersim 1 s） | `UCM1 Out1`（45–51 V）、`Out2`（0–25 A）；0–5 s（主刻度 0.5 s） | 跟踪多段负载切换；未报实时误差值 | [pdf:p5 Fig. 12] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产编号与章节 | 核心内容与视觉资产 | 建议直看原页图的场景 |
|---|---|---|---|
| p1 | Abstract, Sec. I [pdf:p1 Abstract, Sec. I] | 题名、ÉTS/IREQ 作者、ONCON 2022 页眉与 DOI；PEC 建模分类与兼容痛点 | 核对出处、作者或引言 [12][18][19][22] 引用 |
| p2 | Sec. II–III, Eq. (1)–(4), Fig. 1–2 [pdf:p2 Eq. (1)–(4), Fig. 1–2] | 印刷版 Eq. (1)–(4)（文本层缺符号）；Fig. 1 标准化+DNN；Fig. 2 [23] 手工框图 | 核实 Eq. (1)–(4) 符号或 Fig. 1–2 结构 |
| p3 | Eq. (5), Sec. III-B, Fig. 3–7 [pdf:p3 Eq. (5), Fig. 3–7] | Eq. (5)；Fig. 3–5 顶层/四门/`Warm-up` 框图；位图源码 Fig. 6–7（文本层缺失） | 核查自动搭图、四门连接、窗长 5 与切片索引 |
| p4 | Sec. IV, Fig. 8–11, Table I [pdf:p4 Table I, Fig. 8–11] | Fig. 8 Buck 电路；Table I 10 项参数；`hyperlink` 链路与 PC；Fig. 9–11 波形 | 检查双环电路、波形或 Fig. 10/11 引用出入 |
| p5 | Fig. 12, Sec. V, References [pdf:p5 Fig. 12, Sec. V, References] | Fig. 12 Hypersim 0–5 s 负载切换波形；Sec. V 结论；25 篇参考文献 | 检查长窗动态波形或追查 [12][18][23] 题录 |
