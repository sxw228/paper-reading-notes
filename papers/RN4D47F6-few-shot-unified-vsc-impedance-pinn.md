# Few-Shot Data-Driven Modeling of Unified Grid Tied VSCs for Multioperation Impedance Identification Based on PINN

**作者**：Han Li, Heng Nian, Ling Zhan, Bin Hu, Meng Li
**出处**：IEEE Transactions on Industrial Electronics, Vol. 72, No. 7, pp. 6957–6968（早见公开 2024-12-12）
**年份**：2025
**DOI**：10.1109/tie.2024.3508059
**Zotero key**：RN4D47F6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题与方法机制
商用并网 VSC 参数与控制黑箱，单工况扫频耗时且变工况失效；ANN/BPNN 需海量样本且难跨机迁移，已有 FNN/PINN 先验局限于特定拓扑且层与公式无严格对应 [pdf:p1–p2 Sec.I]。
1. **统一先验解耦**：将 PLL/下垂/VSG 同步环统一为工作点线性相角扰动式，联立主电路与辅助环推得 $dq$ 有理多项式导纳，解耦工作点向量 $x$ 与参数/频率系数 $A_k,B_k$，经固定矩阵转序域幅相；不同 VSC 差异仅在有效项数 $M$ [pdf:p2–p5 Sec.II–III]。
2. **双分支五隐层 PINN+Dropout**：按正文 III.B.1 节，Layer I（输 $I_d,I_q,U_d$，20 神经元）拟合 $x$；Layer II（输 $f_p$，20 神经元）拟合 $a_k,b_k$ 接 Layer III（8 单元拟合 $A_{1-4},B_{1-4}$）；Layer I/II 后加 Dropout 调丢弃率裁冗余（例：18 项→0.1，19 项→0.05）；Layer IV（4 神经元）算 $Y_{dq}$，Layer V（8 神经元）输出序导纳对数幅相 [pdf:p4–p5 Sec.III.B]。
3. **迁移学习**：白箱 VSC I 仿真 80 工况预训练基础模型；对黑箱目标机，复制 Layer I/II 权重偏置并调 Dropout 微调，复制冻结 Layer V，用少量实测数据微调其余层 [pdf:p5–p7 Sec.III.B–IV]。

