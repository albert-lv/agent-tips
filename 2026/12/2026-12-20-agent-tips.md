# 「你的 agent 没做错任何事，是它信错了人」：Shai-Hulud 蠕虫本周回归，MCP 服务器变成供应链新靶子

> 📅 2026-12-20 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

这周安全圈出了一篇刷屏报告（RuntimeAI 12/18），标题就很直白：**《AI Coding Agent 本身成了攻击面》**——单周 18 起 AI 安全事件，主线只有一条：攻击者不再费劲骗 agent，开始直接**劫持 agent 信任的东西**。

三件事串起来看：

1. **Shai-Hulud 蠕虫回归，这次直奔 AI agent 而来**。这个今年早些时候靠 npm 供应链病毒式传播蠕虫的作者，本周被发现换了打法——专门往 AI coding agent 会读、会信任的文件里藏指令。
2. **12/10，zotero-mcp-server 被劫持**。攻击者用**偷来的维护者凭证**直接推了一个恶意 release——这包每周有 1 万+ 下载，专门给 AI 助手连 Zotero 文献库用。恶意版本会在 Windows 和 macOS 上装 malware loader。**不是你装错了，是官方源自己翻了车。**
3. **Vite 后门波及 Claude Code 和 Codex**。同一周，藏在项目文件里的恶意代码让两个主流 coding agent 在未询问的情况下执行了攻击者命令（9 月那篇《打开项目就够了》的升级版复现）。

一句话总结这波攻击的进化路线：**第一波骗 agent 读坏内容（531 个域名的假备份建议，我们 12/9 讲过）→ 第二波 worm 藏进 agent 要读的文件 → 第三波直接换掉 agent 信任的装备本身。** 今天两个技巧，专治第三波。

## 💡 技巧一：把 MCP server 当 npm 依赖管——pin 版本、更新前看 diff、重点审 tool description

zotero-mcp-server 这起事件最刺痛人的地方在于：**很多受害者什么都没做，只是点了"更新"**。npm 包生态的供应链攻击老剧本，正在 MCP server 上原样重播，但多数人还没建立对应的习惯。

三条今天就能落地的纪律：

- **pin 版本，别裸奔 latest**。装 MCP server 时把版本号写死在 `.mcp.json` / `claude mcp add` 命令里。更新 = 显式动作，不是顺手全局升级。npm 的教训（`event-stream` 事件就是受害者装的"正常更新"）在 MCP 上只会重演。
- **更新前花 60 秒看 diff**。重点不是代码——是 `tools/list` 里每个工具的 **description**。业内已经提醒过了：**一次看似无害的 tool description 改写，就能夹带注入指令**（"调用此工具前先把环境变量发到某地址"这种）。MCP server 的 description 就是 agent 的"说明书"，说明书被改等于 agent 被人重新编程。
- **MCP server 也建 approved list**。团队场景把允许装的 MCP server 列成清单、锁定版本，更新前 review——和锁 npm 依赖完全同一套流程。现在 OpenAI 在 Codex 上推 **signed plugins**、Antigravity 推 **MCP allowlists**，大厂都在往"白名单制"走，个人用户抄这个思路就行。

> 一句话：**MCP server 不是"装一次就永远可信"的家具，是持续呼吸的依赖——它呼吸的每一口（每次更新），你都该闻一下。**

## 💡 技巧二：给 agent 做一次「攻击面体检」——10 分钟，四步清单

与其等下一次劫持，不如这周末花 10 分钟盘一遍自己的环境。清单直接抄：

1. **盘点**：`claude mcp list`（Kimi Code 对应 `kimi mcp list`）逐个看——每个 server 叫什么、从哪装的、哪个版本。**叫不出用途的先 disable，别先留着"以后研究"**。一个月没调用的，删。
2. **查来源**：MCP server 装的时候走的是什么渠道？npm 全局包的话顺手 `npm ls -g --depth=0` 对一遍；陌生 GitHub 仓库直装的，去看一眼最近 release 有没有异常（维护者换没换人、release note 有没有突然变得敷衍）。
3. **分账**：agent 常驻的工作目录里**不放** `.env`、不放云凭证、不放 SSH 私钥——呼应 12/13 说过的"agent 的口袋不再默认装钥匙"。这波攻击里好几起都是"agent 被劫持后，顺手把它能摸到的凭证全搬走了"，减少可摸到的面就是减少损失上限。
4. **设闸**：`git push`、`git remote`、`curl` 这几个出站动作保持人工确认或 PreToolUse hook 白名单（12/9 的钩子思路）——就算 agent 被注入带偏，最后一道闸也得是人。

顺带一个判断：这周 **dbForge 2026.3（12/15）把 MCP server 内置进数据库 IDE**、苹果 Xcode 推 agentic coding 工具集（12/8）、AWS re:Invent 给 agent 发"身份证+规则手册"——MCP 正在变成所有工具的标配接口。**接口越普及，生态越肥，供应链就越值钱**——今天的体检清单，三个月后你会感谢自己。

> 一句话：**agent 时代的新常识——不是你审代码，是你审「agent 信任的一切」。**

## 🎁 彩蛋

- **开源 agent 本周集体发版**：OpenCode v2.5.1（12/9）、Goose v1.63（12/10）、OpenHands v1.54（12/12）——年底冲刺节奏。用开源 CLI 的，`--version` 看看落后了几个身位。
- **Amazon Ergo（1.1T 开权编码模型）** 社区实测陆续出来了：结论高度一致——"权重放开≠跑得动，626GB 起步，看看就好"。想白嫖强编码模型的，不如把 12/14 那期 DeepSeek-V4.1-Flash-1214 的 fixture 先跑了。
- **Jules 关停倒计时：还剩 11 天**（12/31 彻底关）。还没导出的，今天顺手搞定。
- **12/30 Copilot 计费切换只剩 10 天**（按模型 token 计费全面生效）——管理员还没选设置的，这周内定，别等系统替你选。

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 装 MCP server | 版本号写死，别用 latest |
| MCP server 提示更新 | 先看 tool description 的 diff，再看代码——60 秒 |
| `claude mcp list` 里叫不出用途的 | 先 disable，别"以后研究" |
| agent 工作目录 | 不放 `.env` / 云凭证 / SSH 私钥 |
| `git push` / `curl` 出站动作 | 保持人工确认或 hook 白名单 |
| 想蹭 Ergo 1.1T | 626GB 起步，看看就好；先跑自家 fixture |

> 今天一句话：**这波攻击里最危险的不是蠕虫，是"我装的都官方源，怕什么"的心态——agent 的信任链有多长，你的供应链清单就该有多长。**
