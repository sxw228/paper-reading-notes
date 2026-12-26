# A Discrete Small-Step Synthesis Real-Time Simulation Method for Power Converters

**作者**：Zirun Li, Jin Xu, Keyou Wang, Guojie Li, Pan Wu
**出处**：IEEE Transactions on Industrial Electronics, Vol. 69, No. 4, pp. 3667–3676
**年份**：2022
**DOI**：10.1109/tie.2021.3076702
**Zotero key**：G8FRSHQ9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
实时 EMT 仿真以 $L/C$ 定导纳开关模型（导通 $L_s$、关断 $C_s$）避免导纳矩阵重构，但切换后存在持续 10–20 个建模步长的充放电暂态，引发严重虚拟功率损耗且随开关数与频率倍增 [pdf:p1 Sec. I]、[pdf:p3 Sec. III-A]。既有参数优化、广义伴随离散电路与重初始化存在两项约束：最优导纳依赖拓扑与工况须重整定；缩步长受实时硬件步长限制 [pdf:p1–p2 Sec. I]。本质是极小 $L_s/C_s$ 加剧刚性，引发数值稳定与实时效率冲突 [pdf:p2 Sec. I]。

### 方法机制
1. **并行离散状态空间**：将串行节点分析重构为以历史电流 $I_h$ 为状态、诺顿注入电流 $I_s$ 为输入的两并行子任务（历史电流更新与电压/电流输出并行）[pdf:p2–p3 Sec. II]。
2. **离散小步长综合（SSS）**：借鉴运载火箭刚性仿真，采用“纳秒建模 + 微秒仿真” [pdf:p2 Sec. I]、[pdf:p3 Sec. III-A]。将 $\Delta t$ 等分 $k$ 份（$h=\Delta t/k$），按 $h$ 构后向欧拉矩阵 $E,F$，在单步内保持 $E,F$ 恒定并对 $I_s$ 零阶保持，离线迭代 $k$ 次综合为单步矩阵 $A'_k,B'_k$，配合按 $h$ 重构的 $C',D'$ 按 $\Delta t$ 推进，使 $L/C$ 暂态在单步内收敛 [pdf:p3–p4 Sec. III-B]。
3. **谱半径判据与误差阶**：以 $\rho(A)\le 10^{-4}$ 近似理想开关 [pdf:p4 Sec. IV-A]。单开关 $L/C$ 模型全局稳定，SSS 使 Fig. 5 参数域超 97% 特征值 $<10^{-4}$（EMTP $k=1$ 最小特征值仍 $>10^{-4}$）；据两/三/五电平曲线（Fig. 6）取 $k>30$（默认 30）可跨拓扑免重调 [pdf:p4–p5 Sec. IV]。积分误差降至 $O(h^2)$，零阶保持误差为 $O(\Delta t^2)$（二阶保持理论达 $O(\Delta t^4)$）[pdf:p8–p9 Appendix]。

### 精确边界条件
- **已验证范围**：XC7K410T FPGA 实时仿真两/三电平 NPC（1 μs、$k=30$、0.3 S、5 kHz），示波器实拍对标 PSCAD 与 EMTP [pdf:p5–p7 Sec. V]；虚拟损耗扫频覆盖两/三/五电平、5–50 kHz、10–0.002 S 及 250 ns/1 μs（两电平 10 kHz、$k=100$）[pdf:p6–p8 Sec. VI]。
- **显式前置条件**：后向欧拉且 $Y_\text{on}=h/L_s=Y_\text{off}=C_s/h$ [pdf:p3–p4 Sec. III]；单步内 $E,F$ 恒定（无步内二次开关，单开关分析假定外部开关不同时动作）[pdf:p4 Sec. III-B]；$I_s$ 零阶保持，误差界要求 $\alpha=\|e^{A\Delta t}\|<1$ [pdf:p8–p9 Appendix]。
- **本文未涵盖或未报告**：未报 FPGA 资源（LUT/FF/DSP/BRAM）、时钟、延迟、字长与多开关矩阵存储；未绘主电路与控制框图（仅引 [15],[29],[30]）；未明示五电平与 Sec. VI 扫频系硬件还是离线算得；未涉自然换流/断续导通、步内多次开关、二阶保持算例与波形 RMSE/MAE [pdf:p4–p9 Sec. III–Appendix]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **状态空间** [pdf:p2 Eq. (6)–(9)]：$I_h^+=AI_h+BI_s$，$[V_n;I_b]=CI_h+DI_s$；$A=B=(M_L+M_C)Y_bK^TY_n^{-1}K+M_L$，$C=D=[Y_n^{-1}K;Y_bK^TY_n^{-1}K+I]$（电感/ON：$M_L=-1$；电容/OFF：$M_C=1$；余 0）。
2. **$L/C$ 离散与综合** [pdf:p3–p4 Eq. (10)–(19)]：$Y_\text{on}=\Delta t/L_s=Y_\text{off}=C_s/\Delta t$，$I_{h,\text{on}}=-i_b$，$I_{h,\text{off}}=Y_\text{off}u_b$；$h=\Delta t/k$，由 $I_h^{(i+1)}=EI_h^{(i)}+FI_s^{(i)}$ 迭代 $A'_{i+1}=EA'_i\ (A'_0=I)$、$B'_{i+1}=EB'_i+F\ (B'_0=0)$，得 $I_h^+=A'_kI_{h0}+B'_kI_{s0}$，配 $C',D'$ 按 $\Delta t$ 推进。
3. **单开关与误差界** [pdf:p4 Eq. (20)]、[pdf:p5 Eq. (21)–(22)]、[pdf:p8–p9 Eq. (A2), (A13)]：ON：$I_h^+=\frac{Y}{Y+Y_\text{sw}}I_h-\frac{Y_\text{sw}}{Y+Y_\text{sw}}I_s$，OFF：$I_h^+=\frac{Y_\text{sw}}{Y+Y_\text{sw}}(I_h+I_s)$；$k\ge\frac{-\ln e^*}{R(A)}=\frac{s\ln 10}{-\ln\rho(A)}$（$\varepsilon^*\le 10^{-5}$）；$\|\varepsilon_t\|\le\frac{\mu}{k^p}\Delta t^{p+1}$，$\|\varepsilon_m\|<\frac{\xi}{1-\alpha}\Delta t^{q+1}$。

