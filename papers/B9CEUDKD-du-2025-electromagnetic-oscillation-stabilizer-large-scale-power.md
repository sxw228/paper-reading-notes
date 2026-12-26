# Electromagnetic Oscillation Stabilizer for Large-Scale Power Electronics-Dominated Power Systems in LTP Framework - Part I: Functional Derivative-Based Measures of Modal Controllability and Observability

**作者**：Buyang Du, Jianhang Zhu, Jiabing Hu, Zeren Guo, Yingbiao Li, and Jianbo Guo
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 11, pp. 17172–17185
**年份**：2025
**DOI**：10.1109/tpel.2025.3588571
**Zotero key**：B9CEUDKD

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模电力电子化电力系统（PEPS）受变流器不对称控制与 LCC-HVDC 开关谐波影响，稳态含多频率分量（MFC），属非线性时间周期（NLTP）系统 [pdf:p1 Abstract] [pdf:p2 Sec. I-A1]。电磁振荡稳定器（EOS）设计分两步：选定最优安装位置（控制点与反馈信号）及设计结构参数；本文为 Part I，专攻第一步 [pdf:p1 Abstract] [pdf:p2 Sec. I-A2]。基于状态空间平均模型（SAM）的 LTI 模态可控性测度（MOC）与模态可观性测度（MOO）因忽略高低频耦合而失真；基于谐波状态空间模型（HSSM）或动态相量模型（DPM）的 LTI 测度随截断阶数 $H$ 增大面临维数灾难；现有 LTP 判据（Kalman、Hewer）仅给二值定性结论，无法定量排序 [pdf:p2–p3 Sec. I-A1–I-A3]。

### 方法机制
1. **Floquet–Lyapunov 对角化**：将 PEPS 线性化为 $T$ 周期 LTP 状态空间模型（LTP-SSM），经 $\Phi(t,0)=U(t)e^{Jt}V(0)$ 与 $x(t)=U(t)z(t)$ 化为时不变 Jordan 形 $J$，对角元为 Floquet 指数 $\lambda_i$ [pdf:p3–p4 Sec. II-A]。
2. **泛函导数与 Hilbert 范数定量测度**：零初值下建立 $u_k\in L^2[0,T]$ 到 $z_i(t)$ 的泛函映射，求泛函导数得 $T$ 周期灵敏度 $m_c^{(i,k)}(\tau)=V_i(\tau)B_k(\tau)$，取 $L^2[0,T]$ 诱导范数定义常数 LTP-MOC（$M_c^{(i,k)}$），由对偶原理定义 LTP-MOO（$M_o^{(i,j)}$）[pdf:p5 Sec. III-A]。
3. **理论衔接与求解流程**：证明新判据（Theorem 3）与 Hewer 判据（Theorem 1）等价，时不变下退化为 LTI 测度 $|V_iB_k|$ 与 $|C_jU_i|$ [pdf:p5–p6 Sec. III-B]。求解分四步：4 阶 Runge–Kutta（步长 $10^{-5}$）算 $\Phi(t,0)$、QR 法求 $\Phi(T,0)$ 特征分解、求 $U(t)$ 与 $V(t)$、积分算 MOC 与 MOO，总复杂度 $O(n^4)$ [pdf:p5 Sec. III-A]。
4. **对偶验证与选址原则**：MOO 由仿真与 HIL 的 Prony 幅值 $A_{\text{norm}}$ 和能量平方根 $\sqrt{E_{\text{norm}}}$ 验证；MOC 经证明等价于对偶系统 $-\lambda_i$ 的 MOO（$M_{Do}^{(i,k)}=M_c^{(i,k)}$）后在对偶系统验证 [pdf:p7–p8 Sec. IV-B] [pdf:p10 Sec. IV-C] [pdf:p12 Appendix A]。选址遵循“高 MOC 与高 MOO”及“便于后续设计与实施（避免广域控制）”两原则 [pdf:p11 Sec. IV-D]。

