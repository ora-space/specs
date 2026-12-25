---
status: proposed
---

# 交互式节点运行时交付物清单：宿主声明、人工确认后按已确认修订做确定性文件验收

本 ADR 在[交互式节点产出物声明](20261023-interactive-deliverable-contract.md) D5 预留的「运行时清单」位置落地：当根级平图的交互式 Agent 节点配置 `agentConfig.completion.checklist: true` 时，Agent 通过独立宿主工具在任意物理 attempt 声明或修订文件交付物清单，人在节点卡片显式确认某个修订后，清单持久化在节点运行的 `payload.deliverableChecklist`，完成门禁以与当前修订匹配的确认作为验收依据，只要 `current` 合法就按现场 workspace 与节点启动基线确定性校验每个清单项的存在性与 `mustChange`。本决策不从普通 assistant 文本解析清单，不引入 criteria 或模型判定，不验收非文件产出物；`Loop`/`Iteration` 容器内、`end_turn` 遗留节点、非交互节点与 Cloud/Node 执行端不在范围内。未启用清单的节点（含 v3–v9 旧图、旧快照与升级前已停靠的节点）行为完全不变，包括其首轮 `confirmInitialTurn + force` 规则。

本 ADR 当前为 `proposed`：不改变现有行为，不在本阶段编写或修改核心测试用例；评审通过转 `approved` 时再补充核心用例并登记索引，实现落地后转 `implemented` 并回填证据。基线为 specs `4bb47f18`（此前调研基于 `3e74f171`，两者 workflow 相关 ADR 语义一致）、desktop `a7cd2a0b`、cloud `2351391c`；正文中 `desktop@a7cd2a0b:<path>:<line>` 与 `cloud@2351391c:<path>:<line>` 均指这两版，实现前按最新 main 复核。

- **涉及**：`ora-application` 图模型、校验与 `schemaVersion: 10`（`agentConfig.completion.checklist`）；`ora-domain` 可组合宿主能力新增成员 `workflow_checklist`；`ora-db` 迁移（按 main 最新顺延，当前为 `0040`）与降级映射；`ora-backend` 宿主端点、声明存储与封存、指令注入、人工确认命令、完成门禁、判定绑定与恢复接线；`ora-contracts` blocker、冲突错误与 DTO；`workflow-mock` / `workflow-runtime` / `app-shell` 编辑器、投影、卡片与门控；中英文产品文档。
- **兼容边界**：
  - **配置与版本**：启用清单的图必须写 `agentConfig.schemaVersion: 10`；v10 是 v9 的超集，v4–v9 字段在 v10 下保持原语义；容器成员写 v10 但不带 `checklist` 仍然合法，只拒绝清单本身；旧版 Desktop 不支持高于 9 的版本，按既有版本门禁拒绝（fail-closed）。TypeScript 侧需先把逐版本枚举改为最低版本比较再引入 v10。
  - **适用范围**：仅根级平图 `interactive: true` 且显式 `completionSignal: "agent"` 的 Agent 节点；`foreach`/`while` 容器成员、`end_turn` 或缺省策略、非交互节点启用 `checklist` 一律在图校验阶段拒绝。
  - **持久化与降级**：`SessionHostCapabilities` 新增第 4 个成员 `workflow_checklist`，`sessions.host_capabilities` 的 `CHECK` 接受四个成员的全部 16 个子集；降级迁移把任何含 `workflow_checklist` 的组合归一为 `'none'`（fail-closed）；新迁移编号按 main 最新顺延（当前 `0040`，实现前再次核对）。[交接说明第二期（proposed）](20261221-handoff-records-and-loop-feedback.md)的 `workflow_records` 也会占用一个 `schemaVersion`；先合入 main 的一方使用 `v10`、`0040` 与 `workflow_task_verdict` 之后的下一个能力位置，后合入的顺延。
  - **Cloud 与旧端**：Cloud 发布/导入只执行 `schemaVersion == 3` 且按名拒绝非 null 的 `completion`（`cloud@2351391c:internal/core/workflow_graph.go:40,59-65,511-529`），v10 清单图会被既有门禁拒绝，无需修改 Cloud 代码；旧端拒绝 v10 图，打开磁盘上已停靠的 v10 运行时走既有 `InvalidPending`/`FailRun` 失败关闭路径。
  - **不迁移历史运行**：不追溯改变升级前已冻结的图或已停靠节点；未启用清单的节点不注入新工具、不读取新 payload 键、不新增 blockers。
- **不在本期**：criteria/自然语言模型判定、独立 Verifier/judge、非文件产出物验收、人工直接编辑清单条目、完整修订历史表与审计表、`Loop`/`Iteration` 容器内清单、Cloud/Node 执行对等、跨运行声明遵从率统计或遥测、非必要的新数据库表。

## 继承与修改

继承[交互式节点完成契约](20261021-interactive-node-completion.md)、[产出物声明](20261023-interactive-deliverable-contract.md)（下称产出物声明 ADR）、[首轮确认与异常停靠](20261102-first-turn-confirmation.md)（下称首轮确认 ADR）、[显式完成信号](20261110-agent-completion-signal.md)（下称完成信号 ADR）、[交互式任务判定](20261221-interactive-agent-task-verdict-blocking.md)（下称交互判定 ADR）、[循环内交互式 Agent](20261222-scoped-interactive-agent-completion.md)（下称 scoped interactive ADR）、[节点间交接说明](20261221-node-context-handoff.md)与[节点运行时编排](0-node-runtime-orchestration.md)（下称根决策）。

| 前序约定 | 处理 | 当前规则 |
| --- | --- | --- |
| 完成契约 D1 / D5：只有本轮 `EndTurn` 且无 blocker 才能完成；校验按状态 → turn key → digest → blockers；快照权威、`prepare` 只做一次性修复 | 继承，不变 | 清单门禁不改变四步顺序与快照权威；四个清单 blockers 是 `prepare` 时的 live blockers，与输出契约、静态 files、判定 blockers 并列，不写入 `payload.completion`（D6） |
| 产出物声明 D1：`completion` v1 只接受 `files`，`criteria`/`checklist` 在图校验阶段拒绝 | 修改 | `completion` 增加可选布尔 `checklist: true`；启用时要求 `schemaVersion: 10`、根级平图 `interactive: true` 且显式 `completionSignal: "agent"`；`files` 可省略，但 `files` 与 `checklist: true` 至少存在其一；`criteria` 继续拒绝（D1） |
| 产出物声明 D2 / D4 / D5：文件 blockers 在完成时按现场 workspace 判定且不写快照；基线缺失/不可判定降级为 `file_check_unavailable` warning；运行时清单留给后续决策 | 落实并扩展 | D5 预留的运行时清单由本 ADR 落地；只要 `current` 合法就检查清单 items（未确认也检查，与 `checklist_confirmation_pending` 并列）；清单项按现场 workspace 与节点启动基线判定，不可判定 `mustChange` 沿用 `file_check_unavailable` warning；清单 blockers 与静态 files 各自独立出 blocker（D2、D6、D7） |
| 产出物声明 D3 / D4：最小 glob 语义与基线覆盖规则 | 扩展（仅运行时清单） | 静态 `completion.files` 语义不变；运行时清单拒绝没有任何字面量段的模式，并为匹配文件数设上限（超出按观察不完整处理）；不可判定枚举四类，含基线缺失/损坏、`Declared` 且静态 files 不匹配、Git 忽略且静态 files 不匹配、启动时被忽略而运行中 `.gitignore` 变化后变为可见（需启动记录忽略范围或按无法判定处理）（D2、D7） |
| 产出物声明 D8 / Cloud 调度根决策 D2：Cloud 只执行 `schemaVersion == 3`，按名拒绝任何非 null `completion` | 继承，不变 | v10 与 `checklist` 被 Cloud 既有发布/导入门禁自动拒绝，不修改 Cloud 代码，保留核对与测试义务（D8） |
| 产出物声明 D7、scoped interactive ADR D1：`schemaVersion` 单调递增、旧端拒绝高版本；旧端打开已停靠的新版运行失败关闭 | 扩展 | 引入 `schemaVersion: 10`（v9 超集）；旧端解析 v10 拒绝，并沿用 `InvalidPending`/`FailRun` 先例失败关闭已停靠运行；不迁移历史运行（D1、D8） |
| 完成信号 ADR D1 / D2：宿主完成工具是独立宿主能力与独立端点，per-attempt token 绑定 `(nodeRunId, attemptId)`，不进入插件 MCP 白名单 | 扩展 | 新增第 4 个能力成员 `workflow_checklist`、独立端点 `/mcp/checklist/{server_token}` 与工具 `ora_declare_workflow_checklist`；checklist token 与完成/判定/handoff token 独立签发、轮换与撤销，不进入 `SessionMcpSelection::Explicit` 或插件 MCP 白名单（D3） |
| 完成信号 ADR D3 / D4 / D5：信号、确认、`force`、auto-accept 门禁与卡片动作矩阵 | 扩展 | 清单 blockers 与快照/输出/静态 files/判定 blockers 并列；`force` 可覆盖清单 blockers 但只写审计、不写确认；`autoAcceptAgentCompletion` 不能替人确认清单，被清单 blockers 拒绝后用户确认清单不会重新触发自动接受、仍需手动完成，清单已确认且后续回合无改动时自动接受可正常完成；`completion.ready` 定义不变（D5、D6、D9） |
| 完成信号 ADR D6 / D7：`requester` 由服务端按可信绑定派生；旧图/旧快照按 `completionPolicy` legacy 读取 | 继承，不变 | 清单不改变 `requester` 派生、信号绑定与 `completionPolicy` 语义（D6） |
| 首轮确认 ADR D2 / D3：`confirmInitialTurn` 只解除 `turn_unconfirmed`；`force` 不能覆盖 `turn_unconfirmed`；首轮无信号例外允许 `confirmInitialTurn + force` | 修改（仅对启用清单的节点） | 启用清单节点走收窄例外：快照确有 `turn_unconfirmed`，且排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后仍有至少一个 blocker（`checklist_confirmation_pending` 点名属于可覆盖 blocker）才允许同一请求带 `confirmInitialTurn + force`；只剩 `agent_confirmation_pending` 仍 `InvalidRequest`；未启用清单节点完全保持原规则（首轮有信号且只缺静态文件仍 `InvalidRequest`，静态文件同类问题另开事项）；`force` 仍不写确认（D6） |
| 交互判定 ADR D4：首轮有有效完成信号且存在判定 blocker 时允许 `confirmInitialTurn + force` | 修改（仅对启用清单的节点；其余保持原行为） | 交互判定 ADR D4 的判定例外在未启用清单节点保持完全不变；启用清单节点按统一收窄规则放行：排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后仍有至少一个 blocker（含 `checklist_confirmation_pending`）；`validate_first_turn_force_confirmation` 与 `prepare_completion` 两处均只在启用清单时走新规则；首轮有信号且无判定 blocker 并非彻底卡死（可继续当前步骤到下一轮再 force），但卡片必须提供 force 入口（D6、D9） |
| 交互判定 ADR D1–D5：`failureBlock` 仅 `completionSignal: agent`，判定三态、`declaredFiles` 过期绑定、通知与投影 | 继承并修改 | 停靠时先封存本轮清单，再用封存后的 `current.items` ∪ 静态 `completion.files` 计算 `taskVerdict.declaredFiles`（否则绑定上一版清单）；观察可合并一次，blockers 仍按来源分别判定；清单确认不解除判定 blockers，判定 blocker 也不解除清单 blockers；通知优先级与投影仍以判定为准（D6、D7） |
| 首轮确认 ADR D4 / D5 / D7：`parkKind` 分类、卡片矩阵、旧快照 legacy | 继承并明确 | 清单 blockers 是 live blockers，不参与 park 时的 `parkKind` 计算；卡片新增清单分支与优先级（未声明主操作「继续」、未确认主操作「确认清单」，两者次操作都是 force；异常停靠与判定 blocker 优先）；旧图与旧快照行为不变（D5、D9） |
| scoped interactive ADR D1–D5：容器内交互、`schemaVersion: 9`、共享位置守卫与恢复矩阵 | 不扩展，仅拒绝清单本身 | v1 图校验只拒绝 `foreach`/`while` 容器内启用 `checklist`；容器成员写 `schemaVersion: 10` 但不带 `checklist` 仍然合法；容器内清单、位置守卫、取消与恢复留后续 ADR（D1、D8） |
| 节点间交接说明 D1–D7：`handoff: true` 与完成/判定正交，可组合宿主能力集合、独立 per-attempt token 与 park 封存模式 | 继承，不变 | `checklist: true` 与 `handoff`、`completion.files` 正交；复用可组合能力集合、独立 token 与 park 原子封存模式（D3、D4） |
| 交接说明第二期（proposed）：新增 `workflow_records` 能力成员与迁移，按 main 最新编号顺延并扩展降级映射 | 协调 | `workflow_records` 也会占用一个 `schemaVersion`；先合入 main 的一方使用 `v10`、迁移 `0040` 与 `workflow_task_verdict` 之后的下一个能力位置，后合入的顺延；若两份都落地，5 成员为 32 子集，`CHECK` 与降级 `CASE` 统一重排；本 ADR 要求任何含 `workflow_checklist` 的组合降级 `'none'`（D8） |
| 根决策 D2 / D7：同一 run 的状态变化经 per-run 排他门与 SQLite 事务提交；提交后失效事件不携带状态、观察者重查持久状态 | 继承，不变 | 声明封存、人工确认与完成复核均在 per-run gate 与事务内提交；确认命令在 gate 内检查 `completing_node_runs`；投影只读 payload，不新增状态副本或独立推送通道（D4、D5） |

