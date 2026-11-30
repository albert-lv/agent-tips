# 2026-11-30 Agent Tips：「AI 开始替你 review PR 了」

> 上周 Anthropic 干了件大事：11/23 发布 Claude Ship，让 agent 不止写码，还开始审码、修 CI、甚至按策略放行 merge。agent 写码太快、review 跟不上的年代，官方下场解决这个问题了。

---

## 📰 今日热点背景

这个 11 月的尾巴，agent 圈的热词是「review 瓶颈」——AI 写代码已经快到人审不过来，Anthropic 直接甩出一套答案：

1. **Claude Ship 发布（11/23）**：三件套——**Code Review**（已 GA）、**PR Steward** 和 **Claude Approvals**（双双 beta）。PR Steward 盯着 PR 自动修 CI 失败、解 merge 冲突；Claude Approvals 则按团队预设策略**自动批准合资格的改动**。官方原话很直白："Claude Code 团队现在大部分代码都是 Claude 写的，PR 之后的环节也得跟上这个速度。"
2. **Microsoft Ignite（11/17–20）把 MCP 治理搬进企业级**：agent 身份管理、MCP 流量防火墙进 Entra / Agent 365，官方 MCP SDK 和安全补丁同步推出——agent 工具链开始走"企业合规"路线。
3. **Gemini 4 Neon（11/18）登顶 Artificial Analysis Coding Agent Index**（58.6 分），input 只要 $3/1M token，比 Carbon 每任务便宜 32%——榜一大哥又换人了。

## 🛠 技巧一：把"测试过了才许 merge"写成 agent 能懂的策略（Claude Ship）

向上这种"跑完测试才给合"的纪律，过去靠人肉盯，现在可以直接编码成审批策略：

- **Code Review（GA，现在就能用）**：接进 GitHub 后自动 review 每个 PR，指出问题还能顺手改。和 Claude Code 本地写码是同一套大脑，上下文不割裂。
- **Claude Approvals（beta）**：关键不是"自动 approve"，而是**按组织策略批准**——你可以规定"测试全绿 + 无敏感文件改动 + 非 main 直推"才放行，相当于给 agent 划了审批权限的围栏。人只做策略制定者，不做每单的执行者。
- **PR Steward（beta）**：CI 红了它去修、冲突出了它去解——这正是日常最耗人的两类杂活。

⚠️ 注意姿态：审批策略上线前，先在"仅建议不执行"模式跑一两周，看看 agent 的判断和你自己的重合度有多高，再逐步放权。一上来就全自动批准，那叫放养不叫自动化。

## 🛠 技巧二：长会话自己说了算——Messages API 按需压缩（beta）

同一天线头还有个小而美的更新：Anthropic Messages API 的**按需对话压缩**进 beta，核心是 `compact-2026-09-04` 这个 header：

- 以前上下文快满只能被动等自动压缩；现在**调用方自己决定什么时候压**，还能指定保留最近几轮原文，其余替换成带签名的摘要。
- 适合长任务 agent：在阶段切换点主动压缩（比如"需求讨论完了、开始写码前"），既省油又不丢关键约束。
- 注意：摘要有签名 ≠ 每条关键事实都存活。压缩后重要待办和工具结果记得抽查一遍，别默认它全记住了。

## 🥚 彩蛋 & 快讯

- **Gemini 4 Neon 登顶 Coding Agent Index**（11/18）：58.6 分压过 Carbon，input $3/1M、每任务比 Carbon 便宜 32%。Carbon 管长程攻坚，Neon 管日常性价比，Google 自己把这分工说明白了。
- **Microsoft Ignite 的 MCP 三件套**：agent 身份、MCP 治理、MCP 流量防火墙进 Entra/Agent 365——以后公司 IT 问"你们用的 agent 谁批的"，终于有标准答案了。
- **callback**：11/23 那期刚聊过"1M 油箱也会见底"，今天 Claude Ship 就是官方给的配套答案——烧长上下文写码，再让 agent 自己审自己，闭环了。

---

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 团队 PR 多到审不过来 | 开 Claude Ship 的 Code Review（GA），PR Steward / Approvals 排 beta 试水 |
| 想放权又怕翻车 | 审批策略先"仅建议"跑两周，对齐率够高再切自动批准 |
| 自己调 API 跑长任务 | `compact-2026-09-04` header，阶段切换点主动压缩 + 保留最近几轮原文 |
| 日常 coding 想要性价比 | 试试 Gemini 4 Neon，榜一 + $3/1M input |
