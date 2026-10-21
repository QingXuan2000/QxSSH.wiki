# 应用开发总览

---

QxSSH 的第三方应用就是**一个目录**：一个 `manifest.json` 加若干静态文件（HTML / JS / CSS）。它们运行在桌面的 iframe 里，通过 `postMessage` 桥与宿主通信，并可用 `/assets/js/**` 下的 SDK 访问系统能力。

> **不需要构建步骤**：应用是原生 ES Module，直接写、直接装。

> **官方应用仓库**：[`QxSSH-AppStore`](https://github.com/QingXuan2000/QxSSH-AppStore) —— `https://github.com/QingXuan2000/QxSSH-AppStore.git`。每个应用位于 `apps/<应用 ID>/` 子目录（例如 Docker 管理在 `apps/docker`），在应用管理器「从 Git 仓库安装」中填仓库地址 + 子目录即可安装，也可直接读源码学写法。

## 最小应用

```
my-app/
  manifest.json
  index.html
  app.js
```

`manifest.json`：

```json
{
  "id": "my-app",
  "name": { "zh-CN": "我的应用", "en-US": "My App" },
  "version": "1.0.0",
  "description": { "zh-CN": "示例", "en-US": "Demo" },
  "icon": "star",
  "category": "工具",
  "entry": "index.html"
}
```

`index.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>My App</title>
  <link rel="stylesheet" href="/assets/css/variables.css">
  <link rel="stylesheet" href="/assets/css/global.css">
  <link rel="stylesheet" href="/assets/css/app-page.css">
  <link rel="stylesheet" href="/assets/css/components.css">
  <link rel="stylesheet" href="/assets/css/app-shell.css">
</head>
<body>
  <div id="app" class="qx-app-root"></div>
  <script type="module" src="./app.js"></script>
</body>
</html>
```

`app.js`：

```js
import { bootApp, setTitle, hostToast } from '/assets/js/app-bridge.js';
import { h } from '/assets/js/core/vdom.js';

bootApp(({ root, ctx }) => {
  setTitle('My App');
  // root 是 #app 对应的容器；ctx 含 hostId / appId / windowId
  root.append(h('div', { class: 'pad' }, [`Hello from app ${ctx.appId}`]));
  hostToast('已启动');
  // 返回一个清理函数（窗口关闭时调用）
  return () => {};
});
```

用「应用管理器」的**安装**功能把这个目录打包为 `.qxp`（zip 格式）上传即可（见 [打包与发布](App-Packaging)）。

## 启动流程

```js
import { bootApp } from '/assets/js/app-bridge.js';

bootApp(({ root, ctx }) => { /* 渲染 */ return teardown; });
```

1. `bootApp` 等待宿主的 `init` 消息（拿到 `ctx`：`hostId`、`appId`、`windowId`、主题等）。
2. 调用你的 render 函数。
3. 返回的清理函数在窗口关闭 / 重载时调用。

变体：`bootAppNoInit(fn, { root })`（不等待 init）、`appBoot({ root })`（返回 promise 化的上下文）。也可用 `onInit(fn)` 手动挂在初始化事件上。

## 项目结构建议

```
my-app/
  manifest.json          必需
  index.html             入口（可由 manifest.entry 指定其它名）
  app.js                 主逻辑
  app.css                样式
  language/
    zh-CN.json           自带词表（可选，见下）
    en-US.json
  ...其它资源
```

## 引入 SDK

应用通过**绝对路径**引用内置 SDK（它们由宿主提供，无需随应用打包）：

```js
// 宿主桥：窗口、通知、剪贴板、应用互调、事件
import { bootApp, setTitle, notify, callAppApi } from '/assets/js/app-bridge.js';

// 基础库：虚拟 DOM、响应式、组件、工具
import { h, Fragment, createView, useState } from '/assets/js/core/vdom.js';
import { signal, computed } from '/assets/js/core/signal.js';
import { card, table, dialog } from '/assets/js/core/components.js';

// 系统 API（每个后端端点一个封装）
import * as api from '/assets/js/core/qxssh-api.js';

// 命令与网络工具箱
import { sh, runTable, which } from '/assets/js/core/appkit.js';

// 统一门面：qx.* （把上面这些聚合成一个对象）
import qx from '/assets/js/qxssh-sdk.js';   // 或 import { qx } from '/assets/js/qxssh-sdk.js'
```

## 能力地图

| 主题 | 页面 |
| --- | --- |
| manifest 字段与约束 | [manifest.json 参考](App-Manifest) |
| 窗口、通知、剪贴板、应用互调、事件、主题 | [SDK：宿主桥](SDK-Host-Bridge) |
| 主机、执行、文件、存储、机密、转发… | [SDK：系统 API](SDK-Core-API) |
| 命令、表格解析、后台任务、网络请求 | [SDK：执行与网络工具](SDK-Toolkit) |
| 组件库、虚拟 DOM、响应式、i18n、图表 | [SDK：组件库与国际化](SDK-UI-and-I18n) |
| 打包、安装、启用/禁用、发布 | [打包与发布](App-Packaging) |

## 完整示例

仓库 `examples/Examples/` 是一个**活文档应用**：把组件库、系统 API、宿主桥与平台模块全部演示一遍，并带自检（比对 `components.js` / `qxssh-api.js` 导出与清单是否一致）。它使用与第三方应用完全相同的 manifest 与 SDK，是最好的参考。

## 权限

系统遵循零默认权限原则，应用访问任何受限能力（包括自身私有存储与机密）均需显式声明或动态申请权限：

```js
import { requestAppPermission } from '/assets/js/app-bridge.js';
if (!(await requestAppPermission(['exec:run', 'server:read']))) return;
```

在 manifest 里声明 `permissions`：安装 `.qxp` 包时会**随安装动作一并授予**这些权限；以开发模式链接本地目录则不会自动授予，其余权限需在运行时申请。详见 [权限系统](Permissions)。

## 安全提醒

- 应用代码以**用户授予的权限**运行；`exec:run` / `local:write` / `hosts:credential` 等权限接近完全控制。
- 只在可信来源安装应用；用户可在应用管理器中随时撤销权限。
- 所有 API 调用都会进入[审计日志](Audit-Log)。
