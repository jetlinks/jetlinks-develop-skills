# JetLinks 路由补充索引

日常入口是 [jetlinks-router](../SKILL.md)。本文件保留常见场景的最小组合与规则归属，供路由不明确时查阅；不复制各技能的执行流程，也不要求新任务先读本文件。

## 选择方法

围绕当前 decision question 和下一动作选择技能。新请求给出精确 symbol / changed path 时直接定位；只有实际发生压缩、暂停恢复或交接，才走 task-continuity 的 continuation fast path。已有正确路线和有效锚点时继续执行。

| 场景 | 当前需要的组合 | 后续边界出现时才补充 |
| --- | --- | --- |
| 已知实体字段按既有契约贯通 DTO 与 Controller | CRUD | 新增权限边界才加 assets-permission；跨层本身不触发复杂求解 |
| 查询结果受资产权限控制 | CRUD + assets-permission | 自定义跨边界调用出现时加 boundary |
| 应用引入平台依赖、扩展标准实体字段或建模对象关系 | boundary 的应用 / 平台规则及对象建模细则 | CRUD、数据权限与迁移按实际动作补充；不等待审查再检查依赖 |
| 业务需要告警、公式 / 指标计算、通知等已有平台能力 | boundary 的平台能力复用规则 | 2.21 起业务指标优先统一指标，配置公式复用 MathLive / 结构化表达式；只在机制变化时补 CRUD / events / reactive，普通函数不强制引入平台引擎 |
| 审查代码 / PR / 方案的业务结果、安全、状态 / 资源生命周期与复杂度 | review | 沿实际链路读取开发规则 owner；审查不自动授权修复，也不局限于固定问题类型 |
| 生命周期变动产生领域副作用 | events | Mono / Flux 链路需要处理时加 reactive |
| 协议报文已有明确样例和目标字段 | protocol | 竞争根因或语义未决时由 systematic-solving 判定准入 |
| 查找 Command 的生产者与消费者 | code-navigation + JetLinks 导航扩展 | 改写交互方式时加 boundary |
| 已定位页面的一处文案 / prop / 局部样式 | web 的局部改动路径 | 仅加载实际改变的 copy、类型或组件契约规则；涉及视觉或样式调整时同步读取设计事实源与组件矩阵 |
| 新页面规划、参考原型设计或可预览原型交互方案 | prototype-design | 按产品→UE→UI 产出可预览原型；须等用户确认后再按 agent-orchestration / web 拆解开发 |
| 既有页面走查、专项 UI/UE 诊断、视觉对齐或可用性优化 | ui-ue-optimization | 纯走查默认只读出报告；涉及改造时补充 web，不破坏既有业务契约 |
| 新页面实现或主交互承载变化 | web 的页面设计路径 | 有后端接口变化再加入其 owner |
| 长任务恢复或阶段状态可能过期 | task-continuity | Git / Trellis 适配确有需要时读恢复映射 |
| 多个已冻结契约、独立可验收的切片 | agent-orchestration | 由它选择实际协作模式、模型能力与验收 |
| 多种根因或修复反复失败 | systematic-solving | 准入后按实际链路加入领域技能 |

## 规则归属

- 复杂求解准入、语义分叉与证据预算：[systematic-solving](../../systematic-solving/SKILL.md)。
- 委派权限、总控职责、写集与结果接纳：[agent-orchestration](../../agent-orchestration/SKILL.md)。
- 原目标、持续约束、下一动作、恢复身份和证据有效性：[task-continuity](../../task-continuity/SKILL.md)。
- 检索能力选择、代码关系强度、目标语言和局部图范围：[code-navigation](../../code-navigation/SKILL.md)；JetLinks 关系见 [导航扩展](code-navigation-jetlinks-rules.md)。
- 后端任务契约、已有授权复用、按风险选测试：[后端设计与测试规则](backend-design-test-driven-rules.md)。
- 权威文档与临时运行态的落点：[制品归属](document-placement-rules.md)。
- 编码约定、兼容性、注释、i18n、追踪与运维：[conventions](../../jetlinks-conventions/SKILL.md)。
- 审查取证、合理反例与发现表达：[review](../../jetlinks-review/SKILL.md)；具体开发约束仍由各领域技能拥有。
- 前端页面分型、组件和质量：[web](../../jetlinks-web/SKILL.md)；新页面原型规划归 [prototype-design](../../jetlinks-prototype-design/SKILL.md)，存量页专项 UI/UE 优化归 [ui-ue-optimization](../../jetlinks-ui-ue-optimization/SKILL.md)。
- 分支、中文 Conventional Commit 与 PR：[delivery](../../jetlinks-delivery/SKILL.md)。

用户要求分析时交付可支撑当前决策的事实与未决项；要求实现时沿已明确目标推进到可验证结果。对状态询问简短作答后回到主线；不要因新一轮对话重新提问已解决的问题。

路由评测使用 `user_confirmation_required` 和 `unique_next` 等字段，定义与用例见 [evaluation-cases](evaluation-cases.md)。字段是工具接口，不是普通回答的固定模板。
