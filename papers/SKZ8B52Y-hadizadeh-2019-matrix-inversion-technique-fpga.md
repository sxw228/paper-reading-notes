# A Matrix-Inversion Technique for FPGA-Based Real-Time EMT Simulation of Power Converters

**作者**：Ali Hadizadeh, Matin Hashemi, Mohammad Labbaf, Mostafa Parniani
**出处**：IEEE Transactions on Industrial Electronics, Vol. 66, No. 2, pp. 1224–1234, Feb. 2019
**年份**：2019
**DOI**：10.1109/tie.2018.2833058
**Zotero key**：SKZ8B52Y
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高频（50–100 kHz）变流器实时 EMT 仿真需步长快于开关频率 20–100 倍 [pdf:p1 Sec. I]。ADC 开关模型虽使导纳矩阵恒定但引入人工振荡与虚拟损耗；FSM 法状态数随开关数指数增长；两态开关模型更准但导纳矩阵 $A$ 时变，Gauss–Seidel/Jacobi 迭代法需加寄生电容保收敛，Gauss–Jordan 求解步长仍偏大 [pdf:p1 Sec. I] [pdf:p9–p10 Sec. VI]。本文提出面向 FPGA 的改进 Sherman–Morrison–Woodbury（SMW）实时矩阵求逆法，在低存储、无附加寄生参数且不依赖先验开关策略下实现小步长求解 [pdf:p1 Abstract]。

### 方法机制
1. **开关与节点建模**：开关导通为 $R_{on}$ 串 $V_{on}$，关断为 $R_{off}=\infty$（或有限值）、$V=0$ [pdf:p2 Fig. 1(a)]。IGBT/二极管对（含可选 RC 缓冲）及 L/C 元件经后向欧拉离散为诺顿等效，形成 $n$ 节点方程 $Ax=b$，$A$ 随 $w$ 位开关状态字 $\sigma$ 变化 [pdf:p2–p3 Sec. II]。
2. **恒定基准分步 SMW**：为免由 $A_{k-1}^{-1}$ 递推累积浮点误差及扰动列数 $d$ 不定，改为每拍从恒定预存 $A_{base}^{-1}$ 出发，按 $\sigma$ 与基准的失配数 $S$ 拆成 $S$ 次单开关秩二更新（固定 $d=2$）[pdf:p3–p4 Sec. III-B–C]。单开关仅改 $A$ 中 4 元，$U(n\times 2),V(2\times n)$ 稀疏；全开关关断（阻断模式）因不直接求 $A^{-1}$ 仍能正确求解 [pdf:p2 Footnote 1] [pdf:p4 Fig. 3–Fig. 4]。
3. **动态步长、双基准与 $D^{-1}$ 查表**：步长 $\tau=\tau_1+S\tau_2$ 于拍初确定，借 I/O 寄存器与外部定步长解耦（ADC/DAC 可按 $\tau_{min}=\tau_1$ 运行），亦支持定步长 $\tau_{max}$；因离散等效电阻依赖 $\tau$，需为 $S_{max}+1$ 种步长各预存 $A_{base}^{-1}$ [pdf:p4 Sec. III-D] [pdf:p5 Footnote 2]。互补双基准 $\sigma_{base1},\sigma_{base2}$ 使 $S_{max}=w/2$ [pdf:p4–p5 Sec. III-E]。$2\times 2$ 矩阵 $D^{-1}$ 可离线预计算去重，以一级 12 位指针表 + 二级数据表存储，存储受限时可关闭改在线算 [pdf:p5–p6 Sec. III-F–G]。
4. **稀疏并行核与 10 项全相联 Cache**：$V_i A_{k,i-1}^{-1}$ 仅做行选且 $U_i$ 稀疏，全并行更新延迟 $\tau_2=5$ 拍（访存与计算重叠）[pdf:p6 Fig. 7]。因 $\sigma$ 常多拍不变，设 10 项全相联 Cache 存 $(\sigma, A^{-1})$；因计算态 C（$\tau_1+S\tau_2$）与复用态 R（$\tau_1$）步长不同致 $A$ 不同，增设中间态 I：复用上拍输出，同时以 $\tau_1$ 版 $A_{base}^{-1}$ 和第二套 $D^{-1}$ 表算出适配 $\tau_1$ 的 $A_k^{-1}$ 写入 Cache，命中后步长降至 $\tau_1$ [pdf:p6–p7 Sec. III-H]。

