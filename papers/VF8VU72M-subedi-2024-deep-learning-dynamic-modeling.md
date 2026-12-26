# Deep Learning-Based Dynamic Modeling of Three-Phase Voltage Source Inverters

**作者**：Sunil Subedi, Liang Qiao, Yonghao Gui, Yaosuo Xue, Francis Tuffner, Wei Du
**出处**：IEEE Energy Conversion Congress and Exposition (ECCE)（PDF 首页与页眉未印会议名，据 DOI 10.1109/ecce55643.2024.10861015 确认）
**年份**：2024
**DOI**：10.1109/ecce55643.2024.10861015
**Zotero key**：VF8VU72M
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例 IBR 使配电网动态依赖电力电子变流器（PEC），但商用三相逆变器拓扑与控制保密，白盒/灰盒在大规模电网中复杂且计算重；前人深度学习黑盒研究多限于单相变流器或阻抗辨识 `[pdf:p1–p2 Sec. I]`。本文构建三相 VSI 的 CNN 黑盒动态模型（BBM）并集成至开源配电工具 GridLAB-D `[pdf:p1–p2 Abstract, Sec. I]`。
- **四阶段流程**：
  1. **相量域接口**：将时域三相电压、电流转为幅值与相角，建 7 输入（$V_{DC}$、三相电压幅值/相角）→ 7 输出（$I_{DC}$、三相电流幅值/相角）MIMO 回归 `[pdf:p2–p3 Sec. II-B, Sec. II-G]`。
  2. **采集与预处理**：在商用逆变器 HIL 平台采集穿越与直流阶跃瞬态，由 MATLAB/Simulink 2023b 提取相量，去启动段、去坏数据、合并事件、100 倍降采样、$[0,1]$ 归一化并重塑为张量 `[pdf:p3–p5 Sec. II-G, Sec. III-A–III-C, Fig. 4–Fig. 6]`。
  3. **2D-CNN 训练**：用 TensorFlow/Keras（Sequential API）搭 2D 卷积、最大池化、展平与双全连接层，以 ReLU、MAE 与 Adam 训练 100 epochs `[pdf:p2–p5 Sec. II-A, Sec. II-C–II-F, Sec. III-C]`。
  4. **无 GPU 部署**：借纯 C++ 库 Frugally-deep 将 Keras 模型转 JSON，替换 GridLAB-D 5.1.0 开关模块，于 WSL 编译并回放实测轨迹 `[pdf:p5 Sec. III-D, Fig. 6]`。
- **声称与实测范围**：作者称首次将深度学习用于三相 PEC 并集成到真实配电仿真环境 `[pdf:p2 Sec. I]`，可用于大规模 IBR 配电网稳定分析 `[pdf:p1 Abstract]`、`[pdf:p6 Sec. V]`。实测仅限平衡运行下的单台商用 120 Vrms、3500 W 逆变器（LV5 Inverter），开环馈入实测三相电压与直流电压轨迹，展示了电压穿越与直流阶跃下的 A 相电流、直流电流与实测功率，验证集拟合优度约 96% `[pdf:p4–p6 Sec. III-B, Sec. III-D, Sec. IV, Fig. 7–Fig. 9]`。
- **边界、未报告项与核对**：
  - **工况与数据**：仅限平衡三相系统 `[pdf:p4 Sec. III-B]`；合并 28 穿越 + 8 直流变化共 36 事件，划分仅列训练 21+7、验证 2+1 共 31 个，其余 5 事件去向未报告 `[pdf:p4 Sec. III-C]`；Sec. IV 未展示频率穿越，Fig. 7 无 B/C 相电流，Fig. 9 仅绘实测功率无预测叠图 `[pdf:p5–p6 Fig. 7, Fig. 9]`。
  - **未报告项**：无多机/馈线闭环算例，无与白盒、灰盒或 RNN/LSTM/MLP 对比；未报告推理耗时、步长、加速比、内存、训练硬件与耗时、逆变器厂家/型号、$R_1,L_1,R_2,L_2$ 及变压器参数、总样本数、窗长 5 含义、输出层激活、Adam 参数（$\alpha,\beta_1,\beta_2$）、batch size 及分通道/工况误差 `[pdf:p3–p6 Sec. II–IV]`。
  - **图文与公式核对**：Fig. 1 仅画交流量缺 $V_{DC}/I_{DC}$，中间放 6 种通用网络缩略图 `[pdf:p2 Fig. 1]`；Eq. (7)–(8) 字面符号倒置（见第 2 节） `[pdf:p3 Eq. (7)–(8)]`；p6 正文误称 Fig. 8 为 DC input/output current，图注与纵轴实为直流电压与电流 `[pdf:p6 Fig. 8]`。

## 2. 关键公式、实验配置与核心量化表

### 关键公式（Eq. (1)–(8)）

