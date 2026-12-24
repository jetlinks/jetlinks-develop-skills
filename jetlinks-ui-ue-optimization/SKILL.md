---
name: jetlinks-ui-ue-optimization
description: 仅在 JetLinks 前端对既有页面进行页面走查、UI/UE 优化、视觉对齐、可用性改进或交互诊断时触发（用户直接说“走查某页面”即可激活）；新建页面原型与纯逻辑修复不触发，不替代纯代码审查（走查时可联用 jetlinks-review）。
---

# JetLinks UI/UE Optimization

- **定位与只读默认**。负责既有页面的走查、UE 诊断、操作减噪、状态补全与视觉一致性对齐；通用工程实现与复用规则归 [jetlinks-web](../jetlinks-web/SKILL.md)，高危运行时与链路审查可联用 [jetlinks-review](../jetlinks-review/SKILL.md)，本技能不重复抄写。用户仅要求“走查”且未授权修改时，**默认严格只读**（不改文件、不执行构建或 Git 写操作），先出报告待确认再修复。
- **动手前必读**。先读目标页面源码及直接关联文件，再按[设计规范与样式事实源](../jetlinks-web/references/core-capability-docs.md#设计规范与样式事实源)与[页面结构与装配规范](../jetlinks-web/references/core-capability-docs.md#页面结构与装配规范)读取当前工作区视觉规范（优先 `jetlinks-web-core/docs/design/DESIGN.md`，暂无回退宿主 `DESIGN.md` + `.impeccable/design.json` 仅核 Token）、标准页面规范（如 `jetlinks-web-core/docs/design/标准页面规范.md`）、本仓 CSS 规范与 Token 事实源（如 `jetlinks-web-core/docs/css规范.md`、`src/style-token-migration.md`、`src/styles/tokens-*.css`）、`jetlinks-web-core/src/components/README.md` 与当前宿主/模块 `AGENTS.md`，并在报告中列出实际命中的事实源路径。
- **既有契约守卫**。任何优化建议与改造均不得破坏既有路由、URL 参数、注册键、跨模块 props/emits/expose、请求语义与权限边界；优先用当前版本公共组件替换陈旧手写控件。
- **外部设计 Skill 协同**。需要联动 `impeccable`、`emil-design-eng`、`ui-ux-pro-max`、`frontend-design`、`web-design-guidelines` 等时，仅只读核对当前会话或本机 skills 目录是否已安装，严禁静默联网安装；缺失时提示用户可自行安装并继续，外部建议一律服从当前工作区 core 与宿主设计规范。
- **默认走查维度（按实际触及范围）**：
  1. **状态与运行态**：Loading 骨架、Error 可重试、Empty（区分无数据与筛选无结果）、Disabled、保存锁、取消/草稿恢复、`<KeepAlive>` 停用残留与异步竞态；
  2. **页面分型、布局结构与信息层级**：先识别页面所属类型（如单栏标准分页、双栏范围树、增量浏览、详情或弹层表单），再对照命中的标准页面规范核查壳层套壳与单滚动容器、返回与页头唯一性、工具栏槽位可见性与主按钮唯一性、表格模式/分页/操作列收纳、编辑容器与弹窗结构/提交护栏，明确区分**明确违规、合理业务变体、公共组件缺口与存量改进建议**；
  3. **视觉对齐、CSS 工程规范与公共能力复用**：对照命中的视觉/页面规范与 CSS/Token 事实源核对配色与交互语义、壳层已托管视觉是否被多余 `:deep()` 重复覆写、容器层级、排版间距、表头与状态表达、数值与零值格式；同步核查样式工程合规性（未定义 `var(--*)`、新增废弃旧 Token 别名或硬编码主题色、缺失 `scoped`/约定预处理器、单行压缩样式、`:deep()`/`!important` 滥用、低于可读下限的字号、魔法 `z-index`、`transition: all`、`contain: size` 塌陷、滚动穿透与死样式）；核查组件/Hook/工具是否优先复用当前版本 core 与本模块能力（有无重复造轮子、误用已迁旧包或跨模块私有深导入）；
  4. **宿主红线与可用性**：权限按钮（如宿主规定禁 `v-if`）、宿主分页政策、枚举 `text`/`value`、多语言完整与防折行溢出、宿主声明的视口范围（含最小兼容宽度与 2K/4K 等高分宽屏适配，不强做宿主未要求的移动端）及键盘/无障碍；若用户提供了预览 URL 再补充对应视口档位与多语言真浏览器核验，无 URL 则标为未覆盖边界。
- **多页 / 整模块自动拆分**。一次走查多个页面或整模块时，按 [agent-orchestration](../agent-orchestration/SKILL.md) 拆分为按页或子域隔离的只读子任务（控制单窗口上下文预算、不递归派发），由父任务合并去重输出。
- **默认输出格式**。按「① 总体裁决（`PASS`/`FAIL` + P0/P1/P2 计数）与命中事实源 → ② 按根因合并的分级问题清单（`文件:行号` + 违反契约 + 触发场景/反例 + 最小修复，标注公共组件缺陷归属）→ ③ 已核验达标项与未覆盖边界」输出。
