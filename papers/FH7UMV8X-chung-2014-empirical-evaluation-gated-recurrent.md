# Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling

**作者**：Junyoung Chung, Caglar Gulcehre, KyungHyun Cho, Yoshua Bengio
**出处**：arXiv 预印本（arXiv:1412.3555v1 [cs.NE]）
**年份**：2014
**DOI**：10.48550/arxiv.1412.3555
**Zotero key**：FH7UMV8X
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：生成式循环神经网络（RNN）常因梯度消失（多数情况）或爆炸（少见但破坏大）及长程依赖梯度随序列长度指数衰减，难以捕捉长程依赖 [pdf:p2 Sec. 2]。本文在近似等参数量下对比传统 $\tanh$、长短期记忆（LSTM）与门控循环单元（GRU），将 GRU 实证从机器翻译扩展至复调音乐与原始语音信号建模 [pdf:p1–p2 Sec. 1–2]、[pdf:p5 Sec. 3.3]。

**单元机制与对比**：
- **$\tanh$-RNN**：每步由仿射变换与 $\tanh$ 直接覆写隐状态，无门控结构 [pdf:p2 Eq. (2)]、[pdf:p4 Sec. 3.3]。
- **LSTM-RNN**：沿用 Graves [2013]，维护独立记忆单元 $c_t^j$，由遗忘门 $f_t^j$ 与输入门 $i_t^j$ 加法更新记忆，输出门 $o_t^j$ 调控 $\tanh(c_t^j)$ 暴露比例，三门均带对角阵记忆窥视孔连接 [pdf:p3 Fig. 1(a), Sec. 3.1]。
- **GRU-RNN**：无独立记忆单元，经更新门 $z_t^j$ 线性插值旧状态与候选激活并完整暴露状态，重置门 $r_t^j \to 0$ 时忽略先前状态；按 Bahdanau et al. [2014] 将 $r_t$ 置于 $U$ 内侧，预实验确认与 Cho et al. [2014] 原式性能相当 [pdf:p3 Fig. 1(b)]、[pdf:p4 Sec. 3.2, Footnote 1]。
- **共性与差异**：二者均含加法更新（Eq. (4)–(5)），便于长期保存特征并在门控趋近 1 时形成跨步梯度捷径 [pdf:p4–p5 Sec. 3.3]。差异：① LSTM 用输出门控制暴露，GRU 全暴露；② LSTM 的 $f_t, i_t$ 独立但不单独门控流入 $\tilde{c}_t$ 的 $h_{t-1}$，GRU 用 $r_t$ 门控流入 $\tilde{h}_t$ 的 $h_{t-1}$ 而新旧状态权重由 $z_t$ 绑定 [pdf:p5 Sec. 3.3]。

**精确边界与未报告项**：
- **结论与规模边界**：门控单元收敛与测试性能均优于 $\tanh$-RNN（语音任务差距尤甚），但无法断定 LSTM 与 GRU 孰优，选型依赖数据集与任务；作者定位为初步研究，未对单门控组件做消融 [pdf:p6–p8 Sec. 5–6]。为防过拟合刻意控制为小容量模型（音乐 ~20k、语音 ~169k 参数），未测试深层堆叠或大模型 [pdf:p6 Sec. 4.2, Table 1]。
- **数据边界**：正文两处写“three polyphonic music datasets”[pdf:p1 Sec. 1]、[pdf:p5 Sec. 4.1]，但实际列出并评测 4 个音乐集 [pdf:p5 Sec. 4.1]、[pdf:p6 Table 2]；Ubisoft A/B 为内部未公开数据集 [pdf:p5 Sec. 4.1]。
- **原文未报告项**：具体 CPU/GPU 型号（仅提 CPU/挂钟时间、Theano/Pylearn2 及 Calcul Québec/Compute Canada 致谢）、隐层层数显式说明、公式偏置项、batch 大小、RMSProp 衰减/平滑超参、初始化分布、最终选中学习率、早停判据、随机种子与方差、数据划分条数、Ubisoft 采样率/预测滑动步长/GMM 协方差形式及 JSB Chorales 与 Piano-midi 学习曲线 [pdf:p3–p8 Sec. 3–6]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：自回归分解 $p(x_1,\dots,x_T)=\prod_{t=1}^{T} p(x_t \mid x_1,\dots,x_{t-1})$，目标为最大化训练集平均序列对数似然 $\max_{\theta}\frac{1}{N}\sum_{n=1}^{N}\sum_{t=1}^{T_n}\log p(x_t^n \mid x_1^n,\dots,x_{t-1}^n;\theta)$ [pdf:p2 Eq. (3)]、[pdf:p5 Sec. 4.1]。
- **$\tanh$-RNN**：$h_0=0$，$h_t=g(Wx_t+Uh_{t-1})$（$g=\tanh$）[pdf:p2 Eq. (1)–(2)]。
- **LSTM**：$c_t^j=f_t^j c_{t-1}^j+i_t^j \tilde{c}_t^j$，$\tilde{c}_t^j=\tanh(W_c x_t+U_c h_{t-1})^j$，$h_t^j=o_t^j\tanh(c_t^j)$；$f_t^j=\sigma(W_f x_t+U_f h_{t-1}+V_f c_{t-1})^j$，$i_t^j=\sigma(W_i x_t+U_i h_{t-1}+V_i c_{t-1})^j$，$o_t^j=\sigma(W_o x_t+U_o h_{t-1}+V_o c_t)^j$（$\sigma$ 为 logistic sigmoid，$V_f,V_i,V_o$ 为对角阵）[pdf:p3 Eq. (4), Sec. 3.1]。
- **GRU**：$h_t^j=(1-z_t^j)h_{t-1}^j+z_t^j\tilde{h}_t^j$，$\tilde{h}_t^j=\tanh(Wx_t+U(r_t\odot h_{t-1}))^j$，$z_t^j=\sigma(W_z x_t+U_z h_{t-1})^j$，$r_t^j=\sigma(W_r x_t+U_r h_{t-1})^j$（Cho et al. 原式为 $\tanh(Wx_t+r_t\odot(Uh_{t-1}))^j$）[pdf:p4 Eq. (5), Sec. 3.2, Footnote 1]。

