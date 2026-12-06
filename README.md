# dsh-plugin-craft

DeepSeek Harness（dsh）插件实战手册 skill —— 把「照官方文档做完之后仍然会卡住的部分」
写成可照抄的判据、槽位、服务语义、调试与发布流程。

作者：最中幻想（微信 andyloveanny）
基线：dsh `0.2.2-rc.5`（Windows / desktop profile / Electron host）

## 装到哪里

skill 走文件系统发现根，复制或链接到任一：

- `$DSH_HOME/skills/`（本机：`%USERPROFILE%\.dsh\skills`）
- `<项目>/.dsh/skills`
- `~/.agents/skills`

```powershell
# 链接安装（推荐，仓库更新即生效）
cmd /c mklink /J "%USERPROFILE%\.dsh\skills\dsh-plugin-craft" "F:\study\dsh-plugin-craft"

# 或复制
Copy-Item -Recurse -Force F:\study\dsh-plugin-craft "$env:USERPROFILE\.dsh\skills\dsh-plugin-craft"
```

装完新开一个会话（skill 目录在会话首次请求时加载）。

## 结构

```
SKILL.md                        # 入口：判据、路线、清单
references/
  01-contract-and-wiring.md     # package.json、client manifest、profile 三件套
  02-client-ui-slots.md         # 槽位、ownerProps、token、交互
  03-host-services-and-http.md  # webServer、会话服务、写锁语义、死锁
  04-debug-and-reload.md        # cordis_inspect、热重载矩阵、HMR disposed、ESM 缓存
  05-pitfalls.md                # 编码/PowerShell/代理/gh/清理等 14 条实战坑
  06-verify-and-publish.md      # 三层验证、负控、GitHub 建仓与发布
```

## 来源

- 本次从 0 到发布 `dsh-session-holders`（多端 PID 会话持有面板）的完整过程；
- 运行时源码只读核对：`dsh-session-persistence-jsonl/src/lease.ts`、`win32.ts`、
  `dsh-agent-loop/src/index.ts`、`dsh-agent/src/runtime-types.ts`；
- 运行态探测：`cordis_inspect_query`（host Service/Event、client Slots/Theme）。

## 兼容性

- 实测：dsh `0.2.2-rc.5`，Windows 11，desktop profile。
- 未测：POSIX 平台的进程结束路径、非回环远端访问、其它 profile（web/headless）的差异。
- 服务名与槽名会随 rc 变化：**以你安装的运行时 inspect 结果为准**。

## License

MIT