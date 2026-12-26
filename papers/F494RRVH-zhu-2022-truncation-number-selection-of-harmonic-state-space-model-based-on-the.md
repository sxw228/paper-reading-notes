# Truncation Number Selection of Harmonic State-Space Model Based on the Floquet Characteristic Exponent

**作者**：Jianhang Zhu, Zeren Guo, Jiabing Hu, Shicong Ma, and Jianbo Guo
**出处**：IEEE Transactions on Industrial Electronics, Vol. 70, No. 3, pp. 3222–3228 (Letter)
**年份**：2023
**DOI**：10.1109/tie.2022.3172780
**Zotero key**：F494RRVH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
谐波状态空间（HSS）模型源于线性时周期（LTP）模型的傅里叶展开与谐波平衡，理论矩阵 $A_{hss}$、$B_{hss}$ 为 $\infty\times\infty$ 双无限维矩阵，数值分析前必须截断 [pdf:p1 Sec. I]。对 $n$ 阶系统，截断阶数为 $M$ 时模型阶数为 $(2M+1)\times n$，含直流至 $M$ 次谐波动态 [pdf:p2 Sec. I]。既有方法存在不足：依据垂直特征值列及中心显著特征值（significant eigenvalues）会增大阶数且部分工况有误；基于状态频谱经验选取缺乏理论支撑；基于 $L_1$ 范数的方法物理意义不直观且偏保守 [pdf:p2 Sec. I]。本文提出基于 LTP 模型 Floquet 特征指数（FCE）的截断阶数选取方法，以阻尼与振荡频率为物理判据 [pdf:p1 Abstract] [pdf:p2–p3 Sec. II]。

### 方法机制（三步法）
LTP 模型不引入截断近似，其 FCE 与截断 HSS 可信特征值（credible eigenvalues）均以实部表阻尼、虚部表振荡频率 [pdf:p3 Sec. II]。流程见 Fig. 3 [pdf:p3 Fig. 3]：
1. **Step 1（求解 FCE）**：依据 Floquet–Lyapunov 理论，经周期基变换 $P(t,t_0)$ 将 LTP 化为常阵 $Q$ 的 LTI 系统；按文献 [12] 数值求解单周期状态转移矩阵 $\Phi(T,0)$，由 $Q=\ln(\Phi(T,0))/T$ 求特征值即 FCE [pdf:p2–p3 Sec. II]。
2. **Step 2（更新不稳定 FCE 虚部）**：因矩阵对数使 FCE 虚部落于 $[-\pi f_0, \pi f_0]$，其对应频率与实际振荡频率差 $kf_0$（$f_0=1/T$）。在失稳参数下开展非线性时域仿真，由周期计数或 FFT 得实际振荡频率以确定整数 $k$，更新不稳定 FCE 虚部 [pdf:p3 Sec. II]。
3. **Step 3（递增 $M$ 并判停）**：逐步增大 $M$ 求 $(A_{hssM}-N_{hssM})$ 特征值；当首次出现可信特征值与更新 FCE 的实、虚部偏差均小于阈值 $\delta$（文中取 $10^{-3}$）时停增，随后做 LTI 模态参与因子分析 [pdf:p3 Sec. II]。

