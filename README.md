<div align="center">
  <img width="130" src="media/star.svg" alt="Awesome">
  <h1>💻 Software Development Awesome</h1>
  <p>精选 <b>60+</b> 个实用开发资源：插件、软件、网站、书籍</p>
  <p>
    <a href="https://github.com/jingyulong/Web-Development-Collection/stargazers">
      <img src="https://img.shields.io/github/stars/jingyulong/Web-Development-Collection?style=social" alt="Stars">
    </a>
    <img src="https://img.shields.io/github/last-commit/jingyulong/Web-Development-Collection?label=最近更新" alt="Last Commit">
    <img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue" alt="License">
  </p>
</div>

> [!NOTE]
> 不求多而全，只求少而精。不定期更新好用的软件，清理旧软件。本人酷爱开源，所以开源的东西会多一点。

<p align="center">
  <a href="#plugin">🔌 插件</a> ·
  <a href="#software">💻 软件</a> ·
  <a href="#website">🌍 网站</a> ·
  <a href="#books">📕 书籍</a> ·
  <a href="#article">✍️ 文章</a> ·
  <a href="#technology-stack">🛠 技术栈</a> ·
  <a href="#license">📄 许可</a>
</p>

## 🔌 Plugin

### 🌐 Chrome Extensions

| 插件 | 简介 |
| --- | --- |
| **Chrono** | 下载管理器 - 替代原生的下载器，功能全面 |
| **IE Tab** | 在 Chrome 中使用 IE 内核浏览网页 |
| **OneTab** | 整合当前窗口标签到一个列表里，节省 Chrome 内存资源 |
| **Image Downloader** | 可以下载当前页面的图片，特别适合设计使用 |
| **SimpleUndoRecents** | 恢复最近关闭的标签 |
| **BuiltWith Technology Profiler** | 一个网站分析工具，它可以找出你访问的站点使用的建站技术 |
| **Tampermonkey** | The most popular userscript manager, with over 10 million users |

### 🧩 VS Plugins & Extensions

