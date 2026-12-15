# 「Cursor 没了，但也没完全没」：改名 Grok Build 两周后的迁移体检单 + GPT-6.3 Astra 空降默认位

> 📅 2026-12-15 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

上周最大的新闻不是某个新模型，而是一个名字没了：**11/30 Cursor 正式更名为 Grok Build**（SpaceX 8 月 600 亿美元收购后的收官一步）。两周过去，第一波阵痛期来了：12/7 起 Slack/GitHub 里的 `@Cursor` 要改口叫 `@Build`，多人协作的 cloud agent 也换了一套"团队服务账号"的新规矩。另一边，**12/11 OpenAI 的 GPT-6.3 Astra 同一天空降 Codex 默认模型 + Copilot GA**——你没动任何配置，你脚本里的"默认模型"已经悄悄换人了。

一个改名，一个换将，今天各讲一个应对姿势。

## 💡 技巧一：Grok Build 迁移体检——改名的不只是牌子，还有"谁替谁干活"

先说结论：**短期不用恐慌性卸载，但有三处暗礁本周就得查。**

**暗礁一：`@Cursor` 变 `@Build`（12/7 生效）**。如果你的团队之前在 Slack / GitHub PR / Linear / Jira 里 @Cursor 指挥 agent，这周开始改成 `@Build`。CLI 和 API 的 `agent` 调用不受影响，不用动。

**暗礁二：多人 cloud agent 换了"户口"（12/7 上线）**。这是这次改名里最实质的变化：

- 队友现在可以在 Slack / Teams 里 `@Build`、在 GitHub PR 上 `@cursor`，**直接指挥一个正在跑的 agent**——像几个人凑在屏幕前一起遥控；
- 但从共享入口启动的 agent，改跑在**团队拥有的服务账号**下：谁指挥谁认证、谁收审批弹窗、谁买单；
- ⚠️ **个人 secrets、个人文件、个人 skills 不再加载**。如果你之前的自动化依赖了"agent 能读到我的私人配置"，这周就会悄悄翻车——把这类东西搬进团队级 / 环境级配置。

```bash
# 30 秒自查：你的配置里有没有只存在"个人层"的东西
# 1. 团队共享入口启动的 agent，还指望读到 ~/.cursor 或本地私有 skill 吗？
# 2. 把团队共用的 prompt / 规则 / 密钥，迁到团队 settings 或环境变量
# 3. 检查 CI / 脚本里的 cursor-agent 调用：CLI 接口名没变，但要确认没依赖个人登录态
```

**暗礁三：订阅结构的隐形分界线**。现在是一个 "The X Subscription" 通吃 Grok 聊天 + Grok Build + X：Free / Plus $8 / Premium $30 / Super $100 / Ultra $200。**关键分界线在 Premium**：Plus 及以下只能用 Grok 自家模型（4.5/4.6/4.7、Composer 2.5），**想用 Claude / Gemini 等第三方模型得 Premium 起、且按 API 牌价另算**。老用户的 legacy 套餐官方承诺"不强制迁移、价格功能照旧"——但续费前建议对着新价目表算一笔，尤其团队席位。

> 一句话：**改名是面子，服务账号是里子，订阅分界是票子。**面子不用管，里子和票子这周查。

## 💡 技巧二：默认模型"被升级"了——脚本不 pin 模型，等于把方向盘交给别人

12/11 这天，OpenAI 的 GPT-6.3 Astra 同时干了两件事：

- **Codex**：直接成为默认模型（GPT-5.6 Sol / Terra 已从选择器退役，12/23 起旧线程也会自动切换）；
- **GitHub Copilot**：全套餐 GA，默认开启，按 provider 牌价计费。

这意味着一件很朴素的事：**你没改任何配置，行为已经变了。** 呼应我们 12-11 讲过的"新模型切换先跑双模型对照 fixture"，今天补一条工程纪律：

```bash
# Codex 脚本里显式 pin 模型，不吃默认切换的"惊喜"
codex exec --cloud --model gpt-6.2-sol "跑这个任务"
#  CI / 定时任务同理：升级默认模型应该是你主动的选择，不是别人替你按的
```

**顺带一个真香新能力**：12/9 的 Codex CLI 0.175.0 把云端任务**脚本化**了——`codex exec --cloud` 可以从脚本里发起云任务、**直接返回 JSON**。以前"让 Codex 在云端跑个活儿"只能在交互界面里点，现在可以挂进 cron / CI 流水线里编排。注意旧命令 `codex cloud` 和 `codex apply` 已删，CI 里调了它们的今天就去改。

Copilot 侧也同步上了两个"算账"功能：按模型拆分的 token 用量、按人的 PR 指标（创建/评审/合并，含 cloud agent 产出）。之前想算"每个合并的 PR 花了多少钱"的团队，数据终于齐了——测 ROI 别再拍脑袋报数。

## 🎁 彩蛋

- **Amazon Ergo 开权（12/1）**：1.1T 参数 MoE（55B active）、1M 上下文，自家编程榜刷了一圈第一。但注意权重文件 626GB 起步——这是数据中心玩具，不是笔记本玩具，看看就好。
- **Claude Code 2.1.346（12/11）沙箱又紧一格**：现在连 Claude Code 自己的程序文件在沙箱里都是只读的，项目在沙箱里装 Claude Code / Agent SDK 的，**`npm ci` 得挪到沙箱外跑**；Linux 上沙箱开始依赖系统 `bwrap` + `socat`（可用 `sandbox.bwrapPath` / `sandbox.socatPath` 覆盖）。
- **Jules 关停倒计时：还剩 16 天**（12/31 正式关）。settings 和会话历史要导出的，导出清单见 12-12 那篇，别再拖了。
- 日报连续剧更新：Copilot 退休（12/14）交卷 ✓ → Jules（12/31）倒计时中 → 下一个到期日 **12/30**（Copilot code review 计费主体默认切组织），还有 15 天。

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 团队在 Slack/GitHub @Cursor 指挥 agent | 改口 `@Build`（12/7 起） |
| 共享入口启动的 cloud agent 读不到个人配置 | 个人 secrets/skills 迁到团队 / 环境级配置 |
| 想用 Claude/Gemini 第三方模型 | Grok Build 要 Premium（$30）起，按 API 牌价另算 |
| 脚本里没写死模型 ID | Codex / Copilot 默认已切 GPT-6.3 Astra，先跑 fixture 对照再留 |
| 想让 Codex 云端任务进 CI | `codex exec --cloud` 返回 JSON；旧的 `codex cloud` 已删 |
| 算 agent 的 ROI | Copilot 的按模型 token + 按人 PR 指标数据已上线 |

> 今天一句话：**改名不可怕，可怕的是 @ 了半天没人应；默认升级不可怕，可怕的是你不知道方向盘已经换人了。**
