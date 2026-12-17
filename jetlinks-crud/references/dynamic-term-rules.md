# JetLinks 动态条件与关联表条件规则

## 核心原则

1. 优先扩展 QueryParam 条件体系，不新增平行协议
   - 能用标准 `termType + value` 表达，就不要额外发明控制器私有查询参数。
   - 能挂到现有 `createQuery` / QueryParam / TermBuilder 链路，就不要单独绕过查询抽象。

2. `termType` 表达可复用查询操作，`value` 遵循该操作的值结构
   - 优先复用已有 builder，不为每种关系、字段值或页面文案新增 `termType`。
   - 标量、集合或结构化对象由 builder 契约决定；关系 ID、方向和目标身份可以属于 `value`。
   - 逻辑取反使用目标 builder 支持的标准机制；关系方向不是逻辑取反，不能因存在 `reverse` 就改写为 `$not`。

3. 关联查询优先抽象成可复用条件构造器
   - 如果查询本质是“主表是否满足某个关联表条件”，优先封装为通用 TermBuilder。
   - 不要把同一段 exists / join 逻辑散落在多个 service 或 controller 中。

4. 先用 DSL 表达，最后才考虑手写 SQL
   - 如果现有 `SubTableTermFragmentBuilder`、`TermFragmentBuilder`、`ConverterUtils.convertTerms` 足够表达，就不要手写专用解析器。
   - 手写 SQL 只保留在 DSL 明显无法覆盖的地方。

## 推荐模式

### 一、自定义 termType 命名

适用：
- 新增一个稳定、可复用的查询语义

要求：
- 只有现有 builder 不能表达真实的新查询操作时才新增；名称表达稳定操作或数据来源，不表达单页文案或某个关系值。
- 如果条件本质是对子表或中间表做 exists 过滤，优先使用表语义或关系语义命名。
- 不要为了一个页面的“接入状态”“所属项目”等展示文案，重复造多个相互重叠的 `termType`。

### 二、exists / 关联表条件

适用：
- 主表要按关联表是否存在、或关联表中的字段过滤

要求：
- 优先使用 `SubTableTermFragmentBuilder` 这类“主表 -> 子表 exists”抽象。
- 如果子表默认关联列不是 `id`，再覆写对应列名；如果主子表通过主键自然关联，则不要额外绕出一层手写 join。
- 仅在目标 builder 明确支持时，用空对象 `{}` 表达“仅判断 exists”；不能省略其要求的关系、身份或子条件。

### 三、value 中的动态子条件

适用：
- 同一个关联条件需要支持继续按子表字段筛选

要求：
- 目标 builder 使用 QueryParam 子条件解析时，`value` 可传 map，并使用其支持的标准 key，例如：
  - `projectId$in`
  - `creatorId$eq`
  - `status$not`
- 不要为同一件事重复定义“字段名数组写法”“布尔兼容写法”“业务别名写法”多套协议，除非已存在不可去除的历史兼容负担。
- 能被 `convertTerms` 或现有 term 解析能力消费的 key，就不要自己手写 switch 解析。

平台关系条件另有结构化值契约：当前 `RelationMemberTermBuilder` 的 `relation-member` 通过 `RelationMemberTerm` 接收 `subjectType`、`subjectId`、`relatedType`、`relationId`、`reverse`，不能替换成任意子条件 map。该能力仅用于显式声明支持的同库单跳过滤，不代表任意跨服务关系都能进入 SQL；使用前核验目标制品是否包含此能力。

### 四、前后端职责分层

适用：
- 前端显示字段与后端真实筛选字段不一致

要求：
- 前端负责把用户操作映射成标准 QueryParam 条件。
- 后端负责解释自定义 `termType` 的数据库语义。
- 不要让前端拼接数据库级 exists / join 细节。
- 不要让后端依赖页面文案级字段名来判断真实语义。

### 五、显示字段与查询字段分离

适用：
- 页面显示“项目”“创建人”“区域”等业务概念，但筛选需要落到关联表或主表 id 字段

要求：
- 允许前端用展示字段承载用户交互。
- 请求发出前，再统一映射到真实查询列和自定义 `termType`。
- 这样可以保持页面文案友好，同时避免后端为展示字段做假列适配。

### 六、兼容策略

核对已保存的搜索、旧路由、外部调用及独立模块对 termType、字段名和值结构的依赖。按[发布边界](../../jetlinks-router/references/backend-design-test-driven-rules.md#发布边界与兼容性判断)选择必要的解析兼容并明确退出条件。同一未发布 PR 中的过渡写法直接统一。

## 反模式

- 为一个关联表 exists 判断再额外造“状态 A / 状态 B / 状态 C”多个高度重叠的 term builder
- 把取反语义塞进 `value.not=true` 等私有字段，却不复用 QueryParam 的标准选项机制
- 前端直接拼接 SQL 语义，后端只做字符串透传
- 一个页面传 `projectId`，另一个页面传 `projectId$in`，第三个页面又传 `projects`，最终都表示同一件事
- 在 service 层按 if/else 手工拆条件，而不是让 QueryParam / TermBuilder 链路统一处理
