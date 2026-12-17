# JetLinks 边界方式选择

以真实部署、允许的依赖和已有公开契约为准。已确定交互方式时直接使用对应契约。

| 需要的结果 | 交互方式 |
| --- | --- |
| 同一业务边界内复用 | 直接用合法的本地 API / SPI，不为未来可能拆分预建命令层 |
| 跨服务查询或执行动作 | 使用[平台命令](cross-service-call-rules.md#先确认边界与能力)，不依赖内部实现或绕过服务直连数据 |
| 传播已发生的事实或触发外部联动 | 按[一致性与交付承诺](../../jetlinks-events/references/event-driven-rules.md#选择-owner-与机制)决定是否用事件 |
| 持续消息、广播或实时消费 | 根据真实 Topic 和授权范围[订阅](../../jetlinks-events/references/realtime-subscription-rules.md#连续流的语义与生命周期) |

必须原子完成的本地状态变化与关系清理留在原事务内。“保存后”或调用方不取返回值都不足以决定异步化。
