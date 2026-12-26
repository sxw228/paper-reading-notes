# Electromagnetic Oscillation Stabilizer for Large-Scale Power Electronics-Dominated Power Systems in LTP Framework–Part II: Generalized Periodic Stabilization Control and Design

**作者**：Buyang Du, Jianhang Zhu, Jiabing Hu, Zeren Guo, Yingbiao Li, Jianbo Guo
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 11, pp. 17186–17202
**年份**：2025
**DOI**：10.1109/TPEL.2025.3588607
**Zotero key**：472N844P
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模电力电子主导电力系统（PEPS）在电磁时间尺度因开关与多频耦合呈线性时周期（LTP）小信号特性 [pdf:p1–p2 Sec. I]。现有 LTI 或虚拟阻抗（VI）电磁振荡阻尼器（EOS）忽略高低频耦合、缺乏大系统多 PCC 选址理论、阻抗判据易误判且无法任意配置 LTP 特征值；既有连续时间 LTP 周期镇定控制（PSC）则需全状态反馈、严苛假设或 $O(n^4)$ 计算量 [pdf:p2 Sec. I] [pdf:p4 Sec. II-B]。承接 Part I 的模态可控性（MOC）与可观性（MOO）选址，本文（Part II）解决大规模 LTP 系统的 EOS 结构与参数设计 [pdf:p1 Abstract] [pdf:p2–p3 Sec. I]。

### 方法机制
1. **扩展 SSPH 输出反馈**：证得 LTP 系统可观当且仅当 $(\Phi(T,0), W_o(T,0))$ 可观（Theorem 5）[pdf:p4 Sec. III-A] [pdf:p14 Appendix B]；结合周期输入 Eq. (9) 与输出积分 Eq. (12) 建立增广离散 LTI 模型 Eq. (13)–(15)，证得原系统可控可观且 $0\notin\Lambda(\Phi(T,0))$ 时非零极点可控可观（Theorem 6），可用估计器 Eq. (16) 与反馈 Eq. (17) 任意配置闭环极点（Theorem 7）[pdf:p4–p5 Sec. III-A] [pdf:p14–p15 Appendix C]。
2. **实 Floquet–Lyapunov 变换与降阶**：经实化变换 Eq. (2)–(4) 得实块对角阵 $J$ 形式 Eq. (21)，按 Part I 的 MOC 与 MOO 选取针对弱阻尼模态 $\lambda_{pd}$ 的 $u_1(t)$、$y_1(t)$，化为 $n_{pd}$ 维简化模型 Eq. (23)，快衰减模态 $z_2(t)$ 视为扰动 [pdf:p3 Sec. II-A] [pdf:p5–p6 Sec. III-B]。
3. **广义 PSC 与带通解耦**：反馈通路串联二阶带通滤波器 Eq. (26) 抑制 $z_2(t)$，结合 Eq. (24)–(25) 与 Eq. (27) 推导低维离散模型 Eq. (28)–(29) 并设计输出反馈，大系统复杂度由 $O(n^4)$ 降至 $O(n^3)$，按 Fig. 4 直接部署而无需选 PCC [pdf:p6–p8 Sec. III-C, IV-A] [pdf:p15 Appendix D]。

