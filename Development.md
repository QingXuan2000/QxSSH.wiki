# 参与开发

---

## 环境

- Go 1.27+
- 可选：Node（仅用于 `node --check` 语法检查，不参与构建）

## 构建与运行

```bash
go build -o qxssh .
./qxssh -conf ./devconf          # 用独立配置目录做开发
./qxssh -open -log-level debug   # 自动开浏览器 + debug 日志
```

## 编译与静态检查

```bash
go build ./...
go vet ./...
```

前端没有构建步骤，但可用 Node 做语法检查：

```bash
# 逐个文件检查（示例）
node --check internal/webui/assets/js/qxssh-sdk.js
```

## 代码结构

见 [架构与代码结构](Architecture)。要点：

- 后端 `internal/` 下按职责分包；`bootstrap` 是唯一装配点。
- 前端资源在 `internal/webui/`，用 `//go:embed` 内嵌。
- 每个功能都是一个应用，位于 `internal/webui/apps/<id>/`。

## 后端约定

- 新端点通过 `a.sys` / `a.sysPerm` / `a.sysPub` / `a.sysWS` 注册，权限键必须在 `internal/httpapi/permissions.go` 的目录中（否则启动 panic）。
- 数据持久化一律走 `config.Store`；远端能力一律走 `sshpool.Pool`。
- 日志用 `internal/logging`，敏感键自动脱敏。
- 注释遵循 Go 规范：包文档 + 导出符号注释。

## 前端约定

- 原生 ES Module，无打包器；应用通过绝对路径 `/assets/js/**` 引用 SDK。
- 组件来自 `core/components.js`，渲染用 `core/vdom.js`（`h` + `useState`）或 `core/signal.js`。
- 文案走 i18n：宿主用 `assets/language/`，应用用自带 `language/<code>.json`。
- 样式复用 `assets/css/*.css`（`variables`、`global`、`components`、`app-shell` 等）。
- 每个 JS 文件加文件头职责注释。

## 新增一个应用

1. 在 `internal/webui/apps/<id>/` 建 `manifest.json`、`index.html`、`app.js`、`app.css`（内置应用需 `systemApp: true`）。
2. 写 `language/zh-CN.json`、`en-US.json`（可选）。
3. 重启后出现在桌面 / 开始菜单。
4. 第三方应用开发请参考 `examples/Examples/` 与 [应用开发总览](App-Development)。

## 新增一种语言

1. 在 `assets/language/` 加语言包（复制现有包翻译）。
2. 在语言列表配置里登记该语言。
3. 应用若声明了该 `languages`，也补上对应 `language/<code>.json`。

## 内嵌资源与检查

内置应用资源位于 `internal/webui/apps/`，由 Go 的 `//go:embed` 统一打包。新增或修改应用目录后需确保其包含合法的 `manifest.json` 并声明 `entry`，重新执行 `go build ./...` 即可完成打包。

## 提交建议

- 保持改动聚焦；遵循周边代码风格与命名。
- 提交前跑 `go build ./... && go vet ./...`。
- 涉及前端时至少做一次 `node --check`。

## 发布

`go build` 产出单文件即可分发；无运行时依赖（SQLite 为纯 Go 驱动）。首次运行会在配置目录生成 `data.db` 与主密钥。
