# Direct Interfacing of Parametric Average-Value Models of AC–DC Converters for Nodal Analysis-Based Solution

**作者**：Seyyedmilad Ebrahimi, Hamid Atighechi, Sina Chiniforoosh, and Juri Jatskevich
**出处**：IEEE Transactions on Energy Conversion, vol. 37, no. 4, pp. 2408–2418, Dec. 2022
**年份**：2022
**DOI**：10.1109/TEC.2022.3177131
**Zotero key**：3W3VNJJR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：节点分析 EMTP（PSCAD、EMTP-RV、RTDS）中，开关模型受限于事件插值，解析平均值模型（AAVM [18]）仅限 CCM-1 [pdf:p1–p2 Sec. I]。参数化平均值模型（PAVM）覆盖宽工况，但传统受控源间接接口（IDI-PAVM）在非迭代 EMTP 下须在交直流源间引入一步延迟，步长超 ~50–150 μs 即失准或失稳；MANA 消延迟需迭代，不适于实时 EMT [pdf:p1–p4 Sec. I–II]、[pdf:p8–p9 Sec. III–IV]。
- **方法机制（DI-PAVM）**：针对晶闸管/二极管电网换相整流器（LCR）的 PAVM，提出非迭代直接接口 [pdf:p2 Sec. I]、[pdf:p4–p6 Sec. II-B]：① 在同步电源系 qd^s 下借三角式将交直流电压写为纯电流非线性式 [pdf:p4 Eq. (25)–(26)]、[pdf:p10 Eq. (A3)]；② 以 (t-Δt) 步电流、查表函数 w_i, w_v, φ 与补偿源 i_comp 为展开点一阶线性化，得 qd-dc 阻抗阵与历史电压源 [pdf:p3–p5 Eq. (15), (27)–(31)]；③ 经 Park 矩阵映至 abc-dc 得 4×4 戴维南等值，求逆得诺顿等值（耦合阻性支路并历史电流源），每步更新并入系统电导阵同步求解 [pdf:p5–p6 Eq. (32)–(42), Fig. 4–6]。
- **已验证范围**：单机 6 脉冲 LCR 5 s 离线阶跃暂态（近 CCM-2 至 CCM-1），步长 1–2200 μs 无迭代 [pdf:p2 Fig. 1]、[pdf:p6–p9 Sec. III]。
- **显式前提**：① 交流源三相对称纯正弦 [pdf:p2 Eq. (1)]；② 仅表征直流快速平均（T=1/(6f_e)）与交流基波，忽略谐波纹波，w_i, w_v, φ 按 z_d 与 α 查表 [pdf:p2–p3 Eq. (2)–(13)]；③ 保留缓冲电阻 R_x 与补偿源 i_comp，查表与雅可比工作点取 (t-Δt) [pdf:p3–p5 Eq. (15)–(16), (29)–(31)]；④ 电源角 θ_s 由交流侧直供，含机电动态时需外推 [pdf:p6 Sec. II-B]。
- **未涵盖/未报告**：① 未在 RTDS/OPAL-RT 等实时硬件实测，全在 PC 离线完成 [pdf:p6 Sec. III]、[pdf:p9 Sec. III]；② 仅声称可推广至 VSI [30]，未对 VSI、多机、不平衡故障、换相失败或非阻性负载验证 [pdf:p9 Sec. III]；③ 未报告雅可比迭代结果 [pdf:p8 Sec. III]；④ 未报告 PSCAD/MATLAB 分工（Table I 所属软件未单列）、版本号、RLC 离散格式、查表网格/插值、零电流启动防除零及 v_a, i_a, v_dc 的 2-范数误差 [pdf:p5–p9 Sec. II–III]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 快速平均 x̄(t)=(1/T)∫_{t-T}^t x(t)dτ（T=1/(6f_e)）；幅度不变 2×3 Park 阵 v_qd^e=K(θ_e)v_abc（无零序）；δ=θ_s-θ_e=tan^-1(ī_d^s/ī_q^s)-φ；w_i=ī_dc/‖ī_qd^e‖，w_v=‖v̄_qd^e‖/v̄_dc，φ=tan^-1(ī_d^e/ī_q^e)，z_d=v̄_dc/‖ī_qd^e‖ [pdf:p2–p3 Eq. (4)–(18)]、[pdf:p10 Eq. (A1)–(A2)]。
- IDI-PAVM（[26] CVS）：i_comp(t)=v̄_dc(t-Δt)/R_x，v̄_dc=R_x(w_i‖ī_qd^s‖+i_comp-ī_dc)，再由 v̄_dc, δ 经 K(θ_s)^-1 输出 v_abc^1，源间存在一步延迟 [pdf:p3 Eq. (14)–(19)]、[pdf:p9 Sec. III]。
- DI-PAVM：线性化 Eq. (26) 得 qd-dc 阵（末行因 i_dc 流出取负 [-Z_dcq,-Z_dcd,-Z_dcdc]，Z_dcq=-G·ī_q^s(t-Δt)，Z_dcd=-G·ī_d^s(t-Δt)，Z_dcdc=R_x，e_h,dc=R_x·i_comp，系数 A–G 取上步） [pdf:p4–p5 Eq. (26)–(31)]。映至 abc-dc（V_LCR=[v_a^1,v_b^1,v_c^1,v̄_dc]^T，I_LCR=[i_a^1,i_b^1,i_c^1,ī_dc]^T）：V_LCR=Z_LCR·I_LCR+e_h,LCR，I_LCR=G_LCR·V_LCR+I_h,LCR（G_LCR=Z_LCR^-1，I_h,LCR=-G_LCR·e_h,LCR）；交流块 K(θ_s)^-1 Z_qd K(θ_s)，交直列 K(θ_s)^-1[Z_qdc,Z_ddc]^T，直交行 -(2/3)[Z_dcq cosθ_s+Z_dcd sinθ_s,…]，直流项 -R_x；全网以 LU 解 V=G^-1 I [pdf:p4–p6 Eq. (20)–(42)]。

