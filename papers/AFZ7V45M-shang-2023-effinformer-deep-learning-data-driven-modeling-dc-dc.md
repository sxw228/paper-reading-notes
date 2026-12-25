# Effinformer: A Deep-Learning-Based Data-Driven Modeling of DC–DC Bidirectional Converters

**作者**：Qianyi Shang, Fei Xiao, Yaxiang Fan, Wei Kang, Haochen Qin, and Ruitian Wang
**出处**：IEEE Transactions on Instrumentation and Measurement, Vol. 72, 2023, Art. no. 2529013
**年份**：2023
**DOI**：10.1109/tim.2023.3318701
**Zotero key**：AFZ7V45M
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **对象与设定**：针对单移相(SPS)双有源桥(DAB)DC–DC 变流器，解决机理建模依赖内部参数、黑盒辨识需外注激励，以及 RNN/LSTM/WCNN 串行耗时、感受野小、步进误差累积与长时退化问题 [pdf:p1–p3 Sec. I–II]。无内部先验下，以端口 $v_{in},i_o$ 同步预测 $v_o,i_{in}$（元件/占空比可并入，实测仅用端口量与时间）[pdf:p3–p4 Sec. III-A] [pdf:p7 Sec. IV-A]。
- **Effinformer 改进**：基于 Informer 编解码与一步推理，保持 O(L log L) 复杂度与 O(1) 路径 [pdf:p3 Table I] [pdf:p4 Fig. 4]：① **扩张因果卷积蒸馏**：编码器 3 层 ProbSparse 注意力+2 层蒸馏将长度压至 L/4；用扩张因果卷积(K=3，前端补零防泄漏，d=1,2)+激活+MaxPool(核 3 步 2)替 Conv1d 扩感受野 [pdf:p5–p6 Sec. III-C, Fig. 5, Fig. 7]；② **ProbSparse 交叉注意力**：2 层解码器以 ProbSparse 替全交叉注意力，突出趋势、抑纹波过拟合并提速 [pdf:p6 Sec. III-D, Fig. 8]；③ **ReGLU**：替 GELU/ReLU/Swish 降误差 [pdf:p6–p8 Sec. III-E, Table IV]。
- **验证与局限**：1.5 kW SPS-DAB 样机 500 组扰动(73 万样本，7:2:1)，完成消融、6 种 DL 与 Polytopic 对比及 `pred_len`=96–1440 长时预测 [pdf:p7–p11 Sec. IV–VI]。作者承认：① 强化趋势捕捉削弱周期纹波预测；② 1440 步滞后(归因扰动特征有限)；③ 720、1440 步部分单指标逊于 Reformer 或 Informer [pdf:p11 Sec. VI, Table VI]。
- **未报告与冲突**：① 仅直流源至电阻负载单向馈能，未验反向功率流 [pdf:p7 Fig. 11]；② 仅验单台 DAB，逆变器/滤波器/RUL/ETT/ECL 为展望 [pdf:p10 Sec. V-C] [pdf:p12 Sec. VII]；③ 未报滤波窗宽、降采样率、$v_{in}$ 范围与闭环参数 [pdf:p7 Sec. IV-A–B]；④ 仅报 4×V100 每 epoch 耗时，未报推理延迟、参数量、FLOPs、显存与硬件部署，未单列 $v_o/i_{in}$ 误差或说明是否反归一化 [pdf:p7–p9 Sec. IV–V]；⑤ 冲突：Eq. (10) 用 U,V 而注释写 W,V,b,c [pdf:p6 Sec. III-E]；Table III 中 `label_len`/`pred_len` 释义与 Sec. VI 相反 [pdf:p8 Table III] [pdf:p10 Sec. VI]；Sec. V-B 误写“models each output individually”与同步多输出矛盾 [pdf:p9 Sec. V-B]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：X_t∈R^(Lx×dx), Ŷ_t=F(X_t;θ)∈R^(Ly×dy) [pdf:p4 Eqs. (1)–(3)]；PE(pos,2λ/2λ+1)=sin/cos(pos/1000^(2λ/d))，A=softmax(Q̄K^T/√d_k)V，MH=Concat(head_j)W_o [pdf:p5 Eqs. (4)–(7)]；原蒸馏 MaxPool(ELU(Conv1d(Multi-Prob)))，扩张因果卷积 F(s)=ΣF_i*X_{s-d·i}，ReGLU y=Ux⊙max(Vx,0) [pdf:p5–p6 Eqs. (8)–(10)]；X*_i=(X_i-μ)/σ(σ 原文称 variance)及 10 次均值 MSE/MAE [pdf:p7–p8 Eqs. (11)–(12)]。
- **配置**：DAB(Table II)：$f_s$=20 kHz、1.5 kW、n=1:1、$v_o$=100 V、r=1 mΩ、R=6–300 Ω、$L_r$=80 μH、$C_i$=180 μF、$C_o$=100 μF、开关 PM75RL1A060(电感/电容型号见原表)[pdf:p7 Table II]。仪器：IT6726G/IT8615、DL850E(100 kS/s)、PT-5220/TCP305A；MATLAB 跑物理模型，PyTorch(`https://github.com/SQY2021/EffInformer`)跑北京超算 4×V100/76 GB [pdf:p6–p7 Sec. IV]。Table III：Batch 32、Epochs 10、Early stop 8、MAE、ReGLU、Enc 3/Dec 2 层、8 头、Adam([0,0.5],10 ep)；短时 12/1/6，长时 96/48/{96..1440} [pdf:p8 Table III] [pdf:p10 Sec. VI]。Table I：CNN/LSTM O(L)/O(L)；Transformer O(L²)/O(L)；Reformer O(L log L)/O(L)；Autoformer/Informer/Effinformer O(L log L)/O(1) [pdf:p3 Table I]。