### 精确边界条件
- **已验证范围**：含 $\pm 800\text{ kV}$、8 GW 分层接入 LCC-HVDC（4 组 12 脉动换流器）、5 座光伏（等效 VSC）及 2 座火电的实际 PEPS（393 状态变量），验证 PV 电站 T 端电压控制（TVC）由 $(1,100)$ 切至 $(4.7,470)$ 诱发的 $\lambda_{1,2}=0.43\pm j73.59$，对比 SAM 与 HSSM（$H=10,11,12,13$）[pdf:p6–p10 Sec. IV-A–IV-C]。HIL 仅含 Fig. 2 绿虚线子网（PV 电站 T 控制器跑 DSP TMS320F28335，其余在 RT-LAB OP5600 运行，步长 $40\ \mu\text{s}$，采样 10 kHz），外部按潮流等值为电压源 [pdf:p6 Fig. 2] [pdf:p8 Sec. IV-B3]。
- **显式前置条件**：$A(t)$、$B(t)$、$C(t)$ 为 $T$ 周期连续有界 $L^2[0,T]$ 矩阵 [pdf:p3–p4 Sec. II]；所有 Floquet 指数互异（无重特征值）以保证 $V(t)=U^{-1}(t)$ [pdf:p4 Sec. II-A] [pdf:p12 Sec. VI]；跨物理量输出统一标幺并归一化至 $[0,1]$，多频输出计算 $A_{\text{norm}}$ 仅取主导频率分量 [pdf:p7–p8 Sec. IV-B2]。
- **本文未涵盖或未报告**：EOS 结构参数与闭环抑振留待 Part II [pdf:p1 Abstract] [pdf:p12 Sec. VI]；重特征值留作未来工作 [pdf:p12 Sec. VI]；未做 DPM 实测对比（援引与 HSSM 等价）[pdf:p6 Sec. IV-B]；未对 393 阶全网做完整 HIL，未单列 MOC 的 HIL 实验；未解释同为 $O(n^4)$ 的 SAM-MOO CPU 耗时（21 s）何以高于 LTP-MOO（1 s）[pdf:p10 Table II]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **LTP 模型与对角化** [pdf:p3–p4 Eq. (1)–(7)]：$\dot{x}=A(t)x+B(t)u$，$y=C(t)x$（$x\in\mathbb{R}^n$，$u\in\mathbb{R}^p$，$y\in\mathbb{R}^q$）；$\Phi(t,0)=U(t)e^{Jt}V(0)$，$\dot{U}=A(t)U-UJ$，$V=U^{-1}$；经 $x=U(t)z$ 得 $\dot{z}=Jz+V(t)B(t)u$。
- **泛函导数与 LTP-MOC、LTP-MOO** [pdf:p5 Eq. (18)–(23)]：$\delta z_i[u_k]/\delta u_k=e^{\lambda_i(t-\tau)}V_i(\tau)B_k(\tau)$（原稿 Eq. (16) 求和上限印作 $n$，Sec. II 定义输入维数为 $p$）[pdf:p3 Eq. (1)] [pdf:p5 Eq. (16)]；
  $$M_c^{(i,k)}=\sqrt{\int_0^T V_i(\tau)B_k(\tau)B_k^H(\tau)V_i^H(\tau)\,d\tau},\quad M_o^{(i,j)}=\sqrt{\int_0^T C_j(\tau)U_i(\tau)U_i^H(\tau)C_j^H(\tau)\,d\tau}$$
  归一化 MOO 为 $M_{o\_\text{norm}}^{(1,j)}=M_o^{(1,j)}/\max_j M_o^{(1,j)}$ [pdf:p7 Eq. (25)]。
