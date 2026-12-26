# Machine Learning Based Modeling for Real-Time Inferencer-in-the-Loop Hardware Emulation of High-Speed Rail Microgrid

**作者**：Songyang Zhang, Tian Liang, Tianshi Cheng, and Venkata Dinavahi
**出处**：IEEE Journal of Emerging and Selected Topics in Industrial Electronics, Vol. 3, No. 4, Oct. 2022
**年份**：2022
**DOI**：10.1109/JESTIE.2022.3179959
**Zotero key**：88NW8NQG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统 EMTP 算力受限，难兼顾高速铁路（HSR）微网系统级（1 μs）与器件级（50 ns）实时仿真；集中式黑箱网络（LNN）冗余耗资源，离线模型无法跟踪老化与温湿度漂移 [pdf:p1–p2 Sec. I–II]、[pdf:p8–p9 Sec. IV-B]。
- **ML 建模演进**：单矩阵 LNN 依电磁暂态机理稀疏分块为串/并联子网 PNN，再将参数输入内化为恒定权重与偏置得 PNNCF，以部分通用性换取低资源与低延迟 [pdf:p2–p3 Sec. II, Fig. 1]。
- **HSR 微网解耦与建模**：全网经传输线建模（TLM）沿直流母线解耦 [pdf:p3–p4 Sec. III, Fig. 2]：ATRUS 拆为 10 kV 移相变压器、双整流器与 LC 滤波器 ANN，ESS 拆为变换器、电感与蓄电池（图中建变换器与电感 NN）[pdf:p3–p4 Sec. III-A, Fig. 3–4]；三相 5 电平 MMC（每臂 1 电感+4 半桥 SM）以 TLM 解耦 SM 与桥臂、用 ANN 替欧拉法求逆，SiC IGBT 拆为 1 μs 系统级 SM ANN 与单次并行输出 20 点（50 ns）器件级暂态 ANN，IM 用四单元分块 ANN [pdf:p4–p6 Sec. III-B, Fig. 5–6]；TLC 用文献 [18] 3 步长 RNN（作者称误差 < 1%），PMSM 计及 $d/q$ 阻尼绕组拆为 5 个子 NN，较需加低通滤波的通用 RNN 保留更高带宽 [pdf:p6–p7 Sec. III-C, Fig. 7]。
- **IIL 闭环与更新**：参考器（Jetson 上经 PSCAD 校核的 C 节点分析程序 + 离线 SaberRD 数据）经 Redis 送至 ML 集群（GPU PyTorch 清洗微调），由 Jetson 经 PCIe/XDMA/AXI 更新 VCU118 HLS IP 核 [pdf:p7–p8 Sec. IV-A, Fig. 8–10]。为防过拟合与缓解 50 ns 采集压力，PMSM 8 s 数据（800 万组）按 1000 间隔降采为 8000 组；IGBT 由 $g_1$ 跳变截 20 点暂态，满 5000 组随机训练，达阈值或轮次上限停更 [pdf:p8–p9 Sec. IV-B, Fig. 11]。
- **验证边界与未报告项**：实验参考器为软件仿真与离线数据，未接入物理 HSR 硬件或实测老化/温变闭环 [pdf:p1 Abstract]、[pdf:p8 Sec. IV-A]、[pdf:p10 Sec. V]；Fig. 10 含 TI DAC 与 DPO 7054 示波器，但 Fig. 14–19 均为软件绘图未附示波器实拍 [pdf:p8 Fig. 10]、[pdf:p10–p11 Fig. 14–19]；Table I 未单列全网总资源；原文未报告 FPGA 位宽、PCIe 权重切换耗时/瞬态及各子系统误差明细表（仅结论称误差 ≤ 0.2%），Appendix 未列 ATRUS/ESS 参数 [pdf:p8 Table I]、[pdf:p12 Sec. VI & Appendix]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：LNN/PNN 线性稀疏分块 $Y=AX\to B,C$ [pdf:p2–p3 Eq. (1)–(3)]；MMC SM 欧拉求逆（$\mathbf{I}_{a1}, v_{\text{hist}\_v}, v_{\text{hist}\_w}$）改 SM ANN $\{v_c^t,v_s^t,v_{\text{hist}\_v}^t,v_{\text{hist}\_w}^t\}=f(v_{\text{hist}\_v}^{t-\Delta t},v_{\text{hist}\_w}^{t-\Delta t},g_1,g_2)$，桥臂 ANN 映射 $v_{a1\dots an}^{t-\Delta t},v_{dc}^t,i_a^{t-\Delta t}\to v_a^t,i_{au}^t,i_{ad}^t$ [pdf:p5 Eq. (4)–(8)]；PMSM 依定子与 $kd/kq$ 阻尼方程建磁链/阻尼磁链/电流/转矩 ANN 与转速 RNN（含 $t-\Delta t,t-2\Delta t$），对比基线通用 RNN 由 $v_d,v_q,\omega_r$ 求 $i_d,i_q,T_e$ [pdf:p6–p7 Eq. (9)–(23)]。
- **平台与参数**：VCU118（XCVU9P @ 100 MHz，4320 BRAM（正文误印 4,320 K）、6840 DSP、2,364,480 FF、1,182,240 LUT）、Jetson AGX Xavier、集群（2×Intel Silver 4216 + 4×NVIDIA V100，PyTorch + Redis）[pdf:p8 Sec. IV-A & Table I]。ANN 用 ReLU（1–2 层），RNN 用 tanh/sigmoid（1 层，序列 3–4），隐层 2–4×输入，Adam + MAE，离线初 Lr=0.001 在线分段降至 0.00001；集群更新耗时由数据集规模（1000–9000）主导，ANN 0–10 s、RNN 0–25 s [pdf:p9 Sec. IV-C, Fig. 12–13]。Appendix 参数：PMSM（60 kVA，60 Hz，$R_s=0.126\,\Omega$，$L_{ls}=1.019$ mH，$L_{d,q}=10.969$ mH，$r_{kd,kq}=0.33/1.098\,\Omega$，$L_{kd,kq}=9.87/18.706$ mH）；IM（373 kVA，$R_{s,r}=0.087/0.228\,\Omega$，$L_{s,r}=35.5$ mH，$L_m=34.7$ mH）；MMC（900 V，直流电容 400–800 mF，$f_{sw}=2$ kHz，臂电感 1 mH，SM 电容 100 mF）；SiC IGBT（$L_{e,c,\text{par}}=10/20/30$ nH，$Q_c=2.5\,\mu$C，$I_{rrm}=100$ A）[pdf:p12 Appendix]。
- **核心量化表（XCVU9P @ 100 MHz，摘自 Table I 纯图）** [pdf:p8 Table I]：

