---
status: proposed
---

# Skill 包读不了时可用性为 Unknown，Unavailable 只表示已确认缺失或失效

包目录或 `SKILL.md` 因 I/O 无法判定时，Catalog 行的 availability 改为新的 `Unknown`；`Unavailable` 收窄为“已确认缺失或失效”。`unknown` 行不进入恢复流程，同名新建、导入、更新一律报错。本 ADR 修改 [Skill 插件：以静态多 Skill 包动态提供 Catalog Skill](0-static-skill-package.md) 的 D6，并决定 [Skill 按存储路径以会话清单交给 Agent](../../../core/agent/session/skill/0-skill-catalog-from-storage-paths.md) 留下的“包目录不可读的细粒度区分”。

当前 `status: proposed`，等待评审。实现是 desktop#932（运行 ora-space/circus#1631，parent ora-space/circus#1533），本 ADR 的 specs PR 合并后该 PR 才合并。涉及 desktop 的 Skill 存储端口、Catalog 可用性契约 `SkillAvailability`、技能列表与设置页、启动对账、会话 Skill 清单。本 ADR 不承担迁移义务：没有数据库 schema 或磁盘布局变化。

## 背景

存储端口用 `Path::is_file()` 判断 manifest 是否存在，而 `is_file()` 在 metadata 出错时返回 `false`，于是“读不了”（权限收回、离线占位符、网络盘断开）和“不存在”都变成 `Ok(None)`。下游按“不存在”行动：

- 会话 Skill 清单把已告知的 Skill 宣告移除，恢复可读后再宣告新增，Agent 侧无法区分这和真的删除；
- 技能列表与设置页把读取失败显示成“不可用”，用户据此重新上传或重建；
- 启动对账把未入库的正式目录当作 leftover 删除；
- 新建、导入、更新按“不存在”继续，可能覆盖一个仍然完整的包。

这些动作都建立在“包确实没了”这一前提上，而 I/O 错误证明不了这个前提。

## 继承与修改

| 前序决策 | 处理 |
| --- | --- |
| `0-static-skill-package.md` D1–D5：插件身份、浅层包布局、manifest 字段、无进程、Catalog ID | 继承，不变 |
| `0-static-skill-package.md` D6：availability 来自 package，文件缺失、不可读或失效时返回 `Unavailable` | 修改：`Unavailable` 只表示已确认缺失或失效；I/O 无法判定返回 `Unknown`；`unknown` 行不进入恢复流程，同名写操作一律报错 |
| `0-static-skill-package.md` D7：生命周期同步与孤儿 projection | 继承，不变 |
| `20261016-secret-settings-and-startup-environment.md` D1–D4：配置声明、启动快照、变量名、重启生效 | 继承，不变；配置交付与 package 可用性无关 |
| `0-skill-catalog-from-storage-paths.md` D4：单个条目读取失败记入 `unreadable_paths` | 继承，并扩展到包目录本身不可读 |
| `0-skill-catalog-from-storage-paths.md` 未解决问题“包目录不可读的细粒度区分” | 由本 ADR 决定 |

## 决策

### D1：`Unavailable` 表示已确认缺失或失效，`Unknown` 表示 I/O 无法判定

规则：

- `Unavailable`：包目录不存在、根 `SKILL.md` 不存在、`SKILL.md` 不是普通文件（例如同名目录）、manifest 无法解析或超过大小上限。判定是确定的：可以证明包当前不满足可用条件。
- `Unknown`：检查或读取 manifest 的过程中发生 I/O 错误，宿主无法判定包当前状态。

为什么这样选：下游的破坏性或恢复性动作（宣告移除、删除目录、重新上传、同名覆盖）只有在包确实不可用时才成立。把“读不了”单独成一个值，让这些动作只在确定时执行；读不了时保留现状并把判断交还给用户（重试读取）。

兼容边界：`SkillAvailability` 是 desktop 内部契约，新增 `Unknown` 值，不改已有两个值的含义。只比较 `available` / `unavailable` 的消费方不会出错，但会把 `unknown` 当成“不可用”，失去“读不了”的信息；这类消费方由 ora-space/circus#1920 跟踪。

### D2：`unknown` 行不进入恢复流程，同名写操作一律报错

规则：

- 设置页不给 `unknown` 行提供删除、重新上传或编辑入口；重试方式就是重新读取列表。
- 同名的新建、导入、更新在包恢复可读之前一律报错，不用重建的包覆盖可能仍有内容的目录。
- `unavailable` 行的恢复路径不变：同名新建或导入可以恢复该行并保留它的 id。

