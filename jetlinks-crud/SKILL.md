---
name: jetlinks-crud
description: 实现 JetLinks 实体、查询、写入、状态动作及导入导出。处理保存冲突、过度校验、批量与数据权限，复用已有 CRUD 保证。
---

# JetLinks CRUD

沿用相邻基类与执行模型，只查改变的操作。普通编辑用已有保存入口，只补当前业务要求且框架尚未保证的约束。并发、重试、幂等和统一错误转换由所属能力处理。

| 改动 | 直接查看 |
| --- | --- |
| 标准 CRUD | [实体](references/common-crud-rules.md#entity-规则) · [服务](references/common-crud-rules.md#service-规则) · [控制器](references/common-crud-rules.md#controller-规则) |
| PATCH、清空或新增拒绝条件 | [校验范围](references/common-crud-rules.md#校验范围与变化语义)。区分未提交与显式清空，真实置空用 `setNull(...)` |
| 提交失败、重复触发或覆盖 | [保存冲突](references/common-crud-rules.md#保存冲突)。先分清正常拒绝、提交错误和结果未知 |
| 动作依赖前态或需安全重放 | [状态与重复请求](references/common-crud-rules.md#状态流转与重复请求)。写前预查不能保证提交时状态 |
| 只改排序 | [排序](references/query-dsl-rules.md#排序)。保留用户指定的顺序，分页使用稳定排序 |
| 增改过滤条件 | [合并服务端条件](references/query-dsl-rules.md#合并-queryparam-与服务端条件) · [嵌套条件](references/query-dsl-rules.md#嵌套-or--and) |
| 现有条件难以表达 | 先复用[查询入口](references/query-dsl-rules.md#先选查询入口)。确需自定义 termType 时查[动态条件](references/dynamic-term-rules.md#核心原则) |
| 复杂 SQL、关联与汇总 | [QueryHelper](references/query-dsl-rules.md#queryhelper-复杂查询) · [结果组合](references/query-dsl-rules.md#多查询结果组合)。避免 N+1 |
| 批量写入或文件处理 | [批量更新](references/query-dsl-rules.md#批量更新) · [批量删除](references/query-dsl-rules.md#批量删除) · [导入导出与部分失败](references/advanced-crud-rules.md#导入导出与批量失败) |
| 数据可见范围、独立授权入口 | [资产权限](../jetlinks-assets-permission/SKILL.md)。过滤先于分页、计数和汇总 |
| 新增跨模块能力、公开对象或扩展标准字段 | [业务与平台边界](../jetlinks-boundary/SKILL.md)。内部辅助表无需对外发布 |
| 用户可见文案 | 复用现有资源。新增文案再看[国际化范围](../jetlinks-conventions/references/i18n.md#何时需要补-i18n) |

必须一致的本地写入留在事务内，共享连接[串行执行](../jetlinks-reactive/references/reactive-practice.md#事务与数据库并发)。外部联动按[事件规则](../jetlinks-events/SKILL.md)确定时机和恢复。阶段末验证改变的数据结果、权限或状态。
