# SDK：组件库与国际化

---

前端是一套原生 ES Module 基础库，无框架、无构建。应用按需引入。

## 虚拟 DOM（core/vdom.js）

| 导出 | 说明 |
| --- | --- |
| `h(type, props, children)` | 创建虚拟节点（`type` 可为标签名、组件函数、`Fragment`） |
| `text(value)` | 文本节点 |
| `Fragment` | 透明包裹多个子节点 |
| `Portal(to, children)` | 渲染到其它容器 |
| `useState(initial)` | 本地状态，返回 `{ value, next }`（`next` 赋值触发重渲染） |
| `createView(container)` | 创建视图，`view.update(() => tree)` / `view.unmount()` |
| `render(container, vnode)` / `mount` / `patch` / `unmount` | 底层渲染 |
| `dom(tag, props, children)` | 直接创建真实 DOM |
| `island(vnode, to)` | 独立挂载区 |

组件内可用 `onMount` / `onUnmount` 属性钩子，`ref` 获取元素，`key` 做列表 diff。

## 响应式（core/signal.js）

| 导出 | 说明 |
| --- | --- |
| `signal(initial)` | 可读写的信号，`.value` 读写 |
| `computed(fn, deps)` | 派生值 |
| `effect(fn)` | 副作用，追踪依赖 |
| `batch(fn)` | 批量更新 |
| `untrack(fn)` | 不追踪依赖 |

```js
const count = signal(0);
const doubled = computed(() => count.value * 2, [count]);
count.value++;
```

## DOM 与格式化工具（core/dom.js）

| 导出 | 说明 |
| --- | --- |
| `$(sel, root)` / `$$(sel, root)` | querySelector(All) |
| `esc(s)` | HTML 转义 |
| `fmtSize(n)` / `fmtRate(v)` / `fmtCount(n)` | 字节 / 速率 / 计数格式化 |
| `fmtTime(t)` / `fmtDur(sec)` / `timeAgo(when)` | 时间格式化 |
| `debounce(fn, wait)` / `throttle(fn, wait)` | 防抖 / 节流 |
| `createPoller(fn, ms, opts)` | 轮询器（`start` / `dispose`） |
| `isMac()` / `modLabel()` / `isMod(e)` | 平台判断与快捷键显示 |

## 快捷反馈（core/ui.js）

| 导出 | 说明 |
| --- | --- |
| `toast(text, type, timeout)` | 应用内提示 |
| `confirmAction(title, desc, opts)` | 确认对话框，返回 `bool` |
| `copyText(text)` | 复制文本 |
| `task(fn, opts)` | 包装异步任务（自动 toast 成功 / 失败） |

## 组件库（core/components.js）

统一风格的应用内组件，全部为函数：

| 分组 | 组件 |
| --- | --- |
| 布局 | `card`、`FloatCard`、`sectionTitle`、`sidebarSections`、`sideAction`、`toolbar`、`statusBar`、`listRow` |
| 表单 | `inputField`、`textareaField`、`selectField`、`PasswordField`、`Checkbox`、`SwitchToggle`、`SliderField`、`StepperField`、`RadioGroup`、`TagInput`、`KvEditor`、`SearchSelect`、`FileDrop`、`field` |
| 导航 | `Tabs`、`breadcrumb`、`pagination`、`steps`、`segmented`、`chipGroup`、`Tree` |
| 数据 | `table`、`keyValue`、`kvGrid`、`JsonViewer`、`LogPanel`、`codeBlock`、`timeline` |
| 状态 | `badge`、`statusDot`、`alertBar`、`spinner`、`skeleton`、`emptyState`、`errorState`、`emptyAction`、`progressBar`、`progressRing`、`segmentedBar`、`statTile` |
| 交互 | `dialog`、`DialogPanel`、`promptDialog`、`ConfirmBar`、`menu`、`MenuPanel`、`openPopper`、`DropdownButton`、`AsyncButton`、`Collapsible`、`loadingMask` |
| 输出 | `execResultCard`、`execResults`、`copyButton`、`copyField`、`kbd`、`iconButton`、`tipAttrs` |
| 图标 | `icon`、`iconNames`、`hasIcon`（来自 `icons/index.js`） |

