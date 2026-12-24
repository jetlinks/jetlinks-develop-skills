---
name: jetlinks-review
description: 沿真实业务链路审查 JetLinks 代码、PR、方案或任务累计改动的正确性、安全、本体语义、过度设计、过度校验和模块职责。开发规则由对应领域技能拥有。
---

# JetLinks Review

仅用于审查。先确认请求范围、基线、目标版本及待审对象，区分 PR、工作树和方案。审查本身不授权修复、提交或发布。

## 审查路径

独立复核保持只读。首轮先依据契约、目标版本公开导出和实际 `git diff` 独立构造反例，再对照实现者说明。涉及前端工作区时，按需结合当前宿主 `AGENTS.md`、`core` 文档与目标模块的本地只读验收入口取证。

沿入口 → 业务决策与状态 → 持久化或外部能力 → 返回与实际消费者取证。任务、命令、订阅和回调也是入口。用[最小修复对照](references/review-method.md#最小修复对照)判断新增机制、限制和职责是否必要，检查合法反例。关键词、单个样例和历史意见不足以判错。

涉及对象身份、归属、引用、关系、取数、订阅或动作时，按[本体语义](references/scenario-review-map.md#本体语义)核对，即使业务未引用 ontology。

共享契约、跨边界行为、公共能力替换或跨仓接入实质变化，或用户要求全局审查时，按[任务整体审查](references/review-method.md#任务整体审查)追踪累计行为与消费者。文件数不决定范围。

## 按需切片

| 实际变化 | 取证重点 |
| --- | --- |
| 新业务或公开能力 | [事实归属与声明](../jetlinks-boundary/references/business-capability-rules.md)。内部实现无需公开。新增入口查运行时授权、消费者绑定及实际结果 |
| 业务重建平台能力 | [复用与纠正](../jetlinks-boundary/references/platform-capability-reuse-rules.md#开发时引导与已有实现纠正)。区分语义重复、真实业务差异和必要扩展 |
| 查询、写入、批处理或权限 | [查询与规模](references/scenario-review-map.md#查询搜索树和报表) · [写入与失败](references/scenario-review-map.md#写入删除导入与批量处置) · [数据范围](../jetlinks-assets-permission/SKILL.md) |
| 并发、重放、跨服务副作用 | [状态与重复请求](references/scenario-review-map.md#状态迁移和可重放动作) · [命令与回调](references/scenario-review-map.md#跨服务命令第三方适配与回调) |
| 事件、订阅、规则、资源、协议或迁移 | 按[场景链路](references/scenario-review-map.md)选相应章节，回到实际契约判定 |
| 更换组件、重复包装或交互变化 | 按[组件复用与特调](references/review-method.md#组件复用与特调的取证)对组件、Hook 和工具查重，核对已迁移旧包误用与跨模块降级，不能凭 import 或截图判定通过 |
| 前端样式、列表、详情和异步状态 | 沿[前端链路](references/scenario-review-map.md#前端任务与异步状态)核对页面装配与布局结构、样式工程合规性、原位编辑、候选、反显与语义呈现，按需验证运行时反例并抽查高风险注释一致性 |

## 输出

[区分发现与疑点](references/review-method.md#发现与疑点分开)。按根因合并，给出位置、触发条件、用户可见故障或业务/安全后果及应在哪一层修复，便于非前端协作者判断能否放行；维护建议说明具体成本，存在未解阻塞项时不宣称可合并。无实质问题时明确范围和未验证项。静态规则或旧分支测试不能证明当前业务行为。

维护时再看[依据](references/design-sources.md)与[正反场景](references/evaluation-cases.md)。
