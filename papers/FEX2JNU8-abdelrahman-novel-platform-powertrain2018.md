# A Novel Platform for Powertrain Modeling of Electric Cars With Experimental Validation Using Real-Time Hardware in the Loop (HIL): A Case Study of GM Second Generation Chevrolet Volt

**作者**：Ahmed S. Abdelrahman, Khalil S. Algarny, Mohamed Z. Youssef
**出处**：IEEE Transactions on Power Electronics, Vol. 33, No. 11, pp. 9762–9771
**年份**：2018
**DOI**：10.1109/tpel.2018.2793818
**Zotero key**：FEX2JNU8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
针对 HEV/EV 动力总成建模常忽略电池动态或仅保留单一 SOC 状态变量且缺乏完整实时验证的问题 [pdf:p2 Sec. I]，本文以第二代雪佛兰 Volt 参数为案例，建立各部件瞬态数学模型与 PSIM 仿真平台，并首次将常用于智能电网的 Typhoon HIL 引入汽车动力总成实时 HIL 实验验证 [pdf:p1–p2 Abstract/Sec. I]。

### 方法机制
1. **分模块瞬态建模**：凸极 PMSM 在转子同步 $dq$ 系下建二阶电气状态空间与 Clarke/Park 变换，耦合二阶机械及整车纵向动力学 [pdf:p3 Sec. II-A]；锂电池采用忽略内阻变化的非线性受控源等效电路表达充/放电内电势与 SOC [pdf:p3–p4 Sec. II-B]；双向半桥 DC–DC 电动时 $Q_1$ 换流升压（360→700 V），制动时 $Q_2$ 换流降压回馈 [pdf:p4–p5 Sec. II-C]。
2. **双层四控制器**：基于瞬态模型整定底层直流母线控制器（充/放电与再生控制、SOC 及 Buck/Boost 逻辑驱动 $Q_1/Q_2$）与逆变器控制器（转矩控制+SVPWM 驱动 6 管 IGBT），以及高层功率分配控制器与主整车控制器 [pdf:p5 Sec. II-D]。
3. **实时 HIL 闭环**：功率电路部署于 Typhoon HIL402；PSIM 控制回路经 CCS 生成 C 代码下载至 TI TMS320F28335（配 DSP 100 板），经模拟/数字 I/O 与 ADC 互联闭环，示波器乘 HIL 比例还原实测值 [pdf:p2 Fig. 1–2] [pdf:p7–p8 Sec. IV]。

