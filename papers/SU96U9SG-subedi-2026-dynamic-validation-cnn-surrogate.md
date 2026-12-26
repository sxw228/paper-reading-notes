# Dynamic Validation of CNN-Based Surrogate Models for Inverter-Based Resources in Open-Source Solvers

**作者**：Sunil Subedi, Jongchan Choi, and Yaosuo Xue
**出处**：IEEE Open Access Journal of Power and Energy（Vol. 13, pp. 157–168）
**年份**：2026
**DOI**：10.1109/oajpe.2026.3666455
**Zotero key**：SU96U9SG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：随跟网型逆变器（GFL IBR）渗透率上升，三相配电网动态规划受限于详细 EMT（高算力、控制保密）与机电暂态模型（对称假设）[pdf:p1–p2]。既有数据驱动研究多限于单相、频域辨识、仿真数据或单厂商工况，缺开源三相求解器集成与行业标准测试（Table 1 [pdf:p2]）。本文基于两台商用 GFL 实测暂态数据训练 CNN 代理模型，以 C++ 模块嵌入 GridLAB-D 并按 ERCOT 规范验证 [pdf:p2]。
- **相量提取与预处理（Fig. 2 [pdf:p5]）**：对实测三相点上波电压电流用 MATLAB 短时 FFT（50% 重叠）提取 60 Hz 基波幅值相角，经去启动段/坏点、抗混叠滤波、10 倍降采样、归一化与 80/20 顺序切分，构成 5 步滑窗张量 [pdf:p3–p5] [pdf:p6 Table 2]。
- **诺顿映射与 CNN 架构**：以 5 步电压幅值相角（$|V_{a,b,c}|,\angle V_{a,b,c}$，张量 $5\times 6\times 1$）预测三相注入电流幅值相角（$|I_{a,b,c}|,\angle I_{a,b,c}$），以受控诺顿电流源（$V_{abc}\mapsto I_{abc}$）借时间感受野隐式拟合 PLL 与控制环暂态 [pdf:p3] [pdf:p5]。原文网络层存在多处并行表述：Sec. II 称一维 CNN [pdf:p3]；Sec. III-C 与 Table 2 写为 `Conv2D(64,3×3)->MaxPool(2,2)->Flatten->Dense(14)->Dense(6)`（61,934 参数，500 epoch）[pdf:p5–p6]；Fig. 4 标注 `256(Conv)+14(Dense)`、含 BN 层与输出 `5x6x1` [pdf:p6]；Fig. 7 绘至 1000 epoch [pdf:p7]。
- **迁移与集成**：冻结 IBR-1 模型卷积层与首层全连接层，用 IBR-2 数据以学习率 $10^{-3}$ 的 Adam 微调末层（无调度/早停）[pdf:p5–p6]。经 Frugally-deep 导出 JSON 并编译为 GridLAB-D C++ 模块（无 Python/GPU 或联合仿真依赖），在 $\Delta$-mode 2 ms 步长每步推理注入电流 [pdf:p6–p7]。
- **规模与边界**：全部闭环与 ERCOT 测试仅在“无穷大母线+单台 GFL”完成 [pdf:p5–p7]，多 IBR 配电网列为未来工作 [pdf:p11]。无运行时护栏，仅在训练归一化范围内可信；作者声明不替代 EMT，极弱电网（$\mathrm{SCR}\le 3$）、严重不平衡、开关级或精细控制环分析须回退 EMT/物理模型，近稳定/保护边界仅作快速筛查 [pdf:p8] [pdf:p10]。
- **步长与未报告项**：降采样有效步长为 IBR-1 12 ms、IBR-2 2 ms [pdf:p6 Table 2]，GridLAB-D 固定步长 2 ms（Sec. III-F 同段称保留亚毫秒分辨率）[pdf:p7]；Sec. IV-B 各测试所载权重未明示。原文未报告：逆变器厂商型号；FFT 窗长 $N$、归一化界与样本总数；IBR-1 直流输入是否入模（Table 2 仅列 6 维交流量）[pdf:p4] [pdf:p6]；Fig. 6 `Accuracy` 定义；微调 epoch/耗时；物理基线与线路参数值；Fig. 9–16 各 ERCOT 场景的参考 EMT/实测曲线与定量误差 [pdf:p8–p10]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：卷积 $C_i=f(\sum_k k_{ij}x_i)$ [pdf:p3 Eq. (1)]；池化 $h_{ijk}=\max(X_{i,j+p,k+q})$ [pdf:p3 Eq. (2)]；全连接 $\Psi=f(W_\Psi y+b)$ [pdf:p3 Eq. (3)]；$\mathrm{ReLU}=\max(0,x)$ [pdf:p4 Eq. (6)]；FFT 基波频点 $k=\lfloor f_0 N/f_s\rfloor$（$f_0=60\text{ Hz}$，系数乘 $2/N$）[pdf:p3]；$\mathrm{MAE}=\frac{1}{n}\sum|y_i-\hat{y}_i|$ [pdf:p4 Eq. (4)]；Adam（$\epsilon=10^{-8}$）[pdf:p4 Eq. (5)]；$\mathrm{NRMSE}=\|y-\hat{y}\|/\|y-\mathrm{mean}(y)\|$ [pdf:p4 Eq. (7)]。
- **平台与配置**：IBR-1 为 1 MW 五电平商用 GFL，对称条件下借 $CB_2$、$R_2,L_2$ 及 RSCAD 直流源测电压穿越、频跳与直流变化（采样 1.2 ms，有效 12 ms）；IBR-2 为 125 kVA 商用 GFL 光伏逆变器接 540 kVA 电网模拟器与 150 kW PV 仿真器，测相跳与频跳（采样 0.2 ms，有效 2 ms）[pdf:p4–p6]。滑窗 5 样本、种子 42、80/20 切分、Batch 32、Epochs 500、ReLU/MAE/Adam；硬件 Dell OptiPlex 7090（i7 vPro，16 GB RAM）；GridLAB-D $\Delta$-mode 步长 2 ms、40 s（~20,000 步），物理基线取 Du et al. [19] [pdf:p6–p7]。

