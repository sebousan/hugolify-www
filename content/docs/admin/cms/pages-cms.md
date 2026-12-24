---
isIndex: false
title: Pages CMS
description: Open-source content management Git-based (GitHub only).
image:
  src: https://res.cloudinary.com/uncinq/image/upload/v1758126024/logo-pages-cms_f6i6vw.svg
seo:
  description: Simplify your Pages CMS setup with Hugolify’s easy-to-use configuration builder.
---
{{< badge text="Version 3" state="dark" >}}
{{< badge text="Available in production" state="success" >}}
{{< badge text="Maintained CMS" state="success" >}}

{{< alert-block title="Warning: Not supported features" state="warning" >}}
- Cloudinary and Uploadcare, a [bucket](/docs/admin/setup/#bucket) stores the media instead
- Map widget: a [`coordinates` object](#map-and-coordinates) replaces it
- Parent field: a [nested page](#new-entries) cannot move to another parent
{{< /alert-block >}}

## Enable Pages CMS

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  cms: pagescms
```

## Build config file

Build a `.pages.yml` file with Hugo and NodeJS script. This file needs to be versioned.

```bash
yarn build:config:pagescms
```

The script builds the site and copies `/public/admin/config.yml` to `.pages.yml`. It ships with the {{< blank_link link="https://github.com/hugolify/hugolify-template" text="GitHub template" >}}. Elsewhere, copy the `scripts` folder of {{< blank_link link="https://github.com/hugolify/hugolify-admin/tree/v2/scripts" text="hugolify-admin" >}} to your project and add the command to `package.json`:

```json
"scripts": {
  "build:config:pagescms": "node scripts/build-config-pagescms.js"
}
```

## Enable/disable media

Pages CMS keeps the files in media libraries, one per folder. The image library is always there: turn on one more per type of file the site uses, as its fields upload there.

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  media:
    audio_folders: true
    document_folders: true # the PDF files
    video_folders: true
```

{{< button url="/docs/admin/setup/#media-folders-per-type" text="See media folders per type" >}}

## Settings page

Hugolify hides the Pages CMS settings page, so editors cannot change `.pages.yml` from the interface. Show it again with:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
admin:
  settings:
    hide: false
```

## Entry list

{{< badge text="New in v2" state="success" >}}

Hugolify builds the `view` of each collection from the options the other CMS read too. There is no `view` param any more.

| Option | `view` key |
| --- | --- |
| [`summary_fields`](/docs/admin/collections/#add-summary-fields) | `fields`, with `summary` written `title`. Without it, `title` and `draft`: the first column also holds the name of each folder, which a narrow one cuts short |
| [`sortable_fields`](/docs/admin/collections/#add-sortable-fields) | `sort`, and `default` for the field sorting by default |
| A `path` ending in `/_index` (the default), or [`nested`](/docs/admin/collections/#nested-collections) | `node`, each `_index.md` standing for its folder, so the list shows pages, not folders |
| [`nested`](/docs/admin/collections/#nested-collections) of 2 and up | `layout: tree`, with an *Add child* action on each page. The other collections keep the list layout, as their new entries are created at the root. The tree hides every folder without an `_index.md` in the current language, see below |

A tree spans the folders of the other sections, and Pages CMS cannot keep the pages alone, as the `isPage` [`filter`](/docs/admin/collections/#add-filter) does elsewhere. So it hides the folders without an `_index.md`, with what they hold: the date folders of the posts, a section whose index only its module ships. Pages CMS reads the repository only, so give that section its own `_index.md` in the site, one per language on a multilingual site (`_index.fr.md`, `_index.en.md`), to edit it there. The entries stored right in a section that has one, like the persons of `content/persons/`, still show under it. A page missing in the current language is hidden too, with its children.

```yaml
admin:
  collections:
    posts:
      summary_fields: [title, date, draft]
      sortable_fields:
        - field: date
          default_sort: desc
        - title
```

## Menus and config

{{< badge text="New in v2" state="success" >}}

Pages CMS 3 lists the *menus* and *config* collections as groups in its sidebar, each with its files inside, the way Decap and Sveltia CMS show them.

## New entries

{{< badge text="New in v2" state="success" >}}

Pages CMS 3 names a new entry from the `path` and `slug` of its collection, so it writes the file Decap and Sveltia CMS write, such as `2026/11/2026-11-27-hello.fr.md` for a post.

- In a [nested collection](/docs/admin/collections/#nested-collections), the *Add child* action of a page creates the new page inside it, and *New entry* at the root. The `depth` of the collection does not limit it, and with no parent field a page stays under the parent it was created in.
- Any other collection creates it from its root, wherever the editor is.
- A collection stored flat, one file per entry at its root, has no folders, so Pages CMS offers no *New folder* button there.

## Multilingual site

{{< badge text="New in v2" state="success" >}}

Pages CMS 3 edits translations. Hugolify writes its `i18n` from the languages of the [multilingual setup](/docs/admin/setup/#multilingual-site) and keeps the files Decap and Sveltia CMS write:

| Content | Pages CMS `i18n` | Files |
| --- | --- | --- |
| Collections | `scheme: files`, the language before the extension | `my-post.en.md` next to `my-post.fr.md`, the default language included unless [`omit_default_locale_from_file_path`](/docs/admin/setup/#multilingual-site) |
| *menus* and *config* files | `scheme: fields`, the whole entry `localized` | One file keyed by language, `en:` next to `fr:` |
| `blocks`, `organization`, `schema`, `llms` | None | One file in one language |

The language menu of an entry shows the `label` of each Hugo language, such as *Français*. A *menus* or *config* file saves its languages together, so a required field needs a value in each of them.

## Relations

{{< badge text="New in v2" state="success" >}}

A relation stores the slug Decap and Sveltia CMS store: the name of the file without its extension and language, or the name of the folder of an entry stored as `_index.md`. Two kinds of relation store something else:

| Relation | Stored value | Example |
| --- | --- | --- |
| `items` of the [Selected block](/docs/blocks/selected/), head office, other places and awards of the organization | The slug | `audit`, for `content/services/audit.fr.md` or `content/services/audit/_index.fr.md` |
| `items` and `parent` of the Selected block in a [nested collection](/docs/admin/collections/#nested-collections), such as the pages | The path of the file | `content/about/team/_index.fr.md` |
| Taxonomies (authors, categories, tags…) and the contact page | The title, as Decap CMS stores it | `Jean Dupont` |

In a nested collection, the slug would lose the folders of the parents. The pages collection also lists every file of `content/`, so a page could share its slug with a post.

The slug needs Pages CMS 3.8.0 or later, which app.pagescms.org runs. On an older self-hosted instance, these relations list nothing.

The theme reads these values and the slugs of the other CMS alike, values saved by an earlier version included, so content edited with any of them keeps working. A title is the one of the language being edited, so a translated category gets a different key in each language.

## Dates

{{< badge text="New in v2" state="success" >}}

A date with a time is saved with its offset, in the `timeZone` of the Hugo config (UTC without one), such as `2026-12-22T10:00:00+01:00`. Every editor picks the time on that clock, wherever they are. Decap and Sveltia CMS save the same time without an offset, which Hugo reads in that time zone, so both give the same date. A date saved before keeps its value until it is edited.

## Exclude files

Pages CMS cannot filter entries on a field value, as [`filter`](/docs/admin/collections/#add-filter) does elsewhere, so it leaves files out by name. A collection whose entries are files, such as the posts in their date folders, leaves out `_index.md`: the page of the section is edited in the *Index* collection, with its own fields. The language does not count, so `_index.fr.md` is left out too.

Give a collection its own list to replace that one, or an empty list to keep every file:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
admin:
  collections:
    posts:
      exclude: [_index.md, README.md]
```

The name is compared at every level of the folder. A collection whose entries are folders, each with its `_index.md` (categories, tags, a [nested collection](/docs/admin/collections/#nested-collections)…), keeps the page of its section in the list: excluding the name would hide every entry.

## Raw markdown

The rich-text editor has its own *Editor / Source* switch, so the `minimal`, `modes` and `buttons` params of the markdown fields do not apply. See [Markdown editor](/docs/admin/fields/#markdown-editor).

## Shortcodes

{{< badge text="New in v2" state="success" >}}

Pages CMS has no form for a shortcode: each enabled [shortcode](/docs/admin/shortcodes/) becomes a snippet of the rich-text editor. Type `/` and its label to insert its text, its arguments left empty, then fill them in:

```go-html-template
{{</* button text="" url="" class="" blank=false */>}}
```

- A field offers the snippets of its [`editor_components`](/docs/admin/fields/#markdown-editor), as the other CMS offer their editor components: every enabled shortcode in `body`, `blank_link` in the inner text of `details` and `alert-block`.
- A boolean is written without quotes, `blank=false`, so that Hugo reads a boolean. The markers of the [map](/docs/shortcodes/map/) are written between backticks, as their JSON holds double quotes of its own.
- A paired shortcode, such as `details`, comes with a placeholder for its inner text, which stays editable in the visual editor.
- The visual editor keeps every shortcode as it is written, arguments and line breaks included.

Snippets need Pages CMS 3.0 or later. Pages CMS offers none inside a table cell.

## Map and coordinates

Pages CMS has no map widget. The [Places](/docs/sections/places/) and [Real estates](/docs/sections/realestates/) sections, and the [Map block](/docs/blocks/map/), get a `coordinates` object with `lat` and `lng` fields instead of the location picker. The map itself is displayed the same.

Pages CMS 3 adds a field type through a plugin, but only on a self-hosted instance, so the admin cannot rely on one.

## Documentation

- [Hugolify Admin setup](/docs/admin/setup/)
- {{< blank_link link="https://pagescms.org/docs/" text="Pages CMS documentation" >}}
- {{< blank_link link="https://github.com/pages-cms/pages-cms" text="Pages CMS repository" >}}

## Tutorial

- [How to create a Website with Hugo and Pages CMS using Hugolify](/tutorials/how-to-create-a-website-with-hugo-and-pages-cms-using-hugolify/)
