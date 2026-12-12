# 需要用户处理事实的发布

决策依据：[桌面通知根决策](../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md) D1–D3。
实现尚未开始，下列验证义务均为 `Missing`。

## Only Ordinary Chat Turns Must Publish Turn Attention

- 风险：工作流节点或定时任务自己的会话也发布聊天回合事实，一个节点回合收到两条提醒，或对随后自动继续的回合误报；
  用户主动停止也被提醒；失败的回合因 `stopReason` 是 `Cancelled` 被漏掉。
- 前置状态：存在普通聊天会话、工作流节点会话（`workflow_node_runs.session_id` 可查，或仍在未发布工作流会话集合中）和定时任务
  运行会话（`scheduled_runs.session_id` 可查）。
- 触发：各会话的回合以 `EndTurn`、`MaxTokens`、`MaxTurnRequests`、`Refusal`、带 `failure` 的 `Cancelled`、`CallerCancel` 和
  `SessionEnd` 结束，Desktop 的 `RuntimeEvents::record_settled` 收到 `TurnEnded`。
- 必须成立：只有普通聊天会话发布 `AttentionRequired`；`EndTurn` → `TurnCompleted`，`MaxTokens` / `MaxTurnRequests` → `TurnTruncated`，
  `Refusal` → `TurnRefused`，带 `failure` → `TurnFailed`；不带 `failure` 的 `Cancelled` 不发布；`key` 由会话 id 和该 `TurnEnded` 行序号
  组成，同一回合重复投递时相同。
- 禁止结果：工作流节点会话或定时任务会话发布聊天回合事实；用户停止或会话结束触发提醒；会话行上新增归属字段。
- 决策依据：D2、D3，不变量 1、2。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 每种回合结果映射到正确的 `AttentionKind`，不带 `failure` 的 `Cancelled` 不发布 | 尚无 | `Missing` |
| 工作流节点会话（已登记和未发布两种）与定时任务会话的回合不发布 | 尚无 | `Missing` |
| 同一回合重复投递时 `key` 相同，不同回合不同 | 尚无 | `Missing` |

## Only Real Node Parks Must Publish Node Attention

- 风险：恢复路径或即将自动接受的停靠也发提醒，用户点进去发现节点已完成；自动接受失败后节点停在 `Pending` 却没有提醒。
- 前置状态：交互式 Agent 节点的回合结束；部分节点符合[完成信号 ADR](../../../decisions/desktop/core/workflow/20261110-agent-completion-signal.md)
  D4 的自动接受条件；部分节点以 `abnormal` 停靠；用户发起的回合未能开始（启动提示失败）时，`restore_human_turn` 把节点改回 `Pending`。
- 触发：`WorkflowRunTransitions::park_node_run` 返回 `Advanced`，或自动接受失败，或恢复路径运行。
- 必须成立：普通停靠发布 `NodeAwaitingInput`，`parkKind = abnormal` 发布 `NodeParkedAbnormally`；符合自动接受条件的停靠不发布，
  自动接受失败、节点保持 `Pending` 时补发一次；恢复路径不发布；`key` 由 `node_run_id` 和本次停靠序号组成。
- 禁止结果：恢复路径重复提醒；自动接受成功的节点被提醒；自动接受失败后没有提醒；为此改动节点状态机或完成门禁。
- 决策依据：D2，不变量 1。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 普通停靠与异常停靠分别发布对应类别 | 尚无 | `Missing` |
| 符合自动接受条件时不发布，自动接受失败时补发一次 | 尚无 | `Missing` |
| `restore_human_turn` 不发布 | 尚无 | `Missing` |

## Attention Must Follow The Committed Fact And Carry Only Identity

- 风险：事件先于事务提交发布，点进去看不到对应回合或停靠；事件携带会话标题、失败消息等内容，扩大暴露面；事件丢失被当成故障
  去改写状态。
- 前置状态：回合结束或节点停靠的事务可能失败；应用事件订阅者队列（64 条）可能溢出。
- 触发：历史行或节点状态提交成功、提交失败，或订阅者不在、队列溢出。
- 必须成立：`AttentionRequired` 只在提交成功后发布，提交失败不发布；事件只含 `key`、目标身份和类别；事件丢失只少一次提醒。
- 禁止结果：事务回滚后仍发布；事件里出现名称、模型输出、工具参数、命令文本或 `TurnFailure.message`；为聊天和工作流事实新增持久
  seen 标记或启动补报；事件丢失改变会话、运行或节点的持久事实。
- 决策依据：D2，不变量 3、9。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 回合和停靠的事务失败时不发布 | 尚无 | `Missing` |
| 事件载荷只有 `key`、目标和类别（整对象比较） | 尚无 | `Missing` |
| 订阅者不在或队列溢出时持久事实不变 | 尚无 | `Missing` |
