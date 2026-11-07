# 权限系统

---

QxSSH 的每个 API 端点都声明它需要的**细粒度权限（Scope）**。系统遵循**零默认权限原则**：每个受保护端点均绑定独立权限节点，无任何默认放行项。第三方应用访问自身私有存储、私有机密与偏好设置亦必须在 `manifest.json` 中预先声明或运行时获得用户显式授权。

## 三种主体

| 主体 | 权限 | 说明 |
| --- | --- | --- |
| 宿主（桌面） | 全部 | 由随机宿主令牌标识 |
| 系统内置应用 | `systemApp: true` 视为已全部授权 | 例如终端、文件、主机管理 |
| 第三方应用 | 零默认权限 | 均需显式声明或授权 |

> **安装即授予**：通过应用管理器安装 `.qxp` 包时，包内 `manifest.permissions` 声明的权限会**随安装动作一并授予**（安装动作即用户同意）。以开发模式链接本地目录（`apps/link`）**不会**自动授予，需要运行时申请。

---

## 权限目录

全量 97 项超细粒度 Scope 分布于 15 大分组，严格采用 `资源:动作` 规范命名（`danger` 为危险级别 1–3）：

| 分组 | 权限 Scope | 危险级别 | 说明 |
| --- | --- | --- | --- |
| **read** (只读查询) | `local:hostinfo` | 2 | 读取运行 QxSSH 宿主机的家目录、临时目录、配置目录、系统与架构等环境信息 |
| | `perm:granted` | 1 | 查询当前应用自身已获得的权限列表 |
| **prefs** (偏好设置) | `prefs:read` | 1 | 读取系统全局偏好设置及界面配置 |
| | `prefs:write` | 2 | 修改系统全局外观、主题与行为偏好设置 |
| | `prefs:self:read` | 1 | 读取当前应用保存在服务端的专属私有偏好设置 |
| | `prefs:self:write` | 1 | 保存或修改当前应用专属的私有偏好配置数据 |
| **storage** (应用私有存储) | `storage:list` | 1 | 浏览应用在服务端专属数据目录（`appdata/<id>/`）的文件列表 |
| | `storage:read` | 1 | 读取应用专属数据目录下的文件内容 |
| | `storage:write` | 2 | 在应用专属数据目录下创建、写入或追加文件内容 |
| | `storage:mkdir` | 1 | 在应用专属数据目录下创建新子目录 |
| | `storage:rename` | 2 | 重命名或移动应用专属数据目录下的文件或子目录 |
| | `storage:delete` | 2 | 永久删除应用专属数据目录下的文件或目录 |
| **secret** (应用机密存储) | `secret:list` | 1 | 列出应用保存在服务端的加密机密键名列表 |
| | `secret:read` | 2 | 解密并读取应用私有机密的明文内容 |
| | `secret:write` | 2 | 加密保存或更新应用私有机密键值对 |
| | `secret:delete` | 2 | 从加密存储库中永久删除指定的私有机密 |
| **exec** (命令与终端) | `term:open` | 3 | 在受管远端主机上打开交互式 SSH 终端会话 |
| | `exec:run` | 3 | 在受管远端主机上执行单次命令并获取完整执行结果 |
| | `exec:stream` | 3 | 在受管远端主机上执行命令并实时流式接收标准输出与标准错误 |
| | `exec:session` | 3 | 通过 WebSocket 会话双向流式收发命令输入与执行输出 |
| | `local:exec` | 3 | 在运行 QxSSH 的宿主机上执行任意命令、读取其输出并启动/停止后台进程 |
| **job** (后台作业) | `job:list` | 1 | 读取受管主机上保存的后台持久化作业清单 |
| | `job:status` | 1 | 获取受管主机上指定后台作业的运行状态与退出码 |
| | `job:output` | 1 | 读取受管主机上后台作业产生的标准输出日志内容 |
| | `job:run` | 3 | 在受管主机上启动脱离终端生命周期的后台持久化长作业 |
| | `job:kill` | 2 | 终止受管主机上正在运行的后台作业进程 |
| | `job:delete` | 2 | 删除受管主机上记录的后台作业元数据与执行历史记录 |
| **schedule** (定时调度) | `schedule:list` | 1 | 读取受管远端主机上配置的定时作业调度计划、执行历史与状态 |
| | `schedule:create` | 3 | 在受管主机上新建定时作业调度计划 |
| | `schedule:update` | 3 | 更新已有定时作业的执行指令、cron 表达式与启用状态 |
| | `schedule:delete` | 2 | 从配置数据库中删除指定的定时作业调度计划 |
| | `schedule:run` | 3 | 手动立即触发指定定时作业执行一次 |
| **files** (远端文件 SFTP) | `server:stat` | 1 | 查询受管主机上文件或目录的大小、修改时间、模式与 POSIX 权限等属性 |
| | `server:read` | 1 | 浏览受管远端主机目录下的文件与子目录列表 |
| | `server:download` | 2 | 读取并下载远端主机上的文件内容或目录归档打包文件 |
| | `server:upload` | 2 | 向受管远端主机上传写入新文件或覆盖已有文件内容 |
| | `server:mkdir` | 2 | 在受管远端主机上创建新目录 |
| | `server:rename` | 2 | 在受管远端主机上重命名文件或目录 |
| | `server:copy` | 2 | 在受管远端主机上复制文件或目录 |
| | `server:move` | 2 | 在受管远端主机上跨目录移动文件或目录 |
| | `server:attrs` | 2 | 修改受管远端主机上文件的 POSIX 权限位（chmod）与属主属组（chown） |
| | `server:delete` | 3 | 永久删除受管远端主机上的文件与目录（不可逆的破坏性操作） |
| **local** (宿主机文件) | `local:list` | 2 | 浏览运行 QxSSH 的宿主机本地目录与文件清单 |
| | `local:read` | 3 | 读取与下载宿主机上任意路径的文件内容 |
| | `local:write` | 3 | 在宿主机任意路径下上传与写入文件内容 |
| | `local:mkdir` | 3 | 在宿主机文件系统上创建新目录 |
| | `local:rename` | 3 | 重命名或移动宿主机上的文件与目录 |
| | `local:delete` | 3 | 永久删除 QxSSH 运行所在宿主机上的文件与目录（不可逆的破坏性操作） |
| **network** (网络与代理) | `tunnel:list` | 1 | 读取当前运行中的 SSH 端口转发通道与内网 Web 代理服务列表及状态 |
| | `tunnel:start` | 3 | 启动远端 SSH 端口转发通道 |
| | `tunnel:stop` | 2 | 停止正在运行的远端 SSH 端口转发通道 |
| | `tunnel:local` | 3 | 在本机监听端口，把流量经 SSH 转发到目标主机（或 SOCKS5 代理） |
| | `tunnel:tcp:local` | 3 | 启动 TCP 本机转发（-L），本机回环端口 → SSH → 远端 target |
| | `tunnel:tcp:remote` | 3 | 启动 TCP 远端转发（-R），远端端口 → SSH → target |
| | `tunnel:tcp:socks` | 3 | 启动 SOCKS5 动态代理（-D），本机端口按需经 SSH 连到任意远端地址 |
| | `tunnel:udp:local` | 3 | 启动 UDP 转发：中继上传到远端临时目录执行，本机 UDP 端口经 SSH 转发到远端 UDP 服务 |
| | `tunnel:udp:socks` | 3 | 动态代理额外接受 SOCKS5 UDP ASSOCIATE，客户端 UDP 数据报经远端中继发往任意地址 |
| | `tunnel:tun` | 3 | 启动三层 TUN 隧道：本机虚拟网卡 ↔ 远端 sshd TUN 设备，整条 IP 层经 SSH 承载 |
| | `tunnel:tcp:stop` | 2 | 停止运行中的 TCP 端口转发通道 |
| | `tunnel:udp:stop` | 2 | 停止 UDP 转发并清理远端临时目录里的中继程序 |
| | `tunnel:tun:stop` | 2 | 停止 TUN 隧道并关闭本机虚拟网卡 |
| | `webproxy:start` | 2 | 启动内网 HTTP/Web 代理服务与端口映射 |
| | `webproxy:stop` | 2 | 停止正在运行的内网 HTTP/Web 代理服务 |
| | `net:tcp` | 3 | 通过服务端发起原生 TCP 桥接通道 |
| | `net:http` | 3 | 通过服务端反向代理或跨域发起 HTTP 请求 |
| **host** (主机管理) | `hosts:read` | 1 | 读取受管远端主机的网络地址、端口、用户、标签与分组 |
| | `hosts:test` | 1 | 向受管主机发起 SSH 网络连通性测试 |
| | `hosts:preconnect` | 1 | 提前建立受管主机 SSH 连接池连接 |
| | `hosts:probe` | 1 | 深入探测受管主机的操作系统发行版、内核版本及系统信息 |
| | `hosts:forgetos` | 1 | 清除受管主机的操作系统发行版探测结果与图标记忆 |
| | `hosts:create` | 2 | 添加新主机配置到配置数据库 |
| | `hosts:import` | 2 | 从 OpenSSH 配置文件批量导入主机配置 |
| | `hosts:update` | 2 | 更新已保存的主机网络地址、端口、用户或跳板机配置 |
| | `hosts:delete` | 3 | 从配置数据库中永久删除指定主机 |
| | `hosts:credential` | 3 | 读取主机已保存的登录密码与私钥口令明文 |
| **apps** (应用管理) | `apps:list` | 1 | 读取内置与已安装应用的清单、版本、来源与授权状态 |
| | `apps:validate` | 1 | 校验第三方应用安装包的文件格式与清单元数据 |
| | `apps:install` | 3 | 安装应用包（应用代码将以当前权限运行） |
| | `apps:link` | 3 | 软链接本地目录作为开发应用 |
| | `apps:uninstall` | 2 | 删除已安装应用及其权限授权 |
| | `apps:toggle` | 2 | 更改应用的启用或禁用状态 |
| **elev** (提权与权限) | `sudo:request` | 3 | 申请被控机管理员（sudo）会话并在内存中暂存凭据 |
| | `sudo:forget` | 1 | 主动清除受管主机暂存在内存中的管理员提权凭据 |
| | `perm:read` | 1 | 查看所有第三方应用的权限授予状态与历史记录 |
| | `perm:grant` | 3 | 为第三方应用显式授予指定权限 |
| | `perm:revoke` | 3 | 撤销第三方应用已获得的指定权限并吊销其历史令牌 |
| | `perm:clear` | 3 | 清空第三方应用的全部已授权权限并吊销其会话 |
| **logs** (审计日志) | `logs:read` | 1 | 查看各应用的操作调用记录与权限历史 |
| | `audit:note` | 1 | 在当前操作审计日志中记录自定义调用备注 |
| | `logs:settings:read` | 1 | 查看审计日志详细模式与保留归档策略 |
| | `logs:settings:write` | 3 | 修改审计日志保留策略与详细记录选项 |
| | `logs:verbose` | 3 | 开关敏感请求头与请求体的详细加密记录模式 |
| | `logs:archive` | 3 | 手动立即打包归档当前工作区的审计日志文件 |
| | `logs:clear` | 3 | 永久删除指定工作区的全部审计日志与归档文件 |
| | `logs:readSensitive` | 3 | 查看调用的原始请求体与全部请求头（含凭据明文） |
| **ui** (界面与通知) | `ui:notify` | 1 | 通过系统通知中心弹出桌面通知 |
| | `ui:settings` | 2 | 修改主题、壁纸、任务栏位置、桌面图标布局等全局界面设置 |

