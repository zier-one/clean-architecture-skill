# clean-architecture

> Skill 名称：`clean-architecture` · 仓库：`clean-architecture-skill`

> 把 Robert C. Martin 的《Clean Architecture》蒸馏成 **13 个可执行的架构能力单元**。
> 不是读书笔记，也不是内容摘要——给它一个真实的架构问题，它会按意图路由到对应能力卡，输出可落地的决策记录。

**一句话**：用边界和依赖方向，把业务策略从技术细节里隔离出来；让"要不要拆、拆在哪、拆多重"变成可判断、可复查的决策，而不是审美之争。

---

## 快速开始

### 安装

```bash
# 推荐：skills CLI
npx skills add zier-one/clean-architecture-skill

# 或手动克隆到用户级 skills 目录
git clone https://github.com/zier-one/clean-architecture-skill.git
mkdir -p ~/.agents/skills
cp -R clean-architecture-skill ~/.agents/skills/clean-architecture
```

适用于任何读取 `SKILL.md` 的 agent（Codex、Copilot、OpenCode、Zed 等）。无运行时依赖，纯 Markdown。

> 新装的 skill 通常要**新开一个会话**才会进入宿主的 skills 列表。

### 使用

直接问架构问题，不需要指定 skill 名：

```text
订单模块改一个字段要动三个服务，是不是该拆？边界画在哪？
Spring 的 Service 里直接 new 了 MyBatis 的 Mapper，业务逻辑怎么不依赖框架？
这个类 20 个方法、两个团队总改同一个文件，按什么拆？
要不要拆微服务？这个服务边界有架构意义吗？
包结构按 layer 还是按 feature？怎么让违规编译不过？
```

---

## 能力地图

| # | 能力 | 什么时候用 | 可独立成 skill |
|---|---|---|---|
| 1 | **画边界与边界经济性** `boundary-decision` | 要不要拆模块/拆服务；边界画在哪、画多重；现在画会不会太早；评审架构图是否过度设计 | ✅ |
| 2 | **依赖规则与同心圆分层** `dependency-rule` | 依赖箭头指向；Clean Architecture 怎么落地；业务逻辑依赖框架怎么办；到底分几层 | ✅ |
| 3 | **业务规则三层与跨界数据** `business-rule-layering` | 业务逻辑放哪；domain model 和 service 怎么分；怎么让业务规则不依赖 DB/UI | — |
| 4 | **SRP 的 actor 分析与拆分** `srp-actor-split` | 类是不是职责太多；God Class 怎么拆；为什么两个团队总改同一个文件 | ✅ |
| 5 | **契约设计：LSP / ISP** `contract-design` | `instanceof`/类型分支是不是坏味道；接口是不是太宽；替换性是否被破坏 | — |
| 6 | **组件内聚：REP / CCP / CRP** `component-cohesion` | 哪些类放一个组件；组件怎么划分；三条原则冲突时怎么权衡 | — |
| 7 | **组件耦合体检：ADP / SDP / SAP 与 I / A / D** `component-coupling-metrics` | 组件依赖是否健康；依赖环怎么破；主序列/距离公式怎么算 | — |
| 8 | **Humble Object / Presenter** `humble-object-presenter` | UI 逻辑怎么测；Presenter/View 怎么分；难测边界两侧怎么切 | — |
| 9 | **细节隔离：数据库、Web、框架** `detail-isolation` | 业务逻辑怎么不依赖 Spring/MyBatis；换 DB/框架影响面多大；框架耦合怎么解 | ✅ |
| 10 | **包结构与编译器约束** `package-structure` | 包结构怎么分；by layer 还是 by feature；怎么用 ArchUnit/package-private 强制架构规则 | ✅ |
| 11 | **测试边界** `test-boundary` | 测试太脆怎么办；testing API 怎么设计；测试结构与生产结构耦合 | — |
| 12 | **服务边界评估** `service-decoupling-fallacy` | 要不要拆微服务；这个服务边界合理吗；分布式单体怎么识别 | ✅ |
| 13 | **嵌入式边界：HAL 与 App-titude Test** `embedded-hal` | 嵌入式代码怎么测；HAL 怎么设计；硬件没到软件先做什么 | — |

> ✅ = 通过晋级门，可随时重编为独立 skill；其余 7 个作为入口内的能力卡，同样会被路由到。

---

## 它怎么工作

```text
用户问题
   ↓
SKILL.md：7 条核心原则 + 意图路由表
   ↓ 按意图加载 1 张能力卡（明确跨域时最多 2 张）
R 原文依据 → I 方法论骨架 → A1 原书案例 → A2 迁移练习 → E 可执行步骤 → B 边界与反例
   ↓
结构化输出：输入契约 + 输出契约 + 判停条件
```

每张能力卡都固定包含六段：

| 段 | 作用 |
|---|---|
| **R** Reading | 原文引用 + 章节定位，确保不是编的 |
| **I** Interpretation | 把原文压缩成可复用的方法论骨架 |
| **A1** 原书案例 | 作者怎么用这套方法 |
| **A2** 迁移练习 | 换到你的技术栈/业务里怎么套 |
| **E** Execution | 输入契约、步骤、输出契约、判停条件 |
| **B** Boundary | 什么时候不要用、作者盲点、相邻方法的区别 |

### 输出示例

问："订单模块改一个字段要动三个服务，是不是该拆？边界画在哪？"

`boundary-decision` 不会直接回答"拆"或"不拆"，而是先输出一张边界决策记录：

