# Neural Network Based Digital Twin of Three-Phase Inverter

**作者**：Yaofeng Liang, Hanchen Ge, and Zhicong Huang
**出处**：2025 IEEE International Symposium on Circuits and Systems (ISCAS)
**年份**：2025
**DOI**：10.1109/iscas56072.2025.11043219
**Zotero key**：XP9GCKMD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高功率变换器在海上风电、高海拔光伏等恶劣环境下易老化，离线监测与附加传感器增加时延和成本；现有解析开关模型数字孪生（DT，含 PSO/GA 辨识与开关函数简化）在多开关系统上迭代求解隐式非线性 DAE 计算开销大，难部署于低算力微机，而常规黑盒神经网络（NN）泛化受限 [pdf:p1 Sec. I]。本文探索基于 NN 构建三相并网逆变器 DT 的可行性 [pdf:p1 Abstract, Sec. I]。

**三层架构与机制** [pdf:p2 Sec. II, Fig. 1–2]：
1. **物理层**：4 MW 三相并网逆变器（电网电压定向控制与 LVRT [8]），经滤波器、升压变压器与 PI 型集电线路接入非理想电网。
2. **数据交互层**：采集输入功率 $P_{in}$ 与并网点三相电压 $V_{pcc}$ 传给 DT，假设传输零时延、零畸变 [pdf:p2 Sec. II-2]、[pdf:p3 Sec. III-4]。
3. **数字模型层**：沿用前作 [9] 神经常微分方程思路，全连接 NN 接收上一状态、当前输入及时间编码 $t^*$，输出状态导数近似并经数值积分推进下一状态，以 NN 前向传播替代隐式非线性电路方程迭代求解 [pdf:p1 Sec. I]、[pdf:p2 Sec. II-3, Fig. 2]。

**实现与部署**：因高功率实物故障试验危险，物理模型在 MATLAB/Simulink（Simscape Electrical Specialized Power System Library）搭建 [pdf:p2 Sec. III]。采集 $P_{in}, V_{pcc}$ 阶跃轨迹训练 NN，部署时将 NN 输出电流接可控电流源，与物理模型同置 Simulink 仿真共用理想信号 [pdf:p3 Sec. III, Fig. 3]。

**精确边界、原文差异与未报告项**：
- **验证范围**：均为 Simulink 离线仿真，无实物、实时仿真器或嵌入式微机实测 [pdf:p2 Sec. III]、[pdf:p3–p4 Sec. IV]。仅测三相短路故障（触发 crowbar）与阶跃功率波动两工况；提速在独立仿真且 DT 步长放大 100 倍下测得 [pdf:p3–p4 Sec. IV]。
- **原文差异**：摘要与引言称 physics-informed NN，第 III-3 节仅列 MSE 损失未见物理残差项 [pdf:p1 Abstract, Sec. I]、[pdf:p3 Sec. III-3]；实现写 TensorFlow，训练写 PyTorch [pdf:p3 Sec. III-2–III-3]；正文称 L 滤波器而 Table I 另列滤波电容 [pdf:p2 Sec. II-1]、[pdf:p3 Table I]；Table I 将 `0.1245 H` 印为 `Grid Resistance`，Fig. 4–5 无功 $Q$ 纵轴单位印为 `W` [pdf:p3 Table I]、[pdf:p4 Fig. 4–5]。
- **未报告项**：$t^*$ 表达式与 9 维输入排列；数据集时长、样本量、划分与阶跃幅值范围；leaky-ReLU 负斜率、训练轮次、训练耗时与推理端积分算法；crowbar 参数与阈值；CPU 型号、绝对墙钟耗时与单步时长；Fig. 4–5 误差数值统计（MAE、RMSE 或最大误差）[pdf:p2–p4]。

## 2. 关键公式、实验配置与核心量化表

**核心公式（据 Fig. 2 页图核对）** [pdf:p2 Fig. 2]：
- 解析模型：$\dot{x} = g(x, u, t_1)$，$\Delta x = \int_{t_1}^{t_2} g(t)\,dt$，$x(t_2) = x(t_1) + \Delta x$。
- NN 模型：$\dot{x} = f_{\text{NN}}([x, u, t_1^*], \theta)$，$\Delta x = \int_{t_1}^{t_2} f_{\text{NN}}\,dt$，$x(t_2) = x(t_1) + \Delta x$。
- 变量：输出状态 $x$ 为滤波电流 $i_{a\_twin}, i_{b\_twin}, i_{c\_twin}$ 与直流电压 $V_{dc\_twin}$；输入 $u$ 为 $P_{in}, V_{pcc}$；$t_1^*$ 为时间编码偏置；$\theta$ 为网络权重；损失为 MSE [pdf:p2 Sec. II-3, Fig. 2]、[pdf:p3 Sec. III-1, III-3]。

