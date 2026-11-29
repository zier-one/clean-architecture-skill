<!-- capability_id: cap.clean-architecture.humble-object-presenter | revision: 1 | status: active -->

# Humble Object / Presenter：把难测的边界变薄

## R — 原文 (Reading)

> "Split the behaviors into two modules or classes. One of those modules is humble; it contains all the hard-to-test behaviors stripped down to their barest essence. The other module contains all the testable behaviors that were stripped out of the humble object."
>
> — Robert C. Martin, 《Clean Architecture》第 23 章

## I — 方法论骨架 (Interpretation)

在难以测试的边界（GUI、数据库、硬件、外部服务）两侧切分：
- **Humble Object（谦卑对象）**：只做最笨的搬运，不含逻辑，难测但几乎不需要测。
- **Presenter/Gateway（可测对象）**：接收应用数据，格式化、校验、决策，产出 ViewModel/DTO。

边界上通常传**简单数据结构**（ViewModel）。这个模式让架构边界与测试边界重合：可测逻辑留在内层，难测的 I/O 推到最外层。

## A1 — 书中的应用 (Past Application)

- **问题**：GUI 难以单元测试，因为测试很难"看见"屏幕并断言元素。
- **方法论的使用**：View 作为 Humble Object，只把 ViewModel 搬到屏幕；Presenter 负责把 Date/Currency 格式化成字符串。
- **结论**：大部分行为其实是可测的，只有渲染本身难测。
- **结果**：Presenter 可在无 GUI 环境下 100% 测试；View 退化到几乎不需要测试。

## A2 — 触发场景 (Future Trigger)

### 用户会在什么情境下需要这个 skill?

1. UI/数据库/硬件相关代码难以单测。
2. 测试必须启动完整系统/浏览器/目标板。
3. 想让业务逻辑与展示逻辑分离。
4. 设计 Presenter/ViewModel/Gateway 的职责。

### 语言信号

- "UI 逻辑怎么测？"
- "Presenter 和 View 怎么分？"
- "humble object / view model / testable presenter"

### 与相邻 skill 的区分

- 与 `test-boundary` 的区别：后者设计"测试 API"以解耦测试结构与生产结构；本卡设计"边界两侧的职责切分"。
- 与 `business-rule-layering` 的区别：后者分业务规则内部三层；本卡分"可测逻辑 vs 难测 I/O"。

## E — 可执行步骤 (Execution)

1. **标出难测行为**：GUI 渲染、DB 连接、硬件读写、外部 HTTP。
2. **把难测行为削到最薄**：Humble Object 只做搬运，不分支、不计算。
3. **把可测逻辑抽到 Presenter/Gateway**：格式化、校验、排序、错误映射。
4. **定义 ViewModel/DTO**：简单数据结构，不含 Entity 或框架对象。
5. **验证**：Presenter 可在无 I/O 环境下跑全部单测；View 只剩赋值/绑定。

### 输出契约

一张切分表：`行为 | 难测/可测 | 归属(Humble/Presenter) | 数据结构`。

## B — 边界 (Boundary)

### 不要使用

- 逻辑本来就在 I/O 层且很简单：不必强行引入 Presenter。
- 服务端无 UI 的纯 API：可用 Gateway/Adapter 表达同样思想，但不必叫 Presenter。

### 作者警告的失败模式

- 把业务规则写进 View/Presenter，逻辑只能在 UI 环境测。
- ViewModel 引用 Entity，导致展示层变化波及领域。
- Humble Object 里仍藏条件分支，难测问题只是转移没有消除。

### 作者盲点

- 现代前端（React/Vue）的组件本身可测，模式需按框架调整（如 hooks + 纯函数 selector）。
- 作者以桌面 GUI 为例，对前端状态管理/服务端渲染覆盖少。
