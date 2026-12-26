# Recursive Multi-Channel Prony for PMU

**作者**：Jalal Khodaparast, Olav Bjarte Fosso, Marta Molinas
**出处**：IEEE Transactions on Power Delivery, Vol. 39, No. 2, pp. 693–705 (Apr. 2024)
**年份**：2024
**DOI**：10.1109/tpwrd.2023.3335999
**Zotero key**：V6Z6HNCB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
Prony 算法具频率自适应性，但单通道 Prony 对噪声敏感，SNR=30 dB 时 TVE 即超 IEEE C37.118.1 的 1% 稳态限值 [pdf:p1 Sec. I] [pdf:p5 Sec. V-A]。广义多通道 Prony（G-MCP）融合多通道抑噪，但大矩阵求逆或迭代导致计算量随通道数骤增，难实时运行 [pdf:p1 Sec. I] [pdf:p4–p5 Sec. IV]。本文在会议版 [20] 基础上提出递推多通道 Prony（R-MCP），以逐点递推替代滑窗求逆，并增加两项自适应策略改善暂态与带宽 [pdf:p2 Sec. I] [pdf:p3–p4 Sec. III]。

### 方法机制
1. **两阶段加权递推多通道估计**：同一电压或电流由单 PMU 的 $M$ 通道同步采样，按噪声方差 $\delta_m^2$ 构对角阵 $\boldsymbol{R}$，以加权递推最小二乘逐点更新，免重叠窗与大矩阵求逆 [pdf:p2–p3 Sec. III] [pdf:p5–p6 Sec. V-B]。每步三阶段：第一步由 Eq. (11)–(14) 更新 $\boldsymbol{k}_1, \alpha_1, \boldsymbol{A}=\boldsymbol{w}_1, \boldsymbol{P}_1$；第二步解 Eq. (7) 求共轭根 $Z_1, Z_1^*$；第三步再由 Eq. (11)–(14) 更新 $\boldsymbol{k}_2, \alpha_2, \boldsymbol{H}=\boldsymbol{w}_2, \boldsymbol{P}_2$ [pdf:p3 Algorithm 1]。
2. **自适应遗忘因子**：减小 $\lambda$ 缩短阶跃调节时间但增大稳态误差或超调 [pdf:p3 Fig. 1] [pdf:p10 Sec. V-H1]。第三步按误差 $\alpha_2$ 调 $\lambda_2$：$\alpha_2>0.5$ 时减 0.01，否则加 0.01（Fig. 4 置于 `For loop (i=1:100)` 内） [pdf:p4 Fig. 4]。
3. **自适应根配置**：正弦调制（功率振荡）下估计频率波动使根偏离单位圆 [pdf:p3–p4 Fig. 2–Fig. 3]。算法按 ROCOF 判定（Fig. 4 印作 `0.1<ROCOF>10`），触发 `Flag=1` 时将根强制约束在单位圆上 [pdf:p4 Fig. 4]。

### 精确边界条件
- **已验证范围**：① MATLAB 合成测试（50 Hz、1 kHz、100 fps）：1–4 通道对比 G-MCP、10% 幅值与 $10^\circ$ 相角阶跃、1 Hz/s 斜坡、2 Hz 调制、49.5 Hz 偏频（对比多通道 DFT 与卡尔曼滤波） [pdf:p5–p8 Sec. V-A–V-F]；② PSCAD IEEE 39 节点（60 Hz、46 kHz、100 fps），Bus 14 四通道电流（SNR 20–50 dB）送 MATLAB 并在 10–70 dB 对比 6 法 [pdf:p9 Sec. V-G]；③ 墨西哥故障电流实测（60 Hz、48 点/周期，加 $10^{-3}, 10^{-4}$ 噪声）MATLAB 离线对比 8 法 [pdf:p10 Sec. V-H1–V-H2]；④ NTNU 母线电压（50 Hz、100 点/周期）由 NI cRIO-9076（NI-9239, NI-9225）采集并在 LabVIEW 在线处理 [pdf:p11–p12 Sec. V-H3]。
- **显式前置条件**：PMU 通道须充足（三相电压与电流用 4 通道需至少 24 通道） [pdf:p2 Sec. I]；需已知通道噪声方差构 $\boldsymbol{R}$ [pdf:p3 Eq. (10)]；模型阶数固定 $L=2$ [pdf:p2 Sec. II]；作者指出递推法固有局限：长时运行可能丢失相位估计、误差跨步传播，且多通道测单量降低 PMU 测他参灵活性 [pdf:p5 Sec. IV]。
- **本文未涵盖或未报告**：正文 Sec. V 未单列 Table IV 中谐波与次/间谐波测试方程与波形 [pdf:p12 Table IV]；实测无真值参考故未算 TVE（改用 EI），亦未报 cRIO 至笔记本通信与 LabVIEW 实测单帧延迟 [pdf:p9–p12 Sec. V-H]；未给 $\boldsymbol{R}$ 在线辨识、初值及 $\lambda_2$ 限幅 [pdf:p3–p4 Algorithm 1, Fig. 4]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **单通道基波 Prony（$L=2$）** [pdf:p2 Eq. (1)–(9)]：$y(nT)=0.5 h Z_1^n+0.5 h^*(Z_1^*)^n$，$Z_1=e^{(\alpha_1+j\omega_1)T}$，$h=M_1 e^{j\phi_1}$；特征多项式 $F(z)=(z-Z_1)(z-Z_1^*)=z^2+a_1 z+a_2$，依次由 $\boldsymbol{Y}=\boldsymbol{Q}\boldsymbol{A}$ 求 $\boldsymbol{A}=[a_1, a_2]^T$、求根 $Z_1$、由 $\boldsymbol{Y}=\boldsymbol{J}\boldsymbol{H}$ 求 $\boldsymbol{H}=[h, h^*]^T$。
- **加权递推多通道更新（R-MCP）** [pdf:p3 Eq. (10)–(14)]：$\boldsymbol{R}=\mathrm{diag}(\delta_1^2,\dots,\delta_M^2)$，
  $$\boldsymbol{k}(n)=\frac{\lambda^{-1}\boldsymbol{P}(n-1)\boldsymbol{u}(n)}{\boldsymbol{R}+\lambda^{-1}\boldsymbol{u}(n)^T\boldsymbol{P}(n-1)\boldsymbol{u}(n)}, \quad \alpha(n)=d(n)-\boldsymbol{u}(n)^T w(n-1)$$
  $$w(n)=w(n-1)+k(n)\alpha(n), \quad P(n)=\lambda^{-1}P(n-1)-\lambda^{-1}k(n)u(n)^T P(n-1)$$
  其中 $d(n)$ 为实测值，$w(n)$ 为待估向量（分别对应 $\boldsymbol{A}, \boldsymbol{H}$），$\lambda$ 为遗忘因子 [pdf:p3 Sec. III]。
