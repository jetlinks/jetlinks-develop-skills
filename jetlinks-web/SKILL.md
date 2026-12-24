---
name: jetlinks-web
description: 设计、实现或调整 JetLinks Vue3 页面与交互。先核验并复用平台组件和已确认交互，再处理业务差异；局部修改沿现有契约。
---

# JetLinks Web

从实际路由或注册入口确认宿主，保留已确认的交互、提交范围和明确不改的区域。同名页面不能推定共用实现。

- **局部修改**。已有组件和契约明确时，文案或 prop 直接沿用现有写法，验证变化即可。
- **新页面或交互变化**。新建页面、规划原型、调整列表工具栏/结果区/编辑容器或修改 UI/UE 样式前，先按[设计规范与样式事实源](references/core-capability-docs.md#设计规范与样式事实源)与[页面结构与装配规范](references/core-capability-docs.md#页面结构与装配规范)读取当前版本视觉文档、标准页面规范与组件矩阵。新页面原型规划由 `jetlinks-prototype-design` 协同，存量页专项 UI/UE 走查由 `jetlinks-ui-ue-optimization` 协同。
  从用户要完成的任务确定对象、动作与反馈。布局未定时查[页面分型](references/page-pattern-decision-rules.md)，主路径变化看[页面设计](references/web-development-rules.md#从任务确定结构)。实现仅补业务差异，不得把参考页面的历史 CSS 别名、壳层重复覆写或无关专属字段带入新代码。只澄清仍影响业务含义、保存范围或主要路径的问题；纯前端实现细节按规范自行落实，确需用户拍板时用业务后果、默认推荐与破例风险说明，严禁拿前端术语包装绕过公共组件、权限、接口口径或跨模块边界。
- **能力缺口**。先核实目标版本[公开导出和用法](references/component-source-rules.md)。优先 props、slots、schema 和项目封装。缺少样例时根据公开契约做最小验证。按[选型与扩展](references/capability-reuse-rules.md#选型与扩展)判断业务差异，通用缺陷回[所属组件修复](../jetlinks-conventions/references/root-cause-and-no-hack-rules.md#通用组件缺陷的闭环)，按授权交付。

## 按改动选择契约

复用组件时一并沿用其交互与呈现。只查影响当前选择的章节，已确认方案仅在需求或契约冲突时重开相关部分。

| 变化 | 默认做法与细则 |
| --- | --- |
| 维护资料、标签或多语言 | 保留阅读占位，默认就近原位编辑，越界用公共悬浮展开。按[提交范围](references/component-reuse-patterns.md#公共编辑能力与提交边界)选 InputEditable、Editable、I18nTextEditable 或 InlineEditForm |
| 下拉、菜单和动作 | 图文候选优先 SelectOption，展示语义图标、主名称与有用说明，收起后保留紧凑当前值。无真实信息不补装饰。见[候选与宿主](references/action-and-selection-rules.md#触发入口与候选内容) |
| 搜索、筛选或批量操作 | 组合条件复用 ConditionFilter 及编码链，固定筛选和旧页按[筛选选型](references/condition-filter-rules.md#选型与条件-owner)处理 |
| 详情、页签、分区或自适应 | 按业务组织[信息重心](references/semantic-ui-design-rules.md#按任务建立信息重心)，复用[布局组合](references/component-reuse-patterns.md#同类场景的默认组合)。[图表和摘要](references/block-admission-rules.md)要有真实来源和用途 |
| 滚动、请求或数量 | [内容区滚动](references/component-reuse-patterns.md#内容区滚动) · [列表与局部加载](references/state-management-rules.md#列表与局部加载流程) · [竞态与清理](references/state-management-rules.md#异步结果与持续交互) |
| 表单、枚举和类型 | 对照[数据契约](references/quality-and-type-rules.md#类型与数据契约)。[枚举](references/enum-rendering-rules.md)展示 `text`，比较和提交用 `value` |
| 设计器、规则或平台配置 | [保持编辑连续](references/task-interaction-rules.md#保留任务联系)。复用[告警与通知](../jetlinks-boundary/references/platform-capability-reuse-rules.md#告警与通知)或[公式](../jetlinks-boundary/references/platform-capability-reuse-rules.md#可配置公式的统一支持)的公开配置能力 |
| 反复修补或改一处破坏另一处 | [核实共同设计依据](references/web-development-rules.md#反复修补时先收敛设计) |

## 实现与验证

- 沿用 Vue 3 SFC、`script setup lang="ts"`、现有样式 token、国际化、权限和路由。按目标版本的[包边界](references/component-source-rules.md#按层定位)导入，已迁能力只用 `@jetlinks-web-core/*` 公开导出，未迁移时逐包核验解析路径与导出。不复制控件或深导入业务私有实现。
- 展示组件不隐式请求 API、写全局状态或编排业务。按职责拆分。成品界面用业务内容和状态表达含义，去掉开发说明、TODO 和无关内部标识。
- 阶段末按[质量验证](references/quality-and-type-rules.md#验证)及当前版本标准页面规范的适用验收条目检查受影响的进入、完成、取消及布局。共享契约、前后端状态链路或公共能力替换有实质变化时，再[检查累计结果与消费者](../jetlinks-review/references/review-method.md#任务整体审查)。说明实际变化、决定与未验证范围。

仅在需要目录、注册、样例或维护资料时查[专项索引](references/index.md)。
