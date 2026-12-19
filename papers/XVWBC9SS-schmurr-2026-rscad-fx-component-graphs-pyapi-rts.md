# Generating RSCAD FX Models for Real-Time EMT-Simulation using Component Graphs and PyAPI-RTS

**作者**：Philipp Schmurr, Nan Liu, Andreas Schmidt, Hüseyin K. Çakmak, Alexander Kocher, Kai Baumgarten, Veit Hagenmeyer
**出处**：2026 Open Source Modelling and Simulation of Energy Systems (OSMSES)
**年份**：2026
**DOI**：10.1109/OSMSES69376.2026.11457225
**Zotero key**：XVWBC9SS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：RTDS NovaCor 配套的 RSCAD FX（简称 RSCAD）依赖交互式 CAD 画布，手动搭模耗时易错；既有内置导入器（PSS®E、PowerFactory）与历史方案映射硬编码且绑定专有格式，不支持开源/通用模型或替换元件 [pdf:p1 Sec. I–I.A]。ePowCoRe 仍用旧版 RSCAD 格式，暂不兼容新版 [pdf:p2 Sec. I.A]。RSCAD FX 2.4（2024 年底）提供官方 Python API，但仍需手动指定各元件坐标以确立连通性 [pdf:p1 Abstract, Sec. I.A]。

**方法机制（三层链路）**：
1. **组件属性图（Component Graph）**：以无向属性图表示模型，每个 RSCAD 元件（含命名母线 node/bus label）为顶点、导线为边 [pdf:p2 Sec. II.A]。必填属性仅两项：顶点 `_component_type`（RSCAD 元件定义标识）与边 `_edge_type`（三相 `ABC`；单相 `A`/`B`/`C`/`DATA`），可附加任意目标参数（如 `_rtds_PI123.def` 的 `NmCond` 属性控制单/三相）；推荐以 NetworkX 构造并序列化为 GraphML 保留数据类型 [pdf:p2 Sec. II.A]。
2. **确定性图预处理与树形网格布局**：
   - *选根*：执行 longest-path search（NP-hard，受限于 RTDS 规模在现实算例可行，亦可随机指定合法根），取最长路径中点作 root node；仅连接型元件（node/bus label）可作根，必要时沿路径改选合格邻点 [pdf:p2–p3 Sec. II.B]。
   - *BFS 定向与列分配*：自根起 BFS 将边定向为背离根（等距任选其一），自左向右赋列号 `0..n`：根置 0 列，子节点列号较父加 1；多父节点按最大父列号顺延，确保位于所有父节点右侧 [pdf:p3 Sec. II.B]。
   - *Linked Nodes 规约为树*：借助 RSCAD 同名 `name` 属性 node/bus label 虚拟连通机制，复制冲突边母线并添加 linked component 化图为树 [pdf:p3 Sec. II.B]。*口径注记*：Sec. II.B 称 linked nodes 用于消解连接非相邻列的边 [pdf:p3 Sec. II.B]，而 Sec. III.A 解释 Fig. 2 拆分 bus 2 为 `2` 与 `linked2` 时指出原因为其受同列 `line12`、`line24` 双入边而破坏树结构 [pdf:p4 Sec. III.A, Fig. 2]。
   - *网格渲染与端口对齐*：常规元件占单格直连左前驱，多子节点连接型元件纵跨多格容纳子树 [pdf:p3–p4 Sec. II.B, Sec. III.A]。结合定义文件与当前参数包围盒定位端口：phase breakout 中 A 相贴顶、B/C 相下移 1 格点，高度差沿垂直网格边界补竖线桥接 [pdf:p4–p5 Sec. III.B, Fig. 5]。
3. **新版 PyAPI-RTS**：升级由 RSCAD 定义文件生成 Python 类的代码生成器以适配官方 API，新增构图、转树与 `LayoutGenerator` 类；模块内不直接 `import` RSCAD API 以保持解耦，代码以 `OSMSES2026` 标签开源于 GitHub [pdf:p3 Sec. II.C] [pdf:p6 Code Availability]。

