# 端口转发与内网 Web 代理

---

## 端口转发（tunnel）

支持三种类型：

| 类型 | 说明 | 监听位置 | 数据流 |
| --- | --- | --- | --- |
| `local` | 本地转发 | 本机（仅回环） | 本机端口 → SSH 通道 → 远端 target |
| `remote` | 远程转发 | 远端 | 远端端口 → SSH 通道 → 本机 target |
| `dynamic` | 动态 SOCKS5 | 本机（仅回环） | 本机端口作为 SOCKS5 代理 → SSH 通道 |

**启动参数**（`POST tunnel/start`）：

| 字段 | 说明 |
| --- | --- |
| `hostId` | 经哪台主机转发 |
| `type` | `local` / `remote` / `dynamic` |
| `bind` | 监听地址（local/dynamic 仅允许回环：`127.0.0.1`/`localhost`/`::1`） |
| `port` | 监听端口（0–65535，0 表示自动） |
| `target` | 目标 `host:port`（local/remote 必填；dynamic 不需要） |

**其它端点**：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST tunnel/start` | `tunnel:start` | 启动 |
| `GET tunnel/list` | `tunnel:list` | 列举 |
| `POST tunnel/stop` | `tunnel:stop` | 停止 |

> 安全：本地 / 动态转发等于在本机开一条通往目标内网的通道，因此只允许绑定回环；本机其它进程与浏览器都能借道。

## 内网 Web 代理（webproxy）

把远端内网的 HTTP(S) 服务**反向代理到本机** `127.0.0.1:<随机端口>`，让浏览器正常访问内网控制台：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST webproxy/start` | `webproxy:start` | 参数：`hostId`、`target`(host:port)、`tls`(bool) |
| `POST webproxy/stop` | `webproxy:stop` | 停止 |

代理会：

- 去除 `X-Frame-Options` / CSP，使页面可在内嵌浏览器中打开；
- 放宽 Cookie（去 `Domain` / `Secure`）；
- 跟随上游重定向（最多 5 次）；
- 抹掉正文中的上游 origin 字符串（仅文本类型，≤8MB）；
- 注入 `X-Forwarded-For: 127.0.0.1` 并删除各类真实 IP 头。

## 对应的应用

- 「端口转发」内置应用：图形化管理转发。
- 「浏览器」内置应用：内置浏览器，用于访问内网 Web 控制台 / 设备面板。

## 典型用法（SDK）

```js
import * as api from '/assets/js/core/qxssh-api.js';

// 本地转发：本机 8080 → 远端 db:5432
await api.sysCall?.('tunnel/start', { hostId, type: 'local', bind: '127.0.0.1', port: 8080, target: 'db:5432' });

// 内网 Web 代理
const wp = await api.startWebProxy(hostId, 'router:80', false);
console.log(wp.url); // http://127.0.0.1:xxxxx
```
