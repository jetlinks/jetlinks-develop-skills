---
name: jetlinks-conventions
description: 应用 JetLinks 共享开发规则：职责与语义、通用策略、运行状态、编码与注释、i18n、追踪和运维观测。按当前问题读取对应细则。
---

# JetLinks Conventions

先看目标版本和相邻代码。沿用有效契约，不因局部修改清理无关文件。默认做法可按事实调整，权限、完整性和项目明定边界仍须遵守。

| 当前决策 | 按需查看 |
| --- | --- |
| 是否增加抽象、存储、校验或协调机制 | [复杂度](references/responsibility-and-generality-rules.md#抽象与复杂度)。业务实现业务规则，通用控制由所属能力统一处理。先确认已有保证和实际缺口 |
| 命名、魔法值、配置、初始化或客户差异 | [职责与通用性](references/responsibility-and-generality-rules.md)。共享层不按客户、产品或样例特调 |
| 缓存、热路径、常驻资源或历史审计 | [运行状态](references/runtime-state-rules.md) |
| 注解、工具封装、链式调用或包名 | [编码约定](references/code-conventions.md) · [导入参考](references/annotations-and-imports-reference.md)。纯转换用普通函数，Stream 的 `peek / map / filter` 中不藏业务副作用 |
| 公共契约及非显然原因 | [代码注释](references/code-comments.md)，在代码旁说明，不逐行复述 |
| 用户可见文案 | 只改译文时沿用现有键、参数和占位符，同步对应语言即可。新增文案才判断[适用范围](references/i18n.md#何时需要补-i18n)，写法不明再查[资源约定](references/i18n-usage.md#资源文件约定)或 [Java API](references/i18n-usage.md#java-代码中的常见写法) |
| 关键链路或常驻资源观测 | [TraceHolder](references/tracing.md) · [MBean](references/mbean-observability.md)。复用已有覆盖，不重复埋点或新增门禁 |
| 工具、SDK 或框架缺陷 | [根因与扩展点](references/root-cause-and-no-hack-rules.md)。区分误用、能力缺口和组件缺陷，在所属组件修复，按授权交付 |
| 已发布行为或旧数据依赖 | [兼容性判断](../jetlinks-router/references/backend-design-test-driven-rules.md#发布边界与兼容性判断)。同 PR 未发布中间形态直接收敛 |

公共策略只有单一样例支撑时[核对依据](../systematic-solving/references/systematic-solving-rules.md#扩大依据的时机)。维护规则时再查[文献与适用边界](references/design-constraint-sources.md)。
