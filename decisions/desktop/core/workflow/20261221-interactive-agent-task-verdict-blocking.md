---
status: proposed
---

# 交互式 Agent 节点任务未达标时阻塞工作流：复用任务判定工具、完成门禁 blocker 与会话内续修

交互式（HITL）Agent 节点在 `completionSignal: agent` 的完成信号之后，只要本轮还有 blocker 就能被人确认或自动接受而推进下游；开启 `failureBlock` 后，Agent 必须在同一 attempt 内对照自然语言成功标准提交任务判定，判定失败或缺失时本轮新增完成门禁 blocker（`task_verdict_failed` / `task_verdict_missing`），节点停在 `Pending` 等待参与，不自动完成、不派发下游。用户可以在同一会话里补充提示继续下一轮（新 attempt、新 token、重新判定），或用显式 `force` 二次确认放行并留下审计。

本决策**只覆盖外层平图的交互式 Agent 节点**，并要求同时显式配置 `completionSignal: agent`；`foreach` / `while` 容器内、`end_turn` 遗留节点、自动（非交互式）Agent 节点与 Cloud 执行端不在本决策范围内，自动节点已由[自动 Agent 节点任务未达标时阻塞工作流](20261216-agent-task-verdict-blocking.md)（`implemented`，下称 自动节点 ADR）覆盖。本 ADR 目前为 `proposed`，不改变现有行为，核心测试用例待评审进入 `approved` 后补充。

- **涉及**：`ora-application` 图模型与校验（`failureBlock` 放开交互式节点、版本 7）；`ora-domain` `SessionHostCapabilities` 新增持久组合 `workflow_completion_verdict` 与数据库迁移；`ora-backend` 交互式回合的判定工具注入、park 封存、完成门禁与自动接受拦截、通知、局部调试；`ora-contracts` blocker 与错误投影；`packages/workflow-mock` / `workflow-runtime` / `app-shell` 编辑器与运行页；双语文档。
- **兼容边界**：`agentConfig.schemaVersion: 7`，v7 为 v6 的超集；携带 `failureBlock` 的交互式节点要求 `schemaVersion >= 7`（自动节点 `failureBlock` 仍要求 `>= 5`）；旧版 Desktop 不支持 7 以上版本，按既有版本门禁显式拒绝（fail-closed），不静默剥离 `failureBlock`。持久化能力新增数据库取值 `workflow_completion_verdict`，降级迁移映射为 `none`（旧二进制无宿主工具、不可完成，fail-closed）。不迁移历史运行记录，不追溯改变升级前已冻结的图或已停靠节点。

## 继承与修改

继承[节点运行时编排](0-node-runtime-orchestration.md)、[交互式节点完成契约](20261021-interactive-node-completion.md)（下称 完成契约 ADR）、[交互式节点产出物声明](20261023-interactive-deliverable-contract.md)、[首轮确认与异常停靠](20261102-first-turn-confirmation.md)、[交互式节点显式完成信号](20261110-agent-completion-signal.md)（下称 完成信号 ADR）、[交互式节点按最终尝试产出恢复](20261118-interactive-retry-output.md)、[局部调试与停稳栅栏](20261124-debug-from-selected-execution.md)、[自动 Agent 节点任务未达标时阻塞工作流](20261216-agent-task-verdict-blocking.md)（下称 自动节点 ADR）、[节点间交接说明](20261221-node-context-handoff.md) 与[桌面注意力事实与通知](../../notification/0-attention-facts-and-click-to-navigate-toasts.md)。

