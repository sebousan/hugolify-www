---
title: Search
description: Use Pagefind search
weight: 7
icon: search
---

## Setup

### Params

{{< alert text="`/config/default/params.yaml`" state="light" >}}

```yml
search:
  enable: false # Set true to enable search
  layout: raw # Also modal or drawer
  filter: false # Set true to add filters by type
  sort: false 
```

### Command

Use specific command to build and index 

```bash
yarn build:search
```

### PostCSS

With **hugolify-theme-bootstrap**, keep the Pagefind UI from PurgeCSS: its script writes it after load. List it in the safelist of your project, see [Your own entries](/docs/customization/design/bootstrap/postcss/#your-own-entries).

{{< alert text="`/assets/_jsconfig/purgecss.safelist.cjs`" state="light" >}}

```js
module.exports = {
  deep: [/^pagefind-ui/]
};
```

Before **hugolify-theme-bootstrap v1.42.0**, add it to the safelist of your own config, see [Override the config](/docs/customization/design/bootstrap/postcss/#override-the-config).

## Documentation

A complete documentation of how to use Pagefind.

{{< button url="https://pagefind.app/" text="See documentation" blank=true >}}
