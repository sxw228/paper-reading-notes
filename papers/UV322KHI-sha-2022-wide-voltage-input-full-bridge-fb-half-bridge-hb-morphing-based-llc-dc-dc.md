# Wide Voltage Input Full Bridge(FB)/Half Bridge(HB) Morphing-Based LLC DC–DC Converter Using Numerical Optimal Trajectory Control

**作者**：Deshang Sha, Xiao Yang
**出处**：IEEE Transactions on Industrial Electronics, vol. 70, no. 4, pp. 3697–3707
**年份**：2023
**DOI**：10.1109/TIE.2022.3177810
**Zotero key**：UV322KHI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
全桥与半桥（FB与HB）拓扑变形 LLC 谐振变换器可通过改变原边桥臂结构实现宽输入电压范围运行，但现有变形控制在面对输入电压突变时存在两类局限：一是多周期占空比渐变策略响应慢且易引发变压器偏磁 [pdf:p2 Sec. I] [pdf:p8 Sec. V]；二是现有基于理想模型或基波分析（FHA）的最优轨迹控制（OTC）仅在固定增益点水平跳转，忽略了寄生参数对增益曲线的影响，输入电压突变时目标频点偏差大，导致输出电压振荡与较长调节时间 [pdf:p2 Sec. I–II] [pdf:p4–p5 Sec. III]。

### 方法机制
本文提出基于离线数值查找表的数值最优轨迹控制（NOTC），使 FB 与 HB 切换支持可变电压增益过渡 [pdf:p2 Sec. II] [pdf:p3 Sec. III]：
1. **含寄生参数离线建模与查找表**：模型计入 MOSFET 输出电容 $C_{\text{OSS}}$、原副边漏感 $L_{lkp}$ 与 $L_{lks}$、变压器绕组间电容 $C_{TR}$（Maxwell 3D 对 PQ32/30 双层绕组仿真提取）及整流管结电容 $C_{jc}$ [pdf:p3–p4 Sec. III] [pdf:p4 Table I]。经 PSIM 参数扫描并在 MATLAB 中整理出 FB 与 HB 各自的稳态频率表 $f_N(G, I_o)$ 与轨迹圆半径表 $\rho_N(G, I_o)$ 存入 DSP [pdf:p3–p4 Sec. III] [pdf:p4 Fig. 6–9]。
2. **有限状态机与迟滞切换**：稳态采用 PI 线性变频控制；中断内采样 $V_{\text{in}}$ 与 $I_o$，基于全桥最高频对应输入电压 $V_{\text{th}}$ 与迟滞带 $V_h$ 判断切换（HB 下 $V_{\text{in}} < V_{\text{th}} - V_h$ 切 FB，FB 下 $V_{\text{in}} > V_{\text{th}} + V_h$ 切 HB），查表获取起止稳态频率及轨迹圆半径 [pdf:p3 Fig. 3–4]。
3. **变圆心单周期轨迹与 PI 重置**：电压以 $nV_o$、电流以 $nV_o/Z_o$ 归一化，使输入电压变化时基准不变 [pdf:p5 Sec. IV]。依据圆心移动解析计算单周期导通时间 $t_{\text{total}}$、周期 $T_{\text{tran}}$ 与占空比 $D_{\text{tran}}$，通过 `cmd_sw` 控制 $Q_3$ 常断、$Q_4$ 常通完成切换，并将 PI 输出置为新稳态频率 $f_{V_{\text{in}2}}$ [pdf:p3 Sec. III] [pdf:p5–p6 Sec. IV-A] [pdf:p7–p8 Sec. IV-B]。

