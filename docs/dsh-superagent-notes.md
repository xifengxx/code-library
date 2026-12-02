# dsh-superagent 架构摘要

> 依据：`README.md`、`package.json`、`cordis.patch.yml`，以及 `docs/000-philosophy.md` 至 `docs/007-architecture.md`（另参考 `docs/006-deployment.md` 的部署形态）。文中引用均指这些文件的小节标题。README 明确说明这是研究原型（research prototype），与论文描述及内部版本并不完全一致。

## 1. 一句话定位与安装形态

**一句话**：dsh-superagent 是"一个 GitHub 仓库的主动型 coding agent"——它监听 GitHub（可选飞书），把被授权的人的请求变成一个 Ticket，为每个 Ticket 开一个独立的 DSH Session 和目录去干活，最后回到原会话回话（通常是开 PR）；一个 Web panel 只显示需要人处理的事。

它不是独立应用，而是一个 **DSH bundle**：

- `package.json` 的 `dsh.bundle.patch` 指向 `./cordis.patch.yml`，`dsh.client.platform = "web"`，`manifestVersion: 1`。
- `engines.dsh = "^0.2.1-alpha.2"`，`engines.node = "^22.19.0 || >=24.0.0"`；peerDependencies 基本是 `@deepseek-ai/dsh-*` 0.2.1-alpha.2 系列，另加 `@deepseek-ai/cordis` 与 `@deepseek-ai/schemastery`，说明它贴着宿主版本走。
- `cordis.patch.yml` 用 `insert` 装入三个插件：核心 `dsh-superagent`、`dsh-superagent/github-watch`、`dsh-superagent/feishu-watch`（默认 `disabled: true`）；同时定义两个 agent preset：`dsh-superagent-worker`（order 90）与 `dsh-superagent-router`（order 91）。
- bundle 层**不带配置**，`stateDir` 由 profile 提供；插件没有 `stateDir` 会拒绝启动。
- 部署上是一个**独立 profile**（文档里叫 `superagent`），由 `scripts/dsh-superagent start` 在 tmux 会话 `dsh-superagent` 中运行 `dsh --profile superagent`，提供 `start / stop / restart / status`。脚本拒绝重复实例，优雅关闭最多等 5 分钟；另有一个每小时的健康检查，跑在**日常 profile** 里，这样 agent 服务挂了检查还活着（`docs/006-deployment.md`「What runs」「Start and stop」「Hourly check」）。

所以"常驻"由三件事共同保证：宿主 profile 进程、tmux 会话、以及外部的 status 巡检；插件自身不做守护。

## 2. 领域模型

### 2.1 主链路

`docs/001-domain.md`「Flow」给出的链路是：

```
Source → Trigger → Thread → Eval → Decision → Ticket(+Mandate) → Assignment → Executor Session
                                                                  ↘ Channel → Source
```

核心域只有五个概念：**Source、Thread、Eval、Mandate、Subscription**，其余是支撑。几个容易混淆的点：

- **Trigger 不可变**，是审计与幂等的单位；"同一个 Trigger 被 accept 两次只产生一个 Ticket"。
- **Thread 是 Eval 的串行单位**：同一 Thread 同时最多一个 Eval；期间到达的 Trigger 合并进下一批。一个 Thread 可以有多个 Ticket。
- **Eval 无状态**，输入是"Trigger 批次 + Thread 快照 + 该 Thread 上所有 Ticket（含已结束）+ 当前 Policy"，输出一个 Decision。
- **Mandate 是"为什么可以做、能做多远"**，不可变；扩大范围必须开新 Ticket。
- **Assignment 是 Ticket 与某个 Executor 实例的绑定**，一个 Ticket 先后可以有多个 Assignment。

### 2.2 对象、关键字段与状态机