## 决策

### D1：配置与版本门禁：`completion.checklist: true` + `schemaVersion: 10`

1. **配置形状**：`agentConfig.completion` 增加可选布尔子字段 `checklist`，只有显式 `true` 才启用。`false`、`null` 与非布尔值一律按图校验错误拒绝，不做归一化；编辑器关闭开关时移除该键而不是写 `false`。未知子字段继续拒绝。
2. **共存规则**：`checklist: true` 时 `files` 可省略；`completion` 对象必须至少含 `files` 或 `checklist: true` 之一（空对象拒绝）；`files` 存在时仍为 1–32 条并保持既有路径、glob 与 `mustChange` 校验不变。`completion.criteria` 继续不支持并拒绝（沿用产出物声明 ADR D5）。
3. **适用范围**：启用 `checklist: true` 的节点必须是根级平图（非 `foreach`/`while` 容器成员）、`interactive: true` 且显式写 `completionSignal: "agent"`；非交互节点、自动 Agent 节点、容器内启用清单、缺省/`end_turn` 一律图校验拒绝。v10 是 v9 的超集：容器成员即使写 `schemaVersion: 10` 但不带 `checklist` 仍然合法，只拒绝清单本身；只有启用清单才额外要求根级平图与 `agent` 策略。
4. **版本门槛与 TS 校验**：声明 `checklist: true` 的图必须把 `agentConfig.schemaVersion` 写成 `10`；`checklist: true` 与低于 10 的版本组合直接拒绝。实现后 Rust/TS 解析接受缺省或 `3..=10`；v10 是 v9 的超集，v4–v9 字段在 v10 下继续合法。**TypeScript 侧大量逐版本枚举比较**（`desktop@a7cd2a0b:packages/workflow-mock/src/validation.ts:227-277` 的 `isWorkflowAgentConfig`、`desktop@a7cd2a0b:packages/app-shell/src/features/workflow-editor/workflow-transfer.ts:140-192` 对 `handoff`、`completion`、完成策略、`failureBlock` 的判断）不是 `>=`，都会拒绝 v10；实现前必须先把这些判断改为最低版本比较（`>=`）再补 `v10`，否则漏改任一处会让「清单 + 判定」或「清单 + 交接」无法保存或导入。`workflowAgentConfigVersion`（`desktop@a7cd2a0b:packages/workflow-mock/src/validation.ts:227-244`）必须先判断 `checklist` 并返回 `10`，否则会先回落到 4、6 或 7。编辑器、mock 与导入导出按节点所需最高能力版本取值，关闭清单后按既有最低能力版本规则回落。
5. **失败模式与边界**：旧端解析 `schemaVersion: 10` 按现有版本门禁显式拒绝（当前 Rust 只接受 `3..=9`，`desktop@a7cd2a0b:crates/application/src/workflow_run/engine/agent_config.rs:460-483`；TS `schemaVersion` 同样只到 9），不静默剥离 `checklist`。`files` 可选化会影响所有隐含「`completion` 必含 `files`」的校验器、编辑器、import 与 codec 路径；编辑器有三处会丢失或留下非法清单（删掉最后一个静态文件会移除整个 `completion`、关闭「交互」会保留 `completion`、切换到 `end_turn` 目前只拦截 `failureBlock`），必须在 D5 中同步修正，否则会出现「编辑器能写、图解析拒绝」或相反。

选择把开关放在 `completion` 下，是为了让 Cloud 既有两道门禁（只执行版本 3、按名拒绝 `completion`）自动覆盖，无需修改 Cloud 代码；同时 v10 是当前最高 9 的单调下一个版本，旧端天然 fail-closed。要求 `completionSignal: "agent"` 与交互判定 ADR D1 对 `failureBlock` 的先例一致：`end_turn` 没有显式完成意图，若允许它启用清单，每个提示或提问回合都会停在「清单未确认」，噪声不可接受。排除容器内是 v1 的范围选择：容器内清单还必须接入活动执行位置守卫、容器取消/`loopExit` 与 `active_interactive_waiting` 恢复校验（scoped interactive ADR D2–D4），不扩大这些矩阵，避免半套支持。

### D2：清单项形状与路径边界

1. **形状与不可撤回为空**：items 为 1–32 条对象，每条形如 `{ "path": "...", "mustChange"?: boolean, "description"?: "..." }`。**不设 `id`**：`path` 在清单内唯一，即稳定标识，重复 `path` 直接拒绝。**至少 1 项**意味着 Agent 不能把清单撤回成空清单（空 items 被拒绝），只能修订声明保留至少一项，或由用户 `force`。
2. **路径**：`path` 非空、不超过 512 UTF-8 字节，复用产出物声明 ADR D3 的最小路径/glob 语义与 `RelativeGlob`/`StrictRelativePath` 边界：支持 `*`（不跨 `/`）、`**`（完整路径段）、`?`；拒绝 `[]`、`{}`、反斜杠、以 `!` 开头的取反、嵌入其他段的 `**`、绝对路径、`..`、空段与 `.` 段、控制字符、平台保留名、盘符前缀、过深目录与超长路径段；大小写敏感、不做 Unicode 归一化；匹配只认运行 workspace 内实际存在的普通文件，目录、gitlink 与逃出 workspace 的符号链接不算匹配。**运行时清单额外拒绝没有任何字面量段的模式**（例如 `**`、`*`、`**/*`、`**/**`）：每个 `path` 至少包含一个带字面量字符（不含 `*` 或 `?`）的路径段，避免把 Git 忽略目录（如 `node_modules`）纳入逐文件摘要与判定 payload；静态 `files` 的 glob 语义不变。
3. **`mustChange`**：可选布尔，缺省 `false`；显式 `null` 按类型错误拒绝（与静态 `files` 一致）。
4. **`description`**：可选字符串，去首尾空白后须为 1–200 个 Unicode 标量，按去空白后的文本存储并参与 digest；空白、超长、控制字符或非字符串拒绝。它是纯展示文本，不渲染 Markdown/HTML，不参与控制流；200 标量上限在常规文本下满足 `CompletionMcpServer` 64 KiB 请求体与 10 秒连接预算（`desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/completion_server.rs:83-89,107-116`），实现前仍须按路径与 JSON 转义后的最坏字节校验预算，必要时应下调上限并写入契约。
5. **整体拒绝**：未知字段、显式 `null` 的 `mustChange`、重复 `path`、空 items、任一非法 item 都使整次声明被拒绝，不部分接受、不静默归一化、不覆盖该 attempt 此前已接受的合法声明（D3）。
6. **匹配规模上限**：对清单项及判定绑定的合并观察设置匹配文件数上限（初始建议每项 4096 个匹配文件；转 `approved` 前由 reviewer 定稿并写入契约，见「风险与迁移」）；超出上限时整个观察按不完整处理（D7），不得截断后继续当作完整观察，也不得据此报告缺失或未变更。
7. **共存与非文件边界**：静态 `completion.files` 与运行时清单可同时配置，两者独立校验、各自产生 blocker（来源可辨，D6）；同一路径可同时被静态声明与清单声明。非文件产出物不在 v1；未来若增加非文件 `kind`，按 superset 扩展 items，不改变 `path` 作为唯一标识的规则。

不设 `id` 是因为 v1 没有跨修订稳定引用的消费方：UI 以 `path` 为键、`path` 唯一、未来需要非文件项时可再按 superset 增加 `id` 或 `kind`；去掉它可以减少 schema、mock/transfer/editor 与 Agent 调用负担。拒绝无字面量段模式与设匹配上限是因为若不加限制 Agent 可声明 `**`，而观察范围含 Git 忽略文件：不加限制会对 `node_modules` 等目录逐文件计算摘要、在启用判定时把全部路径写入 payload，且发生在用户确认之前。代价是新的用户可见 `description` 文本需要转义、双语与长度约束，且 Rust、TypeScript、mock、transfer、codec 与编辑器校验链必须同步。

### D3：宿主能力、端点、token 与指令注入

1. **能力成员**：`SessionHostCapabilities` 新增第四个成员 `WorkflowChecklist`（wire/database 值 `workflow_checklist`），固定规范顺序在 `workflow_completion`、`workflow_handoff`、`workflow_task_verdict` 之后：`workflow_completion,workflow_handoff,workflow_task_verdict,workflow_checklist`；空集仍为 `'none'`。`RuntimeOnly` 仍使自动会话持久化为 `'none'`。根级交互式节点启用 `checklist: true` 且 `completionSignal: "agent"` 时，能力集合包含 `workflow_completion` 与 `workflow_checklist`；同时开启 `failureBlock` 时加入 `workflow_task_verdict`，同时开启 `handoff` 时加入 `workflow_handoff`。
2. **接线点**：能力恢复与视图必须覆盖新成员：`SessionMcpHost::for_capabilities`、`supports_capability`、`with_host_servers`（`desktop@a7cd2a0b:crates/backend/src/session_setup/mcp/host.rs:64-145`）、`bootstrap.rs` 注册的宿主 HTTP server（`ora-workflow-checklist`）（`desktop@a7cd2a0b:crates/backend/src/bootstrap.rs:209-251`）、`agent-runtime/src/start.rs` 的启动可用性校验（`desktop@a7cd2a0b:crates/agent-runtime/src/start.rs:165-186`）与 `view_for_session` 的单成员/组合视图（`desktop@a7cd2a0b:crates/agent-runtime/src/host.rs:204-230`；组合集合走 `composed_view`，单成员分支需补 checklist）。重启懒恢复后已启用的节点必须仍能获得声明工具；否则新回合无法声明，已确认清单仍可完成但行为退化为只能 force 或沿用旧声明。
3. **端点与工具**：`CompletionMcpServer` 新增独立路由 `/mcp/checklist/{server_token}`，`tools/list` 只暴露工具 `ora_declare_workflow_checklist`，与 `/mcp/{server_token}`（完成）、`/mcp/verdict/{server_token}`（判定）与 `/mcp/handoff/{server_token}`（交接）隔离；无关路径返回 401 与路由隔离见 `desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/completion_server.rs:107-116`，现有 `HostTool` 三成员见同文件 `:200-206`。请求体沿用 64 KiB 上限与 10 秒连接预算。
4. **工具契约**：请求 `{ "attemptToken": "...", "items": [...] }`；成功响应为 `{ "accepted": true, "declarationId": "..." }`；失败返回 `isError: true` 与稳定原因（例如 `unknown attempt token`、`stale_attempt`、`not_awaiting`、`invalid checklist arguments: ...`、`duplicate path ...`）。同一 attempt 内多次合法调用以最后一次为准，同内容重复调用幂等返回同一 `declarationId`，非法调用不覆盖此前合法声明，不产生声明/修订/副作用。工具响应不分配最终 `revision`（修订在 park 封存时确定），只确认本次 attempt 的声明已接受。
5. **token 与隔离**：每次物理发送前由宿主签发 checklist 专用 per-attempt token，绑定 `(nodeRunId, attemptId)`，与完成、判定、交接 token 各自独立、互不通用；重发、静默重试、人工续轮先撤销旧 token 再签发新 token；旧 attempt、旧 token、跨节点调用返回 `stale_attempt` 或 `not_awaiting`，不改变状态、不产生修订、不影响既有确认。工具不接受 node/run 参数，完全从 token 解析身份。取消、节点离开 `Pending`/`Running`、运行取消、`loopExit` 与调试撤回都必须撤销 token 并清理挂起声明；封存与撤销在同一串行锁内完成，避免取消提交后仍写入挂起声明；基础设施注入失败按运行期技术故障处理，绝不伪装为「已声明」。重试与调试替换产生的新 nodeRun 使用新的 payload，不继承旧 nodeRun 的清单或确认；旧行保持只读历史。
6. **指令注入**：在现有 host-only 步骤边界指令中追加声明块，并附当前已封存清单与确认状态（`current` 的路径/摘要、`revision`/digest、是否已确认或旧确认已失效），说明调用时机（首轮即要求声明，后续可修订）、字段与限制、token 传递方式、最后合法调用生效、**没有变化就不要重复声明**、上一轮因停止/超时/失败被丢弃的声明未生效、不得把声明当作完成、不得写入凭据。指令块不进入用户保存的 prompt、对话转写、`SessionMcpSelection::Explicit`、冻结图 `mcps`、插件 MCP 白名单或用户 `outputContract`。不因 `http_mcp_supported == false` 拒绝注入或伪装成功（与完成信号/判定一致）：不支持 HTTP MCP 的 Agent 表现为从未声明，完成时返回 `checklist_missing`，用户可继续对话或 force。
7. **与 `workflow_records` 的协调**：交接说明第二期（proposed）同样计划新增能力成员 `workflow_records`、迁移与一个 `schemaVersion`。两份 ADR 的成员都追加在 `workflow_task_verdict` 之后；先合入 main 的一方使用 `v10`、`0040` 与下一个能力位置，后合入的顺延（D8）。两份 PR 分别合入时：先合入者的迁移建立其声明的能力取值与 `CHECK`/降级 `CASE`；后合入者在下一个迁移编号中把 `CHECK` 扩展为 5 成员 32 子集、固定 `workflow_records` 与 `workflow_checklist` 的先后顺序并同步重排降级 `CASE`。只有两者刻意作为同一个 PR 合入时才共用一个迁移统一重排。