|模型|BRAM|DSP|FF|LUT|延迟|
|---|---:|---:|---:|---:|---:|
|IGBT|0|0.63%|0.17%|0.52%|0.63 μs|
|Submodule|0|0.55%|0.09%|0.44%|0.29 μs|
|MMC Arm|0|1.21%|0.31%|1.01%|0.31 μs|
|MMC|0|49.56%|12.34%|40.53%|0.92 μs|
|ATRUS|0%|1.54%|0.39%|1.31%|0.64 μs|
|ESS|0%|0.88%|0.23%|0.74%|0.55 μs|
|RNN Converter|4.37%|7.88%|0.56%|4.01%|0.64 μs|
|Hybrid PMSM|0%|2.75%|1.23%|2.24%|0.84 μs|
|RNN PMSM|4.37%|9.52%|0.48%|4.22%|0.81 μs|
|Hybrid IM|4.37%|3.31%|1.36%|2.55%|0.82 μs|
|Available|4320|6840|2364k|1182k|—|

- **主要验证结果**：各模型延迟 0.29–0.92 μs < 1 μs，结论称误差 ≤ 0.2% [pdf:p8 Table I]、[pdf:p12 Sec. VI]。910 V 母线下 ATRUS/ESS 波形吻合参考 [pdf:p10 Fig. 14]；转矩（0→1.2→0.6 p.u.）与转速（0.5→0.2→0.8 p.u.）阶跃下，Hybrid PMSM 带宽高于 RNN PMSM 且资源更省 [pdf:p8 Table I]、[pdf:p10 Fig. 15]；在线微调在 TLC、SiC 50 ns 暂态及 MMC 单相电压细节上优于离线推理，SM 电容电压（~220 V）与电流（0–145 A）均吻合 [pdf:p10–p11 Fig. 16–19]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页证据|核心内容与资产|回查场景|
|---|---|---|
|[pdf:p1 Sec. I]|题名、Abstract、缩写表、背景|查作者单位与 DOI|
|[pdf:p2 Fig. 1]|FPGA/GPU 分工、Eq. (1)、LNN/PNN/PNNCF|查参数内化与分块图|
|[pdf:p3 Eq. (2)–(3)]|线性网络分块分解、HSR 框架、ATRUS 变量|查稀疏分块矩阵式|
|[pdf:p4 Fig. 2–4]|HSR TLM 电路、ATRUS/ESS 拓扑与 ANN|查全网解耦与端口|
|[pdf:p5 Fig. 5]|MMC-IM、SM/臂/IGBT/IM ANN、Eq. (4)–(8)（注漏 (c)）|查 MMC 解耦与欧拉式|
|[pdf:p6 Fig. 6–7]|SiC 20 点拼接、TLC-PMSM 与 Eq. (9)–(16)|查 50 ns 拼接与阻尼式|
|[pdf:p7 Fig. 8]|Eq. (17)–(23) PMSM 映射、IIL 与 PCIe 框图|查 IIL 流与 PCIe 接口|
|[pdf:p8 Table I]|Fig. 9 Redis、Fig. 10 实拍、Table I（纯图）|必查 Table I 与连线|
|[pdf:p9 Fig. 11–13]|IGBT 筛选流、更新耗时 3D、MAE 迭代曲线|查耗时趋势与 Lr 曲线|
|[pdf:p10 Fig. 14–15]|ATRUS/ESS 波形、PMSM 对比（注 (a)/(b) 与轴互换）|查带宽与图注勘误|
|[pdf:p11 Fig. 16–19]|TLC、SiC 50 ns、MMC SM 与单相三域波形|查在线微调暂态改善|
|[pdf:p12 Appendix]|Sec. VI 结论、四类电气参数、Refs [1]–[26]|查电气参数与 0.2% 结论|
|[pdf:p13 Refs/Bio]|Refs [27]–[29]、4 位作者简介|查作者背景与末段文献|
