# The Limitations of Digital Simulation and the Advantages of PHIL Testing in Studying Distributed Generation Provision of Ancillary Services

**作者**：Panos C. Kotsampopoulos, Felix Lehfuss, Georg F. Lauss, Benoît Bletterie, Nikos D. Hatziargyriou
**出处**：IEEE Transactions on Industrial Electronics, Vol. 62, No. 9, pp. 5502–5515
**年份**：2015
**DOI**：10.1109/TIE.2015.2414899
**Zotero key**：HQ36QJRB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：评估弱 MV 馈线 15 MW 电力电子 DG 提供 cosφ(P)/Q(U) 服务时与 OLTC 的闭环协调 [pdf:p1]、[pdf:p8]。纯仿真难建模商用逆变器内部控制与未知时延而漏检失稳，开环测试缺全网耦合，全尺寸 PHIL 难在实验室实施 [pdf:p1–p2]、[pdf:p10]。
- **方法机制**：（1）**软件阻抗缩比 PHIL**：基于 ITM，用 2 kVA LV 商用 PV 逆变器对接仿真 MV 网；保电流相等并将软件阻抗乘 b/a（变压器容量除 b/a）等效放大功率，与电流缩放等价 [pdf:p3–p4]、[pdf:p11]。（2）**阻抗转移法**：硬件串入物理阻抗 Z_sh、软件线路扣除 a·Z_sh，保等效性、增硬减软以增强稳定并取消或抬高 LPF 截止频率；导出阻感上下界及先加阻抗、再高频下调 LPF 流程 [pdf:p3–p7]。（3）**2 点滑动平均**：反馈电流加 (1+z⁻¹)/2，低相移抑制大电感放大传感器噪声所致公共节点电压振荡 [pdf:p8]。（4）**闭环对比**：对比缩比 PHIL 与 15 MW 纯仿真验证 DG–OLTC 协调 [pdf:p8–p10]。
- **精确边界**：已验证：虚拟 PHIL 验等效性、40 mA 噪声抑制与 50 Hz 精度 [pdf:p4–p5]、[pdf:p12]；实物 PHIL 验 cosφ(P)/Q(U) 调档、Q(U) 振荡及 HV 跌落启停 [pdf:p8–p10]。局限：Eq. (16)–(17) 需知 HUT 传函且仅限纯阻感（含电容不充分）；复杂网仅移直连公共节点阻抗（仅移 MV 线，变压器留软件侧）；Padé 判据 Eq. (10) 多工况不可靠且略 ζ≥0 偏保守 [pdf:p6–p7]。未涵盖/未报告：Sec. III-C 抽头耗尽仅纯仿真 [pdf:p10]；逆变器/功放型号、单相硬件与三相网接线映射、实物最终 LPF 截止频率及 ζ 解析式未报告 [pdf:p4–p11]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 缩比与转移：a=V_SW/V_HW=V_MVp/V_LVp，b=(S_full/S_red)_1p=(P_full/P_red)_1p，c=I_SW/I_HW=b/a=k=S_B/S'_B，ΔZ=α·Z_HW，Z'_SW=(b/a)Z_SW−a·Z_sh（Z_sh=R_sh+jX_sh）[pdf:p3–p4 Eq. (1)–(5)]、[pdf:p11 Eq. (20)–(25)]。
  - 稳定与转移界：G_OL=(1/a)e^(-sT_d)G_filter·Z_SW/Z_HW；略 G_filter 计缩比得 G_OL=e^(-sT_d)(b/a²)Z_SW/Z_HW，稳态需 L_SW<(a²/b)L_HW（a=b=1 时 L_SW<L_HW，R_SW<R_HW+(2/T_d)(L_SW+L_HW) 或 R_SW<R_HW+ζ, ζ≥0），a 按 a² 增稳、b/c 减稳 [pdf:p5–p6 Eq. (6)–(14)]。移阻抗得 G_OL=e^(-sT_d)[(b/a²)Z_SW−Z_sh]/(Z_HW+Z_sh)；下界 L_sh,min=[(b/a²)L_SW−L_HW]/2、R_sh,min=[(b/a²)R_SW−R_HW]/2，上界 R_sh,max=(b/a²)R_SW、L_sh,max=(b/a²)L_SW [pdf:p6–p7 Eq. (15)–(19)]。
  - 频域误差：G_ideal=Z_HW/(a·Z_HW+Z_SW)，G_real=e^(-sT_d)G_filter·Z_HW/[a(Z_HW+Z_sh)+e^(-sT_d)G_filter·G_LPF(Z_SW−a·Z_sh)]，Error(jω)=|(G_real−G_ideal)/G_ideal|·100% [pdf:p12 Eq. (26)]。
- **实验配置**：Opal-RT eMEGAsim 多核 DRTS+线性功放+电流传感器+单示波器同步；虚拟 PHIL 与 15 MW 对照用 Simulink（P,Q 源+20% Q_max/s 限幅）[pdf:p5]、[pdf:p8]。拓扑（Fig. 2–3）：HV 源（S_sc=1 GVA,R/X=1/6）→110/30 kV 30 MVA OLTC 变（U_x=11.92%,U_r=0.37%；测二次电压，参考 1 p.u.，1%/档）→10 km MV 线（R=0.253,X=0.355 Ω/km）；硬件 1/α 功放经 IEC 61000-3-3 阻抗与电感接 2 kVA（230 V,cosφ∈[0.85,1],8.7 A 最大）商用 PV 逆变器与 DC 源；缩比 a=75.3,b=2941.2,c=k=39.06,S'_B=128 kW [pdf:p4–p5]、[pdf:p11]。

