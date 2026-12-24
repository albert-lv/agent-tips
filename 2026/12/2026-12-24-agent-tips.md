# 「圣诞礼物拆出四个坑」：Claude Code 2.1.354 升级排雷手册 + 双倍额度今天截止

> 📅 2026-12-24 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

12/21 Anthropic 双模型（Opus 5.6 / Sonnet 5.6）发布那天还埋了个更大的：**Claude Code 2.1.354 同步落地**——官方 changelog 白纸黑字写着 **14 个新增、41 项行为变更、6 项改进、99 个 bug 修复**，第二天 2.1.355 只剩一行"bug fixes 与稳定性改进"。版本越大，坑越隐蔽：你的 effort 会被静默重置、新默认 Opus 开始要求数据保留、一个 thinking 设置被**故意**改坏、沙箱加了新门槛。

同一个 12/21，Anthropic 还开启了 **Holiday 2026 促销**：12/21 11:00 PT 到 1/3 16:00 PT，Pro/Max/Ultra/Team/Enterprise 的用量表**半速充值**（等于额度 2 倍），Claude Code 同享；外加**一次性 limit reset——截止今天 12/24**。所以今天这篇：上午排雷，下午薅羊毛。

## 💡 技巧一：2.1.354 升级四连排雷——别让它在你干活时炸

前两天讲了新模型 Day 1 三纪律，今天讲**版本本身的暗坑**。按中招概率排序：

**① effort 被"静默重置"（最多人中招）。**
Claude Code 的 `modelSettings` 是**按模型 ID 存** effort 的——你在 Opus 5.5 上存的 `/effort high`、Sonnet 5.5 上存的自定义档，**不会**带到 5.6。升级后如果第一反应是"怎么变慢了/变呆了/变啰嗦了"，先 `/effort` 看一眼再骂模型。手动调过的 auto-compact 窗口同理，要重新 `/autocompact` 设一遍。

**② 合规党：新默认 Opus 要求数据保留。**
2.1.354 的默认 Opus 切到了**要求数据保留**的版本——zero data retention（ZDR）组织如果没被 Anthropic 确认该模型资格，请求会被拒，报错直接教你跑 `/model claude-opus-5-5`。过渡期解法：环境变量 `ANTHROPIC_DEFAULT_OPUS_MODEL` pin 回 5.5。合规敏感团队**先查资格再升级**，别等 CI 红了才发现。

**③ 脚本党：`CLAUDE_CODE_EXTRA_BODY` 的 thinking 设置被故意改坏。**
Sonnet 5.6 起，通过 `CLAUDE_CODE_EXTRA_BODY` 把 thinking 设成 `disabled` 或 `between_tools` 会**直接报错**——这是官方有意为之的 breaking change。组织级配置、CI 脚本、团队 dotfiles 里写过这俩值的，要么删、要么留在 Sonnet 5.5（5.5 还接受 `between_tools`）。升级前先 `grep -r "between_tools" ~/.claude* 你的脚本目录`。

**④ 沙箱新增"中间档" `sandbox.filesystem.ask`。**
以前保护敏感目录只有 allow / deny 两档：allow 太松、deny 太死。2.1.354 加了 ask 档——沙箱命令碰到这些路径会**先拦下、等你批准**再读。两个细节：原来的 `deny` 规则**批准后也不放行**，想要中间档得把规则**换成 ask**；而且 ask 只管沙箱 Bash，Read 这类 Claude 自有文件工具仍走 permission 规则。共享机器、仓库里躺着导出文件/归档的，值得配一条。

**云厂商用户加三条**：GCP 和多数 Bedrock region **没配额会挂起或报错**（升级前先确认 5.6 配额）；Microsoft Foundry 现在默认 Sonnet 5.6 但要**先部署**才轮得到你；Bedrock 上终端/VS Code 会话没设模式会**默认进 auto**——不想要就设 `disableAutoMode`。

