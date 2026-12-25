# An Advanced HIL Simulation Battery Model for Battery Management System Testing

**作者**：Jorge Varela Barreras, Christian Fleischer, Andreas Elkjær Christensen, Maciej Swierczynski, Erik Schaltz, Søren Juhl Andreasen, and Dirk Uwe Sauer
**出处**：IEEE Transactions on Industry Applications, Vol. 52, No. 6, pp. 5086–5099
**年份**：2016
**DOI**：10.1109/TIA.2016.2585539
**Zotero key**：TX8IWQ2Z
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：真实锂电池（LIB）组测 BMS 软硬件成本高、复现难且故障测试风险大；现有电芯级虚拟 HIL 多缺多芯双向均衡接口、实测热模型及老化离散性建模，难覆盖完整 BMS 功能与容错验证 [pdf:p1–p3 Sec. I–II]。
- **方法机制**：① **系统框架**：Simulink 集成测试/故障控制器、BEV 与 CCCV 工况、直流母线与开关盒、电热-老化多芯及热管理模型，经 dSPACE RTI 生成 C 代码在 DSP 实时运行 [pdf:p2–p3 Fig. 3] [pdf:p8]。② **电热-老化模型**：电学 ECM 含电感、欧姆电阻与两 ZARC，经 EIS 与 MATLAB Easyfit（Nelder–Mead）辨识，时域每 ZARC 以 5 节 RC 近似并计 SOC/温度/老化依赖 [pdf:p3–p6]；三维等效热路含芯内、邻芯与环境换热，由主动热成像台标定 [pdf:p5–p6]；老化模型由驾驶循环加速老化与周期检定提取，支持离线/在线施加统计分布模拟电芯差异 [pdf:p6 Fig. 11]。③ **外设接口**：NTC 用 B 参数式或 2D 查表以模拟输出受控压源无电阻仿真；分流器电流以受控压源配单转双极性板实现；继电器为理想开关串静态电阻，控制与总压走 CAN；电芯压经隔离 EV1077 双向板输出，支持主/被动均衡 [pdf:p7–p8]。
- **精确边界**：
  - **已验证范围**：以 40 Ah Kokam SLPB100216216H NMC 软包电芯标定并完成 EV 单芯验证 [pdf:p3] [pdf:p9 Fig. 17]；在 dSPACE HIL 与商用 sBMS v6（32 串）实测放电、预充、50 h CC-CV 均衡及 3 类故障 [pdf:p10–p12 Figs. 18–26]。另称建有 2–100 Ah、NMC/LTO/LFP 多厂商库，仅展 Kokam 40 Ah [pdf:p3–p4]。
  - **显式前提与简化**：老化模型仅生参数离散性，不含寿命预测 [pdf:p2–p3]；慢动态或采样受限时可略电感 [pdf:p4–p5]；热模型略熵热、相变热、热容变化与混合热，假定每芯中心 1 支 NTC [pdf:p6–p7]；未建模熔断器，预充总压仅在正极接触器闭合后置位 [pdf:p7] [pdf:p10]；检定限 SOA 内 [pdf:p6]。
  - **未涵盖/未报告**：Table II 多数非功能与扩展故障留待后续 [pdf:p9 Table II]；未报告实时步长、DSP 耗时、CPU 占用、通信时延及 Fig. 17 定量误差 [pdf:p8–p9]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - **ZARC/CPE** [pdf:p4 Eqs. (1)–(4)]：`ω0=(1/(A·R))^(1/ξ) ⇔ Z=A(jω)^(-ξ)`；`ω0,ZARC=ω0,RC=1/(C_RC·R) ⇔ C_RC=1/(ω0,RC·R)`；`Z_2ZARC(jω)=R_ser+R1/(1+(jω)^(-ξ)R1C1)+R2/(1+(jω)^(-ξ)R2C2)`（`A` 广义电容，`ξ∈[0,1]` 压扁因子）。
  - **热路与换热** [pdf:p5 Eqs. (5)–(13)]：`R_rad=T1-T2/(Aα1,2(T1^4-T2^4))`，`R_conv=1/Aα`，`R_cond=d/λA`（`d` 厚，`λ` 导热率，`α` 对流系数）；`ΔQ=CΔT`，`dT/dt=(dQ_rec/dt-dQ_del/dt)/C`；邻芯 `dT/dt=∑(-T-Ti/Ri)/C`；环境 `dT/dt=∑(-dQ_conv/dt-dQ_rad/dt)/C`，`dQ_conv/dt=α_con·A(T-Ti)`，`dQ_rad/dt=α_con·A(T^4-Ti^4)`。
  - **NTC B 参数** [pdf:p7 Eqs. (14)–(15)]：`1/Ts=1/Ts,0+(1/B)ln(Rs/Rs,0)`，`Rs=Rs,0·exp(-B(1/Ts,0-1/Ts))`（`Ts,0=25 °C`，K）。
