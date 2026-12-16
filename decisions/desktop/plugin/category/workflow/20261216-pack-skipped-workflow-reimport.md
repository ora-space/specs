---
status: proposed
---

# Pack 安装对已跳过的市场 Workflow 成员做周期内补导入，不复活已删副本

Desktop 从市场安装 Pack 且没有失败回滚（`failed.is_none()`）时，本次新装的
`InstallOutcome::PackInstalled.members` 照旧按 `MarketplaceImportOperation::Install` 处理工作流文档、开启新安装
周期；`InstallOutcome::PackInstalled.skipped` 中属于市场来源的 `kind = "workflow"` 成员改为按周期内
`MarketplaceImportOperation::Retry` 重判：没有来源记录或此前失败未落终态的路径补导入，`conflict_skipped` 按
当前存活工作流重判，副本存活保持 `SkippedProcessed`，用户已删除的副本保持 `SkippedDeletedCopy`、绝不复活。
前端对 `skipped` 成员的结果只在产生 `Imported` / `SkippedConflict` / `Failed` 时并入现有安装导入报告与
warning Toast；只产生 `SkippedProcessed` 时保持静默；没有任何新导入且只剩 `SkippedDeletedCopy` 时在成功
提示中明确说明恢复方法。影响面限于 Desktop 市场 Pack 安装的 Workflow 文档导入与设置界面呈现。

本文为 `proposed`，供规格评审。范围包括 Desktop 后端的 Pack 安装与市场工作流导入，以及设置界面的 Pack
安装结果呈现；不改写 Pack 的成员安装、跳过与回滚语义，也不改变单插件安装、升级、卡片重试、卸载和本地
`.orax` 导入的行为。Cloud 沿用自己的[资产导入规则](../../../../cloud/plugin-marketplace/20261016-workflow-plugin-assets.md)。
现有 `workflow_document_imports` 来源记录直接适用，无需迁移、启动扫描或按名称回填；跨版本遗留的无记录
路径只在用户再次安装 Pack 时按本文补导入。本决策不承担 `InstalledPacksSection` 成员列表跳转
`PluginManager` 的交互补齐，也不承担导入结果的宿主日志记录。

## 背景

Pack 安装目前只为本次实际安装成功的 `members` 采集工作流文档；已经在装的成员进入 `skipped`，本次不读取
其文档。这留下两类用户可见的缺口：

- **跨版本遗留**：用户在尚无 `workflow_document_imports` 来源表的旧版本装过含 workflow 成员的 Pack，
  升级后回到市场反复点击 Pack「安装」，成员都已安装、全部返回 `skipped`，工作流零导入，前端仍弹出
  绿色成功提示。
- **新版本内的恢复缺口**：首次安装 Pack 时，成员文档可能因同名冲突记为 `conflict_skipped`，或因单文档
  读取、解析失败而没有终态记录；用户清理同名工作流或修复条件后，直觉是回到市场再点一次 Pack「安装」，
  但全员 `skipped` 时补导不会发生。

现有补导入口只有已安装成员卡片上的「重试导入未导入的文档」，而 Pack 详情页的成员列表不可点击，用户
必须理解 Pack 与成员插件是两个安装单位才能找到入口。前置修复已经把非 UTF-8 文档降为单文档 `Failed`、
可重试，不再让一份损坏文档导致整次 Pack 安装失败，因此把文档扫描范围扩大到 `skipped` 成员是安全的。

## 继承与修改

