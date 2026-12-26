# DCN V2: Improved Deep & Cross Network and Practical Lessons for Web-scale Learning to Rank Systems

**作者**：Ruoxi Wang, Rakesh Shivanna, Derek Z. Cheng, Sagar Jain, Dong Lin, Lichan Hong, Ed H. Chi
**出处**：Proceedings of the Web Conference 2021 (WWW '21)
**年份**：2021
**DOI**：10.1145/3442381.3450078
**Zotero key**：9BD9DCSF
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与动机**：Web 规模 LTR/CTR 需在稀疏高维空间高效学高阶交叉。ReLU-DNN 拟合乘性交叉低效，加宽加深恶化延迟与训练 [pdf:p2–p3 Sec. 1]；初代 DCN 交叉层仅含 O(d) 向量，数十亿样本下表达受限且与 DNN 容量失衡 [pdf:p3 Sec. 1]；DeepFM/xDeepFM/DLRM/AutoInt 要求等维嵌入，不适配词表跨 O(10)–O(10^8) 工业数据 [pdf:p3–p4 Sec. 2, 3.1]。
- **方法机制**：
  - **异构嵌入与矩阵交叉**：拼接稠密与任意维稀疏嵌入得 x_0∈R^d [pdf:p4 Sec. 3.1]；权重向量升为方阵 W_l∈R^(d×d)，残差哈达玛积逐层构造最高 l+1 阶显式交叉（W=1w^T 退化为 DCN），兼具 bitwise/feature-wise 解释，首层子块 W_(i,j) 刻画特征对交互强度 [pdf:p4 Sec. 3.2]、[pdf:p6 Sec. 4]、[pdf:p10 Sec. 7.4]。
  - **融合与低秩 MoE（DCN-Mix）**：支持堆叠（f_deep∘f_cross，利精度）与并行（f_cross+f_deep，利降方差）[pdf:p4–p5 Fig. 1, Sec. 3.4]、[pdf:p8 Sec. 7.2]；基于生产矩阵 W 奇异值速降 [pdf:p5 Fig. 3a]，训练前分解 W_l=U_l V_l^T（r≪d），MoE 门控聚合 K 个子空间专家并可选投影空间非线性 [pdf:p5 Sec. 3.5, Fig. 3b]。
- **验证边界与未报告项**：实证含 2/3/4 阶合成多项式 [pdf:p6–p7]、Criteo/ML-1M [pdf:p7–p10] 与 Google 数千亿样本排序 [pdf:p10]，代码开源于 TFRS [pdf:p2–p3]。声称任务/损失无关但实验仅含二分类 LogLoss [pdf:p3]、[pdf:p5]。生产案例未披露产品名、精确样本量、特征名（Fig. 6a 隐去）、线上增幅与实测延迟；全文以参数与理论 FLOPS 估开销，未报训练硬件及实测耗时 [pdf:p8]、[pdf:p10]。Tab. 3 未单列 ML-1M 超参 [pdf:p9]；改进门控、阈值秩 O(k) 普适性及 RNN/CNN 换 ReLU 列为未来工作 [pdf:p9–p10]。原 PDF 附录 11.1/11.2 标题与证明对象互换，Sec. 7.2/12 含未解析 `Tab. ??b`/`Table ??`（实指 Tab. 6b）[pdf:p8]、[pdf:p12–p14]。

## 2. 关键公式、实验配置与核心量化表

- **公式与复杂度**：全秩 `x_(l+1)=x_0⊙(W_l x_l+b_l)+x_l` [pdf:p4 Eq. (1)]；低秩 `x_(l+1)=x_0⊙(U_l(V_l^T x_l)+b_l)+x_l`（式 2 局部印作 x_i）[pdf:p5 Eq. (2)]；DCN-Mix `x_(l+1)=Σ_(i=1)^K G_i(x_l)E_i(x_l)+x_l`，标准 `E_i=x_0⊙(U_l^i(V_l^(iT)x_l)+b_l)`，非线性细化 `E_i=x_0⊙(U_l^i·g(C_l^i·g(V_l^(iT)x_l))+b_l)` [pdf:p5 Eq. (3)–(4)]；深度 `h_(l+1)=ReLU(W_l h_l+b_l)`，输出 `ŷ=σ(w_logit^T x_final)` [pdf:p4–p5]。复杂度：全秩 O(d^2 L_c)，DCN-Mix O(2drKL_c)（Tab. 6b 总秩记 O(2drL_c)），FLOPS 均 O(2#params)；xDeepFM FLOPS 含 `2eN_c^2 h_c+2eN_c h_c^2(L_c-1)` 高约一量级 [pdf:p5]、[pdf:p13 Tab. 6b]。
- **公开配置**：Criteo（45M 样本，13 稠密取对数+26 类别，6 天训/第 7 天均分验证测试，嵌入 39、d=1027 [pdf:p9 Fig. 5b]、batch 512）；ML-1M（740k 样本，1/2→0、4/5→1、删 3；6 特征 `userid/movieid/zipcode/age/occupation/gender` [pdf:p10 Fig. 6b]，嵌入 30、80/10/10、batch 128）[pdf:p7 Sec. 7.1]。TF v1、Adam、He Normal、裁剪 10、EMA 0.9999；全基线粗细搜索（参数上限 1024^2×5，Criteo 150k 步最优），报 5 次均值(std)；Criteo 0.001 级提升显著 [pdf:p7–p8]。
- **合成拟合（Tab. 1，5 次 RMSE/参数）** [pdf:p6 Eq. (5), Tab. 1]：f1 DCN 8.9E-13(12)/DCN-V2 5.1E-13(24)/DNN大 4.7E-3(41K)；f2 DCN 1.0E-01(9)/DCN-V2 4.5E-15(15)/DNN大 1.4E-3(41K)；f3 DCN 2.6E+00(300)/DCN-V2 6.7E-07(10K)/DNN大 7.8E-2(758K)。
- **公开基准主表（Tab. 3，5 次测试均值）** [pdf:p9 Tab. 3]：

|模型|Criteo Loss/AUC|P/F|ML-1M Loss/AUC|P/F|
|---|---|---|---|---|
|PNN|0.4421/0.8099|3.1M/6.1M|0.3182/0.8955|54K/110K|
|DeepFM|0.4420/0.8099|1.4M/2.8M|0.3202/0.8932|46K/93K|
|DLRM|0.4427/0.8092|1.1M/2.2M|0.3245/0.8890|7.7K/16K|
|xDeepFM|0.4421/0.8099|3.7M/32M|0.3251/0.8923|160K/990K|
|AutoInt+|0.4420/0.8101|4.2M/8.7M|0.3204/0.8928|260K/500K|
|DCN|0.4420/0.8099|2.1M/4.2M|0.3197/0.8935|110K/220K|
|DNN|0.4421/0.8098|3.2M/6.3M|0.3201/0.8929|46K/92K|
|**DCN-V2**|**0.4406/0.8115**|3.5M/7.0M|0.3170/0.8950|110K/220K|
|**DCN-Mix**|0.4408/0.8112|2.4M/4.8M|**0.3160/0.8964**|110K/210K|
|CrossNet|0.4413/0.8107|2.1M/4.2M|0.3185/0.8937|65K/130K|

Criteo 最优：DCN-V2 stacked `(2,768)+l=2`（std 6.2E-5/7.1E-5）；DCN-Mix `(2,512)+l=3,K=4,r=258`（常数门控+hard_tanh，降本 ~30%）；CrossNet `l=4,K=4,r=258`（softmax+恒等）。ML-1M parallel 更优，DCN-Mix 最佳（std 4.9E-4/2.9E-4）；PNN（5.8E-4/1.4E-3）与 xDeepFM（4.3E-3）方差偏大 [pdf:p8–p9]。

- **同预算与消融**：固定内存（Tab. 4，#Params 7.9E5–2.6E6）CrossNet Loss 0.4424/0.4417/0.4416/0.4415（AUC 0.8096–0.8106）全优于 DNN 0.4427–0.4423（AUC 0.8091–0.80961）[pdf:p9 Tab. 4]。Criteo 扫秩 r∈{4..256,1027} 得阈值 64；2 层总秩 256 下 K=1..32 Loss 0.4418/0.4416/0.4416/0.4422/0.4420 [pdf:p9 Fig. 5b, Sec. 7.3]。Google 生产部署降 0.6% AUCLoss（0.1% 显著）；同规模替换（Tab. 5）：1/2layer ReLU 0%/-0.15%，DCN-V2 -0.19%/-0.45%；经验：置输入与 DNN 间、1–2 层稳、r=d/4 保精度 [pdf:p10 Sec. 8, Tab. 5]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|定位|核心内容与直看场景|
|---|---|---|
|[pdf:p1]|ACM 封面|题名、前 6 作者（余项折叠）、DOI 与出版日|
|[pdf:p2]|首页/Sec. 1|完整 7 作者、摘要、TFRS 脚注与引言|
|[pdf:p3]|Sec. 1–2(上)|五大贡献、显/隐式定义、Parallel 综述|
|[pdf:p4]|Sec. 2–3.3/Fig. 1–2|Stacked/Parallel 架构图、单交叉层维度图、Eq. (1)|
|[pdf:p5]|Sec. 3.4–3.5/Fig. 3|生产 W(~4000 维) 谱衰减、MoE 框图、Eq. (2)–(4)|
|[pdf:p6]|Sec. 4–6/Tab. 1|Bitwise/Feature-wise 展开、RQ1–4、合成拟合表|
|[pdf:p7]|Sec. 6–7.1/Fig. 4/Tab. 2|3/4 阶偏置残差消融曲线、7 模型对比表、实验配置|
|[pdf:p8]|Sec. 7.2|性能对比、最优门控/组合、DNN 对比与方差|
|[pdf:p9]|Tab. 3–4/Sec. 7.3/Fig. 5|主量化表、同预算表、深度与秩曲线（满秩 1027/阈值 64）|
|[pdf:p10]|Sec. 7.4–9/Fig. 6/Tab. 5|分块 W_(i,j)、热力图、生产 AUCLoss 表与经验|
|[pdf:p11]|Ref [1]–[52]|参考文献|
|[pdf:p12]|App. 10–11.1/Eq. (6)–(7)|归纳证明（题印 Bitwise，实证 feature-wise）|
|[pdf:p13]|Tab. 6/App. 11.2/Eq. (8)|历年指标表、复杂度表、bitwise 证明（题印 Feature-wise）|
|[pdf:p14]|App. 11.2/Sec. 12|证明结语与索引句（含 `Table ??`）|
