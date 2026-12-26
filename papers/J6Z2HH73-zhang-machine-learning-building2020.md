# Machine Learning Building Blocks for Real-Time Emulation of Advanced Transport Power Systems

**作者**：Songyang Zhang, Tian Liang, Venkata Dinavahi
**出处**：IEEE Open Journal of Power Electronics
**年份**：2020
**DOI**：10.1109/ojpel.2020.3039117
**Zotero key**：J6Z2HH73
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：先进交通电力系统（ATA，如多电飞机 MEA、全电船舶 AES）节点激增，传统面向电路 EMT 求解器在 HIL 中因矩阵求解与非线性迭代延时过大 [pdf:p1–p2 Sec. I]。论文提出不依赖电路暂态求解器的机器学习积木块（MLBB）方法，用神经网络（NN）建元件级、器件级、系统级与混合模型，离线训练后部署于 HBM FPGA（Xilinx VCU128）实现多尺度实时仿真 [pdf:p1 Abstract] [pdf:p7 Sec. IV-D]。
- **方法机制**：
  1. **NN 选型**：对比 ANN、CRNN、LSTM、GRU 结构与单层前向矩阵乘加延时 [pdf:p2 Fig. 1] [pdf:p3 Table 1, Eqs. (1)–(4)]；单层、序列长 3（< 4）下 CRNN 精度近 LSTM/GRU 且开销最低，选作主力单元 [pdf:p6 Sec. IV-B–C] [pdf:p7 Fig. 6]。
  2. **MEA 拓扑与分级建模**：仿 Boeing-787 微网含 1 台同步发电机（SG，PI 励磁）、3 套 ATRU（移相变压器+双 6 脉波整流器+LC 滤波）、2 套 PMSM 驱动（逆变器+PMSM+双环 PI/SPWM）与 1 套 ESS（两象限 Buck+电感+电池） [pdf:p3 Sec. III] [pdf:p4 Fig. 2]：
     - **元件级（50 ns）**：仅电感/电容，将 Dommel 梯形方程直接映射为 CRNN 固定权重偏置，免训练 [pdf:p3–p4 Sec. III-A, Fig. 3] [pdf:p10 Sec. VI]。
     - **器件级混合（50 ns / 1 μs）**：ESS 中 SiC IGBT 拆为 5 输入 ANN 暂态单元（50 ns，输入 t−Δt,t 拍的 v_lc,i_l,v_IGBT,i_IGBT,g_1，输出 t+Δt 至 t+20Δt 暂态）与 3 步 CRNN 稳态单元（1 μs，输入 t−3Δt 至 t−Δt 的 v_lc,i_l,g_1） [pdf:p4 Fig. 2(b)(d)] [pdf:p5 Sec. III-D] [pdf:p10 Sec. V]。
     - **系统级与 PMSM 拆解（1 μs）**：其余设备按端口电气连接建单 CRNN（逆变器加 g_1–g_6，SG 加 i_e 与 ω） [pdf:p4 Sec. III-C]。针对单 CRNN 闭环存在小步长 Δy<0.1%y 复刻、i_d/i_q 与 T_e 正反馈“内部互锁”及 ω_r,θ_m 反推 T_e “逻辑颠倒”三陷阱，按解析方程拆为电流、转矩、转速 3 级 CRNN，转速单元输出增量 Δθ_r,Δω_r 累加 [pdf:p4 Fig. 2(e)] [pdf:p5–p6 Sec. III-D, Figs. 4–5]。
  3. **训练与部署**：PSCAD/EMTDC（系统级）与 SaberRD（ESS 器件级）数据经 min-max/z-score 归一化至 (−1,1)；用 MAE+Adam+打乱+变学习率集群训练，经传统仿真闭环泛化测试后以 C 经 Xilinx HLS 综合并行 IP，Vivado 部署至 VCU128 [pdf:p3 Sec. III] [pdf:p6–p7 Sec. IV-A–D, Figs. 7–9]。
