---
name: jetlinks-reactive
description: 处理 JetLinks Mono / Flux 的订阅语义、非阻塞边界、事务串行、有界并发与背压。纯同步计算无需响应式包装。
---

# JetLinks Reactive

沿用模块的响应式或阻塞模型。普通 `Mono` / `Flux` 贯通沿相邻写法。改变执行方式时，沿真实 Publisher 找到订阅、连接、取消和资源释放的位置。

- 响应式链路不 `block()`、嵌套 `subscribe()`、`Future.get()` 或 sleep 等待。[阻塞依赖](references/reactive-practice.md#阻塞依赖的处理)在适配处用项目认可的 scheduler 隔离。
- 保留 demand、取消、终止、Context 和订阅期语义。全局变量或 ThreadLocal 不能替代 Context。纯转换用普通函数，去掉无意义的包装，保留必要的延迟求值。[算子选择](references/reactive-practice.md#选择映射算子)取决于语义，不按链长判错。
- [事务内共享连接](references/reactive-practice.md#事务与数据库并发)串行操作，必要时先消费完外层结果。`flatMapSequential` 只保证输出顺序。
- [事务外并发](references/reactive-practice.md#事务外的有界并发读取)先排除 N+1，再按独立性、顺序和容量选择并发度与批次。背压不替代请求接纳，复用已有资源保护，不预设全局门禁。
- [集合](references/reactive-practice.md#控制集合边界)汇集需有规模边界。[持续订阅](references/reactive-practice.md#事件与订阅)取消时释放资源，[重试或超时](references/reactive-practice.md#错误传播)不能掩盖部分副作用。

[验证](references/reactive-practice.md#测试目标)只覆盖改变的结果、顺序、失败或清理。用确定性信号和必要的真实连接验证。