### 精确边界条件
- **已验证范围**：① 三相两电平背靠背变流器（$w=12,n=11$）于 Xilinx XC7VX485T 200 MHz 单精度浮点实现，与 50 kHz SPWM 实物在稳态、电网电压斜坡、调制比突变、负载突变下对比 [pdf:p7–p9 Sec. IV]；② A 相接地故障稳定性仿真 [pdf:p8–p9 Fig. 13]；③ 200 kHz 下与 PSCAD 离线对比 [pdf:p10 Fig. 14]；④ 三电平 NPC 背靠背（$w=24,n=21$）无 $D^{-1}$ 表及半并行扩展评估 [pdf:p9 Sec. V]。
- **显式前置条件**：反并联二极管通断依上拍结果预判，求解后校验并在下拍修正；步长内开关切换延至下拍捕获 [pdf:p2 Footnote 1] [pdf:p8 Sec. IV-B]；单精度乘、加/减 IP 为 1 周期延迟（2/1 个 DSP），全并行需 $O(n^2)$ DSP [pdf:p7 Sec. IV-A] [pdf:p9 Sec. V]。
- **未涵盖或未报告**：无器件级暂态、损耗与热模型 [pdf:p10 Sec. VI]；未报告 ADC/DAC 型号、I/O 延迟及闭环 HIL 实测；200 kHz PSCAD 与接地故障未单列误差（Table V 未含）；NPC 未报告波形误差且未重申 FPGA 型号（承接 XC7VX485T）[pdf:p9 Sec. V]；阻断模式与无缓冲工况无实测波形 [pdf:p2 Sec. II-A]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与配置
- **开关对离散模型** [pdf:p2 Eq. (1)–(3)]：$R_{SW}(k)=R_{IGBT}\parallel R_{Diode}\parallel \beta_2 R_{sn}$，$I_{SW}(k)=\frac{1}{\beta_1}v_{SW}(k-1)-\frac{1}{\beta_2}i_{SW}(k-1)+\frac{V_{IGBT}}{R_{IGBT}}-\frac{V_{Diode}}{R_{Diode}}$，$\beta_2=1+\frac{\tau}{R_{sn}C_{sn}}$，$\beta_1=\beta_2(R_{IGBT}(k-1)\parallel R_{Diode}(k-1)\parallel R_{sn})$；无缓冲见 Eq. (3)。
- **改进 SMW 与步长模型（5 ns 时钟）** [pdf:p2–p9 Eq. (4)–(15)]：$A_{k,i}^{-1}=A_{k,i-1}^{-1}-A_{k,i-1}^{-1}U_i D_i^{-1} V_i A_{k,i-1}^{-1}$，$D_i=I+V_i A_{k,i-1}^{-1}U_i$（$A_{k,0}^{-1}=A_{base}^{-1}, S\le w/2$）；$\tau_{min}=\tau_1=5(3+\lceil\log_2 n\rceil)\text{ ns}$，$\tau_{max}=5(3+\lceil\log_2 n\rceil+\frac{w}{2}c)\text{ ns}$，有 $D^{-1}$ 表 $c=5$（2 乘 2 加 1 减），无表 $c=11$（4 乘 4 加 2 减 1 除），再减半 SMW 并行度 $c=14$。12 开关未去重 $D^{-1}$ 共 19,032 项（上界 $\frac{w}{2}2^w\cdot 128$ bit），去重后 3,553 项 [pdf:p5 Sec. III-F] [pdf:p8 Sec. V]。
- **实验配置（Fig. 10(b)）** [pdf:p7–p8 Sec. IV]：XC7VX485T，Vivado，200 MHz 单精度浮点；$V_{in}=220\text{ V}$，$f_{in}=50\text{ Hz}$，$L_{filter}=L_{load}=1.2\text{ mH}$，$C_{DC-link}=4.7\text{ mF}$，$R_{load}=25\ \Omega$（双 $50\ \Omega$ 并联，突变至 $50\ \Omega$），$m_{source}=0.6$，$m_{load}=0.9$（突变至 $0.4$），$f_{sw-source}=f_{sw-load}=50\text{ kHz}$，$R_{snubber}=100\text{ k}\Omega$，$C_{snubber}=250\text{ nF}$。

### 核心量化表（高清原图核验）

