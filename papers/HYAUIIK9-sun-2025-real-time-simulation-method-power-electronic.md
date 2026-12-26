# Real-Time Simulation Method for Power Electronic Converters With Low Resource Consumption

**作者**：Zonghui Sun, Guangsen Wang, Zhuolan Li, Xizheng Guo, Yu Zhang
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 4, pp. 4695–4700 (Letters)
**年份**：2025
**DOI**：10.1109/tpel.2024.3485920
**Zotero key**：HYAUIIK9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：FPGA 电力电子变换器（PEC）实时仿真（RTS）采用 Ron/Roff 模型时，二极管状态需迭代判定，且高定点位宽下的时变矩阵乘法大量消耗有限 DSP48、增大延迟并限制最小步长，诱发门极欠采样与离散化累积误差 `[pdf:p1 Sec. I]`。文献 `[3]`、`[5]`–`[9]` 消除了二极管迭代，但仍依赖 DSP48 `[pdf:p1 Sec. I]` `[pdf:p5 Sec. III-B]`。
- **方法机制**：① **半桥受控源等效**：将各半桥臂等效为受控电流源 ia 与受控电压源 vb，开关切换全归入向量 i、v，得到常系数状态方程 `[pdf:p2 Fig. 1 Eq. (1)]`。② **四态穷举与免迭代判定**：端口 [ih,vh]^T 由常系数输出方程给出 `[pdf:p2 Eq. (3)]`；按 σh=2σa+σb 穷举 (Ra,Rb) 四组合，将 (ia,vb) 展开为 12 个常系数比例项 p1–p12 的加减 `[pdf:p2 Eq. (2) Eq. (4) Eq. (5)]`；沿用 `[8]`、`[9]` 门极与端口阈值分支直接判 σh `[pdf:p2 Eq. (6)]`。③ **前向欧拉解耦与单周期两阶段求解**：前向欧拉解耦状态与开关变量 `[pdf:p2 Eq. (7)]`；单步 Δt 分 Stage 1（时序逻辑更新 x(k)）与 Stage 2（组合逻辑算 ih/vh 并按桥臂并行求 p1–p12(k)、σh(k) 合成 v(k)、i(k)）`[pdf:p2–p3 Fig. 2 Fig. 4]`。④ **移位相加（SAOs）去 DSP48**：Eq. (3)–(7) 仅含逻辑运算（LOs）与常数-变量乘法，常系数转二进制后由 LUT 移位相加实现，实现 0 DSP48 且免 LUT 存储矩阵 `[pdf:p2–p3 Fig. 3 Fig. 4]` `[pdf:p5 Sec. III-B]`。
- **已验证范围**：XC7K325T 上以 20 ns 步长验证 50 kHz 1.8 kW DAB（2 状态、4 半桥臂；0.2 s 离线、RTS 与 SiC 硬件实验）`[pdf:p3–p4 Sec. III-A]` 及 100 kHz SPWM AC–DC–AC（4 状态、5 半桥臂；0.1 s 离线、RTS 及与 `[9]`、`[10]` 资源步长对比）`[pdf:p4–p5 Sec. III-B]`。
- **显式前置条件**：电路由半桥臂与线性定常无源网络组成，(ih,vh) 为 x、u 线性组合；开关采用二值 Ron/Roff 模型；采用显式前向欧拉离散 `[pdf:p2 Eq. (1)–(7)]`。
- **本文未涵盖或未报告**：① AC–DC–AC 无硬件实验，未单列 iv/iw/vcd 误差与 RTS 波形量化误差，未报 Ron/Roff、调制度与输出频率，矩阵元素仅注 32 小数位未明示符号位 `[pdf:p4–p5 Table IV Fig. 11]`；② Table V 中 AC–DC–AC 占 5 块 BRAM（1.12%），正文未说明用途 `[pdf:p5 Table V]`；③ 未报 Vivado 版本、实测 Fmax/WNS、DAC 闭环延迟及 SAO 截断优化；④ 未涉磁饱和、开关损耗、非半桥拓扑及前向欧拉稳定性边界 `[pdf:p2–p5]`。

## 2. 关键公式、实验配置与核心量化表

- **核心公式** `[pdf:p2 Eq. (1)–(7)]` `[pdf:p3 Fig. 3 Eq. (8)–(9)]`：
  - 状态与输出：ẋ=M_A·x+M_B·u+M_i·i+M_v·v；[ih,vh]^T=C·x+D·u。
  - 半桥与四态展开：ia=(Rb·ih−vh)/(Ra+Rb)，vb=(−Ra·Rb·ih−Rb·vh)/(Ra+Rb)；σh0..3 下 ia∈{p1−p9,p4−p12,p5−p12,p1−p8}、vb∈{−p3−p7,−p6−p10,−p6−p11,−p2−p7}；p1..6={0.5,0.5Ron,0.5Roff,Ron/RΣ,Roff/RΣ,RonRoff/RΣ}·ih，p7..12={0.5,1/(2Ron),1/(2Roff),Ron/RΣ,Roff/RΣ,1/RΣ}·vh（RΣ=Ron+Roff）。
  - 免迭代判据：(ga,gb)=(0,1)/(1,0)/(1,1) 取 σh1/σh2/σh3；全关断依次按 vh≥|ih·Roff|（σh0）、vh<−ih·Roff 且 vh≥ih·Ron（σh1）、vh<ih·Roff 且 vh≥−ih·Ron（σh2）、vh<|ih·Ron|（σh3）判定。
  - 离散、SAO 与指标：x(k)=(I+Δt·M_A)x(k−1)+Δt·M_B·u(k−1)+Δt·M_v·v(k−1)+Δt·M_i·i(k−1)；p=2^m1+2^m2+…+2^mn；P=n·vin·vo·D(1−D)/(2fs·Lp)；δ%=(‖fModel−fRef‖/‖fRef‖)·100%。