**实验配置（Fig. 1 & Appendix C）**：
三相源 e_abc 经 r_th=0.1 Ω、L_th=1.2 mH 接 6 脉冲 LCR（E_rms=120 V, f_e=60 Hz），直流侧经串联 r_f=0.35 Ω、L_f=0.25 mH 与并联 C_f=600 μF 接负载 r_l，R_x=2 Ω [pdf:p2 Fig. 1]、[pdf:p10 Appendix C]。PSCAD/MATLAB 离线（i7-9750H @2.60 GHz）；零初值启至近 CCM-2（α=30°, r_l=0.5 Ω），t=2.5 s 阶跃至二极管 CCM-1（α=0°, r_l=4 Ω），总长 5 s；对照 Detailed Model（50 μs）、Reference PAVM（0.1 μs）、IDI-PAVM 与无迭代 DI-PAVM [pdf:p6–p9 Sec. III]。

**核心量化表（5 s 暂态性能，Table I）**：
| Method | Metric | Δt=50 μs | Δt=250 μs | Δt=550 μs | Δt=1100 μs |
| --- | --- | --- | --- | --- | --- |
| IDI-PAVM | CPU Time | 39 s | 7.8 s | Not Valid | Not Valid |
| IDI-PAVM | Time-per-Step | 390 μs | 390 μs | Not Valid | Not Valid |
| DI-PAVM | CPU Time | 46 s | 9.22 s | 4.18 s | 2.1 s |
| DI-PAVM | Time-per-Step | 460 μs | 461 μs | 460 μs | 462 μs |

数值核自 Table I [pdf:p9 Table I]。Fig. 14 绘 ‖e_idc‖_2(%) 曲线（无原表）；正文归纳 IDI-PAVM Δt>150 μs 失准（限 50–150 μs），DI-PAVM 在 1000–2000 μs 误差 1–2%，总耗时由 ~39 s 降至 2–4 s [pdf:p8–p9 Sec. III, Fig. 14]。

**原稿口径注记**：① 正文称 IDI-PAVM 单步 ~395 μs，Table I 两列均印 390 μs [pdf:p9 Sec. III, Table I]；② 正文宣称 1000–2000 μs（Fig. 13 含 1100/2200 μs 波形），但 Fig. 14 横轴截于 1000 μs，Table I 仅测至 1100 μs [pdf:p8–p9 Fig. 13–14, Table I]；③ Eq. (31) 系数 B 需 ī_dc(t-Δt)，Fig. 4–5 未画 ī_dc 输入，Fig. 4 阻抗标 [G_LCR]^-1，Fig. 5 列式略 Eq. (35)；Eq. (28)/(35) 末行与 Eq. (29) 中 Z_dcq, Z_dcd 双重带负号，复现须联合核对 [pdf:p4–p6 Eq. (28)–(35), Fig. 4–5]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图 |
| --- | --- | --- | --- |
| [pdf:p1] | Title, Sec. I | 标题、作者、卷期页码、DOI、综述 | 核对元数据与背景 |
| [pdf:p2] | Fig. 1, Eq. (1)–(7) | 6 脉冲 LCR 电路、谐波、平均与 Park 变换 | 核对拓扑与方向 |
| [pdf:p3] | Fig. 2–3, Eq. (8)–(19) | qd^e/qd^s 相量图、IDI-PAVM、参数函数 | 核角度与 R_x/i_comp |
| [pdf:p4] | Sec. II-B, Eq. (20)–(29) | 节点方程、纯电流式、线性化偏导阵 | 复现 Z_qq–Z_dcdc 符号 |
| [pdf:p5] | Sec. II-B, Eq. (30)–(39) | 历史源、系数 A–G、4×4 戴维南分块 | 核对 A–G 与 Z_LCR |
| [pdf:p6] | Fig. 4–6, Eq. (40)–(42) | 戴维南/诺顿耦合图、流程图、工况 | 核对连接与流程 |
| [pdf:p7] | Fig. 7–9, Sec. III | 50 μs（含详细模型）与 250 μs 波形 | 查 250 μs 偏移过冲 |
| [pdf:p8] | Fig. 10–12, Sec. III | 550 μs 与 1100 μs 波形及放大 | 核 550 μs 失真与贴合 |
| [pdf:p9] | Fig. 13–14, Table I, Sec. IV | 1100/2200 μs 放大、误差曲线、Table I | 查原表与 VSI 讨论 |
| [pdf:p10–p11] | Appendix A–C, Refs, Bios | Park 阵、三角式、参数、文献、作者简介 | 复现参数与追引 |
