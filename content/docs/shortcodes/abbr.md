---
title: Abbreviation
description: Displays an abbreviation or an acronym with its definition.
icon: whole-word
---
In accessibility, an abbreviation needs its full form, at least the first time it appears in the page. The shortcode renders an `<abbr>` tag, whose `title` holds that definition.

{{< alert text="Requires hugolify-theme v2.92.0, and hugolify-admin v2.0.0-69 for the editors" state="warning" >}}

## Example

### Markdown usage

```go-html-template
{{</* abbr text="CSS" title="Cascading Style Sheets" */>}}
```

### HTML rendered

```html
<abbr title="Cascading Style Sheets">CSS</abbr>
```

### Visual renderer

{{< abbr text="CSS" title="Cascading Style Sheets" >}}

## Datas

```yaml
text: "" # string
title: "" # string (optional, read from the data file when empty)
lang: "" # string (optional, e.g: de)
```

## Define abbreviations once

An abbreviation used across the site can be defined in a data file, one per language:

{{< alert text="`/data/abbr/en.yaml`" state="light" >}}

```yaml
abbreviations:
  - abbr: CSS
    title: Cascading Style Sheets
  - abbr: SEO
    title: Search Engine Optimization
```

{{< alert text="`/data/abbr/fr.yaml`" state="light" >}}

```yaml
abbreviations:
  - abbr: CSS
    title: Feuilles de style en cascade
```

The shortcode then only needs the text, and reads the file of the language of the page:

```go-html-template
{{</* abbr text="CSS" */>}}
```

```html
<!-- English page -->
<abbr title="Cascading Style Sheets">CSS</abbr>

<!-- French page -->
<abbr title="Feuilles de style en cascade">CSS</abbr>
```

- The case does not matter: `css` finds `CSS`, and is displayed as written in the file.
- A `title` in the shortcode takes precedence over the file.
- Without a definition, the abbreviation is displayed without `title`, and the build shows a warning.

The admin does not edit these files: editors fill in the `title` of the shortcode for an abbreviation that is not defined.

## Use another language

`lang` reads the file of that language, and adds the attribute to the tag, so that screen readers pronounce the abbreviation and its definition correctly. On a French page:

```go-html-template
{{</* abbr text="CSS" lang="en" */>}}
```

```html
<abbr lang="en" title="Cascading Style Sheets">CSS</abbr>
```

The language does not have to be one of the site: a site in French only can have a `/data/abbr/en.yaml` file.

{{< alert-block title="One language per file" state="info" >}}
Write each definition in the language of its file. An English definition in `fr.yaml` would be rendered without `lang="en"`, and read as French.
{{< /alert-block >}}

## CMS availability

| CMS | Hugolify Admin v2 |
| --- | --- |
| [CloudCannon](/docs/admin/cms/cloudcannon/) | {{< badge text="Available" state="success" >}} |
| [Decap CMS](/docs/admin/cms/decap-cms/) | {{< badge text="Available" state="success" >}} |
| [Netlify CMS](/docs/admin/cms/netlify-cms/) | {{< badge text="Available" state="success" >}} |
| [Pages CMS](/docs/admin/cms/pages-cms/) | {{< badge text="Available" state="success" >}} |
| [Static CMS](/docs/admin/cms/static-cms/) | {{< badge text="Not available" state="danger" >}} |
| [Sveltia CMS](/docs/admin/cms/sveltia-cms/) | {{< badge text="Available" state="success" >}} |
| [Tina CMS](/docs/admin/cms/tina-cms/) | {{< badge text="Not available" state="danger" >}} |

Decap CMS inserts the shortcode in a paragraph of its own: move it into the sentence in Markdown mode.

## Related links

- {{< blank_link link="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/abbr" text="The abbr element (MDN)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_shortcodes/abbr.html" text="Shortcode file (hugolify-theme)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-admin/blob/v2/layouts/_partials/admin/shortcodes/fields/abbr.html" text="Shortcode fields file (hugolify-admin)" >}}
