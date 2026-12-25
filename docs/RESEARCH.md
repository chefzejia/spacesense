# SpaceSense 外部生态与技术深研报告（人话版）

> 本文汇总 4 条公开生态调研轨道（开源智能家居与空间模型、装修前预演与物理旁路/多音箱、轻量数字孪生与 AI 执行安全护栏、国内外本地优先独立社区）的核实结论。4 条轨道均正常返回结果，未出现抓取报错；但公开资料不包含真实家庭 10–15 台混杂设备的断网实测与具体极米/小爱型号代际摸底，这部分证据缺口留给首切片现场补齐。

---

## 1. 一句话总判断

**零件齐活、整车空白——SpaceSense 没有直接撞车，站位精准。**

- **赛道真实水位**：2025–2026 年，开源智能家居的底座已经高度收敛到 `Home Assistant + ESPHome + MCP + 分层语义树`；本地 Matter 也从已归档的 `python-matter-server` 迁到了纯 TypeScript 的 `matterjs-server`。但几乎所有 Agent 接入都还停在「楼层 → 区域 → 设备名」的逻辑清单上，**没有一个开源项目把「房间几何 + 门窗/窗帘等动态开口 + 日照与雷达盲区预演 + 确定性安全护栏 + 预演直通实机（Sim-to-Live）」做成一个让任意 Agent 开箱即用的空间内核。**
- **最近似的对手**：商业侧只有 `SIMLAB`（Stages + SIM-ON）把装修前/封墙前 Matterport 扫描直接转成实机控制界面，但它走商业/Matterport 路线，不做 mmWave 盲区预演，也没有面向 LLM 的 Fail-Closed 空间控制内核。开源侧的 `ha-spatial-context`、`HA-Room-Daylight`、`Everything Presence Zone Configurator`、`Sunlight Visualizer` 各自打通了一块拼图，但彼此割裂。
- **站位校验**：SpaceSense 把「确定性空间内核 + 预演/诊断派生层 + 极简人类交互（90/9/1）」当主轴，**不重造设备驱动、不做 3D 炫技看板**，精准踩在别人交完学费才看清的正确象限里。

---

## 2. 同类项目与生态全景矩阵

