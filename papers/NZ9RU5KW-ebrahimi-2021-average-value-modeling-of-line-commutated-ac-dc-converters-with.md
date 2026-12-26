# Average-Value Modeling of Line-Commutated AC–DC Converters With Unbalanced AC Network

**作者**：Seyyedmilad Ebrahimi, Navid Amiri, and Juri Jatskevich
**出处**：IEEE Transactions on Energy Conversion, Vol. 36, No. 4, pp. 3533–3544, Dec. 2021
**年份**：2021
**DOI**：10.1109/tec.2021.3084124
**Zotero key**：NZ9RU5KW
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
交直流电力系统（LCC-HVDC、分布式电源、同步机励磁等）中，不对称故障或电源/线路不平衡使电网换相整流器（LCR/LCC）运行于不平衡交流工况 [pdf:p1 Sec. I]。EMT 详细开关模型依赖小步长、过零检测与插值，在大系统或参数优化中计算开销大 [pdf:p1 Sec. I]；解析平均值模型（AAVM/动态相量）局限于单一推导工况，已有 PAVM 仅处理内部开关故障，尚未针对“交流网络不平衡引发的交流正负序谐波与直流纹波”建立统一模型 [pdf:p1–p2 Sec. I]。

### 方法机制
针对无中线三相交流—6 脉波 LCR—直流 RLC 滤波系统 [pdf:p2 Fig. 1]，本文扩展 PAVM 包含四步：
1. **不平衡与谐波分解**：假设交流源 $e_{abcs}$ 仅含基波且无零序，分解为正负序，用幅值不平衡度 $A_{\text{imb}}\in[0,100\%]$ 与负序相移 $\gamma_{\text{imb}}$ 表征 [pdf:p2 Sec. II-A]。不平衡下交流侧含 $n\in\{1,3,5,7,9,\dots\}$ 次正负序谐波，直流侧含以 2 次为主的 $h\in\{2,4,6,8,\dots\}$ 次纹波 [pdf:p3 Sec. II-A/B]。经 $\pm\theta_s$、$\pm n\theta_e$ 旋转 $qd$ 坐标系 Park 变换并周期平均提取交流正负序幅相，以傅里叶积分提取直流均值及 $h$ 次谐波幅相 [pdf:p4–p5 Sec. III, Figs. 3–4]。
2. **三维查表构建（Algorithm 1）**：将交流电流幅值比、相移、基波功率因数角及直流电压均值/谐波幅值比与相移定义为参数函数，以 $(A_{\text{imb}}, \gamma_{\text{imb}}, y_d)$ 为自变量由详细开关模型扫参一次性提取 3-D 查表 [pdf:p5–p6 Sec. IV-A, Fig. 5]。
3. **连续受控源接口**：输入 $e_{abcs}, v_{abcs}, i_{dc}$，查表并经逆 Park 变换重构至 $n^{\max}$ 次交流电流 $i_{abcs}$ 与至 $h^{\max}$ 次直流电压 $v_{dc}$ [pdf:p6–p7 Sec. IV-B, Fig. 6]；以交流受控电流源（部分软件并联缓冲电阻 $r_{\text{snub}}$）与直流受控电压源接入原生电路 [pdf:p6–p7 Fig. 7]。
4. **双谐波实现（PAVM-DH / PAVM-PH）**：谐波响应可用全时域微分方程（PAVM-DH）或稳态相量代数式（PAVM-PH）表示 [pdf:p3–p4 Sec. II-C]、[pdf:p7 Sec. V]。

