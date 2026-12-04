# Host 按已知运行时值脱敏插件日志

决策依据：[插件日志脱敏 ADR](../../../../decisions/desktop/plugin/logging/20261120-redact-known-runtime-values.md)。
本文记录长期验证义务及代表性直接测试。证据固定到 desktop 合并提交 `a6b98e3b`；下文 Rust 测试名称相对于所列源码文件，源码路径相对于 desktop 仓库根目录。`Partial` 表示已有直接但不完整的证据，`Missing` 表示尚无对应直接证据，不能以相邻测试替代。

## Known Runtime Values Must Be Registered Before Delivery and Never Persist

- **风险：** 敏感值在登记前就交付给插件，插件回显后未脱敏落盘；或会话结束/刷新后登记被撤销，旧值仍被回显而泄露；或插件的值与注册表互相干扰。
- **前置状态：** 一个插件进程代已启动，Host 即将交付插件 MCP Settings、宿主 MCP url/headers、模型 token、desktop Skill secret 或工作流完成工具 URL；存在刷新后新值与旧值并存。
- **触发：** Host 通过 spawn 环境、`agent/start` 的 `AgentModelContext`、ACP 会话 setup/load/刷新交付任一敏感值；插件把该值写入 stderr。
- **必须成立：** Host 在交付前先把值登记进接收该值的 Agent 插件的注册表并发布；同一进程代内值一经登记成功只增不减，刷新替换不撤销旧值；该进程代写 stderr 的任何含该值的完整帧，落盘记录的插件可控字段中都不含该值（Host 写入字段按不变量 8 保留）。
- **禁止结果：** 值先交付后登记导致首条诊断泄露；刷新替换导致旧值失去覆盖；已登记值残留在落盘记录中；插件能读取或改写注册表。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 交付前登记：sentinel 作为 Setting / 宿主请求头 / 模型 token / Skill secret / 完成工具 URL 被测试 Agent 打印到 stderr，`plugin.log` 不出现原文 | `crates/agent-runtime/src/plugin_replacement_tests.rs`：`session_new_registers_mcp_values_before_delivery`、`session_load_registers_mcp_values_before_delivery`、`session_refresh_registers_mcp_values_before_delivery`、`agent_start_registers_the_model_token_before_delivery`（假 Agent 回复前用该代 matcher 断言 sentinel 已可脱敏）；`crates/plugin-runtime/src/plugin_log/pipeline_tests.rs`：`a_registered_value_is_redacted_from_the_rendered_line`；`crates/plugin-lifecycle/src/tests.rs`：`agent_launch_registers_environment_secrets_in_log_redactions`；`crates/plugin-lifecycle/src/runtime.rs`：`launcher_forwards_environment_secrets`。尚缺「真 Agent 进程回显 → plugin.log 全文不含原文」的单一端到端串联，load/refresh 在单线程 runtime 下「发出后立即登记、中间无 await」测不出 | Partial |
| Node 路径覆盖：插件 MCP Setting（参与传输绑定的，含刷新后新值）、宿主 MCP URL 与请求头、模型 token（adapter token 与 legacy 环境 token）都脱敏 | `apps/ora-node/src/session/mcp/tests.rs`：`resolves_exact_packages_and_secret_free_revision`（snapshot 携带 `redactable_values`）；`apps/ora-node/src/session/host.rs`：`secret_values_carry_the_legacy_model_token`、`no_secrets_without_a_legacy_token`；`apps/ora-node/src/session/workload/tests.rs`：`the_view_launcher_forwards_environment_secrets`。尚缺 Node 端「回显到 plugin.log 不含原文」的端到端 | Partial |
| desktop 路径覆盖：插件 MCP Setting（参与传输绑定的）、Skill secret、工作流完成工具 URL 都脱敏 | `crates/backend/src/plugin/skill_environment.rs`：`secret_values_include_only_secret_strings`、`rejected_packages_register_no_secrets`；交付点采集与 `session/new` 前的登记见上。尚缺 desktop 端「回显到 plugin.log 不含原文」的端到端，工作流完成工具 URL 经 `host_mcp_servers` 覆盖、无独立 sentinel 回显 | Partial |
| 注册表只增不减、条数与总字节有界、超限不阻塞交付；刷新替换不撤销旧值 | `crates/plugin-lifecycle/src/redactions.rs`：`stops_registering_once_over_budget`、`the_count_bound_stops_at_the_257th_value`、`begin_generation_resets_values`、`end_generation_drops_only_its_own_generation`、`register_without_generation_accepts_nothing`。尚缺「同代内会话结束/刷新不撤销已登记值」的直接测试 | Partial |
| desktop 同一进程代并发交付多个会话的值互不覆盖，单会话结束后该值仍保留在并集中 | 尚无对应直接证据 | Missing |
| 插件不能读取或覆盖注册表；注册表为空时管道行为与未实现脱敏时完全一致 | `crates/plugin-runtime/src/plugin_log/redact.rs`：`empty_redactions_are_a_noop`；「插件不能读取/覆盖注册表」由 watch 只读订阅保证，无直接测试 | Partial |

- **决策依据：** D2、D4，不变量 2、6、7。

## Redaction Must Not Alter Host-Written Fields or Record Accounting

