# Clean Architecture — 关键术语词典

> 作者本人的用法；与常识用法的差异见每条 definition。

- id: g01
  term: Architecture（架构）
  type: term
  source_chapter: 第 1 章
  source_quote: |
    "The goal of software architecture is to minimize the human resources required to build and maintain
    the required system."
  definition: |
    作者把 architecture 与 design 视为同一件事：从最高层到最低层的连续决策整体，"the shape of the system"。
    不是高层架构 vs 低层设计的二分。
  tags: [term, architecture]

- id: g02
  term: Policy（策略）
  type: term
  source_chapter: 第 19 章 Policy and Level
  source_quote: |
    "Software systems are statements of policy. ... A computer program is a detailed description of the
    policy by which inputs are transformed into outputs."
  definition: |
    系统中"输入如何变成输出"的规则描述，可分解为业务规则、报表格式、校验规则等。
    架构的动作是按变化原因把策略分组。
  tags: [term, policy]

- id: g03
  term: Detail（细节）
  type: term
  source_chapter: 第 22、30–32 章
  source_quote: |
    "The frameworks and drivers layer is where all the details go. The web is a detail. The database is a detail."
  definition: |
    低层机制：框架、数据库、Web、传输、硬件。细节应依赖策略，且不得污染内层。
  tags: [term, detail]

- id: g04
  term: Boundary（边界）
  type: term
  source_chapter: 第 17 章
  source_quote: |
    "Software architecture is the art of drawing lines that I call boundaries."
  definition: |
    一条架构边界：线一侧的软件元素不知道、也不依赖另一侧。
    边界由依赖方向定义，不由调用方向或物理部署定义。
  tags: [term, boundary]

- id: g05
  term: Component（组件）
  type: term
  source_chapter: 第 12、34 章
  source_quote: |
    "Components are the units of deployment. They are the smallest entities that can be deployed as part
    of a system. In Java, they are jar files."
  definition: |
    可独立开发、部署的最小单元（jar/dll/共享库）。第 34 章的 Simon Brown 给出更宽的定义：
    "一组相关功能，藏在一个干净接口后面，位于某个执行环境内"。
  tags: [term, component]

- id: g06
  term: Actor（角色/变更发起者）
  type: term
  source_chapter: 第 7 章 SRP
  source_quote: |
    "A module should be responsible to one, and only one, actor."
  definition: |
    一组会因同一理由要求系统变更的人（如 CFO/COO/CTO），不是 UI 里的"user role"。
    是 SRP 的责任主体，也是组件划分的变化源。
  tags: [term, actor, srp]

- id: g07
  term: Level（层级）
  type: term
  source_chapter: 第 19 章 Policy and Level
  source_quote: |
    "A strict definition of 'level' is 'the distance from the inputs and outputs.'"
  definition: |
    策略离系统输入输出的距离；越远层级越高。低层依赖高层。
  tags: [term, level, policy]

- id: g08
  term: Dependency Rule（依赖规则）
  type: term
  source_chapter: 第 22 章 The Clean Architecture
  source_quote: |
    "Source code dependencies must point only inward, toward higher-level policies."
  definition: |
    Clean Architecture 的唯一硬规则：源码依赖只能向内（更高层策略）；内层不得知道外层任何名字/数据格式。
  tags: [term, dependency-rule]

- id: g09
  term: Clean Architecture（整洁架构）
  type: term
  source_chapter: 第 22 章
  source_quote: |
    "The concentric circles in Figure 22.1 represent different areas of software. In general, the further
    in you go, the higher level the software becomes."
  definition: |
    以依赖规则为核心的同心圆模型：Frameworks & Drivers → Interface Adapters → Use Cases → Entities。
    是多种架构（Hexagonal、Onion、Screaming）的集大成示意，不是唯一正确分层。
  tags: [term, clean-architecture]

- id: g10
  term: Entity（实体）
  type: term
  source_chapter: 第 20 章 Business Rules
  source_quote: |
    "Entities encapsulate enterprise-wide Critical Business Rules. ... They encapsulate the most general and
    high-level rules."
  definition: |
    企业级关键业务规则的载体；最稳定、最可复用、最少受外部变化影响。
  tags: [term, entity, domain]

- id: g11
  term: Use Case / Interactor（用例/交互器）
  type: term
  source_chapter: 第 20、22 章
  source_quote: |
    "The software in this layer contains application specific business rules. ... This layer is where the
    use cases live."
  definition: |
    应用级业务规则：编排实体、实现一个用例的全部流程；Interactor 是用例的实现类。
  tags: [term, use-case, interactor]