| 插件 | 简介 |
| --- | --- |
| [ReSharper](https://www.jetbrains.com/resharper/) | 实时分析代码质量、改善代码风格、代码重构，非常强大 |
| [Son of Obsidian](https://studiostyl.es/schemes/son-of-obsidian) | VS 主题，我非常喜欢的配色 |
| [FileIcons](https://github.com/madskristensen/FileIcons) | Adds file icons to Solution Explorer for files that Visual Studio doesn't provide icons for |

### 🤖 Pi Coding Agent Packages

> [!TIP]
> 终端 AI 编程代理 [pi.dev](https://pi.dev) 的插件。按需复制安装，每行一个：
>
> ```bash
> pi install npm:pi-web-access
> pi install npm:pi-subagents
> pi install npm:pi-mcp-adapter
> pi install npm:pi-lens
> pi install npm:pi-readseek
> pi install npm:pi-hermes-memory
> pi install npm:pi-observational-memory
> pi install npm:pi-session-summary
> ```

| 插件 | 简介 |
| --- | --- |
| [pi-web-access](https://github.com/nicobailon/pi-web-access) <img src="https://img.shields.io/npm/v/pi-web-access" alt="npm"> | Web 搜索、URL 抓取、GitHub 仓库克隆、PDF 提取、YouTube 视频理解，支持 OpenAI/Brave/Tavily 等多家搜索提供商 |
| [pi-subagents](https://github.com/earendil-works/pi) <img src="https://img.shields.io/npm/v/pi-subagents" alt="npm"> | 子代理委派：并行、串行、脚本化、异步等多种工作流，适合把独立子任务交给专门的 agent |
| [pi-mcp-adapter](https://github.com/nicobailon/pi-mcp-adapter) <img src="https://img.shields.io/npm/v/pi-mcp-adapter" alt="npm"> | MCP (Model Context Protocol) 适配器，让 pi 连接任意 MCP 服务器（如 Playwright 浏览器自动化） |
| [pi-lens](https://github.com/nicobailon/pi-lens) <img src="https://img.shields.io/npm/v/pi-lens" alt="npm"> | 代码智能套件：LSP 诊断、ast-grep 安全规则、复杂度检测、项目体检，写代码前先扫一遍错误 |
| [pi-readseek](https://github.com/marksummit/pi-readseek) <img src="https://img.shields.io/npm/v/pi-readseek" alt="npm"> | 带锚点的读写工具：按行哈希安全编辑、AST 结构化搜索、符号重命名，替代 grep/sed 的可靠方案 |
| [pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory) <img src="https://img.shields.io/npm/v/pi-hermes-memory" alt="npm"> | 持久记忆 + 会话历史搜索 + 密钥扫描（SQLite FTS5）。跨会话记住决策和偏好，默认零上下文注入 |
| [pi-observational-memory](https://github.com/elpapi42/pi-observational-memory) <img src="https://img.shields.io/npm/v/pi-observational-memory" alt="npm"> | 观察式记忆：长会话中后台提炼观察与反思，压缩时不丢细节，专治超长任务的记忆断层 |
| [pi-session-summary](https://github.com/pasky/pi-session-summary) <img src="https://img.shields.io/npm/v/pi-session-summary" alt="npm"> | 自动生成并持续更新一行会话摘要作为会话名，显示在状态栏和 `/resume` 会话列表，终端标签同步更新；多开会话一眼分清（pi 作者 pasky 出品） |

#### Pi 原生工作流
社区最佳实践：Git 仓做 source of truth + tag 固定版本 + PR 评审 + CI 检查 frontmatter 和密钥；分享的 SKILL.md 要写清 description 中的触发条件；disable-model-invocation: true 可隐藏不想被自动调用或已弃用的项。

| 方式 | 怎么做 | 适用 |
| --- | --- |--- |
| Pi package + git（官方推荐） | 把 skill 打成普通目录或 npm 包（skills/<name>/SKILL.md），推到内网 Git；各人执行 pi install git:<repo-url>@v1.0.0（个人配置写入 ~/.pi/agent/settings.json）；在项目内共享时加 --local（写入项目 .pi/settings.json）最推荐； | 有版本标签、可评审、可回滚 |

先把现有 skill 整理成一个 Git 仓（skills/<name>/SKILL.md + scripts），在内网 Git 建私有仓 → 项目内共享用 pi install --local git:<url>@v1.0.0，个人全局用 pi install git:<url>@v1.0.0 → 等团队有跨 Agent（Claude Code/Codex/Pi 混用）和“经验沉淀、统计”需求时，再上 TeamAI-CLI 做管理层。

### 📚 Javascript Libraries

| 库 | 简介 |
| --- | --- |
| [swiper](https://github.com/nolimits4web/swiper) | Most modern mobile touch slider with hardware accelerated transitions |
| [flatpickr](https://github.com/flatpickr/flatpickr) | A javascript datetime picker with good-looking out of the box, dependency-free, powerful, and extensible |

## 💻 Software

### 🪟 Windows

| 软件 | 简介 |
| --- | --- |
| [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx) | 为常见的开源 Web 应用和 Web 平台技术提供安装工作流 |
| [ILSpy](https://github.com/icsharpcode/ILSpy) | 一个开源的 .Net 程序集浏览工具和反编译工具 |
| [Visual Studio Uninstaller](https://github.com/Microsoft/VisualStudioUninstaller) | 彻底删除 VS 2013/2015 的 Preview、RC 和 final releases 版本，以及 VS 2017 早期的 Preview 版本 |
| [proxyee-down](https://github.com/proxyee-down-org/proxyee-down) | HTTP 下载工具，基于 HTTP 代理，支持多连接分块下载，专门对付百度网盘限速 |
| [Typora](https://typora.io) | Mac OS 中非常优雅的 Markdown 编辑器，即时预览，让你专注于内容 |
| [MarkdownPad](http://markdownpad.com/) | Typora 在 Windows 上还是 Beta 版本，MarkdownPad 比较好用，且可以选择 Markdown 处理引擎 |
| [Snipaste](https://www.snipaste.com/) | 截图软件，操作简单，贴图可以桌面置顶 |
| [ScreenToGif](https://github.com/NickeManarin/ScreenToGif) | 记录屏幕上选择的一块区域，保存成 Gif 或视频，用来做教程不错 |
| [Tabula](https://github.com/chezou/tabula-py) | A tool which can read tables from PDF and convert into pandas's DataFrame, also enables you to convert PDF into CSV/TSV/JSON |
| [VeraCrypt](https://www.veracrypt.fr/en/Home.html) | Free open source disk encryption software for Windows, Mac OSX and Linux |
| [Advanced Archive Password Recovery](https://www.elcomsoft.com/archpr.html) | Break into password-protected ZIP and RAR archives! Guaranteed recovery for certain types of archives within one hour |
| [digiKam](https://digikam.org/) | Professional Photo Management with the Power of Open Source |

### 🍎 Mac

| 软件 | 简介 |
| --- | --- |
| [Tmux](https://github.com/tmux/tmux) | 在终端窗口中运行多个终端会话的工具 |
| [The Unarchiver](https://theunarchiver.com/) | A small and easy to use program that can unarchive many different kinds of archive files |
| [CheatSheet](https://www.mediaatelier.com/CheatSheet/) | Know your shortcuts. Just hold the ⌘-Key a bit longer to get a list of all active shortcuts of the current application |
| [MacVim](https://github.com/macvim-dev/macvim) | The text editor - vim GUI version for Mac OS X |
| [Alfred](https://www.alfredapp.com/) | Award-winning app for macOS which boosts your efficiency with hotkeys, keywords, text expansion and more |

### 🔀 Cross-Platform

| 软件 | 简介 |
| --- | --- |
| [Imagine](https://github.com/meowtec/Imagine) | Desktop app for compression of PNG and JPEG, with a modern and friendly UI |

## 🌍 Website

### 📜 License

| 网站 | 简介 |
| --- | --- |
| [知识共享许可协议](https://creativecommons.org) | 当你做一些创意工作时（文章创作、音乐创作、摄影等，包括编程），[选择知识共享许可协议](https://creativecommons.org/choose/) |
| [开源许可协议](https://opensource.org/licenses) | **Open Source Initiative** 组织[认可的开源协议](https://opensource.org/licenses/alphabetical)。如果你不知道使用哪个，请点击[选择开源许可协议](https://choosealicense.com/) |

### 👥 Community

| 网站 | 简介 |
| --- | --- |
| [stackoverflow](https://stackoverflow.com) | Tag Info 页面整合了许多该技术的资源，比如 [**.Net**](https://stackoverflow.com/tags/.net/info) |
| [segmentfault](https://segmentfault.com/) | 一个年轻的开发者社区，里面有最前沿的技术问答和最纯粹的技术切磋 |
| [V2EX](https://www.v2ex.com/) | 创意工作者们的社区，汇聚了主要来自互联网行业、游戏行业和媒体行业的创意工作者 |

### 🏋️ Platform

| 网站 | 简介 |
| --- | --- |
| [LeetCode](https://leetcode.com/) | 练习、提升编程水平，准备工作面试都可以看看。中文官网[领扣](https://leetcode-cn.com/) |

### ✍️ Blog

| 网站 | 简介 |
| --- | --- |
| [WEB前端开发](http://www.css88.com/) | 各种前端资源资讯 |
| [phodal](https://www.phodal.com/) | 有一些启发性的文章，初学者可以多学习下 |

文章配图（免费、无版权问题）：

| 网站 | 简介 |
| --- | --- |
| [Pexels](https://www.pexels.com/) | The best free stock photos shared by talented photographers |
| [Unsplash](https://unsplash.com/) | Beautiful, free photos. Gifted by the world's most generous community of photographers 🎁 |
| [Pixabay](https://pixabay.com/) | 惊人的免费图片，发现我们慷慨的社区分享的 1.6 百万张图片和视频（CC0 协议） |

### 🧰 Tools

| 工具 | 简介 |
| --- | --- |
| [Percona Tools for MySQL](https://tools.percona.com/wizard) | 用来生成 MySQL 的配置向导，应用 Percona 的最佳实践，避免自定义 `my.cnf` 带来的风险、时间和复杂性 |
| [在线正则测试工具](https://regex101.com/) | 在线正则表达式测试工具，调试时可以高亮显示 PHP, PCRE, Python, Golang and JavaScript，还可以分享正则测试结果 |
| [PingPe](http://ping.pe/) | The Best Ping + MTR combination ever. Ping and mtr from multiple locations |
| [ProcessOn](https://www.processon.com/) | 在线协作绘图平台，支持流程图、思维导图、组织结构图、网络拓扑图、BPMN、UML、UI 原型设计等 |

### 💼 Part-time Job

| 平台 | 简介 |
| --- | --- |
| [Upwork](https://www.upwork.com/) | 全球最专业平台：程序丨设计丨文案 |
| [Freelancer](https://www.freelancer.com/) | 全球最大平台：程序丨设计 |
| [码市](https://codemart.com/) | 基于云技术的软件外包服务平台 |
| [程序员客栈](https://www.proginn.com) | 程序员的经纪人，中高端程序员自由工作平台，主要提供软件开发服务 |

### 📖 Web Docs

| 文档 | 简介 |
| --- | --- |
| [MDN Web Docs](https://developer.mozilla.org/) | Provides information about Open Web technologies including HTML, CSS, and APIs for both Web sites and progressive web apps |
| [Microsoft Docs](https://docs.microsoft.com/en-us/) | Provides many documentation for end users, developers, and IT professionals |
| [Chrome-Devtools](https://developers.google.com/web/tools/chrome-devtools/) | A set of web developer tools built directly into the [Google Chrome](https://www.google.com/chrome/) browser |
| [Ecma International](https://www.ecma-international.org/) | An industry association founded in 1961, dedicated to the standardization of information and communication systems |

### 🎨 Design

| 网站 | 简介 |
| --- | --- |
| [Flat UI Colors](https://flatuicolors.com/) | Palettes · 280 handpicked colors ready for COPY & PASTE 🎨 |
| [Collect UI](https://collectui.com/) | Daily inspiration collected from daily ui archive and beyond, based on Dribbble shots |
| [Iconfont](https://www.iconfont.cn/) | 国内功能很强大且图标内容很丰富的矢量图标库，阿里巴巴体验团队倾力打造 |
| [Material](https://material.io/) | A design system backed by open-source code that helps teams build high-quality digital experiences |

### 字体

界面字体：Noto Sans SC（思源黑体），字重 400 常规
代码和终端字体：Maple Mono CN，字重 400 常规
已安装 Maple Mono 官方 v7.9，共 16 个样式（含各字重与斜体）
默认宽度 600：16px 下英文字符宽 9.6px、中文字宽 19.2px，严格保持 2:1 对齐
内置简体中文（文源圆体）
带编程连字、圆角字形

## 📕 Books

### 👨‍💻 Programming

| 书籍 | 简介 |
| --- | --- |
| [《Producing Open Source Software》- Karl Fogel](https://producingoss.com/) | 如何运作一个成功的开源项目，有中文版，可以在线看或者下载电子书 |
| [《只是为了好玩》- Linus Torvalds / David Diamond](https://book.douban.com/subject/25930025/) | Linux 之父林纳斯自传，可以了解开源的思想和 Linux 的起源，作为 Linux 入门书籍非常适合 |

### 🧭 Self-management

| 书籍 | 简介 |
| --- | --- |
| [《原则》- Ray Dalio](https://book.douban.com/subject/27608239/) | 桥水创始人 Ray Dalio 阐述他生活和工作中的基本原则。影响我人生的第二本书，第一本是戴尔·卡耐基的《人性的弱点》 |

### 📥 E-Book Resources

| 资源 | 简介 |
| --- | --- |
| [it-ebooks](http://it-ebooks.info/)、[allitebooks](http://www.allitebooks.com/) | 很多 IT 类的电子书资源 |

## ✍️ Article

### 🔐 Information Security

| 文章 | 简介 |
| --- | --- |
| [How to store your users' passwords safely?](https://nakedsecurity.sophos.com/2013/11/20/serious-security-how-to-store-your-users-passwords-safely/) | 三选一：[PBKDF2](http://en.wikipedia.org/wiki/PBKDF2)、[bcrypt](http://en.wikipedia.org/wiki/Bcrypt) 或 [scrypt](http://en.wikipedia.org/wiki/Scrypt) |

## 🛠 Technology Stack

### Language & Framework & Data

| 技术 | 掌握程度 |
| --- | --- |
| HTML5 | ⭐⭐⭐ |
| jQuery | ⭐⭐⭐⭐ |
| Bootstrap | ⭐⭐⭐⭐⭐ |
| CSharp | ⭐⭐⭐⭐ |
| [Markdown](https://help.github.com/articles/basic-writing-and-formatting-syntax/) | ⭐⭐⭐⭐ |

### Development Tools

| 工具 | 掌握程度 |
| --- | --- |
| Github | ⭐⭐⭐⭐ |
| Git | ⭐⭐ |
| Visual Studio | ⭐⭐⭐⭐⭐ |

## 📄 License

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
