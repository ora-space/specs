# Desktop 工作流阶段布局与进度核心用例

下列场景按[阶段布局决策][adr]的验收顺序排列。证据固定于 Desktop `a39e9c3f3`，只登记直接验证相应行为的测试。

## Parallel Stages Retain Independent Attention Targets

### 风险

单一状态掩盖并行等待。

### 前置状态与触发

两个阶段各有一个运行节点和一个人工等待节点，用户聚焦其中一组时收到进度更新。

### 必须成立

两组各显示运行 1、人工等待 1，四个入口分别定位到对应节点。

### 禁止结果

一组更新覆盖另一组计数或抢走当前视角。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 并行计数 | Missing | 暂无 |
| 四个定位入口和焦点保持 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D3、D4，验收 1。

## Handled Failures And Cancellations Never Count As Success

### 风险

异常被成功数掩盖。

### 前置状态与触发

同一位置的三个成员分别进入已处理失败、重试等待和取消，读取阶段汇总。

### 必须成立

成功 0/3，已结算 2。三类状态均可查。

### 禁止结果

阶段显示成功完成，或把重试等待算成已结算。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 成功及结算计数 | Partial | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L60) 区分成功、取消、重试与跳过，未直接覆盖已处理失败。 |
| 三类状态的独立可见性 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D4、D5，验收 2。

## While Routing Stays Within The Selected Round

### 风险

同一节点不同轮的事实串用。

### 前置状态与触发

第一轮选 A，第二轮选 B。用户回看第一轮时第三轮启动。

### 必须成立

各轮按对应 scopeId 和 roundIndex 判定跳过。历史停留第一轮，实时汇总跟进第三轮。

### 禁止结果

以最新轮覆盖历史，或仅凭画布 inactive 推断跳过。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 按轮隔离路由事实 | Missing | 暂无 |
| 历史选择与实时进度独立 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D4–D6，验收 3。

## Mixed Scopes Preserve Ungrouped Navigation

### 风险

容器和内部成员重复计数。

### 前置状态与触发

同一阶段横跨根图、foreach 两项和 while 两轮，另有未分组节点。查看阶段导航，再从运行画布点击该未分组节点。

### 必须成立

容器只在外层出现一次，成员逐项逐轮列出，可从画布定位未分组节点。

### 禁止结果

显示跨位置统一比例或画布无法定位未分组节点。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 跨位置计数与比例抑制 | Partial | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L102) 外层与不同项独立，均不合算比例。未验证混合循环轮次。 |
| 未分组定位 | Partial | [未归组子节点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L213) 验证点击未归组节点和孤立节点可以定位，未同时覆盖混合执行位置。 |

### 决策依据

[阶段布局决策][adr] D3–D5，验收 4。

## Unsettled Routes Remain In The Denominator

### 风险

把未决路由误作跳过会虚报完成。

### 前置状态与触发

并列空阶段、全部确定跳过的阶段和有两个未启动成员的根阶段。为根阶段结算路由，排除一个成员的所有入口。另设对照组，两个成员均未启动，其中一个为双输入汇合点，只排除一路，另一路仍可达。另查尚未建立的轮，并在独立运行中分别于选路前取消或触发上游终止性失败。

### 必须成立

前两者显示「无节点」「已跳过」且无比例。根阶段从「尚未确定」0/2 到「未开始」0/1；选路前取消或失败时保留比例和结算计数，显示终止原因，隐藏「未开始」与「尚未确定」。对照组中汇合点仍计入分母，不计为确定跳过，进度保持 0/2。未建立的轮无比例。选路前终止则显示取消或失败原因，成功进度保持 0/2，两个未启动成员均不计入已结算或确定跳过。

### 禁止结果

有其他可达输入时扣除汇合点，显示零分母比例，或终止后仍显示「尚未确定」「未开始」。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 空组与全跳过区分 | Missing | 暂无 |
| 未决到已决的分母变化及汇合点保护 | Partial | [未决](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L86)、[可达汇合点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L60)、[逐项分母](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L216) 分别覆盖未决保留、可达保护和选路后单项 1/1，未直接覆盖完整转换。 |
| 缺位置时隐藏比例 | Covered | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L124) 有效尝试尚无轮次时不显示比例。 |
| 终止原因优先于启动前提示，未决路由不扣减分母 | Covered | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L86) 及[阶段弹窗](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L508) 验证取消和失败时保留 0/2、已结算 0，隐藏启动前提示。 |

