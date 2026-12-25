# Analysis of the aliasing effect caused in hardware-in-the-loop when reading PWM inputs of power converters

**作者**：Elyas Zamiri, Alberto Sanchez, María Sofía Martínez-García, Angel de Castro
**出处**：International Journal of Electrical Power and Energy Systems, Vol. 136, 107678
**年份**：2022
**DOI**：10.1016/j.ijepes.2021.107678
**Zotero key**：28WF29I5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子 HIL 仿真中，控制器与模型硬件与时钟独立，模型按步长 $dt$ 离散采样 PWM（记为 PWMH）导致开关沿时刻丢失；当 $T_{sw}$ 接近 $dt$ 或非同步时，采样引入低于开关频率的混叠次谐波，造成稳态偏置或低频振荡，干扰闭环调试甚至诱发不稳定 [pdf:p1–p2 Sec. 1–2]。
- **方法机制**：
  1. **同步/异步与时域延迟**：定义重复周期数 $N=\mathrm{LCM}(T_{sw},dt)/T_{sw}$ [pdf:p2 Eq. (1)]。文中定 $N<10$ 为同步（产生由 $D$ 与初相决定的直流偏置，上界 $dt/N$），$N>10$ 为异步（均值逼近真值，但现周期 $NT_{sw}$ 次谐波波动）[pdf:p2 Sec. 2] [pdf:p5 Sec. 4]。关断/开通检测延迟 $E_D,E_T\in[0,dt]$ 呈长 $N$ 周期序列，采样周期 $T_{sw,\mathrm{PWMH}}(n)=T_{sw}+E_T(n)-E_T(n-1)$ [pdf:p3 Fig. 1]。
  2. **混叠频谱与小信号耦合**：混叠频率仅由 $T_{sw},dt$ 决定、与拓扑无关；固定二者时 $D$ 仅改幅值 [pdf:p3 Eq. (2)] [pdf:p4 Fig. 2]。PWMH 次谐波乘以无损耗 Boost 小信号 Bode 增益（<1 kHz 高增益）即可预测输出电流/电压误差谱 [pdf:p3 Eqs. (4)–(6)] [pdf:p4–p5 Figs. 3–4]。
  3. **硬件退化与缓解**：实机时钟微差使名义同步退化为大 $N$ 异步振荡，须避开同步；大误差峰仅现于特定 $dt$，除过采样/子周期平均（增复杂度与延迟）外，微调或略增 $dt$ 可降 $N$ 或移出通带抑振 [pdf:p5 Sec. 4] [pdf:p7–p9 Sec. 4–5]。
