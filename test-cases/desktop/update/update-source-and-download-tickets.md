# Desktop 更新来源与下载凭证核心用例

依据 [Desktop 的更新来源在打包时确定](../../../decisions/desktop/update/0-build-time-update-source-and-cloud-download-tickets.md)。下文的 D 编号和
不变量编号都指这篇 ADR。

ADR 为 `implemented`。证据固定在 [desktop#1166](https://github.com/ora-space/desktop/pull/1166) 的提交
[`96578b16c`](https://github.com/ora-space/desktop/commit/96578b16c9c860a3a283b1a05aeaaa9fbf835575)，路径相对 desktop 仓库根目录；行号指 Rust 测试
的 `fn` 行、`Deno.test(` 行和 vitest 的 `it(` 行。凭证往返的测试用真实的更新插件连本机的 Cloud 替身。
18 项义务中 10 项 `Covered`、4 项 `Partial`、4 项 `Missing`。

| 不变量 | 用例 | 状态 |
|---|---|---|
| 1、2 | [Packaging Sets One Https Update Endpoint And Restores The Source](#packaging-sets-one-https-update-endpoint-and-restores-the-source) | Partial |
| 5 | [Only Endpoints With The Placeholder Create And Send The Install Id](#only-endpoints-with-the-placeholder-create-and-send-the-install-id) | Partial |
| 3 | [Downloads Wait For A Ticket Only When The Manifest Asks](#downloads-wait-for-a-ticket-only-when-the-manifest-asks) | Partial |
| 4 | [Queueing Is Not No Update](#queueing-is-not-no-update) | Covered |
| 6 | [Checks Run About Hourly At Staggered Times](#checks-run-about-hourly-at-staggered-times) | Partial |
| 7 | [Never Install A Version Not Above The Current One](#never-install-a-version-not-above-the-current-one) | Missing |

## Packaging Sets One Https Update Endpoint And Restores The Source

### 风险

内网包同时带着 GitHub 地址、地址不是 `https` 导致正式构建查不了更新，或者打包失败、中断后源码留着内网地址和首次安装数据被提交。

### 前置状态

一个 desktop 检出，`tauri.conf.json` 的 updater `endpoints` 是 GitHub，`FIRST_INSTALL_SQL` 为空。

### 触发

`package-desktop.ts` 分别：不带新参数；带 `--update-endpoint https://…/latest?...`；带 `http://` 地址；带 `--first-install-sql` 指向空文件、不存在的
文件、正常文件；打包中途失败或被中断。

### 必须成立

- 带 `--update-endpoint` 时，安装包里的 `endpoints` 只有这一个地址，占位符原样保留。
- `http://` 地址和空的、不存在的 SQL 文件在动任何文件之前就失败。
- 无论成功、失败还是中断，`tauri.conf.json` 和首次安装数据所在的源文件都还原（显式要求 `--keep-config` 时除外）。
- 源码里的 `FIRST_INSTALL_SQL` 已被手工改过时拒绝打包。
- 不带新参数时，产物与现在相同。

### 禁止结果

- `endpoints` 里同时出现 GitHub 和 Cloud。
- 用户修改 Cloud 连接地址后，更新查询地址跟着变。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 地址替换、`https` 检查、SQL 文件检查 | [`scripts/package-desktop.test.ts:242`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop.test.ts#L242) `an internal package restores its endpoint and first-install SQL after ${fails ? "failure" : "success"}`：只有这一个地址、占位符原样保留；[`scripts/package-desktop.test.ts:285`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop.test.ts#L285) `an insecure update endpoint is refused before any file changes`；[`scripts/package-desktop.test.ts:305`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop.test.ts#L305) `a missing first-install SQL file fails before the build`；[`scripts/package-desktop-distribution.test.ts:48`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop-distribution.test.ts#L48) `update endpoints keep updater placeholders and require https`；[`scripts/package-desktop-distribution.test.ts:30`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop-distribution.test.ts#L30) `first-install SQL refuses an edited declaration or empty SQL`：空文件只在写入函数这一层验证，打包脚本没有空文件的用例 | `Partial` |
| 成功、失败、中断时源码还原 | [`scripts/package-desktop.test.ts:242`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop.test.ts#L242) `an internal package restores its endpoint and first-install SQL after ${fails ? "failure" : "success"}`；[`scripts/package-desktop.test.ts:45`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/scripts/package-desktop.test.ts#L45) `packaging restores snapshots after ${fails ? "failure" : "success"}`。中断时的还原没有自动测试 | `Partial` |
| 查询地址不随 Cloud 连接设置变化 | 尚无：地址只来自打包时写入的配置，更新代码不读 Cloud 连接设置，没有专门的测试 | `Missing` |

### 决策依据

ADR D1，不变量 1、2。

## Only Endpoints With The Placeholder Create And Send The Install Id

### 风险

公开包把本机编号发给 GitHub，或编号随账号、重装变化，或者重置编号要删掉全部本地数据。

### 前置状态

两份安装：一份查询地址含 `{{install_id}}`，一份是 GitHub 地址；`~/.ora/install-id` 分别不存在、损坏、正常。

### 触发

启动后到期检查；登录、退出；重装客户端；删掉 `~/.ora/install-id`。

### 必须成立

- 只有地址含占位符的安装生成并发送编号，发送前替换成 UUID；GitHub 地址的安装不生成文件、不发送。
- 编号与登录状态无关；重装后不变；删掉这一个文件后生成新编号，其他本地数据不受影响。
- 文件损坏时换一个新编号；写不了文件时本次仍用内存里的编号。

### 禁止结果

- 请求里出现账号、用户名或机器名。
- 地址里留下没有替换的 `{{install_id}}`。
- 清单要求领凭证而地址没有占位符时，仍生成编号或照常下载。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 有占位符才生成并替换，公开包不发送 | [`apps/desktop/src-tauri/src/update/service.rs:710`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/service.rs#L710) `manifest_request_carries_the_installation_id`：真实的更新插件发出的请求带替换后的编号；[`apps/desktop/src-tauri/src/update/service.rs:735`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/service.rs#L735) `endpoints_without_the_placeholder_do_not_create_an_id`；[`apps/desktop/src-tauri/src/update/service.rs:756`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/service.rs#L756) `a_path_placeholder_is_filled_in`；[`apps/desktop/src-tauri/src/update/service.rs:776`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/service.rs#L776) `a_ticket_without_an_install_id_placeholder_fails_without_creating_one` | `Covered` |
| 文件不存在、损坏、写失败时的行为 | [`apps/desktop/src-tauri/src/update/install_id.rs:79`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/install_id.rs#L79) `the_identifier_is_created_once_and_kept`；[`apps/desktop/src-tauri/src/update/install_id.rs:95`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/install_id.rs#L95) `a_damaged_file_is_replaced`；[`apps/desktop/src-tauri/src/update/install_id.rs:111`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/install_id.rs#L111) `deleting_the_file_resets_the_identifier_in_the_same_process`；[`apps/desktop/src-tauri/src/update/install_id.rs:130`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/install_id.rs#L130) `an_unwritable_identifier_is_kept_until_it_can_be_written`；[`apps/desktop/src-tauri/src/update/install_id.rs:152`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/install_id.rs#L152) `a_missing_home_is_created` | `Covered` |
| 编号与登录无关，请求里没有账号、用户名或机器名 | 尚无：编号模块不读账号和机器信息，没有专门的测试 | `Missing` |

### 决策依据

ADR D2，不变量 5。

## Downloads Wait For A Ticket Only When The Manifest Asks

### 风险

客户端绕过凭证直接下载、在有可复用缓存时还去领凭证占名额，或者对没有凭证要求的清单也去领凭证。

### 前置状态

一个本地 Cloud 替身：清单分别带和不带 `download.ticket: true`；领凭证分别返回发凭证、等待、409、5xx、网络错误；下载地址需要凭证才 302。
本机分别有、没有可复用的已下载包。查询地址分别是 Cloud 的 `/api/v2/desktop-updates/latest`、另一层路径下的 `…/latest`（只验派生规则，
不代表 Cloud 支持路径前缀）、不以 `/latest` 结尾的路径。

### 触发

到期检查和手动检查。

### 必须成立

- 不带字段时不领凭证、不交回，行为与公开包相同。
- 带字段且没有可复用的包时，先领凭证再下载；下完交回结果、字节数和用时；交回失败重试一次。
- 凭证地址只按查询地址的路径得出（同一服务、同一路径，`latest` 换成 `tickets`）；不以 `/latest` 结尾时本次检查失败。
- 409、其他非 2xx、回答格式不对、网络错误或超时时本次检查失败，不下载。
- 有可复用的包时不领凭证。

### 禁止结果

- 领不到凭证时仍然下载。
- 领、交凭证的请求不走与清单相同的代理规则。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 查清单 → 领凭证 → 跟随跳转下载 → 交回的往返 | [`apps/desktop/src-tauri/src/update/service.rs:853`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/service.rs#L853) `a_ticket_is_requested_before_the_download_and_reported_after_it`：真实的更新插件依次请求清单、`POST …/tickets`、跟随 302 下载、`POST …/tickets/t_1/report`（测试包验签失败，交回的是失败）；成功的交回见 [`apps/desktop/src-tauri/src/update/ticket_tests.rs:46`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L46) `a_granted_ticket_admits_the_download_and_is_reported`；[`apps/desktop/src-tauri/src/update/ticket_tests.rs:181`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L181) `a_failed_download_is_reported_with_its_cause`；[`apps/desktop/src-tauri/src/update/ticket_tests.rs:212`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L212) `a_report_is_retried_once_and_never_fails_the_update`；[`apps/desktop/src-tauri/src/update/ticket.rs:351`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket.rs#L351) `reports_use_the_server_vocabulary` | `Covered` |
| 不带字段不领凭证；有可复用的包不领凭证 | [`apps/desktop/src-tauri/src/update/ticket_tests.rs:232`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L232) `reuse_and_public_manifests_need_no_ticket`；[`apps/desktop/src-tauri/src/update/ticket.rs:312`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket.rs#L312) `only_an_explicit_flag_requires_a_ticket` | `Covered` |
| 凭证地址的派生（Cloud 路径、另一层路径、无 `/latest`） | [`apps/desktop/src-tauri/src/update/ticket.rs:401`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket.rs#L401) `tickets_sit_beside_the_manifest_resource` | `Covered` |
| 409、5xx、网络错误时不下载 | [`apps/desktop/src-tauri/src/update/ticket.rs:436`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket.rs#L436) `a_conflict_fails_the_ticket_request`：真实的 409 `version_not_active` 使领凭证失败；[`apps/desktop/src-tauri/src/update/ticket_tests.rs:149`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L149) `a_failed_ticket_request_fails_the_check_without_downloading`：领凭证失败时不下载。网络错误和超时没有单独测试；409 没有一直测到不下载 | `Partial` |
| 领、交凭证与清单走同一套代理规则 | 尚无：凭证请求与清单用同一个代理配置函数，测试都直连 | `Missing` |

### 决策依据

ADR D3，不变量 3。

## Queueing Is Not No Update

### 风险

排队被当成“没有更新”或报错，已经下好的包被撤下，或排队后的再查与定时检查叠在一起。

### 前置状态

Cloud 替身对领凭证返回等待和 `retryAfter`；分别在没有待安装的包和已有待安装的包时触发。

### 触发

到期检查、手动检查；`retryAfter` 分别取 1 秒、10 分钟、10 小时。

### 必须成立

- 没有待安装的包时状态为排队中，界面写“Ora <版本> 排队中，约 N 分钟后再试”。
- 已有待安装的包时状态仍是可安装，包不被撤下。
- 下一次检查在 `retryAfter` × 0.9～1.1 之后，并限制在 30 秒到 6 小时。
- 再查与定时检查不同时进行。

### 禁止结果

- 排队时显示“已是最新”或错误。
- 排队清掉已下载的包。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 排队状态与界面文字 | [`apps/desktop/src-tauri/src/update/ticket_tests.rs:74`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L74) `a_wait_queues_the_release_instead_of_reporting_no_update`；[`packages/app-shell/src/features/workspace/desktop-update-control.test.tsx:107`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/packages/app-shell/src/features/workspace/desktop-update-control.test.tsx#L107) `says when a queued download is retried, and still allows a manual check` | `Covered` |
| 已有待安装的包时保持可安装 | [`apps/desktop/src-tauri/src/update/ticket_tests.rs:112`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket_tests.rs#L112) `a_wait_keeps_a_ready_package_installable` | `Covered` |
| 再查时间的随机与上下限 | [`apps/desktop/src-tauri/src/update/ticket.rs:327`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/ticket.rs#L327) `queue_delay_is_jittered_and_bounded`；[`apps/desktop/src-tauri/src/update/schedule.rs:268`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L268) `a_queued_check_is_retried_at_the_servers_time_only`；[`apps/desktop/src-tauri/src/update/schedule.rs:281`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L281) `a_retry_resumes_the_interval_or_moves_to_the_new_retry_time` | `Covered` |

### 决策依据

ADR D3、D4，不变量 4、6。

## Checks Run About Hourly At Staggered Times

### 风险

所有客户端在同一秒检查、同一秒下载；休眠后漏查或醒来立刻一起涌上；失败后快速重试压垮 Cloud。

### 前置状态

可控的墙上时钟和随机数。

### 触发

启动；定时检查成功、失败、排队；手动检查；休眠跨过到期时间后醒来；时钟往回拨。

### 必须成立

- 启动后 1～5 分钟首次检查。
- 非排队的检查结束后，下一次在 60 分钟 × 0.8～1.2 之后；排队时按 `retryAfter`。
- 醒来时已过期 2 分钟以上，在 0～5 分钟内补查；时钟往回拨 2 分钟以上时重新抽间隔。
- 失败不缩短间隔；手动检查重新计时。
- 一批同时启动的实例，几轮后检查时间分散在一小时内。

### 禁止结果

- 两次定时检查间隔小于 48 分钟（启动后首次、醒来补查、手动和排队后的再查除外）。
- 仍按 cron 在整点检查。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 各时机的下一次检查时间 | [`apps/desktop/src-tauri/src/update/schedule.rs:157`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L157) `first_check_is_spread_over_the_first_minutes`；[`apps/desktop/src-tauri/src/update/schedule.rs:167`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L167) `a_tick_checks_once_the_due_time_has_come`；[`apps/desktop/src-tauri/src/update/schedule.rs:182`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L182) `a_finished_check_draws_the_next_interval_from_its_end`：任何结果都在结束后 48～72 分钟；排队见 [`apps/desktop/src-tauri/src/update/schedule.rs:268`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L268) `a_queued_check_is_retried_at_the_servers_time_only` | `Covered` |
| 休眠醒来与时钟回拨 | [`apps/desktop/src-tauri/src/update/schedule.rs:213`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L213) `a_missed_check_is_spread_after_waking`；[`apps/desktop/src-tauri/src/update/schedule.rs:230`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L230) `a_clock_set_back_draws_a_fresh_interval` | `Covered` |
| 检查进行中不叠加 | [`apps/desktop/src-tauri/src/update/schedule.rs:198`](https://github.com/ora-space/desktop/blob/96578b16c9c860a3a283b1a05aeaaa9fbf835575/apps/desktop/src-tauri/src/update/schedule.rs#L198) `a_running_check_holds_back_the_tick`：只在计时器这一层验证；手动检查与定时检查由更新的操作锁串行，没有服务层的并发测试。一批实例几轮后分散到一小时内也没有直接测试 | `Partial` |

### 决策依据

ADR D4，不变量 6。

## Never Install A Version Not Above The Current One

### 风险

Cloud 把生效版本切回旧版后，已升级的客户端被降级。

### 前置状态

客户端为 0.9.3；Cloud 生效版本分别为 0.9.2、0.9.3、0.9.4。

### 触发

到期检查。

### 必须成立

- 只有 0.9.4 被下载和提示安装；0.9.2、0.9.3 视为没有更新，不领凭证。

### 禁止结果

- 安装不高于当前版本的包。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 不高于当前版本时不领凭证、不安装 | 尚无：依赖更新插件默认的版本比较，本实现没有改动它，也没有新增测试 | `Missing` |

### 决策依据

ADR D5，不变量 7。