### 决策依据

[阶段布局决策][adr] D5，验收 5。

## Draft Edits Preserve Published Stage History

### 风险

历史展示漂移或旧图失效。

### 前置状态与触发

发布并启动后在草稿改名、排序、删除阶段。重开历史并导入不带布局的旧图。

### 必须成立

历史维持原编号、名称和归属。旧图以未分组打开并可执行。

### 禁止结果

从当前草稿重建历史或强制迁移旧图。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 发布快照隔离 | Partial | [历史 Loop 导出](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L1115) 改写草稿后，导出再导入仍保留快照阶段及归属；未断言历史运行的界面。 |
| 旧图读取与运行 | Partial | [workflow-stages 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L25) 验证旧图不自动生成阶段，未验证执行结果。 |

### 决策依据

[阶段布局决策][adr] D1、D2、D6，验收 6。

## Foreach Cancellation Does Not Mask Another Blocked Item

### 风险

项间误用取消状态导致人工入口丢失。

### 前置状态与触发

允许失败后继续，第 2 项一名成员因兄弟失败被取消，第 3 项一名成员任务阻塞。查看两项。

### 必须成立

第 2 项记录 sibling_failed 取消并计入结算，第 3 项单列 task_blocked 且未结算。

### 禁止结果

以相同 nodeId 覆盖另一项，或跨项传播取消。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 按项保留取消归因与结算 | Partial | [逐项状态](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L102) 验证取消与另一项阻塞分开，未断言取消原因和结算数。 |
| 另一项阻塞与定位 | Partial | [冻结项定位](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L147) 同时展示阻塞等状态并定位选中项，未直接点击被阻塞项。 |

### 决策依据

[阶段布局决策][adr] D4，验收 7。

## Recovery Uses The Effective Snapshot

### 风险

恢复时新旧布局混用。

### 前置状态与触发

同一失败运行分别尝试两份目标快照。第一份保留全部执行节点，仅调整阶段归属；第二份缺少仍有有效运行记录的节点。另对生效快照做调试修订。

### 必须成立

兼容快照提交成功后显示新布局。第二份快照因缺少节点被拒绝，运行仍绑定原快照并显示原布局。调试修订保持布局。

### 禁止结果

提前展示未提交的布局，或在拒绝切换后改变运行绑定。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 快照切换提交边界 | Missing | 暂无 |
| 目标快照缺少仍有有效运行记录的节点时拒绝切换并保持原快照 | Covered | [拒绝移除已成功节点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L292) 验证 node_missing 和原快照绑定。 |
| 调试修订保持布局 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D6，验收 8。

## Legacy Editors Preserve Execution After Saving

### 风险

旧版可能重写为空图。

### 前置状态与触发

在相同执行环境中，用不支持阶段的旧编辑器重存带布局的确定性工作流，再用相同输入执行。

### 必须成立

允许展示布局丢失，节点配置、连线、路由与输出保持一致。

### 禁止结果

因阶段提升文档版本或写回空图。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 旧版保存前后的执行图一致性 | Missing | 暂无 |
| 固定输入的执行结果一致性 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D2，验收 9。

## Foreign Colors And Dangling References Degrade Independently

### 风险

局部展示异常阻断合法工作流。

### 前置状态与触发

导入同时含未知色、有效归属和悬空映射的合法图。执行后修改节点标题触发自动保存，同图复制已归组的节点。预留按默认分配规则即将使用的悬空键（如 `agent-3`），分别在相同初始图上新增节点、复制未归组节点和跨图粘贴节点。删除一个含子节点的容器，最后主动编辑阶段名称并撤销。

### 必须成立