**实验配置（Table 1）**：
- **音乐（4 集）**：Nottingham（93 维）、JSB Chorales（96 维）、MuseData（105 维）、Piano-midi（108 维）二值向量，sigmoid 输出；单元/参数量：LSTM 36（$\approx 19.8\times 10^3$）、GRU 46（$\approx 20.2\times 10^3$）、$\tanh$ 100（$\approx 20.1\times 10^3$）[pdf:p5 Sec. 4.1]、[pdf:p6 Table 1]。
- **语音（2 集）**：Ubisoft 一维原始音频，每步输 20 点预测后 10 点，20 分量 GMM 输出；Ubisoft A 含 7,230 条长 500 序列，Ubisoft B 含 800 条长 8,000 序列；规模：LSTM 195（$\approx 169.1\times 10^3$）、GRU 227（$\approx 168.9\times 10^3$）、$\tanh$ 400（$\approx 168.4\times 10^3$）[pdf:p5 Sec. 4.1]、[pdf:p6 Table 1]。
- **训练策略**：RMSProp；权重噪声标准差 0.075；梯度范数超 1 重缩放到 1；学习率从 $\mathcal{U}(-12,-6)$ 对数均匀采 10 候选按验证集择优；验证集早停；代码见 `github.com/jych/librnn` [pdf:p5 Footnote 3]、[pdf:p6 Sec. 4.2]。

**核心量化结果（Table 2：训练 / 测试平均负对数概率，越低越好；加粗为原文测试最优）**[pdf:p6 Table 2]：

| 数据集 | tanh-RNN (train / test) | GRU-RNN (train / test) | LSTM-RNN (train / test) |
|---|---|---|---|
| Nottingham（音乐） | 3.22 / **3.13** | 2.79 / 3.23 | 3.08 / 3.20 |
| JSB Chorales（音乐） | 8.82 / 9.10 | 6.94 / **8.54** | 8.15 / 8.67 |
| MuseData（音乐） | 5.64 / 6.23 | 5.06 / **5.99** | 5.18 / 6.23 |
| Piano-midi（音乐） | 5.64 / 9.03 | 4.93 / **8.82** | 6.49 / 9.03 |
| Ubisoft A（语音，长 500） | 6.29 / 6.44 | 2.31 / 3.59 | 1.44 / **2.70** |
| Ubisoft B（语音，长 8,000） | 7.61 / 7.62 | 0.38 / **0.88** | 0.80 / 1.26 |

**学习曲线要点（Figs. 2–3）**：Nottingham 与 MuseData 上 GRU 按 epoch 与挂钟时间收敛均更快 [pdf:p6–p7 Sec. 5, Fig. 2]；Ubisoft A/B 上 $\tanh$-RNN 单步耗时最短但进展极微并停滞于高位，Ubisoft A 为 LSTM 最优，长序列 Ubisoft B 为 GRU 在同 epoch 与挂钟时间下均优于 LSTM [pdf:p7 Sec. 5]、[pdf:p8 Fig. 3]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与定位 | 核心事实与视觉资产 | 建议直看原页场景 |
|---|---|---|
| [pdf:p1 Abstract, Sec. 1] | 完整题录、单位、arXiv:1412.3555v1（11 Dec 2014）戳记、动机与摘要 | 核对署名、机构与预印本版本 |
| [pdf:p2 Sec. 2, Eq. (1)–(3)] | 生成式 RNN 递推与序列分解式、梯度消失/爆炸背景与两类缓解路径 | 核对传统 RNN 符号与概率公式 |
| [pdf:p3 Fig. 1, Sec. 3.1] | LSTM 与 GRU 门控对比图 Fig. 1(a)–(b)；LSTM Eq. (4) 及窥视孔门控式 | 核对 Fig. 1 连线及 $V_f,V_i,V_o$ 下标 |
| [pdf:p4 Sec. 3.2–3.3] | GRU Eq. (5)、更新/重置门、Footnote 1 变体差异与加法更新共性 | 核查本文 GRU 与原版 Cho et al. 差异 |
| [pdf:p5 Sec. 3.3, Sec. 4.1] | 梯度捷径与单元差异；似然目标、4 音乐集维度、Ubisoft 规格与代码注脚 | 核对目标函数、数据规格与代码链接 |
| [pdf:p6 Sec. 4.2, Table 1–2] | 等参数规模 Table 1、6 数据集训练/测试平均负对数概率表 Table 2 与超参 | 复核 Table 1 参数量与 Table 2 加粗最优值 |
| [pdf:p7 Sec. 5–6, Fig. 2] | Nottingham 与 MuseData 按 epoch（0–500）及挂钟时间对数 NLL 曲线 | 查验音乐集收敛速率、验证曲线与量级 |
| [pdf:p8 Fig. 3, Sec. 6] | Ubisoft A/B 按 epoch（0–800+）及挂钟时间对数 NLL 曲线；局限与致谢 | 核对语音集挂钟耗时差与最终泛化差距 |
| [pdf:p9 References] | 全文 20 条参考文献（Hochreiter 1991/1997、Graves 2011–2013 等） | 追溯 LSTM/GRU 变体与优化基线出处 |
