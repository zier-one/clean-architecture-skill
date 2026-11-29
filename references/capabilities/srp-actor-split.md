<!-- capability_id: cap.clean-architecture.srp-actor-split | revision: 1 | status: active -->

# SRP 的 actor 分析与拆分

## R — 原文 (Reading)

> "A module should be responsible to one, and only one, actor."
>
> "The calculatePay() method is specified by the accounting department, which reports to the CFO. The reportHours() method is specified and used by the human resources department, which reports to the COO. The save() method is specified by the database administrators (DBAs), who report to the CTO."
>
> 中文（自译）：一个模块应当只对一个、且仅一个 actor 负责。calculatePay() 由会计部门规定，向 CFO 汇报；reportHours() 由人力资源部门规定并使用，向 COO 汇报；save() 由数据库管理员规定，向 CTO 汇报。
>
> — 第 7 章 SRP: The Single Responsibility Principle（`source.txt:1981` 起）

## I — 方法论骨架 (Interpretation)

SRP 被广泛误读为"一个模块只做一件事"。作者的版本更精确：**一个模块只对一个 actor 负责**。

1. **actor = 一组因同一理由要求系统变更的人**，不是 UI 里的"用户角色"。CFO、COO、CTO 是三个 actor，即使他们都是"员工"。
2. **模块 = 内聚的函数与数据结构集合**（最常见就是一个源文件/一个类）。内聚的定义就是"绑定为同一个 actor 服务的代码"。
3. **违反 SRP 的两个症状**：
   - **意外重复**：两个方法共享一个"顺手"的私有函数，一方改了，另一方悄悄坏掉。
   - **合并冲突**：多个团队改同一个文件/类，源码冲突频繁。
4. **拆分动作**：列出模块的每个方法 → 找出它的"变更发起人" → 不同 actor 的方法移到不同模块 → 共享算法要么复制、要么抽成一个独立的、被双方依赖的模块（不要让一方"顺便"依赖另一方）。
5. **判断试金石**：如果两个方法不会因为同一个人的同一个请求而同时改，它们就不该在同一个模块里。

## A1 — 书中的应用

### 案例 1：Employee 类的三个 actor（书中例题，worked_example）
- **问题**：`Employee` 类含 `calculatePay()`、`reportHours()`、`save()` 三个方法。
- **方法怎么用**：三个方法分别对应 CFO（会计）、COO（HR）、CTO（DBA）三个 actor；开发者把计算非加班工时的算法抽成 `regularHours()`，被 `calculatePay()` 和 `reportHours()` 共用。
- **结论**：CFO 团队要求调整非加班工时算法，开发者改了 `regularHours()`，只测了 `calculatePay()`，上线后 COO 团队的报表悄悄错了。
- **结果**：作者用此例说明"耦合了本不该耦合的 actor"。原书未说明该公司后续修复成本。

### 案例 2：拆分后的结构（书中方案，worked_example）
- **问题**：怎么拆才不产生新的耦合？
- **方法怎么用**：把三个方法拆成三个类（`PayCalculator` / `HourReporter` / `EmployeeRepository`），各自只对一个 actor 负责；共享算法抽成独立模块 `RegularHours`，由两个类共同依赖。
- **结论**：复制代码在这里**优于**错误耦合——作者明确说 "duplicated code is better than coupled code" 这类取舍。
- **结果**：原书给出的是结构方案，未附代码。

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个能力

1. 一个类/文件越来越大，改一处要跑全量测试
2. 两个团队频繁在同一个类上产生合并冲突
3. 怀疑"这个类是不是违反 SRP 了"，但说不清哪里违反
4. 准备拆一个 God Class，不知道按什么维度拆
5. 评审时需要判断"这个函数该不该放这个类里"

### 语言信号

- "这个类是不是职责太多 / 是不是违反 SRP"
- "God Class 怎么拆 / 这个类该不该拆"
- "为什么两个团队总改同一个文件"
- "single responsibility / 单一职责 / actor"
- "怎么判断该不该拆成一个类"

### 与相邻能力的区分

- 与 `component-cohesion` 的区别：后者决定**哪些类放进同一个组件**；本能力决定**一个类内部的方法归属**。
- 与 `business-rule-layering` 的区别：后者按**规则的稳定性**分层；本能力按**变更发起人**分组。
- 与 `contract-design` 的区别：后者管接口宽度与替换性；本能力管职责归属。

## E — 可执行步骤 (Execution)

**输入契约**：目标模块的方法清单（含每个方法的调用方）、组织结构（谁提出需求）、最近的合并冲突记录。缺"谁提需求"时先问产品/业务方，不要按方法名猜 actor。

1. **列方法与调用方**
   - 完成标准：表格 `方法 | 调用方 | 谁要求它存在 | 最近谁改过它`。
2. **识别 actor**
   - 完成标准：每个方法映射到一个 actor（角色/团队），同一 actor 的方法打同一标签。无法映射的单列"待确认"。
3. **标记冲突点**
   - 完成标准：找出被多个 actor 的方法共享的私有函数/字段，标为"耦合点"。
4. **拆分**
   - 完成标准：不同 actor 的方法移到不同模块；共享逻辑抽成独立模块或复制，**不允许一方依赖另一方的实现细节**。
5. **验证**
   - 完成标准：改一个 actor 的逻辑不会导致另一个 actor 的测试变红；两个团队不再改同一个文件。

**输出契约**：`actor 映射表（方法 | actor | 变更发起人）` + 拆分方案（原模块 → 新模块，共享逻辑去向）+ 风险说明（复制 vs 抽象的取舍）。

**判停条件**：
- 若模块只有 1–2 个方法且只服务一个 actor → 输出"无需拆分"，停止。
- 若无法确定 actor（例如内部工具、无明确需求方）→ 输出"按变化原因分组"的临时方案，并标注待确认。

## B — 边界 (Boundary) ★

### 不要在以下情况使用

- 方法只有一个调用方、且变化原因单一：不要为了"看起来符合 SRP"拆成一堆只有一个方法的类。
- 项目处于探索期，需求方本身还在变：此时过早按 actor 拆分会产生大量 churn。
- 性能敏感的热路径：拆分引入的间接调用可能影响性能，需测量后再决定。

### 作者在书中警告的失败模式

- **意外重复**：共享私有函数被一方修改，另一方悄悄坏掉（Employee 案例）。
- **合并冲突**：多人/多团队改同一个类。
- **"顺手"抽共享函数**：开发者出于"不重复代码"的善意，制造了 actor 之间的耦合。
- **把 SRP 理解成"一个函数只做一件事"**：这是更细粒度的建议，不是 SRP 的定义。

### 作者盲点（来自阶段 0 批判）

- 作者假设 actor 可识别；现实中很多内部系统没有明确的"需求方"，actor 只能靠推测。
- 作者偏好"拆类"，但现代语言/框架（函数式、模块系统）有更轻的拆分手段。
- 作者低估了"拆得过细"的成本：大量小类增加导航与理解成本。

### 容易混淆的相邻方法

- **高内聚低耦合**：更笼统的口号，本能力给出可操作的判据（actor）。
- **按技术分层拆分**：`controller/service/dao` 是按技术职责拆，不是按 actor 拆；两者可以叠加。
- **微服务按业务能力拆分**：是更大尺度的 actor 划分，可参考但粒度不同。