分别提示路径。默认色显示并保留原色键，运行成功。自动保存和同图复制后原有悬空映射仍在，已归组节点的副本继承有效归属。新增节点、未归组节点的副本及跨图粘贴的节点避开悬空键并保持未归组，原悬空映射及路径提示仍在。悬空归属不计入成员和进度分母，仅有悬空归属的阶段显示「无节点」。删除容器仅清理实际移除的容器及子节点归属。主动编辑阶段时明确告知并清理悬空映射，其他有效归属不变。撤销后阶段名称和清理前的映射一起恢复。

### 禁止结果

自动保存静默清理悬空映射、覆盖原色键、清除无关有效归属或拒绝导入。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 路径提示和合法图运行 | Partial | [字段路径](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L54) 校验未知色及悬空引用路径，未覆盖完整运行。 |
| 未知色键保留 | Partial | [workflow-stages 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L54) 保留自定义键并使用蓝色回退，未直接验证发布。 |
| 自动保存与同图复制保留悬空映射 | Partial | [自动保存](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2303)、[同图复制](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L71) 验证编辑器自动保存和图层复制，未覆盖编辑器内的同图复制操作。 |
| 删除节点仅清理本次删除节点（含级联子节点）的归属 | Missing | 暂无 |
| 主动编辑阶段时告知并清理悬空映射，有效归属不变，撤销时一起恢复 | Missing | 暂无 |
| 新节点不因同名继承悬空归属 | Partial | [新增和插入](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L41)、[同图与跨图粘贴](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L71)、[容器及自动子节点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L91) 验证图层分配 ID 时避开悬空键，未覆盖编辑器内的新增与粘贴操作。 |

### 决策依据

[阶段布局决策][adr] D1、D2，验收 10。

## Retry Waiting Excludes Running

### 风险

一次执行被重复计入。

### 前置状态与触发

同一位置的成员从运行进入重试等待，再开始下一次有效尝试。

### 必须成立

运行数与等待数依次为 (1,0)、(0,1)、(1,0)，定义节点只计一次。

### 禁止结果

按最大历史尝试号覆盖当前有效尝试，或重试扩大分母。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 两个计数互斥 | Missing | 暂无 |
| 有效尝试去重 | Partial | [有效循环尝试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L124)、[旧尝试隔离](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L243) 仅证明过滤旧循环尝试及过期选路，未覆盖完整重试计数。 |

### 决策依据

[阶段布局决策][adr] D4、D5，验收 11。

## Duplicate Stage IDs Allow Initial Package Publication

### 风险

共用发布处理器误拒外来文档。

### 前置状态与触发

导入执行合法但阶段 ID 重复的包。对照在本端新增相同 ID 的布局并保存。

### 必须成立

导入建稿和首个快照自动发布成功，保留原文、提示重复路径并展示未分组。本端新增重复 ID 被拒。

### 禁止结果

导入时套用本端严格校验，或自动回写空布局。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 外来布局建稿及自动发布 | Missing | 暂无 |
| 原文和路径提示 | Partial | [workflow-stages 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L54) 识别重复 ID 的路径，未验证自动发布后的原文。 |
| 本端写入约束 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D2，验收 12。

## Graph Envelope Extensions Survive Format Changes

### 风险

格式转换静默丢失布局或覆盖同名字段。

### 前置状态与触发

平铺图带布局和扩展，启用首个 failBranch，重存 v3，再关闭最后一个 failBranch。另设 v3 内外层同名异值并取消转换。

### 必须成立

布局与图内扩展双向迁移，保持 v3 时保留外层扩展。冲突时写入前提示路径，取消后原文不变。

### 禁止结果

以外层值覆盖内层或自动保存有损转换。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 布局和图内扩展双向迁移 | Covered | [graph-codec 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/workflow-runtime/src/graph-codec.test.ts#L31) 验证平铺图与 v3 的转换和 v3 重存。 |
| 外层扩展保留 | Covered | [graph-codec 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/workflow-runtime/src/graph-codec.test.ts#L31) 验证平铺图与 v3 的转换和 v3 重存。 |
| 冲突提示和取消保护 | Partial | [graph-codec 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/workflow-runtime/src/graph-codec.test.ts#L31) 序列化拒绝冲突，未核实取消后的原文。 |

### 决策依据

[阶段布局决策][adr] D2，验收 13。

[adr]: ../../../../decisions/desktop/core/workflow/20261222-workflow-stage-layout.md
