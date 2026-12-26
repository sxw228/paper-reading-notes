# VSC Converter Real-time Simulation Modeling Method Research and FPGA Implementation

**作者**：Xinran Fan, Sijia Liu, Chengdong Jiang, Siyang An, Jin Liu
**出处**：2023 Panda Forum on Power and Energy (PandaFPE)
**年份**：2023
**DOI**：10.1109/pandafpe57779.2023.10140437
**Zotero key**：K35MHEVT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模电力电子接入使电磁暂态（EMT）实时仿真面临两类瓶颈：逐开关事件插值计算量大，且 VSC 每次开关切换均改变拓扑、须重构并求逆导纳矩阵；常用恒导纳 L/C 开关在参数不当时易引入暂态误差与虚拟损耗，且常须修正原物理模型以满足恒导纳格式 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **诺顿离散与开关**：梯形积分将 $L,C$ 离散为 $R_{eq}\parallel I_h(t)$ 诺顿支路 [pdf:p2 Fig. 2]；忽略开关暂态，以二值电阻（$R_{\text{on}}=0.005\ \Omega, R_{\text{off}}=1\text{e}6\ \Omega$）规避虚拟损耗 [pdf:p2 Sec. II-A] [pdf:p3 Fig. 3]。
2. **等效插值与解耦**：据上下桥臂互补导通近似由 IGBT 触发信号定态，为三相两电平 VSC 预存 8 状态矩阵，省去在线插值与矩阵重构；同节另据稳态三相对称与直流电压稳定假设将三相解耦为三个 2 状态单相系统，由开环 SPWM 驱动 [pdf:p1 Abstract] [pdf:p3 Sec. II-B]。
3. **预求逆与步进**：离线求逆存 $G^{-1}$，以 $u=G^{-1}i$ 代 $Gu=i$，复杂度由 $O(n^3)$ 降至 $O(n^2)$（举 $n>300$）；单步按触发选 $G^{-1}$ → 依 Eq. (1) 更新历史电流源 → 算节点注入电流 → 依 Eq. (3) 求节点电压 → 算支路量推进下步 [pdf:p3 Sec. II-B]。
4. **CPU+FPGA 平台**：上位机经 1000 Mbps 光纤 TCP/IP 连嵌入式 CPU（波形显存、在线调参/控联络线）；CPU 经 PCIe 发调制波并缓存回传量；FPGA 承担 >1 kHz PWM 与电路求解，经 D/A 与 I/O 接示波器或可选外部控制器（HIL 架构）[pdf:p4 Sec. III] [pdf:p4 Fig. 6]。

### 精确边界条件
- **已验证范围**：三相两电平 VSC 稳态开环工况（$10\ \mu\text{s}$ 步长、$2\ \text{kHz}$ 载波、$0.8$ 调制比）[pdf:p2 Sec. II] [pdf:p4 Table I]；FPGA 与 PSCAD 稳态电压对比、RIGOL 示波器实拍及 8 状态与 64 状态资源对比 [pdf:p4–p5 Sec. IV]。
- **显式前置条件**：忽略开关暂态（线性 $R_{\text{on}}/R_{\text{off}}$）；上下桥臂严格互补且仅受 IGBT 触发控制；单相解耦依赖稳态三相对称与直流电压稳定假设，采用开环 SPWM [pdf:p2–p3 Sec. II]。
- **本文未涵盖或未报告**：未验证暂态/故障、闭环控制及外接控制器 HIL 实测（Fig. 6 外部控制器标为可选）[pdf:p2 Sec. II] [pdf:p4 Fig. 6]；未报告具体 FPGA 型号、主频、定/浮点格式、单步延迟及绝对资源数（Table II 仅列占比）[pdf:p4–p5 Sec. IV]；未报告 PSCAD 版本、离线步长与开关设置，未给交流电压定量误差及直流 1% 误差定义式 [pdf:p4–p5 Sec. IV-A]；未单列交流基波频率、Table I 中 400 V/40 mF 口径及 Fig. 11 量程刻度 [pdf:p4 Table I] [pdf:p5 Fig. 11]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与实验配置
- **梯形积分诺顿等效（步长 $\Delta t$）**[pdf:p2 Eq. (1)]：
  $$R_{eqL}=\frac{2L}{\Delta t},\ I_{L\_his}(t-\Delta t)=I_{L\_his}(t-2\Delta t)+\frac{2}{R_{eqL}}u(t-\Delta t)$$
  $$R_{eqC}=\frac{\Delta t}{2C},\ I_{C\_his}(t-\Delta t)=-I_{C\_his}(t-2\Delta t)-\frac{2}{R_{eqC}}u(t-\Delta t)$$