**表 1：六类模型离线精度与耗时（Fig. 6 柱顶标值 [pdf:p7]）**

| 指标 | CNN | RNN | LSTM | Bi-LSTM | GRU | Bi-GRU |
|---|---:|---:|---:|---:|---:|---:|
| 训练/验证精度 | 0.85/0.95 | 0.90/0.85 | 0.90/0.95 | 0.92/0.93 | 0.94/0.92 | 0.88/0.85 |
| 计算时间 [s] | 120 | 150 | 230 | 280 | 210 | 300 |

**表 2：代理误差、跨平台一致性与单机耗时 [pdf:p6–p8]**

| 评测项 | 对照基准 | 原文数值 | 定位 |
|---|---|---|---|
| IBR-1 电流幅值/相角 | Python CNN vs. 实测 | 训练 4.0%，验证 4.5%（Sec. III-D 称 <4.5%） | [pdf:p6] [pdf:p8] |
| IBR-1 有功/无功（验证） | Python CNN vs. 实测 | NRMSE ≈ 5.2% | [pdf:p8] |
| IBR-2 迁移微调电流（验证） | 微调 CNN vs. 实测 | NRMSE < 5% | [pdf:p6] |
| C++ 部署一致性 | GridLAB-D vs. Python | 全通道偏差 ≤ 0.5% | [pdf:p8] |
| 单机 40 s（2 ms）总耗时 | 物理 GFL [19] vs. CNN | 209 s vs. 198 s（快 11 s，约 5.3%） | [pdf:p7] |

**表 3：GridLAB-D 闭环 ERCOT 测试（Rev. 22，原文未报定量误差 [pdf:p8–p10]）**

| 工况 | 扰动设定 | 代理响应 | 图号 |
|---|---|---|---|
| LVRT/HVRT | 1.0→0→0.9 / 1.0→1.1→1.2 p.u. | LVRT 跌零后稳于 0.9 p.u.；HVRT 1.2 p.u. 明显吸无功后持平 | [pdf:p8–p9 Fig. 9–10] |
| 系统强度 | SCR=5 与 3，2–3% 电压扰动 | SCR=5 阻尼良好；SCR=3 明显振荡，较 EMT 阻尼略低 | [pdf:p9 Fig. 11–12] |
| 频扰/相跳 | +0.05 Hz 阶跃 / $-5^\circ$ 相跳 | 均稳定；频扰伴小幅振荡，相跳平滑恢复稳态 | [pdf:p9–p10 Fig. 13–14] |
| 接地故障 | 三相 / A 相接地（跌 0 p.u.） | 故障切除后均恢复至初始稳态 | [pdf:p10 Fig. 15–16] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容与直看原页图场景 |
|---|---|---|
| [pdf:p1] | 题录、Sec. I | 元数据、基金号与动机；核对题录原话 |
| [pdf:p2] | **Table 1**、Sec. I | 8 类 GFL 代理对比表（嵌入图，文本层缺失）与贡献；查对照必看 |
| [pdf:p3] | **Fig. 1**、Sec. II、Eq. (1)–(3) | CNN 框图、算子、FFT 提相量与诺顿映射；核对公式 |
| [pdf:p4] | Sec. II–III、Eq. (4)–(7) | MAE/Adam/ReLU/NRMSE 及两套 IBR 试验与采样率 |
| [pdf:p5] | **Fig. 2**、Sec. III-C | 五环节全景图（IBR-1/2 一次电路、容量与 GridLAB-D 接口）；必看 |
| [pdf:p6] | **Fig. 3–4**、**Table 2** | IBR-1 波形、CNN 图与超参表（嵌入图，文本层缺失）；查差异必看 |
| [pdf:p7] | **Fig. 5–7**、Sec. III-F | IBR-2 波形、6 模型标值柱图、1000 epoch 损失与 209/198 s 基准；必看 |
| [pdf:p8] | **Fig. 8–9**、Sec. IV | 实测/Python/GridLAB-D 三方波形、LVRT 与回退边界；必看 |
| [pdf:p9] | **Fig. 10–12**、Sec. IV-B | HVRT、SCR=5 与 SCR=3 振荡波形；判读弱电网振荡必看 |
| [pdf:p10] | **Fig. 13–16**、Sec. IV-B | +0.05 Hz 频扰、$-5^\circ$ 相跳、三相与单相接地波形；查暂态必看 |
| [pdf:p11–p12] | Sec. V、Ref. [1]–[36] | 结论与多 IBR 展望、36 篇引文（[19]/[23]/[32]/[33]）与作者简介 |
