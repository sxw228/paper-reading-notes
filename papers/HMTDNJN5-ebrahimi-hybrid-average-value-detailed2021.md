# Hybrid Average-Value/Detailed Modeling of Line-Commutated AC–DC Converters With Internal Faults For Electromagnetic Transient Simulations

**作者**：Seyyedmilad Ebrahimi, Navid Amiri, Juri Jatskevich
**出处**：IEEE Transactions on Power Systems, Vol. 36, No. 5, pp. 4852–4855（Letters）
**年份**：2021
**DOI**：10.1109/tpwrs.2021.3077391
**Zotero key**：HMTDNJN5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：电网换相整流器（LCR）发生器件击穿或门极触发信号误动作/丢失等内部故障时，呈不对称运行并激发特征与非特征谐波 [pdf:p1 Sec. I]。详细开关模型受限于过零事件检测（本算例 >20 μs 致过零错误与无效解）[pdf:p4 Sec. III]；多谐波故障 PAVM [2] 需多次正/负序谐波变换、开销高；单次变换混合 AVM/详细模型 [5] 则仅限健康工况 [pdf:p1 Sec. I]。本文扩展 [5] 覆盖故障不对称 LCR，实现大步长离线与实时 EMT 仿真 [pdf:p1 Abstract & Sec. I]。

**方法机制**：
- **周期与窗口扩展**：交流侧经单次变换转至基频正序（逆时针）同步旋转 qd 系 [pdf:p1 Sec. II]。健康 p 脉波仅含 k ∈ {ip ± 1} 次谐波，原型周期为 T_n、β_n；故障含全次谐波 k ∈ {1, 2, 3, ...}，周期展为 T_f、β_f，滑窗平均与重构角模长同步切换 [pdf:p2 Eqs. (1)–(3), (9), Fig. 2]。
- **多栈 2-D/3-D LUT**：以动态阻抗 z_d 与触发角 α 标定工况，离线提取健康及各故障构型多栈 LUT：2-D 栈按 (z_d, α) 存基波/均值函数 (w_v^1, w_i^1, φ)；3-D 栈按 (z_d, α, θ_rec) 存交流 qd 振荡分量（全谐波之和）与直流纹波函数 (w_v^q, w_v^d, w_i^dc) [pdf:p2 Sec. II-A, Eqs. (4)–(9)]。
- **端口与模式切换**：输入 i_abcs、θ_r、v_dc、α，输出 v_abcs、i_dc [pdf:p2–p3 Fig. 3]。Rectifier State 选通 LUT 栈及 β_n/β_f；AVM/Detailed（0/1）乘 w_i^dc，在交流侧保留全谐波下切换直流平均（DC AVM，0）或纹波（DC Detailed，1）[pdf:p3 Eqs. (10)–(16), Fig. 3]。

**精确边界条件**：
- **已验证范围**：60 Hz 同步机 + 6 脉波 LCR（α = 30°）+ 阻容直流负载，t = 2 s 丢 S_1 致 T_1 开路的 6 s 暂态；离线 Simulink 与实时 OP5700 的 20/400 μs 四模型对比及 1–400 μs 步长误差 [pdf:p3–p4 Sec. III]。
- **显式前置条件**：符号与发电机参数依托 [2]、[5] [pdf:p1 Sec. II] [pdf:p3 Sec. III]；各故障须离线预建 LUT 栈并由外部输入 Rectifier State；接口固定为交流电流入/电压出、直流电压入/电流出 [pdf:p2–p3 Fig. 3]。
- **本文未涵盖或未报告**：未报告 LUT 采样点数、插值法、建表耗时与内存（仅定性提及精度与体积/耗时折中）[pdf:p2 Sec. II-A]；未单列同步机参数（见 [5]）；未涵盖在线故障检测、短路/多开关故障、12 脉波或多换流器网络、闭环触发角调节（Fig. 1 绘 Controller 但算例固定 α = 30°）及硬件实测；未报告相对详细开关模型的定量误差，且 Fig. 6 未注明 DC AVM 或 DC Detailed [pdf:p3–p4 Sec. III, Fig. 6]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 周期与平均 [pdf:p2 Eqs. (1)–(3)]：$T_n=\frac{1}{pf_e},\ \beta_n=\frac{2\pi}{p}$；$T_f=\frac{1}{f_e},\ \beta_f=2\pi$；$\bar{x}(t)=\frac{1}{T}\int_{t-T}^{t}x(\tau)d\tau$。
- 参数化函数与重构角（$I_{qd}=\|\bar{\mathbf{i}}_{qds}^e\|$）[pdf:p2 Eqs. (4)–(9)]：
  $$w_v^1=\frac{\|\bar{\mathbf{v}}_{qds}^e\|}{\bar{v}_{dc}},\ w_i^1=\frac{\bar{i}_{dc}}{I_{qd}},\ \varphi=\tan^{-1}\frac{\bar{v}_{ds}^e}{\bar{v}_{qs}^e}-\tan^{-1}\frac{\bar{i}_{ds}^e}{\bar{i}_{qs}^e},\ w_v^q=\frac{\tilde{v}_{qs}^e}{\bar{v}_{dc}},\ w_v^d=\frac{\tilde{v}_{ds}^e}{\bar{v}_{dc}},\ w_i^{dc}=\frac{\tilde{i}_{dc}}{I_{qd}}$$
  $$z_d=\bar{v}_{dc}/I_{qd},\quad \theta_{rec}=\mathrm{mod}(\theta_e,\beta)\ (\beta\in\{\beta_n,\beta_f\})$$