- **实验配置与拓扑**：被测 Lithium Balance sBMS v6（BMCU+4 LMU）接 dSPACE HIL（DS1006 DSP；Simulink/RTI/ControlDesk 光纤互联），含 8 块隔离 EV1077、继电器板、模拟输出板、外置单转双极性板与 CAN [pdf:p8–p9 Figs. 15–16]。Fig. 7 热路含 `dQ_gen/dt`、`C_batt`、五向“传导串（对流并辐射）”及 `-Z` 底部传导 [pdf:p5]；Fig. 14 开关盒含 4 继电器（Main+、Main-、Pre-charge、Charger）、2 熔断器、预充电阻与负母线分流器 [pdf:p7]。对照含 EIS 与 2-ZARC/5-RC/1-RC 拟合、单芯 EV 验证（0–2100 s，25 °C）及 32 串放电、预充、50 h 均衡与 3 项故障 [pdf:p4] [pdf:p9–p12]。

| 指标 / Table I 原项 | 实测或配置值 | 测量方法 / 定位 |
|---|---|---|
| Heat conductivity in-plane | 33 W/(m·K) | 闪光灯+Thermosensorik 热像仪，Pertinax 夹具喷石墨 [pdf:p5–p6] |
| Heat conductivity through-plane | 0.61 W/(m·K) | 液冷单匝高频感应线圈+MATLAB 拟合 [pdf:p5–p6] |
| Density / Heat capacity / Mass | 1.982 kg/dm³；860 J/(kg·K)；1.18 kg | 冷却曲线求热容，ASTM 求导热率 [pdf:p5 Table I] |
| EIS 频点与老化检定 | 纯阻 375 Hz；峰 28.1 Hz；扩散 0.375 Hz；感性 >0.8 kHz | 10 mHz–5 kHz；每 100 循环 10% SOC 脉冲与 1 C 容量 [pdf:p4] [pdf:p6] |
| sBMS v6 与 EV1077 | LMU：8 压 2 温、8 路 1 A 均衡（上限 32 LMU/256 芯）；EV1077：4 路/板，0–6 V（±1.5 mV），±1 A，1 kHz | 实配 4 LMU+8 EV1077（32 串）；机柜另标 0–60 V/0–22 A [pdf:p8] |
| 预充与故障定标 | 预充 1 s；芯 1 串阻 t=1000 s；芯 12 开路 t=950 s；充电 40→60 A（+50%） | 波形误差原表未单列 [pdf:p7] [pdf:p11–p12] |

- **原稿口径注记**：① Eq. (4) 两分母均印 `(jω)^(-ξ)`（负号且未分 `ξ1,ξ2`）[pdf:p4]；Eqs. (5)–(7) 缺括号，Eq. (10) 印 `∑(-T-Ti/Ri)`，Eq. (13) 辐射系数亦印 `α_con` [pdf:p5]。② Sec. IV-B 实印 EV1077 `0–6 V 1.5 mV`（Fig. 15(a) 标 `±1.5 mV`）、阶跃 `<500 s`（后文给 1 kHz 更新率），并写可扩展至 24 板仿真 128 串（单板 4 节计 24 板=96 串、128 串=32 板）[pdf:p8]。③ Fig. 25 图注题 `Model-based fault insertion`，正文 Sec. V-B-2 说明该开路经断开 EV1077 输出端物理继电器注入 [pdf:p11]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Sec. I, Fig. 1 | 元数据、摘要、BMS 功能接口图 | 核对元数据与 BMS 边界 |
| [pdf:p2] | Sec. I–II, Fig. 2 | 真实电池 vs HIL 图、文献综述 | 核对 BIL/PHIL/Pack/Cell 分类 |
| [pdf:p3] | Sec. II–III, Fig. 3 | HIL 系统模型架构、电芯库 | 核对模块数据流与电芯库 |
| [pdf:p4] | Figs. 4–6, Eqs. (1)–(4) | Nyquist 谱、5-RC 近似、拟合对比 | 核对 5 频点、1/5-RC 与 Eq. (4) |
| [pdf:p5] | Figs. 7–8, Eqs. (5)–(13), Table I | 热路、热成像台、热方程、Table I | 核对 6 向热路、Table I 与公式 |
| [pdf:p6] | Figs. 9–11, Sec. III-E | 热像图、温升拟合、老化闭环图 | 核对老化参数更新闭环 |
| [pdf:p7] | Figs. 12–14, Eqs. (14)–(15) | NTC 仿真、B 参数式、开关盒图 | 核对 4 继电器/2 熔断器/分流器 |
| [pdf:p8] | Fig. 15, Sec. IV | dSPACE 机柜、sBMS 实物与规格 | 核对 Fig. 15(a) 与 `500 s`/24 板 |
| [pdf:p9] | Figs. 16–17, Table II | 互联总图、EV 验证、Table II | 核对光纤/CAN/功率与电热拟合 |
| [pdf:p10] | Figs. 18–22, Sec. V-B-1 | 32 串放电、预充、50 h 充电均衡 | 核对预充限制与 50 h 均衡收敛 |
| [pdf:p11] | Figs. 23–25, Sec. V-B-2 | 2.5 h 温度阶梯、串阻与开路故障 | 核对温度阶梯与 Fig. 25 注入口径 |
| [pdf:p12] | Fig. 26, Sec. VI, Refs. [1]–[19] | 过流 +50% 波形、结论与前 19 文献 | 核对过流重试循环与结论边界 |
| [pdf:p13–p14] | Refs. [20]–[50], Biographies | 参考文献 [20]–[50] 与作者简历 | 追溯引文与作者机构背景 |
