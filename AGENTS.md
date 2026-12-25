# SpaceSense

面向物理空间（以家庭为起点，可延展至商业空间与工厂）的活体空间模型与舒适体验管家，打通「空间预演 → 低成本务实改造 → 24h 本地无感舒适收敛 → 持续空间诊断」，让任意 AI Agent 开箱即用；**不做**炫技式 3D 开关面板，**不重写**冷门家电私有驱动。

## 项目专属约束

1. **第一性目标与务实边界**：唯一北极星是“更好的生活体验”。优先吃满主流多协议设备；对封闭或极低市占率设备不绕弯子硬破解，直接提供极低成本物理旁路（如红外桥、计量插座闭环）或主动建议忽略。
2. **唯一真相与宿主无关**：全屋只有一个本地常驻空间大脑与 `Space` / `Node` / `ComfortIntent` 真相源；多音箱（小爱、HomePod 等）一律降级为带房间坐标的语音耳嘴，严禁多脑规则打架。宿主硬件（Mac mini / Linux 盒等）仅是可替换运行壳；核心原语与工具面必须让 Agent 开箱即用。
3. **安全与隐私 Fail-Closed**：门锁、安防、水电燃气、极温与高危物理执行必须经过确定性 `SafetyGuardrail` 校验，任何无法证明安全边界或校验失败的 AI 意图一律阻断（Fail-Closed）；摄像头原始画面与作息记录默认纯本地离线。
4. **技术栈未锁死原则**：具体编程语言、存储、生态桥接、建图与渲染形态均为待实证项，写入 `docs/ARCHITECTURE.md` 待决清单前不得在契约层夹带特定语言或厂商假设。

## 修改与验证

```bash
python3 - <<'PY'
import json, pathlib, re
root = pathlib.Path(".")
schemas = sorted(root.glob("contracts/*.schema.json"))
assert schemas, "missing contracts/*.schema.json"
def check_refs(doc, obj, p):
    if isinstance(obj, dict):
        ref = obj.get("$ref")
        if isinstance(ref, str) and ref.startswith("#/"):
            cur = doc
            for seg in ref[2:].split("/"):
                assert seg in cur, f"{p} broken ref {ref}"; cur = cur[seg]
        for v in obj.values(): check_refs(doc, v, p)
    elif isinstance(obj, list):
        for v in obj: check_refs(doc, v, p)
for p in schemas:
    doc = json.loads(p.read_text("utf-8"))
    for k in ("$schema", "$id", "title", "$defs"): assert doc.get(k), f"{p} missing {k}"
    check_refs(doc, doc, p)
for md in [root / "AGENTS.md", root / "README.md", *sorted(root.glob("docs/*.md"))]:
    text = md.read_text("utf-8")
    assert "\x3c!--" not in text, f"{md} contains html comment"
    for target in re.findall(r"\[[^\]]+\]\(([^)#]+)", text):
        if not target.startswith(("http://", "https://", "mailto:")):
            assert (md.parent / target).resolve().exists(), f"{md} broken link: {target}"
print(f"ok: {len(schemas)} schemas and markdown links verified")
PY
```

## 按需路由

- [项目说明](README.md)：人话版定位、分层交互与家庭首个验证切片。
- [架构契约](docs/ARCHITECTURE.md)：核心原语表、`Truth / Derived / Cache` 权属、DAG、失败边界、淘汰方案与待实证项。
- [外部生态深研](docs/RESEARCH.md)：2025–2026 同类项目矩阵、同行者雷达、踩坑清单与首切片校准建议。
- [空间与设备契约](contracts/space-model.schema.json)：`Space`、`Room`、`Opening`、`Obstacle`、`Zone`、`Node` 定义。
- [舒适意图、收敛与安全契约](contracts/comfort-and-reconciliation.schema.json)：`ComfortIntent`、`DesiredNodeState`、`ObservedNodeState`、`SafetyGuardrailPolicy` 定义。
- [预演与空间诊断契约](contracts/rehearsal-and-diagnosis.schema.json)：`RehearsalPlan`、`BomItem`、`CoverageFinding`、`DiagnosisProposal` 定义。
