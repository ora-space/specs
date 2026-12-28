# Cloud 托管 Desktop 版本核心用例

依据 [Cloud 托管 Desktop 版本](../../../decisions/cloud/desktop-release/0-cloud-hosted-desktop-releases-with-download-admission.md)。下文的 D 编号和
不变量编号都指这篇 ADR。

ADR 为 `implemented`。证据固定在 [cloud#470](https://github.com/ora-space/cloud/pull/470) 的提交
[`498ba250`](https://github.com/ora-space/cloud/commit/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2)，路径相对 cloud 仓库根目录，行号指测试函数的起始行。
`internal/server` 与 `internal/store` 的测试使用真实 PostgreSQL（CI 设置 `TEST_DATABASE_URL`，本地没有数据库时跳过）；对象存储一律是仓库内的
模拟网关 `internal/desktoprelease/s3test`（V2 签名、私有桶、多版本、拒绝预签名删除），没有自动化测试连接真实网关。服务端测试把每个回答按
`desktop-releases.openapi.json` 校验，统计、下载情况等结构不允许多余字段，所以“只返回这些字段”的断言可以作为证据。
25 项义务中 15 项 `Covered`、8 项 `Partial`、2 项 `Missing`。

| 不变量 | 用例 | 状态 |
|---|---|---|
| 1、2、10 | [Releases Are Registered Then Activated And Locked](#releases-are-registered-then-activated-and-locked) | Covered |
| 3、4 | [Tickets Never Exceed The Quota And Are Never Reused Wrongly](#tickets-never-exceed-the-quota-and-are-never-reused-wrongly) | Partial |
| 5、12 | [The Quota Follows This Round's Results](#the-quota-follows-this-rounds-results) | Partial |
| 9、13 | [Downloads Need A Valid Ticket](#downloads-need-a-valid-ticket) | Partial |
| 6、7 | [Storage Keys Stay In Cloud](#storage-keys-stay-in-cloud) | Partial |
| 8 | [Only Maintainers Write](#only-maintainers-write) | Covered |
| 11 | [Usage Statistics Stay Anonymous](#usage-statistics-stay-anonymous) | Partial |

## Releases Are Registered Then Activated And Locked

### 风险

登记即生效、两人同时切换互相覆盖、已生效的包被改或删、清单的日志字段类型不对让所有客户端都查不到更新。

### 前置状态

已配置存储；分别登记合格的版本、路径不在 `<前缀>/<版本>/` 下的版本、文件名与版本不符的版本、日志格式不合格（`notes` 形态错、版本数
超过 10、不含本版本、未知分类、孤立代理项）的版本。

### 触发

登记、切换生效版本（带对的和过期的“操作前看到的版本”）、暂停、删除、查更新。

### 必须成立

- 不合格的登记被拒绝，指出字段。
- 登记后不生效；生效版本始终是切换记录的最后一条；过期的“操作前看到的版本”返回 409 `active_changed`。
- 生效过的版本不能删除，也不再签上传链接。
- 清单的 `notes` 是字符串 `Ora v<版本>`，日志只在 `ora_release_notes`；暂停或没有该平台的包时返回 204。

### 禁止结果

- 存在修改已登记版本的接口。
- 清单出现其他日志字段，或 `notes` 不是字符串。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 登记校验（路径、文件名、签名必填、日志格式） | [`internal/server/desktop_releases_test.go:286`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L286) `TestDesktopReleaseManagement`：缺签名、路径不在前缀或版本下、不是安装包、日志不含本版本、日期不对、版本号重复；日志规则见 [`internal/desktoprelease/notes_test.go:19`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/notes_test.go#L19) `TestReleaseNotesFollowTheManifestRules`，字段规则见 [`internal/desktoprelease/release_test.go:14`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/release_test.go#L14) `TestReleaseNormalize` | `Covered` |
| 切换的并发保护与只追加的记录 | [`internal/server/desktop_releases_test.go:286`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L286) `TestDesktopReleaseManagement`：过期的“操作前看到的版本”返回 409 `active_changed`，暂停后切换记录照样追加；[`internal/store/desktop_releases_test.go:101`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L101) `TestDesktopReleaseLifecycle` | `Covered` |
| 锁定后不能删除、不签上传 | [`internal/server/desktop_releases_test.go:286`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L286) `TestDesktopReleaseManagement`：删除生效过的版本返回 409 `release_locked`，没有修改接口；[`internal/server/desktop_releases_test.go:472`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L472) `TestDesktopStorageRegistrationAndUploads`：生效后签上传返回 409 `release_locked`；[`internal/store/desktop_releases_test.go:101`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L101) `TestDesktopReleaseLifecycle` | `Covered` |
| 清单格式与 204 | [`internal/server/desktop_releases_test.go:192`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L192) `TestDesktopUpdatesForDesktops`：登记前、登记后未生效、没有该平台的包时都是 204，即没有生效版本时接口返回 204；暂停后没有生效版本见 [`internal/store/desktop_releases_test.go:101`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L101) `TestDesktopReleaseLifecycle`；清单的 `notes` 是 `Ora v0.9.1`，日志只在 `ora_release_notes` | `Covered` |

### 决策依据

ADR D1、D2，不变量 1、2、10。

## Tickets Never Exceed The Quota And Are Never Reused Wrongly

### 风险

并发请求超发凭证挤爆存储；交回后或换版本后复用旧凭证，既不占名额也不再被记录。

### 前置状态

固定名额 2；自动模式；多个本机编号；可控时钟。

### 触发

并发领凭证；同一编号再领；交回后再领；切换生效版本后再领；凭证过期；名额缩减；请求非生效版本。

### 必须成立

- 任一时刻发新凭证前，有效（未过期且未交回）凭证数小于名额；并发和多进程下也成立。
- 同一编号对同一（版本、平台）持有有效凭证时再领拿到同一张；交回、过期或换版本后再领得到新凭证（或等待）。
- 名额缩减不收回已发出的凭证。
- 非生效版本返回 409 `version_not_active`。
- 名额满时返回 `wait`，`retryAfter` = 典型下载用时 × 排队的本机数 ÷ 名额，限制在上下界内，再乘 0.5～1.5 的随机数并再次限制在上下界内。

### 禁止结果

- 名额满时仍发凭证。
- 已交回的凭证再次被当作有效。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 并发不超发 | [`internal/store/desktop_releases_test.go:493`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L493) `TestDesktopTicketsDoNotOverIssueConcurrently`：固定名额 3 下 20 个并发请求；[`internal/store/desktop_releases_test.go:151`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L151) `TestDesktopTicketsHonorTheQuota`。多进程依赖同一行锁，与同进程并发走同一条 SQL，没有单独测试 | `Covered` |
| 复用规则（同一张、交回后、过期后、换版本后） | [`internal/store/desktop_releases_test.go:232`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L232) `TestDesktopTicketsAreReusedOnlyWhileValid`：持有时拿到同一张，交回、切换版本后拿到新的，缩减名额不收回；[`internal/store/desktop_releases_test.go:151`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L151) `TestDesktopTicketsHonorTheQuota`：非生效版本和没有该平台的包返回 409；HTTP 层见 [`internal/server/desktop_releases_test.go:192`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L192) `TestDesktopUpdatesForDesktops`。没有测试让同一编号在凭证过期后再领、拿到新凭证 | `Partial` |
| `retryAfter` 按排队估算并限制在上下界内 | [`internal/desktoprelease/quota_test.go:81`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/quota_test.go#L81) `TestRetryAfterStaysInRange`：估算公式、随机系数和两次限制上下界。排队人数和典型用时（最近 20 次成功的中位数，没有时用目标时长）的取值没有直接断言 | `Partial` |

### 决策依据

ADR D2，不变量 3、4。

## The Quota Follows This Round's Results

### 风险

不交回的下载不被算作失败，名额在带宽已经不够时还在涨；迟到或重复的回报、调整前发出的凭证扭曲本轮；名额只是用满、并没有人在等
就增长，把带宽挤得更满。

### 前置状态

自动模式，每轮 5 个结果，名额 10；可控时钟。

### 触发

本轮分别：5 个按时成功且达标、期间有人得到 `wait`；5 个按时成功且达标、有效凭证恰好等于名额但没人来领；3 个过期未交回加 2 个成功；
3 个成功但用时超过目标的 1.5 倍；过期后才交回成功；同一凭证交回两次；上一轮发出的凭证在本轮交回；切换生效版本；暂停推送。

### 必须成立

- 有人得到 `wait` 且中位数达标：名额加步长，不超过上限。
- 恰好用满、没人得到 `wait`：名额不变。
- 到期未交回记一次失败，计入本轮；至少一半失败（含过期）、或中位数超过目标的 1.5 倍时名额乘缩减系数，不低于下限。
- 失败按用时无穷长算中位数。
- 过期后才到的回报只存档：凭证仍是过期，成功失败计数和本轮结果都不变；重复的回报不计。
- 上一轮发出的凭证不计入本轮；切换到一个版本时名额回到下限、开始新一轮；暂停推送不重置名额。

### 禁止结果

- 名额在本轮没人得到 `wait` 时增长。
- 迟到的回报把过期改成成功，或成为本轮的结果。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 过期算失败、迟到回报只存档、重复回报不计 | [`internal/store/desktop_releases_test.go:151`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L151) `TestDesktopTicketsHonorTheQuota`：重复回报不计，迟到回报后凭证仍是过期、只存下所报内容；[`internal/store/desktop_releases_test.go:381`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L381) `TestDesktopRepeatedReportSavesARoundItsExpiryCompleted`：过期凑齐一轮；失败按无穷长算中位数见 [`internal/desktoprelease/quota_test.go:52`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/quota_test.go#L52) `TestEvaluateIsAdditiveIncreaseMultiplicativeDecrease`。这些测试用固定名额、不做评估，证明不了自动模式下迟到的成功回报不参与本轮评估：把实现改成迟到的成功重新计入本轮，现有测试仍全过 | `Partial` |
| 增长只在本轮有人得到 `wait` 时；恰好用满不增长 | [`internal/store/desktop_releases_test.go:317`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L317) `TestDesktopQuotaAdjustsByRounds`；[`internal/desktoprelease/quota_test.go:52`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/quota_test.go#L52) `TestEvaluateIsAdditiveIncreaseMultiplicativeDecrease` | `Covered` |
| 只算本轮发出的凭证、切换回到下限 | [`internal/store/desktop_releases_test.go:317`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L317) `TestDesktopQuotaAdjustsByRounds`：切换后回到下限、改参数时收进新范围。其中上一轮凭证在本轮交回的那一步，计入与不计入结果相同，不能区分；暂停不重置没有测试 | `Partial` |

### 决策依据

ADR D2、D3，不变量 5、12。

## Downloads Need A Valid Ticket

### 风险

谁都能拿到安装包的下载链接，名额形同虚设；或链接长期有效、被转发后无法收回。

### 前置状态

私有桶里有生效版本的包；一个持有有效凭证的编号、一个没有凭证的编号、一个已交回的编号。`V2_PUBLIC_URL` 分别为域名根和带路径。

### 触发

查更新后访问清单里的下载地址；不带凭证直接访问对象存储；用带路径的 `V2_PUBLIC_URL` 启动。

### 必须成立

- 有效凭证：302 到预签名 GET，15 分钟内有效，响应不缓存；跟随后得到的内容与登记的 SHA256 一致。
- 没有凭证、已交回、已过期：403 `ticket_required`；非生效版本 409。
- 匿名访问对象存储被拒绝。
- 清单里的下载地址是 `<V2_PUBLIC_URL>/api/v2/desktop-updates/download?…`，与查更新、领凭证在同一个域名根下；带路径的
  `V2_PUBLIC_URL` 拒绝启动。

### 禁止结果

- 清单或任何公开接口直接给出对象存储的长期链接。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 有效凭证才跳转，链接 15 分钟过期 | [`internal/server/desktop_releases_test.go:192`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L192) `TestDesktopUpdatesForDesktops`：302 带 `Cache-Control: no-store`，跟随后取到内容；别的本机、已交回、非生效版本被拒；[`internal/store/desktop_releases_test.go:275`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/store/desktop_releases_test.go#L275) `TestDesktopDownloadNeedsALiveTicket`：过期、别的平台、别的本机被拒。15 分钟有效期没有断言（[`internal/desktoprelease/storage_test.go:19`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/storage_test.go#L19) `TestPresignMatchesTheAWSExample` 只验签名格式），跟随后只比对内容、没有核对 SHA256 | `Partial` |
| 匿名访问对象存储被拒 | [`internal/desktoprelease/storage_test.go:89`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/storage_test.go#L89) `TestPresignedLinksWorkAgainstAPrivateVersionedBucket`：匿名、过期、换了路径的链接都是 403。只针对模拟的私有桶，真实网关的桶权限没有自动化测试 | `Partial` |
| 下载地址取自域名根的 `V2_PUBLIC_URL`，带路径拒绝启动 | [`internal/server/desktop_releases_test.go:272`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L272) `TestDesktopDownloadLinksUseThePublicURL`；[`deployment_test.go:50`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/deployment_test.go#L50) `TestPublicURL`：带路径的 `V2_PUBLIC_URL` 被拒绝（本 PR 之前已有） | `Covered` |

### 决策依据

ADR D2、D4，不变量 9、13。

## Storage Keys Stay In Cloud

### 风险

SK 出现在接口回答或日志里；登记的 SK 明文入库或能与其他密文互换；调用方指定上传路径覆盖别的对象；探测留下删除标记。

### 前置状态

分别用环境变量配置和接口登记两种方式；配和不配 `V2_MARKET_CREDENTIAL_KEY`；之后更换该密钥。

### 触发

读存储配置；登记、重新登记（新配置可用和不可用）；签上传、下载、探测链接并清理；签已生效版本的上传；解不开登记的 SK。

### 必须成立

- 回答只给 AK 末 4 位，不给 SK；日志不含 SK。
- 没配加密密钥时不接受登记；登记的 SK 是绑定本用途和存储地址、桶的密文。
- 重新登记只在新配置试过后替换旧的。
- 上传路径是 `<前缀>/<版本>/<SHA256 前 12 位>/<文件名>`，调用方不能指定；已生效版本不签。
- 探测后该对象的所有版本和删除标记都被删掉。
- 解不开 SK 时登记版本、签链接、探测与清理和下载跳转返回 409 `storage_credentials_unreadable`，查更新与领凭证照常。
- 所有签名是 V2、路径风格、Content-Type 为空；预签名不用于删除。

### 禁止结果

- 接口或日志出现 SK。
- 探测或清理后桶里留下版本或删除标记。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| SK 不出现在回答和日志 | [`internal/server/desktop_releases_test.go:472`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L472) `TestDesktopStorageRegistrationAndUploads`：回答没有 SK，库里没有明文；[`internal/server/desktop_releases_test.go:618`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L618) `TestDesktopStorageNotRegistrable`；[`internal/desktoprelease/config_test.go:14`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/config_test.go#L14) `TestConfigFromEnv`、[`desktop_release_startup_test.go:11`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/desktop_release_startup_test.go#L11) `TestStartupRefusesPartialDesktopReleaseStorage`、[`internal/desktoprelease/storage_test.go:189`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/storage_test.go#L189) `TestProbeExplainsFailures`：错误信息不含密钥和签名。没有检查服务日志输出 | `Partial` |
| 加密绑定用途、没有密钥不接受登记、解不开时的回答 | [`internal/desktoprelease/config_test.go:66`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/config_test.go#L66) `TestSealedKeysOpenOnlyForTheirBucket`：换了存储地址解不开；[`internal/server/desktop_releases_test.go:618`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L618) `TestDesktopStorageNotRegistrable`：没配 `V2_MARKET_CREDENTIAL_KEY` 时 409 `storage_not_registrable`；[`internal/server/desktop_releases_test.go:711`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L711) `TestDesktopStorageKeysThatNoLongerDecrypt`：签链接和下载跳转 409，查更新和领凭证照常。与市场凭据等其他用途的密文不能互换没有直接测试 | `Partial` |
| 上传路径由 Cloud 算、已生效不签 | [`internal/server/desktop_releases_test.go:472`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L472) `TestDesktopStorageRegistrationAndUploads`；[`internal/desktoprelease/release_test.go:66`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/release_test.go#L66) `TestObjectKeys`；[`internal/desktoprelease/release_test.go:105`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/release_test.go#L105) `TestInstallerNamesAndKeys` | `Covered` |
| 探测与清理不留残余 | [`internal/desktoprelease/storage_test.go:134`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/storage_test.go#L134) `TestDeleteAllVersionsLeavesNothing`；[`internal/desktoprelease/storage_test.go:176`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/storage_test.go#L176) `TestProbeUploadsReadsBackAndDeletesEveryVersion`；[`internal/server/desktop_releases_test.go:472`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L472) `TestDesktopStorageRegistrationAndUploads`：登记探测和 `DELETE /uploads/probe` 后桶里为空，只接受 `_probe/` 下的路径。都针对模拟的多版本桶 | `Covered` |
| 签名是 V2、路径风格、Content-Type 为空 | [`internal/desktoprelease/storage_test.go:19`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/storage_test.go#L19) `TestPresignMatchesTheAWSExample`；[`internal/desktoprelease/s3test/s3test_test.go:42`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/s3test/s3test_test.go#L42) `TestHeaderFormSignature` | `Covered` |

### 决策依据

ADR D4，不变量 6、7。

## Only Maintainers Write

### 风险

任何能登录的员工都能暂停或切换全公司的版本、改名额或登记存储地址。

### 前置状态

维护者名单分别为空、只含 A；账号 A、B 都已登录；一个未登录的请求。

### 触发

每个写接口与读接口；公开的查更新、领凭证、下载跳转、交回。

### 必须成立

- 名单为空时，所有写接口对任何人返回 403 `not_maintainer`。
- 名单含 A 时，只有 A 能写，B 能读不能写。
- 读接口登录即可；公开接口不需要登录。

### 禁止结果

- 任何写接口漏掉名单检查。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 名单为空时全部写接口拒绝 | [`internal/server/desktop_releases_test.go:426`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L426) `TestDesktopReleaseManagementIsReadOnlyWithoutMaintainers`：逐个调用全部 10 个写接口 | `Covered` |
| 名单内外的读写 | [`internal/server/desktop_releases_test.go:380`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L380) `TestDesktopReleaseWritesNeedAMaintainerWhenListed` | `Covered` |
| 公开接口不需登录 | [`internal/server/desktop_releases_test.go:192`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L192) `TestDesktopUpdatesForDesktops`：四个公开接口都不带令牌；[`internal/server/desktop_releases_test.go:286`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L286) `TestDesktopReleaseManagement`：未登录读返回 401 | `Covered` |

### 决策依据

ADR D6，不变量 8。

## Usage Statistics Stay Anonymous

### 风险

本机编号被与账号或 IP 对应起来；统计接口或下载情况向普通登录用户暴露单台机器；凭证编号外泄，别人能替持有者交回、结束下载。

### 前置状态

同一台机器既查更新又以账号登录，并领过凭证；维护者名单只含 A，B 已登录；Cloud 前面有记访问日志的入口。

### 触发

查更新；A、B 分别读统计和下载情况。

### 必须成立

- 客户端记录只有本机编号、版本和时间，不含账号、IP。
- 统计接口只返回汇总数和版本分布。
- B 读下载情况只得到汇总，没有单次下载明细；A 另得到明细，每条只有本机编号、版本、结果、字节数、用时、错误短词和发出与结束时间。
- 任何回答都不含凭证编号。
- 入口的访问日志不含查更新和下载跳转的查询串。

### 禁止结果

- 表或日志里同时出现本机编号与账号或 IP。
- 非维护者的回答里出现本机编号；任何回答里出现凭证编号。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 记录不含账号、IP | 尚无：表结构（`v2-server/internal/store/migrations/0011_desktop_releases.sql`）没有这样的列，服务不记访问日志，但没有测试 | `Missing` |
| 统计只返回汇总 | [`internal/server/desktop_releases_test.go:665`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L665) `TestDesktopStatsFromUpdateChecks`：回答按契约校验，不允许多余字段；口径见 [`internal/desktoprelease/stats_test.go:8`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/desktoprelease/stats_test.go#L8) `TestComputeStatsDefinitions` | `Covered` |
| 下载明细只给维护者、不含凭证编号 | [`internal/server/desktop_releases_test.go:380`](https://github.com/ora-space/cloud/blob/498ba2506b3eb776c06e9b7b5f6cb10f28bfa5b2/v2-server/internal/server/desktop_releases_test.go#L380) `TestDesktopReleaseWritesNeedAMaintainerWhenListed`：非维护者没有明细，维护者的明细有本机编号、没有凭证编号 | `Covered` |
| 入口不记录查询串 | 尚无：是部署要求，由部署的人配置入口，不在 Cloud 代码里 | `Missing` |

### 决策依据

ADR D5、D6，不变量 11。
