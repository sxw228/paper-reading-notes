# Neural Surrogate Solver for Efficient Edge Inference of Power Electronic Hybrid Dynamics

**作者**：Jialin Zheng, Haoyu Wang, Yangbin Zeng, Han Xu, Di Mou, Hong Li, Sergio Vazquez, Leopoldo G. Franquelo
**出处**：IEEE Transactions on Industrial Electronics, Vol. 73, No. 6, pp. 9523–9528 (Letters)
**年份**：2026
**DOI**：10.1109/TIE.2025.3642411
**Zotero key**：WDR7TD5U
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 问题背景
电力电子系统（PES）边缘实时动态推理服务于 HIL、数字孪生与 MPC [pdf:p1 Sec. I]。固定步长法需亚微秒步长且每步更新含矩阵求逆的模型，资源开销高；传统变步长/事件驱动求解器（EDS）耗时波动且高阶串行算法难在 FPGA 并行 [pdf:p1–p2 Sec. I] [pdf:p2 Fig. 1]。现有 PINN、FNO 与 Neural ODE 主要面向平滑连续 ODE/PDE，缺乏面向混杂 PES 的高效神经求解器 [pdf:p2 Sec. I]。

### 1.2 双网络 NSS 与 FPGA NPU
NSS 沿用 EDS 调度器输出事件步长 $h_n$ 与开关对向量 $K_k$，以两套轻量 MLP 替代串行瓶颈 [pdf:p2–p3 Sec. II-B & III-A] [pdf:p3 Fig. 2]：
1. **模型网络 $f_\theta$**：将 $K_k\in\{-1,0,1\}^d$ 经 3 态 one-hot 展平为 $3d$ 维，预测 $(\Delta A_{k,\theta},\Delta B_{k,\theta})$ 替代在线矩阵求逆，再叠加 $A_0,B_0$ [pdf:p2–p3 Sec. II-A & III-A–B] [pdf:p4 Fig. 3]。
2. **求解网络 $g_\phi$**：以变步长前向欧拉（或 Heun）为基础积分器 $\psi$，拟合相对 Dopri 的归一化截断误差 $O(h_n^{p+1})$，在事件间单步逼近高阶精度 [pdf:p3–p4 Sec. III-A–B] [pdf:p4 Fig. 3]。
3. **顺序训练**：先采样 $K_k$ 按式 (3) 生成真值训并冻结 $f_\theta$，再用 $f_\theta$ 与 Dopri 轨迹生成残差训 $g_\phi$（GPU，PyTorch+Adam）[pdf:p3–p4 Sec. III-B]。
4. **并行 NPU**：按 $W$ 行独立性部署并行点积单元（`m-mul DP`，乘法阵+加法树累加 $b_i$）与多阈值激活（`Multi-Threshold`）[pdf:p4 Sec. III-C & Fig. 4]。模型转 ONNX 量化后经 `HLS4ML` 生成 RTL IP；FPGA 实例化两套 NPU，按“$f_\theta\to$ 基础求解器 $\to g_\phi$”流水运行 [pdf:p4 Sec. III-C]。

### 1.3 验证边界、未报告项与原稿微差
- **边界**：仅在两级 DC–DC（25 kHz DAB + 4 路 200 kHz Buck，$n=10,m=1,d=8$，256 映射）与 `XCZU5EV` 验证，并联合 `TMS320F28069` 实测无传感器 DAB-MPC [pdf:p4–p6 Sec. IV] [pdf:p5 Fig. 5] [pdf:p6 Fig. 8]。作者以已知高保真模型隔离评测加速，sim-to-real（如 PENODE [19]）属后续工作 [pdf:p6 Sec. IV-C2]。
- **未报告**：FPGA 时钟、量化位宽、CPU/GPU 型号、训练耗时、精确相对误差与单步 μs 值、资源绝对数、无源参数（$L_k,C_d,L_{b1},C_{o1}$）及 MPC 代价函数 [pdf:p4–p6 Sec. III–IV]。
- **原稿微差**：① p5 Fig. 7(b) 标 DSP48 降幅 `74.6%`，p6 Table III 及正文为 `-72.5%`（实算 `-72.52%`）[pdf:p5 Fig. 7(b)] [pdf:p6 Table III]；② p3 Eq. (6) 漏印首项右括号；Eq. (7) $\xi_{n-1}$ 含 $t_{n-1},K_k$，但 p5 实际 122 维输入为 $A_k(100),B_k(10),x_n(10),u_n(1),h_n(1)$；p4 Fig. 3 误印 $A_{0(n\times m)}$，p5 Table I $f_\theta$ 列误印 “Data Split” [pdf:p3 Eq. (6)–(7)] [pdf:p4 Fig. 3] [pdf:p5 Table I & Sec. IV-A2]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式
- **分段混杂 LTI**：$\dot{x}=A_kx+B_ku$，$A_k=A_0+B_1K_k(I-D_1K_k)^{-1}C_1$，$B_k=B_0+B_1K_k(I-D_1K_k)^{-1}C_2$ [pdf:p2 Eq. (1)–(3)]。
- **双网络代理**：$f_\theta(K_k)=(\Delta A_{k,\theta},\Delta B_{k,\theta})$，$\dot{x}\approx(A_0+\Delta A_{k,\theta})x+(B_0+\Delta B_{k,\theta})u$；$x_{n+1}\approx x_n+h_n\psi^1+h_n^{p+1}g_\phi(\xi_{n-1})$ [pdf:p3 Eq. (5)–(7)]。
- **残差与损失**：$L_f=\frac{1}{N}\sum(\|\Delta A_k-\Delta A_{k,\theta}\|_F^2+\|\Delta B_k-\Delta B_{k,\theta}\|_F^2)$；$R_n=(x_{n,\mathrm{ref}}-x_{n,\mathrm{base}})/h_n^{p+1}$，$L_g=\frac{1}{M}\sum\|R_n-g_\phi(\xi_{n-1})\|_2^2$ [pdf:p3–p4 Eq. (8)–(11)]。

