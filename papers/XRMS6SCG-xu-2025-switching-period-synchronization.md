# Switching-Period-Synchronization-Based Real-Time Simulation Method Suitable for Power Converters With High Switching Frequency

**作者**：Jin Xu, Pan Wu, Zirun Li, Keyou Wang, Guojie Li, and Bei Han
**出处**：IEEE Transactions on Industrial Electronics（Early Access）
**年份**：2025
**DOI**：10.1109/tie.2025.3553165
**Zotero key**：XRMS6SCG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：百 kHz 级变换器（SST、OBC）的传统时间步长同步（TSS）实时仿真需取步长约 1% Tsw（200 kHz 取 50 ns）并逐拍同步真实时钟，受硬件制约难以缩步；经典 Dommel 法在 FPGA 50 ns 级亦难实时 [pdf:p1–p4 Sec. I–III]。
- **方法机制**：
  1. **DSS-EMT**：基于梯形法伴随电路与电阻开关模型（RSM，电导 Yon/Yoff），消去 In、Vb，将 5 步求解压缩为历史电流状态 X=Ih 与输出 Y=[Vn,Ib]^T 的离散状态空间方程，状态与输出并行算 [pdf:p2–p3 Sec. II]。
  2. **开关周期同步（SPS）与仿真调制**：解耦采样、步长、同步与输出间隔，以 Tsw 为主步长 Δtm 与同步周期，主步内按开关事件分可变子步长 Δtsi（子步不同步）[pdf:p3–p4 Sec. III]。控制器按 Tsw 输出周期常值调制波 D^(n)，仿真调制模块按 Δtsi^(n)=fi(D^(n)) 与 {Si} 顺序迭代可变步长 DSS-EMT [pdf:p4 Fig. 3]：PFC（SPWM，[-1,1] 三角波）分 7 子步/8 状态并附 D1–D3 排序与 (G1G3G5)2 修正算法 [pdf:p4–p5 Sec. IV-A]；DAB（单移相，[0,2] 锯齿波）分 4 子步/4 状态 [pdf:p5–p6 Sec. IV-B]；附录扩至 DC-DC（3 子步）、DAB UPS（8 状态/8 子步）、PFC sw1 故障（增 IX–XII）与 DAB 死区 Td（8 状态/8 子步）[pdf:p6] [pdf:p10–p11]。
  3. **FPGA 多速率求解器**：按开关频率解耦，接口步长 Δtde 取主步长最大公约数并用 ZOH；离线按 Δtb 离散化 Δtsi，预存归一化 A,B,C,D 至 BRAM；运行期定点并行算 AX,BU,CX,DU 四个 MVM，按行读 BRAM 并流水化点积（DP）[pdf:p6–p7 Fig. 7–8] [pdf:p10 Sec. VII]。
- **精确边界条件**：
  - **已验证范围**：OBC（Δtde=5 μs）HIL 闭环阶跃对标 PSCAD 50 ns；DAB 50–200 kHz 扫频误差与非实时 0.2 s 测速；100 kHz DC-DC、三模块输入串联输出并联级联 DAB、PFC sw1 故障（t=0.2 s 持续 0.02 s）与 DAB 死区（Td=0.2 μs）波形对标 PSCAD [pdf:p7–p9 Sec. VI]。
  - **显式前提**：交互为单周期常值调制波 D^(n)；IGBT-二极管对为理想受控开关；多速率用 ZOH；矩阵归一化至 [-1,1] 按 Δtb 预存；级联 DAB/MMC 需额外解耦与等效建模 [pdf:p4–p7] [pdf:p10 Sec. VII]。
  - **未涵盖或未报告**：未报 Δtb 值、BRAM 条目数与矩阵维数；未报 Yon/Yoff、PI 参数与解耦方程；未说明 Table VIII 测速硬件平台；未报 Fig. 11–14 误差、资源及是否全走 HIL，MMC 无仿真；未报 IO 型号、链路延迟与示波器定标；自然换流预测与插值/外推接口留作未来工作 [pdf:p2] [pdf:p6–p11]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式** [pdf:p2–p4 Eq. (1)–(14)] [pdf:p6 Table V] [pdf:p11 Table AVII]：
  - `Ys=1/Rs,Is=Vs/Rs,YL=Δt/(2L),YC=2C/Δt,Yo=1/Ro,YSWk∈{Yon,Yoff}`；`Ih^(n)=αYbVb^(n-1)+βIb^(n-1)`（电感 α=β=1，电容 -1）；`X^(n+1)=AX^(n)+BU^(n)`，`Y^(n)=CX^(n)+DU^(n)`（`X=Ih,U=Is,Y=[Vn,Ib]^T`），`A=B=(β-(α+β)YbM^TYn^(-1)M)|S^(n)`，`C=D=[-Yn^(-1)M;I-YbM^TYn^(-1)M]|S^(n)`。
  - SPS：`Δtsi^(n)=fi(D^(n))`，主步内按 `(Si^(n),Δtsi^(n))` 更新。PFC（`D1≥D2≥D3`）：`ti-t0=(D_{4-i}+1)Tsw/4`（i=1..3），`(3-D_{i-3})Tsw/4`（i=4..6）；DAB：`(1-D)Tsw/2,DTsw/2` 重复两半周期（死区各主步前插 Td 并减 Td）。
