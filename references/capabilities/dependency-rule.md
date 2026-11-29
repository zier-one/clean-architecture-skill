<!-- capability_id: cap.clean-architecture.dependency-rule | revision: 1 | status: active -->

# 依赖规则与同心圆分层

## R — 原文 (Reading)

> "Source code dependencies must point only inward, toward higher-level policies. Nothing in an inner circle can know anything at all about something in an outer circle."
>
> "A strict definition of 'level' is 'the distance from the inputs and outputs.' The farther a policy is from both the inputs and outputs of the system, the higher its level."
>
> 中文（自译）：源码依赖必须只指向内侧，指向更高层的策略。内层对圈外的东西一无所知。层级的严格定义是"离输入输出的距离"——一个策略离系统输入输出越远，层级越高。
>
> — 第 22 章 The Clean Architecture（`source.txt:5037`）；第 19 章 Policy and Level（`source.txt:4663`）

## I — 方法论骨架 (Interpretation)

同心圆只是示意图，**圆数可增可减，规则只有一条**：源码依赖向内。

1. **层级 = 离 I/O 的距离**，不是"抽象程度"的主观判断。管输入输出的策略最低层，离 I/O 最远的业务规则最高层。
2. **控制流可以向外，源码依赖必须向内**。两者方向相反时，用多态（DIP）在边界处把源码依赖反转。
3. **"知道"包括知道名字**：内层不能提外层声明的函数、类、变量名；也不能用外层框架生成的数据格式。
4. **DIP 的四条编码规则**（稳定抽象）：不引用易变的具体类；不继承易变的具体类；不覆盖具体函数；不提任何易变具体物的名字。创建具体对象必须走 Abstract Factory，因为 `new` 本身就是源码依赖。
5. **豁免**：稳定的具体设施（如 Java 的 `String`）可以依赖，因为它们不常变；要躲的是**易变的**具体物。

## A1 — 书中的应用

### 案例 1：加密程序的数据流 vs 依赖方向（书中例题，worked_example）
- **问题**：一个读字符 → 查表翻译 → 写字符的加密程序，数据流是 input → Translate → output。
- **方法怎么用**：按层级定义，`Translate` 离输入输出最远，是最高层组件；因此源码依赖应写成 `Input → Translate`、`Output → Translate`（都指向高层），而数据流仍是 input → Translate → output。
- **结论**：数据流与源码依赖不必同向。**依赖方向由层级决定，不由调用方向决定。**
- **结果**：原书用此例说明 Figure 19.1 中"curved solid arrows（数据流）"与"straight dashed lines（源码依赖）"方向不同。

### 案例 2：用 Abstract Factory 反转创建依赖（书中例题，worked_example）
- **问题**：高层策略需要创建一个易变的具体实现，但 `new ConcreteImpl()` 会让高层依赖低层。
- **方法怎么用**：在抽象侧定义 `Service` 接口与 `Factory` 接口；具体侧实现 `ConcreteImpl` 与 `ConcreteFactory`；高层只依赖 `Factory`，由 `Main` 在运行时注入具体工厂。
- **结论**：源码依赖全部越过"抽象/具体"那条曲线指向抽象侧，控制流则反向穿过。
- **结果**：原书 Figure 11.1，所有依赖箭头同向指向抽象。

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个能力

1. 项目里 `service` 层直接 `new` 了数据库实现 / HTTP 客户端 / 框架类
2. 想引入 Clean Architecture / 六边形 / 洋葱架构，但不知道怎么落到代码
3. 代码审查时需要判断"这个依赖方向对不对"
4. 想让核心业务逻辑可以脱离框架单测
5. 团队在争论"到底分几层"

### 语言信号

- "依赖方向 / 依赖箭头应该指向哪"
- "怎么分层 / 分几层 / Clean Architecture 怎么落地"
- "业务逻辑依赖了框架怎么办"
- "dependency rule / dependency inversion / 依赖反转"
- "怎么让 domain 不依赖 infrastructure"