| 前序约定 | 本文处理 |
| --- | --- |
| [Workflow 插件类别根决策](0-workflow-package-format.md) D2–D6：固定浅层文档布局、发现阶段不解析文档、逐文档独立创建并发布首个快照、副本是用户数据、`workflows.namespace` 恒为 `local` | 继承，不变：补导只读取 `skipped` 成员已安装包内的 `assets/workflows/*.json`，按同一套解析、发布与来源规则处理 |
| [Plugin Pack 根决策](../pack/0-plugin-pack.md) D2、D4–D5：已安装任意版本的成员跳过、不下载不升级、不新增归属；成员安装失败按规则回滚 | 继承，不变：`skipped` 成员仍不重新下载、不改变版本、不新增归属；本决策只在 Pack 安装成功且未失败回滚后，对其 Workflow 文档执行补导入，不改成员安装、跳过与回滚语义 |
| [市场工作流导入](20261109-marketplace-workflow-import.md) D1：Pack 按 `InstallOutcome::PackInstalled.members` 的成员各自身份处理文档，未成功安装的成员不创建副本；升级只增不改、一份文档失败不阻断其余文档 | **修改**：Pack 安装未失败回滚时，除 `members` 照旧按 `Install` 处理外，`skipped` 中市场来源的 Workflow 成员按其自身身份按周期内 `Retry` 补导入；安装失败回滚时不补导；`local/` 命名空间严格排除（本文 D1） |
| 同上 D2：来源键由 canonical Plugin ID 与包内路径构成，终态记录跨版本、卸载重装和用户删除保留 | 继承，不变：补导沿用同一来源键、无终态记录的失败可重试、已删除副本记录保留与不按名称推断来源（本文 D1） |
| 同上 D3：显式重试与升级使用同一套来源判定，副本、首个已发布快照与来源记录以读到的前状态为条件原子提交 | 继承，不变：Pack 的 `skipped` 成员补导直接复用 `MarketplaceImportOperation::Retry` 的判定与提交规则，不另写一套判定（本文 D1） |
| 同上 D4（经 `20261124` D3 修改后）：安装与重试的逐文档结果、导入报告弹窗、未交付非成功样式 | **修改**：`skipped` 成员的文档结果并入同一 `InstallPluginResponse.workflows`；其 `SkippedProcessed` 保持静默，`Imported` / `SkippedConflict` / `Failed` 按现有安装报告与 warning Toast 规则呈现；无新导入且只剩 `SkippedDeletedCopy` 时改用「卸载对应成员再重装」的明确提示（本文 D2） |
| [市场工作流冲突恢复](20261124-marketplace-workflow-conflict-recovery.md) D1：安装周期划分——Pack 仅 `InstallOutcome::PackInstalled.members` 中本次实际安装成功的 Workflow 成员进入新周期；按前状态、当前存活与同名状态判定结果的表格 | **修改**：Pack 成功安装时，`skipped` 中市场来源的 Workflow 成员不进入新周期，改按周期内 `Retry` 判定：无记录补导入；`conflict_skipped` 按当前存活工作流重判，冲突已清则导入、仍冲突返回 `SkippedConflict`；`imported` 且副本存活返回 `SkippedProcessed`；`imported` 且副本已删除返回 `SkippedDeletedCopy`、绝不复活。`members` 继续走 `Install` 并开启新周期（本文 D1） |
| 同上 D2：来源转换以读到的前状态为条件、并发重判与并发同名回滚为 `SkippedConflict` | 继承，不变：`skipped` 成员补导由同一 `Retry` 处理器逐文档执行，条件写入、重判上限与原子提交继续适用（本文 D1） |
| 同上 D3：安装/卡片重试任意 `SkippedConflict` 打开「未导入」报告弹窗，含 `Imported` / `Failed` 打开报告，未交付非成功样式，已删除副本中性呈现及恢复文案 | **修改**：Pack 安装中 `skipped` 成员的结果并入同一规则：`Imported` / `Failed` / `SkippedConflict` 按安装触发（`install`）规则参加报告与 warning Toast，已知冲突标记只按前状态计算、不改变安装触发打开报告的规则；其 `SkippedProcessed` 静默；其 `SkippedDeletedCopy` 不单独打开报告、不改变成功样式，全员跳过且只剩已删副本时改用明确的恢复提示（本文 D2） |
| 同上不变量 1–5 | 不变量 1、2、4 继承不变；不变量 3、5 按上述修改与补充由本文不变量 1–8 表达 |

## 决策

### D1：Pack 安装未失败回滚时，`skipped` 市场 Workflow 成员走周期内 `Retry`