| 系统 | 原表参数 | 不移阻抗 | 阻抗转移 | 误差口径 |
|---|---|---|---|---|
| 实物 PHIL（Figs. 2–3） | DRTS 10 us；G_amp=4.2e⁻⁶/(2.6419e⁻¹³s²+0.8e⁻⁶s+1)；测延 1 us；R_sh=0.597 Ω,L_sh=4.84 mH | 虚拟需 35 Hz LPF；50 Hz 误 9% | 虚拟用 8 kHz LPF；50 Hz 误 0.1% | 额定电流、最小 cosφ 电压幅值 [pdf:p5 Table I]、[pdf:p12] |
| 简化 R,L（a=1） | DRTS 10 us；G_filter=1/(2.6419e⁻¹³s²+0.8e⁻⁶s+1)；T_d=25.2 us；Z_SW=2e⁻³s+10；Z_HW=0.1e⁻³s+1；Z_sh=0.955e⁻³s+4.55 | Nyquist 需 500 Hz LPF；50 Hz 误 9% | 无 LPF；50 Hz 误 0.4% | Eq. (26) 闭环误差（0–2000 Hz 见 Fig. 16）[pdf:p12 Table II] |

| 工况 | 设置 | PHIL 实测 | 15 MW 纯仿真 | 来源 |
|---|---|---|---|---|
| cosφ(P) 调档 | cosφ_min=0.9（VDE-AR-N 4105）；OLTC ±0.7% | 往复调档；第 3 档未触（略在死区内） | 往复调档并触第 3 档 | [pdf:p8–p9] |
| Q(U) 调档 | Q(U) ±1%,0.85@102.5%；OLTC ±0.7% | 调档更少；调档触电压/无功振荡（内部延时致失稳），无额外档 | 平滑无振荡，多 1 档；第 2 档前偏差小 | [pdf:p9–p10] |
| 阶跃+跌落 | HV 1→0.96 p.u.；OLTC ±1%；Q(U) 停 vs 启（0死区,0.85@101%） | 停用一致；启用后阶跃即振荡（跌落前起振） | 启/停均无振荡，漏检失稳 | [pdf:p10] |
| Q(U) 对抗 | HV 0.96 p.u.,t=60 s 跌 -3%；OLTC ±0.7%；Q(U) 0死区 0.85@102% | 未做 PHIL | 初调 7 档（cosφ=1 仅 4 档），t=60 s 余 1 档耗尽，停 0.985 p.u. | [pdf:p10] |

- **口径注记**：（1）电压比混用 a/α，Eq. (16)–(19) 将 L,R 写为 (s) 函数 [pdf:p4–p7]；（2）Table I 印 G_amp=4.2e⁻⁶/(…)，Table II 分列 G_filter 与 T_d=25.2 us [pdf:p5]、[pdf:p12]；（3）噪声仿真用 5 kHz LPF，精度列 35 Hz/8 kHz，实物 LPF 未单列 [pdf:p8]、[pdf:p12]；（4）Fig. 2 三相、Sec. III 称 2 kVA，Appendix I 按单相 1.7 kW（2×0.85）与 15/3 MW 计 b=2941.2 [pdf:p4]、[pdf:p11]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1–p2] | 首页、Abstract、Nomenclature、Sec. I | 元数据、符号表与引言 | 核元数据与符号 |
| [pdf:p3] | Fig. 1、Sec. II-A、Eq. (1) | 测试演进框图、ITM 与缩放 | 核 Fig. 1 架构 |
| [pdf:p4] | Fig. 2、Eq. (2)–(5) | 110/30 kV 网架/PV 拓扑与转移式 | 必看 Fig. 2 参数 |
| [pdf:p5] | Fig. 3–4、Table I、Eq. (6)–(7) | 转移电路、重合验证、PHIL 表 | 必看 Fig. 3/Table I |
| [pdf:p6] | Sec. II-B、Eq. (8)–(17) | Routh/Padé 判稳与最小转移界 | 核 a²/b 推导 |
| [pdf:p7] | Fig. 5、Eq. (18)–(19) | 移阻抗与 LPF 流程、上界/局限 | 核判稳流程 |
| [pdf:p8] | Fig. 6–7、Sec. II-C、Sec. III | 滑动平均抑噪与算例配置 | 必看 Fig. 6–7 |
| [pdf:p9] | Fig. 8–11、Sec. III-A–B | cosφ(P)/Q(U) 调档与振荡 | 必看 Fig. 8–11 |
| [pdf:p10] | Fig. 12–14、Sec. III-B–C、Sec. IV | HV 跌落、纯仿真耗尽与结论 | 必看 Fig. 12–14 |
| [pdf:p11] | Sec. IV（续）、Appendix I、Eq. (20)–(25) | 电压/电流/阻抗缩放推导 | 核 15 MW 缩比 |
| [pdf:p12] | Eq. (26)、Fig. 15–16、Table II、Ref. [1]–[12] | 闭环框图/误差、简化表与频响 | 必看 Fig. 15–16/Table II |
| [pdf:p13–p14] | Ref. [13]–[35]、五位作者简介 | 核心文献与作者履历 | 追踪 [20]–[24]/[30]–[35] |
