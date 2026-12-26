# Power Converter Half-bridge Models in the Light of Real-time FPGA Implementation

**作者**：Saif Alsarayreh, Zoltán Sütő
**出处**：2021 IEEE 19th International Power Electronics and Motion Control Conference (PEMC)
**年份**：2021
**DOI**：10.1109/pemc48073.2021.9432622
**Zotero key**：26Y5S6NV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：FPGA 实时 HIL 仿真需权衡精度与资源；物理模型算力过高，开关函数模型在断续导通模式（DCM）易高频振荡 [pdf:p1 Abstract]。本文以两电平半桥（带 R–L 负载与反电动势 $U_{EMF}$）为例，固定步长离线对比三类实时模型的 PWM 与 DCM 特性 [pdf:p1–p2 Sec. I–IV]。
- **方法机制**：
  - **开关函数模型**：按 $G_u,G_l$ 与 $I_{out}$ 方向选通 $U_{out}\in\{U_{dc},0\}$ [pdf:p2 Table II]。基础框图省去 $I_{out}=0$ 判零，仅用 $G_u\lor(\neg G_l\land(I_{out}<0))$ 切换；固定步长避开变步长迭代报错，但在 DCM 呈类 $\Sigma$–$\Delta$ 高频振荡（均值 $U_{EMF}$）并留非零均值三角电流 [pdf:p3 Fig. 4] [pdf:p3 Fig. 5]。
  - **伴随离散电路（ADC）模型**：IGBT–二极管对导通等效 $L_{sw}$、关断等效串联 $R_{sw}$–$C_{sw}$，离散为并联电导与历史电流源 [pdf:p4 Fig. 6]。约束通/断电导相等使 $\mathbf{H}$ 常值离线求逆，在线按状态 $S$ 更新 $J^h$（Simulink 按 [17] 广义框图填基础参数）[pdf:p4 Fig. 8] [pdf:p5 Fig. 9]；另给异电导扩展，预存 $2^N$ 个 $\mathbf{H}^{-1}$ 改善瞬态 [pdf:p6 Fig. 12]。
  - **PI 控制器模型**：沿用 [9]，在开关函数中嵌入动态限幅与自动复位（一阶低通正反馈积分）离散 PI，以 $I_{ref}=0$ 调节 $U_{out}$ [pdf:p6 Sec. IV-C] [pdf:p7 Fig. 14]。PWM 期门极锁限幅于 $U_{dc}$ 或 $0$；DCM 放开至 $[0,U_{dc}]$，控制器退饱和稳至 $U_{EMF}$ 并拉零电流，等效输出端并联串联 $R_{sw}$–$C_{sw}$ [pdf:p7 Fig. 15]。