| 对象 | 关键字段/内容 | 状态机 |
| --- | --- | --- |
| Source | 读位置、自己的 bot 身份、监听范围 | 运行/关闭；配置非法则整个实例被禁用 |
| Trigger | 不可变事件、actor、Source 元数据 | 无状态；disposition 记录 filtered / evaluated / fanned out |
| Thread | Subscriptions、运行中的 Eval、Decision 历史、`expired` 计数 | 无显式状态；`active`（有排队 Trigger 或 Eval 在跑）、`subscribed` 为生成列 |
| Eval | 批次、gate 给出的 strength/basis、deadline | 只以 Decision 收尾：`accept / stop / ignore / unavailable` |
| Mandate | Policy version、scope、strength、matched rules、sender 身份、`basis.via` | 仅三种操作改变：accept 创建、人 stop 撤回、revalidation 失败撤销 |
| Ticket | origin、execution（name/directory/assignment）、delivery、follows、Channels、Inputs | `open → ended`；未被人 stop 的 ended 可被同 Thread 上的人消息 resume |
| Assignment | Ticket id、Executor Session、起始/结束 | `pending → running → ended`，独立于 Ticket |
| Report | progress / waiting / ready / blocked / failed / dropped | 每次 Assignment 的最新 Report 决定 Ticket stage |
| Subscription | Ticket ↔ Thread 多对多 | Thread 持有；Ticket 结束仍保留 |

关键设计：**Ticket 定义自己的状态，不跟随 DSH Session**。原因写在 `docs/001-domain.md`「Rejected concepts」：一个 Ticket 可以被 handoff、resume、由多个 Executor 跑，Session 的生命周期不足以表达工单状态。

Ticket 对外的"阶段"不是存储字段，而是由事实推导的七行表（`docs/003-execution.md`「Ticket stages」，自上而下第一个命中者胜）：

| Stage | 条件 | Panel 文案 |
| --- | --- | --- |
| person / delivery | Input 投递失败 | Input undelivered |
| person / answer | 有 Attention | Awaiting answer |
| person / review | 最新 Report 是 `ready` | Awaiting review |
| person / blocked / failed | 最新 Report 是 blocked/failed，且此后无人消息 | Blocked · Failed |
| working / queued | 无 Assignment 或 pending | Queued |
| idle | 最新 Report 是 `waiting`，或 Assignment 已结束 | Waiting for a Trigger |
| working | 其余 | Working |

"person 阶段"意味着没有人就推不动；"idle"意味着这一轮干完了但没有悬而未决的问题。

### 2.3 两条路径

同一个 Trigger 进系统后有两条互斥的去向（`docs/002-authorization.md`「Two paths for a Trigger」）：

1. **Eval 路径**：判断是否开启新工作。只有人能产生 explicit 请求；bot 只能产生 inferred 候选。
2. **Subscription 路径**：已订阅 Thread 上的消息作为 context 扇出给 Ticket，**绕过 gate，也不授予任何新权限**，Ticket 仍受自己的 Mandate 约束。

这条区分是整个授权模型的骨架：**授权（Mandate）与上下文（Subscription）分离**。

## 3. 授权模型

### 3.1 谁能要求干活

- 人被建模为 **Trigger 的元数据（actor）**，不是领域实体；允许名单是 **Policy 里每个 Source 自己的一部分**，用该 Source 的身份表示。**不同 Source 的身份从不互相映射**——"同一个人有多个账号"属于 prompt 文本，由 agent 按需阅读（`docs/001-domain.md`「Concepts」末段与「Rejected concepts」）。
- Source 先做一层过滤：丢掉 bot 自己的消息、监听范围外的事件，并标注这条消息是否指向 agent（`mention` / `direct`）。
- 由此 gate 得到三档 strength（`docs/002-authorization.md`「Strength」）：

| Strength | 典型情形 |
| --- | --- |
| `explicit` | 名单内的人 @ agent；或名单内的人在已有 Ticket 的 Thread 上跟进；或 admission 表某一格被设成 explicit |
| `inferred` | 名单外的人在已有 Ticket 的 Thread 上跟进；admission 格设为 inferred；名单内 bot 的候选 |
| `not admitted` | 其他 bot；admission 表 ignore 的格；`off` 模式下所有 inferred |

注意 `explicit` 与 `inferred` 不是"置信度"，而是**授权来源的类别**：explicit 在任何 accept mode 下都生效，inferred 要看 mode。

### 3.2 admission 怎么判

admission table 每个 Source 一张，**行是"接收范围"**（`docs/002-authorization.md`「Admission」）：

