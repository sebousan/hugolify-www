---
isIndex: false
title: Sveltia CMS
description: Open-source content management Git-based.
image:
  src: https://res.cloudinary.com/uncinq/image/upload/v1758126005/logo-sveltia-cms_eh8ftl.png
seo:
  description: Simplify your Sveltia CMS setup with Hugolify’s easy-to-use configuration builder.
status:
  text: Preferred CMS
  state: primary
---
{{< badge text="Version 5" state="dark" >}}
{{< badge text="Available in production" state="success" >}}
{{< badge text="Maintained CMS" state="success" >}}
{{< badge text="Preferred CMS" state="primary" >}}

{{< alert-block title="Warning: Not supported features" state="warning" >}}
- Git Gateway
- Netlify Identity

See {{< blank_link link="https://sveltiacms.app/en/docs/migration/netlify-decap-cms#current-limitations" text="Current limitations" >}} and {{< blank_link link="https://sveltiacms.app/en/docs/migration/netlify-decap-cms#features-not-to-be-implemented" text="features not to be implemented" >}} in Sveltia CMS documentation.

For editors without a GitHub account, use [Sveltia CMS Additions](/docs/getting-started/auth/sveltia-cms-additions/) instead.
{{< /alert-block >}}

## Enable Sveltia CMS

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
admin:
  cms: sveltiacms
  repo: Hugolify/hugolify-template # your repository, owner/name
```

## Additional features

### Disable Netlify Identity

Sveltia CMS signs in without Netlify Identity: stop loading its script.

```yaml
admin:
  auth:
    netlify_identity: false
```

### Sveltia CMS Additions

Accounts with roles, without GitHub, entry locks and comments on entries, from a free service deployed to your Cloudflare account:

```yaml
admin:
  auth:
    auth_type: additions
    base_url: https://sveltia-cms-additions.example.workers.dev
```

{{< button url="/docs/getting-started/auth/sveltia-cms-additions/" text="See Sveltia CMS Additions" >}}

### GitLab with PKCE

Since Sveltia CMS v0.223, the GitLab backend signs in through Netlify unless `auth_type` says otherwise. To sign in with a GitLab application, set `pkce` next to its Client ID:

```yaml
admin:
  git: gitlab
  auth:
    app_id: your-client-id
    auth_type: pkce
```

### Section index files

Each collection also edits the `_index.md` of its section, shown at the top of its list: Hugolify writes the `index_file` option of Sveltia CMS for every collection. The *indexes* collection, which lists the same files, can then go:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
admin:
  collections:
    indexes:
      enable: false
```

{{< blank_link link="https://sveltiacms.app/en/docs/collections/entries#managing-hugo-s-special-index-file" text="See the index file in Sveltia CMS documentation" >}}

### Shortcodes

Since {{< badge text="hugolify-admin v1.0.0" state="success" >}}

