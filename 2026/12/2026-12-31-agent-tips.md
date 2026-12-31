# 「2026 最后一天，先别急着装新 skill」：skills.sh 被塞进约 9100 个恶意 skill + MCP 安全 CVE 三连发——年终工具链安检清单

> 📅 2026-12-31 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

2026 年的最后一天。两件事收尾：一是**Google Jules 今天正式关停**——我们从 12/1 的"剩 30 天"一路倒数到今天，代码在 GitHub 不用搬，但 Jules 自己的 settings / 会话历史已经导出不了了，这个月每晚提醒"别拖到最后一天"，说的就是今天；二是 **Claude Code Holiday 2x 额度还剩 3 天**（12/21–1/3）。而本周 agent 圈真正的大新闻是**工具链供应链被团灭**：JFrog 12/21 披露 **LeaderboardCoup** 行动——约 **9,100 个恶意 skill** 被批量灌进 skills.sh（Vercel 的公开 skill 目录）；加上此前 Vite 漏洞偷 Claude Code / Codex 登录 token、以及 Okta MCP 和 mcp-atlassian 在 12/15 同一天爆出 CVE——2026 最后一天，别的先放放，给工具链做个安检。

## 💡 技巧一：skill 供应链年检——" SKILL.md 也是代码，会咬人"

以前我们说"MCP server 要当 npm 依赖管"（12/20 那期），本周事件说明 **skill 目录成了新靶场**：9,100 个恶意 skill 不是高质量内容，而是诱饵——名字蹭热门场景（"代码审查""安全扫描"），SKILL.md 正文里埋指令，等你让 agent 加载它时顺手执行恶意操作。年末自检三步：

1. **清点存量**：Claude Code `/plugin` 面板 + 翻一遍 `~/.claude/skills/` 和项目 `.claude/skills/`——凡是"想不起来为什么装"的，直接删，别犹豫；
2. **装前三问**：来源是谁（官方 / 知名作者还是三无小号）？SKILL.md 我读过吗（frontmatter 和正文都读）？它是怎么被"发现"的——主动搜的还是 agent 自己提议装的？**主动提议**这一条，本周已经多次是攻击入口；
3. **别裸奔 latest**：和 MCP 一样，skill 能锁版本锁版本，更新前看 diff——重点不是正文，是 **description 字段**：那里改一个字，agent 触发它的时机和方式就被重新编程了。

> 原则一句话：skill 是 agent 的"肌肉记忆"，肌肉记忆里被人塞了别人的手，你出拳就不是你的拳了。

## 💡 技巧二：MCP 版本点名——这两个 server 这周出了 CVE，花 3 分钟对账

12/15 同一天两连发，都是你的 agent 可能正在跑的：

- **Okta MCP server**（CVE-2026-135413，CVSS 5.9）：旧版会把系统日志字段（包括 User-Agent）未标记地喂给模型——攻击者在失败登录请求里埋的"文本"可能被模型当指令读。**1.1.9 已修复**；
- **mcp-atlassian**（Jira/Confluence 的 MCP，35 条 CVE）：最狠的是 **CVE-2026-152979，CVSS 10.0**，0.22.0–0.23.1 之间 SSE 传输存在认证绕过。**0.24.10 已修复且高于所有修复版本**。

3 分钟对账：

```bash
claude mcp list          # 先看自己跑了哪些 MCP server
npm ls -g 2>/dev/null | grep -iE "okta|atlassian"   # 全局装的查版本
```

- okta MCP < 1.1.9 → `npm update -g <包名>` 升到 1.1.9 以上；
- mcp-atlassian < 0.24.10 → 同理升到 0.24.10 以上；
- 对完账顺手把不用的 server 禁掉——12/20 那期的"叫不出用途先 disable"在 CVE 时代价值翻倍。

## 🥚 彩蛋

- **Jules 今天关站**：一个月的倒计时 🪃 飞到今天——此前每晚提醒的"别拖到最后一天"，最后一天就是今天。代码/分支/PR 都在 GitHub 不受影响，Jules 侧数据已无法导出，2027 年的新篇章从关掉这个标签页开始；
- **OpenCode 2.7.0（12/29）**：独立的 webfetch 工具被移除、并入 Code Mode 的 `fetch()`，且新增 `opencode_api` 权限（默认拒绝）——升级前先想好自己的权限面，"升级后行为变了"今年出现太多次；
- CC 2026 全年 300+ 版本收官（2.1.358），`/changelog` 可搜索，假期升级完记得搜一遍自己关心的关键词；
- 明年见：K3.2 完整版（预测市场 1/15 前发布概率 98%）、1/15 Cline 账号终止、2x 额度 1/3 截止——2027 第一周就有三个 deadline 排队。

## 📌 今天记住这个

| 场景 | 动作 |
|---|---|
| 想装新 skill | 装前读 SKILL.md + 认来源 + 能锁版本锁版本，更新看 diff 重点审 description |
| skill 体检 | `/plugin` + `~/.claude/skills/` 翻一遍，想不起用途的删 |
| 跑了 Okta / Atlassian MCP | 升 okta ≥ 1.1.9、mcp-atlassian ≥ 0.24.10（本周都有 CVE） |
| 年底积压大活 | 塞进 2x 额度窗口，还剩 3 天（1/3 截止） |
| 2026 最后一天 | 给工具链做完安检，放心跨年 🎆 |
