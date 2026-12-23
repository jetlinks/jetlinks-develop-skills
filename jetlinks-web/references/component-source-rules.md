# JetLinks 前端能力事实源

确认组件、hooks、utils、store 与样例是否适用于目标项目时读取。已有可信导入与源码锚点就直接核验，不重复遍历文档目录。

## 先确认实际解析目标

- 从目标项目的锁文件、安装包、workspace 链接及构建别名确认版本与路径；仓库最新源码不等于应用实际消费版本。
- 包根导入核对 `package.json` 的 `exports / main / module` 及其入口再导出；全局组件核对插件安装 / 自动注册，自动导入核对 resolver。源码目录、具名导出和全局注册名不能互相替代。
- 首次接入或宿主 / 版本变化时，核验该能力实际要求的样式、主题 / locale Provider、插件或注册上下文。导出只证明可引用；漏装配应修接线，不因外观失真或功能未激活就另写控件。已有可信接入未变时复用证据，不每次重查全部环境。
- 深层路径仅使用目标版本明确支持的公开入口。规避循环初始化时，只用文档或导出明确的叶子入口；发布文件存在或相邻页面已使用都不能证明它是稳定 API。

## 按层定位

按当前工作区 `jetlinks-web-core` 的实际导出与迁移文档（如 `docs/公共能力迁移清单.md`）判定包边界。`@jetlinks-web/{components,hooks,utils}` 中已迁入 `@jetlinks-web-core/{components,hooks,utils}` 的能力，新代码只从后者公开入口导入，不再新引已迁旧包。`@jetlinks-web/{core,constants,types}` 等未迁包按现有契约保留。

| 能力归属 | 导航与事实源 |
| --- | --- |
| 旧版尚未迁移的能力 | 分别核验实际解析的包与导出。`@jetlinks-web/components` 有源码时用 `packages/components/src/components.md` 找候选，核对 `components.ts` 及包入口；只有安装包时核对发布入口与类型 |
| Core 组件 | 从目标 UI 工作区的 `jetlinks-web-core/src/components/index.ts` 核验导出 / 注册，再看候选源码 |
| Core hooks / utils / store | 按所需能力核验分类入口、别名解析、候选源码及调用方；README 缺失不代表能力缺失 |
| Core 页面与业务页面 | 核验真实路由、API、权限、数据来源和返回关系；页面文档只提供定位线索 |

已有索引时按需查 [能力文档](core-capability-docs.md)，不要求先读总索引、分类、单项、所有源码和相邻页面的固定序列。只补会改变当前选型的事实。

## 选择与借鉴

- 平台壳、权限 / 路由和稳定组合优先沿用项目已有封装。只需通用控件时直接用其公开入口，不为转发 props 再包一层。
- 不重复手写或复制已有控件，不深导入业务私有实现。跨模块能力先确认公共契约或注册扩展。
- 样例只借适合当前任务的信息层级、动作组织和反馈，不复制字段、指标、API、权限码或数据。外部设计不能证明组件在本平台可用。
- 无法复用时简述实际契约缺口即可，不要求逐项提交检索清单。区分正常配置、误用、版本缺口与通用缺陷；确认缺陷按 [owner 修复规则](../../jetlinks-conventions/references/root-cause-and-no-hack-rules.md#通用组件缺陷的闭环) 处理。