- **对偶系统与等价性** [pdf:p10 Eq. (26)] [pdf:p12 Eq. (31)–(33)]：$\dot{\psi}=-A^T(t)\psi+C^T(t)\eta$，$\mu=B^T(t)\psi$，满足 $J_D=-J$、$U_D^T(t)=V(t)$ 及 $M_{Do}^{(i,k)}=M_c^{(i,k)}$（原稿 p10 先写 $M_{Do}^{(i,j)}$ 后接 $M_{Do}^{(i,k)}=M_c^{(i,k)}$；p12 将 Eq. (30) 误引作 Eq. (29)）。

### 实验与仿真配置
- **系统参数与工况** [pdf:p6 Sec. IV-A] [pdf:p10 Table IV–V]：LCC-HVDC 额定 8 GW、出力 6000 MW（经 B、E 接入，换流变 1200 MVA、525 kV 对 170 kV、$L_{Ti}=0.18\text{ p.u.}$，$L_d=0.3\text{ H}$，DVC $(4.6,20)$，PLL $(10,50)$）；5 座光伏出力 T=1400、U=240、V=50、W=320、X=150 MW（VSC $U_{\text{base}}=690\text{ V}$、$U_{\text{dcbase}}=1200\text{ V}$，DVC $(3,100)$，TVC 初始 $(1,100)$，PLL $(30,750)$，PSCC $(0.35,50)$，NSCC $(0.30,50)$）；火电 R=180、S=220 MW。
- **计算与实验平台** [pdf:p6–p8 Sec. IV-B] [pdf:p10 Sec. IV-B4]：LTP-SSM 与 SAM 阶数 $n=393$，HSSM 阶数 $(2H+1)n$；CPU 为 i7-12700（2.10 GHz）+ 64 GB RAM；离线仿真在 MATLAB 与 Simulink 于 4 s 切 TVC 至 $(4.7,470)$；HIL 为 RT-LAB OP5600（双 i7 6-Core 3.3 GHz，步长 $40\ \mu\text{s}$）+ DSP TMS320F28335（10 kHz）。

### 核心量化结果汇总
| 对比维度 | LTP-MOO | SAM-MOO | HSSM-10 | HSSM-11 | HSSM-12 | HSSM-13 | 证据页码 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 准确性 | 准确（$\checkmark$） | 失真（$\times$） | 失真（$\times$） | 失真（$\times$） | 准确（$\checkmark$） | 准确（$\checkmark$） | [pdf:p9–p10 Fig. 13–14] [pdf:p10 Table II–III] |
| 复杂度 | $O(n^4)$ | $O(n^4)$ | $O(21^4 n^4)$ | $O(23^4 n^4)$ | $O(25^4 n^4)$ | $O(27^4 n^4)$ | [pdf:p10 Table II–III] |
| CPU 耗时 | 1 s | 21 s | 379 s | 502 s | 640 s | 809 s | [pdf:p10 Table II–III] |

