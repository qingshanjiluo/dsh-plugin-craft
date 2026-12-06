# 实战坑清单

每条都来自这次真实开发（dsh 0.2.2-rc.5 / Windows / desktop profile / Electron）。

## 1. 文件编码：PowerShell 会毁中文

```powershell
# 千万不要这样改含中文的 YAML/JSON/JS
(Get-Content $p -Raw) -replace 'a','b' | Set-Content $p -Encoding utf8
```

`Get-Content -Raw` 在 Windows PowerShell 5 里按 ANSI(GBK) 读 UTF-8 → 整份文件中文变乱码；
本次 `cordis.patch.yml` 就这样被写过一次，只能从备份恢复。

正确做法：

```js
// node 读写，UTF-8 全程
const t = fs.readFileSync(p, 'utf8')
fs.writeFileSync(p, t.replace(/.../g, '...'), 'utf8')
```

复原建议：改之前 `Copy-Item` 一份 `.bak-<时间戳>`；发现乱码立刻用备份 + node 重放改动。

## 2. PowerShell 字符串替换的 `$1`

- `-replace "pattern", "`$1`n..."` 里反引号转义极易写错（`$1` 当成变量）。
- 用 node 或 `[regex]::Replace`；别在 PowerShell 里做复杂替换。

## 3. 宿主 fetch 走 SOCKS 代理 → 直连可用

现象：插件里 `await fetch('https://api.github.com/...')` 失败或超时；
Shell 里 `Invoke-WebRequest https://api.github.com/rate_limit` 返回 200。

原因：DSH 装配了代理（`all_proxy` 是 SOCKS，不被支持 → 行为不可预期）。
解法：host 内用 `node:https` 自己发请求，绕开全局 dispatcher：

```js
import { request as httpsRequest } from 'node:https'
```

本次 `/update` 从「不可达」变成能读 release（返回 `source: "release"`）。

## 4. 会话操作会死锁

对运行中的会话 `archive(stopActivity)` → 等当前 turn → 你在 turn 里 → 互等。
表现：HTTP 请求永远不返回（两次把工具调用熬到超时）。
对策：先查 `agent.status === 'running'` 直接拒绝；所有会话操作套 `withTimeout`。

## 5. 「归档能释放锁」是错的

见 [03-host-services-and-http.md](03-host-services-and-http.md) 第 4 节的三组实测数据。
不要在 README 里写「归档后 agent 卸载、锁释放」——本次第一版这么写，后来被自己的探针打脸。

## 6. inject 少写/写错都是致命错误

- 少写：`cannot get property without inject`（apply 立即抛）。
- 写错/宿主没有：entry 永久 pending，UI 和工具一起消失，boot 日志只有一行 warning。
- 三件套（junction / link 依赖 / patch 行）缺任何一件，表现都是「装不上但看不出来」。

## 7. 槽位名不要凭记忆

- `conversation.input.dock` 是「输入框上方」，`conversation.composer.dock` 是「卡片下方」，
  名字相近、位置不同；写错不会报错，只是不显示（list 槽允许任意 id）。
- 行按钮的组件要读 `props.sessionId`——它来自 `SessionRowOwnerProps`，不是 `props.session.id`。

## 8. 页面刷新 ≠ 插件重载

- 改 host 代码：刷新页面无用；
- 改 client 代码：需要刷新页面才能拿到新 bundle；
- 两者都不等于「插件 entry 重建」。

## 9. junction 会被 pnpm 清理

`pnpm install` / `add` 可能重建 `node_modules`，手工 junction 消失。
把 `scripts/install.ps1` 放进仓库，出问题重跑一次。

## 10. gh api 在 PowerShell 的引号

```powershell
gh api /repos/o/r/commits --jq ".[0].sha"     # 双引号：会传两个参数 → 报 accepts 1 arg
```

应使用单引号包裹 jq 表达式，或改用 `--template`：

```powershell
gh api /repos/o/r/commits --jq '.[0].sha'
```

本次多次因为 PowerShell 把 jq 表达式拆开而误报失败，实际 API 正常。

## 11. git 作者与全局配置

`git config --global user.name` 可能是别人的名字。发布仓库前在你的仓库目录里设本地作者：

```powershell
git config user.name "最中幻想"
git config user.email "andyloveanny@users.noreply.github.com"
```

`gh repo view --json ...` / 远程 `commits[].commit.author.name` 可验证。

## 12. 删除前先看解析路径

本次删测试会话目录前都先打印 `(Resolve-Path $dir).Path` 再删；
删除用户数据的操作只对**自己造的测试产物**做，且先展示路径与文件清单。

## 13. 图标要真的看一眼

- 36×36 透明画布、主体在 8..28、显式填色（SVG 作为 `<img>` 不继承 currentColor）；
- 别用 README 截图当图标；`files` 白名单要包含图标。

## 14. 不要把「假动作」做成按钮

本次「本端释放」如果是「归档」冒充释放，用户点完锁还在。
诚实按钮 + 明确文案（「重启释放」+ 二次确认）比好看的假按钮更值钱。