# Black-Box Modelling of a DC-DC Buck Converter Based on a Recurrent Neural Network

**作者**：Gabriel Rojas-Dueñas, Jordi-Roger Riba, Khaled Kahalerras, Manuel Moreno-Eguilaz, Akash Kadechkar, Alvaro Gomez-Pau
**出处**：2020 IEEE International Conference on Industrial Technology (ICIT)（据 DOI 确认；源 PDF 首页仅印 IEEE 版权占位符，未印会议全称）
**年份**：2020
**DOI**：10.1109/icit45562.2020.9067098
**Zotero key**：9DBTAXC4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：制造商常不公开变换器拓扑与元件参数，用户（预测性维护、能量预测）仅能测得端口电压电流 [pdf:p1–p2 Sec. I]。论文提出递归非线性自回归外生输入神经网络（NARX-RNN）黑箱辨识与筛选算法，复现未知拓扑 DC-DC Buck 在新负载下的稳态与暂态行为 [pdf:p1 Sec. I]。引言对比白/灰/黑箱及 ARMAX/NARMAX、G-参数、Wiener-Hammerstein、多胞体模型，指出现有线性法不适用且部分黑箱法在泛化或复杂度上受限 [pdf:p1 Sec. I]。
- **端口划分与架构**：按外部激励重构黑箱 I/O——外生输入 u(t) 为输入电压 V_in(t)（电源控）与输出电流 I_out(t)（负载控）；输出 ŷ(t) 为输入电流 I_in(t) 与输出电压 V_out(t) [pdf:p2 Sec. II-A]。网络含延迟单元（TD）输入层、单隐藏层（Sigmoid+偏置）与 2 节点输出层（+偏置）[pdf:p2 Fig. 2]、[pdf:p4 Fig. 6]。
- **开环转闭环训练**：
  1. 采多负载跃变等步长序列（连续时间仿真经插值定步长）[pdf:p3 Sec. III]、[pdf:p4 Sec. IV]；实测波形先做尺寸缩放与低通滤波以减点数并防噪声过拟合 [pdf:p5 Sec. V]。
  2. 先开环（串联）用真实历史输出反馈，经 Levenberg-Marquardt (LM) 按 RMSE 更新权重（LM 逐轮算雅可比与海森矩阵，大规模开销大）[pdf:p2 Sec. II, Fig. 1a]、[pdf:p3 Fig. 3]；转闭环（并联）改用预测历史输出反馈重训以脱离先验目标，经闭环训练与新负载仿真两道 Error<δ 筛选，合格者存权重与配置 [pdf:p2 Sec. II, Fig. 1b]、[pdf:p3 Fig. 3]。
  3. 固定延迟，网格扫描隐藏神经元、实验数与训练比 x%（验证与测试各 (100−x)/2%），按新负载 RMSE 择优 [pdf:p3 Sec. III]、[pdf:p4 Sec. IV, Table II]。
