# HTTP / WebSocket API 参考

---

所有 API 位于 `/api/v1/` 下。应用通过这些端点与后端通信（SDK 已封装，见 [SDK：系统 API](SDK-Core-API)）。

## 会话

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/v1/session/mint` | 宿主 | 为某应用铸造会话令牌，返回 `{ token, refreshToken, scope }` |
| POST | `/api/v1/session/refresh` | 宿主/应用 | 使用 refresh token 轮换并换发新的 access token |
| POST | `/api/v1/session/revoke` | 宿主/应用自身 | 撤销会话令牌（应用自身或宿主，跨应用需要 `perm:manage`） |

调用业务端点时用 `X-Qx-Session: <token>` 头或 `?session=<token>` 携带会话令牌。**宿主页面在渲染时被注入宿主令牌**，应用无法自行伪造。

刷新令牌以不透明随机串落库在 `app_refresh` 表。活跃会话上限 256 条（未吊销、未过期的行）：`session/mint` 与 `session/refresh` 每次签发后按 `last_use` 保留最近 256 条，其余行被删除，对应会话的刷新令牌随之失效（已签出的 access token 仍按自身 `exp` 有效，直到过期）。服务启动时也会跑一次同样的裁剪。

## 元信息与语言

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| GET | `host/version` | 公开 | 版本与运行信息 |
| GET | `local/hostinfo` | `local:hostinfo` | 宿主机路径 / 平台信息 |
| GET | `lang/list` | 公开 | 可用语言列表 |
| GET | `lang/negotiate` | 公开 | 语言协商 |
| GET | `perm/catalog` | 公开 | 权限目录（88 项细粒度 Scope） |
| GET | `perm/granted` | `perm:granted` | 当前应用已授予的权限 |
| GET | `prefs` | `prefs:read` | 读取界面偏好 |
| PUT | `prefs` | `prefs:write` | 写入全局界面偏好 |
| GET | `prefs/self` | `prefs:self:read` | 读取应用私有偏好 |
| PUT | `prefs/self` | `prefs:self:write` | 写入应用私有偏好 |

## 主机

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| GET | `hosts/list` | `hosts:read` | 查询受管主机列表 |
| POST | `hosts/create` | `hosts:create` | 创建新主机配置 |
| POST | `hosts/import` | `hosts:import` | 批量导入 OpenSSH 配置文件 |
| POST | `hosts/update` | `hosts:update` | 更新主机连接参数 |
| POST | `hosts/delete` | `hosts:delete` | 删除指定主机 |
| POST | `hosts/test` | `hosts:test` | 网络连通性测试 |
| POST | `hosts/preconnect` | `hosts:preconnect` | 预先连接就绪检测 |
| POST | `hosts/probe` | `hosts:probe` | 深入探测操作系统与环境 |
| POST | `hosts/forget-os` | `hosts:forgetos` | 清除探测结果缓存 |
| POST | `hosts/credential` | `hosts:credential` | 读取明文连接密码与私钥 |

## 终端与执行

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| WS | `/ws/term/session` | `term:open` | 交互式终端（`?host=` `?cols=` `?rows=` `?cwd=`） |
| POST | `exec/run` | `exec:run` / `local:exec` | 一次性命令执行 |
| POST | `exec/stream` | `exec:stream` / `local:exec` | 流式命令执行输出 |
| GET | `exec/status` | `local:exec` | 查询宿主机后台命令运行状态与退出码 |
| POST | `exec/kill` | `local:exec` | 终止宿主机后台命令进程 |
| WS | `/ws/exec/session` | `exec:session` / `local:exec` | 交互 / 子进程双向会话 |

> `exec/run` 等端点在 `host` 为空时在**宿主机**执行，权限判定为 `local:exec`。

## 后台任务与定时

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `job/start` | `job:run` | 启动脱机后台持久化长作业 |
| GET | `job/status` | `job:status` | 查询后台作业状态 |
| GET | `job/output` | `job:output` | 获取后台作业日志输出 |
| POST | `job/kill` | `job:kill` | 强行终止后台作业进程 |
| GET | `job/list` | `job:list` | 查询后台作业列表 |
| POST | `job/remove` | `job:delete` | 删除后台作业记录与元数据 |
| GET | `schedule/list` | `schedule:list` | 查看定时 Cron 任务列表 |
| POST | `schedule/create` | `schedule:create` | 创建定时作业 |
| POST | `schedule/update` | `schedule:update` | 更新定时作业配置 |
| POST | `schedule/delete` | `schedule:delete` | 删除定时作业 |
| POST | `schedule/run` | `schedule:run` | 手动触发定时作业立即运行 |

## 文件与 SFTP

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `files/stat` | `server:stat` | 查询远端文件与目录元数据 |
| GET | `files/list` | `server:read` | 浏览远端目录结构 |
| GET | `files/download` | `server:download` | 读取与下载远端文件内容 |
| POST | `files/mkdir` | `server:mkdir` | 远端创建目录 |
| POST | `files/rm` | `server:delete` | 远端递归删除文件与目录 |
| POST | `files/rename` | `server:rename` | 远端重命名文件或目录 |
| POST | `files/copy` | `server:copy` | 远端复制文件或目录 |
| POST | `files/move` | `server:move` | 远端移动文件或目录 |
| POST | `files/upload` | `server:upload` | 远端上传与写入文件 |
| POST | `files/attrs` | `server:attrs` | 修改远端文件权限位与属主 |

## sudo / 转发 / 网络

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| POST | `sudo/request` | `sudo:request` | Sudo 会话申请提权 |
| POST | `sudo/forget` | `sudo:forget` | 清除内存中的 Sudo 凭据 |
| POST | `tunnel/start` | `tunnel:start` | 启动远端 SSH 端口转发通道 |
| GET | `tunnel/list` | `tunnel:list` | 查询当前运行的端口转发与代理列表 |
| POST | `tunnel/stop` | `tunnel:stop` | 停止指定的端口转发通道 |
| POST | `webproxy/start` | `webproxy:start` | 启动内网 Web 反向代理映射 |
| POST | `webproxy/stop` | `webproxy:stop` | 停止指定的内网 Web 反代 |
| WS | `/ws/net/tcp` | `net:tcp` | 发起原生 TCP 桥接隧道 |
| POST | `net/http` | `net:http` | 服务端代发 HTTP 出向请求 |

## 应用、授权与存储

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| GET | `apps/list` | `apps:list` | 获取本地已安装应用清单 |
| POST | `apps/validate` | `apps:validate` | 校验应用安装包结构与元数据（支持 .qxp 文件、下载链接或 Git 仓库） |
| POST | `apps/install` | `apps:install` | 安装第三方应用（支持 .qxp 文件、下载链接或 Git 仓库） |
| POST | `apps/git-branches` | `apps:validate` | 枚举 Git 仓库的远端分支（内置 go-git 引擎查询远端 ref，不落地克隆，无需系统 git） |
| POST | `apps/uninstall` | `apps:uninstall` | 卸载应用并清理权限 |
| POST | `apps/link` | `apps:link` | 软链接本地开发目录为应用 |
| POST | `apps/enabled` | `apps:toggle` | 启用或禁用目标应用 |
| GET | `perm/grants` | `perm:read` | 查看所有应用的权限分配 |
| POST | `perm/grant` | `perm:grant` | 批量授予指定应用权限 |
| POST | `perm/revoke` | `perm:revoke` | 批量撤销指定应用权限 |
| POST | `perm/clear` | `perm:clear` | 清空指定应用的全部权限 |
| GET | `storage/list` | `storage:list` | 列出应用私有目录文件 |
| GET | `storage/read` | `storage:read` | 读取应用私有文件 |
| POST | `storage/write` | `storage:write` | 写入应用私有文件 |
| POST | `storage/delete` | `storage:delete` | 删除应用私有文件 |
| POST | `storage/mkdir` | `storage:mkdir` | 创建应用私有子目录 |
| POST | `storage/rename` | `storage:rename` | 重命名应用私有文件 |
| GET | `secret/get` | `secret:read` | 读取应用私有加密机密 |
| POST | `secret/set` | `secret:write` | 保存应用私有加密机密 |
| POST | `secret/delete` | `secret:delete` | 删除应用私有机密项 |
| GET | `secret/list` | `secret:list` | 列出应用私有机密键名 |

## 宿主机文件（高危）

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| GET | `localfs/list` | `local:list` | 宿主机本地目录浏览 |
| GET | `localfs/read` | `local:read` | 宿主机本地文件读取下载 |
| POST | `localfs/write` | `local:write` | 宿主机本地文件上传写入 |
| POST | `localfs/mkdir` | `local:mkdir` | 宿主机本地创建新目录 |
| POST | `localfs/rename` | `local:rename` | 宿主机本地重命名文件 |
| POST | `localfs/delete` | `local:delete` | 宿主机本地文件彻底删除 |

## 审计

| 方法 | 端点 | 权限 | 说明 |
| --- | --- | --- | --- |
| GET | `logs/list` | `logs:read` | 分页查询审计日志明细 |
| GET | `logs/settings` | `logs:settings:read` | 查询审计日志配置 |
| POST | `logs/settings` | `logs:settings:write` | 修改审计详细模式与保留期 |
| POST | `logs/verbose` | `logs:verbose` | 快速开关详细审计模式 |
| POST | `logs/archive` | `logs:archive` | 立即打包触发日志归档 |
| POST | `logs/clear` | `logs:clear` | 彻底清空工作区审计日志 |
| POST | `audit/note` | `audit:note` | 记录应用审计备注项 |

## 静态资源与页面

| 路径 | 说明 |
| --- | --- |
| `GET /`、`/index.html` | 启动器页（注入宿主令牌） |
| `GET /desktop.html` | 桌面 Shell（注入宿主令牌） |
| `GET /assets/**` | 前端资源 |
| `GET /api/v1/apps/file/{id}/{path...}` | 应用文件（图标等） |

## 请求约定

- 中间件链：`withSecurityHeaders( withAuth( withLogging( withRecovery( mux ) ) ) )`。
- 全局令牌（若配置）：`Authorization: Bearer`、`?token=` 或 `qx_token` Cookie。
- 请求体严格解析，**未知字段报错**；上限 8 MiB。
- 仅 `/api/` 路径记录请求日志；非回环 + 无令牌时拒绝启动。
- WebSocket 升级校验同源。
