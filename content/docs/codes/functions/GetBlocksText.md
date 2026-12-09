---
title: GetBlocksText
description: Reads the text of the blocks of a page, as plain text.
---

## Usage

```go-html-template
{{ $text := partial "func/GetBlocksText.html" . }}
{{ countwords $text }}
```

A page built from blocks, such as a case study, has no Markdown body: `.Plain` and `.WordCount` find nothing in it. This function reads what its blocks say instead, in page order, separated by a blank line, and returns an empty string when there is nothing. It needs **hugolify-theme v2.87.0** or later.

Only the editorial texts count: `surtitle`, `title`, `summary` (the question of a FAQ item), `quote`, `text` and `legend`, wherever they sit in a block, its heading first. The labels of buttons, the look of a block (`ui`), the data of a chart and the fields of a form are left out, and so is the title of a logo, which stands for its alt text. A block listing other pages, such as `latest` or `selected`, only gives its own heading.

Each text is rendered from Markdown like the block renders it, shortcodes included, then stripped of its tags.

The structured data uses it for the word count of an article, and [`/llms-full.txt`](/docs/customization/seo/#llmstxt) for the text of a page after its Markdown (from v2.88.0). It renders Markdown, so a template reading it more than once per page caches it:

```go-html-template
{{ partialCached "func/GetBlocksText.html" . .RelPermalink }}
```

To read the texts of any other value of the front matter, a hero for instance, `func/GetTexts.html` returns them as a list, Markdown as written.

## Related links

- [Articles](/docs/customization/structured-data/#articles)
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_partials/func/GetBlocksText.html" text="Func file" >}}
