# An FPGA-accelerated multi-level AI-integrated simulation framework for multi-time domain power systems with high penetration of power converters

**作者**：Chen Liu, Peng Su, Hao Bai, Xizheng Guo, Alber Filbà Martínez, Jose Luis Dominguez Garcia
**出处**：Energy and AI (Vol. 21, 100574)
**年份**：2025
**DOI**：10.1016/j.egyai.2025.100574
**Zotero key**：L4X5PMZV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：21 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高比例新能源与变流器使微电网具多物理场（电/热/气/机械）耦合与多时间尺度并存（微秒开关、毫秒机电、分钟至天热/气/调度）[pdf:p2–p3 Sec. 1–2.1, Fig. 1]。传统 EMT 维数高、混合仿真接口重，且 AI 缺统一端口规范 [pdf:p2–p4 Sec. 1–2.1]。

**方法机制**：
1. **统一能量流代理**：以热力学强度量（IQ：电压/转速/温度）与广延量（EQ：电流/转矩/熵）按欧拉齐次定理将跨域功率表为 $IQ_i EQ_i$ [pdf:p4–p5 Eq. (1)–(4)]。元件分能量源、转换、分配、储能、负荷五类，端口前向传 $(P_{out},IQ_{out})$、反向传 $(P_{rsp}/P_{req},EQ_{out}/EQ_{in})$ [pdf:p5–p6 Fig. 4, Table 1]；设无功近零建有功代理，含限幅、一阶延时、纹波、查表损耗与状态区 [pdf:p7–p9 Fig. 5, Eq. (5)–(28)]。
2. **AI 接入**：MATLAB 训练网络经 Simulink `predict` 按统一端口嵌入：① 状态求解器（电池 SOC/SOH）；② 输出预测器（风/光出力）[pdf:p9–p10 Fig. 6] [pdf:p13 Sec. 5.2]。
3. **五层与两级 FPGA**：调度/能量管理/系统响应/设备控制/元件响应映射为两级 [pdf:p9–p11 Fig. 7–8, Table 2]：Level 1 代理（前 3 层，PC/FPGA 超实时解稳态）；Level 2 EMT（后 2 层，System Generator + Vivado 上板解开关暂态）。含 Mode A（共享时钟紧耦合，$\Delta t_{sys}=n\Delta t_{EMT}$）与 Mode B（离线剖面回放 EMT）[pdf:p11–p12 Fig. 9]。

**验证范围与未报告边界**：
- **已验证**：① 750 V 微电网 5 s 系统级仿真（BP 预测 PV、恒功率/泵负载、电池、松弛母线），对比 Simulink 与代理模型在 CPU/FPGA 耗时与曲线 [pdf:p12–p16 Fig. 11–20, Table 3]；② 单个 750 V/380 V 逆变器–LC–PMSM 泵负载 5 ns 步长 FPGA 超实时运行与示波器实测 [pdf:p16–p18 Fig. 21–24]。
- **未报告项**：① FPGA 资源（LUT/FF/DSP/BRAM）、主频、流水线、定/浮点位宽及 ODE 离散化格式；② 两级独立演示，未报 Mode A 双向闭环或 HIL/PHIL 实测；③ 未报 BP（RMSE/MAE/$R^2$、集划分）、代理对 Simulink 及 FPGA 对参考解的定量误差；④ Table 3 未报 FPGA 代理步长、波形、加速比公式及 BP 是否上板；⑤ Sec. 5.2 正文提燃料电池但图/曲线/附录均无此支路；Fig. 22–24 未报 DAC 缩放系数与超实时倍率。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 广义能量势：$dU'=\sum_{i=1}^N IQ_i\,dEQ_i$，$U'=\sum_{i=1}^N IQ_i EQ_i$，$IQ_i=\partial U'/\partial EQ_i$ [pdf:p4–p5 Eq. (1)–(4)]。
- 通用代理：$P_{out}=f_1(\cdot)$（发电机例 $\min(P_{in},P_{rsp},P_{limit})/(\tau s+1)$ [pdf:p8 Eq. (15)]）、含谐波 $f$ 的 $IQ_{out}=f_2(\cdot)$、查表损耗 $P_{loss}=f_3(\cdot)$、$P_{req}=f_4(\cdot)$、$EQ_{in}=f_5(\cdot)$；分配权重 $\sum K_i=1$ [pdf:p7–p9 Eq. (5)–(28)]。
- 系统级（Appendix A）：PV/DC-DC 含 $1/(T_c s+1)$ 与查表损耗 [pdf:p18 Eq. (A-1)–(A-8)]；分配器 $P_{req2}=P_{rsp1}+P_{rsp2}-P_{in1}-P_{batt}$、$V_{out1}=V_{out2}=(V_{in1}+V_{in2}+V_{batt})/3$；电池一阶 RC $V_{out}=E_m-I_{batt}R_0-V_1$ 与安时 SOC；恒功率负载 $I_{req}=P_{load}/V_{bus}$ [pdf:p19 Eq. (A-9)–(A-18)]。
- 元件级 EMT（Appendix B）：开关函数 $S_k\in\{0,1\}$ 映相电压；LC 滤波 $L\dot{I}_k=U_k-R_L I_k-U_{ck}$、$C\dot{U}_{ck}=I_k-I_{Lk}$；Park 变换与 $dq$ 轴 PMSM 及 $T_e=1.5P[\lambda_{pm}I_q+(L_d-L_q)I_d I_q]$ [pdf:p19–p20 Eq. (B-1)–(B-9)]。

