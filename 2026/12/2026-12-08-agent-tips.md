# 2026-12-08 —「钩子从旁观到改剧本」：Kimi Code 2.9.0 让 hook 伸手改写工具调用，Claude Code 给 code review 立了家规

> 今日热点：上周三（12/3）Kimi Code 甩出本月最大更新 **2.9.0**——外部 hooks 能返回结构化指令、组织级策略目录、`/lab` 重组，一大波硬货。同一天前后，Salesforce 在 12/4 正式上线 **Agent Identity + Agent Memory**（12-06 预告过的「agent 工牌」真的落地了）。Claude Code 这边，夹在 2.1.335 之前的两次小更新（11/30、12/1）里藏了个没人聊的功能：**REVIEW.md**。今天这两件都和「立规矩」有关——一个是运行时伸手干预，一个是评审标准文件化。

---

## 🧰 技巧一：Kimi Code 2.9.0 —— hooks 从「发通知」进化成「改剧本」

Kimi Code 的 hooks（SessionStart / PreToolUse / PostToolUse / Stop）之前就能跑你的脚本，但输出基本只能「显示给人看」或者追加一段文本。2.9.0 之后，外部 hooks 可以返回结构化的 `hookSpecificOutput`，在四个点位上做完全不同层级的事：

| 点位 | 新能力 | 一句话场景 |
|---|---|---|
| SessionStart | `additionalContext` | 注入**模型可见但 UI 不显示**的上下文——比如自动塞「本仓库部署目标是 staging-x，别问」 |
| PreToolUse | `updatedInput` | 工具执行**前**改写参数——比如给所有 Bash 命令强制加 `timeout 60` 前缀 |
| PostToolUse | `updatedToolOutput` | 替换工具结果——比如把报错里的内网域名、密钥片段脱敏后再进上下文 |
| Stop | payload 增强 | 带 `response_text`、`transcript_path`、`stop_hook_active`，下游自动化好接多了 |

注意 `additionalContext` 这个设计很妙：它进的是**模型的眼睛**，不是**聊天记录**——既能让 agent 知道潜规则，又不会把你的会话界面糊满系统提示。对天天琢磨上下文窗口怎么分配的人来说，这是一条新的、可控的注入通道，比往 AGENTS.md 里塞临时约定干净得多。

后两个点位（`updatedInput` / `updatedToolOutput`）意味着 hook 从「我只能看着并嚷嚷」变成「我可以 quietly 改写世界」——审计、合规、防呆的想象空间都打开了。以前想要这种干预得fork 工具层，现在一个 shell 脚本就够了。

## 🧰 技巧二：Claude Code 的 REVIEW.md —— review 家规终于有文件了

11/30 和 12/1，Claude Code 在 v2.1.333 → 2.1.334 两次小更新里悄悄加了个功能：**本地 `/code-review` 支持自定义指令文件 `REVIEW.md`**，先是 root 级，第二天就支持到 folder 级。

用法直白——把团队的 review 红线、检查清单、风格偏好写进 `REVIEW.md` 放仓库根目录（monorepo 可以在子目录再放一份，比如 `frontend/REVIEW.md` 管前端、`infra/REVIEW.md` 管基础设施），跑 `/code-review` 时自动加载：

```markdown
# REVIEW.md 示例
- 所有公开函数必须有 docstring，否则直接 comment
- 禁止新增超过 3 层嵌套的条件逻辑
- 涉数据库迁移的文件必须标 DBA review
-  performance：N+1 查询是 blocker，style 问题是 nit
```

它和在 12-01 聊过的「家规进设置页」是同一条演进线的两端：**AGENTS.md 管「怎么写代码」，REVIEW.md 管「怎么挑刺」**——一个是生产规范，一个是验收规范。Kimi 侧也不谋而合：2.9.0 新出的组织策略目录（管理员把 `AGENTS.md`、`rules/*.md`、`config.toml`、`mcp.json` 放进 `/etc/kimi/code`，对该机所有 session 生效）让「家规」从个人配置升级成了组织级下发。三个工具、同一个方向：**规范正在从 prompt 里的软约束，变成文件系统里的硬资产**。

---

## 🥚 彩蛋

- **Salesforce 工牌落地**：12/4 Agent Identity + Agent Memory 正式 GA——agent 有了可审计的正式身份和跨会话记忆。Coworker 用户破 18.5 万。企业侧「非人类身份治理」这波，和 11-28 聊过的安检趋势是同一个故事。
- **Copilot 退休倒计时 6 天**：12/14 大限（12-02 体检过的别再拖），Claude Fable 5 / Haiku 4.5 / Gemini 3.8 Flash / 4 Argon / Grok 4.6 集体谢幕。
- Kimi 2.9.0 顺手把 `/lab` 重整成 **Beta / Experimental 两层**（Prompt prediction 在 Beta，NotifyUser / WaitFor / Tower 在 Experimental），`WaitFor` 这类不再默认开启；TUI 也改默认全屏了，不习惯的 `/settings` 里切回 Regular。
- 想把 hooks 在团队内统一推行？2.9.0 的组织策略目录可以直接塞 hooks 配置——改剧本的剧本，也能统一下发。

---

## 📌 今天记住这个

| 场景 | 一句话 |
|---|---|
| 想偷偷给模型塞上下文 | Kimi SessionStart hook 返回 `additionalContext`（UI 不显示） |
| 统一干预工具参数 | PreToolUse 返回 `updatedInput`，执行前改写 |
| 敏感输出脱敏 | PostToolUse 返回 `updatedToolOutput` 替换结果 |
| 团队 review 规范 | Claude Code 写 `REVIEW.md`，root 通用、子目录可覆盖 |
| 企业统一下发家规 | Kimi 放 `/etc/kimi/code`（Linux），Claude 走 settings 同步 |