- **精确边界条件**：
  - **已验证范围**：Matlab/Simulink 双精度离线仿真；单相半桥开环正弦调制（发电工况、单位功率因数、基波电流 50 A），$t=10$ ms 封锁门极入 DCM；PWM 变步长、桥臂与负载固定步长 $\Delta t=50$ ns 经 ZOH 异步采样 [pdf:p2 Sec. IV] [pdf:p3 Fig. 3]。
  - **显式前置条件**：略器件压降且无死区 [pdf:p2–p3 Sec. IV-A]；恒电导 ADC 需 $R_{sw}<1/Y_{sw}$（上限 10 Ω）防 $C_{sw}<0$ 失稳 [pdf:p5 Sec. IV-B]；变电导需存 $2^N$ 个逆矩阵 [pdf:p6 Sec. IV-B]；PI 整定需已知 $L$、略 $\omega_c$ 处 $R$ 相移并取 $T_d=\Delta t$ [pdf:p7 Sec. IV-C]。
  - **本文未涵盖或未报告**：Sec. II 展示 Digilent Zybo（Zynq）+ $\Sigma$–$\Delta$ 滤波 TI C2000 HIL 板及四步流程，但本文仅做第一步离线建模，未报告定点量化、HDL 生成、FPGA 资源（LUT/FF/DSP/BRAM）、主频、延迟及硬件实测 [pdf:p1–p2 Sec. II] [pdf:p8 Sec. V]；未报告变电导 ADC（Fig. 13）参数，未涵盖三相拓扑、实际开关损耗与非线性 [pdf:p6 Fig. 13] [pdf:p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 负载离散 [pdf:p2 Eqs. (1)–(3)]：$U_{out}=RI_{out}+L\,dI_{out}/dt+U_{EMF}$，$I_{out}=I_{out}^h+(\Delta t/L)(U_{out}-U_{EMF}-RI_{out}^h)$。
  - ADC 与状态逻辑 [pdf:p4 Eqs. (4)–(13)] [pdf:p5 Eq. (14)]：$Y_{sw}=\Delta t/L_{sw}=(R_{sw}+\Delta t/C_{sw})^{-1}$，$I=Y_{sw}U+J^h$（$S=1$ 取 $J^h=I^h$，$S=0$ 取 $-Y_{sw}(U^h-R_{sw}I^h)$，对应广义式 $\alpha_{on}=0,\beta_{on}=1,\alpha_{off}=-Y_{sw},\beta_{off}=Y_{sw}R_{sw}$）；$S=G+S^h(I^h<0)+\overline{S}^h(U^h<0)$；Simulink 求解解耦 4 维阵 $\mathbf{H}[U_u,U_l,I_u,I_l]^T=[U_{dc},I_{out},J_u^h,J_l^h]^T$，另给含 $Y_{RL}=\Delta t/L, J_{RL}^h=I_{out}^h(1-Y_{RL}R)$ 的 5 维阵。
  - ADC 的 DCM 谐振 [pdf:p5 Eq. (15)]：$\xi=(R_{sw}/4)\sqrt{2C_{sw}/L}=0.032$，$T_p=2\pi\sqrt{2C_{sw}L}/(1-\xi^2)=44.4\ \mu$s（$T_p$ 分母按原文逐字录出）。
  - PI 整定 [pdf:p7 Eqs. (16)–(20)]：$W_{ol}(s)=K_P(1+1/(sT_I))e^{-sT_d}/(R+sL)$，$\varphi_0=\pi/2-\varphi_m$，$T_c=T_d/(2\varphi_0/3)$，$T_I=T_c/\tan(\varphi_0/3)$，$K_P\cong L/T_c$，$R_{sw}=K_P, T_I=R_{sw}C_{sw}$。
- **公共参数与微差**：Table I 给定 $f_{sw}=2.5$ kHz、$U_{dc}=100$ V、$\widehat{U}_{EMF}=20$ V、$f=50$ Hz、$R=0.1$ Ω、$L=500\ \mu$H、$\Delta t=50$ ns [pdf:p2 Table I]。微差：① Table I 标 $\widehat{U}_{EMF}=20$ V，但 Fig. 5/10/13/16 中 $U_{EMF}$ 围绕 50 V（$U_{dc}/2$）在 30–70 V 变化，正文未明示偏置 [pdf:p3 Fig. 5] [pdf:p7 Fig. 16]；② Fig. 11(a)/(b) 对应正电流近 50 A 上下切瞬态，横轴标 0.009–0.014 ms 与 0.089–0.094 ms，与全局图 10 ms 达 $+50$ A 时标不同，原文未说明 [pdf:p6 Fig. 11]。

| 模型 | 原文参数 | PWM 表现 | DCM（$t>10$ ms）表现 | 代价与限制 | 误差/FPGA |
|---|---|---|---|---|---|
| 开关函数 | 无附加参数 [pdf:p2 Table II] | 理想两电平 [pdf:p3 Fig. 5] | 10.7 ms 起类 $\Sigma$–$\Delta$ 振荡，留非零均值电流 [pdf:p3 Fig. 5] | 最简最快 [pdf:p2 Sec. IV-A] | 未报告 |
| 基础 ADC | $Y_{sw}=0.1$ Ω⁻¹, $L_{sw}=500$ nH, $C_{sw}=50$ nF, $R_{sw}=9$ Ω [pdf:p5 Table III] | 不对称尖峰：二极管换流侧小，IGBT 关断侧大 [pdf:p6 Fig. 11] | 10.8 ms 起弱阻尼振荡（$\xi=0.032, T_p=44.4\ \mu$s）[pdf:p5 Eq. (15)] | 步长耦合、高频虚拟损耗 [pdf:p5 Sec. IV-B] | 未报告 |
| 改进 ADC | 变电导参数未报告 | 改善尖峰 [pdf:p6 Fig. 13] | 明显缩短振荡 [pdf:p6 Fig. 13] | 存 $2^N$ 个 $\mathbf{H}^{-1}$（半桥 4 组）[pdf:p6 Fig. 12] | 未报告 |
| PI 模型 | $K_P=R_{sw}=3.49$ kΩ, $T_I=812$ ns, $T_c=143$ ns, $\varphi_m=\pi/3, T_d=50$ ns, $C_{sw}=233$ pF [pdf:p7 Table IV] | 同开关函数 [pdf:p7 Fig. 16] | 小超调快稳至 $U_{EMF}$，电流控零 [pdf:p7 Fig. 16] | 较 ADC 简；参数难回代恒电导 ADC [pdf:p7 Sec. IV-C] | 未报告 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 图表资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I–II、Fig. 1 | 元数据、背景及 Zybo（Zynq）+ $\Sigma$–$\Delta$ 滤波 C2000 HIL 板实拍 | 核对 DOI 与硬件平台 |
| [pdf:p2] | Sec. II–IV-A、Fig. 2、Eqs. (1)–(3)、Table I–II | 四步流程、半桥图、负载离散式、公共参数与开关表 | 核查电路方向与参数 |
| [pdf:p3] | Sec. IV-A–IV-B、Fig. 3–5 | 异步测试框图（PWM+ZOH+固定步长）、开关函数框图及波形 | 看 DCM 振荡与残留电流 |
| [pdf:p4] | Sec. IV-B、Fig. 6–8、Eqs. (4)–(13) | ADC 等值与半桥电路、4×4/5×5 阵、Eq. (11)（含 $\overline{S}^h$）及框图 | 复现恒电导 ADC 状态机 |
| [pdf:p5] | Sec. IV-B、Eqs. (14)–(15)、Fig. 9–10、Table III | 广义历史源框图、ADC 参数、DCM 波形及 $\xi,T_p$ 式 | 核对参数约束与谐振 |
| [pdf:p6] | Sec. IV-B–IV-C、Fig. 11–13 | PWM 不对称换流波形、4 组 $\mathbf{H}^{-1}$ 改进 ADC 框图及波形 | 查尖峰成因与查表结构 |
| [pdf:p7] | Sec. IV-C、Fig. 14–16、Eqs. (16)–(20)、Table IV | 自动复位限幅 PI 框图、整定式、参数表、等效电路及波形 | 复现 PI 限幅与 DCM 收敛 |
| [pdf:p8] | Sec. V Conclusions、References [1]–[18] | 模型总结、复杂拓扑/损耗/定点化待研及 18 篇文献 | 核实边界与溯源文献 |
