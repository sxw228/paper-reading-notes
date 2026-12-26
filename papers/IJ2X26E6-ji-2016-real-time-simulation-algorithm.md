# A Real-time Simulation Algorithm for Power Electronics Circuit Considering Multiple Switching Events and Its Application on PXI Platform

**作者**：Weijiang Ji, Keyou Wang, Guojie Li, Jian Zhuang, Siwei Li, Jun Li
**出处**：IEEE 会议论文（DOI 标识 EEEIC 2016；源 PDF 仅印版权号 978-1-5090-2320-2/16/$31.00 ©2016 IEEE，未印会议全称）
**年份**：2016
**DOI**：10.1109/eeeic.2016.7555808
**Zotero key**：IJ2X26E6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：商业实时仿真器（RTDS、RT_LAB、ADPSS）昂贵或扩展受限；既有定步长开关重同步法或抑振不足或精度受限，变步长法难满足实时约束，B_FIRST 全局后向欧拉精度低于隐式梯形法 `[pdf:p1 Sec. I]`。
- **方法机制**：
  1. **PXI + LabVIEW 平台**：由上位机、PXIe-1082 机箱（嵌入式多 CPU）及外部模块构成，均运行 Windows 7 与 LabVIEW / Real-Time / FPGA，软件分接口、主簇、初始化、PWM、元件差分、开关、注入/历史电流与矩阵子系统；两算例由外置 FPGA 卡与控制器出 PWM 分担算力 `[pdf:p2–p3 Sec. II, Fig. 1–3]` `[pdf:p5 Sec. IV-A]`。
  2. **TB_FIRST 算法**：定网格下常规步用全局隐式梯形法 `[pdf:p3 Sec. III-B–C]`。对单步双开关（t_A, t_B），舍弃插值+外推的 Algorithm A，采用中点 t_C=(t_A+t_B)/2 线性插值的 Algorithm B，免除外推降精度及 (t_B−t_A) 步长加重导纳阵重构 `[pdf:p3–p4 Sec. III-C, Fig. 4]`。检出开关并重构导纳阵后，在 t_C 做 1 次 0.5Δt 后向欧拉重初始化（保电感电流、电容电压连续，以半步后值近似突变后电感电压与电容电流并探测再触发）；再按剩余时间比 x 分 B1/B2 两支以变步长加权维持导纳阵不变，接 1 或 2 次 0.5Δt 后向欧拉回网格 t+3Δt 并抑振；单步 ≥3 次开关两两顺序迭代修正 `[pdf:p4 Sec. III-C–E, Fig. 5]`。
- **精确边界条件**：
  - **已验证范围**：两类 2 kHz PWM 算例在 PXI 运行并与 PSCAD/EMTDC 离线比对：三相 VSC（独立多开关）与 Buck 斩波（IGBT/二极管因果开关/synchro-switch）；仅 VSC 10 μs 报告单步耗时分解 `[pdf:p5–p6 Sec. IV]`。
  - **显式前置条件**：定网格输出；需合理选 Δt 防多开关超时；重同步步须满足恒导纳阵条件；PWM 比较卸载至外置 FPGA 卡与外部控制器 `[pdf:p2 Sec. II-A3]` `[pdf:p4 Sec. III-C–D]` `[pdf:p6 Sec. IV-C]`。
  - **本文未涵盖或未报告**：未给 VSC/Buck 原理图、电气/控制参数及开关模型；未报 PXI 控制器型号/主频/内存、外置 FPGA/控制器型号及资源；未报量化误差（如 RMSE）；未单列单步 ≥3 次开关实测、Buck 耗时、多开关最坏执行时间及功率级闭环 HIL `[pdf:p2 Sec. II]` `[pdf:p5–p6 Sec. IV]`。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与原稿微差

- **加权积分** `[pdf:p3 Eq. (1)–(2)]`：dx/dt=f(x,t) (1)；x_{n+1}=x_n+h[θf(x_n,t_n)+(1−θ)f(x_{n+1},t_{n+1})] (2)。正文称 θ=1/2 为隐式梯形法、θ=1 为后向欧拉法；*微差*：Eq. (2) 中 θ 乘显式项 f(x_n,t_n)，与正文“θ=1 为后向欧拉”及 Eq. (10)–(11) 以 θ 为隐式权重口径存在位置差异 `[pdf:p3 Sec. III-B]` `[pdf:p4 Eq. (10)–(11)]`。
- **双开关插值/外推** `[pdf:p4 Eq. (3)–(7)]`：Algorithm A 由 Eq. (3) 线性插值 x(t_A)、Eq. (4) 外推 x(t_B)=x(t_A)+[(t_B−t_A)/(t_A−Δt)]·[x(t_A)−x(t+Δt)]、Eq. (5) x=(t+2Δt−t_B)/Δt（*微差*：Eq. (4) 分母印为 t_A−Δt，未印 `t+`）；Algorithm B 取 t_C=(t_A+t_B)/2 (6) 并按 Eq. (7) x(t_C)=x(t+Δt)+[(t_C−(t+Δt))/Δt]·[x(t+2Δt)−x(t+Δt)] 插值。
- **分段重同步** `[pdf:p4 Eq. (8)–(11), Sec. III-D, Fig. 5]`：x=(t+2Δt−t_C)/Δt (8)，0≤x≤1 (9)。0≤x≤1/2（B2）步长 (x+1/2)Δt 且 (1/2+x)θ=1/2 (10)，接 1 次 0.5Δt 后向欧拉至 t+3Δt（点 4）；1/2<x≤1（B1）步长 xΔt 且 xθ=1/2 (11) 至 t+2Δt（点 3），接 2 次 0.5Δt 后向欧拉至 t+3Δt。*微差*：Step 6 称 B1 两次半步后向欧拉至“point 4”，Fig. 5 标号依次为点 4（t+2.5Δt）与点 5（t+3Δt）；全稿混用 `TB_FIRST`、`TB_FISRT` `[pdf:p2 Sec. I]` `[pdf:p3 Sec. III]` 与 `TB-FIRST` `[pdf:p6 Sec. V]`。

