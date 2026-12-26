# Temporal Convolutional Networks: A Unified Approach to Action Segmentation

**作者**：Colin Lea, René Vidal, Austin Reiter, and Gregory D. Hager
**出处**：ECCV 2016 Workshops, Part III, LNCS 9915, pp. 47–54（Springer）
**年份**：2016
**DOI**：10.1007/978-3-319-49409-8_7
**Zotero key**：THZ43DMB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与动机**：动作分割需同步切分动作时间边界并分类 [pdf:p1 Sec. 1]。传统两阶段范式解耦底层短时特征（IDT、ST-CNN）与高层时序模型（CRF、RNN/LSTM/GRU），需维护两套模型且阶段间易损信息；CRF 多仅建模相邻转移，LSTM 难训练且在部分视频基准上实测记忆仅约 4 s [pdf:p1–p2 Abstract, Sec. 1]。借鉴语义分割编码-解码器（SegNet [1]），本文提出统一时间卷积网络（TCN），分层捕获低、中、高时间尺度模式 [pdf:p1–p2 Sec. 1]。
- **方法机制**：
  - **多模态输入**：逐帧输入 $X_t \in \mathbb{R}^{F_0}$ 可取传感器信号或各数据集单独训练的空间 CNN [8] 第一全连接层特征 [pdf:p2 Sec. 2]、[pdf:p4–p5 Sec. 2–3]。视频空间 CNN 用 5 帧拼接 $[I_t, I_{t-d}-I_t, I_{t+d}-I_t, I_{t-2d}-I_t, I_{t+2d}-I_t]$（$d=0.5\text{ s}$）替代 MHI，入 TCN 前按步做通道归一化以抗光照波动 [pdf:p4 Sec. 2]。
  - **编码-解码器**：编码器共 $L$ 层，逐层执行“1D 卷积（Leaky ReLU）→ 宽度 2 的 1D 最大池化（$T_l=\frac{1}{2}T_{l-1}$）→ 通道归一化”，对输入填充使输出同长 $T$ [pdf:p3–p4 Fig. 1, Eq. (1)–(2), Footnote 1]。解码器以逐项重复两次的时间上采样替池化，按“上采样 → 1D 卷积 → 通道归一化”复原至 $T$，经线性层与 softmax 输出 $C$ 类概率 [pdf:p3–p4 Fig. 1, Eq. (3)]。曾试跳跃连接及其他卷积/归一化，综合不及本结构（未附消融表）[pdf:p4 Sec. 2]。
