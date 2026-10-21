# manifest.json 参考

---

`manifest.json` 是应用的元数据与能力声明，位于应用目录根部，**上限 64KB**。

## 字段

| 字段 | 类型 | 必需 | 说明 |
| --- | --- | --- | --- |
| `id` | string | ✅ | 应用唯一 ID，正则 `^[a-zA-Z0-9][a-zA-Z0-9\-_]{0,63}$`（字母数字开头，可含 `-`、`_`），且不能与内置应用重名 |
| `name` | string \| object | ✅ | 显示名。可写字符串，或 `{ "zh-CN": "…", "en-US": "…" }` |
| `nameKey` | string | | i18n 词条键（宿主词表） |
| `version` | string | | 版本号（建议语义化） |
| `description` | string \| object | | 描述，同 `name` 结构 |
| `descriptionKey` | string | | i18n 词条键 |
| `author` | string | | 作者 |
| `icon` | string | | 图标名（内置图标，如 `star`）或应用内图标文件路径（`.ico/.png/.jpg/.svg/.gif/.webp`） |
| `category` | string \| object | | 分类 | 
| `categoryKey` | string | | i18n 词条键 |
| `keywords` | string[] | | 搜索关键词（可含拼音） |
| `languages` | string[] | | 支持的语言代码，正则 `^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,8})*$`，最多 20 个 |
| `entry` | string | ✅ | 入口 HTML，必须存在、不能含 `..`（默认应为 `index.html`） |
| `permissions` | string[] | | 预声明权限（必须是已知权限 ID，见 [权限系统](Permissions)） |
| `singleton` | bool | | 单实例：已打开时再启动则聚焦已有窗口 |
| `preferredSize` | object | | 首选窗口尺寸 `{ width, height, minWidth, minHeight }` |
| `apis` | object[] | | 对外暴露的 API（见下） |
| `systemApp` | bool | | **仅内置应用**：标记为系统应用 |
| `disableable` | bool | | **仅内置应用**：允许被用户禁用 |

> ⚠️ 第三方应用**不得**声明 `systemApp` 或 `disableable`（校验会拒绝）；`id` 也不能冒用内置应用 ID。

## `apis` 条目

声明本应用对外提供的 API，允许其它应用通过 `callAppApi(id, name, args)` 调用：

| 字段 | 类型 | 必需 | 说明 |
| --- | --- | --- | --- |
| `name` | string | ✅ | API 名，正则 `^[a-zA-Z][a-zA-Z0-9._\-]{0,63}$`，不可重复 |
| `description` | string | | 描述，≤400 字符 |
| `version` | string | | API 版本 |
| `needsWindow` | bool | | 调用前是否需要先打开应用窗口 |
| `launch` | string | | `window` / `background` / 空 |
| `perm` | string | | 调用方所需权限（必须是已知权限 ID） |

约束：`apis` 最多 64 条；`launch` 非法或 `perm` 未知都会被拒绝。

## 完整示例

```json
{
  "id": "my-app",
  "name": { "zh-CN": "我的应用", "en-US": "My App" },
  "nameKey": "app.myapp.name",
  "version": "1.0.0",
  "description": { "zh-CN": "一个示例应用", "en-US": "A demo app" },
  "author": "You",
  "icon": "star",
  "category": "工具",
  "keywords": ["demo", "示例", "shili"],
  "languages": ["zh-CN", "en-US"],
  "entry": "index.html",
  "singleton": true,
  "preferredSize": { "width": 900, "height": 600, "minWidth": 560, "minHeight": 360 },
  "permissions": ["sys:read"],
  "apis": [
    {
      "name": "hello",
      "description": "Say hello: { name } -> string",
      "version": "1",
      "launch": "background",
      "perm": "sys:read"
    }
  ]
}
```

## `localizedText` 的两种写法

`name`、`description`、`category` 接受：

```json
"name": "My App"
```

或

```json
"name": { "zh-CN": "我的应用", "en-US": "My App" }
```

## 校验时机

- **安装 / 链接**时校验：ID 合法性、entry 存在、权限已知、语言合法、apis 合法、icon 文件存在等。
- **启动时**再次校验路由表权限键与目录一致性。
- 校验失败会返回中文错误说明。

## 图标

- `icon` 写内置图标名（如 `terminal`、`star`、`package`）直接用宿主图标。
- 或写应用内相对路径，安装时校验扩展名与存在性；打包时务必包含该文件。

### 按主题配色

`icon` 也可以是对象，分别给亮色与暗色模式各指定一枚图标：

```json
{ "icon": { "light": "logo-light.svg", "dark": "logo-dark.svg" } }
```

- 两侧各自可以是内置图标名，也可以是应用包内的相对路径文件（`.svg` `.png` `.jpg` `.ico` `.gif` `.webp`）。
- 只给一侧时另一侧沿用同一取值；两侧相同则收敛为单图标。
- 宿主同时挂载两枚，靠根节点 `.dark` 切换可见性，所以切主题不触发重渲染。