独立端点让声明可以单独撤销、单独审计，并防止声明冒充完成；不进入插件 MCP 白名单保持「空 `Explicit` 不注入任何插件 MCP」的语义。

### D4：声明时机、修订、人工确认与幂等

1. **声明时机**：任意物理 attempt（自动首轮或人类续轮）都可声明或修订清单，首轮指令优先要求声明；同 attempt 以最后一次合法调用为准。v1 只由 Agent 声明/修订，人只确认，不提供人工编辑条目的 API。
2. **封存条件**：只有当该 attempt 结算为已定型回合（存在 `turnKey`、非 provisional、`StopReason` 为 `EndTurn` 且非 `turn_unknown`）时，才在 park 事务内原子封存挂起声明；失败、取消、超时、流断开、重发、`turn_unknown` 与 provisional 尝试丢弃挂起声明，且不覆盖此前已封存的 `current`/`confirmation`（与 handoff/verdict 的封存位置一致：`desktop@a7cd2a0b:crates/backend/src/workflow/run/executor/first_turn_park.rs:100-135`、`desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/session.rs:346-440`）。
3. **修订、规范化与 digest**：`revision` 在 nodeRun 内从 1 起单调递增；规范化 items 时**按 `path` 排序**（`path` 唯一，条目顺序无业务含义），`mustChange` 缺省归一为 `false`，`description` 去首尾空白后**保留在 digest 中**；`digest` 是规范化 items 的 SHA-256。因此仅条目换序或描述空白差异不改变 digest（同 digest 幂等 no-op），而 `description` 内容变化会改变 digest、生成新修订并使旧确认失效。封存时写入 `current { revision, declarationId, attemptId, turnKey, declaredAt, digest, items }`。若新声明的 digest 与当前 `current` 相同：幂等 no-op，不升 revision、不重写 `current`、不清除已有确认；若不同：封存为 `revision + 1`，旧 `confirmation` 保留在 payload 中作为历史，但按 D5 的有效确认条件失效。**损坏替换**：既有 `deliverableChecklist` 或 `current` 损坏、无法解析时视同不存在，新声明封存以 `revision: 1` 整体替换该顶层键并清空 `confirmation`，不能与坏数据合并。
4. **人工确认命令**：新增独立命令 `confirmWorkflowNodeChecklist`，请求为 `{ runId, nodeId, nodeRunId, revision, digest }`。确认只在 run `Running`、节点 `Pending`、请求的 run/node/nodeRun 匹配、活动交互位置与调试栅栏有效、且 payload 中 `current` 完整合法时生效；人工可在节点处于 `Pending` 且已有 `current` 时提前确认，不必等待完成信号。确认写入 `deliverableChecklist.confirmation = { revision, digest, by: "human", at, items }`，其中 `items` 是**确认时 `current.items` 的规范化快照**（最多 32 项，形状同 `current.items`），用于展示相对当前清单的增/删/改；`at` 为 epoch 毫秒。确认不推进节点、不写 `completion_forced`、不改写 `payload.completion`、不完成节点；UI 可将确认与完成分为两次顺序调用。
5. **并发、错误与幂等**：确认命令在 per-run gate 内校验，并在 gate 内检查 `completing_node_runs`；命中返回 `WorkflowNodeNotAwaitingInput`（与 `begin_human_turn` 一致）。原因：完成流程只在认领与提交时持有 gate，`prepare_completion` 在 gate 外执行；若确认在 `prepare` 算出「清单未确认」之后、提交之前写入，会出现 `completion_forced` 记「清单未确认」而 payload 已有确认记录。确认命令返回规则如下：
   - 节点未启用清单：`WorkflowNodeNotAwaitingInput`，不写状态；
   - 节点不在 `Pending`、`nodeRunId` 不匹配、被调试栅栏阻断或命中 `completing_node_runs`：`WorkflowNodeNotAwaitingInput`；
   - payload 中 `current` 缺失、损坏或非法：`WorkflowNodeIncomplete` 并列出 `checklist_missing`（按 D5/D6 的 fail-closed 语义），不写状态；
   - `current` 合法但 `revision` 或 `digest` 与当前不一致（包括旧修订确认）：`WorkflowNodeChecklistChanged`，携带 `nodeId` 与 expected/actual `revision`、`digest`（形态对齐 `WorkflowNodeSignalChanged`，`desktop@a7cd2a0b:crates/contracts/src/error.rs:288-296,590-593`），不写状态；
   - 同一 `revision + digest` 重复确认：幂等成功，不重写确认时间与 `items` 快照；成功时写入确认并**返回更新后的运行详情/投影（新 run）**，同时在提交后发布既有 run 失效事件，让其他入口/视图重查持久状态，不新增独立推送通道。
   确认与继续对话、完成、取消或新回合并发时由 per-run gate 串行裁决，先提交者生效；若确认先提交，完成认领后的 `prepare` 会读到新确认；若完成先认领，确认在 gate 内被 `completing_node_runs` 拒绝。
6. **确认语义与来源**：确认绑定的是「当前修订」（`revision + digest`），不是「用户看过」这一模糊事实；确认后 Agent 再修订会把节点退回未确认，需重新确认，避免「确认即永久冻结」逼用户 force。`confirmation.items` 快照让卡片能够展示相对当前 `current` 的增/删/改，而不是只提示「清单已更新」。单一写者（Agent 声明、人确认）保持 `attemptId`/`turnKey`/`declaredAt` 来源可追溯。代价是只保留当前修订与最近一次确认（及确认时 items 快照），没有完整修订历史；若需要完整审计表或人工编辑，另立后续决策。

### D5：权威持久化、有效确认与投影边界

1. **持久化位置**：清单权威数据放在节点运行 `payload` 的顶层键 `deliverableChecklist`（与 `completionPolicy`、`agentSignal`、`handoff`、`completion_forced`、`taskVerdict` 同级），不放进 `payload.completion`，不写 workspace 文件，不新建 SQLite 表；本决策不新增数据库表或列（能力成员迁移见 D8）。形状如下：

   ```json
   "deliverableChecklist": {
     "current": {
       "revision": 1,
       "declarationId": "uuid",
       "attemptId": "uuid",
       "turnKey": { "userSeq": 1, "endedSeq": 2 },
       "declaredAt": 1730000000000,
       "digest": "sha256:...",
       "items": [
         { "path": "reports/final.md", "mustChange": true, "description": "最终交付报告" }
       ]
     },
     "confirmation": {
       "revision": 1,
       "digest": "sha256:...",
       "by": "human",
       "at": 1730000005000,
       "items": [
         { "path": "reports/final.md", "mustChange": true, "description": "最终交付报告" }
       ]
     }
   }
   ```

2. **有效确认条件**：有效确认当且仅当 `current` 存在且完整合法、`confirmation` 存在且结构合法（revision、digest、`by: "human"`、`at` 与最多 32 项合法 `items` 快照），且 `confirmation.revision == current.revision` 与 `confirmation.digest == current.digest` 同时成立。旧修订或损坏的 `confirmation` 保留用于展示/审计但绝不生效；不保留无限历史修订。
3. **写入事务**：park 封存与 `Running → Pending` 状态迁移在同一 guarded `UPDATE`/事务内写入；本 attempt 没有新声明或回合未定型时不清空、不改写既有键，不产生「Pending 行有半截清单」；既有 `current` 损坏时，新声明以 `revision: 1` 整体替换 `deliverableChecklist` 并清空 `confirmation`。人工确认在 per-run gate 的 `Immediate` 事务内重读行、校验后只更新 `deliverableChecklist.confirmation`（不改变节点状态）。由于节点 payload 的 `json_patch` 是递归合并，封存与确认必须写完整对象或用显式 `null` 清理字段，并应有原子性与旧字段保留测试。
4. **与 `payload.completion` 的分工**：`payload.completion` 继续只表达本回合终态与停靠事实（`turnKey`、`stopReason`、快照 blockers/warnings、`outputDigest`、`taskVerdict` 等），清单确认不改写它；`payload.deliverableChecklist` 表达 nodeRun 级跨回合清单与人工确认事实。`prepare_completion` / `complete` 是唯一提交权威，在有效 blocker 集合里动态计算清单 blockers，不写回快照（D6）。
5. **`completion.ready` 与投影**：`completion.ready` 保持现有定义完全不变——快照 blockers 为空且非 provisional（`desktop@a7cd2a0b:packages/workflow-runtime/src/types.ts:514-554`、`desktop@a7cd2a0b:packages/app-shell/src/state/data/workflow-runs.ts:1378-1392`；沿用产出物声明 ADR D2/不变量 2）。另在节点状态新增 `checklist` 投影，状态取 `missing | unconfirmed | confirmed | invalid`（`missing`：无有效 `current`；`unconfirmed`：`current` 存在但无匹配确认；`confirmed`：`current` 与确认匹配；`invalid`：`deliverableChecklist` 存在但解析失败或字段非法），并透出 `revision`、`digest`、items、声明来源（`attemptId`/`turnKey`/`declaredAt`）与 `confirmation`（`by`/`at`/`items` 快照）；卡片据 `confirmation.items` 与 `current.items` 展示增/删/改差异。投影只读持久 payload，不读会话历史、不扫描 workspace；缺失、损坏或非法 payload 一律 fail-closed：投影绝不推导 `confirmed`（归入 `missing`/`invalid` 并给可读提示），后端完成门禁给 `checklist_missing`。
6. **重启与恢复**：已封存的 `current` 与 `confirmation` 随 `NodeRun.payload` 跨重启保留，投影可展示、已确认修订可直接用于完成验收，无需重新声明；内存 token 与挂起声明不跨进程。重启后继续对话的新 attempt 重新签发 token 并注入声明指令；若尚未声明，用户可继续对话让 Agent 声明或 force。**重试、调试替换产生的新 nodeRun 使用新的 payload，不继承旧 nodeRun 的清单与确认**；旧行只读。
7. **编辑器**：在 `completion` 配置区块增加 `checklist` 开关；仅根级平图交互式节点且 `completionSignal: "agent"` 可启用，启用时写入 `schemaVersion: 10`；对 `end_turn`、容器成员与非交互节点禁用并给出双语提示；关闭时移除 `checklist` 键，并按节点剩余字段按既有最低能力版本规则回落（例如仅剩静态 `files` 时回到 4）。实现必须同时修正现有三处行为：① 删除最后一个静态文件时保留 `completion.checklist: true`（`files` 可省略），不得把整个 `completion` 移除；② 关闭「交互」时同步移除 `checklist`（若 `completion` 仅剩清单则一并清理），不得留下非交互节点携带清单的非法图；③ 切换到 `end_turn` 时与 `failureBlock` 一样拦截/禁用（要求先关闭清单），不得保留 `end_turn + checklist`。中英文文案同步，非法配置就地提示。

