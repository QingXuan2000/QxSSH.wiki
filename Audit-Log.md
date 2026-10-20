# 审计日志

---

QxSSH 记录**每一次 API 调用**：谁（哪个应用）在什么时候调了哪个端点、是否被权限拒绝、耗时与结果。审计数据是排查与合规的基础。

## 记录了什么

- 应用 ID、端点、动作、时间、耗时、结果与被拒原因。
- 权限申请与授权历史。
- **详细模式**下额外记录原始请求头与请求体（可能含密码、token、私钥）——因此**加密落盘**。

## 存储位置

```
<配置目录>/appdata/logs/
  audit.jsonl          当前审计日志（JSON 行）
  archive/             归档日志
```

每条记录带一个“工作区”维度（`host`），默认空工作区。

## 端点

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `GET logs/list` | `logs:read` | 读取审计记录（摘要） |
| `GET logs/settings` | `logs:settings:read` | 读取审计设置 |
| `POST logs/settings` | `logs:settings:write` | 修改设置 |
| `POST logs/verbose` | `logs:verbose` | 开关详细记录 |
| `POST logs/archive` | `logs:archive` | 立即归档 |
| `POST logs/clear` | `logs:clear` | 清空（不可撤销） |
| `POST audit/note` | `audit:note` | 写入一条自定义审计备注 |

> 查看**明细**（请求体 / 头）需要 `logs:readSensitive`；它能看到各应用提交的主机密码、sudo 密码、私钥与会话 token，属最高危权限之一。

## 保留与轮转

- 可配置**保留天数**与是否详细记录。
- 归档时对敏感内容**脱敏**。
- 设为“不保留”或调小保留天数会**丢弃旧记录**——`logs:archive` 因此也是高危权限。
- 单文件超过阈值时按时间戳轮转。

## 在应用里写审计备注

```js
import { auditNote } from '/assets/js/core/qxssh-api.js';
await auditNote('deploy-started', 'host=node-01 env=prod');
```

## 查看审计

内置「审计日志」应用提供图形化浏览，可筛选应用 / 端点 / 时间，查看明细（需相应权限）。
