# Advancing Dynamic Modeling of Grid-Connected PV Inverter Using Bi-LSTM-Based AI Model

**作者**：Sunil Subedi, Yonghao Gui, Yaosuo Xue
**出处**：2025 IEEE Energy Conversion Conference Congress and Exposition (ECCE)
**年份**：2025
**DOI**：10.1109/ecce58356.2025.11260177
**Zotero key**：8DV2KU2R
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大规模电力电子变换器（PEC）与逆变器型电源（IBR）并网增强了电网动态；白盒开关/电磁暂态模型计算开销过大，灰盒模型受限于厂商保密控制、未知参数及可变并网导则定值 [pdf:p1 Sec. I]。既有数据驱动研究多针对单相 DC–DC 变换器或阻抗建模，作者前期工作探讨了 CNN 建模 [pdf:p1 Sec. I]。本文提出双向长短期记忆网络（Bi-LSTM）黑盒方法，仅用并网点（PCC）本地实测电压与电流复现商用光伏（PV）逆变器动态，不暴露厂商保密信息 [pdf:p1 Abstract, Sec. I]。
- **方法机制**：参考对象为带可选 Boost（MPPT）、LCL 滤波器、PLL 与 II 型 PI 电流控制器的三相电压源型并网逆变器 [pdf:p1–p2 Sec. II-A, Fig. 1]（原文 Sec. II-A 误引为 Fig. 2，实际对应 Fig. 1 [pdf:p1 Fig. 1]）。研究显式忽略直流侧动态，未推导解析方程，转而以黑盒序列网络建模 [pdf:p1–p2 Sec. II-A–B]。基于实验室商用跟网型（GFL）光伏逆变器实测数据，在 Python 与 TensorFlow 下经预处理后训练 Bi-LSTM（前后向双层循环捕获时序依赖），以网格搜索调参，并与 LSTM、GRU、Bi-GRU 对比 [pdf:p2–p5 Sec. II-B–III, Fig. 2–Fig. 3]。
- **验证边界与文内表述差异**：
  - **设备与工况边界**：测试台虽含构网型逆变器（GFM 250/125 kVA）、电池模拟器（300/150 kW）、柴发（187.5 kVA，0.8 PF）、负载箱（750 kVA）、非线性负载与感应电机，但试验仅接入单台 GFL 逆变器、PV 模拟器与电网模拟器 [pdf:p2–p3 Sec. III, Fig. 3]。Sec. III 提及相位、电压与频率跳变三类工况 [pdf:p2 Sec. III]，但 8 次事件数据、波形与结论仅含相位与频率跳变，无电压跳变结果 [pdf:p3–p5 Fig. 4–Fig. 6, Sec. III–IV]。
  - **原文内部差异**：(1) GFL 容量在 p2 正文作“125 kV”，Fig. 3 标为“125 kVA” [pdf:p2 Sec. III] [pdf:p3 Fig. 3]；(2) 训练损失在 Sec. II-B 作 MAE（Eq. (8)），Sec. III 作 MSE [pdf:p2 Sec. II-B] [pdf:p5 Sec. III]；(3) 输出层激活在 Eq. (7) 作 $\sigma$，Sec. III 作线性激活 [pdf:p2 Eq. (7)] [pdf:p5 Sec. III]；(4) 训练轮数在 Sec. III 述为 50–100 epochs 配早停，Fig. 7 横轴则绘至 300 epochs [pdf:p5 Sec. III, Fig. 7]。
- **原文未报告项**：逆变器厂商型号、稳态 $P/Q$ 工况与标幺基准值、8 次扰动幅值、FFT 窗长与基频、样本总数 $N$、网格搜索空间与最终批大小/学习率、Eq. (9) 连续回归判定“正确”的误差阈值、15% 测试集独立指标/波形、MAE/MSE 数值、参数量、硬件平台、训练/推理耗时，及双向非因果窗口用于在线闭环仿真的实现机制 [pdf:p2–p5 Sec. II–III]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量定义

LSTM 单元在时刻 $t$ 依据输入 $X_t$、隐状态 $h_{t-1}$ 与细胞状态 $C_{t-1}$ 更新（$\sigma$ 为 Sigmoid，$\odot$ 为逐元素乘，$W, b$ 为权重与偏置）[pdf:p2 Eq. (1)–(7)]：
- 门控与候选态：$i_t = \sigma(W_i[h_{t-1}, X_t] + b_i)$，$f_t = \sigma(W_f[h_{t-1}, X_t] + b_f)$，$o_t = \sigma(W_o[h_{t-1}, X_t] + b_o)$，$g_t = \tanh(W_g[h_{t-1}, X_t] + b_g)$ [pdf:p2 Eq. (1)–(4)]。
- 状态与输出：$C_t = f_t \odot C_{t-1} + i_t \odot g_t$，$h_t = o_t \odot \tanh(C_t)$，$Y_t = \sigma(W_{fc} h_t + b_{fc})$（Sec. III 末层实述为 linear）[pdf:p2 Eq. (5)–(7)] [pdf:p5 Sec. III]。
- 损失与准确率：$J(\theta)(\text{MAE}) = \frac{1}{n}\sum_{i=1}^{n}|y_{\text{true}}^i - y_{\text{pred}}^i|$（Sec. III 另述训练用 MSE）；$\text{Accuracy} = \frac{\text{Number of correct predictions}}{\text{Total number of predictions}}$ [pdf:p2 Eq. (8)–(9)] [pdf:p5 Sec. III]。

