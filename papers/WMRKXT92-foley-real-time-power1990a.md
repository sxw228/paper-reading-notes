# A REAL TIME POWER SYSTEM SIMULATION LABORATORY ENVIRONMENT

**作者**：Mike Foley, Yilang Chen, Anjan Bose
**出处**：IEEE Transactions on Power Systems, Vol. 5, No. 4, pp. 1400–1406, November 1990（宣读于 IEEE/PES 1990 Winter Meeting，90 WM 073-7 PWRS）
**年份**：1990
**DOI**：10.1109/59.99392
**Zotero key**：WMRKXT92
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本文综述亚利桑那州立大学（ASU）面向电力系统科研、教学与演示搭建的实时仿真实验室环境 [pdf:p1]。系统将大型电网实时数字仿真器与类调度中心全图形人机界面（MMI）集成于双机架构，用于实时观察大电网行为、演练扰动与恢复操作，并支持 EMS、图形界面、通信与多进程数据库研究 [pdf:p1–p2]、[pdf:p6–p7]。作者说明仿真模型与算法细节已另文发表（[1–4]），本文聚焦计算环境、MMI、通信、数据库及应用概况 [pdf:p1]、[pdf:p7]。

### 方法机制
1. **双机分工与双时间尺度仿真（RTPSS）**：实时仿真器 RTPSS 与中心数据库驻留于 VAX 11-785，图形 MMI 运行于 Apollo DN570，经共享以太网互联 [pdf:p1–p2]、[pdf:p4]。RTPSS 按 5 s 墙钟周期更新拓扑、负荷、继电器与变压器并求解电压和潮流；发电机出力等慢动态由微分方程按 1 s 步长每周期积分 5 步，快变与静态量按静态模型每周期调整；潮流采用快速解耦法，投切元件变更拓扑后仍维持 5 s 周期实时求解 [pdf:p1]。
2. **三级 MMI 与自动建图**：MMI 用 C 运行于 Apollo UNIX System V，本地画面文件含图形掩膜（bitmap）与数据链接两段，调图时即刻显示位图并向 VAX 取数刷新 [pdf:p2]。单线图分系统地理图、区域概览图、变电站单线图三层，配机组表（可在线改计划）与线路过载告警表，支持鼠标点击“操作点（Action Dots）”跨图跳转、多窗并发及遥控断路器 [pdf:p2–p4]。自动建图程序可从指定母线遍历数据库相连设备、自动调用符号库绘图并支持用户修改 [pdf:p3–p4]。
3. **五进程协作与跨 OS 桥接**：系统由两机上 5 个协作进程构成 [pdf:p2]。后台通信守护进程均用 C 编写：VAX 端 `COMM` 作为服务器经 C-Socket 响应请求并查库；因开发时 Apollo UNIX System V 不支持 C-Socket，Apollo 端拆为 BSD4.2 的 `BSD`（C-Socket 以太网桥）和 System V 的 `LINK`（与 `MMI` 共享内存，经绑定 Apollo 文件系统的专用 socket 与 `BSD` 交互）[pdf:p5]。报文为带控制头的 ASCII 字符流，支持分包重组与错误码回传 [pdf:p4–p5]。
4. **并发数据库、直写与锁控制**：数据库存放模型与实时状态并承载 RTPSS 全部文件 I/O，访问例程用 FORTRAN 编写 [pdf:p5]。表访问采用符号寻址，建库时排序目录以支持运行时二分查找，支持一/二维表整表或局部读写 [pdf:p6]。每次写库后立即刷新 I/O 缓冲区落盘并解锁，防止状态滞后或局部更新假象 [pdf:p6]。并发策略为并行读、串行写：因 RTPSS 每周期大块写库最慢，MMI 须调单记录写例程并即刻释锁防死锁，同时置位拓扑变更标志通知 RTPSS 按需重读配置 [pdf:p6]。

### 精确边界条件
- **已验证范围**：已完成 VAX 11-785 + Apollo DN570 + 共享以太网双机集成，展示盐河项目（SRP）电网三级单线图（系统图、区域图 `VIEW---A000--8`、ORME 站单线图）、机组表与过载告警表 [pdf:p1–p4]；已用于 ASU 研究生科研与少量简单演示 [pdf:p6]。
- **显式前置条件**：RTPSS 容量上限 1,000 节点，按 5 s 周期与 1 s 慢动态步长运行（快动态静态化）[pdf:p1]；Apollo 端依赖 `BSD` 桥接以太网与 System V [pdf:p5]；异语言调库须遵 FORTRAN 调用约定，写库须刷盘释锁且 MMI 须单值写入 [pdf:p5–p6]。
- **本文未涵盖或未报告**：无仿真方程、元件模型、潮流与拓扑处理器推导（见 [1–4]）[pdf:p1]、[pdf:p7]；未报告 SRP 算例精确节点/支路/机组数；未报告单周期 CPU 耗时、写库耗时、网络实测吞吐与画面延迟、锁等待时间或扰动误差曲线；未明言 C-Socket 传输层协议及消息 `code`/`type` 编码表；课程教学场景尚在开发中，未报告量化教学评估 [pdf:p6]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与协议结构
全文无显式编号数学公式（引见 [1–4]）[pdf:p1]、[pdf:p7]，唯一形式化定义为跨机 ASCII 报文控制头 `struct header`（`mess`）[pdf:p4–p5]：
- `char` 字段：`from`、`to`（`'V'`=VAX，`'A'`=Apollo）、`type`（子类）、`code`（大类）、`packets`（总包数）、`packet_number`（当前包号）、`packet_len[5]`（包长 ASCII 数组；原图印刷作 `packet_len,[ 5 ];`）[pdf:p4–p5]。
- `int` 字段：`pckts`、`pckt_number`、`pckt_len`（接收端整型副本）、`stat`（非零为错误码）、`len` [pdf:p5 Fig. 7]。

