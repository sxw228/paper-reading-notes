# Hardware in the Loop Real-time Simulation for the Associated Discrete Circuit Modeling Optimization Method of Power Converters

**作者**：Xizheng Guo, Jiaqi Yuan, Yiguo Tang, Xiaojie You
**出处**：Energies (MDPI), 2018, 11(11), 3237
**年份**：2018
**DOI**：10.3390/en11113237
**Zotero key**：GRHHCM8J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高开关频率变流器拓扑频繁切换，MNA/状态空间法需枚举开关状态、VCCS 法需迭代，均难兼顾 FPGA 硬件在环（HIL）实时仿真效率与精度 `[pdf:p1]`；伴随离散电路（ADC）法虽保持导纳矩阵固定，但开关模型在换流瞬间引入虚假暂态振荡与额外开关损耗，串联阻尼电阻增复杂度、试错选导纳 Gs 效率低 `[pdf:p1–p2]`。同时，受限于 FPGA 资源，仿真步长 h、定点位宽 ny 与精度（截断误差与量化误差）耦合，既有研究多靠经验取值，缺乏定量算法 `[pdf:p2]` `[pdf:p7]` `[pdf:p12]`。

**方法机制**：
1. **最小开关损耗选最优 Gs**：用后向欧拉法（BEM）建诺顿等效网络 Hx^{n+1}=b^n，导通等效电感 L、关断等效电容 C，令 Gs=gC=gL 保持 H 时不变 `[pdf:p2–p3]`；分析单桥臂上管 sw1 换流（i1>0，负载等效电流源）时历史电流源清零导致的储能耗散，令 dEloss/dGs=0 求得最优 Gs，稳态简化为 Gs=Io/Vdc（逆变器取负载电流有效值，DC-DC 取平均值）`[pdf:p3–p5]`。
2. **基于 SNR 的步长与位宽联合优化**：以均方信噪比 SNR 度量精度，假定舍入误差为白均匀分布，推导系数误差 ec、信号误差 ex 与乘法舍入误差 ey 统计矩并推广至矩阵乘法求平均 SNR `[pdf:p7–p9]`；由 SNR(h,ny) 曲面取 SNR 对 h 三阶导数最大处定最优步长，取 ∂(SNR)/∂ny_min=0 定最小位宽 `[pdf:p9–p10]`。
3. **Vivado HLS 实现**：C/C++ 建模验证后经 Vivado HLS 综合 RTL 并封装 IP，导入 System Generator 完成 RTL 验证并用于 HIL 仿真 `[pdf:p10–p11]`。

**精确边界条件**：
- **已验证范围**：带 LC 滤波与阻性负载的两电平三相逆变器，涵盖离线 Matlab/PSB 对比、同参数 HIL 与实物稳态对比及多档位宽 FPGA 资源统计 `[pdf:p3]` `[pdf:p5–p7]` `[pdf:p9–p12]`。
- **显式前置条件**：Gs=Io/Vdc 假定开关频率远高于基波频率、通断次数相等、导通电流等于负载电流、关断电压等于 Vdc；原文明示最优 Gs 随动态负载变化，仅对特定工作点有效（ADC 法主要局限）`[pdf:p5]`；量化分析假定误差白均匀分布且定点加法不生量化误差 `[pdf:p8]`。
- **本文未涵盖或未报告**：原文明示 SNR 未计系数位宽变化的独立影响 `[pdf:p12]`；虽称可推广至任意开关数网络及 DC-DC，但未给 DC-DC、多变流器或动态负载突变/故障暂态数据 `[pdf:p5]` `[pdf:p12–p13]`；未报告具体 FPGA 型号（仅 Table 2 给 Available 总量）、时钟频率、实机 HIL 单步延迟、定点小数位格式、BRAM/FF、dSPACE/控制板/IGBT 型号及 PWM 调制/死区细节 `[pdf:p6]` `[pdf:p11–p12]`。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：BEM 诺顿等效 geq·v^{n+1}=j^{n+1}+i^{n+1}，gC=C/h、jC^{n+1}=gC·vC^n，gL=h/L、jL^{n+1}=−iL^n，开关置 Gs=gC=gL（L=h/gL、C=h·gC）`[pdf:p2–p3 Eqs.(1)–(3)]`。损耗 Eloss(Gs)=Σ_{j=1}^m 0.5hGs·v_sw²(kj)+Σ_{i=1}^n 0.5(h/Gs)·i_sw²(ki)，dEloss/dGs=0 得 Gs=√(Σi_sw²/Σv_sw²)，稳态化简为 Gs=Io/Vdc，算例代入 I_loadmax/√2 与 300 V 得 0.0872 S `[pdf:p4–p5 Eqs.(14)–(19)]`。SNR=(μx²+σx²)/(μe²+σe²)，白均匀噪声 μe=0、σe²=Δ²/12；n1→n2 位舍入得 μ_ey=2^{−n1}/2、σ_ey²=(2^{−2n2}−2^{−2n1})/12、μ_{ey²}=2^{−2n2}/12+2^{−2n1}/6；总误差 e_ges=cex+ecx+ecex+ey 推广至矩阵乘法取均值 SNR=(1/n)·sum(SNR_vec)，最小位宽判据 ∂(SNR)/∂ny_min=0 `[pdf:p7–p10 Eqs.(20)–(29)]`。

