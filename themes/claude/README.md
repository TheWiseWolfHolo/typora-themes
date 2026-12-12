# Claude Editorial

[所有主题](../../README.md) · [English](#english) · [排版示例](../../examples/reading.md)

暖白纸面、炭灰夜色和陶土色细节。正文和标题用衬线字体，表格用无衬线字体，方便在长文中读数字。

| | [Typora 1](v1/) | [Typora 2](v2/) |
| --- | --- | --- |
| 文件 | `claude.css`、`claude-dark.css` | `v2/` 原生主题包 |
| 明暗 | 在主题菜单里分别选择 | 在「视图」里把浅色、深色都设为 Claude Editorial，外观选「自动」 |
| 代码高亮 | CodeMirror CSS | Warm Editorial 浅色和深色 Shiki 配色 |
| 工作区 | 经典编辑器与侧栏 | Workspace 可选 Editorial Card 悬浮页面或 Classic Docked 停靠布局 |
| 强调色 | 随亮暗样式变化 | Emphasis 可选 Terracotta 或 Literary Ink |

两版都能独立使用。主题优先使用系统已安装的 Anthropic 字体，也可使用 Georgia、思源宋体、宋体等本机字体。仓库不包含字体文件，也不会联网下载字体。

如果希望手动安装 Typora 2 版，可把 [`claude-editorial`](v2/themes/claude-editorial/) 整个目录复制到「设置 → 视图 → 打开文件夹」显示的主题目录。请把两份代码高亮文件和 `theme.toml` 放在一起。手动复制和安装扩展包选一种即可。

## English

[All themes](../../README.en.md) · [Sample document](../../examples/reading.md)

Claude Editorial pairs warm paper and charcoal backgrounds with terracotta accents. Serif headings and body text give way to sans-serif tables and tabular figures.

**[Typora 1](v1/)** uses separate light and dark stylesheets with CodeMirror highlighting. Install either file or both, then switch from the Themes menu.

**[Typora 2](v2/)** uses a single native theme with two Warm Editorial Shiki palettes. In **Settings → View**, choose Claude Editorial for both light and dark themes and set appearance to **Auto**. Under **Workspace**, choose **Editorial Card** or **Classic Docked**. Under **Emphasis**, choose **Terracotta** or **Literary Ink**.

For a manual installation, copy the entire [`claude-editorial`](v2/themes/claude-editorial/) folder into the directory opened by **Settings → View → Open Folder**. Keep the syntax files alongside `theme.toml`. You only need one installation method.

Both editions work without plugins. They use locally installed fonts, including Anthropic families if available. No fonts are bundled or downloaded.