### 精确边界条件
- **已验证范围**：PSIM 仿真验证 `300 V` 与 `525 V` 双向阶跃（增益 `1.5` 与 `0.857` 互切，`640 W`）[pdf:p6–p8 Sec. IV]；`640 W` 样机验证 `220–760 V` 输入、`400 V` 输出稳态及全范围原边 ZVS（`500 W`）[pdf:p9 Fig. 19–20]、约 `450 V` 双向切换对比 [pdf:p10 Fig. 21–23]、`350→550 V` 与 `450→250 V` 阶跃（`500 W`）[pdf:p10 Fig. 24–25] 及 `200–640 W` 效率曲线 [pdf:p10–p11 Fig. 27]。
- **显式前置条件**：开关频率限定在谐振频率以下（$f_s < f_r$）且位于查找表低频有效区，避免高频轻载失控 [pdf:p3–p4 Sec. III]；轨迹推导假设单周期内弧半径不变、$L_m$ 足够大使 Mode II 近似恒流充电 [pdf:p5–p6 Sec. IV-A]；需采样 $V_{\text{in}}$、$V_o$、$I_o$ 及较大 DSP 存储空间 [pdf:p9 Table III–IV]。
- **本文未涵盖或未报告**：未报告查找表网格分辨率、插值方式、DSP 存储占用与中断耗时，未报告轻载或空载模式切换、负载突变及宽输出调压实验；输入阶跃受限直流源 `EA-PSB 9750-60` 最短 `20 ms` 上升与 `60 ms` 下降时间 [pdf:p10 Sec. VI-C]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **变压器绕组间电容（Eq. 1）**：$C_{TR} = C_{(PU1,PU2)} + C_{(PD1,PD2)} + (C_{(SU1,SU2)} + C_{(SD1,SD2)})/n^2 = 200.079\text{ pF}$，其中 $PU1/PD1$ 为原边首层上下半绕组，$PU2/PD2$（公式项中副边对应标注为 $SU1/SU2/SD1/SD2$）为次层绕组 [pdf:p4 Eq. (1)]。
- **归一化基准**：电压基准 $nV_o$，电流基准 $nV_o/Z_o$，特征阻抗 $Z_o = \sqrt{L_r/C_r}$，励磁电流归一化幅值 $I_{LmN} = \frac{nV_o}{L_m}\frac{T_r}{4}\frac{1}{nV_o/Z_o}$ [pdf:p5 Sec. IV] [pdf:p6 Eq. (7)]。
- **FB 至 HB 过渡导通时间与周期（Eq. 8–15）**：以 $t_1 - t_0 = T_r/2$ 与 Mode II 恒流充电近似导出：
  $$t_{\text{total}} = t_2 - t_0 = \frac{T_r}{2} + \frac{C_r\left(\sqrt{\rho_2^2 - I_{LmN}^2} - \sqrt{\rho_1^2 - I_{LmN}^2} - 2V_{\text{in}2N} + V_{\text{in}1N} + 2\right)nV_o}{I_{Lm}}$$
  过渡周期 $T_{\text{tran}} = t_{\text{total}} + 0.5/f_{V_{\text{in}2}}$，占空比 $D_{\text{tran}} = t_{\text{total}}/T_{\text{tran}}$，其中 $\rho_1$、$\rho_2$ 分别为切换前后的轨迹圆半径，$f_{V_{\text{in}2}}$ 为目标稳态开关频率 [pdf:p6 Eq. (6)–(15)]。
- **HB 至 FB 过渡导通时间（Eq. 21）**：
  $$t_{\text{total}} = t_2 - t_0 = \frac{T_r}{2} + \frac{C_r\left(\sqrt{\rho_2^2 - I_{LmN}^2} - \sqrt{\rho_1^2 - I_{LmN}^2} - 3V_{\text{in}2N} + V_{\text{in}1N} + 2\right)nV_o}{I_{Lm}}$$
  周期与占空比定义同 Eq. (14)–(15) [pdf:p8 Eq. (20)–(21)]。

