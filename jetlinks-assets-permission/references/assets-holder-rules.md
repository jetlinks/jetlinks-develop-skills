# AssetsHolder 资产权限规则

本文件约束 JetLinks 后端数据权限实现：统一使用 `AssetsHolder` 资产权限体系，不在 CRUD 或业务服务里手写平行的数据过滤方案。

## 先找本地事实

实现前先在当前工作区查找：

- `AssetType` / `EnumAssetType`：资产类型定义，常见如 `DeviceAssetType`、`NetworkAssetType`、`MediaAssetType`。
- 实体 `@Asset` 的有效元数据及 `ExtendableEntity` 继承链，不能只检查 Controller。
- `CrudAssetPermission` 或自定义 `AssetPermission`：读、写、删除、共享或业务自定义动作。
- `@AssetsController`：接口级资产权限注解。
- `AssetsHolderCrudController`：实体自身就是资产时的 CRUD 控制器。
- `CorrelatesAssetsHolderCrudController`：实体通过某个字段关联到另一个资产时的 CRUD 控制器。
- `AssetsHolder.injectQueryParam` / `injectConditional`：自定义查询或聚合查询的数据权限条件注入。
- `AssetsHolder.assertPermission` / `filterAssets`：详情、更新、删除、自定义动作、消息或聚合前后的编程式校验。
- `AssetSupplier`、`AssetBindProvider`、`AssetsAccessSupport`、`AssetsHolderCommandSupport`：新资产类型、绑定或命令边界相关扩展。

## 资产实体契约

- 本项目中需要资产数据权限控制的实体必须具备 `org.jetlinks.pro.assets.annotation.Asset` 的有效元数据，并继承 `org.hswebframework.web.api.crud.entity.ExtendableEntity<K>`；直接声明或平台支持的继承 / 组合声明均须解析出正确资产映射，已有基类满足时直接复用，不为此重复标注或另造实体层。
- `@Asset(type = ...)` 使用真实 AssetType 的类型标识；`idProperty` 默认 `id`，按关联资产授权时核验正确字段与控制器 / 命令映射，不能把每张关联明细都注册成新资产。有效的继承 / 组合注解按当前平台解析契约核对，不能只搜索直接注解文本。
- 相邻旧实体缺少声明不能成为省略契约的依据；修改已有实体时核对当前元数据、主键与持久化映射，不顺手迁移无关实体。DTO、查询条件和纯值对象不因携带资产 ID 就继承持久化实体基类。
- `@Asset` 和基类建立实体契约，不能替代独立入口的 AssetsHolder 查询注入、操作授权或资产绑定；仍按下文选择唯一权限 owner。不以新增 tenantId 等字段补替该契约。

## 场景选择

### 实体自身是资产

优先使用：

- Controller 实现 `AssetsHolderCrudController<E, K>`
- Controller 标注 `@AssetsController(type = "...")`
- AssetType 枚举中注册该类型，并使用 `CrudAssetPermission.values()`

`AssetsHolderCrudController` 已覆盖常见 CRUD：

- `save` / `add`：自动绑定或校验保存权限
- `update`：`CrudAssetPermission.save`
- `delete`：`CrudAssetPermission.delete` 并自动解绑
- `getById`：读权限
- `query` / `queryPager` / `count`：由资产权限体系注入查询约束

使用该通用控制器且本次没有改变资产映射或动作时，它就是权限 owner。不要为了“更安全”在 Service、Repository 或内部 helper 再做同一 `assertPermission`。

### 实体关联到另一个资产

当实体本身不是资产，但应由关联对象控制权限时，优先使用：

- `CorrelatesAssetsHolderCrudController<E, K>`
- 实现 `getAssetType()`
- 实现 `getAssetIdMapper()`
- 实现 `getAssetProperty()`

适用例子：通道按设备权限控制，明细按上级资产权限控制。

### 自定义查询或聚合接口