- **验证边界与未报告项**：
  - **范围与局限**：在 3 个公开数据集（视频与传感器）上做离线整段分割验证（Eq. (1) 索引 $t+d-t'$ 与视频差分均含未来帧）[pdf:p3–p6 Fig. 1, Eq. (1), Sec. 2–4]。作者称激活可视化显示部分层学到时间偏移且无 RNN/CRF 仍减过分割，但未附激活图 [pdf:p5 Sec. 4]。TCN 在 50 Salads 视频 Edit、GTEA 用户 2 Acc 与 JIGSAWS 传感 Acc 非最高；GTEA 用户 1–3 CV 低于 [16] 且同超参方差高 [pdf:p6 Table 1, Sec. 4]。更多对比留待后续版本 [pdf:p6 Conclusion]。
  - **原文未报告**：Leaky ReLU 斜率、填充策略、ADAM 学习率、批大小、轮数、参数量/FLOPs、推理时延、解码器各层通道排布（Eq. (3) 权重写作 $U\in\mathbb{R}^{C\times F_0}$）、JIGSAWS/GTEA 的 $d$ 与帧率、GTEA 方差值及 Titan X 精确耗时 [pdf:p3–p6 Sec. 2–4]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**（核对源页图 [pdf:p3–p4 Sec. 2]）：
  - 编码器第 $l$ 层卷积 [pdf:p3 Eq. (1)]：$\hat{E}^{(l)}_{i,t}=f(b^{(l)}_i+\sum_{t'=1}^{d}\langle W^{(l)}_{i,t',\cdot},E^{(l-1)}_{\cdot,t+d-t'}\rangle)$，$W^{(l)}\in\mathbb{R}^{F_l\times d\times F_{l-1}}$，$b^{(l)}\in\mathbb{R}^{F_l}$，$E^{(l-1)}\in\mathbb{R}^{F_{l-1}\times T_{l-1}}$，$f$ 为 Leaky ReLU，真值 $y_t\in\{1,\dots,C\}$（原文印作 $1<t\le T$）。
  - 通道归一化 [pdf:p4 Eq. (2)]：$E^{(l)}_t=\frac{1}{m+\epsilon}\hat{E}^{(l)}_t$，$m=\max_i\hat{E}^{(l)}_{i,t}$，$\epsilon=10^{-5}$。
  - 逐帧概率 [pdf:p4 Eq. (3)]：$\hat{Y}_t=\mathrm{softmax}(UD^{(1)}_t+c)$，$\hat{Y}_t\in[0,1]^C$，$U\in\mathbb{R}^{C\times F_0}$，$c\in\mathbb{R}^C$。
- **实现与实验**：$L=3$，$F_l=\{32,64,96\}$；$d$ 取训练集最短类平均段长（50 Salads 为 $10\text{ s}$）；交叉熵 + SGD/ADAM，Keras/TensorFlow，Nvidia Titan X [pdf:p4 Sec. 2]、[pdf:p6 Sec. 4]。① **50 Salads** [18]：50 段（5–10 min，约 30 动作），视频 + 10 物体加速度计绝对值 [9]，eval（10 类）5 折 CV（重算 [9] 对齐 [14]，另配 64 隐态 LSTM）及 17 类中粒度；② **JIGSAWS** [5]：缝合 39 段（8 用户 × 约 5 次，约 20 动作，10 类），LOUO，视频 + 末端运动学（位置/速度/夹持角）；③ **GTEA** [4]：28 段头戴厨房视频（4 用户 × 7 活动，约 1 min，约 30 动作，11 类 [3]），LOUO（Table 1 报用户 2 对齐 [3,16]，正文另报用户 1–3 CV）[pdf:p4–p6 Sec. 3–4]。指标为帧准确率 Acc（%）、分段编辑分 Edit（折叠如 `AAABBA->ABA` 后算 Levenshtein 距离并归一至 0–100）及 17 类 IoU=0.1/0.5 的 mAP [pdf:p5–p6 Sec. 3–4]。
- **Table 1 主结果**（[pdf:p6 Table 1]，加粗为同子表最优；VGG/IDT 无时序供消融；[9] 按 [14] 重算；50S=50 Salads eval，JIG=JIGSAWS 缝合）：

|基准/模态|方法|Edit|Acc|
|---|---|---:|---:|
|50S 传感|LC-SC-CRF [9]|50.2|77.8|
||LSTM|54.5|73.3|
||TCN|**65.6**|**82.0**|
|50S 视频|VGG [8]|7.6|38.3|
||IDT [8]|16.8|54.3|
||Seg-ST-CNN [8]|**62.0**|72.0|
||Spatial CNN|28.4|68.6|
||ST-CNN|55.5|74.2|
||TCN|61.1|**74.4**|
|GTEA 视频|Hand-crafted [3]|—|47.7|
||EgoNet [16]|—|57.6|
||TDD [16]|—|59.5|
||EgoNet+TDD [16]|—|**68.5**|
||Spatial CNN|36.6|56.1|
||ST-CNN|53.4|64.5|
||TCN|**58.8**|66.1|
|JIG 传感|LSTM [2]|75.3|80.5|
||LC-SC-CRF [9]|76.8|**83.4**|
||Bidir LSTM [2]|81.1|83.3|
||SD-SDL [17]|83.3|78.6|
||TCN|**85.8**|79.6|
|JIG 视觉|MsM-CRF [19]|—|71.7|
||IDT [8]|8.5|53.9|
||VGG [8]|24.3|45.9|
||Seg-ST-CNN [8]|66.6|74.7|
||Spatial CNN|37.7|74.0|
||ST-CNN|68.0|77.7|
||TCN|**83.1**|**81.4**|

- **补充结果** [pdf:p6 Sec. 4, Footnote 2]：① 50 Salads 17 类（按 [14] 预测重算）：[14] 为 Acc 54.2%、Edit 44.8%、mAP@0.1 0.379、mAP@0.5 0.229；TCN 为 59.7%、47.3%、0.579、0.378。② GTEA 用户 1–3 CV：TCN 62.5% vs. [16] 64.4%。③ Titan X 训练：TCN 每折约分钟级，RNN-LSTM 约小时级。

## 3. 视觉与证据地图（逐页回查索引）

|物理页与资产|核心内容|直看原页图场景|
|---|---|---|
|[pdf:p1 Abstract, Sec. 1]|首页题录（LNCS 9915 pp. 47–54, DOI）、两阶段痛点与 TCN 思路|核验题录、通讯标记与 DOI 下划线|
|[pdf:p2 Prior Work, Sec. 2]|RNN/LSTM（4 s 记忆 [15]）、CRF 及 FCN [11]/SegNet [1] 脉络|核查与 SegNet、ST-CNN 及 RNN/CRF 关系|
|[pdf:p3 Fig. 1, Eq. (1)]|彩色编码-解码框图（$0\dots T\to T/2^L\to T$ 与预测条）；1D 卷积与填充脚注 1|必看：核对 Fig. 1 尺度/顺序与缺求和号的 Eq. (1)|
|[pdf:p4 Eq. (2)–(3), Sec. 2–3]|归一化/softmax 式；未采纳变体；$L=3,F_l=\{32,64,96\},d=10\text{ s}$ 及 5 帧差分 CNN|核对 Eq. (2)–(3) 符号（$U\in\mathbb{R}^{C\times F_0},\epsilon=\text{1E-5}$）|
|[pdf:p5 Sec. 3–4, Metrics]|三数据集规模/模态/划分、Acc/Edit 定义；时间偏移与过分割定性讨论|核查数据集划分与重跑对齐口径|
|[pdf:p6 Table 1, Conclusion]|五组子表 Edit/Acc 与表注；17 类 mAP、GTEA 方差、Titan X 训练耗时|必看：核对并排三子表归属与加粗最优项|
|[pdf:p7–p8 References]|p7 列文献 [1]–[18]，p8 列 [19]–[21]，全篇无附录与额外图表|回溯基线与数据集原始出处|