### 实验配置与核心量化表

- **平台与基线**：Host 为 2.00 GHz Core i7（超线程）/ Win7 / LabVIEW；PXI 为 PXIe-1082（8 槽、1 GB/s/槽、100 MHz 时钟、PCI/定时/触发总线）配嵌入式仿真器（8 个高性能 CPU，各 800 MHz DDR2 RAM）/ Win7 / LabVIEW Real-Time & FPGA；外置 FPGA 卡与控制器出 PWM；基线为 PSCAD/EMTDC `[pdf:p2–p3 Sec. II]` `[pdf:p5 Sec. IV]`。

**表 1：VSC（0.04 s、2 kHz PWM）开关事件统计（TABLE I）** `[pdf:p5 TABLE I]`

| Δt (μs) | 0 次开关（步/%） | 1 次开关（步/%） | 2 次开关（步/%） | 总步数 / 原表 % 和 |
| --- | --- | --- | --- | --- |
| 10 | 3800 / 95.01 | 197 / 4.90 | 3 / 0.08 | 4000 / 99.99% |
| 15 | 2287 / 85.78 | 353 / 13.24 | 26 / 0.98 | 2666 / 100.00% |
| 50 | 553 / 69.15 | 235 / 29.34 | 12 / 1.51 | 800 / 100.00% |

**表 2：算例观测与 VSC（10 μs）单步耗时分解** `[pdf:p5–p6 Sec. IV]`

| 指标项 | 原文报告值 / 观测事实 | 定位 |
| --- | --- | --- |
| VSC 开关交点 | 2000–2500 μs 交点：2084、2185、2213、2302、2306、2402 μs；A/B 相 2302/2306 μs 同落 [2300,2310] μs | `[pdf:p5 Fig. 6]` |
| VSC 波形（0–0.04 s） | 本文 10/15 μs 与 PSCAD 10 μs 负载电压视觉高度重合；未报量化误差 | `[pdf:p5 Fig. 7]` |
| Buck 波形（0–0.02 s） | 10 μs 捕获 t_1（IGBT 断/二极管通）与 t_2（IGBT 通）；放大窗 3.5305–3.5309×10^-3 s、76.84–77 V 内本文 10 μs 较 PSCAD 10 μs 更近 PSCAD 1 μs；未报量化误差 | `[pdf:p5 Sec. IV-B]` `[pdf:p6 Fig. 8–9]` |
| VSC 10 μs 耗时分解 | 计算 3.15 μs；传输 1.54 μs；空闲等待同步 5.08 μs；其余未单列（差值 0.23 μs） | `[pdf:p6 Sec. IV-C]` |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 内容摘要 | 建议直看场景 |
| --- | --- | --- | --- |
| `[pdf:p1]` | 题名、作者、摘要、基金、Sec. I | 版权号 `978-1-5090-2320-2/16/$31.00 ©2016 IEEE`；平台与算法综述 | 核对元数据、作者单位与基金号 |
| `[pdf:p2]` | Sec. I（续）、II-A/B1；Fig. 1–2 | Fig. 1 架构图；Fig. 2 实物照；Host/PXIe-1082/外部模块配置 | 核查硬件互联与实验室平台实物 |
| `[pdf:p3]` | Sec. II-B2、III-A–C；Fig. 3–4；Eq. (1)–(2) | Fig. 3 软件数据流；Eq. (1)–(2) 加权积分；Fig. 4 A/B 对比 | 核对信号流、Eq. (2) θ 位置与 Fig. 4 标号 |
| `[pdf:p4]` | Sec. III-C–E、IV（引）；Fig. 5；Eq. (3)–(11) | Eq. (3)–(11) 公式；Fig. 5 B1/B2 步进（文本层漏 `≤`） | 核对 Eq. (4) 分母、不等号与 Fig. 5 点号 |
| `[pdf:p5]` | Sec. IV-A/B（文）；Fig. 6–7；TABLE I | Fig. 6 开关交点；TABLE I 事件统计；Fig. 7 负载电压对比 | 核对 6 交点、TABLE I 原始值与 Fig. 7 波形 |
| `[pdf:p6]` | Sec. IV-C、V、Refs [1]–[12]；Fig. 8–9 | Fig. 8 Buck 电流；Fig. 9 电压及放大图（文本层乱码）；耗时分解 | 必看原图核对 Fig. 9 图例、放大刻度与耗时 |
