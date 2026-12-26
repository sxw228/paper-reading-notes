# Flexible Numerical Integration for Efficient Representation of Switching in Real Time Electromagnetic Transients Simulation

**作者**：Kai Strunz
**出处**：IEEE Transactions on Power Delivery, Vol. 19, No. 3, pp. 1276–1283
**年份**：2004
**DOI**：10.1109/tpwrd.2004.824387
**Zotero key**：TN5WKIIU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向外部装备闭环测试的实时电磁暂态仿真要求单步计算在步长 $\tau$ 内完成，并在等间隔实时点 $t_{re}(k)=t_{re}(k-1)+\tau$ 输出解 [pdf:p1 Abstract]、[pdf:p2 Sec. II-C]。开关常发生在步长之间：基本非迭代法滞后一步更新导纳矩阵，引发误开关、错误潮流与非特征谐波 [pdf:p2 Sec. II-D]；双插值重同步单步需两次积分与两次插值，冲击实时约束 [pdf:p3 Sec. II-D]；CSSC 靠前向线性外推预测（大区间易失真），DSDI 用 $2\tau$ 梯形法后仍需二次后向插值 [pdf:p3 Sec. II-E]；若直接采用变步长重同步，常规梯形法或后向欧拉法的伴随离散电路（ADC）电导随步长变化，会迫使节点导纳矩阵 $\mathbf{G}(k)$ 重构，实时开销过高 [pdf:p1 Abstract]、[pdf:p4 Sec. III]。

### 方法机制（FIRST）
论文提出柔性数值积分重调整方法 FIRST（Flexible Integration for Readjustment in Simulation of Transients）：
1. **恒电导变步长积分**：以电感为例，采用权因子 $w \in [0,1]$ 的权重平均积分（$w=0$ 为后向欧拉，$w=1$ 为梯形法）与可变步长 $(1+x)\tau$，随 $x$ 调制 $w$ 保持 $(1+x)(2-w)$ 恒定，使 ADC 电导 $G_L$ 与 $\mathbf{G}(k)$ 不随步长变化 [pdf:p4 Sec. III-A]、[pdf:p5 Sec. III-C]。
2. **后向欧拉基准与精度补偿**：取 $(1+x)(2-w)=2$（$0 \le x \le 1$）锁定 $G_L=\tau/L$；常态（$x=0$）无数值振荡，放大步长时 $w=2-2/(1+x)$ 趋向梯形法（$x=1$ 时 $w=1$），以高阶精度抵消大步长误差，变步长仅在每状态变量增加 1 次乘法 [pdf:p4 Sec. III-A–III-B]、[pdf:p5 Sec. III-C–III-D]、[pdf:p8 Sec. V]。
3. **插值定位与次步重同步**：步长 $k$ 内按时间先后保留首个开关请求，后向线性插值至 $t_{si}(k)=t_{si}(k-1)+(1-x)\tau$ 并重初始化作为 $t_{re}(k)$ 输出；在随后首个无开关步 $k+1$ 按步长 $(1+x)\tau$ 积分直达 $t_{re}(k+1)$，免除前向预测外推与二次后向插值 [pdf:p5 Sec. III-D]。

