# 契约与装配

> 基线：dsh 0.2.2-rc.5。以下字段与路径在该版本实测通过。

## 1. package.json（单插件形态）

```json
{
  "name": "my-plugin",
  "version": "0.1.0",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": { "default": "./lib/index.js" },
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "icon": "./icon.svg",
  "files": ["lib", "icon.svg", "README.md", "scripts"],
  "dsh": { "client": { "platform": "web", "immediately": true } },
  "engines": { "node": ">=22" }
}
```

要点：

- `exports` 必须同时暴露 `./client`（client bundle 路由靠它）与 `./package.json`。
- `icon` 放在**顶层**（不是 `dsh.icon`），SVG/PNG ≤ 256 KiB。
- `dsh.client.immediately: true` 让 bundle 首屏就加载；否则要等懒加载时机。
- 不带 `dsh.bundle` 就是「纯 cordis 插件」：安装时靠 patch 里一行 `insert`。
- `author` 支持对象形式；本次发布写的是
  `{"name":"最中幻想","email":"andyloveanny@wechat"}`。

## 2. host 入口

```js
export const name = 'my-plugin'
export const inject = ['webServer', 'sessions', 'sessionPersistence']

export function apply(ctx) {
  // 路由
  const dispose = ctx.webServer.register({
    kind: 'prefix',
    path: '/api/my-plugin',
    handler: async (req, res) => { /* ... */ },
  })
  ctx.effect(() => dispose, 'my-plugin: routes')

  // 定时任务
  const timer = setInterval(() => {}, 3000)
  ctx.effect(() => () => clearInterval(timer), 'my-plugin: heartbeat')
}
```

- `inject` 里**不能写错名字**：写了宿主没有的服务 → 该 entry 永久 pending，boot 日志只有
  `1 entry did not activate`，功能与 UI 一起消失。
- 反过来，用 `ctx.sessions` 却没声明 → apply 开头就抛 `cannot get property without inject`。
- 用 `ctx.get('agents')` 这种可选探测可以不声明，但要做 `undefined` 判断。

## 3. client 入口（手写，无构建）

```js
window.__ModuleLoader__.load({
  id: 'my-plugin',
  factory: function (require) {
    var module = { exports: {} }
    var React = require('react')
    var h = React.createElement

    function apply(ctx) {
      var slots = ctx.get('slots')
      if (!slots) return
      slots.inject('settings.section', function () {
        return slots.register(
          { name: 'settings.section', id: 'my-plugin', order: 46, label: '我的面板' },
          function () { return h(Panel) },
        )
      })
    }

    exports.name = 'my-plugin'
    exports.apply = apply
    exports.inject = ['slots']
    return module.exports
  },
})
```

- `require('react')` 可用；**不要** import 其它第三方库（bundle 里没有打包器）。
- `id` 必须与包名一致（boot 图按包名路由）。
- `slots.inject(slotName, () => slots.register(...))`：inject 的回调返回 disposer。

## 4. 装进 profile 的三件套

profile 目录：`$DSH_HOME/profiles/<name>/`

1) **目录链接**（等价于 `pnpm add link:...`）

```powershell
cmd /c mklink /J "$profile\node_modules\my-plugin" "F:\path\to\my-plugin"
```

2) **依赖声明**（`package.json`）

```json
"dependencies": { "my-plugin": "link:F:/path/to/my-plugin" }
```

3) **挂载行**（`cordis.patch.yml` 末尾）

```yaml
- insert:
    - id: my-plugin
      name: 'my-plugin'
```

三件套齐了才生效：缺 1 → 解析失败；缺 2 → 依赖树不认；缺 3 → 根本不加载。

`scripts/install.ps1` 已把这三步封装；见 [06-verify-and-publish.md](06-verify-and-publish.md)。

## 5. patch 的编辑纪律

- patch 是**整行替换**语义，不是深合并；覆盖已有条目要重述完整 `config`。
- 插入行的 `id` 是加载器身份，改名会让该条目重建（也可以拿来强制重载）。
- 不要在 patch 里重复同一个 `id`。
- **用 node 改 YAML**：PowerShell 的 `Get-Content -Raw | Set-Content` 会按 ANSI 读取
  UTF-8，整份文件的中文全毁（本次真实事故，见 05-pitfalls）。