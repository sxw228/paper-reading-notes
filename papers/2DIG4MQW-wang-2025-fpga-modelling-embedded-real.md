# FPGA-Based modelling and embedded real-time simulation of low-voltage DC distribution system with multiple DESs

**作者**：Shouxiang Wang, Chunyu Zhang, Qianyu Zhao
**出处**：Electric Power Systems Research, Vol. 245, Art. 111621
**年份**：2025
**DOI**：10.1016/j.epsr.2025.111621
**Zotero key**：2DIG4MQW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：多分布式电源（DESs）低压直流（LVDC）配电系统耦合强且含分层功率管理，串行平台（HYPERSIM/RT-LAB/RTDS）受限于数据流；现有 FPGA 仿真多局限于单设备或仅含一次控制，全并行浮点易超单片资源 `[pdf:p1–p3]` `[pdf:p5]`。本文在单片 FPGA 实现 2 μs 步长嵌入式实时仿真器，复现一二次控制状态，供上层优化器/MPC 实时观测预测 `[pdf:p1]` `[pdf:p13–p14]`。

**方法机制**：
1. **三子系统与 ADC 等效**：750 V LVDC 分为 ECS（PMSG 风机、PV、蓄电池）、ES（DC/DC、Boost、WTG 换流器、三相 GCC、电网与负载，共 16 个受控开关）和分层 DPMS `[pdf:p3 Fig. 1]` `[pdf:p4]`。ES 用关联离散电路（ADC）开关模型（导通电感、关断串联 RC）维持导纳恒定免在线求逆 `[pdf:p4 Fig. 2]`；PMSG 求解器置入 DPMS 空间 `[pdf:p5]`。
2. **三级并行与交叠**：系统级并行 DPMS/ES/ECS 并经 RAM 同步；单元级按风/光/储解耦；模块级并行 dq 轴及 ES 多 PE `[pdf:p5 Fig. 3]` `[pdf:p6 Fig. 5]`。历史电流源用上一拍值并与 ECS 并行以缩减 ES 耗时；反馈环取上一拍引入 1 步延迟 `[pdf:p6]` `[pdf:p13]`。
3. **AAA 算子复用**：模块底层以算法—架构适配（AAA）法复用浮点乘加器，配流水线与 FSM 调度 `[pdf:p5 Fig. 4]`。Tustin 离散 PI 经 AAA 省 2 乘 1 加（单浮点加法器占 301 LUTs、676 寄存器），增 3 拍 `[pdf:p6–p7]` `[pdf:p7 Fig. 7]`。
4. **双层并行 DPMS**：一次层（2 μs）执行 WTG/PV 跟踪、GCC/电池下垂与电池 5 模式（下垂/恒流放/待机/恒流充/恒压充）切换产 SPWM `[pdf:p6 Fig. 6]`。二次层（4 μs）三模块并行：6 粒子并行改进 PSO-MPPT（混沌初始化+后半线性降权）、母线电压（DBV）平移补偿及并行比较器判 $M_k^b$ `[pdf:p7 Fig. 8]` `[pdf:p8 Fig. 9]`。

**精确边界条件**：
- **已验证范围**：单 750 V 母线（1 风 1 光 1 储 1 GCC、19 kW 负载），2 μs 步长、4 s 时长，验证光照/风速阶跃、SoC 触 20% 待机与 3 s 投补偿 4 工况，测点 2-范数误差均 $<10^{-3}$ `[pdf:p9–p13]`。
- **显式前置条件**：依赖 ADC 恒导纳免求逆 `[pdf:p4]`；并行含 1 步反馈延迟 `[pdf:p13]`；AAA 限于模块底层且层级选择含主观权衡 `[pdf:p6]`；实测经 SignalTap 采数 `[pdf:p8 Fig. 10]`。
- **未涵盖或未报告**：未报 Stratix V 料号后缀、最高主频/时序余量、功耗及周期账 `[pdf:p9 Table 2]`；仅明示控制层单精度浮点，未单列 ES/ECS 位宽 `[pdf:p13]`；未报 PSCAD 步长、ADC 参数、载波频率、PI/下垂/PSO 参数及 $J_{eq}$/$B_m$/$L_3$/$C_{10}$/$C_{11}$/滤波参数 `[pdf:p9 Table 1]`；未做外部控制器 HIL（DAC/示波器）、直流故障或大规模扩展，未展 SoC 达 90% 或充电切换波形 `[pdf:p8]` `[pdf:p13]`；未实现三次控制 `[pdf:p13–p14]`。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **ECS**：风机 $T_m$ 与 $C_p$、PMSG dq 方程与转子运动方程、PV 单二极管方程、电池空载电压 $E(I_b)$ `[pdf:p4 Eq. (1)–(10)]`。
- **ES 节点法**：$J_{n\_h}^B=z_0U_n^B(t-\Delta t)+z_1I_n^B(t-\Delta t)$（后向差分电感 $z_0=0,z_1=1$），$I^c=XJ^h+YI^s$，$U^{nd}=G^{-1}I^c$，$U^B=MU^{nd}$，$I^B=G^{eq}U^B+J^h$ `[pdf:p6 Eq. (11)–(15)]`。
- **DPMS 与误差**：离散 PI $y(g)=Dx(g)+Ex(g-1)+Fy(g-1)$（$D=k_i\Delta t/2+k_p$, $E=k_i\Delta t/2-k_p$, $F=1$）`[pdf:p7 Fig. 7]`；改进 PSO 混沌迭代与分段权重 $\delta$ `[pdf:p7 Eq. (16)–(18)]`；二次补偿 $U_{dci}^*=U_{dc}^*+(k_p+k_i/s)(U_{dc}^*-\bar{U}_{dci})-R_i^vI_o$ `[pdf:p9 Eq. (19)]`；误差 $\delta(h)=\|h-h_{ref}\|_2/\|h_{ref}\|_2$ `[pdf:p13 Eq. (20)]`。