| 前序约定 | 处理 | 当前规则 |
| --- | --- | --- |
| 自动节点 ADR D1：`interactive: true` 与 `failureBlock` 同时出现被图校验拒绝；交互式自然语言验收留给 #1158 | 修改 | 放开 `interactive: true` + `failureBlock`，但要求该交互式节点显式写 `completionSignal: "agent"` 且 `agentConfig.schemaVersion >= 7`；自动节点 `failureBlock` 的 v5 门槛与既有形状不变 |
| 自动节点 ADR D1 / D2：携带 `failureBlock` 的自动节点使用仅运行期生效的 `SessionHostCapabilities::WorkflowTaskVerdict`（DB 记 `'none'`） | 扩展 | 自动节点保持运行期生效不变；交互式节点跨重启会经 `session/load` 懒恢复，需持久化组合能力 `SessionHostCapabilities::WorkflowCompletionVerdict`（DB 值 `workflow_completion_verdict`，扩展 `sessions.host_capabilities` 的 `CHECK` 约束），同时注入完成工具与判定工具 |
| 完成信号 ADR D1：宿主完成工具仅对 interactive agent-policy 节点注入，per-attempt token 绑定到发起 attempt | 扩展 | 配置了 `failureBlock` 的交互式 agent-policy 节点同时获得独立宿主判定端点 `/mcp/verdict/{server_token}` 与 `ora_report_task_verdict`；两工具在同一 attempt 内各自签发 per-attempt token，随 prompt 注入宿主块同时下发，互不进入插件 MCP 白名单 |
| 完成契约 ADR D1 / D5、完成信号 ADR D3：`completionSignal: agent` 的完成门禁依次校验状态、turn key、digest、blockers；有有效信号未确认时仅 `agent_confirmation_pending` | 修改 | 配置了 `failureBlock` 的节点在本轮存在有效完成信号时，完成门禁追加判定 blocker：判定失败 `task_verdict_failed`、缺失 `task_verdict_missing`；有判定 blocker 时普通确认与 `confirmAgentCompletion` 一律返回 `WorkflowNodeIncomplete`，只有 `force` 可覆盖并写审计 |
| 完成信号 ADR D4：自动接受在本轮 park 后走同一完成门禁 | 继承并明确 | 自动接受同样被判定 blocker 拒绝：节点保持 `Pending`，不重试，不写 `completion_forced`，deferred attention 按任务阻塞发布 |
| 首轮确认 ADR D1 / D2：首轮正常结束无信号时写 `turn_unconfirmed` + `agent_signal_pending` | 继承，不变 | 无完成信号的首轮（或任何无完成信号回合）不追加判定 blocker，仍按既有首轮/信号 blocker 停靠；判定只在存在有效完成信号时消费 |
| 自动节点 ADR D3：判定失败优先于 `outputContract` 失败；缺判定 Fail-Closed；不做隐藏补问 | 继承 | 交互式节点同样判定优先、缺判定 Fail-Closed、无隐藏补问与隐藏重试；异常停靠（`turn_stopped` / `turn_truncated` / `turn_refused` / `turn_unknown`）按既有精确 blocker 处理，不叠加判定 blocker |
| 自动节点 ADR D6 / 通知根决策 D2：`AttentionKind::NodeTaskBlocked` 只在 `park_node_run` 提交后发出，去重 key `node:{node_run_id}:task_blocked`，不携带失败原文 | 扩展 | 交互式判定阻塞复用 `NodeTaskBlocked` 与「工作流等待参与」开关；交互式多轮共用一个 `node_run_id`，去重 key 带回合序号 `node:{node_run_id}:task_blocked:turn{ended_seq}`；载荷仍只含 run/节点目标，不携带 `reason`、`unmetCriteria` 或模型输出 |
| 局部调试 ADR D2 / D5：Agent 可编辑路径白名单包含 `/agentConfig/failureBlock/criteria`（仅已开启节点且只允许 `replace`） | 继承并明确 | 同一白名单同样适用于已开启 `failureBlock` 的交互式节点；局部调试软删当前阻塞 `Pending` 行的既有语义不变 |
| 节点间交接说明 ADR D1：`handoff` 占用 `agentConfig.schemaVersion: 6` | 继承 | 本决策取下一个版本号 `agentConfig.schemaVersion: 7`；v4/v5/v6 字段在 v7 下继续按原语义合法 |

## 决策

### D1：配置形状、严格适用范围与 `schemaVersion: 7`

交互式 Agent 节点复用自动节点已有的 `failureBlock` 配置形状（有则开启、无则关闭，只存自然语言判定标准），不新增字段：

