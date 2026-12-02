---
name: "dsh-superagent"
repo_url: "https://github.com/deepseek-ai/dsh-superagent-prototype"
article_url: []
category: "ai-llm"
tags: ["DeepSeek","DSH","Bundle","Agent","自动化","授权模型","GitHub","飞书","Work-Item","TypeScript"]
language: "TypeScript"
stars: 25019
status: "研究"
date_added: "2026-12-02"
---

## 一句话
DeepSeek 官方的**自主编码 Agent 研究原型**：以 DSH（DeepSeek Harness）**bundle** 形式安装，监听一个 GitHub 仓库（可选加飞书），把「被允许的人提的活」变成**工单（Ticket）**，在自己的会话和目录里执行，最后回到原对话交付 PR。

## 内容与亮点
- **完整领域模型**：`Source → Trigger → Ticket → Session → Delivery` 一条链路，每个对象都有状态机；不是「收到 webhook 就开干」的脚本，而是有工单生命周期的服务
- **授权模型是核心**：谁能要求干活由 **Policy 白名单**决定（默认只有 operator 本人）；`observe` 模式只记录「本来会做什么」而不执行，用来观察 Agent 行为再收紧权限；拒绝路径也是显式设计的一环
- **执行隔离**：每个 Ticket 开自己的 DSH Session 与工作目录，独立分支（默认前缀 `agent/`），persona / prompt 按 `orchestrator` / `worker` / `handoff` 分层
- **注意力预算**：设计原则写在 `docs/000-philosophy.md`——「尽可能少占用人的注意力，产出尽可能多的价值」，所以只在被要求或团队写下的规则允许时才行动，只在有人必须决策时才说话；Web panel 显示「什么需要人」
- **文档即设计（9 篇，约 180 KB）**：`000 philosophy` / `001 domain` / `002 authorization`（13 KB 授权模型）/ `003 execution`（17 KB 执行）/ `004 prompts` / `005 panel`（人的注意力怎么管）/ `006 deployment`（23 KB 部署运维）/ `007 architecture`（70 KB 架构）/ `008 cookbook`（加 Source）
- **bundle 结构参考**：`package.json` 声明 `dsh.bundle.patch = cordis.patch.yml`，patch 里 insert `dsh-superagent` / `-github` / `-feishu`（默认 disabled）三个插件，再加一个**专用 agent preset**（`dsh-superagent-worker`，前台命令超 5 秒转后台、只给执行所需工具）
- **附带两个 skill**：`skills/dsh-superagent-github`、`skills/dsh-superagent-feishu`，教 agent 怎么用对应 CLI
- **它就是研究代码**：README 自述「research prototype for reference only」，大量工程由 coding agent 完成，风格与工程实践可能不一致

## 如何使用
```bash
# 依赖：Node 22.19+ / 24+、pnpm、git 2.32+、tmux、Python 3.8+、gh CLI 2.48+、DSH 在 package.json 的 engines.dsh 范围内
git clone https://github.com/deepseek-ai/dsh-superagent-prototype
cd dsh-superagent-prototype && pnpm install && pnpm build
```
官方推荐的装法是「让 agent 读 SETUP.md 陪你装」——它一次问一个问题（Sources、仓库、机器人账号、谁能提活、clone 位置、commit 身份、要不要自动 merge），收齐后给一份计划，确认后才执行。默认建一个**独立 profile `superagent`**（Web profile 的副本，端口 3082，stateDir 单独），并每小时从你自己的 profile 检查它是否活着。

三个前置条件值得先说清：需要一个**独立的 GitHub 机器人账号**（不能是本人，所有提交署它的名）；需要 `tmux` 常驻；`engines.dsh` 写的是 `^0.2.1-alpha.2`，装到更新版本的 DSH 上会被版本检查卡住。

## 对我的价值
**装不如读。** 功能上和我在跑的 `agent-autoloop`（事件 → agent 会话 → 卡片）高度重叠，再装一套等于两个调度器抢同一批 webhook，还得再养一个常驻进程和一个机器人账号。真正值钱的是它的**授权模型与工单生命周期**：policy 白名单怎么划、`observe` 模式怎么让人先看清行为再放权、什么时候才该打扰人——这三块可以直接搬进 autoloop 的规则设计。`cordis.patch.yml` 也是一份现成的「DSH bundle 长什么样」的实例，写自己的 bundle 时可以对着抄。

逐节拆解另有笔记：`docs/dsh-superagent-notes.md`（约 4700 字，含领域模型状态机、admission 三格规则表、三种 accept mode 对照、工程取舍，以及 8 条可直接搬到「一个人的自动化中台」的设计）。

## 实践心得（待实践）
> 用户手动实践后，把踩坑、结论、是否推荐写在这里。未实践前保留「待实践」。
