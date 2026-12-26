# Suppression of Chattering in the Real-Time Simulation of the Power Converter

**作者**：Chen Liu, Hao Bai, Rui Ma, Yaoqiang Wang, and Fei Gao
**出处**：IEEE Transactions on Power Electronics, Vol. 36, No. 10, pp. 11944–11952, October 2021
**年份**：2021
**DOI**：10.1109/tpel.2021.3069099
**Zotero key**：E87DFKRD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
FPGA 亚微秒（<500 ns）电力电子实时仿真中，轻载断续导通模式（DCM）下二极管自然换流转闭锁态时，定步长无法落零且无迭代以上拍状态判模态存一步时延，使电流跨零变号并在两导通态间高频抖振，致大误差或失稳 [pdf:p1–p2 Sec.I-A]。迭代法限次数且拖慢步长；高阻态（HZ）法依赖特定拓扑且需闭锁方程 f2，难统一建模 [pdf:p2 Sec.I-B]。

### 方法机制
所提零点调节（ZR）法含预测、校正与零点调节单元 [pdf:p3–p4 Sec.II]：
1. **统一 CCM 预测–校正**：显式 PC 方程 Eq.(7) 同拍并行算预测值 $x_{n+1}^p$ 与校正值 $x_n$，以线性保护函数 $g^p(t_{n+1},x)$ 预估 $g(t_{n+2},x)$ [pdf:p3 Eq.7–8]。Eq.(9)–(10) 仅用 CCM 导通函数 f1/f3 省去 f2；Ron/Roff 下消去单桥臂 `[OFF,OFF]` 态，缩减逆矩阵表 [pdf:p4 Sec.II-B] [pdf:p7 Sec.III-B]。
2. **三步调节状态机**：当 $g^p,g$ 分居 $[-\alpha,\alpha]$ 异侧时置 flag=1，按 Table I 钳位：① 第 1 点（t_n）置 sgn=1，强赋 $[x_n,x_{n+1}^p]=[\beta,-\beta]$ 或 $[-\beta,\beta]$，使下拍用不同导数；② 第 2 点（t_{n+1}）若 sgn=1 且 flag=0，置 sgn=2 并反号赋值；③ 第 3 点（t_{n+2}）若 sgn=2 且保护函数同号，置 sgn=3 并赋 $\pm\alpha$ 防无 f2 偏差，随后退出 [pdf:p3 Table I] [pdf:p4 Sec.II-B]。
3. **单周期 FPGA 架构**：Eq.(9)–(10) 仅赖上拍 $[x_{n-1},x_n^p]$，在 LabVIEW SCTL 并行运行；零点单元无乘加，步长同 FE（100 ns），DSP48 翻倍 [pdf:p4 Fig.4] [pdf:p6 Fig.8–9]。

### 精确边界条件
- **已验证范围**：无驱动轻载 4-QC（不控整流）与开环 SLR（10 kHz，Ro=1/20/80 Ω）；ISF 与 Ron/Roff 模型；NI 7975R（XC7K410T）100 ns SCTL，对比 100 ns FE、500 ns 5 次迭代 BE 及 Simulink 参考 [pdf:p1 Fig.1] [pdf:p5–p7 Sec.III]。
- **显式前置条件**：线性保护函数 $g=Cx+D$（电感电流）；需预设 $\alpha,\beta$，不消除振荡而将幅值箝位于 $\pm\beta$；Ron/Roff 需预存 $A_N^{-1}$ 表 [pdf:p3 Eq.5] [pdf:p4 Sec.II-D] [pdf:p7 Sec.III-B]。
- **本文未涵盖或未报告**：原文未报告 ADC 模型、Ron/Roff 阻值、4-QC 源 u_s1 参数、Simulink 求解器/步长、SLR 误差百分比、4-QC 资源、$\alpha/\beta$ 解析规则、>10 kHz/闭环/多变换器实测及数值位宽（仅 Fig.4 标 `DP-based`）[pdf:p4 Fig.4] [pdf:p5–p8 Sec.III]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **起点判定**：$g(t_{n+1},x)=Cx_n+D$，$g^p(t_{n+1},x)=Cx_{n+1}^p+D$；$(g^p>\alpha \land g<-\alpha)$ 或 $(g^p<-\alpha \land g>\alpha)$ 时 flag=1，否则 0 [pdf:p3 Eq.5–11]。
- **统一 CCM 更新**：$x_n=x_{n-1}+h f_1(t_n,x_n^p)$（$g^p\ge 0$，否则 f3）；$x_{n+1}^p=x_{n-1}+2h f_1(t_{n-1},x_{n-1})$（$g\ge 0$，否则 f3）[pdf:p3 Eq.9–10]。
- **SLR-MNA 求解**：$[V_{n(n)};I_{w(n)}]=A_N^{-1}[J_{n(n)};V_{ws(n)}]$（预测分支同构），$V_n=[V_1..V_6]^T, I_w=[I_1,I_d]^T, J_n=[0,0,i_{Lr},-i_{Lr},0,0]^T, V_{ws}=[V_{dc},u_{co}]^T$，$A_N$ 为 8×8 矩阵 [pdf:p7 Eq.16–18]。

