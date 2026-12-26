# FireAxe: Partitioned FPGA-Accelerated Simulation of Large-Scale RTL Designs

**作者**：Joonho Whangbo, Edwin Lim, Chengyi Lux Zhang, Kevin Anderson, Abraham Gonzalez, Raghav Gupta, Nivedha Krishnakumar, Sagar Karandikar, Borivoje Nikolić, Yakun Sophia Shao, Krste Asanović
**出处**：2024 ACM/IEEE 51st Annual International Symposium on Computer Architecture (ISCA)
**年份**：2024
**DOI**：10.1109/ISCA59077.2024.00044
**Zotero key**：9E2J63DH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模芯片（多核乱序 SoC 或超大乱序核）的硅前系统级验证需以 RTL 为真源并运行完整软件栈；FireSim 虽能以数十至数百 MHz 实现周期精确仿真，但要求设计装入单块 FPGA，超容量即无法构建或布线拥塞失败 `[pdf:p1 Sec. I]` `[pdf:p7 Sec. V-B]`。

### 方法机制
FireAxe 在 FireSim/Golden Gate（GG）的 FAME 变换前插入编译器 FireRipper，按用户指定切分点将 FIRRTL 设计自动映射至多块 FPGA `[pdf:p1 Abstract]` `[pdf:p3 Sec. III]`：
- **时钟解耦（LI-BDN / FAME-1）**：通过通道队列、输出状态机（oFSM）及推进状态机（fireFSM）解耦目标时钟与宿主机时钟 `[pdf:p2 Sec. II-A]` `[pdf:p2 Fig. 1]` `[pdf:p3 Sec. II-B]`。
- **Exact-Mode（周期精确）**：不改目标 RTL。FireRipper 拓扑排序模块并遍历 FIRRTL AST，分离有组合依赖（sink）与无组合依赖（source）端口至独立 LI-BDN 通道，经每目标周期两次跨片令牌交换避免死锁 `[pdf:p3–p4 Sec. III-A1]` `[pdf:p3 Fig. 2]`。
- **Fast-Mode（快速模式）**：面向延迟不敏感边界，合并全部端口并向两端各注入 1 枚种子令牌，使两片并行推进单周期（等效边界注入 1 拍延迟） `[pdf:p4–p5 Sec. III-A2]` `[pdf:p4 Fig. 3]`。对 ready-valid 接口，接收侧插 skid buffer、发送侧将 `valid` 改为 `valid & ready` 以保反压；结果相对原 RTL 为周期近似，相对改写后 RTL 仍周期精确 `[pdf:p4–p5 Sec. III-A2]` `[pdf:p4 Fig. 3c]`。
- **模块选择与抽取**：支持手动列举模块，或利用 Constellation NoC 路由器 credit-based 边界的 NoC-partition-mode（给路由器号即递归聚合外围模块至顶层） `[pdf:p5–p6 Sec. III-B]` `[pdf:p5 Fig. 4]`；再经 Reparent、Grouping、Extract/Removal 与 FAME-1 完成划分 `[pdf:p6 Sec. III-C]` `[pdf:p6 Fig. 5]`。
- **跨片传输**：① 宿主机 PCIe DMA（512b，经共享内存，上限 26.4 kHz）；② AWS EC2 F1 点对点 PCIe（AXI4 直连，最高 1 MHz）；③ 本地约 25 美元 QSFP 直连铜缆配 Aurora 64B/66B IP（AXI4-Stream，最高 1.6 MHz） `[pdf:p6–p7 Sec. IV]`。
- **FAME-5 协同掩蔽通信延迟**：对重复模块共享组合逻辑、复制 N 份时序状态（每目标周期耗 N 宿主机周期），因跨片延迟远大于 N−1 周期，摊薄多核扩展通信开销 `[pdf:p3 Sec. II-B]` `[pdf:p11 Sec. VI-B]`。

### 精确边界条件
- **已验证范围**：本地 Xilinx Alveo U250 集群（5 片跑 24 核 BOOM 环形 SoC，3–6 片环形扫频）与 AWS EC2 F1（2 片 P2P PCIe 扫频） `[pdf:p6 Sec. IV-B]` `[pdf:p7 Sec. V-A]` `[pdf:p10–p11 Sec. VI-A]`；4 项系统案例（24 核 SoC、2 片切分 GC40 BOOM、12 核 Leaky-DMA、4 核 Golang GC）及 3 项单体周期校验 `[pdf:p7–p9 Sec. V]` `[pdf:p11–p12 Sec. VI-C]`。
- **显式前置条件**：设计须为 FIRRTL 并接入 FireSim/GG `[pdf:p2–p3 Sec. II-B]`；Exact-Mode 要求跨边界组合依赖链长 ≤2（超限则中止并报错） `[pdf:p4 Sec. III-A1]`；Fast-Mode 仅限延迟不敏感边界 `[pdf:p4–p5 Sec. III-A2]`；须手动指定 FPGA 数与划分模块/路由器号 `[pdf:p5 Sec. III-B]`；U250 每卡仅 2 个 QSFP 笼口，本地直连限环形或二叉树状 `[pdf:p13 Sec. VIII-C]`。
- **未涵盖或未报告**：未实现 RTL 资源预估与自动图划分 `[pdf:p12–p13 Sec. VIII-B]`；未在非 U250 本地板卡或以太网交换拓扑上实测 `[pdf:p13 Sec. VIII-C]`；24 核 BOOM RTL 缺陷根因仍在定位，未报告修复细节 `[pdf:p7 Sec. V-A]`；未报告 FireRipper 编译耗时、商业软件仿真器型号及跨片资源明细（除 GC40 两侧 LUT 占比外） `[pdf:p7 Sec. V-A]` `[pdf:p7 Sec. V-B]`。

