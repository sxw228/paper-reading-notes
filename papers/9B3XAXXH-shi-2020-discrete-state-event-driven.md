# Discrete State Event-Driven Simulation Approach With a State-Variable-Interfaced Decoupling Strategy for Large-Scale Power Electronics Systems

**作者**：Bochen Shi, Zhengming Zhao, Yicheng Zhu, Zhujun Yu, and Jiahe Ju
**出处**：IEEE Transactions on Industrial Electronics, Vol. 68, No. 12
**年份**：2021
**DOI**：10.1109/tie.2020.3044804
**Zotero key**：9B3XAXXH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **定位与问题**：面向大功率变换器（MMC、CHB、多端口 SST）**离线仿真**，不涉固定步长实时 HIL [pdf:p1 Sec. I]。状态维数 $n>100$ 时单步开销近似二次增长（578 开关、72 台 HFT 的 10 kV SST 商业仿真 0.5 s 超 10 h）；前期 DSED 仅验约 20 开关，而常规多速率/延迟/降阶分割法步内常值更新接口，引入一步延时并破坏模型一致性 [pdf:p1–p2]。
- **建模与 SVID-CP**：建为分段线性状态方程；大功率算例用理想开关（计导通电阻、忽略关断电阻），关注暂态可选 PAT 模型 [pdf:p2]、[pdf:p5]。SVID-CP 以状态变量（电容电压/电感电流）为接口，将并联于电容的子电路拆为 $N_1$ 个子系统（接口 $v_i$）与 $N_2$ 个 1 维电容系统（接口 $w_j$）[pdf:p3 Figs. 1–2]、[pdf:p4 Fig. 3]；自动分割逐一移除电容并以 DFS 判连通性 [pdf:p9 Sec. III-F]。级联/并联宜电容解耦，串联（如 MMC）宜电感解耦；本文算例均仅用电容解耦 [pdf:p3]、[pdf:p5]。
- **SVID-DS 积分与性质**：沿用 FA-DS 的 $p$ 阶泰勒展开、局部截断误差（LTE）选步与事件触发 [pdf:p1–p2]、[pdf:p4]。接口 $v_i, w_j$ 步内同作 $p$ 阶展开；因 $v_i$ 即电容状态 $x_j$，其 $r$ 阶导数已就绪，每步 $r=0\to p$ 按“更新 $v_i^{(r)}\to$ 求 $x_i^{(r+1)}\to$ 求 $y_i^{(r)}\to$ 更新 $w_j^{(r)}\to$ 求 $x_j^{(r+1)}$”递推 [pdf:p4–p5 Fig. 4]。据替代定理，SVID 单步 LTE 与未解耦一致；加速比随 $N_1, N_2$ 升而增、随 $n_i$ 增而降 [pdf:p9–p10]。
- **边界与未报告**：① 分段线性不能直仿电机、磁饱和、非线性二极管，须分段线性近似 [pdf:p2]、[pdf:p5]；② 显式 FA-DS（稳定域同 $p$ 阶 Runge–Kutta）不擅传导 EMI 等强刚性电路，需忽略关断电阻降刚性 [pdf:p5]；③ 电容串 ESR 时不能无损解耦，须改电感接口或容忍常值误差 [pdf:p5]；④ 未报告商业软件品名版本（仅文献 [8]–[10] 列 Simulink/PSIM/PLECS，表 II 标 DOPRI/RADAU）[pdf:p7]、[pdf:p10]，未列 SST 子模块与小算例完整参数 [pdf:p6]、[pdf:p8–p9]，未报最大阶数 $p$、容限、语言（简介仅提 DSIM）与并行方式 [pdf:p4]、[pdf:p11]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：$\dot{x}=A_k x+B_k u$ [pdf:p2 Eq. (1)]；$n=\sum_{i=1}^{N_1}n_i+N_2$，$\dot{x}_i=A_i x_i+B_i u_i+E_i v_i$，$y_i=C_i x_i+D_i u_i+G_i v_i$，$\dot{x}_j=A_j x_j+B_j u_j+F_j w_j$，$v_i(\alpha)=x_j$，$w_j(\alpha)=y_i(\beta)$ [pdf:p3 Eqs. (2)–(7)]；$x_{k+1}=x_k+\sum_{r=1}^{p}\frac{x_k^{(r)}}{r!}\Delta t_k^r$，$x^{(r+1)}=Ax^{(r)}+Bu^{(r)}$，$\varepsilon_k\approx\frac{x_k^{(p+1)}}{(p+1)!}\Delta t_k^{p+1}$，接口 $v_{i,k+1},w_{j,k+1}$ 同作 $p$ 阶展开且 $v_{i,k}^{(r)}(\alpha)=x_{j,k}^{(r)}$，$w_{j,k}^{(r)}(\alpha)=y_{i,k}^{(r)}(\beta)$，$y_{i,k}^{(r)}=C_i x_{i,k}^{(r)}+D_i u_{i,k}^{(r)}+G_i v_{i,k}^{(r)}$ [pdf:p4 Eqs. (8)–(15)]；相对误差 $E_{\text{rel}}=\|y_{\text{sim}}-y_{\text{ref}}\|_2/\|y_{\text{ref}}\|_2$（基准取商业软件限步 $10^{-8}$ s 解）[pdf:p7 Eq. (16)]。
- **算例与实验**：① **2 MW SST**（10 kV HVac/HVdc、$\pm 375$ V LVdc、380 V LVac，单口 1 MW，20 kHz 高频链，87 SM + 1 逆变器）：0.2 s 预充后 $t=0$ 带 $1/6$ MW LVac 启动，$t=0.1$ s 加 250 kW HVdc，跑于 4.20 GHz i7-7700K [pdf:p5–p6 Fig. 5]、[pdf:p7 Table II]；② **双环实验**：HVac 经 10 kV/380 V 变接 LVac（1 MW），HVdc 由 PISO 改 PIPO（750 V）接 LVdc（1 MW），验 HVac 电流突变与 LVac 稳态母线（约 675 V）[pdf:p8–p9 Figs. 9–11]；③ **200 kHz 小算例**：闭环 LLC 级联 H 桥（母线约 400 V），比未解耦梯形法/DSED、SVID（限步 $5\times 10^{-5}$/$10^{-6}$ s）与一步延时（200 kHz/1 MHz）[pdf:p8–p9 Figs. 12–13]。