把清单放在顶层键而不是 `payload.completion`，因为后者是每回合重写的停靠快照：确认发生在两次 park 之间，若改写快照会破坏「快照是 park 事实、已存 blockers 权威」的契约，`parse_completion_snapshot` 失败还会连带等待、恢复与投影。顶层键与现有 nodeRun 级 payload 字段同构，无需 DB 迁移。`completion.ready` 不计入清单门禁，是为了不改变既有 `WorkflowNodeCompletion` 契约与卡片状态机；代价是卡片各分支、右下角按钮与 Theater act card 必须同时读取 `checklist` 投影并按 D9 的优先级与门控处理，由后端 `complete` 拒绝兜底。

### D6：完成门禁、blockers、`force`、auto-accept 与首轮组合

1. **新增 blocker 种类**：新增 4 个 `WorkflowNodeCompletionBlockerKind`：`checklist_missing`、`checklist_confirmation_pending`、`checklist_item_missing`、`checklist_item_unchanged`；后两者携带 `params.path` 为原始声明（保留作者/Agent 写下的路径或 glob 原文，不展开成实际路径），形态与 `file_missing`/`file_unchanged` 一致。**不复用** `file_missing`/`file_unchanged`：静态 files 与运行时清单是两个独立来源，同一路径可能被两者同时声明，复用会让 `completion_forced.blockers` 审计与 UI 文案无法区分来源。四个清单 blocker 的判定结果**只在完成时于 `prepare_completion` 计算并作为 live blockers 返回，不写入停靠快照**（确认命令在 `current` 缺失/损坏时复用 `checklist_missing` 作为拒绝原因，同样不写快照）。
2. **校验顺序与算法**：完成校验顺序仍为状态 → turn key → digest → blockers；清单检查在 `prepare_completion` 中与静态 files 并列，产生 live blockers，**不写入 `payload.completion` 快照**。有效 blocker 集合依次包含快照 blockers、输出契约 blockers、静态 files blockers、清单 blockers、agent signal 门禁 blockers 与判定 blockers；既有 blockers 的相对顺序与语义不变，清单 blockers 排在静态 files 之后。
   1. 节点未启用 `checklist: true`：跳过全部清单逻辑；
   2. 解析 `payload.deliverableChecklist`：缺失、解析失败、字段非法或 `current` 缺失/不完整/不合法 → `checklist_missing`（不对损坏数据做项校验）；
   3. `current` 合法：若 `confirmation` 缺失、结构非法或 revision/digest 不匹配 → 追加 `checklist_confirmation_pending`；**无论是否确认，都按当前 workspace 与节点启动基线检查该修订 items**：缺失项 → `checklist_item_missing`；`mustChange: true` 且可判定为未变更 → `checklist_item_unchanged`；不可判定或观察不完整 → `file_check_unavailable` warning（D7）。未确认的清单会同时列出 `checklist_confirmation_pending` 与项 blockers，避免「先因未确认被拒、确认后再因文件缺失被拒一次」，也避免 force 审计漏掉当时已缺失的文件；项检查只会增加 blocker，不会让未确认的清单通过验收（与 D7 使用未确认 `items` 计算绑定一致）；
   4. 已确认的合法 `current` 同样检查 items（不追加 `checklist_confirmation_pending`）；
   5. 静态 `completion.files` 保持原顺序与原逻辑，独立产生 `file_missing` / `file_unchanged`；同一路径被两个来源声明时各自产生 blocker，来源可辨，UI 可按路径归并展示但审计保留全部条目；
   6. `failureBlock` 启用时判定 blockers 照常追加；清单确认不解除判定 blockers，判定 blocker 也不解除清单 blockers。
3. **普通完成与确认字段**：有效 blocker 集合非空且没有 `force` 时，普通完成返回 `WorkflowNodeIncomplete` 并列出完整 blockers（含清单 blockers）。`confirmAgentCompletion` 只解除 `agent_confirmation_pending`；`confirmInitialTurn` 只解除 `turn_unconfirmed`；两者都不能解除清单 blockers。人工确认清单也不解除快照、输出契约、静态 files 或判定 blockers。清单项不可判定的 `file_check_unavailable` warning 与静态 files warnings 合并去重：**停靠封存（或沿用有效 `current`）后立即按当时 workspace/基线计算清单 warning，并随 park 快照 warnings 原子写入**，使卡片在用户点击「确认清单」前就标明哪些项无法验证是否变更（现有 warning 只在点击完成时才算出，若没有其他 blocker 节点随即完成，用户看不到）；完成前才发现的 warning 继续由 `prepare` 做 guarded `Pending` 更新改善提前投影，最终随完成事务提交。
4. **`force`**：显式 `force: true` 可覆盖全部四个清单 blockers（与文件、判定 blockers 同列），沿用二次确认与 `completion_forced` 完整审计（`by`、实际覆盖的完整有效 blocker 集合、信号归属、服务端派生的 `requester`、`stop_cause` 等）。`force` **绝不写入清单确认、不伪造 `deliverableChecklist.confirmation`**；已存在的确认保留，`force` 审计记录被覆盖的项 blockers。有效 blocker 集合为空（含清单检查通过）时按普通完成、不写空审计；不得因快照 `completion.ready` 为真而跳过清单检查与审计。
5. **auto-accept**：`autoAcceptAgentCompletion: true` 明确**不能**自动确认清单。自动接受仍在本轮 park 后走同一完成门禁；因清单 blockers（或判定 blockers）被拒时保持 `Pending`、不重试、不写 `completion_forced`，沿用既有 deferred attention 逻辑（`desktop@a7cd2a0b:crates/backend/src/workflow/run/operations.rs:373-424`，`desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/completion.rs:645-687` 附近）。**被拒后用户确认清单不会重新触发自动接受**，仍需用户手动完成；若清单在本轮 park 时已确认且后续回合没有改动清单（同 digest no-op，确认仍有效），自动接受可按既有门禁正常完成。`payload.completion.confirmation.by = "auto"` 只用于 agent 完成信号的自动接受，绝不用于清单确认（清单确认始终 `by: "human"`）。
6. **首轮组合例外收窄**：当前 `validate_first_turn_force_confirmation`（`desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/completion.rs:257-280`）与 `prepare_completion` 的组合校验（`completion.rs:623-636`）只允许「首轮无信号」或「首轮有有效信号且存在判定 blocker」时同时发送 `confirmInitialTurn + force`。若不扩展，启用清单后首轮有有效完成信号、清单未声明/未确认且无判定 blocker 时，普通完成被清单 blockers 拒绝，`confirmInitialTurn` 又不写回快照，用户无法靠 force 完成。本 ADR **只对启用清单的节点**放开该例外，规则收窄为：
   - 快照确实存在 `turn_unconfirmed`；
   - 在有效 blocker 集合中排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 之后，**仍有至少 1 个 blocker**（`checklist_missing`、`checklist_confirmation_pending`、`checklist_item_missing`、`checklist_item_unchanged` 以及判定、静态文件、输出契约等都可构成剩余 blocker；**`checklist_confirmation_pending` 虽名似确认类，但属于可覆盖 blocker，必须点名计入**）；
   - 满足时允许同一请求带 `confirmInitialTurn: true` 与 `force: true`：`confirmInitialTurn` 解除 `turn_unconfirmed`，`force` 覆盖其余有效 blockers（包括仍存在的 `agent_confirmation_pending` 与清单 blockers），`requester` 按服务端可信绑定派生（有信号时 `agent`、保留 `agentSignal`、`confirmation: null`），`completion_forced.blockers` 记录实际覆盖的完整有效 blocker 集合且不含被确认解除的 `turn_unconfirmed`；
   - 若排除两项后**只剩 `agent_confirmation_pending` 或为空**，仍返回 `invalid_request`；这是必测负例（此时应使用普通首轮确认 + 信号确认完成，而不是 force）。没有 `turn_unconfirmed`、只有 `turn_unconfirmed` 等既有负例同样保持拒绝。
   `validate_first_turn_force_confirmation` 与 `prepare_completion` 两处必须同步识别启用清单的节点：仅在启用清单时走新规则；**未启用清单的节点行为完全不变**（继续沿用首轮确认 ADR D2/D3 与交互判定 ADR D4，包括首轮有信号且只缺静态文件仍返回 `invalid_request`；静态文件的同类问题另开事项，本决策不修）。首轮有信号且无判定 blocker 并非彻底卡死：用户仍可「继续当前步骤」进入下一轮（新回合不再有 `turn_unconfirmed`）再按非首轮规则 force；但界面必须为清单分支提供 force 入口（D9）。

### D7：与静态 files、任务判定、基线及 `mustChange` 的关系

1. **静态 `completion.files` 不变**：其路径、glob（含原有最小集合）、数量、`mustChange`、基线定向捕获与 blockers（`file_missing`/`file_unchanged`）语义完全保持产出物声明 ADR D1–D4；清单项只新增独立的一套检查（无字面量段模式拒绝与匹配上限仅作用于运行时清单及其合并观察），不改变静态 files 单独声明的校验、展示或强制审计。
2. **任务判定绑定顺序与组合**：启用 `failureBlock` 且同时启用清单时，停靠封存顺序固定为：**先封存本轮清单**得到封存后的 `current`（本回合无新声明则沿用既有 `current`），**再用该 `current.items` ∪ 静态 `completion.files` 计算 `taskVerdict.declaredFiles`**；否则会绑定上一版清单。观察可合并为一次（`observe_declared_worktree_files` 接受合并声明），但 `declared_files` 绑定与清单/静态 files blockers 仍按各自来源分别判定；完成复核使用同一集合（`desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/task_verdict.rs:91-160`）。封存不要求已确认；人工确认同一修订不改变集合，不会误报 `task_verdict_expired`；新回合修订清单会产生新快照与新判定，旧绑定随之作废。任一不一致、不可读、不可规范化或任一侧观察不完整/不可用都判定过期（fail-closed），不得用两侧空集合证明一致；清单 payload 损坏时先按 `checklist_missing` fail-closed，`declaredFiles` 侧按不完整处理为过期。未启用清单的旧节点没有 `deliverableChecklist`，保持原绑定集合与既有测试行为。
3. **声明规模与观察上限**：若不加 D2 限制，Agent 可声明 `**`，观察范围含 Git 忽略文件，会为 `node_modules` 等目录逐文件计算摘要，启用判定时还把全部路径写入 payload，且发生在用户确认前。除 D2 拒绝无字面量段模式外，对清单项及判定绑定的合并观察设置匹配文件数上限（初始建议每项 4096 个匹配文件，转 `approved` 前定稿）；**超出上限时整个观察按不完整处理**：不得把未覆盖路径判为缺失或未变更（受影响项记录 `file_check_unavailable` warning），启用 `failureBlock` 时 `declaredFiles` 侧 fail-closed 为 `task_verdict_expired`。此上限只影响清单项与 `declaredFiles` 合并观察；静态 `completion.files` 自身的 blockers 仍按 D7.1 独立计算并正常产生，不因合并观察超限而改变。
4. **运行时 `mustChange` 的基线可证明性**：静态 files 在节点启动时被定向捕获（`desktop@a7cd2a0b:crates/backend/src/workflow/run/worktree.rs:88-96,162-184`），运行时清单却是运行中才声明，不能假设启动基线覆盖了它。清单项 `mustChange: true` 只有在基线观测域**可证明覆盖**该路径时才判定「已变更/未变更」：仅当路径位于完整基线（`BaselineScope::Full` 覆盖的 Git-visible 文件，或静态声明定向捕获的文件）的观测域内，基线未含该路径才可解释为节点运行期间新建/变更。以下四类情况一律**无法判定**：
   1. 基线缺失或损坏；
   2. 基线范围为 `BaselineScope::Declared`，且静态 `completion.files` 不匹配该路径；
   3. 该路径被 Git 忽略，且静态 `completion.files` 不匹配该路径；
   4. 启动时该路径被 Git 忽略、且静态 `completion.files` 不匹配该路径，运行中 `.gitignore`/忽略规则变化后变为可见——启动基线未包含该文件，若按 `before == None` 会被误判为「已变更」，而它可能在启动前已存在。需要在启动时记录忽略范围（被忽略路径集合或忽略规则指纹），无法证明启动时忽略状态或忽略规则变化时按无法判定处理，不得把启动时已存在的旧文件因变为可见而判成新变更。
   对于匹配多个文件的 glob（如 `reports/*.md`）：只要任一已观测且被基线覆盖的匹配文件发生变化，即满足 `mustChange`；若没有已覆盖文件发生变化但存在不在观测域内的匹配文件，判为无法判定 warning；只有所有匹配路径均在观测域内且都未变更时才判 `checklist_item_unchanged`；存在性沿用「至少一个匹配普通文件」。
   凡是无法判定的项都记录 `file_check_unavailable` warning（非阻塞），存在性仍照常检查；**绝不**把「基线不含该路径」直接当作已变更（当前静态检查中 `before.is_none_or(|before| !before.same_content(after))` 会把 `before == None` 判为已变更，`desktop@a7cd2a0b:crates/backend/src/workflow/run/interactive/completion_files.rs:160-172`，该行为只对静态声明成立，不能用于运行中才出现的声明）。需要严格 `mustChange` 的 ignored 文件应同时写进静态 `completion.files`，在节点启动时被定向捕获。
