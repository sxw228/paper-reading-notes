# Unified Real-Time Simulation Method for DC/DC Conversion Systems Consisting of Cascaded Dual-Port Submodules

**作者**：Zirun Li, Jin Xu, Pan Wu, Guojie Li, Keyou Wang, Yiming Yang, Jie Du
**出处**：IEEE Transactions on Industrial Electronics, Vol. 70, No. 11, Nov. 2023
**年份**：2023
**DOI**：10.1109/tie.2022.3227269
**Zotero key**：PZAPQ5B3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
串并联级联 PET 与 DC/DC 系统包含 ISOS、ISOP、IPOP、IPOS 四类端口连接；传统详细 EMT 模型绑定特定子模块与固定级联形式，拓扑切换需重构、节点分析串行难并行、多模块受 FPGA 资源制约 [pdf:p1–p2 Sec.I]。本文构建统一双端口 EMT 实时仿真法，在不重构模型的前提下还原内部高频开关波形并扩大 FPGA 可仿真模块数 [pdf:p1 Abstract] [pdf:p2 Sec.I-II]。

### 方法机制
三阶段对应三层模型 [pdf:p2 Fig.1, Sec.II]：
1. **离散模型（并行节点分析）**：以含 $k:1$ 理想变压器与漏感的 9 节点 DAB 为例，以原边电流 $I_3$ 增广至 10 阶并消元得含变比矩阵 $Y$ [pdf:p3 Eq.(1)-(4)] [pdf:p4 Eq.(5)-(6)]；结合关联矩阵 $M$ 与历史电流通式，将传统 4 步串行求解重构为状态（$P$）与输出（$Q$）解耦的 2 步并行结构 [pdf:p3 Fig.2] [pdf:p4 Eq.(7)-(16)]。
2. **双端口等效模型**：对 $P,Q$ 分块分离端口量 $(V_{port},I_{port})$ 与内部支路量 $(V_{INT},I_{INT})$，单模块以 $I_h$ 为状态、$I_{ex}$ 为输入独立计算 [pdf:p4–p5 Sec.III-C, Eq.(17)-(19)]。
3. **系统统一模型**：串联端口等效戴维南电路、并联端口经 $I_{ex}=Y_{ex}V_{ex}$ 等效诺顿电路 [pdf:p5 Fig.3, Eq.(20)-(22)] [pdf:p6 Eq.(23)-(24)]。四类结构状态变量不变，按表 I 切换已知/待求端口量并与外部电路交替求解；内部高频支路经块对角矩阵 $E,F$ 并行回算 [pdf:p6 Table I, Eq.(25)-(27)] [pdf:p9 Fig.9]。