| 边界位置 | 两侧职责 | 变化独立性判定 | 形态 | 升级触发条件 | 推迟的决策 |
|---|---|---|---|---|---|
| 订单域 ↔ 履约域 | 订单状态/金额 vs 履约任务/物流单 | 变化原因与速率不同，但暂无独立部署诉求 | 部分边界（接口+数据结构就位，编译部署合一） | 两域发布节奏冲突 ≥2 次/季度，或履约需独立扩容 | 履约是否独立成服务 |
| 订单域内部：计价 ↔ 持久化 | 计价规则 vs 订单存储 | 价格策略与存储技术变化原因不同 | 完整边界（Repository 接口） | 换库/分库分表需求落地 | 数据库选型 |

结论可能是：**问题不在"服务拆得不够"，而在"边界切在了技术层而不是业务策略上"**。这正是本书最容易被误读的地方——它给的是判据，不是模板。

---

## 目录结构

```text
.
├── SKILL.md                      # 入口：核心原则 + 意图路由 + 加载规则
├── references/
│   ├── capabilities/             # 13 张能力卡（R/I/A1/A2/E/B 六段）
│   │   ├── boundary-decision.md
│   │   ├── dependency-rule.md
│   │   ├── business-rule-layering.md
│   │   ├── srp-actor-split.md
│   │   ├── contract-design.md
│   │   ├── component-cohesion.md
│   │   ├── component-coupling-metrics.md
│   │   ├── humble-object-presenter.md
│   │   ├── detail-isolation.md
│   │   ├── package-structure.md
│   │   ├── test-boundary.md
│   │   ├── service-decoupling-fallacy.md
│   │   └── embedded-hal.md
│   ├── capability-index.md       # 完整意图 / 关键词索引
│   ├── cheatsheet.md             # 13 条一句话决策规则
│   ├── glossary.md               # 21 条术语（作者用法）
│   └── overview.md               # 整书骨架、核心原则、作者局限
└── BUILD_MANIFEST.json           # 构建元数据与文件哈希
```

---

## 为什么是 1 个入口，而不是 13 个 skill

13 个能力共享同一套术语、同一张路由表，且大量问题天然跨能力（"要不要拆服务"同时涉及边界、依赖、组件内聚）。拆成 13 个独立入口会带来：

- **入口竞争**：同一问题被多个 skill 同时命中，触发不稳定。
- **上下文重复**：每张卡都要重复核心原则和术语。
- **维护漂移**：13 份入口描述容易各自演化，慢慢互相矛盾。

所以采用 **single 模式**：1 个发现入口 + 13 张内部能力卡。bundle 里保留了 `promotion` 元数据，其中 6 个能力已通过晋级门，随时可以用 `--output pack` 重编成 6 个独立 skill + 1 个路由入口。

---

## 质量与验证

| 项目 | 结果 |
|---|---|
| 结构校验（`validate_skill_pack.py`） | **0 errors / 0 warnings** |
| 触发精度 | **9/9**（正例 4/4、诱饵 0 误触发、边界场景 2/2） |
| 实际执行 | **4/4** 代表任务，输出契约字段齐全 |
| 原书关键任务覆盖 | **24/24** 有去向，未解释遗漏 0 |
| 术语 | 21 条 |

名称统一为 `clean-architecture` 后已复跑结构校验：dist 与安装目录均为 **0 errors / 0 warnings**。

验证过程与逐条结果记录在构建工作区：`test-results.md`、`coverage-audit.md`、`needs-review.md`。

### 已知缺口（不当作已通过）

- 阶段 4 压力测试是**主流程自测**，不是独立 sub-agent 盲测；可信度低于盲测。
- 未做 `old_skill` / `without_skill` 三变体对照，未统计耗时与 Token。
- 原书两个结论（I/A/D 度量的预测效力、TDD 快 10%）证据不足，已放进 `needs-review`，**没有**进入 active 能力池。

---

## 适用边界

**适用**：软件架构设计、评审、重构；边界划分、依赖方向、分层、业务规则隔离、微服务拆分、包结构、测试边界、嵌入式 HAL。

**不适用**：

- 具体框架/库的 API 用法与版本迁移步骤（问 Spring/MyBatis 文档，不要套本书）。
- 算法、数据结构、性能调优的具体实现。
- 组织设计、团队管理、绩效流程。
- 非软件系统（建筑、硬件电路）的架构。
- 需要成本/合规/团队能力输入的技术选型采购决策。

---

## 来源与版权

- 原书：Robert C. Martin, *Clean Architecture: A Craftsman's Guide to Software Structure and Design*, Pearson, 2017. ISBN 978-0-13-449416-6.
- 本仓库是对原书的蒸馏与结构化，引用原文仅用于说明与定位；**原书版权归原作者及出版社所有**。
- 生成流水线：[cangjie-skill](https://github.com/kangarooking/cangjie-skill) v2.5.0（RIA-TV++），single 模式，构建 run `20261129-113003-f691e0`。
- 本仓库内容仅供学习与研究，不替代原书。

---

## 维护与重编

需要原书构建工作区（含抽取文本与 `.cangjie` 状态）：

```bash
~/.venvs/agent-skills/bin/python ~/.agents/skills/cangjie-skill/scripts/cangjie.py compile \
  --bundle <workspace>/.cangjie/capabilities \
  --out <workspace>/dist/clean-architecture \
  --output single --yes
```

`BUILD_MANIFEST.json` 记录了 `published_hashes`；重编译前先比对，检测到本地手改不要静默覆盖。重编译会重写 `SKILL.md` / `references/` / `BUILD_MANIFEST.json`，`README.md` 不在构建产物里，需要单独保留。
