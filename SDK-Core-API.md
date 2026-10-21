# SDK：系统 API

---

`/assets/js/core/qxssh-api.js` 把每个后端端点封装成一个函数。它基于 `core/sys.js` 的 `sysFetch`（自动附带会话令牌、处理 `need` 权限错误、401 重试），并统一错误对象。

```js
import * as api from '/assets/js/core/qxssh-api.js';

const hosts = await api.listHosts();
const files = await api.sftpList(hosts[0].id, '/etc');
```

> 每个函数都可能抛出 `{ code, message, need }`：`need` 表示缺少的权限，SDK 会据此触发授权申请。

## 元信息 / 语言 / 主机

| 函数 | 说明 |
| --- | --- |
| `getInfo()` | 版本与运行信息 |
| `listLangs()` / `negotiateLang()` | 语言列表 / 协商 |
| `localHostInfo()` | 宿主机路径与平台信息 |
| `listHosts()` | 主机列表 |
| `createHost(u)` / `updateHost(id, u)` / `deleteHost(id)` | 增删改 |
| `importHosts(payload)` | 从 ssh config 导入 |
| `probeHost(id)` | 探测延迟与 OS |
| `forgetHostOS(id)` | 清除记忆的 OS |
| `testHost(payload)` | 测试连通 |
| `hostCredential(hostId, kind)` | 读取明文凭据（需 `hosts:credential`） |

## 终端 / 执行 / 任务 / 定时

| 函数 | 说明 |
| --- | --- |
| `terminalWSUrl(hostId, cols, rows, cwd)` | 构造终端 WebSocket URL |
| `execWSUrl({ host, argv, cols, rows, cwd, elevated })` | 构造执行 WebSocket URL |
| `execRun(payload)` | 一次性执行 |
| `execStream(payload, streamOpts)` | 流式执行 |
| `execStatus(id)` / `execKill(id)` | 状态 / 结束 |
| `jobStart(payload)` / `jobStatus(hostId, id)` / `jobOutput(hostId, id, offset, limit)` | 后台任务 |
| `jobKill(hostId, id, signal)` / `jobList(hostId)` / `jobRemove(hostId, id)` | 任务管理 |
| `scheduleList()` / `scheduleCreate(payload)` / `scheduleUpdate(payload)` | 定时任务 |
| `scheduleDelete(id)` / `scheduleRun(id)` | 定时任务 |

## 文件 / SFTP

| 函数 | 说明 |
| --- | --- |
| `sftpList(hostId, path, elevated)` | 列目录 |
| `sftpStat(hostId, path, elevated)` | 属性 |
| `sftpMkdir` / `sftpRemove(hostId, path, recursive, elevated)` | 建目录 / 删除 |
| `sftpRename(hostId, from, to, elevated)` | 重命名 |
| `sftpCopy` / `sftpMove` | 复制 / 移动 |
| `sftpUpload(hostId, destDir, file, elevated)` | 上传 |
| `sftpSetAttrs(payload)` | 改权限 / 属主 |
| `sftpDownloadUrl(hostId, path, elevated)` | 下载 URL |
| `sftpPreviewUrl(hostId, path, elevated)` | 预览 URL |
| `sftpSudoAuth(hostId, password, submit)` / `sftpSudoForget(hostId, { all })` | 提权 SFTP |

## sudo / 转发 / 网络

| 函数 | 说明 |
| --- | --- |
| `startWebProxy(hostId, target, tls)` / `stopWebProxy(id)` | 内网 Web 代理 |
| `tcpBridgeWSUrl(hostId, addr, port)` | TCP 桥 WebSocket URL |
| `netHttpRequest(payload)` | 经某主机发起 HTTP 请求 |

> 端口转发通过 `sysCall('tunnel/start', …)` / `sysCall('tunnel/list')` / `sysCall('tunnel/stop', …)` 调用。

## 应用 / 授权 / 偏好 / 审计