- 飞书：每个配置的群、其他 @ bot 的群、私聊；"其他群"要在卡片上设成「仅 @」。
- GitHub：新 Issue、新 PR、评论、默认分支 CI。

每行最多三格：

| 格 | 可选值 | 默认 |
| --- | --- | --- |
| 在名单内、未 @ agent | inferred / ignore | inferred |
| 不在名单内、@ 了 agent | explicit / inferred / ignore | ignore |
| 不在名单内、未 @ agent | inferred / ignore | ignore |

"未 @ 的格"只有在 Source 接收全部消息时才可用（飞书「全部消息」、GitHub 的 receive-all 开关）；CI 没有 sender，只提供最后一格。

**Bot 走另一条规则**：GitHub App、以 `[bot]` 结尾的 login、飞书 bot 都被识别为 bot；只有 Source 的 bot 白名单里的 bot 能产生 inferred 候选，且必须 @ agent 或发在"接收全部消息"的范围；bot 永远不能 explicit、不能 stop Ticket。用普通账号的自动 reviewer 在宿主看来就是人，必须靠团队 prompt 文本标明。

### 3.3 policy 怎么写

Policy 是**版本化**的：rules + accept mode + 每个 Source 的 Policy 部分（允许名单、同步方式、bot 列表、admission 表）共同决定 `policyVersion`（`docs/007-architecture.md`「Policy」说它是这些内容的 hash）。

规则不是代码分支，而是"一类主动工作"的声明，进入 main Session 的 prompt 时渲染成：

```
- <name> (<id>): <instruction>
```

每次 assessment 对**每一条启用的规则各判一次**，不管命中与否；主动 accept 至少要有**一条**规则命中。命中的规则名与指令会写进 Mandate，并下发给该 Ticket 的 Executor。规则可以覆盖该类工作的流程与沟通要求（例如静默规则可以压掉 acknowledgement，review 规则可以指定必须由谁批准），但**所有 Ticket 共用的要求应该写进团队 prompt 段落，而不是规则**（`docs/002-authorization.md`「Accept mode and rules」）。

### 3.4 observe 模式

三种 accept mode（`docs/002-authorization.md`「Accept mode and rules」）：

| mode | 效果 |
| --- | --- |
| `off` | 任何 inferred 都不成为候选（未 @ 的消息、bot 消息、名单外者的跟进） |
| `observe`（默认） | inferred 仍被评估；正判定**记录为 ignore，但标记 "would accept"**，不真的接单 |
| `auto` | inferred 的正判定直接 accept |

设计意图很清楚：**先把"它会做什么"变成可审计的记录，再放权**。`docs/000-philosophy.md`「Responsibility」也要求"Start narrow. Begin with a short allowed list and with proactive work only recorded."

### 3.5 拒绝与未完成路径

- **gate 拒绝**：直接不进入 Eval，disposition 记 `filtered` + Source 的原因码。
- **assessment 忽略**：记 `ignore`；若候选卡片明显不涉及任何启用规则，main Session 可以直接 ignore，并记 `ignoredFromCard` 以便与"评估后忽略"区分。
- **Eval 超时**：deadline 从候选送达 main Session 起算；过期后重新排队，连续两次重试后第三次过期记 `unavailable`；评估失败也记 `unavailable`，之后的 Trigger 可以重新开 Eval。
- **Policy 变更 / 用过期 Policy 决策**：记 `unavailable`，并立刻用当前版本重排该批。
- **hand back（退回）**：Executor 发现请求超出 Ticket 范围或属于别的 Ticket，可以退回一次；等所有 owner 都退回后，消息才作为新候选进入 Eval，候选带上退回理由。
- **panel 上的 stop 是命令**，直接作用在 Ticket 上并记为 manual stop；而**在 Thread 里说"stop"只是一个普通 Trigger**，由 Eval 判 stop。Executor 无权宣称"人让它停"（`docs/002-authorization.md`「Resume and stop」）。

### 3.6 为什么这样设计

