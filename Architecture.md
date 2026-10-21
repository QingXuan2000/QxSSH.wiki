# 架构与代码结构

---

## 总览

QxSSH 是一个单进程、单二进制的 Web 应用。后端用 Go，前端是内嵌的原生 ES Module，无构建步骤。

```
                 ┌────────────────────────────────────────────┐
浏览器 ──HTTP/WS─▶│ httpapi.Gateway（路由 / 权限 / 会话 / 审计）   │
                 └───────┬───────────┬───────────┬────────────┘
                         │           │           │
                  config.Store   sshpool.Pool  tunnel.Registry / proxy.Registry
                  （SQLite+加密）  （SSH 连接池）  （端口转发 / 内网反代）
```

## 目录结构

```
main.go                 入口：参数解析、启动前安全校验、日志、HTTP 服务与优雅退出
internal/
  bootstrap/            运行时装配：组装各组件，负责优雅关闭
  config/               SQLite 配置存储、AES-GCM 加解密、SSH config 解析
  sshpool/              SSH 连接池、跳板链拨号、主机密钥校验、远端 OS 探测
  tunnel/               端口转发注册表（local / remote / SOCKS5）
  proxy/                内网 Web 反向代理注册表
  httpapi/              HTTP / WebSocket API 网关
  webui/                内嵌前端资源（embed.FS）
  logging/              轻量结构化日志器
examples/Examples/      应用开发示例
```

## 后端包职责

| 包 | 职责 |
| --- | --- |
| `bootstrap` | 唯一把组件拼装起来的地方；注册“主机失效 → 停止其转发 / 代理”钩子；统一关闭 |
| `config` | 唯一的数据持久化层；主机的加解密、授权、偏好、定时任务、机密 |
| `sshpool` | 所有远端能力的**唯一出口**；连接池、跳板链、keepalive、失效级联、known_hosts |
| `tunnel` | 端口转发实例的启动 / 停止 / 列举 |
| `proxy` | 内网 Web 反向代理实例的启动 / 停止 / 列举 |
| `httpapi` | 路由、会话、权限判定、审计、各业务端点 |
| `webui` | 用 `//go:embed` 内嵌前端资源 |
| `logging` | 结构化日志与脱敏 |

## 请求生命周期

HTTP 请求经过中间件链：

```
withSecurityHeaders( withAuth( withLogging( withRecovery( mux ) ) ) )
```

1. **安全响应头**：nosniff / SAMEORIGIN / no-referrer。
2. **全局鉴权**（若配置了令牌）：Bearer / query / Cookie，常量时间比较。
3. **请求日志**：仅 `/api/` 路径；>400 或耗时 >1.5s 记为 warn。
4. **panic 恢复**：捕获 panic，记录堆栈（截断 8KiB），返回 500。
5. **路由分发** `sysDispatch`：查表 → 校验会话令牌 → 判权 → 审计 → 调用业务处理。

## 表驱动路由

每个端点注册为 `方法 + 命名空间/方法 + 所需权限` 的表项：

```go
a.sys("GET", "hosts/list", a.handleListHosts)              // 权限 = 路径名归一化
a.sysPerm("POST", "tunnel/start", "", a.handleStartTunnel) // 显式权限（空=handler 内再判）
a.sysPub("GET", "host/version", a.handleInfo)              // 公开，无需会话
```

启动时会遍历非公开且权限非空的条目，校验权限键是否存在于 `permissions.go` 的目录中，**非法即 panic**，保证注册表与权限目录一致。

## 前端结构

```
internal/webui/
  index.html            启动器 / 选主机页
  desktop.html          桌面 Shell
  assets/js/
    core/               基础库：HTTP API 封装、宿主桥工具、i18n、虚拟 DOM、组件库、图表、终端辅助…
    desktop/            桌面 Shell 本体：任务栏、开始菜单、右键菜单、壁纸、图标布局、文件夹
    wm/                 窗口管理器：WindowManager、Window、吸附、应用 iframe 框架
    pages/              独立页面：boot、host-form
    apps/               应用注册表与文案
    icons/              图标（封装 lucide）
    app-bridge.js       应用 iframe ↔ 宿主桌面的 postMessage RPC 桥
    qxssh-sdk.js        对外统一 SDK 门面
  apps/                 内置应用（terminal / files / hosts / tunnels / browser / batch / taskmon / logs / settings / store / systemd）
  assets/language/      宿主 i18n 语言包
```

内置应用与第三方应用使用**同一套 SDK**：通过绝对路径 `/assets/js/**` 引用。

## 数据流示例（打开终端）

1. 桌面向后端 `POST /api/v1/session/mint` 为 `terminal` 应用铸造会话令牌。
2. Terminal 应用携带令牌，建立 `GET /api/v1/ws/term/session?host=<id>&session=<tok>` WebSocket。
3. `sysDispatch` 校验会话与 `term:open` 权限，升级连接。
4. `sshpool.Get(host)` 取连接（必要时经跳板链拨号），开 `session.Shell`，双向桥接 stdin/stdout。
