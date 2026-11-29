<!-- capability_id: cap.clean-architecture.embedded-hal | revision: 1 | status: active -->

# 嵌入式边界：HAL 与 App-titude Test

## R — 原文 (Reading)

> "When embedded code is structured without applying clean architecture principles and practices, you will often face the scenario in which you can test your code only on the target."
>
> — Robert C. Martin, 《Clean Architecture》第 29 章

## I — 方法论骨架 (Interpretation)

嵌入式的特殊问题是**目标硬件瓶颈**：代码只能在目标板测，硬件又常晚到/有缺陷，反馈回路极长。

解法与通用架构一致，只是边界更具体：
1. **App-titude Test（能跑测试）**：作者对"只关心让程序跑起来"的讽刺。通过它只说明能用，不说明干净。
2. **HAL（硬件抽象层）**：把寄存器、中断、外设访问收进接口；领域/用例依赖接口。
3. **分层**：领域逻辑 → 用例 → HAL 接口 → 硬件实现，依赖向内。
4. **可在 PC 上用假 HAL 测试**，解除目标硬件瓶颈。

## A1 — 书中的应用 (Past Application)

- **问题**：一个电机控制器的代码直接读 ADC 寄存器，只能在目标板调试。
- **方法论的使用**：定义 `HardwareAccess` 接口，把寄存器操作收进实现；领域逻辑依赖接口。
- **结论**：用 `FakeHardware` 可在 PC 上跑全部领域测试。
- **结果**：硬件晚到/换平台时，软件仍可继续开发与验证。

## A2 — 触发场景 (Future Trigger)

### 用户会在什么情境下需要这个 skill?

1. 嵌入式项目只能在目标板测试，反馈慢。
2. 硬件尚未到位，软件团队空转。
3. 准备换芯片/换平台，担心重写。
4. 想把领域逻辑与硬件操作分离。

### 语言信号

- "嵌入式代码怎么测？"
- "HAL / hardware abstraction layer / 目标硬件瓶颈"
- "硬件没到，软件先做什么"

### 与相邻 skill 的区分

- 与 `test-boundary` 的区别：后者是通用测试 API；本卡针对硬件访问的抽象层。
- 与 `detail-isolation` 的区别：后者针对 DB/Web/框架；本卡针对硬件。

## E — 可执行步骤 (Execution)

1. **标出所有硬件访问点**：寄存器、中断、外设、时序。
2. **定义 HAL 接口**：按能力（读传感器、写执行器、延时）抽象，不暴露寄存器。
3. **把硬件操作搬进实现**：领域/用例只依赖接口。
4. **写 Fake HAL**：在 PC 上模拟输入输出。
5. **验证**：不接目标板即可跑全部领域测试；换平台只换 HAL 实现。

### 输出契约

一张 HAL 表：`硬件能力 | 接口方法 | 真实实现 | 假实现 | 测试覆盖`。

## B — 边界 (Boundary)

### 不要使用

- 极度资源受限（几 KB RAM）的裸机项目：抽象层可能放不下，可按宏/编译开关做条件抽象。
- 硬件强相关的驱动开发：HAL 边界应放在驱动之上，不要为了抽象而扭曲时序。

### 作者警告的失败模式

- 把"能上板跑"当成架构合格。
- 代码里到处是特定编译器/芯片的扩展语法，无法迁移。
- HAL 泄漏寄存器语义，假实现无法编写。

### 作者盲点

- 作者的嵌入式经验偏 C/小系统；对现代 RTOS/Linux 嵌入式、Zephyr 等覆盖少。
- 对实时性/中断延迟与抽象成本的权衡讨论不足。
