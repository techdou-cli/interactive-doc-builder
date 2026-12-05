# Interactive Doc Builder | 交互式文档生成器

<!-- techdou-show:begin -->

[English](README.en.md)

![Interactive Doc Builder 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

把长篇技术讨论、文档或教程整理成可分享的单文件 HTML。读者可按章节浏览、搜索页面、点开术语解释或切换深色主题。适合整理指令速查、配置说明和技术资料。

<a id="中文"></a>

## 核心功能

- 把资料分成主题和条目。条目可包含命令、接口、规则和可复制的代码。
- 用章节锚点导航，按关键词搜索卡片，为术语添加解释浮窗。
- 模板把样式和交互放在同一个 HTML 文件中。用浏览器打开即可。界面默认用中文，用户可指定其他语言。

## 使用方法

把要整理的材料与输出路径交给已加载 [SKILL.md](SKILL.md) 的 Agent。例如“把这段部署讨论整理成单文件 HTML，按配置、命令和排错分组，加上搜索和术语解释。”

1. 从材料中确定分类、条目和需要解释的术语。保留原命令和参数含义。
2. 打开 [基础模板](assets/template.html)，按其占位符填入标题、导航、内容和术语词典。 [替代模板](assets/premium.html)使用不同的布局和占位符，选用时以该文件为准。
3. 在授权的目标路径写入 HTML 文件。打开页面检查章节跳转、搜索、术语解释和复制按钮。

### 基础模板字段

| 字段 | 用途 |
| --- | --- |
| `{{DOC_TITLE}}`、`{{NAV_TITLE}}` | 浏览器标签页标题和页面导航标题 |
| `{{VERSION_OR_TAG}}`、`{{MAIN_HEADING}}`、`{{SUBTITLE_DESC}}` | 页面标签、主标题和简介 |
| `{{SEARCH_PLACEHOLDER}}` | 搜索框提示 |
| `{{NAV_LINKS}}`、`{{CATEGORIES_HTML}}` | 章节链接和内容卡片 |
| `{{DICTIONARY_JSON}}` | 由 `data-term` 键引用的术语词典 |

词典需是正确转义的 JSON。导航目标须对应实际章节，`data-copy` 的内容须与展示的代码一致。交付前检查是否还有未替换的占位符，以及读者看到的语言是否符合要求。

## 项目结构

- [SKILL.md](SKILL.md) 说明内容分析、模板字段和检查步骤。
- [assets/template.html](assets/template.html) 是基础模板。
- [assets/premium.html](assets/premium.html) 是另一套布局模板。

## 许可

MIT。
