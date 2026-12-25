# Architecture

本文档定义 SpaceSense 的确定性骨架、核心原语权属、安全失败边界与待实证技术项。具体实现语言、存储引擎、生态桥接与建图渲染方案均在实证后再收敛，契约层保持宿主与厂商无关。

## 分层与单向依赖（DAG）

```text
[Agent & 人类入口层]
  任意 AI Agent（开箱即用协议 / CLI）
  人类分层交互：90% 零交互 / 9% 物理与语音意图 / 1% 手机平板电脑空间预演与诊断
                      │
                      ▼
[确定性空间内核层]（宿主仅是可替换 Shell 壳）
  Space + Node 模型 · ComfortIntent · 声明式 Reconciler
  SafetyGuardrail（Fail-Closed）· ObservationLedger · Rehearsal & Advisor
                      │
                      ▼
[务实硬件接入层]
  主流开放协议 / 成熟生态桥 · 低成本物理旁路（红外 + 计量插座等）· 本地视觉 · 音箱耳嘴
```

- **依赖方向**：`Agent & 人类入口层 → 确定性空间内核层 → 务实硬件接入层`。上层只能通过原语契约读写内核，严禁绕过 `SafetyGuardrail` 直控硬件；底层厂商协议与私有字段严禁泄漏进 `Space` 与 `ComfortIntent` 原语。

## 核心原语与状态所有权（Truth / Derived / Cache）

| 原语 | 分类 | 唯一所有者（契约锚点） | 约束与重建规则 |
| --- | --- | --- | --- |
| `Space` | **Truth** | [space-model.schema.json](../contracts/space-model.schema.json) `#/$defs/Space` | 物理房间、门窗朝向、遮挡物与功能区的唯一真相，禁维护平行户型副本 |
| `Node` | **Truth** | [space-model.schema.json](../contracts/space-model.schema.json) `#/$defs/Node` | 锚定物理位置的设备清单、能力、务实接入分级（`accessTier`）与改造成本标签 |
| `ComfortIntent` | **Truth** | [comfort-and-reconciliation.schema.json](../contracts/comfort-and-reconciliation.schema.json) `#/$defs/ComfortIntent` | 人类或经确认的舒适目标意图，替代脆弱的离散 `if-else` 自动化 |
| `SafetyGuardrail` | **Truth** | [comfort-and-reconciliation.schema.json](../contracts/comfort-and-reconciliation.schema.json) `#/$defs/SafetyGuardrailPolicy` | 门锁、安防、水电燃气、极温与频控等硬安全边界，AI 不可绕过 |
| `DesiredState` | **Truth** | [comfort-and-reconciliation.schema.json](../contracts/comfort-and-reconciliation.schema.json) `#/$defs/DesiredNodeState` | 带单调递增 `generation` 的单节点期望目标状态 |
| `ObservedState` | **Cache** | [comfort-and-reconciliation.schema.json](../contracts/comfort-and-reconciliation.schema.json) `#/$defs/ObservedNodeState` | 设备最新实测状态快照（含旁路功率反馈），可由硬件重新采集重建 |
| `ObservationLedger` | **Truth** | 本地追加式环境与设备时序账本（实现待选） | 支撑空间诊断与复盘，默认纯本地留存 |
| `RehearsalPlan` | **Derived** | [rehearsal-and-diagnosis.schema.json](../contracts/rehearsal-and-diagnosis.schema.json) `#/$defs/RehearsalPlan` | 基于 `Space` + 虚拟/现有 `Node` 纯计算出的预演问题、分层 BOM 与预埋建议，禁双写 |
| `DiagnosisProposal` | **Derived** | [rehearsal-and-diagnosis.schema.json](../contracts/rehearsal-and-diagnosis.schema.json) `#/$defs/DiagnosisProposal` | 基于 `Space` + `Node` + `ObservationLedger` 产出的改进建议；经人工批准后才显式写入 Truth |

## 失败边界与关键决策

- **分层失败语义**：
  - 严格 **Fail-Closed**：`SafetyGuardrail` 无法求值、高危能力（门锁 / 安防 / 燃气 / 水阀 / 主电 / 极温）未通过确定性边界检查或缺少人工确认、持久状态写入失败、或摄像头原始画面与作息数据未获显式授权即企图出网 → 直接阻断执行并明确告警。
  - 显式降级：外网或云端大模型断连时，本地确定性舒适收敛与实体开关继续运行；单个非关键传感器离线时，仅标记对应区域覆盖降级；视觉流不可用时，自动退回环境传感器。
- **关键决定与淘汰方案（Why not X）**：
  - 淘汰“3D 炫技点开关面板 / 墙面固定电子屏”：操作效率远低于零交互自适应与实体盲按；空间可视化只服务空间世界模型、装修预演与盲区诊断。
  - 淘汰“重写海量厂商私有驱动 / 强求 100% 设备接入”：遵循舒适杠杆优先原则，主流协议吃满，封闭老设备走低成本物理旁路（红外 + 计量插座），低频杂项直接忽略。
  - 淘汰“多音箱各自维持大脑与自动化规则”：全屋只留 1 个本地常驻大脑，多个小爱 / HomePod 统一降级为带物理坐标的语音耳嘴。
  - 淘汰“绑定特定宿主硬件”：Mac mini、迷你主机或任意常驻设备只是 Shell 壳，核心价值在于让任意 Agent 开箱即用的确定性空间原语。

## 进入项目后的待实证技术项（Open Decisions）

| 待决项 | 候选方向 | 实证验证方式 |
| --- | --- | --- |
| 底层生态桥接 | 直接桥接 Home Assistant vs Matter / MQTT 轻量直连组合 | 用真实家庭 10–15 台混杂设备测接入耗时、本地断网可靠性与维护成本 |
| 空间建图与预演载体 | iPhone LiDAR（RoomPlan）/ 户型图导入 / 2.5D 或轻量 3D 视图 / 3DGS 按需探索 | 拿 2 个真实房间测建图耗时、门窗/遮挡精度与预演诊断清晰度 |
| 多音箱语音统一入口 | 小爱对话桥接 + HomePod HomeKit 意图映射 / AirPlay 分区播报 | 实测“就近唤醒 → 意图执行 → 所在房间轻声回复”的延迟与误触发率 |
| 24h 常驻内核与 Agent 接口 | 实现语言、持久存储及 Agent 工具面（CLI / MCP / HTTP） | 评估零黑盒维护性、崩溃恢复速度与任意 Agent 开箱即用成本 |
| 典型物理旁路闭环 | 极米投影仪等跨生态设备的局域网直控 vs 红外桥 + 计量插座功率闭环 | 实测状态准确度、开关延迟与总改造成本（元/台） |