```json
{
  "interactive": true,
  "completionSignal": "agent",
  "schemaVersion": 7,
  "failureBlock": {
    "criteria": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明"
  }
}
```

- **适用范围**：仅外层平图的交互式（`interactive: true`）Agent 节点。图校验除保留既有校验（`failureBlock` 缺省或 `null` 为关闭；`criteria` 去首尾空白后 1–4000 字符；`foreach`/`while` 容器内拒绝）外，新增：
  - 携带非空 `failureBlock` 的交互式节点**必须显式写 `completionSignal: "agent"`**；缺省或 `end_turn` 一律拒绝（`end_turn` 是遗留策略，不引入判定语义）。
  - 携带非空 `failureBlock` 的交互式节点要求 `agentConfig.schemaVersion >= 7`；自动节点仍要求 `>= 5`。
  - 未配置 `failureBlock` 的交互式节点行为、字段和版本门槛保持不变。
- **版本规则**：`agentConfig.schemaVersion` 单调递增，v7 是 v6 的超集；v4/v5/v6 字段在 v7 下继续合法，编辑器按节点所需最高版本取值（`handoff: true` 取 6，交互式 `failureBlock` 取 7），移除字段后按既有规则回落。
- **编辑器**：交互式 Agent 节点 Inspector 复用自动节点同一套「任务未达标时阻塞工作流」开关与「成功判定标准」输入框；开启时交互节点写 `completionSignal: "agent"` 并取版本 7，关闭开关直接移除 `failureBlock`。`foreach` / `while` 容器内仍灰显禁用。
- **选择理由**：字段形状与自动节点一致，用户心智、卡片文案、mock/codec 校验共用一套；用版本门槛而不是静默兼容，避免旧版 Desktop 反序列化时丢弃 `failureBlock` 后把未判定回合直接放行。

### D2：持久化组合宿主能力、双端点注入与 per-attempt token

交互式节点跨重启后会被懒恢复继续发 prompt，因此宿主能力必须持久化；而交互式 `failureBlock` 需要完成工具与判定工具**同时**可用。

- **能力枚举与持久化**：`SessionHostCapabilities` 新增 `WorkflowCompletionVerdict`，数据库值 `workflow_completion_verdict`；新迁移扩展 `sessions.host_capabilities` 的 `CHECK` 约束以接受该值，不新增表或列。降级迁移把 `workflow_completion_verdict` 映射为 `none`（旧二进制不再注入宿主工具，节点无法被普通完成，fail-closed）。
- **能力选择**：交互式 + `completionSignal: agent` + 开启 `failureBlock` → `WorkflowCompletionVerdict`；交互式 + `completionSignal: agent`、未开启 `failureBlock` → 既有 `WorkflowCompletion`（不变）；自动节点 + `failureBlock` → 既有运行期 `WorkflowTaskVerdict`（不持久化，DB 仍记 `'none'`，不变）；其余 `None`。
- **端点与工具隔离**：复用现有宿主 loopback MCP server，两个独立路由：`/mcp/{server_token}` 只暴露 `ora_complete_workflow_step`，`/mcp/verdict/{server_token}` 只暴露 `ora_report_task_verdict`；`WorkflowCompletionVerdict` 的会话视图同时注入二者。工具不进入 `SessionMcpSelection::Explicit`、冻结图 `mcps` 或插件 MCP 白名单，不污染用户 `outputContract`。
- **双 token 与指令注入**：每次物理发送前，宿主分别签发绑定的完成 attempt token 与判定 attempt token（与前序规则一致：每次重发撤销旧 token 并重新签发），在同一个宿主持有注入块里同时给出 `criteria`、两个 token 与调用要求（完成后对照标准调用 `ora_report_task_verdict`，完成意图调用 `ora_complete_workflow_step`），不写入对话转写，不改用户保存的 prompt。
- **契约**：`ora_report_task_verdict` 的请求与响应沿用自动节点 ADR 形状：`attemptToken` 必填、`passed` 必填布尔、`reason` 必填非空（1–2000 字符）、`unmetCriteria` 可选字符串数组（至多 20 条、每条至多 500 字符）；同一 attempt 内多次合法调用以最后一次被接受的为准，非法参数或错误 token 的调用返回错误且不覆盖此前已接受的合法判定。
- **封存与撤销**：park 时在锁内原子封存本 attempt 的最终判定并撤销该 attempt 的两个 token；attempt 失败、超时、取消、节点离开 `Pending`/`Running`、运行取消或 Session 停止后，迟到调用一律返回 `stale_attempt` / `not_awaiting`。整图取消与判定回报、attempt 注册由同一判定存储锁串行化，取消提交成功后撤销相关 token，事务失败则保留；响应读取失败仍进入既有撤销与清理流程。
- **基础设施故障**：宿主 MCP 初始化或注入失败按运行期技术故障处理（沿用交互式异常停靠或会话失败路径），绝不伪装为判定 `missing`。
- **不支持 HTTP MCP 的 Agent**：不做事前能力探测；Agent 不调用判定工具时落入 `task_verdict_missing`，用户可继续对话或用 `force` 放行。