5. **warning 时机与可观测**：不可判定/观察不完整的 warning 要在停靠时就算出，并随 park 快照 warnings 原子写入，在卡片「确认清单」之前展示，让用户在确认前知道哪些项无法验证是否变更；现有 warning 只在点击完成时才算出，若没有其他 blocker 节点随即完成，用户看不到。完成前才发现的 warning 仍沿用 `prepare` guarded `Pending` 修复与最终完成事务提交。不伪造阻塞，也不伪造变更；判定「观测域是否覆盖」与启动忽略范围的实现（读取 ignore 状态、记录被忽略路径或规则指纹、给基线保存观测域元数据）属于实现细节，但必须在实现前用真实 ignored 文件、超预算大文件、`.gitignore` 运行中变化、二进制、符号链接与逃逸链接验证。

### D8：能力持久化、迁移、降级、版本与范围边界

1. **能力持久化**：`SessionHostCapabilities` 四成员规范编码固定顺序 `workflow_completion,workflow_handoff,workflow_task_verdict,workflow_checklist`，无空格、逗号分隔，空集为 `'none'`（`desktop@a7cd2a0b:crates/domain/src/session.rs:106-180` 的位集合与 wire/database 编解码需扩展）。数据库 `sessions.host_capabilities` 的 `CHECK` 从三成员 8 子集扩为四成员全部 16 子集；既有 `'none'`、`'workflow_completion'`、`'workflow_handoff'`、`'workflow_completion,workflow_handoff'` 与含 `workflow_task_verdict` 的四个值语义不变；不新增表或列。
2. **迁移编号**：desktop 当前最新迁移是 `0039`（会话分支谱系的 `schema_v0039.rs`，由 `f724d606c` 引入并由 `schema.rs` 注册；`desktop@a7cd2a0b:crates/db/src/migration/schema.rs:40-41,87-88`），本事项早期草案设想的 `0039` 已被会话分支占用（20261023 产出物声明 ADR 本身不改数据库 schema、不新增迁移）。本 ADR 的新迁移按 main 最新顺延为 **`0040`**，实现与合并前再按最新 main 核对编号，不与其它在途迁移冲突。
3. **降级映射**：任何含 `workflow_checklist` 的组合（即使同时含 `workflow_completion`、`workflow_handoff` 或 `workflow_task_verdict`）一律归一为 `'none'`；不含 `workflow_checklist` 时沿用交互判定 ADR D2 的映射（含 `workflow_task_verdict` → `'none'`，含 `workflow_completion` → `'workflow_completion'`，仅 `workflow_handoff` → `'none'`）。理由：旧二进制不认识清单工具，若保留 `workflow_completion` 会让受清单约束的节点失去清单端点却仍可被普通确认放行（fail-open）；统一降为 `'none'` 使旧二进制没有任何宿主工具、节点不可普通完成（fail-closed）。这是有意的兼容性代价，迁移必须带 up/down 测试。
4. **与 `workflow_records` 的协调（先合入原则）**：交接说明第二期（proposed）也计划新增 `workflow_records` 成员与迁移，并且它也会占用一个 `agentConfig.schemaVersion`。**先合入 main 的一方使用 `v10`、迁移 `0040` 与 `workflow_task_verdict` 之后的下一个能力位置，后合入的顺延**（下一个 schemaVersion、下一个迁移编号、下一个能力位置）。本 ADR 按当前 main 以 `v10`、`0040`、`workflow_checklist` 为下一个能力位置编写；若 `workflow_records` 先合入，本 ADR 的版本号、迁移编号与能力成员顺序相应顺延，并在合并前同步更新本 ADR 与 `SessionHostCapabilities` 编码。若两者分别合入：先合入者的迁移建立其能力取值与 `CHECK`/降级 `CASE`；后合入者在下一个迁移编号中把 `CHECK` 扩展为 5 成员 32 子集、固定两成员先后顺序并同步重排降级 `CASE`；只有两者刻意在同一 PR 合入时才共用一个迁移统一重排。本 ADR 的降级要求（含 `workflow_checklist` → `'none'`）在合并后的 `CASE` 中保持不变，`workflow_records` 的映射按其 ADR 约定协调。
5. **旧端与 Cloud**：旧版 Desktop 解析 `schemaVersion: 10` 按既有版本门禁显式拒绝；旧端打开磁盘上已停靠的 v10 运行时，因冻结图无法解析且存在 `Pending`/`Running` 行而走 `InvalidPending`/`FailRun` 失败关闭并保全候选与文件证据（沿用 scoped interactive ADR D1.3 先例；旧二进制行为未实测，实现期需直接证据，见风险）。Cloud 只执行 `schemaVersion == 3` 且 `workflowUnsupportedAgentConfigFields` 含 `completion`（`cloud@2351391c:internal/core/workflow_graph.go:40,59-65,511-529`），v10 清单图在 Cloud 发布/导入处被拒绝，无需修改 Cloud 代码，但保留核对与测试义务。
6. **范围边界**：v1 仅根级平图交互式 Agent + `completionSignal: "agent"`；`foreach`/`while` 容器内启用 `checklist` 在图校验阶段拒绝（即使 scoped interactive ADR 已支持 v9 容器内交互，也不在本期扩展位置守卫、容器取消/`loopExit`、`active_interactive_waiting` 恢复与调试矩阵）；容器成员写 `schemaVersion: 10` 但不带 `checklist` 仍然合法，只拒绝清单本身。不做 Cloud/Node 执行对等，不迁移历史运行，不改变未启用清单节点的恢复与能力持久化行为。

### D9：投影、卡片、编辑器、契约与文档

1. **投影**：`packages/workflow-runtime/src/types.ts` 新增 `WorkflowNodeDeliverableChecklist` 类型并挂入 `GraphWorkflowNodeState`，包含 D5 的 `status`、`revision`、`digest`、items、声明来源与确认信息（含 `confirmation.items` 快照及相对当前 `current` 的增/删/改差异）；`packages/app-shell/src/state/data/workflow-runs.ts` 的 payload 解析读取 `deliverableChecklist`，容错解析、未知/非法值 fail-closed（不推导成 `confirmed`），`parseCompletion` 保持既有字段与 `ready` 计算不变。投影只读 payload，不读历史、不扫 workspace、不读 `taskVerdict` 的模型输出。
2. **卡片分支与门控（不只是 `ready` 门控）**：启用清单的节点都是 `agent` 策略，停靠时必有 `agent_signal_pending`、`agent_confirmation_pending` 或异常/精确 blocker 之一（首轮还叠加 `turn_unconfirmed`），`completion.ready` 在等待期间本来就不会为真。真正要改的是 `requiresAgentConfirmation` 路径（`desktop@a7cd2a0b:packages/app-shell/src/features/workflow-run/run-node-session-chat.tsx:157,242-244`）：当前 `completionActionable` 因 `requiresAgentConfirmation` 为真而启用右下角按钮，卡片显示「确认并完成」，且**该分支当前没有 force 按钮**。启用清单后必须比照判定 blocker 增加清单分支：
   - 清单区块始终展示条目 `path`/`description`/`mustChange`、声明来源（可折叠）、确认状态与时间、确认时与当前清单的增/删/改 diff，以及 park 时算出的清单 warning（如哪些项无法验证是否变更，需在「确认清单」前可见）；无声明/损坏时显示等待声明或 fail-closed 提示。
   - 清单 `missing` 或 `invalid`（未声明/损坏）：卡片主操作「继续」（当前步骤），次操作「仍然完成（force，二次确认）」，不显示「确认并完成」，右下角普通完成按钮禁用。
   - 清单 `unconfirmed`（含确认已陈旧）：卡片主操作「确认清单」（调用 `confirmWorkflowNodeChecklist`，绑定当前 `revision + digest`），次操作「仍然完成（force，二次确认）」，不显示「确认并完成」，右下角普通完成按钮禁用；卡片用 `confirmation.items` 与 `current.items` 的 diff 显示发生了什么变化，不能只提示「清单已更新」；确认成功后刷新为已确认状态并清除旧的未确认提示（继续对话仍可通过会话输入框补充提示）。
   - 清单 `confirmed`：恢复既有分支（首轮确认、agent 信号「确认并完成」/等待信号、`ready` 普通完成）；完成若因 `checklist_item_missing`/`checklist_item_unchanged` 被拒，在卡片列出项 blockers。
   - **优先级**：异常停靠（`parkKind = abnormal` 或精确 stop/output blocker）最高，主操作「继续」、次操作 force，不显示普通确认完成；判定 blocker（`task_verdict_failed`/`task_verdict_missing`/`task_verdict_expired`）次之，按交互判定 ADR D4 显示「继续 + force」，不显示「确认并完成」；随后是清单 `missing`/`invalid`/`unconfirmed` 分支（主操作继续或确认清单，次操作 force），优先于首轮确认、agent 信号「确认并完成」与等待信号分支；清单 `confirmed` 后再按既有的首轮确认 → agent 确认/等待信号 → ready 普通完成顺序。清单区块在异常/判定分支仍展示状态、warnings 与确认动作（确认本身不推进节点，不改变异常/判定阻断）。
   - **完成入口清单**：卡片各分支按钮、右下角完成按钮、force 对话框（二次确认 + 完整审计说明）、`autoAcceptAgentCompletion`、直接调用完成 API；**没有批量完成入口**。后端门禁兜底自动接受与直接 API；前端所有入口不得仅凭 `completion.ready` 或 `requiresAgentConfirmation` 启用普通完成，启用清单节点还需 `checklist.status === "confirmed"`。
   - **force 对话框**：按被覆盖的清单 blockers（`checklist_missing`、`checklist_confirmation_pending`、`checklist_item_missing`、`checklist_item_unchanged`）说明后果与留痕；首轮停靠时仍随请求携带 `confirmInitialTurn: true`；不因输出契约不满足而禁用 force（沿用交互判定 ADR D4）。
   - **拒绝原因过期判断**：当前卡片用 `completionTurnIdentity = nodeRunId:userSeq:endedSeq`（`run-node-session-chat.tsx:198-200`）判断上次拒绝提示是否过期；确认清单不产生新回合，必须把 `current.revision`、`current.digest` 与确认匹配状态（或 `checklist.status`）纳入 identity（或确认成功后清除 rejection），否则旧的「清单未确认」或清单项 blockers 提示会一直留在卡片上。新回合、新修订、确认成功、清单项补齐后的新投影都会让旧提示失效。