为什么这样选：`unknown` 只说明读不到，不说明包没了。恢复流程会覆盖或丢弃用户内容；读失败时执行它，等于用一次 I/O 抖动换一次数据丢失。写操作 fail-closed 的代价是包不可读期间用户不能更新这个 Skill，但包恢复可读后写操作照常。

### D3：存在性判定的边界

存储端口的 `Ok(None)` 严格表示 manifest 不存在：

- `NotFound` 算不存在；
- `NotADirectory`（期望是包目录的位置是普通文件）算不存在；
- metadata 的其他错误，以及读取 manifest 字节的错误，一律上抛。

为什么这样选：`NotADirectory` 的结果是确定的，Windows 上同样的情况已经映射为 `NotFound`；把它当作读失败会让该行在 Linux/macOS 上永远显示“读取失败，请重试”。其余 I/O 错误无法区分“包没了”和“包读不到”，必须上抛。

### D4：各消费方对读不了的包的行为

| 消费方 | 行为 |
| --- | --- |
| 技能列表 | 单项降级为 `unknown` 并告警，其余行照常返回，整表不失败 |
| 设置页 | `unknown` 渲染为“读取失败”，不计入不可用计数，也不进入“丢失→删除/重新上传”流程；重读列表即重试 |
| 启动对账 | 读失败的目录原样保留并告警，其余 leftover 照常清理 |
| 会话 Skill 清单 | 包目录不可读按 `unreadable_paths` 处理：已告知的路径不宣告移除，未告知的路径不新增 |
| 写操作（新建、导入、更新） | 报错 |

为什么这样选：单个包读不了是局部事件，不应让整份列表、整次启动对账或整份会话清单失败；同时也不能把它当作缺失而执行破坏性动作。

## 为什么不是这些替代方案

| 方案 | 取舍 |
| --- | --- |
| 保持 `Unavailable`，只改文案 | 下游仍按“已确认缺失”行动：会话清单宣告移除、启动对账删除目录、写操作覆盖；文案改不掉行为 |
| 读失败时一律按“存在且可用”处理 | 会把已损坏或已删除的包继续交给 Agent，Skill 清单与磁盘状态脱节 |
| 让每个消费方自己重试读取 | 读失败多为环境问题（权限、占位符、网络盘），重试不改变结果；需要的是不误判，而不是更多重试 |
| 用错误码区分而不是新增枚举值 | 列表与设置页要把状态与其他行一起呈现，枚举值是契约里唯一能表达“这一行读不了”的位置 |

## 不变量

1. 存储端口的 `Ok(None)` 只表示 manifest 不存在；读不了的包不会被报告为已删除。
2. `unknown` 行不触发任何删除、覆盖或恢复动作。
3. 同名写操作在包不可读时一律报错。
4. 单个包读不了不影响列表其余行、启动对账其余条目和会话清单其余条目。
5. 会话清单对不可读的包既不宣告移除也不新增。

## 已知边界与未解决的问题

- Windows 上断开的网络盘仍映射为 `NotFound`，这类包读成 `unavailable` 而不是 `unknown`；存储根本身的可达性检查由 ora-space/circus#1923 跟踪。
- 仍按二值处理 `availability` 的消费方（工作流编辑器、导入提示）会把 `unknown` 显示成“不可用”，由 ora-space/circus#1920 跟踪。
- 导入预检里一个不可读的同名包会让整批候选失败，由 ora-space/circus#1921 跟踪。
- 启动对账删除未入库目录失败时仍会中止并留下删了一半的目录，早于本 ADR，由 ora-space/circus#1922 跟踪。
- 设置页列表重新请求失败时重试入口消失，由 ora-space/circus#1919 跟踪。

## 落地顺序

1. **ADR 评审**：本 ADR 标为 `approved`，并在 `test-cases/desktop/plugin/category/skill/` 补核心用例。
2. **desktop 实现**：desktop#932 在本 ADR 的 specs PR 合并后合并。
3. **落地同步**：desktop#932 合并后把本 ADR 改为 `implemented`，按最终实现同步正文，并把 `test-cases/desktop/core/agent/session/skill/catalog-delivery.md` 中包目录不可读一行的证据补齐。

保持不变的行为：包布局、manifest 规则、Catalog 身份、插件生命周期同步、`unavailable` 行的恢复路径。改变的行为：读不了的包不再被当作缺失。