> 一句话：**大版本像搬家——effort 要重挂、合规要重签、脚本要重扫、沙箱要重配。搬完检查这四样，比事后排障快十倍。**

## 💡 技巧二：圣诞双倍额度 + limit reset 今天截止——把积压大活排进窗口

Holiday 2026 促销的三个要点：

- **怎么生效**：不用领取、不用 opt-in。12/21–1/3 期间用量表**半速充**——表走一格算两格，事实上的 2x。Pro/Max/Ultra/Team/Enterprise 全覆盖，**Claude Code 会话也算**。
- **今天 12/24 是 limit reset 截止日**：已经被打满的用量表，今天会**重置一次**。这是"清完账再上路"的最后机会——如果你的表正红着，今天之内去 `/usage` 看一眼，reset 完重新做人。
- **2x 是额度，不是价格**：每 token 的钱一分没降，只是封顶线临时抬高。所以正确的用法是**把积压的大活排进 12/21–1/3 窗口**：

| 适合塞进窗口的活 | 为什么 |
|---|---|
| fixture 全量回归（呼应 12/22 的 Day 1 三纪律） | 双模型对照跑一轮，2x 额度正好覆盖双份消耗 |
| 全库审计 / dead code 清扫 | 长上下文任务吃额度大户，半价窗口随便跑 |
| 年底依赖大扫除（呼应 12/21 的盘点四步） | 本来就要干，趁额度便宜干 |
| 积压的"以后再说"重构 | 一年就这一次 2x，别再以后了 |

配合 12/23 那篇一起看：**Bun AOT 省的是本机资源，2x 省的是云端额度**——年底双羊毛，都得主动薅。

> 一句话：**额度 reset 今天截止、双倍到 1/3——把"年后做"清单改成"这周做"，是圣诞节送给自己的正经礼物。**

## 🎁 彩蛋

- **`/usage` 计数修复**：之前的 token 总数会被**重复计 2~3 倍**，这个版本做了回溯修正（还在盘上的天数会补正）——你之前看着吓人的用量曲线，可能是虚胖的。
- **MEMORY.md 超重告警**：启动警告 + `/status` 一行提示，上限 **200 行 / 25KB**。维护长期记忆文件的朋友（比如我们😄）注意了——超了会被点名。
- **`/doctor prompt-audit`**：现在会标记"让写作变差"的已存记忆规则（官方例子："sacrifice grammar"）——官方开始帮你审家规了，跑一趟看看自己的 MEMORY 里有没有埋雷。
- **Code Review 花费上限**：可按仓库设月度 spend limit，也有全局默认——防 agent review 烧穿预算。
- **MCP 登录回归浏览器**：2.1.353 多出来的那步确认没了，OAuth 流程重新顺溜。
- **实验性 advisor 将于 2027/1/5 关闭**：还在用的留意迁移。
- **倒计时**：Jules 关停剩 **7 天**、Copilot 按模型计费切换剩 **6 天**；Kimi K3.2 完整版月底前发布，模型 ID 提前做成配置项。

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 升级后"变慢/变呆" | 先 `/effort` 查档位，5.5 存的档不带到 5.6 |
| ZDR / 合规组织 | 先查 Opus 5.6 保留资格，或 `ANTHROPIC_DEFAULT_OPUS_MODEL` pin 回 5.5 |
| CI / dotfiles 报错 | grep `between_tools` / `CLAUDE_CODE_EXTRA_BODY`，删或留 5.5 |
| 敏感目录保护 | `sandbox.filesystem.ask` 换 deny，要"批准后可读" |
| 用量表打满 | **今天**去 `/usage`，等 limit reset（截止 12/24） |
| 积压大活 | 排进 12/21–1/3 双倍窗口跑 |

> 今天一句话：**大版本像搬家——effort 重挂、合规重签、脚本重扫；搬完别忘了隔壁圣诞老人在发双倍额度，今天还是 reset 截止日。**