The enabled shortcodes join the markdown editor, as with Decap CMS. The toolbar groups them into [menus](/docs/admin/shortcodes/#toolbar-menus), *Media* and *Formatting*, rather than listing them all under Insert (Sveltia CMS 5.13 or later).

{{< button url="/docs/admin/shortcodes/" text="See shortcodes" >}}

### Raw markdown and editor height

The markdown fields open in rich text only, in a compact editor. Add the raw mode and let the editor grow:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
admin:
  fields:
    text_markdown:
      minimal: false
      modes: "['rich_text', 'raw']"
```

{{< button url="/docs/admin/fields/#markdown-editor" text="See markdown editor" >}}

### Deployments

`skip_ci` is `true` by default: commits made by the CMS do not trigger a build, and editors publish with the **Publish Changes** button.

{{< button url="/docs/admin/setup/#deployments" text="See deployments" >}}

### Nested collections

{{< badge text="New in v2" state="success" >}}

Sveltia CMS supports nested collections, and fixes several long-standing problems of the Decap implementation along the way: entry paths, preview paths, media folders, folder labels and i18n.

{{< button url="/docs/admin/collections/#nested-collections" text="See nested collections" >}}

### Reorder

{{< badge text="New in v2" state="success" >}}

```yaml
admin:
  collections:
    pages:
      reorder: true
```

### Table view

{{< badge text="New in v2" state="success" >}}

`summary_fields` chooses the columns of the table view, written as `table_columns`.

```yaml
admin:
  collections:
    persons:
      summary_fields:
        - summary
        - lastname
        - field: contact.email
          label: Email
```

{{< button url="/docs/admin/collections/#add-summary-fields" text="See summary fields" >}}

### Thumbnails

{{< badge text="New in v2" state="success" >}}

A collection with `featured_image` shows that image beside each entry, and in the grid view. Sveltia CMS only looks for an Image field at the root of the entry, while `featured_image` keeps the file in `image.src`, so Hugolify writes the `thumbnail` option. Turn it off, or name another field:

```yaml
admin:
  collections:
    posts:
      thumbnail: false
```

{{< button url="/docs/admin/collections/#add-thumbnail" text="See thumbnail" >}}

The lists of images, galleries, logos and testimonials show their image beside each folded item as well.

### Bulk edit

{{< badge text="New in v2" state="success" >}}

Every collection can edit the simple fields of many entries at once, in a table, saved in a single commit. It is off by default under the editorial workflow, as the commit bypasses the review. Turn it off, or pick the columns:

```yaml
admin:
  collections:
    persons:
      bulk_edit: [title, draft]
    posts:
      bulk_edit: false
```

{{< button url="/docs/admin/collections/#add-bulk-edit" text="See bulk edit" >}}

### Publish mode

{{< badge text="New in v2" state="success" >}}

`publish_mode` also takes `preview`: each save goes to a pull request, checked on a deploy preview, then published without a review stage. An object sets the options of the workflow:

```yaml
admin:
  publish_mode:
    type: editorial_workflow
    stages: [draft, pending_publish] # leaves out In Review
    direct_publish: true # adds Save and Publish for a quick fix
```

{{< blank_link link="https://sveltiacms.app/en/docs/workflows/editorial#options" text="See the options in Sveltia CMS documentation" >}}

### Image conversion on upload

{{< badge text="New in v2" state="success" >}}

HEIC photos from phones, which only Safari can display, are converted to WebP on upload and scaled down to 2560 pixels. Add `raster_image` to convert every image, JPEG and PNG included, or set `transformations: false` to upload them as they are:

```yaml
admin:
  media:
    transformations:
      raster_image:
        quality: 85
        width: 2560
        height: 2560
```

The Asset Library accepts any file a field accepts: its size limit is the largest of the `*_max_file_size`, and each field keeps its own.

### Stock photos

{{< badge text="New in v2" state="success" >}}

Editors search and insert free photos without leaving the CMS. Pexels and Pixabay ask each editor for the API key of the service in Sveltia CMS. Hugolify displays the photos like any other image:

- **Pexels**, **Pixabay** and **Wikimedia Commons** are not hotlinked: the photo is downloaded into the media folder, then processed by Hugo. Wikimedia Commons only offers photos in the public domain or under the CC0 or CC BY license.
- **Lorem Picsum** is hotlinked: the field stores a `picsum.photos/id/…` URL, which hugolify-theme sizes through its path, in WebP. Picsum always crops around the center, whatever the crop anchor. Its pictures come without description: write the alternative text.

Out of the box, Sveltia CMS offers all four services, Lorem Picsum and Wikimedia Commons to every editor as they need no key. Pick the ones offered, or set `false` to hide them:

```yaml
admin:
  media:
    providers: [pexels, pixabay, wikimedia_commons]
```

{{< alert-block title="Credit the photographer" state="info" >}}
Pexels and Pixabay ask for a credit to the photographer, and the CC BY license of a Wikimedia Commons photo requires one, with the author and the license. Sveltia CMS offers to copy the credit when inserting the photo: paste it into the Credit field of the image, displayed under it. Anyone can upload to Wikimedia Commons: check the page of the photo for its author and license.
{{< /alert-block >}}

{{< button url="/docs/codes/partials/image/" text="See the image partial" >}}

### Block descriptions

{{< badge text="New in v2" state="success" >}}

The menu of the Add button shows a line under each block, such as “Questions whose answer opens on click” for the FAQ, in the language of the site. A block from another module takes its own from `admin.blocks.{block}._description` in the i18n files.

### Block types and hero written once

{{< badge text="New in v2" state="success" >}}

The generated config lists the block types once, as a {{< blank_link link="https://sveltiacms.app/docs/fieldsets#sharing-variable-types" text="fieldset" >}}, and the blocks field of every collection and index file includes it. The hero goes the same way: it keeps its label and options in each collection, and takes its fields from a fieldset of its own:

```yaml
collections:
  - name: pages
    fields:
      - name: hero
        label: Hero
        widget: object
        field_groups: # its tabs, see Form tabs
          - name: content
            fields:
              - include: hero
          - name: ui
            fields:
              - include: hero-ui
      - name: blocks
        widget: list
        types:
          - include: blocks
fieldsets:
  blocks:
    - name: faq
      label: FAQ
      widget: object
      fields: [] # the fields of the block
  hero: [] # surtitle, title, text, ctas, image, video
  hero-ui: [] # ui
```

Copied into each collection, the block types made up over 90 % of the file, several megabytes on a site with many modules. The config is now 8 to 12 times lighter, and the hero takes up to another fifth off. The editor works as before. A collection given its own list of blocks gets a fieldset of its own, `blocks-2`, and a hero with other fields `hero-2`. With its tabs turned off (`admin.fields.hero.field_groups: false`), the hero keeps a single form and a single fieldset, `fields: [{ include: hero }]`.

Fieldsets need Sveltia CMS 5.11 or later, see [CMS version](/docs/admin/setup/#cms-version). Sveltia CMS checks the items of a fieldset as fields, so the browser console shows a warning for the `description` of each block type; the Add menu still shows it.

### Form tabs

{{< badge text="New in v2" state="success" >}}

The form of an entry opens on a *Content* tab: the draft, the date, then the title down to the blocks, with the position in the collections that have one. *Relations* holds the categories, tags, authors…, when there are at least three of them (fewer stay in *Content*), and *SEO* the SEO field, the slug and *Do not index*, which used to come after every block. Only the form changes: at the first save of an entry, the taxonomies of a *Relations* tab written between two content fields move below the content in its front matter, and the other keys keep their order. The data files of *Menus* and *Config* keep a single form. To change the tabs, for the whole site or a collection, or turn them off, see [Tabs of the entry form](/docs/admin/collections/#tabs-of-the-entry-form).

Each block has two tabs of its own: *Content*, and *Appearance* for its *Layout & appearance*, shown unfolded. The items of a pushes block and the hero get them too. See [Tabs of a block](/docs/admin/collections/#tabs-of-a-block).

Tabs need Sveltia CMS 5.12 or later, and the tabs of a block 5.24 or later, see [CMS version](/docs/admin/setup/#cms-version).

{{< blank_link link="https://sveltiacms.app/docs/field-groups" text="See field groups in Sveltia CMS documentation" >}}

### Dividers and headings

{{< badge text="New in v2" state="success" >}}

A divider separates two groups of collections in the sidebar. Out of the box, pages and indexes come first, then the other collections, then menus and config.

```yaml
admin:
  collection_groups:
    - collections: [pages, indexes]
    - collections: [posts, posts_categories, posts_tags]
    - collections: ['*']
    - collections: [menus, config]
```

Given a `heading`, a group shows it above its collections, with Sveltia CMS 5.25 or later:

```yaml
admin:
  collection_groups:
    - collections: [pages, indexes]
    - heading: News
      collections: [posts, posts_categories, posts_tags]
    - heading: Settings
      collections: [menus, config]
```

The collections no group names come last, below a divider in *Settings*: Sveltia CMS lists the groups with a heading after the other collections, so a group without one goes into the group above it.

{{< button url="/docs/admin/collections/#order-and-group-collections" text="See order and group collections" >}}

### Computed fields

{{< badge text="New in v2" state="success" >}}

The `compute` widget builds a read-only field from the other fields of the entry, and refreshes it as they are typed. No other supported CMS ships an equivalent.

{{< button url="/docs/admin/widgets/compute/" text="See the compute widget" >}}

### SEO field

{{< badge text="New in v2" state="success" >}}

The *SEO* group of each entry is a {{< blank_link link="https://sveltiacms.app/docs/fields/seo" text="SEO field" >}}. It saves the same `seo` object as before (`title`, `description`, `image`), so no content changes and the other CMS keep an object field.

Nothing has to be filled in: left empty, the SEO title and description show the title and description of the page as placeholders, as hugolify-theme falls back to them. A bar below each one compares its length, or the length of the text it falls back to, with what search engines display:

- **Title**: 50 to 60 characters for the whole title tag. The theme writes it as `Page title | Site name`, with the site name of [GetSiteName](/docs/codes/functions/getsitename/) (the title of the site with a theme older than v2.89.0), so the separator and the site name come off the range. With “Un Cinq Studio”, the bar asks for 33 to 43 characters.
- **Description**: 120 to 160 characters. When the page has no description, the theme uses the one of `data/seo.yml`, which the field cannot show as a placeholder.

In the *SEO* tab, which holds it with the slug, the group is always open. Without tabs, it stays open while it is empty, so editors see at once a page title too long for search results, and folds once a property is filled in. It saves nothing as long as it is empty. As Sveltia CMS only shows the bars of a group always present, its label carries the asterisk of a required field, although nothing in it is required.

Add a button that writes the title and the description with AI, from the title and the body of the entry:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
admin:
  fields:
    seo:
      use_ai: true
```

Each editor enters the API key of their AI provider in Sveltia CMS, which then sends the title and the beginning of the body on each click, and nothing else. Pages built with blocks only have no body to start from, and the button stays disabled. It needs Sveltia CMS 5.12 or later.

{{< button url="/docs/customization/seo/" text="See SEO" >}}

## Icon library

- {{< blank_link link="https://fonts.google.com/icons?icon.set=Material+Symbols&icon.platform=web" text="Material Symbols" >}}, by default. See [Icon sets](/docs/admin/setup/#icon-sets) for the others.

## Documentation

- [Hugolify Admin setup](/docs/admin/setup/)
- {{< blank_link link="https://sveltiacms.app/en/docs/" text="Sveltia CMS documentation" >}}
- {{< blank_link link="https://github.com/sveltia/sveltia-cms" text="Sveltia CMS repository" >}}

## Tutorial

- [How to create a Website with Hugo and Sveltia CMS using Hugolify](/tutorials/how-to-create-a-website-with-hugo-and-sveltia-cms-using-hugolify/)
- [How to connect Sveltia CMS to GitHub and Netlify using Hugolify](/tutorials/how-to-connect-sveltia-cms-to-github-and-netlify-using-hugolify/)
