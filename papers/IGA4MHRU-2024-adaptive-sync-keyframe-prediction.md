# Adaptive Synchronization Interface With Key-Frame Prediction Method for Accelerating Power Electronics Co-Simulation

**作者**：Weicheng Liu, Zhengming Zhao, Yangbin Zeng, Jialin Zheng, Han Xu, Bochen Shi, Di Mou, and Hong Li
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, Vol. 12, No. 6, pp. 6017–6027
**年份**：2024
**DOI**：10.1109/jestpe.2024.3425630
**Zotero key**：IGA4MHRU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子系统（PES）兼具连续动态与高频开关突变 [pdf:p1–p2 Sec. I]。定步长接口（FSI）精度与收敛依赖人工步长，缩步减延迟但推高交互开销；离散事件接口（DSI）面向电网通信大尺度，难匹配高频开关 [pdf:p2 Sec. I-A/B]，故提出关键帧预测自适应同步接口（ASI）[pdf:p2 Sec. I]。
- **关键帧与预测**：单仿真器步为帧，多仿真器同步步为关键帧，对应四类突变：控制采样、可控开关（IGBT/MOSFET）、不可控开关（二极管）与通信事件 [pdf:p3 Sec. II-A, Fig. 1]。
  - 采样与通信事件直取；可控开关据零阶保持 $R(t)$ 与载波 $C(t)$ 在 $[T_n,T_{n+1})$ 内求根 $R(t)-C(t)=0$ 得开通 $t_a$、关断 $t_b$ 与 $T_{n+1}$（过调制重合仍适用）[pdf:p3 Sec. II-B, Fig. 2, Alg. 1]。
  - 不可控开关在同步前用定制割线法求 $V_{on}$ 或 $I_{off}$ 过零点，判据 $|V(t_n)-V_{on}|\le\varepsilon_v$ 或 $|I(t_n)-I_{off}|\le\varepsilon_i$ [pdf:p3–p4 Sec. II-C, Fig. 3, Eq. (1)]。
- **划分与 ASI 调度**：分 Type A（开关、PWM、控制与电力电子电路，至少 1 个）和 Type B（电网、磁/机械等慢元件，任意数量）；控制口传离散量，电路口用理想变压器模型（ITM）[pdf:p4–p5 Sec. III-A, Fig. 4(a)–(c)]。ASI 五步：① Type A 预测关键帧；② 入栈排序；③ 取最早关键帧距 $t_k$ 间隔与 $\Delta t_{max}$ 较小值定 $t_{k+1}$；④ 广播 $t_{k+1}$；⑤ 积分至 $t_{k+1}$ 并同步直至 $t=T_{max}$ [pdf:p4–p5 Sec. III-B, Fig. 4(d)]。耦合状态空间表明联合稳定性由 $M_k$ 谱半径定；FSI 延迟致 $M_{I,k}/M_{II,k}$ 错位或漏同步，ASI 对齐突变消除延迟 [pdf:p5–p6 Sec. III-C, Fig. 5, Eqs. (2)–(6)]。
- **软件实现**：ASI 为 DLL，经 S-Function API 接 Simulink、定制 API 调度 DSIM；状态更新期预测关键帧，积分前发 $t_{k+1}$，积分后同步变量 [pdf:p6 Sec. IV, Fig. 6]。
- **边界、前提与微差**：
  - **范围与前提**：单机离线（Simulink+DSIM）仅验单一 10-kVA MMC [pdf:p7–p9 Sec. V]。不可控预测需 Type A API 具备电压/电流监测、指定下步及**回退（revert）**权限 [pdf:p4 Sec. II-C]、[pdf:p9 Sec. V-E]；可控预测依赖规则采样对称 PWM [pdf:p3 Sec. II-B]、[pdf:p9 Sec. V-E]。
  - **未报告项**：内部求解器与步长、$\Delta t_{max}$、$V_{on}/I_{off}$、$\varepsilon_v/\varepsilon_i$、割线迭代/回退耗时、总墙钟与非接口耗时、Table II 误差变量与单位、多 Type A 或他类拓扑 [pdf:p4–p9 Sec. II-C, IV, V]。
  - **原稿微差**：① 相对 FSI ($10^{-6}$) 误差降幅三处不一：Table II 原值比约 $10^8\text{–}10^9$ 倍 [pdf:p8 Table II]，Sec. V-C 称 MAE/RMSE 降 17/38 倍 [pdf:p8 Sec. V-C]，Sec. VI 称 RMSE/MAE 降 38/11 倍 [pdf:p9 Sec. VI]；② Fig. 7 标 60 子模块（每臂 10 个）[pdf:p7 Fig. 7]，Sec. V-A 称 96 开关与 96 二极管、48 子模块（每臂 8 有效）[pdf:p7 Sec. V-A]；③ Alg. 1 输入 $T_s(t)$ 与第 2 行 $T_{sample}$ 不一，第 8 行 `t_kf=t_b` 注释印 `ta is the turn-off time` [pdf:p3 Alg. 1]；Eq. (6) 已代入 Eq. (4) 仍留末项 $u_{I,c,k},u_{II,c,k}$ [pdf:p6 Eq. (6)]；Sec. V-D 故障前 $i_a$ 峰 17 A、变载前 18 A [pdf:p9 Sec. V-D]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：不可控开关割线步 $t_n=[t_{n-2}f(t_{n-1})-t_{n-1}f(t_{n-2})]/[f(t_{n-1})-f(t_{n-2})]$（$f$ 为电压/电流，Fig. 3 经 ①–④ 步求 $t_4$）[pdf:p4 Eq. (1)]；连续模型 $[\dot{x},y]^T=[A,B;C,D][x,u]^T$ 离散为 $[x_{i,k+1},y_{i,k}]^T=M_{i,k}[x_{i,k},u_{i,k}]^T$（$\Delta t=t_{k+1}-t_k$），经耦合 $u_{I,c,k}=y_{II,c,k-1}$、$u_{II,c,k}=y_{I,c,k-1}$ 展开为 Eq. (5)–(6)，由 $M_k$ 谱半径判稳 [pdf:p5–p6 Eqs. (2)–(6)]。
