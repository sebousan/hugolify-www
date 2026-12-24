---
title: X (Twitter)
description: Displays a post from X, formerly Twitter.
icon: brand:x
---

## Example

### Markdown usage

```go-html-template
{{</* x user="SanDiegoZoo" id="1453110110599868418" */>}}
```

### HTML rendered

Hugo's own `x` shortcode renders the post as X serves it, fetched at build time, followed by the script of X:

```html
<blockquote class="twitter-tweet" data-dnt="true">…</blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
```

To keep the script of X off the site, `privacy.x.simple: true` in the Hugo configuration renders the post as text with a few styles, and `privacy.x.disable: true` renders nothing.

## Datas

```yaml
user: "" # string, the username, without the @
id: "" # string, the number at the end of the URL of the post
```

## Former names

Hugo removed the `twitter` and `tweet` shortcodes in v0.156.0, and hugolify-admin wrote `tweet` until March 2026. Hugolify renders them with `x`, and the build warns with the line to write instead:

```go-html-template
{{</* tweet user="SanDiegoZoo" id="1453110110599868418" */>}}
```

## CMS availability

| CMS | Hugolify Admin v2 |
| --- | --- |
| [CloudCannon](/docs/admin/cms/cloudcannon/) | {{< badge text="Not available" state="danger" >}} |
| [Decap CMS](/docs/admin/cms/decap-cms/) | {{< badge text="Available" state="success" >}} |
| [Netlify CMS](/docs/admin/cms/netlify-cms/) | {{< badge text="Available" state="success" >}} |
| [Pages CMS](/docs/admin/cms/pages-cms/) | {{< badge text="Available" state="success" >}} |
| [Static CMS](/docs/admin/cms/static-cms/) | {{< badge text="Not available" state="danger" >}} |
| [Sveltia CMS](/docs/admin/cms/sveltia-cms/) | {{< badge text="Available" state="success" >}} |
| [Tina CMS](/docs/admin/cms/tina-cms/) | {{< badge text="Not available" state="danger" >}} |

## Related link

- {{< blank_link link="https://gohugo.io/shortcodes/x/" text="Shortcode documentation (Hugo)" >}}
- {{< blank_link link="https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/x.html" text="Shortcode file (Hugo)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_shortcodes/twitter.html" text="Former names file (hugolify-theme)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-admin/blob/v2/layouts/_partials/admin/shortcodes/fields/x.html" text="Shortcode fields file (hugolify-admin)" >}}