- id: g12
  term: Presenter / View（展示器/视图）
  type: term
  source_chapter: 第 23 章
  source_quote: |
    "The View is the humble object that is hard to test. ... The Presenter is the testable object."
  definition: |
    View 是难测的 Humble Object，只把 ViewModel 搬到屏幕；Presenter 是可测的格式化/展示逻辑。
  tags: [term, presenter, view]

- id: g13
  term: Humble Object（谦卑对象）
  type: term
  source_chapter: 第 23 章
  source_quote: |
    "Split the behaviors into two modules or classes. One of those modules is humble; it contains all the
    hard-to-test behaviors stripped down to their barest essence."
  definition: |
    把难测行为剥离到极简对象、把可测逻辑留在另一侧的模式；在架构边界上广泛使用。
  tags: [term, humble-object, testing]

- id: g14
  term: Screaming Architecture（会喊的架构）
  type: term
  source_chapter: 第 21 章
  source_quote: |
    "When you look at the top-level directory structure ... do they scream 'Health Care System' ...
    Or do they scream 'Rails'?"
  definition: |
    好架构的顶层结构应喊出系统用例/业务意图，而不是所用框架。
  tags: [term, screaming-architecture]

- id: g15
  term: Main（主组件）
  type: term
  source_chapter: 第 26 章
  source_quote: |
    "The Main component is the ultimate detail—the lowest-level policy. It is the initial entry point of the system."
  definition: |
    系统入口、装配根；创建工厂/策略/全局设施、注入依赖、把控制权交给高层策略；是最脏的细节，可多个并存。
  tags: [term, main]

- id: g16
  term: Partial Boundary（部分边界）
  type: term
  source_chapter: 第 24 章
  source_quote: |
    "One way to construct a partial boundary is to do all the work necessary to create independently
    compilable and deployable components, and then simply keep them together in the same component."
  definition: |
    保留边界接口/数据结构但暂不独立编译部署的折中形态；成本低于完整边界，但会随时间腐化。
  tags: [term, boundary]

- id: g17
  term: Port / Adapter（端口/适配器）
  type: term
  source_chapter: 第 22、34 章
  source_quote: |
    "Approaches such as 'ports and adapters,' the 'hexagonal architecture,' ... aim to create architectures
    where business/domain-focused code is independent and separate from the technical implementation details."
  definition: |
    内层拥有的接口（port）由外层实现（adapter）；"outside depends on inside, never the other way around"。
  tags: [term, ports-adapters]

- id: g18
  term: Stable Dependency / Stable Abstractions（稳定依赖/稳定抽象）
  type: term
  source_chapter: 第 14 章
  source_quote: |
    "Depend in the direction of stability." "A component should be as abstract as it is stable."
  definition: |
    组件耦合两原则：依赖指向更稳定组件；稳定组件必须足够抽象，才不会因稳定而僵死。
  tags: [term, component, stability]

- id: g19
  term: Main Sequence / Zone of Pain / Zone of Uselessness
  type: term
  source_chapter: 第 14 章
  source_quote: |
    "The locus of points that are maximally distant from each zone is the line that connects (1, 0) and
    (0, 1). I call this line the Main Sequence."
  definition: |
    组件在 A/I 平面上的健康带；痛区=稳定且具体（难改），无用区=抽象但无依赖（没人用）。
    D = |A+I−1| 度量离主序列的距离。
  tags: [term, metrics, component]

- id: g20
  term: App-titude Test（能跑测试）
  type: term
  source_chapter: 第 29 章
  source_quote: |
    "Getting an app to work is what I call the App-titude test for a programmer."
  definition: |
    作者对"只关心让程序跑起来"的讽刺性说法；通过它只说明能用，不说明架构干净。
  tags: [term, embedded, quality]

- id: g21
  term: HAL（Hardware Abstraction Layer，硬件抽象层）
  type: term
  source_chapter: 第 29 章
  source_quote: |
    "The target-hardware bottleneck ... when embedded code is structured without applying clean architecture
    principles and practices, you will often face the scenario in which you can test your code only on the target."
  definition: |
    把硬件访问收进接口的层；让领域/用例可在 PC 上用假实现测试，消除目标硬件瓶颈。
  tags: [term, embedded, hal]