**实验配置**：Stratix V 开发板，140 MHz，步长 2 μs，一/二次周期 2/4 μs，SignalTap 采数 `[pdf:p8 Fig. 10]` `[pdf:p9]`。基准为 PC（i5-3210M 2.50 GHz、6 GB RAM）PSCAD/EMTDC（$R_{on}/R_{off}$ 开关）、文献 [25] 全并行结构及同片传统 PSO/P&O `[pdf:p9–p10]` `[pdf:p13]`。核心参数：$U_{dc}^*=750$ V（730/770 V）、$U_b^*=550$ V、$Q_0=500$ Ah、$R_w=4.2$ m、$n_p=30$、$S_{ref}=1000$ W/m² `[pdf:p9 Table 1]`。

**表 A：FPGA 资源占用（Stratix V 总量：172,600 Logic / 1,590 DSP / 41,246,720 Memory bits）** `[pdf:p9 Table 2]`

| 方案 | Logic | DSP | Memory |
|---|---:|---:|---:|
| Proposed（AAA） | 96% | 37% | 50% |
| Conventional（[25]） | 131%（超限） | 73% | 62% |
| 正文节省（百分点） | 35%（-26.7%） | 36%（-49.3%） | 12%（-19.4%） |

**表 B：4 s 精度（vs PSCAD）与耗时（19 kW，2 s 扰动）** `[pdf:p9–p13]`

| 工况（默认初 SoC 80%） | 二次 | 测点 | 误差 | FPGA | PSCAD |
|---|---|---|---:|---:|---:|
| Case 1-1：光照 1000→600 W/m² | 关 | DBV（Fig. 11a） | 3.5e-4 | 4 s | 131.5 s |
| Case 1-2：风速 9→8 m/s | 关 | DBV（Fig. 12a） | 4.9e-4 | 4 s | 128.2 s |
| Case 2：同上，初 SoC 20.0063%，2.85 s 待机 | 切换 | $I_b$（Fig. 13c） | 5.8e-4 | 4 s | 138.5 s |
| Case 3：同 Case 1-2，3 s 投补偿 | 3 s 开 | DBV（Fig. 14） | 4.8e-4 | 4 s | 138.2 s |

> 其余子图（PV 电压、MPPT 耗时、转速/转矩、Case 2 DBV/SoC）定量误差未报告 `[pdf:p9–p13]`。

**原稿口径与微差**：① 节省 35%/36%/12% 为总容量占比百分点差值（括号为相对降幅）`[pdf:p9 Table 2]`；② 电池模式 1/3 在 Fig. 6 标 `1=恒流充/3=恒流放`，Fig. 9 标 `$M_k^b=1$ 恒流放/$M_k^b=3$ 恒流充` `[pdf:p6]` `[pdf:p8]`；③ 正文称 Fig. 11(c) 传统 PSO 为红点划线，实图为黑虚线 `[pdf:p9–p10]`；④ Table 1 将 $E_g$/$R_s$/$\eta$ 排入 Battery 栏，Fig. 7 Tustin 分母印为 $(1-z^{-1})$，Eq. (17) 首项印为 $x_{\max}$ `[pdf:p7]` `[pdf:p9]`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容摘要 | 直看场景 |
|---|---|---|---|
| `[pdf:p1]` | Abstract、Sec. 1 | 题名、作者、刊期 DOI、2 μs/$<10^{-3}$ 摘要 | 核题录 |
| `[pdf:p2]` | Nomenclature | ECS/ES/控制符号表；FPGA 与 AAA 背景 | 查符号 |
| `[pdf:p3]` | Fig. 1 | LVDC 一次接线与一二次控制总图 | 核拓扑 |
| `[pdf:p4]` | Fig. 2、Eq. (1)–(10) | 贡献；ADC 等效 GCC；ECS 方程 | 核方程 |
| `[pdf:p5]` | Fig. 3–4 | 三子系统时序；节点电流 AAA 与 FSM | 核通路 |
| `[pdf:p6]` | Fig. 5–6、Eq. (11)–(15) | ES 多 PE；电池一次控制；节点法 | 核端口 |
| `[pdf:p7]` | Fig. 7–8、Eq. (16)–(18) | PI 的 AAA 对比；二次时空；改进 PSO | 核印式 |
| `[pdf:p8]` | Fig. 9–10 | 电池模式 $M_k^b$ 流程；Stratix V 实拍 | 核编码 |
| `[pdf:p9]` | Table 1–2、Eq. (19) | 参数/资源表、二次补偿、140 MHz 配置 | 核口径 |
| `[pdf:p10]` | Fig. 11 | Case 1-1 光照跌落：DBV、PV、MPPT | 看线型 |
| `[pdf:p11]` | Fig. 12 | Case 1-2 风速跌落：DBV、转速、转矩 | 看动态 |
| `[pdf:p12]` | Fig. 13 | Case 2 低 SoC 待机：DBV、SoC、$I_b$ | 看纹波 |
| `[pdf:p13]` | Eq. (20)、Fig. 14 | 误差式与 3 根因；Case 2/3 数值与补偿 | 核误差 |
| `[pdf:p14]` | Sec. 5、Refs [1]–[45] | MPC 展望、基金 U2166202 及 45 篇文献 | 追基线 |
