# Review and Outlook on Power Converters Exploiting Artificial Neural Networks: Recent Advances and Perspectives

**作者**：Valeria Boscaino, Gianpaolo Vitale, Riccardo Rizzo
**出处**：IEEE Access, Vol. 13（Topical Review）
**年份**：2025
**DOI**：10.1109/access.2025.3635893
**Zotero key**：HKEFMNJS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：29 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **综述范围**：梳理 **2020–2025 S1**（IEEEXplore、ScienceDirect、Springer）**87 篇**精选文献（5 篇综述 [1]–[4][8] + 82 篇专题，共 105 条引文），聚焦 Buck/Boost（CCM 为主，占引文约 40%）、隔离双向 DAB/TAB（SPS/DPS/TPS）与逆变器（VSI、MMC、CHB、T 型）[pdf:p1–p6 Sec. I–II]。
- **七类架构与四大主题**（ANN 原理置补充材料，正文分 CNN/GNN/LSTM/MLP/NARX/PINN/RNN 与其他）[pdf:p3 Sec. I-C]、[pdf:p5 Fig. 3]：
  1. **黑箱建模（23 篇）**：凭端口波形复现稳态与暂态，含纯数据驱动（NARX/LSTM/GRU/WCNN/迁移/零知识，涉 CCM/DCM 与 PCC）、PINN（架构嵌入 PA-RNN、损失惩罚 PL-PINN）及 GNN（电路转图分类与预测）[pdf:p6–p11 Sec. III]。
  2. **参数辨识（16 篇）**：含双 ANN 解耦/GA-ANN/容差设计、PINN（隐式 Runge-Kutta、数字孪生、DCM 多 PINN）、VSI $dq$ 阻抗与稳定域辨识及 MMC 电容电压观测、阻抗迁移与 WCNN 电容/ESR 估计 [pdf:p9 Sec. IV]、[pdf:p11–p16 Sec. IV]。
  3. **控制技术（32 篇）**：含 PID 复刻/自整定（RNN/GA-BPPID/模糊 BP-NN）、DAB/TAB 调制优化（ANN+PSO+FIS/RL-ANN/迁移/PA-RNN，替代离散 LUT）、扰动观测/通用变换器/下垂/软启动及 VSI/CHB/MMC 的 MPC 代理与 PINN 控制 [pdf:p15–p21 Sec. V]。
  4. **可靠性（11 篇）**：区分软故障（老化）与硬故障（系统级以开路为主），含 NASA IGBT 寿命预测（PI-LSTM/CNN-LSTM）、交错 Boost 功率路由延寿，及 VSI/T 型/CHB 开路诊断（ADALINE+双 ANN/TCN/混合与 PECN）[pdf:p19–p24 Sec. VI]。
- **边界与空白**：MLP 最多（37/82，控制 23）；LSTM/NARX/GNN 仅见黑箱，RNN 仅见控制；NARX 较 LSTM 更利并行硬件而增长，PINN 因深度与物理嵌入复杂仅少数部署于 dSPACE [pdf:p3 Sec. I-C]、[pdf:p24–p25 Fig. 13]。综述确认两项空白：**多电平黑箱建模**与**IBDC 可靠性**尚无实例 [pdf:p9 Sec. III-D]、[pdf:p23 Sec. VI-C]、[pdf:p25 Fig. 14]。黑箱无实时部署；实时测试限于数十 kHz 变换器，高频宽禁带与加速器研究不足；指标不统一，仅约 1/3 黑箱报训练时间、1/3 控制报执行时间、1/2 可靠性报检测时间 [pdf:p3 Sec. I-B]、[pdf:p19 Sec. V-D]、[pdf:p25–p26 Sec. VII–VIII]。

## 2. 关键公式、实验配置与核心量化表

- **口径与生态**：正文无编号公式（基础见补充材料）[pdf:p3 Sec. I-C]。表 1–4 `m×n` 指 $n$ 隐层各 $m$ 神经元、`m-n` 指级联隐层 [pdf:p10 Table 1]；可复现性分高/中/低 [pdf:p8–p9 Sec. III-D]；控制效率定义“神经元处理时间 = 执行时间 / 总隐层神经元数”[pdf:p19 Sec. V-D]；RUL 嵌入 $\text{RUL}(t=0)=1$ 与单调递减，延寿更换阈值为累积损伤 $>20\%$ [pdf:p21–p22 Sec. VI-A]；主要电气量含 $V_{\text{in}}, L, C, r_L, r_C, R_o$ 及 VSI $V_d, V_q, I_d, I_q$ [pdf:p4–p6 Figs. 5–7]、[pdf:p13 Sec. IV-B]。87 篇按年（2020–2025 S1）为 4/14/11/25/23/10 [pdf:p5 Fig. 2]；高产出处 TPEL(18)、TIE(13)、APEC(8)、JESTPE(7)、ECCE(6)、IECON(6) [pdf:p4 Fig. 1]。软件以 MATLAB/Simulink 主导（辅 PyTorch/TensorFlow/LTSpice/PSIM），优化器多用 Adam/LM；实时平台控制见 MCU/dSPACE/FPGA，辨识偏 FPGA/dSPACE，可靠性见 dSPACE/TI MCU [pdf:p11 Fig. 8]、[pdf:p16 Fig. 9]、[pdf:p21 Fig. 10]、[pdf:p24 Fig. 12]。

**表 2-1：82 篇分主题架构分布（自 Fig. 3 [pdf:p5 Fig. 3]）**