### 精确边界条件
- **已验证范围**：CPU-FPGA 平台实测 ISOP/IPOP 稳态与 20 kHz 开关波形 [pdf:p6 Sec.V] [pdf:p7 Fig.5]；ISOP 对标 PSCAD 4.6 验证启动、降压、直流短路、负载阶跃四暂态 [pdf:p7 Fig.6]；3 模块漏感失配验证均压控制 [pdf:p8 Fig.7]；ISOP 验证 3～50 模块扩展性与资源对比 [pdf:p6 Table II] [pdf:p8 Fig.8, Sec.V-D]。
- **显式前置条件**：开关按二值电阻导纳建模（$R_{on},R_{off}$ 见下表），变压器等效为漏感加理想变压器 [pdf:p3 Sec.III-A] [pdf:p6 Table II]；系统与外部电路交替求解（图 9 标注 $I_{in}^t,V_{out}^t,I_h^t$ 取自 `From last loop`）[pdf:p6 Sec.IV-A] [pdf:p9 Fig.9]；FPGA 用 32 位定点数并按数据范围定标 [pdf:p8 Sec.V-D]。
- **本文未涵盖或未报告**：ISOS 与 IPOS 仅入表 I 框架，无波形与资源实测 [pdf:p6 Table I] [pdf:p7 Sec.V-A]；未报告相对 PSCAD 的定量误差指标 [pdf:p7 Fig.6]；未披露式 (14) 实际积分法（仅引 `[2]`）、PSCAD 步长、FPGA 时钟/流水线周期、32 位定点数 Q 格式、开关矩阵存储/BRAM 及各模块数精确 Slice/DSP 数值 [pdf:p4 Eq.(14)] [pdf:p6 Sec.V] [pdf:p8 Fig.8, Sec.V-D]；无 PHIL 或实物样机验证。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **变压器消元**：$Y V_n = I_n$，$Y = [I - K^T(K Y_n^{-1} K^T)^{-1} K Y_n^{-1}]^{-1} Y_n$ [pdf:p3 Eq.(2)-(4)] [pdf:p4 Eq.(5)-(6)] [pdf:p9 Eq.(A1)-(A6)]。
2. **并行重构与双端口等效**：$[I_h(t+\Delta t);0;0]=P[I_h;I_{ex};0]$，$[V_b;I_b]=Q[I_h;I_{ex};0]$（$Q=[M^T Y^{-1} M;\; Y_b M^T Y^{-1} M+E]$，$P=[(\alpha+\beta)Y_b M^T Y^{-1} M+\beta]$，$I_h=[I_{hC};I_{hL}]$，$I_{ex}=[I_{in};I_{out}]$，$M$ 为 $9\times 12$ 矩阵）；分块得 $I_h(t+\Delta t)=P_{11}I_h+P_{12}I_{ex}$，$[V_{port};I_{port}]=[Q_{11};Q_{21}]I_h+[Q_{12};Q_{22}]I_{ex}$ [pdf:p4 Eq.(7)-(16)] [pdf:p5 Eq.(17)-(19)] [pdf:p9 Eq.(A8)]。
3. **系统端口与内部回算**：串联 $V_{series}=A I_h + B I_{ex}$、$I_{series}=I_{ex}$（$A=[Q_{11\_1}\cdots Q_{11\_m}]$，$B=[\sum Q_{12\_j}]$）；并联 $V_{parallel}=V_{ex}$、$I_{parallel}=C I_h + D V_{ex}$（$I_{ex}=Y_{ex}V_{ex}$）；内部 $[V_{INT};I_{INT}]=E I_h + F I_{ex}$（$E=\mathrm{diag}([Q_{31\_j};Q_{41\_j}])$）[pdf:p5 Eq.(20)-(22)] [pdf:p6 Eq.(23)-(27)]。

### 实验配置（表 I、表 II 为图像表，均已核验自原页）
- **平台与对照**：Xilinx Kintex-7 XC7K410T FPGA（拓扑 250 ns，32 位定点，DSP48 为 25×18 乘法器）+ Intel i7-3610QE CPU（SPS 控制 50 $\mu$s）+ Tektronix 示波器（25.0 MS/s，主时基 4.00 ms，100× 缩放 40.0 $\mu$s）；离线基准 PSCAD/EMTDC 4.6（64-b，i5-8500 CPU）[pdf:p5 Fig.4] [pdf:p6 Sec.V] [pdf:p7 Fig.5] [pdf:p8 Sec.V-D]。
- **表 I 变量映射** [pdf:p6 Table I]：ISOS 求 $[V_{in},V_{out}]^T$ 知 $[I_{in},I_{out}]^T$；ISOP 求 $[V_{in},I_{out}]^T$ 知 $[I_{in},V_{out}]^T$；IPOS 求 $[I_{in},V_{out}]^T$ 知 $[V_{in},I_{out}]^T$；IPOP 求 $[I_{in},I_{out}]^T$ 知 $[V_{in},V_{out}]^T$。

### 核心量化表

| 类别 | 参数 / 指标 | 原文报告数值 / 形态 | 证据位置 |
|---|---|---|---|
| 额定参数 | 输出功率 / $V_{in}$ / $V_{oref}$ / 负载 | 2 kW / 400 V / 200 V / 20 $\Omega$ | [pdf:p6 Table II] |
| 元件参数 | $C_{in}$ / $C_{out}$ / 漏感 $L_s$ / 变比 $k$ | 30 $\mu$F / 400 $\mu$F / 160 mH（见注记） / 2:1 | [pdf:p6 Table II] |
| 开关步长 | $f$ / $R_{on}$ / $R_{off}$ / $\Delta t$ / 模块数 | 20 kHz / $10^{-3}\ \Omega$ / $10^6\ \Omega$ / 250 ns / 3～50 | [pdf:p6 Table II] |
| 暂态工况 | 4 类暂态 + 3 模块均压失配 | 0 s 启动；0.1 s 降 15% 至 170 V；0.25 s 经 1 $\Omega$ 短路 2 ms；0.4 s 负载 20→10 $\Omega$；漏感 $-5\%/0\%/+5\%$ 于 0.2 s 投均压 | [pdf:p7 Fig.6] [pdf:p8 Fig.7] |
| 步长性能 | 统一模型 50 模块 / 详细模型 3 模块最小步长 | 233 ns（全范围 <250 ns） / 原文漏印数值（见注记） | [pdf:p8 Sec.V-D] |
| 硬件容量 | XC7K410T 250 ns 最大模块数 | 详细模型 11 模块 vs 统一模型 50 模块（结论称效率约高 5 倍） | [pdf:p8 Fig.8, Sec.V-D] [pdf:p9 Sec.VI] |
| 定量误差 | 相对 PSCAD 数值误差 | 原文未报告（仅波形叠绘） | [pdf:p7 Fig.6] |

