<!-- capability_id: cap.clean-architecture.package-structure | revision: 1 | status: active -->

# 包结构与编译器约束：让架构在代码里成立

## R — 原文 (Reading)

> "If you make all types in your Java application public, the packages are simply an organization mechanism ... rather than being used for encapsulation."
>
> — Robert C. Martin, 《Clean Architecture》第 34 章

## I — 方法论骨架 (Interpretation)

同一个"查看订单"用例，可以用四种包结构组织：
1. **Package by layer**：`web` / `service` / `repository`。最快上手，但顶层不喊业务，跨切面容易腐化。
2. **Package by feature**：`orders` 一个包。好找、贴近业务，但跨 feature 的公共逻辑容易乱。
3. **Ports & adapters**：`domain`（inside）/ `infrastructure`（outside），outside 依赖 inside。
4. **Package by component**：一个粗粒度组件一个包，对外只暴露一个接口（如 `OrdersComponent`），内部仍分层。

关键洞察：**如果所有类型都是 public，四种结构在语法上完全等价**，都只是"文件夹分类"。真正决定架构的是**可见性与发布边界**——让编译器执行规则，而不是靠 code review。

## A1 — 书中的应用 (Past Application)

### 案例：在线书店的"查看订单"

- **问题**：同一个用例，用四种方式组织代码。
- **方法论的使用**：作者画出四种 UML，然后把所有类型设为 public，发现四种结构的依赖箭头完全相同。
- **结论**：全 public 时，package by layer / feature / ports & adapters / package by component 退化成同一个东西。
- **结果**：应尽量用 package-private、`internal`、module system 让编译器守边界；团队里"新人直接注入 Repository 跳过 Service"的案例也说明自觉不可靠。

## A2 — 触发场景 (Future Trigger)

### 用户会在什么情境下需要这个 skill?

1. 新项目要决定顶层包/目录结构。
2. 老项目"按层分包"导致改一个用例要跨多个包。
3. 想让架构约束在 CI 里自动检查，而不是靠 review。
4. 团队争论"要不要按 feature 分包"。

### 语言信号

- "包结构怎么分？"
- "by layer / by feature / ports and adapters / package by component"
- "怎么强制架构规则？"
- "ArchUnit / module / package-private"

### 与相邻 skill 的区分

- 与 `dependency-rule` 的区别：后者定义"依赖朝哪边"；本卡定义"代码怎么组织、怎么让违规编译不过"。
- 与 `package-structure` 的区别：后者是体检（顶层喊什么）；本卡是落地（怎么分、怎么守）。
- 与 `detail-isolation` 的区别：后者管"外部技术不进门"；本卡管"门内怎么分房间"。

## E — 可执行步骤 (Execution)

1. **确定顶层组织维度**
   - 完成标准：在 layer / feature / ports&adapters / component 四者中选一个，并写出理由（团队规模、业务复杂度、是否要多交付物）。

2. **画出目标包图**
   - 完成标准：每个包写出职责、对外暴露的类型、允许依赖的包。

3. **收紧可见性**
   - 完成标准：实现类改 package-private/internal；每个包只暴露必要的接口/门面；列出仍需 public 的类型及原因。

4. **加编译期/构建期规则**
   - 完成标准：用 ArchUnit、module-info、internal 关键字或 lint 规则表达"web 不得访问 data"等约束，并在 CI 中执行。

5. **验证**
   - 完成标准：故意写一条违规依赖，CI 必须失败；新人按包名能找到"查看订单"的全部代码。

### 输入契约

必需：团队规模与模块边界；语言/构建工具（决定可用约束手段）；是否需要多交付物。
缺失语言信息时，默认按 Java/C# 的 package/internal 方案，并在输出中标注替代方案。

### 输出契约

一张包结构表：`包 | 职责 | 对外类型 | 允许依赖 | 约束手段`。
完成标准：每个包都有"编译器能拦住违规"的手段。

## B — 边界 (Boundary)

### 不要在以下情况使用

- 微型项目/单人原型：目录按 feature 随意分即可，约束成本高于收益。
- 语言/构建工具不支持模块隔离（如早期 PHP 无 namespace 约束）：退化为 lint + review。
- 团队没有 CI：编译期约束无法自动执行，先补 CI 再谈强制。

### 作者在书中警告的失败模式

- 全 public：包结构名存实亡，任何人可绕过接口直接 new 实现类。
- 放松分层：Controller 直接访问 Repository，授权/校验被绕过，依赖图却仍无环。
- 只靠"自觉 + code review"：预算和截止日期一来，规则第一个被牺牲。

### 作者的盲点（阶段 0 批判）

- 第 34 章由 Simon Brown 撰写，定义的"组件"比 Uncle Bob 更宽（不要求独立 jar），两套定义需在团队内统一。
- 案例以 Java 为主；动态语言（Python/JS）缺少编译期可见性，需要靠 lint/目录约定/依赖图工具补足。
- 过度拆包会增加构建与心智成本；作者更倾向"务实"，但没有给出成本模型。
