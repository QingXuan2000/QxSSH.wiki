# 文件与 SFTP

---

QxSSH 提供两套文件能力：**远端 SFTP**（在受管主机上操作）与**宿主机文件**（在运行 QxSSH 的机器上操作，`localfs/*`）。

## 远端 SFTP 端点

受管远端主机的 SFTP 操作遵循细粒度权限控制：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST files/stat` | `server:stat` | 查看单个路径属性 |
| `GET files/list` | `server:read` | 列目录 |
| `GET files/download` | `server:download` | 下载（支持目录打包下载） |
| `POST files/upload` | `server:upload` | 上传 |
| `POST files/mkdir` | `server:mkdir` | 建目录 |
| `POST files/rm` | `server:delete` | 删除（可递归） |
| `POST files/rename` | `server:rename` | 重命名 |
| `POST files/copy` | `server:copy` | 复制 |
| `POST files/move` | `server:move` | 移动 |
| `POST files/attrs` | `server:attrs` | 修改权限 / 属主 |

## 属性（mode / owner）

- `POST files/stat` 返回文件属性；`POST files/attrs` 修改 Unix 权限（八进制 mode）与属主。
- 修改属性通常需要管理员权限；若用非管理员会话失败，可先 [sudo 提权](Sudo-and-Schedules)，SFTP 会转向提权会话。

## sudo 提升的 SFTP

QxSSH 支持“提权态” SFTP：当普通会话权限不足时，可申请一次 sudo 会话（内存缓存），随后 `list/stat/read/write` 等操作经提权通道执行。请在 SDK / 应用里先调用 `sftpSudoAuth`，或在文件应用里选择“以管理员打开”。

## 宿主机文件（localfs）

在运行 QxSSH 的机器上操作任意路径，受细粒度权限约束：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `GET localfs/list` | `local:list` | 列目录 |
| `GET localfs/read` | `local:read` | 读文件 |
| `POST localfs/write` | `local:write` | 写文件（上限 32MiB） |
| `POST localfs/delete` | `local:delete` | 删除 |
| `POST localfs/mkdir` | `local:mkdir` | 建目录 |
| `POST localfs/rename` | `local:rename` | 重命名 |

> ⚠️ `local:read` / `local:write` / `local:delete` 是高危权限：能读取 SSH 私钥、浏览器数据等，也能改写系统启动项。授权前请确认应用可信。

## 典型用法（SDK）

```js
import * as api from '/assets/js/core/qxssh-api.js';

const files = await api.sftpList(hostId, '/etc');
await api.sftpUpload(hostId, '/tmp', file);
await api.sftpMkdir(hostId, '/tmp/newdir');
await api.sftpRename(hostId, '/tmp/a', '/tmp/b');
await api.sftpRemove(hostId, '/tmp/a', true); // 递归
const url = api.sftpDownloadUrl(hostId, '/tmp/b'); // 直接用于 <a download>
```

## 路径安全

- 应用私有存储（`storage/*`）被强制限定在本应用目录内，路径规范化 + 符号链接检查，无法越界或访问其它应用。
- 宿主机文件（`localfs/*`）允许任意绝对路径，但受高权限约束。