- **验证边界与未报告项**：实测含 PMSM 1–3 s 恒速变载（T_m: 0/0.8/0.5 p.u.）、4–5.8 s 恒载变速（ω_ref: 0.5→0.7→0.3 p.u.）及 SiC IGBT 关断暂态，经 TI DAC 由示波器与 PSCAD/SaberRD 对照 [pdf:p7 Fig. 9] [pdf:p8–p10 Sec. V]。未报告短路故障/功率级接口测试、FPGA 数值位宽、样本量与初始学习率/批大小、tanh() LUT 规模、HBM 占用、元件级及控制器 FPGA 资源与闭环波形定量误差（1% MAE 为测试集离线值） [pdf:p7 Sec. IV-C–D, Table 2] [pdf:p8–p10 Sec. V]。原文两处笔误：正文将可用与 PMSM BRAM 印作“4,032 K”“172 K”，Table 2 实为 4,032 块（55.51%≈2,238；4.27%≈172） [pdf:p7 Table 2] [pdf:p9 Sec. IV-D]；LSTM 正文误引 Fig. 1(d)（实为 Fig. 1(c)） [pdf:p2 Sec. II-A]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**（i,h,o 为输入/隐藏/输出维；T_tanh, T_sigm 为激活延时）：
  - 单层 NN 延时 [pdf:p3 Eqs. (1)–(4)]：T_ANN=(i+o)h(2h−1)+oT_tanh；T_CRNN=(ih+h²)(2h−1)+h²+hT_tanh；T_LSTM=[4(i+h)h+3h²](2h−1)+h²+2hT_tanh+3hT_sigm；T_GRU=[3(i+h)h+4h²+ih](2h−1)+2h²+hT_tanh+2hT_sigm。
  - 电感离散迭代 [pdf:p3 Eqs. (5)–(9)]：i_mn(t)=hist_mn(t−Δt)+(Δt/2L)[v_m(t)−v_n(t)]；hist_mn(t)=hist_mn(t−Δt)+(Δt/L)[v_m(t)−v_n(t)]。
  - PMSM 与 MAE [pdf:p5 Eqs. (10)–(17)] [pdf:p6 Eq. (18)]：v_q=Ri_q+ω_eλ_d+dλ_q/dt，v_d=Ri_d−ω_eλ_q+dλ_d/dt，λ_q=L_qi_q，λ_d=L_di_d+λ_pm，{i_q,i_d}=f(v_q,v_d,ω_e)；T_e=(3p/4)[λ_pm·i_q+(L_d−L_q)i_di_q]；J·dω_r/dt=T_e−T_m−Bω_r，dθ_m/dt=ω_r；MAE=(1/n)∑|y_i^pre−y_i|。
- **训练与硬件配置**：196 节点集群（每节点 2× Silver 4216 CPU + 4× V100 GPU + 187 GB RAM），最多用 8 节点，单模型 6–12 h（PC 12–24 h、并行 < 4）；默认层数 1、隐藏系数≈4、序列长 3，100 epochs 后 8 类测试模型 MAE < 1% [pdf:p6–p7 Sec. IV-B–C, Figs. 6, 8]。台架为 VCU128（XCVU37P @ 100 MHz）+ TI DAC + Tektronix DPO 7054；步长 1 μs（系统级）/ 50 ns（元件与器件级）；PC（4 核 3.4 GHz、16 GB RAM）PSCAD 仿 1 s 需约 5 min，FPGA 实时加速约 300× [pdf:p7 Fig. 9] [pdf:p9 Sec. IV-D] [pdf:p10 Sec. VI]。稳态：发电机 300 V/400 Hz，变压器线电压幅值约 550 V，整流器直流约 520 V 波动 [pdf:p9 Fig. 11] [pdf:p10 Sec. V]。
- **核心量化表（提取自嵌入图片 Table 1–3）**：

| Table 1 [pdf:p3] | ANN | CRNN | LSTM | GRU |
|---|---|---|---|---|
| 复杂度/延时/精度 | +/+/+ | ++/++/++ | ++++/++++/++++ | +++/+++/+++ |
| 资源消耗/长时预测 | ++++/No | +/No | +++/Yes | ++/Yes |