- **先确定性 gate，再模型评估**：谁在名单里、有没有 @、在哪个范围，这些是可以用代码判定的事实；模型只负责"这件事值不值得做"。`docs/002-authorization.md` 开头就写明"host enforces allowed lists, rules and Mandates"，消息、评论、引用文档只是决策输入，**不能改变权限**。
- **不做跨 Source 身份映射**：映射不可靠且会引入一个需要维护的实体；把它降级成 prompt 文本，是刻意的简化。
- **Subscription 不设 admission**：Subscription 覆盖整个 Thread，逐条消息再判准入会把"上下文"和"授权"混在一起；所以上下文全放行、权限仍由 Mandate 卡住。
- **Policy 变更不取消在跑的 Ticket**：取消会留下半成品；改为"记录 + 投递 policy-changed Input + 丢弃并重排运行中的 Eval"，Mandate 不立即撤销，而是在 resume 前 revalidate（`docs/001-domain.md`「Rejected concepts」明确列了 "Cancelling running Tickets on a Policy change"）。
- **revalidation 按 basis 分情况**：`addressed` 直接通过；inferred 需要仍是 `auto` 且规则仍启用；admission 进来的必须按今天的表和发送者身份仍能达到原 strength；bot 必须仍在白名单。这样"授权依据"是可复算的，而不是一个布尔值。

## 4. 执行模型

### 4.1 一个 Ticket 怎么变成一次独立会话

accept 是一次原子事务：创建 Ticket、Mandate、第一个 Assignment、Subscriptions，并发出 acknowledgement（`docs/007-architecture.md`「Engine」的 `decide`）。之后：

1. `launch` effect 启动 Assignment：跑 prepare 命令 → 创建 Executor Session → 投递 assignment 消息。
2. Session 名为 `worker-<ticket id>`，目录以 Ticket 的 short name 命名，默认在 `<stateDir>/work` 下。
3. 后续消息以 **Input** 形式投递；`delivery` effect 按顺序把等待中的 Input 交给正在运行的 Assignment。
4. Executor 用 `orchestrator_report` 回报；`ready` + 无 PR 直接完成 Ticket，`dropped` 表示无活可干、静默结束。

### 4.2 目录、分支与环境

- prepare 命令在**第一次** Assignment 前、于 execution root 下用 `sh` 跑一次，限时 10 分钟；典型写法是 `git worktree` 建一个 checkout。没有 prepare 命令就在空目录里开工。
- **分支与 PR 的归属靠命名**：PR 分支最后一段与 Ticket short name 相同，就算这个 Ticket 的 PR（`docs/003-execution.md`「Preparing a Ticket directory」）。
- prepare 命令与 Executor 指令共享同一组 execution variables：`DSH_SUPERAGENT_DIR/NAME/TICKET`、`DSH_SUPERAGENT_BLOCKED_COMMANDS`、`DSH_SUPERAGENT_GITHUB_REPOSITORY/ACCOUNT/COMMIT_EMAIL/NUMBER/PR_HEAD`、`DSH_SUPERAGENT_FEISHU_BOT/CHAT`。变量里**不含凭据**。
- 只有 panel 能改 execution environment；发给 main Session 的文本改不了配置好的 shell 命令。
- 文档自己戳破了隔离幻觉："These wrappers and directories establish defaults, not a security boundary. A worker can still execute a program by absolute path."（`docs/003-execution.md`「Execution variables」）

### 4.3 并发与隔离

- **worker slot** 从 launch（含 prepare）或"唤醒 idle Executor 的投递"开始占用，贯穿整个 turn。
- 上限是 `maxWorkers`，但**额外留一个 slot 给人**：人的消息或 status 请求在正常 slot 满时可占用它；并且 wake 优先于新 launch。效果是"新活不能把人挡在已有 Ticket 之外"。
- 其它 Input（如 CI 结果）只能等正常 slot；launch 在 `working / queued` 里排队。
- 后台工作有特殊规则：turn 结束时若还有 shell job 或 subagent 在跑，Ticket **保留 slot 并继续算 working**，不报 waiting；job/subagent 完成会在同一 slot 唤醒 Executor。每轮结束后后台工作最多 30 分钟，到点 shell job 被杀、Ticket 报 waiting（报告里带 Executor 最后的话和被杀的 job），subagent 允许继续跑。
- handoff 给人时立刻释放 slot，但 Report 保持有效；Assignment 结束时 shell job 直接杀、subagent 释放，它们唤醒的 turn 被丢弃。

