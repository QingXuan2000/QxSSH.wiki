# SDK：宿主桥

---

宿主桥（`/assets/js/app-bridge.js`）是应用与桌面宿主之间的 `postMessage` RPC 通道。它提供窗口控制、通知、剪贴板、应用互调、事件总线与主题联动等能力。

```js
import {
  bootApp, setTitle, notify, hostToast, writeClipboard, hostDialog,
  callAppApi, provideApi, publishEvent, onEvent,
} from '/assets/js/app-bridge.js';
```

## 启动与上下文

| 名称 | 说明 |
| --- | --- |
| `bootApp(render, opts?)` | 标准启动：等待宿主 `init` 后调用 `render({ root, ctx })`，返回的清理函数在窗口关闭时执行 |
| `bootAppNoInit(render, { root })` | 同上但不等待 `init` |
| `appBoot({ root })` | 返回 promise 化的启动上下文 |
| `onInit(fn)` | 订阅一次 `init` 事件 |
| `getContext()` | 当前上下文（`hostId`、`appId`、`windowId` 等） |
| `getHostInfo()` | 宿主 / 会话信息 |
| `getWorkspaceInfo()` | 当前工作区（主机）信息 |

## 窗口

| 名称 | 说明 |
| --- | --- |
| `setTitle(text)` | 设置窗口标题 |
| `setTitleAccent(color)` | 标题强调色 |
| `setWindowBadge(text)` | 窗口角标（如未读数） |
| `windowFlash()` | 任务栏闪烁提醒 |
| `windowControl(action)` | `minimize` / `maximize` / `toggle-maximize` / `restore` / `reload` |
| `getWindowRect()` / `setWindowRect(rect)` | 读取 / 设置窗口位置与大小 |
| `reloadApp(id)` | 重载指定应用窗口 |
| `closeSelf()` | 关闭自身窗口 |
| `listWindows()` | 列举所有窗口 |
| `windowClass(add, remove)` | 增删窗口 CSS class（用于自定义样式钩子） |

## 外观

| 名称 | 说明 |
| --- | --- |
| `setTheme(mode)` | 切换主题（`light` / `dark` / `system`） |
| `applyStoredTheme()` | 应用已保存的主题 |
| `onThemeChange(fn)` | 主题变化回调 |
| `applyWallpaper()` | 应用（下一张）壁纸 |
| `setGlass(alpha)` / `applyStoredGlass()` | 玻璃拟态强度 |
| `applyTaskbar(pos)` | 任务栏位置（`top` / `bottom`） |

## 通知、剪贴板与对话框

| 名称 | 说明 |
| --- | --- |
| `hostToast(text, kind)` | 宿主轻提示 |
| `notify({ title, body, tag, silent })` | 系统通知（需 `ui:notify`） |
| `writeClipboard(text)` | 写剪贴板 |
| `hostDialog({ kind, title, desc, ... })` | 宿主对话框：`alert` / `confirm` / `prompt` |
| `pickPath({ type, start, title, timeout, keepOpen })` | 让用户选择文件 / 目录，返回路径或 `null` |
| `openSettings(tab)` | 打开设置窗口（需 `ui:settings`） |

## 应用清单与互调

| 名称 | 说明 |
| --- | --- |
| `listApps()` | 列出应用 |
| `notifyAppsChanged()` | 通知宿主应用列表已变 |
| `openApp(id, opts)` | 打开某应用 |

## 应用间 API

应用可以对外暴露 API（在 manifest 的 `apis` 里声明），也可以调用别的应用暴露的 API：

| 名称 | 说明 |
| --- | --- |
| `provideApi(name, handler, opts)` | 注册自己的 API：`handler(args, ctx)`，`ctx` 含 `from`、`signal`、`progress` |
| `revokeApi(name)` | 注销 |
| `callAppApi(appId, api, args, opts)` | 调用别的应用的 API；`opts` 支持 `signal`、`timeout` |
| `callAppApis(calls, opts)` | 批量调用 |
| `listAppApis(appId, opts)` | 列出某应用暴露的 API |
| `onAppApiChange(fn, appId)` | 订阅 API 变化 |
| `APP_API_ERR` | 错误码常量（如取消、超时、未知 API） |

调用内置应用的 API 示例：

```js
// 终端执行命令
await callAppApi('terminal', 'open', { command: ['uname', '-a'], name: 'My App' });
// 文件应用跳转目录
await callAppApi('files', 'open', { path: '/etc' });
// 浏览器打开内网地址
await callAppApi('browser', 'open', { url: 'http://router.local', mode: 'socks' });
```

提供 API 示例（支持进度与取消）：

```js
provideApi('myapp.slow', (args, ctx) => new Promise((resolve, reject) => {
  const timer = setInterval(() => {
    if (ctx.signal?.aborted) { clearInterval(timer); reject(new Error('aborted')); return; }
    ctx.progress({ step: 1, of: 3 });
    // ...
  }, 500);
}), { description: 'demo', version: '1' });
```

## 事件总线

| 名称 | 说明 |
| --- | --- |
| `publishEvent(topic, payload)` | 发布事件 |
| `onEvent(pattern, fn)` | 订阅事件（`pattern` 支持 `*` 通配，如 `myapp:*`）；回调 `(payload, meta)`，`meta` 含 `topic`、`from` |
| `onWindowState(fn)` | 订阅窗口状态（如最小化 / 聚焦 / 关闭）变化 |

## 权限

| 名称 | 说明 |
| --- | --- |
| `requestAppPermission(need)` | 申请权限数组，返回是否获批 |
| `notifyPermChanged(app)` | 通知权限已变化 |