- **实验配置**：
  - **平台**：AX7325B 板，XC7K325TFFG900-2（203,800 LUTs、840 DSP48s、407,600 FFs、445 BRAMs），14 位 AD9767 DAC 接示波器 `[pdf:p4 Fig. 7(a)]`。
  - **DAB**：Lp=90 μH、Co=330 μF、vin=300 V、Ro=50 Ω、n=1、fs=50 kHz、D=0.235、P=1.8 kW、死区 200 ns；Ron=1 mΩ、Roff=100 kΩ；x=[iLp,vo]^T、u=vin、i=[iS5,iS7]^T、v=[vS2,vS4,vS6,vS8]^T；变量 34-bit（1 符号+9 整数+24 小数），矩阵 1 符号+32 小数位；Simulink 对标 0.2 s；样机用 SiC MOSFET FF6MR12W2M1-B11 与铁氧体 EE50 `[pdf:p3–p4 Table I Fig. 5 Fig. 7(b)]`。
  - **AC–DC–AC**：Lin=5 mH、Cd=8 mF、Lu,v,w=2 mH、Ru,v,w=2 Ω、vin=380 V/50 Hz、SPWM fs=100 kHz、死区 60 ns；x=[iin,iu,iv,vcd]^T、u=vin、v=[vd2,vd4,vS2,vS4,vS6]^T、i=[id1,id3,iS1,iS3,iS5]^T；变量 47-bit（1 符号+9 整数+37 小数），矩阵 32 小数位；离线对标 0.1 s `[pdf:p4–p5 Table III Fig. 9]`。

**表 1：精度验证汇总（Δt=20 ns）** `[pdf:p3–p5 Table II Table IV Fig. 6 Fig. 8 Fig. 10]`

|算例与时长|变量|离线 δ%|离线最大绝对误差|RTS vs 硬件误差|
|---|---|---|---|---|
|DAB（50 kHz, 0.2 s）|iLp|0.356%|<0.12 A|<3 A|
|DAB（50 kHz, 0.2 s）|vo|0.266%|原文未单列|原文未报告|
|AC–DC–AC（100 kHz, 0.1 s）|iin|0.0009%|<0.032 A|未开展硬件实验|
|AC–DC–AC（100 kHz, 0.1 s）|iu|0.0012%|<0.005 A|未开展硬件实验|

**表 2：FPGA 资源消耗与步长对比（原稿 Table V）** `[pdf:p5 Table V]`

|方案|拓扑|fs|步长|LUTs|DSP48s|BRAMs|FFs|FPGA|
|---|---|---|---|---|---|---|---|---|
|本文|DAB|50 kHz|20 ns|1994(0.98%)|0|0|327(0.08%)|XC7K325T|
|本文|AC–DC–AC|100 kHz|20 ns|5074(2.49%)|0|5(1.12%)|759(0.19%)|XC7K325T|
|`[9]`|AC–DC–AC|100 kHz|25 ns|3791(1.86%)|116(13.81%)|5(1.12%)|329(0.08%)|XC7K325T|
|`[10]`|AC–DC–AC|2 kHz|25 ns|20329(31.99%)|210(13.64%)|91(11.45%)|45509(8.95%)|XC7K410T|

- **原稿口径与印刷注记**：① Table V 中 `[10]` 用 XC7K410T 且 fs=2 kHz，数值与占比按原表照录 `[pdf:p5 Table V]`；DAB 实测误差（<3 A）高于离线（<0.12 A），原文归因于示波器、电流传感器与 DAC 精度，离线 Fig. 6(b) 曲线在约 300–301 V 而正文述为约 300 V `[pdf:p3–p4 Fig. 6 Fig. 8]`。② 印刷细节：p002 `σh0,12,3` 漏逗号 `[pdf:p2]`，Sec. III-A/B 各重复两处 `1)` `[pdf:p3–p5]`，Fig. 7(a) 印作 `Sotftware` `[pdf:p4]`，文献 `[6]` 源 PDF 印作 `DennetiÃšre` `[pdf:p6]`。

## 3. 视觉与证据地图（逐页回查索引）

|PDF 页码|原文定位与核心资产|展示内容与建议直看场景|
|---|---|---|
|`[pdf:p1]`|题名、作者、Abstract、Sec. I|核对 Letters 属性、单位、DSP48 瓶颈及 `[1]`–`[10]` 背景|
|`[pdf:p2]`|Sec. II、Fig. 1、Eq. (1)–(7)|核对半桥等效极性（Fig. 1）、常系数方程、p1–p12、σh 判据与前向欧拉式|
|`[pdf:p3]`|Fig. 2–5、Table I、Sec. III-A、Eq. (8)–(9)|核对两阶段流程、SAO、单周期求解器（Fig. 2–4）、DAB 参数与 34-bit 位宽|
|`[pdf:p4]`|Fig. 6–9、Table II–IV、Sec. III-A/B|核对 DAB 离线/实测（Fig. 6、8、Table II）、实拍平台（Fig. 7）、AC–DC–AC 拓扑标号与误差|
|`[pdf:p5]`|Table V、Fig. 10–11、Sec. III-B、Sec. IV|核对资源步长主表（Table V）、47-bit 位宽、AC–DC–AC 波形（Fig. 10–11）与结论|
|`[pdf:p6]`|Sec. IV（续）、References `[1]`–`[10]`|核对结论末尾数值及全部 10 篇参考文献完整题录|