**表 A：消融(Table IV)与短时主对比(Table V，10 次均值)** [pdf:p8 Table IV] [pdf:p9 Table V]

|模型|MSE|MAE|s/ep|模型|MSE|MAE|s/ep|
|---|---:|---:|---:|---|---:|---:|---:|
|Informer|0.0881|0.1368|569.6|Effinformer|0.0552|0.0872|539.6|
|Eff_I|0.0650|0.1197|574.2|Transformer|0.0658|0.0902|687.9|
|Eff_II|0.0610|0.1089|549.5|WCNN|0.1369|0.2025|753.5|
|Eff_III(ReGLU)|0.0722|0.1187|567.9|LSTM|0.1629|0.2077|1060.8|
|Autoformer|0.1853|0.2377|643.6|Reformer|0.4101|0.4089|519.5|

注：Table IV 另含 ReLU(0.0745/0.1204/563.8)、Swish(0.0772/0.1198/565.4)，GeGLU 见 Fig. 12 未单列；Polytopic 1.2103/1.1983(无耗时)。Effinformer 较 LSTM/WCNN MSE 降 66.1%/59.7%、MAE 降 58%/56.9%；Eff_I/ReGLU 较 Informer 降 26.2%/18.1%(MSE)、12.5%/13.2%(MAE)[pdf:p8–p9 Sec. V]。

**表 B：长时预测(Table VI，MSE/MAE，10 次均值)** [pdf:p11 Table VI]

|步长|Eff|Inf|Ref|Trans|
|---:|---:|---:|---:|---:|
|96|0.3215/0.3055|0.4097/0.3428|1.3684/0.5761|0.3308/0.3151|
|336|0.4831/0.3948|0.5116/0.4098|0.9482/0.5437|0.6135/0.4538|
|720|0.5333/0.4359|0.5668/0.4383|0.4713/0.4629|0.6311/0.4602|
|1440|0.7314/0.5172|0.7376/0.5002|1.2039/0.6298|0.8053/0.5135|

注：192 步 Eff 0.3958/0.3357 居首(Inf 0.4460/0.3565)；Autoformer(96→1440: 2.1454/1.1591→0.9532/0.5022)、LSTMa [44](0.3751/0.4632→0.8175/0.6614)[pdf:p11 Table VI]。工况：稳态 105 V/526.3 W(16.52–16.64 ms)[pdf:p9 Fig. 13]；瞬态 100 V、339→107.5 W(16–24 ms)[pdf:p9 Fig. 14]；散点 97–100 V、0.5–1.7 A(色标 0–0.16)[pdf:p10 Fig. 15]；Layer0(Head0,7)步 8–11 权重主导 [pdf:p10 Fig. 16]。

## 3. 视觉与证据地图（逐页回查索引）

（原 PDF Table I–VI 均为嵌入图，核值须查原页图。）

|页码|资产|内容与查图场景|
|---|---|---|
|[pdf:p1]|Title, Abstract, Sec. I|题录、单位、DOI、摘要与背景|
|[pdf:p2]|Sec. I 续, II-A|DL 瓶颈、Informer 局限与 4 贡献|
|[pdf:p3]|Sec. II–III-A; Fig. 1, Table I|DAB 电路与复杂度表；核方向|
|[pdf:p4]|Sec. III-A–B; Eqs. (1)–(3); Fig. 2–4|网络对比、流程与总架构|
|[pdf:p5]|Sec. III-C; Eqs. (4)–(8); Fig. 5–6|编码器堆叠与多头 ProbSparse|
|[pdf:p6]|Sec. III-C3–E, IV; Eqs. (9)–(10); Fig. 7–8|扩张卷积补零与解码 ProbSparse|
|[pdf:p7]|Sec. IV-A–B1; Eq. (11); Fig. 9–11, Table II|激活图、样机实物、参数与采集|
|[pdf:p8]|Sec. IV-B2–V-A; Eq. (12); Table III–IV, Fig. 12|超参数/消融表与激活柱图|
|[pdf:p9]|Sec. V-B; Table V, Fig. 13–14|8 方法主表、稳态纹波与瞬态阶跃|
|[pdf:p10]|Sec. V-C–VI; Fig. 15–16|散点与 Layer0 注意力热图|
|[pdf:p11]|Sec. VI–VII; Table VI, Fig. 17|6 模型长时表、1440 波形与脚注|
|[pdf:p12–p13]|Sec. VII 续, Refs [1]–[44], Bio|结论、ETT/ECL 计划与文献|