3. **契约同步**：`crates/contracts/src/error.rs` 的 `WorkflowNodeCompletionBlockerKind`（`desktop@a7cd2a0b:crates/contracts/src/error.rs:295-320`）、TS union（`desktop@a7cd2a0b:packages/workflow-runtime/src/types.ts:436-451`）、`WorkflowNodeCompletionBlockerParams`、`WorkflowNodeIncomplete` 渲染与双语本地化文案加入 4 个清单 blocker；新增错误 `WorkflowNodeChecklistChanged` 及其 params/DTO/schema 生成（`crates/contracts` 与 `packages/contracts`）。四个清单 blocker 只在完成时计算、不写入停靠快照（确认命令在缺失/损坏时复用 `checklist_missing` 作为拒绝原因，也不写快照），**因此 `normalizeCompletionBlockerKind` 不需要改动**（现有 `file_missing`/`file_unchanged` 也不在该列表里）；需要改的是拒绝结果的文案映射（如 `completionBlockerReasonKey`、`WorkflowNodeIncomplete` 消息渲染与中英文翻译）。若未来实现让清单 blocker 进入停靠快照，才需要扩展该归一化，否则未知 kind 会被读成 `turn_unknown`。
4. **校验链、传输与版本工具**：`workflow-mock` 与 `workflow-transfer` 扩展 `schemaVersion` 至 10、`completion.checklist` 与 `files` 组合/范围校验、无字面量段模式拒绝与匹配上限、新 blocker/错误类型；按 D1 先把 TS 逐版本枚举比较改为最低版本比较（`validation.ts` 的 `isWorkflowAgentConfig`、`workflow-transfer.ts` 的 `handoff`/`completion`/完成策略/`failureBlock` 检查）并让 `workflowAgentConfigVersion` 最先判断清单，否则同时启用清单与判定或交接会无法保存/导入；图 codec 往返与编辑器规范化保持原值交给校验器（不静默丢弃非法值）；编辑器三处清单丢失/非法行为按 D5/D7 修正。确认命令的 handler/route 按现有完成命令同层路径注册。Rust/TS/mock/transfer/codec/editor 必须一致。
5. **产品文档与词汇**：实现落地时更新 `docs/workflows/workflow-runs.md:265` 与 `workflow-runs.zh.md:86` 中「`criteria`/`checklist` 未支持被拒绝」的句子，改为引用本 ADR 的 v10 运行时清单规则、宿主工具、确认、force 与恢复边界；在共享词汇表 `domain/glossary.md` 补充「运行时交付物清单」词条；中英文案与编辑器提示同步。
6. **可观测范围**：v1 不做跨运行声明遵从率统计、遥测或独立观测管线；只保证功能状态可观察——投影展示 `missing / unconfirmed / confirmed / invalid`、确认 diff 与 warning，完成拒绝返回稳定 blocker kinds，`completion_forced` 记录完整覆盖集合。Agent 不调用工具或 `http_mcp_supported == false` 时表现为未声明 → `checklist_missing`，可继续对话或 force；不因不支持 HTTP MCP 而拒绝注入或伪装成功。

## 不变量

1. 未启用清单的节点（v3–v9 旧图、旧快照、升级前已停靠节点、无 `checklist` 字段的 v10 图）行为完全不变：不注入清单端点/工具/指令/token，不读取 `deliverableChecklist`，不新增 blockers，`schemaVersion` 不因清单提升，首轮 `confirmInitialTurn + force` 等既有规则也不变。
2. 启用清单的节点必须同时满足：根级平图、`interactive: true`、显式 `completionSignal: "agent"`、`completion.checklist: true`、`agentConfig.schemaVersion: 10`；非交互、`end_turn`/缺省策略、`foreach`/`while` 容器成员启用 `checklist`、`false`/`null`/非布尔或未知子字段在图校验阶段拒绝；容器成员写 v10 但不带 `checklist` 仍然合法；`files` 出现时为 1–32 条，`files` 与 `checklist: true` 至少存在其一，`criteria` 继续被拒绝。
3. 清单项必须为 `{path, mustChange?, description?}`，共 1–32 项（Agent 不能撤回成空清单）；`path` 非空且 ≤512 UTF-8 字节、符合最小路径/glob 集合、不含没有任何字面量段的模式、不重复；`mustChange` 缺省 `false`、显式 `null` 拒绝；`description` 去首尾空白后 1–200 Unicode 标量纯文本；匹配文件数受上限约束，超出按观察不完整；非法声明整体拒绝，不部分接受、不覆盖该 attempt 此前的合法声明。
4. 清单只由宿主工具 `ora_declare_workflow_checklist`（`/mcp/checklist/{server_token}`）声明；工具只记录悬而未决意图，不置完成信号、不完成节点、不改变 `completion.ready`；工具不进入 `SessionMcpSelection::Explicit`、冻结图 `mcps`、插件 MCP 白名单或用户 `outputContract`；每轮 host-only 指令附当前清单与确认状态、要求无变化不重复声明并说明上一轮被丢弃的声明未生效，指令块不写入用户 prompt 与对话转写；`http_mcp_supported == false` 不改变注入决策、不伪装成功。
5. 清单 token 绑定单个 attempt 的 `(nodeRunId, attemptId)`，与完成、判定、交接 token 独立且互不通用；每次物理发送轮换 token，重发/续轮/取消/离开 `Pending`/`Running`/运行取消/`loopExit`/调试撤回撤销 token 并清理挂起声明；迟到、旧 token、跨节点调用返回 `stale_attempt`/`not_awaiting` 且不改变任何状态；重试、调试替换产生的新 nodeRun 不继承旧清单与确认。
6. 只有定型 `EndTurn`（存在 `turnKey`、非 provisional、非 `turn_unknown`）的 attempt 在 park 的同一原子事务封存挂起声明；失败、取消、超时、流断开、重发、`turn_unknown`、provisional 尝试丢弃挂起声明，不覆盖已封存的 `current`/`confirmation`，不写出半截修订；既有 `current` 损坏时新声明以 `revision: 1` 整体替换 `deliverableChecklist` 并清空确认，不与坏数据合并。
7. `revision` 在 nodeRun 内从 1 单调递增；规范化 items 按 `path` 排序、`mustChange` 归一化、`description` 去首尾空白后保留在 digest 中，`digest` 为其 SHA-256；仅条目换序或描述空白差异不改变 digest（同 digest 幂等 no-op，不升 revision、不重写 `current`、不清确认）；`description` 内容变化改变 digest 并封存为 `revision + 1`；新修订使旧确认保留但失效，旧确认绝不用于新修订。
8. 人工确认绑定 `nodeRunId + revision + digest`，且仅在 run `Running`、节点 `Pending`、活动交互位置与调试栅栏有效、未命中 `completing_node_runs` 时生效；同一修订重复确认幂等成功，陈旧修订/摘要返回 `WorkflowNodeChecklistChanged` 且不写状态；`current` 缺失/损坏返回 `WorkflowNodeIncomplete` 列出 `checklist_missing`；未启用清单节点或非 `Pending`/错 `nodeRunId`/被 fence/完成认领中返回 `WorkflowNodeNotAwaitingInput`；确认不推进节点、不写 `completion_forced`、不改写 `payload.completion`、不伪造完成；`confirmation` 保存确认时的 `items` 快照（最多 32 项）；确认成功返回新 run 并发布既有 run 失效事件。
9. 权威清单只保存在节点运行 `payload.deliverableChecklist` 顶层键；`payload.completion` 仍只表达本回合停靠事实且不被确认改写；有效确认当且仅当 `current` 合法、`confirmation` 结构合法且 `confirmation.revision == current.revision` 与 `confirmation.digest == current.digest` 同时成立；不新增数据库表；重启保留 `current`/`confirmation`，内存 token 与挂起声明不跨进程；缺失、损坏或非法 payload 一律 fail-closed，投影绝不推导 `confirmed`，并据 `confirmation.items` 与 `current.items` 展示增/删/改。
10. 完成门禁以匹配确认的当前修订为唯一验收依据；只要 `current` 合法就检查 items，未确认时与 `checklist_confirmation_pending` 一起列出项 blockers（项检查只增加 blocker、不会让未确认清单通过验收）；四个清单 blocker 只在完成时计算、作为 live blockers 与快照、输出契约、静态 files、判定 blockers 并列产生、来源可辨、不写入 `payload.completion` 快照；`confirmInitialTurn` 与 `confirmAgentCompletion` 都不解除清单 blockers；清单确认也不解除任何其他 blockers。
11. `force` 可覆盖全部四个清单 blockers（明确包含 `checklist_confirmation_pending`）并在 `completion_forced` 记录实际覆盖的完整有效 blocker 集合与审计字段，但绝不写入或伪造清单确认；`autoAcceptAgentCompletion` 不能自动确认清单，被清单 blockers 拒绝时保持 `Pending`、不重试、不写 `completion_forced`，deferred attention 沿用既有规则；被拒后用户确认清单不会重新触发自动接受、仍需手动完成；清单已确认且后续回合无改动时自动接受可正常完成。
12. 首轮 `confirmInitialTurn + force` 组合例外**只对启用清单的节点**按收窄规则放行：快照确实存在 `turn_unconfirmed`，且排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后仍至少有 1 个 blocker（`checklist_confirmation_pending` 点名计入可覆盖）；只剩 `agent_confirmation_pending` 或为空仍 `InvalidRequest`（必测负例）；未启用清单节点保持既有规则完全不变（包括首轮有信号只缺静态文件仍 `InvalidRequest`，静态文件同类问题另开事项）；审计不含被解除的 `turn_unconfirmed`，`force` 不写确认；首轮并非彻底卡死（可继续到下一轮再 force），卡片必须提供 force 入口。
13. 静态 `completion.files` 与运行时清单独立校验、各自出 blocker，静态 files 语义不变；`failureBlock` 启用时停靠封存顺序为先封存本轮清单，再用封存后的 `current.items` ∪ 静态 `completion.files` 计算 `taskVerdict.declaredFiles`，完成复核同源覆盖两者（封存不要求已确认，确认不改变集合）；观察可合并一次但 blockers 按来源分别判定；任一不一致、不可读、不可规范化或任一侧观察不完整/不可用即 `task_verdict_expired`，不得用两侧空集合证明一致；未启用清单的旧节点保持原绑定。
14. 运行时清单 `mustChange: true` 只有在基线观测域可证明覆盖该路径时才判「已变更/未变更」；基线缺失/损坏、`BaselineScope::Declared` 且静态 files 不匹配、Git 忽略且静态 files 不匹配、启动时被忽略且静态 files 不匹配而运行中 `.gitignore` 变化后可见（需启动记录忽略范围或按无法判定）四类一律无法判定 → `file_check_unavailable` warning（非阻塞），存在性仍照常检查；观察超匹配上限按观察不完整，不得报缺失/未变更；绝不把 `before == None` 当作已变更而虚假放行；warning 在 park 封存后即计算并随 park 快照写入，在确认清单前展示，完成前新发现的 warning 继承既有修复与最终事务提交。
15. 卡片主/次操作按「异常停靠 → 判定 blocker → 清单 `missing`/`invalid`/`unconfirmed` → 首轮/信号确认与普通完成」的优先级选择；清单未声明/损坏主操作「继续」、未确认主操作「确认清单」，两者次操作都是 force；右下角普通完成按钮仅在清单已确认（或未启用清单）且既有门禁允许时启用；force 对话框说明被覆盖的清单 blockers；确认清单后旧「清单未确认」拒绝提示按含 `revision`/确认状态的 identity 失效；没有批量完成入口，自动接受与直接 API 由后端兜底。
16. `SessionHostCapabilities` 四成员固定规范顺序为 `workflow_completion,workflow_handoff,workflow_task_verdict,workflow_checklist`，规范编码无空格、逗号分隔、空集 `'none'`；迁移按 main 最新顺延（当前 `0040`；`workflow_records` 先合入则先占 `v10`/`0040`/下一个能力位置、本 ADR 顺延）；任何含 `workflow_checklist` 的组合降级为 `'none'`，`RuntimeOnly` 自动会话仍持久化 `'none'`；旧端拒绝 v10 图并失败关闭已停靠 v10 运行；Cloud 拒绝 v10 与非 null `completion`；投影只读 payload，不读历史/不扫 workspace，`completion.ready` 定义不变；不做跨运行遵从率遥测、非文件产出物、容器内清单或 Cloud 执行对等。

## 为什么不是这些替代方案

