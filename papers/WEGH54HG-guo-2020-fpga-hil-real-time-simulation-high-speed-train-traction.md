# FPGA-based hardware-in-the-loop real-time simulation implementation for high-speed train electrical traction system

**作者**：Xizheng Guo, Yiguo Tang, Mingkang Wu, Ziyu Zhang, Jiaqi Yuan
**出处**：IET Electric Power Applications, Vol. 14, Iss. 5, pp. 850–858
**年份**：2020
**DOI**：10.1049/iet-epa.2019.0655
**Zotero key**：WEGH54HG
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高速列车电牵引系统含异步电机牵引子系统与 AC 380 V/50 Hz 辅助供电系统；TCU/ACU 研发早期直接在实物大功率系统验证成本与风险高，且故障与极限工况难以开展 [pdf:p1 Sec. 1]。传统纯 CPU HIL 仿真步长多为 40–100 μs，单步长内多次 PWM 开关动作会引发误差 [pdf:p1 Sec. 1]。在 FPGA 上建模 PEC 时，状态空间法随开关数呈指数拓扑膨胀，压控电流源法需迭代求解；伴随离散电路（ADC）法虽保持定常系统矩阵，但开关切换引入虚拟暂态与额外损耗，且最优开关导纳 $G_S$ 传统上依赖低效试错法 [pdf:p1 Sec. 1]。

### 方法机制
1. **双仿真机双步长 HIL 架构**：基于两台 dSPACE 仿真机将全系统分为牵引传动（Master）、辅助变流器（Slave）及牵引变压器与启动时序逻辑（Slave_D）[pdf:p2 Fig. 2b, Sec. 2]。Simulator 1 多核 CPU 运行 Master 与 Slave_D，Simulator 2 运行 Slave，两机经 1.25 Gbit/s 光纤接口（Fig. 3 标示 GigaLink/GL2）互联 [pdf:p2 Sec. 2]、[pdf:p3 Fig. 3]。慢动态（启动逻辑、电机运动方程、低频变压器）在 DS1006 CPU 板以 $h_1 = 60\,\mu\text{s}$ 求解，PEC 快动态在 DS5203 FPGA 板以固定步长 $h_2 = 100\,\text{ns}$ 求解，双时间尺度经 PHS BUS 交互 [pdf:p2 Sec. 2]、[pdf:p3 Fig. 3–4]。
2. **改进 ADC 状态机与最小损耗 $G_S$ 解析寻优**：后向欧拉法将开关导通等效为小电感 $L$、关断等效为串联阻尼 $R$ 的小电容 $C$，统一为定常导纳 $G_S$ 并联历史电流源 $j_S$，由 MNA 形成定常矩阵 $\boldsymbol{H}$ 并预存 $\boldsymbol{H}^{-1}$ [pdf:p3 Eq. (1)–(3), Fig. 5]。针对含反并联二极管 IGBT 提出三态转换状态机（OFF / ON Forward / ON Backward）[pdf:p3 Fig. 6]。通过统计开关切换丢弃的电容/电感储能构建虚拟开关损耗 $E_{\text{loss}}(G_S)$，令 $\mathrm{d}E_{\text{loss}}/\mathrm{d}G_S=0$ 解析导出 $G_S = i_{\text{load,RMS}}/V_{\text{dc}}$，按工作点预计算免除试错 [pdf:p3–p4 Eq. (4)–(19)]。
3. **无仿真延迟储能解耦建模**：在单端口网络互联电感 $L$ 或电容 $C$ 处用前向欧拉法解耦全系统，以辅助变流器为例拆为 5 个子系统（半桥、ZCS DC–DC、三相逆变器、LC 滤波、异步电机），矩阵维数降至 4×4、9×9、6×6、3×3；各子系统内加减、移位与逻辑选择单时钟周期完成，作者声称避免了仿真延迟 [pdf:p4–p6 Eq. (20)–(25), Fig. 10–13]。
4. **定点标幺化与 VHLS 实现**：先定 $V_{\text{base}}, I_{\text{base}}$ 标幺化并预计算系统矩阵，再选定点数 Q 格式，经 Vivado HLS（VHLS）由 C/C++ 自动综合流水线/并行 RTL 并封装 IP 导入 dSPACE [pdf:p5–p6 Sec. 4, Fig. 14]。