- **精确边界**：
  - **已验证范围**：无损耗阻性 CCM 开环 Boost（表 B），扫 $D\in[0.4,0.5]$ 及 $dt\in\{150,175,500,525\}$ ns [pdf:p2 Sec. 1] [pdf:p6 Fig. 5] [pdf:p8 Fig. 10]。
  - **前置条件**：默认模型步长等于 PWM 采样周期 $dt$（不等时取小者）[pdf:p2 Sec. 3]；直流源假设无高频谐波 [pdf:p2 Sec. 1]；$N=10$ 归属未定义 [pdf:p2 Sec. 2]。
  - **未涵盖/未报告**：无闭环控制实验（全为定 $D$ 开环稳态）；未测其他拓扑；未报告 ODE 积分法、数据位宽、FPGA 资源（LUT/FF/DSP/BRAM）、信号源型号、DAC 细节及电容电压实测波形；未实测过采样/子周期平均 [pdf:p3 Sec. 3] [pdf:p7–p9 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

**关键公式** [pdf:p2 Eq. (1)] [pdf:p3 Eqs. (2)–(6)]：
$$N=\frac{\mathrm{LCM}(T_{sw},dt)}{T_{sw}},\quad f_{aliasing}=\frac{k}{N\cdot T_{sw}}\ (k=1,2,3,\dots)$$
$$PWM(t)=\frac{1}{2}+\sum_{n=1}^{\infty}\frac{1}{n\pi}\sin\frac{2n\pi}{T_{sw}}t\ (n=1,3,5,\dots)$$
$$\frac{\tilde{i}_l(s)}{\tilde{d}(s)}=\frac{R_O C V_C s+2V_C}{R_O L C s^2+L s+(1-D)^2 R_O},\ \frac{\tilde{v}_c(s)}{\tilde{d}(s)}=\frac{-L V_C s+(1-D)^2 R_O V_C}{(1-D)(R_O L C s^2+L s+(1-D)^2 R_O)},\ V_C=\frac{V_{in}}{1-D}$$

**实验配置**：无损耗 Boost 参数 $L=800\ \mu\text{H}, C=80\ \mu\text{F}, V_{in}=12\text{ V}, R_O=12\ \Omega$，标称 $D=0.4$、电感电流 2.8 A [pdf:p3 Sec. 3] [pdf:p9 Sec. 5]。MATLAB 仿真以同模型 $dt=1$ ns 作无混叠基准（$N=1$），指标为稳态百分比 MAE（$e_i,e_v,e_D$）与去纹波峰峰值振荡 $i_{L,P-P}$ [pdf:p3–p5 Sec. 4] [pdf:p9 Sec. 4]。LabVIEW 部署于 NI myRIO-1900（Zynq-7010，25 ns 时钟），6 周期延迟致最小 $dt=150$ ns，步长取 25 ns 倍数；外接 PWM 源，示波器（截屏 MSO-X 3014A，正文未注）仅显每周期最小电流以去纹波 [pdf:p8–p9 Sec. 4]。

**表 A：最大 PWM 采样误差（Table 1）** [pdf:p2 Table 1]

|T_sw (ns)|dt (ns)|Max error (%)|
|---|---|---|
|10000|150 / 500|1.5% / 5.0%|
|5000|150 / 500|3.0% / 10.0%|

**表 B：4 算例参数、仿真稳态 MAE（%）与 $i_{L,P-P}$ 振荡（Table 2/3/4 原值）** [pdf:p4 Table 2] [pdf:p5 Table 3] [pdf:p9 Table 4]

|Case|T_sw|dt|N|f_alias(Hz)|Type|D|e_i|e_v|e_D|Sim.|Exp.|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1|10000|150|3|33333|Syn|0.410|0.0375|0.0082|0.5278|≃0 mA|85 mA|
|1|10000|150|3|33333|Syn|0.411|1.3503|0.6893|0.5244|≃0 mA|160 mA|
|2|10001|150|150|666.6|Asyn|0.400|0.0588|0.0133|0.4049|4 mA|10 mA|
|2|10001|150|150|666.6|Asyn|0.403|0.1511|0.0329|0.2395|12 mA|20 mA|
|3|10001|500|500|199.98|Asyn|0.400|0.1151|0.0324|0.0034|10 mA|30 mA|
|3|10001|500|500|199.98|Asyn|0.416|12.5076|4.6137|2.1717|1.5 A|1.4 A|
|4|9901|150|150|673.3|Asyn|0.409|0.7000|0.0161|0.0229|6 mA|10 mA|
|4|9901|150|150|673.3|Asyn|0.400|1.8610|0.5428|0.7221|175 mA|190 mA|

*注：$T_{sw},dt$ 单位 ns，两行 $D$ 对应原表 $D_1,D_2$。仿真 $dt$ 500→525 ns 误差降约 20 倍；实测（Fig. 10）150→175 ns（$T_{sw}=10000$ ns, $D=0.411$）与 500→525 ns（$T_{sw}=10001$ ns, $D=0.416$）显著抑振，调后精确值未单列 [pdf:p8–p9 Sec. 4]。*

**原稿口径注记**：① 卷期印 Vol. 136 (2022) 107678，页脚标在线发表 2021-11-19、© 2021 及 2021 DOI [pdf:p1]；② 正文称 PWM 为偶信号，而 Eq. (3) 实印仅含正弦项的 50% 占空比展开且系数为 $1/(n\pi)$（未含 $D$）[pdf:p3 Eq. (3)]；③ Sec. 1 称参考为 Simulink，Sec. 4 仅称 MATLAB 1 ns 模型 [pdf:p2 Sec. 1] [pdf:p3 Sec. 4]；④ Fig. 5 横轴标 40–50 未注 %（正文 0.4–0.5）[pdf:p4 Sec. 4] [pdf:p6 Fig. 5]；⑤ Fig. 4(d) 左侧 $D=0.409$ 纵轴顶刻度印 $10^2$（余 7 图为 $10^0$）[pdf:p5 Fig. 4]；⑥ Fig. 8 正文称红点为 $D\in[0.4,0.46]$ 步长 0.02，图面每列散点远超 4 点且纵轴 iL,error 未标 % [pdf:p7 Fig. 8] [pdf:p8 Sec. 4]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看场景|
|---|---|---|---|
|[pdf:p1]|Title/Abs/Sec. 1|题名、作者、DOI、日期、摘要与背景|核对题录与定位|
|[pdf:p2]|Sec. 1–3/Tab. 1/Eq. (1)|Typhoon 案例、Table 1、同步/异步判据|核对 $N$ 与 Table 1|
|[pdf:p3]|Fig. 1/Eqs. (2)–(6)|PWMH 时序图、混叠与 Boost 模型|核对 $E_D,E_T$ 与公式|
|[pdf:p4]|Tab. 2/Figs. 2–3|4 算例表、PWMH 频谱、Boost Bode 图|核对通带与谱峰|
|[pdf:p5]|Fig. 4/Tab. 3|电感电流频谱、Table 3、偏置算例|核对 Fig. 4(d) 与表 3|
|[pdf:p6]|Figs. 5–6|$D$ 扫 MAE 曲线、MATLAB 波形|比对偏置与振荡|
|[pdf:p7]|Figs. 7–8/Sec. 4|误差频谱、MAE 随 $dt$ 点云包络|核对误差峰与 $dt$ 峰|
|[pdf:p8]|Figs. 9–10/Sec. 4|myRIO 4 算例与微调 $dt$ 示波器图|核对量程与实测振荡|
|[pdf:p9]|Tab. 4/Sec. 5/Refs 1–8|$i_{L,P-P}$ 对照表、建议与结论|核对 Table 4 与结论|
|[pdf:p10]|Refs 9–42|其余参考文献（ODE/过采样/混叠）|追踪过采样文献|
