# Modeling Methodology Based on Fast and Refined Neural Networks for Non-Isolated DC–DC Converters With Configurable Parameter Settings

**作者**：Hanchen Ge, Zhihong Huang, and Zhicong Huang
**出处**：IEEE Journal on Emerging and Selected Topics in Circuits and Systems
**年份**：2023
**DOI**：10.1109/jetcas.2023.3251692
**Zotero key**：VJ32BAX6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

高采样率步进 ODE 求解受串行迭代限制；现有序列网络（RNN/LSTM/Transformer）面临参数可配置数据量过大、逐步推理难加速及感受野有限丢失纹波三瓶颈 [pdf:p1–p3 Sec. I]。论文提出非隔离 DC–DC 混合 PiML 方法，拟合 $s(t)=\mathcal{F}(x(t);p)$ 与初值 $s(0)=a$，假设 R/L/C 线性及周期有限状态开关（$m$ 态）[pdf:p3 Sec. II-A]。以 Buck（$s=[u_C,i_L]^T,x=[u_s,D]^T,p=[R,L,C,T]^T$）验证，提出可推广至 Boost/Buck-Boost/Cuk/Sepic/Zeta [pdf:p3 Fig. 2]。

方法分三环节：
1. **峰均分解**：将输出拆为慢变非周期暂态 $\bar{s}(t)$ 与奇异周期纹波 $\tilde{s}(t)$；用 `find_peaks` 检峰分段（失败按 $T$ 等分），段均值作中点三次样条插值重构 $\bar{s}(t)$，作差得 $\tilde{s}(t)$ 以留指数暂态 [pdf:p4 Fig. 3, Alg. 1]。
2. **暂态路径 $\bar{\mathcal{F}}$**：引入线性偏置（$\bar{s}\propto x$），以零状态冲激响应 $h_{zs}$（阶跃求导）与零输入响应 $h_{zi}$ 拼 $h(t)$，经截断下采样或指数拟合（二阶过阻尼 Adam+MSE）压为 $p_{imp}$，由 $n(c_x+n)$ 个全连接网 $f_{DNN}$ 映射 $p\mapsto p_{imp}$；预测解压卷积并叠初值，参数突跳（$t_e$ 时 $R\to R'$）携 $\bar{s}(t_e)$ 重启卷积 [pdf:p5–p6 Fig. 4]。
3. **周期路径 $\tilde{\mathcal{F}}$**：拼输入 $u_k$，由 LSTM $f_{ar}$、并行 1D 反卷积 $G$ 与幅值网 $f_{amp}$ 分块生成纹波 [pdf:p6–p7 Fig. 5, Fig. 7]。预处理按 $w,k_p$ 重采样至 $f_{train}$、归一幅值（记 $\alpha$）并切段 $\tilde{s}_{raw}$；先无监督训 InfoGAN（$G$ 及共享前端卷积 $D,Q$）学潜变量 $o$，再冻结 $Q$ 用 $Q(\tilde{s}_{raw})$ 监督训 $f_{ar}$（MSE）并另训 $f_{amp}$；推理并行生成、反缩放重采样对齐周期，加 $\bar{s}(t)$ 得全波形 [pdf:p7–p8 Fig. 6–7, Alg. 2–3]。

