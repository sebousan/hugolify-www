---
title: Palettes
description: Colour palettes for the design system, one parameter recolours the site
weight: 5
icon: swatch-book
---

{{< alert-block title="hugolify-theme-palettes" state="info" >}}
A library of colour palettes for **hugolify-theme-design-system**. A palette sets the colour tokens only: the scales and the semantic colours (`--color-brand`, `--color-accent`, `--color-dark`, `--color-light`, `--color-highlight`, `--color-text`…). Typography, radius, spacing and layout stay with the theme.

Every palette passes the contrast checks of its build (WCAG AA): text on every background, white on accent, brand and neutral, the accent on dark, light and highlight grounds, form borders and focus.
{{< /alert-block >}}

## Setup

Requires **hugolify-theme-design-system v1.53.0** or later: it loads the palette named by `params.palette`.

Theme 5, Theme 6 and Theme 7 import the module themselves and set a palette by default: a site on one of them only sets `palette` to change it. Without a theme, import the module before the design system:

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-palettes
  - path: github.com/hugolify/hugolify-theme/v2 # Core theme
  - path: github.com/hugolify/hugolify-theme-icons # Icons
  - path: github.com/hugolify/hugolify-theme-design-system # CSS + JS
```

Then pick a palette:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
palette: orchid
```

Without `palette`, the site keeps the colours of its theme, or the defaults of the design system. A name with no palette behind it warns at build time and changes nothing.

## Available palettes

| Palette | Colours |
| --- | --- |
| `candy` | Thistle, cotton-candy pinks and baby blues, deep purple text and dark surfaces |
| `cobalt` | Deep navy and saturated cobalt blues, a pale sky light |
| `coral` | Dark plum, vivid raspberry and coral, with mint grey and cream |
| `dusk` | Muted lavender, heather greys and warm taupes |
| `electric` | Deep indigo and violet, electric magenta, bright blue and ice |
| `ember` | Deep teal, sea blue and ice, with orange and burnt red |
| `espresso` | Espresso brown and dark taupe with slate blue and greys |
| `forest` | Dark forest green and brick red, greens for every neutral |
| `khaki` | Khaki, straw and parchment with terracotta and dusty rose |
| `lagoon` | Deep teal and a bright blue accent, cyan and blush, on a warm taupe grey |
| `meadow` | Forest and meadow greens, mint and a pale sky blue |
| `midnight` | Warm near-black, slate and periwinkle blue |
| `mono` | Black and white on cool greys, pale light and neutral grounds (Theme 5 and Theme 6) |
| `navy` | Navy and steel blue on a cream highlight |
| `orchid` | Petrol blue and night indigo, violet accent, orchid pinks |
| `pastel` | Peach, sand, mint and aqua pastels around a charcoal grey |
| `saffron` | Charcoal teal and persian green, saffron yellow, sandy orange and burnt sienna |
| `sage` | Mauve taupe and pale sage: quiet, almost colourless, earthy |
| `sand` | Clay, blush and linen, the text a deep clay brown built from them |
| `wine` | Deep wine, raspberry and peach on a warm stone grey (Theme 7) |

The colours of each palette and its contrast ratios are listed in the repository:

{{< button url="https://github.com/hugolify/hugolify-theme-palettes/blob/main/PALETTES.md" blank="true" text="Palettes and contrast ratios" >}}

## Order of the colour tokens

1. the design system (`@uncinq/design-tokens`)
2. the theme (`tokens/theme.css`)
3. the palette (`tokens/palettes/<palette>.css`)
4. the site (`tokens/site.css`)

A site still overrides one colour of its palette in its own `assets/css/tokens/site.css`.

## The colour tokens of a palette

Every palette defines the same semantic tokens, so it works on any theme that reads semantic colours only, never a primitive such as `--color-gray-200`. They are the semantic colours of @uncinq/design-tokens, which also gives each of them a default:

| Group | Tokens |
| --- | --- |
| accent | `--color-accent`, `-hover`, `-muted`, `-strong`, `-on-dark` (the accent on dark surfaces), `-on-light` (the accent on light and highlight surfaces) |
| background | `--color-background`, `-muted`, `-muted-hover`, `-surface`, `-media`, `-disabled` |
| border | `--color-border`, `-on-muted`, `-hover`, `-hover-on-muted`, `-control` (form fields, 3:1) |
| brand, dark | `--color-brand`, `--color-dark` and their `-hover`, `-muted`, `-strong` |
| light, highlight, neutral | the grounds of the themed blocks and heroes, with `-hover`, `-muted`, `-strong` |
| text | `--color-text`, `-hover`, `-muted`, `-disabled`, `--color-heading`, `--color-focus` |
| on | `--color-on-accent`, `-on-brand`, `-on-dark`, `-on-dark-soft`, `-on-dark-muted` (footer text), `-on-highlight`, `-on-light`, `-on-muted`, `-on-neutral` |

## A palette for one site

No need for a release of the module: the site ships its own `assets/css/tokens/palettes/<name>.css`, a copy of a generated palette edited, and sets `palette: <name>`.

To add a palette to the module itself, see its README: a palette is one JSON file built from a coolors palette, and `npm run build` completes its scales, maps the semantic tokens and checks the contrast.

## Palette switcher for demos

The module ships a palette switcher for theme demos: a select that recolours the page with every palette, remembered between pages. A client site never loads it, the module calls nothing by itself: a demo site fills the two empty hooks of hugolify-theme.

{{< alert text="`/layouts/_partials/head/scripts.html`" state="light" >}}

```go-html-template
{{ partial "palettes/demo-head.html" . }}
```

{{< alert text="`/layouts/_partials/footer/scripts.html`" state="light" >}}

```go-html-template
{{ partial "palettes/demo-switcher.html" . }}
```

## Repository

{{< button url="https://github.com/hugolify/hugolify-theme-palettes" blank="true" text="Hugolify theme palettes" >}}
