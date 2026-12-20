---
title: GetSiteName
description: Gives the name of the site, the same wherever it is printed.
---

{{< badge text="hugolify-theme v2.89.0" state="success" >}}

## Usage

```go-html-template
{{ partial "func/GetSiteName.html" }}
```

Gives the title of `/data/seo.yml`, edited in *Config › SEO* and translated, else `params.title`, else the `title` of the site configuration, as plain text.

The theme prints it after the title of each page (`Page title | Site name`), as `og:site_name`, as the text or the alternative text of the logo, and as the name of the website in the structured data. Sveltia CMS takes its length off the recommended length of the SEO title of a page, see [SEO field](/docs/admin/cms/sveltia-cms/#seo-field).

The organization behind the site names itself in the structured data, from the title of the site.

## Related links

- [SEO](/docs/customization/seo/)
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_partials/func/GetSiteName.html" text="Func file" >}}