**验证边界与未报告项**：仅用 Simulink 仿真 Buck 电容电压 $u_C$ 单通道离线验证；测试仅示固定 $(R,L,C,T,u_s)$ 下 $D$ 每 0.03 s 跳变（0.09 s，3 组图示 $C=1$ μF），$i_L$、$R$ 突跳波形、他类拓扑与硬件均未验证 [pdf:p6 Eq. (30)–(31)]、[pdf:p7–p10 Sec. IV]。作者指三误差源：分解噪声劣化 $f_{amp}$、InfoGAN 潜空间欠平滑与过拟合碍 LSTM 收敛、$h(t)$ 压缩损信息 [pdf:p8–p9 Sec. IV-C]。未报告数据划分、批大小 $N$、LSTM 步长 $s$、$f_{amp}$ 结构、$f_{DNN}/f_{ar}$ 超参、Buck 所选 $h(t)$ 压缩法、Table II $G$ 输入 16 维与 Table III LSTM 输出 8 维衔接及训练耗时 [pdf:p5 Sec. III-A]、[pdf:p7–p10 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式与复杂度**：$s=\bar{s}+\tilde{s}$，$\bar{s}(kT+0.5T)=\frac{1}{T}\int_{kT}^{(k+1)T}s(t)dt$ [pdf:p4 Eq. (6),(11),(13)]；$h_{zs}=\bar{F}'(\varepsilon(t)I_c;p)$，$h_{zi}=\bar{F}(0_n;p)$，$h=p^{-1}(f_{DNN}(p))$，$\bar{s}=h_{zs}*x+h_{zi}\bar{s}(0)$（Eq. (31) 末项下标印为 $h'_{C1zi},h'_{L1zi}$）[pdf:p5–p6 Eq. (20)–(31)]；$f_{train}=rk_p/w$，$o_k=f_{ar}(u_k)$，$\alpha_k=f_{amp}(u_k)$，$\tilde{s}_{raw}=G(o_k)\alpha_k$，$\tilde{s}=\mathrm{resample}(\tilde{s}_{raw},f/f_{train})$ [pdf:p7 Eq. (32)–(36)]。复杂度：前向欧拉 $O(S(n+n_s+(1+p_d)(2n_b+n_v-1)^3))$，Buck（$n_v=4,n_b=6,n_s=2,n=2,p_d\in(0.005,0.02)$）约 $O(3448.5S)$；本法 $O(c_p+nS+(c_p+c_x+c_s)S/w)$，Buck（$c_p=3,c_i=2,c_s=1,w=798$）约 $O(2.007S)$ [pdf:p9–p10 Eq. (37)–(38), Table V–VI]。
- **数据、网络与硬件**：Simulink 定步长 $r=10^6$ s⁻¹ 导出 `.mat` 7.3（0.09 s，$S=90000$），$u_C$ 为 $(8000,1,90000)$、$p$ 为 $(8000,5)$，含随机 $p$+阶跃 $u_s$、$u_C(0)=50$ V、$i_L(0)=1$ A 三工况；Table I：$u_s$ 50–100 V、$D$ 10–90%、$f$ 5–20 kHz、$R$ 1–10 Ω、$L$ 1–10 mH、$C$ 1–10 μF [pdf:p3 Fig. 2]、[pdf:p7–p8 Table I]。取 $k_p=20$、InfoGAN v2（$w=798$，Adam lr=0.001，200 epochs；另提 v1 $w=398$ 及 v3+ 残差版）；Table II–III：$D/Q$ 为 1×798×1→4 层 4×1 conv(16/32/64/128,lRELU,s2)→FC128→$D$/$Q$(FC128+输出)；$G$ 为 R¹⁶→FC6144(ReLU,BN)→128×48×1→5 层 upconv(3×1 96 s1;四层 4×1 64/32/16/末层 s2,ReLU+BN)；$f_{ar}$ 为 5×s→Linear256→LSTM256(tanh)→FC8(RELU)；$f_{DNN}$ 为 R⁴→FC256/256/100(lRELU) [pdf:p8 Table II–III]。硬件：i9-12900K+RTX 3090Ti [pdf:p10 Sec. IV-D]。

| 32 样本误差（Table IV） | MAE | RAE | MAPE | Fig. 8–10 示例 [pdf:p8–p10 Fig. 8–10] |
|---|---:|---:|---:|---|
| 暂态 $\bar{u}_C$ | 1.074 V | 0.078 | 2.94% | MAE 0.392–0.797 V，MAPE 0.68–1.37% |
| 周期 $\tilde{u}_C$ | 0.102 V | 0.67 | — | 真值过零；MAE 0.004–0.010 V，RAE 0.19–0.62 |
| 总输出 $u_C$ | 1.178 V | 0.086 | 3.48% | MAE 0.508–0.794 V，MAPE 1.15–1.74% |

| 方法（Table VII，0.09 s，$10^6$ s⁻¹） | 平台 | 首次 (s) | 32 次均值 (s) |
|---|---|---:|---:|
| Proposed | Pytorch-CPU / CUDA | 1.37 / 3.8 | 0.08 / 0.12 |
| Forward Euler (dir/iter) | Pytorch-CPU | 8.35 / 8.98 | 8.33 / 8.85 |
| `ode1` (Backward Euler) | Simulink | 1.98 | 0.78 |

*注：首次含加载；“约 10 倍”对应 Simulink `ode1`(0.78 s) 对本法 CPU(0.08 s)，同平台 Pytorch-CPU 对前向欧拉为 8.33/8.85 s 对 0.08 s [pdf:p1 Abstract]、[pdf:p10 Table VII]。*

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与直看场景 |
|---|---|---|
| [pdf:p1–p2 Sec. I] | Abstract、Nomenclature、Fig. 1 | 符号定义与物理/PiML/数据×序列/算子分类 |
| [pdf:p3 Sec. II-A] | Fig. 2、Eq. (1)–(5) | Buck 电路（IGBT/二极管/可变 RLC/$r=10^6$ s⁻¹） |
| [pdf:p4–p5 Sec. II-B/III-A] | Fig. 3、Alg. 1、Eq. (6)–(25) | 峰均分解、$C=0$ 推导、$h_{zs}/h_{zi}$ 与 $p_{imp}$ 压缩 |
| [pdf:p6 Sec. III-A/B] | Eq. (26)–(31)、Fig. 4–5 | 暂态卷积与跳变；暂态及周期架构框图 |
| [pdf:p7 Sec. III-B/IV-A] | Fig. 6–7、Alg. 2、Table I、Eq. (32)–(36) | InfoGAN/LSTM 流、**图像表** Table I 与重采样 |
| [pdf:p8 Sec. IV-A/B/C] | Alg. 3、Table II–IV | 预处理、**图像表** Table II–IV 网络与误差 |
| [pdf:p9–p10 Sec. IV-C/D] | Fig. 8–10、Table V–VII、Eq. (37)–(38) | 波形对比、**图像表** 复杂度与耗时 |
| [pdf:p11–p12 Sec. V] | Sec. V、Refs [1]–[35]、Bio | 结论、35 篇文献与作者简介 |
