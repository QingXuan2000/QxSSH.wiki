# 快速开始

---

## 环境要求

- **Go 1.27+**（构建时）
- **无 CGO、无 Node**：SQLite 使用纯 Go 驱动，前端无构建步骤，`go build` 直接产出可执行文件

## 构建

```bash
git clone https://github.com/QingXuan2000/QxSSH.git qxssh
cd qxssh
go build -o qxssh .
```

Windows 上产物为 `qxssh.exe`。

## 运行

```bash
# 默认监听 127.0.0.1:8800
./qxssh

# 启动后自动用默认浏览器打开控制台
./qxssh -open

# 对外暴露（必须带鉴权令牌）
./qxssh -addr 0.0.0.0:8800 -auth-token "your-secret-token"
```

启动后终端会打印服务地址：

```
QxSSH running at http://127.0.0.1:8800
Press Ctrl+C to stop.
```

## 第一次登录

1. 浏览器打开 `http://127.0.0.1:8800`，进入**启动器页**（`index.html`）。
2. 在启动器中**添加一台主机**（名称、地址、端口、用户名、密码或私钥）。
3. 选中主机 → 进入**桌面**（`desktop.html`）→ 打开「终端」应用即可开 shell。

## 命令行参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `-addr` | `127.0.0.1:8800` | HTTP 监听地址 |
| `-conf` | 用户配置目录下 `qxssh` | 配置目录 |
| `-open` | `false` | 启动后自动打开浏览器 |
| `-log-level` | 环境变量 `QXSSH_LOG_LEVEL` | `debug`/`info`/`warn`/`error`/`silent` |
| `-log-file` | 环境变量 `QXSSH_LOG_FILE` | 日志文件路径；`auto` = `<配置目录>/logs/qxssh.log` |
| `-auth-token` | 环境变量 `QXSSH_AUTH_TOKEN` | 远程访问鉴权令牌 |

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `QXSSH_AUTH_TOKEN` | 全局访问令牌（同 `-auth-token`） |
| `QXSSH_LOG_LEVEL` | 日志级别（同 `-log-level`） |
| `QXSSH_LOG_FILE` | 日志文件（同 `-log-file`） |

> ⚠️ **安全**：若监听地址非回环且未配置鉴权令牌，程序会**拒绝启动**。详见 [安全模型](Security)。

## 下一步

- 了解配置存放位置：[配置与命令行](Configuration)
- 配置跳板机、导入 `~/.ssh/config`：[主机与跳板](Hosts-and-Jumps)
- 开发自己的应用：[应用开发总览](App-Development)