## 2. 关键公式、实验配置与核心量化表

### 关键机制关系与实验配置
本文无编号解析公式，核心约束为：Exact-Mode 组合依赖链长 L ≤ 2（L=2 时单周期 2 次跨片令牌传输） `[pdf:p3–p4 Sec. III-A1]`；Fast-Mode 注入 1 拍边界延迟并改写 `valid` 为 `valid & ready` 加接收侧 skid buffer `[pdf:p4–p5 Sec. III-A2]`；性能由互连、切分模式、边界位宽（影响串并转换）与位流主频四旋钮决定 `[pdf:p10 Sec. VI-A]`。
- **硬件平台**：本地集群为 Xilinx Alveo U250（Sec. V 称 6 卡且 Fig. 13 测 3–6 卡成环；Appendix B–D 称复现机装 4 卡且同段括号写 5 卡成环，原文存在口径微差），QSFP28 铜缆配 Aurora 64B/66B `[pdf:p7 Sec. IV-C]` `[pdf:p7 Sec. V]` `[pdf:p11 Fig. 13]` `[pdf:p13 App. B–D]`。云端为 AWS EC2 F1（f1.4xlarge 2 片 / f1.16xlarge 8 片 VU9P，本地 U250 可用 LUT 较 VU9P 高约 50%） `[pdf:p6 Sec. IV-B]` `[pdf:p12 Sec. VIII-A]`。
- **对照基线**：单体 FireSim（周期校验）、某商业软件 RTL 仿真器（24 核 1.26 kHz）及 3.4 GHz Xeon 服务器（Embench 与 Golang NUMA 对照） `[pdf:p7–p9 Sec. V]` `[pdf:p11–p12 Sec. VI-C]`。

### 核心量化表

| 场景 / 对象 | FPGA 与模式 | 关键配置与资源 | 核心量化结果 | 原文定位 |
|---|---|---|---|---|
| Host PCIe / F1 P2P / 本地 QSFP | 2 片（DMA / P2P / Aurora） | 扫位宽 618–9936 b 与多频点 | 最高 26.4 kHz / 1 MHz / 1.6 MHz；云端较本地低 1.5×；位宽 <1500 b 时 Fast 较 Exact 约快 2× | `[pdf:p6–p7 Sec. IV]` `[pdf:p10 Fig. 11]` `[pdf:p10 Fig. 12]` |
| 24 核 BOOM SoC | 5 片 U250（NoC + FAME-5） | 4 片各 6 核瓦片 + 1 片 SoC 子系统 | 0.58 MHz（较商业软件仿真快 460×）；<2 h 跑至 30 亿周期捕获 BOOM RTL bug | `[pdf:p7 Sec. V-A]` `[pdf:p7 Fig. 6]` |
| GC40 BOOM 超大核 | 2 片 U250（Exact） | 后端+LSU 占 63% LUT，前端+L1 占 18% LUT；接口 >7000 b；16 nm 面积 1.56 mm²（Large BOOM 0.79、Xeon 9.13） | 0.2 MHz 启动 Linux；3.4 GHz 下 Embench 平均 IPC 较 Large BOOM +15.8%（nettle-aes +56%，nbody +2%） | `[pdf:p7–p8 Sec. V-B]` `[pdf:p7 Table I]` |
| Leaky-DMA SoC | 3 片（12 核 BOOM）+ 1 片客户端 | L2 128 kB 模拟 2 路 DDIO，每核 128 项队列，1500 B 包 | 超过 6 核时 Xbar 写延迟增速明显高于 Ring 且更长（无标值曲线见原图） | `[pdf:p8–p9 Sec. V-C]` `[pdf:p8 Fig. 9]` |
| Golang GC 尾延迟 | 2 片 U250（4 个 5 发射 BOOM） | 单核占 25% LUT；10 μs tick；GOMAXPROCS 1–4 | GOMAXPROCS=1 尾延迟最高；单核绑定低于多核调度；Xeon 同/跨 NUMA 99% 延迟为 28 / 42 ms | `[pdf:p9 Sec. V-D]` `[pdf:p9 Fig. 10]` |
| FAME-5 通信摊薄 | 2 片 U250（1–6 瓦片） | 核侧 15 MHz，SoC 侧 20/30 MHz | 瓦片由 1 增至 6 时仿真频率降幅 <2× | `[pdf:p11 Sec. VI-B]` `[pdf:p11 Fig. 14]` |