### 精确边界条件
- **已验证范围**：四组理想源驱动的小规模电力电子电路波形验证（三组 50 μs，一组 250 μs 对比 CSSC）[pdf:p5–p7 Sec. IV]。
- **显式前置条件**：节点分析与 ADC 框架 [pdf:p1–p2 Sec. II-A–II-B]；步长限于 $[\tau,2\tau]$（$0 \le x \le 1$）且满足 $(1+x)(2-w)=2$ [pdf:p4 Sec. III-A]；重同步在无开关步执行，开关重初始化沿用引文 [13]、[14] [pdf:p3 Sec. II-D]、[pdf:p5 Sec. III-D]；$\mathbf{G}(k)$ 恒定指变步长重同步不改矩阵，开关自身通断电导变化沿用既有开关建模框架 [pdf:p1 Abstract]、[pdf:p2 Sec. II-D]、[pdf:p5 Sec. III-C]。
- **未涵盖或未报告**：电容/互感/分布参数线路的 FIRST 离散方程未列出 [pdf:p1 Sec. II-A]、[pdf:p4 Sec. III-A]；连续多步开关致延迟重同步或 $x>1$ 未讨论 [pdf:p4 Sec. III-A]、[pdf:p5 Sec. III-D]；实时软硬件平台、单步耗时、开销余量、闭环测试、开关通断电阻取值、RMSE/THD 等误差表及与 DSDI 的算例对比均未报告 [pdf:p5–p7 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与重同步对比
电感方程 $\mathrm{d}i_L/\mathrm{d}t=v_L/L$ [pdf:p1 Eq. (1)]，ADC 形式 $i_L(k)=G_L v_L(k)+\eta_L(k)$ [pdf:p1 Eq. (5)]，节点方程 $\mathbf{G}(k)\mathbf{v}(k)=\mathbf{j}(k)$ [pdf:p2 Eq. (9)]：

| 离散格式 | 步长与约束 | $G_L$ | $\eta_L(k)$ | 源页 |
|---|---|---|---|---|
| 梯形法 | $\tau$ | $\tau/(2L)$ | $i_L(k-1)+\frac{\tau}{2L}v_L(k-1)$ | [pdf:p1 Eq. (2)–(4)] |
| 后向欧拉 | $\tau$ | $\tau/L$ | $i_L(k-1)$ | [pdf:p2 Eq. (6)–(8)] |
| 权重平均 | $\tau$，$0 \le w \le 1$ | $\tau(2-w)/(2L)$ | $i_L(k-1)+\frac{\tau w}{2L}v_L(k-1)$ | [pdf:p4 Eq. (10)–(13)] |
| 变步长权重平均 | $\tau(1+x)$，$0 \le w \le 1$ | $\tau(1+x)(2-w)/(2L)$ | $i_L(k-1)+\frac{\tau(1+x)w}{2L}v_L(k-1)$ | [pdf:p4 Eq. (14)–(15)] |
| **FIRST** | $\tau(1+x)$，$(1+x)(2-w)=2$，$0 \le x \le 1$ | $\tau/L$ | $i_L(k-1)+x G_L v_L(k-1)$ | [pdf:p4 Eq. (16)–(19)] |

- **方法对照**：双插值单步 2 次积分 + 2 次插值 [pdf:p3 Sec. II-D]；CSSC（前向线性外推）、DSDI（$2\tau$ 梯形法+二次插值）与 FIRST（每状态变量 +1 次乘法直达 $t_{re}(k+1)$）均不因重同步改写 $\mathbf{G}(k)$ [pdf:p3 Sec. II-E]、[pdf:p4–p5 Sec. III-C–III-D]、[pdf:p8 Sec. V]。
- **六脉波解析基准（IV-C）**：$\bar{v}_{d0}=3\sqrt{3}\hat{v}_S/\pi$，$v^*=v/\bar{v}_{d0}$，$i^*=i/i_{Sd}$ [pdf:p7 Eq. (30)–(32)]。

### 验证算例参数与结果表
| 算例与激励 | 精确参数与步长 | 基线 | 原文报告核心结果（均无误差表） | 源页 |
|---|---|---|---|---|
| IV-A 全波二极整流：反相正弦源 Eq. (20)–(22)，$L$-$R$ 负载 | $\hat{v}_S=170$ V，$f_S=50$ Hz，$R=50$ Ω，$L=1$ mH，$\tau=50$ μs | Basic vs. FIRST | Basic 中 $i_R$ 正常但双管同导致 $i_{D1}$ 现 kA 尖峰（Fig. 11）；FIRST 准确处理同瞬时双管换流，消除尖峰（Fig. 12，单位 A） | [pdf:p5–p6 Sec. IV-A] |
| IV-B 强迫换流：正弦源 Eq. (23)，GTO + 续流管 D + $L$ | $\hat{v}_S=188$ kV，$f_S=50$ Hz，$L=100$ mH，$\tau=50$ μs | Basic vs. FIRST | 负脉冲关断 GTO 后，Basic 中 D 滞后 1 步致电感开路、$i_L$ 归零（Fig. 14）；FIRST 中 D 同瞬时导通维持 $i_L$（Fig. 15） | [pdf:p6 Sec. IV-B] |
| IV-C 六脉波 Graetz 桥：三相余弦源 Eq. (24)–(26)，无换流电抗，接 $i_{Sd}$ | $\hat{v}_S=188$ kV，$f_S=50$ Hz，$i_{Sd}=2$ kA，$\tau=50$ μs | FIRST vs. 理论 | $\omega_S t=0^\circ$ 时 $v_{ba}>0$ 使 D3 瞬时导通，$i_b^*$ 跃升至 1 p.u.；$v_d^*$ 为线电压弧包络且均值合 1 p.u.（$\bar{v}_{d0}$）；相电流居中于相电压半波（Fig. 17） | [pdf:p6–p7 Sec. IV-C] |
| IV-D 半波单管整流：正弦源 Eq. (33)，D 供 $L$ 与 $v_{Sd}$ | $\hat{v}_{Sa}=155$ V，$f_S=50$ Hz，$v_{Sd}=150$ V，$L=1$ mH，**$\tau=250$ μs** | FIRST vs. CSSC | 4–7 ms 内 CSSC 电流上升及峰值高于 FIRST（Fig. 19）；原文归因于 CSSC 在 $t_{re}(k+1)-x\tau$ 积分后外推，FIRST 直取 $t_{re}(k+1)$ 激励 | [pdf:p7–p8 Sec. IV-D] |

**原稿口径注记**：(1) Sec. II-E 末句将 DSDI 重同步终点印作 $t_{re}(k)$ [pdf:p3 Sec. II-E]，同页 Fig. 7 标为 $t_{re}(k+1)$ [pdf:p3 Fig. 7]；(2) 默认步长 50 μs [pdf:p5 Sec. IV]，仅 IV-D 改用 250 μs [pdf:p7 Sec. IV-D]；(3) 文本层缺失全部公式与多数单位，上文均据源页图核实 [pdf:p1–p7 Eq. (1)–(33)]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 页面内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 摘要；Sec. I–II-A；Fig. 1–2；Eq. (1)–(5) | 题录、电感方向与梯形法 ADC | 题录/收稿日（2002-12-31）与梯形法公式 |
| [pdf:p2] | Sec. II-A–II-D；Fig. 3–4；Eq. (6)–(9) | 后向欧拉、节点方程、实时约束与基本法 | 实时约束图（Fig. 3）与基本法误差（Fig. 4） |
| [pdf:p3] | Sec. II-D–II-E；Fig. 5–7 | 插值、CSSC 与 DSDI 重同步时序 | 三种重同步时序及 DSDI 文/图时刻微差 |
| [pdf:p4] | Sec. III–III-C；Fig. 8；Eq. (10)–(19) | FIRST 推导、$(1+x)(2-w)=2$ 曲线 | 核心方程 Eq. (10)–(19) 与 $w(x)$ 关系图 |
| [pdf:p5] | Sec. III-C–IV-A；Fig. 9–11；Eq. (20)–(22) | FIRST 时序、全波电路与 Basic 尖峰 | FIRST 时序（Fig. 9）、50 μs 与 kA 尖峰图 |
| [pdf:p6] | Sec. IV-A–IV-C；Fig. 12–16；Eq. (23)–(26) | FIRST 全波、强迫换流对比与六脉波电路 | 同瞬时双开关与强迫换流波形（Fig. 12、14–15） |
| [pdf:p7] | Sec. IV-C–IV-D；Fig. 17–19；Eq. (27)–(33) | 六脉波标幺图、半波电路与 FIRST/CSSC 对比 | 六脉波换流包络与 250 μs 偏差曲线及解释 |
| [pdf:p8] | Sec. IV-D（末）；Sec. V；Ref. [1]–[23]；作者简介 | 结论、23 篇引文与履历 | 结论口径及前期文献 [10]–[12]、[16]–[18] |
