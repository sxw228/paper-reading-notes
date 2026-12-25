# Constant-Parameter Average-Value Model of Power-Electronic Voltage-Source Converters With Direct Interface in Electromagnetic Transient Simulators

**作者**：Seyyedmilad Ebrahimi, Taleb Vahabzadeh, and Juri Jatskevich
**出处**：IEEE Open Journal of Power Electronics, vol. 5, pp. 1446–1458
**年份**：2024
**DOI**：10.1109/OJPEL.2024.3456729
**Zotero key**：TP3QHWN9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：非迭代节点型 EMT 仿真器（PSCAD、RSCAD）中的间接接口模型（IDI-AVM）以受控源衔接交直流侧，被迫读取前一步网络解产生一步长延迟（Fig. 4 以 50 Hz/15 V/2 Ω、Δt=500 μs 演示滞后 500 μs）[pdf:p2 Sec. I]；[pdf:p4 Fig. 4]，大步长下诱发误差或失稳，步长限于 ~50 μs [pdf:p11–p12 Table 1, Sec. IV]。既有直接接口均有矩阵重算代价：SSAVM（SSN）须内埋交流 RL 与直流 C，限定外拓扑且每步重算导纳阵与复杂历史电流 [pdf:p2 Sec. I]；[pdf:p4–p6 Figs. 5–6]；前期 DI-AVM 支持任意外电路，但 4×4 等效阵随 θ_s(t)、δ(t) 时变，迫使整网导纳阵每步重算分解（[29] 预计降速 2–4×）[pdf:p2 Sec. I]；[pdf:p6–p7 Sec. II-C–D]。
- **方法机制（CP-DI-AVM）**：将 DI-AVM 对称阵 R_VSC(t) 分块为时变耦合块 R_1、R_2、R_3 与常值阻尼 R_x [pdf:p7 Eq. (27), (32)]。将时变耦合压降移出网络矩阵，由前两步电流线性外推 2i(t−Δt)−i(t−2Δt) 得历史压降 e_abc^hR、e_dc^hR，并以 2v_dc(t−Δt)−v_dc(t−2Δt) 替换单步历史项得 e'_abc^h、e'_dc^h [pdf:p7 Eq. (33)–(36)]。接口化为恒参电路：交流侧为三只理想受控电压源（PSCAD 中 R=0），直流侧为受控电流源 i'_dc 与常值 R_x 并联，无需更新整网导纳阵且可用商业 EMT 标准元件实现；控制器与 PLL 在外部，仅输入 θ_s、δ、M（及 R_x），独立于跟网/构网控制 [pdf:p7–p8 Figs. 8–9]；[pdf:p12 Sec. III-E]。
- **边界与未报告项**：快速平均法忽略开关纹波，仅留直流均值与交流基频，默认无损且 0<M<1 [pdf:p2–p5 Eq. (3)–(4), (7), (16)]。外推缩窄大步长上限：CP-DI-AVM 在 ~150–170 μs 内 2-范数误差 <~2%，超 ~180 μs 陡升；DI-AVM 与 SSAVM 至 300 μs 仍 <1% [pdf:p10 Fig. 12]。R_x 凭经验权衡精度与刚性，无解析式或稳定判据 [pdf:p8–p9 Sec. III]。验证限于单一 19-VSC（~200 节点）离线 PSCAD 仿真，仅 VSC1–2 含闭环 PI 与 PLL，VSC3–19 用固定 (M, δ)，VSC8–19 直流侧为 250 A 恒流源 [pdf:p8–p9 Sec. III-A]；[pdf:p12 Appendix]。未报告实时硬件（RTDS/OPAL-RT/FPGA）、PSCAD 版本、开关载波/插值及规模扩展数据；相对 DI-AVM 提速在 Sec. III-E 称近 2.5×、Sec. IV 称近 2.3×，Table 1 实测 2.22–2.25× [pdf:p11–p12 Table 1, Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

- **基础与对照模型**：v_qd=[K(θ_s)]v_abc、i_qd=[K(θ_s)]i_abc，δ=tan⁻¹(v_d/v_q)，|v_abc|=w_v v_dc，w_v 取 M/2（SPWM）、2M/π（六步）或 M/√3（SVPWM）[pdf:p2 Eq. (1)–(4)]。IDI-AVM 阻尼补偿 i_dc=i'_dc−v_dc(t−Δt)/R_x+v_dc(t)/R_x，受控源滞后取 t−Δt 量 [pdf:p4 Eq. (9)–(12)]。SSAVM 对内埋 RL–C 梯形离散得 i_VSC^ss=G_VSC^ss(t)e_VSC^ss+i_VSC^{h,ss}（R_L=2L/Δt、R_C=Δt/(2C)，第 4 对角项 3M²/(8R_eq)+1/R_C）[pdf:p5 Eq. (13)–(21)]。DI-AVM 为 v_VSC=R_VSC(t)i_VSC+e_VSC^h（对称阵含 cos(2θ_s−2δ+φ) 交流项、w_v R_x cos(θ_s−δ+φ) 耦合项与 R_x），Norton 求逆需交流端串极小电阻 r_ε [pdf:p6–p7 Eq. (22)–(31)]。
- **CP-DI-AVM 核心式** [pdf:p7 Eq. (32)–(37)]：分块 R_VSC=[[R_1, R_2], [R_3, R_x]]，v_abc≈e_abc^hR+e'_abc^h、v_dc≈e_dc^hR+e'_dc^h+R_x i_dc；e_abc^hR=[R_1, R_2][2i_VSC(t−Δt)−i_VSC(t−2Δt)]，e_dc^hR=R_3[2i_abc(t−Δt)−i_abc(t−2Δt)]；e'_VSC^h 以 2v_dc(t−Δt)−v_dc(t−2Δt) 替换 Eq. (28) 中 v_dc(t−Δt)；直流注入 i'_dc=−(e_dc^hR+e'_dc^h)/R_x。
- **配置与工况** [pdf:p3 Fig. 1]；[pdf:p8–p12 Sec. III, Appendix]：PSCAD/EMTDC（i7-9750H @2.60 GHz）；19-VSC（~200 节点），60 Hz AC 母线 420/69/115 kV，DC 母线 500/200 kV；Fig. 1 图像变比：T1 420:230、T2 420:69、T3–4 250:69、T5–7 69:115、T8–12 69:33、T13–19 115:33 kV；完整 RLC 与 VSC1–2 PI/PLL 见 Appendix。基线：1 μs Ref. AVM 与 2 μs 开关模型；R_x=30 Ω（CP-DI-AVM、Snub-1）或 2 Ω（Snub-2）。四工况：(A) 1.5 s 功率阶跃（t=0.5 s，VSC5 379→24 MW，M: 0.7→0.8、δ: 10°→−5°）；(B) 9 s 变频（t=1 s 起 AC Bus 1 ~50–70 Hz 波动，观 VSC2）；(C) 不平衡（t=0.1 s 正序减半+40% 负序/30° 相移，观 VSC2）；(D) 故障（t=0.2 s，T19 副边 A 相 3.5 Ω 接地 54 ms，观 VSC19）。后三类仅 150 μs vs 2 μs 波形比对，无定量误差。

### 核心量化表（1.5 s 工况，提取自 p11 嵌入图 Table 1）[pdf:p11 Table 1]

| 模型 | Δt=10 μs（总/步） | Δt=50 μs（总/步） | Δt=150 μs（总/步） | 误差与步长边界（对比 Ref. AVM）[pdf:p10 Fig. 12] |
|---|---:|---:|---:|---|
| IDI-AVM | 18.9 s（126 μs） | 3.8 s（127 μs） | ×（×） | Snub-1 150 μs 失稳；Snub-2 5–10 μs 超 1.5–2%；限 ~50 μs |
| SSAVM | 93.8 s（625 μs） | 18.8 s（627 μs） | 6.30 s（630 μs） | 内埋 RL–C；≤300 μs 误差 <1%；单步 4.66–4.68× |
| DI-AVM | 45.3 s（302 μs） | 9.0 s（300 μs） | 3.0 s（300 μs） | 任意外电路；≤300 μs 误差 <1%；单步 2.22–2.25× |
| CP-DI-AVM | 20.1 s（134 μs） | 4.0 s（134 μs） | 1.35 s（135 μs） | 恒定导纳阵；≤~150–170 μs 误差 <~2%，超 ~180 μs 陡升 |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产定位 | 内容与回查指引 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I | OJPEL Vol. 5 版头、作者、DOI、引言；核对题录与日期 |
| [pdf:p2] | Sec. I–II、Eq. (1)–(4) | 四类 AVM 综述；Park 变换与 w_v；核对符号与 PWM 系数 |
| [pdf:p3] | Fig. 1–3、Sec. II-A | 19-VSC 单线图与变比框、IDI-AVM 图；必看：变比/60 Hz 仅在图内 |
| [pdf:p4] | Eq. (5)–(12)、Fig. 4 | IDI-AVM 延迟/阻尼式与 500 μs 波形；核验延迟与 Δt |
| [pdf:p5] | Fig. 5–6、Eq. (13)–(21) | SSAVM 内埋 RL–C、Norton 图与梯形离散式；核对系数 |
| [pdf:p6] | Fig. 7、Eq. (22)–(29) | DI-AVM Thévenin/Norton 耦合电路；核对拓扑与圆圈独立源 |
| [pdf:p7] | Eq. (27),(30)–(37) | 通栏 R_VSC(t) 分块阵与 CP-DI-AVM 外推式；必看：复现核对 |
| [pdf:p8] | Fig. 8–9、Sec. II-D–III | CP-DI-AVM 接口与 PSCAD 封装（R=0、并 R_x）；必看：查 Fig. 9 |
| [pdf:p9] | Sec. III-A、Fig. 10–11 | VSC5 10/150 μs 波形（Fig. 11 图注误印 DI-AVM-Snub，以图例为准） |
| [pdf:p10] | Fig. 12–13、Sec. III-B–C | 5–400 μs 2-范数误差图与 9 s 变频波形；必看：拐点 ~170–180 μs |
| [pdf:p11] | Fig. 14–15、Table 1 | 不平衡/故障波形与嵌入图 Table 1；必看：文本缺失须看图核数 |
| [pdf:p12] | Sec. IV、Appendix、Refs | 结论、19-VSC 完整 RLC/PI/PLL 参数与 Refs [1]–[23]；核对单位 |
| [pdf:p13] | Refs [24]–[30]、作者简介 | DI-AVM 前作 [25]–[28]、外推参考 [30] 与履历；追溯来源 |