- **实测重构误差（EI）** [pdf:p10 Eq. (21)]：$\hat{y}(t)=\hat{M}e^{-\hat{\alpha}t}\cos(2\pi\hat{f}t+\hat{\theta})$，$\mathrm{EI}=\mathrm{mean}(|y(t)-\hat{y}(t)|)$。

### 实验配置
- **合成基准（MATLAB）**：$f_0=50\text{ Hz}$，采样 $1\text{ kHz}$，窗长 $20\text{ ms}$，报告率 $100\text{ fps}$，四通道方差 $10^{-4}\text{–}10^{-7}$ [pdf:p5–p8 Eq. (16), (20)]。阶跃 Eq. (17)：Test1 $k_x=0.1, k_a=0$，Test2 $k_x=0, k_a=\pi/18$（原文印作 $10^0$） [pdf:p7]；斜坡 Eq. (18) $R_f=1\text{ Hz/s}$ [pdf:p7]；调制 Eq. (19) $f_m=2\text{ Hz}, k_x=k_a=0.1$（原文排印作 $f_m=2=2\pi/\omega_m$ 且首项缺下标 $m$） [pdf:p8]；偏频 Eq. (20) $f=49.5\text{ Hz}$ [pdf:p8]。
- **系统仿真与实测**：PSCAD IEEE 39 节点（60 Hz、46 kHz、100 fps，Bus 14 四通道 SNR = 20–50 dB）送 MATLAB [pdf:p9]；墨西哥电网 1 s 故障电流（60 Hz、2,880 点、含 300 Hz 5 次谐波，加 $10^{-3}, 10^{-4}$ 噪声）于 Intel Core 2 Duo T9550 离线运行 [pdf:p10]；NTNU 母线电压（50 Hz、100 点每周期）由 NI cRIO-9076（NI-9239, NI-9225）经以太网送 Dell E5470（i7-6820HQ, 16 GB RAM）LabVIEW 在线计算 [pdf:p11]。

### 核心量化结果表

**表 A：G-MCP 与 R-MCP（1–4 通道）TVE 与 FLOPs** [pdf:p6 Table I]

| 通道 | G-MCP TVE% | G-MCP FLOPs | R-MCP TVE% | R-MCP FLOPs |
|---|---:|---:|---:|---:|
| 1-ch | 0.2151 | 71,516 | 3.5850 | 171 |
| 2-ch | 0.0658 | 539,780 | 0.3620 | 336 |
| 3-ch | 0.0205 | 1,788,844 | 0.2126 | 589 |
| 4-ch | 0.0063 | 4,202,708 | 0.0388 | 887 |

> 注：Fig. 5 [pdf:p5] 纵轴为 $\times 10^4$（10 通道 G-MCP 约 $4\times 10^4$），与 Table I [pdf:p6] 的 $71{,}516\text{–}4{,}202{,}708$ 存在明显量级差异；R-MCP 在 $N=10, 20$ 下 FLOPs 重合 [pdf:p5 Fig. 5]。

**表 B：离线实测（1 s、2,880 点）9 法 EI 与耗时** [pdf:p10 Table III]

