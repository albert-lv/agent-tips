# 「MCP 服务器开始自带"说明书"了」：Skills over MCP 正式 GA + 新年第一周死线排雷清单

> 📅 2027-01-01 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

2027 第一天，先道一声新年快乐 🎆 放假回来第一周就是"死线周"：**Holiday 2x 额度只剩 2 天**（1/3 截止）、Claude Code 的 `/advisor` 实验功能 **1/5 关闭**（还剩 4 天）、**Opus 4.1 在 Bedrock 上 1/8 退役**（还剩 7 天）。而跨年前 agent 圈还有一条容易被假期淹没的正经更新：**Skills over MCP 12/18 正式 GA**（随 Claude Code 2.1.353）——MCP server 现在除了提供工具，还能附带"技能说明书"让 agent 按需加载；**Team / Enterprise 计划 1 月 21 日起默认开启**。新年第一篇，一条讲新玩法，一条把第一周的雷排掉。

## 💡 技巧一：Skills over MCP GA——"server 递过来的不止是工具，还有使用手册"

以前 MCP server 给 agent 的是**工具**（能调用的函数）；现在它还能发布 **skill**（一套任务说明书，agent 遇到对应需求时才加载，不占常驻上下文）。打个比方：以前 server 递过来一把扳手，现在连扳手的"三种正确拧法"一起附赠。12/18 GA 之后的变化：

- **Pro / Max / Ultra**：默认开，无需任何操作；
- **Team / Enterprise**：**1 月 21 日默认开启**——只剩 20 天，管理员现在就该决定立场：要关的话去 Organization settings → Connectors 选 Keep disabled，非 connector 的直连 server 用托管设置 `disableDirectMcpSkills: true` 关掉；
- 已有 connector 的 server 会自带 skill；一个 skill 扫描上限 16 MiB / 512 文件。

**普通用户两个动作**：

```bash
claude mcp list    # 看看你接了哪些 server——GA 之后它们可能悄悄带上了 skill
```

然后用一个真实任务试试：比如接了 Figma / Sentry / 数据库类的 server，直接说一句"用 XX 帮我做 YY"，观察它是不是自动加载了 server 附带的 skill 手册、流程明显更顺。**两个限制先知道**：`claude -p` 无头模式和 Agent SDK 目前不支持加载 MCP skill（CI 里跑脚本别指望它）；HIPAA / 零数据保留 / 客户自管密钥的组织保持默认关闭。

> 顺带呼应昨天那期：skills.sh 刚被灌了 9,100 个恶意 skill，官方正版的 skill 分发通道就 GA 了——**skill 供应链只会越来越重要**，"装前读说明书"这条铁律 2027 年继续有效。

## 💡 技巧二：新年第一周排雷清单——四个 deadline，20 分钟过完

按紧急程度排序，今天到下周三逐个勾掉：

1. **🔥 1/3（后天）：Holiday 2x 额度截止**。12/21–1/3 用量按半速充表，等于事实双倍。积压的大活（全库 fixture 回归、依赖大扫除、年前欠的重构）**今明两天塞进窗口**；跑完顺手 `/usage` 看一眼水位；
2. **1/5（下周一）：`/advisor` 默认关闭**。还在用第二意见功能的，设环境变量 `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` 可续命（需 2.1.353+）；走 AWS Marketplace 的 Enterprise 宽限到 1/20；
3. **1/8（下周四）：Opus 4.1 在 Bedrock 退役**（Vertex 去年 9/14 已退）。近期打开 Claude Code 会看到官方 retirement warning——团队里谁还在用 4.1，`/model` 切到 Opus 5.6 / 5.5，迁移路径官方已写明；
4. **📌 2/16（提前 47 天预警）：auto mode 改服务器端安检**。Anthropic 将停止接受旧版客户端的 auto mode 自检，**CI、自托管 runner、走 LLM 网关的团队必须在 2/16 前升到 Claude Code 2.1.345+ / Claude Desktop 19.9903.1+**，并确认网关原样透传请求——否则无人值守任务可能**无明确报错地失败**。今天不用动手，但今天该把它写进团队看板。

> 1 月还有一条软 deadline：**Opus 4.5 在 Claude API 上 1/22 退役**，官方建议迁 Opus 5.6。grep 一遍代码里写死的模型 ID，半天搞定的事别拖到最后一周。

## 🥚 彩蛋

- **K3.2 完整版进入发布窗口**：预测市场"1/15 前发布"概率已到 98%，K2 系列退役后这个空档憋了一个多月——fixture 对照基线现在就可以存好，完整版一出直接同题双跑；
- **Codex CLI 0.180.0** 起，符合条件的会话默认开启 automatic approval review——"AI 审 AI"的第二道关正在变成行业默认配置，和 Kimi Code 1.8.0 的审批复核同一个风向；
- 跨年期 CC 最新定格 **2.1.358**（12 月全年 300+ 版收官），`/changelog` 假期漏掉的更新一搜就回来；
- 一句新年寄语：2026 年是"agent 学会自己干活"，2027 年大概是"人类学会验收"——工具会换、榜单会洗牌，会写任务、会审 diff、会跑测试这三件事永远值钱。

## 📌 今天记住这个

| 场景 | 动作 |
|---|---|
| 接了 MCP server | `claude mcp list` 看一眼，GA 后 server 可能自带 skill，用真实任务试试加载效果 |
| Team / Enterprise 管理员 | 1/21 前决定 Skills over MCP 开或关（Connectors 设置 / `disableDirectMcpSkills`） |
| 额度还没用完 | 大活今明两天塞进 2x 窗口，1/3 截止 |
| 依赖 `/advisor` | `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` 续命，1/5 默认关闭 |
| 用 Opus 4.1 / 4.5 | 4.1 在 Bedrock 1/8 退役、4.5 在 API 1/22 退役，趁这周迁 5.6 |
| 团队 CI / 网关 | 2/16 auto mode 改服务器端检查，版本先升 2.1.345+，看板记一笔 |
