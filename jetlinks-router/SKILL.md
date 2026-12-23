---
name: jetlinks-router
description: 为入口不明确的 JetLinks 任务选择最少的相关技能。已选中正确领域技能时直接继续，无需重新路由。
---

# JetLinks Router

只在入口不明确时分流。已选对领域就直接继续。局部修改已有明确契约和相邻写法时可直接执行，只为未决问题查细则。不要按背景关键词、文件数或调用层次扩展阅读。

## Routing

| 本次要决定什么 | 直接入口 |
| --- | --- |
| 找定义、调用链或影响范围 | [code-navigation](../code-navigation/SKILL.md) |
| 代码放在哪个模块、是否建模块 | [routing](../jetlinks-routing/SKILL.md) |
| 谁负责业务事实、能否复用平台能力、如何声明对象或跨服务调用 | [boundary](../jetlinks-boundary/SKILL.md) |
| 实体、查询、保存、冲突、状态动作、批量处理 | [crud](../jetlinks-crud/SKILL.md) |
| 资产映射、数据范围或独立入口的授权 | [assets-permission](../jetlinks-assets-permission/SKILL.md) |
| 消息时机、投递、Topic 与订阅 | [events](../jetlinks-events/SKILL.md) |
| 阻塞、连接、并发、取消或背压 | [reactive](../jetlinks-reactive/SKILL.md) |
| 设备报文、编解码、认证或应答 | [protocol](../jetlinks-protocol/SKILL.md) |
| 复杂度、通用策略、运行状态、编码、国际化或观测 | [conventions](../jetlinks-conventions/SKILL.md) |
| 前端页面选型、交互与实现 | [web](../jetlinks-web/SKILL.md) |
| 新页面规划、参考原型设计、信息架构或可预览交互原型 | [prototype-design](../jetlinks-prototype-design/SKILL.md) |
| 既有页面走查、UI/UE 诊断、视觉对齐或可用性优化 | [ui-ue-optimization](../jetlinks-ui-ue-optimization/SKILL.md) |
| 审查代码、PR 或方案 | [review](../jetlinks-review/SKILL.md) |
| 提交、分支、推送或 PR | [delivery](../jetlinks-delivery/SKILL.md) |
| 维护技能或沉淀知识 | [capture](../jetlinks-capture/SKILL.md) |

## 按需扩展

- 竞争根因或重大未决契约用 [systematic-solving](../systematic-solving/SKILL.md#admission)。确有独立工作且获准委派时用 [agent-orchestration](../agent-orchestration/SKILL.md#admission)。恢复或交接用 [task-continuity](../task-continuity/SKILL.md)。
- JetLinks 特有的[导航](references/code-navigation-jetlinks-rules.md)、[诊断](references/systematic-solving-jetlinks-rules.md)、[制品归属](references/document-placement-rules.md)、[恢复映射](references/context-recovery-rules.md)和 [Trellis 接入](references/trellis-integration-rules.md)按问题查阅。
- 入口仍不清楚时看[组合示例](references/ai-prompt.md)。维护路由才看[用例](references/evaluation-cases.md)和[评测器](scripts/evaluate_route_trace.py)。

已确认的目标、约束和授权持续有效。路由结果无需另交报告。