### 精确边界条件
- **已验证范围**：393 阶（$n=393, n_{pd}=2$）真实 PEPS（含 1000/500/220/110 kV 电网、6000 MW LCC-HVDC、5 座光伏 T/U/V/W/X 与 2 座火电 R/S），完成特征值分析、电磁暂态仿真与 RT-LAB（OP5600）+ DSP（TMS320F28335）HIL 实验，覆盖 Case 1 与 Case 2 及 TVC 参数切换与单相接地瞬时短路 [pdf:p7–p12 Sec. IV] [pdf:p15 Appendix E]。
- **显式前置条件**：系统对 $\lambda_{pd}$ 可控可观 [pdf:p3 Sec. I] [pdf:p6–p7 Sec. III-C]；需先建立含 VSC 与 LCC 交直流动态的 LTP-SSM 并完成 Part I 选址 [pdf:p6 Fig. 4] [pdf:p8 Sec. IV-A]；带通中心频率 $\omega_n$ 按目标振荡频率整定 [pdf:p6 Sec. III-C] [pdf:p13 Sec. V]；本文采用控制点与反馈量同站折中配置（PV 电站 T）以规避广域通信延迟 [pdf:p13 Sec. V]。
- **本文未涵盖或未报告**：系统一次参数、HIL 平台细节与完整符号表见 Part I，本文未重列 [pdf:p7 Sec. IV] [pdf:p11 Sec. IV-C] [pdf:p14–p15 Appendix A, E]；未报告控制器矩阵 $K$、$L$ 数值、离线设计耗时、DSP 实时步长及资源占用；更广工况鲁棒性与多 EOS 协调列为未来工作 [pdf:p13–p14 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **LTP 系统与实 Floquet–Lyapunov 变换** [pdf:p3 Eq. (1)–(4)]：$\dot{x}=A(t)x+B(t)u,\ y=C(t)x$（周期 $T$，$x\in\mathbb{R}^n$）；经 $x=U(t)z$（$\dot{U}=AU-UJ,\ V=U^{-1}$）化为 $\dot{z}=Jz+VBu,\ y=CUz$，共轭 Floquet 指数 $\lambda_c$ 对应 $2\times 2$ 实块 $[\text{Re}(\lambda_c),\text{Im}(\lambda_c);-\text{Im}(\lambda_c),\text{Re}(\lambda_c)]$。
- **扩展 SSPH 周期律与闭环极点** [pdf:p4–p5 Eq. (9), (12)–(18)]：$t\in[iT,(i+1)T]$ 内取 $u(t)=B^T(t)\Phi^T((i+1)T,t)\xi_i$，$\eta_i=\int_{(i-1)T}^{iT}\Phi^T(\tau,(i-1)T)C^T(\tau)y(\tau)d\tau$，得 $\tilde{x}_{i+1}=A_e\tilde{x}_i+B_e\xi_i,\ \eta_i=C_e\tilde{x}_i$；配估计器 $\hat{z}_{i+1}=(A_e-LC_e)\hat{z}_i+B_e\xi_i+L\eta_i$ 与 $\xi_i=K\hat{z}_i$，闭环极点为 $\Lambda(\ln(A_e-B_eK)/T)\cup\Lambda(\ln(A_e-LC_e)/T)$。
- **降阶 PSC 与带通滤波器** [pdf:p6 Eq. (23)–(29)] [pdf:p15 Eq. (45)–(53)]：保留 $n_{pd}$ 维模态 $\dot{z}_1=J_1 z_1+\tilde{B}_{11}(t)u_1$，串联 $F(s)=\frac{k\omega_n s}{s^2+k\omega_n s+\omega_n^2}$，得低维离散模型 $\tilde{z}_{i+1}=\tilde{A}_e\tilde{z}_i+\tilde{B}_e\xi_i,\ \eta_i=\tilde{C}_e\tilde{z}_i$（$E_1$–$E_3, W_1$–$W_3$ 见 Appendix D，用步长 $1\times 10^{-4}$ 矩形积分计算 [pdf:p7 Sec. III-C]）。

### 实验配置与基线设置
- **算例与工况（Table II 与 Appendix E）**：Case 1 光伏出力 T 1400、U 240、V 50、W 320、X 150 MW；火电 R 180、S 220 MW；LCC-HVDC 6000 MW。Case 2 光伏增至 T 1480、U 300、V 80、W 380、X 160 MW（火电与 HVDC 出力不变），LCC-HVDC 直流电压控制（DVC）参数改为 $(0.46, 20)$ [pdf:p7 Table II] [pdf:p15 Appendix E]。
- **扰动与控制器参数**：PV 电站 T 的 VSC 端电压控制（TVC）参数由 $(1,100)$ 切至 $(1\times 4.7, 100\times 4.7)$ 激发失稳（Case 1 于 4 s 切换、5.5 s 投入 EOS；Case 2 于 5 s 切换、5.6 s 投入）；短路测试为先投入 PSC-EOS，3.5 s 切 TVC、4.0 s 于滤波电容后施加单相接地瞬时短路 [pdf:p8–p11 Sec. IV]。两类 EOS 均按 Case 1 设计并在 Case 2 固定参数 [pdf:p8 Sec. IV-B]：PSC-EOS 装于 PV 电站 T，反馈 $i_{fd-T}^p$、输出 $U_{t\_T}^c$，$\omega_n=38\times 2\pi\ \text{rad/s}, k=0.1$，目标极点 $-20\pm j70$；VI-EOS 基线选 PCC1（PV 电站 T），反馈 $i_f$、经带通（$\omega_n=88\times 2\pi\ \text{rad/s}, k=0.1$）、$R_{VI}$ 与坐标变换注入 $e_d^{pc}, e_q^{pc}$，经 $R_{VI}\in[0,0.5]\ \text{p.u.}$ 寻优取最大阻尼比 $R_{VI}=0.03\ \text{p.u.}$；另设 PCC2（PV 电站 X）对照 [pdf:p8–p9 Sec. IV-A, IV-B] [pdf:p13 Sec. IV-D]。
- **HIL 平台与原稿微差注记**：HIL 采用 RT-LAB（OP5600，双 Intel i7 6 核 3.3 GHz CPU）+ DSP（TMS320F28335）[pdf:p11 Sec. IV-C]。注记原文两处微差：Sec. IV-B 开头称电磁暂态仿真用 MATLAB 与 Simulink [pdf:p8 Sec. IV-B]，而同节 Figs. 9–10 正文称在 RT-LAB 实现 [pdf:p9 Sec. IV-B]；Sec. IV-C-1) 误将 Case 1 VI-EOS 结果写作 Fig. 18，按图注实为 Fig. 17 [pdf:p11–p12 Figs. 17–18]。

