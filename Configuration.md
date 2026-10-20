# 配置与命令行

---

## 配置目录

默认位于用户配置目录下的 `qxssh`，可用 `-conf` 覆盖：

| 系统 | 默认路径 |
| --- | --- |
| Windows | `%AppData%\qxssh` |
| macOS | `~/Library/Application Support/qxssh` |
| Linux | `~/.config/qxssh` |

目录布局：

```
<配置目录>/
  data.db             SQLite 数据库（主机、授权、偏好、定时任务、机密、meta）
  known_hosts         TOFU 主机公钥记录（OpenSSH 格式）
  logs/               运行日志（-log-file auto 时写这里）
  apps/               已安装 / 开发模式链接的第三方应用
  appdata/            各应用私有存储与审计日志
    <app-id>/           应用私有存储目录
    logs/               审计日志与归档
```

## 命令行参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `-addr` | `127.0.0.1:8800` | HTTP 监听地址 |
| `-conf` | 用户配置目录下 `qxssh` | 配置目录 |
| `-open` | `false` | 启动后自动打开浏览器 |
| `-log-level` | `QXSSH_LOG_LEVEL` | 日志级别 |
| `-log-file` | `QXSSH_LOG_FILE` | 日志文件路径，`auto` 表示约定路径 |
| `-auth-token` | `QXSSH_AUTH_TOKEN` | 全局鉴权令牌 |

## 环境变量

- `QXSSH_AUTH_TOKEN`、`QXSSH_LOG_LEVEL`、`QXSSH_LOG_FILE`（含义同对应参数）。

## 日志

- 级别：`debug` / `info`（默认）/ `warn` / `error` / `silent`。
- 文件输出超过 8MB 时按 `路径.时分秒` 轮转。
- 键值对输出时按键排序；`password`、`token`、`secret`、`key`、`cookie` 等敏感键自动脱敏为 `***`。

## 数据库

`data.db` 是唯一的数据存储（SQLite，WAL 模式）。主要表：

| 表 | 内容 |
| --- | --- |
| `meta` | 主密钥、schema 版本等 |
| `hosts` | 主机配置（凭据为密文） |
| `app_grants` | 应用权限授权 |
| `app_state` | 应用启用 / 禁用状态 |
| `prefs` | 界面偏好（含主机 OS 记忆） |
| `schedules` | 定时任务 |
| `app_secrets` | 应用加密机密 |

> schema 版本高于当前程序时会拒绝启动，提示升级 QxSSH。

## 界面偏好

界面偏好（主题、壁纸、任务栏位置、桌面图标布局等）通过 `GET/PUT /api/v1/prefs` 读写，存于 `prefs` 表。读取需要 `prefs:read` 权限，写入需要 `prefs:write` 权限。
