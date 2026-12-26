# An Optimization-Enabled Electromagnetic Transient Simulation-Based Methodology for HVDC Controller Design

**作者**：Shaahin Filizadeh, Aniruddha M. Gole, Dennis A. Woodford, and Garth D. Irwin
**出处**：IEEE Transactions on Power Delivery, Vol. 22, No. 4, pp. 2559–2566, Oct. 2007
**年份**：2007
**DOI**：10.1109/tpwrd.2007.905856
**Zotero key**：I4ZM9CCW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：HVDC 电流、电压、熄弧角与低压限流（VDCL）等最内层控制环须用详细电磁暂态仿真（EMTS）设计，平均/线性化模型仅适于慢动态分析 [pdf:p1 Sec. I]。传统多工况人工试凑耗时，且难在弱网下兼顾动态跟踪与抗换相失败 [pdf:p1 Sec. I] [pdf:p2 Sec. III-A]。本文建立优化驱动电磁暂态仿真（OE–EMTS）控制器设计流程，展示目标函数（OF）随仿真反馈演化的闭环路径 [pdf:p1 Abstract]。

**方法机制**：① **鲁棒 OE–EMTS**：Nelder–Mead 单纯形法提出参数 x，驱动 PSCAD/EMTDC 依次仿真 N 种工况得各分目标 of_j(x)，加权求和为 OF(x) 反馈迭代 [pdf:p2 Sec. II & Fig. 1–2]。② **两阶段解耦**：先在双短路比下优化整流/逆变主环 4 个 PI 参数 [pdf:p3–p5 Sec. IV]；再固定 PI 并追加逆变端三相接地故障，联合优化两侧 VDCL 共 6 参数（故障恢复期逆变器暂态接管电流控制，故须含逆变侧 VDCL）[pdf:p5 Sec. V]。③ **OF 演化**：PI 阶段由无权 Eq. (1) 改为电压跌落段 4 倍加权 Eq. (2) 消除振荡 [pdf:p4–p5 Sec. IV-B–C]；VDCL 阶段先用分段加权 Eq. (3) 消 4.9 s 故障振荡，但 2.9 s 功率恢复仍换相失败且加权无效，遂在 Eq. (4) 引入显式换相失败惩罚 F(t) 并下调电流权重，消除全部换相失败 [pdf:p6–p7 Sec. V-B–C]。

**精确边界条件**：
- **已验证范围**：200 MW 背靠背 HVDC 的 PSCAD/EMTDC 离线仿真；整流侧固定 ESCR=4.62，逆变侧同步验证 ESCR=1.9（弱网）与 3.0（中强网），覆盖相角/电压扰动、功率阶跃与逆变端三相接地故障 [pdf:p2–p5 Sec. III–V]。
- **显式前置条件**：Nelder–Mead 适于约 10 变量以内，单工况解至少属局部最优 [pdf:p2 Sec. II]；须人工给稳定启动初值 [pdf:p4 Sec. IV-B2]；OF 构造依赖专家经验，方法用于辅助而非替代工程专家 [pdf:p1 Sec. I] [pdf:p8 Sec. VI]。
- **本文未涵盖或未报告**：未报告仿真步长、工频（50/60 Hz）、变压器漏抗、阀/滤波器详细参数及平滑限幅/误差标定环节参数 [pdf:p3 Fig. 3–5]；未报告换相失败差动阈值与 F(t) 积分宽度 [pdf:p7 Sec. V-C2]；Table I–IV 未注参数单位且 Table I–III 未报告评估次数与耗时 [pdf:p4–p7]；未验证中间 ESCR、不对称故障、整流侧扰动及硬件/HIL 平台 [pdf:p3–p7]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：鲁棒总目标 OF(x) = Σ_{j=1}^N w_j·of_j(x)，本文取 N=2、w_1=w_2=1，即 OF = of_1 + of_2 [pdf:p2 Fig. 2] [pdf:p4 Eq. (1)]。
- PI 阶段（T_F=4 s）：Eq. (1) of_j = ∫_0^{T_F} (I_d - I_ref)^2 dt；Eq. (2) of_j = ∫_0^{T_F} K(t)(I_d - I_ref)^2 dt，1.1<t<1.6 s 时 K=4，余为 1 [pdf:p4–p5 Eq. (1)–(2)]。
- VDCL 阶段（T_F=6 s）：Eq. (3) 同 Eq. (2) 形式，K(t) 在 [0,2.8]、[2.8,4.0]、[4.0,4.5]、>4.5 s 取 1.0、3.0、0.2、5.0 [pdf:p6 Eq. (3) & Fig. 11]；Eq. (4) of_j = ∫_0^{T_F} [K(t)(I_d - I_ref)^2 + F(t)] dt，四段 K(t) 改为 1.0、2.0、0.2、2.0，F(t) 在 [2.8,4.0] s 换相失败取 20、[4.5,∞) s 取 1、余为 0 [pdf:p7 Eq. (4) & Fig. 14]。