### 与相邻能力的区分

- 与 `boundary-decision` 的区别：后者决定**要不要画线、线在哪**；本能力决定**线画好后代码怎么写才不越线**。
- 与 `business-rule-layering` 的区别：后者解决**业务规则内部怎么分三层**；本能力解决**三层与外圈之间的依赖方向**。
- 与 `contract-design` 的区别：后者管接口的**宽度与可替换性**；本能力管**谁依赖谁**。

## E — 可执行步骤 (Execution)

**输入契约**：待审代码的类/模块清单（含 import / using / 继承 / new 的位置），或一张架构图。缺依赖信息时先跑一次 import 扫描，不要凭记忆判断。

1. **给每个类定层级**
   - 完成标准：每个类标注为 `Entity`（企业级规则）/ `UseCase`（应用级规则）/ `Adapter`（边界转换）/ `Framework/Directive`（最外层机制）之一；标不出来的单列"待定"并说明原因。
2. **画源码依赖图**
   - 完成标准：输出有向图，边 = import / 继承 / new / 全局调用；标出所有**向外**的边。
3. **判定违规**
   - 完成标准：对每条向外的边回答——它指向的是"易变具体物"还是"稳定设施"？前者违规，后者豁免并记录豁免理由。
4. **反转**
   - 完成标准：每条违规边给出一种反转手段：内层定义接口 + 外层实现 / Abstract Factory / 事件回调。改完后重画依赖图，确认所有边向内。
5. **校验跨界数据**
   - 完成标准：跨界处只传简单数据结构（struct/DTO/基本类型/hashmap），不传 Entity、不传数据库行、不传框架生成的对象。

**输出契约**：`违规清单（位置 | 向外的边 | 指向的具体物 | 是否易变 | 反转手段）` + 修改后的依赖图 + 豁免清单。

**判停条件**：
- 若代码是动态语言、无法静态拿到依赖 → 输出"需要运行时追踪或 import 扫描"的清单，不假装完成。
- 若团队明确接受"框架优先"的架构（如快速原型）→ 输出风险说明后停止，不强行重构。

## B — 边界 (Boundary) ★

### 不要在以下情况使用

- 小型脚本、CRUD 后台、生命周期 < 3 个月的项目：反转依赖的样板成本通常高于收益。
- 团队/项目明确选择"框架优先"且能接受框架升级成本时。
- 需要的是"怎么拆服务"而不是"依赖怎么指"（用 `service-decoupling-fallacy`）。

### 作者在书中警告的失败模式

- **把"分层"当目录约定**：目录分了 `controller/service/dao`，但依赖箭头仍然到处都是，等于没分层。
- **内层提了外层的名字**：哪怕只是类型名、注解、框架生成的数据格式，也算越界。
- **过度反转**：把稳定的 `String`、日志接口也抽象一层，只增加间接层而不带来可替换性。
- **用 DIP 代替架构**：接口 + 工厂不等于边界；没有"两侧独立变化"的判断，反转只是仪式。

### 作者盲点（来自阶段 0 批判）

- 作者的分层模型源于 OO 单体；对函数式、数据导向、事件驱动架构，"同心圆"不是唯一组织方式，硬套会增加不必要的间接层。
- 作者假设业务规则可分离；现实中业务规则常与事务边界、数据模型纠缠，分离成本可能很高。
- 作者没有讨论依赖注入容器的现代实践（构造函数注入已比 Abstract Factory 轻很多）。

### 容易混淆的相邻方法

- **六边形架构 / Ports & Adapters**：与本能力同源，端口 = 内层接口，适配器 = 外层实现；可互相解释。
- **洋葱架构**：也是同心圆，但更强调"领域模型在中心、应用服务在外"。
- **DDD 的分层架构**：用聚合/仓储组织，依赖方向一致，但多了战术模式。
