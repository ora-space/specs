---
status: proposed
---

# Token 用量在部门网关权威账本幂等入账，计费与对账区分双源并剔除拨测

部门服务端（`ora-space/dept-llm-gateway`）用 PostgreSQL 账本权威记录私有与公司模型的 Token 用量：网关转发、插件差分上报和主动拨测都写入同一张 `token_usage_ledger`，按幂等键与插件轮次两种唯一约束去重；计费汇总与私有双源对账只消费参与计费的记录，拨测入库但不计费。遥测经两个严格校验的 HTTP 入口接收，批量用量整批原子校验、整批拒绝。

本根 ADR 为 `proposed`，评审通过后改为 `approved` 并补核心用例。它定义 `internal/store/` 与 `internal/telemetry/` 的契约，承接 [路由根 ADR](../routing/0-streaming-proxy-and-sla-routing.md) 明确留出的账本落地边界（circus#1791 owner 结论，2026-12-04）：账本写入不阻塞转发与策略发布的时序边界由路由根 ADR 承担，本 ADR 不重复定义。遥测入口的鉴权、允许的上报来源限制、工号/部门与已认证身份的绑定由装配层（接口接入设计）落实，不在本 ADR 范围内。`company_billing_api` 来源与 `sso` 身份来源只是预留扩展位，实际对接另行决策。该服务独立于 Ora Cloud 模型代理，不迁移 Cloud 的连接、凭据和用量记录。

## D1 账本按幂等键与插件轮次双约束去重，重复不算错误

`token_usage_ledger` 承载用量事实，`sla_and_audit_events` 承载熔断状态切换与审计事件。迁移从 `0001` 起按文件名顺序编号，执行器按文件名遍历、advisory lock 串行、可重复执行；合并前按目标分支 main 的最新编号顺延。

幂等由两条互补的唯一约束保证，写入用不带冲突目标的 `ON CONFLICT DO NOTHING`，两条约束任一命中都算重复：

| 约束 | 覆盖的重传形态 |
|---|---|
| `idempotency_key` 唯一（非空，≤200 字符） | 网关重投、客户端队列按原键重传 |
| 插件 `(session_id, turn_id)` 部分唯一索引，覆盖全部 `source='plugin'` 行 | 插件同一轮次换了幂等键重传 |

插件行必须携带 `session_id` 与 `turn_id`：存储校验按字段拒绝，数据库 `CHECK` 约束兜底。缺标识的插件行不受轮次约束保护，换键重传会双记账，因此不允许存在。

逐条写入结果区分 `inserted` 与 `duplicate`，重复不是错误。批量写入在单事务内完成，逐条结果按实际插入行的完整身份（幂等键 + 来源 + 会话 + 轮次）映射回入参位置：批内幂等键与轮次约束交叉命中时（前一条被轮次约束跳过、后一条共用同一幂等键真正插入），结果不会标反。

字段语义与存储范围在写库前校验，非法输入按字段拒绝而不是到 SQL 才失败：

- `source ∈ {gateway, plugin, company_billing_api}`、`provider_bucket ∈ {private, company}`、`identity_source ∈ {worker_id, sso}`（缺省 `worker_id`）；`user_account`、`model_id`、`occurred_at` 必填，时间以 UTC 落库。
- 四项分量 `input / output / cached_read / cached_write` 非负，总和不得超出 `BIGINT`；`total_tokens` 由分量生成，调用方携带总量时必须一致，避免两套口径静默分叉。
- `usage_missing=true` 表示上游没有返回 usage，四项分量必须为零；它与「明确观测到零 token」是两条不同事实，不得合并（对齐路由根 ADR 的观测语义）。
- `credential_fingerprint` 只接受 `^[0-9a-f]{8,64}$` 的不可逆短指纹；接口没有凭据原值字段，落库也不存原值。
- `http_status` 为 100–599 或 0（未测量）；`ttft_ms`、`duration_ms` 在 0 到 `INTEGER` 上界之间，0 表示未测量，落库为 NULL。

选择双约束是因为两类重试的键稳定性不同：网关重投保留原键，插件差分上报可能在重启或队列重建后换键，只有轮次身份稳定。范围校验前置是因为数据库拒绝会让整批收到「暂时不可用」，客户端将无限重传同一份永远无法入库的批次。