### 精确边界条件
- **已验证范围**：电动牵引启动与稳态工况。PSIM 给出三相电流、转速、转矩、转矩–转速、电池 SOC/电压/电流、母线电压、电容电流与单桥臂 PWM（0.5/1/5 s）[pdf:p6–p7 Sec. III]；HIL402+DSP 给出 5 s 仪表盘、6 组示波器实拍及转矩/转速叠绘对比 [pdf:p8–p9 Sec. IV]。
- **显式前置条件**：PMSM 永磁磁链与反电势严格正弦、幅值不变 $dq$ 变换 [pdf:p3 Sec. II-A]；电池忽略内阻变化与查表热–电化学耦合（第 4 页先述等效电路不计 SOC 对内电势影响，后又以式 (16)–(17) 令内电势随 $i_t$ 与 SOC 变化 [pdf:p4 Sec. II-B]）；DC–DC 电感按输出电流 10% 内纹波（4.4 A）选 0.8 mH [pdf:p4 Sec. II-C]。
- **本文未涵盖或未报告**：原文未报告 PSIM/HIL 仿真步长、开关频率 $f_{\mathrm{sw}}$、控制周期、I/O 延时及 HIL 硬件资源；未报告 PMSM 电气/惯量参数（$R_s,L_d,L_q,\lambda_{\mathrm{PM}},J_m$）、电池参数（$E_o,k,A,B$）、母线电容、开关损耗/热模型、PI 增益及 $\delta,C_r$ [pdf:p3–p5 Sec. II] [pdf:p9 Tables I–III]；Fig. 10 绘有 ICE/双行星齿轮/离合器 HEV 构型 [pdf:p5 Fig. 10]，但 Sec. II 方程与 Fig. 22 HIL 电路仅含单 PMSM 电动链路，未报告 ICE/变速箱方程、再生制动实测、标准驾驶循环及 RMSE/MAE 误差指标 [pdf:p7 Fig. 22] [pdf:p8–p9 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **凸极 PMSM 电气与机械方程** [pdf:p3 Eqs. (1)–(2), (8)–(10)]：
  $\dot{\lambda}_{ds}=-\frac{R_s}{L_d}\lambda_{ds}+\omega_r\lambda_{qs}+V_{ds}+\frac{R_s}{L_d}\lambda_{\mathrm{PM}}$，$\dot{\lambda}_{qs}=-\omega_r\lambda_{ds}-\frac{R_s}{L_q}\lambda_{qs}+V_{qs}$；$i_{ds}=\frac{\lambda_{ds}-\lambda_{\mathrm{PM}}}{L_d}$，$i_{qs}=\frac{\lambda_{qs}}{L_q}+V_{qs}$（按原 PDF 式 (2) 矩阵 (2,2) 元照录为 1）；$\dot{\omega}_m=\frac{T_e-T_L}{2J_m}$，$\dot{\theta}_m=\omega_m$，$T_e=\frac{3}{2}p(\lambda_{ds}i_{qs}-\lambda_{qs}i_{ds})$；坐标变换见 [pdf:p3 Eqs. (3)–(7)]。
- **整车纵向动力学** [pdf:p3 Eqs. (11)–(15)]：$m_Ca_C=F_T-(F_{\mathrm{dr}}+F_R+m_Cg\sin\delta)$，$P_d=V_CF_T$，其中 $a_c=[v(t+\Delta t)-v(t)]/\Delta t$，$F_{\mathrm{dr}}=\frac{1}{2}\rho V_C^2A_fC_{\mathrm{dr}}$，$F_R=m_Cg\cos(\delta)C_r$。
- **锂电池与 DC–DC** [pdf:p4 Eqs. (16)–(20)]：放电 $E=E_o-k\frac{Q}{Q-i_t}-Ae^{-Bi_t}$，充电 $E=E_o-k\frac{Q}{-0.1Q+i_t}-k\frac{Q}{Q-i_t}-Ae^{-Bi_t}$，$i_t=\int_0^t i_{\mathrm{batt}}\,dt$，$\mathrm{SOC}=\mathrm{SOC}(0)-\frac{1}{C_b}\int_0^t i_b\,dt$；纹波 $\Delta I_L=\frac{V_{\mathrm{in}}}{V_{\mathrm{out}}}\cdot\frac{V_{\mathrm{out}}-V_{\mathrm{in}}}{L\cdot f_{\mathrm{sw}}}$（正文误引为式 (1)）。

### 实验配置与实车参数（Tables I–III）
- **平台**：PSIM + CCS + Typhoon HIL402 + DSP 100 + TI TMS320F28335（第 7 页亦作 TI FX28335 ADC）+ 宿主机 + Teledyne LeCroy 示波器（屏显识别，正文未写型号）[pdf:p2 Sec. I] [pdf:p7–p8 Fig. 23–24]。
- **电池**：锂离子、液冷、183 kg（较一代 197 kg 减 7% [pdf:p2 Sec. I]）、18.4 kWh、0.09 Ω、单体 15 Ah / 3.85 V；**电芯数三处口径并列**：正文 197（96 串 3 并）[pdf:p4 Sec. II-B]、Fig. 5 标 288（96×3）[pdf:p4 Fig. 5]、Table I 标 192 [pdf:p9 Table I]。
- **电机/整车/DC–DC**：8 极 72 槽 111 kW PMSM，最高 4000 r/min；整备 1607 kg、乘员上限 90 kg、$A_f=2.2\text{ m}^2$、$C_{\mathrm{dr}}=0.28$、$g=9.8\text{ m/s}^2$、$\rho=1.2$（印作 $\text{kg/m}^2$）、轮径 0.367 m、轮惯量 1.1（印作 $\text{kg/m}^2$）[pdf:p9 Tables II–III]；DC–DC 为 360→700 V、$L=0.8\text{ mH}$、纹波 4.4 A [pdf:p4 Sec. II-C]。

### 核心量化对照表（PSIM vs. Typhoon HIL402）

| 观测量 | 设计 / PSIM 值 | HIL 示波器实拍值 | HIL 面板 Fig. 25（5 s） | 原稿口径微差注记 |
| :--- | :--- | :--- | :--- | :--- |
| 三相电机电流 | 正文未报 [pdf:p6 Fig. 12] | 38 A（5 A/div，1:8；223.092 Hz [pdf:p8 Fig. 26]） | 未单列（仅 5 表 [pdf:p8 Fig. 25]） | 图题列 6 项含 RMS 线电流，图面仅 5 表 [pdf:p8 Fig. 25] |
| PMSM 转速 | 2014 r/min [pdf:p6 Sec. III] | 2010 r/min（5 (r/min)/div，1:200 [pdf:p8 Fig. 30]） | 约 2136（字小未读小数 [pdf:p8 Fig. 25]） | Fig. 13 参考线 2000 r/min [pdf:p6 Fig. 13]；Fig. 33 纵轴 rad/sec 且图题误复用转矩 [pdf:p9 Fig. 33] |
| 电机转矩 | Sec. III 报 54 N·m [pdf:p6 Sec. III] | 均值 57 N·m（200 N·m/div，1:100 [pdf:p8 Fig. 29]） | 42.38 [pdf:p8 Fig. 25] | Fig. 14/Fig. 32 放大窗稳态约 56–58.5 N·m，Sec. IV 亦报 57 N·m [pdf:p6 Fig. 14] [pdf:p9 Fig. 32] |
| 电池电压 | 标称 360 V [pdf:p4 Sec. II-C]；Fig. 17 未报值 | 379 V（2 V/div，1:100 [pdf:p8 Fig. 27]） | 378.54 V [pdf:p8 Fig. 25] | HIL 示波器与面板读数一致 [pdf:p8 Fig. 25–27] |
| 直流母线电压 | 目标 700 V [pdf:p4 Sec. II-C]（Fig. 19 围绕 700 V） | 630 V（2 V/div，1:100 [pdf:p8 Fig. 28]） | 524.07 V [pdf:p8 Fig. 25] | PSIM 约 700 V、示波器 630 V 与面板 524.07 V 三者不同 [pdf:p7 Fig. 19] [pdf:p8 Fig. 25–28] |
| 电池电流 / SOC | 放电电流为负、SOC 递减（未报值 [pdf:p6–p7 Fig. 16–18]） | 原文未报告 | 电池电流 36.29 A（无 SOC [pdf:p8 Fig. 25]） | Fig. 16 示出 5 s 内 SOC 由 0.5 缓降 [pdf:p6 Fig. 16] |
| 电容电流 / PWM | Fig. 20 电容电流、Fig. 21 单桥臂 PWM [pdf:p7 Fig. 20–21] | Fig. 31 三路 PWM（2 V/div，25 μs/div [pdf:p8 Fig. 31]） | 原文未报告 | 正文未报开关频率与死区 [pdf:p7–p8 Fig. 20–31] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产 | 页面内容摘要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1 首页] | 题录/摘要/符号表/Sec. I | 完整题名、作者单位、DOI、30 项符号定义及引言开篇 | 核对元数据与全局符号 |
| [pdf:p2 架构] | Sec. I、Fig. 1–2 | 文献综述、HIL402+DSP 100+TI 控制器拓扑与功率/控制接口 | 核实 HIL 与外部 DSP 分工 |
| [pdf:p3 建模] | Fig. 3、Sec. II-A、Eqs. (1)–(15) | $\alpha\beta/dq$ 矢量图、PMSM 电气/机械方程与整车动力学（文本层漏 `\Delta`） | 复核式 (1)–(15) 与式 (2) 印刷 |
| [pdf:p4 电池/DCDC] | Fig. 4–6、Sec. II-B/C、Eqs. (16)–(20) | 电池电路、288 节电池组图、放电曲线（图题误作 V–I）与纹波式（漏 `\int/\Delta`） | 核对电芯数微差与 0.8 mH 依据 |
| [pdf:p5 控制] | Fig. 7–11、Sec. II-D | 直流母线/逆变器/主整车控制器框图、Volt 二代 HEV 构型图与 PSIM 总图 | 查验控制器结构（Fig. 11 字小） |
| [pdf:p6 仿真一] | Fig. 12–17、Sec. III | PSIM 三相电流、转速、转矩、转矩–转速、SOC 与电池电压波形 | 核对 54 N·m 正文与 Fig. 14 差异 |
| [pdf:p7 仿真二/HIL] | Fig. 18–24、Sec. III–IV | PSIM 电池电流/母线电压/电容电流/PWM、HIL402 主电路图与台架实拍 | 核实 HIL 仅建单 PMSM 电动链路 |
| [pdf:p8 实测] | Fig. 25–31、Sec. IV | HIL 5 s 仪表盘与 6 幅 LeCroy 示波器实拍（电流、电压、转矩、转速、PWM） | 核查示波器比例与面板差值 |
| [pdf:p9 对比/表] | Fig. 32–33、Sec. V、Tables I–III | PSIM/HIL 转矩与转速叠绘、结论、参数总表（Table I 漏 Ω）及文献 [1]–[8] | 核查 Fig. 33 重复图题与 Table I/III |
| [pdf:p10 文献] | References [9]–[27]、作者简介 | 其余 19 篇文献（含多篇 FPGA/HIL 仿真文献）及三位作者简介与照片 | 追溯引文线索或核查作者背景 |
