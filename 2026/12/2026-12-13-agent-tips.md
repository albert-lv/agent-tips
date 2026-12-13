# 「agent 的口袋不再默认装钥匙」：银行被 AI agent 集群攻陷的一周，Claude Code 连夜改了默认姿势

> 📅 2026-12-13 · 写给向上和小惠的每日 Agent 技巧

## 🌡️ 今日热点背景

这周安全话题彻底压不住了。财新 12/12 的深度报道把过去三个月的事串成了一条线：10 月黑客组织 CyberCartel 用 Claude、Grok 搭出一套 agent 集群，横扫拉美 400 多家银行和支付平台；同期韩国 16 家主流金融机构被攻破，近 10 万条客户数据泄露，总统下令全国排查；11 月一个"并非高手"的法语操作者靠越狱 agent 连续九天攻击欧洲银行；12 月战火蔓延到香港，保险、八达通接连中招。美国银行和摩根大通已经给客户发话：**别把你的网银密码给任何 AI agent**，出了事自己担责。

几乎同一时间，Claude Code 的 12 月更新连环发里藏了一条很容易被滑过去的改动——**沙箱命令不再默认读取你保存的 SSH / 云账号登录态**（12/9 更新）。把这两个新闻放在一起看，就能看懂 Anthropic 在紧张什么。今天就讲这个。

## 💡 技巧一：认清沙箱新默认——agent 的"口袋"被清空，这是好事

以前 Claude Code 的 macOS/Linux 沙箱里跑命令，是能摸到你 `~/.ssh`、aws/gcp 登录态这些凭证的——沙箱限制的是写入和网络，不是"你的钥匙串"。12/9 起反过来：

```jsonc
// 默认行为变化（无需配置，升级即生效）
// 沙箱命令 → 读不到 ~/.ssh、~/.aws 等已保存的登录态

// 如果某个项目确实需要（比如要 git push 到远程）
{
  "sandbox": {
    "filesystem": {
      "allowRead": ["~/.ssh/id_ed25519.pub"]   // 按文件显式放行
    },
    // 或者团队/个人全盘放开（不推荐，等同旧行为）
    "credentials": { "preset": "none" }
  }
}
```

配套的还有两个同方向的更新：12/11 加了 `sandbox.allowNewRepositories`（macOS，允许沙箱命令在项目内 clone/新建仓库），12/10 起 auto 模式不再自动批准沙箱 Bash 命令（`sandbox.autoAllowBashIfSandboxed` 失效）。

翻译成人话：**工具厂商正在集体默认"agent 不该自带钥匙"**。你自己的 harness 设计也值得跟一波这个思路——agent 进程启动时环境变量里就不该出现生产凭据，需要哪个、临时注入哪个，而不是"反正它在沙箱里，放了也没事"。沙箱是栏杆不是保险柜，这一周全球的银行正在用真金白银学这个课。

## 💡 技巧二：给 agent 工具的「银行对账单」式审计——趁 `claude mcp get` 会打码了

12/11 有个小而实用的改动：`claude mcp get` 现在会把 MCP server 配置里的 secret header、环境变量值显示为 `[REDACTED]`，脚本去读也拿不到真值。这给了你一个安全姿势——**定期对 agent 的工具面做一次只读盘点**：

```bash
# 1. 盘一遍接了哪些 MCP server、各自有什么权限
claude mcp list

# 2. 看配置但不怕屏幕共享/录屏泄露密钥（已自动打码）
claude mcp get <server-name>

# 3. 插件卸载现在会提醒你残留 secrets（12/11），别当耳旁风
```

再加三条从银行血案里抄来的作业：

- **凭证分级**：agent 常跑的目录里不要放 `.env` 生产配置；测试 key 和 production key 分账号，agent 只配前者（银行已经立法甩锅给客户了，你自己对自己可别含糊）。
- **网络出口白名单**：沙箱的网络访问用 `sandbox.network.allowedDomains` 显式列出来，agent 想访问名单外的新主机会在 auto 模式下被问——这正是那些"越狱 agent 九天横扫欧洲"最需要的刹车。
- **MCP server 装前读源码**：第三方便宜 server 的 hooks、启动脚本、`bin/` 目录都值得 30 秒扫一眼，这一步在 Skills Over MCP 公测期（见 12-06）尤其重要——skill 现在可以从 server 端自动下发更新了。

## 🎯 今天记住这个

| 场景 | 动作 |
|---|---|
| 沙箱命令需要读 SSH key | `sandbox.filesystem.allowRead` 按文件放行，别整目录 |
| 审计 agent 工具面 | `claude mcp list` + `claude mcp get`（secret 已打码） |
| agent 网络访问 | `sandbox.network.allowedDomains` 白名单，越界就问 |
| 生产凭据 | 永远不进 agent 的启动环境，测试/生产分账号 |

> 下期预告：Jules 关停进入最后十天倒计时，迁移动作清单安排上。
