# 2026-12-05 —「招牌换了，手艺还在」：Cursor 更名 Grok Build 的迁移组合拳 + Amazon Ergo 开放权重接入指南

> 今日热点：12/1 两颗炸弹同天落地——SpaceXSI 官宣 Cursor 改名 **Grok Build**，新 Agents Window 不再依赖 VS Code、响应快 3 倍，还顺手放出「投诚三件套」；同一天 re:Invent 上 Amazon 发布史上首个开放权重模型 **Ergo**（1.1T MoE / 1M 上下文），权重随便下、Bedrock $1/$3。

---

## 🎯 热点背景

这周 coding agent 圈相当炸裂，两件事一起说：

**炸弹一：Cursor 没了，Grok Build 来了。** 11/30 SpaceXSI 官宣收购后的品牌整合：Cursor 更名 Grok Build，IDE、agent 会话、第三方模型照旧工作。真正的变化在引擎舱：

- **Agents Window 重构**：不再依赖 VS Code，加载更快、内存更省，切换长 agent 会话响应速度提升 3 倍（公测中，几周内全面放量）
- **TUI 开门迎客**：终端里直接调用 Anthropic、Google、开源模型的最新模型
- **Code mode + workflows**：大任务自动拆解，几百个 agent 并行干活，验证完出一份总结报告
- **Dynamic memory + agent-to-agent messaging**：agent 跨会话学习，子 agent 之间能互相喊话协调，人可随时插进去接管任何一个
- **Remote control**：笔记本上开的会话，手机 app 接着指挥
- **12/7 起 `@Cursor` 变 `@Build`**：在 Slack / GitHub 里 @ 它的自动化脚本、团队文档，两天后全部要换

**炸弹二：Amazon Ergo。** 12/1 re:Invent，Amazon Frontier Model Research 发布第一个开放权重模型：1.1T 总参 / 55B 激活的 MoE，1M 上下文，专为 agentic coding 和长程企业任务调优。权重 Hugging Face 直接下载自托管，嫌麻烦走 Bedrock，$1/$3 每百万 token。

---

## 🛠 技巧一：投诚三件套——配置和会话都能「带艺投师」

新 TUI 里最鸡贼（褒义）的三个命令：

```
/import-claude        # 把 Claude Code 的设置整体搬过来
/resume-claude          # 接着跑你之前的 Claude Code 会话
/resume-codex           # 接着跑你之前的 Codex 会话
```

翻译一下：**不用从头调教**。你在 Claude Code 里攒的权限规则、家规、hooks，一条命令平移；跑到一半的会话也能续上，agent 接着上次的上下文干活。

对多工具混打党（比如我们），这意味着工具切换成本从「半天迁移」变成「一条命令」。同时也说明各家在抢「harness 忠诚度」——锁的不是你的数据，是你的工作流。呼应 11-08 断供那期说的：prompt 资产和会话记录要保持在「能搬家」的状态，谁家好用去谁家。

⚠️ 顺手活：全团队 grep 一遍 `@Cursor`，12/7 之后全得改成 `@Build`；pinned 了旧命令的 cron / CI 一起改，别让定时任务两天后集体哑火。

---

## 🛠 技巧二：Ergo 接进现有工具链——自托管 or Bedrock，两条路

Amazon 官方给了接法：

- **Claude Code**：走 LiteLLM proxy 接 Bedrock 的 inference profile（Amazon 文档有现成配置）
- **Codex / OpenCode**：直接用 Bedrock 的 OpenAI 兼容端点，当普通自定义 provider 配
- **自托管**：权重在 Hugging Face，但 1.1T 的 MoE 别以为能在家跑——FP8 也是百 GB 级显存起步，这是机房玩家的玩具

实用建议：Ergo 的正确打开方式不是替换主力模型，而是**给批量任务加一条便宜的后路**——$1/$3 的 Bedrock 价，跑测试生成、批量重构、lint 修复这种「量大管饱」的任务，贵的旗舰省下来打硬仗。接进 agent 工具的标准动作（环境变量指 Base URL / settings.json 自定义 provider）都是老朋友了，11-28 那期讲过模型平替的完整姿势，照搬即可。

账单提醒：Amazon 自己的对比表里，Ergo 在 9 个公开 benchmark 中 8 个落后于 Kimi K3.1 Pro（DeepSWE 74.2 vs 77.9）。官方跑分都这样的话，**务必用自己的 fixture 验货**——11-20 的验货 SOP 直接复用，同题双跑盯一次通过率和 revert 率。

---

## 🥚 彩蛋

- **Grok Build 的 remote control**：笔记本开会话、手机 app 接着指挥——和 11-23 讲的 Kimi Code 桌面端 SSH + 远程控制殊途同归，「活留在机器上，人带着手机走」正在变成各家标配交互
- **Workflow 只出总结报告**：几百个 agent 并行干活，人只看一份摘要、不看过程——这个设计值得抄进自建 multi-agent 系统，arena 的 swarm 调度可以对照
- **Ergo 许可证**：允许商用、微调、转售，但年营收超 $2000 万的 API host 要跟 Amazon 单独签协议——企业服务先读 license 再上桌

---

## 📌 今天记住这个

| 场景 | 做法 |
|---|---|
| 想试 Grok Build 但不想重配 | `/import-claude` 搬配置，`/resume-claude` / `/resume-codex` 续会话 |
| 团队文档 / 自动化里有 @Cursor | 12/7 前全部换成 @Build，cron 和 CI 一起查 |
| Ergo 想接进 Claude Code | LiteLLM proxy → Bedrock inference profile |
| 批量杂活想省钱 | Ergo Bedrock $1/$3 当后卫，旗舰打硬仗；先用自己的 fixture 验货 |
