---
name: clean-architecture
description: |
  当用户在做软件架构设计、评审或重构，涉及边界画在哪、要不要拆模块或服务、依赖方向、分层、业务规则隔离、微服务拆分、包结构时调用。核心是《Clean Architecture》的 13 个能力单元：画边界与边界经济性、依赖规则、业务规则三层、SRP 的 actor 分析、契约设计（LSP/ISP）、组件内聚、组件耦合度量、Humble Object、细节隔离、包结构、测试边界、服务边界评估、嵌入式 HAL。不适用于：具体框架 API 用法、算法与性能调优、组织流程管理、非软件系统。Triggers: 架构/边界/依赖方向/分层/解耦/SOLID/Clean Architecture/微服务/DDD/六边形/重构
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.clean-architecture
  cangjie.capability-count: 13
  cangjie.entrypoint-count: 1
---
# Clean Architecture: A Craftsman's Guide to Software Structure and Design — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 具体框架/库的 API 用法与版本迁移步骤
- 算法、数据结构、性能调优的具体实现
- 组织设计、团队管理、绩效流程
- 非软件系统（建筑、硬件电路设计）的架构

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 架构的目标是最小化构建和维护系统的人力；结构（可变性）比行为（能跑）是更大的价值。
2. 边界是架构的核心动作：决定线画在哪、什么时候画、画多重；完整边界很贵，部分边界是合法占位。
3. 依赖方向只指向更高层的策略：源码依赖向内，细节依赖策略，控制流可以反向。
4. 业务规则是 family jewels，必须独立于 UI、数据库、框架。
5. 细节（数据库/Web/框架/Main/服务）不是架构；架构由边界和跨边界的依赖定义。
6. 架构要能被编译器/CI 强制，而不是只写在文档里。
7. 测试是系统的一部分；可测试性是好架构的属性。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 要不要拆模块/拆服务；边界画在哪/画多重；现在画会不会太早；评审架构图是否过度设计 | references/capabilities/boundary-decision.md | references/capabilities/dependency-rule.md、references/capabilities/service-decoupling-fallacy.md、references/capabilities/component-cohesion.md |
| 依赖方向/箭头指向；Clean Architecture 怎么落地；业务逻辑依赖框架怎么办；到底分几层 | references/capabilities/dependency-rule.md | references/capabilities/boundary-decision.md、references/capabilities/business-rule-layering.md、references/capabilities/contract-design.md |
| 业务逻辑放哪；domain model 和 service 怎么分；怎么让业务规则不依赖 DB/UI | references/capabilities/business-rule-layering.md | references/capabilities/dependency-rule.md、references/capabilities/srp-actor-split.md、references/capabilities/detail-isolation.md |
| 类是不是职责太多；God Class 怎么拆；为什么两个团队总改同一个文件 | references/capabilities/srp-actor-split.md | references/capabilities/component-cohesion.md、references/capabilities/business-rule-layering.md、references/capabilities/contract-design.md |
| instanceof/类型分支是不是坏味道；接口是不是太宽；LSP/ISP 检查 | references/capabilities/contract-design.md | references/capabilities/dependency-rule.md、references/capabilities/srp-actor-split.md |
| 哪些类放一个组件；组件怎么划分；REP/CCP/CRP 怎么权衡 | references/capabilities/component-cohesion.md | references/capabilities/srp-actor-split.md、references/capabilities/component-coupling-metrics.md、references/capabilities/boundary-decision.md |
| 组件依赖是否健康；依赖环怎么破；主序列/距离公式怎么算 | references/capabilities/component-coupling-metrics.md | references/capabilities/component-cohesion.md、references/capabilities/dependency-rule.md |
| UI 逻辑怎么测；Presenter/View 怎么分；边界两侧怎么切 | references/capabilities/humble-object-presenter.md | references/capabilities/test-boundary.md、references/capabilities/business-rule-layering.md |
| 业务逻辑怎么不依赖 Spring/MyBatis；换 DB/框架影响面多大；框架耦合怎么解 | references/capabilities/detail-isolation.md | references/capabilities/dependency-rule.md、references/capabilities/package-structure.md、references/capabilities/boundary-decision.md |
| 包结构怎么分；by layer 还是 by feature；怎么强制架构规则 | references/capabilities/package-structure.md | references/capabilities/dependency-rule.md、references/capabilities/detail-isolation.md、references/capabilities/business-rule-layering.md |
| 测试太脆怎么办；testing API 怎么设计；测试结构与生产结构耦合 | references/capabilities/test-boundary.md | references/capabilities/humble-object-presenter.md、references/capabilities/embedded-hal.md |
| 要不要拆微服务；这个服务边界合理吗；分布式单体怎么识别 | references/capabilities/service-decoupling-fallacy.md | references/capabilities/boundary-decision.md |
| 嵌入式代码怎么测；HAL 怎么设计；硬件没到软件先做什么 | references/capabilities/embedded-hal.md | references/capabilities/test-boundary.md、references/capabilities/detail-isolation.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 用户问的是具体框架 API、编译错误或环境配置 → 用通用知识回答，不套用本书框架。
- 问题涉及算法正确性或性能瓶颈 → 本书原则不提供优化方案，应转专门分析。
- 用户要的是照抄一个模板而非理解权衡 → 明确说明本书给的是判据不是模板，避免误用。
- 涉及具体公司的技术选型采购决策 → 需要补充成本/合规/团队能力信息，不硬套。
