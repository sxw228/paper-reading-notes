# High-Throughput FPGA Implementation of Matrix Inversion for Control Systems

**作者**：Xiao-Wei Zhang, Lei Zuo, Ming Li, Jian-Xin Guo
**出处**：IEEE Transactions on Industrial Electronics, Vol. 68, No. 7, pp. 6205–6216, Jul. 2021
**年份**：2021
**DOI**：10.1109/tie.2020.2994865
**Zotero key**：C6M2RQVP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向自动控制与相控阵雷达高维实时矩阵求逆，在 FPGA 上兼顾高吞吐、低资源与数值稳定性 [pdf:p1–p2 Sec. I]。
- **方法机制**：先求非奇异 Hermitian 复阵 A（N×N）之逆；一般方阵 B 经 A=BB^H 转换并后乘 B⁻¹=B^H A⁻¹ [pdf:p2 Sec. I]。算法分三步 [pdf:p2 Sec. II]、[pdf:p5 Alg. 1]：
  1. **外积 LDL 分解**：A=R^H D R（R 为单位上三角，D 为对角阵），外积并行更新余子阵且无开方；a_ii≃0 置错退出 [pdf:p2 Sec. II-A]、[pdf:p5 Alg. 1]。
  2. **递归分块上三角求逆**：用 r̂_ii=1 与 r̂_i(i+1)=-r_i(i+1) 将待算非零元减至 0.5(N²-3N+2) 个 [pdf:p3 Sec. II-B]；沿对角 2×2 分块递归求逆，对角块逆由 LUT/NOR 单周期翻符号位省 DSP，省去 -C⁻¹EG⁻¹ 首列计算 [pdf:p3–p4 Sec. II-B]、[pdf:p6 Sec. III-B]、[pdf:p8 Sec. IV-A]。
  3. **三矩阵连乘**：顺序算 T=R⁻¹D⁻¹、A⁻¹=TR⁻^H [pdf:p4 Sec. II-C]、[pdf:p7 Sec. III-D]。
  - **硬件架构**：IEEE-754 单精度浮点防定点近奇异失真 [pdf:p5 Sec. II-D]；三段流水含 LDL(5 模块)、求逆(4 模块，复用 PE)、连乘(6 模块)，双口 RAM 宽至 4608-bit 单周期读写整行，用对称性与补零省存储；LDL 产出前几行即启求逆，前两级完即收新阵 [pdf:p5–p7 Sec. III]。
- **精确边界**：
  - **已验证**：MATLAB 单核 100,000 阵耗时(6–72 阶)；1,000 样本 32 阶随机阵及 IPIX 海杂波条件数；单片 XC7VX690T 72 阶复阵四法对比及 1,000 样本二范数误差；72 通道雷达 ADBF-LCMV 单片实现与暗室实测 [pdf:p7–p11 Sec. IV–V]。
  - **前置条件**：非奇异 Hermitian 输入（非 Hermitian 需附加 BB^H 与后乘）、偶数维 2×2 分块(k=1..N/2)、32-bit 浮点与奇异报错 [pdf:p2 Sec. I]、[pdf:p5 Sec. II-D–III-A]。
  - **原文未报告**：多 FPGA 切分与广义逆仅结论称理论可行，无数据；单片 54/64/128 阶无量化表；非 Hermitian 开销、MPC/电力电子实测、功耗、Table III 综合/实现口径、a_ii≃0 阈值、奇数维处理及图 6–9 统计值均未单列 [pdf:p5–p11 Sec. III–VI]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：外积 LDL 对 A_N=[a_11,b^H; b,A_(N-1)] 算 d_11=a_11、s=b/a_11、A_(N-1,new)=A_(N-1)-bs^H [pdf:p2 Eq. (1)–(4)]；上三角逆 r̂_ii=1/r_ii=1、r̂_i(i+1)=-r_i(i+1)，R_B=[C,E;O,G] 逆为 [C⁻¹,-C⁻¹EG⁻¹; O,G⁻¹]（G=[1,x;0,1]），终步 A⁻¹=R⁻¹D⁻¹R⁻^H [pdf:p3–p4 Eq. (10)–(19)]；误差 c=‖I-AA⁻¹‖_2 [pdf:p9 Eq. (23)]；LCMV 权 W=R_xx⁻¹a_θ(θ_0)/(a_θ^H(θ_0)R_xx⁻¹a_θ(θ_0))，R̃_xx=R_xx+λI，λ=std(diag(R_xx)) [pdf:p10 Fig. 10(b)]。
- **实验配置**：CPU 在 i7-4600U 上以 MATLAB 单核循环对比 Cholesky [11]、SPMI [16]、QR 与本文，并以 2 阶近奇异阵对比浮点与 24-bit 定点 [pdf:p5 Eq. (20)–(21)]、[pdf:p7–p8 Sec. IV-A]。硬件为 Open VPX 三片板（3× XC7VX690T，各 2 GB DDR3、SRIO 互连），实测在单片以 Verilog、FP Operator v7.1、Vivado 2016.02、ModelSim SE-64 10.2c 完成并经以太网导出 [pdf:p7–p10 Sec. IV–V]。雷达（Table IV）：72 通道、512 快拍、2 干扰（[-20°,-15°]，JNR [40,65] dB）、方位 [-45°,45°]、扫描 10°、72 阶矩阵、要求数据延迟 ≤2 ms、器件延迟 ≤3.5 ms [pdf:p10 Table IV]。
- **核心量化表**：