如果方法上因为自定义逻辑使用 `@AssetsController(ignore = true)`，必须显式补资产权限处理：

- 查询参数类：`AssetsHolder.injectQueryParam(query, AssetType, Entity::getId)`
- 关联字段：`AssetsHolder.injectQueryParam(query, RelatedAssetType, "relatedAssetId")`
- 条件 DSL：`AssetsHolder.injectConditional(condition, AssetType, Entity::getId)`

不要在 SQL、QueryParam 或业务服务里手写租户、机构、部门、创建人过滤来替代 AssetsHolder。

普通业务 Entity、DTO、命令和初始化数据不得通过新增 `tenantId`、固定机构 / 用户标识等字段承载部署隔离或另建权限模型；沿平台 holder / dimension / asset 契约解析上下文和授权，不把调用方传入的租户 ID 当授权依据。权限基础设施自身可以实现维度契约，真实业务中的组织、负责人、客户关系也可按领域建模，但不能借业务字段绕过统一数据权限。既有字段先核实持久化与外部依赖，再决定迁移，不在审查中自动删字段。

空 holder、平台 / 全局身份与匿名身份的行为由目标版本平台契约决定，不能自行写成“空 holder 一律放行”或“一律拒绝”；仍须保留入口要求的身份、功能权限与具体资产动作校验，不从一个空值推导完整授权结论。

### 详情、更新、删除、自定义动作

对单个或批量 ID 的操作，优先使用：

- `AssetsHolder.assertPermission(assetType, id, CrudAssetPermission.read)`
- `AssetsHolder.assertPermission(assetType, id, CrudAssetPermission.save)`
- `AssetsHolder.assertPermission(assetType, id, CrudAssetPermission.delete)`
- `AssetsHolder.assertPermission(source, assetType, idMapper, permission)`

批量操作要批量校验，不要逐条串行远程或数据库查询；响应式链路保持非阻塞。

### 命令服务和跨边界调用

如果能力通过命令服务暴露，优先查找本模块是否已有：

- `AssetsCrudCommandHandler`
- `BlockingAssetsCrudCommandHandler`
- `AssetsHolderCommandSupport`

每个独立可达的受保护入口都须经由适用的授权 owner；主体、资产、动作与另一个入口相同，不能成为省略授权的理由。入口可复用统一框架或委托命令提供方，但须确认当前主体、目标和动作完整传递，且该路径实际经过权威检查。不能因另一条路径曾做过检查就放行当前请求，也不在已受完整保护的内部调用链复制检查。

跨边界调用不能绕过命令服务内部的 AssetsHolder 控制；接收方按自身入口契约处理。大型变更只记录本次发生变化的 owner 和传播关系，不维护每层权限矩阵。

### 订阅、消息、Topic 或统计

需要根据用户资产范围过滤订阅或统计结果时，优先查找本地已有 helper 或 `AssetsHolder` 用法，例如：

- `AssetsHolder.currentReactive()`
- `AssetsHolder.filterAssets(...)`
- `AssetsHolder.refactorTopic(...)`
- `AssetsHolder.injectQueryParam(...)`

如果订阅框架已有统一资产过滤扩展，使用框架扩展，不在订阅处理器中手写散落过滤。

## 权限边界记录

只说明本次改变的主体、资产、动作及生效入口。若改变绑定，核实保存和删除时的 `AssetBindProvider` 行为。关联字段映射、豁免后的等效控制、平台例外、批量混入未授权 ID 或跨边界身份传播等非显然原因在代码旁说明。标准基类行为不逐层复述。

## 测试要求

仅对新增或变化的权限边界，用真实资产 ID、绑定和身份验证允许与拒绝。动作、关联映射、批量混入无权限 ID 或暴露入口变化时选相应反例。原映射和基类契约未变，无需重测整套 CRUD。

完整上下文不可得时，用契约或适配测试核对实际权限调用和参数，说明未覆盖部分。不能将 holder 模拟成永远通过，也不为测试放宽授权或在多层重复判断。
