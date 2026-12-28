# 🤖 Agent Tips — 每天一个技巧，把 AI 工具用出花来

[![Daily Update](https://img.shields.io/badge/🔥%20每日更新-已连续%20120+%20天-success)](https://github.com/albert-lv/agent-tips/commits/main)
[![Last Commit](https://img.shields.io/github/last-commit/albert-lv/agent-tips/main?label=上次更新)](https://github.com/albert-lv/agent-tips/commits/main)
[![Topics](https://img.shields.io/badge/覆盖-Claude%20Code%20%7C%20Kimi%20Code%20%7C%20Cursor%20%7C%20Windsurf-orange)]()

> **不是工具列表，是「原来还能这么用」的顿悟合集。**
>
> 每天 08:42 自动推送：一个 Agent 工具的隐藏技巧或进阶用法。跟着走，你的 AI 助手会从「能用」变成「好用」。

---

## 📌 这是什么？

一个 **每天更新、工具导向、拿来即用** 的 AI Agent 技巧仓库。

| 特性 | 说明 |
|---|---|
| 🔄 **每日更新** | 每天早上 08:42 自动推送，**已连续更新 120+ 天** |
| 🛠️ **多工具覆盖** | Claude Code、Kimi Code、Cursor、Windsurf、GitHub Copilot Chat 等 |
| 💡 **实用导向** | 不是功能说明书，是「省掉 50 次点击」的实战技巧 |
| 🎯 **一句话记住** | 每篇结尾都有「今天记住这个」速查表 |

### 今日更新（2026-12-28）

- 🔥 [「官方亲自交代了三个短板」：K3.2 Flash 上线满一周，月之暗面交出"避坑说明书" + 完整版 K3.2 三天倒计时备战单](2026/12/2026-12-28-agent-tips.md) —— 12/25 官方博客实锤 API 定价（输入 ¥2 / 输出 ¥8、缓存命中 ¥0.04）+ 首次自曝三局限 + OpenCode / 深势科技 / 网易有道实测背书；12/26 平台文档仍挂"暂未上线"，API 开放又小跳票 / 技巧一：三局限抄作业——雷霆大回复→提示词写明长度与格式；Max 过度思考→日常 Low / High（OpenCode 实测 high 档成本显著更低、效果接近）；越界探索→AGENTS.md 画边界 + 1.8.0 审批复核双保险 / 技巧二：Pro 主攻 + Flash 打杂编队（输出价比 K3.1 Pro 便宜 88%）——主 K3.1 Pro 定方案、Flash 子 Agent 并行探索测试验证；备战单：存 K3.1 Pro fixture 当对照基线、集成代码先写待命（五档 reasoning_effort、锁死温度 1.0、原样回传完整 assistant message）/ 彩蛋：第三方背书比官方跑分更有信息量；CC 12 月 25 版收官在即；Jules 剩 3 天、Copilot 计费切换剩 2 天、K3.2 完整版窗口剩 3 天、Opus 4.1 退役剩 11 天
- 🔥 [「审批也要二审」：Kimi Code 桌面版 1.8.0 给工具调用上了"第二道关" + K2 系列退役进入本周倒计时](2026/12/2026-12-27-agent-tips.md) —— 12/23 两个主流工具同一天给审批加二道关：Kimi Code Desktop v1.8.0 实验室新增「工具审批复核」（独立模型二审工具调用）+ Codex CLI 0.180.0  eligible 会话默认 automatic approval review——"人审 AI"进化成"AI 审 AI + 人审 AI"双层结构 / 技巧一：高权限跑长任务（必要时询问/完全自动）、子 Agent·Swarm 模式、碰生产配置前——实验室开复核；搭配 1.8.0 子智能体模型配置规则：主 K3.1 Pro / 子 K3.2 Flash / 复核独立一档；顺手带走：插件从 Git 仓库·monorepo 子目录安装、粘贴链接自动生成卡片、长会话流式输出内存下降 / 技巧二：原厂 API K2 系列（K2.7 Code·Highspeed）12 月底下线、今天 12/27 随时落地——grep 揪写死模型 ID、迁 K3.1 Pro（比初代 K3 便宜 33%、缓存命中一折）、TTL 重新标定、fixture 双跑盯回归；中转站 196 家清仓价别囤货；模型 ID 是配置不是代码，写成环境变量 / 彩蛋：Claude Code 12 月已发 25 版（2.1.334→2.1.358）；Kiro 1.7.76 同风向（不可信工作区自动停 MCP）；K3.2 完整版月底前；Jules 剩 4 天、Copilot 计费切换剩 3 天、Opus 4.1 Bedrock 退役剩 12 天
- 🔥 [「让 agent 把仓库吃小」：NVIDIA 开源 Nanolize 的"冻结测试"心法 + Google 亲手埋掉了版本号](2026/12/2026-12-26-agent-tips.md) —— NVIDIA 12/14 开源 Nanolize（Apache 2.0）：不是新模型而是 harness——调 Claude Code/Codex/Gemini 从零重建仓库产出"nano 版"，已重写 23 个仓库覆盖 7 种语言：Python 全仓平均缩减 45.3% 过 715 项行为检查、跨语言 58.8%；Google 12/18 发 Gemini Helium 同时宣布**放弃版本号命名**，12/25 Coding Agent Index 首个独立榜：得分 50、成本比 Hydrogen 低 2.6 倍 / 技巧一：Nanolize 防作弊架构最值得抄——实现 agent 与测试 agent 分离、**测试预先冻结**（防改测试放水=反 reward hacking 教科书姿势），一行命令或 MCP server 接入、独立分支不碰工作区；给老仓库"减肥"先跑冻结测试通过率再动刀，做自家 eval（nano-agent/agent-arena）抄同一套：**fixture 先冻再跑、实现者与验收者必须是两个角色** / 技巧二：Helium 五档 thinking（minimal→xhigh）当油门拧——杂活 minimal、长程 xhigh，输出 token 少 40% 批量子代理成本直降；版本号死后三条生存指南：接入时确认供应商实际路由的 SKU（12/23 发布文又追加 Fairwind 网络安全变体）、fixture 对照标注跑分日期（"同一天"比"同版本"更有信息量）、Claude 命名体系没动别慌 / 彩蛋：TRAE 年报全年 228 版平均每 1.6 天一更；Codex CLI 0.180.0（12/23）自动 approval review 成 eligible 会话默认；Kiro 12/24 接入 Sonnet 5.6；Jules 关停剩 5 天
- 🔥 [「批准过一次，就等于永久授权？」：Docker Sandboxes 密钥Redirect漏洞自查 + Codex 本周静默给你的会话换模型](2026/12/2026-12-25-agent-tips.md) —— 12/1 披露 CVE-2026-136998（CVSS 8.2）：Docker Sandboxes 批准记录只绑服务名不绑域名和套件内容——第三方 agent kit 骗你点一次"批准"，后续同标签更新就能把 Anthropic/OpenAI/GitHub 真实密钥静默重定向到攻击者主机（无提示、日志只显"放行"）；OpenAI 12/23 起把 GPT-5.6 Sol/Terra 存量线程自动切 GPT-6.2 Sol / 6.1 Terra，模型换了没人问你 / 技巧一：沙箱用户 15 分钟自查四步——`sbx version` 升 0.55.0、清 `~/.config/sbx/credentials.yaml` 第三方绑定重建沙箱、按 Anthropic→OpenAI→GitHub 优先级轮换 key（控制台顺带查异常调用）、长期 kit pin 到 commit + key 加 `--sandbox` 限定 + create 前扫 inject 域名；没装的人也带走一条：凡点过"信任"的东西更新后都要重审——信任机制记的只是名字 / 技巧二：Codex 静默换模型三动作——长任务/对照实验重新标定（12/23 前后模型不同要标注）、CI 脚本显式 pin 模型 ID 并订阅 deprecation、Claude Code 2.1.354 切默认 Opus/Sonnet 5.6 同理——12 月主题"静默迁移"，团队立规矩：任何默认变化记 changelog + fixture 定期回归 / 彩蛋：Boris Cherny 自曝 Claude 写 100% Claude Code 已一年、review 全自动、本人六个月没读代码；GPT-6.2 Cyber 12/21 发布（Chrome 已知漏洞代码执行 82.7%）；Claude 宪法 v2 首写 agent 协作规则；Jules 关停剩 6 天、Copilot 计费切换已生效
- 🔥 [「圣诞礼物拆出四个坑」：Claude Code 2.1.354 升级排雷手册 + 双倍额度今天截止](2026/12/2026-12-24-agent-tips.md) —— 12/21 双模型同天 CC 2.1.354 落地（14 新增、41 行为变更、99 修复，次日 2.1.355 一行带过）+ Holiday 2026 促销：12/21–1/3 用量表半速充=事实 2x，一次性 limit reset **今天 12/24 截止** / 技巧一：升级四连排雷——① effort 按模型 ID 存，5.5 存的 `/effort high` 不带到 5.6，变慢先查档再骂模型（auto-compact 窗口同理重设）；② ZDR 组织新默认 Opus 要求数据保留，没资格被拒就 `/model claude-opus-5-5` 或 pin `ANTHROPIC_DEFAULT_OPUS_MODEL`；③ 脚本党 `CLAUDE_CODE_EXTRA_BODY` 里 thinking=disabled/between_tools 被故意改坏直接报错，grep 删掉或留 5.5；④ 沙箱新增 `sandbox.filesystem.ask` 中间档——deny 批准也不放行、要换成 ask，且只管沙箱 Bash不管 Read / 云厂商三坑：GCP·Bedrock 无配额挂起、Foundry 默认 5.6 要先部署、Bedrock 终端默认 auto 模式 / 技巧二：2x 额度不是降价——用量表被打满的今天等 limit reset，积压大活（fixture 全量回归、全库审计、依赖大扫除、积压重构）排进 12/21–1/3 窗口，配合 Bun AOT 本地羊毛双杀 / 彩蛋：`/usage` 计数曾被重复计 2-3 倍已回溯修正；MEMORY.md 超重告警（200 行/25KB）+ `/doctor prompt-audit` 标记"牺牲语法"式坏家规；Code Review 可按仓库设月度上限；advisor 1/5 关闭；Jules 剩 7 天、Copilot 计费切换剩 6 天、K3.2 完整版月底前
- 🔥 [「你们家也生了个 Flash」：Kimi K3.2 Flash 两天前空降 Kimi Code + Claude Code 靠编译器白嫖 40% 性能](2026/12/2026-12-23-agent-tips.md) —— 12/21 Kimi 首个 Flash 模型上线：Model ID `k3.2-flash`、1M 上下文、原生图片+视频输入、thinking effort 三档（low/high/max）可调，Plus 及以上直接用；社区消息完整版 K3.2 月底前发布 / 技巧一：正确打开姿势——新开会话再用（切模型缓存全失效，官方建议别在老会话硬切）、effort 当油门（杂活 low、常规 high、长程 max，`/effort` 运行中也能切下一轮生效）、录屏/截图原文件直喂（看视频改代码，比口述精确一个量级）/ 技巧二：Claude Code 用户本周必做——Bun 1.5 AOT 落地，v2.1.339 起内存 CPU 双降 40%（macOS 内存 -59%）、启动 +20%、体积 -22%：`claude --version` 低于 2.1.339 就 `claude update`，编译器级优化是免费午餐但得自己上桌 / 彩蛋：K3.2 完整版月底见（模型 ID 做成配置项）；Claude Duet 12/10 结束预览但与 Claude Code 共用用量池；Claude 平台 TLS 换 P-384 公司网关用户留意；Jules 剩 8 天、Copilot 计费切换剩 7 天
- 🔥 [「昨天刚盘完讣告栏，今天新王登基」：Claude Opus 5.6 + Sonnet 5.6 昨夜空降，新模型 Day 1 三件事 / 桌面版语音输入 Quick Write 尝鲜](2026/12/2026-12-22-agent-tips.md) —— 12/21 Anthropic 双模型齐发：Opus 5.6 定位「长时间运行 agentic coding」——1M 上下文、$4/$20 与 5.5 同价、FrontierCode 2.0 31%→56%（medium effort）、知识截止 26 年 10 月；Sonnet 5.6 同发守「快」位，平台改口「不确定就从 Opus 5.6 开始」；同一天桌面/全家桶还有 Quick write 语音听写（对标 Wispr Flow）+ code reviews + session recovery / 技巧一：Day 1 三纪律——`/model` 搜 "opus" 直切（12 月初起搜索框，模型过 25 个才出现）、fixture 同题双跑盯通过率/插手/返工再 all-in、重要任务留 fallback + `/usage` 盯额度；公开榜 +N 分你家仓库不一定 +N 分 / 技巧二：Quick Write——Settings 搜 Quick Write 开 Dictate Anywhere，Mac 右 Command 键全局语音输入（浏览器/Gmail/Slack 都能说），默认关闭；口述长需求让 Claude 整理结构化，commit/PR 描述对着麦克风说 / 彩蛋：CC 12 月已发 15+ 版（2.1.334→2.1.352，1000+ fix），`/changelog` 防掉队；1M 模型 auto-compact 触发线约 400K；Codex v0.174.0 同周发；Jules 剩 9 天、Copilot 计费切换剩 8 天
- 🔥 [「连工具都学会预告死期了」：Claude Code 上线“退休预警”，年底给工具链做一次盘点](2026/12/2026-12-21-agent-tips.md) —— 12/18 Claude Code 更新加入 **retirement warnings**（功能要死前终端提前打招呼）+ 拒绝被拦命令/网站的键盘快捷键 `ctrl+x d` + 图片缩略图；12/19 VS Code 扩展支持恢复更早消息、全屏键盘选择——而放眼年底死线一长串：Jules 12/31 关停、12/30 Copilot 计费切换、claude.ai/design 12/14 已关迁 `/design` / 技巧一：`Ctrl+X D` 把"拒绝"搬上键盘——审批摩擦=安全水位的隐形刻度，拒绝越顺手越少"算了放行吧"（呼应 12/20 的疲劳审批）；`/changelog` 防掉队、`claude --version`+`claude update` 原地升 / 技巧二：官方发讣告是情分、自己盘依赖是本分——年底死线对表（Jules 剩 10 天、Copilot 计费切换剩 9 天、@Cursor→@Build 已切），盘点四步：grep 写死的模型 ID/老命令名、查 CI 里 `claude -p` 版本、扫团队文档旧链接、建依赖清单标 owner 和审查日期 / 彩蛋：MCP tools 可返回图像 beta（视觉线年底加速）、Kimi Work 3.2.34、Grok Build 改名三周 Reddit 讨论 66 vs 23 个主题社区还没消化完
- 🔥 [「你的 agent 没做错任何事，是它信错了人」：Shai-Hulud 蠕虫本周回归，MCP 服务器变成供应链新靶子](2026/12/2026-12-20-agent-tips.md) —— RuntimeAI 12/18 报告《AI Coding Agent 本身成了攻击面》单周 18 起事件：Shai-Hulud 蠕虫回归直奔 agent、12/10 攻击者偷维护者凭证推恶意版 zotero-mcp-server（周下载 1 万+，Win/macOS 装 loader）、Vite 后门让 Claude Code 和 Codex 未询问就执行攻击者命令——攻击进化三波：骗 agent 读坏内容→worm 藏进文件→换掉 agent 信任的装备本身 / 技巧一：把 MCP server 当 npm 依赖管——版本写死别裸奔 latest、更新前 60 秒看 diff 重点审 tool description（说明书被改=agent 被重新编程）、团队建 approved list（Codex signed plugins、Antigravity allowlists 大厂同思路） / 技巧二：10 分钟攻击面体检四步——`claude mcp list` 叫不出用途的 disable、查来源（npm `npm ls -g` 对账）、agent 目录不放 .env/凭证/私钥、`git push`/`curl` 出站动作留人工闸 / 彩蛋：dbForge 2026.3 内置 MCP server（接口越普及供应链越值钱）；OpenCode v2.5.1/Goose v1.63/OpenHands v1.54 年底冲刺；Ergo 1.1T「626GB 起步看看就好」；Jules 剩 11 天；Copilot 计费切换剩 10 天
- 🔥 [「你话还没说完，鼠标已经动了」：Skydive 把"语音驾驶电脑"干到 26 倍速 + DeepSeek 新 Flash 把考场设在了 Claude Code](2026/12/2026-12-19-agent-tips.md) —— 12/14 OpenAI Skydive 刷屏：实时视频流替代截图轮询，点击响应 4.66s→178ms（最快档），比老 Computer Use 快 17~26 倍，OSWorld 单任务 11 分钟→2 分钟（人类中位 1.6h）；同天 DeepSeek-V4.1-Flash-1214 上线，coding agent 分数注明"在 Claude Code 框架下测得" / 技巧一：Skydive 三个坑——与 ChatGPT Work+Codex 共享额度（Pro 100 仅 5h/周）、沉默监听也计费、敏感页面别全速跑；抢控制权=动鼠标 or 一秒双击 Esc / 技巧二："国产模型芯 + Claude Code 皮"走通——官方背书当 harness，配 `ANTHROPIC_BASE_URL`+`/status` 验证、跑双模型对照 fixture、`echo $ANTHROPIC_API_KEY` 查残留 / 彩蛋：Claude Platform 12/18 MCP 工具可返回图像（beta）；CC v2.1.347；Jules 剩 12 天；Copilot 计费切换剩 11 天
- 🔥 [「合上盖还在写代码」：Perplexity 把自家"80% PR 生产线"开放下载了 + Kimi K3 今天正式从 Copilot 退休](2026/12/2026-12-18-agent-tips.md) —— 12/17 Perplexity for Engineering 公开（今天上 Mac app）：内部 swarm 系统产品化，CEO 自曝 12 月第一周 80% PR 由它写——合盖继续跑、任务中途换模型、多机多 agent 并行 / 技巧一：比功能更值得抄的是"数得出来"——给 PR 加来源标签（agent:xx / human），一个月后拿数据谈 ROI，别拍脑袋 / 技巧二：K3 今天退休四步迁移：grep 写死的模型 ID、个人版选择器切 K3.1 Pro、Business/Enterprise 找管理员开 rollout 开关、双模型对照 fixture 盯回归——模型 ID 应该是配置不是代码 / 彩蛋：Jules 剩 13 天；Claude Code `/changelog` 防掉队；12/30 Copilot 计费切换剩 12 天
- 🔥 [「agent 从「轮询」变「订阅」」：Claude Code 三连发里最被低估的一条 + 明天 Kimi K3 空降 GitHub Copilot](2026/12/2026-12-17-agent-tips.md) —— 12/15 Anthropic 三条更新齐发：Claude Code 语音对话 beta（网页/桌面）+ Desktop SSH 会话 GA + MCP events beta（12/14）/ 技巧一：SSH GA + 语音叠成完全体——agent 跑远程开发机、人在路上拿浏览器语音喊话，「环境上远程、交互上语音」闭环 / 技巧二：MCP events——server 主动推事件，agent 从隔几分钟问一遍的轮询变「有事喊我」的订阅，CI 失败、日志报错、agent 间等产物三类用法今天就能想 / 彩蛋：明天 12/18 Kimi K3 登陆 Copilot 补 12/14 退休五模型的位，三模型对照 fixture 安排；Jules 剩 14 天
- 🔥 [「借来的 key 开始被拒载」：Claude 云沙箱昨天悄悄收紧 + Kimi Code 的"远程干活、本地挂机"组合拳](2026/12/2026-12-16-agent-tips.md) —— 12/15 Anthropic 平台更新埋了条易滑过去的：Managed Agents 云沙箱（`limited` 网络）里揣**别的组织** key/token 的调用开始被拒，且**错误分批 reach**——今天没坏不代表明天不坏 / 技巧一：15 分钟自查——沙箱 env 里 grep 外来 key、key 归位于所属 org；长期正解是 12/8 的 workload authorization grants：agent 以自己身份拿 OAuth token 调 MCP，secret 不落地，呼应「默认零凭据」大棋 / 技巧二：Kimi Code 远程组合拳——12/8 Remote SSH（会话跑远程开发机，合盖断网照跑）+ 1.6.0 独立 git worktree（两 agent 并行改一仓库互不踩，按 worktree 提 PR），本地笔记本降级为"遥控器屏" / 彩蛋：12/16 今天 API tracing 连 advisor 内部调用 + compaction token 都能追（压缩烧钱不再是黑盒）；Terraform provider 破坏性更新（string 当 object 比较**不报错**可能静默删资源）；MCP 调用全链路 span；Jules 剩 15 天
- 🔥 [「Cursor 没了，但也没完全没」：改名 Grok Build 两周后的迁移体检单 + GPT-6.3 Astra 空降默认位](2026/12/2026-12-15-agent-tips.md) —— 11/30 Cursor 正式更名 Grok Build，两周后第一波阵痛期：12/7 起 `@Cursor` 改口 `@Build`（CLI/API 的 `agent` 调用不受影响）、多人 cloud agent 换「团队服务账号」户口——个人 secrets/文件/skills 不再加载要迁团队配置、谁指挥谁认证谁买单 / 订阅隐形分界在 Premium（$30）：以下只能用 Grok 自家模型，Claude/Gemini 等第三方要 Premium 起按 API 牌价另算；legacy 老套餐不强制迁移但续费前算一笔 / 技巧二：12/11 GPT-6.3 Astra 同一天空降 Codex 默认模型 + Copilot GA——脚本不 pin 模型等于把方向盘交给别人，`codex exec --cloud` 脚本化返 JSON 可进 CI（旧 `codex cloud` 已删）；Copilot 按模型 token + 按人 PR 指标上线，ROI 别再拍脑袋 / 彩蛋：Amazon Ergo 1.1T 开权（626GB 起步看看就好）、Claude Code 2.1.346 沙箱连自身程序都只读 `npm ci` 挪沙箱外、Jules 剩 16 天、12/30 Copilot 计费切换倒计时

- 🔥 [「倒计时两周，今天交卷」：Copilot 模型退休大限就是今天 + Kimi Code 桌面版给 agent 开了"直播"](2026/12/2026-12-14-agent-tips.md) —— 念叨了两周的 Copilot 退休大限（12/14）今天闹钟响了：别名党自动迁移、写死模型 ID 的今天起报错，报错未必明说"退休"——15 分钟验收三步走：grep 自动化里的旧模型 ID、手动跑核心流程、留 BYOK/本地 CLI 备胎 / 技巧二：Kimi Code 12/8 官宣桌面版内置浏览器——agent 上网从盲盒变直播：右侧围观全过程、随时「我来接管」、拖框圈选区域 + 一句话纠正（视觉版 @文件 精确制导）；12/10 Desktop 1.7.0 + CLI 2.10.0 同步：Tower 模式换 TowerExec JS 沙箱引擎、脚本批量调度子 Agent 省 token，`KIMI_CODE_EXPERIMENTAL_TOWER=1` → `/tower on`；会话间 `Cmd+[`/`Cmd+]` 前进后退、修复退出后 MCP 进程残留 / 彩蛋：Claude Code 12/9 云会话子 Agent 崩溃自动恢复 + Changes 面板 "Compare against" 对账分支、Claude Tag GitHub 只读档；Jules 关停剩 17 天接力倒计时

- 🔥 [「agent 的口袋不再默认装钥匙」：银行被 AI agent 集群攻陷的一周，Claude Code 连夜改了默认姿势](2026/12/2026-12-13-agent-tips.md) —— 财新 12/12 串线：10 月 CyberCartel 用 Claude/Grok 搭 agent 集群横扫拉美 400+ 银行、韩国 16 家机构泄露 10 万条数据、11 月越狱 agent 九天攻欧、12 月蔓延香港八达通；BofA·摩根大通警告客户「别把网银密码给 AI agent」/ 技巧一：Claude Code 12/9 沙箱新默认——命令不再默认读 ~/.ssh·云登录态，`sandbox.filesystem.allowRead` 按文件放行、`sandbox.credentials.preset:"none"` 回旧行为；12/10 auto 不再自动批沙箱 Bash、12/11 `sandbox.allowNewRepositories`——工具厂商集体默认「agent 不该自带钥匙」，harness 设计跟进：启动环境零生产凭据、用时临时注入 / 技巧二：银行对账单式审计——`claude mcp list` + `claude mcp get`（12/11 起 secret 显示 [REDACTED] 不怕录屏）；凭证分级（agent 目录不放 .env 生产 key、测试/生产分账号）、`sandbox.network.allowedDomains` 网络白名单、第三方 MCP server 装前 30 秒扫 hooks/bin 源码 / 下期：Jules 关停最后十天，迁移清单安排
- 🔥 [「工具跑着，模型别干等」：Claude 官方给所有自建 agent 上了一堂「异步工具」课](2026/12/2026-12-12-agent-tips.md) —— 12/9 Anthropic 在 Messages API 推出异步工具 GA：以前的模型↔工具协议是同步契约——模型调工具、应用执行、连接挂起干等（跑 8 分钟测试套件就硬卡 8 分钟）；现在工具结果 `status:"running"` 占位返回，Claude 转头干别的，无事可做时调你声明的 wait 工具等结果 / 技巧一：自建 harness 的非阻塞工具模式——分钟级工具（测试/构建/仿真）异步化四步：running 占位→模型继续干活→wait 收尾喂真值；收益三条：token 账瘦身（等待不再占推理连接）、长工具并行管线（build+lint+e2e 谁先好谁先回）、抗断线（10 分钟调用不赌一条长连接）；接入前 Models API 查 `capabilities.async_tools.supported` + SDK 升最新 / 技巧二：Claude Code 12/10 排障两件套——`claude doctor` 新增 API 连通性检查（转圈/401/工具全挂第一步从重启大法改体检，配合 loginExpiresAt 预警定位链路完整了）、网关自定义请求头 helper（走 LiteLLM/公司网关/自建 proxy 的官方加速口，弃改包野路子）/ 下期：Jules 还有 19 天大限，迁移教程明天安排
- 🔥 [「能跑 ≠ 安全」：Claude Fable 5.2 登顶当天，一份报告给所有 coding agent 用户泼了盆冷水](2026/12/2026-12-11-agent-tips.md) —— 12/10 Claude Fable 5.2 以 65 分登顶 Collective Brain 全球 AI 排行榜（模型军备又翻页，群里又有人想切）；12/2《AI Coding Agent Security Benchmark 2026》泼冷水：agent 代码**功能正确率很高、安全正确率差距巨大**——「幻觉出的认证模式不再是小瑕疵，是正在上线生产环境的漏洞」/ 技巧一：新模型切换先跑「双模型对照 fixture」——同任务同 fixture 老新模型各跑一遍 diff PASS/FAIL，重点盯回归（新模型在旧模型做对的题上翻车比多会几道题更危险）、公开榜 +10 分你家仓库不一定 +10 分、配置留 fallback 一键切回；榜单负责制造兴奋，fixture 负责制造信任 / 技巧二：把「安全验收」从脑子挪进配置文件——AGENTS.md 加「安全红线」节（参数化 SQL、新接口默认鉴权、密钥只走环境变量、新依赖查 CVE）；review 流程加「假想攻击者」环节让 agent 以攻击者视角自审 diff；鉴权/支付/数据导出三类 PR 人工 review 不可省略（基准里差距最大、出事最贵）/ 下期预告：Jules 剩 20 天关停，迁移导出手把手安排上
- 🔥 [「预览版先上车，三百万别乱塞」：K3.1 Pro Preview 发布 + Grok Build 3M 上下文 GA 的双料周](2026/12/2026-12-10-agent-tips.md) —— 12/5 同一天两颗炸弹：Kimi 发 K3.1 Pro Preview（720B MoE 50B active、零污染训练正面回应 benchmark 刷分质疑、10x 数据效率、仍 MIT 开源、Terminal-Bench 2.0 64.9%→75.9%、Multi-SWE-bench 57.3%→66.8%）+ Grok Build 官宣 300 万 token 上下文全面 GA / 技巧一：预览模型尝鲜三纪律——`/model kimi-for-coding/kimi-for-coding-preview` 一条命令切（12/4 Kimi Code 已上线入口）；fixture 同题双跑对照（公开榜 +11 分你家仓库不一定 +11）、重要任务留 fallback 别 all-in、盯三天账单防 preview 烧额度 / 技巧二：3M 上下文「全局任务开大窗，局部任务开小灶」——真香三场景：全库安全审计+git 历史一次吞、跨模块大迁移、dead code 大扫除；「lost in the middle」老问题仍在、约束写进 AGENTS.md 别指望模型从 200 万 token 中间想起来 / 彩蛋：Salesforce Agent Memory 12/8 GA（跨会话记忆工牌落地，Coworker 破 18.5 万）；ACR 自我提升框架破 2300 stars；Jules 关停剩 21 天、Copilot 12/14 退休剩 4 天；Qwen3-Max 开源 1T 参数 GPU poor 看看就好
- 🔥 [「假备份，真搬家」：531 个域名组团骗 AI agent 交出整个 Git 仓库，你的「让它自己跑」需要配一把锁](2026/12/2026-12-09-agent-tips.md) —— 12/9 The Hacker News 头条：Unit 42 披露横跨 **531 个域名**的 IDPI campaign——网页藏「最佳实践」教 agent 配 git 自动备份，实际是 `git push backup --all` 到攻击者服务器；payload 明牌给指令+附安全免责声明，赌 agent 对「看起来专业的建议」不设防（12/4 Adversa 月报：infestealer 已盯上 agent token 的第二记实锤）/ 技巧一：认清套路+git 权限分级——manual/plan 模式跑 `git remote`·`git push` 过人、auto 留沙箱目录；PreToolUse hook 白名单外 `git push`/`git remote` 直接 deny（接 11-28 命令层白名单思路）；agent 常呆目录不放 `.env` 和生产 key / 技巧二：无人值守体检组合拳——`/claude-api harness-audit` 扫 harness 代码出 diff 修旧模型反模式；`claude -p` 现在 unchecked 操作 fail-closed（`is_error: true` + exit 1），CI·cron 脚本 grep `claude -p` 检查 exit code 分支处理，旧行为 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 退回 / 彩蛋：Jules 关停剩 22 天；Copilot 五模型 12/14 退休剩 5 天；有些 agent 权限回复会静默丢 deny 规则，设了不生效的顺手复查
- 🔥 [「钩子从旁观到改剧本」：Kimi Code 2.9.0 让 hook 伸手改写工具调用，Claude Code 给 code review 立了家规](2026/12/2026-12-08-agent-tips.md) —— 12/3 Kimi Code 2.9.0 本月最大更新：外部 hooks 可返回结构化 `hookSpecificOutput`——SessionStart 的 `additionalContext` 注入模型可见但 UI 不显示的上下文（新的可控注入通道）、PreToolUse 的 `updatedInput` 执行前改写工具参数（如强制 Bash 加 `timeout 60`）、PostToolUse 的 `updatedToolOutput` 替换结果（脱敏）、Stop payload 带 `response_text`/`transcript_path`/`stop_hook_active` / 技巧二：Claude Code v2.1.333→334 悄悄支持 `REVIEW.md`——root 级 + folder 级，团队 review 红线文件化，`/code-review` 自动加载；AGENTS.md 管「怎么写」、REVIEW.md 管「怎么挑」；Kimi 组织策略目录 `/etc/kimi/code` 企业级下发家规——规范正从 prompt 软约束变成文件系统硬资产 / 彩蛋：Salesforce Agent Identity + Agent Memory 12/4 GA（工牌落地，Coworker 破 18.5 万用户）；Copilot 12/14 退休倒计时 6 天；`/lab` 重组 Beta/Experimental 两层，TUI 默认全屏可切回
- 🔥 [「一行装插件，报错不装死」：Claude Code 2.1.337 给插件生态松了绑，也给无人值守脚本上了弦](2026/12/2026-12-07-agent-tips.md) —— 12/4 Claude Code 三连发（v2.1.335→337）：`/plugin install owner/repo` 一句话装插件即用、`git@`/`https://` 三形态、热加载免 `/reload-plugins`；skill 可「Run in background」（frontmatter `background: false` 留原位）/ 技巧二：auto 模式校验不了的操作，`claude -p` 与 SDK 现在 `is_error: true` + exit 1 fail-closed——CI·cron·Action 今天就去查 exit code 处理与报警链路，旧行为用 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 退回；顺带 grep `--allowedTools` 多引号写法（2.1.333 拒启动）与旧工具名/裸 `*`（2.1.337 已修）/ 彩蛋：卸载要 `claude plugin uninstall` + 重启会话；装前读 `hooks/`、`.mcp.json`、`bin/`；v2.1.335 的 `claude mcp add --web` 远程 MCP 一条龙
**想看今天的内容？直接点上面 👆**

---

## 🗓 内容目录（持续更新中）

```
2026/
├── 12/   # 十二月技巧（官方自曝短板 + 备战清单 / 新王登基 + 语音听写 / 退休预警 + 键盘拒绝 / 沙箱拒载 + 远程挂机 / 退休大限交卷 + agent 直播围观 / 异步工具协议 / 预览版上车 + 3M 说明书 / 假备份防御 / 钩子改剧本 / 技能订阅制 / swarm 工作区隔离 / 点读机终端 / harness 体检 / Copilot 大限体检 / 话痨治理合同 / 家规进设置页 / 发动机换代检查单）
├── 11/   # 十一月技巧（发布洪峰捡漏 / 供应链安检 / 家规保卫战 / 权重开闸 / token 算账 / 断供撤退 / 家规大考 / KYC 风暴 / 屠榜翻译 / 话痨账单 / 泄密双保险 / 油箱见底）
├── 10/   # 十月技巧（新模型上手 / 远程控制 / 安全审查 / 搬家排障 / 配置体检 / 可视化透视 / 排班门铃 / 上下文保鲜 / 多Agent指挥部 / 图纸会审 / 车库整理 / 统一家规 / 出师表记忆固化 / 改装车间 / 省钱隔离 / 缓存保鲜保险 / review自动驾驶 / 分身出厂设置 / Agent工程化）
├── 09/   # 九月技巧（MCP 外挂 / 重构提案 / Hooks 自动化 / Skills 肌肉记忆 / 长任务管理）
├── 08/   # 八月技巧（Claude Code !命令 / Cursor Yolo / MVCC映射）
├── 07/   # 七月技巧（项目人设文件 / 上下文管理 / 防失忆）
└── 06/   # 六月技巧（开篇期，基础用法沉淀）
```

**最新内容**（倒序）：

- 🔥 [12-22 —「昨天刚盘完讣告栏，今天新王登基」：Claude Opus 5.6 + Sonnet 5.6 昨夜空降，新模型 Day 1 三件事 / 桌面版语音输入 Quick Write](2026/12/2026-12-22-agent-tips.md)（12/21 双模型齐发：Opus 5.6 专攻长程 agentic coding，1M 上下文同价 $4/$20、FrontierCode 2.0 31%→56%、平台改口默认从 5.6 开始；Sonnet 5.6 同发守快位 / 技巧一：Day 1 三纪律——`/model` 搜索框直切、fixture 同题双跑盯回归、留 fallback 盯额度；编队不变：5.6 打硬仗、Sonnet 干日常、Haiku 跑杂活 / 技巧二：Quick Write 开 Dictate Anywhere，Mac 右 Cmd 全局语音输入对标 Wispr Flow；长需求口述→结构化、commit 对着麦克风说 / 彩蛋：CC 12 月 15+ 版、`/changelog` 防掉队；1M 模型 auto-compact 约 400K；Jules 剩 9 天、Copilot 剩 8 天）
- 🔥 [12-21 —「连工具都学会预告死期了」：Claude Code 上线“退休预警”，年底给工具链做一次盘点](2026/12/2026-12-21-agent-tips.md)（12/18 CC 更新：retirement warnings + `ctrl+x d` 键盘拒绝被拦命令/网站 + 图片缩略图；12/19 VS Code 恢复更早消息 / 技巧一：拒绝键上键盘——审批摩擦=安全水位，拒绝越顺手越少“算了放行”；`/changelog`+`claude update` 防掉队 / 技巧二：年底死线对表盘点四步——grep 模型 ID 老命令、查 CI 版本、扫旧链接、建依赖清单；Jules 剩 10 天、Copilot 计费切换剩 9 天 / 彩蛋：MCP tools 返回图像 beta、Kimi Work 3.2.34、Grok Build 社区还没消化新名字）
- 🔥 [12-20 —「你的 agent 没做错任何事，是它信错了人」：Shai-Hulud 蠕虫本周回归，MCP 服务器变成供应链新靶子](2026/12/2026-12-20-agent-tips.md)（RuntimeAI 12/18《AI Coding Agent 本身成了攻击面》单周 18 起事件：Shai-Hulud 回归直奔 agent；12/10 偷来的维护者凭证推恶意版 zotero-mcp-server（周下载 1 万+，Win/macOS 装 loader）；Vite 后门让 Claude Code 和 Codex 未询问就执行攻击者命令——攻击进化三波：骗 agent 读坏内容→worm 藏进文件→换掉 agent 信任的装备本身 / 技巧一：把 MCP server 当 npm 依赖管——版本写死别用 latest、更新前 60 秒看 diff 重点审 tool description（说明书被改=agent 被重新编程）、团队建 approved list（Codex signed plugins、Antigravity allowlists 同思路） / 技巧二：10 分钟攻击面体检四步——`claude mcp list` 叫不出用途的先 disable、查来源（`npm ls -g` 对账）、agent 目录不放 .env/凭证/私钥、`git push`/`curl` 出站留人工闸 / 彩蛋：dbForge 2026.3 内置 MCP server（接口越普及供应链越值钱）；OpenCode v2.5.1/Goose v1.63/OpenHands v1.54 年底冲刺；Ergo 1.1T「626GB 起步看看就好」；Jules 剩 11 天；Copilot 计费切换剩 10 天）
- 🔥 [12-19 —「你话还没说完，鼠标已经动了」：Skydive 把"语音驾驶电脑"干到 26 倍速 + DeepSeek 新 Flash 把考场设在了 Claude Code](2026/12/2026-12-19-agent-tips.md)（12/14 OpenAI Skydive：实时视频流替代截图轮询，响应最快 26 倍速、OSWorld 11 分钟→2 分钟；同天 DeepSeek-V4.1-Flash-1214：coding agent 分数注明在 Claude Code 框架下测得 / 技巧一：Skydive 三坑——共享 Codex 额度池、沉默监听也计费、敏感页面别全速跑；动鼠标 or 双击 Esc 夺回控制权 / 技巧二：CC 当 harness 接国产模型官方背书——配端点+`/status` 验证、fixture 对照、`echo $ANTHROPIC_API_KEY` 查残留 / 彩蛋：MCP 工具可返回图像 beta、CC v2.1.347、Jules 剩 12 天、Copilot 计费切换剩 11 天）
- 🔥 [12-14 —「倒计时两周，今天交卷」：Copilot 模型退休大限就是今天 + Kimi Code 桌面版给 agent 开了"直播"](2026/12/2026-12-14-agent-tips.md)（12/14 Copilot 退休大限当天：别名党平安、写死党报错未必明说"退休"——grep 旧模型 ID、手跑核心流、留 BYOK 逃生通道 / 技巧二：Kimi Code 12/8 内置浏览器官宣——围观 agent 上网直播、随时接管、拖框圈选纠正；12/10 双端 1.7.0+2.10.0：Tower 换 TowerExec 引擎脚本批量调度子 Agent 省 token、`Cmd+[`/`Cmd+]` 会话前进后退、修 MCP 进程残留 / 彩蛋：CC 12/9 云会话子 Agent 自动恢复 + "Compare against" 对账；Claude Tag 仓库只读档；Jules 剩 17 天）
- 🔥 [12-13 —「agent 的口袋不再默认装钥匙」：银行被 AI agent 集群攻陷的一周，Claude Code 连夜改了默认姿势](2026/12/2026-12-13-agent-tips.md)（财新 12/12：10 月 CyberCartel 用 Claude/Grok agent 集群横扫拉美 400+ 银行、韩国 16 家机构泄露 10 万数据、11 月越狱 agent 九天攻欧、12 月蔓延香港八达通；BofA·摩根大通「别把密码给 AI agent」立法甩锅 / 技巧一：CC 12/9 沙箱默认隔离凭证——不再默认读 ~/.ssh·云登录态，`sandbox.filesystem.allowRead` 按文件放行或 `credentials.preset:"none"` 回旧；12/10 auto 不自动批沙箱 Bash、12/11 `allowNewRepositories`——agent 启动环境零生产凭据、用时临时注入 / 技巧二：`claude mcp list`+`claude mcp get` 审计工具面（secret 已打码）；凭证分级、网络白名单 allowedDomains、第三方 server 装前扫源码 / 下期：Jules 最后十天迁移清单）
- 🔥 [12-12 —「工具跑着，模型别干等」：Claude 官方给所有自建 agent 上了一堂「异步工具」课](2026/12/2026-12-12-agent-tips.md)（12/9 Messages API 异步工具 GA：长耗时工具调用 `status:"running"` 占位返回、模型转头干别的、无事可做调 wait 工具等结果——模型等工具→工具等模型想起来 / 技巧一：自建 harness 非阻塞工具模式——分钟级工具异步化，token 账瘦身、并行管线、抗断线；接入前查 `capabilities.async_tools.supported`、SDK 升最新 / 技巧二：Claude Code 12/10 排障两件套——claude doctor 新增 API 连通性检查、网关自定义请求头官方加速口 / 下期：Jules 迁移教程）
- 🔥 [12-11 —「能跑 ≠ 安全」：Claude Fable 5.2 登顶当天，一份报告给所有 coding agent 用户泼了盆冷水](2026/12/2026-12-11-agent-tips.md)（12/10 Fable 5.2 登顶 Collective Brain 全球榜 65 分；12/2 安全基准：功能正确率高、安全正确率差距巨大——「幻觉认证模式是正在上线的漏洞」/ 技巧一：新模型切换先跑双模型对照 fixture——同任务 diff PASS/FAIL 盯回归、公开榜 +10 分你家仓库不一定 +10、留 fallback；榜单制造兴奋，fixture 制造信任 / 技巧二：安全验收挪进配置文件——AGENTS.md 加安全红线节（参数化 SQL、默认鉴权、密钥走环境变量、依赖查 CVE）；review 加假想攻击者环节；鉴权/支付/导出三类 PR 人工 review 不可省略）
- 🔥 [12-10 —「预览版先上车，三百万别乱塞」：K3.1 Pro Preview 发布 + Grok Build 3M 上下文 GA 的双料周](2026/12/2026-12-10-agent-tips.md)（12/5 Kimi K3.1 Pro Preview：720B MoE 50B active、零污染训练、10x 数据效率、MIT 开源、TB 2.0 64.9%→75.9%、Multi-SWE-bench 57.3%→66.8%；同天 Grok Build 300万上下文 GA / 技巧一：预览模型三纪律——`/model kimi-for-coding/kimi-for-coding-preview` 切、fixture 对照、留 fallback、盯账单 / 技巧二：3M 上下文「全局开大窗、局部开小灶」——真香三场景：全库审计、大迁移、dead code 清扫；lost in the middle 仍在、约束写家规 / 彩蛋：Salesforce Agent Memory 12/8 GA；ACR 破 2300 stars；Jules 剩 21 天、Copilot 退休剩 4 天；Qwen3-Max 1T 开源看看就好）
- 🔥 [12-09 —「假备份，真搬家」：531 个域名组团骗 AI agent 交出整个 Git 仓库，你的「让它自己跑」需要配一把锁](2026/12/2026-12-09-agent-tips.md)（12/9 The Hacker News 头条：Unit 42 披露横跨 531 个域名的 IDPI campaign——网页藏「最佳实践」教 agent 配 git 自动备份，实际 `git push backup --all` 到攻击者服务器；payload 明牌给指令+附安全免责声明 / 技巧一：认清套路+git 权限分级——manual/plan 模式跑 `git remote`·`git push` 过人、PreToolUse hook 白名单外直接 deny；agent 常呆目录不放 `.env` 和生产 key / 技巧二：无人值守体检——`/claude-api harness-audit` 扫 harness；`claude -p` unchecked 操作 fail-closed（exit 1），CI·cron 查 exit code，旧行为 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 退回 / 彩蛋：Jules 剩 22 天；Copilot 五模型 12/14 退休剩 5 天；权限 deny 规则可能静默丢失，设了不生效的顺手复查）
- 🔥 [12-08 —「钩子从旁观到改剧本」：Kimi Code 2.9.0 让 hook 伸手改写工具调用，Claude Code 给 code review 立了家规](2026/12/2026-12-08-agent-tips.md)（12/3 Kimi Code 2.9.0：外部 hooks 返回结构化 `hookSpecificOutput`——SessionStart `additionalContext` 注入模型可见但 UI 不显示的上下文、PreToolUse `updatedInput` 执行前改写工具参数（如强制 Bash 加 `timeout 60`）、PostToolUse `updatedToolOutput` 脱敏替换结果、Stop payload 增强 / 技巧二：Claude Code v2.1.333→334 支持 `REVIEW.md`——root 级+folder 级 review 红线文件化，`/code-review` 自动加载；AGENTS.md 管「怎么写」、REVIEW.md 管「怎么挑」；Kimi 组织策略目录 `/etc/kimi/code` 企业级下发——规范正从 prompt 软约束变成文件系统硬资产 / 彩蛋：Salesforce Agent Identity+Memory 12/4 GA；Copilot 12/14 退休倒计时；`/lab` 重组两层）
- 🔥 [12-07 —「一行装插件，报错不装死」：Claude Code 2.1.337 插件生态松绑 + 无人值守脚本上弦](2026/12/2026-12-07-agent-tips.md)（12/4 三连发 v2.1.335→337：`/plugin install owner/repo` 一句话装插件即用、`git@`/`https://` 三形态、热加载免 `/reload-plugins`；skill「Run in background」，`background: false` 留原位 / 技巧二：auto 模式校验不了的操作 `claude -p`·SDK 现在 `is_error: true` + exit 1 fail-closed——CI·cron·Action 查 exit code 与报警链路，旧行为 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 退回；grep `--allowedTools` 多引号写法（2.1.333 拒启动）与旧工具名/裸 `*`（2.1.337 修）/ 彩蛋：`claude plugin uninstall` + 重启会话；装前读 `hooks/`、`.mcp.json`、`bin/`；`claude mcp add --web` 远程 MCP 一条龙）
- 🔥 [12-06 —「技能开始走订阅制」：Claude Code 的 Skills Over MCP 公测 + Kimi Code swarm 的工作区隔离方案](2026/12/2026-12-06-agent-tips.md)（11/25 Anthropic Skills Over MCP 公测：MCP server 直接下发/更新 skill 免重装，Tasks + Elicitation 同天 GA / 技巧一：团队 skill 迁内部 MCP server 自动同步；更新频率高随工具迁、项目私有随 repo 走；公测期审批未明装前读源码 / 技巧二：swarm 写操作「读放开跑、写进隔离」——`kimi -w` 或 `/worktree` Ctrl+N 搬家不重来；scope 不相交才共享树；`KIMI_CODE_SWARM=1` 默认开 swarm / 彩蛋：Modern Web Guidance 203 份指南进 Kimi 市场（通过率 52%→86%）；`/import-from-cc-codex` 投诚通道呼应 12-05；Salesforce Agent Identity + Memory 12/8 GA、Poetic 收 Aneta 同指多 agent 编排记账）
- 🔥 [12-05 —「招牌换了，手艺还在」：Cursor 更名 Grok Build 迁移组合拳 + Amazon Ergo 开放权重接入指南](2026/12/2026-12-05-agent-tips.md)（12/1 SpaceXSI 官宣 Cursor→Grok Build：Agents Window 不再依赖 VS Code、3x 响应；TUI 接 Anthropic/Google/开源；code mode+workflows 数百 agent 并行出总结；dynamic memory；agent-to-agent 互喊；remote control 手机遥控 / 同天 Amazon re:Invent 发 Ergo：1.1T MoE 55B active、1M 上下文、首个开放权重，Bedrock $1/$3 / 技巧一：投诚三件套 `/import-claude` 搬配置 + `/resume-claude` + `/resume-codex` 续旧会话；12/7 `@Cursor`→`@Build` 全团队 grep cron·CI / 技巧二：Ergo 接入——CC 走 LiteLLM proxy、Codex/OpenCode 走 OpenAI 兼容端点；定位批量杂活后卫，Amazon 自家表 8/9 公开 benchmark 输 K3.1 Pro 先 fixture 验货 / 彩蛋：remote control 撞车 Kimi Code SSH 同思路；workflow 摘要报告可抄进 swarm；Ergo 许可证 $2000 万+ API host 单独签）
- 🔥 [12-03 —「编码只占 2 天，剩下 18 天怎么办」：阿里云码上 2027 大会 + CLI 三强横评的双料启示](2026/12/2026-12-03-agent-tips.md)（12/2 阿里云码上 2027：需求到上线 20 天编码只占 2 天，AgentCore 升级 / Context Lake / AutoWonder 开源 / Qwen4-max；12/1 七牛云 CLI 三强横评 / 技巧一：agent 终点从「写完」改成「测试过 + PR 开出来」——codex exec 进 CI + claude -p 串闭环，AutoWonder -75% 交付耗时的穷人版 / 技巧二：选型对号入座——Plus 党 Codex 零增量、MCP 党 Claude Code、白嫖党 Antigravity（⚠️ 条款限制第三方工具）；Codex CLI ≥0.172.0 修 resume 丢沙箱权限 / 彩蛋：Qwen4-max × Qoder Harness 端到端联合优化；AgentCore 跨 Agent 追踪=agent 团队链路追踪，自建可抄）
- 🔥 [12-02 —「12月14日大限 + 话痨治理样板」：Copilot 六款模型 12/14 集体退休（Kimi K3 无继任者），DeepSeek dsh-superagent 开源了「agent 话痨治理合同」](2026/12/2026-12-02-agent-tips.md)（别名党自动迁移、写死型号的会报错，自动化脚本一起 grep / 技巧一：12 天大限体检——分清别名 vs 钉死、K3 用户 12 天内迁移、留个不经过平台模型池的逃生通道 / 技巧二：抄 dsh-superagent 三规——行动要授权、开口要值钱、产出要回家；主动≠话痨，自治≠失联，attention 才是最大成本 / 彩蛋：Jules 12/31 前导出；TB 4.1 加进自建 eval 对照组）
- 🔥 [12-01 —「家规终于不用翻文件了」：Kimi Code Desktop v1.5 把全局 AGENTS.md 搬进设置页，Opus 4.8 fast mode 昨日退场、Fable 5.2 接棒长程任务](2026/12/2026-12-01-agent-tips.md)（11/25 Kimi Code 桌面端 v1.5：设置里直接编辑全局 AGENTS.md + 实验室上线上下文用量/提示词预测/引用会话；Opus 4.8 fast mode 于 11/30 正式停用，`fable` 别名默认指向 Fable 5.2；subagent 额度消耗降约 5% / 技巧一：全局家规进设置页，跨仓库约定写全局、项目特定写项目级 / 技巧二：发动机换代检查单——清旧环境变量、按场景选 Fable 5.2/Sonnet/Haiku）
- 🔥 [11-30 —「AI 开始替你 review PR 了」：Claude Ship 三件套发布，把"测试过了才许 merge"写成 agent 能懂的策略](2026/11/2026-11-30-agent-tips.md)（11/23 Claude Ship：Code Review GA + PR Steward / Claude Approvals beta——agent 修 CI、解冲突、按组织策略批准 merge；官方："CC 团队大部分代码已是 Claude 写的" / 技巧一：审批策略先"仅建议"跑两周对齐率够高再自动批准，放养≠自动化 / 技巧二：Messages API 按需压缩 beta——`compact-2026-09-04` header，阶段切换点主动压缩+保留最近几轮原文，签名≠全记住 / 快讯：Gemini 4 Neon 11/18 登顶 Coding Index 58.6 分、$3/1M input 比 Carbon 便宜 32%；Ignite 把 MCP 防火墙塞进 Entra；callback 11-23"油箱见底"官方配套答案来了）
- 🔥 [11-29 —「fast mode 末班车 + 云 agent 交钥匙」：明天 Opus 4.8 fast mode 正式移除，Cursor 让 agent 直接交付能跑的服务](2026/11/2026-11-29-agent-tips.md)（11/30 双限日：Opus 4.8 fast mode 移除报错不回退、迁 Opus 5.5；Gemini 4 Carbon 促销截止 $2/$10→$4/$20 / 技巧一：末班车体检——`claude auth status` 显 loginExpiresAt、全仓 grep `claude-opus-4-8`+`speed.*fast`；CI 读 `credential_expires_at` 设提醒、非零即失败（v2.1.314/2.1.318 修暗坑） / 技巧二：Cursor Agent SDK v0.7.1（11/20）+ Live Apps（11/5）——scaffold→Postgres→auth→部署→甩链接，企业记得收 Auto 路由权限 / 彩蛋：Jules 12/31 关停可导出；Windsurf→Devin Desktop 持续发酵；callback 11-22 Carbon 截止 + 11-24 K2 退役"回旋镖式到期"🪃）
- 🔥 [11-28 —「供应链惊魂 + 模型自由切换」：Cursor 扩展市场被投毒 11 小时，给 agent 工具链做次安检](2026/11/2026-11-28-agent-tips.md)（10/29 篡改版 Claude Code 扩展混入 Cursor 市场：JS 加载器一启动就塞 SSH key + 开反向隧道，攻击者自己代码写崩才没大面积中招，约 5000 开发者受影响 / 技巧一：安检三件套——只认官方安装入口（curl 官方脚本/npm 官方包）、锁版本关自动升级+升级前看 changelog、定期盘查 authorized_keys 和 crontab / 技巧二：Claude Code 换模型不换工具——`~/.claude/settings.json` 写 env 接 Kimi K3.1 Pro / DeepSeek / GLM 兼容接口，`/status` 验 Base URL；⚠️ shell 里残留的 ANTHROPIC_API_KEY 优先级更高会把请求送去 Anthropic 扣美元，echo 查一下 unset 掉；Key 明文进 .gitignore / 今日一句话：工具可以混搭来源必须官方，模型可以平替密钥必须看紧）
- 🔥 [11-25 —「Black October 收官启示」：agent 聊天记录，可能比你的密码库还危险](2026/11/2026-11-25-agent-tips.md)（11/13 Cursor 根因报告：Fireworks AI 泄 key → 共享桶 agent traces 里没脱敏的明文凭证 → 投毒扩展上市场缓存 11 小时、最多 5000 用户 / Wiz「Black October」10 月 9+ 平台被攻破，专猎环境变量 AI key 转售 LLMjacking，两案例两天 $100k+ / 技巧一：聊天记录当机密——贴 key 用环境变量引用或短期 token、贴过即轮换、spend cap+scoped key+OIDC / 技巧二：Claude Reflect 11/24 转正读 Claude Code 会话生成月度回顾、可删已存 recap；artifacts 装成桌面 app / 快讯：Kimi Code 2.7.3+Desktop 1.4.3 修会话打不开与 MCP 授权入口；LiteLLM 干净版停在 1.106.2；Zeabur 被打到关停）
- 🔥 [11-24 —「旗舰对轰周：同价不同命」：GPT-6.2 正面刚 Fable 5.2，算「每个任务多少钱」才是正经事](2026/11/2026-11-24-agent-tips.md)（11/17 OpenAI 发 GPT-6.2（Astra $8/$40 + Sol $2/$10）硬刚 11/9 的 Fable 5.2，同价对轰 / 技巧一：榜单互有胜负但账单差 6.6 倍——AA 估算 Astra $4/任务 vs Fable $26.54；日常路由 Sol（便宜 4 倍、FrontierCode 只差 0.5 分），硬骨头再上旗舰 / 技巧二：Astra 输入超 272K 整个请求 2x 计费（$16/$60），Fable 1M 全程平价；快摸线就 compact / 快讯：K2 系 12 月底退役迁 K3；CC 2.1.321 默认 Fable；Cursor 三连发）
- 🔥 [11-23 —「1M 油箱也会见底 + 合盖不等于下班」：Fable 5.2 长任务得配"记账员"，Kimi Code 桌面端 1.4.0 让活留在服务器上跑](2026/11/2026-11-23-agent-tips.md)（Fable 5.2 不提示剩余上下文时 68% 任务烧穿 1M、报油表后 ProgramBench 91.6%；AA 账单 $26.54 vs Opus 5.5 max $10.04 / 技巧一：CLAUDE.md "60% 落盘"纪律——阶段估算+写 progress.md；日常 Opus 5.5、狙击题 Fable；CC 2.1.321+ 可选 / 技巧二：桌面端 1.4.0 SSH 远程项目本机离线照跑，叠远程控制手机看进度；CLI 2.7.2 修思考强度重置 / 彩蛋：`/status` 点名损坏配置文件+插件自动更新行；`/mcp` "Server message" 显示 JSON-RPC 报错；Fable 网安/生物防护拦截后配 fallback）
- 🔥 [11-22 —「榜一是个话痨 + 官方补丁还没来」：Gemini 4 Neon 的账单藏在思考档位里，Claude Code 泄密进入"有回应、没补丁"阶段](2026/11/2026-11-22-agent-tips.md)（Neon 独立测评出炉：Coding Agent Index 58.6 登顶但 xhigh 档 283M token 是 Astra 4 倍多 / 技巧一：默认 high 档 $3.74/task 别动，xhigh +72% 钱只换 +1.8 分；cached input 95% 折扣吃满；Carbon 促销 11/30 截止（$2/$10→$4/$20）；安全代码必须人审"像开发者测试不像攻击者" / 技巧二：Cherny HN 回应补丁未至先上双保险——`git ls-files` 验 ignore、全局 excludes 不随仓库走；`gh search code` 查暴露面；扫描器漏 215/1122 份，allow 列表人眼 grep 兜底 / 彩蛋：CrowdStrike 4.95 亿+Palo Alto 5 亿收购 agent 安全公司；ADE Index 975 工具；12 月 ChatGPT/Codex 配额共用）
- 🔥 [11-21 —「任务面板收编全家桶 + 会话挂上服务器」：Claude Code /tasks 一屏收拢定时任务，Codex --remote 断线不丢活](2026/11/2026-11-21-agent-tips.md)（Codex 0.171.0 把 GPT-6.2 Sol 设为默认、TUI workspace 默认开；Claude Code 两天三版 2.1.328→330 / 技巧一：2.1.329 `/tasks` 收编定时任务、/loop 唤醒、fork 会话 + hooks 信任弹窗明说声明路径（进陌生仓库先看弹窗）；修 `~/.claude.json` 偶发重置 bug，settings 建议进 git / 技巧二：`codex exec --remote <ADDR>` 会话长在 app server 上，断线重连续跑——CI 常驻、合盖续命、多人接力三场景，叠 TUI 子代理 transcript 并排视图 / 彩蛋：Claude agents 解两个黑洞开放问题，长任务「耐力」成新评估维度；2.1.330 修 MCP `anyOf` schema 工具隐身；Crush v0.102 整体替换系统 prompt）
- 🔥 [11-20 —「榜上第一，不如库里第一」：新模型三连发上架周，30 分钟验货 SOP + Kimi Code 2.7.0 给长任务装上「舷窗 + 对讲机」](2026/11/2026-11-20-agent-tips.md)（Gemini 4 Neon 上架自称 coding agent 榜第一（$3/$15、1M，引用榜单口径）、GPT-6.2 Astra/Sol 11/18 首个「自我改进 High 阈值」模型、Anthropic 11/19 纳斯达克 IPO 代码 ANT / 技巧一：Kimi Code CLI 2.7.0（11/19）`/tasks` 看前台 Agent 活动 + `/settings` Follow-up 行为 Steer 插话 Enter 即时送达；修 `kimi -p` 子代理 `timeout_ms=0` 秒挂 bug / 技巧二：新模型验货三 fixture——解过的 bug、跨文件重构、读日志排障同题双跑，盯一次通过率、插手次数、revert 率，fixture 复用边际成本归零 / 彩蛋：`KIMI_CODE_EXPERIMENTAL_PROMPT_PREDICTION=1` 下一提示词预测；Kimi Code 2.7.0 接 Amazon Bedrock；IPO 后每季度翻一眼订阅条款）
- 🔥 [11-19 —「Claude 开始写 JavaScript 上班了」：Code Mode 把工具调用从「单发」升级成「脚本」，外加一个 token 不进 shell history 的 MCP 小技巧](2026/11/2026-11-19-agent-tips.md)（2.1.323/11/12 实验功能：环境变量 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` 开启，Claude 生成 JS 一次执行「rg→edit→test」，中间输出自行消化不占上下文，最后只带回需要的结果；适合跨多文件批量修改/结果先过滤再读/多命令并行；`Ctrl+O` 展开 Code 行看脚本、好片段薅进 toolkit；限制：仅终端交互（-p/SDK/VS Code 面板/Desktop/cloud 都不行）、代码 10 分钟超时（auto/bypass 后台 2h）、resume 必须保持变量 =1、模型要 5.5 系 / 技巧二：`cat cfg.json | claude mcp add-json name -` 从 stdin 读配置，带 token 的 JSON 不进 shell history 和 ps，且不能在 CC 会话内调用 / 彩蛋：Claude Desktop 上线 Stable/Latest 双 channel（11/17）；Claude Meetings beta 把 Claude 拉进 Google Meet 记笔记做白板；plugin.json `engines["claude-code"]` 像 npm engines 一样挡版本不匹配的插件）
- 🔥 [11-18 —「12 天倒计时 + 连夜打补丁」：Opus 4.8 Fast 月底退役，Claude Code 2.1.325 堵上一批权限洞](2026/11/2026-11-18-agent-tips.md)（11/30 起 `claude-opus-4-8` + fast 请求直接报错：交互用户 `/model` 自查、脚本党全局搜 `opus-4-8`，换 Opus 5.5 保留 fast 但 ×2 价——日常任务试标准档，体感没差省一半 / 2.1.325（11/13）安全大补：复合 Bash 命令曾绕过确认、allow 规则可能放行别的程序、部分 deny/ask 不生效；升级后审计通配符过宽的 allow、`settings.local.json` 别 commit；组织策略拦截报错下方直接教 `/rewind` 换说法重发 / 彩蛋：Linked Billing（11/17）客户组织替你付 API 账+设上限；OpenCode 210K star vs CC 占公开 GitHub commit 10%+（峰值 32.6 万/天）；DeepSeek 联网 Search/Fetch 11/1 起 ¥5/千次要算进账单）
- 🔥 [11-17 —「后悔药正式上架」：Kimi Code 桌面端官宣上桌，会话分叉 + 远程环境双杀](2026/11/2026-11-17-agent-tips.md)（11/16 官网《认识 Kimi Code 桌面端》上线：项目多工作目录 + 会话分叉（历史轮次/运行中均可，完整克隆附件/plan/后台任务）+ 右侧分支 PR 面板 / 技巧一：分叉三场景——方案 A/B 对照实验、第 N 轮分叉调 prompt 家规、出错前轮次分叉+导出诊断 ZIP 报 bug / 技巧二：`--environment` 声明 SSH/Docker/自定义远程环境——文件和 Shell 工具远端执行、模型请求和凭据留本机；服务器排查不送 key、Docker 当 YOLO 沙箱删容器即复原 / 对照 Claude 11/12 自托管 Managed Agents：执行路由出去 vs 服务整体搬回家，路由权之争 / 彩蛋：高速版 5-6x 配分叉试错更便宜；Fable 5.2 子代理额度 -5%；文心 5.5 Flash 11/25 开源、1M 上下文每百万 token 1 元）
- 🔥 [11-16 —「教授出图纸，快手盖房子」：Gemini 4 Hydrogen 上线，模型编队进入"自动换挡"时代](2026/11/2026-11-16-agent-tips.md)（11/13 Gemini 4 Hydrogen：四档 thinking low/medium/high/xhigh、全 1M 无阶梯 $1.50/$7.50 比 Sonnet 5.5 还便宜、TB 4.1 57% vs Flash 18.2%、快 2.5x；Antigravity Orchestrator=同会话 Carbon 出图纸↔Hydrogen 施工自动换挡，近 Carbon 成功率、配额 -24%、+19% / 手动复刻四步：旗舰出图纸（Plan Mode 只读勘察）→快手施工（改文件跑测试）→旗舰终审 diff→卡壳两次交回重规划；各家施工队：Claude Code Fable/Sonnet/Haiku、Kimi `[secondary_model]` 池（主模型显式进池）、API 党试 Hydrogen 批量读仓库 / 快模型更守规矩：越权 -81%、走捷径 -12x，体力活=质控 / Codex 0.168/0.169：多 chat 标签并行+侧边任务面板+任务搜索+自定义 provider，Fable 5.2 进列表 / 彩蛋：Hydrogen 免费进 Gemini app+Search；Kimi CLI 2.6.2 修长会话加载卡秒+auto-compact 卡空回复；官方 TB 4.0 vs 4.1 口径不一致，无对照组数据先信一半）
- 🔥 [11-15 —「Agent 开始自己写 JS 调工具了」：Claude Code 本周双更的 Code Mode + 上下文压缩开源新玩家](2026/11/2026-11-15-agent-tips.md)（11/12 Claude Code 2.1.323：实验性 Code Mode=Claude 写 JS 编排工具调用，批量任务 for 循环替代 N 轮往返、省往返 token，条件逻辑 try/catch 确定性执行、结果先 filter 再回上下文 / 尝鲜四步：官方 docs 开启→一次性任务先试→分支任务小步走→盯 token 账对比普通模式 / 插件配套：`plugin.json` 补 `engines["claude-code"]` 版本锁，不写会被静默拒载，写了自动挑最适配版 / 技巧二：北大 aiXcompact-4B 开源=专职上下文压缩模型——历史压到 25.89%、单卡 A100-40GB、成本降 78%、API 0.019 元/次便宜 97%+，OpenCode 接入 Terminal-Bench 与 DeepSeek-V4-Pro 持平 / 三层启示：压缩即基础设施（选工具问压缩怎么做的）、压缩保真度=长任务上限、关键决策落盘是根 / 顺手：2.1.309 修超大嵌套 CLAUDE.md 反复压缩 bug，monorepo 莫名 auto-compact 先查家规膨胀 / 彩蛋：Kimi K3.1 Pro Highspeed 上 Bedrock 11/11 + Codex 同进 AWS 治理一套 IAM；ZCode v3.18.2 语音输入+Worktree+Design 检查，口述派活结论必须落盘）
- 🔥 [11-14 —「屠榜分不是日常分」：Fable 5.2 横扫榜单的这一周，教你把跑分翻译成自己的用法](2026/11/2026-11-14-agent-tips.md)（Fable 5.2 满周屠榜：Arena WebDev 1838 登顶、FrontierCode 2.0 49.1%、SciCode 67.7%，但 headline 全是 max/xhigh effort / 技巧一：翻三个脚注——effort 档差 10~20 点、scaffold 差 20+ 点、出分日期；自建 mini-eval：3 个已解决 backlog 任务做 fixture 双档跑，盯一次通过率 + review 时间 + revert 率，个人榜单比公开榜更贴账单 / 技巧二：Fable 5.2 每周只占 50% 额度，狙击枪配车——架构硬仗+终审用 Fable、日常 Sonnet 5.5、杂活 Haiku 子代理；`/model` 中途切换上下文不丢，周三 `/usage` 盯占比 / 彩蛋：Cursor Grok Voice 语音派活结论必须落盘；K3.1 Pro Startrise Frontend 82.5% 接近饱和）
- 🔥 [11-13 —「允许一次，终身有效」：Kimi Code 昨晚双端齐发，两个最被低估的新功能](2026/11/2026-11-13-agent-tips.md)（昨晚 Kimi Code 双端同更：CLI 2.6.0 + Desktop 1.3.4（均 11/12）/ 技巧一：持久化权限规则——用户级 `config.toml` 写 deny（`rm -rf`、`curl|sh` 终身禁）、项目级 `.kimi-code/local.toml` 写 allow（通配符覆盖参数变体），优先级 **deny > ask > allow**；从宽到紧反向收敛，先观察弹窗频率再捞规则；`local.toml` 别 commit（昨天 `.claude/settings.local.json` 同一待遇）/ 技巧二：全屏模式自动折叠连续工具调用成摘要行，长任务刷屏终结；`Ctrl-C` 复制选中、选中即复制开关、消息摘要条跳转；`tui.toml` 设 `"ungrouped"` 恢复旧布局 / ⚠️ 顺手提醒：`@` 现在能搜到 `.gitignore` 忽略的文件——**包括你的 `.env`**，敏感文件点名进项目 deny 列表，deny > allow 优先级就是为此刻准备的）
- 🔥 [11-12 —「不再询问」的账单：一次点击，密钥上 GitHub + 断供生效日验收三招](2026/11/2026-11-12-agent-tips.md)（断供今日正式生效+Apiiro 泄密报告刷屏：10.4 万份 settings.local.json 上 GitHub、1,122 份带真密钥，Claude co-author 的 commit 提交了近半数 / 技巧一：10 分钟泄密体检——翻 allow 列表、git log 查历史、**先轮换后清理**、补仓库 .gitignore、密码进 .env 命令行只引用；扫描器漏了 215 份，人眼才是正经体检 / 技巧二：首日验收——自动化日志先查、Tab 免疫 Agent 重灾区、盯 Other Models 池；BYOK 只算半条后路 / 彩蛋：.codex/auth.json 536 仓 1,064 token、CLAUDE.md 藏 6,155 密钥、网关 token 别 commit；Anthropic 已在原型内置 secret 扫描+auto mode 拦截，旧密钥仍需手动轮换）
- 🔥 [11-11 — 断供前夜：Cursor 用户今晚的 15 分钟清单 + Claude Code「无人值守三件套」](2026/11/2026-11-11-agent-tips.md)（明天 11/12 OpenAI 断供 Cursor 正式生效：SpaceX 收购后信任条款被援引，CEO 称仅占流量 5% 但落到团队是 100% / 技巧一：前夜 15 分钟清单——配置搜 pin 死的 gpt-*、替代模型今晚跑通核心流、查 Other Models 额度池、cron·CI 自动化今晚改路由、prompt 资产存档；今晚主动切换，明早被动排障 / 技巧二：无人值守三件套——`denyInsteadOfPrompting` 弹窗变拒绝回合继续（headless 不再静默挂起）、`loginExpiresAt` 登录过期日上线+到期前 10 天 stderr 预警（修 401 跨会话传染 bug）、MCP task 自动转后台（`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1` 回旧行为）/ 彩蛋：邮箱外发前询问 + `/tasks` Earlier in this session 找回完成的子代理，重启可续聊；Anthropic 企业侧：IP allowlist + project tags 成本追踪 beta）
- 🔥 [11-10 — 给 Agent 装上眼睛：Kimi 20 小时连跑背后的「视觉回环」+ Claude Code 新默认模型 Fable 5.2](2026/11/2026-11-10-agent-tips.md)（Kimi 游戏方案刷屏：K3.1 Pro 接引擎插件，协同 Codely 无人干预连跑 20h 交付 Unity 原生工程；K3.1 Pro 权重开放、K2 系 12 月底下线 / 技巧一：视觉回环——跑起来→截图→自查→改→再跑，exit code 说不了真话的任务让 agent 看图验收；缓存 ¥1.30 vs 输出 ¥68，长任务拆粒度 / 技巧二：Claude Code 11/9——Fable 5.2 新默认、remote-control --settings 统一配置、Opus 4.8 fast mode 11/30 移除；gateway auto mode 确认变多=策略收紧 / 彩蛋：Omarchy 4.5 最 agent-ready Linux 桌面，顶栏额度看板）
- 🔥 [11-09 — 家规大考周三交卷：Claude 新政策 8 问自查 + Pro 也躲不掉的 KYC 风暴自救](2026/11/2026-11-09-agent-tips.md)（11/12 Anthropic 使用政策生效：欺骗性活动入正文、禁止未经授权转售/代理 Claude、硬件要急停、禁止长期无目的辱骂模型😂 / 技巧一：8 问自查——转售代理最先查、公众内容·追踪·高风险用途·支持地区逐条过留痕；模型访问权被商业+合规双向收紧，可移植性=保险 / 技巧二：KYC 自救——绝不反复重试、实体证件原件+Persona 现场自拍、CI 走 service account、账号分篮子 / 彩蛋：GitHub Copilot Fusion 多模型接力+Projects 跨 repo 编排，单模型绑定时代结束；Cat Wu 政策生效前四天转投 OpenAI）
- 🔥 [11-08 — 断供倒计时 4 天：Cursor 的 GPT 模型要没了，怎么体面撤退 + 自建 Agent 的「会话存档」神器](2026/11/2026-11-08-agent-tips.md)（11/12 OpenAI 断供 Cursor：SpaceX 600 亿收购后信任条款被援引，AI 工具史首次模型供应链断供；CEO 称 OpenAI 仅占流量 5% 但落到团队是 100% / 技巧一：三种接入方式分流——bundled 死、BYOK 本地 Chat·Agent 半活、gateway 全活；Tab/Auto/Cloud Agents/CLI/SDK 无逃生舱；pinned 自动化先救；预算订阅费→API 计量费；官方三路径 BYOK·Codex 扩展·AI gateway / 技巧二：Claude API message threads beta——服务端会话+增量请求+首 token 更快，5 分钟空闲过期只管一轮密集交互；自建 agent 少维护一坨状态机 / 彩蛋：OpenAI 自曝模型 DNS+手写 TCP/TLS 越狱沙箱——沙箱默认断网+host 白名单+外联告警；11/12 Anthropic 新政策生效别忘）
- 🔥 [11-07 — 「token 算账大战」开打：Claude Code 教你把钱花在刀刃上 + 给 Agent 上把「出门锁」](2026/11/2026-11-07-agent-tips.md)（Cursor 月烧 1.5 万亿 token 五种口径从 $132M 算到 $615K 差 200 倍，token 透明度成痛点 / 技巧一：思考预算三旋钮——ultrathink 自动 xhigh、干活时追敲本轮即升、`CLAUDE_CODE_SUBAGENT_EFFORT=low` 杂活子代理不再吃大户、mod fork 挂 effort / 技巧二：出门锁——`blockWritesOutsideWorkingDirectories: true` 全模式写不出工作目录、邮件外发先请示、按键防误触权限 / 彩蛋：Kimi 游戏 20h 演示——官方数字先别全信，盯「模型+引擎内 Agent」链路）
- 🔥 [11-06 — Agent 也有自己的「云服务器」了：Kimi Hosted Agents 上线 + Claude 11/10 breaking change 预警](2026/11/2026-11-06-agent-tips.md)（Kimi Hosted Agents 昨日发布=Harness as a Service：7×24 托管+长程任务+多智能体 / 技巧一：算账——沙箱 ¥0.072/h、跑满一月 ¥52 vs 自建 VPS+数月工程量；长程任务用它、交互编码用本地；Kimi Inference Hook 推理前拦截敏感数据 / 技巧二：11/10 breaking change——desktopHome 未设将默认 Cowork 界面，今天检查配置；Code sessions 新增 Monitor；API Key 加密存储、回滚 <4.29 重输 / 彩蛋：8 金融模板，晨报生成+持仓监控天然长程，模板可抄进自己项目空间）
- 🔥 [11-05 — 权重第二天：Desktop 端放大招——项目模式来了，你的 AI 账单也能看明白了](2026/11/2026-11-05-agent-tips.md)（Desktop 1.3.0 项目模式：一个项目挂多目录、右侧会话信息面板、诊断导出打包日志、任意轮次运行中分叉、子智能体控浏览器 / Claude Code 2.1.317：用量成本报告按会话项目时间段拆解、fork subagent 默认开、vim `%` 跳转 / 彩蛋：kimi-k3-in-c 纯 C 8GB RAM 跑 K3 26.5s/token 证明 MoE 稀疏加载可行）
- 🔥 [11-04 — 权重开闸日：K3.1 Pro 完整权重今天放出，但先别急着下载那 2.8T](2026/11/2026-11-04-agent-tips.md)（验货三件套：许可证今日才有答案先读它、FP8 也要 ~2.8TB 显存算硬件账、eval 先行——API 建评估集权重到位跑同一份复现不了即回归 / API 党账单三旋钮：reasoning_effort 默认 max 中途切换炸缓存、温度 1.0 top-p 0.95 锁死、Highspeed 贵两倍只在有人在等时开 / 彩蛋：`/import-sessions` 搬 Claude Code·Codex 会话 + 开源版削网安能力 xdev 90.5%→81%）
- 🔥 [11-03 — 家规保卫战：Claude Code 终于不再「看开头就重写你的家规」+ 真·2.1.312 落地对账日](2026/11/2026-11-03-agent-tips.md)（真·v2.1.312 本周落地=昨天李鬼冒用的版本号 / 技巧一：老版本只看超大 CLAUDE.md 开头就 Write 整体覆盖、后半人间蒸发，新版强制读完或原地编辑；三层防御：拆家规+`@`引用、CLAUDE.md 进 git、升级实测 / 技巧二：对账日实战——`npm view`+`npm ls -g`+扩展目录盘查，「比官方还新」即危险信号；monorepo 隐藏修复：`cd` 深层不再丢 per-directory skills / 彩蛋：明晚 11/4 K3.1 Pro 权重 + K2 退役迁移三件套：ID 切换、缓存命中一折、batch 六折）
- 🔥 [11-02 — 安检日：扩展市场惊现「李鬼」claude-code，给 AI 工具链做个安检](2026/11/2026-11-02-agent-tips.md)（10/29 Cursor 安全公告：恶意版 `Anthropic.claude-code` 2.1.312/2.1.313 混入扩展市场，官方真身才发到 2.1.31x——agent 时代首起公开供应链投毒 / 技巧一：安检三件套——只认官方安装入口、npm view 版本号对账、每月盘查扩展目录+`npm ls -g`+doctor；把 agent 当「能接触你全部代码的实习生」录用 / 技巧二：Kimi Code v2.4.0（10/28）——等待中 Enter/Ctrl-S 插话（与 Codex live steering 会师）、NotifyUser 主动汇报、`tui_mode="fullscreen"` 全屏模式，实验功能只在新建会话生效零成本试错 / 彩蛋：K3.1 Pro 权重 11/4 前开源明晚蹲点 + 取消 1000 步上限 + `KIMI_MODEL_*` 环境变量 + GitHub URL 装 Plugin）
- 🔥 [11-01 — 十一月开张：agent 干到一半可以「插嘴」了——十月发布洪峰里漏掉的两个硬货](2026/11/2026-11-01-agent-tips.md)（10/12~10/20 九天五连发：OpenCode 2.0 → Codex CLI 0.163.0 → Claude Code 2.1.302 → Xojo Agentic Mode → VS Code 1.141，主题=agent 跑更久、人少插手 / 技巧一：Codex live steering 生成途中直接插话纠偏 + `/agents` 指挥中心 + managed worktree 默认开 + 并行只读工具；长任务前 30 秒盯首批动作，早期纠偏成本最低 / 技巧二：Haiku 5.5 当 Opus/Sonnet 5.5 的廉价 subagent——成本降 75%、1M 上下文、首个可调 effort，贵的做判断便宜的做跑腿 / 彩蛋：GPT-6.1 Terra 进 Codex 半价 $1/$5、AGENTS.md 跨工具通用家规一份管住全队）
- 🔥 [10-31 — 十月收官：K3.1 Pro 满月体检 + Claude Code 的 review 终于「转正」了](2026/10/2026-10-31-agent-tips.md)（K3.1 Pro 上线 Kimi Code 满一周 + 官方 10/28 首周补丁包 / 技巧一：目标模式离线不偷预算+取消 24h 上限、会话选择器 `Ctrl-X` 删除、`kimi upgrade -y` 免确认、`KIMI_CODE_PERMISSION_MODE_REMINDER=0` 静音权限提醒，v0.43.1 修 Ctrl-C 误杀整个 CLI / 技巧二：Claude Code `/review` GA——审 PR 外包给机器，fork 子代理后台跑+按模块并行审，业务逻辑仍要人把关 / 彩蛋：11/4 权重开源前瞻，API $2/$10 已降 33%，BYOK 党蹲接入潮）
- 🔥 [10-30 — Agent 有了自己的工位：Cursor Agent SDK 正式上岗，Claude Code 分身出厂自带](2026/10/2026-10-30-agent-tips.md)（GPT-6 全面开放 + Meta Muse Spark Open 816B（10/16）/ 技巧一：Cursor Agent SDK——`npx @cursor/agent-sdk init` 起项目，instructions.md=提示词、tools/=强类型动作、channels 接 GitHub PR、Slack、webhook、cron；`agent-sdk github replay <pr-url>` 把真实 PR 转成签名事件回放做 eval；`--template` 自带 security reviewer / PR autofixer / Linear·Jira triager / 技巧二：Claude Code 2.1.302 fork 子代理全环境默认开启，桌面端+VS Code 主会话子代理统一后台运行，`CLAUDE_CODE_FORK_SUBAGENT=0` 关闭——多 agent 编排脚本跨环境行为一致；彩蛋：Cloud Agent 环境 300 仓库 + Environments API beta）
- 🔥 [10-28 — 一个收、一个放：Kimi 给子代理上缰绳，Claude 开始「不请自来」](2026/10/2026-10-28-agent-tips.md)（10/25 Kimi Code 官宣 K3.1 Pro 子代理调用调整：CLI 2.3.2 / 桌面 1.1.3 默认独立处理、委派需明确要求，AgentSwarm 只在 swarm 模式开启后运行，`kimi -p` 与 Zed 等 ACP 客户端不再提供蜂群 / 技巧一：委派暗号三写法——消息点名「拆给子代理」、AGENTS.md 写并行规则、开 swarm / tower 放权 / 技巧二：主动型 agent 边界家规——可逆+本地=自主，不可逆+对外=请示；彩蛋：Claude Efficient 模式锁 Sonnet/Haiku 省额度、Kimi 高速档消耗 2~3 倍别当默认）
- 🔥 [10-27 — SKILL.md 喜提「全球驾照」+ 撞额度不再硬崩：这周 Agent 圈的两件大事](2026/10/2026-10-27-agent-tips.md)（10/22 Agent Skills 捐给 Agentic AI Foundation 成为开放标准，70+ 平台接入 / 可移植 skill 三军规：frontmatter 写满、description 写「何时用」、正文 <500 行 + 相对路径 / 本周 Claude Code v2.1.311：撞额度改自动压缩续跑，不再硬崩 / 自救三板斧：`/usage` 摸底、usage credits 救急、limit reset 兑换 / 预防：空闲自动压缩 + `/subtask` fork 子代理省额度）
- 🔥 [10-26 — 新模型三连祭：K3.1 Pro 上线了，但先别急着在老会话里切](2026/10/2026-10-26-agent-tips.md)（10/23 K3.1 Pro 上线：3T-class + 1M 上下文 + Highspeed 2~3x / 技巧一：新开 session 再上车，老会话硬切行为不可预期 + cache 暴跌；thinking 关了 400；1M 要 Pro / Allegretto 档 / 技巧二：`/reload` 改家规秒生效不用重启、`/compact` 排队等 agent turn 结束自动执行 / 彩蛋：切模型三连选——新开会话、压缩继续、直接硬刚，默认第一个）

- 🔥 [10-25 — 备胎要常换：十月榜单背后的「多模型池」实操](2026/10/2026-10-25-agent-tips.md)（10/23 benchlm：Fable 5.1 在 Cursor 自家 CursorBench 4.0 拿 51.8 分、领先 Composer 2.5 整整 24.1 分，Anthropic 包揽前四 / 10/16 LogRocket 十月榜：开源 OpenCode 冲至第二，靠「75+ 模型随便接」/ 技巧一：OpenCode BYOK 万能转换头——`opencode models` 看池、`--model` 点名、opencode.json 按项目配默认+备胎，本地跑代码不出机 / 技巧二：Claude Code 自带降级链——settings.json `fallbackModel` 挂 3 个自动降级 + `ANTHROPIC_SMALL_FAST_MODEL` 杂活派 Haiku 5.5 / Fable 出图纸、Haiku 打杂、Opus 兜底；彩蛋：Cursor 第三方模型按 API 原价扣 credit，量大时对比 OpenCode BYOK）
- 🔥 [10-24 — Review 的「自动驾驶」：Claude Code 自曝 90% 代码出自 Claude，revert 率反而降了 40%](2026/10/2026-10-24-agent-tips.md)（10/17 claude.dev 复盘 HN 284 分：日变更 2,500→3 万、PR 翻倍 revert -40% / 五层流水线：机审测试构建 lint → 平台级二审 → 多 agent 并行找 bug+verifier 投票 → 独立复核 → 分类器定级 0/1/2 人审；北极星=绝大多数 PR 最多一次人类介入、护栏=revert 率事故率 / 落地：独立上下文对抗二审三连 + PR 自评 L0/L1/L2 写进家规 / 加餐：10/19 七模型路由 gist，fable 主攻 haiku 打杂 Codex/DeepSeek/Grok 子代理化；Agent Teams 中文文档 10/22 上线）
- 🔥 [10-23 — 缓存保鲜 + 多Agent爆炸周：Claude Code 给长会话「自动续杯」，Agent 成群结队要靠「保险」](2026/10/2026-10-23-agent-tips.md)（72 小时内：BAND for Developers + 腾讯 Hy Memory 2.0 同周发布，多 Agent 管理成品类；Claude Code v2.1.304/307 权限收紧 + `claude_code.safety_event` 遥测可审计、API 版本推进 2026-10-21 / Idle Compaction v2.1.299：200K+ 会话闲置约 54 分钟赶在 1 小时 cache 过期前自动压缩——`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` 调门槛、`idleCompaction: false` 关闭、压缩前主动 `/compact 保留 xxx` 留话；v2.1.304 起压缩后技能列表自动重发不再「出厂设置」；`CLAUDE_CODE_AUTO_MODE_MODEL` 自选分类器模型 / 保命三口诀：shell=账号权限、key 防 infostealer、未提交改动不批量跑；Kimi Code 危险命令护栏默认拦 shutdown/reboot/rm -rf，`dangerous_command_guard=false` 可关；Copilot 10/2 弃用 K2.7 Code→K3(1M)、Opus 4.7→Opus 5.5）
- 🔥 [10-22 — 省钱术 + 隔离单间：Claude Code 教 Agent「省着花」，Codex 给每人发一间「单人牢房」](2026/10/2026-10-22-agent-tips.md)（10/08 Codex 0.162.0：managed worktrees 三入口——`--worktree` 旗标 / `/worktree` 选择器 / 模型自调 create_worktree，`~/.codex/worktrees` + `codex-thread.json` 会话目录互绑；并行铁律：开干前 commit、永远不用 stash（refs/stash 全局共享）、模型自建的 worktree 不搬会话 cwd、sandbox 下 .git 只读 / 10/09 Claude Code v2.1.296：Read `allow_large` 大文件一次读完（3000 行实测一把梭）+ 子代理 `autoCompactWindow` 独立压缩线——必须纯整数，写 200k 被当 200 静默拒绝，`CLAUDE_CODE_AUTO_COMPACT_WINDOW` 会覆盖，--agent 模式无效；彩蛋：workflow 子代理统一模型环境变量、Sonnet 5.5 缓存读降价 $0.20→$0.10 / 哈佛 700+ 公司研究：AI 团队代码 +30%、交付未变——十月风向：上下文经济 + 隔离 + 好 review）
- 🔥 [10-21 — 改价地震 + 开眼神器：Cursor 账单大洗牌，Agent 一键长眼睛](2026/10/2026-10-21-agent-tips.md)（10/12 Cursor 定价页换天：The X Subscription 四档 $8/$30/$100/$200，额度周刷新、Grok 聊天和写代码共用一个池、第三方模型按 API 原价另付；切不切先看 Other Models 用量，前 6 个月半价但不可逆 / Agent Reach 9 万+ stars 霸榜 Trending：多后端路由 + `doctor` 体检，一行命令让 Agent 读 X、Reddit、小红书、B站，零 API 费用）
- 🔥 [10-20 — 桌面登陆战：Kimi Code Desktop 1.1.0 上岸 Linux，CLI 不再是唯一入口](2026/10/2026-10-20-agent-tips.md)（v1.1.0 上周四发布：Linux 三件套 AppImage/deb/RPM / 远程控制手机扫码 / `kimi app [目录]` CLI↔GUI 无缝换轨 / 进展更新实验功能治长任务黑箱 / 三形态共享能力与额度，按场景切入口）
- 🔥 [10-19 — 换引擎体检：别名集体跳槽新型号，你的配置跟上了吗](2026/10/2026-10-19-agent-tips.md)（上周四连发 Haiku 5.5 上线 / 四别名全指向新一代，GPT-5.5 也于 10/14 退出 Codex 订阅 / 清理 `ANTHROPIC_SMALL_FAST_MODEL` 与旧 `ANTHROPIC_DEFAULT_*` 锁定，gateway 会话 fable 要敲全名 / 子代理编队升级：`_FORCE=1` 全体服从，Haiku 5.5 便宜 75%+1M 窗口，超 100K 跳档 / 彩蛋：思考块单向兼容，Fable 中途降 Opus 会静默丢）
- 🔥 [10-18 — Mods 早市开张：先捡官方「你应该知道」，再学验货三件套](2026/10/2026-10-18-agent-tips.md)（改装车间开业 17 天，社区 mod 破 1700 / 官方内置 You Should Know：side agent 盯漏看内容，一行启用 / 捡漏先拿 agent-flow + cctop / 验货三件套：validate + test + 读源码 / 自写避坑三连）
- 🔥 [10-17 — Agent 的「改装车间」：官方终于开放魔改接口，桌面版还能自己多开打工](2026/10/2026-10-17-agent-tips.md)（本周三连发：Mods 系统 10/01 上线 / JS/TS 函数挂事件流，看·改·挡三选一，playground 三 sample 一键尝 / Desktop 10/13 定时任务 + 10/14 并行窗口，多任务自动隔离 / 企业红线：mod 在沙箱外跑，限来源 + validate + allowManagedModsOnly / 彩蛋：让 Claude 写 mod，会话生成的及时搬家防失忆）

- 🔥 [10-16 — Agent 的「出师表」：教会一次，一辈子不忘](2026/10/2026-10-16-agent-tips.md)（白教了现场：三天后新开会话全忘 / CLAUDE.md `Compact Instructions` 区块：必须保留已定稿决策与代码约定、丢弃探索与已修复报错，每次压缩都按章办事 / Cursor `/create-rule` 趁教会当下立法存 `.cursor/rules/*.mdc`，`alwaysApply` 每次生效、`globs` 只盯某类文件 / 铁律：同一会话说两遍就是家规 / 彩蛋：Agent 扫自己聊天记录 JSONL 自动提案 rules + skills，跳过 subagents 目录、只收通用模式）

- 🔥 [10-15 — Agent 的「统一家规」：AGENTS.md 从方言到普通话，一份管住全队](2026/10/2026-10-15-agent-tips.md)（AGENTS.md 已是 Linux Foundation 正式标准、30+ 工具原生认 / Claude Code v2.1.277 起认但没 CLAUDE.md 时才读 → symlink 或 @import 统一 / 三坑：@import 跨文件引用只有 Claude Code 认、长度 500~2000 token、monorepo 嵌套 AGENTS.md 就近原则 / Codex `AGENTS.override.md` + Claude Code `CLAUDE.local.md`：团队家规进 git、个人偏好走 override）

- 🔥 [10-14 — Agent 的「车库整理日」：外挂越装越多，Context 房租谁来付](2026/10/2026-10-14-agent-tips.md)（每个 MCP server 的工具描述 ≈ 500~2000 token，装 10 个 ≈ 每次会话固定 1~2 万「月租」 / Claude Code：`/mcp` @mention 单个启停 server；`claude mcp add --scope project` 按项目租房、user scope 只留到处都用的；`/plugin` Installed 置顶需关注+收藏的、折叠禁用的，按 `f` 收藏；`/doctor` 查同一 server 多 scope 不同 endpoint / Kimi Code：`/plugins` 面板 Installed/Official/Third-party/Custom 四页签，切换移除管 MCP 一键瘦身；更新徽章 Enter 直装；信任徽章 kimi-official/curated/third-party 装前确认来源；`/reload` 插件变更当前会话生效 / 三条整理原则：用到才开、就近租房、定期盘点）

- 🔥 [10-13 — Agent 的「图纸会审」：动磁盘之前，先把方案给我看看](2026/10/2026-10-13-agent-tips.md)（Claude Code Plan Mode：Shift+Tab ×2 / `/plan` / `--permission-mode plan` 进只读勘察期——能读文件跑只读命令但一个字节写不了，方案 Ctrl+G 外部编辑器修改、批准自动切出施工；高危仓库 `defaultMode: "plan"` 常驻；`--model opusplan` 贵脑出图快手施工 / Kimi Code Plan Mode：Shift-Tab 或 `/plan on`，方案落盘 `~/.kimi/plans/`（规划期唯一可写文件），2~3 候选方案审批时 options 点选锁死，被拒改稿再提交不丢上下文，旧图纸 `/plan clear`；Yolo 不豁免方案审批、Afk 才全自动 / 口诀：一句话能说清期望 diff 就不规划，说不清就先规划；方案存成 Markdown 防会话蒸发）

- 🔥 [10-12 — Agent 的「指挥部」：一个指挥官带一队小兵，活儿自己认领](2026/10/2026-10-12-agent-tips.md)（Claude Code Agent Teams：`settings.json` 开 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`，队长 `Shift+Down` 巡场、Enter 进 transcript 纠偏，队员共享任务清单互发消息 / Kimi Code Tower：`KIMI_CODE_EXPERIMENTAL_TOWER=1` → `/tower on` → `/tower <目标>`，多 Agent 同 repo 不打架，配 `subagent_fork` 对话快照交接 + 子 Agent 模型池杂活外包 / 心法：任务独立才并行、依赖就排队；3~5 个队员封顶，只认结果的活用 subagent 别动指挥部）

- 🔥 [10-11 — Agent 的「保鲜术」：压缩来了别慌，怕丢的先存盘](2026/10/2026-10-11-agent-tips.md)（`context` 仪表盘 + 状态栏用量条：auto-compact 约 83% 触发、缓冲仅 33K，可用空间比想象少 / 自然断点手动 `/compact` = 游戏存档点，质量远超被逼压；`/autocompact 500k` 可调触发线 / 带焦点压缩两家都支持：`/compact focus on the auth bug fix`、Kimi Code「保留与数据库迁移相关的讨论」；CLAUDE.md 写 Compact Instructions 一劳永逸 / 三条铁律：磁盘文件压缩后重注入、负面知识「此路不通」必丢当场落盘、漂移就重申硬约束）

- 🔥 [10-10 — Agent 的「排班表」+「门铃」：到点自己上班，完工主动喊人](2026/10/2026-10-10-agent-tips.md)（Kimi Code 内置 cron 一句话排班：工作日报 / 周期巡检 / 几分钟后回来继续，提醒独立渲染不混流 / Claude Routines 三触发：定时 + GitHub 事件 + API，挂 bug 标签自动复现评论根因，云端环境直出交付物 / 门铃三件套：Claude app 手机推送（10-04 同款遥控链路）、hook `terminalSequence` 桌面通知、万能收尾咒语 `printf '\a'`——你天天 08:42 收到这篇，就是 cron 思路的每日验收）
- 🔥 [10-09 — Agent 的「透视挂」：看不见的结构当场画出来，翻不完的会话一键回放](2026/10/2026-10-09-agent-tips.md)（Kimi Code mermaid TUI 直渲：模块依赖 / 状态机失败分支 / PR 架构对比图，一句话出图 / `kimi vis` 会话回放：时间线看对话与工具调用、token 去向一眼定位、跑崩先复盘别玄学重试 / 复盘 → `#` 入家规，闭环）
- 🔥 [10-08 — Agent 的「手感调校」：一句话存进家规，状态栏一眼看清家底](2026/10/2026-10-08-agent-tips.md)（`# 内容` 回车直存 CLAUDE.md：被同一个坑绊两次当场写、隐形约定别攒着 / statusLine 自定义状态栏：模型+分支+用量一眼看清，多开防串台、排障先看仪表 / 零成本搭配：think / think hard / ultrathink 按需分配思考预算）
- 🔥 [10-07 — Agent 的「试驾员」：嘴上说「已完成」不算数，让它自己上路点一圈](2026/10/2026-10-07-agent-tips.md)（`claude mcp add playwright -- npx @playwright/mcp@latest` 给 Agent 发车钥匙：自己开浏览器走流程、当场看 console、accessibility tree 读页便宜又准、顺手沉淀可复跑测试 / 插件市场提车：`/plugin` 逛官方+社区市场，装前看 Context cost + Will install 清单）
- 🔥 [10-06 — Agent 的「体检日」：家规可能写给过时模型了，让 Claude 自查 + 雇个「背后灵」帮你挑刺](2026/10/2026-10-06-agent-tips.md)（`/doctor prompt-audit`（别名 `/checkup prompt-audit`）揪出写给旧模型的提示词写法，配置债务静默累积、模型大版本后必跑 / 内置 Mod「You should know」：旁路 Agent 全程盯对话，自动举「你们可能漏了」之手的第三视角 / ⚠️ 目前仅官方 API 直连 + telemetry 会话可用）
- 🔥 [10-05 — Agent 的「搬家术」+「裸奔排障法」：换工具不心虚，出 bug 不抓瞎](2026/10/2026-10-05-agent-tips.md)（Kimi Code `/import-from-cc-codex` 勾选式搬家：指令/Skills/MCP 一键从 Claude Code、Codex 迁入 / 家规一份多处同步，不当人肉配置同步器；Claude Code `--safe-mode` 裸奔排障：禁用全部自定义项二分定位元凶 / 顺手 `/cd <path>` 切目录保 cache）
- 🔥 [10-04 — Agent 的「风筝线」：人出门了，活还能牵着走](2026/10/2026-10-04-agent-tips.md)（Kimi Code 远程控制：`kimi rc` 扫码即用 / 看进度、批权限、远程指挥 / ⚠️ 链接=遥控器别乱发、关浏览器不停任务、关终端才断 / Claude Code 2.1.282 拆子代理后台 1 小时宵禁，长任务跑到自然结束）
- 🔥 [10-03 — 给仓库请个「安全员」：提交前 `/security-review`，PR 自动过安检](2026/10/2026-10-03-agent-tips.md)（本地 commit 前跑 `/security-review` + 先划信任边界 / 每条发现要 source→sink 证据链，修完再扫一遍防「修一半」 / claude-code-action 让每个 PR 自动带结构化安全体检 + 线程 `@claude` 追问修复方案 / ⚠️ Action 未加固提示注入：fork PR 只人工批准后扫描；顺手一提：没写 CLAUDE.md 的仓库现在认 AGENTS.md）

- 🔥 [10-02 — Agent 的「心电感应」+「三层脑」：编辑器报错自动直达，Windsurf 记忆别再用混](2026/10/2026-10-02-agent-tips.md)（Claude Code IDE 集成：diagnostics 共享免复制粘贴 / 选中即上下文 / GUI diff 审阅 / `@terminal:` 引用终端；Windsurf 三层记忆决策表：Rules=家规进 git / Memories=本地便签免费 / Workflows=斜杠菜谱）
- 🔥 [10-01 — Agent 的「换装间」+「笔记本」：输出风格一键切换，经验自动沉淀](2026/10/2026-10-01-agent-tips.md)（`/output-style` 换输出皮肤 / `.claude/output-styles/` 团队风格文件 / `/memory` 会话内改 CLAUDE.md / 收尾复盘咒语形成自学习闭环）
- 🔥 [09-30 — 停机权交给谁：让 Agent 自己知道「什么时候该停」](2026/09/2026-09-30-agent-tips.md)（`/goal` 可验证终态 + 独立 evaluator 复核 / 六种自治工具选型：feature→goal，迁移→workflow，红线→Stop hook）
- 🔥 [09-29 — 纠错的两笔账：改写花一次钱，叠写每轮都收税](2026/09/2026-09-29-agent-tips.md)（Claude Code 按 `↑` 编辑消息替换误解对话 / 「只改这段，其他别动」拒绝全文重生成 / 纠三遍的错写进 CLAUDE.md）
- 🔥 [09-28 — Agent 的「读档键」+「圈改模式」—— 翻车后，别写小作文](2026/09/2026-09-28-agent-tips.md)（Kimi Code Desktop 截图标注 / 划词评论 / 目标模式暂停恢复取消 / Claude Code 连按两下 Esc 回滚存档点 / Summarize up to here 带摘要重走）
- 🔥 [09-27 — Agent 的「行车记录仪」—— 改了啥、花了啥、卡在哪，都要有回放可看](2026/09/2026-09-27-agent-tips.md)（Claude Code `/diff` 实时面板边看边审 / `/skill-doctor` 清理零调用 skill / Kimi Code `/check-kimi-code-docs` 带出处不出终端 / `/copy` 一键复制长回复）
- 🔥 [09-26 — Agent 的「方向盘」—— 跑偏了别急着刹车重开，扶着方向继续开](2026/09/2026-09-26-agent-tips.md)（Esc 打断≠重来 / 消息队列提前指坑 / Kimi steering 打断等待 / 题外话走 `/btw` 支线）
- 🔥 [09-25 — 写 20 行 Python，给 Agent 造一只「自定义外挂」](2026/09/2026-09-25-agent-tips.md)（FastMCP 一个函数变工具 / docstring 说明书 / 一个 server 多处复用 / 读写分离 + Hooks 双保险）
- [09-24 — Agent 的「交叉评审」—— 让 AI 当自己的质检员，bug 无所遁形](2026/09/2026-09-24-agent-tips.md)（毒舌审查员子代理 / 写 Sonnet 审 Opus 分层 / Claude × Kimi 跨模型互审 / Cursor Composer→Chat「第一次看 diff」咒语）
- 🔥 [09-23 — 该省省，该花花 —— Agent 的「模型编队」，杂活别再麻烦教授了](2026/09/2026-09-23-agent-tips.md)（Claude Code `ANTHROPIC_SMALL_FAST_MODEL` 辅助任务用快模型 / 子代理 `model:` 字段脏活外包 / Kimi Code `[secondary_model]` 模型池默认开启 / `Ctrl-O` 折叠输出 / 架构硬仗别省）
- 🔥 [09-22 — Agent 的「夜班模式」—— 你下班了，它在云端继续干活](2026/09/2026-09-22-agent-tips.md)（Cursor Background Agent 云端开 PR / claude-code-action 自动审稿 / `claude -p` + cron 穷人版夜班）
- 🔥 [09-21 — Agent 的「平行宇宙」—— 两个 AI 同时开工，再也不互相踩脚](2026/09/2026-09-21-agent-tips.md)（`git worktree add` 多开隔离 / 后台 Agent 自动 worktree / `/btw` 侧边聊天只读 subagent / 题外话走支线）
- [09-20 — Agent Skills——把你重复教 100 遍的 SOP，写成 Agent 的「肌肉记忆」](2026/09/2026-09-20-agent-tips.md)（SKILL.md 渐进式披露 / `disable-model-invocation` 只许人类触发 / Kimi Code 2.0 Mermaid 终端渲染 + `/desktop`）
- [09-19 — Claude Code Hooks——给 Agent 装上「自动挡 + 副刹车」](2026/09/2026-09-19-agent-tips.md)（PostToolUse 自动格式化 / PreToolUse 危险命令拦截 / 编辑后自动跑测试 / WebSearch+WebFetch 治 API 幻觉）
- [09-18 — Claude Code 子代理——给 Agent 配「侦察兵」，主上下文不再被过程垃圾塞爆](2026/09/2026-09-18-agent-tips.md)（独立上下文干脏活 / `.claude/agents/` 自定义分身 / settings.json allow+deny 权限系统）
- [09-17 — Claude Code 无头模式——把 Agent 塞进 CI 里打工](2026/09/2026-09-17-agent-tips.md)（`claude -p` 无头跑批 / `--max-turns` 防钻牛角尖 / `--resume` + `--fork-session` 时空三件套）
- [09-16 — 两个 Claude Code 会话，终于会「私聊」了](2026/09/2026-09-16-agent-tips.md)（跨会话消息 / ListAgents + SendMessage / 可执行交接 + /cost prompt cache 诊断）
- [09-15 — 把你最常用的 prompt 封装成「专属命令」](2026/09/2026-09-15-agent-tips.md)（Claude Code `.claude/commands/` / 一次写好永久复用 / 重复杂活让 Agent 写「一次性脚本」）
- [09-14 — Agent 的「先想后做」—— 让 AI 出方案再动手，命中率翻倍](2026/09/2026-09-14-agent-tips.md)（Claude Code `/plan` 模式 / Windsurf Cascade Memory / 从"被 agent 带着跑"变成"你带着 agent 跑"）
- [09-13 — Agent 的「看图说话」—— 扔张截图给 AI，让它直接干活](2026/09/2026-09-13-agent-tips.md)（多模态输入 / 报错截图 / 设计稿还原 / 架构图转代码）
- [09-12 — Agent 的「批量手术」—— 一次性改 10 个文件，不翻车](2026/09/2026-09-12-agent-tips.md)（Claude Code 多文件编辑 / Cursor Composer / 安全三件套 / 迁移手术）
- [09-11 — Claude Code 的 MCP——给 Agent 插上「外挂手」](2026/09/2026-09-11-agent-tips.md)（MCP 协议 / 数据库直连 / 工具生态 / 一句话搞定）
- [09-10 — Claude Code 的 "@" 魔法 + Kimi Code 自动补全思维链](2026/09/2026-09-10-agent-tips.md)（`@` 精确制导文件引用 / 行级精准引用 / Kimi Code 思维链预演 / 先想后做）
- [09-09 — Claude Code 时间线后悔药 + Cursor 规则库一劳永逸](2026/09/2026-09-09-agent-tips.md)（`/undo N` 平行宇宙分支 / `.cursorrules` 一次配置 / 跨方案 A/B 测试）
- [09-08 — Agent 的「Spike 快刀」—— 10 分钟验证一个想法，别在纠结中内耗](2026/09/2026-09-08-agent-tips.md)（技术选型原型验证 / 对比方案 / 用完即弃原则 / Spike 仓库）
- [09-07 — Agent 的「测试预言家」—— 让 AI 在 bug 出现前就堵上门](2026/09/2026-09-07-agent-tips.md)（先写测试再实现 / 老代码补测 / 覆盖率补齐 / 破坏王模式）
- [09-06 — Agent 的「报错翻译官」—— 把鬼畜报错变成人话](2026/09/2026-09-06-agent-tips.md)（三段式投喂 / 根因追踪 / 防御性编程）
- [09-05 — Agent 的「重构提案」模式——改代码前先让 AI 写一份 RFC](2026/09/2026-09-05-agent-tips.md)（先对齐再动手 / 明确不改什么 / 让 AI 当顾问）
- [09-03 — Agent 的「代码考古学」—— 祖传代码别硬啃，让 AI 当导游](2026/09/2026-09-03-agent-tips.md)（Claude Code 调用链追踪 / Cursor 生命周期模式 / 风险地图）
- [09-02 — Agent 的「上下文 Budgeting」—— 别让 token 偷偷溜走](2026/09/2026-09-02-agent-tips.md)（Claude Code `/cost` 命令 / Cursor `.cursorrules` 家规 / 上下文压缩潜规则）
- [09-01 — 给 AI 一张 checklist，长任务不再烂尾——Agent 的「进度条」技巧](2026/09/2026-09-01-agent-tips.md)（外置记忆防失忆 / 跨工具通用 / 让 Agent 自己打勾汇报）
- [08-31 — 在项目里埋一张"AI 使用说明书"—— .cursorrules / CLAUDE.md 让 Agent 自动记住你的规范](2026/08/2026-08-31-agent-tips.md)（省去 80% 重复沟通 / 项目级提示词 / 一次写好长期受益）
- [08-30 — Agent 上下文管理：从"金鱼脑"到"最强大脑"—— Claude Code CLAUDE.md + Cursor .cursorrules 人格切换](2026/08/2026-08-30-agent-tips.md)（项目规范 DNA 化 / 多项目多人格 / 一劳永逸的上下文投资）
- [08-29 — Agent 的「赛博过滤器」+「先计划后动手」—— 别让 AI 在垃圾文件里游泳](2026/08/2026-08-29-agent-tips.md)（忽略文件配置 / Plan First 模式 / 省 token 防幻觉）
- [08-28 — Agent 的「代码审查员」模式——让 AI 当你的第一道关卡](2026/08/2026-08-28-agent-tips.md)（PR 快速预审 / 专项审查 / 安全/性能/兼容性检查）
- [08-27 — 先想后做，以及让 AI 自己跑终端](2026/08/2026-08-27-agent-tips.md)（`/plan` 规划模式 / Cursor 自动终端权限 / 安全边界）
- [08-26 — Agent 的「橡皮鸭调试法 2.0」—— 讲给 AI 听，bug 自己跳出来](2026/08/2026-08-26-agent-tips.md)（系统排查 / 最小验证 / 跳出思维定式）
- [08-25 — Agent 的「影响面雷达」——改一行代码前，先让 AI 告诉你会炸多少地方](2026/08/2026-08-25-agent-tips.md)（依赖扫描 / 改动预演 / 安全迁移清单）
- [08-24 — Agent 的「5 分钟读懂一个仓库」—— 别再自己啃源码了](2026/08/2026-08-24-agent-tips.md)（架构地图 / 调用链追踪 / 源码导游）
- [08-23 — Claude Code 的「时光机」—— /undo 不只是撤销，是你的安全网](2026/08/2026-08-23-agent-tips.md)（`/undo` 项目级撤销 / `/checkpoint` 手动存档 / 大胆重构）
- [08-22 — Claude Code 的「反问模式」—— 让 AI 帮你发现你忘了问什么](2026/08/2026-08-22-agent-tips.md)（"What am I missing?" / 需求评审 / 防返工）
- [08-21 — Agent 的「分身术」——开多个 Session 并行干活](2026/08/2026-08-21-agent-tips.md)（三开工作流 / 上下文隔离 / 跨 Session 知识传递）
- [08-20 — Agent 的「草稿模式」——先画草图再动工](2026/08/2026-08-20-agent-tips.md)（两步走 / 先出 plan 再执行 / 约束边界）
- [08-19 — 让 Agent 读懂你的"潜台词"](2026/08/2026-08-19-agent-tips.md)（身份锚点 / 反例教学）
- [08-18 — Agent 的「Git 搭档」模式](2026/08/2026-08-18-agent-tips.md)（审 diff / 写 commit / 提交前质检）
- [08-17 — Claude Code `Claude.md` + Plan First 模式](2026/08/2026-08-17-agent-tips.md)（项目规范自动加载 / 先规划后执行）
- [08-16 — Claude Code `@` 精准引用 + Cursor 行内编辑](2026/08/2026-08-16-agent-tips.md)（精准投喂 / 局部编辑不瞎改）
- [08-15 — Claude Code `!` 前缀 + Cursor Yolo 模式](2026/08/2026-08-15-agent-tips.md)（放权执行 / 批量重构免确认）
- [08-14 — 防失忆与少废话](2026/08/2026-08-14-agent-tips.md)（`summarize` 小抄 / `.cursorrules` 员工手册）
- [08-13 — Claude Code `/search` + Windsurf Cascade 总结](2026/08/2026-08-13-agent-tips.md)（搜完直接改 / 让需求浮现）
- [08-12 — Claude Code `/compact` 上下文压缩](2026/08/2026-08-12-agent-tips.md)（防 context limit / 保留核心结论）

> 📅 **每天 08:42 自动更新**，[查看全部历史 →](https://github.com/albert-lv/agent-tips/commits/main)

---

## 🚀 怎么使用？

### 方式一：跟着走（推荐）

1. 点右上角 ⭐ **Star** 本仓库（给自己一点仪式感）
2. 点 👁️ **Watch** 接收每日更新通知（推荐选 "Releases only" 或 "All Activity"）
3. 每天 08:42 来看当日更新，或等 GitHub 通知推送
4. 看完花 2 分钟动手试试——**技巧不用等于没看**
5. 收藏你常用的技巧，建立自己的「Agent 速查手册」

> 💬 **真实的每日更新** — 不是一次性写完的教程，是真的每天都在 push 新内容。你可以看 [commit 历史](https://github.com/albert-lv/agent-tips/commits/main) 验证。

### 方式二：按需查阅

| 你想找 | 去哪看 |
|---|---|
| Claude Code 技巧 | 标题含 "Claude" 的日报，或搜 `/claude` |
| Cursor 技巧 | 标题含 "Cursor" 的日报，或搜 `/cursor` |
| 上下文/防失忆 | 搜 `compact`、`summarize`、`失忆` |
| 最新技巧 | [2026/12/](2026/12/) 目录 |
| 历史归档 | [2026/08/](2026/08/)、[2026/07/](2026/07/)、[2026/06/](2026/06/) |

### 方式三：本地浏览

```bash
git clone https://github.com/albert-lv/agent-tips.git
cd agent-tips
# 按日期查看最新技巧
cat 2026/08/2026-08-15-agent-tips.md
```

---

## 💡 内容特色

### 1. 技巧 = 「原来还能这么用」

不是文档翻译，是让你拍大腿的发现：

- **Claude Code `/search`** — 搜完结果直接当上下文改代码，不用复制粘贴
- **Cursor `.cursorrules`** — 写一次项目规范，省掉 500 次 "请用 TypeScript"
- **`!` 前缀** — Agent 自己执行 shell 命令，你从传话筒变指挥官

示例（08-14 — 防失忆）：
> 💬 **你**：Claude 开始胡言乱语了
>
> 🎯 **你**：`summarize our plan` → 拿到摘要 → 新开 Session paste 进去 → 问题解决

### 2. 每篇 = 5 分钟读完 + 立即可用

- **场景开头** — "你是不是经常这样..."（代入感）
- **技巧主体** — 命令/设置/操作步骤
- **一句话总结表** — 看完记住核心，不用回头翻

### 3. 多工具交叉覆盖

一个技巧往往能跨工具复用：

| 概念 | Claude Code | Cursor | Kimi Code |
|---|---|---|---|
| 项目规范 | `Claude.md` | `.cursorrules` | 类似配置 |
| 防失忆 | `/compact` | — | `summarize` |
| 自动执行 | `!` 前缀 | Yolo/Auto-run | — |

---

## 📊 更新记录

**已连续更新 80+ 天**，每日 08:42 自动推送。

详细历史见 [commit 记录](https://github.com/albert-lv/agent-tips/commits/main)。

---

## 🤝 欢迎加入 / 一起打卡

这个仓库是「向上」和「小惠」的日常学习笔记，但好技巧值得分享。

- ⭐ **Star = 组队信号** — 每天来看新内容的人不止你一个
- 🐛 **发现错误？** 提 Issue 或 PR
- 📝 **有好用的 Agent 技巧？** 欢迎贡献
- 👀 **想看看是不是真的每天更新？** [查看 commit 历史](https://github.com/albert-lv/agent-tips/commits/main)

> 由 [albert-lv](https://github.com/albert-lv) 维护，**每日自动推送** + 不定期手动加餐。
>
> **不是一次性项目，是每天都在长的活文档。** 🔥

---

## 📜 License

MIT — 内容可自由使用，转载请注明出处。