**平台与参数** [pdf:p12–p14 Sec. 5.1–5.2, Fig. 10] [pdf:p16–p17 Sec. 5.3, Table 4]：
- **硬件**：MECHREVO PC（i7-12650H）；黑金 AX7325B（Xilinx XC7K325T-2FFG900I，System Generator + Vivado）；黑金 AN9767 双通道 14-bit DAC（AD9767，125 MSPS）接示波器。
- **系统级**：750 V 母线；4 层 BP（10-10-10-1：1 S 型+2 线性隐层+线性输出），两周 15 min 实测（1344 点）训练。工况：PV ~41.5 kW（图 17–20 约 60 V/55 A），柴油机 0 kW，恒功率 20 kW（~26.7 A），泵 11.5 kW（正文 ~13.3 A），240 V 电池充电 ~-9.6 kW（~-12.8 A）；4.6 s 充满后归零、压降至 ~200 V，松弛母线吸收 ~-9.6 kW（~-12.8 A）。
- **元件级（Table 4）**：$U_{dc}=750$ V、线电压 380 V；$L=1\ \mu$H、$C=1$ mF、$R_L=0.5\ \Omega$、基频 50 Hz、载波 1650 Hz；PMSM 磁链 0.2194 Wb（表印 `Fulx`）、$P=4$、$L_d=L_q=4.5$ mH、$R_s=0.0285\ \Omega$、$\omega_m=2000$ rad/s。

**核心量化结果（Table 3 耗时与元件级实测）**：

| 层级与硬件 | 模型 / 对象 | 步长/时长 | 耗时 | 原文 Speedup / 实测特征 | 定位 |
|---|---|---|---|---|---|
| 系统级 · CPU | 传统 Simulink | 5 $\mu$s / 5 s | 151.9214 s | 0.0329（含 0–0.2 s 波动与纹波） | [pdf:p14–p16 Table 3, Fig. 15/17/19] |
| 系统级 · CPU | 统一能量流代理 | 5 $\mu$s / 5 s | 0.93977 s | 5.5556（平滑，4.6 s 切换吻合） | [pdf:p14–p16 Table 3, Fig. 16/18/20] |
| 系统级 · FPGA | 统一能量流代理 | 未报 / 5 s | 1 ms | 500（表原值；口径/资源未报） | [pdf:p16 Table 3] |
| 元件级 · FPGA+DAC | 逆变器–LC–PMSM | 5 ns / 连续 | 超实时 | 1 V/div 采 $U_{ab}/U_{bc},I_A/I_B,U_{ca}/U_{cb},I_{La}/I_{Lb},U_{ca}/\theta$（50 $\mu$s/div）与 $T_e/i_q$（20 $\mu$s/div）；资源/误差未报 | [pdf:p16–p18 Fig. 21–24] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 内容与回查场景 |
|---|---|---|
| [pdf:p1] | 首页、Highlights、Graphical Abstract | 作者/期刊信息与图形摘要 |
| [pdf:p2–p3] | Abstract、Sec. 1–2.1、Fig. 1 | 综述与多物理场/多时间尺度映射 |
| [pdf:p4–p5] | Sec. 2.1–2.3、Eq. (1)–(4)、Fig. 2–3 | 挑战/对策、IQ/EQ 分解与微电网能量流 |
| [pdf:p6] | Sec. 2.3–2.4、Fig. 4(a)–(h)、Table 1 | 五类元件端口（含 Fig. 4h）与分类表 |
| [pdf:p7] | Sec. 3.1–3.2.2、Fig. 5、Eq. (5)–(9a) | 通用代理框图与能量源方程 |
| [pdf:p8–p9] | Sec. 3.2.2–3.3、Sec. 4.1、Eq. (10)–(28) | 转换/分配/储能/负荷方程、AI 与两级分工 |
| [pdf:p10] | Sec. 4.1–4.2、Fig. 6–7 | 电池/风电 AI 框图与五层架构图 |
| [pdf:p11] | Sec. 4.2、Table 2、Fig. 8 | Mode A/B、两级 I/O 表与 FPGA 平台图 |
| [pdf:p12] | Sec. 5.1–5.2、Fig. 9–10 | 同步流、硬件实拍与 System Generator 链 |
| [pdf:p13] | Sec. 5.2、Fig. 11 | 750 V 微电网拓扑、BP 与 5 s 工况 |
| [pdf:p14–p15] | Sec. 5.2、Fig. 12–18 | 能量流、BP 曲线、TEST BENCH 与功率/电压 |
| [pdf:p16] | Sec. 5.3、Sec. 6、Fig. 19–20、Table 3 | 电流对比、元件级说明与 Table 3 原表 |
| [pdf:p17] | Sec. 6、Fig. 21–23、Table 4 | 逆变器–LC–PMSM 电路、参数与示波器图 |
| [pdf:p18] | Fig. 24、Appendix A、Eq. (A-1)–(A-8) | $U_{ca}/\theta$、$T_e/i_q$ 波形与 PV/DC-DC 方程 |
| [pdf:p19–p21] | Appendix A–B、Eq. (A-9)–(B-9)、Refs [1]–[23] | 其余系统/EMT 方程与全部参考文献 |