### 实验配置与项目来源
VAX 11-785 托管 RTPSS、数据库（FORTRAN）与 `COMM`（C）；Apollo DN570 支持 AEGIS、BSD 4.2 与 AT&T System V UNIX，运行 `BSD`、`LINK` 与 `MMI`（C），经 ASU 工程学院共享以太网互联 [pdf:p1–p2]、[pdf:p4–p5]。演示对象为 SRP 电网；RTPSS 源于 EPRI RP1415-2 项目，CDC 提供部分早期 MMI/数据库软件，SRP 与 ASU 资助建设 [pdf:p3–p4]、[pdf:p7]。

### 核心量化参数表

| 类别 | 指标 / 规格 | 原文数值 | 口径与定位 |
|---|---|---|---|
| 时间尺度 | 实时周期 / 慢动态步长 | 5 s（墙钟） / 1 s（5 步/周期） | 拓扑变更后维持 5 s [pdf:p1] |
| 系统规模 | RTPSS 设计上限 | ≤ 1,000 节点 | SRP 实际规模未报告 [pdf:p1] |
| 前端硬件 | Apollo DN570 | MC68010 @ 16 MHz；19 英寸 1024×800，256 色 | 色板超 1600 万色 [pdf:p1–p2] |
| 通信网络 | IEEE 802.3 以太网 | 最高 10 Mbps（共享） | 实测带宽/延迟未报告 [pdf:p4] |
| 数据库体量 | 访问源码库 / SCADA 源 | 约 4 MB / 约 1 MB | SCADA 未标按千节点计 [pdf:p5] |
| 数据库体量 | 网络源 / 数据库文件 | 约 2 MB / 约 20 MB（每千节点） | 驻留 VAX 磁盘 [pdf:p5] |
| 告警截屏 | 过载示例（Fig. 6） | Flow 384.6、Rate 377.2、Loading(%) 102.5 | AGUAFRIA–WESTWING 230 kV [pdf:p4] |
| 实测性能 | 耗时 / 延迟 / 吞吐 / 误差 | 原文未报告 | 仅定性称周期写库最慢 [pdf:p6] |

### 原稿图文口径微差注记
1. **进程与框图**：正文列 5 个协作进程（RTPSS、`COMM`、`BSD`、`LINK`、`MMI`）[pdf:p2]、[pdf:p5]；`Fig. 1` 未拆分 Apollo 通信为 `BSD`/`LINK`，另画无连线 `Display Generator` 框，且 `Database`/`Shared Memory` 沿用进程图例 [pdf:p2]。
2. **系统图电压**：正文称示“230 kV 以上（above 230 KV）”线路 [pdf:p2]，`Fig. 2` 图例实含 `500 KV`、`345 KV`、`230 KV` 与 `UNDERGROUND CABLE` [pdf:p3]。
3. **过载告警值**：`Fig. 6` 截屏并列给出 `Flow: 384.6`、`Rate: 377.2` 与 `Loading(%)102.5`，未说明计算口径 [pdf:p4]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 印刷页 | 原文资产与章节 | 核心内容 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 1400 | 题名/作者/注记；Abstract；Intro；RTPSS 节 | 真实作者（文本层误将 `Anjan Bose` 识作 `Anjan B O W`）；5 s/1 s 周期与千节点上限 | 核对作者拼写、出处与时间尺度 |
| [pdf:p2] | 1401 | `Fig. 1`；Apollo；Human Interface；Cooperating Processes；MMI | 双机进程框图；Apollo 硬件与多 OS；五进程协作与位图/链接结构 | 核对 `Fig. 1` 与正文五进程差异 |
| [pdf:p3] | 1402 | `Fig. 2`–`Fig. 3`；MMI（续）；Auto Display Gen（起） | SRP 系统图（500/345/230 kV 与电缆图例）及 `VIEW---A000--8` 区域图；Action Dots | 查验测试网拓扑、图例与二级画面 |
| [pdf:p4] | 1403 | `Fig. 4`–`Fig. 6`；Auto Gen（续）；Comm；Messages | `ORME` 站（文本层误识 `ORYB`）单线图、`SRP UNITS` 15 行机组表、过载表；10 Mbps 以太网 | 核对单线图量测、机组表与告警表 |
| [pdf:p5] | 1404 | `Fig. 7`；Messages（续）；Comm Daemons；Database；Access | `struct header` 代码框（文本层乱码）；`COMM`/`BSD`/`LINK` 桥接；4/2/1/20 MB 存储规模 | 核对报文头声明与数据库体量 |
| [pdf:p6] | 1405 | Access（续）；Write Through；Contention；Utilization；Conclusions | 符号二分查找；I/O 刷盘解锁；写锁防死锁、单值写与拓扑标志；ASU 科研与教学 | 查验并发锁机制与教学落地边界 |
| [pdf:p7] | 1406 | Conclusions（续）；Acknowledgement；References（1–7）；Biographies | EPRI RP1415-2、CDC、SRP 与 ASU 溯源；7 篇文献（含 [1–4]）；三位作者履历 | 追溯前序文献 [1–4] 与项目来源 |
