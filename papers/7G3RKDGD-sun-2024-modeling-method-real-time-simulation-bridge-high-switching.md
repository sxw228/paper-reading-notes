# Modeling Method for the Real-Time Simulation of Bridge-Based High-Switching-Frequency Power Electronic Converters

**作者**：Zonghui Sun, Xizheng Guo, Shinan Wang, Yule Wang, Yongjie Yin, Xiaojie You
**出处**：IEEE Transactions on Power Electronics, Vol. 39, No. 9, pp. 11723–11731
**年份**：2024
**DOI**：10.1109/tpel.2024.3402428
**Zotero key**：7G3RKDGD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高频开关变换器（HSFPEC）实时仿真需极小步长满足过采样；ADC 模型高频下虚拟损耗与振荡严重，Ron/Roff 模型精度高但判别二极管及反并联二极管需串行迭代，推高步长与开销 [pdf:p1 Sec. I]。既有非迭代法：电流方向法难精准过零且不识阻断模式（[12]–[13]）；MMC 边界法欠通用（[14]）；DMM 多桥臂受限（[15]），其 BE 通用版桥臂耦合且 50% 占空比忽略死区（[16]）；FE 法稳定步长受限，高频 LLC 阻断易振荡（[17]）[pdf:p1–p2 Sec. I]。

**方法机制**：以半桥臂为通用单元，提出 BE 离散化 Ron/Roff 模型的无迭代“预测—校正”判态与并行求解方法 [pdf:p2–p4 Sec. II–III]：
1. **分区与切换律**：半桥四态 σh0–σh3 对应电阻组合；受控由门极 ga,gb 定态（单管通时默认另管断），自然换流/死区（ga=gb=0）按输入 ih,vh 不等式唯一分 4 区；vh≥0 时 σh1/σh2 变态入 σh0、σh0 按历史 ih 符号入 σh1/σh2，vh<0 经 σh3 切换 [pdf:p2–p3 Sec. II]。
2. **BE 预测校正与并行**：沿用当前 BE 矩阵预测 xp(k+1) 得 σhd^p(k+1)，与 σhd(k) 不等时校正为 σhd(k+1)，结合 g(k+1) 合成 σh(k+1) 与 σ(k+1)，解耦各半桥臂；将更新式代入预测式，把串行两次矩阵—向量乘（MVO）化为单拍并行双 MVO [pdf:p3–p4 Sec. III]。
3. **非流水 FPGA 实现**：XC7K325T 定点 Verilog 构建两阶段单周期无流水求解器——Stage 1 时钟上升沿并行双 MVO（用 DSP48），Stage 2 组合逻辑并行判态（Ron/Roff 乘改移位加），矩阵存于 LUT 而不占 BRAM [pdf:p4–p6 Sec. IV-A–B]。

**精确边界条件**：
- **已验证范围**：① 4 状态 5 半桥 100 kHz SPWM AC–DC–AC（25 ns），离线对 Simulink 及 FPGA 实时输出 [pdf:p5–p6 Sec. IV-B]；② 4 状态 4 半桥开环 LLC（25 ns），200 kHz 离线验证及 200/250 kHz FPGA 对实物 iLr 对比 [pdf:p6–p7 Sec. IV-C]。
- **显式前置条件**：① ih,vh 对应 Cσ,Dσ 为常值保连续 [pdf:p2 Sec. II]；② 步长须足够小（引 [18] ≤ 开关周期 1/100）保单步至多一次换流，否则失跟 [pdf:p3–p4 Sec. II–III]；③ 采样 u(k+1) 后更新 x(k) 引入 1 步延时 [pdf:p4 Sec. III]；④ Ron/Roff 忽略寄生与结电容，不模拟开关振铃 [pdf:p7 Sec. IV-C-2]。
- **未涵盖/未报告**：Case I 无实物对比；Case II 未报闭环、阶跃/故障、250 kHz 离线误差及实验定量误差 [pdf:p5–p7 Sec. IV]；未报 fmax、时序裕量、功耗、LUT 矩阵占比及多桥臂扩展上限 [pdf:p4–p7 Sec. IV–V]；Table VII 未单列 LLC 的 BRAM；Eq. (10) 未列退出 σh0/σh3 时 ih(k)=0 分支 [pdf:p3 Eq. (10)] [pdf:p7 Table VII]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 状态空间与 BE：$\dot{x}=A^\sigma x+B^\sigma u$，$y=C^\sigma x+D^\sigma u$；$x(k)=F^\sigma x(k-1)+H^\sigma u(k)$，$F^\sigma=(I-\Delta t A^\sigma)^{-1}$，$H^\sigma=\Delta t F^\sigma B^\sigma$（取 σ(k)）[pdf:p2 Eq. (1)–(2)] [pdf:p3 Eq. (6)–(7)]。
- 并行预测：$x^p(k+1)=(F^\sigma)^2 x(k-1)+H^\sigma u(k+1)+F^\sigma H^\sigma u(k)$ [pdf:p3 Eq. (11)]。
- 判态与误差：Eq. (3)–(4) 定 σh0–σh3 与 σhd；Eq. (5) 以 vh 与 ±ih·Roff、±ih·Ron 分 4 区（原稿口径：Eq. (5) 末行印作 $v_h<|i_h R_{on}|$，而 Fig. 2 中 3 区在 $v_h<0$ 且上界为 $\pm i_h R_{on}$）；Eq. (10) 在 σhd^p(k+1)≠σhd(k) 时校正；精度指标 $e=\|\xi_s-\xi_r\|_2/\|\xi_r\|_2$ [pdf:p2–p3 Eq. (3)–(5)] [pdf:p3 Eq. (10)] [pdf:p5 Eq. (12)]。