### 核心量化表

| 对比维度 | 常规 SSPH [33] 或无 EOS | VI-EOS（基线，PCC1，$R_{VI}=0.03\ \text{p.u.}$） | 本文广义 PSC-EOS（PV 电站 T） | 证据页 |
|---|---|---|---|---|
| 控制机制与求解条件 | 全状态反馈；需全系统可控 | 需选 PCC；LTI 框架 | 输出反馈；仅需对 $\lambda_{pd}$ 可控可观 | [pdf:p7 Table I] |
| 计算复杂度（$n=393, n_{pd}=2$） | $O(n^4)$，约 $2.4\times 10^{10}$ | 原文未报告 | $O(n^3)$，约 $1.4\times 10^8$ | [pdf:p7 Sec. III-C, Table I] |
| Case 1 主导特征值 | 无 EOS：$0.43\pm j73.59$（失稳，138 Hz） | $-7.62\pm j60.99$（稳定，裕度有限） | $-19.89\pm j72.26$（目标 $-20\pm j70$） | [pdf:p8–p9 Sec. IV-A, IV-B] |
| Case 2 主导特征值 | 无 EOS：$8.51\pm j71.05$（失稳，140 Hz） | $0.77\pm j64.08$（失稳，抑制失败） | $-6.87\pm j62.58$（稳定，有效抑制） | [pdf:p10 Sec. IV-B, Fig. 12] |
| 单相接地瞬时短路（Case 1 与 Case 2） | 原文未报告 | 原文未报告 | 振荡在 1 s 内有效衰减（仿真与 HIL 均稳） | [pdf:p10–p12 Figs. 11, 15, 18, 21] |
| 选址变化（PCC2：PV 电站 X） | 不适用 | 大幅调节 $R_{VI}$ 仍几乎不影响失稳特征值 | 无需选 PCC（由 Part I MOC-MOO 确定） | [pdf:p8 Sec. IV-A] [pdf:p13 Sec. IV-D] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与视觉资产 | 内容要点 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | Part II 题名、摘要、单位；四类抑制路线与 EOS 四项准则 | 核对 Part II 定位与引用 |
| [pdf:p2] | Sec. I（续） | LTI-VI 四大局限与既有连续时间 LTP-PSC 文献评述 | 核对综述分类与对比 |
| [pdf:p3] | Sec. I–II，Eqs. (1)–(7) | 两项贡献；LTP 模型、实化变换、Grammian 与 Theorem 1–2 | 核对实化变换与定理 |
| [pdf:p4] | Sec. II-B/III-A，Figs. 1–2 | Fig. 1 传统与扩展 SSPH 框图；Fig. 2 流程；Eqs. (8)–(13) | 核对全状态与输出反馈 |
| [pdf:p5] | Sec. III-A/B，Eqs. (14)–(22) | 增广矩阵、Theorem 6–7 与证明；实变换模态分块 Eq. (22) | 核对极点分离与降阶 |
| [pdf:p6] | Sec. III-B/C，Figs. 3–4 | Fig. 3 广义 PSC 框图；Fig. 4 流程图；带通与 Eqs. (23)–(29) | 核对控制链路与流程 |
| [pdf:p7] | Sec. III-C/IV，Tables I–II | 复杂度量化对比；**Table I** 与 **Table II**（均为嵌图表格） | 必看原图：文本层为空 |
| [pdf:p8] | Sec. IV-A/B，Figs. 5–6 | **Fig. 5** PEPS 单线图与 PCC1/PCC2；**Fig. 6** VSC、两类 EOS 与故障点 | 必看原图：核查拓扑接线 |
| [pdf:p9] | Sec. IV-B-1)，Figs. 7–10 | Case 1 特征值（Fig. 7）、VI 根轨迹（Fig. 8）与时域 FFT（Figs. 9–10） | 核对 Case 1 裕度与频谱 |
| [pdf:p10] | Sec. IV-B，Figs. 11–14 | Case 1 短路（Fig. 11）；Case 2 特征值（Fig. 12）与时域 FFT（Figs. 13–14） | 核对 Case 2 VI 失稳 |
| [pdf:p11] | Sec. IV-B/C，Figs. 15–17 | Case 2 短路（Fig. 15）；HIL 配置；Case 1 HIL 实拍（Figs. 16–17） | 核对 HIL 与 Fig. 17/18 笔误 |
| [pdf:p12] | Sec. IV-C/D，Figs. 18–21 | Case 1 短路 HIL（Fig. 18）、Case 2 HIL（Figs. 19–21）；Sec. IV-D 对比 | 核对 Case 2 HIL 实拍 |
| [pdf:p13] | Sec. IV-D、V、VI | PCC2 失效与鲁棒性；Sec. V 整定、延迟本地化与硬件复杂度；结论 | 核对边界与讨论要点 |
| [pdf:p14] | Sec. VI、App. A–C | 未来工作；**Appendix A 符号表**（嵌图）；Theorem 5–6 证明 Eqs. (30)–(42) | 核对嵌图符号与证明 |
| [pdf:p15] | App. C–E，Refs [1]–[18] | Theorem 6 证明；$E_1$–$E_3, W_1$–$W_3$ Eqs. (43)–(53)；Case 2 DVC 参数 | 复现积分公式与参数 |
| [pdf:p16] | Refs [19]–[48]，作者简介 | 参考文献 [19]–[48] 与 Buyang Du、Jianhang Zhu、Jiabing Hu 简介 | 追查核心引文与背景 |
| [pdf:p17] | 作者简介（续） | Zeren Guo、Yingbiao Li、Jianbo Guo 简介 | 核对作者机构归属 |
