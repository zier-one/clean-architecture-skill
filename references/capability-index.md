# 能力索引（完整版）

| capability_id | 标题 | 重要度 | 意图 | 关键词 | 能力卡 |
|---|---|---|---|---|---|
| cap.clean-architecture.boundary-decision | 画边界与边界经济性 | critical | 要不要拆模块/拆服务；边界画在哪/画多重；现在画会不会太早；评审架构图是否过度设计 | 边界、boundary、拆服务、过度设计、premature abstraction、partial boundary、画线 | capabilities/boundary-decision.md |
| cap.clean-architecture.dependency-rule | 依赖规则与同心圆分层 | critical | 依赖方向/箭头指向；Clean Architecture 怎么落地；业务逻辑依赖框架怎么办；到底分几层 | 依赖规则、dependency rule、依赖反转、分层、Clean Architecture、同心圆、控制流 | capabilities/dependency-rule.md |
| cap.clean-architecture.business-rule-layering | 业务规则三层与跨界数据 | high | 业务逻辑放哪；domain model 和 service 怎么分；怎么让业务规则不依赖 DB/UI | 业务规则、business rule、entity、use case、interactor、数据契约、application service | capabilities/business-rule-layering.md |
| cap.clean-architecture.srp-actor-split | SRP 的 actor 分析与拆分 | critical | 类是不是职责太多；God Class 怎么拆；为什么两个团队总改同一个文件 | SRP、单一职责、actor、God Class、拆类、合并冲突、single responsibility | capabilities/srp-actor-split.md |
| cap.clean-architecture.contract-design | 契约设计：LSP 替换性与 ISP 接口隔离 | high | instanceof/类型分支是不是坏味道；接口是不是太宽；LSP/ISP 检查 | LSP、ISP、替换性、接口隔离、宽接口、多态、里氏替换 | capabilities/contract-design.md |
| cap.clean-architecture.component-cohesion | 组件内聚：REP / CCP / CRP 的张力 | medium | 哪些类放一个组件；组件怎么划分；REP/CCP/CRP 怎么权衡 | 组件内聚、REP、CCP、CRP、组件划分、发布粒度、cohesion | capabilities/component-cohesion.md |
| cap.clean-architecture.component-coupling-metrics | 组件耦合体检：ADP / SDP / SAP 与 I / A / D 度量 | medium | 组件依赖是否健康；依赖环怎么破；主序列/距离公式怎么算 | 组件耦合、ADP、SDP、SAP、主序列、稳定性、抽象度、依赖环、main sequence | capabilities/component-coupling-metrics.md |
| cap.clean-architecture.humble-object-presenter | Humble Object / Presenter：把难测的边界变薄 | medium | UI 逻辑怎么测；Presenter/View 怎么分；边界两侧怎么切 | Humble Object、Presenter、View Model、可测试性、边界、view model | capabilities/humble-object-presenter.md |
| cap.clean-architecture.detail-isolation | 细节隔离：数据库、Web、框架都留在门外 | critical | 业务逻辑怎么不依赖 Spring/MyBatis；换 DB/框架影响面多大；框架耦合怎么解 | 细节、detail、数据库是细节、框架是细节、vendor lock-in、依赖注入、Web 是细节 | capabilities/detail-isolation.md |
| cap.clean-architecture.package-structure | 包结构与编译器约束：让架构在代码里成立 | high | 包结构怎么分；by layer 还是 by feature；怎么强制架构规则 | 包结构、package by layer、package by feature、ports and adapters、Screaming Architecture、ArchUnit、package-private | capabilities/package-structure.md |
| cap.clean-architecture.test-boundary | 测试边界：让测试不冻结架构 | medium | 测试太脆怎么办；testing API 怎么设计；测试结构与生产结构耦合 | 测试边界、testing API、脆弱测试、结构耦合、可测试性、test boundary | capabilities/test-boundary.md |
| cap.clean-architecture.service-decoupling-fallacy | 服务边界评估：拆服务不等于解耦 | high | 要不要拆微服务；这个服务边界合理吗；分布式单体怎么识别 | 微服务、服务边界、分布式单体、decoupling fallacy、kitty problem、microservices | capabilities/service-decoupling-fallacy.md |
| cap.clean-architecture.embedded-hal | 嵌入式边界：HAL 与 App-titude Test | low | 嵌入式代码怎么测；HAL 怎么设计；硬件没到软件先做什么 | 嵌入式、HAL、硬件抽象层、target-hardware bottleneck、app-titude test、embedded | capabilities/embedded-hal.md |