### 实验配置
- **平台**：NI PXIe-8135 + NI 7975R（XC7K410T：508,400 Regs、63,550 Slices、254,200 LUTs、795 BRAMs、1,540 DSP48s）+ NI 5741（200 MHz）+ LabVIEW SCTL/RT + 示波器 [pdf:p5 Fig.7(b)]。
- **参数**：4-QC L_s1=3.4e-3 H, C_d=3e-3 F, R_s1=1e-5 Ω, R=100 Ω, α=1e-3 A, β=1e-4 A [pdf:p1 Fig.1] [pdf:p4 Sec.II-D]；SLR（开环 10 kHz, 死区 500 ns）Vdc=200 V, Lr=10e-6 H, Cr=20e-6 F, Co=2100e-6 F, Ro=1/20/80 Ω [pdf:p5 Fig.7(a)]。

### 核心量化表

| 算例/模型 | 方法 | 步长(ns) | DSP48/BRAM/LUT/Reg(%) | 精度与抖振（相对 Simulink） | 证据 |
|---|---|---:|---|---|---|
| 4-QC/ISF | FE(无ZR) | 100 | 原文未报告 | i_s1 抖振；U_cd 误差达 5% | [pdf:p2 Fig.2] |
| 4-QC/ISF | ZR | 100 | 原文未报告 | i_s1 ±1e-4 A；U_cd <0.2% | [pdf:p4–p5 Fig.5–6] |
| 4-QC/Ron-Roff | FE(无ZR) | 100 | 原文未报告 | i_s1 抖振；U_cd 误差达 20% | [pdf:p2 Fig.2] |
| 4-QC/Ron-Roff | ZR | 100 | 原文未报告 | i_s1 ±1e-4 A；U_cd 0.3% | [pdf:p4–p5 Fig.5–6] |
| SLR/ISF | FE | 100 | 1.30/11.40/17.00/8.30 | 80 Ω 抖振与电压偏差大 | [pdf:p6 Fig.9–11] |
| SLR/ISF | BE(5迭代) | 500 | 6.50/11.40/~19.10*/~8.3–8.5* | 1/20 Ω 较准；80 Ω 偏差大 | [pdf:p6 Fig.9–11] |
| SLR/ISF | ZR | 100 | 2.60/11.40/17.70/8.60 | 80 Ω 稳于 -1e-4 A，贴合参考 | [pdf:p6 Fig.9–11] |
| SLR/Ron-Roff | FE | 100 | 2.40/11.40/17.00/8.30 | 80 Ω 抖振与电压偏差大 | [pdf:p7–p8 Fig.12–14] |
| SLR/Ron-Roff | BE(5迭代) | 500 | 12.20/11.40/32.60/8.50* | 80 Ω 仍现大误差 | [pdf:p7–p8 Fig.12–14] |
| SLR/Ron-Roff | ZR | 100 | 4.80/11.40/25.50/8.60 | 80 Ω 限 ±1e-4 A，贴合参考 | [pdf:p7–p8 Fig.12–14] |

*原稿微差注记*：① Fig.9/12 带 `*` 标签轻度重叠 [pdf:p6 Fig.9] [pdf:p7 Fig.12]；② Fig.6 与正文以百分数称 `Absolute Error(%)` [pdf:p4–p5 Fig.6]；③ Eq.(12) 末项印 D1^p（对照 Eq.13 为 D3）、Eq.(14) 电容印 Ucr、Eq.(15) 分母均印 Lr [pdf:p5 Eq.12–15]；④ Table I 退出条件印 t_{n+4}/t_{n+3}（正文述 t_{n+2}），Table II/III 同名且 Table II 第 4 行重印 `<0`，Sec.III-B 错指 Table II 为 Ron/Roff 表（实为 ISF 表，阻值在 Table III）[pdf:p3 Table I] [pdf:p7 Table II–III]；⑤ 正文与 Fig.8 多处图/式号错引（4↔5、8↔9、5↔6、β→Eq.12–13、Fig.13(d) 图例印 `ZE method`），p8 末段将 Fig.13(d) 兼记 ±1e-4 与 -1e-4（原图 Fig.10(d) 稳于 -1e-4 A，Fig.13(d) 为 ±1e-4 A 交替）[pdf:p6–p8 Sec.III]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与资产 | 展示内容 | 建议直看场景 |
|---|---|---|
| [pdf:p1 题头/Fig.1] | 题名/作者/出处；4-QC 参数与导通路径 | 核对 4-QC 参数（文本层缺失）与路径 |
| [pdf:p2 Fig.2/Eq.1–3] | 4-QC 100 ns FE 抖振及放大图；综述 | 查看抖振形态与一步时延成因 |
| [pdf:p3 Fig.3/Table I] | 过零邻域图；**图片表 Table I**；Eq.4–11 | 复现 ZR 状态机（文本层缺失 Table I） |
| [pdf:p4 Fig.4–5] | ZR 并行框图（`DP-based`）；4-QC 抑制波形 | 核对并行架构与 4-QC 抑制效果 |
| [pdf:p5 Fig.6–7/Eq.12–15] | 4-QC 误差图；SLR 参数与 NI 实拍；ISF 式 | 核对误差、SLR 参数、平台与公式笔误 |
| [pdf:p6 Fig.8–11] | LabVIEW SCTL 框图；ISF 资源与多负载波形 | 核对 LabVIEW 实现、ISF 资源与精度 |
| [pdf:p7 Table II–III/Fig.12–13] | **图片表 Table II/III**；MNA 逆表与资源/波形 | 复现 MNA、核对 Table II/III 与资源 |
| [pdf:p8 Fig.14/Sec.III-C–IV] | SLR Ron/Roff 电压波形；总结、结论、Refs 1–9 | 核对轻载电压失真与两模型权衡 |
| [pdf:p9 Refs 10–16/简介] | 文献 10–16（HZ、PC、NI 手册）与作者简介 | 追溯前序 PC 法与硬件参考出处 |