**物理系统电气参数** [pdf:p2 Sec. II-1]、[pdf:p3 Table I]：

| 子系统 | 参数与原文数值 |
|---|---|
| 三相逆变器（4 MW） | IGBT Snubber R=1e-5 Ω、C=inf；Ron=1e-3 Ω；滤波电感 5e-4 H（寄生电阻 5e-4 Ω）、电容 1.2e-4 F；Cdc=0.04 F；开关频率 5 kHz |
| PI 型输电线路 | 0.6 km（50 Hz）；正/零序 R: 0.01273 / 0.3864 Ω/km；L: 9.337e-4 / 4.1264e-3 H/km；C: 12.74e-9 / 7.751e-9 F/km |
| 单元变压器 | Delta / Y；10 MVA，50 Hz；线电压 1.14 kV / 636.4 V |
| 非理想电网 | 电阻 8 Ω；0.1245 H（原表印为 Grid Resistance）；37 kV，50 Hz |

**训练配置与仿真结果** [pdf:p3–p4 Sec. III–IV]：

| 项目 | 原文配置与量化结果 |
|---|---|
| 网络与训练 | 全连接 `[9, 64, 64, 4]` + leaky-ReLU；RTX 3080；Adam（lr=0.005）、Dopri45、batch=128、MSE（实现写 TensorFlow，训练写 PyTorch；epochs 未报告）[pdf:p3 Sec. III-2–III-3] |
| 数据激励 | Pin 与三相 Vpcc 每 0.5 s 阶跃变化（幅值与样本量未报告）[pdf:p3 Sec. III-1] |
| 步长与提速 | 物理模型 2e-6 s，DT 2e-4 s（降采样 100 倍）；独立仿真下 DT 至少快 50 倍（绝对耗时未报告）[pdf:p3–p4 Sec. IV-A] |
| 故障（Fig. 4） | Vdc(0)=2000 V，t=2 s 三相短路 0.15 s；横轴 1.8–3 s，左轴 Vdc 2000–2400 V、P -5–5 MW、Q -2–6×10⁶ W，右轴 AbsError 刻度至 150 V、4 MW、4×10⁶ W；无误差数值表 [pdf:p3–p4 Sec. IV-A, Fig. 4] |
| 功率波动（Fig. 5） | 稳态后每 0.5 s 阶跃改变 Pref；横轴 0.5–3 s，左轴 Vdc 1800–2100 V、P 1–4 MW、Q -10×10⁵–0+ W，右轴 AbsError 刻度至 40 V、3×10⁵ W、3×10⁵ W；无误差数值表 [pdf:p4 Sec. IV-B, Fig. 5] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与图/表/公式 | 页面核心内容 | 建议直看源 PDF 页图的场景 |
|---|---|---|---|
| p1 | 题名、Abstract、Sec. I | 变流器 DT 动机、解析与常规 NN 局限、physics-informed NN 定位与 2025 ISCAS 边栏 [pdf:p1] | 核对作者署名、单位资助、摘要原话及会议信息 |
| p2 | Fig. 1–2、Sec. II、Sec. III 开头 | 三层拓扑（4 MW 逆变器、升压变、PI 线、故障点）；NN 与解析积分框图及公式 [pdf:p2] | 核查 Vpcc 采样点、故障点位置及文本乱码的 Fig. 2 公式 |
| p3 | Table I、Sec. III、Fig. 3、Sec. IV-A | 四组电气参数；数据与训练配置；Simulink 双模型框图（Fig. 3）；故障与双步长设定 [pdf:p3] | 核查 Table I 印刷细节及 Fig. 3 端口（未外显变压器与 Vdc_twin） |
| p4 | Sec. IV、Fig. 4–5、Sec. V、Refs | “至少 50 倍”提速；故障（Fig. 4）与功率阶跃（Fig. 5）双轴波形及 AbsError；结论与引文 [1]–[9] [pdf:p4] | 目视核查暂态/阶跃 AbsError 尖峰、右轴刻度与纵轴单位印刷 |
