# High-Order Generalized Averaging Method for Power Electronics Modeling From DC to Above Half the Switching Frequency

**作者**：Hongchang Li, Kangping Wang, Jingyang Fang, Wenjie Chen, and Xu Yang
**出处**：IEEE Transactions on Power Electronics, vol. 40, no. 1, pp. 176–194, Jan. 2025
**年份**：2025
**DOI**：10.1109/TPEL.2024.3450712
**Zotero key**：QK8IUSV2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
开关时变与不连续性使变换器在接近或高于半开关频率（`f_s/2`）频段难以解析建模 [pdf:p1 Abstract]。状态空间平均与仅含直流、基波的 EDF 或低阶广义平均法限于低于 `f_s/2`；离散、采样数据及描述函数法依赖繁琐时域波形分段近似；多频与谐波状态空间（HSS）模型需将闭环耦合进状态矩阵，已报道应用限于 CCM PWM 变换器 [pdf:p1–p2 Sec. I] [pdf:p3 Table I]。论文旨在无需时域分段分析，构建适用多种拓扑与调制、覆盖直流至高于 `f_s/2` 的高阶广义平均（HOGA）框架 [pdf:p2 Sec. I]。

### 方法机制
1. **滑动傅里叶系数与边带映射**：在窗口 `[τ-T/2, τ+T/2]` 定义第 `n` 阶滑动傅里叶系数 `⟨x⟩_n(τ)`，以向量与 Toeplitz 矩阵 `⟦·⟧` 给出线性、卷积、偏导、时间导数与拉普拉斯变换性质 [pdf:p3–p5 Sec. II]。拉普拉斯变换将信号及边带 `s+jnω` 的跨频耦合映射为同频 `s` 下滑动系数的 LTI 传递函数矩阵 `H(s)`，单频输入下基带传递函数为 `H_00(s)` [pdf:p4–p5 Eqs. (19)–(23)]。
2. **电路解耦建模**：从理想分段线性状态方程 `E x'=f(x,u,s)`、`y=g(x,u,s)` 出发，经 Kronecker 积 `⊗` 与索引对角阵 `N` 导出电路大信号 HOGA 模型 [pdf:p5–p6 Eqs. (24)–(32)]；令导数为零得稳态线性平衡方程（含状态相关开关时迭代求解 `⟨s⟩`） [pdf:p6 Eq. (33)]；稳态局部线性化得 Toeplitz 雅可比构成的小信号 LTI 模型，将 `⟨s⟩` 独立为输入 [pdf:p6 Eqs. (34)–(35)]。
3. **通用开关信号建模**：用窗口内唯一上升沿 `t_r`、下降沿 `t_f` 参数化布尔开关并求 `∂⟨s⟩_n/∂t_r`、`∂⟨s⟩_n/∂t_f` [pdf:p6–p7 Eqs. (36)–(41)]；再由信号及非线性函数过零全微分得 `∂t_0/∂⟨x⟩_m`（含非光滑导数左右极限） [pdf:p7–p8 Eqs. (42)–(52)]。由此统一建模：三角、锯齿、反锯齿载波 PWM [pdf:p7 Eq. (48)] [pdf:p8 Table II]；与载波无关的相移调制（PSM）及通过 `1/s` 转换的脉冲频率调制（PFM） [pdf:p8 Eqs. (53)–(55)]；以及状态相关开关（DCM 二极管关断、V2 恒定导通时间纹波触发与延时 `T_d`、LLC 副边换流） [pdf:p7 Sec. IV-B] [pdf:p9–p10 Sec. V–VI] [pdf:p15–p17 Sec. VII]。最后按七步流程将电路与开关小信号模型线性联立求传递函数矩阵 [pdf:p18 Sec. VIII]。

