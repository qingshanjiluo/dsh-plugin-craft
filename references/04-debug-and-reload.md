# 调试与热重载

## 1. cordis_inspect_* 是首选侦察工具

```
cordis_inspect_list()                       # 有哪些 provider
cordis_inspect_query(host,   Service, listService, {})              # 服务目录
cordis_inspect_query(host,   Service, listService, {service:"sessions"})  # 单个契约
cordis_inspect_query(host,   Event,   listEvents, {})                # 事件目录
cordis_inspect_query(client, Slots,   listSubTree, {root:"settings.section"})
cordis_inspect_query(client, Service, listService, {})              # 客户端服务（layout/locale/slots/theme…）
```

价值：**不用猜服务名和槽名**，也不用读几十万行压缩产物。
`selected.occupants` 能直接证明「你的条目到底有没有注册成功、是不是 active」。

注意：client 查询需要页面在线；页面刷新/断开时会返回
`no connected Harness page`，刷新页面再查即可。

## 2. 热重载到底什么时候生效

实测矩阵（desktop profile，`patchReload: live`）：

| 做了什么 | 运行态是否变化 |
|---|---|
| 追加注释到 `cordis.patch.yml`（内容变、结构不变） | **有时**会 reload，有时不动 |
| 改 `insert` 里的 `id` | 通常触发条目重建 |
| 加/删 `disabled: true` | 触发卸载/装载 |
| 改 `package.json` 依赖 | 首次安装时触发整体 reconcile |
| **只改插件 lib/*.js** | 不保证；HMR 活着才有 |
| HMR 已 disposed | **任何文件都不生效**，只能重启一次 |

判断 HMR 是否活着：看 boot 日志里的
`config reload at %C failed` + `Error: HMR is disposed`（本次真实日志）。
一次失败的 config reload 就会让 HMR 永久 disposed——之后只能重启。
重启后 HMR 恢复，后续又可以用 patch 改动触发重载。

## 3. 代码改了但路由 404 怎么判

```powershell
Invoke-WebRequest "http://127.0.0.1:59452/api/my-plugin/ping"
```

- 200 → 新代码在跑；
- 404 → 旧代码还在（entry 没重建），或路由 path 写错；
- 连接超时 → 大概 deadlock（见 03 的 5 节）。

再交叉验证：`/status` 里放一个每次 apply 都重新生成的 `instance`（uuid）和
`startedAt`。**instance 变了** = 插件真的重建过；没变 = 只是你以为它重载了。

## 4. ESM 缓存

- 同 URL 的 `import()` 命中的是 Node 模块缓存，插件文件改动**不一定**反映到运行态。
- Cordis 加载器在重建条目时通常能拿到新内容（本次 `scan` 路由两次迭代都生效），
  但**不要依赖**它；验证永远用 `instance` + 行为，不要用「文件改了就一定生效」。

## 5. 强制重载的安全做法（本次用的）

```js
// F:\study\tmp-reload.mjs
import { readFileSync, writeFileSync } from 'node:fs'
const p = process.env.USERPROFILE + '/.dsh/profiles/desktop/cordis.patch.yml'
const text = readFileSync(p, 'utf8')
const re = /(    - id: my-plugin\r?\n      name: 'my-plugin'\r?\n)/
const m = re.exec(text)
writeFileSync(p, text.replace(re, m[1] + '      disabled: true\n'), 'utf8')
await new Promise(r => setTimeout(r, 3500))
const after = readFileSync(p, 'utf8')
writeFileSync(p, after.replace(/\s+disabled: true\r?\n/, '\n'), 'utf8')
```

- 失败过两次的原因：用 PowerShell 字符串替换时 `` `$1 `` 被当变量、CRLF 未匹配。
  **改 YAML 一律用 node + `\r?\n` 正则**。
- 也可以直接改 `id`（`my-plugin` → `my-plugin-probe`），条目重建，之后改回来。

## 6. 日志在哪

`$DSH_HOME/logs/startup-*.log`（每次启动一个）。查：

```powershell
Select-String -Path $log -Pattern "did not activate|failed to load|HMR is disposed|SyntaxError"
```

- `N entry did not activate` = inject 名字错 / 依赖解析失败；
- `plugin tree failed to load` = entry 代码 throw。

## 7. 客户端断言「槽位真的注册了」

```
cordis_inspect_query(client, Slots, listSubTree, {root:"settings.section"})
→ selected.occupants 里出现 {"registrant":"my-plugin","id":"...","order":46,"active":true}
```

这是比截图更硬的证据（也解决了「用户不刷新页面就看不到」的问题：
注册发生在客户端内核，页面加载即注册）。