- **MOO 与 Prony 数值** [pdf:p7–p8 Sec. IV-B2–IV-B3] [pdf:p8 Table I]：$\lambda_{1,2}=0.43\pm j73.59$ 对应频率 $(73.59/(2\pi)\pm 50n)\text{ Hz}$。EMTM 仿真中 $U_{t\_T}$（138 Hz）MOO=0.54、Prony 幅值 0.012 p.u.、能量 0.20 p.u.；$i_{fd-T}^p$ MOO=1.00，Prony 幅值 0.020 p.u.（38 Hz）与 0.0059 p.u.（238 Hz）、能量 0.57 p.u.（38 Hz）与 0.051 p.u.（238 Hz）。HIL 中 $U_{t\_T}$ 振荡 130 Hz，$i_{fd-T}^p$ 振荡 30 Hz 与 230 Hz，$A_{\text{norm}}$ 与 LTP-MOO 排序吻合 [pdf:p8–p9 Fig. 10–12]。
- **最终选址与微差注记** [pdf:p10–p11 Fig. 15] [pdf:p11 Sec. IV-D]：最优反馈为 PV 电站 T 的 $i_{fd-T}^p$ 或 $i_{fq-T}^p$；虽 LCC-HVDC 侧 $u_{dciNL}^c$ 的 MOC 最高，为免广域 EOS 改选本地 $U_{t\_T}^c$。另注：Fig. 3 与 Fig. 4 图注括号将反馈信号标作 inputs、控制点标作 outputs，与图内图例及正文方向相反 [pdf:p2 Fig. 1] [pdf:p6 Fig. 3] [pdf:p7 Fig. 4]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 图表资产 | 展示内容与关键证据 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 首页元信息、Abstract、Nomenclature | 论文全题、作者单位、DOI 及符号缩写表 | 核对 Part I 身份与全局符号 |
| [pdf:p2] | Nomenclature 续、Sec. I-A1–I-A2、Fig. 1 | 建模综述；Fig. 1 EOS 两步设计与 MOC、MOO 对应框图 | 核对 EOS 架构与输入输出定义 |
| [pdf:p3] | Sec. I-A3–I-C、Sec. II、Eq. (1) | LTI 与 LTP 文献缺口、两大贡献、LTP-SSM 定义 | 核对理论前提与贡献边界 |
| [pdf:p4] | Sec. II-A–II-C、Eq. (2)–(15)、Theorem 1–2 | Floquet–Lyapunov 对角化、LTI 测度、Hewer 判据 | 复核无重特征值假设与经典公式 |
| [pdf:p5] | Sec. III-A–III-B、Eq. (16)–(23)、Theorem 3 | 泛函导数、Hilbert 范数测度定义、四步算法与证明 | 必看原图：文本层缺根号积分符且乱码 |
| [pdf:p6] | Sec. III-B 续、Eq. (24)、Sec. IV-A–IV-B、Fig. 2–3 | LTI 退化证明；Fig. 2 PEPS 单线图；Fig. 3 LCC-HVDC 拓扑与控制 | 核对电网拓扑、HIL 子网与 LCC 候选点 |
| [pdf:p7] | Sec. IV-B1–IV-B2、Eq. (25)、Fig. 4–7 | Fig. 4 VSC 控制图；Fig. 5 验证框图；Fig. 6 特征值；Fig. 7 仿真 FFT | 核对 VSC 候选点与仿真频谱 |
| [pdf:p8] | Sec. IV-B2–IV-B3、Table I、Fig. 8–10 | Table I（图片表）MOO 与 Prony 数值；Fig. 8 柱状图；Fig. 9–10 HIL 台与波形 | 必看原图：Table I 仅在页图；看示波器实拍 |
| [pdf:p9] | Sec. IV-B3–IV-B4、Fig. 11–14 | Fig. 11–12 HIL 波形与对比；Fig. 13–14 SAM 与 HSSM-13 对比 | 核查 SAM 误判及 HSSM-13 吻合度 |
| [pdf:p10] | Sec. IV-B4 续、Sec. IV-C、Eq. (26)、Table II–V、Fig. 15 | Table II–V（图片表）耗时与系统参数；Eq. (26) 对偶系统；Fig. 15 MOC 对比 | 必看原图：四张图片表及 MOC 排序 |
| [pdf:p11] | Sec. IV-D、Sec. V、Sec. VI（前半） | EOS 本地选址决策；大规模 PEPS 适用性讨论（MMC 需 $H=6$，不平衡 VSC 需 $H=10$） | 核对放弃 $u_{dciNL}^c$ 的工程权衡 |
| [pdf:p12] | Sec. VI（后半）、Appendix A、Eq. (27)–(33)、Ref. [1]–[11] | 结论、Part II 预告与重特征值局限；附录对偶证明；前 11 条文献 | 核对对偶证明与局限声明 |
| [pdf:p13] | References [12]–[54]、第一作者简介 | 参考文献 [12]–[54] 与 Buyang Du 简介 | 溯源前作 [14][16][18] 及控制文献 |
| [pdf:p14] | 其余作者简介 | 其余 5 位作者简介（无正文图表） | 了解作者团队背景 |