| 指标 | 背靠背 ($w=12,n=11$, 有表) | 背靠背 (无表) | 三电平 NPC ($w=24,n=21$, 全/半并行, 无表) | Gauss–Jordan [26] | 源页 |
|---|---|---|---|---|---|
| $\tau_{min}$ / $\tau_{max}$ | 35 ns (7 拍) / 185 ns ($\tau_2=25\text{ ns}$) | 35 / 365 ns | 40 ns / 700 ns (880 ns) | 590 ns ($w=12$) / 1200 ns (NPC) | [pdf:p7 Table II] [pdf:p9 Sec. V] |
| $\tau_{avg}$ | 35.3 / 35.4 / 35.6 / 35.6 ns | 未报告 | 47 ns / 49 ns | 同固定步长 | [pdf:p7 Table III] [pdf:p9 Sec. V] |
| DSP / LUT / Reg | 762(27%) / 116,670(38%) / 68,920(11%) | 未报告 | DSP 80%/41%; LUT 85%/44%; Reg 35%/16% | 同阶 $O(n^2)$，未单列 | [pdf:p7 Table I] [pdf:p9 Sec. V] |
| 片上存储 | 1,202 / 37,080 Kbit (3%) | 未报告 | 2% / 2% | 全存 $A^{-1}$ 需 15.5 Mbit | [pdf:p7 Table I] [pdf:p7 Table IV] [pdf:p9 Sec. V] |

- **存储与实测误差**：Table IV（1,202 Kbit）：$A_{base}^{-1}$ 53、$D^{-1}$ 指针 223、两套 $D^{-1}$ 数据各 444、Cache $A^{-1}$ 38 Kbit [pdf:p7 Table IV]。Table V（A 相负载电流相对 50 kHz 实测平均绝对误差）：稳态 `0.009`、电网电压变化 `0.021`、负载突变 `0.027`、调制比突变 `0.025 p.u.` [pdf:p8 Table V]。
- **原稿口径微差**：① 摘要与正文称平均步长约 36 ns，Table III 明细为 35.3–35.6 ns [pdf:p1 Abstract] [pdf:p7 Table III]；② 正文称全存 $A^{-1}$（15.5 Mbit）为预存 $D^{-1}$ 的 14 倍，Table IV 中 $D^{-1}$ 项共 1,111 Kbit、总存储 1,202 Kbit [pdf:p7 Sec. IV-A] [pdf:p7 Table IV]；③ 电网电压斜坡正文称 0.5 s（1→0.625 p.u.），Fig. 12 子图横轴为 0.02–0.2 s [pdf:p8 Sec. IV-B] [pdf:p9 Fig. 12]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 章节与核心图表 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 题名、作者、刊期、贡献与倍率声称 | 核对元数据与定位 |
| [pdf:p2] | Sec. II, Fig. 1, Eq. (1)–(4), Fn. 1 | 开关与缓冲离散模型、阻断模式与二极管机制 | 核对 Eq. (1)–(3) 及阻断模式 |
| [pdf:p3] | Sec. II-B, III-A–C, Fig. 2, Eq. (5)–(7) | 背靠背拓扑与离散电路（12 开关 11 节点）、标准 SMW | 核对基准拓扑与 SMW 符号 |
| [pdf:p4] | Sec. III-C–E, Fig. 3–4, Eq. (8) | 单开关稀疏 $U,V'$、改进 SMW 伪代码与动态步长 | 核对稀疏结构与算法流程 |
| [pdf:p5] | Sec. III-E–F, Fig. 5–6, Eq. (9), Fn. 2 | 步长演化图、双基准、$D^{-1}$ 两级查表与多版 $A_{base}^{-1}$ | 核对去重数与两级寻址 |
| [pdf:p6] | Sec. III-G–H, Fig. 7–8, Eq. (10)–(11) | FPGA 并行核框图、5/11 拍延迟、Cache 三态 FSM | 核对 $\tau_2$ 延迟与 C/I/R 状态机 |
| [pdf:p7] | Sec. III-H, IV-A–B, Fig. 9, Table I–IV | 总体架构框图；图片嵌入表 Table I–IV | 必看高清图：文本层缺失 Table I–IV |
| [pdf:p8] | Sec. IV-B, V, Fig. 10–11, Table V, Eq. (12)–(13) | 实物台架与参数表、IGBT #7 波形、图片表 Table V | 必看高清图：文本层缺失参数表/Table V |
| [pdf:p9] | Sec. V–VI, Fig. 12–13, Eq. (14)–(15) | 四工况 A 相电流实测对比、接地故障波形、NPC 扩展 | 核对暂态吻合与 NPC 资源折中 |
| [pdf:p10] | Sec. VI–VII, Fig. 14, Refs [1]–[9] | 200 kHz PSCAD 对比波形、相关工作详比与结论 | 核对 200 kHz 波形与综述对比 |
| [pdf:p11] | Refs [10]–[37], Biographies | 参考文献 [10]–[37] 与作者简介 | 溯源对比文献 [17], [24]–[26] |