- **风险：** 脱敏改写 Host 写入的 JSONL 字段或 JSON 结构，导致身份、级别、时间戳失真或整行不再是合法 JSON；或字节核算与脱敏后长度不符，破坏队列容量边界。
- **前置状态：** 一个登记值等于或包含于 `message`、`plugin.stderr`、`2026-11-24T`、插件 ID 本身、Host 身份/时间戳等 ≥8 字节的固定内容；或登记值含 `"`、`\` 等需 JSON 转义的字符。
- **触发：** Host 在 `decode_frame` 之后、`to_json_line` 之前对插件可控字段做脱敏，然后渲染入队。
- **必须成立：** Host 写入的 `timestamp`、`level` 以及 `context` 顶层保留键逐字节不变；每条记录脱敏后仍是合法 JSON；队列字节核算按脱敏后渲染长度计算。
- **禁止结果：** 替换改写 Host 字段、顶层 Host 保留键或 JSON 结构；`Number`/`Boolean` 值或过短值被登记导致误伤或破坏行；队列字节核算与实际入队的脱敏后 JSONL 长度不符。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| Host 字段与 JSON 结构在脱敏后逐字节不变 | `crates/plugin-runtime/src/plugin_log/redact.rs`：`host_fields_and_reserved_keys_keep_their_bytes`、`plugin_target_is_redacted_but_scalars_are_not`、`a_plugin_target_equal_to_the_host_name_is_still_redacted` 只断言部分字段；尚缺全部 Host 字段在脱敏前后的渲染字节对比 | Partial |
| 只登记 `String` 且长度 ≥ 8 字节；`Number`/`Boolean` 不登记 | `crates/plugin-lifecycle/src/redactions.rs`：`registers_only_eligible_values`、`the_minimum_length_is_eligible_and_one_byte_less_is_not`；`crates/backend/src/plugin/skill_environment.rs`：`secret_values_include_only_secret_strings`（secret `Number` 不进脱敏集）；尚缺 MCP 路径非 `String`、`Boolean` 被排除的直接测试 | Partial |
| 队列字节核算按脱敏后渲染长度 | 尚无在脱敏改变渲染长度时验证队列字节核算的直接测试 | Missing |

- **决策依据：** D1、D3，不变量 1、3、8。

## Redaction Must Remain Best Effort at Fragment and Encoding Boundaries

- **风险：** 脱敏被误读为「日志绝无秘密」，而编码形式、跨分片、短值、超限/构建失败后的新值或 Host 拥有之外的文件仍会泄露。
- **前置状态：** 登记值在 raw 行以字面转义序列（`\u0041` 等）、百分号编码（`%41`）、base64 形式出现；值跨 64 KiB 分片边界；值短于 8 字节；注册表超限或匹配器构建失败；Agent 写 Host 拥有之外的其它文件。
- **触发：** 插件把上述形式的敏感内容写入 stderr。
- **必须成立：** 每个分片各自脱敏——完整落在一个分片内的登记值被替换为 `[REDACTED]`；跨分片的值两侧分片各保留一部分明文（部分泄露，不是整体绕过）；转义字节的 raw 记录同样执行明文子串匹配并替换命中的明文；重叠/相邻命中合并后无残留字节；短值、编码形式、Host 拥有之外的文件明确不覆盖。
- **禁止结果：** 把「已脱敏」宣称为「日志绝无秘密」；对编码形式/跨分片/短值给出错误的覆盖承诺；构建失败或超限后登记的新值被误认为已脱敏。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 完整落在一个分片内的登记值被替换，重叠/相邻命中合并后无残留字节 | `crates/plugin-runtime/src/plugin_log/redact.rs`：`overlapping_spans_leave_no_residue`、`adjacent_spans_merge` | Covered |
| 每个分片各自脱敏，跨 64 KiB 分片明确为部分泄露 | 无针对「脱敏值跨 64 KiB 分片两侧各保留明文」的直接测试，分片由 `decode_frame` 边界界定、脱敏按分片内各自执行 | Missing |
| 转义字节的 raw 记录同样脱敏 | 尚无直接测试验证带 `escaped-bytes` 标记的记录仍会替换可匹配的登记值 | Missing |
| 短于 8 字节不登记、raw 行字面转义序列/百分号编码/base64 不覆盖、Host 拥有之外的文件不受影响 | `crates/plugin-lifecycle/src/redactions.rs`：`the_minimum_length_is_eligible_and_one_byte_less_is_not`；编码形式不覆盖与 Host 拥有之外的文件无直接测试 | Partial |
| 注册表超限时拒绝首个超限值及本批余下的值，成功发布后保留此前接纳的值；构建失败时保留原匹配器且本批新增值均未登记；两种情况均停止本代后续登记，每代只告警一次，日志记录继续处理 | `crates/plugin-lifecycle/src/redactions.rs`：`stops_registering_once_over_budget`、`values_before_the_overflow_are_kept`、`the_count_bound_stops_at_the_257th_value` 断言超限时的登记返回结果。尚缺对匹配器实际发布、构建失败、告警次数与日志继续处理的直接断言 | Partial |

- **决策依据：** D3、D5，不变量 4、5。