> **原稿口径与印刷注记**：① 式 (24) 印作 $C=[P_{11\_1}\cdots P_{11\_m}]$、$D=[\sum P_{12\_j}][Y_{inj}]$，而式 (19) 端口电流系数为 $Q_{21},Q_{22}$、式 (22) 矩阵为 $Y_{ex}$ [pdf:p5 Eq.(19)(22)] [pdf:p6 Eq.(24)]；② 表 II 漏感印作 `160 mH` [pdf:p6 Table II]；③ 第 8 页右栏原句 `"The minimum real-time simulation time-step of the detailed model with three submodules is"` 后空白无数值与句号，属源 PDF 排版漏印 [pdf:p8 Sec.V-D]；④ Sec.II-A 概述称模块参数相同，Sec.V-C 则验证了 $\pm 5\%$ 漏感差异工况 [pdf:p2 Sec.II-A] [pdf:p8 Sec.V-C]；⑤ 图 1/式 (8) 单模块仅含 $C_{in},L_s$ 两储能历史电流，表 II 同时列出 $C_{in},C_{out}$ [pdf:p2 Fig.1] [pdf:p4 Eq.(8)] [pdf:p6 Table II]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 关键资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、脚注、Sec.I | IEEE TIE Vol.70 No.11（2023.11 刊，2022.12 在线），PET 四类级联结构背景 | 核对题录、作者单位与背景 |
| [pdf:p2] | **Fig. 1**、Sec.I–II | 三阶段统一框架与 DAB 9 节点编号（①～⑨）、$Y_1\sim Y_8$、$I_{hC}/I_{hL}$ 伴随电路 | 核查单模块接线与节点编号 |
| [pdf:p3] | **Fig. 2**、Eq.(1)–(4) | 节点分析 4 步串行→2 步并行→双端口简化框图；10×10 增广矩阵 Eq.(3) | 核对增广矩阵符号与并行流程 |
| [pdf:p4] | Sec.III-B、Eq.(5)–(16) | 消元导纳 Eq.(6) 与离散状态/输出矩阵 $P,Q$ 及历史电流式 Eq.(14) | 复核矩阵 $Y,P,Q$ 数学推导 |
| [pdf:p5] | **Fig. 3**、**Fig. 4**、Eq.(17)–(22) | 四结构与戴维南/诺顿等效框图；实验平台实拍；单模块分块与串联公式 | 核对端口切换逻辑与实验台 |
| [pdf:p6] | **Table I/II**、Eq.(23)–(27)、Sec.V | 图像型表 I/II（文本层缺失）；并联/内部回算公式与 CPU-FPGA 平台参数 | **必看原页**：查表 I/II 与 Eq.(24) |
| [pdf:p7] | **Fig. 5**、**Fig. 6**、Sec.V-A/B | ISOP/IPOP 四通道示波器实拍（含 20 kHz 开关电压）；ISOP 与 PSCAD 四工况对比 | 核验示波器刻度与暂态重合度 |
| [pdf:p8] | **Fig. 7**、**Fig. 8**、Sec.V-C/D | 漏感失配均压波形；Slice/DSP48 线性增长曲线（11 vs 50 模块）；233 ns 与漏印句 | **必看原页**：核对资源斜率与漏印处 |
| [pdf:p9] | **Eq.(A8)**、**Fig. 9**、Appendix | $9\times 12$ 关联矩阵 $M$；ISOP FPGA 并行程序框图（标 `From last loop`）；Eq.(5)→(6) 推导 | 核对 FPGA 数据流与矩阵 $M$ |
| [pdf:p10] | Ref.[6]–[28]、前五作者简历 | 文献 [6]–[28]（含团队前期工作 [2][23][24][27]）与前五作者简历 | 追溯团队前期算法与引文 |
| [pdf:p11] | 后两位作者简历 | Yiming Yang、Jie Du 个人简历与照片，无正文技术内容 | 确认末页无附表或勘误 |