### 精确边界条件
- **已验证范围**：① PWM Boost 在 CCM（`R=25 Ω`、`v_o≈48 V`）与 DCM（`R=100 Ω`、`v_o≈60 V`）下的稳态波形与 `1–180 kHz` 频响实测（`f_s=100 kHz`） [pdf:p9–p11 Sec. V-D, Fig. 5]；② V2 恒定导通时间（COT）Buck 在 CCM（`R=10 Ω`、`f_s=813 kHz`）下的稳态与 `100 kHz–1.4 MHz` 实测，及 DCM（`R=100 Ω`、`f_s=371 kHz`）仿真对比 [pdf:p12–p14 Sec. VI-D, Fig. 8]；③ PFM 半桥 LLC 在 `f_s=80 kHz`（`<f_r=101 kHz`）与 `120 kHz`（`>f_r`）下的稳态与 `1–190 kHz` 频响实测 [pdf:p16–p17 Sec. VII-D, Fig. 11]。
- **显式前置条件**：文末声明三项假设：① 信号有界变差；② 理想器件分段线性状态空间描述；③ 存在周期稳态解 [pdf:p18 Sec. VIII]。实际计算须有限截断（三例稳态均取 `-49` 至 `+49` 阶） [pdf:p10 Sec. V-D] [pdf:p12 Sec. VI-D] [pdf:p17–p18 Sec. VII-D, Sec. VIII]。
- **未涵盖或未报告**：截断阶数与误差的定量关系未推导（列为未来工作） [pdf:p18 Sec. VIII]；计算耗时、内存与实现平台未报告；Buck DCM 实测因寄生谐振导致触发前振荡周期不固定（图 8(b) 标 `4`、`7`、`5`、`5` 周期）无法进入周期稳态，仅用仿真验证 [pdf:p13 Fig. 8] [pdf:p14 Sec. VI-D]；损耗未纳入模型（Buck CCM 手动将 `v_i` 从 `12 V` 调至 `11.2 V` 补偿，Boost 陶瓷电容按纹波反推偏置容值） [pdf:p9 Sec. V-D] [pdf:p12 Sec. VI-D]；开关电容、WPT、DAB 与并网变流器仅结论提及未建模验证 [pdf:p18 Sec. VIII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **滑动傅里叶与拉普拉斯边带** [pdf:p3–p5 Eqs. (1), (8), (19), (21), (23)]：`⟨x⟩_n(τ)=(1/T)∫_{τ-T/2}^{τ+T/2} x(t)e^{-jnωt}dt`；`⟨xy⟩=⟦x⟧⟨y⟩`；`L{⟨x⟩_n}(s)=sinc(s/(jω))L{x}(s+jnω)`；单频激励下 `L{y}(s)/L{x}(s)=H_00(s)`。
- **电路 HOGA 方程** [pdf:p6 Eqs. (32)–(35)]：大信号 `(E⊗I)d⟨x⟩/dτ = ⟨f⟩-(E⊗jNω)⟨x⟩`；稳态 `⟨f⟩-(E⊗jNω)⟨x⟩=0`；小信号 `(E⊗I)d⟨x⟩~/dτ = (∂⟨f⟩/∂⟨x⟩-E⊗jNω)⟨x⟩~ + [∂⟨f⟩/∂⟨u⟩, ∂⟨f⟩/∂⟨s⟩][⟨u⟩~; ⟨s⟩~]`，其中 `∂⟨f_i⟩/∂⟨x_k⟩=⟦∂f_i/∂x_k⟧`。
- **开关边沿与调制敏感度** [pdf:p6–p8 Eqs. (38), (44), (48), (53), (55), Table II]：`∂⟨s⟩_n/∂t_r=-(1/T)e^{-jnωt_r}`、`∂⟨s⟩_n/∂t_f=(1/T)e^{-jnωt_f}`；过零 `∂t_0/∂⟨x⟩_m = -e^{jmωt_0}/Σ_n jnω⟨x⟩_n e^{jnωt_0}`；三角载波 PWM 为 `(e^{-j(n-m)ωt_r1}+e^{-j(n-m)ωt_f1})/2`（锯齿波取 `t_f1` 项，反锯齿波取 `t_r1` 项）；PSM `∂t_0/∂⟨α⟩_m=-e^{jmωt_0}/ω`，PFM `L{y}/L{ω_s}=(1/s)(L{y}/L{α})`。

### 实验配置与核心参数汇总
三平台均由信号发生器注入正弦小信号调制，频谱分析提取传递函数；稳态计算均取 `-49` 至 `+49` 阶系数 [pdf:p9–p10 Sec. V-D] [pdf:p12–p14 Sec. VI-D] [pdf:p17 Sec. VII-D]。

| 算例 | 硬件平台 | 核心参数 | 调制扫频与工况 | 对比基线与结论 |
|---|---|---|---|---|
| PWM Boost [pdf:p9–p11 Table III, Fig. 4, Fig. 5] | EPC9006C（DCM 禁上管）、SER2918H-333、PMEG10020ELRX | `L=33 μH`、`v_i=24 V`、`f_s=100 kHz`、`d=50%`；CCM：`C=0.9 μF`、`R=25 Ω`、`v_o≈48 V`；DCM：`C=0.7 μF`、`R=100 Ω`、`v_o≈60 V` | 占空比调制 `1%`，`1–180 kHz`；典型波形 CCM `10 kHz`、DCM `150 kHz` | 对比平均模型 [1]、[27]；近 `f_s/2` 及以上频段 HOGA 幅相更贴合实测（误差值未单列） |
| V2 COT Buck [pdf:p12–p14 Table IV, Fig. 7, Fig. 8] | TI LM34919EVAL（LM34919TL、ZLLS2000） | `L=15 μH`、`C=20 μF`、`r=0.39 Ω`、`v_i=12 V`（CCM 建模 `11.2 V`）、`v_c=2.5 V`、`T_on=554 ns`、`T_d=170 ns`；CCM `R=10 Ω`、`f_s=813 kHz`、`d=45%`；DCM `R=100 Ω`、`f_s=371 kHz`（仿真）；`k_v` 未报告 | CCM 实测 `v_c` 调制 `10 mV`、`100 kHz–1.4 MHz`（典型 `800 kHz`）；DCM 仿真 `0.5 mV`（典型 `200 kHz`） | CCM 对比描述函数 [11]：`f_s` 处 HOGA 预测峰而 [11] 预测谷，实测支持 HOGA，含 `T_d` 相位更准；DCM 首次建模与仿真吻合 |
| PFM LLC [pdf:p14 Fig. 10] [pdf:p16–p17 Table V, Fig. 11] | EPC9006C、SER2918H-473、FSV1045V | `L_r=4.7 μH`、`C_r=530 nF`、`f_r=101 kHz`、`L_m=25 μH`、`r=2`、`C_f=8 μF`、`R_L=2 Ω`、`v_i=48 V`；`f_s=80 kHz` 与 `120 kHz` | 频率调制 `5 kHz`，`1–190 kHz`；典型波形 `80 kHz` 下 `10 kHz`、`120 kHz` 下 `150 kHz` | 对比基波模型 [24]；两工况在 `f_s/2` 以上频段 HOGA 较基波模型更吻合实测（误差值未单列） |

> **原稿排版微差注记**：① Sec. V-A 正文误将 Boost 大信号式 Eq. (57) 写作 `(88)` [pdf:p8]；② Sec. VII 符号说明与 Table V 写 `R_L`，而 Eqs. (86)、(88)、(89)、(102) 与 Fig. 9 写 `R` [pdf:p14–p15] [pdf:p17]；③ LLC 稳态式 Eq. (102) 印刷漏印各行 `-jNω` 项，须对照 Eq. (33) 与 Eq. (88) [pdf:p6] [pdf:p15] [pdf:p17]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. I | 题名、作者单位、TPEL 2025 刊期 DOI、状态空间平均与采样数据综述 | 核题录、署名与背景 |
| [pdf:p2] | Sec. I（续） | 描述函数、EDF、多频与 HSS 评述及本文四项贡献 | 核既有局限与贡献 |
| [pdf:p3] | Table I、Fig. 1、Sec. II-A–B、Eqs. (1)–(5) | 6 类方法对比表（嵌入式图）；不连续信号与滑动系数图；定义与线性性 | 必看 Table I 与 Fig. 1 |
| [pdf:p4] | Sec. II-C–F、Eqs. (6)–(19) | Toeplitz 阵 `⟦x⟧`、偏导雅可比、时间导数与对角阵 `N`、拉普拉斯 `sinc` | 核卷积与拉普拉斯推导 |
| [pdf:p5] | Sec. II-F、Sec. III-A–B、Eqs. (20)–(30) | 边带矩阵 `H_{mn}` 与 `H_00`；分段线性状态方程与 Kronecker 积推导 | 核边带转 LTI 条件 |
| [pdf:p6] | Sec. III-B–D、Sec. IV-A、Fig. 2、Eqs. (31)–(38) | 电路大信号、稳态、小信号式；开关 `t_r`、`t_f` 示意及偏导 | 核小信号波浪号与双括号 |
| [pdf:p7] | Sec. IV-A–C、Eqs. (39)–(48) | `t_r`、`t_f` 反解式；过零敏感度 Eq. (44)、非光滑 Eq. (46)、PWM Eq. (48) | 核状态开关与过零推导 |
| [pdf:p8] | Table II、Sec. IV-C、Sec. V-A、Fig. 3、Eqs. (49)–(57) | PWM 载波表（嵌入式图）；PSM、PFM `1/s` 式；Boost 拓扑与大信号式 | 必看 Table II、Fig. 3 与 `(88)` 笔误 |
| [pdf:p9] | Sec. V-B–D、Fig. 4、Table III、Eqs. (58)–(70) | Boost 小信号与 CCM、DCM 开关式；EPC9006C 照与参数表（嵌入式图） | 必看 Table III、Fig. 4 器件 |
| [pdf:p10] | Sec. V-D、Sec. VI-A–B、Eqs. (71)–(76) | Boost 扫频；V2 COT Buck 电路式及含 `T_on`、`T_d` 延时开关式 Eq. (75) | 核 V2 COT 延时矩阵形式 |
| [pdf:p11] | Fig. 5(a)–(h) | Boost CCM、DCM 实测与重构波形、调制响应及 `1–180 kHz` 波特图 | 核 `f_s/2` 以上幅相精度 |
| [pdf:p12] | Sec. VI-B–D、Fig. 6–7、Table IV、Eqs. (77)–(85) | Buck 拓扑、LM34919EVAL 照与参数表（嵌入式图）；DCM 迭代与损耗补偿 | 必看 Table IV 与 `11.2 V` 补偿 |
| [pdf:p13] | Fig. 8(a)–(h) | Buck CCM、DCM 波形（图 8(b) 标振荡周期与 `170 ns` 延迟）与波特图 | 核 `f_s` 峰谷对比及 DCM 振荡 |
| [pdf:p14] | Sec. VI-D、Sec. VII-A、Fig. 9–10、Eqs. (86)–(87) | Buck 峰谷与振荡讨论；LLC 拓扑（`r:1:1`）、EPC9006C 照与状态方程 | 核 LLC 拓扑、器件与 `k^2` |
| [pdf:p15] | Sec. VII-A–B、Eqs. (88)–(97) | LLC 全宽大信号 Eq. (88)、小信号 Eq. (89)；PFM 与副边二极管开关式 | 必看底部全宽矩阵 Eqs. (88)–(89) |
| [pdf:p16] | Fig. 11(a)–(h) | LLC `80 kHz`、`120 kHz` 实测与重构波形、调制响应及 `1–190 kHz` 波特图 | 核低于、高于 `f_r` 高频拟合 |
| [pdf:p17] | Sec. VII-B–D、Sec. VIII、Table V、Eqs. (98)–(102) | LLC 副边偏导、稳态式 Eq. (102) 与参数表（嵌入式图）；扫频与结论开头 | 必看 Table V 与 Eq. (102) 漏项 |
| [pdf:p18] | Sec. VIII（续）、References [1]–[22] | 三项假设、七步流程、有限截断局限与可扩展拓扑及前 22 条文献 | 核假设边界与截断误差声明 |
| [pdf:p19] | References [23]–[30]、作者简介 | 剩余 8 条文献（含 [24]、[27] 对比基线）及五位作者简历 | 查对比基线文献与作者背景 |
