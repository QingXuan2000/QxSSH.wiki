# 内置应用

---

桌面上的每个功能都是一个应用。内置应用与第三方应用使用**完全相同的 SDK 与 manifest 格式**，因此它们也是最好的学习范本（源码在每个应用的目录下）。

| 应用 | ID | 分类 | 说明 |
| --- | --- | --- | --- |
| 终端 | `terminal` | 工具 | SSH 终端：多标签、分屏、会话保存与自动重连 |
| 文件管理 | `files` | 文件 | SFTP 文件管理：上传下载、重命名、权限查看 |
| 主机管理 | `hosts` | 系统 | 主机增删改查、凭据与跳板 |
| 端口转发 | `tunnels` | 网络 | 本地 / 远程 / SOCKS5 转发 |
| 浏览器 | `browser` | 网络 | 内置浏览器，访问内网 Web 管理与设备控制台 |
| 批量执行 | `batch` | 工具 | 多主机并行执行命令并汇总结果 |
| 任务管理器 | `taskmon` | 系统 | 系统负载、进程树与传感器，可提权结束进程 |
| 审计日志 | `logs` | 系统 | 查看操作记录、权限申请与授权历史 |
| Systemd 管理器 | `systemd` | 系统 | Linux 系统服务、套接字与定时器的查看与管控（需 systemd 主机） |
| 设置 | `settings` | 系统 | 主题、壁纸、任务栏与偏好 |
| 应用管理器 | `store` | 系统 | 浏览、安装（.qxp / 下载链接 / Git 仓库）、启用 / 禁用与卸载应用 |

## 内置应用对外提供的 API

应用之间可以互相调用（见 [SDK：宿主桥](SDK-Host-Bridge)）。部分内置应用暴露了 API：

| 应用 | API | 说明 |
| --- | --- | --- |
| `terminal` | `open` | 打开一个终端标签，可选自动执行命令 `{ cwd?, command?, name? }` |
| `files` | `pick` / `open` / `stat` / `list` / `whereami` | 选择路径、跳转、stat、列目录、查询当前浏览位置 |
| `tunnels` | `create` / `stop` / `list` / `whereami` | 管理转发 |
| `browser` | `open` | 打开地址 `{ url, mode?: 'socks'\|'iframe' }` |

示例：

```js
import { callAppApi } from '/assets/js/app-bridge.js';

// 让终端执行一条命令
await callAppApi('terminal', 'open', { command: ['uname', '-a'], name: 'My App' });

// 打开一个内网地址
await callAppApi('browser', 'open', { url: 'http://router.local', mode: 'socks' });
```

## 启用 / 禁用

内置应用可被禁用（`disableable: true`），用户应用同样可以。**禁用等同卸载**：

- 从桌面、开始菜单与应用列表中移除，无法再启动；
- 已经打开的窗口会被立即关闭，后台（静默）实例一并销毁；
- 其它应用**不能再调用**它的 API（一律按「应用不可用」处理），也不能再为它创建会话；
- 与之绑定的会话随窗口关闭而吊销。

重新启用后即可像往常一样使用。

## 桌面本身不是应用

任务栏、开始菜单、窗口管理器、桌面图标布局属于**宿主 Shell**（`assets/js/desktop/**`、`assets/js/wm/**`），不在应用体系内。