**触发与分区。** 依据 `InstallOutcome::PackInstalled { members, skipped, failed }` 分区处理：

1. `failed.is_none()` 时：
   - `members`（本次新装成员）照旧走 `MarketplaceImportOperation::Install`，开启新的安装周期；
   - `skipped` 中属于市场来源的 `kind = "workflow"` 成员走 `MarketplaceImportOperation::Retry`，不开启新周期。
2. `failed.is_some()`（成员安装失败、Pack 安装已回滚）时：不扫描 `skipped` 成员的文档，不做任何补导；
   `members` 的既有处理保持不变（含回滚未完成而保留的残留成员也不借失败安装触发跳过成员的补导）。

**处理资格。** 只处理同时满足以下条件的 `skipped` 成员：

- 已安装包清单的 `kind = "workflow"`；非 workflow 成员不产生文档结果。
- 成员的 canonical Plugin ID 来自市场源（namespace 由市场源派生），严格排除保留的 `local` 命名空间。
  本地 `.orax` 导入的插件位于 `local/` 命名空间、不写 `workflow_document_imports`；即使它出现在 `skipped`
  中也不读取文档、不补导、不写来源记录。本地导入继续沿用显式逐文档导入与同名失败规则。

每个被判定文档的来源身份是成员自己的 canonical Plugin ID 与包内路径，来源键
`(source_namespace, identifier, document_path)` 不变；不能用 Pack 身份替代成员身份。成员间、文档间彼此
独立：一份文档失败不阻断同成员其他文档或其他成员，也不让已成功的 Pack 安装失败或回滚成员。

**`Retry` 判定结果。** 判定的来源记录与前状态语义与卡片重试、升级使用的 `Retry` 完全相同：

| 前状态（来源记录 + 当前副本） | 补导结果 | 来源记录变化 |
| --- | --- | --- |
| 无记录（旧版遗留或此前失败未落终态） | 尝试导入：成功返回 `Imported`；同名冲突返回 `SkippedConflict`（携带当前阻塞工作流名，`known_conflict = false`）；其他失败返回 `Failed` | 成功写 `imported`；同名写 `conflict_skipped`；其他失败不写终态记录，仍可重试 |
| `conflict_skipped` | 按当前存活工作流重判：冲突已清除则导入并返回 `Imported`；仍同名则保留冲突记录并返回 `SkippedConflict`（当前阻塞名；前状态是冲突记录，故 `known_conflict = true`） | 导入成功改写为 `imported`；仍冲突保持 `conflict_skipped` |
| `imported`，副本存活（含已改名、编辑） | `SkippedProcessed`，不重复导入、不覆盖、不改名 | 保持 `imported` 与副本关联 |
| `imported`，副本已删除（不存在或 `is_deleted = 1`） | `SkippedDeletedCopy`，绝不复活用户已删副本 | 保持 `imported` 记录与删除事实 |

补导结果与 `members` 的导入结果一起返回在同一次 `InstallPluginResponse.workflows` 中，每项带成员
canonical Plugin ID 与包内路径，由调用方和前端按成员归因；`SkippedProcessed` 与 `SkippedDeletedCopy` 也如实
返回、不在后端按展示规则过滤。文档读取沿用与新装成员相同的包内文档读取路径和失败边界：内容错误（无效
JSON、图不可执行、非 UTF-8 等）只让该文档返回 `Failed` 并保留可重试资格，真正的 IO 错误仍按
`20261109` D1 的既有约定处理。来源转换以读到的前状态为条件提交，并发重判、并发同名回滚为
`SkippedConflict` 等规则沿用 `20261124` D2，不在 Pack 补导里另写判定。