### D3：完成意图触发判定与判定 blocker

判定只在**本轮有有效完成意图**时被消费：即本 attempt 的 `ora_complete_workflow_step` 被接受并绑定到刚结算的 turn。

| 本轮结算结果 | 快照 `taskVerdict` | 完成门禁 blocker | 下游与通知 |
| --- | --- | --- | --- |
| 回合正常结束（`EndTurn` / `MaxTokens` / `MaxTurnRequests`）+ 有效信号 + 本 attempt 最终判定 `passed: true` | `status: "passed"`（含 verdictId、reason、unmetCriteria、criteriaSnapshot、evaluatedAt、turnKey） | 不新增判定 blocker | 按既有门禁：人工确认或自动接受后完成并派发下游；Inspector 展示可折叠的「判定已通过」摘要 |
| 回合正常结束 + 有效信号 + 最终判定 `passed: false` | `status: "failed"`（含 verdictId、reason、unmetCriteria、criteriaSnapshot、evaluatedAt、turnKey） | `task_verdict_failed`（与既有 blocker 并列，例如同时有 `agent_confirmation_pending`） | 节点保持 `Pending`；普通完成、`confirmAgentCompletion` 与自动接受全部被拒，下游不派发；展示 `reason` 与逐条 `unmetCriteria` |
| 回合正常结束 + 有效信号 + 未收到合法判定 | `status: "missing"`（无 verdictId，`reason` 为固定系统键） | `task_verdict_missing` | 同上，Fail-Closed；无隐藏补问、无隐藏重试 |
| 回合正常结束但无有效完成信号（Agent 提问、未调用完成工具） | 不写入（判定未消费） | 不新增；仍为既有 `agent_signal_pending`（首轮叠加 `turn_unconfirmed`） | 既有等参与/首轮停靠语义不变，不发布任务阻塞通知 |
| 异常停靠（用户停止、无进展超时、流断开、会话崩溃、截断、拒绝、turn 未知） | 不写入（判定未消费） | 不新增；保持既有 `turn_stopped` / `turn_truncated` / `turn_refused` / `turn_unknown` | 既有异常停靠与卡片动作不变 |
| 已封存判定，但 `outputContract` / `completion.files` / digest 校验失败 | 仍记录本轮判定 | 既有结构化或文件 blocker 照常生效 | 判定通过不绕过既有产出物与输出契约门禁 |