- 在线重构（$\delta=\varphi+\tan^{-1}(\bar{i}_{ds}^e/\bar{i}_{qs}^e)$，经 qd→abc 得 v_abcs；$s\in\{0,1\}$）[pdf:p3 Eqs. (10)–(16), Fig. 3]：
  $$v_{qs}^e=(w_v^1\cos\delta+w_v^q)\bar{v}_{dc},\ v_{ds}^e=(w_v^1\sin\delta+w_v^d)\bar{v}_{dc},\ i_{dc}=(w_i^1+s\,w_i^{dc})I_{qd}$$
- 2-范数误差 [pdf:p4 Eq. (17)]：$\|e_x\|_2=\|x_{\text{ref}}-x\|_2/\|x_{\text{ref}}\|_2$，$\|x\|_2=\sqrt{\sum_k|x_k|^2}$。

**实验配置**：Fig. 1 系统（60 Hz 同步机见 [5]，6 脉波 LCR，α = 30°，C = 2.7 mF，R = 5 Ω；稳态启动，t = 2 s 丢 S_1 致 T_1 开路，仿真 6 s）；对比 Detailed Switching、PAVM [2]（至 7 次）、Extended Hybrid（DC AVM / DC Detailed）；Simulink 定步长 ode3，离线 Intel Core i7-4510U @ 2.00 GHz，实时 Opal-RT OP5700 [pdf:p3–p4 Sec. III]。

**核心量化表（6 s 暂态性能，核自第 4 页 Table I 原图）**：

| 模型 | Δt | 离线耗时 | OP5700 CPU | 说明 [pdf:p3–p4 Table I] |
|---|---:|---:|---:|---|
| Detailed Switching | 20 μs | 8.62 s | 7.51 % | 开关基准 |
| Detailed Switching | 400 μs | cannot run | cannot run | >20 μs 过零错 |
| PAVM [2]（至 7 次） | 20 μs | 40.15 s | 26.08 % | 截断至 7 次 |
| PAVM [2]（至 7 次） | 400 μs | 2.48 s | 1.46 % | 6 s 暂态 |
| Extended Hybrid (DC AVM) | 20 μs | 4.07 s | 9.43 % | 直流平均 |
| Extended Hybrid (DC AVM) | 400 μs | 0.31 s | 0.49 % | 较 PAVM 8.00× |
| Extended Hybrid (DC Detailed) | 20 μs | 4.73 s | 10.41 % | 直流含纹波 |
| Extended Hybrid (DC Detailed) | 400 μs | 0.34 s | 0.57 % | 正文仅引 0.57% |

**口径注记**：(1) DC AVM 较 PAVM [2] 核算比为离线 9.86×（20 μs）/ 8.00×（400 μs）、实时 2.77× / 2.98×，正文称 8–10× 与 ~3×；(2) 20 μs 下 DC Detailed 离线快约 1 倍（4.73 vs. 8.62 s），但 OP5700 CPU 略高（10.41% vs. 7.51%，正文称 comparable），实时优势在 400 μs 大步长；(3) Fig. 6 以混合模型自身 0.1 μs 解 i_as 为参考，10–100 μs 误差约 0.01–0.1%，200–400 μs 约 1–2%（附注 NovaCor RTDS super-step 200–250 μs [7]，无数值表）[pdf:p4 Sec. III, Fig. 6, Table I]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 展示内容 | 建议直看原页场景 |
|---:|---|---|---|
| p1 | 题名/摘要、Sec. I–II；**Fig. 1** [pdf:p1 Fig. 1] | 6 脉波 LCR 与 T_1 故障拓扑、PLL（θ_e/θ_r）及触发回路；Letters 题录 | 核对一次接线与故障示意（Sec. I 首词印作 UUBALANCED） |
| p2 | Sec. II–II-B；**Fig. 2**、**Eqs. (1)–(9)** [pdf:p2 Fig. 2, Eqs. (1)–(9)] | 60 Hz 6 脉波正常/故障态 i_dc 与 θ_rec 周期对照；参数化函数与 z_d | 核对 Eqs. (4),(7),(8) 范数及 (3),(9) 分段（文本层缺范数） |
| p3 | Sec. II-B–III；**Fig. 3**、**Eqs. (10)–(16)**、**Fig. 4** [pdf:p3 Fig. 3, Fig. 4] | 在线框图（abc/qd、多栈 LUT、状态/模式门控）；重构式；t = 2 s 暂态 | 核对因果接口与 LUT 链路（Fig. 3），核验四模型纹波重合度 |
| p4 | Sec. III–IV、Refs [1]–[7]；**Fig. 5**、**Table I**、**Eq. (17)**、**Fig. 6** [pdf:p4 Table I, Fig. 5, Fig. 6] | T_1 开路 v_as, v_bs（示 PAVM 7 次截断）；Table I 性能表；误差式与曲线 | **必看 Table I 原图**（文本层全缺表数据），核验 Fig. 5/6 |
