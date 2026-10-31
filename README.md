---
AIGC:
  Label: "1"
  ContentProducer: 001191340100MA8QP9WJ5400000
  ProduceID: 8b46196b-b2a0-4ef6-9bee-321f3d3be1b9:art_335e128494c0102bc8fc11120797d7c0
  ReservedCode1: ""
  ContentPropagator: 001191340100MA8QP9WJ5400000
  PropagateID: 8b46196b-b2a0-4ef6-9bee-321f3d3be1b9:art_335e128494c0102bc8fc11120797d7c0
  ReservedCode2: ""
---
# coverAgent · 自治闭环智能体

> **国创赛2026 · 智能体(Agent)赛道参赛作品**
>
> 封装 Ω-Brain 六阶自治内核（Ω¹规划→Ω²执行→Ω³自检→Ω⁴~Ω⁶锁档），现场证明「AI 能自主完成 规划 → 执行 → 自验证 → 确权」完整闭环——每一次产出都被 sha256 锁档、可被公开真值端点复验。

---

## 一句话价值主张

> 用一个封装 Ω-Brain 内核的自治 Agent 应用，现场证明「AI 能自主完成 规划 → 执行 → 自验证 → 确权」的完整闭环，而非依赖脚本编排的演示假象——每一次产出都被哈希锁档、可被公开真值端点复验。

## 三刻度挂牌（设计态基线）

| 刻度     | 当前已实证 | 参赛目标（M1–M2） |
| -------- | ---------- | ---------------- |
| 自治层级 | L2         | L5 编排自治闭环  |
| 权限层级 | L2 执行域  | L3 编排域        |
| 工程化   | Lv2 纪律态 | Lv4 闭环态       |

> L6–L10+ 依赖云端+多节点，一律标注「设计态/依赖云端」，不计入参赛可验证基线。

## 快速运行（零依赖）

```bash
# 仅用 Python 标准库，无需安装任何包
python3 scripts/demo_closed_loop.py "整理本周产出并确权归档"

# 或一键运行
chmod +x scripts/run_demo.sh
./scripts/run_demo.sh "分析本周数据并生成报告"
```

输出包含：五阶段进度、四态判定、sha256 根哈希、Merkle-DAG 链条、在线真值对账、Mermaid 状态图、结构化 JSON 台账。

## 现场验证（非脚本伪造）

```bash
# 复算账本最新根哈希
python3 -c "import json;l=json.load(open('assets/ledger.json'));print(l[-1]['root_hash'])"

# 浏览器访问第三方真值端点，与本地根哈希对账
# https://huodouai.com/api/status
```

## 文档导航

| 文档 | 说明 |
| ---- | ---- |
| [架构设计方案](docs/架构设计方案_规枢.md) | 模块划分、数据流、三刻度分层表、里程碑 |
| [技术报告](docs/技术报告_三件套.md) | 创新性 / 技术深度 / 完成度 |
| [闭环时序图](docs/闭环时序图.md) | 单次自治闭环时序 |
| [里程碑甘特图](docs/里程碑甘特图.md) | M0–M5 排期 |
| [证据索引表](docs/证据索引表.md) | 每条判定对应的实证依据 |

## 技术底座

- **自治内核**：Ω-Brain 六阶内核 Ω¹~Ω⁶（规划→执行→自检→锁档闭环，节点 DID-BR-000002）
- **记忆存储**：SQLite+WAL (`pool.db`) + FAISS 512维向量
- **锁档确权**：sha256 内容寻址 + Merkle-DAG + eFuse 只读护栏
- **公开佐证**：火斗云智 AIOS 真值端点 `/api/status`

## 仓库结构

```
guochuang-2026-coverAgent/
├── README.md                      ← 本文件
├── docs/
│   ├── 架构设计方案_规枢.md
│   ├── 技术报告_三件套.md
│   ├── 闭环时序图.md
│   ├── 里程碑甘特图.md
│   └── 证据索引表.md
├── scripts/
│   ├── demo_closed_loop.py        ← 自治闭环轻演示（零依赖）
│   ├── run_demo.sh                ← 一键运行
│   └── requirements.txt
└── assets/
    └── ledger.json                ← sha256 锁档账本（运行后生成）
```

## 在线入口

| 平台 | 链接 | 说明 |
| ---- | ---- | ---- |
| 魔搭数据湖（作品数据集） | https://modelscope.cn/datasets/zongyuanroot/coverAgent-autonomous-agent | 公开可访问，含全部物料 |
| AtomGit（代码仓库） | https://atomgit.com/zongyuangen/coverAgent | 开源仓库，含 CI 门禁 |

## 在线佐证

- 真值端点：`https://huodouai.com/api/status`（ONLINE，heartbeat 实时）
- 联邦状态：`https://huodouai.com/v1/federated/status`

---

*—— 规枢 · 元极恒一架构规划子专家 ｜ 落点 guochuang-2026 / coverAgent ｜ 底座 Ω-Brain 六阶内核 DID-BR-000002*

内容由AI生成