**表 1：运算次数（Table I）** [pdf:p5 Table I]
|方法|加/减法|乘法|除法|开方|
|---|---|---|---|---|
|Cholesky|0.5(N³-N²)|0.5(N³+N²-2N)|N|N|
|SPMI|0.5(N³-N²-N)|0.5(N³+N²-N)|0.5N|0|
|本文|0.5(N³-3N)|0.25(2N³+N²-2N)|2N|0|

**表 2：MATLAB 平均耗时（Table II，ms，100,000 阵）** [pdf:p8 Table II]
|维度|Cholesky|SPMI|QR|本文|
|---|---|---|---|---|
|6×6|0.551|0.219|0.529|0.217|
|12×12|2.049|0.541|0.805|0.539|
|24×24|7.832|1.347|1.583|1.342|
|36×36|17.493|2.557|3.267|2.551|
|72×72|34.991|5.102|7.369|5.093|

**表 3：单片 XC7VX690T 实测（Table III 独立 72×72 复阵求逆；Table V 完整 LCMV 实现后；`—` 为原表未单列）** [pdf:p8 Table III]、[pdf:p10 Table V]
|指标|Cholesky|SPMI|QR|本文求逆|完整 LCMV|
|---|---|---|---|---|---|
|LUT|261,432|263,072|230,161|250,681|301,183 (69.53%)|
|LUTRAM|6,804|6,276|6,132|5,924|15,124 (8.68%)|
|BRAM|891|636|910|834|1,034 (70.34%)|
|DSP48|2,421|2,283|2,174|1,839|2,439 (78.86%)|
|器件延迟(μs)|4703.95|3074.82|3947.05|2359.39|3099.91|
|数据延迟(μs)|—|—|—|—|1668.98|
|吞吐(Inv/s)|418.7|315.2|253.4|589.1|—|
|fmax(MHz)|200|200|200|250|200 (32-bit)|

- **实测精度与原稿微差**：Fig. 11 标注：10° 处 MATLAB -0.0002505 dB / FPGA -0.0002512 dB；-20° 均 -54.55 dB；-15° 处 MATLAB -69.62 dB / FPGA -69.7 dB [pdf:p10 Fig. 11]。随机阵与海杂波下本文条件数（Fig. 6–7）与二范数误差（Fig. 8–9）均最低 [pdf:p8–p9 Sec. IV]。原稿微差：(1) Fig. 12 子图 (a)/(c) 轴标 `Absoulte error`(10⁻⁶)、(b)/(d) 为 `Relative error`(10⁻⁴)，图注标反且 p11 称绝对误差 10⁻⁴ 级大于相对误差 [pdf:p10–p11]；(2) Fig. 8–9 图例 `○`=SPMI、`*`=Cholesky，与图注互换 [pdf:p9]；(3) Table II 题写 `THREE METHOD` 实含 4 法；p9 称 Cholesky RAM 最多、SPMI 最少，Table III 实为 QR BRAM 最多(910)、本文 LUTRAM 最少(5,924)；p10 称 Table V 来自综合后，表题为 `POST IMPLEMENTATION` [pdf:p8–p10]；(4) Eq. (22) 印 6 阶 Hilbert 阵而正文写 `hilb(7)`；p6 称 RAM1 存对角元后又称存半个 Hermitian 阵，p7 称 6 块 RAM 而图 2–4 仅命 RAM0–RAM4；p9 将暗室图误引为 Fig. 11(a)（实为 Fig. 10(a)）；p3–p4 含 Eq. (7a) 重号及 Eq. (17b)/(18b) 下标笔误 [pdf:p3–p9]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产定位|核心内容|建议直看场景|
|---|---|---|---|
|[pdf:p1]|题名/摘要/Sec. I|元数据、控制/雷达背景、算法综述|核对作者卷期 DOI|
|[pdf:p2]|Sec. I–II-B；Eq. (1)–(4)|方阵转 Hermitian、外积 LDL 推导|复核 A=BB^H 与 LDL|
|[pdf:p3]|Sec. II-B；Fig. 1；Eq. (5)–(13)|上三角逆特性证明、4×4/8×8 分块|核对 0.5(N²-3N+2)|
|[pdf:p4]|Sec. II-B–D；Eq. (14)–(19)|2×2 递归逆、省首列与连乘式|复核 Eq. (17)–(18)|
|[pdf:p5]|Sec. II-D–III-A；Table I；Alg. 1|运算量表(嵌图)、浮点/定点例、伪代码|直查 Table I 与报错|
|[pdf:p6]|Sec. III-B–C；Fig. 2–3|LDL 与求逆硬件模块、数据流与 PE|核对 RAM 映射与 PE|
|[pdf:p7]|Sec. III-C–IV-A；Fig. 4–5|连乘模块、三段流水总图、三片板卡|核对流水与板卡拓扑|
|[pdf:p8]|Sec. IV-A–C；Table II–III；Fig. 6–7|MATLAB 耗时、72 阶资源表、条件数|直查 Table II/III|
|[pdf:p9]|Sec. IV-C–V；Fig. 8–9；Eq. (23)|表 III 分析、二范数误差散点图|核对 Fig. 8–9 图例|
|[pdf:p10]|Sec. V；Table IV–V；Fig. 10–12|雷达参数、LCMV、方向图、误差、表 V|直查表 IV/V 与图 11–12|
|[pdf:p11]|Sec. V–VI/文献/作者一|误差评述、多尺寸/多片展望、26 文献|核对多尺寸/多片声明|
|[pdf:p12]|作者简介(续)|后三位作者学术履历与照片|检索作者背景|