## D2 计费口径：私有以网关为权威，公司以插件为权威，拨测入库不计费

| 口径 | 谓词 | 权威来源的理由 |
|---|---|---|
| 私有模型 | `source='gateway' AND provider_bucket='private' AND is_probe=FALSE` | 私有流量必经网关，插件可被绕过或漏报 |
| 公司模型 | `source='plugin' AND provider_bucket='company'` | 公司模型不经网关，插件是唯一观测点 |

拨测记录（`is_probe=true`）照常入库，供观测与审计；计费汇总按上表剔除。拨测使用固定系统监控账号（如 `dept-prober`，可配置、非真实员工工号），不归属任何员工。

汇总按 `user_account`、`department` 分别聚合，时间区间左闭右开 `[from, to)`，输出四项分量与总量。`usage_missing` 记录参与计数但不贡献 token，缺失与零在汇总中可区分。

## D3 私有双源对账在分组前剔除拨测与不参与对账的来源

`ReconcilePrivateUsage` 在同一工号与时间区间下并列网关与插件两侧的私有记录，输出差额，用于发现插件漏报与绕过网关。只出现在一侧的工号也返回，另一侧为零。

输入在分组前限定为 `provider_bucket='private' AND source IN ('gateway','plugin') AND is_probe=FALSE`：区间内只有拨测记录的账号（如监控专用账号）不出现在对账结果里；真实上报零 token 的工号仍保留。若只在聚合表达式里剔除拨测，监控账号会以两侧全零的噪音行进入差额表。

## D4 遥测接收：批量整批原子校验，报文严格拒绝未知字段与尾随内容

两个入口都由 `telemetry.NewHandler(...)` 构造、`Register(mux)` 挂载，本领域不启动 HTTP Server。请求体限 1 MiB，只接受单个 JSON 对象：解码后必须到达 EOF，任何尾随内容（包括多余的闭合分隔符）返回 400 且不触及写入层。字段用 `snake_case`，拒绝未知字段（与插件侧 `telemetry.ts` 冻结，circus#1791 确认）。

`POST /v1/telemetry/usage`：

- `records` 非空且 ≤100 条；空批、超限分别返回 400（`empty_batch` / `batch_too_large`）。
- 整批原子校验：任一条非法则整批拒绝、零写入，400（`invalid_record`）携带逐条 `records[].index / field / reason`，客户端修正后整批重传。
- 合法批次单事务幂等入库，200 返回 `accepted` / `duplicated` 计数；重复重传安全。
- 数据库故障返回 503（`store_unavailable`），客户端可原样重试同一批。400 与 503 的语义边界：400 重试永远不会成功，503 可以。

`POST /v1/telemetry/event`：

- 单条事件按 `idempotency_key` 幂等入库，200 返回计数。
- `event_kind` 非空且 ≤64 字符，由产生事件的轨道命名（熔断切换、降级、401、客户端网络异常、命令拦截审计等），存储层不写死清单；`from_state` / `to_state` 缺省或属于 `HEALTHY / DEGRADED / HALF_OPEN`。
- `detail` 必须是 JSON 对象，递归检查对象与数组的每一层，拒绝凭据字段名（`authorization`、`api_key`、`apikey`、`access_token`、`accesstoken`、`password`，大小写不敏感）。请求头等结构化数据常以对象数组出现，只递归对象会让凭据原值随 JSONB 持久化。

整批拒绝而不是逐条部分接受，是为了让客户端队列的重传语义保持简单：批次要么全部入账（含幂等重复），要么原样保留等待修正，不需要逐条跟踪部分成功状态。代价是一条坏记录会拖住同批好记录，由客户端按错误位置修复承担。

## D5 Go 接缝：写入失败原样返回，拨测经装配层适配写账

```go
type UsageLedgerWriter interface {
    RecordUsage(ctx context.Context, rec UsageRecord) (Outcome, error)
}
type EventWriter interface {
    RecordEvent(ctx context.Context, ev Event) (Outcome, error)
}
```

