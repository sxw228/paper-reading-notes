# Latent-Feature-Informed Neural ODE Modeling for Lightweight Stability Evaluation of Black-box Grid-Tied Inverters

**作者**：Jialin Zheng, Zhong Liu, Xiaonan Lu
**出处**：IEEE Transactions on Power Electronics（源 PDF 为 arXiv:2510.09826v1 预印本）
**年份**：2025
**DOI**：10.1109/TPEL.2025.3631402
**Zotero key**：VSGHRUZC
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：商用黑箱并网逆变器（GTI）不公开内部参数，无法建白箱微分方程作特征值分析 [pdf:p1 Sec. I]。离散时域代理（RNN/NARX）仅学步进转移，难以解析线性化得 $(A,B)$；频域阻抗代理属多局部模型，运行点变化需重扫频（文献 [9] 仍需超千条阻抗曲线） [pdf:p1–p2 Sec. I–II-A]。
- **LFI-NODE 机制**：以单个连续时间网络 $f_{\text{NN}}(x,u;\theta)$ 参数化固有 ODE，经可微求解器积分预测大信号轨迹，全运行点协同训练单一全局模型 [pdf:p2–p3 Sec. II-B, III-A]。为补齐小信号刻画，先对实测轨迹作零相位低通滤波 [10]，取 $\|\dot{x}(t)\|$ 最小区段均值定 $x_{\text{ss}}$，邻域取 $N$ 点经一阶有限差分与 Moore-Penrose 伪逆回归得参考雅可比 $J_{\text{ref}}$ [pdf:p3 Sec. III-B]。训练时在 $\hat{x}_{\text{ss}}$ 自动微分求 $J_{\text{NN}}$，以轨迹 MSE 与雅可比 Frobenius 误差加权损失经 Adam 更新参数；成模后可在任意工作点解析线性化求特征值或阻抗 [pdf:p2–p3 Sec. II-B, III-C, Fig. 2]。
- **验证范围与前提**：仅在 Typhoon HIL 604 上对文献 [3] 单台 13 阶构网型（GFM）逆变器平均模型用 48 条轨迹训练，检验 2 组未见工况（1 稳 1 失稳）及 3 档高斯白噪声 [pdf:p4–p5 Sec. IV-A–C]。方法要求 13 维状态全可测；实物硬件波形需前置低通滤波提取平均动态 [pdf:p5 Sec. IV-D]。部分可观（Transformer/Encoder–Decoder/Latent ODE）、GFL 逆变器、越界在线自适应与电网级 Neural DAE 均属未来展望 [pdf:p5–p6 Sec. IV-D, V]。
- **原文未报告项**：$\lambda_1,\lambda_2$、学习率、批大小、滤波器阶数/截止频率、邻域点数 $N$、13 状态逐一符号清单、NARX 滞后阶数、训练/推理耗时及 Fig. 6 精确数值表均未报告 [pdf:p3–p5 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式索引
| 模块 | 关键公式 | 核心变量 | 出处 |
|---|---|---|---|
| 局部线性化 | $\Delta\dot{x}=A\Delta x+B\Delta u$ | 工作点局部小信号模型，变换得 $Z(j\omega;\eta)$ | [pdf:p2 Eq. (1)] |
| 神经 ODE 与积分 | $\dot{x}=f(x,u;\theta)$；$f_{\text{NN}}(z)=W_n\sigma(\cdots\sigma(W_1z+b_1)\cdots)+b_n$；$\mathbf{x}_{k+1}=\mathbf{x}_k+\text{ODESolver}(f_{\text{NN}},\mathbf{x}_k,\mathbf{u}_k,\Delta t_k)$ | $x\in\mathbb{R}^{d_x}, u\in\mathbb{R}^{d_u}, z=[x^T,u^T]^T$ | [pdf:p2 Eq. (2)–(4)] |
| 潜雅可比提取 | $\Delta\dot{x}\approx J\Delta x$；$J_{\text{ref}}=\Delta\dot{X}\text{pinv}(\Delta X)$ | 邻域 $N$ 点偏差矩阵 $\Delta X$ 与差分导数矩阵 $\Delta\dot{X}$ | [pdf:p3 Eq. (5)–(7)] |
| 复合训练损失 | $\mathcal{L}_{\text{data}}=\frac{1}{T}\sum_{k=1}^T\|\hat{x}(t_k)-x(t_k)\|_2^2$；$J_{\text{NN}}=\frac{\partial f_{\text{NN}}}{\partial x}\big|_{\hat{x}_{\text{ss}}}$；$\mathcal{L}_{\text{jac}}=\|J_{\text{NN}}-J_{\text{ref}}\|_F^2$；$\mathcal{L}_{\text{total}}=\lambda_1\mathcal{L}_{\text{data}}+\lambda_2\mathcal{L}_{\text{jac}}$ | 联合约束大信号轨迹与平衡点局部切空间 | [pdf:p3 Eq. (8)–(11)] |
| 噪声误差上界 | $\|J_{\text{ref}}-J_*\|_2\le\kappa(\Delta X)\left(\frac{\sqrt{N}\sigma_{\dot{x}}}{\|\Delta X\|_2}+\frac{\sqrt{N}\sigma_x}{\|\Delta X\|_2}\|J_*\|_2\right)$ | Wedin 微扰上界；$\|\eta\|_2\le\sigma_x, \|\dot{\eta}\|_2\le\sigma_{\dot{x}}$ | [pdf:p6 Eq. (12)–(20)] |

### 2.2 实验设置与核心量化结果（全文无数值表，据正文与 Fig. 3–8 整理）
| 维度 | 配置与量化结果（严格依据原文与页图） | 出处 |
|---|---|---|
| 被控对象与平台 | 文献 [3] 13 阶 GFM 逆变器（2 输入 PCC 电压幅值/频率参考；下垂+电压/电流 PI、LC 滤波含 $R_d$ 与线路 $R_c,L_c$）；Typhoon HIL 604+DSP+示波器；Intel i7-14700、MATLAB R2024b Deep Learning Toolbox | [pdf:p4 Sec. IV-A, Fig. 3] |
| 数据与训练 | 安全区阶跃扫参生成 48 条 1.0 s 归一化轨迹（50 kHz 采样，零相位滤波后降采至 5,000 点/条）；Fig. 3 标 70% 训练 / 30% 测试；40 步滑窗 mini-batch，1200 次迭代，Fig. 2 标用 Adam | [pdf:p3 Fig. 2], [pdf:p4 Sec. IV-A–B, Fig. 3] |
| 网络与基线 | LFI-NODE、NODE、NARX 均用 15-64-128-128-13 三层 `tanh` 网络；前两者用 `dlode45`（相对容差 $10^{-7}$），NARX 离散更新 | [pdf:p4 Sec. IV-A] |
| 样本与训练损失 | 仅 48 条轨迹，作者称较传统法少 1–2 个数量级样本；1200 迭代终值损失比基准低至少 1 个数量级（图纵轴 $10^{-4}$–$10^{-1}$） | [pdf:p1 Abstract], [pdf:p5 Sec. IV-B, Fig. 6(a)] |
| 轨迹与特征值误差 | 摘要与正文称轨迹误差达百分位量级（Fig. 6(b) RMS 位于 $10^{-3}$–$10^{-2}$），特征值误差达十分位量级（Fig. 6(c) MAE 纵轴 $10^{-2}$–$10^2$），均较基准低 1–2 个数量级 | [pdf:p1 Abstract], [pdf:p5 Sec. IV-B, Fig. 6(b)–(c)] |
| 未见工况判稳 | 工况 1 `(0.5, 0.9)`（稳）与工况 2 `(0.8, 1.2)`（失稳）：仅 LFI-NODE 两工况 $V_d,I_q$ 轨迹与原点主导极点均吻合 HIL；NODE 工况 2 极点偏左，NARX 工况 1 极点跨入右半平面 | [pdf:p4 Sec. IV-B, Fig. 4–5] |
| 噪声鲁棒性 | 叠加状态高斯白噪声 Case 1 ($\sigma_x=1\times 10^{-4}$)、Case 2 ($5\times 10^{-4}$)、Case 3 ($2\times 10^{-3}$)；最高噪声下轨迹平滑度略降且在理论上界内，缩放特征值偏差远小于无雅可比引导基线（精确值未单列） | [pdf:p5 Sec. IV-C, Fig. 7–8] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心内容与页图增量信息 | 建议直看原页图场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 黑箱 GTI 痛点、基线局限与 48 轨迹声称；左侧印 `arXiv:2510.09826v1 [eess.SY] 10 Oct 2025` | 核实原题大小写（`Black-box`）、署名与预印本版本 |
| [pdf:p2] | Fig. 1, Sec. II–III-A, Eq. (1)–(4) | Fig. 1 对比统一固有 ODE（红）与多局部模型（蓝）推演链；给神经 ODE 方程 | 核对两范式数据流与稳定性分析链路 |
| [pdf:p3] | Fig. 2, Sec. III-B–C, Eq. (5)–(11) | Fig. 2 示 15→13 网络、双路反传及**正文未提的 Adam 优化器**；推参考雅可比与复合损失 | 核对梯度路径与自动微分 $J_{\text{NN}}$ 节点 |
| [pdf:p4] | Fig. 3–5, Sec. IV-A–B | Fig. 3 补出 GFM 控制图、HIL 604+DSP 实拍与 **70%/30% 划分**；Fig. 4–5 示波形与极点 | 查 GFM 控制细节、示波器波形与原点极点跨虚轴偏差 |
| [pdf:p5] | Fig. 6–8, Sec. IV-B–D | Fig. 6 为唯一跨法定量误差图；Fig. 7–8 示噪声轨迹与 4 级缩放极点（图例与图注 Case 1/2 配色形状不一致） | 复核误差量级、高频（$\pm 15000$）与零点极点漂移及图例差异 |
| [pdf:p6] | Sec. V, Appendix, Eq. (12)–(20), Refs [1]–[14] | 展望 Neural DAE；附录推有界噪声下 $J_{\text{ref}}$ 误差显式上界；列 14 篇文献 | 复核噪声上界推导前提与基准文献 [3][9][14] |