- **判定优先**：`passed: false` 与 `outputContract` 失败并存时，展示与拒绝原因优先给出 `task_verdict_failed`；`force` 放行仍要求 `outputContract` 合法。
- **绑定与过期**：`taskVerdict.turnKey` 必须等于结算 turn 的 `{ userSeq, endedSeq }`；新回合开始时上一轮快照被新 park 快照覆盖，旧判定不能复用；同一节点 `Pending -> Running -> Pending` 多次停靠，每次判定只属于本轮。
- **快照持久化**：`taskVerdict` 写入交互式节点的完成快照（`payload.completion.taskVerdict`），`GetWorkflowRun` 只读持久化 payload 投影，不读会话历史、不做模型调用、不扫描工作区。
- **重试即新回合**：交互式节点不新增独立的重试端点，也不软删节点行；用户在会话中「继续当前步骤」并附补充提示，下一回合重新签发 token、重新判定。判定失败后首轮已确认或已通过的既有 blocker 规则保持不变，只有判定 blocker 由本轮判定重算。

### D4：完成门禁、自动接受与人工放行

- **新增 blocker 种类**：`CompletionBlockerKind` 与 `WorkflowNodeCompletionBlockerKind` 复用自动节点 ADR 已引入的 `task_verdict_failed` / `task_verdict_missing`（同一对外名称与错误投影）。
- **普通完成与确认**：`prepare_completion` 按快照重新校验 turn key、digest、blockers。有判定 blocker 时普通完成返回 `WorkflowNodeIncomplete` 并列出完整 blockers；`confirmAgentCompletion` 只能解除 `agent_confirmation_pending`，不能解除判定 blocker；`confirmInitialTurn` 同样不能解除判定 blocker。
- **`force` 放行**：显式 `force: true` 可覆盖判定 blocker（以及同轮的其它可覆盖 blocker），按既有语义写 `payload.completion_forced`（`by: "human"`、实际覆盖的完整有效 blocker 集合、`stop_cause` 等），若本轮有有效信号则保留 `agentSignal`、`confirmation: null`，`requester` 仍由服务端按可信绑定派生。前端在判定 blocker 存在时把「仍然完成（force）」作为次操作并要求二次确认；`outputContractSatisfied == false` 时禁用并说明原因。
- **自动接受拦截**：`autoAcceptAgentCompletion: true` 时，自动接受仍在本轮 park 后走同一门禁；门禁因判定 blocker 拒绝则保持 `Pending`、不重试、不写 `completion_forced`，park 的 deferred attention 在确认节点仍等待后按 `NodeTaskBlocked` 发布。
- **卡片动作**：存在判定 blocker 时主操作为「继续当前步骤」（可附补充提示），次操作为「仍然完成（force，二次确认）」；「确认并完成」在判定 blocker 存在时不展示为可用动作。判定通过但待确认时仍按完成信号 ADR D5 展示「确认并完成」。

### D5：通知、投影与兼容边界

- **通知**：交互式判定阻塞复用 `AttentionKind::NodeTaskBlocked`，归入「工作流等待参与」开关；去重 key 为 `node:{node_run_id}:task_blocked:turn{ended_seq}`；`target` 为 `AttentionTarget::WorkflowNode { run_id, node_id }`；事实与系统 toast 不携带 `reason`、`unmetCriteria` 或模型输出文本，正文使用冻结图节点标题或通用阻塞文案。
- **前端投影**：run 级仍为 `AwaitingInput`；节点级 `projectNodeStatus` 对 `Pending` 且快照 `taskVerdict.status` 为 `failed`/`missing` 的交互式节点投影为 `task_blocked`，展示失败原因、逐条 Checklist 形式的未满足条件、判定标准快照与「继续当前步骤 / 仍然完成」动作；`passed` 完成后展示可折叠的「判定已通过」摘要。判定缺失与失败共用「任务未达标」类别，但文案区分「未提交判定」与「判定未通过」。
- **契约与交换**：`workflow-mock` / `workflow-runtime` 的图类型、导入/交换校验与序列化支持 `schemaVersion: 7` 与交互式 `failureBlock` 校验；`workflow-runtime` 状态投影与 `app-shell` 双语说明（`docs/workflows/workflow-runs.md`、`workflow-runs.zh.md` 及编辑器文案）同步更新。
- **Cloud 与旧客户端**：正式 Cloud 与 Cloud `v2-server` 继续拒绝不支持的更高版本图（fail-closed），不开放 Cloud 端执行；旧版 Desktop（最高支持 v5 或 v6）解析 v7 图时按既有版本门禁显式拒绝；不承诺旧解析器拒绝未升版本却私自附加交互式 `failureBlock` 的图，该项由新版校验兜住。
- **范围外**：不引入独立上下文 Verifier / 外部 Judge 模型或确定性命令 Hook（`failureBlock.evaluator` 留后续决策）；不支持 `foreach` / `while` 容器内节点；不改 Loop/Iteration 的 interactive 语义。

