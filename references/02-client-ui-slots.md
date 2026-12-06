# 客户端 UI 与槽位

> 槽名与 ownerProps 都以 `cordis_inspect_query`（client / Slots）的**当前**运行态为准。
> 下面是 0.2.2-rc.5 实测存在且用得上的几个。

## 1. 先查，再写

```
cordis_inspect_query(platform: "client", provider: "Slots", method: "listSubTree", input: {root: "settings.section"})
```

返回里关键字段：

- `selected.kind`：`list` 可多条注册；`single` 会被覆盖；`keyed` 要 `key`。
- `selected.registration`：你们能传的字段（一般 `id` 必填，`order`/`label` 可选）。
- `selected.catalog.ownerProps`：组件收到的业务 props（**这一项最容易被忽略**）。
- `selected.occupants`：已占位的 id，选一个不冲突的。

## 2. 常用槽位（0.2.2-rc.5）

| 槽位 | scope | 用途 | ownerProps |
|---|---|---|---|
| `settings.section` | root | 设置面板里一整页 | `{ close }` |
| `conversation.input.dock` | session | 输入框上方常驻条（可放提示/角标） | 标准 props + `sessionId` |
| `conversation.composer.dock` | session | 输入框卡片下方环境条 | 同上 |
| `sidebar.workspaces.session.row.action` | root | 侧栏每个对话行 hover 的按钮 | `{ sessionId, displayTitle }` |
| `sidebar.workspaces.session.menu.item` | root | 侧栏对话行「…」菜单项 | 行上下文 |
| `sidebar.footer.action` | root | 侧栏底部动作（设置旁） | 无 |
| `settings.plugins.tab` | root | Plugins 设置页里一页 | `{ close }` |

`settings.section` 与 `sidebar...row.action` 都是 `list`：注册多了会按 `order` 排序。

## 3. 注册形状

```js
slots.register(
  { name: 'sidebar.workspaces.session.row.action', id: 'my-release', order: 150, label: '释放' },
  function (props) { return h(RowButton, props) },
)
```

- `label` 是导航/悬停的可见文案来源之一，也用于 a11y。
- 行内按钮不需要处理冒泡，点击不会触发行跳转（槽位说明里写明了）。

## 4. 样式：只用 token

```js
var S = {
  card: {
    border: '1px solid var(--dsw-alias-border-l1)',
    background: 'var(--dsw-alias-bg-layer-3)',
    borderRadius: 10,
    padding: '10px 12px',
  },
  text: { color: 'var(--dsw-alias-label-primary)' },
  muted: { color: 'var(--dsw-alias-label-secondary)' },
  error: { color: 'var(--dsw-alias-state-error-primary)' },
}
```

实测可用的 token：`--dsw-alias-bg-layer-1/2/3`、`--dsw-alias-border-l1`、
`--dsw-alias-label-primary/secondary/tertiary`、`--dsw-alias-state-error-primary`。

**不要**写死主题色、不要定义自己的深色主题（宿主会切主题）。

## 5. hooks 与交互

- 组件内可用 `React.useState/useEffect/useCallback`。
- 定时刷新：`useEffect` 里 `setInterval(tick, 4000)`，返回清理函数。
- 打开外链：`window.open(url, '_blank', 'noopener')`；宿主内也可用 `<a target="_blank">`。
- 二次确认：`window.confirm(...)`；提示：`window.alert(...)`。
- 共享缓存：模块级对象 + TTL（避免每个行组件各发一次请求）。

```js
var cache = { ids: {}, at: 0, pending: null }
function loadHeld() {
  if (Date.now() - cache.at < 8000) return Promise.resolve(cache.ids)
  if (cache.pending) return cache.pending
  cache.pending = fetch('/api/my-plugin/status?heldOnly=1')
    .then(function (r) { return r.json() })
    .then(function (d) { cache.ids = d.ids || {}; cache.at = Date.now(); cache.pending = null; return cache.ids })
  return cache.pending
}
```

## 6. 设置页在面板里的落地

- `settings.section` 的组件渲染在设置面板内容列；`close` 可用于跳出设置。
- 页面标题来自注册的 `label`；不需要额外声明 icon（`settings.section.icon` 可选）。
- 若放「关于/Star/更新」这类卡片，放在页面顶部第一屏最有效。