### 精确边界条件
- **已验证范围**：① MATLAB/SPS（ODE4, 100 ns）离线基准对比：扫描 $G_S \in [0.1, 1]$ 验证最小损耗点与 A 相电流相对误差 [pdf:p4 Fig. 8–9]；② 真实 TCU/ACU 接入双机 dSPACE 闭环实测与实验波形对比，覆盖双 4QC 空载启动、交错移相谐波抵消、满载 $i_{s1}$、牵引电机中心 60° 同步 PWM（$N=5 \to 3 \to$ 方波）切换电流与磁链轨迹、辅助 ZCS DC–DC 原边波形与负载阶跃 [pdf:p6–p8 Fig. 15–21]。
- **显式前置条件**：① 最优 $G_S$ 解析式假设通断次数相等且通断稳态满足 $i_{\text{sw}}=i_{\text{load}}, v_{\text{sw}}=V_{\text{dc}}$ [pdf:p4 Eq. (17)–(18)]；② 定常矩阵 $\boldsymbol{H}^{-1}$ 预存依赖全网固定 $G_S$ [pdf:p3 Sec. 3.1]；③ 未计入功率二极管反向恢复特性，导致辅助 DC–DC 实验与仿真细节略异 [pdf:p7 Sec. 4, Fig. 20]。
- **本文未涵盖或未报告**：① 未报告定点数位宽/Q 格式、FPGA 时钟频率、时序裕量与单步长实测周期数 [pdf:p5–p6 Sec. 4]；② 未给出牵引子系统完整 MNA 矩阵与最优 $G_S$ 值 [pdf:p4–p5]；③ HIL 与实验对标仅目视比对，未报定量误差指标 [pdf:p6–p8 Fig. 17–20]；④ 未展示故障/极限保护工况 HIL 波形 [pdf:p1]、[pdf:p6–p8]；⑤ 未解释辅助 DC–DC 输入电压正文 3600 V 与 Table 2 所列 1800 V 的串联/单模块换算关系 [pdf:p2]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿印刷注记
1. **ADC 伴随电路与 MNA** [pdf:p3 Eq. (1)–(3)]：$G_S=(R+h/C)^{-1}=h/L$；导通时 $j_S^{n+1}=-i_S^n$，关断时 $j_S^{n+1}=G_S(v_S^n-Ri_S^n)$；系统方程 $\boldsymbol{H}\boldsymbol{x}^{n+1}=\boldsymbol{b}^{n+1}$（$h$ 为步长，$n, n+1$ 为当前与下一步，$\boldsymbol{H}$ 为定常矩阵）。
2. **虚拟损耗与最优 $G_S$** [pdf:p4 Eq. (15)–(16), (18)–(19)]：
   $$E_{\text{loss}}(G_S)=\sum_{j=1}^{m}0.5h[v_{\text{sw}}^n(j)]^2 G_S+\sum_{i=1}^{k}0.5\frac{h}{G_S}[i_{\text{sw}}^n(i)]^2,\quad G_S=\sqrt{\frac{\sum_{i=1}^{k}[i_{\text{sw}}^n(i)]^2}{\sum_{j=1}^{m}[v_{\text{sw}}^n(j)]^2}}=\frac{i_{\text{load,RMS}}}{V_{\text{dc}}}$$
   代入辅助侧参数得 $G_S=i_{\text{dc\_aux}}/u_{\text{dc\_aux}}=0.261\,\text{S}$ [pdf:p4 Eq. (19)]。