## 不变量

1. 未配置 `failureBlock` 的交互式节点行为与升级前完全一致：不注入判定端点、不签发判定 token、不改变 `schemaVersion` 与既有 blocker。
2. 携带 `failureBlock` 的交互式节点必须显式 `completionSignal: agent` 且 `agentConfig.schemaVersion >= 7`；`end_turn` 或缺失信号、容器内、`schemaVersion < 7`、空或超长 `criteria` 均在图校验阶段拒绝；`schemaVersion: 7` 下 v4/v5/v6 字段保持原语义；关闭开关直接移除 `failureBlock`。
3. `WorkflowCompletionVerdict` 同时注入完成端点与独立判定端点；两工具不进入 `SessionMcpSelection::Explicit`、插件 MCP 白名单或用户 `outputContract`；持久化值 `workflow_completion_verdict` 通过扩展的 `CHECK` 约束；自动节点 `WorkflowTaskVerdict` 仍不持久化。
4. 判定 token 绑定单个物理发送的 `(nodeRunId, attemptId)` 与结算 turn；同一 attempt 多次合法调用以最后一次为准，非法调用不覆盖；park 时原子封存并撤销；迟到、旧 attempt、已取消或离开 `Pending`/`Running` 的调用一律拒绝。
5. 判定只在有效完成信号绑定到本轮时被消费；`passed: false` → `task_verdict_failed`，缺失 → `task_verdict_missing`（Fail-Closed）；无完成信号回合与异常停靠不追加判定 blocker；判定通过不绕过产出物、输出契约与 digest 校验。
6. 有判定 blocker 时普通完成、`confirmAgentCompletion` 与 `confirmInitialTurn` 均不能解除；自动接受被拒后保持 `Pending`、不重试、不写 `completion_forced`；只有显式 `force` 可放行并写完整 `completion_forced` 审计。
7. `taskVerdict` 绑定本轮 `turnKey` 并随快照持久化；新回合的判定不能沿用旧回合结果；`GetWorkflowRun` 只读持久化 payload；重启后快照与判定仍可投影，内存 token 全部失效，新回合重新签发。
8. 判定阻塞通知复用 `AttentionKind::NodeTaskBlocked` 与「工作流等待参与」开关，去重 key 为 `node:{node_run_id}:task_blocked:turn{ended_seq}`，不携带失败原文或模型输出。
9. Cloud、旧客户端按版本门禁 fail-closed；降级迁移把 `workflow_completion_verdict` 归一为 `none`。

## 为什么不是这些替代方案

