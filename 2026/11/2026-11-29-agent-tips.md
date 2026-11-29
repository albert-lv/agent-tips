# 2026-11-29 Agent Tips：「fast mode 末班车 + 云 agent 交钥匙」

> 明天（11/30）是 agent 圈的"双限日"：Claude Code 正式移除 Opus 4.8 fast mode，Cursor 的 Gemini 4 Carbon 优惠价也到点截止。今天是最后的检查窗口——别让你的脚本明天集体翻车。

---

## 📰 今日热点背景

这个 11 月的最后两天，有两个"到期提醒"同时悬在头顶：

1. **Opus 4.8 fast mode 明日移除**（Claude Code v2.1.316 起弃用，10/30 公告）：11/30 之后，带 `speed: "fast"` 的 `claude-opus-4-8` 请求**直接报错，且不会自动回退普通模式**。Anthropic 的迁移指引很明确：想保留加速，去 Opus 5.5。
2. **Gemini 4 Carbon 促销价截止**：Google 的首发价 $2 input / $10 output 只到 11/30，12/1 起翻倍到 $4 / $20（cache read $0.20）。Cursor 里用它的小伙伴，账单敏感度要重置一下。

另一边，Cursor 在悄悄干一件更大的事：**Agent SDK 走到 v0.7.1（11/20），配合月初上线的 Live Apps，云 agent 已经不满足于"帮你写代码"，开始直接"交给你一个能跑的服务"**——scaffold 应用、开 Postgres、配认证、部署、甩你一个链接。Jules 则进入关停倒计时（11/11 起只读，12/31 彻底关门，Google 把经验收进 Antigravity）。

## 🛠 技巧一：fast mode 末班车求生指南（Claude Code）

如果你不确定自己是否在受影响范围内，今天花两分钟做一次体检：

```bash
claude auth status    # 新版会显示 loginExpiresAt，顺手看登录什么时候过期
```

- **人工检查**：`/status` 或设置里看当前模型是不是 `claude-opus-4-8` + fast mode；是的话切到 Opus 5.5（或预算够就上 Fable 5.2，Coding 榜 69.9% 屠榜那位）。
- **脚本/CI 检查**：全仓 grep `claude-opus-4-8` 和 `speed.*fast`，明天之后这两个组合就是定时炸弹。
- **CI 用户额外福利**：v2.1.314 修了个暗坑——`claude -p` 启动失败过去以退出码 0 结束（CI 以为成功），现在会以 1 退出；v2.1.318 又在 JSON 输出里加了 `credential_expires_at`，stderr 从到期前 10 天开始报警。**给你的定时任务加一句"非零即失败 + 读一下 credential_expires_at"，明天凌晨的 cron 就不会无声无息地挂。**

## 🛠 技巧二：云 agent 的"交钥匙"时代（Cursor Live Apps + Agent SDK）

Cursor 10/20 发布的 Agent SDK 是内部框架的开放版——Bugbot、Security Reviewer、Rollouts 这些托管 agent 都跑在它上面，11/20 已到 v0.7.1。配合 11/5 上线的 **Live Apps**：

- 云 agent 现在可以一条龙：scaffold 应用 →  provision Postgres → 配好认证 → 部署 → **生成可分享的链接**。
- 团队内部工具、临时 dashboard、给 PM 演示的原型——这类"写完还要跑起来"的需求，从"AI 写码我部署"变成"AI 交付链接"。
- 值得注意的是风险控制：能自动开数据库、配 auth、上线的 agent，权限边界要收紧。Cursor 近期给 Auto 模型路由加了团队策略跟随（管理员封 Grok 4.7 后 Auto 不再偷偷路由过去），企业版该开的开关别省。

## 🥚 彩蛋 & 快讯

- **Jules 进入关停倒计时**：11/11 起只读，12/31 彻底停止。会话和设置可用 Jules Tools 导出，代码/分支/PR 都留在 GitHub 不受影响——还在用的抓紧搬家。
- **Windsurf → Devin Desktop 持续发酵**：11/25 和 11/28 两篇对比文密集出炉，Devin Desktop Pro $20/月，和 Cursor $8–$200 的区间对打；"一个账单池覆盖 Devin Cloud/Desktop/CLI/Review"是 Cognition 的差异化打法。
- **callback 一下**：11/22 那期提醒过 Carbon 促销 11/30 截止、11/24 提过 K2 系 12 月底退役——今天两个提醒都进入最后窗口，这叫"回旋镖式到期"🪃。

---

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 还在用 Opus 4.8 fast mode | **今天**切到 Opus 5.5 / Fable 5.2，明天就报错 |
| CI 里跑 `claude -p` | 非零退出码 = 失败；JSON 里读 `credential_expires_at` 设提醒 |
| 想白嫖 Gemini 4 Carbon 首发价 | 11/30 前锁定，12/1 起 input/output 全翻倍 |
| 有"写完还要跑起来"的脏活 | 试试 Cursor Live Apps，让 agent 直接交链接 |