**实验配置**：离线、HIL 与实物共用 Table 1 参数：Vdc=300 V、f_sw=10 kHz、基波 50 Hz、L=1.2×10⁻³ H、C=2×10⁻⁴ F、R=4 Ω、Gs=0.0872、Duty circle（原文拼写）=0.9 `[pdf:p6]` `[pdf:p11]`。离线基准为 Matlab/PSB，测试 Gs∈{0.05,0.0872,0.12}×h∈{5e-7,1e-7,1e-8} s 开关电压，及 (1e-7 s,25) 对照 (1e-7,23)/(1e-7,28)/(1e-8,25)/(5e-7,25) A 相误差 `[pdf:p6]` `[pdf:p10]`。实拍标签：HIL 台含 Host Computer、Oscilloscope、Control Board、dSPACE、Simulator；实物台含 Three-Phase Inverter Circuit、DC Voltage Input、Control Board、Simulator `[pdf:p11 Fig. 12]`。

|验证项目|工况与范围|原文核心量化值|定位|
|---|---|---|---|
|最优 Gs 与损耗|Gs∈[0.01,1] 扫描|Gs=0.0872，最小开关损耗 0.3246%|`[pdf:p5–p6]`|
|ADC vs. PSB|Gs=0.0872，逆变器/负载侧|三相电流相对误差均 <1%|`[pdf:p6–p7]`|
|SNR 最优点|h∈[0,1e-5] s，ny∈[10,40]|h=1e-7 s，ny=25 bits，SNR=190.7 dB；h<100 ns 骤降|`[pdf:p9]`|
|定点 A 相误差|h=1e-7 s，ny=25 与 28|两者相对误差均 <0.7%|`[pdf:p10]`|
|HIL vs. 实物|Table 1 参数，示波器实测|周期 0.02 s，电压 300 V，电流 37 A，误差 <0.7%|`[pdf:p11]`|

|FPGA 资源（Table 2）|25 bit|28 bit|31 bit|Available|原文降幅（31→25 bit）|定位|
|---|---|---|---|---|---|---|
|Slice|4,910|5,560|5,821|50,950|1.78%|`[pdf:p12]`|
|LUTs|13,439|16,207|16,653|203,800|1.58%|`[pdf:p12]`|
|DSPs|337|468|474|840|16.3%|`[pdf:p12]`|

**原稿口径注记**：(1) Gs 单位：Eq.(19) 记 `0.0872(S)`，Table 1 印 `mH` `[pdf:p5–p6]`；(2) Fig. 10：正文称 h=1e-7 s 时 28 bit 误差略大于 25 bit，而绿线（ny=28）在 0–0.010 s 全程低于红线（ny=25）`[pdf:p10]`；(3) Fig. 13：图注称三相负载电流，实拍 (a) 示 Uab 与 ia,ib（5.00 V/div，光标 Δ3.700 V/Δ20.00 ms，标 500 V/div、50 A/div），(b) 示 ia,ib（50.0 A/div，光标 Δ37.00 A/Δ20.00 ms），正文“开关电压周期 0.02 s”实为 50 Hz 基波周期 `[pdf:p11]`；(4) Table 2 降幅 16.3%/1.78%/1.58% 系 31 与 25 bit 差值除以 Available（137/840、911/50,950、3,214/203,800）`[pdf:p12]`；(5) Eq.(15)–(16) 求和下标 i,j 互换 `[pdf:p4–p5]`，p9 正文称矩阵误差见 (27) 而紧随其后为 Eq.(26) 与 Eq.(27) `[pdf:p9]`。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产/章节|展示内容与事实要点|建议直看场景|
|---|---|---|---|
|`[pdf:p1]`|题录、Abs、Sec.1|原题、北交大四作者、DOI；FPGA HIL 与 ADC 背景|核对元数据与立论|
|`[pdf:p2]`|Sec.1–2.1、Eq.(1)–(3)|Gs 选参、位宽/步长权衡、VHLS；BEM 与 C/L 式|核对离散符号约定|
|`[pdf:p3]`|Fig.1–2、Sec.2.2|ADC 开关等效（L=h/gL、C=h·gC）；LC 逆变器拓扑|核对极性与主电路|
|`[pdf:p4]`|Fig.3、Eq.(4)–(15)|上管 sw1 换流演化、储能消失与 Eloss(Gs) 推导|复核开关损耗推导|
|`[pdf:p5]`|Eq.(16)–(19)、Fig.4|最优 Gs 与工作点局限；ADC 等效网络与 0.0872 S|核对节点网与局限|
|`[pdf:p6]`|Table 1、Fig.5–6|系统参数表；损耗曲线（0.0872,0.3246%）；开关电压|核对单位与过冲|
|`[pdf:p7]`|Fig.7、Sec.4.1、Eq.(20)|ADC vs. PSB 逆变器/负载侧电流及误差；SNR 定义|核查基准电流误差|
|`[pdf:p8]`|Fig.8、Eq.(21)–(24)|均匀噪声 PDF；n1→n2 舍入统计矩与总误差 e_ges|复核 Eq.(22) 写法|
|`[pdf:p9]`|Eq.(25)–(28)、Fig.9|矩阵误差与平均 SNR；SNR(h,ny) 曲面（1e-07,25,190.7）|直看曲面与数据框|
|`[pdf:p10]`|Eq.(29)、Fig.10、Sec.4.3|最优位宽判据；5 组 (h,ny) 误差图；Vivado HLS|核对红绿线口径|
|`[pdf:p11]`|Fig.11–13、Sec.5|VHLS 流程；HIL/实物实拍标签；示波器波形与光标|核查硬件与示波器|
|`[pdf:p12]`|Table 2、Sec.6–7|25/28/31 bit FPGA 资源表与总量；讨论系数位宽缺口|核对资源与降幅|
|`[pdf:p13]`|Sec.7 续、Refs [1]–[15]|结论汇总最优参数、NSFC 51777009 与前 15 文献|核查结论与前引|
|`[pdf:p14]`|Refs [16]–[33]、版权|后 18 文献（ADC、量化误差、HLS）及 CC BY 4.0|追引 ADC 与量化文献|