| 维度 / 替代方案 | 可靠性取舍 | 可扩展性取舍 | 用户易用性取舍 | 否决原因 |
| --- | --- | --- | --- | --- |
| 独立 judge 端点或外部判定模型（`failureBlock.evaluator` / Verifier） | 需要新增凭据、预算、超时和不可用降级，隐藏调用不可见 | 模型与版本冻结、跨 provider 适配成本高 | 多一份配置与费用说明 | 自动节点 ADR 已定同会话自评；独立 judge 属于后续演进，不在本期扩大范围 |
| 解析 assistant 文本或扩展 `outputContract` 判断达标 | 模型易漂移、剥离易污染输出或破坏 `additionalProperties: false` | 不覆盖 text 契约 | 强迫改结构化输出 | 与自动节点 ADR 同一否决理由；宿主 MCP 工具是唯一通道 |
| 新增数据库节点状态 `Blocked` 或独立阻塞表 | 需迁移与全链路状态机改动，漏改边缘分支风险高 | 每增等待原因都要膨胀底层枚举 | 与 `Pending` + `task_blocked` 投影无差异 | 交互式节点本就停在 `Pending`，用完成门禁 blocker 表达阻塞，零节点状态迁移 |
| 判定失败后软删建新节点行（照搬自动节点重试） | 交互式会话与多轮上下文无法沿用，`session_id` 唯一归属与回滚链竞态 | 两套历史语义分裂 | 丢掉已有多轮对话与人工上下文 | 交互式天然支持同一会话继续回合，新回合新 token 即重新判定 |
| 持久化 `WorkflowTaskVerdict` 单值或把判定能力写入内存不持久化 | 不持久化时重启懒恢复丢失判定端点，节点可被确认绕过判定（fail-open） | 单值无法同时携带完成与判定两个工具 | — | 必须新增持久组合能力 `workflow_completion_verdict`；旧二进制读未知值或降级映射 `none` 均 fail-closed |
| 沿用 `schemaVersion: 5` 并放开 `interactive` + `failureBlock` | 已支持 v5 的旧 Desktop 不认识该组合，需靠其既有校验拒绝，语义升级无版本标记 | 版本号不再反映契约边界 | — | 按单调递增规则取 v7；旧客户端拒绝高版本，fail-closed |
| 判定失败后阻断用户继续对话 | 用户被卡死只能 force，无法补充提示修复 | — | 差，且与交互式补充提示重试的诉求冲突 | 保留「继续当前步骤」为主操作，失败判定只阻断完成与下游 |

## 风险与未决问题

- **同会话自评的局限**：Agent 在完成任务后自行对照标准判定，可能偏宽松；独立上下文 Verifier 留作后续。缓解与自动节点 ADR 一致：要求结构化 `reason` 与 `unmetCriteria`，通过判定也在 Inspector 保留可读摘要供人工复核。
- **不支持 HTTP MCP 的 Agent**：会持续落入 `task_verdict_missing`。用户可继续对话或 `force` 放行；编辑器与文档提示依赖工具调用能力。
- **新增 blocker 对既有条件的前置影响**：判定 blocker 出现在 `task_verdict_failed` 时，普通确认按钮不可用；条件 allowlist 与卡片状态必须同步校验，避免旧前端尝试确认后收到 `WorkflowNodeIncomplete`。由契约 blocker 种类与双语错误文案覆盖。
- **局部调试替换 criteria 后重算**：按局部调试既有语义软删当前停靠行重算，新回合使用新标准重新判定；被替换的旧回合不结算为失败、不进入判定历史，与自动节点一致。
- **重启恢复**：Token 均在内存，重启后失效；已停靠的失败/缺失判定保留在快照里可投影，继续对话的新回合重新签发并判定。
- **待定项**：独立 judge 模型与费用边界、`foreach`/`while` 容器内交互式节点的判定与阻塞、Cloud 执行端对等，均留待后续 ADR。

验收（进入 `approved` 后逐项登记核心用例与证据）：

- 未配置 `failureBlock` 的交互节点行为与版本号不变；`interactive + failureBlock` 仅在 `completionSignal: "agent"` 且 `schemaVersion >= 7` 时通过校验，`end_turn`、容器、低版本、空/超长 `criteria` 被拒绝；编辑器开关、导入/交换校验与 v7 回落一致。
- 判定三态：通过 → 确认/自动接受后正常完成且展示判定摘要；失败 → `task_verdict_failed`、缺失 → `task_verdict_missing`，普通完成/确认/自动接受均被拒且下游不执行。
- 无效/迟到/旧 attempt 的判定调用不覆盖已接受判定；取消与封存后 token 失效；宿主 MCP 注入失败按运行期故障处理。
- 继续对话补充提示后新回合重新判定；旧回合判定不复用；重启后快照保留、token 失效、新回合可重新判定。
- `force` 放行写完整 `completion_forced` 审计并派发下游；`outputContract` 不合法时 `force` 被拒。
- 通知类别、去重 key 与隐私红线；`task_blocked` 投影与卡片动作；旧客户端、Cloud 与降级迁移 fail-closed。