**实验配置**：200 MW 背靠背（83.3 kV / 2.4 kA），两侧各含双 6 脉动桥、240 MVA 换流变（整流 Y/Y、Δ/Y；逆变 Y/Y、Y/Δ）及 105 MVAR 滤波（11/13 次、高通）与电容；整流接 200 km/345 kV 线与 3400 MVA 网（ESCR=4.62），逆变接 160 km/230 kV 线与远端网（ESCR=1.9 或 3.0）[pdf:p2–p3 Fig. 3]。主控 P/V 平滑限幅出电流指令；阀组电压/电流/熄弧角最小选择后接 PI K_p+1/(T_i s)（正常时整流控电流、逆变控熄弧角）；VDCL 折线拐点 (0.4, 0.35) 至 (V_h, 1.1)，最小选择后经速率限幅 (IR, DR) [pdf:p2–p3 Fig. 4–5]。逆变侧测试：0.1/0.6 s 相角 -15°/恢复，1.1/1.6 s 电压 -7%/恢复，2.1/2.6 s 功率 -50%/恢复 [pdf:p3–p4 Sec. IV-A]；VDCL 阶段追加 4.0 s 逆变端 3 周波三相接地故障（1 周波检测、功率置 0 维持 3 周波、200 ms 斜坡回 1.0 pu）[pdf:p5 Fig. 10]。平台：3.2-GHz P4、WinXP、PSCAD/EMTDC [pdf:p2 Sec. II] [pdf:p7 Sec. V-D]。

**核心量化表（Table I–IV，原表未注单位）**：

| 轮次 | 参数（初值 → 优化） | OF（初值 → 优化） | 关键暂态表现 |
|---|---|---|---|
| PI Eq.(1) [pdf:p4 Table I] | KpR: 1.0→1.55, TiR: 0.029→0.0271, KpI: 1.44→0.352, TiI: 0.00826→0.0077 | 强 8.2→3.05; 弱 11.87→5.23; 总 20.07→8.28 | 弱网 [1.1,1.6] s 仍振荡 [pdf:p4 Fig. 6–7] |
| PI Eq.(2) [pdf:p5 Table II] | 初值同上 → KpR=1.32, TiR=0.0366, KpI=0.443, TiI=0.0121 | 强 19.3→3.11; 弱 34.8→3.37; 总 54.1→6.48 | 振荡消除；弱网故障恢复差 [pdf:p5 Fig. 8–9] |
| VDCL Eq.(3) [pdf:p6 Table III] | VhR: 0.94→0.849, IRR: 3.0→9.286, DRR: 100.0→140.382; VhI: 0.94→0.929, IRI: 3.0→7.477, DRI: 100.0→112.363 | 强 5.49→1.39; 弱 43.23→28.1; 总 48.72→29.49 | 消 4.9 s 故障振荡，2.9 s 仍换相失败 [pdf:p6 Fig. 12–13] |
| VDCL Eq.(4) [pdf:p7 Table IV] | 初值同上 → VhR=0.89, IRR=3.355, DRR=169.626; VhI=0.8656, IRI=3.464, DRI=56.00 | 强 5.13→4.22; 弱 22.6→4.6; 总 27.73*→8.82 | 无换相失败；90% 恢复：弱 350 / 强 310 ms [pdf:p7 Fig. 15–16] |

- **计算开销（Eq. (4) 6 变量）**：退出判据 <0.01 需 190 组鲁棒仿真集（10.5 h），70 次达最优 OF 的 5% 内且无需预设变量界；对比 6 变量各 10 步顺序/蒙特卡洛搜索需 10^6 组（6.3 年 / 55,200 h）[pdf:p7 Sec. V-D & Fig. 17]。
- **原稿口径微差**：① p4 左栏称 j=1,2 对应弱/强网，但右栏 of_1（8.2→3.05）与 of_2（11.87→5.23）对照 Table I 实为强/弱网 [pdf:p4 Sec. IV-B & Table I]；② `*`Table IV 初值总 OF 为 27.73（5.13+22.6），同页 Sec. V-C3 正文误印为 27.23 [pdf:p7 Table IV & Sec. V-C3]；③ Fig. 2 判别框拼作 `Convergerd?` [pdf:p2 Fig. 2]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与章节 | 展示内容与建议直看场景 |
|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. I–II | 元数据（TPWRD 2007, pp. 2559–2566）、EMTS 必要性；直看核对题录与“辅助而非替代经验”原话 |
| [pdf:p2] | Sec. II、Fig. 1–2、Sec. III-A–B | 单工况/鲁棒 OE–EMTS 框图、Nelder–Mead 条件与 ESCR；直看复核加权外环与局部最优边界 |
| [pdf:p3] | Fig. 3–5、Sec. IV–IV-A | 200 MW 拓扑、主控/阀组 PI 框图、VDCL 拐点、事件 1–2；直看核查一次接线与控制环 |
| [pdf:p4] | Table I、Eq. (1)–(2)、Fig. 6–7 | 事件 3–6、Eq. (1)–(2)、Table I、0–4 s 波形；直看核验 of_1/of_2 微差与电压跌落振荡 |
| [pdf:p5] | Table II、K(t)、Fig. 8–10、Sec. V | Eq. (2) 权重、Table II、振荡消除波形、解耦依据、Fig. 10 故障时序；直看锁定 PI 与恢复曲线 |
| [pdf:p6] | Fig. 11、Table III、Eq. (3)、Fig. 12–13 | 初始 VDCL 权重、Table III、0–6 s 含故障波形；直看复核纯权重法残留 2.9 s 换相失败证据 |
| [pdf:p7] | Fig. 14、Table IV、Eq. (4)、Fig. 15–17 | 修正权重与 F(t)、Table IV（27.73/27.23）、最终波形与收敛曲线；直看最终参数与 10.5 h 算力账 |
| [pdf:p8] | Sec. VI、Refs [1]–[8]、作者简介 | 两阶段/双 ESCR 总结、前作 [5][6] 与 [7]、PSCAD 开发背景；直看追溯前作与结论口径 |
