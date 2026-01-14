TinyEditor 继承自 Quill 2.0，包含了 Quill 2.0 的所有特性，并扩展了一些实用的特性。

## 工具栏菜单

默认工具栏菜单

```javascript
[
  [{ header: [] }],
  ['bold', 'italic', 'underline', 'link'],
  [{ list: 'ordered' }, { list: 'bullet' }],
  ['clean'],
]
```

该默认工具栏菜单已从 `@opentiny/fluent-editor` 导出

```javascript
import { DEFAULT_TOOLBAR } from '@opentiny/fluent-editor'
```

同时也导出了全量工具栏菜单

```
import { FULL_TOOLBAR } from '@opentiny/fluent-editor'
```

## 默认特性

除了 Quill 的全部特性外，TinyEditor 默认支持以下特性：

- 格式刷，对应 toolbar 配置 `format-painter`
- 颜色选择，依赖 `quill-easy-color`
- 快捷菜单，依赖 `quill-shortcut-key` 

## 可配置特性

以下特性默认不开启，可按需引入和配置：

- `table-up` 表格，依赖 `quill-table-up`
- `syntax` 代码块高亮，依赖 `highlight.js`
- `mention` @提醒
- `emoji` 表情，依赖 `@floating-ui/dom` / `@emoji-mart/data` / `emoji-mart`
- `formula` 可编辑公式，依赖 `mathlive`
- `markdownShortcuts` Markdown 快捷键，依赖 `quill-markdown-shortcuts`
- `uploader` 文件上传，对应 toolbar 配置 `file` / `image` / `video`
- `counter` 字符统计
- `screenshot` 截屏，依赖 `html2canvas`
- `i18n` 国际化
- `header-list` 标题列表，依赖 `quill-header-list`
- `toolbar-tip` 工具栏提示，依赖 `quill-toolbar-tip`
- `image` 图片工具栏
- `collaborative-editing` 协同编辑，依赖 `quill-cursors` / `y-protocols` / `y-quill` / `yjs` / `y-indexeddb` / `y-websocket`
