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
# coverAgent · 自适应自治智能体

> **中国国际大学生创新大赛（2026）· 产业赛道 · 国产操作系统软件组**
> 命题：**基于 openJiuwen 的面向复杂环境的自适应智能体系统**（命题企业：华为技术有限公司）
>
> 构建 **Memory → Planning → Evolution** 三环耦合闭环：记忆为规划提供经验先验，规划结果反哺记忆更新，
> 执行反馈驱动重规划。**每一次演进都被 sha256 锁档、可被第三方复算验证**。

---

## 一句话价值主张

> coverAgent 把「记忆」变成「规划的先验」，把「执行反馈」变成「记忆的更新」——让智能体每完成一个任务
> 就比上一次更聪明；并且每一次演进都被哈希锁档、可被第三方复算验证，让"自演进"从口号变成可审计的事实。

## 命题对齐

| 命题要求 | 本作品实现 | 实证 |
| -------- | ---------- | ---- |
| Memory + Planning 融合 | 检索历史经验作为规划先验；规划结果回写记忆 | ✅ |
| 自适应机制 | 任务分类器 + 策略路由器，按任务类型动态选策略 | ✅ |
| 闭环优化 执行→反馈→更新→再执行 | 四态判定 + 教训提炼 + 记忆回写 + 重规划 | ✅ |
| 复杂任务 ≥5 步 | 6 步文献综述任务 | ✅ |
| 多轮优化 ≥2 轮 | 冷启动轮 + 记忆导引轮 | ✅ |
| 系统整体性 | 三环耦合，不可拆分 | ✅ |

## 快速运行（零依赖）

```bash
# ★ 自适应智能体三闭环演示（对应命题核心要求）
python3 scripts/demo_adaptive_agent.py --reset

# 自治闭环四态+锁档演示
python3 scripts/demo_closed_loop.py "整理本周产出并确权归档"

# 在线服务（FastAPI，TAT 部署就绪）
pip install -r scripts/requirements.txt && python3 scripts/app.py   # 端口 8766
```

### 实测输出（自适应演示）

```
第 1 轮 · 冷启动（无记忆）  → 四态=FAILED  通过=4/6  成功率=0.667  root=46a13fa7...
                          → 记忆回写 2 条教训
第 2 轮 · 记忆导引          → 召回经验=是  计划 8 步（含 2 个历史教训守卫步）
                          → 四态=OK      通过=8/8  成功率=1.0    root=66e76ebf...

自演进提升：0.667 → 1.0  (Δ = +0.333)
三闭环达成核对：①Memory→Planning ②Planning→Memory ③≥5步 ④≥2轮 ⑤整体性  全部 PASS
```

> ⚠️ 成功率来自代码中公开的确定性机制模型，用于演示三闭环机制本身，**非真实 LLM 基准测试**。

## 现场验证（非脚本伪造）

```bash
# 复算自适应账本最新根哈希
python3 -c "import json;l=json.load(open('assets/adaptive_ledger.json'));print(l[-1]['root_hash'])"

# 复算自治闭环账本
python3 -c "import json;l=json.load(open('assets/ledger.json'));print(l[-1]['root_hash'])"

# 浏览器访问第三方真值端点，与本地根哈希对账
# https://huodouai.com/api/status
```

## 文档导航

| 文档 | 说明 |
| ---- | ---- |
| [作品定位（命题对齐）](docs/作品定位_自适应智能体系统.md) | 命题逐条对齐 + 架构图 + 待补事项 |
| [技术报告](docs/技术报告_三件套.md) | 三闭环机制 / 实验 / 创新点 |
| [架构设计方案](docs/架构设计方案_规枢.md) | 模块划分、数据流、三刻度分层表、里程碑 |
| [赛道适配说明](docs/赛道适配说明.md) | 赛道规则映射与待确认项 |
| [闭环时序图](docs/闭环时序图.md) | 单次自治闭环时序 |
| [里程碑甘特图](docs/里程碑甘特图.md) | M0–M5 排期 |
| [证据索引表](docs/证据索引表.md) | 每条判定对应的实证依据 |

## 技术底座

- **自治内核**：Ω-Brain 六阶内核 Ω¹~Ω⁶（规划→执行→自检→锁档闭环，节点 DID-BR-000002）
- **记忆存储**：JSON 追加式（可平滑迁移 SQLite+WAL `pool.db` + FAISS 512维）
- **锁档确权**：sha256 内容寻址 + Merkle-DAG + eFuse 只读护栏
- **自适应机制**：任务分类器 + 策略路由器 + 历史教训守卫步注入
- **公开佐证**：火斗云智 AIOS 真值端点 `/api/status`

## 仓库结构

```
coverAgent/
├── README.md
├── docs/
│   ├── 作品定位_自适应智能体系统.md   ← 命题对齐（主文档）
│   ├── 技术报告_三件套.md
│   ├── 架构设计方案_规枢.md
│   ├── 赛道适配说明.md
│   ├── 闭环时序图.md
│   ├── 里程碑甘特图.md
│   └── 证据索引表.md
├── scripts/
│   ├── demo_adaptive_agent.py      ← ★ 自适应三闭环演示（零依赖）
│   ├── demo_closed_loop.py         ← 自治闭环演示（零依赖）
│   ├── app.py                      ← FastAPI 在线服务
│   ├── gate.py / gen_manifest.py   ← CI 门禁
│   ├── push_to_modelscope.py       ← 魔搭推送
│   ├── run_demo.sh / run_server.sh
│   └── requirements.txt
├── assets/
│   ├── ledger.json                 ← 自治闭环锁档账本
│   ├── adaptive_ledger.json        ← 自适应演进锁档账本
│   └── agent_memory.json           ← 经验记忆库
├── .github/workflows/ci.yml
└── .gitcode/workflows/ci.yml
```

## 在线入口

| 平台 | 链接 | 说明 |
| ---- | ---- | ---- |
| 魔搭数据湖（作品数据集） | https://modelscope.cn/datasets/zongyuanroot/coverAgent-autonomous-agent | 公开可访问，含全部物料 |
| AtomGit（代码仓库） | https://atomgit.com/zongyuangen/coverAgent | 开源仓库，含 CI 门禁 |

## 待补事项（诚实列缺）

- ⏳ openJiuwen 平台实跑证据（当前为独立原型，**设计态**）
- ⏳ 真实企业场景数据接入
- ⏳ 个人成长章节（评审 30 分）
- ⏳ 团队协作章节（评审 20 分）

---

*—— coverAgent 团队 ｜ 中国国际大学生创新大赛（2026）· 产业赛道 · 华为 openJiuwen 命题 ｜ 底座 Ω-Brain 六阶内核 DID-BR-000002*

内容由AI生成
