# SDK：执行与网络工具

---

`/assets/js/core/appkit.js` 是面向应用开发者的**高层封装**：在主机上执行命令（自动处理 sudo 提权与错误）、多主机批量并发、系统巡检度量、服务与进程管控、网络诊断、远端文件快捷读写与后台任务管理。在统一门面 `qxssh-sdk.js` 中可通过 `qx.kit.*` 直接调用。

```js
import {
  sh, run, runJSON, runLines, runTable, stream, which, fetchVia, tcpConnect,
  ensureSudo, ShellError, runMany, batchExec, batchUpload,
  diskUsage, memoryUsage, cpuInfo, osRelease, systemUptime,
  psList, killProcess, serviceStatus, serviceAction,
  listeningPorts, pingHost, netInterfaces, routeTable, testPort, dnsResolve,
  journalTail, dmesgTail, pkgDetect, pkgInstalled, gitStatus, gitLog,
  fileChecksum, archiveExtract, archiveCreate, crontabList,
  remoteFileExists, remoteReadText, remoteWriteText, remoteReadJSON, remoteWriteJSON, remoteEnsureDir,
  auditStats, exportAuditLogs,
  startJob, jobHandle, followJob, jobs,
} from '/assets/js/core/appkit.js';
```

## 执行

| 函数 | 说明 |
| --- | --- |
| `sh(host, argv, opts)` | 执行命令，返回原始结果 `{ ok, exit, output, error, truncated, elevated }`。`sudo` 取 `'auto'`（默认，权限不足自动请求提权）/ `'always'` / `'never'` |
| `run(host, argv, opts)` | 执行并返回 **stdout 字符串**；失败抛 `ShellError` |
| `runJSON(host, argv, opts)` | 执行并把输出 `JSON.parse`；非 JSON 或截断抛错 |
| `runLines(host, argv, opts)` | 执行并按行返回非空结果数组 |
| `runTable(host, argv, opts)` | 执行并解析为对象数组（表格），`opts` 支持 `sep`、`header` |
| `stream(host, argv, opts)` | 流式执行，`onChunk` / `onLine` 回调，`maxLines` 保留最近行 |
| `runMany(hosts, command, opts)` | 多主机并发执行（默认并发 16），返回每台的结果与耗时 |

`argv` 可以是**数组**（推荐）或字符串（会包成 `sh -c`）。`opts` 常见字段：`timeout`（秒，默认 60）、`cwd`、`stdin`、`sudo`。

## 批量运维（Batch）

| 函数 | 说明 |
| --- | --- |
| `batchExec(hosts, argv, opts)` | 批量并发执行命令，支持并发度控制（`concurrency`）、逐台回调（`onProgress`）与错误汇总 |
| `batchUpload(hosts, files, destDir, opts)` | 批量将文件分发到多台主机的指定目录，支持进度跟踪与权限保留 |

```js
// 批量执行
const { results, summary } = await batchExec(hostList, ['uptime'], { concurrency: 10 });

// 批量分发文件
await batchUpload(hostList, fileList, '/opt/app/config', {
  onProgress: (p) => console.log(`进度: ${p.completed}/${p.total}`),
});
```

## 错误处理

`run*` 失败抛 `ShellError`（`name: 'ShellError'`），字段：

| 字段 | 说明 |
| --- | --- |
| `message` | 输出或错误信息（截断到 4000 字符） |
| `exit` | 退出码 |
| `output` | 原始输出 |
| `truncated` | 输出是否被截断 |
| `status` | 403（疑似权限问题）/ 400 |

## 探测与提权

| 函数 | 说明 |
| --- | --- |
| `which(host, names)` | 批量查询命令路径，返回 `{ name: path \| null }` |
| `ensureSudo(host, opts)` | 确保已提权，必要时弹密码框，返回 `{ ok }` |

## 主机信息与资源度量

| 函数 | 说明 |
| --- | --- |
| `diskUsage(host, path?)` | 获取指定挂载点或根目录的磁盘使用率、总量与剩余空间 |
| `memoryUsage(host)` | 获取远端物理内存与 Swap 的总量、已用、空闲与缓存 |
| `cpuInfo(host)` | 采集 CPU 型号、核心数、主频与平均负载（1m / 5m / 15m） |
| `osRelease(host)` | 读取 `/etc/os-release` 并解析为规范发行版对象 |
| `systemUptime(host)` | 获取系统运行时间与当前登录用户数 |

## 进程与服务管理