3. **解耦与变压器接口** [pdf:p5 Eq. (20)–(21)]：$i_L^{n+1}=i_L^n+(h/L)(v_1^n-v_2^n)$，$v_C^{n+1}=v_C^n+(C/h)(i_2^n+i_3^n)$；$v_{2\text{sec}}^{n+1}=m(v_{11}^{n+1}-v_{12}^{n+1})$，$i_{1\text{pri}}^{n+1}=mi_{22}^n$（$m$ 为变比）。
4. **原稿印刷与符号微差注记**：Eq. (20) 第二式原稿印为 $C/h$（电容前向欧拉常规量纲为 $h/C$）[pdf:p5]；Eq. (5) 印为 $v_{\text{sw1}^n\text{sw1}}=V_{\text{dc}}^n$ [pdf:p3]；Eq. (16) 分母印为 $\mathrm{d}G_s$ [pdf:p4]；Eq. (23) 右端第 2 行印为 $v_{2\text{rec}}^{n+1}$ [pdf:p5]；Fig. 12 下方输入电容源标为 $j_{C1}$、Table 2 滤波电感作 $L_{\text{auc}}$ 而正文 p5 作 $L_{\text{aux}}$ [pdf:p2]、[pdf:p5–p6]。

### 实验与仿真平台配置
- **离线基准**：MATLAB/SPS，`ODE4 (Runge-Kutta)`，步长 100 ns [pdf:p2 Table 2]、[pdf:p4 Sec. 3.2]。
- **HIL 平台**：两台 dSPACE + 真实 TCU/ACU + 信号调理单元 + 示波器 [pdf:p2 Sec. 2]、[pdf:p3 Fig. 3]、[pdf:p7 Fig. 15]。核心板卡：DS1006（AMD 四核 CPU，$h_1=60\,\mu\text{s}$，机间经 GigaLink/GL2 1.25 Gbit/s 光纤互联）、DS5203（Xilinx Virtex-5 FPGA，6 路 DAC + 16 路高分辨 DIO，$h_2=100\,\text{ns}$）、DS4004（继电器/隔离开关 DIO）、DS2401（电阻传感器模拟）、DS2103（Fig. 3 标示模拟输出板），机箱内经 PHS BUS 互联 [pdf:p2 Sec. 2]、[pdf:p3 Fig. 3]。

### 核心量化表

