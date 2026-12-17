---
isIndex: false
title: Theme 6
description: Sixth available theme
weight: 6
icon: dice-6
status:
  text: Design system
  state: primary
---
Black and white, Montserrat throughout, a large centred logo over an uppercase menu, outline buttons, cards that are an image with its name under it, and square project thumbnails. Made for architecture and interior design studios.

## Demo

{{< button url="https://v2-demo-theme-6--hugolify-demo.netlify.app/" text="Explore v2 demo" blank="true" >}}

{{< figure src="https://res.cloudinary.com/uncinq/image/upload/v1796725696/screenshot-hugolify-theme-6_zuje5t.png" alt="Screenshot of Theme 6" screenshot="true" legend="Preview homepage" >}}

## Setup v2

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-6/v2 # First, before the section modules
  - path: github.com/hugolify/hugolify-theme/v2 # Core theme
  - path: github.com/hugolify/hugolify-theme-icons # Icons
  - path: github.com/hugolify/hugolify-theme-design-system # CSS + JS
```

Theme 6 styles the [design system](/docs/customization/design/design-system/) only: it brings no SASS for hugolify-theme-bootstrap. It needs:

- **hugolify-theme v2.65.0** or later: the theme centres the image blocks and the lists of entries through the blocks' `ui` site defaults;
- **@uncinq/css-components 1.32.0** and **@uncinq/component-tokens 1.16.0** or later in the site's `node_modules`: the buttons read their letter-spacing from there. Run `npm update` in a site that installed older ones.
- **hugolify-theme-design-system v1.53.0** or later: it loads the palette of the theme, see [Colours](#colours).

## Colours

With the design system, the colours come from [hugolify-theme-palettes](/docs/customization/design/design-system/palettes/), imported by the theme: **mono** by default, black and white on cool greys. The header takes the brand colour of the palette and the footer its text colour; on dark, black and neutral blocks the outlined buttons take the text colour of the block. Another palette in the site's params:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
palette: sand
```

## What the theme sets

Besides the CSS, the theme sets thumbnails and block alignments. The site's own params win over the theme's, so a project picks another look in its params file:

- square thumbnails for projects, case studies, expertises, jobs, places, products, real estates and services;
- portrait thumbnails for posts and events, the size of the press covers of publications;
- figure, latest and selected blocks centred, their heading and buttons included.

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
projects:
  thumbnail:
    desktop: '416x312'
    mobile: '300x225'
    scrollsnap: '240x180'
blocks:
  latest:
    ui:
      align: start
```

## Repository

{{< button url="https://github.com/hugolify/hugolify-theme-6" blank="true" text="Hugolify theme 6" >}}
