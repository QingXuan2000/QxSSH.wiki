# 终端与命令执行

---

## Web 终端

- 通过 WebSocket `GET /api/v1/ws/term/session` 建立，前端用 xterm.js 渲染。
- 支持多标签、分屏、会话保存与自动重连（由「终端」应用提供）。
- 参数：`host`、`cols`、`rows`、`cwd` 等。
- 需要 `term:open` 权限。
- 并发长连接有上限（`wsMaxSessions = 64`），超限返回 503。

终端打开流程：窗口创建 → 会话建立 → PTY 尺寸协商 → 双向数据泵（stdin/stdout）→ 关闭时释放 SSH 会话。

## 命令执行（一次性 / 流式）

- **远端执行**：需要 `exec:run`（单次执行）或 `exec:stream`（流式执行）。
- **本机宿主执行**：`host` 为空时在运行 QxSSH 的机器上执行，需要 `local:exec`。
- 端点：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST exec/run` | `exec:run` / `local:exec` | 执行并一次性返回结果（含退出码、stdout、stderr、耗时） |
| `POST exec/stream` | `exec:stream` / `local:exec` | 流式返回输出（SSE 式分块） |
| `GET exec/status` | `local:exec` | 查询宿主机后台命令执行状态与退出码 |
| `POST exec/kill` | `local:exec` | 终止宿主机后台命令进程 |
| `WS /ws/exec/session` | `exec:session` / `local:exec` | 通过 WebSocket 执行（支持交互 / 本机子进程） |

- 关键限制：默认超时 30s（最大 300s），stdin 上限 1MiB，输出上限 1MiB。

## 后台任务（job）

把进程元数据写在远端 `~/.qxssh/jobs` 下，通过文件协议查询，不依赖长连接：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST job/start` | `job:run` | 启动后台任务 |
| `GET job/status` | `job:status` | 查询状态 |
| `GET job/output` | `job:output` | 读取输出（支持 offset / limit） |
| `POST job/kill` | `job:kill` | 发送信号（如 `TERM`）终止任务 |
| `GET job/list` | `job:list` | 列出任务 |
| `POST job/remove` | `job:delete` | 删除任务记录 |

后台任务需要 `job:run`、`job:status`、`job:output`、`job:kill`、`job:list`、`job:delete` 等细粒度权限。

## 典型用法（SDK）

```js
import { sh, run, stream, startJob, followJob } from '/assets/js/core/appkit.js';

// 一次性执行（自动处理 sudo 提权、错误码）
const out = await sh(hostId, ['ls', '-la', '/etc']);

// 解析 JSON / 行 / 表格
const data = await runJSON(hostId, ['cat', '/etc/os-release']);

// 流式
await stream(hostId, ['tail', '-f', '/var/log/syslog'], { onChunk: (c) => console.log(c) });

// 后台任务 + 跟随输出
const job = await startJob(hostId, ['long-running', '--task']);
await followJob(hostId, job.id, { onLine: (l) => console.log(l) });
```

详见 [SDK：执行与网络工具](SDK-Toolkit)。