### 实验配置（Table I 原图核验）[pdf:p5 Table I]、[pdf:p7 Fig. 8]
XC7K410T FPGA + 示波器（CH1 电压，CH2 电流）；PSCAD 取 $R_\text{on}=1$ mΩ、$R_\text{off}=1$ MΩ [pdf:p5 Sec. V-A]。参数：$V_{dc}=800$ V，$V_g=220$ V（RMS），$f=50$ Hz，$L_f=2$ mH，$C_f=10$ μF，$C_{dc}=1000$ μF，$L_g=1$ mH，导纳 0.3 S，载波 5 kHz，$\Delta t=1$ μs，$k=30$ [pdf:p5 Table I]。

### 核心量化表
**表 1：不同载波频率虚拟损耗率（Table II 原图，总开关损耗/输入功率；未单列三/五电平 EMTP）**[pdf:p6 Table II]

| 拓扑与方法 | 5 kHz | 10 kHz | 20 kHz | 50 kHz |
|---|---:|---:|---:|---:|
| 两电平（EMTP） | 18.36% | 32.15% | 53.58% | 85.25% |
| 两电平（SSS） | 0.34% | 0.35% | 0.36% | 0.48% |
| 三电平（SSS） | 0.25% | 0.25% | 0.26% | 0.31% |
| 五电平（SSS） | 0.15% | 0.24% | 0.42% | 0.96% |

**表 2：不同步长下两电平（10 kHz）虚拟损耗率（Table III 原图与 Sec. VI-C）**[pdf:p6 Table III]、[pdf:p8 Sec. VI-C]

| 方法（正文 $k$） | $\Delta t=250$ ns | $\Delta t=1$ μs |
|---|---:|---:|
| 传统 EMTP（$k=1$） | 9.69% | 32.15% |
| SSS（$k=100$） | 0.08% | 0.34% |

- **口径与排版注记**：① Table I 取 0.3 S、$k=30$，Sec. VI-B 末句称 1 μs 常取 1 S [pdf:p5 Table I]、[pdf:p7 Sec. VI-B]；10 kHz/1 μs 两电平 SSS 在 Table II 报 0.35%、Table III（$k=100$）报 0.34%，EMTP 均 32.15% [pdf:p6 Table II/III]。② 5 kHz EMTP 暂态 18 μs，正文称占周期 1/6（Fig. 9(a) 另标 110 μs）[pdf:p6 Sec. VI-A]、[pdf:p7 Fig. 9]；Fig. 11（10–0.002 S）示 EMTP 呈 V 形（0.02 S 达谷），三拓扑 SSS 均 $<1\%$（放大窗 0–0.5% 至 0.02 S），无逐点表 [pdf:p8 Fig. 11]。③ 排版异常：Sec. III 标题残留 `SUBMISSION OF REVISED MANUSCRIPT FOR REVIEW` [pdf:p3 Sec. III]；Appendix 两节均编 `1)`、(A2) 印 `<= =`、(A10) 下限印 $t_{m+1}$、(A13) 前写 `When εm = 0` [pdf:p8–p9 Appendix]；Table I–III 文本层全空，均以页图为准 [pdf:p5–p6 Table I–III]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 / 章节 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名、摘要、Sec. I | 身份、DOI、$L/C$ 虚拟损耗综述 | 核对出处与背景 |
| [pdf:p2 Sec. II] | Sec. I–II、Eq. (1)–(9) | 刚性冲突、并行状态空间推导 | 核对 $K,M_L,M_C$ 与 $(A,B,C,D)$ |
| [pdf:p3 Fig. 1–2] | Fig. 1–2、Sec. III、Eq. (10)–(14) | 并行框图、$L/C$ 模型、后向欧拉 | 核对符号与异常节标题 |
| [pdf:p4 Fig. 3–4] | Fig. 3–4、Sec. III-B/IV-A、Eq. (15)–(20) | SSS 映射图、单开关等效与递推 | 核对迭代与前置假设 |
| [pdf:p5 Table I] | Fig. 5–6、Table I、Eq. (21)–(22) | 谱半径曲面/曲线、参数表（图片） | **必看原图**：文本层缺 Table I |
| [pdf:p6 Table II–III] | Fig. 7、Table II–III、Sec. V-B/VI-A | 电压/电流/功耗对比、主表（图片） | **必看原图**：文本层缺 Table II/III |
| [pdf:p7 Fig. 8–10] | Fig. 8–10、Sec. VI-B | PSCAD/FPGA 示波器六联图、频/导纳图 | 核对示波器实拍与 18 μs 暂态 |
| [pdf:p8 Fig. 11] | Fig. 11、Sec. VI-C/VII、App. (A1)–(A9) | 10–0.002 S 扫频曲线、结论、误差推导 | 核对参数不敏感性与积分误差 |
| [pdf:p9 Refs] | App. (A10)–(A13)、Refs [1]–[30]、作者 1 | 总误差上界、文献与作者 1 简介 | 核对误差阶与引用 [15],[27]–[30] |
| [pdf:p10 尾页] | 作者 2–5 简介 | Jin Xu 等 4 位作者履历 | 核对尾页与作者背景 |
