# Host 服务、HTTP 路由与会话锁

> 服务名以 `cordis_inspect_query`（host / Service）目录为准。下面是本次实际用到并验证过的。

## 1. HTTP 路由

```js
const dispose = ctx.webServer.register({
  kind: 'prefix',                 // 前缀匹配，handler 自己切 route
  path: '/api/my-plugin',
  handler: async (req, res) => {
    const url = new URL(req.url, 'http://127.0.0.1')
    const route = url.pathname.slice('/api/my-plugin'.length)
    // ...
  },
})
ctx.effect(() => dispose, 'my-plugin: routes')
```

- `webServer.getOrigin()` 拿本端 origin（`webServer.port` 在 0.2.2 已不是公开字段，别用）。
- 自己写 JSON 响应（`writeHead` + `end`），宿主不会帮你序列化。
- POST 做同源校验：`new URL(req.headers.origin).host === new URL(origin).host`。
- 需要读 body 时自己拼 `data/end` 并设上限（本次用 64 KiB）。

## 2. 会话相关服务（0.2.2-rc.5 实测）

| 服务 | 关键方法 | 说明 |
|---|---|---|
| `sessions`（`ctx.sessions`） | `list()` / `get(id)` / `create()` | 进程内活着的会话；**store 里有 ≈ 本端打开了它** |
| `sessionPersistence` | `list()` / `stat(id)` / `open(id, 'read'|'write')` | 持久化快照；`open('write')` 被占则抛 `SessionAlreadyOwnedError` |
| `agents` | `get(id)` / `list()` | 运行时 agent；**没有** `dispose()`（实测 `hasDispose: undefined`） |
| `workspaceRegistry` | `archiveSession(id, {stopActivity})` / `unarchiveSession(id)` | 归档/恢复；**不释放写锁** |
| `sessionController` | `create({sessionId,cwd})` / `resolveAgent(id)` / `list()` | Host Remote 背后的实现，可用来造测试会话 |
| `sessionTitle` | `get(session)` | 会话标题折叠；需要 live `Session` 对象 |

`sessionTitle.get()` 只对 live session 有效；非 live 会话的标题要另读日志（本次面板里
未打开的会话显示短 id）。

## 3. 跨进程写锁的真实语义（重点）

- 锁是**内核对象**：POSIX `flock(session.lock)`；Windows 命名信号量
  `Local\dsh-session-lock-<sha256(realpath.toLowerCase())>`。
- **对象里没有持有者 PID**，也没有 owner 文件（Windows 根本没有 lock 文件）。
- 谁持有：session 的 write handle，由 **agent 生命周期**创建/关闭。
- 因此本插件做 PID 归属只能**协作登记**：每个加载插件的 Host 每 3 秒写
  `$DSH_HOME/dsh-session-holders/endpoints/<pid>-<uuid>.json`，内容是
  `pid/profile/port/startedAt/heartbeatAt/sessions[]`。

## 4. 实测结论：归档不释放锁

用真实 Host 自建测试会话（`sessionController.create` + `resolveAgent`）测了三轮：

```
lockBusyAfterResume:      true
lockBusyAfterArchive:     true   （archive 后立即 open('write')）
lockBusyAfterArchive+2s:  true   （延时 2 秒）
lockBusyAfterUnarchive:   true
```

结论：

- **同进程内没有公开 detach 接口**（`Agent` 上无 `dispose/stop`，`agent.ctx` 也无）。
- 归档（含 `stopActivity`）只是隐藏 + 停活动，agent 仍持有写句柄。
- 唯一真释放：**该端进程退出**，或 GUI 自己丢弃会话（无公开 API）。

所以插件里「释放」按钮的诚实实现是：

- 他端：`taskkill /PID n /T /F`（Windows）/ `SIGTERM`（POSIX）→ 锁随进程退出释放；
- 本端：明确告知需要重启，或提供「重启释放」（结束自己进程，二次确认）。

## 5. 死锁陷阱：运行中会话不能 archive(stopActivity)

- 对 **正在跑 turn** 的会话调用 `archiveSession(id, { stopActivity: true })`，
  stop 会等当前 turn 停下；而你在 turn 内部调用 → 双方互等，HTTP 永久挂住。
- 本次第一版就挂死了两次。修法：调用前判断
  `ctx.get('agents').get(id)?.status === 'running'` → 直接返回「先停止」。
- 再给所有可能挂起的会话操作套 `withTimeout(promise, ms, label)`。

```js
function withTimeout(promise, ms, label) {
  let timer
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(`${label} timeout ${ms}ms`)), ms)
    if (typeof timer.unref === 'function') timer.unref()
  })
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer))
}
```

## 6. 探测运行时对象形状

要给未知对象写代码时，先加一个临时 GET 端点把形状吐出来，比猜快：

```js
reflected = {
  own: Reflect.ownKeys(agent).map(String),
  proto: Reflect.ownKeys(Object.getPrototypeOf(agent)).map(String),
  hasDispose: typeof agent.dispose,
}
```

本次靠它确认：`Agent` 有 `session/model/inbox/ctx/lifetimeSignal`，
原型上有 `cancel/whenIdle/status/send/steer`，**没有 dispose**。

## 7. 进程清单（未登记端）

`Get-CimInstance Win32_Process` + 命令行过滤，只留真正的 Host：

```
dsh-launcher | dsh-desktop-host | apps[\\/]cli[\\/]lib[\\/]bin\.js
```

排除 `--type=`（Electron 子进程）、`runner.js`（DSH 自己起的沙箱子进程）、
`Get-CimInstance`（扫描自己）。每条给 `pid/name/profile/command`。