# 05 官方 daemon 生命周期

## 两种模式

| 模式 | 行为 | 适合 |
| --- | --- | --- |
| 普通 stdio | SSH 断开后 app-server 进程结束，运行中的任务可能中断 | 临时试用、桌面端开发 |
| 官方 daemon | app-server 常驻，手机重连后继续查看任务 | 手机长期使用 |

手机 App 会优先检测：

```text
~/.codex/app-server-control/app-server-control.sock
```

存在 socket 且 `codex app-server proxy --help` 可用时，App 会通过 proxy 连接官方 daemon。

## 启用

在 Codex SSH 主机的登录 shell 中执行：

```bash
codex app-server daemon bootstrap
codex app-server daemon version
```

检查：

```bash
test -S "$HOME/.codex/app-server-control/app-server-control.sock" && echo ready
```

`bootstrap` 负责安装并启动 detached 托管进程，但它**不是** macOS LaunchAgent 或 systemd 开机自启。需要重启后自动启动时，额外配置用户登录启动项，或每次登录后执行：

```bash
codex app-server daemon start
```

## 常用命令

```bash
codex app-server daemon version
codex app-server daemon start
codex app-server daemon restart
codex app-server daemon stop
```

停止 daemon 会中断正在使用它的任务。执行 `restart` 前先确认没有重要任务在运行。

## 验证手机走的是 daemon

在主机上查看进程：

```bash
ps aux | grep 'codex app-server'
```

手机连接时应该能看到：

```text
codex app-server proxy
```

而不是新启动的：

```text
codex app-server --listen stdio://
```

## 和 CodexHub daemon 的关系

CodexHub 的 `ws://127.0.0.1:14631` 是另一套 WebSocket 服务，不是手机 App 使用的官方 daemon 入口。

- App 当前只识别官方 `app-server-control.sock`。
- 不要为了让手机连接 CodexHub 而直接暴露 14631 端口。
- 两套 daemon 不要同时打开同一个会话；可能出现 writer lock。
- 官方 daemon 和 CodexHub 可以同时运行，但要注意线程锁和资源占用。

## 关闭和故障处理

```bash
codex app-server daemon stop
test -S "$HOME/.codex/app-server-control/app-server-control.sock" && echo still-running
```

如果 socket 存在但 App 一直不能恢复，先重启 daemon，再重新连接 App。若 daemon 版本与 CLI 不一致，用 `daemon version` 检查。