- **节点求解与开关参数**：$Gu=i \to u=G^{-1}i$（$G$ 为导纳矩阵，$u,i$ 为节点电压/注入电流向量）[pdf:p3 Eq. (2)–(3)]；$R_{\text{on}}=0.005\ \Omega$、$R_{\text{off}}=1\text{e}6\ \Omega$ [pdf:p2 Sec. II-A]。
- **实现与基线**：Verilog HDL + Vivado 2018.3 + Xilinx Kintex UltraScale FPGA + RIGOL 示波器；精度基线为同参数 PSCAD 离线仿真，资源基线为三相两电平 VSC 全组合 `64 states` 预存模型 [pdf:p4–p5 Sec. IV]。

### 系统参数（Table I）[pdf:p4 Table I]

| 原文参数项 | 数值 | 口径备注 |
|---|---|---|
| AC power supply | 400 V | 未单列线/相及有效值/峰值 |
| AC resistance / inductance measurement | 0.2 Ω / 50 mH | 原文字面写法（交流侧阻感） |
| DC side capacitance / resistance measurement | 40 mF / 50 Ω | 未单列 $C_1,C_2$ 单只或总值 |
| Modulation ratio / Carrier frequency / Step | 0.8 / 2 kHz / 10 μs | 步长原文写作 `10 us` |

### 资源占用与稳态精度（Table II & Sec. IV-A）[pdf:p5 Sec. IV-A–B] [pdf:p5 Table II]

| 方案 | LUTRAM | LUT | BRAM | DSP | 稳态精度（vs. PSCAD） |
|---|---|---|---|---|---|
| Equivalent interpolation（8 状态） | 4.63% | 6.92% | 10.3% | 1.77% | 交流节点电压几乎一致（未给定量误差）；直流相对误差 < 1% |
| 64 states（未简化基线） | 6.37% | 8.78% | 10.3% | 1.77% | 原文未单列波形对比 |

### 原稿表述与印刷细节注记
- **术语与模型口径**：摘要写 `inverse of the derivative matrix`，正文统一写 `admittance/conductance matrix` [pdf:p1 Abstract] [pdf:p2 Sec. I] [pdf:p3 Sec. II-B]；Sec. II-B 与 Fig. 5 描述三相 8 状态模型（Table II 对比 8 与 64 状态），同节另引入单相 2 状态解耦（Fig. 4），Sec. IV-A 亦述对比单相节点与直流电压 [pdf:p3 Sec. II-B] [pdf:p4 Sec. IV-A] [pdf:p5 Table II]。
- **图表印刷细节**：Table I 数值列头印为 `Subhead` [pdf:p4 Table I]；Fig. 7 图例 `FPGA` 印为 `FPFA` [pdf:p4 Fig. 7]；Fig. 7–10 横轴标 `time/us`，交流单周期跨 2000 刻度 [pdf:p4–p5 Fig. 7–10]；Fig. 1 与 Fig. 5 桥臂中点与电源复用 $V_a,V_b,V_c$，Fig. 4 未绘 $R_{\text{Load}}$ [pdf:p2 Fig. 1] [pdf:p3 Fig. 4–5]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 展示内容与关键证据 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Abstract、Sec. I | 题名、华北电力大学五位作者、2023 PandaFPE 出处与 DOI；插值、导纳重构及恒导纳虚拟损耗背景 | 核对元数据及摘要 `derivative matrix` 原词 |
| [pdf:p2] | Sec. I 续、Sec. II、Fig. 1–2、Eq. (1) | 三相两电平 VSC 拓扑（$C_1,C_2,R_{\text{Load}}$）、诺顿离散图、Eq. (1)、$R_{\text{on}}/R_{\text{off}}$ 与稳态声明 | 核对 Eq. (1) 精确符号（文本错位）及 Fig. 1 |
| [pdf:p3] | Fig. 3–5、Sec. II-B、Eq. (2)–(3) | 二值电阻开关、单相两状态解耦电路、$Gu=i$/$u=G^{-1}i$、三相 VSC 等效电路与单步流程 | 核对 Fig. 4/Fig. 5 差异及单步计算顺序 |
| [pdf:p4] | Sec. III–IV、Fig. 6–7、Table I | CPU+FPGA+上位机框图（光纤、PCIe、D/A、I/O、可选外部控制器）、Table I 与 A 相波形（`FPFA`） | 核对 Fig. 6 接口、Table I 字面及 Fig. 7 |
| [pdf:p5] | Fig. 8–11、Sec. IV-B、Table II、Conclusion | 交流阻感间/出口/直流对比图（含放大窗）、直流 `< 1%`、RIGOL 示波器实拍、Table II 与结论 | 查验 Fig. 8–10 放大窗、Fig. 11 与 Table II |
| [pdf:p6] | References [6]–[14]、通讯作者脚注 | 文献 [6]–[14]（Dommel、Hui 恒导纳及国内小步长仿真文献）与 Jin Liu 简介 | 追溯建模引用来源及作者信息 |