`Outcome` 区分 `Inserted` 与 `Duplicate`。写入失败把错误原样返回给调用方自行观测，存储层不吞错、不无限重试；账本写入及其失败处理不得阻塞模型转发或路由策略发布（时序边界见路由根 ADR D1）。

主动拨测轨道（`internal/prober/`）经自己的写账端口由装配层适配到本账本，字段对齐为：`Source=gateway`、`ProviderBucket=private`、`IsProbe=true`、`UserAccount` 为可配置的系统监控账号；`CredentialFingerprint` 取监控专用 API Key 的 SHA-256 小写十六进制前 16 位，绝不传入或记录明文 Key。拨测记录因此满足 D1 校验、按 D2 剔除计费、按 D3 不进入对账。

存储层不信任请求体自报的 `source`、`user_account`、`department` 作为已认证身份：允许的上报来源、工号与部门绑定由装配层按调用方身份校验后放行，本 ADR 只保证入库事实的完整性与幂等。

## 不变量

1. 同一幂等键至多入账一次；同一插件轮次换键重传也至多入账一次；批量逐条结果与实际插入行一致。
2. 不存在缺会话或轮次标识的插件行；非法插件行在存储校验与数据库约束两层都被拒绝。
3. 超出存储范围的数值在写库前按字段拒绝，整批零写入；数据库不会收到超范围参数。
4. 拨测记录入库但不进入计费汇总与对账；区间内只有拨测记录的账号不出现在对账结果。
5. `usage_missing` 与明确零 token 可区分；总量恒等于四项分量之和。
6. 凭据原值不进入账本与事件：用量只接受短指纹，事件 `detail` 任何层级（含数组）的凭据字段都被拒绝且事件未入库。
7. 两个 HTTP 入口只接受单个 JSON 对象；非法尾随内容返回 400 且未调用写入层。
8. 写入失败对调用方可观测，模型转发与策略发布不被账本写入阻塞。

## 为什么不是这些替代方案

| 方案 | 否决理由 |
|---|---|
| 逐条部分接受（partial success） | 客户端须逐条跟踪部分成功状态，重传语义复杂；整批拒绝 + 幂等重传更简单。承认其单条坏记录不拖批的优点，由错误位置定位修复承担 |
| 只按幂等键单约束去重 | 插件换键重传同一轮次会双记账，计费权威失效 |
| 范围校验交给数据库报错 | 超范围批次被报成 503，客户端无限重传永远无法入库的批次 |
| 拨测不入库 | 拨测观测失去审计与对账依据；入库 + 口径剔除同时满足可观测与计费准确 |
| 事件 detail 只递归对象 | 对象数组中的凭据字段漏检，原值随 JSONB 持久化 |
| 账本契约并入路由根 ADR | owner 结论（circus#1791）：账本存储是独立落地边界，路由 ADR 只保留时序边界 |
| 存储凭据原值便于审计关联 | 泄漏面不可接受；不可逆短指纹已满足关联需求 |

## 本决策未解决的问题

- 遥测与策略端点的鉴权、上报来源限制与身份绑定：由装配层接口接入设计定义，超出存储与接收契约。
- 账本保留期、分区与归档：数据量增长后的运维决策，当前不设保留义务。
- `company_billing_api` 与 `sso` 的实际对接：仅预留枚举位，对接时另立决策。
- 多实例部署与迁移协调：与路由根 ADR 一致，留给部署设计。

## 落地顺序

1. 迁移与存储层（`internal/store/`）：双约束幂等、范围校验、汇总与对账。完成条件：真实 PostgreSQL 上 `gofmt`、`go vet`、`go test -race` 全绿。
2. 遥测接收（`internal/telemetry/`）：两个入口的严格校验与幂等入库，与存储层同 PR 交付（dept-llm-gateway#1，运行 circus#1791）。
3. 装配（角色 C，circus#1777）：挂载入口、落实鉴权与身份绑定、适配拨测写账端口。
4. 落地运行（三个运行 3/3）：实现合并后把本 ADR 改为 `implemented`，按最终实现同步正文并回填核心用例证据。

核心用例位于 `test-cases/dept-llm-gateway/billing/usage-ledger-and-telemetry.md`，在本 ADR 评审通过、状态改为 `approved` 后依据最终同意的决策补充；引用未合并代码的证据留到落地运行。