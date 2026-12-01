---
title: What is Hugolify?
description: An open-source layer on top of Hugo, made of Hugolify modules.
weight: -1
icon: info
---

Hugolify is an open-source layer on top of {{< blank_link link="https://gohugo.io/" text="Hugo" >}}. Instead of a blank theme, you start from code that is already written, tested and kept up to date, and you edit the site with the headless CMS of your choice.

{{< youtube id="m-yI8IIFog0" title="What is Hugolify? Explained in 3 minutes" class="youtube" >}}

## What the code brings

- **Accessibility first**: code ready, keyboard navigation.
- **Web performance and low carbon**: responsive images, lazy loading, deferred JavaScript.
- **GDPR compliant**: cookie less, Google less.
- **SEO**: global and per-page meta tags, a switch to hide a page from search engines, and `llms.txt` files for language models. See [SEO](/docs/customization/seo/).
- **Structured data**: every page publishes a schema.org graph: the website, the organization, breadcrumbs, persons, job postings, FAQ… See [Structured data](/docs/customization/structured-data/).

## How it is organized

### Hugolify modules

Everything comes as Hugolify modules, imported in `/config/_default/module.yaml`: the core theme, a styling module, the icons, the headless CMS, then one module per section the site needs: posts, projects, products, events… Each module brings its templates, its styles and its CMS collection.

```yml
imports:
  # Content
  - path: github.com/hugolify/hugolify-theme-persons/v2
  - path: github.com/hugolify/hugolify-theme-posts/v2

  # Core theme
  - path: github.com/hugolify/hugolify-theme/v2
  - path: github.com/hugolify/hugolify-theme-icons # Lucide and Simple Icons
  - path: github.com/hugolify/hugolify-theme-design-system # CSS and JS

  # CMS
  - path: github.com/hugolify/hugolify-admin/v2
```

See the list of [modules](/docs/getting-started/modules/).

### Blocks, shortcodes and codes

- Pages are built from more than twenty-five [blocks](/docs/blocks/).
- In the content, [shortcodes](/docs/shortcodes/) are ready to use: alerts, buttons, videos, maps…
- Templates share [partials](/docs/codes/partials/) and [functions](/docs/codes/functions/). To change one, copy it to the same path in your project: see [HTML](/docs/customization/html/).

### The admin

Hugolify Admin writes the CMS configuration for you, from the modules you import. See [Hugolify Admin](/docs/admin/).