| 主题 | CNN | GNN | LSTM | MLP | NARX | PINN | RNN | 他 | 合计 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 黑箱 | 1 | 5 | 4 | 2 | 6 | 3 | 0 | 2 | 23 |
| 控制 | 0 | 0 | 0 | 23 | 0 | 3 | 2 | 4 | 32 |
| 辨识 | 1 | 0 | 0 | 8 | 0 | 6 | 0 | 1 | 16 |
| 可靠性 | 3 | 0 | 0 | 4 | 0 | 2 | 0 | 2 | 11 |
| **合计** | **5** | **5** | **4** | **37** | **6** | **14** | **2** | **9** | **82** |

**表 2-2：四大主题定量基准（补提自嵌入图片表 Tables 1–4 [pdf:p10 Table 1]、[pdf:p15 Table 2]、[pdf:p20 Table 3]、[pdf:p23 Table 4]）**

| 主题 | 规模与样本 | 时间与硬件 | 精度与极值 |
|---|---|---|---|
| 黑箱（20 篇） | 隐层 10（[18]）–143-160-89（[35]，文述最坏 500 [pdf:p9 Sec. III-D]） | 训练 294 s（[24]）–8500 s（[25]）、137 min（[35]）、45 min×176（[18]）；无实时部署 | GNN 分类 100%/97.37%（[31][33]）；PA-RNN [26] MAE 0.160/0.139 A（降 78.6% 及 57.2%–77.9% [pdf:p8 Sec. III-B]）；NARX [17] RMSE 2.46%/0.65%；WCNN [20] 0.0093/0.0077 |
| 辨识（15 篇） | MLP 2–40（[51] 128）、1k–5k 样本（[52] 9k）；PINN 50×4–50×6、200–1080 样本 | 实测少，见 FPGA（[40][50]）、dSPACE（[47]）；表 2 未列执行时间 | 干净误差 0.017%（[45]）、0.2%（[41]），含噪 [41] 单参数 48.8%（聚合 6% [pdf:p12 Sec. IV-A]）；VSI/MMC <1%（[37][47][50]）；DCM <4%（[44]）；LC 表 15%/文 14.7%（[46]） |
| 控制（28 篇） | MLP 23/PINN 3/RNN 2；隐层 3（[80]）–128-32（[59]） | 多 <40 μs：最快 1.1 μs（[75] dSPACE）与 1.12 μs/225 $T_{\text{clk}}$（[72] FPGA，效率最优），<11 μs（[81] 模块数无关 [pdf:p18 Sec. V-C]），最慢 248.809 μs（[83]） | 8 篇 THD <5%（0.64% [83]–<5% [85]）；调制降 RMS 电流 20%/降损 30–40%（[64]）、轻载提效 29.4%（[63]）；PINN 98.76%（[77][84]）。注：表 3 [62]/[88] 与正文互换 [pdf:p17–p18 Sec. V] |
| 可靠性（10 篇） | CNN 3/MLP 3/PINN 2/他 2；隐层 5–90；NASA 4 器件 >400 循环 | 检测 0.5–2 ms（[96][99]）、1.5 ms（[98]）、0.625 ms（[97] 表，文 3 ms [pdf:p22 Sec. VI-B]）；[94] 22 μs；dSPACE/TI MCU | 诊断 88.73%（[105]）–99.5%（[94] 220 工况），PECN 98%（[98]），TCN 96.1%（[95]）；PI-LSTM [92] MSE $4.35\times 10^{-3}$，域外较 RNN/LSTM 降 50%/14% [pdf:p21–p22 Sec. VI-A] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与内容 | 直看场景 |
|---|---|---|
| [pdf:p1–p3 Sec. I] | 刊头、符号表、综述对比、87 篇口径与 7 类 ANN | 核题录、缩写与分类 |
| [pdf:p4–p5 Figs. 1–3] | **Figs. 1–3** 出版物、年度与架构×主题矩阵 | 查期刊与 82 篇计数 |
| [pdf:p6 Figs. 4–7] | **Figs. 4–7** 分类树与 Buck/Boost/DAB/VSI 电路 | 查层级与寄生标注 |
| [pdf:p7–p9 Sec. III] | 纯数据/PINN/GNN 黑箱综述与评述 | 核 PA-RNN 与 GNN |
| [pdf:p10 Table 1] | **Table 1** 黑箱 20 篇表（**嵌入图片**） | **必看**：文本缺失 |
| [pdf:p11–p14 Fig. 8, Sec. IV] | **Fig. 8** 旭日图；器件/VSI/MMC 辨识 | 查软件与噪声敏感度 |
| [pdf:p15 Table 2] | **Table 2** 辨识 15 篇表（**嵌入图片**） | **必看**：文本缺失 |
| [pdf:p16–p19 Fig. 9, Sec. V] | **Fig. 9** 旭日图；调制、MPC 与小结 | 查平台、CHB 与 THD |
| [pdf:p20 Table 3] | **Table 3** 控制 28 篇表（**嵌入图片**） | **必看**：核 [62]/[88] |
| [pdf:p21–p22 Figs. 10–11] | **Figs. 10–11** 控制旭日/风险图；RUL/诊断 | 查平台与 20%/22 μs |
| [pdf:p23 Table 4] | **Table 4** 可靠性 10 篇表（**嵌入图片**） | **必看**：核 [97] |
| [pdf:p24–p25 Figs. 12–14] | **Figs. 12–14** 旭日图、年度饼图与空白矩阵 | **必看**：两类空白 |
| [pdf:p26 Sec. VII–VIII] | 高频/加速器展望、结论、Refs [1]–[19] | 核结论与高频展望 |
| [pdf:p27–p29 Refs] | References [20]–[105] 及作者简介 | 溯文献 DOI 与履历 |
