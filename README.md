<p align="center"><img src="./images/icon.png" width="80" alt="TypX"></p>

<h1 align="center">TypX</h1>

<p align="center">
  <strong>本地 Markdown 写作与排版，一键复制到微信公众号和知乎</strong><br>
  <strong>A local-first Markdown editor for publishing to WeChat and Zhihu</strong>
</p>

<p align="center">
  <a href="https://github.com/LuckyZ10/TypX/releases/download/v1.0.1/TypX-Setup-1.0.1.exe"><strong>下载 Windows 安装包 / Download v1.0.1</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/LuckyZ10/TypX/releases/latest">最新正式版 / Latest release</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/LuckyZ10/TypX/issues">反馈 / Issues</a>
</p>

<p align="center">Windows 10 / 11 · 64 位 / 64-bit</p>

<p align="center"><a href="#中文">中文</a> &nbsp;·&nbsp; <a href="#english">English</a></p>

![TypX 的写作界面，左边是文章列表，中间是 Markdown 源码，右边是实时排版预览](./images/overview.png)

## 中文

TypX 在一个桌面工作区里管理本地 Markdown 文章。可以直接在排版后的正文里写作，也可以打开源码和右侧预览。文章保存在你选择的文件夹中。

### 写作与排版

- **所见即所得**。直接编辑标题、列表、图片、表格和公式。用 `Ctrl+/` 切换源码，按需开启右侧预览。
- **表格编辑**。方向键在单元格之间移动，拖动把手可以调整数据行或整列的顺序。
- **主题和公式**。内置多套主题，支持自定义 CSS、KaTeX 预览和代码高亮。应用界面跟随系统浅色或深色外观。
- **写作工具**。用 `Ctrl+K` 打开命令面板，通过大纲跳转标题。支持正则搜索替换、专注模式与直接粘贴截图。
- **本地项目**。底部标签切换文章文件夹。需要跨设备时，可按项目连接坚果云 WebDAV。

<p align="center">
  <img src="./images/wysiwyg.png" width="850" alt="TypX 深色写作界面，直接编辑标题、表格和公式">
</p>

### 复制到公众号或知乎

| 目标 | 复制效果 |
| --- | --- |
| 微信公众号 | 将选中的排版主题内联到正文，并将公式转换为适配公众号的 SVG。 |
| 知乎专栏 | 先把本地和普通外链配图转存到知乎，再复制图文。正文保留标题、列表、引用、表格、代码和公式结构，由知乎应用样式。 |

复制带图文章到知乎时，TypX 会打开独立的 Edge 或 Chrome 窗口。首次请登录与目标草稿相同的知乎账号。验证码登录遇到 10001 时，可以改用知乎 App 扫码。看到「已复制到知乎」后，在目标草稿正文按一次 `Ctrl+V`。

<p align="center">
  <img src="./images/publish.png" width="850" alt="TypX 知乎阅读主题和发布菜单，可选择复制到公众号、知乎或 Markdown">
</p>

### 安装与更新

1. 下载并运行 Windows 安装包。已安装 TypX 的用户可以在应用内检查更新。
2. 点击底部的 `+`，添加一个存放 Markdown 文章的文件夹。
3. 在「写作」中编辑，再到「发布预览」选主题和复制目标。

v1.0.1 新增知乎配图预上传和「知乎阅读」预览主题，并将登录移到 Edge 或 Chrome。每个版本附有 `SHA256SUMS.txt` 供校验。[v1.0.1 发布说明](https://github.com/LuckyZ10/TypX/releases/tag/v1.0.1) · [历史版本](https://github.com/LuckyZ10/TypX/releases)

TypX 由独立开发者维护，写作与排版核心功能可免费使用。欢迎在 GitHub 提交问题或建议，也可以自愿赞助后续开发。[问题反馈](https://github.com/LuckyZ10/TypX/issues) · [爱发电](https://ifdian.net/a/SiliconQuest)

## English

TypX is a Windows desktop workspace for writing and formatting local Markdown articles. Edit the formatted article directly, or open the source and an optional side preview. Articles stay in the folders you choose.

### Writing and formatting

- **WYSIWYG editing.** Edit headings, lists, images, tables, and math in the document. Use `Ctrl+/` to switch to Markdown source.
- **Table controls.** Use the arrow keys to move between cells and drag the handles to reorder data rows or columns.
- **Themes and math.** Choose a built-in theme or add your own CSS. TypX previews KaTeX and highlights code. The interface follows the system's light or dark appearance.
- **Writing tools.** Use `Ctrl+K` for the command palette or jump between headings in the outline. TypX also supports regex search and replace, focus mode, and pasted screenshots.
- **Local projects.** Switch folders using the project tabs. Optional Nutstore WebDAV sync is configured per project.

### Copy to WeChat or Zhihu

| Destination | What TypX copies |
| --- | --- |
| WeChat Official Accounts | The article with inline theme styles and WeChat-compatible SVG math. |
| Zhihu articles | The article with images uploaded to Zhihu and its headings, lists, quotes, tables, code, and math preserved for native formatting. |

For articles with images, TypX opens a dedicated Edge or Chrome window. Sign in with the same Zhihu account as the target draft. If Zhihu returns 10001 during SMS sign-in, try the QR code with the Zhihu app. Once TypX confirms the copy, paste into the draft with one `Ctrl+V`.

### Install and update

1. Download and run the Windows installer. Existing users can check for updates in TypX.
2. Click `+` in the bottom bar to add a folder containing Markdown articles.
3. Edit in **Write**, then choose a theme and a copy target in **Publish Preview**.

v1.0.1 adds Zhihu image uploads, the Zhihu Reading preview theme, and sign-in through Edge or Chrome. A `SHA256SUMS.txt` file is available with each release. [v1.0.1 release notes](https://github.com/LuckyZ10/TypX/releases/tag/v1.0.1) · [All releases](https://github.com/LuckyZ10/TypX/releases)

TypX is maintained by an independent developer. Core writing and formatting features are free. [Report an issue](https://github.com/LuckyZ10/TypX/issues) · [Support development](https://ifdian.net/a/SiliconQuest)
