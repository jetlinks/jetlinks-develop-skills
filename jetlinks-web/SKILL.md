---
name: jetlinks-web
description: 设计、实现或调整 JetLinks Vue3 页面与交互。先核验并复用平台组件和已确认交互，再处理业务差异；局部修改沿现有契约。
---

# JetLinks Web

负责前端任务闭环、信息表达、组件职责及状态。已定位的文案、prop 或样式调整直接修改，不为局部工作重做页面设计。

**默认继承平台设计**：复用同时包含组件、交互和呈现契约。普通的“增加字段编辑 / 下拉选择”等请求，直接沿既有原位编辑、图文候选及主次层级实施，不等用户再次提出；仅在任务语义、提交范围或明确的新要求不适用时调整。引用同一个组件库但重新手写其已有交互或选项排版，不算完成复用。

## 工作方式

1. 保留最新范围、已确认交互及明确不动的区域。从真实路由 / 注册入口定位宿主和组件 owner；同名设备、网关或扩展页不推定共用实现。已有锚点直接复用，不重新全域检索。
2. **写交互代码前确定复用落点**：按下表读取本次涉及的契约，核验目标版本的公开导出及适用用法；没有现成用法时，按公开契约和最小验证继续，不停在找样例。既有能力能完成时直接配置 / 组合，不先手写一版再统一。缺口按 [复用规则](references/capability-reuse-rules.md) 区分；只有实际契约差异才能支持自建交互。局部 prop、文案或样式调整沿已核验事实处理，无需另做选型报告。
3. 新页面或主路径变化读 [页面设计](references/web-development-rules.md)，从业务任务补充内容与动作；未要求改变的平台交互沿下表。用户已确认的选择不因换页面、参考外部案例或压缩上下文而重开；用户要求重设或真实契约发生冲突时，只重开受影响部分。仅对仍影响业务含义、提交范围或主要路径的缺失事实询问。
4. 沿用 Vue 3 SFC、`script setup lang="ts"`、组件库和样式 token；阶段末按 [质量验证](references/quality-and-type-rules.md#验证) 集中核对累计变化。验证实际进入编辑、完成、取消及受影响布局，正确 import 和通过构建不能代替交互验收。

## 本次涉及即先读

| 涉及的交互 | 契约入口 |
| --- | --- |
| 维护已有资料、标签或多语言 | 默认就近原位编辑，保持阅读占位，越界沿公共展开能力悬浮；按语义选 InputEditable / Editable / I18nTextEditable / InlineEditForm，保留实际提交范围。见 [公共编辑能力](references/component-reuse-patterns.md#公共编辑能力与提交边界) |
| 下拉、选择器或菜单候选 | 有图文语义时默认 SelectOption：语义 icon + 主名称 + 可读的次级说明，收起后保留紧凑当前值；不编造装饰图标或重复说明。宿主与边界见 [动作与选择](references/action-and-selection-rules.md#触发入口与候选内容) |
| 搜索、状态筛选、批量操作与工具栏 | [同类场景的默认组合](references/component-reuse-patterns.md#同类场景的默认组合)；条件交互同时读 [筛选规则](references/condition-filter-rules.md) |
| 页签、详情摘要、分区、边框或自适应 | [默认组合](references/component-reuse-patterns.md#同类场景的默认组合) 及对应布局小节 |
| 列表滚动、异步详情与数量 | [内容区滚动](references/component-reuse-patterns.md#内容区滚动)、[局部加载](references/state-management-rules.md#列表与局部加载流程) |
| 同一交互 / 布局反复纠偏，或修一处又破坏另一处 | [先收敛设计依据](references/web-development-rules.md#反复修补时先收敛设计)，再继续改动 |

这些是实现前的选择依据，不等用户指出跳动、挤占或风格不一致后再补读。用一两句记录本次组件落点或真实缺口即可；不额外要求用户确认，不为小改制造计划、清单或文档。

跨页面共享契约、前后端状态链路或公共能力替换发生实质变化时，集成收尾按 [任务整体审查](../jetlinks-review/references/review-method.md#任务整体审查) 核对累计结果与受影响消费者；局部文案、prop 或样式调整沿当前范围验证。

## 按需细则

| 当前动作 | 读取 |
| --- | --- |
| 核实组件 API / 导出 | [组件事实源](references/component-source-rules.md)；core 能力不明再查 [分类文档](references/core-capability-docs.md) |
| 菜单 / 分区语义未明，内容平铺或说明感过强 | [业务语义、界面表达与密度](references/semantic-ui-design-rules.md) |
| 卡片内容缺少业务重心，或需选择卡片／详情列表 | [按任务建立信息重心](references/semantic-ui-design-rules.md#按任务建立信息重心)；选型依据见 [设计文献](references/interaction-design-foundations.md) |
| 按钮语义、强调层级或选择宿主不明 | [动作与选择](references/action-and-selection-rules.md) |
| 设计器、联动配置、公式 / 规则编辑或交互分散 | [连续交互](references/task-interaction-rules.md)；整体体验的依据缺口再查 [设计依据](references/interaction-design-foundations.md) |
| 后端 EnumDict / I18nEnumDict | [枚举渲染](references/enum-rendering-rules.md) |
| 状态归属、重叠请求或生命周期 | [状态管理](references/state-management-rules.md) |
| 业务页面增加告警、公式 / 指标计算或通知配置 | [平台能力复用](../jetlinks-boundary/references/platform-capability-reuse-rules.md)：先核验配置 / 管理契约与公开组件，不另造整套平台管理功能 |
| 新增 / 修改录入字段、校验、类型、注释或视觉质量 | [质量规则](references/quality-and-type-rules.md) |
| 新目录 / 模块，或仪表盘注册 | [目录落点](references/directory-structure-rules.md) 或 [Dashboard](references/dashboard-component-rules.md) |
| 统计 / 图表区块，或借鉴外部案例 | [区块准入](references/block-admission-rules.md) 或 [案例边界](references/business-ui-example-rules.md)；找真实样例再读 [定位](references/example-locations.md) |

## 关键边界

- `@jetlinks-web/components` 是基础层，`@jetlinks-web-core/components` 是项目层；实际导出证明可用性，一层文档不能证明另一层。优先既有 props、slots、schema 和项目封装，不复制控件或深导入其他业务模块私有实现。
- 按业务任务组织导航与信息重心，既有组件及 token 提供视觉基线。用业务内容、布局、标签和交互状态表达含义，说明只补必要差异与后果；阅读、录入与业务动作分清，信息页选择优先轻量表达，保留必要名称、选择能力和提交语义。
- 展示组件不暗含 API、全局状态写入或业务编排；按职责拆分，不按行数 / 文件数强拆。通用组件缺陷须 [回 owner 修复并提交 PR](../jetlinks-conventions/references/root-cause-and-no-hack-rules.md#通用组件缺陷的闭环)，不能用业务包装或页面特调绕过。
- 组合条件搜索优先复用现有 ConditionFilter 及编码链；固定筛选与旧页改动按 [筛选选型](references/condition-filter-rules.md#选型与条件-owner) 判断。枚举展示用 `text`，提交与比较用 `value`。i18n、权限、路由与设计 token 沿用平台机制。
- 原型说明、TODO、开发过程和无关内部标识不进入成品 UI；图表和数字有真实来源及用户用途。

说明实际变化、关键决定与验证；局部修改可一两句交付。更细入口见 [索引](references/index.md)，无需依次阅读。