```js
import { card, table, badge, dialog } from '/assets/js/core/components.js';
import { h } from '/assets/js/core/vdom.js';

root.append(card('主机', [h('span', { text: 'node-01' })]));
root.append(table(
  [{ key: 'name', label: '名称' }, { key: 'st', label: '状态', render: (r) => badge(r.st, 'success') }],
  [{ name: 'node-01', st: '在线' }],
));
```

> 组件样式来自 `/assets/css/components.css` 等；应用入口 HTML 应引入这些样式表。完整演示见 `examples/Examples/`。

## 应用外壳（core/app-shell.js）

`createAppShell(el, { tabs, active, onChange, actions, sideTop })` 构建带页签 / 侧栏 / 操作区的应用外壳，返回 `{ setTabs, setMain, destroy }` 等。

## 图标（icons/index.js）

| 导出 | 说明 |
| --- | --- |
| `icon(name, cls)` | 返回图标 HTML 字符串 |
| `iconNames()` | 全部图标名 |
| `hasIcon(name)` | 是否存在 |
| `appIcon(name, cls, appId)` | 应用图标 |

## 国际化（core/i18n.js + core/i18n-ui.js）

| 导出 | 说明 |
| --- | --- |
| `t(key, fallback)` | 取词条 |
| `tf(key, params)` | 取词条并插值 `{ v1 }`、`{ v2 }`… |
| `lang()` / `setLang(code)` / `onLangChange(fn)` | 当前语言 / 切换 / 订阅 |
| `setupI18n(dir, opts)` | 加载词表目录 |
| `setupAppI18n({ base, languages, scope })` | 按应用目录加载自带词表（默认 `./language`） |
| `listLangs()` / `negotiateLang()` | 语言列表 / 协商 |
| `i18nSelect(...)` / `i18nButton(...)` / `i18nMenu(...)` | 语言切换控件 |
| `withI18n(renderFn)` | 语言变化自动重渲染包装 |

应用的词表放在 `language/<code>.json`：

```js
import { setupAppI18n } from '/assets/js/core/i18n-ui.js';
import { t, tf } from '/assets/js/core/i18n.js';

await setupAppI18n({ base: new URL('./language', import.meta.url).href, languages: ['zh-CN', 'en-US'], scope: 'my-app' });
t('app.myapp.title');
tf('app.myapp.greeting', { v1: 'World' });
```

> **建议在 `bootApp` 之前完成 `setupAppI18n`**，以便首屏即为正确语言。

## 代码编辑器（core/code-editor.js）

| 导出 | 说明 |
| --- | --- |
| `CodeEditor` | 代码编辑器组件（高亮、行号、语言） |
| `codeField(label, opts)` | 编辑器表单字段 |
| `highlightCode` / `highlightHTML` / `tokenize` | 高亮 / 分词 |
| `languages()` / `languageForFile(name)` / `isTextFile(name)` | 语言识别 |
| `registerLanguage(name, rules, aliases)` | 注册语言 |

## 图表（core/charts.js）

| 导出 | 说明 |
| --- | --- |
| `LineChart` | 折线图组件 |
| `timeSeries(size, series)` | 时间序列数据 |
| `loadChartLib()` | 懒加载图表库 |

## 虚拟列表（core/virtual-list.js）

`VirtualList`（大数据列表）+ `scrollToRow(el, index, rowHeight, align)`。

## 偏好与数据视图

- `core/prefs.js`：`loadPrefs`、`getPref`、`setPref`、`getJSONPref`、`setJSONPref`、`prefSignal`、`delPref`、`flushPrefs`。
- `core/data-view.js`：`DataView` / `createDataView(o)` —— 面向表格数据的排序 / 筛选 / 分页视图模型。
