# A Deep Learning-Based Modeling of a 270 V-to-28 V DC-DC Converter Used in More Electric Aircrafts

**作者**：Gabriel Rojas-Dueñas, Jordi-Roger Riba, Manuel Moreno-Eguilaz
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 1, pp. 509–518
**年份**：2022
**DOI**：10.1109/TPEL.2021.3098468
**Zotero key**：CTE2V4RE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向多电飞机（MEA）270 V-to-28 V 隔离稳压降压变流器，在拓扑、参数与控制环路未知（保护厂商机密）下建立离线时域黑箱模型，在恒功率负载（CPL）及 CCM/DCM 下复现稳态纹波与负载投切瞬态 [pdf:p1 Abstract, Sec. I]、[pdf:p2 Sec. I–II]、[pdf:p5 Sec. III-A]。
- **方法机制**：
  - **端量回归与网络**：仅用时域端测量，以 $V_{in},I_{out}$ 为输入、$I_{in},V_{out}$ 为输出，免去频-时域转换与持续激励 [pdf:p2 Sec. I]、[pdf:p3 Sec. II-A]。采用四层架构（序列输入 → 单层 LSTM → 全连接 → 回归输出），支持变长序列 [pdf:p2 Sec. I]、[pdf:p3–p4 Sec. II-B, Fig. 3–4]。
  - **两阶段超参寻优**：用 Adam 优化器；先做 LR 范围测试（每候选 50 epoch，线性增 LR 至发散，$LR_{\min}=LR_{\max}/10$）定界，再用高斯过程与 expected improvement per second plus 做贝叶斯优化（BOA）；满足 RMSE $<\delta$ 后重训 $N$ epoch 并测 RMSE/$R^2$ [pdf:p2–p5 Sec. II, Fig. 1, Fig. 5]、[pdf:p7 Sec. IV]。
- **精确边界与未报告项**：
  - **工况与扰动边界**：仅离线验证单台 Vicor 500 W 变流器（DCM $<50$ W）带 8 路 CPL；1512 组数据位于 $V_{in}\in[240,300]$ V、0–150 W（覆盖 DCM 与部分 CCM，未测 150–500 W）[pdf:p6 Table I–II]、[pdf:p7 Fig. 9]。每组固定 $V_{in}$ 仅做负载投切，因电源切换慢于控制环未测输入电压突变 [pdf:p5 Sec. III-A]。
  - **切换偏差**：测试集 102 例 CCM→DCM 切换中 7 例（6.86%）现瞬态超调误差（如 $I_{meas}=0.19$ A 对 $I_{est}=0.276$ A），不影响稳态与响应时间 [pdf:p8–p9 Sec. IV, Fig. 16]。
  - **声称与未报告项**：作者声称训练后计算负担低、易嵌入电气仿真并可推广至其他设备 [pdf:p1 Abstract]、[pdf:p2 Sec. I]、[pdf:p9 Sec. V]；正文仅报单台离线精度与训练总耗时，未报闭环联仿或单步推理耗时 [pdf:p6–p9 Sec. IV]。原文未报告采样率 $f_s$、序列点数、预处理公式、1000 组中训练/验证比例、$\delta$、Table IV 的 RMSE 单位及耗时是否含 LR/BOA；正文称选 5 项超参但正文与 Table III 仅列 4 项 [pdf:p3–p4 Sec. II-A, II-C]、[pdf:p6–p7 Table III–IV]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - LSTM 单元 [pdf:p4 Eq. (1)–(6)]：$I_t=\sigma(W_i x_t+R_i h_{t-1}+b_i)$，$F_t=\sigma(W_f x_t+R_f h_{t-1}+b_f)$，$O_t=\sigma(W_o x_t+R_o h_{t-1}+b_o)$，$G_t=\tanh(W_g x_t+R_g h_{t-1}+b_g)$，$c_t=F_t\cdot c_{t-1}+I_t\cdot G_t$，$h_t=O_t\cdot\tanh(c_t)$。
  - 输出与 BOA [pdf:p4 Eq. (7)]、[pdf:p5 Eq. (8)]：$y_t=W_{fc} h_t+b_{fc}$；$x^*=\arg\max_{x\in X} f(x)$。$x_t=(V_{in},I_{out})$，$y_t=(I_{in},V_{out})$，$I_t/F_t/O_t$ 为三门，$c_t/h_t$ 为记忆/隐状态，$W,R,b,W_{fc},b_{fc}$ 为权重偏置，$f(x)$ 为高斯过程代理 [pdf:p3–p5 Sec. II-A–C]。
