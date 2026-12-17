---
name: jetlinks-assets-permission
description: 通过 JetLinks AssetsHolder 实现数据权限，核对资产实体声明、动作、关联映射及查询、命令、订阅等独立入口的授权 owner。
---

# JetLinks Assets Permission

功能权限、业务关系和资产数据范围分别核实。沿当前可信主体、资产与动作找到生效的授权入口。每条独立可达的受保护路径都要覆盖，已完整授权的内部链路不重复检查。

| 改动 | 适用契约 |
| --- | --- |
| 新增受控实体 | [资产实体契约](references/assets-holder-rules.md#资产实体契约)。复用有效 `@Asset` 和 `ExtendableEntity<K>`，DTO 不套用实体继承 |
| 选择映射与控制器基类 | [自身资产](references/assets-holder-rules.md#实体自身是资产) · [关联资产](references/assets-holder-rules.md#实体关联到另一个资产) |
| 查询、分页、导出或统计 | [查询注入](references/assets-holder-rules.md#自定义查询或聚合接口)，先限定范围再分页、计数或聚合 |
| 详情、变更、批量或独立动作 | [目标与动作](references/assets-holder-rules.md#详情更新删除自定义动作) · [命令与跨边界](references/assets-holder-rules.md#命令服务和跨边界调用) |
| 持续订阅或消息 | [订阅过滤](references/assets-holder-rules.md#订阅消息topic-或统计) |

使用平台 holder / dimension / asset。不得靠新增 `tenantId` 或手写机构、创建人条件替代授权。`@AssetsController(ignore = true)` 的受保护入口须有等效控制。空 holder 按平台契约处理，影响访问范围的例外无法确认时先澄清。只对变化的边界[验证真实允许和拒绝](references/assets-holder-rules.md#测试要求)。
