# 主机与跳板

---

## 主机字段

| 字段 | 说明 |
| --- | --- |
| `id` | 自动生成的 16 位十六进制 ID |
| `name` | 显示名称（必填） |
| `group` | 分组 |
| `address` / `port` | 地址与端口（默认 22） |
| `user` | 登录用户名（必填） |
| `authType` | `password` 或 `key` |
| `password` | 密码（加密存储，接口只返回 `hasPassword`） |
| `keyData` / `keyPath` | 私钥内容或私钥文件路径 |
| `keyPassphrase` | 私钥口令（加密存储，接口返回 `hasKeyPassphrase`） |
| `note` | 备注 |
| `jumpHostId` | 跳板机 ID |

> 接口返回的公开视图不含任何明文凭据，只用 `hasPassword` / `hasKey` / `hasKeyPassphrase` 表示凭据是否存在。

## 跳板链

- 一台主机可指定另一台主机作为跳板机（`jumpHostId`）。
- 支持**多级跳板**，最多 `MaxJumpDepth = 5` 级。
- 创建 / 修改时会校验：
  - 跳板机不能是主机自己；
  - 跳板机必须存在；
  - 跳板链不能循环引用；
  - 层级不能超过上限。
- **删除**被别的机器当作跳板的主机会被拒绝，并列出依赖它的主机名称。
- 拨号时逐级建立连接：先连最内层跳板，再经它 `Dial` 下一跳，最终握手目标主机。
- 跳板连接失效时，**级联失效**所有依赖它的下游主机（同时停止这些主机上的转发与代理）。

## 认证

- 密码认证：`ssh.Password`。
- 公钥认证：`keyData` 优先，否则读 `keyPath`；有 `keyPassphrase` 时用带口令解析。
- 至少需要一种认证方式，否则连接报错 `no auth method configured`。

## 常用操作（桌面的「主机管理」应用）

| 操作 | 说明 |
| --- | --- |
| 新建 / 修改 / 删除 | 增删改主机 |
| 测试连通 | 用当前配置尝试连接 |
| 探测（probe） | 测量 TCP / 握手耗时，并探测远端操作系统 |
| 预连接（preconnect） | 后台预热连接，加快后续操作 |
| 记忆 OS | 探测到的 OS 图标 / 名称会记住并展示（`hosts/forget-os` 可清除） |
| 读取凭据 | `hosts/credential` 读取已保存的密码 / 私钥口令明文（需 `hosts:credential` 权限） |
| 导入 | 从 OpenSSH `~/.ssh/config` 文本导入 |

## 导入 `~/.ssh/config`

导入支持识别：

- `Host`：别名（含 `*` / `?` 的通配别名会被忽略）
- `HostName`、`User`、`Port`、`IdentityFile`、`ProxyJump`

缺省时 `HostName` 取别名，`Port` 取 22。

## 连接池行为

- 同一主机并发拨号会**去重**，只发起一次连接。
- 每 30 秒发送一次 `keepalive@openssh.com`；失败则剔除连接并失效。
- 拨号超时 10s，握手超时 10s。
