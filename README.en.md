# Interactive Doc Builder | 交互式文档生成器

<!-- techdou-show:begin -->

[简体中文](README.md)

![Interactive Doc Builder project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Turn a long technical discussion, document, or tutorial into a shareable HTML file with section navigation, in-page search, term definitions, and a dark theme. Use it for command cheat sheets, configuration notes, and technical references.

<a id="english"></a>

## What it does

- Groups the material into topics and items such as commands, APIs, and rules. Items can include copyable code.
- Adds section navigation, keyword search, and popovers for technical terms.
- Keeps its styling and interactions in the HTML file so readers can open it in a browser. The interface defaults to Chinese, with other languages available on request.

## How to use

Provide the source material and the intended output path to an agent that has loaded [SKILL.md](SKILL.md). For example, ask it to turn a deployment discussion into one HTML file with sections for configuration, commands, and troubleshooting, plus search and term definitions.

1. Identify the categories, items, and terms that need an explanation. Preserve the original commands and the meaning of their parameters.
2. Read the [base template](assets/template.html) and fill its placeholders with the title, navigation, content, and glossary. The [alternate template](assets/premium.html) has its own layout and placeholder names.
3. Save the HTML to the requested path. Open it and check section navigation, search, glossaries, and copy buttons.

### Base template fields

| Field | Purpose |
| --- | --- |
| `{{DOC_TITLE}}`, `{{NAV_TITLE}}` | Browser tab title and navigation title |
| `{{VERSION_OR_TAG}}`, `{{MAIN_HEADING}}`, `{{SUBTITLE_DESC}}` | Page label, main heading, and introduction |
| `{{SEARCH_PLACEHOLDER}}` | Search field hint |
| `{{NAV_LINKS}}`, `{{CATEGORIES_HTML}}` | Section links and content cards |
| `{{DICTIONARY_JSON}}` | Term dictionary keyed by `data-term` |

Use valid, properly escaped JSON for the dictionary. Check that each navigation link points to a section and each `data-copy` value matches the displayed code. Verify the interface language and resolve all placeholders before handing over the file.

## Project structure

- [SKILL.md](SKILL.md) describes content analysis, template fields, and final checks.
- [assets/template.html](assets/template.html) is the base template.
- [assets/premium.html](assets/premium.html) provides an alternate layout.

## License

MIT.
