# 验证与发布

## 1. 三层验证（一层都不能省）

| 层 | 做什么 | 失败长什么样 |
|---|---|---|
| L1 语法 | `node --check lib/index.js && node --check lib/client.js` | 直接报错 |
| L2 离线行为 | 假 ctx 跑 host 路由（见下） | 路由/逻辑错，真宿主里难定位 |
| L3 真宿主 | `curl` 路由 + `cordis_inspect` 槽位 + 页面验收 | 装配、inject、热重载问题只在这一层暴露 |

**L2 假 ctx 模板**（本次 `scripts/test-release.mjs` 的骨架）：

```js
const ctx = {
  webServer: { getOrigin: () => 'http://127.0.0.1:59555', register: (d) => { route = d; return () => {} } },
  sessions: { list: () => [session] },
  sessionPersistence: { list: async () => [snapshot] },
  workspaceRegistry: { archiveSession: async () => {}, unarchiveSession: async () => {} },
  effect: (fn) => fn(),
  get: (key) => ({ agents: { get: () => undefined } })[key],
  logger: { info: () => {} },
}
apply(ctx)
await route.handler(fakeGet('/api/x/status'), fakeRes())
```

> mock 只能证明**逻辑**，不能证明注入/装配——L3 必须有。

## 2. 负控（证明日志是「有意义的干净」）

- 故意把 inject 写错一个服务名 → 确认 boot 日志出现 `did not activate`；
- 故意访问不存在的路由 → 确认 404（而不是 200 空 JSON）；
- 换个「故意失败」的输入 → 确认返回明确 error。

负控响过之后，「干净日志」才算证据。

## 3. L3 具体命令

```powershell
# 路由
Invoke-WebRequest "http://127.0.0.1:59452/api/my-plugin/status?limit=1" -UseBasicParsing

# 槽位（client inspect，页面必须在线）
# cordis_inspect_query(client, Slots, listSubTree, {root:"settings.section"})
# → occupants 里 registrant = my-plugin, active = true
```

真宿主验证时注意隔离：自动回归可另起临时 home + 随机端口；**手动验收用持久私有 profile + 稳定端口**，不要拿主 GUI 当沙盒（本次所有验证都在主 GUI 上做，通过只改自己的空测试会话来降低风险）。

## 4. GitHub 发布流程（本次实测）

```powershell
cd F:\study\my-plugin
git init -b main
git config user.name "最中幻想"
git config user.email "andyloveanny@users.noreply.github.com"
git add -A
git commit -m "feat: ..."
gh repo create <owner>/<repo> --public --source . --remote origin --push --description "..."
# topics（可选）
gh api -X PUT /repos/<owner>/<repo>/topics -f 'names[]=dsh-plugin' -f 'names[]=deepseek-harness'
# tag + release（让「检查更新」走 release 路径）
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0
gh release create v0.1.0 --title "..." --notes "..."
```

验证：

```powershell
gh repo view <owner>/<repo> --json nameWithOwner,visibility,url,pushedAt
gh api /repos/<owner>/<repo>/contents --jq '.[].path'
gh api /repos/<owner>/<repo>/commits --jq '.[].commit.author.name'
```

## 5. 插件里的「检查更新」写法

host 侧新增 `GET /update`：

1. 读 `../package.json` 的 `version` 与 `repository`（解析出 `owner/repo`）；
2. `node:https` 请求 `releases/latest`（先）→ `tags?per_page=1`（回退）；
3. 版本比较用「按 `.`/`-` 切段、数字段按数值比」；
4. 无论成功失败都返回 `repoUrl`，UI 永远能点 Star / 打开仓库。

实测返回：

```json
{"ok":true,"current":"0.1.0","latest":"0.1.0","hasUpdate":false,
 "repo":"owner/repo","url":"https://github.com/owner/repo/releases/tag/v0.1.0",
 "source":"release"}
```

## 6. README 必含

- 一句话定位 + 痛点；
- 安装（GUI 优先，CLI 次之，给可复制命令）；
- 释放/权限/危险操作的真实语义（含「做不到」的部分与实测数据）；
- 限制（未登记端、单进程锁、未测平台）；
- **兼容性**：实测 dsh 版本 + 日期 + 未测边界；
- **插件管理**：卸载步骤；
- 作者与仓库入口（Star 邀请放在这里和面板顶部各一次即可，不要再塞）。

## 7. 交付后仍要留证据

- 路由 JSON（含 instance/version）；
- `cordis_inspect` 的 occupants 片段；
- 离线测试的最后一行 `ALL PASS`；
- git 的 `HEAD == origin/main` 与远程作者名。

这些是「做完了」和「我以为做完了」的分界线。