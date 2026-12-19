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

The swatches are the six colour roles of each palette, as a site shows them, in this order: brand, accent, neutral, dark, light, highlight. Hover a swatch to read its role and value. They are not the raw colours of the source, the coolors palette the palette was built from: the build darkens or lightens those until they pass the contrast checks.

| Palette | Swatches | Colours |
| --- | --- | --- |
| `candy` | {{< swatches "brand:#880d1e" "accent:#b10031" "neutral:#35686f" "dark:#680011" "light:#e6f7f9" "highlight:#fdc7d8" >}} | Burgundy and crimson reds, bubblegum pinks and a pale ice blue · {{< blank_link link="https://coolors.co/880d1e-dd2d4a-f26a8d-f49cbb-cbeef3" text="coolors" >}} |
| `cobalt` | {{< swatches "brand:#003559" "accent:#0353a4" "neutral:#575d63" "dark:#03284f" "light:#d7e8f8" "highlight:#bad9f3" >}} | Deep navy and saturated cobalt blues, a pale sky light · {{< blank_link link="https://coolors.co/b9d6f2-061a40-0353a4-006daa-003559" text="coolors" >}} |
| `coral` | {{< swatches "brand:#331832" "accent:#a90042" "neutral:#605a5f" "dark:#250f24" "light:#dee9e6" "highlight:#fdf0d5" >}} | Dark plum, vivid raspberry and coral, with mint grey and cream · {{< blank_link link="https://coolors.co/331832-d81e5b-f0544f-c6d8d3-fdf0d5" text="coolors" >}} |
| `dusk` | {{< swatches "brand:#6c698d" "accent:#514d6f" "neutral:#534f54" "dark:#211f34" "light:#e9e9f1" "highlight:#dad0ca" >}} | Muted lavender, heather greys and warm taupes · {{< blank_link link="https://coolors.co/6c698d-d4d2d5-bfafa6-aa968a-6e6a6f" text="coolors" >}} |
| `electric` | {{< swatches "brand:#7209b7" "accent:#95004c" "neutral:#5b5c63" "dark:#210068" "light:#cceffc" "highlight:#ffc1d2" >}} | Deep indigo and violet, electric magenta, bright blue and ice · {{< blank_link link="https://coolors.co/f72585-7209b7-3a0ca3-4361ee-4cc9f0" text="coolors" >}} |
| `ember` | {{< swatches "brand:#042a2b" "accent:#ae2600" "neutral:#555e60" "dark:#011e1f" "light:#cdedf6" "highlight:#ffeae2" >}} | Deep teal, sea blue and ice, with orange and burnt red · {{< blank_link link="https://coolors.co/042a2b-5eb1bf-cdedf6-ef7b45-d84727" text="coolors" >}} |
| `espresso` | {{< swatches "brand:#4c443c" "accent:#5b686b" "neutral:#636564" "dark:#322214" "light:#dce2e7" "highlight:#cac5c0" >}} | Espresso brown and dark taupe with slate blue and greys · {{< blank_link link="https://coolors.co/93a3b1-7c898b-636564-4c443c-322214" text="coolors" >}} |
| `forest` | {{< swatches "brand:#394641" "accent:#9f2e2b" "neutral:#52605b" "dark:#1c2824" "light:#ebf0ee" "highlight:#ffe8e5" >}} | Dark forest green and brick red, greens for every neutral |
| `khaki` | {{< swatches "brand:#47461f" "accent:#7b4448" "neutral:#616036" "dark:#28270a" "light:#efebce" "highlight:#ebc9bb" >}} | Khaki, straw and parchment with terracotta and dusty rose · {{< blank_link link="https://coolors.co/a3a380-d6ce93-efebce-d8a48f-bb8588" text="coolors" >}} |
| `lagoon` | {{< swatches "brand:#096b72" "accent:#0058b9" "neutral:#624c41" "dark:#002c30" "light:#a1f9f8" "highlight:#ffeaee" >}} | Deep teal and a bright blue accent, cyan and blush, on a warm taupe grey · {{< blank_link link="https://coolors.co/ffeaee-7f675b-0075f2-00f2f2-096b72" text="coolors" >}} |
| `meadow` | {{< swatches "brand:#2f4b26" "accent:#36683b" "neutral:#585e59" "dark:#172b10" "light:#dbecff" "highlight:#c0d7bb" >}} | Forest and meadow greens, mint and a pale sky blue · {{< blank_link link="https://coolors.co/2f4b26-3e885b-85bda6-bedcfe-c0d7bb" text="coolors" >}} |
| `midnight` | {{< swatches "brand:#322a26" "accent:#55628e" "neutral:#615b55" "dark:#191308" "light:#f0f2fb" "highlight:#c4c9ee" >}} | Warm near-black, slate and periwinkle blue · {{< blank_link link="https://coolors.co/191308-322a26-454b66-677db7-9ca3db" text="coolors" >}} |
| `mono` | {{< swatches "brand:#000000" "accent:#000000" "neutral:#e5e7eb" "dark:#16181b" "light:#f3f4f6" "highlight:#fef9c2" >}} | Black and white on cool greys, pale light and neutral grounds (Theme 5 and Theme 6) |
| `navy` | {{< swatches "brand:#1d2d44" "accent:#3e5c76" "neutral:#575d63" "dark:#0d1321" "light:#e3e9f1" "highlight:#f0ebd8" >}} | Navy and steel blue on a cream highlight · {{< blank_link link="https://coolors.co/0d1321-1d2d44-3e5c76-748cab-f0ebd8" text="coolors" >}} |
| `orchid` | {{< swatches "brand:#012a36" "accent:#7e52a0" "neutral:#535e62" "dark:#001d27" "light:#f9edf2" "highlight:#ece1f6" >}} | Petrol blue and night indigo, violet accent, orchid pinks · {{< blank_link link="https://coolors.co/012a36-29274c-7e52a0-d295bf-e6bccd" text="coolors" >}} |
| `pastel` | {{< swatches "brand:#495159" "accent:#00684e" "neutral:#495159" "dark:#1d2226" "light:#fee1d7" "highlight:#c5decd" >}} | Peach, sand, mint and aqua pastels around a charcoal grey · {{< blank_link link="https://coolors.co/fac9b8-e5d4c0-c5decd-a1e8cc-495159" text="coolors" >}} |
| `saffron` | {{< swatches "brand:#264653" "accent:#00796d" "neutral:#555e61" "dark:#102832" "light:#ffe2cc" "highlight:#f5e2b5" >}} | Charcoal teal and persian green, saffron yellow, sandy orange and burnt sienna · {{< blank_link link="https://coolors.co/264653-2a9d8f-e9c46a-f4a261-e76f51" text="coolors" >}} |
| `sage` | {{< swatches "brand:#6d6466" "accent:#5d5d4e" "neutral:#625858" "dark:#3b2c30" "light:#e0e7d4" "highlight:#e3dbdb" >}} | Mauve taupe and pale sage: quiet, almost colourless, earthy · {{< blank_link link="https://coolors.co/4e3d42-6d6466-9f9f92-c9d5b5-e3dbdb" text="coolors" >}} |
| `sand` | {{< swatches "brand:#553829" "accent:#6f5141" "neutral:#63574b" "dark:#341e12" "light:#f9eae1" "highlight:#d0b8ac" >}} | Clay, blush and linen, the text a deep clay brown built from them · {{< blank_link link="https://coolors.co/d0b8ac-f3d8c7-efe5dc-fbfefb-ffffff" text="coolors" >}} |
| `wine` | {{< swatches "brand:#8c2f39" "accent:#b23a48" "neutral:#665859" "dark:#461220" "light:#ffdfdc" "highlight:#fed0bb" >}} | Deep wine, raspberry and peach on a warm stone grey (Theme 7) · {{< blank_link link="https://coolors.co/461220-8c2f39-b23a48-fcb9b2-fed0bb" text="coolors" >}} |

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