| 替代方案 | 否决理由与取舍 |
| --- | --- |
| 只用静态 `completion.files`，不引入运行时清单 | 静态声明只能写作者预先知道的路径，无法声明运行中才确定的交付物，也没有「人确认当前修订」这一步；本 ADR 落实产出物声明 ADR D5 预留的运行时语义，同时保留静态 files 作为作者强约束 |
| 解析普通 assistant 文本或扩展 `outputContract` 得到清单 | 文本无 attempt 绑定、可被污染，需要剥离标记，与「不解析文本判断意图」的既有边界冲突；结构化输出 schema 可能 `additionalProperties: false`，加保留字段会破坏校验 |
| 声明与完成共用同一端点、token 或工具 | 会混淆「声明清单」与「请求完成」，无法单独撤销与审计，还可能让声明被当成完成信号；独立 `/mcp/checklist/{token}` 与 `ora_declare_workflow_checklist` 保持只声明不完成 |
| 把清单写进 workspace 文件 | 污染工作区 diff、基线与回滚，且可被 Agent/用户篡改，不能作为权威验收依据 |
| 新建 SQLite 表保存清单 | 需要迁移、软删/回滚/归档/调试替换的一致性与跨表事务成本；现有 completion 相关状态都在 `payload` 中，顶层 `payload.deliverableChecklist` 足够且无需建表 |
| 把清单塞进 `payload.completion` 快照 | `payload.completion` 是每回合重写的停靠事实，确认发生在 park 之间，改写它会破坏快照权威；解析失败还会连带等待、恢复与投影。顶层键与既有 nodeRun 级 payload 字段同构 |
| 人工直接编辑清单条目，或保留完整修订历史表 | 人的直接编辑引入双写竞态、归因缺失与额外 API/审计；v1 保持「Agent 单一写者声明、人只确认」，需要修改时让 Agent 下一轮重声明；完整修订历史另立决策 |
| 允许 Agent 把清单撤回成空数组 | 会让 Agent 在运行中静默取消自己的交付物承诺并绕过人确认；items 至少 1 项，只能修订声明或由用户 force 覆盖 |
| 复用 `file_missing` / `file_unchanged` | 静态 files 与运行时清单来源不同，同路径可被两者同时声明；复用会让 `completion_forced` 审计与 UI 文案无法区分来源，追溯性丢失 |
| 未确认时不检查清单 items，确认后再检查 | 用户会先因未确认被拒、确认后又因文件缺失被拒一次，且 force 审计漏掉当时已缺失的文件；只要 `current` 合法就检查 items，与 `checklist_confirmation_pending` 一起列出，项检查只增加 blocker、不会让未确认清单通过 |
| 把基线中不存在的路径直接算作「已变更」 | 运行时新声明的 Git-ignored 文件、运行中 `.gitignore` 变化后变为可见的旧文件都不在启动基线内，会被误判为已变更而虚假通过 `mustChange`；按四类无法判定降级为 `file_check_unavailable` warning，存在性仍校验 |
| 允许 `**` 等无字面量段模式且不设匹配上限 | 观察会递归 Git 忽略目录（如 `node_modules`）逐文件计算摘要，并在启用判定时把全部路径写进 payload，且发生在用户确认前；拒绝无字面量段模式并设匹配上限，超出按观察不完整处理 |
| 让 `autoAcceptAgentCompletion` 自动确认清单，或允许 `force` 写入确认 | 把「人工确认」降格或伪造为已确认，破坏清单验收语义；`autoAccept` 只确认 agent 完成信号，被拒后确认清单不重新触发自动接受，`force` 只写审计且留痕覆盖 |
| 把清单门禁计入 `completion.ready` | 会改写既有 `WorkflowNodeCompletion` 契约、卡片状态机与已有测试/UI 文案；保持 `ready` 原定义，另增 `checklist` 投影、卡片分支与前端门控，后端拒绝兜底 |
| 只让 `requiresAgentConfirmation` 分支照旧显示「确认并完成」 | 启用清单的节点停靠时必带信号 blocker 或异常 blocker，`ready` 本来就不为真；不改该分支会让未声明/未确认清单显示为可完成且没有 force 逃生门；改为清单分支主操作继续/确认清单、次操作 force |
| 把首轮 `confirmInitialTurn + force` 例外泛化到所有节点 | 会改变未启用清单节点既有的首轮拒绝语义，并把静态文件在首轮有信号时的同类问题一并卷入；本决策只对启用清单节点收窄放行，静态文件同类问题另开事项 |
| 把 `checklist` 放在新的顶层字段，不放进 `completion` | 现有 Cloud 门禁已按名拒绝 `completion` 并只执行版本 3；放在顶层字段会绕过该门禁，需要修改 Cloud 代码并可能让 v10 清单图被 Cloud 静默接受 |
| 不升 `schemaVersion`，只加可选 `checklist` 字段 | 旧版 Desktop 不认识该字段，可能静默丢弃后按普通完成放行，与「不静默空转」矛盾；v10 使旧端显式拒绝（fail-closed） |
| 首期同时支持 `end_turn` 或 `Loop`/`Iteration` 容器内清单 | `end_turn` 没有显式完成意图，每个提问回合都会触发清单未确认；容器内清单要接入位置守卫、容器取消/`loopExit` 与跨重启恢复校验，风险面大，v1 图校验只拒绝清单本身，留后续 ADR |
| 只允许首轮声明且确认后永久冻结 | 每个节点都必须首轮猜到全部交付物，运行中发现新交付物只能 force 或重来；允许任意 attempt 修订并按 `path` 规范化 digest 做幂等，换序不导致确认失效，`description` 变化或实质性修订需重新确认，卡片以确认时 `items` 快照展示 diff |
| `confirmation` 只保存 `revision + digest`，不保存 items 快照 | 卡片只能提示「清单已更新」，用户看不到增删改了什么；确认时保存最多 32 项 `items` 快照用于 diff 展示，同时不保留无限修订历史 |
| 新增跨运行声明遵从率统计/遥测 | 清单是硬门禁，未声明会直接以 `checklist_missing` 可见；Cloud/Node 不在本期，没有跨端采集通道，先建统计口径不值得，v1 只保留功能状态可观察 |

## 风险与迁移

- **运行时 `mustChange` 的观测域证明**：以下四类只能降级为 `file_check_unavailable` warning 并放行：① 基线缺失或损坏；② 退化为 `BaselineScope::Declared` 的基线未覆盖且静态 `completion.files` 不匹配；③ 路径被 Git 忽略且静态 `completion.files` 不匹配；④ 启动时被忽略且静态 `completion.files` 不匹配、运行中 `.gitignore`/忽略规则变化后变为可见的旧文件。第 ④ 类若不在启动时记录忽略范围（被忽略路径集合或规则指纹），会按 `before == None` 被误判为新变更，需在实现中明确处理并测试 `.gitignore` 运行中变化。需要 UI/文档说明「严格 `mustChange` 请写进静态 `completion.files`」；观测域判定与启动忽略范围记录尚未设计，实现前必须用真实 ignored 文件、超预算大文件、二进制、符号链接与逃逸链接补测验证（待核实）。
- **声明规模与观察上限**：拒绝无字面量段模式已定；匹配文件数上限的**具体数值**需在转 `approved` 前定稿并写入契约（初始建议每项 4096 个匹配文件，待核实）；超出上限按观察不完整处理时，必须保证不产生虚假 `checklist_item_missing`/`checklist_item_unchanged`，且 `declaredFiles` 侧 fail-closed 为 `task_verdict_expired`。观察实现（合并一次或分两次）若与 blockers 判定漂移，会出现判定与门禁结论不一致。
- **判定 `declaredFiles` 合并与顺序**：必须严格「先封存本轮清单，再用封存后的 `current.items` ∪ 静态 files 算 `declaredFiles`」；顺序反了会绑定上一版清单。封存与复核须共用同一次合并观察，任一不一致/不完整/损坏都 fail-closed 为 `task_verdict_expired`，不可用空集合证明一致；需补测「park 时未确认、随后人工确认同一修订不误报过期」以及损坏清单先给 `checklist_missing` 的路径。变更只影响启用清单的新节点，旧节点保持原绑定与既有测试。
- **卡片分支与前端门控**：启用清单的节点停靠时 `ready` 本来就不为真，风险集中在 `requiresAgentConfirmation` 路径当前显示「确认并完成」且没有 force 入口；不增加清单分支会让未声明/未确认清单看似可完成、首轮又无逃生门。必须按 D9 实现清单分支（未声明主操作继续、未确认主操作确认清单、两者次操作 force）、异常/判定优先级、右下角按钮的清单已确认条件、确认后拒绝提示按 revision/确认状态失效、确认 diff 展示，并覆盖无批量完成入口与自动接受/直接 API 兜底；任一路口漏读会出现按钮可点但后端拒绝或旧提示残留。
- **首轮组合规则改动的回归面**：新规则**只对启用清单节点**生效；必须逐行对照首轮确认 ADR D2/D3 与交互判定 ADR D4，确认未启用清单节点行为逐字不变（首轮有信号且只缺静态文件仍 `InvalidRequest`；静态文件同类问题另开事项）。必测负例包括：有信号且排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后只剩 `agent_confirmation_pending` 或为空（例如清单已确认且无其他可覆盖 blocker）、无 `turn_unconfirmed`、只有 `turn_unconfirmed` 等仍返回 `invalid_request`；正例包括 `checklist_missing`/`checklist_confirmation_pending`/`checklist_item_*` 及其他可覆盖 blocker。`validate_first_turn_force_confirmation` 与 `prepare_completion` 两处必须同步按启用清单分支；首轮并非彻底卡死，但卡片必须提供 force 入口。
- **确认与完成的并发**：完成流程只在认领与提交时持有 gate，`prepare_completion` 在 gate 外执行；确认命令必须在 gate 内检查 `completing_node_runs`，命中返回 `WorkflowNodeNotAwaitingInput`，否则会出现在 `prepare` 判「清单未确认」与提交之间写入确认，使 `completion_forced` 记录与 payload 确认事实矛盾。若确认先提交，完成认领后的 `prepare` 必须重读新 payload。需补确认与完成/继续/取消/调试撤回的并发测试。
- **能力成员/迁移编号/版本号与 `workflow_records` 的冲突**：交接说明第二期（proposed）也计划新增能力成员、迁移与 `schemaVersion`；先合入 main 的一方使用 `v10`、`0040` 与 `workflow_task_verdict` 之后的下一个能力位置，后合入的顺延。分别合入时由后合入者的下一个迁移把 `CHECK` 扩为 5 成员 32 子集、固定成员顺序并重排降级 `CASE`；若刻意同 PR 合入才共用同一迁移统一重排。不能各自写死后互相覆盖。
- **TS 版本判断与编辑器三处缺陷**：TypeScript 的逐版本枚举（`validation.ts`、`workflow-transfer.ts`、`workflowAgentConfigVersion`）若只补 `schemaVersion: 10` 而不先改成最低版本比较，或 `workflowAgentConfigVersion` 不先判断清单，会让「清单 + 判定」或「清单 + 交接」无法保存/导入、版本被错误回落到 4/6/7；编辑器删除最后一个静态文件、关闭交互、切换 `end_turn` 三处若不同步修正，会丢失或留下非法清单。需跨 Rust/TS/mock/transfer/codec/editor 与 e2e 回归。
- **节点隔离与损坏恢复**：重试、调试替换产生的新 nodeRun 必须从空 payload 开始，不继承旧清单与确认；`current` 损坏后重新声明必须整体替换并清空确认，不可与坏数据合并。需专门测试损坏 payload 下的声明、确认、完成与投影。
- **旧端与 Cloud 的失败关闭证据**：旧端解析 v10 拒绝可由版本门禁推出；旧二进制打开 v10 已停靠运行走 `InvalidPending`/`FailRun` 为沿用 scoped interactive ADR D1.3 的推断，未在旧二进制实测，实现期需直接证据（待核实）。Cloud 已核对 `internal/core/workflow_graph.go` 及测试与双语文档，其它导入入口与 `v2-server` 是否共用同一门禁未逐行核对（待核实），保留核对与测试义务。
- **宿主路径与 `workflowhost` 命名**：desktop 源码中没有名为 `workflowhost` 的独立 crate/模块；本 ADR 按 desktop 现有宿主 MCP 路径（`crates/agent-runtime` 的启动与能力视图、`crates/backend/src/session_setup/mcp`、`bootstrap.rs` 与 `completion.rs`/`completion_server.rs`）表述，Node/Cloud 宿主不在范围。若评审所指的 `workflowhost` 另有其物，需在实现前核实。
- **不扩容器与 Cloud 的边界代价**：容器内用户会在编辑器看到禁用提示，需等后续 ADR；Cloud 不接受 v10 清单图；Agent 不调用工具或 `http_mcp_supported == false` 时停在 `checklist_missing`，只能继续对话或 force，不做能力探测或自动降级。
- **每回合成本与用户困惑**：任意回合可声明会增加每回合一次宿主指令注入与 token 轮换；确认后 Agent 再修订会使节点退回未确认，卡片与文案必须以 diff 展示变化并明确提示需重新确认，否则用户会误以为确认丢失。

## 本决策未解决的问题