- **硬件与实验配置**：
  - **主变流器 Vicor DCM3714xD2K31E0yzz** [pdf:p6 Table I]：输入 160–420 V，输出 28 V，最大 500 W，DCM $<50$ W（<10% 额定），$f_{sw}=700$ kHz，峰值效率 93.7%。
  - **8 路并联 CPL（4 类各 2 台，串晶体管与电阻）** [pdf:p5–p6 Fig. 7, Table II]：Buck（TI TPS40200EVM-002，3.3 V/8.25 W/200 kHz）、Buck-Boost（Vicor PI3741-01-EVAL1，48 V/150 W/750 kHz）、Forward（Maxim MAX17599，5 V/40 W/350 kHz）、Flyback（TI LM5161PWPBKEVM，12 V/12 W/300 kHz）。
  - **采集与训练**：50 Hz 整流 240–300 Vdc（仪器列含 BK Precision 9205）；Tektronix MDO3024（200 MHz，2.5 GS/s）、TCP0030A（0.001–20 A，120 MHz）×2、THDP200×2；Python 控 MCU 采 1512 组（1000 训练/验证，512 测试）[pdf:p6 Sec. III-B–C, Fig. 7–8]。MATLAB Deep Learning Toolbox + RTX 2080 Super；BOA 30 组×80 epoch，终训 300 epoch（验证频 15）[pdf:p7 Sec. IV]。
  - **BOA 超参范围与最优值** [pdf:p7 Table III]：神经元 5–100 → `96`；LR 由 LR 测试定界 → `0.01415`；GDF 0.8–0.99 → `0.9799`；L2 1e-10–1e-2 → `9.06e-7`。
  - **基线与典型工况**：对比 NARX-NN [22]、WNN [33]、Polytopic [17]、State-space avg（简单 Buck 传函）[18],[34]、1D CNN（WNN/1D CNN 连续 5 epoch RMSE 升早停）[pdf:p6–p7 Sec. IV]。典型波形：CCM（270 V，94.5 W）、DCM（247 V，22.3 W）、卸载（252 V，116→34.81 W）、加载（288 V，46.08→97.34 W）[pdf:p7–p8 Fig. 11–15]。
- **512 组测试集均值对比（[pdf:p7 Table IV]，原表未标 RMSE 单位）**：

| 方法 | RMSE($I_{in}$) | RMSE($V_{out}$) | $R^2$($I_{in}$) | $R^2$($V_{out}$) | 耗时 |
| --- | --- | --- | --- | --- | --- |
| Proposed (LSTM+BOA) | 0.0185 | 0.0172 | 0.991 | 0.985 | 1718.63 s |
| NARX-NN [22] | 0.0401 | 0.0342 | 0.948 | 0.902 | 117915 s |
| Wavelet NN | 0.0277 | 0.0241 | 0.966 | 0.930 | 842 s |
| Polytopic [17] | 0.0392 | 0.0366 | 0.910 | 0.844 | 427.0 s |
| State-space avg [18],[34] | 0.0547 | 0.0360 | 0.849 | 0.774 | 233.2 s |
| 1D CNN | 0.0295 | 0.0212 | 0.960 | 0.948 | 2607.07 s |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页与资产 | 展示内容与关键证据 | 建议直看原页图场景 |
| --- | --- | --- |
| [pdf:p1 Abstract, Sec. I] | 题录、Clean Sky 资助、黑箱动机与白/灰/黑箱对比 | 核对作者与基金 |
| [pdf:p2 Sec. I–II] | 黑箱综述、六项贡献与方法总述 | 核对贡献原话 |
| [pdf:p3 Fig. 1–2, Sec. II-A–B] | 流程图（Fig. 1）、划分与扰动示意（Fig. 2，~400 V 示意） | 核对 `RMSEmin < δ` 回路 |
| [pdf:p4 Fig. 3–5, Eq. (1)–(7)] | RNN/LSTM（Fig. 3–4）、Eq. (1)–(7)、LR 示意（Fig. 5） | 核对门控与记号 |
| [pdf:p5 Fig. 6, Eq. (8), Sec. III] | Eq. (8)、MEA 架构（Fig. 6）、不测输入突变边界 | 核对黑箱与 CPL 架构 |
| [pdf:p6 Fig. 7–8, Table I–II] | 采集框图（Fig. 7）、实拍（Fig. 8）、嵌入图 Table I/II | **必看**：Table I/II 缺文本；核型号 |
| [pdf:p7 Fig. 9–11, Table III–IV] | 0–150 W 散点（Fig. 9）、LR 曲线（Fig. 10）、嵌入图 Table III/IV、CCM（Fig. 11） | **必看**：Table III/IV 缺文本；核纹波 |
| [pdf:p8 Fig. 12–16, Sec. IV] | DCM（Fig. 12）、卸/加载（Fig. 13–15）、512 组散点（Fig. 16） | 直看纹波/超调与离群点 |
| [pdf:p9 Sec. IV–V, Refs 1–35] | CCM→DCM 7/102（6.86%）偏差、结论与 35 篇文献 | 核对偏差统计与基线 |
| [pdf:p10 Author Biographies] | 三位作者简历与照片 | 核查作者背景 |