### 2.2 实验测试台与模型配置

| 配置项 | 原文规格 | 证据 |
|---|---|---|
| 硬件平台 | 商用 GFL（Fig. 3 标 125 kVA，p2 作 125 kV）+ 150 kW PV 模拟器 + 540 kVA 电网模拟器；PCC 277/480 V（仅 Fig. 3） | [pdf:p2–p3 Sec. III, Fig. 3] |
| 信号预处理 | 点对波经 FFT 提三相幅值/相角；去启动暂态与坏数据；100 倍降采样（0.2 ms $\rightarrow$ 20 ms）；归一化（如 $[0, 1]$） | [pdf:p3–p4 Fig. 3, Sec. III] |
| 数据与张量 | 8 次频/相跳变；70%/15%/15% 划分；输入 $(N, T, 6)$ 含 $(|V_{a,b,c}|, \theta_{V_{a,b,c}})$，输出 $(N, 6)$ 含 $(|I_{a,b,c}|, \theta_{I_{a,b,c}})$，$T$ 示例 50（$N$ 未报） | [pdf:p5 Sec. III] |
| 网络与训练 | Python + TensorFlow（仅 Fig. 3）；单层 64 单元循环层（ReLU）+ Dense(14, ReLU) + Dense(6, Linear)；Adam、batch 32–64、正文 50–100 epochs 早停（Fig. 7 示 0–300） | [pdf:p3 Fig. 3] [pdf:p5 Sec. III, Fig. 7] |

### 2.3 核心量化对照表

原文无正式表格，以下汇总 Sec. III 正文与 Fig. 5–Fig. 7 披露的全部模型指标（“未报告”指原文未提供）：

| 模型 | 报告准确率 | 损失值（MAE/MSE） | 15% 测试集指标 | 计算开销 |
|---|---|---|---|---|
| Bi-LSTM（提出） | > 96%（验证亦 > 96%）[pdf:p5 Sec. III] | 未报告（见 Fig. 7(b)） | 未报告 | 未量化，定性称高于 GRU [pdf:p5 Sec. III] |
| LSTM | 93% [pdf:p5 Sec. III] | 未报告（见 Fig. 7(b)） | 未报告 | 未报告 |
| Bi-GRU | 93% [pdf:p5 Sec. III] | 未报告（见 Fig. 7(b)） | 未报告 | 未量化，定性称参数少于 Bi-LSTM [pdf:p5 Sec. III] |
| GRU | 91% [pdf:p5 Sec. III] | 未报告（见 Fig. 7(b)） | 未报告 | 未报告 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 展示内容与核验要点 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 题名/作者、Abstract、Sec. I–II-A、Fig. 1 | ORNL 作者、IEEE ECCE 2025 页边出处及 DOE 资助；Fig. 1 示并网逆变器典型拓扑（PV、Boost、DC/AC、LCL、PCC、$L_{\text{grid}}$、MPPT、电流控制与同步） | 核对控制/量测变量符号（$v_c, I_i, I_o, i_g, v_g, \omega_g, \theta_g$）或确认 Sec. II-A 错引 Fig. 2 |
| [pdf:p2] | Sec. II-A（续）–II-B、Fig. 2、Eq. (1)–(9)、Sec. III | 忽略直流动态说明；Fig. 2 绘 LSTM 门控与展开的 Bi-LSTM；Eq. (1)–(9) 定义门控、MAE 与 Accuracy；Sec. III 含“125 kV”笔误 | 核对门控符号及 Eq. (7)–(9) 与 p5 训练设置差异 |
| [pdf:p3] | Fig. 3、Fig. 4(a)–(f) | Fig. 3 示测试台接线与全流程，视觉补全正文缺失的 277/480 V、GFL 125 kVA 与 TensorFlow 标识，灰显未接入支路；Fig. 4 绘标尺 0–25 s 以上输入电压幅值/相角 | 核查实际投入支路与 TensorFlow 管线，观察输入相角慢漂与跳变尖峰 |
| [pdf:p4] | Fig. 5–Fig. 6、Sec. III（预处理） | Fig. 5 示训练集三相电流跟踪对比（含 4.0–5.0 s 放大插图）；Fig. 6 示 0–8 s 验证集单次扰动对比；正文给 FFT 与 100 倍降采样 | 无数值误差表，须直看放大插图与 $t=0$ s 边界目视比对模型误差 |
| [pdf:p5] | Sec. III（结果）、Fig. 7、Sec. IV、Refs [1]–[14] | 给 8 次事件、划分比例、张量维度、64-14-6 层宽与四模型准确率；Fig. 7 示 0–300 epochs 验证精度（后期波动）与损失曲线；结论与 14 篇文献 | 核查轮数差异（50–100 vs 0–300）、验证曲线波动或追查 [7][12][14] |