为什么这样选：把「Pack 安装周期」与「同周期内未交付文档的补齐」解耦。`members` 是新安装，仍按
`Install` 开启新周期；`skipped` 成员仍是原来那个已安装周期，只是借用户再次安装 Pack 的动作，对该周期内
尚未交付的文档重跑一次已有的 `Retry` 判定。它直接兑现「再点一次 Pack 安装就能补齐」的直觉，同时守住
两条红线：不复活用户已删除的副本（`Retry` 维持 `ImportedDeleted`），不触碰本地 `.orax` 与 `local/` 插件。
复用已有 `Retry` 处理器，不需要新的状态机、记录类型或数据迁移。代价是成功的 Pack 安装会多读取一次
`skipped` 中市场 workflow 成员的文档，响应也会新增这些成员的文档结果；前端需要按 `PackInstalled.skipped`
的成员 ID 区分被跳过成员的结果并应用 D2 的呈现规则。

### D2：前端区分静默、现有安装报告与已删副本提示

`InstallPluginResponse.workflows` 中来自 `skipped` 成员的结果按以下规则呈现：

1. **只有 `SkippedProcessed` 时保持静默。** 被跳过成员的 `SkippedProcessed`（副本仍存活）不进入文档摘要、
   不打开报告、不改变成功样式，也不触发 warning Toast；Pack 安装成功提示保持现有成员新装/跳过计数摘要，
   不制造额外噪音。
2. **`Imported` / `SkippedConflict` / `Failed` 并入现有安装规则。** 这些结果按「安装」触发与本次新装成员的
   文档结果同等参与现有报告与 Toast 规则：返回含 `Imported` 或 `Failed`，或含任意 `SkippedConflict`（包括
   前状态为 `conflict_skipped` 的已知冲突，`known_conflict` 不改变安装触发是否打开报告）时，打开逐工作流
   依赖报告弹窗并列入对应分组；整批没有任何 `Imported` 且存在 `Failed` 或冲突时，使用未交付非成功样式
   （warning Toast）；有 `Imported` 时保持成功样式并附导入摘要。`SkippedProcessed` 仍不计入摘要。
3. **`SkippedDeletedCopy` 中性呈现与明确恢复提示。** 被跳过成员的已删副本不是失败也不是冲突，不单独打开
   报告弹窗、不改变成功样式；它的恢复路径是卸载对应成员后重新安装（成功重装会为该成员开启新周期并恢复
   已删副本），而不是卡片重试或升级。当本次 Pack 安装没有任何 `Imported`、没有任何 `SkippedConflict` 或
   `Failed`，且存在至少一份来自被跳过成员的 `SkippedDeletedCopy` 时（典型为全员 `skipped`、无新导入且
   只有已删副本，其余为静默的 `SkippedProcessed`），在成功提示中明确提示「已跳过成员的工作流副本已被删除，如需恢复请先卸载对应成员再重装」。当报告弹窗因同批其他结果打开时，被跳过成员的已删副本沿用同一恢复指引（副本已删除，如需恢复请先卸载对应成员再重装），而不是卡片重试或普通安装的「副本已删除，卸载后重装可恢复」。

为什么这样选：用户主动点击 Pack「安装」是在要求交付文档，因此冲突或失败属于当下的可操作信息，按安装
触发弹报告与 warning 样式，而不是像自动升级那样把已知冲突当作中性计数；副本仍存活是正常状态，重述
「此前已处理」只会制造弹窗和摘要噪音；副本已删除是用户自己的选择，不改成功样式，但必须给出与普通安装
和卡片重试不同的恢复路径，避免只显示模糊的「集合包安装完成」。

## 不变量

1. 只有 `InstallOutcome::PackInstalled` 且 `failed` 为 `None` 时，才对 `skipped` 中市场来源的 Workflow 成员
   补导；安装失败或回滚时不读取、不导入任何 `skipped` 成员文档。
2. 只有本次 `members` 开启新安装周期；`skipped` 成员始终按周期内 `Retry` 判定，不进入新周期。
3. 补导以成员自身 canonical Plugin ID 作为来源身份，不把文档记到 Pack 名下；来源键与终态记录规则
   保持不变。
4. 被跳过成员的已删除副本永不复活（返回 `SkippedDeletedCopy`）；存活副本永不重复创建、不覆盖、不改名
   （返回 `SkippedProcessed`）。