### 精确边界条件
- **已验证范围**：① 60 Hz 永磁同步机 + 二极管 6 脉波 LCR（CCM-1，$r_l=32.78\ \Omega$），$t=2.13\text{ s}$ 断开 c 相（$A_{\text{imb}}: 0\to 50\%$），缩比实验与 Simulink/PLECS 对比验证 $n^{\max}=7, h^{\max}=2$ 时域波形与频谱 [pdf:p6–p8 Figs. 8–11]；② 5 s 暂态计算效率对比 [pdf:p9 Table I]；③ 1–180 Hz 正负序小信号输入阻抗对比详细模型与解析式 [pdf:p9–p10 Figs. 12–13]；④ $t=1.5\text{ s}$ 注入 3/10/23 Hz 衰减频率波动的次同步振荡时域验证 [pdf:p10–p11 Figs. 14–16]。
- **显式前置条件**：无中性线（无零序）；源电压仅含基波 [pdf:p2 Sec. II-A]；频域带宽上限为开关频率一半（60 Hz 六脉波为 180 Hz） [pdf:p9 Sec. V-C]；PAVM-PH 需软件支持动态与相量混合求解 [pdf:p9 Sec. V-B]；晶闸管 LCR 需增加触发角作第 4 维查表 [pdf:p6 Sec. IV-A]。
- **本文未涵盖或未报告**：晶闸管 LCR 算例验证 [pdf:p6]；DCM 或其他 CCM 子模式及任意 $(A_{\text{imb}},\gamma_{\text{imb}})$ 组合测试 [pdf:p7]；3-D 查表分辨率、离线建表耗时与内存 [pdf:p5–p6]；时域/频域定量误差指标（如 RMSE，仅图形对比） [pdf:p8–p11]；实时 HIL（RTDS/Opal-RT/FPGA）实测或多换流器大电网闭环算例 [pdf:p1 Sec. I]、[pdf:p11 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **电源不平衡度与相移**：$A_{\text{imb}} = \frac{E_{\text{neg}}}{E_{\text{pos}} + E_{\text{neg}}} \times 100[\%]$ [pdf:p2 Eq. (4)]；$\gamma_{\text{imb}} = \tan^{-1}(\bar{e}_{ds}^{-s}/\bar{e}_{qs}^{-s})$ [pdf:p4 Eq. (30)]。
- **谐波相量代数式（PAVM-PH）**：$(r_s + jn\omega_e L_s)\vec{\mathbf{i}}_{abcs,\text{pos/neg}}^n = -\vec{\mathbf{v}}_{abcs,\text{pos/neg}}^n\ (n\neq 1)$ [pdf:p3 Eq. (20)]；$(r_f + jh\omega_e L_f)\vec{i}_{dc}^h = \vec{v}_{dc}^h - \vec{v}_{net}^h$，$\vec{v}_{net}^h = (\vec{i}_{dc}^h - \vec{i}_{net}^h)/(jh\omega_e C_f)$ [pdf:p4 Eq. (22)]。
- **动态导纳与 3-D 参数函数**（自变量 $A_{\text{imb}}, \gamma_{\text{imb}}, y_d$） [pdf:p5 Eqs. (37)–(42)]：
  $y_d = \bar{i}_{dc}/\|\bar{\mathbf{v}}_{qds}^{1,+e}\|$；$w_{i,\text{pos}}^n = \|\bar{\mathbf{i}}_{qds}^{n,+e}\|/\bar{i}_{dc}$；$w_{i,\text{neg}}^n = \|\bar{\mathbf{i}}_{qds}^{n,-e}\|/\bar{i}_{dc}$；$\varphi_{\text{pos}}^1 = \tan^{-1}(\bar{i}_{ds}^{1,+e}/\bar{i}_{qs}^{1,+e})$；$w_{v,dc}^0 = \bar{v}_{dc}/\|\bar{\mathbf{v}}_{qds}^{1,+e}\|$；$w_{v,dc}^h = V_{dc}^h/\|\bar{\mathbf{v}}_{qds}^{1,+e}\|$。
- **交直流输出重构** [pdf:p6 Eqs. (49), (51)–(53)]：
  $\mathbf{i}_{abcs} = \sum_{n=1}^{n^{\max}} \{ [\mathbf{K}_s(n\theta_e)]^{-1}\bar{\mathbf{i}}_{qds}^{n,+e} + [\mathbf{K}_s(-n\theta_e)]^{-1}\bar{\mathbf{i}}_{qds}^{n,-e} \}$；$v_{dc} = w_{v,dc}^0\|\bar{\mathbf{v}}_{qds}^{1,+e}\| + \sum_{h=2}^{h^{\max}} w_{v,dc}^h\|\bar{\mathbf{v}}_{qds}^{1,+e}\|\cos(h\theta_e + \theta_{v,dc}^h)$。
- **次同步振荡频率扰动**：$f_e = 60 + f_e^{ocs} u(t-1.5)$，$f_e^{ocs} = 6e^{-0.5t}\sin(6\pi t) + 3e^{-0.7t}\sin(20\pi t) + 3e^{-t}\sin(46\pi t)$（原稿上标写作 $f_e^{ocs}$，衰减指数为 $t$ 而非 $t-1.5$） [pdf:p10 Eqs. (56)–(57)]。

### 实验与仿真配置
- **硬件参数** [pdf:p6–p7 Sec. V]、[pdf:p11 Appendix]：8 极永磁同步发电机（60 Hz，电压常数 $0.153\text{ V}\cdot\text{s/rad}$，$r_s = 0.748\ \Omega$，$L_d = 6.06\text{ mH}$，$L_q = 7.6\text{ mH}$）；二极管 LCR（$R_{on} = 0.09\ \Omega$，$V_{on} = 0.637\text{ V}$）；直流滤波器（$r_f = 0.605\ \Omega$，$L_f = 12.40\text{ mH}$，$C_f = 470\ \mu\text{F}$）；阻性负载 $r_l = 32.78\ \Omega$（CCM-1）。
- **仿真配置** [pdf:p7 Sec. V]、[pdf:p9 Sec. V-B]：MATLAB/Simulink（2018）+ PLECS 3.7（详细模型用 CCPD 发电机与半导体开关；PAVM 用 $qd$ 发电机，$n^{\max}=7, h^{\max}=2$）；统一求解器 `ode23tb`（最大步长 $10^{-3}\text{ s}$，相对/绝对容限 $10^{-3}$）；Intel Core i7-4510U @ 2.00 GHz CPU。

### 核心量化结果（5 s 暂态计算性能对比）
下表据源 PDF 第 9 页 Table I 原图补录（PDF 文本层该表空白，数字与 Sec. V-B 正文一致） [pdf:p9 Table I, Sec. V-B]：

| 模型（Model） | CPU 耗时 (s) | 仿真步数 | 平均步长 ($\mu$s) | 相对详细开关加速比 |
| --- | --- | --- | --- | --- |
| Detailed Switching | 8.43 | 25,733 | 194 | 1.0×（基线） |
| Proposed PAVM-DH | 3.17 | 15,323 | 326 | ~2.66× |
| Proposed PAVM-PH | 0.65 | 5,046 | 990 | ~13×（原文称 almost 13 times [pdf:p10]） |

- **波形、频谱与阻抗核验**：c 相断线（$A_{\text{imb}}=50\%$）后直流 2 次谐波幅值超过直流均值，4/6/8 次较小，交流 7 次谐波已很小，PAVM（$n^{\max}=7, h^{\max}=2$）在波形与频谱上与详细模型及实验高度吻合 [pdf:p7–p8 Figs. 8–11]；1–180 Hz 正负序小信号输入阻抗与详细模型一致，显著优于忽略非理想特性的解析式 Eqs. (54)–(55) [pdf:p9–p10 Figs. 12–13]。
- **原稿微差注记**：Fig. 9 图注称“at the moment of fault”（故障在 $t=2.13\text{ s}$），但横轴为 $2.168\text{–}2.18\text{ s}$ 故障后稳态不平衡放大段 [pdf:p8 Fig. 9]；Fig. 6 生成 $\bar{\mathbf{v}}_{qds}^{1,+s}$ 的模块标为 `Eq. (31)`（实际对应以 $\theta_s$ 旋转的 $qd_{+s}$ 变换） [pdf:p7 Fig. 6]；Sec. IV-B 存在拼写 `asuumed`、Sec. V-A 百分号前置 `%50` [pdf:p6–p7]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产编号 | 页面展示内容概要 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 题名、Abstract、Sec. I | 元数据、IEEE TEC 2021 卷期页、背景与 AAVM/PAVM 综述 | 核对出处与问题定位 |
| [pdf:p2] | Sec. I 续、Fig. 1、Sec. II-A、Eqs. (1)–(7) | 三相不平衡交流—LCR—直流滤波主电路（Fig. 1）；$A_{\text{imb}}$ 与正负序展开 | 核对系统拓扑与 $A_{\text{imb}}$ |
| [pdf:p3] | Sec. II-A/B/C、Fig. 2、Eqs. (8)–(21) | 直流谐波相量图（Fig. 2）；交直流时域方程与交流相量式 Eq. (20) | 核对 PAVM-DH/PH 方程 |
| [pdf:p4] | Sec. II-C 续、Sec. III、Fig. 3、Eqs. (22)–(33) | 直流相量式 Eq. (22)；傅里叶分解；正负序电源 $qd_{\pm s}$ 相量图（Fig. 3） | 核对参考系与 $\gamma_{\text{imb}},\delta$ |
| [pdf:p5] | Sec. III 续、Fig. 4、Sec. IV-A、Eqs. (34)–(42) | $n$ 次谐波 $qd_{\pm e}^n$ 相量图（Fig. 4）；参数函数与动态导纳 $y_d$ | 核对参数函数定义 |
| [pdf:p6] | Sec. IV-A 续、Fig. 5 (Alg. 1)、Sec. IV-B、Eqs. (43)–(53) | 离线建表伪代码（Alg. 1）；晶闸管扩展；重构式 Eqs. (43)–(53)；实验台简介 | 核对扫参流程与重构式 |
| [pdf:p7] | Fig. 6、Fig. 7、Sec. V 续、Sec. V-A | 扩展 PAVM 信号流框图（Fig. 6）；受控源与 $r_{\text{snub}}$ 接口（Fig. 7）；断相配置 | 核对信号流与电路接口 |
| [pdf:p8] | Figs. 8–11、Sec. V-A 续 | c 相断线（$t=2.13\text{ s}$）8 通道波形（Fig. 8）、局部放大（Fig. 9）及交直流频谱（Figs. 10–11） | 核验暂态与谐波吻合度 |
| [pdf:p9] | Table I、Sec. V-B/C、Eqs. (54)–(55) | 5 s 暂态性能对比表（Table I，文本层空白须看原图）；`ode23tb` 配置；解析阻抗式 | 核对 Table I 与频域方法 |
| [pdf:p10] | Figs. 12–14、Sec. V-C/D、Eqs. (56)–(57) | 1–180 Hz 正负序输入阻抗（Figs. 12–13）；次同步振荡 Eqs. (56)–(57) 与响应（Fig. 14） | 核对阻抗与次同步响应 |
| [pdf:p11] | Figs. 15–16、Sec. VI、Appendix、Refs [1]–[17] | 次同步振荡交直流放大图（Figs. 15–16）；结论；Appendix 完整电路参数 | 核对 Appendix 参数基准 |
| [pdf:p12] | Refs [18]–[38]、作者简介 | 参考文献续及作者履历 | 追溯前序 PAVM [23]–[29] |