### 实验配置与寄生参数
| 类别 | 参数项 | 数值或型号 | 来源定位 |
|---|---|---|---|
| 样机规格 | 输入电压 $V_{\text{in}}$ / 输出电压 $V_o$ / 额定功率 | `220–760 V` / `400 V` / `640 W` | [pdf:p1 Abstract] [pdf:p9 Sec. VI-A] |
| 谐振槽（仿真 / 样机） | $L_r$ / $L_m$ / $C_r$ / 变比 $n$ | 仿真 `100 μH` / `300 μH` / `15 nF` / `1.125:1`；样机 `100.4 μH` / `299.5 μH` / `15.03 nF`（$f_r = 130\text{ kHz}$） | [pdf:p7 Table II] [pdf:p9 Table V] [pdf:p9 Sec. VI-A] |
| 寄生参数（Table I） | $C_{\text{OSS}}$ / $C_{TR}$ / $L_{lks}$ / $C_{jc}$ | `66 pF` / `200 pF` / `1.5 μH` / `160 pF` | [pdf:p4 Table I] |
| 关键器件与电源 | 主开关 / 整流管 / DSP / 磁芯 / 直流源 | `C3M0065090J` / `BYV29X-600AQ` / `TMS32028335` / `PQ 32/30` / `EA-PSB 9750-60` | [pdf:p9 Table V] [pdf:p10 Sec. VI-C] |

### 核心量化对比表
| 测试场景与方法 | 工况条件 | 输出电压波动 | 调节时间 | 其他关键指标 | 来源定位 |
|---|---|---|---|---|---|
| 仿真 FB→HB：无寄生模型 OTC | `300→525 V`，增益 `1.5→0.857` | `v_oN` 跌落 `0.08` | `≥ 0.4 ms` | 存在稳态增益偏差 | [pdf:p7 Fig. 13(a)] |
| 仿真 FB→HB：现有水平轨迹 OTC | `300→525 V`，增益 `1.5→0.857` | `v_oN` 过冲 `0.155` | `≥ 0.4 ms` | 沿增益曲线折返振荡 | [pdf:p7 Fig. 13(b)] |
| 仿真 FB→HB：所提 NOTC | `300→525 V`，增益 `1.5→0.857` | `v_oN` 波动 `0.035` | `0.27 ms` | 单周期进入目标轨迹 | [pdf:p7 Fig. 13(c)] |
| 仿真 HB→FB：无寄生模型 OTC | `525→300 V`，增益 `0.857→1.5` | `v_oN` 跌落 `0.24` | `≥ 0.4 ms` | 增益偏低致电压下陷 | [pdf:p8 Fig. 16(a)] |
| 仿真 HB→FB：现有水平轨迹 OTC | `525→300 V`，增益 `0.857→1.5` | `v_oN` 跌落 `0.48` | `≥ 0.4 ms` | 电压台阶下坠与振荡 | [pdf:p8 Fig. 16(b)] |
| 仿真 HB→FB：所提 NOTC | `525→300 V`，增益 `0.857→1.5` | `v_oN` 波动 `0.036` | `0.275 ms` | 单周期进入目标轨迹 | [pdf:p8 Fig. 16(c)] |
| 实验 FB→HB：现有 OTC [21] vs 所提 NOTC | 切换点约 `450 V` | `15.9 V` vs `4.5 V` | 长调节时间（未标数值）vs `12.02 ms` | 所提方法无偏磁 | [pdf:p10 Fig. 21] [pdf:p10 Fig. 23(a)] |
| 实验 HB→FB：现有 OTC [21] vs 所提 NOTC | 切换点约 `450 V` | `11.5 V` vs `3.5 V` | 长调节时间（未标数值）vs `6.8 ms` | 所提方法无偏磁 | [pdf:p10 Fig. 22] [pdf:p10 Fig. 23(b)] |
| 实验效率与增益误差 | `220–760 V`，`200–640 W` | — | — | 峰值效率 `97.8%`；满载 FB 增益 `1.82` 处忽略寄生致误差 `0.09`（实得 `1.73`） | [pdf:p5 Sec. III] [pdf:p10–p11 Fig. 27] |

