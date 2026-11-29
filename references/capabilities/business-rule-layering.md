<!-- capability_id: cap.clean-architecture.business-rule-layering | revision: 1 | status: active -->

# 业务规则三层与跨界数据

## R — 原文 (Reading)

> "The business rules should remain pristine, unsullied by baser concerns such as the user interface or database used."
>
> "The use case class accepts simple request data structures for its input, and returns simple response data structures as its output. These data structures are not dependent on anything."
>
> 中文（自译）：业务规则应当保持纯净，不被用户界面或所用数据库这类低层关切玷污。用例类接受简单请求结构作为输入、返回简单响应结构作为输出，这些结构不依赖任何东西。
>
> — 第 20 章 Business Rules（`source.txt:4879`）；第 22 章 The Clean Architecture（`source.txt:4855` 起）

## I — 方法论骨架 (Interpretation)

"业务逻辑"不是一个东西，而是**三层变化原因不同的东西**：

1. **Entities（实体）——企业级业务规则**。可以跨应用复用，最稳定、最少受外部变化影响。例："订单金额超过 X 时打折"这条规则，不管你做 Web 还是移动端都成立。
2. **Use Cases（用例/Interactor）——应用级业务规则**。编排实体、实现一个用例的全部流程。例："提交订单"这个用例要校验库存、计算折扣、生成订单号。它比实体易变，因为应用流程会变。
3. **Request/Response 模型——边界上的数据**。不是业务对象，只是输入输出的载体。**不能引用 Entity**，因为两者变化原因不同；绑在一起会产生大量 tramp data 和条件分支。
4. **跨层数据格式以"内层最方便"为准**，不是外层。用例不应该知道 HTML、SQL、HTTP 请求对象。
5. **判断归属的试金石**：如果一段规则换一个 UI/数据库/传输方式就要重写，它放错层了。

## A1 — 书中的应用

### 案例 1：视频销售系统的 actor + 用例驱动（作者亲历，firsthand_case）
- **问题**：一个卖教学视频的网站，需要确定初始架构。
- **方法怎么用**：先识别 actor（个人购买者 / 企业购买者 / 作者 / 管理员）和用例（浏览目录、购买、流媒体播放、批量授权、结算）；再按 actor 切分 views / presenters / interactors / controllers 组件；把"查看目录"用例做成抽象组件，让具体交付渠道插在外面。
- **结论**：业务规则（购买、授权、结算）在中心，UI 与交付渠道在外圈。
- **结果**：原书说明这些 .jar/.dll 粒度可按需合并；案例展示的是**从用例反推组件边界**的完整推导，未给出上线后的运营数据。

### 案例 2：Request/Response 引用 Entity 的诱惑（书中警告，worked_example）
- **问题**：请求模型和 Entity 共享很多字段，直接让 `OrderRequest` 持有 `Order` 实体看起来很自然。
- **方法怎么用**：作者明确 "Avoid this temptation!"——两者目的不同、变化原因不同，绑在一起违反 CCP 与 SRP。
- **结论**：请求模型应是扁平的简单结构，只携带用例需要的数据。
- **结果**：原书指出后果是"lots of tramp data, and lots of conditionals in your code"。

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个能力

1. 不知道一段业务逻辑该写在 service、controller 还是 domain model 里
2. 想让核心规则可以被多个渠道（Web / App / 开放 API）复用
3. 发现"改个接口字段，业务逻辑要跟着改"
4. 想给业务规则写不依赖数据库和 UI 的单元测试
5. 在做 DDD / 六边形 / Clean Architecture 落地，需要划分 Entity 与 Application Service

### 语言信号

- "业务逻辑放哪 / 这段逻辑写到哪一层"
- "domain model 和 service 怎么分"
- "用例 / interactor / application service"
- "怎么让业务规则不依赖数据库 / UI"
- "business rule / use case / entity 区别"

### 与相邻能力的区分

- 与 `dependency-rule` 的区别：本能力只管**业务规则内部分三层**；后者管**这三层与外圈机制之间的依赖方向**。
- 与 `srp-actor-split` 的区别：后者判断**一个模块是否对多个 actor 负责**；本能力判断**规则属于哪一层**。
- 与 `detail-isolation` 的区别：后者处理**框架/DB/Web 怎么隔离**；本能力处理**隔离之后业务侧怎么组织**。

## E — 可执行步骤 (Execution)

**输入契约**：待整理的业务逻辑代码/规则清单、每条规则的来源（谁规定的）、已知的复用渠道。缺"规则来源"时先问业务方，不要按代码位置猜层级。

1. **抽规则**
   - 完成标准：把代码里的判断、计算、校验逐条列成"规则句子"（主语 + 条件 + 结果），去掉实现细节。
2. **分三层**
   - 完成标准：每条规则标注 `Entity` / `UseCase` / `Boundary Data`。判据：换 UI/DB/渠道后是否仍成立？成立 → Entity；描述一个完整流程 → UseCase；只是数据载体 → Boundary Data。
3. **切断跨界引用**
   - 完成标准：Request/Response 模型不 import Entity；用例不 import 框架请求对象、SQL、HTML 工具。
4. **定义用例边界**
   - 完成标准：每个用例有明确的输入结构、输出结构、前置条件、失败分支；输入输出用扁平字段/值对象。
5. **验证可测性**
   - 完成标准：任选一条核心规则，能在不启动数据库、不启动 Web 服务器的情况下跑通一个测试。

**输出契约**：`规则清单（规则 | 层级 | 依据 | 当前代码位置 | 目标位置）` + 用例边界表（输入/输出/前置/失败分支）+ 依赖检查结果。

**判停条件**：
- 若规则来自外部系统且无法确认其稳定性 → 标为"待确认"，先不强行下沉到 Entity。
- 若项目是简单 CRUD、没有可识别的业务规则 → 输出"无需分层"并说明理由，停止。

## B — 边界 (Boundary) ★

### 不要在以下情况使用

- 纯 CRUD 后台、报表系统：没有可识别的业务规则，分层只会增加文件数。
- 规则频繁变化、且变化原因就是"渠道"（例如每个渠道一套完全不同流程）：此时把规则下沉到 Entity 反而会造成条件分支集中。
- 团队没有能力维护领域模型（缺少领域专家）时，先用简单的 application service，不要硬上实体层。

### 作者在书中警告的失败模式

- **Request/Response 引用 Entity**：短期省事，长期产生 tramp data 与条件分支。
- **用例知道 HTML/SQL**：用例被传输层绑架，换渠道即重写。
- **把业务规则写进 Controller/Presenter**：逻辑只能在 UI 环境里测。
- **所有东西都叫 Entity**：把边界数据、DTO 也当实体，导致实体层膨胀且不稳定。

### 作者盲点（来自阶段 0 批判）

- 作者假设业务规则天然可分离；现实中规则常与事务边界、权限、数据模型纠缠，分离成本可能高于收益。
- 作者偏 OO，偏好"实体 + 用例"的组织方式；函数式/数据导向项目可用"纯函数 + 数据"表达同样的分层，不必强行建实体类。
- 作者没有讨论 CQRS/事件溯源等把读写模型分开的现代模式。

### 容易混淆的相邻方法

- **DDD 的战术模式**：Entity / Value Object / Aggregate / Repository 是更细的工具集；本能力的三层是架构层，不是战术层。
- **CQRS**：把读模型和写模型分开，属于"边界数据"的一种演化，不改变三层划分。
- **Transaction Script vs Domain Model**（Fowler）：前者对应"全写在 UseCase"，后者对应"规则下沉 Entity"。
