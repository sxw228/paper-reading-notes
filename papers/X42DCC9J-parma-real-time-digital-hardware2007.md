# Real-Time Digital Hardware Simulation of Power Electronics and Drives

**作者**：Gustavo G. Parma, Venkata Dinavahi
**出处**：IEEE Transactions on Power Delivery, Vol. 22, No. 2, pp. 1235–1246
**年份**：2007
**DOI**：10.1109/tpwrd.2007.893620
**Zotero key**：X42DCC9J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：交流驱动控制器实物试验成本高；既有实时仿真器因步长与带宽受限需插值/变步长修正，且理想开关（需存 2^n 矩阵）、开关函数（再生整流不准）和平均化模型（失高频分量）各有局限 `[pdf:p1 Sec. I]`。本文以 VHDL 在单片 FPGA 上实现完整交流感应电机驱动实时硬件仿真器，核心为 2 电平 6 脉冲 IGBT VSC 提出 12.5 ns 固定步长器件特性模型 `[pdf:p1–p2 Sec. I]`。
- **方法机制**：全系统部署于 Altera Stratix EP1S80，由 80 MHz 主钟经 PLL/分频派生多速率时钟并行运行五模块 `[pdf:p4 Fig. 9]` `[pdf:p9 Fig. 18]`：
  1. **VSC**：纯 VHDL 单桥臂复制成三相；输入上管门极经死区计数器生互补信号，4 状态机按电流极性（>0/=0/<0）控 4 个延时/斜坡计数器，以恒定压降（r_CE≈1 mΩ）与线性斜坡输出桥臂电压 V_out 及上桥臂电流 i_upper，12.5 ns 内假定电流恒定 `[pdf:p2–p4 Sec. II]` `[pdf:p4 Fig. 8]`。
  2. **感应电机**：静止 αβ 五阶模型；单步电气求解内恒定转速实现机电解耦，梯形法离散，配二进制开方求 |λ_r|、双除法器求 cosθ_r/sinθ_r 与 αβ→dq 变换，由 Simulink + Altera DSP Toolbox 生成集成 `[pdf:p4–p5 Sec. III]` `[pdf:p5 Fig. 10]`。
  3. **直接 FOC**：5 路抗饱和 PI（达限幅禁用积分使能）加 dq→αβ 变换，极点配置加离线微调参数，Simulink 转 VHDL 直接硬件实现（无 NIOS 软核），直读模型磁链而未建观测器 `[pdf:p6 Sec. IV]` `[pdf:p6 Fig. 11–12]`。
  4. **对称 SVPWM**：采样参考转三相并按 V̄₁>V̄₂>V̄₃ 排序，算导通时长 τ_i 经对称比较器与反排序输出上管门极及周期同步脉冲 `[pdf:p6–p7 Sec. V]` `[pdf:p7 Fig. 15]`。
  5. **同步积分测量**：受 SVPWM 同步脉冲控制，在单 PWM 周期内对 PWM 电压与 I_dc 数字积分并复位，避免变频滤波相移 `[pdf:p7–p8 Sec. VI]`。