- 非文件产出物验收（criteria、自然语言成功标准 + 模型判定、独立 judge/Verifier）：仍按产出物声明 ADR D5 留后续 ADR，本决策不选模型来源、凭据、计费与降级。
- 人工直接编辑清单条目：v1 只允许 Agent 声明/修订、人确认；若未来需要人工编辑，需另立决策处理双写竞态、归因与审计。
- 完整修订历史与独立审计表：v1 只保留 `current` 与最近一次 `confirmation`（含确认时 `items` 快照）；长期审计或修订历史查询需另立决策。
- `Loop`/`Iteration` 容器内运行时清单：需要接入共享活动位置守卫、容器取消/`loopExit`、`active_interactive_waiting` 恢复与调试矩阵，另立后续 ADR。
- Cloud/Node 执行端对等：Cloud 继续按既有门禁拒绝 v10 清单图；若 Cloud 需要支持，其执行语义、字段去向与门禁变更另立决策。
- 声明遵从率统计/遥测与能力探测：v1 不做跨运行统计，也不按 `http_mcp_supported` 自动降级；后续若需要，须另开 ADR 定义字段、隐私与幂等规则。
- 首轮有信号且只缺静态文件时 `InvalidRequest` 的既有问题：本决策仅对启用清单节点收窄首轮 `confirmInitialTurn + force` 例外，静态文件的同类问题另开事项。
- 与 `workflow_records`（交接说明第二期 proposed）的最终版本号/迁移编号/能力成员顺序、5 成员 32 子集编码、降级 `CASE` 协调结果，需在两者实现前按「先合入者占 v10/0040/下一个能力位置」规则确定。
- 以上为本决策明确留给后续 ADR 的边界。实现前核对事项（运行时 `mustChange` 观测域与启动忽略范围记录、匹配文件数上限的最终数值（转 `approved` 前定稿，初始建议 4096）、`workflowhost` 命名所指、并发锁复用点与调试白名单兼容性）已列在「风险与迁移」，不属于后续 ADR 才算解决的未决问题。

## 落地顺序

1. **运行 1（specs ADR 与核心用例）**：本 ADR 从 `proposed` 按评审意见修订；评审通过后转 `approved`，并在同一或紧随的 specs PR 新增核心测试用例 `test-cases/desktop/core/workflow/runtime-deliverable-checklist.md`（初始证据状态为 `Missing`/`Partial`，不引用未合并实现）与 `test-cases/desktop/core/workflow/README.md` 索引行；按 specs AGENTS.md 的部分修改规则，在[产出物声明 ADR](20261023-interactive-deliverable-contract.md) 标题下补 `> 历史决策：` 注记，说明 D1/D5/不变量 8 由本 ADR 承接或修改（保持原状态与原正文，不改原条款文字，不整份 supersede）。`proposed` 阶段不写核心用例。
2. **运行 2（desktop 实现，最多拆两步）**：
   1. **后端步骤**：契约/domain/db（4 个 blocker kinds、`WorkflowNodeChecklistChanged`、`SessionHostCapabilities::WorkflowChecklist`、迁移 `0040`（按合并时 main 最新编号复核）与降级、能力接线）；宿主声明端点 `/mcp/checklist/{server_token}`、工具与 token、指令注入、park 封存（先封存清单再绑定 `declaredFiles`）、撤销、park 时 warning 计算、人工确认命令（含 `completing_node_runs` 检查与返回规则）、完成门禁与 blockers（current 合法即检查 items，未确认也检查）、`force`/auto-accept/首轮收窄组合（仅启用清单节点）、判定 `declaredFiles` 合并与 `mustChange` 降级、`bootstrap`/`view_for_session`/`supports_capability`/`start.rs` 恢复接线。**后端接受 `schemaVersion: 10` 必须与完成门禁在同一个 PR 里**，否则中间版本会接受清单配置却不拦截普通完成。
   2. **前端步骤**：投影（含确认 items diff、park warning）、卡片清单分支与优先级、右下角按钮条件、force 对话框、拒绝提示 identity、双语文案；编辑器开关、删除/关闭交互/切换 `end_turn` 三处修正与 `workflowAgentConfigVersion`；TS 最低版本比较重构、mock/transfer/codec 同步。**编辑器开关最后开放**（在后端 v10+完成门禁与前端门禁就绪之后），避免写出尚无门禁拦截的 v10 图。补直接测试（真实宿主 loopback + 临时 workspace/SQLite/重启/损坏/降级/并发/`.gitignore` 变化/规模上限）与卡片/编辑器 e2e。产品 PR 只装交付物，描述写明本 ADR 状态。
3. **运行 3（specs 落地同步）**：实现合并后按最终实现同步本 ADR（若实现偏离 `approved`，先在正文记录实际采用的决策与偏离原因），转 `implemented`，按固定 commit 回填核心用例证据（`Covered`/`Partial`/`Missing`），更新 `test-cases/desktop/core/workflow/README.md`、`docs/workflows/workflow-runs.md:265` / `workflow-runs.zh.md:86` 与相关历史注记；若交接说明第二期先或同时落地，记录最终版本号、能力成员顺序、子集编码与迁移编号协调结果。

## 验收义务

本 ADR 当前为 `proposed`，此阶段不新增或修改 `test-cases/`；转 `approved` 时在 `test-cases/desktop/core/workflow/runtime-deliverable-checklist.md` 登记以下验收点（初始证据状态 `Missing`/`Partial`），实现落地后按实际直接测试回填证据状态，并同步目录 `README.md`：

1. **配置与版本**：`completion.checklist: true` + `schemaVersion: 10`；`files` 可选但与 `checklist` 至少其一；根级平图交互式 + `completionSignal: "agent"`；`end_turn`/缺省策略、`foreach`/`while` 容器成员启用清单、非交互节点、`checklist: false`/`null`/非布尔及未知子字段均图校验拒绝；容器成员写 v10 但不带清单仍合法；v10 与判定或交接同时启用可保存/导入并执行；TS `validation.ts`、`workflow-transfer.ts` 最低版本比较与 `workflowAgentConfigVersion` 先判清单；v3–v9 旧图行为不变；旧端拒绝 v10；Rust/TS/mock/transfer/codec/editor 一致。
2. **清单项形状与路径边界**：`{path, mustChange?, description?}`；1–32 项且至少 1 项（Agent 不能撤回成空清单）；`path` ≤512 UTF-8 字节并符合最小路径/glob 集合；拒绝没有任何字面量段的模式与重复 `path`、未知字段、显式 `null` `mustChange`；匹配文件数上限及超出按观察不完整；`description` 去空白后 1–200 Unicode 标量纯文本；与静态 `completion.files` 共存；非法声明不部分接受、不覆盖此前合法声明。
3. **宿主能力、端点、token 与指令隔离**：`SessionHostCapabilities::WorkflowChecklist` 固定顺序与数据库值；`/mcp/checklist/{server_token}` 只暴露 `ora_declare_workflow_checklist`；per-attempt token 轮换/撤销，旧/迟到/跨节点调用返回 `stale_attempt`/`not_awaiting`；同 attempt 最后一次合法声明生效、同内容返回同一 `declarationId`、非法调用不覆盖；不进入插件 MCP 白名单、不置完成信号；每轮指令附当前清单与确认状态、要求无变化不重复声明并告知上一轮丢弃声明未生效，指令块只进入 host-only 注入、不写转写；`http_mcp_supported == false` 不伪装成功。
4. **声明封存、修订与节点隔离**：任意 attempt 可声明/修订；只有定型 `EndTurn`（有 `turnKey`、非 provisional、非 `turn_unknown`）在 park 同一事务封存；失败/取消/超时/流断开/重发丢弃挂起声明；`revision` 单调递增、items 按 `path` 排序进 digest 且 `description` 保留在 digest；同 digest（含仅换序）幂等 no-op，`description` 内容变化生成 `revision + 1`；来源 `attemptId`/`turnKey`/`declaredAt` 可追溯；`current` 损坏后重新声明整体替换（`revision: 1`）并清空确认；重试、调试替换的新 nodeRun 不继承清单与确认。
5. **人工确认与并发**：`confirmWorkflowNodeChecklist` 绑定 `nodeRunId + revision + digest`；仅 `Pending`/有效位置/非 fence/未命中 `completing_node_runs` 生效；与完成并发时完成认领后确认返回 `WorkflowNodeNotAwaitingInput`，确认先提交则完成读到新确认且 `completion_forced` 不出现「清单未确认」与确认并存；重复确认幂等；陈旧返回 `WorkflowNodeChecklistChanged` 且不写状态；非 `Pending`/错 `nodeRunId`/未启用清单节点返回 `WorkflowNodeNotAwaitingInput`；无/损坏 `current` 返回 `WorkflowNodeIncomplete` 列 `checklist_missing`；不写 `completion_forced`、不改 `payload.completion`、不推进节点；成功返回新 run 并发布 run 失效事件；`confirmation.items` 保存确认时快照，确认后 diff 展示增/删/改；确认不混入完成请求。
6. **权威持久化、投影与恢复**：顶层 `payload.deliverableChecklist` 与 `payload.completion` 分离；有效确认条件为 `current` 与 `confirmation` 合法且 revision+digest 匹配；重启保留 `current`/`confirmation`；缺失/损坏/非法 fail-closed（`checklist_missing`、投影不推导 `confirmed`）；旧节点无键零影响；JSON merge patch 原子性与旧字段保留；投影只读 payload、`completion.ready` 原语义不变；`checklist` 四态、确认 diff 与警告；卡片分支（未声明主操作继续、未确认主操作确认清单、两者次操作 force）、异常/判定优先级、右下角按钮条件、force 对话框、拒绝提示 identity 含 revision/确认状态、无批量完成入口；编辑器开关、v10、删除最后静态文件保留清单、关闭交互清理清单、切换 `end_turn` 拦截、关闭回落与禁用提示；4 个新 blocker kinds 与 `WorkflowNodeChecklistChanged` 在 contracts/mock/transfer/codec/本地化中同步，`normalizeCompletionBlockerKind` 不变而拒绝文案映射更新；中英文文档更新。
7. **完成门禁与 blockers**：按顺序产生 `checklist_missing`、`checklist_confirmation_pending`、`checklist_item_missing`、`checklist_item_unchanged`；与快照/输出契约/静态 files/判定 blockers 并存；**`current` 合法时无论是否确认都检查 items**，未确认时同时列出 `checklist_confirmation_pending` 与项 blockers，未确认清单不会通过；补齐后重试成功；`confirmInitialTurn`/`confirmAgentCompletion` 不解除清单 blockers；四个 blockers 只在完成时计算、不写回停靠快照；不可判定 `mustChange` 的 `file_check_unavailable` warning 在 park 封存后即计算并随 park 快照写入、在确认清单前展示，完成前新增 warning 随最终完成事务合并持久化。
8. **`force`、auto-accept 与首轮组合**：`force` 覆盖全部四个清单 blockers（含点名的 `checklist_confirmation_pending`）并写完整 `completion_forced` 审计、不写确认；`autoAcceptAgentCompletion` 不能确认清单，被拒保持 `Pending`、不重试、不写审计、deferred attention 按既有规则；被拒后用户确认清单不重新触发自动接受，仍需手动完成；清单已确认且后续回合无改动时自动接受正常完成；首轮 `confirmInitialTurn + force` **仅对启用清单节点**按收窄规则放行（排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后至少一个 blocker），正例覆盖清单各类 blockers，负例「只剩 `agent_confirmation_pending`」等返回 `InvalidRequest`；未启用清单节点首轮有信号只缺静态文件仍 `InvalidRequest`（既有行为不变）；首轮继续到下一轮再 force 的路径与卡片 force 入口可用。
9. **判定协同、规模与 `mustChange` 边界**：`failureBlock` 启用时先封存本轮清单再用封存后 `current.items` ∪ 静态 files 计算 `declaredFiles`，完成复核同源；改动/不可读/不完整观察/超匹配上限 → `task_verdict_expired`；park 未确认后确认同一修订不误报过期；旧节点无清单保持原绑定；基线缺失/损坏、`Declared` 且静态 files 不匹配、Git 忽略且静态 files 不匹配、启动时被忽略且静态 files 不匹配而运行中 `.gitignore` 变化后可见四类均降级 `file_check_unavailable` warning 且不虚假通过；存在性仍检查；拒绝无字面量段 glob 与匹配数上限；二进制、符号链接与逃逸链接测试。
10. **能力迁移、降级与兼容**：4 成员固定顺序 16 子集 `CHECK`；任何含 `workflow_checklist` 组合降级 `'none'`（up/down 测试，含与既有映射组合）；`RuntimeOnly` 自动会话仍持久 `'none'`；旧端拒绝 v10 与已停靠 v10 运行失败关闭证据；Cloud 发布/导入拒绝 v10 与非 null `completion`；`bootstrap`/`view_for_session`/`supports_capability`/`start.rs` 恢复接入；与 `workflow_records` proposed ADR 按「先合入者占 v10/0040/下一个能力位置，后合入顺延」规则协调并记录结果。
11. **范围排除与不变行为**：不做 criteria/模型判定、非文件产出物、人工编辑条目/完整修订历史、`Loop`/`Iteration` 容器内清单、Cloud 执行对等、跨运行遵从率遥测；未启用清单的节点（`completion.files`、完成信号、首轮确认与首轮组合规则、判定、handoff、force、恢复）行为与旧图完全不变。
