# 同 Agent 重建绑定历史核心用例

本文件依据[同 Agent 重建绑定历史决策](../../../../../decisions/desktop/core/agent/session/20261211-record-rebuilt-binding-in-history.md)（`approved`）维护验证义务。
桌面实现由 [circus#1907](https://github.com/ora-space/circus/issues/1907) 运行 2 承接（合并排在 `ora-space/desktop#930` 之后并复核其缓存测试），合并后于运行 3 回填固定提交的直接证据。

## Same-agent rebuilds preserve full diagnostic segments and native session ownership

- 风险：同 Agent 重建只更新 `sessions` 当前行而不写历史 JSONL 时，单次重建会导致诊断面板长期出现时间未知的 `live` 段，连续两次重建或重建后再跨 Agent 切换会永久丢失中间旧 `agent_session_id`，使诊断面板不可追溯且原生会话浏览器 D5 将被替换的旧 Ora 原生会话误标为 `origin: "external"` 并放行恢复命令；若在 `update_session_binding` 失败时提前写历史，又会留下数据库未提交的虚假绑定段。
- 前置状态：同一 Ora 会话创建于 Agent A（初始绑定 `id-1`），本地原生存储中存在各次轮换产生的对应原生会话。分别覆盖四种情形：① 单次同 Agent 重建（`id-1` → `id-2`）；② 连续两次同 Agent 重建（`id-1` → `id-2` → `id-3`）；③ 同 Agent 重建后再跨 Agent 切换（`A/id-1` → 重建 `A/id-2` → 切至 `B/id-3`）；④ 重建提交时 `update_session_binding` 返回写入失败。
- 触发：触发 `rebuild_provider_session` 与首条携带转写 prompt 被接受后的 `commit_rebuilt_binding`；对情形 ①–③ 分别查询会话诊断绑定与原生会话列表 / 恢复命令。
- 必须成立：情形 ①–③ 在每次重建提交后均按序写入 `AgentSwitched { from == to }` 与恰好一条 `HandoffDelivered`，`binding_needs_handoff` 返回 `false`；会话诊断查询均返回 `Readable` 与全部有序历史段（含 `recorded_at`，无长期 `live` 缺口，仅末段标当前）；原生会话浏览器将情形 ①–③ 中每一个旧 ID 与当前 ID 均标注为 `origin: "ora"` 且拒绝生成恢复命令；情形 ④ `update_session_binding` 失败时 JSONL 既不写 `AgentSwitched` 也不写 `HandoffDelivered`。
- 禁止结果：连续重建或重建后跨 Agent 切换丢失中间 `id-2`；被替换的旧 ID 被标为 `external` 或放行恢复命令；`update_session_binding` 失败仍向 JSONL 追加绑定记录。
- 决策依据：同 Agent 重建绑定历史决策 D1、D2，不变量 1、2。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 单次重建、连续两次重建、重建后跨 Agent 切换三种路径分别断言历史记录完整、会话诊断绑定段完整且 `Readable`、原生会话浏览器将每个旧 ID 与当前 ID 均判为 `ora` 且拒绝恢复命令。 | Missing | 待 circus#1907 运行 2 实现并在 `desktop#930` 合并后复核缓存测试，于运行 3 回填直接证据。 |
| `update_session_binding` 失败路径断言 JSONL 不写入 `AgentSwitched` 与 `HandoffDelivered`，重建绑定保持在内存中。 | Missing | 待 circus#1907 运行 2 实现后于运行 3 回填直接证据。 |

## Cross-agent switch followed by rebuild settles handoff with a single delivery record

- 风险：会话跨 Agent 切换写入 `AgentSwitched(A→B, id-2)` 后未发 prompt 即重启，恢复 `id-2` 失败并同 Agent 重建为 `B/id-3`；若不补写 `AgentSwitched(B→B, id-3)` 会留下无前驱绑定段的悬空 `HandoffDelivered(id-3)` 且后续轮换会丢 `id-3`，若重建与原 `Recorded` 欠账各写一次则会产生重复的 `HandoffDelivered`。
- 前置状态：Ora 会话从 Agent A（`id-1`）跨 Agent 切换到 Agent B（`id-2`），JSONL 已落盘 `AgentSwitched(A→B, id-2)` 且未发送过 prompt（重启后 `handoff` 为 `HandoffDebt::Recorded`）；重启后对 `id-2` 的 `session/load` 失败并同 Agent 重建为 `B/id-3`。
- 触发：发送首条携带转写的 prompt 并被 provider 接受。
- 必须成立：SQLite 当前行更新为 `B/id-3` 后，JSONL 依次追加 `AgentSwitched(B→B, id-3)` 与**恰好一条** `HandoffDelivered { agent_session_id: "id-3" }`；此后 `binding_needs_handoff` 返回 `false`；诊断面板按 `seq` 展示 `A/id-1` → `B/id-2` → `B/id-3`（仅末段当前），原生会话浏览器三者均识别为 `origin: "ora"`。
- 禁止结果：出现无对应 `AgentSwitched` 前驱的悬空 `HandoffDelivered(id-3)`；写入两条重复的 `HandoffDelivered`；重启后仍误判需要再次 handoff。
- 决策依据：同 Agent 重建绑定历史决策 D1，不变量 1、3。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 跨 Agent 切换后未发 prompt 重启再重建的路径，断言 JSONL 含 `AgentSwitched(B→B, id-3)` 且仅有一条 `HandoffDelivered(id-3)`，重启后 `binding_needs_handoff` 为 `false`，三段绑定均完整可查。 | Missing | 待 circus#1907 运行 2 实现后于运行 3 回填直接证据。 |

## Crash between rebuilt AgentSwitched and HandoffDelivered re-delivers transcript safely on restart

- 风险：同 Agent 重建在写入 `AgentSwitched { from == to }` 之后、写入 `HandoffDelivered` 之前发生进程崩溃或写失败；若重启后因 `from == to` 跳过交接检查，将存在未送达或需重交场景下漏掉上下文的风险；同时 `render_handoff` 生成转写若直接套用跨 Agent 模板，会输出误导性的「从 X 切换到 X」。
- 前置状态：情形一：历史 JSONL 包含同 Agent 重建写入的 `AgentSwitched { from: A, to: A, agent_session_id: "id-2" }`，但其后缺少配对的 `HandoffDelivered`（模拟两行之间崩溃或第二行写失败），且会话已有历史对话回合；情形二：历史 JSONL 包含一次同 Agent 重建（`from == to`）与一次跨 Agent 切换（`from != to`）。
- 触发：情形一重启加载历史并检查 `binding_needs_handoff` 及下条 prompt 构造；情形二调用 `render_handoff` 生成交接转写文本。
- 必须成立：情形一 `binding_needs_handoff` 返回 `true`，重启后的下条 prompt 仍注入 `<ora_session_handoff>` 转写（安全方向，宁可多注入一次不漏上下文），交付成功后补写 `HandoffDelivered` 并结清欠账；情形二 `render_handoff` 对 `from == to` 不输出 `"moved from A to A"`，改为准确说明同一 Agent 重建会话（或省略切换提示），而 `from != to` 仍保留跨 Agent 切换说明。
- 禁止结果：两行间崩溃后重启静默跳过交接；`render_handoff` 向后续 Agent 输出「从同一 Agent 切换到同一 Agent」的错误描述。
- 决策依据：同 Agent 重建绑定历史决策 D1、D3，不变量 4、6。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| JSONL 尾部存在未配对 `AgentSwitched { from == to }` 时，断言重启后 `binding_needs_handoff` 为 `true` 且下条 prompt 重新注入历史转写并在接受后补写 `HandoffDelivered`。 | Missing | 待 circus#1907 运行 2 实现后于运行 3 回填直接证据。 |
| `render_handoff` 对 `from == to` 的 `AgentSwitched` 断言不出现 `"moved from <A> to <A>"`，同时断言 `from != to` 仍保留原有跨 Agent 切换说明。 | Missing | 待 circus#1907 运行 2 实现后于运行 3 回填直接证据。 |

## Pre-upgrade unrecorded rebuilds remain readable without fabricating lost bindings

- 风险：升级前已经发生过未记录同 Agent 重建的既有会话，其 JSONL 仅有 `Meta(A, id-1)` 而没有中间被覆盖的 `id-2`；升级后再次重建写入 `AgentSwitched(A→A, id-3)` 时，不得破坏既有 `bindings` 链校验、不得要求升级 `SCHEMA_VERSION` 或改写旧文件，也不得伪造或追补早已丢失的 `id-2`。
- 前置状态：既有会话的 JSONL（`schemaVersion: 2`）仅有 `Meta(A, id-1)`，SQLite 当前行曾在升级前先后变更为未记录的 `A/id-2`；升级后发生新一次同 Agent 重建提交 `A/id-3`，追加 `AgentSwitched(A→A, id-3)` 与 `HandoffDelivered(id-3)`。
- 触发：执行会话诊断绑定查询与原生会话归属投影。
- 必须成立：`SCHEMA_VERSION` 保持 `2`；诊断查询返回 `Readable` 与 `[history:0 (A, id-1), history:k (A, id-3, current)]`，不因中间曾存在未记录的 `id-2` 而降级为 `Incomplete`；升级前丢失的 `id-2` 不被伪造或追补进历史文件；`id-1` 与 `id-3` 在原生会话浏览器中均标 `origin: "ora"`。
- 禁止结果：升级后新重建使旧会话链校验失败报 `Incomplete`；改动旧历史 `Meta` 或升 `SCHEMA_VERSION` 破坏兼容性；伪造历史中不存在的旧绑定段。
- 决策依据：同 Agent 重建绑定历史决策 D2，不变量 5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 模拟升级前已有未记录重建覆盖的 v2 历史在升级后再重建，断言 `SCHEMA_VERSION == 2`、诊断绑定投影 `Readable` 且仅包含 `id-1` 与 `id-3`（不追补丢失的 `id-2`）、两者在原生浏览器均判 `ora`。 | Missing | 待 circus#1907 运行 2 实现后于运行 3 回填直接证据。 |
