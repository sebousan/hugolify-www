---
isIndex: false
title: Theme 7
description: Seventh available theme
weight: 7
icon: dices
status:
  text: Design system
  state: primary
---
Deep wine, raspberry and peach, DM Sans for the text and Manrope for the headings, flat and square surfaces (buttons, cards, dropdowns, FAQ, badges: no radius, no shadow), block headings on two columns (surtitle and title at the start, text and buttons at the end) and a dark footer. Suits corporate and B2B sites, companies with a network of local branches.

## Demo

{{< button url="https://v2-demo-theme-7--hugolify-demo.netlify.app/" text="Explore v2 demo" blank="true" >}}

## Setup v2

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-7/v2 # First, before the section modules
  - path: github.com/hugolify/hugolify-theme/v2 # Core theme
  - path: github.com/hugolify/hugolify-theme-icons # Icons
  - path: github.com/hugolify/hugolify-theme-design-system # CSS + JS
```

Theme 7 styles the [design system](/docs/customization/design/design-system/) only: it brings no SASS for hugolify-theme-bootstrap. It needs:

- **hugolify-theme-design-system v1.53.0** or later: it loads the palette of the theme, see [Colours](#colours);
- **@uncinq/css-components 1.33.0** and **@uncinq/component-tokens 1.16.0** or later in the site's `node_modules`. Run `npm update` in a site that installed older ones.

Use the `dark` theme on the hero and on some blocks to get the full look: the theme is designed around dark sections alternating with pale ones.

## Colours

The colours come from [hugolify-theme-palettes](/docs/customization/design/design-system/palettes/), imported by the theme: **wine** by default. Another palette in the site's params:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
palette: navy
```

On dark blocks, dark heroes and in the footer, surtitles, focus rings and arrows take `--color-accent-on-dark` and the buttons turn white; on highlight, light and white blocks they take `--color-accent-on-light`. Every palette is checked with the theme: no contrast issue on the blocks of the demo, hover states included.

## What the theme sets

- block headings on two columns from `--md`, in CSS only: surtitle and title at the start, text and buttons at the end;
- the paragraph block on two columns, like the headings, in the default container width, `large` and `full`;
- a call-to-action block set apart from a paragraph: a thick accent rule, the title at page-title size, the buttons at the end;
- a timeline with large step labels and square markers, horizontal from `--md`;
- the latest block in list layout (`ui.layout: list`), one row per page between hairlines;
- testimonials as square cards, and in list layout as rows on the columns of the heading;
- a white header with a hairline, a highlighted menu item (`is_highlighted` in `data/menu/header/primary.yml`) as an outlined button;
- a dark footer, the information column next to the brand and the menus on the right.

## Repository

{{< button url="https://github.com/hugolify/hugolify-theme-7" blank="true" text="Hugolify theme 7" >}}
