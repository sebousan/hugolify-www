---
isIndex: false
title: Shortcodes
description: Choose the shortcodes of the markdown editor, or add your own
weight: 9
icon: braces
---

{{< alert text="Available for CloudCannon, Decap CMS, Netlify CMS, Pages CMS and Sveltia CMS" state="warning" >}}

The enabled [shortcodes](/docs/shortcodes/) join the markdown editor of the body: editors insert them from the toolbar and fill in a form, rather than typing their syntax. Pages CMS has no form: it inserts the text of the shortcode, its arguments to fill in, see [Shortcodes in Pages CMS](/docs/admin/cms/pages-cms/#shortcodes).

## Add or remove shortcodes

Every Hugolify shortcode is enabled by default. To offer fewer, or to add your own, list them under `enable`. The list replaces the default one, so name every shortcode editors should keep:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  shortcodes:
    enable:
      - abbr
      - alert
      - alert-block
      - badge
      - blank_link
      - blockquote
      - button
      - dailymotion
      - details
      - figure
      - icon
      - map
      - qr
      - span_lang
      - twitch
      - video
      - vimeo
      - x
      - youtube
```

{{< alert-block title="New in v2" state="info" >}}
The [`abbr`](/docs/shortcodes/abbr/) and [`icon`](/docs/shortcodes/icon/) shortcodes join the default list. `abbr` needs hugolify-theme v2.92.0: update the theme with the admin, or the build fails on a page using it. `twitter` becomes `x`, the name of the shortcode in Hugo: rename it in `enable`, in an `editor_components` list and in the menus, the build warns about a `twitter` left there.
{{< /alert-block >}}

## Disable shortcodes

`false` leaves the editor without shortcodes:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  shortcodes:
    enable: false
```

## Toolbar menus

{{< badge text="New in v2" state="success" >}}

{{< alert text="Sveltia CMS only" state="warning" >}}

The toolbar of the editor groups the shortcodes into menus, rather than listing them all under Insert. By default, *Media* holds the image block and the embeds, *Formatting* the shortcodes that set off a passage, and Insert keeps the link opening in a new window and the button:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  shortcodes:
    menus:
      - name: media
        items: [figure, video, youtube, vimeo, dailymotion, twitch, x, map, qr]
      - name: formatting
        items: [abbr, alert, alert-block, badge, blockquote, details, icon, span_lang]
```

The list replaces the default one, and the menus follow its order. Each menu takes:

| Key | Description |
| --- | --- |
| `name` | Gives its label, the `admin.shortcodes.menus.{name}.label` translation: *media* and *formatting* have one in every language |
| `label` | Replaces that label |
| `icon` | A [Material Symbols](https://fontsource.org/fonts/material-symbols-outlined/glyphs) name, shown in place of the label |
| `items` | Shortcodes, and items of the Sveltia CMS toolbar: `image`, `table`, `hr`, `more`, and the `bold`, `italic`, `strikethrough`, `code` and `link` buttons |

A shortcode that is not [enabled](#add-or-remove-shortcodes) is left out, so the default menus suit a site offering fewer shortcodes. A menu left with fewer than two items is not written, and its items stay under Insert: a site enabling only `button` gets no menu. A field offering none of the items of a menu does not show it. A name that is neither a shortcode nor an item of the toolbar gets a warning at build time.

The editor has no image of its own: the image block of *Media* inserts images, see [`editor_components`](/docs/admin/fields/#markdown-editor). `false` turns the menus off:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  shortcodes:
    menus: false
```

Menus need Sveltia CMS 5.13 or later. An older release ignores them, with a warning in the browser console, see [CMS version](/docs/admin/setup/#cms-version).

{{< blank_link link="https://sveltiacms.app/docs/fields/richtext#toolbar-menus" text="See toolbar menus in Sveltia CMS documentation" >}}

## Change the fields of a shortcode

{{< badge text="New in v2" state="success" >}}

Each shortcode ships with a list of fields. `fields` replaces it, the way it does for a block:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  shortcodes:
    button:
      fields:
        - text
        - url
        # …
```

## Create a shortcode

A shortcode joins the markdown editor through two files: the list of its fields, shared by every CMS, and its registration in the CMS. Here a `note` shortcode taking a text and a link.

### Fields

```txt
layouts/
└── _partials/
    └── admin/
        └── shortcodes/
            └── fields/
                └── note.html
```

```go-html-template
{{- $fields := slice
  "text"
  "url" -}}

{{- $fields = partial "admin/func/GetFields.html" (dict "shortcode" . "fields" $fields) -}}

{{- return $fields -}}
```

Each name is a Hugolify field, see [Fields](/docs/admin/fields/). `GetFields` lets `admin.shortcodes.note.fields` replace them, see [above](#change-the-fields-of-a-shortcode).

### Decap, Netlify and Sveltia CMS

```txt
layouts/
└── _partials/
    └── admin/
        └── cms/
            └── decapcms/
                └── shortcodes/
                    └── note.js
```

```go-html-template
{{ partial "admin/cms/decapcms/shortcodes/_register.js" (dict
  "shortcode" "note"
  "label" "Note"
  "preview" `<p class="note"><a href="${obj.url}">${obj.text}</a></p>`
) }}
```

`_register.js` reads the fields file and writes the editor component, which Netlify and Sveltia CMS load as well. `preview` is the body of a JavaScript template literal, each field under `obj`. Three options describe the syntax of the shortcode:

| Option | For a shortcode |
| --- | --- |
| `paired` | With an inner content and a closing tag, held by the `contents` field, like `details` |
| `positional` | Taking a positional argument rather than named ones, like `twitch` |
| `selfClosing` | Written self-closed, which shortcodes reading `.Inner` require, like `qr` |
| `inline` | Used within a sentence, with named arguments only, like `abbr` |

Two more set how Sveltia CMS shows it, Decap and Netlify CMS ignore them:

| Option | Description |
| --- | --- |
| `mode` | `block`, the default, shows the form in the text. `dialog` shows a label, which opens the form when clicked: use it with `inline` |
| `summary` | The label of the `dialog` mode, such as `{{text}}` |

An `inline` shortcode written with an argument that is not one of its fields stays plain text in the editor, so that saving does not drop that argument.

### CloudCannon

CloudCannon reads a snippet of its own, `/layouts/_partials/admin/cms/cloudcannon/shortcodes/note.js`, declaring the arguments of the shortcode. Start from one of the module.

### Pages CMS

Nothing to add: the snippet is written from the fields file. A shortcode that is paired, positional or self-closed is named in a list at the top of `/layouts/_partials/admin/cms/pagescms/snippets.html`, as is an argument whose value holds double quotes, written between backticks.

### Enable it

Add it to `enable`, [see above](#add-or-remove-shortcodes). The site renders it with the shortcode of the same name, `/layouts/_shortcodes/note.html`.

### Examples

{{< blank_link link="https://github.com/Hugolify/hugolify-admin/tree/v2/layouts/_partials/admin/cms/decapcms/shortcodes" text="See examples in repository (Decap CMS)" >}}

{{< blank_link link="https://github.com/Hugolify/hugolify-admin/tree/v2/layouts/_partials/admin/shortcodes/fields" text="See the fields of the shortcodes in repository" >}}

## List of Hugolify shortcodes

{{< button text="Hugolify shortcodes" url="/docs/shortcodes/" >}}