- **验证边界与规律**：仅验单一非同步 Buck（TI TPS40200EVM-002），仿真（R_Load≤15.8 Ω）与实验（0–15 Ω）均限 CCM [pdf:p3 Table I]、[pdf:p4 Sec. IV]、[pdf:p5 Sec. V]，未验 DCM、大幅 V_in 外部阶跃或其他拓扑 [pdf:p6 Sec. VI]。仿真 176 组开环全达标但闭环仅 3.98%（7/176）保持 RMSE<10⁻³；神经元 >10 误差恶化，实验数 <140 或 >230 因欠/过拟合劣化，训练比与数据量耦合无单一规律 [pdf:p4 Sec. IV]。波形对比中 I_in 稳态与暂态几无偏差；V_out 均值与纹波幅值吻合，稳态波形略异且负载跃变响应略快 [pdf:p5 Sec. IV, Fig. 7–Fig. 8]。
- **未报告与核对项**：未报告仿真重采样显式步长（仅知单次 0.2 s 及测试每条 200 万点 [pdf:p3–p4 Sec. IV]）、实验低通滤波器参数与降采样倍率 [pdf:p5 Sec. V]、δ 统一值 [pdf:p3 Fig. 3]、H(s) 系数及 Table I 中 R_s,R_cc 在 Fig. 4 位置 [pdf:p3 Fig. 4, Table I]、输出层激活、归一化方式、RMSE 量纲、推理耗时及基线定量对比 [pdf:p1–p6]。核对：仿真最优（10 神经元，50% 训练比）与实验最优（8 神经元，70% 训练比）原文均印 RMSE=2.15×10⁻⁴ [pdf:p4 Sec. IV]、[pdf:p6 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

- **NARX-RNN 方程** [pdf:p2 Eq. (1)–(2)]：开环 $\hat{y}(t)=f_N[y(t-1),\dots,y(t-n_a),u(t-1),\dots,u(t-n_k)]$；闭环 $\hat{y}(t)=f_N[\hat{y}(t-1),\dots,\hat{y}(t-n_a),u(t-1),\dots,u(t-n_k)]$，y/ŷ 为真实/预测输出，u 为输入，n_a,n_k 为输出/输入延迟（注：Fig. 1b、Fig. 2 下支图注误印输出延迟为 n_k）[pdf:p2 Eq. (1)–(2), Fig. 1–Fig. 2]。
- **网络延迟与控制环**：据 Fig. 6，输入层 8 节点为 V_in(t−1..t−2)、I_out(t−1..t−2)、I_in(t−2..t−1)、V_out(t−2..t−1)（n_a=n_k=2），隐藏层 Sigmoid（仿真 10 / 实验 8 节点）+偏置，输出层 2 节点+偏置 [pdf:p4 Fig. 6]、[pdf:p6 Sec. V]。控制环传递函数 $H(s)=(1+b_1 s)/(a_1 s+a_2 s^2)$（系数未报告）[pdf:p3 Fig. 4]。
- **Buck 参数（TPS40200EVM-002，Table I）**[pdf:p3 Fig. 4, Table I]：L=33 μH，R_L=60 mΩ，C₁=20 μF，R_c1=65 mΩ，C₂=440 μF，R_c2=300 mΩ，C_in=28.47 μF，R_cin=100 mΩ，L_in=0.3018 μH，R_in=434.9 mΩ，R_s=40 mΩ，R_cc=5273.7 Ω，V_out=3.3 V，f_sw=197 kHz；仿真 V_in=19 V [pdf:p3 Sec. IV]。
- **仿真与网格** [pdf:p3–p4 Sec. IV, Table II]：Simulink（Simscape Electrical）连续时间仿真后定步长插值，单次 0.2 s，变电阻随机加载（R_Load≤15.8 Ω 保 CCM），500 组训练候选+10 组测试（每组 200 万点；稳态 1.204 Ω，暂态 1.204→0.791 Ω）[pdf:p4 Sec. IV, Fig. 7–Fig. 8]。上限：1000 epochs、3 h、最小误差 10⁻⁷、验证失败上限 6；网格：神经元 {5–10,14,20,30}、实验数 {100,120,140,150,160,180,200,210,220,230,240,250}、训练比 {40,45,50,60,65,70,75,80,85,90,100}%；共训 176 组，Xeon E5-1650 v2 @ 3.5 GHz 耗时 4 天（均 ~45 min/网）。
- **实验台与采测** [pdf:p5 Sec. V, Fig. 9]：TPS40200EVM-002 板，BK Precision 9205 电源；Arduino 切投 8 并联电阻（30×2,25×2,18.7×2,8,4 Ω，256 档，CCM 0–15 Ω）；Tektronix MDO3024 示波器（200 MHz, 2.5 GS/s；Fig. 9b 屏显 40.0 μs/div、250 MS/s、100k 点，CH1 50.0 mV、CH2 500 mA、CH3 100 mV、CH4 1.00 A），配 2×TCP0030A 电流探头（0.001–20 A, 120 MHz）与 2×TPP0250 电压探头（250 MHz）；共采 500 组跃变（250 训练+250 测试）。

| 验证阶段 | 配置 / 样本 | 核心定量结果 | 证据 |
| :--- | :--- | :--- | :--- |
| 仿真开环 | 176 组网格 | 176/176（100%）RMSE<10⁻⁴ | [pdf:p4 Sec. IV] |
| 仿真闭环 | 176 组网格 | 7/176（3.98%）RMSE<10⁻³ | [pdf:p4 Sec. IV] |
| 仿真最优 | 10 神经元，200 实验，50% 训练比（10 工况） | RMSE=2.15×10⁻⁴ | [pdf:p4 Sec. IV, Fig. 6] |
| 实验最优 | 8 神经元，200 实验，70% 训练比（250 测试） | RMSE=2.15×10⁻⁴ | [pdf:p6 Sec. V] |
| 实验 I_in | 250 组测试（Table III） | 均值 R²=0.9876，min=0.9464，max=0.9967 | [pdf:p6 Table III, Fig. 11a] |
| 实验 V_out | 250 组测试（Table III） | 均值 R²=0.9815，min=0.9322，max=0.9938 | [pdf:p6 Table III, Fig. 11b] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产定位 | 内容与直看要点 |
| :--- | :--- | :--- |
| [pdf:p1] | 首页、Abstract、Sec. I | 题名、六作者双行三列排布、版权占位符、黑箱综述 |
| [pdf:p2] | Sec. II、Eq. (1)–(2)、Fig. 1–2 | 开/闭环方程框图、延迟结构、LM 与端口划分；核对公式符号及 Fig. 1b/2 下标印误 |
| [pdf:p3] | Sec. III–IV、Fig. 3–4、Table I | 筛选流程图、含寄生与控制环 Buck 原理图、参数表；核对 Error<δ 分支与 H(s) |
| [pdf:p4] | Sec. IV、Fig. 5–6、Fig. 7a、Table II | 四路波形、网格表、8-10-2 结构、稳态 I_in；核对 RMSE 指数（10⁻⁴）与延迟节点 |
| [pdf:p5] | Sec. IV–V、Fig. 7b、Fig. 8–9 | 稳态 V_out、跃变对比、实验台与示波器图；查纹波差异及 Fig. 9b 采样底栏 |
| [pdf:p6] | Sec. V–VI、Fig. 10–11、Table III、Ref. [1]–[3] | 实验对比、250 组 R² 表与散点图；必看原图补齐缺失 Table III 表头与 RMSE 指数（10⁻⁴） |
| [pdf:p7] | References [3]（续）–[12] | 纯参考文献页；追溯引文时查阅 |
