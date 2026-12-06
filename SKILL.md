---
name: dsh-plugin-craft
description: >
  DeepSeek Harness（dsh）插件实战手册：从 package.json 契约、profile/patch 装配、
  inject 服务声明，到 client 半部手写 ModuleLoader bundle、真实插件槽位（settings.section /
  conversation.input.dock / sidebar.workspaces.session.row.action）、宿主 HTTP 路由、
  会话锁语义、cordis_inspect 调试、热重载与 HMR disposed、ESM 缓存、文件编码与
  PowerShell 踩坑、离线 mock 测试与真宿主验证、GitHub 发布。适用于「要给 dsh 写插件 /
  加设置页或侧栏按钮 / 插件装了不生效 / 热重载不生效 / 槽位名字对不对 / 发布插件包」。
  基于 dsh 0.2.2-rc.5 的真实开发与排障记录（含一次完整多端会话持有插件从 0 到发布）。
license: MIT
metadata:
  baseline: dsh 0.2.2-rc.5 (Windows, desktop profile, Electron host)
  source: F:\study\dsh-session-holders 实战
---

# dsh 插件实战手册

本 skill 只写**能直接照抄的东西**和**踩出来的事实**。概念地图以官方 `make-dsh-plugin`
与运行时 `dsh-client-*` 源码为准；这里补的是「照文档做完之后仍然会卡住的那部分」。

## 什么时候用

- 要给 dsh 加一个工具、一个设置页、一个侧栏按钮、一个 HTTP 端点；
- 插件装了但面板不出现 / 路由 404 / 槽位没注册；
- 改了插件代码但运行态没变化（热重载、ESM 缓存、HMR disposed）；
- 要把插件发到 GitHub（或 npm / dsh 市场）。

## 30 秒路线（照做能跑通）

1. **先探槽位，再写 UI**：`cordis_inspect_query`（client / Slots）拿真实槽名和 ownerProps，
   不要凭记忆写 `settings.section`、`conversation.input.dock` 之外的任何名字。
2. **零依赖最稳**：host 只 import `node:*`；不要 import `@deepseek-ai/*`
   （pnpm 隔离下解析不可靠，profile 里可能根本没有该包）。
3. **客户端手写 bundle**：不需要 esbuild，一个 `lib/client.js` + `window.__ModuleLoader__.load` 即可。
4. **装进 profile**：junction + `link:` 依赖 + `cordis.patch.yml` 插入行（三件套，缺一不生效）。
5. **验证三件套**：`node --check` → 假 ctx 离线测试 → 真宿主 `curl` 路由 + inspect 槽位。
6. **改代码不生效**：先看 HMR 是否 disposed；能热重载就改 patch 结构触发，不能就重启一次。

## 判据（用错一条就白干）

| 问题 | 判据 |
|---|---|
| 要不要 `dsh.bundle`？ | 只在「一个包要带多行 assemble 给别人装」时需要；单插件直接 patch insert |
| client half 必须构建吗？ | 不必。`window.__ModuleLoader__.load({id, factory})` 手写可行 |
| inject 写什么？ | 只写 `ctx.xxx` 里真用到的服务名；用 `ctx.get()` 探测的可以不写 |
| 服务名从哪来？ | `cordis_inspect_query` host/Service 目录，**不要猜** |
| 槽位名从哪来？ | client/Slots 树 + `selected.catalog.ownerProps` |
| 状态放哪？ | 跨端共享 → host 侧文件/服务；纯展示 → client 本地 state |
| 要不要 restart 才能生效？ | 见 `references/04-debug-and-reload.md` 的矩阵 |

## references 索引

| 文件 | 回答什么 |
|---|---|
| [01-contract-and-wiring.md](references/01-contract-and-wiring.md) | `package.json` 契约、client manifest、profile 三件套装配、inject 与 ctx.get |
| [02-client-ui-slots.md](references/02-client-ui-slots.md) | 手写 ModuleLoader bundle、可用槽位、ownerProps、样式 token、confirm/open 用法 |
| [03-host-services-and-http.md](references/03-host-services-and-http.md) | `webServer.register`、会话/持久化/agent 服务、跨进程写锁语义与 pid 归属 |
| [04-debug-and-reload.md](references/04-debug-and-reload.md) | `cordis_inspect_*` 用法、热重载触发条件、HMR disposed、ESM 缓存、强制重载手法 |
| [05-pitfalls.md](references/05-pitfalls.md) | 编码/文件写入、代理与 fetch、死锁、gh 命令、junction 被清理等实战坑 |
| [06-verify-and-publish.md](references/06-verify-and-publish.md) | 三层验证、负控、图标、GitHub 建仓推送、tag/release 与更新检查 |

## 交付清单（每次照勾）

- [ ] `package.json`：`name` / `type: module` / `main` / `exports["."]` / `exports["./client"]` /
      `icon` / `files` / `dsh.client {platform: web, immediately: true}`
- [ ] host：`export const name`、`export const inject`、`export function apply(ctx)`，
      路由用 `ctx.effect(() => dispose, label)` 托管
- [ ] client：`inject = ['slots']`，三个槽注册（设置页 / dock / 侧栏行）
- [ ] 安装：junction 到 `<profile>/node_modules/<name>` + `link:` 依赖 + patch insert 行
- [ ] 验证：`node --check` 两个文件；离线 mock 测试 PASS；真宿主路由 200；inspect 显示
      `registrant` 为本插件
- [ ] README：作者、安装（GUI 与 CLI 分开）、释放/权限语义、限制、兼容性（写实测版本+日期）
- [ ] 发布：`git init` → 本地 `user.name` → `gh repo create --source . --remote origin --push`
      → tag + release（让更新检查走 release 路径）

## 一条最重要的经验

**先证伪，再交付。** 本次「一键释放写锁」的需求，直觉做法（archive + unarchive）看起来对，
实测 `open(id,'write')` 在归档后立即、2 秒后、反归档后**都仍然 busy**；真正可行的是
「结束持有进程」。把这个结论写进 README 并给出数据，比交一个假按钮有价值。