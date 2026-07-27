# Interactive Doc Builder | 交互式文档生成器

[English](#english) | [中文](#中文)

---

<a id="english"></a>
## English

A portable Agent Skill that converts long technical discussions, documentation, or tutorials into **beautiful, interactive, single-file HTML dashboards**. Helps readers avoid long walls of text by producing structured pages with dark mode, search, and dictionary popovers.

### What it does

- Transforms dense technical content into structured, interactive HTML
- Single-file output — easy to share, no dependencies at view time
- Dark mode, in-page search, and technical-term tooltips
- UI text defaults to natural, fluent Chinese (configurable)

### When to use

- Format a long discussion into a navigable page
- Create a cheat sheet from scattered docs
- Summarize documentation into an interactive HTML file

### Project structure

```text
interactive-doc-builder/
├── SKILL.md                  Routing rules and content-analysis workflow
├── assets/
│   ├── template.html         Base HTML template with injection placeholders
│   └── premium.html          Premium variant with richer styling
├── references/               Reference docs for content classification
└── scripts/                  Helper scripts
```

---

<a id="中文"></a>
## 中文

可移植 Agent Skill，把长篇技术讨论、文档或教程转换成**美观、交互式的单文件 HTML 看板**。通过结构化页面 + 暗色模式 + 搜索 + 术语浮窗，帮助读者避免阅读长篇大论。

### 核心功能

- 把密集技术内容转换为结构化、可交互的 HTML
- 单文件输出——易于分享，浏览时无外部依赖
- 暗色模式、页内搜索、技术术语浮窗
- UI 文本默认自然流畅的中文（可配置）

### 触发场景

- 把长讨论整理成可导航页面
- 从分散文档生成速查表
- 把文档总结成交互式 HTML 文件

---

## License | 协议

MIT
