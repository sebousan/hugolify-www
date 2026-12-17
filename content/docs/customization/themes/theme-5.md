---
isIndex: false
title: Theme 5
description: Fifth available theme
weight: 5
icon: dice-5
status:
  text: Design system & Bootstrap
  state: primary
---
## Demo

{{< button url="https://v1-demo-theme-5--hugolify-demo.netlify.app/" text="Explore v1 demo" blank="true" >}}

{{< button url="https://v2-demo-theme-5--hugolify-demo.netlify.app/" text="Explore v2 demo" blank="true" >}}

{{< figure src="https://res.cloudinary.com/uncinq/image/upload/v1758204784/screenshot-hugolify-theme-5_zj6k7p.png" alt="Screenshot of Theme 5" screenshot="true" legend="Preview homepage" >}}

## Setup v2

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-5/v2 # First, before the section modules
  - path: github.com/hugolify/hugolify-theme/v2 # Core theme
  - path: github.com/hugolify/hugolify-theme-icons # Icons
  - path: github.com/hugolify/hugolify-theme-design-system # CSS + JS
```

Theme 5 opens every page on a dark hero through the core's [hero site defaults](/docs/customization/ui/#site-defaults), and a home page without blocks shows [four entries per section](/docs/sections/overview/#on-a-home-page-without-blocks). It needs:

- **hugolify-theme v2.85.0** or later;
- **hugolify-theme-design-system 1.52.0** or **hugolify-theme-bootstrap v1.39.0** or later: under the hero, the title of a filtered list is an h2, which these versions draw like the h1;
- with the design system, **@uncinq/css-components 1.32.0** and **@uncinq/component-tokens 1.16.0** or later in the site's `node_modules`: the buttons read their letter-spacing from there;
- **hugolify-theme-posts v2.9.2** or later when the site imports it: the title of a post is in its hero, and older versions repeat it under the hero as a second h1;
- **hugolify-theme-persons v2.15.0** and **hugolify-theme-places v2.8.0** or later when the site imports them: older versions keep the hero's default colours on those pages.
- **hugolify-theme-design-system v1.53.0** or later, with the design system: it loads the palette of the theme, see [Colours](#colours).

The site's own params win over the theme's, so a project picks another look in its params file:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
hero:
  ui:
    theme: light
```

## Colours

With the design system, the colours come from [hugolify-theme-palettes](/docs/customization/design/design-system/palettes/), imported by the theme: **mono** by default, black and white on cool greys. The header and the logo take the brand colour of the palette; the flat offset shadow of the cards stays a theme token. Another palette in the site's params:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
palette: sand
```

## Setup v1

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-5
  - path: github.com/hugolify/hugolify-theme # Core theme
```

## Repository

{{< button url="https://github.com/hugolify/hugolify-theme-5" blank="true" text="Hugolify theme 5" >}}
