# JetLinks Web Core 能力文档

本文件帮助定位目标 UI 工作区中的 `jetlinks-web-core` 设计规范与公共能力。工作区可能是 `runtime-ui`、`ui` 或其他布局，以构建别名和当前入口为准。

## 按问题读取

查能力时，已有组件 / 符号 / 导入锚点就直接核验；锚点不足且索引存在时，再读总索引或相关分类，不要求二者都读。下表的 `docs/` 和 `src/` 均相对 `jetlinks-web-core/`。

| 问题 | 候选索引 |
| --- | --- |
| 设计规范、样式 Token 与布局基线 | `docs/design/DESIGN.md`，按 [设计规范与样式事实源](#设计规范与样式事实源) 查找与回退 |
| CSS 编写规范与样式变量迁移 | `docs/css规范.md`、`src/style-token-migration.md` 与 `src/styles/tokens-*.css`（存在时按需核对） |
| 公共能力迁移、组件/模块注册 | `docs/公共能力迁移清单.md`、`docs/组件注册.md` 与归属模块的 `register.ts` |
| 组件、页面壳、交互封装 | `src/components/README.md` |
| Hook、响应式逻辑、订阅 | `src/hooks/README.md` |
| 工具函数、运行时 | `src/utils/README.md` |
| Pinia、跨页面共享状态 | `src/store/README.md` |
| Core 页面或页面族 | `src/views/README.md` |

只打开当前候选的必要说明。索引不存在时从入口、源码与相邻用法定位，不为查文档安装模块或生成全量能力目录。

导出、插件注册、构建别名和实际依赖版本决定能否使用，见 [事实源](component-source-rules.md)。源码与文档冲突时核对目标版本，修正本任务涉及的过期说明。

### 设计规范与样式事实源

新建页面、制作原型或修改 UI/UE 样式前，必须先在当前工作区按以下顺序查找并读取设计依据。

1. 优先读 `jetlinks-web-core/docs/design/DESIGN.md`，以当前 core 分支的设计基线为准。
2. 当前分支暂无该文档时，回退读宿主根目录的 `DESIGN.md`。若有 `.impeccable/design.json`，仅用于核对 Token，冲突时以 `DESIGN.md` 为准并报告差异。
3. 旧分支若两处均无 `DESIGN.md`，直接核验目标仓的样式源码、Token 定义与相邻页面，严禁套用新版视觉约定。

宿主另有独立设计覆盖文档时一并读取，按 **宿主覆写 > core 设计文档 > 公共技能通用方法** 生效。同步核对 `jetlinks-web-core/src/components/README.md` 组件矩阵、实际公开导出，以及本仓存在的 CSS 规范与样式 Token 文件（如 `docs/css规范.md`、`src/style-token-migration.md`、`src/styles/tokens-*.css`）。外部通用设计 Skill 的视觉建议一律让位于当前 core 与宿主设计规范。

## 维护能力文档

新增或实质改变公共能力时，原位更新已有分类索引和相关契约；复杂能力确有说明需要时再增单项文档。按实际需要说明适用语义、公开导入、关键参数 / 事件、状态 / 副作用、必要示例和限制，不机械填模板。

页面说明保留任务、入口、数据、权限和关键交互；不追加临时排查、阶段总结和测试流水。模块私有能力留本模块，跨模块稳定能力归其公共 owner。