| 周期校验（Table II） | 单体 FireSim（周期） | Exact-Mode \|Error\| (%) | Fast-Mode \|Error\| (%) | 原文定位 |
|---|---|---|---|---|
| Rocket tile（Linux 启动） | 3840921346 | No Error | 0.98 | `[pdf:p12 Table II]` |
| Sha3Accel（加密） | 302 | No Error | 6.62 | `[pdf:p12 Table II]` |
| Gemmini（卷积） | 4505 | No Error | 0.22 | `[pdf:p12 Table II]` |

注 1：Table I 微架构参数（Large BOOM / GC40 BOOM / GC Xeon）：Issue 3/6/6，ROB 96/216/512，I-Phys 100/115/280，F-Phys 96/132/332，LdQ 24/76/192，StQ 24/45/114，FetchBuf 24/54/144，L1-I 32/32/32 kB，L1-D 32/32/48 kB；正文写“downsize ... by 40%”，表内队列规模实约为 Golden Cove 的 40% `[pdf:p7 Sec. V-B]` `[pdf:p7 Table I]`。
注 2：Fig. 11 含 Exact-10/50MHz 与 Fast-10/50/70MHz 五条曲线（未绘 Exact-70MHz），Fig. 12 含 Exact/Fast 10/50/90MHz 六条曲线 `[pdf:p10 Fig. 11]` `[pdf:p10 Fig. 12]`。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产编号 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名/作者、Abstract、Sec. I | 题名、11 作者、ISCA 2024 页眉 DOI、单卡瓶颈与贡献 | 核对出处与 cycle-exact 脚注 |
| [pdf:p2] | Sec. I–II、Fig. 1 | 案例导览；LI-BDN 通道与 oFSM/fireFSM 框图；FireSim 概述 | 回查 LI-BDN 解耦电路 |
| [pdf:p3] | Sec. II-B、III-A1、Fig. 2(a)(b) | FAME-1/5 背景；Exact-Mode 死锁反例与 source/sink 分离示意 | 核查组合依赖死锁与解耦步骤 |
| [pdf:p4] | Sec. III-A1–A2、Fig. 3(a)(b)(c) | 链长 ≤2 限制；Fast-Mode 6 步反压失效表及 skid buffer 改写图 | 核对逐拍令牌表与接口改写 |
| [pdf:p5] | Sec. III-A2–B、Fig. 4 | Fast-Mode 边界；Constellation 环形 NoC 分层包裹示意（Wrapper0–3） | 核查 NoC 递归聚合边界 |
| [pdf:p6] | Sec. III-C、IV-A–B、Fig. 5(a)(b) | Reparent/Grouping/Extract(Removal)/FAME-1 流程；DMA 与 F1 P2P | 核对抽取变换与 PCIe 方案 |
| [pdf:p7] | Sec. IV-C、V-A–B、Fig. 6、Table I | QSFP+Aurora；24 核 5 卡环形布局（Fig. 6）；三款核参数表（Table I） | 核查 24 核映射与 Table I 原值 |
| [pdf:p8] | Sec. V-B–C、Fig. 7、8、9 | Embench 耗时、TIP CPI 堆叠、Leaky-DMA 读写延迟（文本层图字乱码） | 必看原图核读 Fig. 7–9 刻度 |
| [pdf:p9] | Sec. V-C–D、VI、Fig. 10 | Leaky-DMA 配置；Golang GC 95%/99% 尾延迟曲线（文本层图字乱码） | 必看原图核读 Fig. 10 曲线 |
| [pdf:p10] | Sec. VI-A、Fig. 11、12 | 性能四旋钮；QSFP 与 P2P PCIe 跨位宽/频点扫频（文本层图字乱码） | 必看原图核读 Fig. 11–12 刻度 |
| [pdf:p11] | Sec. VI-A3–C、Fig. 13、14 | 3–6 卡环形扫频、1–6 瓦片 FAME-5 摊薄曲线（文本层图字乱码） | 必看原图核读 Fig. 13–14 趋势 |
| [pdf:p12] | Sec. VI-C、Table II、Sec. VII–VIII | 单体 vs Exact/Fast 误差表（Table II）；相关工具对比；混合云模型 | 核对 Table II 原值与相关工作 |
| [pdf:p13] | Sec. VIII-C–IX、Ack、App. A–D | U250 拓扑限制、结论与致谢；Artifact 复现清单（300 GB / 40 h） | 核查 Artifact 卡数微差（4 vs 5） |
| [pdf:p14] | App. D–G | Conda/FireSim 安装命令、全自动复现流程与跳过图表说明 | 复现实验或查预构建位流覆盖 |
| [pdf:p15] | References [1]–[33] | 全部 33 条参考文献 | 溯源引用文献原题与出处 |
