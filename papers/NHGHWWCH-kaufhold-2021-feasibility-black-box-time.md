# Feasibility of Black-Box Time Domain Modeling of Single-Phase Photovoltaic Inverters Using Artificial Neural Networks

**作者**：Elias Kaufhold, Simon Grandl, Jan Meyer, Peter Schegner
**出处**：Energies, Vol. 14, No. 8, Art. 2118
**年份**：2021
**DOI**：10.3390/en14082118
**Zotero key**：NHGHWWCH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：低压（LV）配网接入大量 4.6 kW 级单相光伏（PV）逆变器，电流畸变与电网阻抗 $\underline{Z}_g(f)$ 在 2 kHz 以下控制带宽内易引发谐波失稳、谐振与非预期脱网 [pdf:p1–p3 Sec. 1–2, Fig. 1]。商业机软硬件参数（阻容感、开关、PLL/MPPT/反孤岛）不公开，白箱难获取且算力高，灰箱需拓扑先验 [pdf:p2–p3 Sec. 1, Sec. 3.1–3.2]。频域黑箱（Norton 导纳、RLC 拟合）受 Heisenberg–Gabor 下界约束，丢失瞬时相位而难刻画稳态切换，失稳时易遇求解器收敛障碍；现有 Hammerstein–Wiener（HW）时域模型难表征频率耦合且未验证切换 [pdf:p2 Sec. 1] [pdf:p4–p5 Sec. 3.3–3.4]。
- **方法机制**：基于实验室端口电压/电流实测，用监督学习 ANN 按步长 $D=1/f_{smp}$ 递推预测网侧电流 $i_{AC}(k+1)$，无需内部先验 [pdf:p5–p7 Sec. 4–5.1]。对比 DFF、LSTM 与外反馈 NARX 后，因 DFF 精度不足、LSTM 同等训练开销下难复现数据而选定 NARX [pdf:p5–p6 Sec. 4.1] [pdf:p14 Sec. 7.1]；筛选 22 种结构并对比 Momentum、RMSprop、NAG、Adam 与 Nadam [pdf:p6–p7 Sec. 4.2] [pdf:p9–p10 Sec. 5.3–5.4]。数据集将扫频“指纹”扩展为单次 2 s 录波覆盖稳态 1、过零切换与稳态 2 [pdf:p7–p9 Sec. 5.2]。
- **精确边界与假设**：验证限于单台 4.6 kW 商业机、固定 50% 直流功率（2.3 kW）、$\le2$ kHz 频段、畸变至正弦的基波过零切换及开环实测 $u_{AC}$ 输入 [pdf:p7–p8 Sec. 5.1.2–5.2] [pdf:p11–p14 Sec. 5.5–6.3]。扫频固定幅值相位，假定电流响应对畸变幅值/相位线性 [pdf:p8 Sec. 5.2]；非过零点（如峰值）切换会激发 5–55 kHz 高频瞬态，超出 2 kHz 训练范围 [pdf:p13 Sec. 6.1]。闭环 EMT 仿真（如 PowerFactory）、多功率、畸变至畸变切换、谐波失稳与多机交互均为未来工作 [pdf:p13–p15 Sec. 6.2–6.3, Sec. 7.2]。
- **未报告项与印刷出入**：逆变器型号与开关频率、实验/算力硬件、22 组结构表、DFF/LSTM 误差、Nadam 超参数及精确训练耗时（仅称数小时至数天）原文未报告 [pdf:p6–p10 Sec. 4.1–5.4] [pdf:p14 Sec. 6.3]。原页见四处字面出入：① Sec. 4.1 误引 Eq. (2) 为“Equation (4)”[pdf:p5–p6 Sec. 4.1]；② Sec. 5.3 述隐藏层 3–6 且重印“decreasing”，最优却为 2 隐藏层 `281-250-50-1`，Sec. 5.5 印为 `181-250-50-1` [pdf:p9–p10 Sec. 5.3–5.5]；③ Eq. (5) MAE 漏绝对值符 [pdf:p9 Eq. (5)]；④ Fig. 5 图注印“Mean square error”，纵轴与正文为 `MAE in A` [pdf:p9–p10 Sec. 5.4, Fig. 5]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与符号**：① $\sigma_t\sigma_f\ge\frac{1}{4\pi}$ [pdf:p4 Eq. (1)]；② NARX $y(k+1)=f(y(k),y(k-D),\dots,y(k-mD),u_1(k),\dots,u_n(k))$ 与 $D=1/f_{smp}=0.0001\text{ s}$（$f_{smp}=10$ kHz）[pdf:p5–p6 Eq. (2)–(3), Fig. 2]；③ Nadam $\theta_{t+1}=\theta_t-\frac{\eta}{\sqrt{\hat{v}_t}+\epsilon}(\beta_1\hat{m}_t+\frac{(1-\beta_1)g_t}{1-\beta_1^t})$ [pdf:p7 Eq. (4)]；④ $\mathrm{MAE}=\frac{\sum_{r=1}^R(i_{ANN\,r}-i_{0\,r})}{R}$（原文漏绝对值符）[pdf:p9 Eq. (5)]；⑤ $\hat{i}_{err}(f)=|\hat{i}_{AC\,meas}(f)-\hat{i}_{AC\,ANN}(f)|$ [pdf:p12 Eq. (6)]。符号：$x$ 实数、$\underline{x}$ 复数、$\hat{x}$ 幅值、$X$ 有效值/模值、$\boldsymbol{x}$ 列向量、$\mathbf{X}$ 矩阵 [pdf:p15 Nomenclature]。

