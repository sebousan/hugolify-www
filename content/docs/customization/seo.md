---
title: SEO
description: Edit global SEO / GEO…
icon: binoculars
---


## Global

{{< alert text="`/data/seo.yml`" state="light" >}}

```yml
color: "#000000" # theme-color, omitted when empty
title: "" # Site name
description: "" # Global meta description
slogan: "" # Slogan of the organization, in the structured data
```

{{< alert text="Editable in Hugolify admin." state="info" >}}

The site name is the same everywhere the theme prints it: after the title of each page (`Page title | Site name`), as `og:site_name`, as the text or the alternative text of the logo, and as the name of the website in the structured data. Left empty, `params.title` stands in, then the `title` of the site configuration. Since **hugolify-theme v2.89.0**, see [GetSiteName](/docs/codes/functions/getsitename/).

The description and the slogan also describe the organization in the structured data, in each language.

{{< button url="/docs/customization/structured-data/" text="See structured data" >}}

## Specific

In frontmatter of pages.

```yml
---
seo:
  title: "" # Page meta title, followed by the site name
  description: "" # Page meta description
  image: "" # Sharing image, cropped to 1200 × 630
---
```

{{< alert text="Editable in Hugolify admin, SEO group of the page." state="info" >}}

Each one is optional and replaces, in the search results and the sharing previews only, the title of the page, its description and its featured image. Left empty, the page uses its own, then the description and the image of `/data/seo.yml`.

{{< button url="/docs/admin/cms/sveltia-cms/#seo-field" text="See the SEO field of Sveltia CMS" >}}

## Hide a page from search engines

{{< badge text="New in v2" state="success" >}}

In frontmatter of the page.

```yml
---
noIndex: true # Not indexed, left out of the sitemap and the site search
---
```

{{< alert text="Editable in Hugolify admin, last field of the page." state="info" >}}

In production, the page gets a `noindex, nofollow` robots meta and leaves the sitemap and the site search. It stays online, reachable through its links. Each language decides for itself: a translation still indexed keeps its place in the sitemap, without an alternate link to the hidden one. Outside production, every page gets the `noindex, nofollow` meta anyway.

A collection whose fields a site lists in `params.admin.collections.{collection}.fields` shows the field only once `no_index` is added to that list.

## llms.txt

{{< badge text="New in v2" state="success" >}}

The theme writes two files for language models at the root of the site, as {{< blank_link link="https://llmstxt.org/" text="llmstxt.org" >}} describes them:

- `/llms.txt`, the index: the site name and description, then lists of links to the main pages.
- `/llms-full.txt`, the full text of those pages.

Each file is the body of its data file, written as is. Left empty, or without a data file, no file is published.

{{< alert text="`/data/llms.yml` and `/data/llms-full.yml`" state="light" >}}

```yml
body: |
  # Site name

  > Short description of the site.

  ## Services

  - [Consulting](https://example.com/services/consulting/): What we do and for whom
```

{{< alert text="Editable in Hugolify admin." state="info" >}}

There is one file for every language, at the root, where agents look for it, even when the default language lives in a subdirectory: fill it in the default language only, and on a multilingual site let the same text cover every language. Decap CMS nests the body under the default language; one written under another language key is ignored.

There is nothing else to set up: the theme publishes both files straight from the data, with no page or output format to turn on.

A site that serves its own `/static/llms.txt`, or builds one with an output format of its own, leaves the matching data file empty.

### Full text from sections

`/data/llms-full.yml` can also list `sections`: the pages of each one follow the body, so the full text keeps in step with the pages instead of being written twice. A documentation site uses it this way:

{{< alert text="`/data/llms-full.yml`" state="light" >}}

```yml
body: |
  # Site name

  > Short description of the site.

  This file inlines every documentation page as its Markdown source.
sections:
  - docs
  - tutorials
```

Each page gives its title, its URL, its description, its Markdown source, the shortcodes left as written, then the text of its blocks as plain text (see [GetBlocksText](/docs/codes/functions/getblockstext/), **hugolify-theme v2.88.0** or later: earlier versions leave a page built from blocks out). Pages follow the sidebar: a section before its children, in the order of `weight`. A page with neither Markdown nor block text of its own, such as a section whose prose lives in an overview page, gives only its children, and so does a page the sitemap leaves out (`noIndex`, `sitemap.disable`). On a multilingual site, the pages are those of the default language.

In the CMS, `sections` is picked among the top-level sections of the site.