- **平台与参数** [pdf:p7–p8] [pdf:p11 Table AVIII]：NI PXIe-7975R（K7-410T，160 MHz，1 tick=6.25 ns）+ DSP TMS320F28335（USB）+ 上位机（TCP）+ IO 模块与示波器；定点 `<±M,N>`：矩阵 `<±32,1>`、向量 `<±25,14>`，每次乘耗 2 个 25×18 DSP48。OBC：Uabc=380 V(RMS)、Lin=1 mH、Cdc=1000 μF、Vdc_ref 800→700 V、fsw1=50 kHz、Lt=20 μH、n=2、CL=1000 μF、RL=16 Ω、fsw2=200 kHz、Vo_ref 400→350 V（未列表）；DC-DC：Vs=400 V、Rs=0.01 Ω、L=1 mH、C=100 μF、Ro=20 Ω、fsw=100 kHz。
- **160 MHz 实测耗时** [pdf:p9 Table VII]：PFC 设 20 μs / 实测 17.6 μs（2817 ticks）；DAB 设 5 μs / 实测 2.03 μs（324 ticks）。
- **DAB 扫频精度（Vo 对标 PSCAD）与非实时 0.2 s 耗时** [pdf:p8–p9 Table VI, VIII]：

|fsw(kHz)|TSS Emax(%)|TSS Estd(%)|SPS Emax(%)|SPS Estd(%)|TSS(s)|SPS(s)|加速比|
|---|---|---|---|---|---|---|---|
|50|4.1200|0.3351|4.0825|0.3390|36.82|0.7161|51.42|
|80|1.9847|0.2247|1.9979|0.2251|59.77|1.0923|54.72|
|100|1.8486|0.1873|1.8233|0.1871|74.62|1.2717|58.68|
|160|0.7905|0.1671|0.7847|0.1684|124.3|1.9252|64.56|
|200|0.6013|0.1040|0.5943|0.1051|148.5|2.3985|61.91|

- **FPGA 资源对照** [pdf:p10 Table IX]：

|方法/文献|算例|Δt(μs)|fsw(kHz)|FPGA|FF|LUTs|BRAM|DSP48|
|---|---|---|---|---|---|---|---|---|
|本文 SPS|OBC|5,20|200,50|K7-410T|74361(14.6%)|65095(25.6%)|434(54.6%)|32(2.1%)|
|本文 TSS|OBC|0.05,0.2|200,50|K7-410T|196869(38.7%)|137262(54.0%)|91(11.4%)|747(48.5%)|
|[12] DMM-NTT|Battery charger|0.1|200|K7-325T|16835(4.1%)|6513(3.14%)|143.5(32.3%)|480(57.1%)|
|[15] DMM-FPI|LLC|0.025|500|K7-325T|1697(0.4%)|1095(0.5%)|22(4.9%)|88(1.05%)*|
|[29] SEO-DAT|MMAB|2.5|200|MPSoC|—|15444(13.2%)|48(6.3%)|319(25.6%)|

- **原稿微差**：(1) p2 将电导 Yoff/Yon 误称 resistance；(2) Eq. (9) 为分块列矩阵，Eq. (11) 记 `[-Yn^(-1)M,I-YbM^TYn^(-1)M]^T`；(3) Sec. III-A 提门极高采样，后文实传调制波 D^(n)；(4) Table VI/VIII 注 `Δt(μs)=0.01×1/fsw`、`1/fsw` 而 fsw 为 kHz（实义 0.01Tsw、Tsw）；(5) 正文称加速比 50~60，Table VIII 为 51.42–64.56；(6) Sec. VI-A 记 DC-DC 电流 ILt，Fig. 11 标 IL；(7) Table IX `*` 处 [15] 印 `88(1.05%)`（同芯片 [12] 为 `480(57.1%)`）[pdf:p2–p4] [pdf:p8–p10]。

## 3. 视觉与证据地图（逐页回查索引）

|PDF页|资产|摘要|直看场景|
|---|---|---|---|
|[pdf:p1]|Abstract、Sec. I|题名、作者、Early Access、DOI、综述|核版本署名|
|[pdf:p2]|Fig. 1、Eq. (1)–(4)|3 贡献；DC-DC 伴随电路；梯形法导纳|核伴随电路|
|[pdf:p3]|Eq. (5)–(11)、Sec. II–III|DSS-EMT 矩阵；HIL 实时 2 准则|核推导记法|
|[pdf:p4]|Fig. 2–3、Table I、Eq. (12)–(14)|TSS/SPS 对比、主流程与 SPWM 公式|核同步调制|
|[pdf:p5]|Fig. 4–5、Table II–III、Alg.|OBC 拓扑/控制；PFC 7 子步与算法|核接线算法|
|[pdf:p6]|Fig. 6–7、Table IV–V|DAB 4 子步；FPGA 预存与 MVM 架构|核流水索引|
|[pdf:p7]|Fig. 8–9、Sec. V–VI-A|多速率框图；HIL 实物图；定点位宽|核硬件定点|
|[pdf:p8]|Fig. 10–11、Table VI|OBC 实拍 vs PSCAD；扫频误差；DC-DC|核波形表注|
|[pdf:p9]|Fig. 12–14、Table VII–VIII|级联 DAB/故障/死区；ticks 与加速比|核接线耗时|
|[pdf:p10]|Table IX、Sec. VII、Table AI–AV|资源对照；结论局限；DC-DC/UPS/故障表|核资源附录|
|[pdf:p11]|Table AVI–AVIII、Refs [1]–[29]|DAB 死区表；DC-DC/OBC 参数；引文 1–29|复现参数表|
|[pdf:p12]|Refs [30]–[36]、作者简介|引文 30–36（含 SST [33]）与作者履历|溯前期工作|