5. `conflict_skipped` 按当前存活工作流重判：冲突清除则导入并改写为 `imported`，仍同名则保留
   `conflict_skipped` 并返回带当前阻塞工作流名的 `SkippedConflict`。
6. `local/` 命名空间的插件与本地 `.orax` 导入路径不参与补导、不产生市场来源记录，本地导入的同名失败
   行为不变。
7. 补导逐文档独立：单份文档失败不阻断其他文档或其他成员，不使已成功的 Pack 安装失败，也不回滚成员。
8. 前端对被跳过成员只产生 `SkippedProcessed` 时保持静默；`Imported` / `SkippedConflict` / `Failed` 沿用现有
   安装导入报告与 warning Toast 规则；没有新导入且只剩 `SkippedDeletedCopy` 时明确给出「卸载对应成员
   再重装」的恢复提示。

## 为什么不是这些替代方案

| 方案 | 取舍与否决理由 |
| --- | --- |
| 方案 A：后端不动，只补前端跳转和中性提示，让用户去成员卡片重试 | 改动面最小、不修订 ADR；但用户回到市场再点 Pack「安装」依然零导入，仍需理解 Pack 与成员是两个安装单位并多步跳转，不解决直觉缺口。 |
| 方案 C：升级后启动时自动扫描已装 Pack 并全量回填 | 一次补齐；但违背 `20261109` / `20261124` 显式不承担启动时全量回填的边界与根决策 D3「发现阶段不解析文档」，有误伤本地 `.orax` 的风险；`Backend::open` 阶段没有 UI 反馈，撞冲突只能静默写 `conflict_skipped`，后续还会被 `known_conflict` 压掉提示，形成二次黑盒。 |
| 对 `skipped` 成员同样走 `Install`，把重装 Pack 视为所有成员进入新周期 | 规则统一、复用安装入口；但会复活用户已删除的副本，违背 `20261124`「不复活 `ImportedDeleted`」的红线。成功重装仍只在用户卸载对应成员后才为该成员开启新周期。 |
| 只补导无记录与冲突路径，前端保持现状 | 后端能补齐大部分场景；但已删副本会被混进普通安装摘要或看起来像新导入/失败，全员 `skipped` 且只剩已删副本时仍只有模糊的「集合包安装完成」，用户不知道如何恢复。 |
| 为 Pack 安装另写一套补导流程或新状态机，不复用 `MarketplaceImportOperation::Retry` | 可针对 Pack 定制；但会产生第二套来源判定与状态转换，容易与升级、卡片重试漂移，并引入新记录类型与迁移负担。 |

## 风险与兼容性

- **既有数据无需迁移**：来源表结构、来源键与记录状态均不变；旧版本遗留的无记录路径在下一次成功 Pack 安装
  时按 `Retry` 补导入，与首次升级补导入使用同一规则，不按名称推断来源。
- **读取范围扩大**：成功 Pack 安装现在会读取 `skipped` 中市场 workflow 成员的文档。内容错误只让单份文档
  失败（非 UTF-8 也在前置修复后归入此类）；真正的 IO 错误仍沿 `20261109` D1 的既有边界处理，不在本决策
  改变。
- **响应变大与前端归因**：`InstallPluginResponse.workflows` 可能包含被跳过成员的逐文档结果；调用方以
  `PackInstalled.skipped` 的成员 ID 区分来源并套用 D2，不能把被跳过成员的 `SkippedProcessed` 当作需要展示的
  文档摘要，也不能把 `SkippedDeletedCopy` 当作失败或「此前已处理」。
- **并发与部分失败**：补导复用 `Retry` 的条件提交与最多三次重判上限；单成员文档失败不影响其他成员或
  安装结果。Pack 安装提交成功之后才处理文档，文档结果不改变成员所有权登记。

## 本决策未解决的问题