| 函数 | 说明 |
| --- | --- |
| `listUserApps()` | 应用列表 |
| `validateApp(pkg)` / `installApp(pkg)` | 校验 / 安装；`pkg` 为 FormData（.qxp 文件）、`{url}`（下载链接）或 `{git, branch, path}`（Git 仓库及可选分支 / 子目录） |
| `getGitBranches(url)` | 枚举 Git 仓库远端分支，返回 `{defaultBranch, branches}` |
| `linkApp(dir)` | 链接开发目录 |
| `uninstallApp(id)` / `setAppEnabled(id, enabled)` | 卸载 / 启停 |
| `appFileUrl(id, path)` | 应用文件 URL |
| `permCatalog()` / `permGranted()` | 权限目录 / 已授予 |
| `permGrants(appId)` / `permGrant(appId, perms)` / `permRevoke(appId, perms)` / `permClear(appId)` | 授权管理 |
| `prefsAll()` / `prefsSet(prefs)` | 读取 / 写入界面偏好 |
| `auditNote(action, detail)` | 写审计备注 |
| `auditLogs(opts)` | 读审计日志 |
| `auditSettings(host)` / `saveAuditSettings(patch, host)` | 审计设置 |
| `setAuditVerbose(on, host)` / `archiveAuditLogs(host)` / `clearAuditLogs(host)` | 审计操作 |

## 应用私有存储 / 机密

| 函数 | 说明 |
| --- | --- |
| `appStoreList(path)` | 列目录 |
| `appStoreReadRaw(path)` / `appStoreReadText(path)` | 读原始 / 文本 |
| `appStoreReadJSON(path)` / `appStoreReadJSONOr(path, def)` | 读 JSON（可带默认） |
| `appStoreReadUrl(path)` | 读取 URL |
| `appStoreWriteText(path, content, { append })` / `appStoreWriteBlob(path, blob)` | 写入 |
| `appStoreMkdir` / `appStoreRename` / `appStoreDelete` | 目录操作 |
| `secretGet(key)` / `secretSet(key, value)` / `secretDelete(key)` / `secretList()` | 加密机密 |

> 存储路径按调用方推导，**强制限定**在 `appdata/<本应用 id>/` 内。

## 宿主机文件（高危）

| 函数 | 说明 |
| --- | --- |
| `localFsList(path)` / `localFsReadRaw(path)` / `localFsReadUrl(path)` | 读（需 `local:read`） |
| `localFsWrite(path, body)` / `localFsMkdir` / `localFsRename` / `localFsDelete` | 写（需 `local:write`） |

## 底层封装（core/sys.js）

| 名称 | 说明 |
| --- | --- |
| `sysGet(target, query)` / `sysCall(target, body)` / `sysPut(target, body)` | 便捷请求 |
| `sysFetch(verb, target, opts)` | 底层 fetch（自动会话令牌、重试） |
| `sysStream(target, opts)` | 流式请求 |
| `sysUrl(target, query)` / `sysWsUrl(target, query)` | 构造 URL / WS URL |
| `sessionToken()` | 当前会话令牌 |
| `errorFromResponse(res)` | 响应转错误对象 |
| `requestAppGrants(need)` | 触发授权申请 |
| `requestSudoElevation(hostId, opts)` / `promptSudoPassword(...)` / `isSudoPermError(err)` | sudo 提权辅助 |

## 统一门面 qxssh-sdk.js

`/assets/js/qxssh-sdk.js` 把宿主桥、i18n、工具箱、编辑器、图表等聚合成 `qx` 对象，适合不想到处 import 的场景：

```js
import qx from '/assets/js/qxssh-sdk.js';
await qx.ready();
await qx.alert('标题', '内容');
const ok = await qx.confirm('确认删除？', '不可恢复');
const text = await qx.prompt('名称');
await qx.copy('hello');
const out = await qx.kit.sh(hostId, ['uname', '-a']);
```
