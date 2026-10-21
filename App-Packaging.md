# 打包、安装与发布

---

## 安装包格式：ZIP（后缀 `.qxp`）

应用包是一个 **ZIP 文件**，后缀必须为 **`.qxp`**，其中 `manifest.json` 位于**压缩包根目录**（不是再套一层子文件夹）：

```
my-app.zip
  manifest.json
  index.html
  app.js
  app.css
  language/zh-CN.json
  language/en-US.json
```

## 限制与校验

| 约束 | 值 |
| --- | --- |
| ZIP 大小 | ≤ 50 MB |
| 文件数 | ≤ 500 |
| 解压后总量 | ≤ 100 MB |
| manifest.json | ≤ 64KB |
| 路径 | 不得以 `/` 开头或含 `..` |

安装时校验：`id` 合法且不与内置冲突、`entry` 必须存在且为 `.html/.htm`、`permissions` 均为已知权限、`languages` 合法且 ≤20、`apis` 合法（≤64、launch 取值合法、perm 已知）、`icon` 若为文件则类型受支持且存在。失败会返回中文错误。

> 包内**不得**声明 `systemApp` / `disableable`（那是内置应用专用）。

## 打包

在应用目录内打包，注意 `manifest.json` 必须在压缩包根：

```bash
# Linux / macOS（在应用目录内执行）
zip -r ../my-app.zip . -x "*.git*"

# 或从父目录打包内容而非目录本身
cd my-app && zip -r ../my-app.zip .
```

**Windows PowerShell：**

```powershell
# 在应用目录内
Compress-Archive -Path * -DestinationPath ..\my-app.zip -Force
```

> ⚠️ 用 `Compress-Archive` 时若写成 `Compress-Archive -Path my-app\* ...`，得到的是正确的根结构；若写成 `Compress-Archive -Path my-app ...` 则会多出一层 `my-app/` 目录，导致找不到 `manifest.json`。

## 安装

在桌面打开「应用管理器」→ **安装** → 选择 `.qxp` 包（上传的包必须是 `.qxp` 后缀；若用下载 URL 安装则不校验后缀）。或走 API：

```js
import { installApp } from '/assets/js/core/qxssh-api.js';
// pkg 为文件（FormData）或安装所需载荷
await installApp(pkg);
```

也支持直接从 **Git 仓库**安装：填仓库地址，可选指定分支与仓库内子目录（monorepo 场景）。分支枚举同样是内置引擎发起的远端 ref 列表查询，无需本机 git。先用 `getGitBranches(url)` 枚举分支，再提交：

```js
import { validateApp, installApp, getGitBranches } from '/assets/js/core/qxssh-api.js';
const { defaultBranch, branches } = await getGitBranches('https://github.com/owner/repo.git');
await validateApp({ git: 'https://github.com/owner/repo.git', branch: defaultBranch, path: 'apps/my-app' });
await installApp({ git: 'https://github.com/owner/repo.git', branch: defaultBranch, path: 'apps/my-app' });
```

Git 安装由内置的纯 Go Git 引擎（`go-git`）完成，**不依赖系统 `git` 命令**。流程是浅克隆（单分支、`depth = 1`、不取 tag）到临时缓存再拷贝进 `apps/<id>`，缓存按 URL + 分支复用 5 分钟；安装后在目录内写入 `.qx-git` 记录来源（URL / 分支 / 提交 / 子目录），列表接口据此把 `source` 标为 `git`。仓库根目录没有 `manifest.json` 时需用 `path` 指定应用所在子目录。

## 开发模式（链接本地目录）

不想每次打包，可把**本地目录**直接链接进来：

```js
import { linkApp } from '/assets/js/core/qxssh-api.js';
await linkApp('D:\\Projects\\my-app');   // 必须是绝对路径
```

- 通过 `POST apps/link`（需 `apps:link` 权限）建立链接：在 `apps/<id>/` 下写一个 `.qx-source` 标记文件，内容是源目录绝对路径。
- 之后应用文件从**源目录**读取，改完刷新即可生效。
- 与正式安装互斥：同一 `id` 若已正式安装，需先卸载再链接。
- 需要 `apps:link` 权限。

## 启用 / 禁用 / 卸载

| 操作 | API |
| --- | --- |
| 启用 / 禁用 | `setAppEnabled(id, enabled)`（`apps:toggle` 权限） |
| 卸载 | `uninstallApp(id)`（`apps:uninstall` 权限） |
| 列出 | `listUserApps()`（`apps:list` 权限） |
| 校验（不安装） | `validateApp(pkg)`（`apps:validate` 权限） |

> **禁用等同卸载**：被禁用的应用无法启动，其已打开的窗口会被关闭，其它应用也无法再调用它的 API。

## 权限与授权

- 安装 `.qxp` 包时，`manifest.permissions` 声明的权限会**随安装动作一并授予**（安装动作即用户同意）。
- 开发模式链接本地目录（`apps/link`）**不会**自动授予；应用首次调用受限 API 时会触发授权申请。
- 用户可在应用管理器中随时授予 / 撤销（需 `perm:grant` / `perm:revoke` 权限）。
- 卸载会清除该应用的授权。

## 发布清单

发布前建议检查：

- [ ] `manifest.json` 字段完整、`id` 唯一、版本号已更新
- [ ] `entry` 指向存在的 HTML，且入口 HTML 引入了所需 CSS
- [ ] 需要的图标文件已包含，或在 `icon` 里用内置图标名
- [ ] `permissions` 只声明真正需要的（最小权限）
- [ ] `apis` 的 `perm` 与 `description` 准确
- [ ] 已准备 `language/*.json` 词表（若有 `languages`）
- [ ] 在干净环境安装测试通过
- [ ] 版本号与 `version` 字段一致

## 版本与更新

QxSSH 以 `id` 识别应用。更新只需**用同 id 重新安装**：`installAppZip` 会先删除旧目录再解压，因此会**整体替换**（应用私有存储在 `appdata/<id>/` 中，独立于代码目录，不受影响）。请务必保留 `id` 不变以延续授权与存储。
