# 「你话还没说完，鼠标已经动了」：Skydive 把"语音驾驶电脑"干到 26 倍速 + DeepSeek 新 Flash 把考场设在了 Claude Code

> 📅 2026-12-19 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

本周整个 agent 圈被一个功能刷屏——

1. **OpenAI Skydive**（12/14 发布，15 日全面推送）——ChatGPT macOS 桌面端的"语音驾驶电脑"模式：你张嘴说需求，它看着你的屏幕直接操作鼠标键盘，**你话还没说完它就已经开始执行了**。底层从"逐张截图轮询"换成**实时视频流 + 语音流**直接喂给 GPT-6.1 Terra，点击响应从 4.66 秒压到最快档 178 毫秒，官方口径**比老版 Computer Use 快 17~26 倍**。OSWorld 2.1 上单任务均耗从 11 分钟缩到约 2 分钟——同基准人类中位数是 1.6 小时。发布后一位大厂具身算法负责人的感言直接出圈：*"我被击穿了，AGI 要来了。"*
2. **DeepSeek-V4.1-Flash-1214**（12/14 同步上线）——安静但信息量很大：官方更新日志写明 coding agent 分数**是在 Claude Code 框架下测得的**，API 调用方式和价格不变（还是 `deepseek-flash`），还顺手把 OSWorld（电脑操作）刷到 83.3。

一个"交互速度革命"，一个"把 Claude Code 当标准考场"——今天两个技巧正好一人一个。

## 💡 技巧一：Skydive 值得试，但这三个坑先知道

先说怎么用：macOS 版 ChatGPT 更新到最新 → 授予屏幕录制和辅助功能权限 → 说话或打字下指令。初期只开 macOS，面向 Pro（EEA/英国/瑞士除外）和 Business Premium 用户，Windows 版在路上了。

值得玩的姿势：
- **全程插话**：它干活时你随时打断、纠偏、改需求，不用等它跑完一轮——这是和旧版 Computer Use 最大的区别；
- **随时抢回控制权**：动一下鼠标，或**一秒内按两下 Esc**，它就地交还方向盘；
- **两阶段安全闸**：发消息、永久删文件这类高危操作前它会暂停等你确认。

但三个坑，已经有人替我们数过了：

- **坑一：它烧的是你和 Codex 的共享额度**。Skydive 与 ChatGPT Work + Codex 共用一个池子——Pro 100 每周理论上限约 5 小时（Pro 500 最快档更是只有 2.7 小时）。**拿它玩一上午，下午 Codex CLI 的预算就变薄了**。用 Codex 干正经活的人，别把它当背景音常开。
- **坑二：沉默也计费**。官方帮助文档写明：只要它在监听，**你没说话也在消耗额度**。用完明确结束会话，别切去喝咖啡让它空转。
- **坑三：别在敏感页面全速跑**。网银、支付、重要文档场景先拿默认档练手——最快档每分钟 300+ 次点击，出错也提速。

> 一句话：**Skydive 秀的是"速度"，但 first blood 往往来自"额度"——共享池子，且听且珍惜。**

## 💡 技巧二：DeepSeek 把考场设在 Claude Code——"国产模型芯 + Claude Code 皮"这条暗线走通了

DeepSeek 这次更新日志里藏了一句很耐人寻味的话：**"coding agent 分数是在 Claude Code 框架下测得的"**。

翻译一下：DeepSeek 官方验证自家模型 agent 能力的方式，就是**把它接进 Claude Code 当 harness**。加上 12/1 七牛云 CLI 横评的结论——Claude Code 是三款主流工具里第三方 provider 支持最完整的（终端 CLI、VS Code/Cursor、JetBrains 三端都能配第三方端点）——这条路线现在算是有官方背书的成熟路径了：

1. 终端 CLI 里把 `ANTHROPIC_BASE_URL` / `ANTHROPIC_MODEL` 指向 DeepSeek 兼容端点（或走百炼 Token Plan 这类中转），配完 `/status` 验证请求确实没走 Anthropic；
2. 跑一遍**双模型对照 fixture**（呼应 12/11）：同一批任务，老结果 vs 新结果 diff 一遍，重点盯回归——V4.1-Flash-1214 官方报分 Terminal Bench 4.1 61.1、OSWorld 83.3，但你家仓库的分才作数；
3. 价格、接口全不变，等于**零成本升级**——但 fixture 跑之前 `echo $ANTHROPIC_API_KEY` 查一下残留（11/28 的老坑：shell 里残留 key 优先级更高，会把请求偷送回 Anthropic 扣美元）。

顺带一个观察：本周刷屏的 Skydive（实时操作电脑）和 DeepSeek 重点强化的"自动电脑操作"（OSWorld 83.3）指向同一件事——**"agent 操作整台电脑"正在从 demo 变成主战场**。Claude 这边的对应物是 12/10 刚结束预览、向 150+ 国家全面开放的 **Claude Duet**（主动式 agent，跑在 Opus 5.5 上）和 Claude Code 里的 Computer Use 预览。终端里的 coding agent，只是这场大迁徙的第一站。

> 一句话：**榜单分是别人的，fixture 分才是你的——官方都替你选好 harness 了，剩下的就是跑一遍。**

## 🎁 彩蛋

- **Claude Platform 12/18 更新**：MCP 工具现在可以返回图像了（beta，`mcp-client-2026-11-21` header）——agent 调 MCP 工具时能直接"看到"截图和图表。做带 UI 的工具、监控类 MCP server 的，这个 beta 值得跟。
- **Claude Code 最新版 v2.1.347**（12/14）——发版快得像赶地铁，`/changelog` 看看你自己漏了几站。
- **Jules 关停倒计时：还剩 12 天**（12/31 彻底关）。历史会话还没导出的，这周末搞定，别跨年留遗憾。
- **12/30 Copilot 计费切换只剩 11 天**（按模型 token 计费全面生效）——团队用量大的，本周就开始盯账单曲线。

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 想试 Skydive | macOS ChatGPT 更新到最新 → 开屏幕录制/辅助功能权限 → 说话下指令 |
| 用 Codex 干正经活 | Skydive 悠着点——共享额度池，沉默监听也计费 |
| Skydive 失控了 | 动鼠标 or 一秒内双击 Esc，立刻夺回控制权 |
| 想白嫖 DeepSeek 新模型 | API 不变（还是 `deepseek-flash`），但先跑 fixture 再全量切 |
| 配了第三方端点没生效 | `echo $ANTHROPIC_API_KEY` 查残留——优先级更高，会偷送请求 |
| Jules 还没导出 | 12 天，周末搞定 |

> 今天一句话：**这周 agent 学会了"看着你的屏幕动手"——快是它们的，但额度、fixture 和 Esc 键，是你的。**
