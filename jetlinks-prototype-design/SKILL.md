---
name: jetlinks-prototype-design
description: 仅在 JetLinks 前端新建页面、原型规划、参考原型设计、页面信息架构或交互方案设计时触发（用户说“参考原型 xxx 进行设计”或“设计 xxx 页面”即可激活）；日常修 Bug、存量页面微调、纯逻辑实现和代码审查不触发。
---

# JetLinks Prototype Design

- **定位与开发门禁**。负责新页面或参考原型改造的产品规划、UE 交互与高保真可预览原型设计；通用工程实现、包边界、状态、目录命名与组件复用归 [jetlinks-web](../jetlinks-web/SKILL.md)，审查归 [jetlinks-review](../jetlinks-review/SKILL.md)，不重复抄写。**硬门禁：原型未经用户预览并明确确认前，严禁写入正式业务代码、路由或触发构建任务。**
- **动笔前必读**。先完整审阅用户提供的参考原型/需求材料（若有），再按[设计规范与样式事实源](../jetlinks-web/references/core-capability-docs.md#设计规范与样式事实源)与[页面结构与装配规范](../jetlinks-web/references/core-capability-docs.md#页面结构与装配规范)读取当前工作区视觉规范（优先 `jetlinks-web-core/docs/design/DESIGN.md`，暂无回退宿主 `DESIGN.md` + `.impeccable/design.json` 仅核 Token）、标准页面规范（如 `jetlinks-web-core/docs/design/标准页面规范.md`，旧分支缺失时按当前仓事实回退）、`jetlinks-web-core/src/components/README.md` 与当前宿主/模块 `AGENTS.md`，并在方案中列出实际命中的事实源路径。借鉴参考原型的业务流程与信息层级，视觉语言、布局骨架与组件选型一律服从当前工作区 core 与宿主设计规范。
- **自动编排「产品 → UE → UI」三阶段原型流程（禁静默安装）**。按序只读核对当前会话或本机已安装的协同技能（严禁静默联网安装，缺失仅提示并按内置步骤直接推进；外部建议一律服从当前 core 与宿主设计规范）：
  1. **产品阶段**：自动联动已安装的产品/需求技能（如 `pm-skills-navigator`、`prd-development`、`problem-framing-canvas`、`jobs-to-be-done`、`user-story-mapping`、`brainstorming`），收敛产品目标、用户角色权限、核心任务路径、异常/空态/无权限边界；仅当缺少的决策会实质改变业务或主路径时先向用户澄清。
  2. **UE 交互阶段**：自动联动已安装的 UE/交互技能（如 `impeccable`、`emil-design-eng`、`ui-ux-pro-max`），先按当前版本标准页面规范明确页面分型（如默认单栏标准分页、高频范围切换双栏、增量浏览、标准通栏独立详情页或轻量抽屉详情）、主操作层级、数据呈现方式与编辑容器（原位 / 分区整体保存 / 分档弹窗 / 抽屉 / 独立页），再完成信息架构、操作减噪、全状态交互（Loading / Error / Empty / 404 恢复 / Disabled / 保存锁 / 取消恢复）及已有公共组件复用选型（说明未复用理由，非通用自研先留当前业务模块；不机械套入无业务用途的筛选、上传、侧栏或禁用表单只读页）。
  3. **UI 视觉与可预览原型阶段**：自动联动已安装的 UI/走查技能（如 `ui-ux-pro-max`、`frontend-design`、`impeccable`、`web-design-guidelines`），严格按命中的 core/宿主视觉与标准页面规范产出**可直接给用户预览的原型**（宿主支持内联 HTML 预览/渲染时直接呈现；否则生成独立可打开的仓外 HTML 原型文件并给出路径，不得污染仓库目录），同步覆盖多语言、宿主声明的视口范围（含最小兼容宽度与 2K/4K 等高分宽屏，不强做宿主未要求的移动端布局）与无障碍要点。
- **用户预览与确认闭环**。将可预览原型连同「命中的设计/页面事实源、所选页面分型与编辑容器、公共组件复用清单、合理业务差异、主要异常状态与待拍板项」发给用户预览，**显式暂停并等待用户反馈**；向用户说明待拍板项时用业务语言给出默认推荐与破例风险，不拿前端实现术语诱导盲目同意；按意见迭代修改原型，直到用户明确确认定稿。
- **确认后转入任务拆解与开发**。收到用户确认后，先按 [agent-orchestration](../agent-orchestration/SKILL.md) 评估任务量（大任务按执行器上下文预算拆分为父任务管理的独占写集子任务并冻结契约），再交由 [jetlinks-web](../jetlinks-web/SKILL.md) 实施正式代码与验收。
