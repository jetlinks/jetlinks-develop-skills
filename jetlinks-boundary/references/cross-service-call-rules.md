# JetLinks 跨边界调用规则

## 先确认边界与能力

沿目标版本制品、`@CommandService`、support / provider 和代理核对 service ID、support ID、command ID、命令对象与结果。已有显式命令对象时复用 `commandSupport.execute(...)`。无相邻示例不能证明缺能力。确有缺口时在提供方补必要契约，不预建 RPC 体系。

## Consumer 规则

- 已有 `QueryCommand.of(...)` 或显式 DTO 时，不改用 `executeToMono(...)` 拼散参或匿名 Map。代理就近完成映射，响应式调用保持非阻塞。
- 透传可信的身份、权限及 trace Context。脚本、任务与回调也需可信来源，载荷中的用户或租户 ID 不授予身份。

## Provider 规则

只开放跨边界必需的稳定能力，沿用现有 CRUD command handler、资源标识及[独立入口授权](../../jetlinks-assets-permission/references/assets-holder-rules.md#命令服务和跨边界调用)。[公共契约注释](../../jetlinks-conventions/references/code-comments.md)说明参数、副作用、结果与错误语义，非显然的映射和兼容原因就近说明。

## 结果、失败与恢复

- 可选能力发现沿用 exists / optional。必选服务缺失按执行契约失败，不吞成正常空结果，也不在每次执行前重复发起 exists RPC。区分路由成功、受理、业务完成和正常空结果。
- 超时、断线、取消或响应解析失败时，服务端可能已执行。含副作用的调用沿已有幂等、回执或恢复契约处理，不盲目换节点重试。纯读重试受截止时间及下游容量约束。
- 本地事务不能回滚远端结果。有跨边界一致性要求才复用持久待办、可靠事件或补偿，明确恢复方和成功条件。
- 第三方返回或回调按协议核验来源、身份或签名、目标、载荷和重放防护。远端 DTO、JSON、工具或模型输出须按业务契约解释，传输或解码成功不代表业务成功。
