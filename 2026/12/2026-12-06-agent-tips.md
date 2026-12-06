# 2026-12-06 —「技能开始走订阅制」：Claude Code 的 Skills Over MCP 公测 + Kimi Code swarm 的工作区隔离方案

> 今日热点：上周二（11/25）Anthropic 把 **Skills Over MCP** 推进公测——MCP server 现在能直接向 Claude / Claude Code 下发和更新 skill，不用重装；同一天 Tasks 和 Elicitation 两项能力转正（GA）。另一边，Kimi Code 的 11 月版本把 **git worktree 支持**（`kimi -w` / `/worktree`）和 `KIMI_CODE_SWARM=1` 环境变量一起落地——swarm 并行 agent 最经典的坑「共享工作树互相踩文件」，终于有了工具级解法。

---

## 🎯 热点背景

**Claude Code：skill 的分发方式变了。** 以前装 skill 是「把 markdown 文件复制进 `~/.claude/skills/`」，升级靠手动覆盖。Skills Over MCP 公测之后，MCP server 可以像订阅源一样持续给 Claude Code 交付 skill——server 端更新，客户端下次会话自动拿到新版，不用重新安装。同一天，Tasks（多步任务管理）和 Elicitation（agent 主动向用户追问信息）也 GA 了。

⚠️ 一个留白：官方公告没写 skill 更新要不要用户审批——公测期装第三方 MCP server 时留个心眼，装前读源码的老规矩不变。

**Kimi Code：11 月版本连发。** Git worktree 支持（`kimi -w` 直接在新 worktree 起会话；`/worktree` 管理增删切换；还能把跑到一半的会话搬进新建 worktree，连人带上下文「搬家不重来」）；`KIMI_CODE_SWARM=1` 让新会话默认开 swarm 模式；subagent model pool（`[secondary_model]` 下配候选模型池，主 agent 按任务挑模型，可用 `/secondary-model` 钉默认值）。Swarm 单次最多 128 个子 agent，每个独立上下文窗口，最后只回一份聚合报告。

---

## 🛠 技巧一：把 skill 当「订阅内容」管，而不是「安装包」

Skills Over MCP 改变的是更新机制，玩法随之变：

- **团队 skill 分发**：维护一个内部 MCP server，新人装好 server = 自动获得全套最新 skill，不用再发压缩包、对版本号
- **版本滚动**：server 端改一处，所有客户端下个会话自动生效——skill 第一次有了「持续交付」的概念
- **skill 和工具合流**：以前 skill 教 Claude「怎么做」，MCP 给 Claude「能做什么」，现在一个 server 可以同时交付两者，绑定更紧

迁移判断标准很简单：**更新频率高、需要随工具一起变的** skill 适合迁到 MCP 分发；**项目私有、跟着 repo 走的**继续放 `.claude/skills/`，随仓库走。

---

## 🛠 技巧二：swarm 写操作的安全姿势——「读放开跑，写进隔离」

Kimi Code 官方文档对 swarm 的警告一针见血：一群 coder 子 agent 共享同一工作树改同一个模块，产出必然互相冲突，**没有 worktree 边界救你**。11 月版本之后，标准动作变成：

1. **分析类任务放开跑**：`explore` swarm 只读不写，开到上百个都不怕，随便并行
2. **写操作先建隔离**：`kimi -w` 起新 worktree；或 `/worktree` 里按 Ctrl+N 选 Move current，把当前会话整个搬进新 worktree——上下文不丢
3. **scope 不相交才共享树**：不想开 worktree 的话，items 里必须点名不相交的文件/模块，一个模板各自为战
4. **聚合报告回主线**：所有子 agent 的结论合成一份报告回主上下文，合并冲突交给主 agent（或人）统一处理

这套 fan-out / fan-in + worktree 隔离的思路，对自建 multi-agent 系统一样适用——并行 rollout 的边界设计可以直接对照。顺手把 `KIMI_CODE_SWARM=1` 写进 shell 配置，新会话默认开 swarm，省得每次手敲 `/swarm`。

---

## 🥚 彩蛋

- **Modern Web Guidance 进了 Kimi Code 自带市场**：Google 12/2 发布 203 份现代 Web 开发指南，官方数据说 agent 装了 guidance 之后，AI 写的网页代码检查通过率从 52% 涨到 86%。Kimi Code 市场里有同名 plugin（`/plugins` 搜 Modern Web Guidance），写前端的 agent 会自动查指南——比你在 prompt 里喊「用现代最佳实践」靠谱一百倍
- **投诚通道又多一条**：昨天说 Grok Build 有 `/import-claude`，其实 Kimi Code 早就有 `/import-from-cc-codex` 一步搬 Claude Code / Codex 的配置、skill、MCP 设置——各家工具迁移正在卷「搬家服务」，这对用户是纯好事
- **Salesforce 12/3 发布 Agent Identity + Agent Memory**（12/8 GA）：给每个 agent 发工牌（独立身份 + 最小权限）和跨 agent 共享记事本。Poetic 12/4 收购 Aneta（15 个 agent 连干两天出 50 页研究报告）也是同一方向——多 agent 时代先到的是「编排和记账」问题

---

## 📌 今天记住这个

| 场景 | 做法 |
|---|---|
| 团队 skill 版本总是不齐 | 迁到 MCP 分发，server 端更新、客户端自动生效 |
| 装第三方 MCP server | 公测期 skill 更新审批未明，装前读源码 |
| swarm 跑写操作 | `kimi -w` 开 worktree 隔离，或 scope 严格不相交 |
| 想让 swarm 默认开 | `KIMI_CODE_SWARM=1` 写进 shell rc |
| 写前端怕 agent 乱来 | Kimi Code `/plugins` 装 Modern Web Guidance |
