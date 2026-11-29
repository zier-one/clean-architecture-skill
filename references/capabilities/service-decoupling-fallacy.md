<!-- capability_id: cap.clean-architecture.service-decoupling-fallacy | revision: 1 | status: active -->

# 服务边界评估：拆服务不等于解耦

## R — 原文 (Reading)

> "The architecture of a system is defined by boundaries that separate high-level policy from low-level detail and follow the Dependency Rule. Services that simply separate application behaviors are little more than expensive function calls."
>
> — Robert C. Martin, 《Clean Architecture》第 27 章

## I — 方法论骨架 (Interpretation)

服务只是跨进程/平台的函数调用。**服务本身不定义架构**。一条服务边界有架构意义，当且仅当：
1. 它分隔了不同层级的策略（高层业务 vs 低层细节）。
2. 两侧遵守依赖规则（调用方不依赖实现细节）。
3. 数据跨边界时以简单结构传递，不共享内部模型。

反例：按技术功能切成一堆服务，共享数据库/模型/契约，得到"分布式单体"——部署独立但业务耦合依旧。

## A1 — 书中的应用 (Past Application)

- **问题**：团队把"用户/订单/库存"拆成三个微服务，共享一个数据库。
- **方法论的使用**：检查每个服务边界是否分隔不同层级策略；检查是否共享表/模型。
- **结论**：只是把函数调用变贵，没有架构收益。
- **结果**：应保留单体 + 清晰组件边界，或重新按业务能力切分并独立数据。

## A2 — 触发场景 (Future Trigger)

### 用户会在什么情境下需要这个 skill?

1. 团队计划拆微服务，想知道是否值得。
2. 已经拆了服务，但发布仍需多服务同步。
3. 想判断一个服务边界是否"有架构意义"。
4. 需要向业务方解释"微服务不是架构"。

### 语言信号

- "要不要拆微服务？"
- "这个服务边界合理吗？"
- "distributed monolith / 服务解耦 / microservices"

### 与相邻 skill 的区分

- 与 `boundary-decision` 的区别：后者选形态（服务只是其中一种）；本卡判断"这条服务边界有没有架构意义"。
- 与 `boundary-decision` 的区别：后者判断"值不值得画"；本卡专门针对服务边界的常见谬误。

## E — 可执行步骤 (Execution)

1. **列出服务及其调用关系**。
2. **检查策略层级**：每个服务边界分隔的是"业务策略"还是只是"技术功能"？
3. **检查数据耦合**：是否共享数据库/表/领域模型？跨服务调用是否暴露内部结构？
4. **检查依赖规则**：调用方是否依赖被调用方的实现细节（DTO 字段、错误码、序列化格式）？
5. **判定**：三条都通过 → 有架构意义；否则记为"昂贵函数调用"，考虑合并或重新切分。

### 输出契约

一张评估表：`服务边界 | 分隔的策略 | 数据耦合 | 依赖方向 | 判定 | 建议`。

## B — 边界 (Boundary)

### 不要使用

- 组织因合规/团队自治必须拆服务：本卡可记录"这不是架构解耦"，但不应阻止组织决策。
- 单体项目尚未画组件边界：先做 `boundary-decision`，不要直接谈服务。

### 作者警告的失败模式

- 把"独立部署"当成"解耦"。
- 服务间共享数据库，改表要跨服务协调。
- 跨服务传递领域对象，导致一侧变化波及另一侧。

### 作者盲点

- 2017 年对云原生/事件驱动/服务网格覆盖薄；现代服务边界的"数据自治"要求比书中更强。
- 作者对微服务的批评有时把最坏用法当典型，忽略了成熟实践。