> **原稿口径与排版注记**：① 样机额定功率标注 `640 W` [pdf:p1 Abstract] [pdf:p7 Table II]，而稳态、ZVS、阶跃及损耗分解（Fig. 19–20、Fig. 24–26）均在 `500 W` 下测试或计算 [pdf:p9–p10 Sec. VI]；② 原稿存在若干笔误：Sec. IV-B 标题及 Fig. 16(a)–(b) 图注误印为 `FB to HB`（实为 HB 至 FB）[pdf:p7–p8 Sec. IV-B]，Eq. (5) 下方正文圆心误写为 `(-Vin1N + 1, 0)` [pdf:p5 Sec. IV-A]，Eq. (20) 根号内误印为 `+` 号且省略 `N` 下标 [pdf:p8 Sec. IV-B]，以及第 8 页与第 11 页节号均编为 `VI.` [pdf:p8 Sec. VI] [pdf:p11 Sec. VI]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产编号 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 完整题名、作者单位、DOI、摘要及宽输入 LLC 综述引言 | 核对元数据与背景引用 |
| [pdf:p2] | Sec. I–II, Fig. 1–2 | FB 与 HB 拓扑（Fig. 1）、固定增益与变增益轨迹切换曲线（Fig. 2） | 核对开关状态与轨迹差异 |
| [pdf:p3] | Sec. III, Fig. 3–5 | DSP 控制框图（Fig. 3）、FSM 迟滞流程图（Fig. 4）、含寄生电路（Fig. 5） | 核对闭环逻辑与寄生元件 |
| [pdf:p4] | Sec. III, Table I, Eq. (1), Fig. 6–10 | 寄生参数图片表（Table I）、Eq. (1)、3D 频率与半径查找表（Fig. 6–9）、增益误差图（Fig. 10） | 必看图片表 Table I 与红框有效区 |
| [pdf:p5] | Sec. III–IV-A, Eq. (2)–(5) | 满载增益误差（`1.82` 误查得 `1.73`）、归一化基准、各模态圆方程 | 核对归一化及圆心笔误 |
| [pdf:p6] | Sec. IV-A, Fig. 11–12, Eq. (6)–(15) | FB→HB 轨迹与时域波形（Fig. 11）、轨迹仿真（Fig. 12）及过渡时间推导 | 回查 FB→HB 轨迹与推导 |
| [pdf:p7] | Sec. IV-A–B, Table II, Fig. 13–14, Eq. (16)–(19) | 仿真参数图片表（Table II）、FB→HB 波形对比（Fig. 13）、HB→FB 轨迹（Fig. 14） | 必看 Table II 与 Fig. 13 标值 |
| [pdf:p8] | Sec. IV-B–VI, Fig. 15–17, Eq. (20)–(21) | HB→FB 轨迹与波形对比（Fig. 15–16）、`640 W` 样机图（Fig. 17）及对比综述 | 直看 Fig. 16 标值与 Eq. (20) 笔误 |
| [pdf:p9] | Sec. V–VI-A, Table III–V, Fig. 18–20 | 文献对比表（Table III–IV）、样机器件表（Table V）、控制对比（Fig. 18）、稳态与 ZVS 波形（Fig. 19–20） | 必看图片表 Table III–V 与 ZVS 实拍 |
| [pdf:p10] | Sec. VI-B–D, Fig. 21–27 | 双向切换对比（Fig. 21–22）、放大波形（Fig. 23）、输入阶跃（Fig. 24–25）、损耗（Fig. 26）与效率（Fig. 27） | 必看示波器手标波动与调节时间 |
| [pdf:p11] | Sec. VI-D, Sec. VI (Conclusion), Refs [1]–[24] | 峰值效率 `97.8%`、结论、24 篇参考文献与作者简介 | 核对结论与参考文献 |