**表 1：SST 规模与 SVID 分割 [pdf:p6 Table I]**
| 项目 | 数值 / 分布 |
|---|---|
| 规模与状态 | 开关 578；电容 105；电感 166；电阻 94；独立状态 171（60 维 cap + 27 个 sub 共 111 维） |
| 维数与接口 | Cap 接口：1–57 号各 2，58–60 号各 16；Sub 维数：1–18 号 1、19 号 9、20–22 号 28、23–27 号 0；Sub 接口：1–3 号 14、4–18 号 3、19 号 1、20–22 号 29、23–27 号 1 |
| 参数范围 | $C$: 250 μF–15 mF；$L$: 16 μH–5.6 mH；$R$: 1 mΩ–400 Ω（关断电阻开路） |

**表 2：0.2 s 仿真对比（i7-7700K @ 4.20 GHz）[pdf:p7 Table II]**
| 指标 | DSED (FA-DS+SVID) | 商业软件 (DOPRI) | 商业软件 (RADAU) |
|---|---|---|---|
| CPU 时间 / 计算点数 | 12.8 s / 101874 | 13420 s / 196061 | 16158 s / 189880 |
| 单步耗时（原值） | 0.000174 s | 0.068 s | 0.085 s |
| 网侧电流 / HVDC 电压 / LVDC HFT 电流误差 | 7.04e-6 / 5.37e-7 / 4.65e-5 | 1.30e-5 / 2.86e-7 / 8.42e-5 | 1.17e-5 / 1.45e-7 / 6.85e-5 |

- **FFT 与消融**：0.1–0.2 s 网侧电流 FFT 中 50 Hz（100%）、150 Hz（3.964%）、THD（12.89%）一致，19150/20050/20850 Hz 峰值为商业软件 0.7783%/0.5706%/0.7464% 对比 DSED 0.7774%/0.5698%/0.7467% [pdf:p7 Fig. 7]。$10^{-6}$–$10^{-3}$ 误差扫描总提速超 1000 倍（摘要/结论称 3 h→12 s），SVID 较无 SVID 的 DSED 贡献 5–8 倍 [pdf:p1]、[pdf:p8 Fig. 8]、[pdf:p10]。200 kHz 小算例一步延时在 200 kHz/1 MHz 均偏离，SVID 与未解耦基准及梯形法重合（未报误差数值）[pdf:p9 Fig. 13]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 定位 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 元信息、离线定位、578 开关/72 HFT 规模与千倍加速 |
| [pdf:p2] | Sec. I–II, Eq. (1) | 高维复杂度、一步延时缺陷、Eq. (1) 与开关模型 |
| [pdf:p3] | Sec. II-B, Figs. 1–2, Eqs. (2)–(7) | 电容分割与解耦方程；**必看 Fig. 2**（矩阵在图像层） |
| [pdf:p4] | Sec. II-B–C, Fig. 3, Eqs. (8)–(15) | 子/电容系统框图（Fig. 3）、泰勒积分与递推步骤 1–3 |
| [pdf:p5] | Sec. II-C–D, Fig. 4, Sec. III | 非线性/刚性/ESR 局限；**必看 Fig. 4**（五步流程图） |
| [pdf:p6] | Sec. III-A–B, Fig. 5, Table I | **必看**：四端口 SST 拓扑（Fig. 5）与图像表 Table I |
| [pdf:p7] | Sec. III-B–C, Figs. 6–7, Table II, Eq. (16) | **必看**：波形（Fig. 6）、图像表 Table II 与 FFT |
| [pdf:p8] | Sec. III-C–E, Figs. 8–10 | **必看**：耗时–误差消融（Fig. 8）、双环（Fig. 9）与实物 |
| [pdf:p9] | Sec. III-E–F, Figs. 11–13 | **必看**：实验对比（Fig. 11）、小算例（Fig. 12–13）与 DFS |
| [pdf:p10] | Sec. III-F, IV, Refs [1]–[34] | 加速比规律、结论与文献 [1]–[34]（含商业软件 [8]–[10]） |
| [pdf:p11] | Biographies | 五位作者履历与 DSIM 开发背景 |
