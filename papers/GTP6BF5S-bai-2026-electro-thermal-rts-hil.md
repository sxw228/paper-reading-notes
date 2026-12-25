# Multilayer Device-Level Electro-Thermal Real-Time Simulation and Multipurpose HIL Testing of Power Electronics Converters

**作者**：Hao Bai, Xinyang Li, Jiaxin Tang, Zhen Yao, Ning Mao, Rui Ma, Wentao Jiang, Yang Zhou, Shengrong Zhuo, Fei Gao
**出处**：IEEE Transactions on Power Electronics, Vol. 41, No. 6, June 2026
**年份**：2026
**DOI**：10.1109/tpel.2025.3650187
**Zotero key**：GTP6BF5S
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：SiC MOSFET 高频变换器的纳秒级暂态与振荡超出传统实时仿真（RTS）单步算力；常规 HIL 仅测电气闭环，缺实时结温、损耗与应力输出 [pdf:p1–p2 Sec. I]、[pdf:p9 Sec. V-A]。
- **电热模型与双层架构**：由电气模型、一维热网络（Cauer/Foster）、损耗模块（通态解析式 + 开关能量查找表 LUT_E，忽略静态漏电）与温敏电参数（TSEP）更新闭环构成 [pdf:p2–p3 Sec. II-A, Fig. 1–2]。两层解耦运行 [pdf:p3–p4 Sec. II-B, Fig. 3–4]：Layer 1（实时）用静态开关模型解电路、损耗与 Tj，更新 Ron 并向 Layer 2 传 (I_L, V_CC, Tj)；Layer 2（慢于实时）以细步长跨多周期复现暂态，刷新 LUT_E 回传（T_exc>T_tot，T_mon>T_tot）。
- **多重分段线性化 SiC 求解器**：基于半桥换流单元（Ls、定值 Cgs、变值 Cds/Cdg、受控源 imos 及 Rrr/Lrr/K·v_Lrr 体二极管），三类分段免迭代 [pdf:p4–p7 Sec. III, Fig. 5–11]：(1) 按 vgs/Vth、vds/Vds_off、id/(K·v_Lrr) 分 3 阶段（Stage 1/2 为 4 阶，Stage 3 为 2 阶加显式 i_Lrr、ids），后向欧拉 + 并行高斯消元求逆 [pdf:p5–p7 Sec. III-B, IV-C]、[pdf:p12 Appendix]；(2) 恒定 Tj 下 imos 分片一阶泰勒展开 + 2D LUT 双线性插值 [pdf:p6 Eq. (8)–(9)]；(3) Cds/Cdg 分段常值 LUT [pdf:p6–p7 Eq. (10), Fig. 11]。由此支持闭环、故障注入与调频主动热控 HIL [pdf:p9–p11 Sec. V]。
- **边界与未报告项**：适于可拆为半桥单元的电路（Buck/Boost、单/三/多相桥式），作者明示对开关电容变换器与电流源逆变器受限 [pdf:p6–p7 Sec. III-B]。设暂态 V_CC/I_L/Tj 恒定、开关能量在 Ton/Toff 均分、Layer 1 借电感电流插延迟解耦双半桥 [pdf:p3 Sec. II-A]、[pdf:p5 Sec. III-B]、[pdf:p7 Sec. IV-B]；仅验单台两相 IBC 与单型号器件，实物限 48–72 V 低压，270 V 仅做 HIL，LTspice 热对比设理想壳冷 [pdf:p7 Sec. IV-A]、[pdf:p9 Sec. IV-D, V-A]。未报告：算例热网络形式/阶数/Rth 与 Cth 值、TSEP 系数、LUT 尺寸与位宽、两层资源拆分、DSP/接口型号，及 5 us 耗时与 Fig. 14 `Timed Loop (10us)` 的定时关系 [pdf:p7–p10 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：P_con=I_on^2·R_on，P_sw=LUT_E(V,I)/(T_on or T_off) [pdf:p3 Eq. (1)–(2)]；T_sys=h_sys=T_sw/m（m>100），h_dev=h_sys/k，T_dev=n·h_dev=[n/(mk)]T_sw，T_tot=p·T_dev=N·T_sw [pdf:p4 Eq. (3)–(6)]；dx/dt=Ax+Bu（Stage 1/2: x=[vgs,vds,ids,i_Lrr]^T, u=[vg,Vds_off,I_L,1]^T, Vds_off=Vd_on+I_L·Rd_on+Vcc；Stage 3: di_Lrr/dt=-(Rrr/Lrr)i_Lrr, ids=I_L+K·Rrr·i_Lrr，余 2 阶 [vgs,vds]^T），后向欧拉 X^{n+1}=(I-hA)^{-1}(X^n+hBu) [pdf:p5 Eq. (7)]、[pdf:p12 Eq. (A1)–(A18)]；vgs<=Vth 时 imos=0，否则 imos=k1+k2·vgs+k3·vds（泰勒+双线性 LUT），Cds/Cdg 分段常值 LUT [pdf:p6 Eq. (8)–(10)]。
- **平台与算例（Table II）**：XC7Z100-2FG900（Table I 标 2FFG900），LabVIEW FPGA 转 VHDL 经 Vivado 编译；两相 IBC 用 Wolfspeed C3M0060065J，Vin=128 V、Iload=6 A、Cout=440 uF、Rc=0.5 mOhm、L1=L2=800 uH、fsw=50 kHz、占空比 0.6、Rg=10 Ohm、驱动 -5/16 V [pdf:p7 Fig. 12, Table I–II]。Layer 1 为 10 MHz SCTL（h_sys=100 ns）；Layer 2 步长 h_dev=0.25 ns，正文报 T_dev=5 us，100 ns 暂态（400 步）耗时 2000 us，50 kHz 下每 100 周期刷新 [pdf:p7 Sec. IV-B–C]。基线：厂商 LTspice 及同参数实物台（双环 PI DSP、电子负载、红外热像仪）[pdf:p9–p10 Sec. V-A–B]。

**Table I：FPGA 总资源（Layer 1+2）** [pdf:p7 Table I]

| 项目 | Total Slices | Slice Registers | Slice LUTs | Block RAMs | DSP48s |
|---|---:|---:|---:|---:|---:|
| 总量 / 已用 | 54,650 / 32,452 | 554,800 / 48,029 | 277,400 / 95,082 | 755 / 690 | 2,020 / 1,012 |
| 利用率 | 59.4% | 8.7% | 34.3% | 91.4% | 50.1% |

**精度与多用途 HIL 量化汇总（含 Table III）** [pdf:p8–p11 Sec. IV–V]

| 工况（基线） | 核心量化结果 | 定位 |
|---|---|---|
| 开环（LTspice） | 多电压级（含 128 V/6 A）电压/电流均稳态误差 <1% | [pdf:p8 Fig. 15] |
| 器件 30 工况（LTspice） | 100–600 V/10–30 A 均误差：开通延迟 9.48%、上升 6.55%、关断延迟 2.08%、下降 0.02%、反恢复 0.28%；正文报损耗开通 <3%、关断 <8%（Fig. 17(a)/(b) 量程与图注须核原图） | [pdf:p9 Sec. IV-D, Fig. 17] |
| 热响应（LTspice） | Ta=50 °C 理想壳冷，270 V/5 A->8 A->300 V，稳态结温差约 0.1 °C | [pdf:p9 Fig. 18] |
| 低压 HIL 1–3（实物红外） | Vin=24 V, 50 kHz, Ta=25 °C，S21 Tc（HIL vs 实测/误差，括号 HIL Tj）：48 V/1 A 33.6 vs 33.9 °C/0.9%（33.9 °C）；72 V/1 A 34.8 vs 35.4 °C/1.7%（35.2 °C）；48 V/3 A 38.9 vs 37.9 °C/2.6%（39.7 °C） | [pdf:p10 Table III, Fig. 23–24] |
| 故障注入 4（实物红外） | 禁 S22 单相运行，S21 Tc：HIL 35.4 °C（Tj 35.9 °C）vs 实测 37.1 °C，误差 4.6% | [pdf:p10–p11 Table III, Fig. 26] |
| 高压热控（仅 HIL） | 128->270 V, Ta=50 °C；5 A/50 kHz Tj=76.1 °C，提频 100 kHz 达 90.8 °C；8 A/50 kHz 达 106.7 °C，降频 25 kHz 至 92.3 °C（减 14.4 °C） | [pdf:p11 Sec. V-D, Fig. 27] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与资产 | 内容概要与回查原页场景 |
|---|---|
| [pdf:p1 Title, Sec. I] | 题名、10 位作者、DOI 与 RTS 文献；核元数据 |
| [pdf:p2 Sec. I–II-A] | SiC 挑战、贡献与电热框架文字；查研究动机 |
| [pdf:p3 Fig. 1–2] | 电热框图、Cauer/Foster 热网络、Eq. (1)–(2)；核信号流 |
| [pdf:p4 Fig. 3–4] | 双层架构、混合时序、Eq. (3)–(6) 与 100 kHz 例；核步长 |
| [pdf:p5 Fig. 5–7] | SiC 等效电路、半桥单元、三阶段波形、Eq. (7)；核寄生连接 |
| [pdf:p6 Fig. 8–10] | 三阶段电路、状态机、imos 曲面、Eq. (8)–(10)；核判据与展开 |
| [pdf:p7 Table I–II] | Fig. 11–12（C–V/IBC）与资源/参数表；**必看**（嵌入表） |
| [pdf:p8 Fig. 13–16] | 两层硬件框图、开环与 400 V/10 A 波形；**必看**（`Timed Loop (10us)`） |
| [pdf:p9 Fig. 17–20] | 30 工况损耗、结温、HIL 框图与台架；**必看**（Fig. 17 量程） |
| [pdf:p10 Table III] | Fig. 21–24（实物台、电热波形、红外图）与表；**必看**（嵌入表） |
| [pdf:p11 Fig. 25–27] | S22 故障电热与红外图、270 V 热控与结论；**必看**（结温标值） |
| [pdf:p12 Appendix] | Eq. (A1)–(A18) 矩阵 A1–A3/B1–B3 与后向欧拉；复现必查 |
| [pdf:p13–p14 Ref., Bio.] | 文献 [6]–[29] 与 10 位作者简介；查引文 [27][29] 时回看 |