| 类别 | 参数 / 指标 | 数值 / 结果 | 证据页 |
|---|---|---|---|
| **牵引主电路** | 网压 $u_s$ / 副边 $e_{s1}, e_{s2}$ / 直流母线 $u_{\text{dc}}$ | 25 kV (50 Hz) / 1.77 kV / 3.6 kV | [pdf:p2 Table 1] |
| | 支撑电容 $C_{\text{out}}$ / 漏感 $L_s$ / 制动电阻 $R_{\text{EO}}$ | 9 mF / 2.56 mH / 6.5–9 Ω | [pdf:p2 Table 1] |
| | 牵引电机额定功率 $P$ / 4QC 与逆变器开关频率 | 568 kW / 450 Hz | [pdf:p2 Table 1] |
| **辅助变流器** | DC–DC 额定输出 $u_{\text{dc\_aux}}$ / 逆变输出 | 600 V DC / 380 V, 50 Hz AC | [pdf:p2 Table 1, Sec. 2] |
| | 半桥 / 谐振 IGBT 开关频率 / 变比 $m$ | 4 kHz / 8 kHz / 0.6 | [pdf:p2 Table 2] |
| | 输入电压（Table 2） / 漏感 $L_k$ / 谐振电容 $C_a$ | 1800 V（正文 3600 V）/ 1.27 μH / 4.5 μF | [pdf:p2 Table 2, Sec. 2] |
| | $C_1\text{–}C_4$ / $L_o$ / $C_o$ / $L_{\text{auc}}$ | 1200 μF / 1.0 mH / 0.98 mF / 0.21 mH | [pdf:p2 Table 2] |
| **$G_S$ 验证** | 理论最优 / MATLAB 扫描最优 $G_S$（最小损耗） | 0.261 S / 0.2614 S（损耗 0.4561%） | [pdf:p4 Eq. (19), Fig. 8] |
| | 最优 $G_S$ 下逆变器/负载侧 A 相电流相对误差 | 均 ≤1%（优于 $G_S=0.1, 0.5$） | [pdf:p4 Fig. 9, Sec. 3.2] |
| **FPGA 资源** | 牵引板（DS5203 Virtex-5）DSP / Slices / FF | 74% (640) / 78% (14,720) / 61% (58,880) | [pdf:p6 Table 3] |
| | 辅助板（DS5203 Virtex-5）DSP / Slices / FF | 51% (640) / 60% (14,720) / 53% (58,880) | [pdf:p6 Table 3] |
| **HIL 工况** | 4QC 空载启动 $u_{\text{dc}}$ 爬升 / 移相谐波消除 | 2600→3600 V（约 0.7 s）/ 消除 15, 17, 19, 21 次 | [pdf:p6 Sec. 4]、[pdf:p7 Fig. 16] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 页面展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题头、Abstract、Sec. 1、Fig. 1 | 题名/作者/DOI；引言综述 CPU 步长与三类 PEC 建模法；Fig. 1 对比真实系统与 HIL 闭环。 | 核对文献身份与建模法对比陈述。 |
| [pdf:p2] | Sec. 2、Fig. 2、Table 1–2 | Fig. 2a/b 主电路拓扑与三子系统/PWM 路数划分；Table 1–2 牵引与辅助参数；dSPACE 板卡与双步长机制。 | 核对一次接线、子系统接口与 3600 V/1800 V 口径。 |
| [pdf:p3] | Fig. 3–7、Sec. 3.1–3.2、Eq. (1)–(6) | Fig. 3 双机 dSPACE 硬件框图（含 DS2103）；Fig. 4 双步长交互；Fig. 5–7 ADC 等效电路、IGBT 状态机与换流过程。 | 核对板卡分配、IGBT 状态转移与 Eq. (5) 印法。 |
| [pdf:p4] | Sec. 3.2–3.3、Eq. (7)–(19)、Fig. 8–9 | 推导虚拟开关损耗与最优 $G_S$；Fig. 8 损耗曲线光标（0.2614, 0.4561%）；Fig. 9 三组 $G_S$ 对 SPS 相对误差。 | 核对带根号原式 Eq. (16)/(18) 与实图误差曲线。 |
| [pdf:p5] | Sec. 3.3、Eq. (20)–(25)、Fig. 10、Sec. 4 | 前向欧拉解耦（Fig. 10）与辅助变流器 4 块显式 MNA 矩阵；定点标幺化三步法与 VHLS 引入。 | 核对分块矩阵系数及 Eq. (20)/(23) 印刷细节。 |
| [pdf:p6] | Sec. 4、Fig. 11–14、Table 3 | Fig. 11–12 辅助变流器 5 子系统解耦电路；Fig. 13 FPGA 框图；Fig. 14 VHLS 流程；Table 3 Virtex-5 资源表。 | 核对解耦等效电路标号、FPGA 数据流与资源表原貌。 |
| [pdf:p7] | Sec. 4、Fig. 15–18 | Fig. 15 实物 HIL 台架；Fig. 16 4QC 启动/移相/FFT；Fig. 17 满载 $i_{s1}$ 对标；Fig. 18 $N=5\to3\to$ 方波切换 $i_{a1}$ 对标。 | 核对台架实物、谐波频谱与牵引侧波形吻合度。 |
| [pdf:p8] | Fig. 19–21、Sec. 5–7、Ref. [1]–[24] | Fig. 19 定子磁链轨迹；Fig. 20 辅助 DC–DC 原边 $v_{1\text{pri}}/i_{1\text{pri}}$ 示波器实拍对比；Fig. 21 负载变化波形；结论与文献。 | 核对磁链轨迹、ZCS 实拍细节与二极管反向恢复差异。 |
| [pdf:p9] | Sec. 7 续、Ref. [25] | 仅含最后一条参考文献 [25] 及页脚版权信息。 | 仅核对 Ref. [25] 书目时回查。 |