| 编号 | 原文公式 | 说明与核对注记 |
|---|---|---|
| Eq. (1)–(3) `[pdf:p2]` | $C_i=f(\sum_k k_{ij}x_i)$；$h_{ijk}=\max(X_{i,j+p,k+q})$；$\Psi=f(W_\Psi y+b)$ | 卷积层（核 $k_i$、特征 $X_i$）、$j\times k$ 池化（$p,q$）与全连接（$W_\Psi,b$），引 [22] |
| Eq. (4) `[pdf:p3]` | $m=\beta_1 m+(1-\beta_1)\nabla J(\theta);\; v=\beta_2 v+(1-\beta_2)(\nabla J(\theta))^2;\; \theta=\theta-\alpha\frac{m}{\sqrt{v}+\epsilon}$ | Adam 更新（$\epsilon=10^{-8}$），缺偏差修正，正文梯度印 $\Delta J(\theta)$ |
| Eq. (5)–(6) `[pdf:p3]` | $J(\theta)(\text{MAE})=\frac{1}{n}\sum_{i=1}^n |y_{\text{true}}^i-y_{\text{pred}}^i|$；$\text{ReLU}(x)=\max(0,x)$ | MAE 为损失与评价指标；ReLU 为隐藏层激活 |
| Eq. (7)–(8) `[pdf:p3]` | $\text{NRMSE}=1-\frac{\|y(t)-\hat{y}(t)\|}{\|y(t)-\text{mean}(y(t))\|}$；$\text{GoodnessofFit}=(1-\text{NRMSE})\times 100\%$ | 原文字面式（代回消去 $1-$ 项）；$y$ 实测，$\hat{y}$ 估计 |

### 实验配置、网络结构与核心量化结果（原文 0 张 Table）

| 类别 | 原文披露配置与量化结果 | 定位 |
|---|---|---|
| 硬件拓扑 | 商用三相 120 Vrms、3500 W 逆变器（LV5 Inverter）；主网经 $L_1,R_1,CB_1$ 与变压器接逆变器，并联故障支路 $R_2,L_2,CB_2$；直流侧由 RSCAD 直流源经 $R$ 供电 | `[pdf:p4 Sec. III-B, Fig. 5]` |
| 数据预处理 | 平衡系统，采样间隔 1.2 ms；28 穿越 + 8 直流变化，训练 21+7、验证 2+1；MATLAB/Simulink 2023b 提取相量，100 倍降采样，$[0,1]$ 归一化 | `[pdf:p3–p4 Sec. II-G, Sec. III-A–III-C]` |
| CNN 与部署 | 7 输入（$V_{DC},Va/b/c_{mag},Va/b/c_{ang}$）→ 7 输出（$I_{DC},Ia/b/c_{mag},Ia/b/c_{ang}$）；`(5,7,1)` → `Conv2D(64,3×3,ReLU)` → `MaxPooling2D(2×2)` → `Flatten` → `Dense(14,ReLU)` → `Dense(1,7,1)`；Adam + MAE，100 epochs；Frugally-deep 导 JSON 替换 GridLAB-D 5.1.0 开关模块并在 WSL 编译 | `[pdf:p2 Sec. II-B]`，`[pdf:p4–p5 Sec. III-C–III-D, Fig. 6]` |
| 核心量化 | 验证集 GoodnessofFit 约 96%（未分通道/工况）；0–5.5 s 电压穿越与直流变化下，GridLAB-D 与 CNN-BB 跟踪实测 $I_A$ 与 $I_{DC}$（平滑于高频毛刺），轻微差异推测源于 Frugally-deep 转换；频率穿越、分项 MAE、耗时与加速比未报告 | `[pdf:p5–p6 Sec. IV, Fig. 7–Fig. 9]` |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 页面内容 | 建议直看源页图场景 |
|---|---|---|---|
| `[pdf:p1]` | 题名、Abstract、Sec. I | 6 作者（ORNL/UTK/PNNL）、DOE 合同 DE-AC05-00OR22725、建模动机 | 核对单位、资助号及首页未印会议名 |
| `[pdf:p2]` | Sec. I–II-B、Fig. 1–2、Eq. (1)–(3) | 首次应用声称；CNN 基础式；Fig. 1 框图；Fig. 2 点波（42.0–42.7 s） | 核查 Fig. 1 缺直流量及 Fig. 2 42.2 s 阶跃 |
| `[pdf:p3]` | Sec. II-C–II-H、Eq. (4)–(8)、Fig. 3 | Adam/MAE/ReLU、Fig. 3 激活曲线、相量预处理、NRMSE/GoodnessofFit | 核对 Eq. (4) 排版与 Eq. (7)–(8) 字面式 |
| `[pdf:p4]` | Fig. 4–5、Sec. III-A–III-C | Fig. 4 0–50 s 相量波形（含 24–26 s 放大）；Fig. 5 实验单线图；事件划分 | 核实 Fig. 5 故障支路 $R_2,L_2,CB_2$ 及测点 |
| `[pdf:p5]` | Fig. 6–7、Sec. III-C–IV | Fig. 6 三阶段总框图；CNN 参数；Frugally-deep/WSL；Fig. 7 $V_{abc}$ 与 $I_A$ | 核对 Fig. 6 开关模块及 Fig. 7 两放大窗偏差 |
| `[pdf:p6]` | Sec. IV–VI、Fig. 8–9、Ref. [1]–[11] | 96% 拟合度；Fig. 8 直流电压/电流；Fig. 9 实测功率；DOE Award 38453 | 核实 Fig. 8 笔误与毛刺及 Fig. 9 无预测叠图 |
| `[pdf:p7]` | Ref. [12]–[28] | 前期黑盒研究 [12]–[13]、GridLAB-D [21]、Adam [23]、TensorFlow [28] | 追溯前期对比工作与工具文献 |
