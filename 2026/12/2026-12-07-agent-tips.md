# 2026-12-07 —「一行装插件，报错不装死」：Claude Code 2.1.337 给插件生态松了绑，也给无人值守脚本上了弦

> 今日热点：12 月第一周，Claude Code 三连发（v2.1.335 → 2.1.337，12/4 落地）。插件安装从「注册市场 → 搜名 → 装」三步压缩成一句话，长任务 skill 能扔后台跑；但同版本里藏着一条让 `claude -p` 「宁可报错、不放行」的行为变更——所有拿 Claude Code 跑 CI / 定时任务的人，今天都得看一眼自己的 exit code 处理。

---

## 🧰 技巧一：`/plugin install owner/repo` —— 插件安装从三步并成一句

以前装一个 GitHub 上的插件，要先注册 marketplace、再按 `名字@市场` 装，或者去翻配置。2.1.337 之后，终端里直接：

```text
/plugin install anthropics/claude-code-plugins
/plugin install https://github.com/some-org/some-plugin
/plugin install git@github.com:your-org/your-plugin.git
```

三种地址形态（`owner/repo`、`https://`、`git@`）都行，装完**立即能用**。更顺的是：在另一个终端或用 `SessionStart` hook 装的插件，当前已开的会话也能直接加载，不用再敲 `/reload-plugins`。

**组合用法**：试用阶段用 `/plugin install` 快速验证，确定值得常驻再迁进 marketplace 管版本——探索期和维护期用同一套心智。

⚠️ **安全提醒一句话**：插件能以你的用户权限执行任意代码。装之前花两分钟看看仓库里的 `hooks/`、`.mcp.json` 和 `bin/`，只装你信任的作者的。这条不是吓唬人——Cursor 扩展市场 10 月才被投过毒。

## 🧰 技巧二：skill 进后台 + `claude -p` 的 fail-closed——自动化用户的五分钟体检

**先说好用的**：Desktop / 云端 / Remote Control 会话里，跑着的 skill 现在可以「Run in background」——研究、多步审计这种分钟级的 skill 不再卡住你的会话，你可以继续干别的，回头收结果。不想让某个 skill 后台跑？在它的 frontmatter 里写 `background: false`，行为跟以前一样。

**再说有牙齿的**：2.1.337 里，`claude -p` 和 Agent SDK 运行在 auto 模式下遇到**无法校验的操作**时，现在直接 `is_error: true` + **exit 1**（以前会安静放行）。也就是说：你那个凌晨 3 点跑的定时任务，如果 auto 模式拿不准某个操作，它现在会**大声挂掉**，而不是默默半个任务跑完装作成功。

- 用 `claude -p` / SDK 跑 CI、cron、GitHub Actions 的：**今天就去检查你的 exit code 处理**，非零退出时有没有报警、有没有重试。
- 确实需要旧的宽松行为：设 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 退回。
- 顺手修个旧伤：v2.1.333 曾引入一个变更——`--allowedTools` / `--tools` 后面跟**多个引号值**会直接拒绝启动；而 `--allowedTools` 里写了旧工具名或裸 `*` 会把启动卡死的 bug，已在 2.1.337 修复。老脚本里这两种写法都 grep 一遍。

## 🥚 彩蛋

- 装完插件别忘 `/plugin` 看 Installed 页确认 **scope**（user / project / local）——project 级会影响你的协作者。
- 想卸载：`claude plugin uninstall <plugin>` + 重启已开的会话（它们还在内存里跑着旧插件）。
- 三连发里还夹着 v2.1.335 的 `claude mcp add --web <name> <url>`：远程 MCP 服务器可以直接加成 claude.ai 账户连接器，终端里一条龙。

---

## 📌 今天记住这个

| 场景 | 一句话 |
|---|---|
| 快速试插件 | `/plugin install owner/repo`，装完即用 |
| 长任务 skill | 后台跑；想留住会话就 frontmatter 写 `background: false` |
| CI / 定时任务 | auto 模式校验不了 → exit 1，检查报警链路；旧行为用 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` |
| 老脚本体检 | grep `--allowedTools` 的多引号写法和旧工具名 |
| 装插件前 | 读 `hooks/`、`.mcp.json`、`bin/`，只信认识的作者 |