**实验配置**（Tables I–VIII 在源 PDF 为非文本图形表，数值直读自页图）：
- **平台与定点**：Vivado/Verilog，AX7325B（XC7K325T：203,800 LUTs / 407,600 FFs / 840 DSP48s）+ 14-bit AD9767 DAC + 示波器，MMCM 供时钟，`use_dsp48="yes"`；Table I：状态/输入 40 bit（1+9+30，<1e-9），矩阵 28 bit（1+2+25，3e-8）[pdf:p4 Table I] [pdf:p4–p6 Sec. IV-A–B]。
- **Case I（Table II）**：$x=[i_{in},i_a,i_b,v_{cd}]^T$，$u=v_{in}$；vinmax=380 V/50 Hz，Lin=5 mH，Cd=8 mF（初值 350 V），La,b,c=2 mH，Ra,b,c=2 Ω，Ron=1 mΩ，Roff=100 kΩ；SPWM 50 Hz，离线 0.1 s [pdf:p5 Table II]。
- **Case II（Table V）**：原边 `G3R30MT12J`（30 mΩ）+ 副边二极管 `IPB060N15N5`（Table V 原标，4.8 mΩ），Roff=100 kΩ；vin=400 V，Lr=14 μH，Lm=75 μH，Cr=29 nF，Co=330 μF，Ro=5 Ω，n=17/3，iT2=n(iLr-iLm)；开环，离线 0.05 s [pdf:p6–p7 Sec. IV-C] [pdf:p7 Table V]。

**核心量化表（Δt=25 ns，XC7K325T）**：

| 算例 / 方法 | 频率 / 死区 | 离线二范数相对误差（vs. Simulink） | LUTs | DSP48s | FFs | BRAM | 证据页 |
|---|---|---|---|---|---|---|---|
| Case I AC–DC–AC | 100 kHz/200 ns | iin 0.0019%；vcd 0.0002%；ia 0.0012%；ib 0.0013%；ic 0.0012% | 6,822 (3.35%) | 125 (14.88%) | 509 (0.12%) | 0（正文） | [pdf:p5–p6 Table III–IV] |
| Case II LLC（本文） | 200 kHz/250 ns；250 kHz/300 ns | 200 kHz：iLr 0.42%；iLm 0.47%；vCr 0.45%；vo 0.18%（250 kHz 未报） | 3,791 (1.86%) | 116 (13.81%) | 329 (0.08%) | 未单列 | [pdf:p7 Table VI–VII] |
| Case II LLC（[15]） | 25 ns（无死区） | 未单列 | 1,095 (0.54%) | 88 (10.48%) | 1,697 (0.42%) | 未单列 | [pdf:p7 Table VII] |

*口径微差*：① Case I 最大误差 Table III 为 0.0019%，p.5 称 `<0.0019%`，p.8 称 `<0.002%` [pdf:p5 Table III] [pdf:p8 Sec. VI]。② 摘要与结论提 250 kHz LLC 与 `<0.48%` 误差，而 Table VI 仅测于 200 kHz 离线，250 kHz 仅于 Fig. 13(b) 叠图 [pdf:p1 Abstract] [pdf:p7 Fig. 13]。③ Table VIII 对 [13]、[15]–[17] 与本文作定性对照 [pdf:p8 Table VIII]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 资产编号与章节 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、发表信息、摘要与 [12]–[17] 综述 | 核对元数据与背景 |
| [pdf:p2] | Sec. I–II, Fig. 1, Eq. (1)–(5) | 半桥状态机；状态空间与 Eq. (5) | 核对前提与 Eq. (5) |
| [pdf:p3] | Sec. II–III, Fig. 2–3, Eq. (6)–(11) | 四区图；串/并行时序；Eq. (10)–(11) | 核对切换律与并行式 |
| [pdf:p4] | Sec. III–IV-A, Fig. 4, Table I | 两阶段流程图；延时/步长限制；定点表 | 核对位宽与延时边界 |
| [pdf:p5] | Sec. IV-A–B, Fig. 5–7, Eq. (12), Table II–III | FPGA 框图；Case I 拓扑、参数、波形与误差 | 核对架构与 Case I |
| [pdf:p6] | Sec. IV-B–C, Fig. 8–11, Table IV | 平台照；Case I 波形/资源；LLC 拓扑/样机 | 核对 DAC、资源与拓扑 |
| [pdf:p7] | Sec. IV-C, V, Fig. 12–13, Table V–VII | LLC 参数、200 kHz 离线、200/250 kHz 实验、对标 [15] | 核对器件、振铃与资源 |
| [pdf:p8] | Sec. V–VI, Table VIII, Refs [1]–[21] | 定性对比表；结论与 21 篇文献 | 核对定性对比与结论 |
| [pdf:p9] | Author Biographies | 六位作者履历、研究方向与照片 | 核对作者履历 |
