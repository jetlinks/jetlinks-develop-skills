---
name: jetlinks-boundary
description: 开发或扩展 JetLinks 业务功能时划分业务与平台职责，确定对象、本体语义、查询、动作和事件的公开范围。处理平台能力复用、依赖边界、字段建模与跨服务命令。
---

# JetLinks Boundary

先找事实的写入方、已有授权入口和实际消费者。局部修改沿原契约完成。新增业务语义由业务实现，通用机制优先配置、组合或通过公开 SPI 扩展。核实目标版本的依赖、提供方装配和调用方。普通局部函数无须引入平台引擎。

## 按当前决策选读

| 需要决定 | 看这里 |
| --- | --- |
| 谁维护状态，是否开放给其他模块、流程或工具 | [事实归属](references/business-capability-rules.md#先确定事实归属) · [按消费方式声明](references/business-capability-rules.md#按消费方式声明) |
| 新增调用入口、变更动作参数或重放行为 | [执行与演进](references/business-capability-rules.md#执行与演进) · [独立入口授权](../jetlinks-assets-permission/references/assets-holder-rules.md#命令服务和跨边界调用) |
| 异常处置、渠道发送或用户消息 | [告警与通知](references/platform-capability-reuse-rules.md#告警与通知) |
| 指标、计算结果或公式配置 | [结果选型](references/platform-capability-reuse-rules.md#计算先选结果能力再选公式表达) · [公式](references/platform-capability-reuse-rules.md#可配置公式的统一支持) |
| 应用依赖或标准实体扩展 | [平台边界](references/application-platform-rules.md) |
| 对象建模、业务类别、用途与配置归属 | [声明选型](references/object-modeling-rules.md) · [本体消费](references/object-modeling-rules.md#本体如何消费声明) |
| 关系导航、对象取数与聚合 | [对象查询](references/object-query-rules.md) |
| 交互方式未定 | [本地接口、命令、事件或订阅](references/module-reference.md) |
| 已确定使用命令 | [核对契约](references/cross-service-call-rules.md#先确认边界与能力) · [调用方](references/cross-service-call-rules.md#consumer-规则) · [提供方](references/cross-service-call-rules.md#provider-规则) · [失败恢复](references/cross-service-call-rules.md#结果失败与恢复) |

业务通过 core / relation 声明语义，不依赖 ontology。应用不直接依赖平台 manager 实现，包括 optional、provided 或转导出。跨服务走平台命令，不直连对方表或旁路 HTTP。传递可信 Context，提供方核验权限。超时不能推定未执行。