| 项目（真实链接） | 定位 | 做得好的点 | 明显短板 / 与我们的差异 |
| --- | --- | --- | --- |
| [Home Assistant Official MCP (`mcp` & `mcp_server`)](https://www.home-assistant.io/integrations/mcp_server) | AI/MCP 官方底座 | HA 2025.2+ 原生双向支持 MCP Client 与 Server，带 OAuth 2.0 PKCE、暴露实体控制与管理工具 | 只认楼层/区域逻辑树和实体清单；无 3D 坐标、墙体/开口拓扑、遮挡与日照物理模型 |
| [Home Assistant Assist & Voice PE](https://www.home-assistant.io/voice-pe/) | 官方本地语音卫星 | 开源 ESP32 硬件 + ESPHome 固件，支持本地 Whisper/Piper 或 Speech-to-Phrase 与 Intent 路由 | 靠区域别名与扁平实体匹配指令，没有几何邻近度、视线或遮挡感知 |
| [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) | 社区最强 HA MCP 服务端 | 6 大类共 87 个工具，带模糊搜索、执行轨迹排障、自动化/看板 CRUD、OIDC 分级权限与进程内 HACS 组件 | 仍工作在 HA 实体/标签注册表上，无空间物理图；全量暴露工具易膨胀上下文 |
| [voska/hass-mcp](https://github.com/voska/hass-mcp) | 轻量 HA MCP 桥 | stdio/Docker 部署轻便，暴露状态、动作、历史、统计与错误日志（同类另有 `achetronic/hass-mcp`） | 薄透传桥，无空间拓扑、无诊断与护栏层 |
| [goruck/home-generative-agent](https://github.com/goruck/home-generative-agent) | HA 生成式 Agent 集成 | LangGraph + PostgreSQL/pgvector 语义记忆、摄像头场景识别、动态写自动化（轻量本地模型路线另有 `acon96/home-llm`） | 依赖重栈和摄像头；无持久 3D 空间世界图，也不适合单机轻量常驻内核 |
| [DrRSatzteil/openhab-semantic-mcp](https://github.com/DrRSatzteil/openhab-semantic-mcp) | openHAB 语义 MCP | 依托 `Location → Equipment → Point` 严格本体，显著减少 LLM 搜设备超时与死循环 | 只有逻辑语义树，无 3D 坐标、动态开口、遮挡或物理传播 |
| [GladysAssistant/GladysAssistant](https://github.com/GladysAssistant/GladysAssistant) | 本地优先轻量智能家居 | Node.js/Docker，界面清爽、隐私优先、自带内置 MCP 服务 | 扁平房间/设备抽象，无空间世界建模与物理预演 |
| [matter-js/matterjs-server](https://github.com/matter-js/matterjs-server) | 本地 Matter 控制器 | Open Home Foundation 主推（v9.0+），纯 TypeScript 替代 C++ CHIP SDK 编译，启动/重连更稳，就绪 Matter 1.5.1/1.6+；取代 2026 年中归档的 `python-matter-server`（终版 v8.1.2） | 纯协议/Fabric 控制器，没有上层空间语义或 Agent 安全护栏 |
| [SeloraHomes/ha-selora-ai](https://github.com/SeloraHomes/ha-selora-ai) | 本地小模型 HA 专精 | 2026 年 6 月登上 Show HN；Qwen3 1.7B（Q6，约 1.6GB）配 4 个 HA LoRA（共约 3.5GB），免昂贵 GPU 离线跑 | 聚焦问答与 YAML 草拟，无连续空间舒适闭环或空间图 |
| [Greminn/ha-spatial-context](https://github.com/Greminn/ha-spatial-context) | **最接近的空间图先行者** | 可描墙体（含材质/厚度与射频衰减）、门、窗、房间与多协议设备坐标，导出 `spatial_context.get_map` JSON 给 LLM 及无线拓扑叠加 | 仍是 2D/平面描图，缺 3D 垂直锚点、门窗/窗帘动态状态耦合及日照/雷达仿真 |
| [AKruimink/HA-Room-Daylight](https://github.com/AKruimink/HA-Room-Daylight) | 跨房间采光物理图 | 显式建模门、拱门、楼梯间、窗/天窗、窗帘状态与太阳方位/高度角，做多跳照度估算 | 专注采光估算，不是通用空间世界模型或 Agent MCP 接口 |
| [NoUsername10/Sunlight_Visualizer](https://github.com/NoUsername10/Sunlight_Visualizer) | 实时 HA 遮阳与日照建模 | 3D/2.5D 卡片输出每面墙/屋顶 0–100% 遮阳需求传感器（可选接入 Open-Meteo 辐射数据） | 不覆盖室内家具/传感器扫描，也不含周边建筑 LiDAR 遮挡预演 |
| [Shadowmap](https://www.shadowmap.org) | 装修前室外日照预演 | 浏览器 365 天全球地形/建筑/树木阴影模拟，支持手动放 3D 体块预演采光（同类有 `ShadeMap`、`SunCalc`） | 不建模室内与传感器位置，也无法直接编译进 HA 实机规则 |
| [laanlabs/openPlan3D](https://github.com/laanlabs/openPlan3D) | RoomPlan 建图与编辑 | 开源 SvelteKit + Three.js 2D/3D 编辑器 + iOS Apple RoomPlan LiDAR 伴侣 App，支持多房拼接与 JSON/USDZ 导出 | 只管静态户型导出，不接实时传感器、不做雷达/日照预演、不转实机管家 |
| [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) | 3D 娃娃屋 HA 看板 | 支持导入 RoomPlan / Sweet Home 3D，带彩色灯光渲染，平板流畅度较好 | 事后展示/控制面板，不是装修前预演或空间推理内核 |
| [adizanni/floor3d-card](https://github.com/adizanni/floor3d-card) & [FortranFour/floor3dx-card](https://github.com/FortranFour/floor3dx-card) | 3D 数字孪生 Lovelace 卡片 | 开创 HA Three.js 孪生；2025–2026 复刻（`giosci1994/floor3d-card` 用 Three.js 0.186/Lit 3；`floor3dx-card` 加 Draco/Meshopt/KTX2 与静态网格合并）缓解卡顿与断更 | 强依赖外部导出与手工绑网格，设备/家具改动易漂移；无 Agent 空间查询 API |
| [shmuelzon/home-assistant-floor-plan](https://github.com/shmuelzon/home-assistant-floor-plan) / [tentone/dt3d-ha](https://github.com/tentone/dt3d-ha) | 3D 建模与 HA 自动化衔接 | `home-assistant-floor-plan` 由 Sweet Home 3D 自动生成配置与渲染；`dt3d-ha` 内置 HA 3D 编辑器（同类有 `Alex-2t/home-twin`、`engus/RoomPilot`） | 仍服务人类可视化看板，不提供空间原语或预演闭环 |
| [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) | 2D 平面看板 | Inkscape SVG + CSS 映射到 HA，低功耗墙面平板极稳（浏览器直画同类有 `Matysh/houseplan-card`） | 纯 2D 前端展示，无 3D 几何、物理推理与 Agent API |
| [manycore-research/SpatialLM](https://github.com/manycore-research/SpatialLM) | 学术 3D 室内结构重建 | 从点云/视频重建结构化 3D 室内布局（同类前沿有 `kairos-homeworld`、`KunalMGupta/interioragent`、`ZikangLeng/AgentSense`） | 面向具身机器人或仿真，未接入实时家居控制平面与 MCP 运行时 |
| [minghanqin/LangSplat](https://github.com/minghanqin/LangSplat) | 3DGS 室内语义建图 | 开放词汇 3D 语言场；2025–2026 语义特征池方案降内存 75–90%（同类 `ConceptGraphs`、`HOV-SG`） | 科研级 GPU 管线，无法跑在扫地机或低功耗家用服务器上，未接实机控制 |
| [SIMLAB Stages & SIM-ON](https://sim-on.com) | 商业 Sim-to-Live 孪生 | **最贴近 Sim-to-Live 的商业先例**：衔接装修前/封墙前 Matterport 管线存档与实机 HA/Homey/SmartThings/KNX 控制（官网 [simlabinc.com](https://simlabinc.com)） | 闭源/Matterport 中心，无 mmWave FOV 预演与开源本地 Agent 护栏 |
| [EverythingSmartHome/everything-presence-addons](https://github.com/EverythingSmartHome/everything-presence-addons) | mmWave 雷达画区工具 | 配套 [everything-presence-pro](https://github.com/EverythingSmartHome/everything-presence-pro)，浏览器画多边形区/排除区，支持 0–45° 俯仰补偿与 LD2450 三目标实时追踪 | 只在物理装机后调实时遥测，不能在布线前拿 3D 扫描预演盲区与反射 |
| [TillFleisch/ESPHome-HLK-LD2450](https://github.com/TillFleisch/ESPHome-HLK-LD2450) | 低成本开源 mmWave | \$7–\$15 ESP32 + HLK-LD2450/LD2410 实现多人 X/Y 定位与微动感知（整机开源生态有 [Apollo Automation](https://github.com/ApolloAutomation/apollo-mmwave-main)、[Screek Workshop](https://github.com/screekworkshop)） | 需 DIY 走线/外壳，风扇/出风/薄墙距离门调试繁琐，无全屋编排 |
| [agittins/bermuda](https://github.com/agittins/bermuda) / [gbroeckling/padspanHA](https://github.com/gbroeckling/padspanHA) | BLE 室内定位 | 利用廉价 ESPHome/Shelly 蓝牙代理做房间定位；`padspanHA`（2026 年 11 月 Show HN）支持走动校准与约 5 秒刷新的 2D/3D 等轴测图 | 依赖随身手机/手环/标签，不能替代无感静态人在感知 |
| [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) | 扫地机去云端本地固件 | 纯本地 MQTT 吐 2D 分区地图（`ValetudoMap`），`v2026.08.0` 前后部分机型引入 Duststreamer 可选流 | 扫地机仅约 512MB–1GB RAM 且无 GPU/NPU，绝不能扛 3DGS 或语义建图 |
| [litinoveweedle/SmartIR](https://github.com/litinoveweedle/SmartIR) | 红外 + 功率闭环旁路 | 接替停滞的 `smartHomeHub/SmartIR`；配合计量插座功率阈值与 HA Universal Media Player 消除单向红外状态漂移（建模辅助另有 `bramstroker/homeassistant-powercalc`） | 需每台设备手写 YAML 粘合模板二值传感器与功率阈值 |
| [Weidav/ha-xgimi-projector-wake-control](https://github.com/Weidav/ha-xgimi-projector-wake-control) | 极米投影仪局域网控制 | 针对 MediaTek Android/Google TV 款支持本地 WoWLAN + ADB TCP 5555 免装 APK 控对焦/HDMI/方向键（另见 `manymuch/Xgimi-4-Home-Assistant` BLE、`inno3759/xgimi-pjlink`） | 随极米代际碎片化，深休眠断 Wi-Fi 时仍常需「通电自启 + 智能插座」兜底 |
| [music-assistant/server](https://github.com/music-assistant/server) | 多音箱统一编排（[官网](https://www.music-assistant.io)） | 原生 AirPlay 1/2（HomePod 立体声对）、TTS 自动压低音乐音量、Sendspin 开源节点采样级同步 | 无法在未刷机的闭源小爱与 Apple AirPlay 2 之间做真同步 |
| [idootop/open-xiaoai](https://github.com/idootop/open-xiaoai) | 小爱本地劫持与改造 | 曾验证 SSH 音频劫持、离线唤醒与 LLM 注入（同系 `idootop/mi-gpt`、`idootop/migpt-next`、`hanxi/xiaomusic`） | **高危警报**：`open-xiaoai`/`mi-gpt`/`migpt-next` 已于 2026-04-04 只读归档，`xiaomusic` 已于 2026-12-07 归档，不可押注 |
| [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) | 米家低成本桥接 | 自动发现并本地接入大量米家 Wi-Fi/BLE/Zigbee 设备，含小爱基础 TTS/控制 | 仍受厂商固件怪癖与部分云端 Token 限制，需筛选局域网可控能力 |
| [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) | 国内 ESP32-S3 AI 语音 | 超低成本且原生支持 MCP；社区衍生 `xinnan-tech/xiaozhi-esp32-server`、`mac8005/xiaozhi-mcp-ha`、`RealDeco/xiaozhi-esphome` | 原厂固件偏云端 LLM/ASR/TTS，需自建或刷 ESPHome 才满足纯本地语音耳嘴 |
| [PaulWieland/ratgdo](https://github.com/PaulWieland/ratgdo) | 反云端硬件旁路范本 | 极小 ESPHome/MQTT 板子把封闭车库门（Security+ 2.0）彻底解放为纯本地控制 | 单品类硬件方案，但「小板旁路」思路可直接复用 |
| [eclipse-ditto/ditto](https://github.com/eclipse-ditto/ditto) & [ertis-research/opentwins](https://github.com/ertis-research/opentwins) | 开源 IoT 数字孪生框架 | Ditto 的 reported/desired/current 三态协调与策略模型很干净；OpenTwins 整合 Kafka/InfluxDB/Grafana | JVM/Pekko + MongoDB 或整套 Kafka 栈过重，不适合单机家庭常驻 |
| [OpenRemote](https://openremote.io) / [Eclipse BaSyx](https://github.com/eclipse-basyx) / [ThingsBoard](https://github.com/thingsboard/thingsboard) | 边缘/工业孪生平台 | OpenRemote 支持 ARM64 边缘与 Modbus/KNX/MQTT；BaSyx 有 Go/Rust 轻量 AAS 组件；ThingsBoard 规则链成熟 | 各自绑定自身资产模型或工业 AAS 标准，且 ThingsBoard 新版转 BUSL 许可；缺 LLM 物理安全代理 |
| [Project-Haystack/xeto](https://github.com/Project-Haystack/xeto) / [BrickSchema/Brick](https://github.com/BrickSchema/Brick) / [Open223](https://open223.info) / [BuildingMOTIF](https://github.com/NatLabRockies/BuildingMOTIF) | 建筑语义本体与校验 | Haystack 5/Xeto 轻量带类型标签；Brick/ASHRAE 223P 支持 SHACL 校验；BuildingMOTIF 负责跨本体翻译与入场纠错（企业侧另有 [Azure DTDL/REC](https://github.com/Azure/opendigitaltwins-building)、[Google Digital Buildings](https://github.com/google/digitalbuildings)） | 纯元数据/校验层，无运行时协调器与护栏；RDF/SPARQL 对家庭单节点偏重 |
| [EMHASS](https://github.com/davidusb-geek/emhass) / [OpenEMS](https://github.com/OpenEMS/openems) / [evcc](https://github.com/evcc-io/evcc) | 声明式能量与温控协调 | EMHASS（MILP/MPC）、OpenEMS（Edge/Backend 分离）、evcc（本地光伏/桩协调）及 `versatile_thermostat` 证明离线声明式目标收敛极稳 | 专注能源/暖通单域，无统一空间几何或跨设备安全策略引擎（校园/仿真侧另有 [VOLTTRON](https://github.com/VOLTTRON/volttron)、[vicena-labs HVAC twin](https://github.com/vicena-labs/building-energy-hvac-digital-twin)、[BOPTEST](https://github.com/ibpsa/project1-boptest)） |
| [Frigate NVR](https://github.com/blakeblackshear/frigate) | 本地隐私视觉检测 | 本地 TPU/GPU/CPU 实时目标检测，配合 `valentinfrlch/ha-llmvision` + Ollama 做到视频绝不出屋 | 仅感知层，且客厅摄像头仍面临家庭隐私接受度阻力 |
| [KryptosAI/mcp-seatbelt](https://github.com/KryptosAI/mcp-seatbelt) | MCP L7 安全护栏代理 | 2025–2026 兴起的安全网关（同系有 `Belfeki-tn/agentguard`、`alibaba/open-guardrail`、`mughalhere/mcp-policy-guard`），在 Prompt 外做默认拒绝、参数校验、限频与人工审批 | 通用 L7 安全代理，需自写温限、阀门、回读核对等物理域规则 |
| [SHIELD (arXiv:2505.11494)](https://arxiv.org/abs/2505.11494) | 控制理论物理安全罩 | IROS 2025：用随机离散时间控制障碍函数（CBF）实时过滤黑盒策略输出 | 面向机器人/人形控制，并非家居 BMS 开箱组件；但思路印证「安全与智能解耦」 |
| [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) / [TRMNL](https://github.com/usetrmnl/trmnl-home-assistant) / [Timeframe](https://news.ycombinator.com/item?id=43360412) / [PaperMono](https://github.com/seamusc/papermono-shopping-list) / [Bubble Card](https://github.com/Clooos/Bubble-Card) / [WLED](https://github.com/wled/WLED) | 零交互舒适与克制审美 | 昼夜自动调光、墨水屏「慢信息」（Timeframe 2026 年 3 月 Show HN；PaperMono 约 2400 行 C++ + FastAPI）、移动优先卡片，家庭接受度极高 | 各自为单点体验组件，但直接定义了 SpaceSense「少打扰、高审美」的体验水位 |

---

## 3. 同行者雷达（Kindred Spirits）

- **最该直接对标/交流的空间原语同路人**
  - **Greminn**（[ha-spatial-context](https://github.com/Greminn/ha-spatial-context)）：同样在用结构化墙/门/窗/设备坐标 JSON 替代扁平区域名喂给 LLM，是当前理念最贴近的独立项目。
  - **AKruimink**（[HA-Room-Daylight](https://github.com/AKruimink/HA-Room-Daylight)）：验证了「动态门/窗/拱门/窗帘 → 多跳物理传播图」是真实刚需。
  - **NoUsername10**（[Sunlight_Visualizer](https://github.com/NoUsername10/Sunlight_Visualizer)）：把太阳几何编译成逐墙 0–100% 遮阳需求传感器，思路干净利落。
  - **Laan Labs**（[openPlan3D](https://github.com/laanlabs/openPlan3D)）：开源 iOS RoomPlan LiDAR + Web 2D/3D 编辑器 + JSON/USDZ，是我们建图管线的理想参考。
  - **Lewis Barclay / Everything Smart Home**（[everything-presence-pro](https://github.com/EverythingSmartHome/everything-presence-pro)）：把难调的雷达变成可视化画区产品，审美与实用性兼备。
  - **Julien Larocque-Dupont**（[ha-mcp](https://github.com/homeassistant-ai/ha-mcp)）与 **DrRSatzteil**（[openhab-semantic-mcp](https://github.com/DrRSatzteil/openhab-semantic-mcp)）：踩透了 Agent 操控制家居时的上下文爆炸与轨迹排障痛点。
- **底座与工程边界参考**
  - **[Open Home Foundation](https://github.com/OpenHomeFoundation)**（HA / ESPHome / Music Assistant / WLED）：本地优先运动的中枢，能借力绝不重复造轮子。
  - **Blake Blackshear**（[Frigate NVR](https://github.com/blakeblackshear/frigate)）与 **Paul Wieland**（[ratgdo](https://github.com/PaulWieland/ratgdo)）：分别是本地隐私视觉与小板子反云端旁路的教科书。
  - **Gabe Fierro**（[BuildingMOTIF](https://github.com/NatLabRockies/BuildingMOTIF)）、**Brian Frank**（[Project Haystack](https://project-haystack.org)）与 **[Open223](https://open223.info)**：借鉴「轻量强类型标签（Xeto）」和「入场语义校验」思路，不搬重型企业栈。
  - **Nommie00**（[Awesome-Safe-Embodied-AI](https://github.com/Nommie00/Awesome-Safe-Embodied-AI)）：持续追踪 CBF 与 LLM 物理执行器安全护栏前沿。
- **克制体验与中文开源生态**
  - **Bas Nijholt**（[Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting)）、**Joel Hawksley**（[Timeframe](https://news.ycombinator.com/item?id=43360412)）、**Clooos**（[Bubble Card](https://github.com/Clooos/Bubble-Card)）及 `piitaya`（Mushroom Cards）：提醒我们「家人觉得好用、不烦人」才是终局。
  - **Ashley Gittins**（[Bermuda BLE](https://github.com/agittins/bermuda)）、[Screek Workshop](https://github.com/screekworkshop)、[Apollo Automation](https://github.com/ApolloAutomation/apollo-mmwave-main)：低成本雷达与 BLE 节点参考。
  - **al-one**（[hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot)）、**虾哥 / 78**（[xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)）、**稚晖君**（[HoloCubic](https://github.com/peng-zhihui/HoloCubic)）与 **[瀚思彼岸 Hassbian](https://bbs.hassbian.com/)**：国内无损改造（暗装 86 盒继电器、N1/N100 迷你主机、ESP32 红外、开源 PCB）与极低成本硬件的大本营。
- **商业对照**
  - **[SIMLAB](https://simlabinc.com)**（[SIM-ON](https://sim-on.com)）：观察其如何把装修期/封墙前扫描延续到日常运维，避免建模完即吃灰。

---

## 4. 反面教材与高频踩坑清单

1. **80–90% 数字孪生死在「炫技面子屏」**：行业分析指出高达 75% 数字孪生未达 ROI、80–90% 试点卡死在「pilot purgatory」。通病是先做 3D CAD 被动展示屏，底层数据碎片化、上线没人管导致迅速漂移。`adizanni/floor3d-card` 也把同样的坑踩了一遍：HA/Lit/Three.js 升级不断弄挂卡片；依赖外部 Blender/Sweet Home 3D 导出 + 手动绑实体，换台设备就得重绑；持续 WebGL + HA 全局 WebSocket 广播直接把 24/7 低内存墙面平板烧卡烧崩。
2. **把 200+ 设备平铺塞进 MCP**：裸暴露 200+ 实体直接吞掉 30k+ tokens，本地 8B–30B 模型立刻超时、死循环或乱调接口。
3. **押注小爱破解生态遭遇 2026 归档断崖**：`idootop/mi-gpt`、`idootop/migpt-next`、`idootop/open-xiaoai` 已于 **2026-04-04** 全部只读归档，`hanxi/xiaomusic` 于 **2026-12-07** 归档（2025 年中已发出弃用通知）。再把主语音入口建在私有劫持上维护成本极高；且未刷机小爱与 Apple AirPlay 2 至今无法采样级多房同步。
4. **误把扫地机（Valetudo）当 3DGS / 语义建图机**：扫地机只有约 512MB–1GB RAM、无 GPU/NPU，连机载渲染 PNG 都费劲；前向 RGB 避障摄像头锁在厂商闭源导航里（Duststreamer 仅对少数机型提供可选流），贴地视角遮挡极重。
5. **毫米波雷达「盲装」**：HLK-LD2450 视场角为水平 ±60°（共 120°）、垂直 ±35°、量程 6m；平墙直装两侧与正下方必出死角，玻璃/家电产幽灵反射，风扇/空调出风/薄墙透波易误报。Aqara FP2 虽能本地直连 HomeKit，但划区与抗干扰被锁在 Aqara App 里。
6. **靠 Prompt 约束物理安全**：间接提示词注入、幻觉或工具循环可触发真实物理误操作。只把安全红线写进系统提示词等于裸奔，必须外置确定性策略网关、频控与硬件回读核对。
7. **给单家庭节点背上重型企业栈 / C++ 编译债**：硬上 Ditto（JVM/Pekko + MongoDB）、OpenTwins（Kafka 全家桶）或 REC + Azure DTDL 会把运维拖垮；Matter 从旧 `python-matter-server` 迁到纯 TS `matterjs-server` 也印证了砍掉重依赖的价值。
8. **用纯视觉特征做跨装修锚点**：装修前扫好的 3DGS 或视觉特征点，一刷墙、封板、摆家具就会失配，Sim-to-Live 坐标系必须靠结构墙/转角等几何原语稳住。

---

## 5. 对现有原语、骨架与首切片的具体启发与校准建议

### 5.1 对照 `docs/ARCHITECTURE.md` 的原语与分层校准

| 现有条目 | 判定 | 具体校准建议 |
| --- | --- | --- |
| 三层单向 DAG & 淘汰 3D 常亮面板 | **保留（已被强证实）** | 维持「零交互优先 + 实体盲按」。未来的手机/平板空间预演器按需加载静态快照或轻量 2D/2.5D/LOD 视图，严禁持续 WebGL 绑全局 WebSocket 常驻。 |
| `Space`（Truth） | **保留并强化** | 明确建模「结构墙（含材质/厚度）+ 门/窗/拱门/窗帘等动态开口」拓扑，别只存静态户型多边形；用建筑结构坐标（墙/转角，对齐 RoomPlan）承接跨装修锚定，避免裸视觉特征失效。 |
| `Node`（Truth） | **保留并强化** | 补充两类关键信息：① 与底层注册表（如 HA Entity ID）的稳定同步键，避免 `floor3d-card` 式手工重绑漂移；② 传感器物理安装参数（如 mmWave 安装角、0–45° 俯仰、FOV 与易反射面），好让 `RehearsalPlan` 真能算出盲区。 |
| `ComfortIntent` / `DesiredState` / `ObservedState` | **保留并强化** | 声明式收敛 + `generation` + 旁路功率反馈完全合流业界最佳实践。补一条刚性动作：**关键执行后必须做硬件回读核对（read-back）与模型漂移检测**，及时暴露离线/红外丢步。 |
| `SafetyGuardrail`（Truth，Fail-Closed） | **保留并强化落地形态** | 明确把它实现为**LLM Prompt 之外的独立确定性校验关口（PDP）**：默认拒绝、禁令覆盖允许（参考 AWS Cedar / OPA-Rego / MCP L7 代理）、参数边界、调用限频与人工确认（HITL）；非授权本地画面/作息绝不出网。 |
| `ObservationLedger`（Truth） | **保留** | 默认纯本地追加留存；感知策略坚持**非摄像头优先**（mmWave/BLE/温湿度/照度/功率），减少家庭隐私阻力。真需视觉时对齐 `Frigate + 本地 Ollama` 纯本地路径。 |
| `RehearsalPlan` / `DiagnosisProposal`（Derived） | **保留（核心护城河）** | 这是开源界真正的真空地带：把 `Everything Presence Zone Configurator` 的 FOV 盲区投影与 `Sunlight_Visualizer` 的逐墙遮阳计算前移到装修/装机前的同一份 `Space` 上纯算出来，确认后直接演进为实机规则。 |
| Agent 工具面（契约补强） | **新增硬约束** | **严禁把全量实体清单平铺暴露给 Agent。** 采用「按房间/跳数/开口连通性裁剪的紧凑空间子图查询 + 粗粒度舒适意图原语 + 执行轨迹诊断」（借鉴 `openhab-semantic-mcp` 与 `ha-mcp` 的模糊搜索/trace 排障，但不搬运 87 个管理杂项）。 |

### 5.2 对 5 个待决项（Open Decisions）的收敛建议

1. **底层生态桥接**：**首选桥接 `Home Assistant`（叠加 `ESPHome` / `Zigbee2MQTT` / `hass-xiaomi-miot`）；Matter 直接上 `matterjs-server`（绝不碰已归档的 `python-matter-server`）。** 语义标签借鉴 Haystack/Xeto 的轻量强类型思路，不上重型 RDF/SPARQL 图数据库，也不上 Ditto/OpenTwins。
2. **空间建图与预演载体**：**主走 iPhone LiDAR（RoomPlan JSON/USDZ，参考 `openPlan3D`）+ 户型图描边保底**，载体用轻量 2D/2.5D 或按需 3D。**明确剔除「扫地机/Valetudo 做 3DGS 建图」**，Valetudo 只当 2D 清洁/分区源；3DGS 留作独立 GPU 按需远期项。
3. **多音箱语音统一入口**：**及时调低对小爱破解的预期。** 鉴于 2026 年小爱改造主力仓全面归档，主线收敛为 `Music Assistant`（统管 HomePod AirPlay 1/2、TTS 压低音量与 Sendspin 开源多房同步）+ `hass-xiaomi-miot` 仅保底现有小爱基础 TTS/控制；若需新增低成本就近耳嘴，评估 ESP32-S3（HA `Voice PE` 或刷 ESPHome 的 `xiaozhi-esp32`）。
4. **24h 常驻内核与 Agent 接口**：宿主机用 `\$100–\$150` N100 迷你主机或 Mac mini 当无状态壳（比 SD 卡树莓派稳）；接口做**瘦 MCP 子图 + CLI/HTTP 同源契约**。参考 `Selora` 的 Pragmatic 分层，常用确定性指令走快路径，不事事调大模型。
5. **典型物理旁路闭环**：先核对家中极米具体型号——新款 MediaTek Android/Google TV 测 `WoWLAN + ADB TCP 5555`（免装 APK），老款或深休眠款测 `PJLink` / `BLE 唤醒` / 「通电自启 + 计量插座」兜底；红外老设备统一走 `Broadlink/ESPHome IR + SmartIR + 计量插座功率阈值 + Universal Media Player`。

### 5.3 首个实证切片最该验证哪一刀？

**只切一刀：「2 个真实房间 RoomPlan/描边入库 → 紧凑 `Space` 子图 + 1 个 mmWave 盲区/日照纯计算 `RehearsalPlan` → 经瘦 MCP + 外置 Fail-Closed `SafetyGuardrail` 跑通 1 条物理旁路（极米投影仪或空调红外+计量插座）+ 功率回读核对」。**

- **为什么先切这一刀**：零多余硬件采购、绕开已归档的小爱刷机坑、不写 3D 炫技前端，直击 SpaceSense 两个不可替代的核心假设——① 紧凑空间子图相比平铺实体列表是否更省 token 且更少犯错；② `RehearsalPlan` 能否在装机前算出真实死角/遮阳并无缝落到实机 `Node` 与安全护栏里。
- **首切片明确不做**（防失焦）：3DGS 室内重建、小爱与 HomePod 跨生态同步播放、多房语音就近仲裁、墙面 3D 常亮大屏。
- **过关判据（3 条硬指标）**：
  1. 任意 Agent 只读单房/邻房紧凑子图就能答准门窗开口、雷达盲区与日照遮挡，token 消耗明显低于平铺暴露实体表；
  2. 物理旁路在断外网时仍能走完 `DesiredState → SafetyGuardrail → 执行 → 功率回读更新 ObservedState`，且越界/缺确认操作被确定性拦下；
  3. 增删 1 台设备时无需手工重绑任何 3D 网格。