### 精确边界条件
- **已验证范围**：以含 PLL、网侧电流控制（GCC）与环流抑制控制（CCSC）的并网 MMC 为例，经 RT-LAB 电磁暂态仿真验证三类控制失稳工况，并与既有显著特征值判据（文献 [8]）对比 [pdf:p3–p7 Sec. III]。
- **显式前置条件**：系统须可线性化为周期 $T$ 的 LTP 模型并可数值求 $\Phi(T,0)$ [pdf:p2–p3 Sec. II]；完整三步法仅面向不稳定 FCE（需非线性时域仿真定 $k$），作者明确指出稳定 FCE 仅能用实部选阶，尚需进一步研究 [pdf:p3 Sec. II]；算例仅简化考虑 PLL、GCC、CCSC（Fig. 4 含均压与 NLM 调制但未展开设计） [pdf:p3–p4 Sec. III] [pdf:p3 Fig. 4]。
- **本文未涵盖或未报告**：正文未列出 MMC 主电路参数与工作点（引用文献 [14]，仅算式体现 $f_0=50$ Hz），未给出 LTP/HSS 状态方程推导与原始维数 $n$（引用 [12] 与 [7]） [pdf:p4 Sec. III]；未报告 RT-LAB 仿真步长、MMC 模型精细度（开关级或平均值）及各阶计算耗时对比 [pdf:p4–p6 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **LTP 与 Floquet 变换** [pdf:p2–p3 Eq. (1)–(12)]：$\dot{x}(t)=A(t)x(t)+B(t)u(t)$，$A(t)=A(t+T)$；$\Phi(t+T,t_0)=\Phi(t,t_0)e^{QT}$，$P(t,t_0)=\Phi(t,t_0)e^{-Q(t-t_0)}$，$\dot{\bar{x}}=Q\bar{x}$，$Q=\ln(\Phi(T,0))/T$。$Q$ 的特征值为 FCE，实际振荡频率为 $\mathrm{Im}(\mathrm{FCE})/(2\pi)\pm kf_0$ [pdf:p3 Sec. II]。
- **截断 HSS 矩阵** [pdf:p1 Fig. 1] [pdf:p2 Sec. I]：阶数 $(2M+1)\times n$，特征矩阵 $A_{hssM}-N_{hssM}$，其中 $N_{hssM}=\mathrm{diag}[-Mj\omega_0 E,\dots,Mj\omega_0 E]$，$E$ 为 $n$ 阶单位阵。
- **极点配置参数设计** [pdf:p4 Eq. (13)–(14)] [pdf:p5 Eq. (15)–(16)]：
  - PLL：$k_{ppll}=2\zeta_{pll}\omega_{npll}/U_{t0}$，$k_{ipll}=\omega_{npll}^2/U_{t0}$，$f_{pll}=\omega_{npll}/(2\pi)$，$U_{t0}$ 为 PCC 电压 $u^\Delta_{tj}$ 幅值。
  - GCC：$k_{pgcc}=2\zeta^\Delta_i\omega^\Delta_{ni}L_{eq}$，$k_{igcc}=(\omega^\Delta_{ni})^2 L_{eq}$，$f^\Delta_i=\omega^\Delta_{ni}/(2\pi)$，$L_{eq}$ 含半桥臂电感与变压器等效漏抗。
  - CCSC：$k_{pccsc}=2\zeta^\Sigma_i\omega^\Sigma_{ni}(2L_{arm})$，$k_{iccsc}=(\omega^\Sigma_{ni})^2(2L_{arm})$，$f^\Sigma_i=\omega^\Sigma_{ni}/(2\pi)$，$L_{arm}$ 为桥臂电感。

### 实验与仿真配置
RT-LAB（OP5600，2 颗 Intel i7 6-Core 3.3 GHz CPU） [pdf:p4 Sec. III-A-1]；阻尼比均取 0.707，基频 $f_0=50$ Hz，误差阈值 $\delta=10^{-3}$，三算例均于 $t=1$ s 切换带宽激发失稳 [pdf:p3–p6 Sec. II–III]。

### 核心量化结果汇总（三类失稳算例）

| 指标 | Case 1: PLL [pdf:p4] | Case 2: GCC [pdf:p5] | Case 3: CCSC [pdf:p5–p6] |
|---|---|---|---|
| 扫频区间与稳定区 | $f_{pll}\in(1,30)$ Hz；稳定 1–23.5 Hz（Fig. 5 标 24 Hz） | $f^\Delta_i\in(50,250)$ Hz；稳定 124–250 Hz | $f^\Sigma_i\in(50,250)$ Hz；稳定 50–142 Hz |
| 失稳测试点（1 s 切入） | $f_{pll}=24.5$ Hz | $f^\Delta_i=115$ Hz | $f^\Sigma_i=200$ Hz |
| Step 1 原始 FCE | $\lambda_{2,3}=3.92730877\pm 25.54790924i$（4.066076041 Hz） | $\lambda_{8,9}=4.080103156\pm 153.6535296i$（24.45471876 Hz） | $\lambda_1=4.015604553\pm 0i$（0 Hz） |
| RT-LAB 频测与 $k$ | 2.5–3 s 计 27 周期 $\approx 54$ Hz，$k=1$ | 3–3.4 s 计 29.75 周期 $\approx 74.375$ Hz，$k=1$ | Scope 2 FFT 现 150 Hz（0.47 A），$k=3$ |
| Step 2 更新 FCE | $3.92730877\pm 339.7071746i$ | $4.080103156\pm 467.812795i$（下文及 Fig. 10 误标 $\lambda_{2,3}$） | $4.015604553\pm 942.4777961i$ |
| Step 3 截断阶数 $M$ | $M=2$（$M<2$ 无可信特征值） | $M=2$（$M<2$ 无可信特征值） | $M=6$（$M=3$ 仅实部合，$M=6$ 均 $<10^{-3}$） |
| 表列模态（Table I–III） | $3.901070921\pm 339.7052924i$ | $4.080103156\pm 467.812795i$ | $4.015558318\pm 942.4777740i$ |
| 主导参与因子（$\ge 10^{-4}$） | $i^\Delta_{j1}=0.27028$, $x_{\omega 0}=x_{\theta 0}=0.12196$, $x^\Delta_{d0}=0.08993$, $x^\Delta_{q0}=0.03989$, $u^\Sigma_{cj0}=0.03925$, $i^\Sigma_{j0}=0.03924$, $u^\Delta_{cj1}=0.03130$ | $i^\Delta_{j1}=0.204859$, $x^\Delta_{q0}=0.19421$, $x^\Delta_{d0}=0.15048$, $x_{\theta 0}=0.09249$, $x_{\omega 0}=0.00787$, $u^\Delta_{cj1}=0.00600$, $i^\Sigma_{j0}=0.005889$ | $u^\Delta_{cj3}=0.33302$, $x^\Sigma_{d0}=x^\Sigma_{q0}=x^\Sigma_{d6}=x^\Sigma_{q6}=0.00112$, $u^\Sigma_{cj2}=u^\Sigma_{cj4}=0.00019$, $i^\Sigma_{j2}=i^\Sigma_{j4}=0.00016$ |

- **附加量化与原稿微差注记**：
  - Case 3 中环流四次谐波 $i^\Sigma_{j4}$ 稳态仅 0.644 A（直流 $i^\Sigma_{j0}$ 的 0.02%）仍影响失稳动态；Fig. 12(b) Scope 1 仅 300 Hz（0.64 A），Scope 2 现 150 Hz（0.47 A）与 300 Hz（0.37 A） [pdf:p6 Sec. III-C, Fig. 12]。
  - 显著特征值对比：Case 1（$M=3$）中心显著特征值与更新 FCE 重合，而 Case 3（$M=7$）二者不重合，表明文献 [8] 判据在部分工况不适用 [pdf:p6–p7 Sec. III-D, Fig. 14]。
  - 原稿口径微差：① Case 1 更新 FCE 为 $3.92730877\pm 339.7071746i$ 且正文称偏差 $<10^{-3}$，而 Table I 模态为 $3.901070921\pm 339.7052924i$；② Case 1 正文稳定边界 23.5 Hz，Fig. 5 标 $f_{pll}=24$ Hz；③ Case 2 Step 1 为 $\lambda_{8,9}$，下文更新句与 Fig. 10 图例误作 $\lambda_{2,3}$ [pdf:p4–p5 Sec. III-A, Sec. III-B, Fig. 5, Fig. 10, Table I]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 展示内容摘要 | 建议直看原页场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I, Fig. 1 | 题录、作者与基金；Fig. 1 示非线性 $\to$ LTP $\to$ 无限维 HSS 及 $M=2$ 截断矩阵结构 | 核对题录、HSS 矩阵块及文本层漏印的 $\infty\times\infty$ |
| [pdf:p2] | Sec. I, Fig. 2, Sec. II, Eq. (1)–(7) | Fig. 2 截断 HSS 特征值分布（可信/显著/伪特征值）；文献 [8]–[10] 评述；LTP 与 Floquet 变换前半段 | 核查三类特征值复平面定义与 Eq. (1)–(7) |
| [pdf:p3] | Sec. II, Eq. (8)–(12), Fig. 3, Sec. III, Fig. 4 | $Q=\ln(\Phi(T,0))/T$ 与三步法；Fig. 3 总流程图；Fig. 4 MMC 主电路与 PLL/GCC/CCSC/均压+NLM 框图 | 复现三步法闭环或核对控制变量符号 |
| [pdf:p4] | Sec. III-A, Eq. (13)–(14), Fig. 5–7, Table I | Case 1（PLL）参数、Fig. 5 FCE 轨迹、Fig. 6 RT-LAB $\theta$ 波形、Fig. 7 $M=0\text{–}3$ 特征值、Table I 嵌入图片表 | 核读文本层缺失的 Table I 数值及 Fig. 5 标注 24 Hz 差异 |
| [pdf:p5] | Sec. III-B, Eq. (15), Fig. 8–10, Table II, Sec. III-C, Eq. (16) | Case 2（GCC）参数、Fig. 8 FCE 轨迹、Fig. 9 RT-LAB $i^\Delta_d$ 波形、Fig. 10 $M=0\text{–}3$ 特征值、Table II 图片表；Case 3 公式 | 核读文本层缺失的 Table II 数值及 Fig. 10 $\lambda_{2,3}$ 笔误 |
| [pdf:p6] | Sec. III-C, Fig. 11–13, Table III, Sec. III-D, Fig. 14 | Case 3（CCSC）Fig. 11 FCE、Fig. 12 $i^\Sigma_d$ 波形与 FFT、Fig. 13 $M=2\text{–}7$ 特征值、Table III 图片表；Fig. 14 显著特征值对比 | 核读 Table III 数值、$M=3$ 至 $M=6$ 演变及 Fig. 14(b) 失效证据 |
| [pdf:p7] | Sec. III-D, Sec. IV, References [1]–[14] | 讨论收尾、结论与 14 篇文献（参数源 [14]、LTP [12]、HSS [7]、截断基线 [8]–[10]） | 追查参数与建模原始出处 |