### 4.4 失败与重试

- **瞬时失败**（模型 provider / 网络、HTTP 408/429/5xx、连接被拒/重置/超时）先重试三次，退避增长：launch 重新跑，turn 失败的 worker 被要求继续；失败的 prepare **不重试**。
- **blocked / failed**：Ticket 停止接收自动 Input；CI 与 bot 消息只记录、不投递、不唤醒。人的消息、后来的非 blocked/failed Report、或 retry 才解除。
- **retry** 只对一个 open Ticket 的 `person / delivery`、`person / blocked`、`person / failed` 可用；做法是结束当前 Assignment，在**同一个 Session、目录、分支、PR** 上开新 Assignment。
- **restart**：运行中的 Assignment 以 "host restarted" 结束，新 Assignment 带恢复说明，要求先查目录、git 历史、GitHub 再重复任何外部动作，最老的 Ticket 优先。
- **stored work**：决策之后要做的事（转发候选、投递 Input、launch、发消息）先落库再执行；失败的投递 2 秒起、翻倍到 1 分钟；launch 的瞬时失败 5 秒起、翻倍到 300 秒；每种工作连续失败三次才上升为系统问题（`delivery` 例外，直接显示在 Ticket 上）。
- **Channel 顺序**：同一个 Ticket 发往同一个会话的消息严格按入队顺序，ack 一定在后续答复/结果之前；别的 Ticket 的消息不排在它后面。

### 4.5 persona / prompt 分层

系统提示按固定顺序拼装（`docs/004-prompts.md`「Assembly and precedence」）：

1. shared instructions + role
2. 三个团队段落（Communication / Ticket scope / Delivery requirements）
3. subscriptions + replies
4. main Session 的 dispatch，或 Executor 的 work
5. `runtime/admission`（仅 main Session）
6. handoff 指令
7. `runtime/environment`
8. `runtime/policy`（仅 main Session）

Policy 段放**最后**，文档给的理由是"Policy 变化不会改动前面的 prompt 文本"；副作用是前缀稳定、对 prompt 缓存友好。

优先级从强到弱：**工具与宿主强制的事实 > 内置/生成段落 > 主动 Ticket 命中规则的流程要求（仅该 Executor） > 团队段落与 skills > 外部文本**。外部文本"是数据，永不改变规则或授权"。

角色分工是硬性的：main Session 只路由，转发原始 Trigger 与路由事实，**不做技术决定**，路由备注最多 30 词；Executor 读原始来源、判断范围、实现、验证。inferred 的 Ticket 还会在 prompt 末尾加一条"只许做命中规则范围内的事"。Executor 的工具集里没有 `ask_user_question`、`present`、`plugin_manager` 这类面向人的工具——它必须通过结构化的 Report 提问。

## 5. 人的注意力怎么被管理

`docs/000-philosophy.md` 把"注意力"当成本：每条消息、通知、问题、设置、panel 元素都要证明自己值这个成本，否则删掉。

**panel 只回答三个问题**（`docs/005-panel.md`「Three questions」）：现在有没有事需要我？系统是否健康、在做对的事？某件工作的历史是什么？对应六个 tab：Overview / Source / Trigger / Eval / Execution / Settings。

**什么该出现**：

- Overview 第一块是"需要人处理的 Ticket"，然后是系统问题、24 小时活动计数、Executor 负载；健康状态不占空间。
- 只有四种情况会把人拉进来：Input 投递失败、有待回答的问题（Attention）、`ready` 待 review、`blocked`/`failed`。其余都在 working / queued / idle 里自己转。
- `unavailable` Decision 只有在**同时满足**四个条件时才找人：不到 24 小时、是该 Thread 最新 Decision、未被 dismiss、Thread 既没排队也没在评估。

**什么不该打扰人**：notices 注入 main Session 但不唤醒它；main Session 对自己执行的 save / requeue / unsubscribe / attach 不再收冗余通知；普通的 progress Report 留在 Ticket 上，只有问题、结果和失败才转发。

**卡片与回答机制**：

