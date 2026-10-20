# 排错与常见问题

---

## 常见问题（FAQ）

**Q：监听 `0.0.0.0` 后启动失败？**
A：非回环监听必须配置鉴权令牌。加 `-auth-token` 或设 `QXSSH_AUTH_TOKEN`。详见 [安全模型](Security)。

**Q：浏览器打不开 / 一直转圈？**
A：确认终端打印的地址与端口一致；检查防火墙；远程访问时需在 URL 带 `?token=`（或用 Bearer）。

**Q：连接主机报主机密钥不匹配？**
A：这是 TOFU 保护。宿主机重装 / 换密钥后，删除 `<配置目录>/known_hosts` 中对应行再重连。

**Q：某应用调用 API 报权限不足？**
A：返回的 `need` 里列出缺少的权限；应用会弹授权申请，或在「应用管理器」里手动授予。详见 [权限系统](Permissions)。

**Q：sudo 操作失败？**
A：目标主机未配置免密 sudo，或未提权。先在应用中申请 sudo 会话（`perm:sudo`），SFTP 会自动转向提权通道。详见 [sudo 与定时任务](Sudo-and-Schedules)。

**Q：想在自己的电脑上开发应用但不打包？**
A：用「应用管理器」的**开发模式链接**或 `linkApp(绝对路径)`，改完刷新即可。

**Q：端口转发为什么只能绑回环？**
A：出于安全考虑，本地 / 动态转发只允许 `127.0.0.1`/`localhost`/`::1`，避免把内网通道暴露到网络。

**Q：数据库/配置在哪？**
A：默认在用户配置目录下的 `qxssh`，用 `-conf` 覆盖。详见 [配置与命令行](Configuration)。

**Q：schema 版本过高无法启动？**
A：你的 `data.db` 由更新版本创建。升级 QxSSH 或使用该数据对应的版本。

**Q：终端并发数受限？**
A：WebSocket 会话上限 64，超限返回 503。关闭部分终端再试。

**Q：日志里的敏感信息？**
A：日志器会自动把 `password`/`token`/`secret`/`key`/`cookie` 等键脱敏为 `***`。

## 排错步骤

1. **看日志**：`-log-level debug`，或查看 `logs/qxssh.log`。
2. **看审计**：打开「审计日志」应用，看是哪个端点、哪次调用、是否被权限拒绝。
3. **看浏览器控制台**：前端错误（网络、DOM、SDK）会打印在 Console / Network。
4. **最小复现**：用 `curl` 直接打 API，排除前端问题。

```bash
# 带令牌直接调用 API（示例）
curl -H "Authorization: Bearer $QXSSH_AUTH_TOKEN" http://127.0.0.1:8800/api/v1/hosts/list
```

## 构建问题

| 现象 | 处理 |
| --- | --- |
| `go build` 报依赖下载失败 | 配置 GOPROXY / 代理 |
| 应用不出现 | 检查 `manifest.json` 合法性与 `entry` 入口文件是否存在；重新执行 `go build` 打包 |
| 前端 JS 语法错误 | `node --check <文件>` |
| 改动内嵌资源没生效 | 需重新 `go build`（`embed.FS` 在编译期打包） |

## 应用开发常见错误

| 错误信息 | 含义 |
| --- | --- |
| `缺少 manifest.json` | 压缩包里 manifest 不在根目录（多套了一层文件夹） |
| `manifest.entry 指定…不存在` | `entry` 文件未打进包 |
| `manifest.permissions 含未知权限` | 权限 ID 拼写错误（见 [权限系统](Permissions)） |
| `该应用包声明为系统内置应用…` | 第三方包不得声明 `systemApp` |
| `manifest.disableable 仅系统内置应用可用` | 移除该字段 |
| `「x」与内置应用冲突` | `id` 与内置应用重名，换一个 |
| `manifest.languages 含非法语言代码` | 语言代码格式应为 `zh-CN` / `en-US` 等 |

## WebSocket 连不上

- 检查同源：升级请求的 Host 必须与主机一致。
- 检查会话令牌是否有效（`session/mint` 是否成功）。
- 检查权限（终端需要 `term:open`，命令执行通道需要 `exec:session` 或 `local:exec`）。
- 检查并发上限（64）。

## 性能

- 大量主机/文件列表渲染用 `VirtualList`。
- 高频轮询用 `createPoller`（隐藏时自动暂停）与 `debounce`/`throttle`。
- 后端连接池会对同主机拨号去重，减少握手开销。