| 函数 | 说明 |
| --- | --- |
| `psList(host, opts)` | 列出远端进程树（支持 `user` 过滤、`search` 关键词过滤与 `limit` 数量限制） |
| `killProcess(host, pidOrName, opts)` | 结束进程（支持 `signal`，如 `SIGTERM` / `SIGKILL`，自动提权） |
| `serviceStatus(host, name)` | 检查 systemd 服务状态（`running` / `stopped` / `failed`） |
| `serviceAction(host, name, action, opts)` | 控制服务（`start` / `stop` / `restart` / `reload` / `enable` / `disable`） |

## 网络诊断

| 函数 | 说明 |
| --- | --- |
| `listeningPorts(host, opts)` | 查询远端正在监听的 TCP / UDP 端口与对应进程（解析 `ss` / `netstat`） |
| `pingHost(host, target, opts)` | 经受管主机向目标发起 ICMP ping 测试，返回丢包率与往返延迟 |
| `netInterfaces(host)` | 列出远端网络网卡、IP 地址、掩码与 MAC 地址 |
| `routeTable(host)` | 获取远端内核路由表 |
| `testPort(host, target, port, opts)` | 测试主机向指定目标的端口连通性 |
| `dnsResolve(host, domain, opts)` | 经远端解析域名的 DNS A 记录 |
| `fetchVia(host, url, opts)` | 借主机发起 HTTP(S) 请求，返回 `{ ok, status, headers, text, truncated, json(), bytes() }` |
| `tcpConnect(host, addr, port)` | 通过主机建立 TCP（WebSocket 桥），返回 `{ ready, send, onData, onClose, close, open }` |

## 日志、软件包与版本控制

| 函数 | 说明 |
| --- | --- |
| `journalTail(host, opts)` | 获取 systemd journal 日志切片（支持 `unit`、`lines`、`since`、`priority`） |
| `dmesgTail(host, opts)` | 获取内核环形缓冲区 dmesg 最新日志 |
| `pkgDetect(host)` | 检测远端包管理器类型（`apt` / `yum` / `dnf` / `pacman` / `apk` / `zypper`） |
| `pkgInstalled(host, pkgName)` | 检查指定软件包是否已安装 |
| `gitStatus(host, repoPath)` | 获取 Git 仓库工作区状态、当前分支与未提交改动 |
| `gitLog(host, repoPath, opts)` | 获取 Git 提交历史列表 |
| `crontabList(host, opts)` | 获取远端用户的 crontab 规则列表 |

## 远端文件与归档操作

| 函数 | 说明 |
| --- | --- |
| `remoteFileExists(host, path, opts)` | 快速判断远端路径是否存在 |
| `remoteReadText(host, path, opts)` | 快速读取远端纯文本文件内容（支持提权读取） |
| `remoteWriteText(host, path, text, opts)` | 快捷覆盖写入远端文件（支持提权与自动设权限位） |
| `remoteReadJSON(host, path, opts)` | 读取远端 JSON 配置文件并自动解析 |
| `remoteWriteJSON(host, path, data, opts)` | 将对象格式化为 JSON 并原子写入远端 |
| `remoteEnsureDir(host, path, opts)` | 递归创建远端目录（`mkdir -p`） |
| `fileChecksum(host, path, opts)` | 计算远端文件的哈希校验和（`sha256` / `md5` / `sha1`） |
| `archiveExtract(host, archivePath, opts)` | 解压 `.tar.gz` / `.zip` / `.tar.bz2` / `.tar.xz` 到目标目录 |
| `archiveCreate(host, sourcePath, targetArchive, opts)` | 打包远端文件或目录为归档文件 |

## 审计与导出

| 函数 | 说明 |
| --- | --- |
| `auditStats(opts)` | 统计指定工作区的审计日志概况（按端点、按应用、被拒绝调用与错误率） |
| `exportAuditLogs(opts)` | 导出审计日志为 JSON 或 CSV 格式供合规审计归档 |

## 后台任务

| 函数 | 说明 |
| --- | --- |
| `startJob(host, argv, { cwd, name })` | 启动后台任务，返回句柄 |
| `jobHandle(host, id, initial)` | 由 id 构造句柄：`status()` / `output(offset, limit)` / `follow(opts)` / `kill(signal)` / `remove()` |
| `followJob(host, id, { onLine, onChunk, signal, interval, offset })` | 持续拉取输出直到任务结束 |
| `jobs(host)` | 列出任务并附带句柄 |

```js
const job = await startJob(hostId, ['long-running', '--task'], { name: 'deploy' });
await job.follow({ onLine: (l) => console.log(l) });
await job.kill('TERM');
```

## 主机度量（hostprobe）

`/assets/js/core/hostprobe.js`：

| 函数 | 说明 |
| --- | --- |
| `collectMetrics(host, opts)` | 采集 CPU / 内存 / 磁盘 / 负载等指标 |
| `collectHostInfo(host, opts)` | 采集 OS / 内核 / 架构等信息 |