| 方法 | EI (p.u) | 耗时 (s) | 方法 | EI (p.u) | 耗时 (s) |
|---|---:|---:|---|---:|---:|
| Classical Prony [12] | 0.0309 | 0.4333 | Shank [25] | 0.1599 | 1.0946 |
| Multi-Channel Prony [13] | 0.0139 | 1.790 | Kalman-Taylor [23] | 0.0195 | 0.1075 |
| R-MCP (Proposed) | 0.0151 | 0.701 | Fourier-Kalman-Taylor [26] | 0.0137 | 2.1978 |
| Least square [24] | 0.0455 | 0.0564 | Modified-Kalman-Taylor [27] | 0.0182 | 0.2759 |
| Fourier-Taylor [24] | 0.0270 | 0.1419 | — | — | — |

> 注：R-MCP 单点折算延迟 $0.701/2880=0.000243\text{ s}$，低于 60 fps 限值（P 级 $0.033\text{ s}$、M 级 $0.0833\text{ s}$） [pdf:p10–p11]。正文称 Fourier-Kalman-Taylor（0.0137）与本文（0.0151）最准，表内亦列 Multi-Channel Prony [13] 为 0.0139 [pdf:p10 Table III]。

**表 C：IEEE C37.118.1 测试指标汇总（R-MCP / 标准限值）** [pdf:p7 Table II] [pdf:p12 Table IV]

| 测试项 | R-MCP 结果 | 标准上限 |
|---|---|---|
| 幅值阶跃（Test1, +10%） | RT 0.00235 s；DT 0.0005 s；O/US 4%；FRT 0.009 s；ROCOF-RT 0.009 s | RT 0.034 s；DT 0.0025 s；O/US 5%；FRT 0.07 s；ROCOF-RT 0.08 s |
| 相角阶跃（Test2, $10^\circ$） | RT 0.00195 s；DT 0.0016 s；O/US 0%；FRT 0.008 s；ROCOF-RT 0.008 s | 同上 |
| 频率斜坡 / 带宽 / 偏频 | FE 0.0075 Hz / TVE 0.02% / TVE 0.02% | FE 0.01 Hz / TVE 3% / TVE 1% |
| 谐波 / 次与间谐波 | TVE 0.001% / TVE 0.001%（正文未单列细节） | TVE 1% / TVE 1% |
| 报告延迟 / 在线 EI | RL 0.000243 s / NTNU 在线 $\mathrm{EI}_{\max}=0.01\text{ p.u.}$ | RL 0.033 s / 未报告 |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 核心证据 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | 标题、摘要、Sec. I | 题录、DOI、单/多通道 Prony 动机 | 核对出处与背景 |
| [pdf:p2] | Sec. I–III, Eq. (1)–(9) | 相对 [20] 的 5 项增量、24 通道假设、单通道推导 | 核查增量与矩阵式 |
| [pdf:p3] | Sec. III, Eq. (10)–(14), Alg. 1, Fig. 1 | 噪声阵 $\boldsymbol{R}$、递推式、伪代码、$\lambda$ 柱状图 | 复现递推与 $\lambda$ 权衡 |
| [pdf:p4] | Sec. III-2, Fig. 2–4, Sec. IV 始 | 调制误差曲面、根漂移（轴标 ohm）、完整流程图 | 必看：自适应逻辑 |
| [pdf:p5] | Sec. IV–V-A, Fig. 5–6, Eq. (15) | 1–10 通道 FLOPs（$\times 10^4$）、递推局限、50/30 dB 误差 | 核查 FLOPs 量级差 |
| [pdf:p6] | Sec. V-B, Fig. 7, Table I, Eq. (16) | 四通道成帧示意、1–4 通道 TVE 与 FLOPs 嵌入表 | 必看：Table I 数值 |
| [pdf:p7] | Sec. V-C–D, Fig. 8–9, Table II, Eq. (17)–(18) | TVE–FLOPs 曲线、阶跃 5 指标嵌入表、斜坡图（实绘 FE/RFE） | 必看：Table II 与 Fig. 9 |
| [pdf:p8] | Sec. V-E–F, Fig. 10–11, Eq. (19)–(20) | 3% TVE 误差管、49.5 Hz 偏频对比 DFT 与卡尔曼 | 核查误差管与偏频 |
| [pdf:p9] | Sec. V-G, Fig. 12–14 | IEEE 39 节点拓扑、电流估计、7 法 SNR 10–70 dB 曲线 | 核查低 SNR 对比 |
| [pdf:p10] | Sec. V-H1–H2, Eq. (21), Fig. 15–16, Table III | EI 定义、墨西哥电流与 FFT、离线幅值、9 法对比嵌入表 | 必看：Table III 数据 |
| [pdf:p11] | Sec. V-H3, Fig. 17–20 | 延迟 0.000243 s、cRIO-9076 实物照、在线电压/幅值/频率 | 核查实验台与波形 |
| [pdf:p12] | Sec. V-H3, Table IV, Fig. 21, Sec. VI | 标准测试总表（嵌入图，含谐波项）、在线 EI（峰值 0.01）、结论 | 必看：Table IV 总表 |
| [pdf:p13] | References [3]–[27]、作者简介 | 25 篇参考文献与作者履历 | 追溯基线文献 |