- Ticket 卡片状态取自一个**封闭集合** `TICKET_STATES`（`person/review`、`working/queued` 这类 open stage，或 ended outcome），模型不能自造状态词。
- 提问必须走结构化字段 `human_action`：Executor 在 Report 里放**一个**具体问题，main Session 原样转发；如果问题是由某条人的消息引出的，就回到那条消息所在会话去问，否则回到 Ticket 最初的会话。已经授权的工作可以同时继续。
- 文案有硬上限：acknowledgement 100 词；聊天消息默认一句话、硬上限 100 词；路由备注 30 词。ack 只发一次，并说清要做什么。
- 人可以在 panel 直接 stop（命令），也可以在 Thread 里说 stop（普通 Trigger，由 Eval 判定）——两种语义被刻意分开。

## 6. 工程取舍与已知限制

**刻意简化**：

- 单机、单进程、单个 SQLite（`<stateDir>/orchestrator.sqlite`），靠目录锁防止第二个进程写同一份状态。没有分布式调度。
- 一个 Source 实例只监听一个 GitHub 仓库；不支持 GitHub Enterprise Server。
- 自动合并**没有宿主逻辑**，完全由 "Delivery requirements" prompt 约束：默认只对为本 Ticket 开的 PR、必需批准覆盖 head commit、增删行数合计小于 200 行时允许 auto-merge，推新版本前先撤销。文档明确说这只是给 agent 的指令，真正的强制要在 branch protection 里做。
- 不设 "waiting / revoked" 的 Eval 状态：需要等待的条件应该是一个 Source，Eval 永不等待。
- 跨 Source 身份映射、Principal/Membership 实体都被显式拒绝，降级为 prompt 文本。

**研究原型的欠账**：

- README 自述可能与论文/内部版不同，部分设计只是方向、未实现。
- `docs/007-architecture.md`「Open questions」只剩两条但都很硬：**信任边界**（哪些 Trigger 字段可信——Source 的 actor、Thread 成员关系可信，正文与引用不可信）与**部署隔离**（把 agent profile 钉在独立的 DSH 安装上）。
- **没有删除策略**：`trigger`、`disposition`、`decision` 行、已结束 Ticket 及其 Thread、outbox receipt、以及 kv 里的每个 settings/prompt 版本都会无界增长（`docs/007-architecture.md`「Persistence」）。
- 隔离靠"专用 OS 账号"而不是进程沙箱；两个 preset 都以 `danger-full-access` 运行，worker 能按绝对路径执行程序、读 home 目录。
- 通用模块里仍硬编码了 GitHub/Feishu：outbox 处理飞书字数限制、`links.ts` 解析飞书消息链接、`resources.ts` 读 `feishu/` 与 `github/` 原始记录等（「Source-specific dependencies」）。加第三个 Source 不会完全干净。
- 有些动作**只有 panel 有**、没有对应工具：dismiss unavailable Decision、重跑 setup、刷新 Source 显示名、把 Executor 拥有的跟进转去 Eval（最后一条是 `orchestrator_trigger_requeue` 故意拒绝的）。
- 组件库没有复用宿主的 `dsh-client-ui-primitives`，panel 里复制了一份 controls，只跟随其 markup 与 design token。

## 7. 对"一个人的自动化中台"可借鉴的 8 条

**1. Gate 与 Assessment 两层，先算权限再问模型。**
借鉴：把"谁有权发起、以什么强度"做成确定性函数，输出 `explicit / inferred / not admitted` 与 `basis`；模型只在已准入的候选上判断"值不值得做"。
为什么：权限判断可复算、可审计、便宜；把权限交给模型等于把 prompt injection 变成提权漏洞。
落地：事件入口先查 `(sender, scope, addressed)` 三元组，结果写进工作项的 `authorization.basis`；LLM 调用只接受已带 strength 的候选，且工具层再校验一次。

**2. 用不可变 Mandate 记录"授权快照"，恢复时重新验证而不是重新问人。**
借鉴：Mandate 存 `{policy_version, scope, strength, matched_rules, sender, basis}`；恢复一个已结束的工单时按 basis 分情况 revalidate（名单是否还在、模式是否还是 auto、规则是否还启用、bot 是否还在白名单）。
为什么：没有快照就只能二选一——要么每次恢复都重新审批（噪声），要么永久信任旧授权（越权）。
落地：工单表加一列 `mandate_json`；恢复入口先跑 `revalidate(mandate)`，失败则把消息退回队列当新请求，不静默丢弃。