- `InstalledPacksSection` 成员列表点击跳转 `PluginManager` 的 UX 补齐不属于本决策，由独立事项承接。
- 导入结果写入宿主日志（`MarketplaceWorkflowOutcome` 可观测性）不属于本决策，由独立事项承接。
- 用户不再次安装 Pack、也不主动重试时，旧版遗留的无记录路径不会自动补齐；启动或升级时的自动全量回填
  仍被本决策与 `20261109` / `20261124` 排除，若将来需要须另开决策。
- 真正的 IO 读取错误在 Pack 安装文档阶段的责任边界由 `20261109` 既有规则与后续修复承接，本决策不改变。

## 落地与验收

本决策按三个运行推进：运行 1（本 ADR）评审到 `approved`；运行 2 在 Desktop 实现后端补导与前端提示，
PR 描述写明实现本 ADR 且合并前 ADR 须为 `approved`；运行 3 在实现合并后将本 ADR 改为 `implemented`，按
最终实现同步正文并回填核心用例证据。

1. **ADR 评审到 `approved`**：本阶段为 `proposed`，不编写或维护核心测试用例。批准时按最终同意的方案同步
   核心用例：
   - 在[Workflow 插件包与文档导入](../../../../../test-cases/desktop/plugin/category/workflow/workflow-package-and-import.md)
     中补充验证义务：Pack 未失败回滚时，`skipped` 中市场 Workflow 成员按周期内 `Retry` 补导——无记录与
     `conflict_skipped` 补导入（含冲突清除后重装导入、仍冲突返回 `SkippedConflict`），`ImportedAlive` 返回
     `SkippedProcessed`，`ImportedDeleted` 保持 `SkippedDeletedCopy` 不复活；`failed` 非 `None` 时不补导；
     `local/` 命名空间与本地 `.orax` 导入不受影响；前端静默、并入导入报告与 warning Toast、仅剩已删副本时
     的明确提示规则。
   - 更新现有用例中「Pack 仅对 `InstallOutcome::PackInstalled.members` 实际安装的成员开启新周期并导入文档、
     跳过成员不触发」的验证义务与禁止结果：保留「不复活 `ImportedDeleted`」，新增「补导 `Unrecorded` /
     `conflict_skipped`」。
   - 回归测试边界：`pack_install_opens_a_new_cycle_only_for_members_installed_by_that_run` 保持「不复活
     `ImportedDeleted`」，新增「补导 `Unrecorded` / `conflict_skipped`」。
2. **Desktop 实现（运行 2）**：后端在 `finish_pack_install` 的成功路径为 `skipped` 中市场来源的 workflow
   成员执行周期内 `Retry` 补导，前端按 D2 呈现。完成条件是上述核心用例的证据补齐并通过。保持不变：
   `members` 走 `Install`、单插件安装、升级、卡片重试、本地 `.orax` 导入、Pack 成员跳过与回滚语义及归属
   登记。开始改变：成功 Pack 安装会对 `skipped` 中的市场 workflow 成员产生逐文档导入结果并可能补导入
   文档；前端据此展示报告、warning 或已删副本提示。
3. **落地（运行 3）**：实现合并后把本 ADR 改为 `implemented`，精简为最终系统承诺，并按最终实现同步核心
   用例证据。

验收条件（与决策结论一致）：

- 跨版本遗留（旧版装的 Pack，升级后重装）：无记录文档补导入成功；
- 同名冲突清理后重装 Pack：`conflict_skipped` 重判并导入；仍冲突时返回 `SkippedConflict` 并弹导入报告；
- 用户已删副本（`ImportedDeleted`）重装 Pack 不复活；全员 `skipped`、无新导入且仅有 `SkippedDeletedCopy`
  时给出明确提示「已跳过成员的工作流副本已被删除，如需恢复请先卸载对应成员再重装」；
- 本地 `.orax` / `local/` 成员不受影响；
- 安装失败回滚（`failed` 非 `None`）时不做任何补导；
- `pack_install_opens_a_new_cycle_only_for_members_installed_by_that_run` 保持不复活 `ImportedDeleted` 的
  断言，并覆盖补导 `Unrecorded` / `conflict_skipped`。
