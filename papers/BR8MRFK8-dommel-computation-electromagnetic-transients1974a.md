# Computation of Electromagnetic Transients

**作者**：Hermann W. Dommel, W. Scott Meyer
**出处**：Proceedings of the IEEE, vol. 62, no. 7, pp. 983–993, July 1974（Invited Paper）
**年份**：1974
**DOI**：10.1109/proc.1974.9550
**Zotero key**：BR8MRFK8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：阐述电力系统电磁暂态（微秒级 TRV、毫秒级操作过电压、周波级铁磁/次同步谐振）的通用数字时域解法并以实测检验；仅论数字法，不评与 TNA 优劣（模拟/混合见同期 Krause 等）[pdf:p1 Sec. I]、[pdf:p8–p9 Sec. XI]。

**方法机制**：
- **单相节点法**：对比 Bewley 网格、Bergeron 特征线、短截线（无串补电容等效）与绝对稳定隐式梯形法（适配刚性系统）；因含开关与非线性须时域求解 [pdf:p1–p2 Sec. II]。以节点电压为状态量，L/C 用梯形法、无损线用 d'Alembert 不变量 $v+Zi$，按未知节点 A 与接地源 B 分块；步外（及开关/斜率切换时）对稀疏 $[G_{AA}]$ 有序三角分解，步内回代并刷新历史，初值置零或线性稳态预置 [pdf:p2–p3 Sec. III]。
- **多相与频变**：耦合电感与多相 π 链矩阵化 [pdf:p3–p4 Sec. IV]；多相分布线经实常 $[S]$、$[Q]$ 转模域解耦再返相域装配子块 [pdf:p4 Sec. IV]、[pdf:p9–p10 Appendix]。平衡 M 相线用 Karrenbauer 实变换（模 1 为地回/零序）[pdf:p4–p5 Sec. V]，零序互耦双回线用 6×6 实阵 [pdf:p5–p6 Sec. VI]；大地频变借 Snelson 变换化为时域卷积，预算逆傅里叶权重 $a_1(u)$、$a_2(u)$ [pdf:p6–p7 Sec. VII]。
- **非线性与设备**：单非线性电阻（及磁链梯形积分转化电感）用补偿法求 Thevenin 交点，分布线分隔子网可独立解；多非线性与理想开关用网络缩减法，饱和电感常用 2–3 段分段线性免迭代 [pdf:p7–p8 Sec. VIII]。限流间隙避雷器用固定伏秒源或动态滞回 [pdf:p8 Sec. IX]；发电机用 $X_d''$ 后 $E''$，变压器建漏感 $[L]^{-1}$、线性励磁与端口饱和电感 [pdf:p8 Sec. X]。

