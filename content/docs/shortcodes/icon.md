---
title: Icon
description: Displays an inline icon in your body markdown.
icon: face-slightly-smiling
---

{{< alert text="Requires hugolify-theme v2 and Hugolify Admin v2" state="warning" >}}

## Example

### Markdown usage

```go-html-template
{{</* icon icon="phone" */>}}
{{</* icon icon="solid:star" */>}}
{{</* icon icon="brand:github" */>}}
```

{{< alert-block state="info" >}}
The argument is named, never positional. The admin editors parse named arguments and would drop a positional one when saving the entry.
{{< /alert-block >}}

### HTML rendered

```html
<i class="icon icon-phone" aria-hidden="true"></i>
<i class="icon icon-solid-star" aria-hidden="true"></i>
<i class="icon icon-brand-github" aria-hidden="true"></i>
```

A plain name gives the same markup either way. What differs is who styles the class.

With **hugolify-theme-icons** the shortcode goes through `_partials/icon.html`, which registers the name and serves the glyph from the stylesheet the module builds: [Lucide](/docs/customization/icons/#lucide) for content icons, [Simple Icons](/docs/customization/icons/#simple-icons) for the `brand:` prefix, and a [filled rendering](/docs/customization/icons/#solid-icons) of a Lucide icon for the `solid:` prefix. Only the icons a page actually uses are built.

Without that partial the shortcode emits the class on its own, and nothing draws it: neither styling module ships an icon font, **hugolify-theme-bootstrap** included since 1.37.0. A [styling module of your own](/docs/customization/design/your-own/) may style the `icon-<name>` classes itself, the `brand:` and `solid:` prefixes then have no meaning.

## Datas

```yaml
icon: "" # string
```

## CMS availability

| CMS | Hugolify Admin v2 |
| --- | --- |
| [CloudCannon](/docs/admin/cms/cloudcannon/) | {{< badge text="Available" state="success" >}} {{< badge text="New in v2" state="success" >}} |
| [Decap CMS](/docs/admin/cms/decap-cms/) | {{< badge text="Available" state="success" >}} {{< badge text="New in v2" state="success" >}} |
| [Netlify CMS](/docs/admin/cms/netlify-cms/) | {{< badge text="Available" state="success" >}} {{< badge text="New in v2" state="success" >}} |
| [Pages CMS](/docs/admin/cms/pages-cms/) | {{< badge text="Not available" state="danger" >}} |
| [Static CMS](/docs/admin/cms/static-cms/) | {{< badge text="Not available" state="danger" >}} |
| [Sveltia CMS](/docs/admin/cms/sveltia-cms/) | {{< badge text="Available" state="success" >}} {{< badge text="New in v2" state="success" >}} |
| [Tina CMS](/docs/admin/cms/tina-cms/) | {{< badge text="Not available" state="danger" >}} |

In the editor, Decap, Netlify and Sveltia CMS preview the icon from a CDN, because the site stylesheet is not loaded there. Without hugolify-theme-icons the preview shows the icon name instead.

## Related links

- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_shortcodes/icon.html" text="Shortcode file (hugolify-theme)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-admin/blob/v2/layouts/_partials/admin/shortcodes/fields/icon.html" text="Shortcode fields file (hugolify-admin)" >}}
- [Icons](/docs/customization/icons/), the hugolify-theme-icons module
