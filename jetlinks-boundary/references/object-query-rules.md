# 对象关系与数据查询

按所需结果选入口，先核对目标制品和来源声明。普通业务通过 relation 或原来源读取。本体组合上下文或回读证据时再查 `OntologyContextService`、`OntologyEvidenceService`。

## 沿关系找对象

| 需要 | 优先入口 |
| --- | --- |
| 从已知对象导航 | `RelationObjectProviders.operations(type, id).relations(reverse)`。反向只改变导航方向 |
| 单跳分页、筛选和排序 | `queryRelatedPage(RelatedObjectQuery)`。条件作用于返回端，授权和过滤先于分页、计数。区分 `PagerResult` 与候选页的 `items / hasMore` |
| 按有向路径选出可见目标 | `ObjectSelectionSpec` 描述路径，`ObjectSelectionResolver` 逐跳授权并去重终点。固定路径用 `targets`，单目标用 `Targets.unique()`。`limited=true` 时不能断言唯一或不存在 |
| 发现路径或解释如何到达 | `RelationTargetLookup.prepare` 后用 `paths` 查模型，用 `find` 保留同一终点的不同实例链。对外返回仍需授权 |
| 按关系过滤列表或统计 | 同库单跳先查 [relation-member](../../jetlinks-crud/references/dynamic-term-rules.md)。范围聚合查 `RelatedAggregationQueries`，将条件交给来源，避免枚举成员逐条读取 |

HTTP 选取目标先确认支持 `_resolve?limit=…`，旧版 `_resolve` 仅供引用展示。历史归属须核实来源支持关系时点 `at`，保留有效期证据。查询历史数据不会自动还原当时的关系。多起点优先复用已有批量解析，换绑时核对新旧两端失效。

## 读取对象数据

- **列表与字段。** `RelationObjectManager.queryPage` 查实例，`ObjectCatalogService` 发现字段。跨对象最新值筛选、排序或排行先查 `ObjectLatestDataQuery`，不在当前页补值后做全局判断。
- **属性与查询。** 当前值走 `ObjectOperations.properties()`，原始样本查 `ObjectPropertySamples`。类型报表用 `GetObjectMetadataCommand.typeQueries` 发现，实例能力按实例模型确认。按选定成员调用 `QueryObjectDataCommand`，仅按来源声明合并批次和投影。
- **历史与聚合。** 按 `dataAccess` 声明选取历史查询 `ObjectDataQuery` 或聚合查询 `AggregationQueryParam`。核对窗口、分页与支持的运算。快照不能补历史，数值类型不保证支持聚合。
- **解释结果。** 保留来源、单位、精度、质量和原时间，区分采样、业务发生、记录和结果可用时间。缺测、拒权、来源不可用和真实零值分别处理。需要持续更新再查[对象订阅](../../jetlinks-events/references/realtime-subscription-rules.md#对象订阅)。