**精确边界**：
- **已验证**：267 km 双回线与 CDC-6400 耗时 [pdf:p5–p6 Sec. VI]；500 kV 地回模参数 [pdf:p7 Table I]；CIGRE 13.05 基准及直流 13.2 km 冲击、345 kV TRV 与甩负荷 7 次谐波实测 [pdf:p8–p9 Sec. XI]。
- **前置条件**：① 固定 Δt，历史按整步 τ/Δt 举例，未展非整步插值 [pdf:p2–p3 Sec. III]；② 集中电阻（R/2 两端或 R/4–R/2–R/4）与衰减因子 $\exp(-R'\tau/2L')$ 要求常 R≪Z [pdf:p1–p3 Sec. II–III]；③ 多相解耦假定实常频无关 $[S]$、$[Q]$ 且 $[Z'] [Y']$ 可对角化（脚注 2 未见证明）[pdf:p4 Sec. IV]、[pdf:p9–p10 Appendix]；④ 并联电抗器未换位线受静电不平衡影响，平衡假设失效 [pdf:p5 Sec. V]；⑤ $v_{\text{rms}}$–$i_{\text{rms}}$ 转磁链-电流忽略磁滞与频变 [pdf:p8 Sec. X]；⑥ $[Q]=[S]_t^{-1} [D]$ 仅适于互异特征值，不适于 M−1 重根平衡线 [pdf:p10 Appendix]。
- **未涵盖/未报告**：变压器磁滞、频变与层间/对箱电容耦合超范围；高压侧综合负荷无数据未建模 [pdf:p8 Sec. X]；未评与 TNA 经济性 [pdf:p1 Sec. I]；Fig. 10–12 未报 Δt、机时、直流电压等级及 Fig. 11–12 定量误差 [pdf:p8–p9 Sec. XI]；任意波形避雷器陡度无统一定义 [pdf:p8 Sec. IX]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **单相与分块**：$i_{1-2}=(v_1-v_2)/R$；$i_{1-3}=(\Delta t/2L)(v_1-v_3)+I_{1-3}$，$I_{1-3}=[i_{1-3}+(\Delta t/2L)(v_1-v_3)]_{t-\Delta t}$；$i_{1-4}=(2C/\Delta t)(v_1-v_4)+I_{1-4}$，$I_{1-4}=-[i_{1-4}+(2C/\Delta t)(v_1-v_4)]_{t-\Delta t}$ [pdf:p2 Eq. (2)–(9)]；无损线 $Z=\sqrt{L'/C'}$、$a=1/\sqrt{L'C'}$、$\tau=l/a$，$i_{1-5}=v_1/Z+I_{1-5}(t-\tau)$，$I_{1-5}=[-v_5/Z-i_{5-1}]_{t-\tau}$；分块 $[G_{AA}] [v_A]=[i_A]-[I_A]-[G_{AB}] [v_B]$ [pdf:p2–p3 Eq. (10)–(17)]。
- **多相与频变**：$[i_{1-2}^p]=[Z^p]^{-1} [v_1^p]+[I_{1-2}^p]$，$[Z^p]^{-1}=[Q] [Z^m]^{-1} [S]^{-1}$ [pdf:p4 Eq. (20)–(21)]；平衡 M 相模 1 为 $Z'_s+(M-1)Z'_m$、$C'_s+(M-1)C'_m$，余模 $Z'_s-Z'_m$、$C'_s-C'_m$ [pdf:p5 Eq. (25)–(26)]；无电导线 $[Q]=[C'] [S] [D]$，$Z_{mi}=(d_i/\omega)\sqrt{-\text{Re}\gamma_i^2}$、$\tau_{mi}=(l/\omega)\sqrt{-\text{Re}\gamma_i^2}$、$R_{mi}=(d_i/\omega)\text{Im}\gamma_i^2$ [pdf:p10 Eq. (46)–(51)]；频变线 $b_k=v_k-Z_1i_k$、$f_k=v_k+Z_1i_k$（$Z_1=Z(j\infty)$），$b_k(t)=\int_0^\infty[a_1(u)f_m(t-u)+a_2(u)f_k(t-u)]du$，$v_1-Z_1i_{1-5}=b_1(t)$ [pdf:p6–p7 Eq. (30)–(32)]。
- **非线性与变压器**：补偿 $[v]=[e^0]-[z]i_{km}$（$z_{th}=z_k-z_m$）[pdf:p7 Eq. (33)]；无阻双绕组 $[L]^{-1}$ 对角 $j\omega Y$、$j\omega t^2Y$、非对角 $-j\omega tY$（直代 $\Delta t[L]^{-1}/2$）；含励磁取 $[Y]^{-1}=[R]+j\omega[L]$ [pdf:p8 Eq. (34)–(36)]。

**算例配置**：267 km 同塔串补双回线（塔高 14.6/25.6/36.6 m，水平距 11.1/17.3 m）在 CDC-6400 跑 Ref. 15 合闸仿真 [pdf:p5–p6 Sec. VI]；实测含直流双极并联 13.2 km 冲击（0–40 μs）及 345 kV Jaguara–Taquaril 线 TRV（0–1.0 ms）与甩负荷强 7 次谐波 [pdf:p8–p9 Sec. XI]、[pdf:p11 Ref. 36]。

**表 1：500 kV 线地回模频变参数（Table I，Carson 公式）[pdf:p7 Table I]**

| f [Hz] | $10^{-1}$ | $10^{0}$ | $10^{2}$ | $10^{4}$ | $10^{6}$ |
| --- | --- | --- | --- | --- | --- |
| R' [Ω/km] | 0.019 | 0.022 | 0.302 | 19.4 | 453.0 |
| L' [mH/km] | 5.50 | 4.82 | 3.46 | 2.29 | 1.77 |

**表 2：核心量化汇总**

| 项目 | 口径 | 原文值 | 依据 |
| --- | --- | --- | --- |
| 双回线 π | 平衡阵 vs 换位（15 节六相 π，前 2 周波 6 端峰） | 均差 7%（基 2.0 pu） | [pdf:p5 Fig. 5] |
| 双回线阵 | 分布参数 vs 15 节 π（前 2 周波端峰） | 均差约 10%（基 2.0 pu） | [pdf:p5 Fig. 6] |
| CDC-6400 | Ref. 15：分布参数 vs 15 节六相 π | 14 ms/步 vs 约 10 倍 | [pdf:p6 Sec. VI] |
| CIGRE 13.05 | 感性源合闸（TNA 间及数字间） | 约 ±5% 以内 | [pdf:p8 Sec. XI] |
| 甩负荷 | 345 kV 线线性初值 + 端口饱和电感 | 约 2 周波收敛 | [pdf:p9 Fig. 12] |
| 历史表 | τ=1 ms、Δt=100 μs 示例 | 保存最近 10 步 | [pdf:p3 Sec. III] |

> **原稿与扫描注记**：[pdf:p3 Sec. III] 称式 (11) 含反向波 $f(x+at)$，实见 [pdf:p2 Eq. (10)]；扫描层缺 [pdf:p7 Table I] 且将 [pdf:p8 Sec. XI] “±5 percent”误识为“55 percent”，本卡以页图核准。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与直看场景 |
| --- | --- | --- |
| [pdf:p1] | Sec. I–II、脚注 1 | 原题、单位、Invited Paper、尺度与 TNA 边界；核出处 |
| [pdf:p2] | Sec. II–III、Fig. 1、Eq. (1)–(10) | 节点 1、R/L/C 梯形支路、d'Alembert 解；核历史符号 |
| [pdf:p3] | Sec. III–IV、Eq. (11)–(17) | 特征线端式、有损近似、分块式与稀疏消元；核主循环 |
| [pdf:p4] | Sec. IV–V、Fig. 2、Eq. (18)–(24) | 相-模 Fig. 2、模/相式、Karrenbauer 阵；核变换阵 |
| [pdf:p5] | Sec. V–VI、Eq. (25)–(26)、Fig. 3–6 | 平衡模参数、双回塔形/换位与受端波形；核 Fig. 5–6 |
| [pdf:p6] | Sec. VI–VII、Eq. (27)–(31)、Fig. 7 | CDC-6400 耗时、零序 6×6 阵、Snelson 卷积；核卷积 |
| [pdf:p7] | Sec. VII–VIII、Table I、Eq. (32)–(33)、Fig. 8–9 | 500 kV Table I、补偿法、缩减阵与分段线性；核原表 |
| [pdf:p8] | Sec. VIII–XI、Eq. (34)–(36) | 避雷器、发变模型、饱和边界与 ±5%；核变压器与 ±5% |
| [pdf:p9] | Sec. XI–XII、Appendix、Fig. 10–12、Eq. (37)–(44) | 直流/TRV/谐波实测、结论与脚注 2；核三组波形 |
| [pdf:p10] | Appendix、Eq. (45)–(51)、Refs. 1–19 | QR 求解、$[Q]/[S]$ 重根限制、模参数 Eq. (51)；核重根 |
| [pdf:p11] | Refs. 19–43 | 参考文献 19–43（Carson 22、Snelson 24、Cunha 36） |