- **平台与划分 [pdf:p7 Sec. IV, V-A]**：i7-11700、64 GB DDR4 3200 MHz、Win 10、Simulink 2022b、DSIM 2023a。DSIM 建 MMC 主电路与 PWM，Simulink 建负载与移相控制，负载电感侧 ITM 耦合；Simulink→DSIM 传六臂参考与 $(v_a,v_b,v_c)$，反向传 $(i_a,i_b,i_c)$ 与 $(u_{an},u_{jk})$。
- **表 I：10-kVA MMC 参数 [pdf:p7 Table I]**：

|电平数|直流电压|负载电阻|负载电感|桥臂电感|子模块电容|载波频率|调制度|
|-|-|-|-|-|-|-|-|
|9|800 V|18.75 Ω|1.5 mH|5 mH|4.28 mF|10 kHz|0.7775|

- **表 II：5 s 动态性能对比（参考 FSI 1e-9；MAE/RMSE 未标单位；耗时指接口耗时）[pdf:p8 Table II]**：

|接口|MAE|RMSE|接口耗时(s)|耗时比|
|-|-|-|-|-|
|**ASI**|**1.39e-8**|**2.01e-8**|**26.64**|**1**|
|FSI (1e-3)|43.29|68.64|9.59|0.36|
|FSI (1e-4)|40.95|63.98|13.52|0.51|
|FSI (1e-5)|34.36|58.58|34.29|1.29|
|FSI (1e-6)|13.42|36.60|180.01|6.78|
|FSI (1e-7)|1.21|11.05|643.66|24.16|
|Ref: FSI (1e-9)|—|—|10497.84|394.06|

- **实验与动态**：① 稳态实验 [pdf:p7–p8 Sec. V-B, Fig. 8]：$u_{JK}$ 相对误差整体 `<1%`（过零点因分母小放大），$i_a$ 更小；② 延迟与误差 [pdf:p8 Sec. V-C, Fig. 9]：放大区延迟 ASI `0 ns`、FSI (`1e-6`) `334 ns`、FSI (`1e-7`) `34 ns`，ASI 绝对误差 `<1`（纵轴 $10^{-8}$ V 级），FSI 达百伏级；③ 扩展工况 [pdf:p9 Sec. V-D, Figs. 10–11]：`0.05 s` `ap1` 击穿后 $u_{JK}$ 峰值 `800→675 V`（失九电平）、$i_a$ `17→12 A`；`0.05 s` $R_{load}$ `18.75→9.375 Ω` 后 $i_a$ `18→37 A`，$u_{JK}$ 不变。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|定位|核心内容|回查场景|
|-|-|-|-|
|[pdf:p1 p.6017]|题录、Abstract、Sec. I|作者/出处/DOI、394 倍摘要、缩写|元数据与术语|
|[pdf:p2 p.6018]|Sec. I-A/B、Sec. II 引言|FSI 与 VSI/DSI 对比、三项特点|接口局限界定|
|[pdf:p3 p.6019]|Fig. 1–2、Alg. 1、Sec. II-A–C|关键帧图、PWM 预测、可控伪代码|可控预测与笔误|
|[pdf:p4 p.6020]|Fig. 3、Eq. (1)、Sec. II-C、III|二极管割线图、式 (1)、API 权限|割线与回退 API|
|[pdf:p5 p.6021]|Fig. 4–5、Eqs. (2)–(3)、Sec. III|Type A/B、ITM、ASI 流程与时序|划分与漏同步图|
|[pdf:p6 p.6022]|Eqs. (4)–(6)、Fig. 6、Sec. III–IV|耦合方程与 $M_k$、DLL 交互架构|Eq. (6) 与步进|
|[pdf:p7 p.6023]|Fig. 7–8、Table I、Sec. IV–V-B|MMC 拓扑/实物台、表 I、实验图|表 I 与模块数差|
|[pdf:p8 p.6024]|Fig. 9、Table II、Sec. V-B/C|延迟(`0/334/34 ns`)误差图、表 II|表 II 与 17/38 倍|
|[pdf:p9 p.6025]|Fig. 10–11、Sec. V-D/E、VI|击穿/减载图、API/PWM 前提、结论|动态图与 11/38 倍|
|[pdf:p10 p.6026]|Refs [3]–[32]、前两位作者|参考文献（ITM [30]、DSIM [31]、[32]）|追踪源文献|
|[pdf:p11 p.6027]|后六位作者简介|其余六位作者履历与方向|作者背景|