**精确边界与未报告项**：
- *原文明示 5 项限制*：① 仅直接测试少量元件（两案例用 5 类与 8 类）；② 仅限 draft 模型，不支持 runtime 元件（图表、刻度盘、开关等）；③ 左或右侧超 1 个连接点的元件会致单格多端口冲突；④ 不支持 hierarchy boxes（嵌套画布）；⑤ 依赖计算值（computed values）确定端口/包围盒的元件暂无法解析，因官方 API 未暴露接口 [pdf:p5 Sec. IV]。反向导出 component graph 与集成 ePowCoRe 列为未来工作 [pdf:p6 Sec. V]。
- *原文未报告项*：未报告布局/生成耗时、内存与宿主机/RSCAD FX 小版本；未报告 RTDS NovaCor 编译日志、步长、核占用或电气波形/误差对比；未披露 IEEE 欧式低压馈线原始节点数、化简法及 Excel 转图脚本细节 [pdf:p4–p5 Sec. III.B, Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

**规范与配置**：全文无编号数学公式（无 Eq.）与原文表格（无 Table）[pdf:p1–p7]。核心规范为双必填属性（`_component_type`、`_edge_type` ∈ `{ABC, A, B, C, DATA}`，同名 `name` 实现 linked nodes）及 BFS 最大父列号递推规则 [pdf:p2–p3 Sec. II.A–II.B]。软件栈为 RTDS NovaCor / RSCAD FX（2.4 引入官方 API）、NetworkX [21]、GraphML [22] 与 PyAPI-RTS（`https://github.com/KIT-IAI/PyAPI-RTS`，标签 `OSMSES2026`）[pdf:p1 Abstract] [pdf:p2 Sec. II.A] [pdf:p6 Code Availability]。

**两项验证案例量化汇总表**（据 Sec. III 与 Fig. 1–Fig. 5 整理）：

| 维度 | 案例 1：4 Bus Example [pdf:p3–p4 Sec. III.A, Fig. 1–Fig. 3] | 案例 2：NFDI4Energy 用例 [pdf:p4–p5 Sec. III.B, Fig. 4–Fig. 5] |
|---|---|---|
| 来源与输入 | Grainger & Stevenson 环形 4 母线算例 [23] | IEEE European Low Voltage Test Feeder [25]（Excel 转图脚本略） |
| 节点规模 | 组件图 16 顶点（4 母线/4 线/4 荷/2 机/2 地）；树 17 节点 | 缩减至 **117 个节点**（原始规模与化简法未报告） |
| 最长路径与根 | 10 顶点/9 边（`load2` 至 `ground4`），根为母线 `3` | 最长路径含 **63 个元件**（根节点名未报告） |
| 网格列数与结构 | **6 列**（列 0–5）；Bus 3 仅 3 子元件但纵跨 **5 格** | **32 列**（高缩放总览呈自左向右树状阶梯分支） |
| Linked Nodes | 1 处：母线 `2` 拆为 `2` 与 `linked2`（Fig. 2 绿/Fig. 3 绿双箭头） | 原文未报告具体数量 |
| RSCAD 元件类 | **5 类**：Bus Labels、Pi Sections、Dynamic Loads、Grounds、Generators | **8 类**（未列全表；可见 Bus Labels、Pi Sections、单相节点、phase breakouts） |
| 耗时与仿真验证 | 未报告（无编译日志、步长、核占用或电气对比） | 未报告（称生成 working model，无编译/步长/电气对比） |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页与定位 | 视觉 / 关键证据内容 | 建议回查场景 |
|---|---|---|
| [pdf:p1 Abstract, Sec. I–I.A] | 7 位 KIT-IAI 作者（含 `Hüseyin K. Çakmak`）、OSMSES 2026 与 DOI；RSCAD FX 2.4 官方 API 痛点及导入器/SLD 综述。 | 核对元数据、API 发布时间与既有方案边界。 |
| [pdf:p2 Sec. I.A–I.C, Sec. II.A–II.B] | CIM/Neo4J/ePowCoRe 评述；`_component_type`、`_edge_type` 与 `_rtds_PI123.def`（`NmCond`）定义；脚注 7 附 `develop` 分支。 | 核对带下划线标识符原貌（文本提取易漏下划线）。 |
| [pdf:p3 Sec. II.B–II.C, Sec. III, Fig. 1] | 选根/BFS 赋列/linked nodes/网格布局与 `LayoutGenerator` 解耦；**Fig. 1** 示 4-Bus 16 顶点无向图与红色最长路径（根 `3`）。 | 核查四步布局细节与 Fig. 1 原始拓扑选根。 |
| [pdf:p4 Sec. III.A–III.B, Fig. 2–Fig. 3] | **Fig. 2**（6 列 17 节点树）；**Fig. 3**（RSCAD 画布：倒 T 网格、Bus 3 纵跨 5 格、绿箭头 linked node）；NFDI4Energy 指标（117 节点/63 元件/32 列/8 类）。 | 核验画布渲染与 Sec. II.B/III.A 拆环口径差异。 |
| [pdf:p5 Sec. III.B, Sec. IV–V, Fig. 4–Fig. 5] | **Fig. 4**（32 列馈线高对比度总览）；**Fig. 5**（`Bus171/196/226`、`L1025–L1030`、A/B/C phase breakouts 偏移与边界竖线）；Sec. IV 5 项限制。 | 核查大规模布局密度、相分线对齐与能力局限。 |
| [pdf:p6 Sec. V, Code, Ack., Ref.] | 未来工作（反向导图、多端口、集成 ePowCoRe）；GitHub 标签 `OSMSES2026`；DFG 基金号 `501865131`；文献 [1]–[20]。 | 获取代码标签及前作引文 [6]–[8]。 |
| [pdf:p7 Ref.] | References [21]–[25]（NetworkX、GraphML、4-Bus 算例、NFDI4Energy、IEEE 欧式低压馈线）。 | 回溯测试算例数据源。 |
