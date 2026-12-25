# Real-Time Simulation-Based Multisolver Decoupling Technique for Complex Power-Electronics Circuits

**作者**：Luc-André Grégoire, Handy Fortin Blanchette, Jean Bélanger, Kamal Al-Haddad
**出处**：IEEE Transactions on Power Delivery, Vol. 31, No. 5, pp. 2313–2321
**年份**：2016
**DOI**：10.1109/TPWRD.2016.2565512
**Zotero key**：TWTFXPGE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：含开关与分散时间常数的电路在多核实时仿真中须于单步 $T_S$ 内确定性完成采样、计算与输出，并行须断跨核当前步依赖 [pdf:p1–p2 Sec. I, Sec. II-A, Fig. 1]。传统路线局限：Bergeron 线不适短线；Stubline 引入寄生电容与额外状态致振荡；慢变状态延迟易失稳；FE/BE 迭代违背硬实时；两步法/SSN 降有效步长或增步内阶段 [pdf:p1 Sec. I]。
- **方法机制（Multisolver, MS）**：用 Operational Substitution（OS）在弱耦合支路相邻状态配对 Forward Euler（FE，欠阻尼）与 Backward Euler（BE，过阻尼），单步解耦且无延迟或寄生状态 [pdf:p1–p3 Sec. I–III]。在 $\dot{U}=0$ 下算 $\ddot{X}=AAX+ABU$，对 $|\ddot{x}|$ 最大状态施 BE 阻尼，相邻小二阶导状态施 FE 断跨核依赖 [pdf:p3 Eq. (14)]。两子网沿用商业求解器（如 Trapezoidal, TR），仅耦合段用 MS 经 Companion Model 接入；拼合三部分方程得 $(I-A^{d2})^{-1}A^{d1}$，仿真前按单位圆判稳并与 $\lambda_z^{ref}=e^{\lambda_s^{ref}T}$ 核精度，实施仅需耦合段方程 [pdf:p3–p5 Sec. III-B–C, Eq. (16)–(21)]。
- **精确边界**：
  - **已验证范围**：单一 4 状态非线性开关电路（LCL 并网逆变器带 $R,C_1$ 负载，$d\in\{-1,0,1\}$），Simulink+SPS 以 10 μs、5 kHz、开环验证稳态与 $C_2$ 半周期短路 [pdf:p5–p8 Sec. IV, Table I, Figs. 4–10]。
  - **显式前置条件**：固定步长无迭代；$\dot{U}=0$；具弱耦合接口；输入与依赖其当前步值的隐式状态同核；选点与求解器仍需人工（结论称可自动化）[pdf:p2–p3 Sec. II–III] [pdf:p5 Sec. IV] [pdf:p8 Sec. V]。
  - **未涵盖或未报告**：无多核实机或 HIL/PHIL 耗时与加速比实测；未验证“数百状态”电路；未测闭环；未含 multirate；未明写电网基频、调制幅值/相角及 Eq. (29)/Table II 所取 $d$ [pdf:p1 Abstract] [pdf:p5–p8 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 算子与 LTE：$s=\ln(z)/T$，$s_{FE}=(z-1)/T$，$s_{TR}=\frac{2}{T}\frac{z-1}{z+1}$，$s_{BE}=\frac{z-1}{Tz}$；$LTE_{FE}=\frac{1}{2}T^2\ddot{x}_{FE}+O(T^3)$，$LTE_{TR}=\frac{1}{6}T^3\dddot{x}_{TR}+O(T^4)$，$LTE_{BE}=-\frac{1}{2}T^2\ddot{x}_{BE}+O(T^3)$ [pdf:p2 Eq. (1)–(7)]。
  - 判据与极点：$\ddot{X}=AAX+ABU$ [pdf:p3 Eq. (14)]；$X_n=(I-A^{d2})^{-1}(A^{d1}X_{n-1}+B^{d1}U_{n-1}+B^{d2}U_n)$（$d1/d2$ 为上步/当前步），全局极点为 $(I-A^{d2})^{-1}A^{d1}$ 特征值，参考 $\lambda_z^{ref}=e^{\lambda_s^{ref}T}$ [pdf:p3–p4 Eq. (19)–(21)]。
  - Companion Model：电流接口 $i_n=A^{d1}(i_n,:)X_{n-1}+a11_{T1}^{d2}v_{S_n}$（并联 $R_{eq}=1/a11_{T1}^{d2}$）；电压接口 $v_n=A^{d1}(v_n,:)X_{n-1}+a22_{T2}^{d2}i_{S_n}$（串联 $R_{eq}=a22_{T2}^{d2}$）[pdf:p5 Eq. (22)–(23), Fig. 3]。
  - 算例 $[v_{C1},i_{L1},v_{C2},i_{L2}]^T$ 代入额定 RMS $[100,50,100,50]^T$、$V_S=100$ 得 $\ddot{X}=[-3.76×10^6,-12.16×10^6,1.16×10^9,55.56×10^3]^T$，据此 $v_{C2}$ 用 BE、$i_{L1}$ 用 FE、$v_{C1}/i_{L2}$ 用 TR [pdf:p5 Eq. (24)–(28)]。
- **配置与拓扑**：MATLAB/Simulink+SPS，10 μs，开环至额定功率 [pdf:p5–p7 Sec. IV]。目视 Fig. 4(a)：Network 1（并联 $R,C_1$+逆变器）、Transmission lines（串联 $R_1,L_1$+对地 $C_2$）、Network 2（串联 $R_2,L_2$+源 $V_S$）。核 1 算 Network 1 与 $i_{L1}$（FE 无当前步项，Fig. 4(b) 仅 $i1_{n-1}$ 无 $R_{eq}$）；核 2 算 Network 2 与 $v_{C2}$（BE 含 $A_{T2}^{d2}=[0,-0.6667]^T$，Fig. 4(c) 为 $v1_{n-1}$ 串 $R_{eq}$）[pdf:p5–p6 Eq. (27), Fig. 4]。对照 Ref 与 Case 1–3，测稳态与 $C_2$ 半周期短路 [pdf:p6–p8 Sec. IV]。

**Table I 算例 1 参数**（电网基频原表未单列）[pdf:p6 Table I]

|Nominal voltage|Rated power|C1|R|L1|R1|C2|L2|R2|Switching frequency|Sampling time|
|---|---|---|---|---|---|---|---|---|---|---|
|100（无单位）|5 kVA|2 mF|5 Ω|3.5 mH|0.10 Ω|15 μF|1.5 mH|0.05 Ω|5 kHz|10 μs|

**Table II 极点与误差汇总** [pdf:p6–p8 Table II, Sec. IV, Figs. 5–10]

|Method|λ1,2|λ3,4|λ5|稳态 vC1/iL2|稳态 iL1|稳态 vC2|故障峰值/恢复|
|---|---|---|---|---|---|---|---|
|Ref|0.9967±i0.0796|0.9993±i0.0031|–|基准|基准|基准|基准/未单列|
|Case 1（MS）|0.9956±i0.0795|0.9993±i0.0031|–|<1%/<1%|1%|5%|未报/1周期|
|Case 2（L1 stubline）|0.9967±i0.0796|0.9993±i0.0031|−0.9997|<1%/<1%|3%（振荡）|2%|未报/数周期|
|Case 3（C2 stubline）|0.9967±i0.0796|0.9993±i0.0031|−0.9999|<1%/<1%|0.1%|35%（振荡）|未报/数周期|

- **原稿口径微差**：（1）p6 称 Fig. 4(b) 的 $R_{eq}$ 出自 $A_{T2}^{d2}$，目视 Fig. 4(b) 无 $R_{eq}$，实位于 Fig. 4(c) [pdf:p6 Fig. 4]；（2）Fig. 5(a) 纵轴为 `v_C1 (V)`，图注误印 `Current v_C1` [pdf:p7 Fig. 5]；（3）p3 错将连续二阶方程指 `(13)`，实为 Eq. (8) [pdf:p3 Sec. III-A]；（4）p7 结语称本文“相对误差最小”，逐项峰值显示 Case 1 消除了 Case 2/3 替换支路振荡及 35% 误差，但非替换支路 Case 3 的 $i_{L1}$（0.1%）与 Case 2 的 $v_{C2}$（2%）更小 [pdf:p7 Figs. 7–8]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 元数据、DOI、五类传统解耦与 MS 动机 | 核对署名/DOI 与局限 |
| [pdf:p2] | Fig. 1, Sec. II, Eq. (1)–(7) | 双核时序、FE/TR/BE 与 LTE | 核对时序与 LTE |
| [pdf:p3] | Fig. 2, Sec. III-A–B, Eq. (8)–(14) | 双网图、FEBE 推导与 $\ddot{X}$ 判据 | 核对推导与笔误 |
| [pdf:p4] | Sec. III-B–C, Eq. (15)–(21) | 三分区状态空间、全局极点与映射 | 核对分块与极点 |
| [pdf:p5] | Fig. 3, Sec. III-C, IV, Eq. (22)–(28) | Companion Model、LCL 离散式 | 核对极性与系数 |
| [pdf:p6] | Fig. 4, Table I–II, Eq. (29) | LCL 拓扑/伴随接口、表 I–II、$A^d$ | 核对拓扑、Fig. 4(b)/(c)、$\lambda_5$ |
| [pdf:p7] | Figs. 5–8, Sec. IV | 稳态四状态波形与 Case 1–3 误差 | 核对振荡与 Fig. 5 笔误 |
| [pdf:p8] | Figs. 9–10, Sec. IV–V, Refs [1]–[16] | $C_2$ 短路暂态、5% 准则与结论 | 核对 BE 1 周期收敛 |
| [pdf:p9] | Refs [17]–[23], Biographies | 参考文献 [17]–[23] 与作者简介 | 追溯 [21]–[23] 文献源 |
