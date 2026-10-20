# sudo 提权与定时任务

---

## sudo 提权

QxSSH 可在受管主机上申请管理员（sudo）会话，用于执行需要 root 的操作（如修改系统文件、管理服务）。

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST sudo/request` | `sudo:request` | 提交 sudo 密码，建立提权会话 |
| `POST sudo/forget` | `sudo:forget` | 清除缓存的 sudo 凭据 |

行为：

- 密码仅**驻留内存**，不落库；默认 **30 分钟** 过期。
- 提权后可用于：SFTP 高权限文件操作、远端命令执行、`files/attrs` 改属主等。
- 申请需要 `sudo:request` 权限（兼容旧别名 `perm:sudo`）；权限不足时前端会弹出授权申请。
- 错误码 `need: ["sudo:request"]` 用于让前端识别并触发提权流程。

典型用法（SDK）：

```js
import { ensureSudo, sh } from '/assets/js/core/appkit.js';

// 自动检测权限不足并请求提权
await ensureSudo(hostId);
const out = await sh(hostId, ['systemctl', 'restart', 'sshd'], { sudo: 'auto' });
```

> 对外 API 需要 `sudo:request`。这是高危权限（可绕过远端权限限制），请谨慎授予第三方应用。

## 定时任务

在指定主机上按 cron 表达式运行命令。

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `GET schedule/list` | `schedule:list` | 列出任务 |
| `POST schedule/create` | `schedule:create` | 新建 |
| `POST schedule/update` | `schedule:update` | 更新 |
| `POST schedule/delete` | `schedule:delete` | 删除 |
| `POST schedule/run` | `schedule:run` | 立即运行一次 |

任务字段（`Schedule`）：

| 字段 | 说明 |
| --- | --- |
| `id` | 任务 ID |
| `app` | 发起应用 ID |
| `host` | 目标主机 |
| `name` | 名称 |
| `argv` | 命令参数数组 |
| `cwd` | 工作目录 |
| `cron` | cron 表达式 |
| `enabled` | 是否启用 |
| `createdAt` / `lastRun` | 创建时间 / 最近运行时间 |
| `lastJob` / `lastErr` | 最近任务 ID / 错误 |

调度器在服务端后台运行；触发后按后台任务（job）方式执行并回写 `lastRun` / `lastJob` / `lastErr`。创建 / 运行任务需要 `schedule:create` / `schedule:run` 权限。