- **精确边界条件**：
  - **已验证范围**：Stratix EP1S80 板配 40 通道 AD5380 DAC 与 4 通道示波器闭环运行 2 电平 VSC + 50 HP 鼠笼电机 + FOC + SVPWM + 测量 `[pdf:p8–p9 Sec. VII]`；实测单桥臂 I_out>0/=0 开关波形、60 Hz 稳态电压与 FFT（对照 [20]），及起动（150 rad/s）、升速（377 rad/s）、100 N·m 突加/卸负载与反转（−377 rad/s）暂态（对照 MATLAB/Simulink） `[pdf:p9–p12 Sec. VIII]`。
  - **显式前置条件**：IGBT 限区域 I 开关模式、恒压降与线性斜坡、忽略寄生 RLC、12.5 ns 恒电流；电机忽略参数非线性与机械损耗、10 µs 机电解耦；V_dc、ω_r*、|λ_r|*、T_L 为外部输入，控制器直读模型磁链；全有符号定点（I/O 24b 19.5，内部 ≤32b） `[pdf:p2–p6]` `[pdf:p8–p9]` `[pdf:p11]`。
  - **未涵盖或未报告**：未做外接实物控制器 HIL 或 PC 集群互联 `[pdf:p1]` `[pdf:p12]`；未建磁链观测器、反向恢复、热模型与直流电容动态 `[pdf:p2]` `[pdf:p6]`；原文未报告实验 V_dc 与 |λ_r|* 数值、PI 增益/限幅、离线求解器与步长、定量误差（RMSE/THD）、RAM 占用、F_max 及流水线延迟 `[pdf:p6]` `[pdf:p9]` `[pdf:p10–p12]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - IGBT 导通：V_CEsat(t)=V_CE(T₀)+r_CE·i_c(t)，实装取恒值 V_CEsat、V_dsat `[pdf:p2 Eq. (1)]` `[pdf:p4 Sec. II-B]`。
  - 五阶电机：λ̇=B_vV_αβs+A(ω_r)λ，i=Cλ（c₁=L_m/σ, c₂=L_s/σ, c₃=L_r/σ, σ=L_sL_r−L_m²）；ω̇_r=(P/2J)(T_e−T_L)，T_e=(3P/4)(i_βsi_αr−i_αsi_βr) `[pdf:p4–p5 Eq. (2)–(6)]`；梯形离散 s=(2/Δt)(z−1)/(z+1)（Δt=10 µs）；|λ_r|=√(λ_αr²+λ_βr²)，非零时 cosθ_r=λ_αr/|λ_r|、sinθ_r=λ_βr/|λ_r|（零置 1,0） `[pdf:p5 Eq. (7)–(10)]`。
  - 直接 FOC：λ_r/τ_r+λ̇_r=(L_m/τ_r)i_ds（τ_r=L_r/R_r），T_e=(3P/4)(L_m/L_r)λ_ri_qs，耦合项 V_dx、V_qx 由高增益电流环抑制（原文 Eq. (12) 印作 ω_e−ω_r=(L_m/τ_r)i_ds） `[pdf:p5–p6 Eq. (11)–(17)]`。
  - SVPWM 与积分：τ_i=(T_PWM/V_dc)(V̄_i+V_dc/2+V̄₂/2) `[pdf:p7 Eq. (18)]`；v_α,β(N)=(1/T_PWM)∫_t^{t+T_PWM} v_α,β^PWM dt（原文上限印作 t+T_PMW） `[pdf:p8 Eq. (19)–(20)]`。
- **平台与参数**：CMC 供 Stratix EP1S80 板（79,040 LEs、7,427,520 RAM bits、176 个 9-bit DSP 元素、12 PLL、679 I/O；80 MHz 晶振、2×12b ADC、2×14b DAC、2 组 256K×36 SRAM 未用、3 按键、8 DIP、JTAG）+ 40 通道 AD5380 DAC（0–5 V 单极输出致 FFT 现 0 Hz 虚构直流）+ 4 通道示波器 `[pdf:p8–p10 Sec. VII–VIII]`。Powerex CM100DU-24F：t_d(on)=100 ns、t_r=50 ns、t_d(off)=400 ns、t_f=300 ns、V_CEsat=1.8 V、V_dsat=1.25 V `[pdf:p3 Table I]`；4 极 50 HP 460 V 电机：R_s=0.087 Ω、R_r=0.228 Ω、L_m=34.7 mH、L_s=L_r=35.5 mH、J=1.662 kg·m² `[pdf:p5 Table III]`。60 Hz 稳态 FFT 边带居中 8/16 kHz 吻合 [20] `[pdf:p10]`；暂态与离线图视觉吻合，I_dc 正负变号体现逆变/整流 `[pdf:p11–p12]`。

| 组件 | 步长/频率 `[pdf:p9 Fig. 18]` | 定点格式 I.F `[pdf:p4–p8]` | LEs `[pdf:p9 Table VII]` | DSPs | PLL |
|---|---|---|---|---|---|
| VSC | 12.5 ns (80 MHz) | I/O:19.5; 门极:1b | 2,377 (3.01%) | 0 | 0 |
| Induction Machine | 10 µs (100 kHz) | v:19.5; T_L/i/λ/ω:19.13; sin/cos:2.11 | 19,285 (24.40%) | 136 (77.27%) | 0 |
| Controller | 250 µs (4 kHz) | 状态:19.13; sin/cos:2.11; v:19.5 | 7,335 (9.28%) | 0 | 0 |
| Space Vector PWM | 125 µs (8 kHz)/100 ns (10 MHz) | v,V_dc:19.5; 门极/同步:1b | 3,159 (4.00%) | 24 (13.64%) | 0 |
| Measurement System | 100 ns (10 MHz); 积分 125 µs | 原文未单列表 | 5,539 (7.01%) | 16 (9.09%) | 0 |
| Connection System | 顶层互连 | — | 223 (0.28%) | 0 | 1 (8%) |
| AD Interface | 外挂 DAC（正文称 D/A） | — | 154 (0.19%) | 0 | 0 |
| **Total** | **多速率 (80 MHz 源)** | **I/O 24b (步进 0.03125); 内部≤32b** | **38,072 (48.17%)** | **176 (100%)** | **1 (8%)** |

- **原稿微差**：(1) Table VII 称 AD Interface、正文称 D/A interface，未列 RAM 占用 `[pdf:p9]`；(2) 死区未入 Table I，Fig. 20 记 t_d(off)+t_f（700 ns），且 I_out>0 续流压降在 Sec. II-A 记 −V_dsat 而 Fig. 19 正文记 V_dsat `[pdf:p3]` `[pdf:p9]`；(3) Sec. III-B/Table IV 由电机除法产 2.11 格式 sinθ_r/cosθ_r，Sec. VII-A 举例称控制器用 LUT 产 2.11 sin(·)（+1.99951171875 至 −2.0，步进 0.00048828125） `[pdf:p5]` `[pdf:p9]`；(4) 实测 Fig. 23（T_e:400 N·m/div, I_dc:150 A/div）与离线 Fig. 24（450 N·m/div, 100 A/div）标尺不同；Fig. 25–26（10 s）事件顺次为 t₁,t₂,t₅,t₃,t₄，异于 Fig. 23–24（20 s）及正文的 t₁–t₅ `[pdf:p11–p12]`。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 资产 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 标题、摘要、Sec. I | 动机、三类模型局限、12.5 ns VSC 定位 | 核元数据与问题定义 |
| [pdf:p2] | Sec. I–II-A、Eq. (1)、Fig. 1–3 | FPGA 背景、IGBT 线性化、测试电路与开通时序 | 查导通近似与 t_d(on)/t_r |
| [pdf:p3] | Sec. II-A/B、Table I、Fig. 4–7 | 关断时序、CM100DU-24F 表、理想开关、单桥臂 | 核 IGBT 参数与状态逻辑 |
| [pdf:p4] | Sec. II-B/III-A、Table II、Fig. 8–9、Eq. (2)–(5) | 单桥臂状态机、系统总图、VSC 位宽、电机方程 | 查 VSC 数据流与状态矩阵 |
| [pdf:p5] | Sec. III–IV-A、Table III–IV、Fig. 10、Eq. (6)–(11) | 梯形离散、电机硬件图、磁链公式、50 HP 参数 | 核 10 µs 架构与电机铭牌 |
| [pdf:p6] | Sec. IV–V-A、Table V、Fig. 11–12、Eq. (12)–(17) | 直接 FOC、抗饱和 PI、耦合方程、控制器位宽 | 查 5 路 PI、无观测器与 Eq.12 |
| [pdf:p7] | Sec. V–VI、Fig. 13–15、Eq. (18) | 空间矢量、SVPWM 波形与时长式、10 MHz 硬件图 | 核排序/反排序 SVPWM |
| [pdf:p8] | Sec. VI–VII、Table VI、Fig. 16–17、Eq. (19)–(20) | SVPWM 位宽、同步积分、Stratix 板实拍与框图 | 查无相移积分与 AD5380 |
| [pdf:p9] | Sec. VII–VIII-A、Table VII、Fig. 18 | 分模块资源表、多速率时序、位宽与开关解读 | 核 48.17% LE/100% DSP |
| [pdf:p10] | Sec. VIII-B、Fig. 19–22 | 单桥臂开关实拍（200 ns/div）、60 Hz 稳态与 FFT | 看死区斜坡与 8/16 kHz 边带 |
| [pdf:p11] | Sec. VIII-C、Fig. 23–26 | 暂态实测（Fig. 23/25）与离线仿真（Fig. 24/26） | 核动态一致、标尺与事件序 |
| [pdf:p12] | Sec. VIII-C、IX、Refs [1]–[20]、简介 | 结论、PC 集群/FACTS/HVDC 展望、20 篇引文 | 追引文（[3]/[9]/[20]） |
