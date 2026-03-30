# claude-rebuild

一个偏 Claude 风格的个人主题仓库。

这套主题的目标不是精确复刻官方界面，而是提炼出一组稳定的视觉约束：

- 暖白背景，而不是冷白背景
- 对比靠明度，而不是靠高饱和颜色
- 强调色偏棕金，而不是偏蓝紫
- 语义色统一降饱和，减少“炸屏感”

## 当前内容

- `themes/app/claude-rebuild.json`
  - 通用 app 配色 JSON
- `terminal/iterm2/claude-rebuild.itermcolors`
  - iTerm2 主题文件
- `editors/vscode/claude-rebuild-color-customizations.jsonc`
  - VS Code 配色片段
- `browser/stylus/claude-rebuild.user.css`
  - 浏览器通用用户样式起步版
- `docs/palette.md`
  - 调色思路与主色板

## 设计原则

### 1. 纸感优先
背景不使用纯白，而使用带一点暖调的浅米白。

### 2. 墨感文字
正文颜色不使用纯黑，而使用深棕灰，让长时间阅读更稳。

### 3. 低饱和强调
按钮、光标、关键词等强调位，统一使用低饱和棕金色。

### 4. 颜色服务结构
颜色只负责帮助分层，不负责抢夺注意力。

## 主色板

| Token | Hex |
|---|---|
| Background | `#FAF7F2` |
| Foreground | `#3B342E` |
| Accent | `#9C6B2F` |
| Card / Grouped | `#F3EEE7` |
| Layer 2 | `#ECE5DC` |
| Selection | `#E9E2D8` |
| Comment / Muted | `#A69C90` |
| Green | `#7F936F` |
| Blue | `#7E97B1` |
| Purple | `#947F9C` |
| Orange | `#B9834B` |
| Red | `#B46A61` |
| Yellow | `#C5A256` |
| Teal | `#6F8F87` |

## 使用方式

### App JSON
把 `themes/app/claude-rebuild.json` 导入你的应用，或者手动复制色值。

### iTerm2
在 iTerm2 中打开：

`Settings → Profiles → Colors → Color Presets → Import`

然后选择 `terminal/iterm2/claude-rebuild.itermcolors`。

### VS Code
打开你的 `settings.json`，把 `editors/vscode/claude-rebuild-color-customizations.jsonc` 里的内容合并进去。

### Stylus
安装 Stylus 后，把 `browser/stylus/claude-rebuild.user.css` 导入或新建样式粘贴进去。

## 后续计划

- 增加 Chrome / Helium 外壳配色说明
- 增加 Cursor / Obsidian 版本
- 增加 Git diff / delta / bat / starship 终端生态配套
- 增加深色版 `claude-rebuild-dark`

## 建议仓库名

- `claude-rebuild`
- `claude-rebuild-theme`
- `warm-paper-ui`

## License

MIT