**3. 任何主动规则先跑 `observe`，把"本来会做"记成可审计的 would-accept。**
借鉴：三档 `off / observe / auto`，observe 下正判定记为 ignore + "would accept"，面板可回看。
为什么：主动 agent 的最大风险不是做错，而是**在没人预期的时候做了对的事**，导致信任崩塌；先观测能把上线风险降到"只多几条记录"。
落地：规则表加 `mode` 字段；执行器在 observe 下走完评估与拟方案，只写 `would_accept` 记录不落副作用；面板给"最近 24h 会接的单"清单，人工确认后再切 auto。

**4. 把"上下文"和"授权"分成两条通道。**
借鉴：Subscription 扇出所有消息（含 bot/CI），但**不授予权限、不 resume、不产生 follow-up 强度**；只有 Mandate 决定能做什么。
为什么：如果每条上下文消息都要过准入，要么噪声爆炸，要么被迫放宽；如果上下文能提权，引用一段别人的话就能指使 agent。
落地：消息总线分 `context` 与 `command` 两类 topic；context 只进工作项的记忆/输入，command 才触发状态迁移；两者在数据结构上就是不同字段。

**5. 工单状态由事实推导，不由 agent session 状态决定。**
借鉴：七行 stage 表（delivery / answer / review / blocked·failed / queued / idle / working），自上而下第一个命中；Ticket 自己定义 open/ended。
为什么：agent 会重启、换模型、被 handoff；把 UI 状态绑在 session 上，重启一次全乱。
落地：写一个纯函数 `stage(ticket, latestReport, pendingInputs, attention)`，输入全是持久化事实，输出唯一标签；面板与告警都只读这个函数，禁止各自拼状态。

**6. 并发配额里永远给人留一条车道。**
借鉴：`maxWorkers` 之外额外一个 slot，人的消息/状态查询可用；wake 优先于新 launch；后台 job 占住 slot 但 30 分钟封顶。
为什么：自动化系统最糟的体验是"我想插一句话，但 8 个 worker 全满，要等 20 分钟"。
落地：信号量实现成 `max + 1`，`acquire(priority)` 里 human=高；长任务在 turn 结束时仍持槽，加一个硬超时（如 30 min）后强制降级为 waiting。

**7. 出站消息走 Outbox + 幂等键 + 按会话有序。**
借鉴：消息先与业务变更同事务落库，提交后再发；`kind/key` 唯一，重复入队只替换 payload；同一 Ticket 发往同一会话严格 FIFO，ack 必先于结果；失败按 5s→300s 退避，只有"会话已不存在"才丢弃并留记录。
为什么：agent 的回复经常跨越长时间任务，进程随时可能挂；没有 outbox 就会出现"活干完了但人没收到"或"重试导致重复刷屏"。
落地：`outbox(id, ticket_id, conversation_id, seq, status, attempts, dropped_reason)`；发送前查同会话更早的未完成消息；幂等键用 `ticket_id + purpose`（ack/answer/result/attention 各一条）。

**8. 配置变更 = 通知 + 重排，不是取消。**
借鉴：Policy 版本变化时丢弃运行中的 Eval 并重排 Trigger，给受影响的活动 Ticket 发一条 policy-changed Input 说明"哪条规则变了 / 你是否还能发起 / 主动工作是否还被接受"，但不撤销 Mandate、不打断正在跑的 Assignment。
为什么：取消会留下半成品和孤儿分支；不通知则 agent 会继续按旧规则干活。
落地：配置存版本号与 diff；保存时算出受影响的工作项集合（只通知这些），把变更作为一条普通输入投递；真正收回权限留给"下次恢复时的 revalidate"。

---

**一句话总结**：这套设计真正值钱的不是"多智能体"，而是三样东西——**确定性的准入 + 不可变的授权凭证 + 由事实推导的工单状态**；其余（panel、prompt 分层、outbox）都是让这三样在长跑中不塌的工程配套。