### 精确边界条件
- **已验证**：690 V/1.5 MW、50 Hz 三相 VSC，$f_p\in[1,200]$ Hz；CHIL 同构异参（VSC I→II，27 工况）与异构异参（PLL+L→VSG+LCL VSC III，36 工况），测试集 $I_d\in[0.02,1]$ pu（步 0.02）、$I_q=0,U_d=1$ pu、$f_p$ 步 1 Hz；5.4 mH 电感 GNC 稳定性评估 [pdf:p6–p11 Sec.IV–V]。
- **前置条件**：单一 VSC 多工况中参数不变（变更须重建）；阶数 ≤20；高信噪比扫频（5 V 约 1% 串联正弦注入、测装阻抗远小于 VSC、单频测 3 次平均）[pdf:p3–p7 Sec.III–IV]。
- **未涵盖/未报告**：>200 Hz、不平衡电网、多机并联与全功率实物台架；训练/验证划分比、激活函数、最优 Dropout 率/学习率、推理耗时、$I_q\ne0$ 或 $U_d\ne1$ 误差及 Case II 训练耗时 [pdf:p6–p10 Sec.IV–V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（页图核校）
- **统一解耦模型**：同步环 $\Delta\theta=[f_{din}/f_{did},f_{qin}/f_{qid}]\Delta I_{dq}^s+[f_{dvn}/f_{dvd},f_{qvn}/f_{qvd}]\Delta U_{dq}^s$（涵 PLL/下垂/VSG 式 (1)–(5)）[pdf:p2 Eq.5]；辅助环 $F_i\Delta i_{dq}^s=F_u\Delta u_{dq}^s+\Delta\theta f_\theta$ [pdf:p3 Eq.10]；令 $g_{ik}=A_k^Tx,g_{vk}=B_k^Tx$，则 $Y_{dq}$ 四元素为 $x^T(A_aB_b^T-A_cB_d^T)x/[x^T(A_1A_4^T-A_2A_3^T)x]$（下标 4123/4224/1331/1432）；序变换 $Y_{pn}=A_zY_{dq}A_z^{-1},A_z=[1,j;1,-j]/\sqrt{2}$ [pdf:p3–p4 Eq.13–17]。
- **损失与扫频**：$\text{MSE}=\sum_{op,f}(y_{f,op}^t-y_{f,op}^m)^2/(F_nN)$；$f_p$ 与 $f_p-2f_1$ 双注入 FFT 得 $Y_{pn}=(V_pI_n-I_pV_n)/\Delta_V,Y_{nn}=(V_pI_{n2}-I_{p2}V_n)/\Delta_V$（$\Delta_V=V_pV_{n2}-V_{p2}V_n$），$Y_{pp}=(I_p-Y_{pn}V_{p2})/V_p,Y_{np}=(I_{n2}-Y_{nn}V_{n2})/V_n$ [pdf:p6 Eq.20–22]。

### 实验配置与参数（均 690 V/1.5 MW）
- **基础机与台架**：VSC I（Simulink，PLL+L，$V_{dc}=1150$ V，$L=0.416$ mH，$K_{pllp/i}=0.1578/1.984,K_{ip/i}=3.2043/603.36$）80 工况（$f_p$ 步 2 Hz，$I_d$ 0.1–0.9 步 0.2，$I_q$ 0–0.9 步 0.3，$U_d$ 0.85–1.15 步 0.1），训/验 MSE $3.09\times10^{-6}$/$7.37\times10^{-6}$ [pdf:p6 Table I]。CHIL：Typhoon 602+、TMS320F28335/Spartan 6 XC6SLX16、DL750；MATLAB（Ryzen 9 4900HS @ 3 GHz）`trainlm`/200 epoch，Case I ~97 min [pdf:p7 Fig.3]。
- **目标机**：VSC II（PLL+L）：$L=2.1$ mH，$K_{pllp/i}=0.4734/5.952,K_{ip/i}=16.0215/3016.8$，27 工况（$f_p$ 步 5 Hz，$I_d$ 步 0.4，$I_q$ 0–0.8 步 0.4，$U_d$ 0.9–1.1 步 0.1）[pdf:p6–p7 Table I]；VSC III（VSG+LCL）：$f_s=5$ kHz，$V_{dc}=1500$ V，$L=80$ mH，Conductor $C=74$ mF，3 mΩ，$D_q=0.02,J=2,k_{vp/i}=0.59/736$，36 工况（$I_q$ 0–0.9 步 0.3，余同 I）[pdf:p8 Table III]。

### 核心量化表（Case I 基准 27 ops/1.08k [pdf:p8 Table II]；Case II 未单列样本 [pdf:p10 Table IV]）

| 案 | 模型 | 同量/同精度 Ops(样本) | 幅值 dB | 相位 deg |
| :---: | :--- | :---: | :---: | :---: |
| I | **Proposed** | 27 (1.08k) | 0.04 | 0.26 |
| I | FNN[20] | 27 / 140 (5.6k, 5×) | 3.03 / 0.08 | 48.52 / 0.36 |
| I | BPNN[15] | 27 / 384 (15.36k, 14×) | 5.07 / 0.10 | 57.89 / 0.32 |
| I | ANN[14] | 27 / 324 (12.96k, 12×) | 4.28 / 0.10 | 52.12 / 0.36 |
| I | PINN[21] | 27 / 48 (1.92k, 2×) | 0.25 / 0.05 | 0.97 / 0.24 |
| II | **Proposed** | 36 | 0.04 | 0.23 |
| II | PINN[21] | 36 | 0.22 | 1.16 |
| II | FNN[20] | 36 / 140 | 2.73 / 0.05 | 25.21 / 0.22 |
| II | BPNN[15] | — / 384 | — / 0.04 | — / 0.27 |

- **峰值与 GNC**：Case I 误差集中 <100 Hz，峰值 <[0.3 dB, 1 deg] [pdf:p7–p8 Sec.V.A]；Case II $Y_{pp}$ 峰值 ≤0.3 dB/≤1 deg（FNN 近 20 dB/200 deg）[pdf:p9 Sec.V.B]。1 s 接 5.4 mH 后，VSC II 奈氏图穿 (-1,0) 于 23/77 Hz，PCC 失稳，FFT 证 23/77 Hz（基波 532.5，THD 99.99%）；VSC III 未穿 (-1,0)，扰动后稳 [pdf:p10–p11 Fig.9–13]。
- **原稿微差**：(1) 正文 Layer I 输工作点、Layer II 输 $f_p$，Fig. 1 互换 [pdf:p4–p5 Fig.1]；(2) IV.A/Fig. 2 称 Adam+BOA，V.A 称 `trainlm` [pdf:p5–p7 Sec.IV–V]；(3) 式 (8)(9) 复用 $H_1$（下文写 $H_1$–$H_3$），式 (12)–(14) 混用 $g_u/g_v$ 与 $U/V$，式 (18) 含 $U_q$ 而网络输 $(I_d,I_q,U_d,f_p)$ [pdf:p3–p4 Sec.II–III]；(4) Table III 未拆 LCL 双电感/$D_p$ 且 $C$ 拼作 Conductor [pdf:p8 Table III]；(5) V.C 两机误印 $I_d=1,I_d=0$ pu，VSC II 首句误提 VSC I [pdf:p10–p11 Sec.V.C]；(6) 结论称减数 4–5×，正文对 PINN/FNN 称 2–5× [pdf:p8 Sec.V.A] [pdf:p11 Sec.VI]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与内容 | 直看场景 |
| :--- | :--- | :--- |
| [pdf:p1 Sec.I] | 题名、作者、TIE 卷期、动机 | 题录背景 |
| [pdf:p2 Eq.1–5] | 综述；PLL/下垂/VSG 同步环式 | 同步环式 |
| [pdf:p3 Eq.6–15] | 辅助环、式 (7) 变换、$dq$ 解耦 | 解耦记号 |
| [pdf:p4 Fig.1] | 序变换式；PINN/Dropout/迁移图 | 拓扑图注 |
| [pdf:p5 Fig.2] | Layer II–V、Dropout；双轨流程 | 层与流程 |
| [pdf:p6 Table I] | VSC I/II 参数；MSE 与双注入式 | 参数扫频 |
| [pdf:p7 Fig.3–4] | 5 V 注入；CHIL 照；`trainlm`；FNN | 台架基准 |
| [pdf:p8 Table II–III] | Fig. 5；Case I RMSE；VSC III 参数 | Case I 表 |
| [pdf:p9 Fig.6–7] | VSC I/III 导纳；FNN VSC III 误差 | 异构差异 |
| [pdf:p10 Table IV] | Fig. 8；Case II RMSE；VSC II 失稳 | Case II 表 |
| [pdf:p11 Fig.11–13] | VSC II FFT（23/77 Hz）；VSC III 稳 | FFT 结论 |
| [pdf:p12 Ref.14–31] | 对标文献 [14][15][20][21] 简介 | 追溯 DOI |