### 2.2 硬件与超参数
- **平台与拓扑**：`XCZU5EV` + `TMS320F28069`；25 kHz DAB（28→16 V，$S_1$–$S_8$，变比 `2:1`）+ 4 路 200 kHz Buck（16→5 V）[pdf:p4 Sec. IV-A1] [pdf:p5 Fig. 5]。
- **超参数**：$f_\theta$：`24→(64,64,ReLU)→110`，256 样本，100 ep（patience 10），bs 64，lr `1e-4`；$g_\phi$：`122→(128,128,Tanh)→10`，Dopri 512,000 轨迹（稳态训、动态测），200 ep（patience 20），bs 256，lr `5e-5`；均 Adam/MSE/`70%/20%/10%` [pdf:p4–p5 Sec. IV-A2 & IV-B1] [pdf:p5 Table I]。

### 2.3 核心量化结果
- **加速与稳定性（10 s 动态 100 次均值）**：基线含 CPU/FPGA `ODE1/2/4` 及 CPU `ODE23/45/DOPRI/EDS`。CPU `NSS` 较 `EDS` 快 `3.2×`（`EDS` 较 `ODE45` 快 `10×`），FPGA `F-NSS` 较 CPU `NSS` 快 `7.2×`，总提速 `23×`；单步耗时恒定（<5 μs 实时线），较 `ODE4` 降 `89.2%` [pdf:p5 Sec. IV-B2–B3, Table II & Fig. 6–7]。
- **FPGA 资源（Table III，XCZU5EV，未单列 FF/绝对数）**：

| 求解器 | DSP48(%) | BRAM(%) | LUT(%) | 备注 | 定位 |
|---|---|---|---|---|---|
| ODE1 / ODE2 | 21.1 / 44.2 | 11.3 / 19.5 | 16.9 / 30.0 | 1/2 阶定步长 | [pdf:p6 Table III] |
| ODE4 (基线) | 94.6 | 34.7 | 62.9 | 4 阶基线 | [pdf:p6 Table III] |
| **NSS** | **26.0** | **15.0** | **22.0** | 声称省 `60%` | [pdf:p6 Table III] |
| **vs ODE4** | **-72.5%**（图7b 74.6%） | **-56.8%** | **-65.0%** | 2.1% 微差 | [pdf:p5 Fig. 7(b)] [pdf:p6 Table III] |

- **DAB 闭环（Fig. 8）**：`30→15 A` 阶跃（$I_{\mathrm{HF}}$ 100 A/div，$I_{\mathrm{out}}$ 6 A/div，50 μs/div），PI 需 `7 cycles`，NSS-MPC `1 cycle` 稳态 [pdf:p6 Sec. IV-C2 & Fig. 8]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 印刷页 | 章节 / 图表 / 公式 | 核心内容 | 回查要点 |
|---|---|---|---|---|
| [pdf:p1] | 9523 | Title, Abs., Sec. I | 元数据、23× 加速与 60% 省资源摘要 | 核对出处与立意 |
| [pdf:p2] | 9524 | Sec. I–II, Fig. 1, Eq. (1)–(3) | 综述、混杂图、开关对式 (1)–(3) | 核对求逆瓶颈 |
| [pdf:p3] | 9525 | Sec. II-B–III-B, Fig. 2, Eq. (4)–(8) | EDS/NSS 对比、$f_\theta/g_\phi$ 式 (5)–(8) | 核对 Eq. (6)–(7) |
| [pdf:p4] | 9526 | Sec. III-B–IV-A, Fig. 3–4, Eq. (9)–(11) | 顺序训练、式 (9)–(11)、NPU 与 HLS4ML | 核对 NPU 架构 |
| [pdf:p5] | 9527 | Sec. IV-A–C, Fig. 5–7, Table I–II | XCZU5EV+DSP 与拓扑、Table I–II、Fig. 6–7 | **重点**：图 5 型号、图 6(b)/7(b) |
| [pdf:p6] | 9528 | Sec. IV-C–V, Table III, Fig. 8, Refs | 资源表、PI/NSS-MPC 实拍、范围声明 | **重点**：Table III 差异、图 8 |