---

## 授权流程（应用侧）

```js
import { requestAppPermission } from '/assets/js/app-bridge.js';

// 需要时申请；用户拒绝则返回 false
if (!(await requestAppPermission(['server:read', 'server:download']))) return;
```

- 调用受限 API 时若缺少 scope，后端返回 HTTP 403 与 `need: [...]` 数组；前端 SDK 会自动拦截并弹出权限授权确认面板。
- 用户可在弹窗中选择「拒绝」、「仅本次允许」或「始终允许」。
- 用户也可随时在「设置」应用的「应用权限」管理模块中授予或一键吊销会话令牌。
- `permGranted()` 返回当前已授予列表；`permCatalog()` 返回完整权限目录。

---

## 端点 → 权限精确映射表

| 端点 | 方法 | 必需权限 | 说明 |
| --- | --- | --- | --- |
| `local/hostinfo` | GET | `local:hostinfo` | 获取宿主机环境信息 |
| `perm/granted` | GET | `perm:granted` | 当前应用已获得权限列表 |
| `prefs` | GET | `prefs:read` | 获取全局界面与系统偏好 |
| `prefs` | PUT | `prefs:write` | 保存全局偏好（主题/壁纸等） |
| `prefs/self` | GET | `prefs:self:read` | 读取当前应用私有偏好 |
| `prefs/self` | PUT | `prefs:self:write` | 保存当前应用私有偏好 |
| `hosts/list` | GET | `hosts:read` | 读取受管主机列表 |
| `hosts/create` | POST | `hosts:create` | 创建新主机配置 |
| `hosts/import` | POST | `hosts:import` | 批量导入 OpenSSH 配置 |
| `hosts/update` | POST | `hosts:update` | 更新主机连接参数 |
| `hosts/delete` | POST | `hosts:delete` | 删除指定主机 |
| `hosts/test` | POST | `hosts:test` | 网络连通性快速探测 |
| `hosts/preconnect` | POST | `hosts:preconnect` | 连接预热与就绪检测 |
| `hosts/probe` | POST | `hosts:probe` | 深入探测操作系统与环境 |
| `hosts/forget-os` | POST | `hosts:forgetos` | 清除探测结果与标签 |
| `hosts/credential` | POST | `hosts:credential` | 读取明文密码与私钥 |
| `term/session` | WS | `term:open` | 建立双向终端 WebSocket |
| `exec/run` | POST | `exec:run` | 执行远程命令并返回结果 |
| `exec/stream` | POST | `exec:stream` | 流式执行远程命令 |
| `exec/status` | GET | `local:exec` | 查询宿主机后台命令执行状态 |
| `exec/kill` | POST | `local:exec` | 终止宿主机后台命令进程 |
| `exec/session` | WS | `exec:session` | 交互式命令 WebSocket |
| `job/start` | POST | `job:run` | 启动脱机后台长作业 |
| `job/status` | GET | `job:status` | 查询后台作业状态 |
| `job/output` | GET | `job:output` | 流式或分页获取作业日志 |
| `job/kill` | POST | `job:kill` | 强行终止后台作业 |
| `job/list` | GET | `job:list` | 查询作业历史列表 |
| `job/remove` | POST | `job:delete` | 删除作业记录与元数据 |
| `schedule/list` | GET | `schedule:list` | 读取 Cron 定时任务列表 |
| `schedule/create` | POST | `schedule:create` | 新增定时调度任务 |
| `schedule/update` | POST | `schedule:update` | 修改定时任务参数与频率 |
| `schedule/delete` | POST | `schedule:delete` | 删除指定的定时任务 |
| `schedule/run` | POST | `schedule:run` | 手动立刻执行一次任务 |
| `files/stat` | POST | `server:stat` | 查询文件或目录元数据 |
| `files/list` | GET | `server:read` | 远端 SFTP 目录列表 |
| `files/download` | GET | `server:download` | 下载远端文件数据流 |
| `files/mkdir` | POST | `server:mkdir` | 远端创建目录 |
| `files/rm` | POST | `server:delete` | 远端递归删除文件与目录 |
| `files/rename` | POST | `server:rename` | 远端重命名文件或目录 |
| `files/copy` | POST | `server:copy` | 远端复制文件或目录 |
| `files/move` | POST | `server:move` | 远端移动文件或目录 |
| `files/upload` | POST | `server:upload` | 远端上传与覆盖文件 |
| `files/attrs` | POST | `server:attrs` | 远端设置文件权限位/属主 |
| `sudo/request` | POST | `sudo:request` | 申请 Sudo 凭据提权 |
| `sudo/forget` | POST | `sudo:forget` | 清空内存中的 Sudo 凭据 |
| `tunnel/start` | POST | `tunnel:start`（可代偿 `tunnel:tcp:local` / `tunnel:tcp:remote` / `tunnel:tcp:socks` / `tunnel:udp:local` / `tunnel:udp:socks` / `tunnel:tun`） | 启动 SSH 端口转发（含 `proto=udp` 的 UDP 转发、`udp=true` 的 SOCKS5 UDP ASSOCIATE、`type=tun` 的 TUN 隧道） |
| `tunnel/list` | GET | `tunnel:list` | 查询端口转发与代理列表 |
| `tunnel/stop` | POST | `tunnel:stop` | 停止指定的端口转发 |
| `webproxy/start` | POST | `webproxy:start` | 启动内网 Web 反代映射 |
| `webproxy/stop` | POST | `webproxy:stop` | 停止指定的 Web 反代 |
| `net/tcp` | WS | `net:tcp` | 发起原生 TCP 桥接隧道 |
| `net/http` | POST | `net:http` | 服务端代发 HTTP 出向请求 |
| `apps/list` | GET | `apps:list` | 获取本地已安装应用 |
| `apps/validate` | POST | `apps:validate` | 校验应用包结构（.qxp / 下载链接 / Git 仓库） |
| `apps/git-branches` | POST | `apps:validate` | 枚举 Git 仓库远端分支，供安装前选择 |
| `apps/install` | POST | `apps:install` | 解包安装第三方应用（.qxp / 下载链接 / Git 仓库） |
| `apps/uninstall` | POST | `apps:uninstall` | 卸载应用并清理数据 |
| `apps/link` | POST | `apps:link` | 软链接开发目录为应用 |
| `apps/enabled` | POST | `apps:toggle` | 启用或禁用目标应用 |
| `perm/grants` | GET | `perm:read` | 查看所有应用的权限分配 |
| `perm/grant` | POST | `perm:grant` | 批量授予指定应用权限 |
| `perm/revoke` | POST | `perm:revoke` | 批量撤销指定应用权限 |
| `perm/clear` | POST | `perm:clear` | 清空指定应用的全部权限 |
| `storage/list` | GET | `storage:list` | 列出应用私有目录文件 |
| `storage/read` | GET | `storage:read` | 读取应用私有文件 |
| `storage/write` | POST | `storage:write` | 写入应用私有文件 |
| `storage/delete` | POST | `storage:delete` | 删除应用私有文件 |
| `storage/mkdir` | POST | `storage:mkdir` | 创建应用私有子目录 |
| `storage/rename` | POST | `storage:rename` | 重命名应用私有文件 |
| `secret/get` | GET | `secret:read` | 读取应用私有加密机密 |
| `secret/set` | POST | `secret:write` | 保存应用私有加密机密 |
| `secret/delete` | POST | `secret:delete` | 删除应用私有机密项 |
| `secret/list` | GET | `secret:list` | 列出应用私有机密键名 |
| `localfs/list` | GET | `local:list` | 宿主机本地目录文件列表 |
| `localfs/read` | GET | `local:read` | 宿主机本地文件读取下载 |
| `localfs/write` | POST | `local:write` | 宿主机本地文件上传写入 |
| `localfs/mkdir` | POST | `local:mkdir` | 宿主机本地创建新目录 |
| `localfs/rename` | POST | `local:rename` | 宿主机本地重命名文件 |
| `localfs/delete` | POST | `local:delete` | 宿主机本地文件彻底删除 |
| `logs/list` | GET | `logs:read` | 分页查询审计日志明细 |
| `logs/settings` | GET | `logs:settings:read` | 查询审计日志配置 |
| `logs/settings` | POST | `logs:settings:write` | 修改审计详细模式与保留期 |
| `logs/verbose` | POST | `logs:verbose` | 快速开关详细审计模式 |
| `logs/archive` | POST | `logs:archive` | 立即打包触发日志归档 |
| `logs/clear` | POST | `logs:clear` | 彻底清空工作区审计日志 |
| `audit/note` | POST | `audit:note` | 记录应用审计备注项 |
