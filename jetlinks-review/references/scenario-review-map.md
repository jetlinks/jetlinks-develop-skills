# 场景链路与反例

以下按业务结果组织审查路径，来自平台代码和历史评审中可以反复迁移的机制。源码名称是证据定位示例，不是要求每个项目具备这些模块或照搬其实现；进入实际任务仍从目标版本与当前入口开始。样例说明应该核实什么，不宣称所列实现存在未修复缺陷。

## 本体语义

选一个受影响的对象，从事实写入方追到生效声明和实际消费者，按变更取证。

- 核对[对象与关系](../../jetlinks-boundary/references/object-modeling-rules.md)由谁维护，区分实例、类别、用途与授权。改绑或移除一处引用后，对照正反向查询和原记录，查同一事实是否有两处可独立改写。
- 对照[查询](../../jetlinks-boundary/references/object-query-rules.md)与[订阅](../../jetlinks-events/references/realtime-subscription-rules.md#对象订阅)的对象范围、成员来源、参数和时点。改绑、撤权或重连后，按快照或动态范围契约检查迟到数据和后续推送。
- 比对[声明与执行](../../jetlinks-boundary/references/business-capability-rules.md)，查发现或查询是否触发业务动作，执行时是否按实际目标授权。通用消费者按类型或字段名猜语义时，换一个同契约来源验证，区分来源缺少声明和消费方绕过声明。

指出目标版本下偏离的契约、触发后果和修正层次。保留业务自有事实、只读投影和必要适配，不因缺少本体依赖或内部数据未公开就判错。

## 查询、搜索、树和报表

- 沿请求条件 / 数据权限 → 查询编译 → 数据范围 → 排序分页 → 装配 / 汇总 → 展示追踪。核实“查哪些对象、count 算什么、是否展开子级、权限作用在哪里”，再看 SQL 和性能。
- 重点反例：先分页再过滤、关联后重复计数、嵌套 OR 放宽权限、不返回分页结构就默认全量、未知 / 未开启展示为 0、为每行摘要再查巨大历史。聚合与列表允许不同粒度，但差异要符合各自明确契约。
- 代码锚点：`device-manager` 的 `DeviceInstanceController.export(productId, ...)` 在同一路径组合权限、产品范围、配置及标签的分批装配；`notify-manager` 的 `SystemBulletinService` 与订阅端共同消费维度 / 投递语义。不能仅验证单个 repository 方法返回正确行。
- 规则 owner：[高级查询](../../jetlinks-crud/references/advanced-crud-rules.md)、[Query DSL](../../jetlinks-crud/references/query-dsl-rules.md)、[AssetsHolder](../../jetlinks-assets-permission/SKILL.md)。

## 写入、删除、导入与批量处置

- 沿输入 / 差异 → 业务不变量 → 实际写入 → 关联 / 投影 → 批次结果检查。确定整批事务、分批提交或逐项结果，识别已提交副作用，再决定能否重放。
- 重点反例：全量校验阻止无关 PATCH、删主记录却遗漏关联、批量失败后单条回退重复执行前次成功项、将局部失败显示为整批成功、取消后假称已回滚所有批次。
- 代码锚点：`jetlinks-components/io-component/.../ImportHelper.executeImport` 可按配置从 batch handler 回退到单条；这表明应用必须核实 handler 的事务与幂等契约，不是证明 fallback 本身有错。独立导出入口仍需追到权限和字段范围。
- 规则 owner：[校验范围](../../jetlinks-crud/references/common-crud-rules.md#校验范围与变化语义)、[批量与文件](../../jetlinks-crud/references/advanced-crud-rules.md#导入导出与批量失败)。

## 状态迁移和可重放动作

- 沿业务动作追到实际保存入口，核实已声明的前态和返回值语义。普通编辑不套用带版本、回执与投影的完整流程。
- 发生[保存冲突](../../jetlinks-crud/references/common-crud-rules.md#保存冲突)时，先看是否已由框架正确处理。结合写入契约判断零行更新，不一律解释成冲突或成功。只在承诺重放安全时检查请求身份、返回结果和副作用。
- 规则 owner：[状态与重复请求](../../jetlinks-crud/references/common-crud-rules.md#状态流转与重复请求)、[调用恢复](../../jetlinks-boundary/references/cross-service-call-rules.md#结果失败与恢复)。

## 跨服务命令、第三方适配与回调

- 沿调用方身份 → 能力发现 / 路由 → 提供方授权 → 真正副作用 → 响应解释 / 恢复检查。核实超时发生时结果是失败还是未知，谁能查询回执、谁拥有重试。
- 重点反例：exists 当授权、optional empty 当执行成功、合法业务 empty 当不支持、发送后换节点重试造成重复副作用、消息中一个 actor 字段就被提升为可信身份。内部本地 SPI 与跨服务调用也不能混为一谈。
- 代码锚点：`jetlinks-components/common-component/.../CommandContextSerializeSupport` 是上下文查找与 RPC 执行交接处；`jetlinks-payment` 的 `PaymentNotifyService.doNotify / executeNotifyBatch` 涉及命令 / HTTP 结果、重试队列与通知状态。读到重试代码还需追踪待办如何入队、出队、受理与恢复。
- 规则 owner：[平台边界](../../jetlinks-boundary/references/application-platform-rules.md)、[命令调用](../../jetlinks-boundary/references/cross-service-call-rules.md)、[授权](../../jetlinks-assets-permission/SKILL.md)。

## 事件、通知与可靠投递

- 沿状态提交 → 事件产生 → 持久受理 / 派发 → 处理 / ACK → 重试和幂等检查。区分本地原子性、事件时机和崩溃后可靠性。
- 重点反例：本地必须一致的关联清理被移到事务外、发了提交后事件就声称不会丢、受理回执被当业务完成、按时间窗去重误吞不同告警、无消费者还强行安装异步追踪链。
- 代码锚点：`jetlinks-workflow` 的 `WorkflowInboxDeliveryProvider.create` 返回持久受理结果，实际执行由流程侧继续；`WorkflowTransitions` 负责状态 / 历史和提交后唤醒，外部调用不放在该写事务。它们说明“成功”存在不同阶段，不要求所有事件都采用可靠投递。
- 规则 owner：[提交、投递与恢复](../../jetlinks-events/references/event-driven-rules.md#提交投递与恢复)。

## 历史加实时、告警订阅与重连

- 沿授权与 Topic → 建订阅 / 读历史 / 快照 → 交接 → 增量更新 → 断线 / 撤权 / 取消检查。识别流是最新状态、可靠事件还是历史记录，决定合并与背压。
- 重点反例：历史查询和实时订阅之间漏数据、旧快照覆盖新值、所有流统一丢旧值、多个 Provider 各自刷新认证、无匹配维度退回全量订阅、重连自动重做有副作用动作。
- 代码锚点：`things-component/.../MetricResultStream.watch / merge` 组合历史、初始值和更新并发出 ready；`rule-engine-manager/.../AlarmSubscriptionProvider.subscribe` 基于请求认证选择资产 / 维度路径并去重。审查交接与去重的业务含义，不照抄某个操作符形状。
- 规则 owner：[连续流](../../jetlinks-events/references/realtime-subscription-rules.md#连续流的语义与生命周期)、[响应式事务与并发](../../jetlinks-reactive/SKILL.md)。

## 规则、指标、流程、调度与热更新

- 沿定义 / 配置 → 校验与编译 → 发布版本 → 运行实例 → 输入输出 → 停用 / 替换检查。核实执行身份、运行版本和何时真正生效，沿错误路径看新旧实例如何协调。
- 重点反例：每条数据重新解析 / 查配置、保存了但启动失败仍显示运行中、同一配置锁住所有设备、停用没有释放任务、旧执行回调覆盖新实例、规则内查库丢失授权上下文。
- 代码锚点：`rule-engine-manager/SceneService.enable / disabled / handleSceneSaved / handleEvent` 跨持久状态和运行引擎；`collector-manager` 的点位解析历史评审要求按定义预编译和复用。数据库状态正确不能单独证明运行状态正确。
- 规则 owner：[事件生命周期](../../jetlinks-events/SKILL.md)、[热路径与运行状态](../../jetlinks-conventions/references/runtime-state-rules.md)。

## 缓存、资源、历史与运维

- 沿事实来源 → 派生 key / 版本 → 并发读写 / 失效 → 容量 → 重配 / 关闭 / 恢复检查。区分可重建缓存、可靠待办和业务审计；检查内部诊断是否反过来改变业务结果。
- 重点反例：重复最新值存储、共享可变值串请求、迟到旧值覆盖最新、TTL 有而容量无界、页面卸载关闭共享连接、每次读都新增历史快照、用日志代替可靠回执，或为一列无用次数扫描全部历史。
- 代码锚点：`things-component` 的 `ScopedMetricLatestCache`、`InMemoryMetricLatestCache` 涉及作用域、键映射、容量和旧值判断；`WorkflowTransitions` 同事务记录精简业务历史，不能因减少留痕删除必要审计。
- 规则 owner：[运行状态与留痕](../../jetlinks-conventions/references/runtime-state-rules.md)、[追踪](../../jetlinks-conventions/references/tracing.md)、[MBean](../../jetlinks-conventions/references/mbean-observability.md)。

## 元数据、序列化、扩展与装配

- 沿声明 / schema → 解析 / 映射 → 跨服务传输 → 查询 / 写入 → UI 或插件消费检查。核实公开结构与运行能力不同，字段类型、嵌套、单位、枚举、null 和目标版本贯通。
- 重点反例：JSON 互转损失精度和类型、隐式转换配置改变用户含义、元数据发现就当远端可写、接口存在但遗漏新分页签名、全局缓存冻结某个用户的语言、扩展能力实际未装配。
- 代码锚点：声明式扩展的 `TableExtensionSupport / EntityExtensionRuntime` 在声明表、查询、装配和元数据间协调；`device-manager/DeviceMetricConfigMapper` 表明配置规范化属于明确数据契约，不能无依据自动更改配置含义。协议编解码进一步沿 [protocol](../../jetlinks-protocol/SKILL.md) 追上下行及应答关联。
- 规则 owner：[数据契约](../../jetlinks-conventions/references/responsibility-and-generality-rules.md#数据契约与配置)、[平台扩展版本](../../jetlinks-boundary/references/application-platform-rules.md#标准实体字段扩展)。

## 前端任务与异步状态

- 沿用户任务 → 当前对象 / 草稿 → 请求 / 订阅 → 后端提交结果 → 回显 / 修正检查。除了布局，还要确认选择有实际作用、失败可恢复、状态不串对象、交互沿平台组件契约。
- 组件 / 交互变化沿实际宿主 → 公开契约与必要装配 → 具体编辑 / 选择实现 → 结果反显取证。核对公共外壳内是否又手写已有能力、原位切换是否挤动邻居、图文候选与收起标签是否沿统一层级、真实 label / value 与语义元数据是否保留；不以 import 或统一颜色替代实际复用。
- 公共默认值、尺寸或浮层变化同时核对受影响旧消费者；同一补救配置遍布业务页时回公共 owner 判断。正常 slot、本地布局和独立业务语义仍可保留，按 [取证方法](review-method.md#组件复用与特调的取证) 区分，不将相似外观当成强制抽象依据。
- 交互反例包括旧请求回写新对象、联动配置拆成多个不完整提交、取消也触发保存、卸载后 debounce 继续回写、已有组件 tooltip / 权限再包一套、空值 / 失败被显示为正常 0。
- 代码锚点：`jetlinks-web-core` 的 `useInlineEditField.commit / blur / cancel` 使用 generation 和宿主提交契约；`useRequest` 与 `useWebSocket` 则应沿各自调用方核实重叠请求、重复订阅和清理，不能只看到 loading 或 onUnmounted 就认为生命周期闭环。
- 规则 owner：[web](../../jetlinks-web/SKILL.md)、[页面结构与装配规范](../../jetlinks-web/references/core-capability-docs.md#页面结构与装配规范)、[异步结果与持续交互](../../jetlinks-web/references/state-management-rules.md#异步结果与持续交互)、[样式与状态反馈](../../jetlinks-web/references/quality-and-type-rules.md#样式与状态反馈)。

改动涉及页面结构、列表工具栏、表格结果区、新增/编辑弹层、详情页或交互变化时，先按[页面结构与装配规范](../../jetlinks-web/references/core-capability-docs.md#页面结构与装配规范)定位当前版本的标准页面规范，并同步核对本次改动触及或直接唤起的关联弹窗、抽屉与详情子视图的实际装配与可见后果：包括外层是否重复套壳或出现双返回/双滚动、工具栏槽位可见性（如未停靠时辅助动作是否误入仅停靠插槽）与主按钮唯一性、表格模式/分页口径/操作列收纳、是否重复覆写壳层已托管样式；录入弹窗是否具备防误关、回填失败重试、校验前上锁、会话代次隔离以及是否避免拿列表摘要或旧快照误覆盖弹窗外独立维护字段；详情页是否避免用禁用输入框拼只读展示、切对象 `:id` 是否彻底重置状态与清理订阅、404/加载失败是否具备恢复入口、各子页签是否避免重复拉取整份主详情以及未保存切换是否有保护。按明确契约、触发场景与用户可见后果判级，避免因省略无业务用途的可选区域或合理业务变体误报。

改动涉及样式或 UI 文件时，对照当前仓 CSS 规范、Token 事实源与宿主约定抽核工程合规性（不要求对无关存量全量治理）：检查是否存在未定义 `var(--*)`、新增已标注废弃的旧 Token 别名或硬编码主题色、缺失 `scoped`/约定预处理器、误用宿主未启用或已移除的工具类、压缩成不可读单行的 CSS、大范围 `:deep()` 或无依据 `!important`、低于可读下限的字号、魔法 `z-index`、无差别 `transition: all`、未锁尺寸导致塌陷的 `contain: size`、嵌套滚动缺少 `overscroll-behavior: contain` 以及死样式。

按改动触及的风险选取运行时反例，局部样式调整无需逐项排查。

| 风险 | 如何构造反例 |
| --- | --- |
| 同 ID ≠ 同宿主会话 | 切换到另一项目的同 ID 对象、让独立页与嵌入页共存，或交接两个 Store 实例。旧宿主失去写权后再卸载，是否仍能改写或清空新会话的共享状态？ |
| 同身份 ≠ 同操作代次 | 同一对象并发刷新与写入，慢读晚于快写返回时是否覆盖写入结果？新请求尚未结束时，旧请求的 `finally` 是否清掉新 `loading`？ |
| 传输成功 ≠ 业务成功 | HTTP 200 但 `success: false` 是否仍提示成功？按字段契约核对 `0`、`false`、`''` 的含义，检查异常分页或缺失字段是否被当成合法空态。 |
| KeepAlive 停用残留 | 隐藏挂载是否误发请求？`deactivated` 后 Teleport 浮层是否残留，WebSocket、Observer、定时器或重型第三方实例的回调是否仍能写状态、弹窗或改路由？`activated` 时是否漏同步？ |
| 状态写入者漂移 | 子组件是否直接改 props，模块级可变单例是否串会话？让实时推送先到，再返回首屏快照，检查旧值能否覆盖新值。 |
| 测试失真 | 真实挂载组件并重现原故障时，断言能否捕获错误？核对是否仅用正则匹配源码，或靠删除、削弱原断言使测试通过。 |

高风险改动涉及异步代次、资源释放或兼容逻辑时，抽查相关注释所述的状态写入者、代次变量与释放入口是否与实际代码一致，无需全仓扫描注释。

## 安装、迁移与版本演进

- 沿首次安装、用户已修改数据、升级 / 回滚和外部调用方分析。区分平台能力注册、业务选装数据、持久化迁移与未发布 PR 的中间实现。
- 重点反例：平台启动创建特定客户模板、升级重置用户设置、字段删除未迁移、未发布别名保留多条分支、用旧文档 / 测试绕过当前行为验证。不能为少写代码删除已发布数据和兼容义务。
- 规则 owner：[初始化与通用性](../../jetlinks-conventions/references/responsibility-and-generality-rules.md)、[发布与验证](../../jetlinks-delivery/SKILL.md)。