| 类别 | 实验配置与核心量化事实 | 物理页依据 |
|---|---|---|
| 实验台与采样 | 4.6 kW 单相 PV 逆变器；PV 模拟器 2.3 kW（50%）；电网模拟器 $\le45$ kVA；测 $i_{DC},u_{DC},i_{AC},u_{AC}$（$I>15$ mA、$U>1$ mV 不确定度 $<10\%$）；1 MHz→10 kHz 降采样（Nyquist 5 kHz，无混叠），单组 2 s（20,000 点），batch 1,000 点 | [pdf:p1 Abstract] [pdf:p7–p9 Sec. 5.1.2–5.2] |
| 训练/验证集 | 训练：40 组单频扫频（50 Hz 步进至 2 kHz，幅值 $2\sqrt{2}$ V）；验证：4 组 EN 50160 多频谐波（Fig. 3 示 0–1000 Hz 含 3/5/7/9 至 15–19 次奇次谐波），电压过零点切至正弦 | [pdf:p8 Sec. 5.2, Fig. 3] |
| 网络与优化 | 最优 `281-250-50-1`（输入 $i_{DC}$ 1 + $u_{DC}$ 40 + $u_{AC}$ 120 + $i_{AC}$ 120，$m=120$；隐藏层 250/50 线性；入/出层 `tanh`；Sec. 5.5 印 `181-250-50-1`）；TensorFlow/Keras + MATLAB。25 epochs 剔除 Momentum（失步）与 RMSprop（波动）；NAG 于验证集 4 持续高 MAE（10–20 A），Nadam 50 epochs 最优 | [pdf:p7 Sec. 5.1.1] [pdf:p9–p10 Sec. 5.3–5.5, Fig. 4–5] |
| 稳态与频谱 | 单频 500 Hz 连续预测 0.5 s（25 周期）无漂移；复现 500 Hz（10 次）诱发 $2nf_1$ 频率耦合；全 4 组验证集 0–2000 Hz 幅值误差 $\hat{i}_{err}(f)<110$ mA（最大位于 50 Hz） | [pdf:p11–p12 Sec. 5.5.1, Fig. 6, Fig. 8–9] |
| 切换与耗时 | 单/多频畸变→正弦（约 23 ms 过零切换）三段均吻合（未报过渡区误差）；0.5 s 仿真 ANN 需 30 s，Simulink 白箱约 4 min（约 8× 加速；硬件/求解器未报告） | [pdf:p11 Fig. 7] [pdf:p13–p14 Sec. 5.5.2, Sec. 6.3] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产与内容 | 建议直看原页图场景 |
|---|---|---|
| [pdf:p1–p2 Sec. 1] | 出版信息、摘要、2 kHz 交互背景与 HW/ANN 综述 | 核对元数据与既往黑箱局限 |
| [pdf:p3 Fig. 1] | PV-LV 频域阻抗图（$\underline{I}_{Inv},\underline{Y}_{Inv},\underline{Z}_g,\underline{U}_g$）与白/灰箱 | 核对端口分界及下划线复数 |
| [pdf:p4 Eq. (1)] | Norton/HW 综述、Heisenberg–Gabor 式与 RLC 局限 | 核对频域模型动态缺陷原话 |
| [pdf:p5 Eq. (2)] | 求解器收敛难题、DFF/LSTM/NARX 取舍与 NARX 式 | 查核延迟项与拓扑筛选叙述 |
| [pdf:p6 Fig. 2] | NARX 外反馈延迟图、步长 Eq. (3)、22 组结构与优化器 | 核对反馈链及误引 Eq. (4) |
| [pdf:p7 Eq. (4)] | Nadam 式、过拟合判据、Keras 环境与 45 kVA 实验台 | 核对 Eq. (4) 与 2.3 kW 工况 |
| [pdf:p8 Fig. 3] | 过零切换、40 组扫频与 4 组验证集电压谱 $\hat{u}_{AC}$ | 目视查核 Fig. 3(a)–(d) 谐波 |
| [pdf:p9 Eq. (5)] | 10 kHz 降采样、batch 1000、`281-250-50-1` 与 MAE 式 | 核实 Eq. (5) 漏绝对值与维数 |
| [pdf:p10 Fig. 4–5] | 5 优化器波形、Nadam/NAG 散点与 Sec. 5.5 首段 | 查相移、图注/纵轴差异与 `181` |
| [pdf:p11 Fig. 6–7] | 0.5 s 无漂移稳态（Fig. 6）与过零切换波形（Fig. 7） | 观 Fig. 6 贴合度与 Fig. 7 过渡 |
| [pdf:p12 Fig. 8–9] | 0–2000 Hz 电流谱 $\hat{i}_{AC}$、Eq. (6) 与误差谱 $\hat{i}_{err}$ | 核 Eq. (6) 绝对值、耦合点与误差 |
| [pdf:p13 Sec. 6] | 23 ms 切换分析、2 kHz 边界、5–55 kHz 瞬态与数据扩展 | 核查频率边界与瞬态限制 |
| [pdf:p14 Sec. 7] | EMT 设想、30 s vs. 4 min 对比、总结与未来工作 | 核对加速比条件与开环局限 |
| [pdf:p15–p16 Refs] | PowerFactory 展望、DFG 资助、Nomenclature 与 Refs [1–35] | 直看 p15 符号表及 p16 文献 |