| Table 2 [pdf:p7]（XCVU37P @ 100 MHz） | BRAM | DSP | FF | LUT | 延时 |
|---|---|---|---|---|---|
| Each IGBT | 4.27% | 4.43% | 0.33% | 2.63% | 370 ns |
| Generator | 4.27% | 2.16% | 0.21% | 1.50% | 520 ns |
| Each Transf. | 4.27% | 4.75% | 0.28% | 2.29% | 550 ns |
| Each Rectifier | 4.27% | 3.58% | 0.31% | 2.66% | 640 ns |
| Each Converter | 4.27% | 5.95% | 0.34% | 3.02% | 640 ns |
| Each PMSM | 4.27%(172) | 7.19%(649) | 0.36%(9,498) | 3.19%(41,652) | 810 ns |
| **Total Util.** | **55.51%(2,238)** | **68.24%(6,158)** | **2.76%(71,963)** | **37.05%(483,013)** | **820 ns** |
| **Available** | **4,032** | **9,024** | **2,607,360** | **1,303,680** | — |

注：各单模型 BRAM 均为 4.27%，系 tanh() LUT 循环展开因子相同 [pdf:p7 Sec. IV-D]。

| Table 3 [pdf:p10] | 电气与寄生参数 |
|---|---|
| PMSM | 60 kVA，0.3 kV，60 Hz；定子电阻 0.021 p.u.，漏抗 0.064 p.u.，d/q 电感 0.689 p.u.；d/q 阻尼电阻 0.055/0.183 p.u.，阻尼电抗 0.62/1.175 p.u.；永磁强度 1.0 p.u. |
| DC bus | 540 V；电容 1 mF |
| SiC IGBT | L_E/L_C=10/20 nH；L_PCE=30 nH；Q_c=2.5 μC；I_rr=100 A |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与资产 | 内容摘要与直看场景 |
|---|---|---|
| [pdf:p1] | 题名、Abstract、缩写、Sec. I | 元数据、MLBB 思路、ATA 背景；查基金与缩写 |
| [pdf:p2] | Sec. I–II-A、Fig. 1(a)–(f) | ANN/CRNN/LSTM/GRU 结构；核对 CRNN 降维 ANN 层与门控 |
| [pdf:p3] | Table 1、Eqs. (1)–(9)、Sec. II-B–III-A | 嵌入表 Table 1、延时式、电感离散式；复核评级与推导 |
| [pdf:p4] | Fig. 2–3、Sec. III-B–D | MEA 拓扑、IGBT 混合、ATRU/ESS/PMSM 拆解、电感权重；**直看**端口与抽头 |
| [pdf:p5] | Fig. 4–5、Sec. III-D、Eqs. (10)–(17) | 单 CRNN 失稳轨迹、内部互锁/逻辑颠倒、PMSM 方程；查因果陷阱 |
| [pdf:p6] | Sec. III-D–IV-C、Eq. (18) | 归一化、MAE、超参、打乱与变学习率；核对训练策略 |
| [pdf:p7] | Fig. 6–9、Table 2、Sec. IV-C–D | MAE 曲面、训练示意、8 模型收敛、VCU128 实拍、嵌入表 Table 2；**直看**资源与连线 |
| [pdf:p8] | Fig. 10(a)–(i) | PMSM 五变量及系统/器件级 IGBT 示波器与 PSCAD/SaberRD 对比；**直看** 50 ns 过冲 |
| [pdf:p9] | Fig. 11(a)–(f)、Sec. IV-D–V | 发电机/逆变器/变压器/整流器 6 组波形、加速比与工况；**直看**波形放大 |
| [pdf:p10] | Sec. V–VI、Appendix、Table 3、Ref. [1]–[7] | 暂态讨论、结论、嵌入表 Table 3；复核 PMSM/DC/IGBT 参数 |
| [pdf:p11] | Ref. [8]–[27]、作者简介 | 文献 [8]–[27] 与作者履历；追查核心引文与背景 |
