---
title: Icons
description: Lucide, Simple Icons and other icon sets (Tabler, Bootstrap Icons, Hugeicons) with the hugolify-theme-icons module
icon: face-slightly-smiling
aliases:
  - /docs/customization/design/design-system/icons/
---

{{< alert-block title="hugolify-theme-icons" state="info" >}}
Icons are a module of their own, **hugolify-theme-icons**. It renders {{< blank_link link="https://lucide.dev/icons/" text="Lucide" >}} for UI and content icons, {{< blank_link link="https://simpleicons.org/" text="Simple Icons" >}} for brands, and any other set a site adds, such as Tabler or Hugeicons.

The module is opt-in: a project that does not import it renders no icons. It ships no framework CSS and completes both styling modules, **hugolify-theme-design-system** and **hugolify-theme-bootstrap**, which bundle no icon of their own.
{{< /alert-block >}}

{{< alert-block title="hugolify-theme-bootstrap 1.36 and earlier" state="warning" >}}
Up to 1.36, **hugolify-theme-bootstrap** served the {{< blank_link link="https://icons.getbootstrap.com/" text="Bootstrap Icons" >}} webfont, which collides with this module. Since 1.37.0 it leaves the icons to this module, see [Bootstrap icons](/docs/customization/design/bootstrap/icons/).
{{< /alert-block >}}

{{< blank_link link="https://github.com/Hugolify/hugolify-theme-icons" text="hugolify-theme-icons on GitHub" >}}

## Icon sets

The module is the engine: it holds no icon. Each icon set is a module of its own, so a site only downloads the sets it uses. Two come with the engine, the others are imported by the site.

| Set | Module | Prefix | Imported by |
| --- | --- | --- | --- |
| Lucide | `hugolify-theme-icons-lucide` | none, it is the default set | the engine |
| Simple Icons | `hugolify-theme-icons-simple-icons` | `brand:` | the engine |
| Tabler | `hugolify-theme-icons-tabler` | `tabler:` | the site |
| Bootstrap Icons | `hugolify-theme-icons-bootstrap` | `bootstrap:` | the site |
| Hugeicons | `hugolify-theme-icons-hugeicons` | `hugeicons:` | the site |

Each set module mounts its icons on `assets/icons/<set>/`, so no icon file is committed to your project. A name without a prefix resolves in the [default set](#default-set), Lucide unless the site picks another.

### Lucide

{{< blank_link link="https://lucide.dev/icons/" text="Browse the Lucide icon list" >}}

The UI and content set, and the default one: over 1700 outline icons, drawn on a 24x24 grid and stroked (see [Stroke weight](#stroke-weight)). Mounted on `assets/icons/lucide/`, resolved by its Lucide name, as-is:

```go-html-template
{{ partial "icon" "map-pin" }}
```

Lucide draws outlines only: the `solid:` prefix fills an icon in, see [Solid icons](#solid-icons).

### Simple Icons

{{< blank_link link="https://simpleicons.org/" text="Browse the Simple Icons list" >}}

The brand set: over 3400 logos, solid fills with no stroke, rendered monochrome. Mounted on `assets/icons/brands/`, resolved by its Simple Icons slug prefixed with `brand:`:

```go-html-template
{{ partial "icon" "brand:github" }}
```

Use the slug shown on the site, not the marketing name (`x`, not `twitter`).

The prefix also disambiguates a name held by both sets, such as `x` or `apple`: `apple` gives the Lucide fruit, `brand:apple` the Apple logo, each with a class of its own (see [Usage](#usage)).

### Tabler

{{< badge text="Since hugolify-theme-icons 1.7.0" state="info" >}}

{{< blank_link link="https://tabler.io/icons" text="Browse the Tabler icon list" >}}

Over 5500 outline icons, drawn on the same grid as Lucide (24x24, round caps and joins). Tabler covers subjects Lucide doesn't, such as trades and building work: `ladder`, `trowel`, `crane`, `bulldozer`.

```go-html-template
{{ partial "icon" "tabler:ladder" }}
```

Lucide and Tabler share a grid but not every proportion: use Tabler for a whole group, such as a list of trades, rather than alternating the two sets in one row.

{{< blank_link link="https://github.com/Hugolify/hugolify-theme-icons-tabler" text="hugolify-theme-icons-tabler on GitHub" >}}

### Bootstrap Icons

{{< badge text="Since hugolify-theme-icons 1.8.0" state="info" >}}

{{< blank_link link="https://icons.getbootstrap.com/" text="Browse the Bootstrap Icons list" >}}

Over 2000 solid icons, drawn on a 16x16 grid, most of them with a filled variant (`star`, `star-fill`).

```go-html-template
{{ partial "icon" "bootstrap:geo-alt" }}
```

Set as the [default set](#default-set), it keeps content written with Bootstrap names working, such as a Hugolify v1 site's, with no content migration. On hugolify-theme-bootstrap, it takes over from the Bootstrap Icons webfont the module served up to 1.36, with the same drawings: see [Bootstrap icons](/docs/customization/design/bootstrap/icons/#keep-bootstrap-icons-names).

{{< blank_link link="https://github.com/Hugolify/hugolify-theme-icons-bootstrap" text="hugolify-theme-icons-bootstrap on GitHub" >}}

### Hugeicons

{{< badge text="Since hugolify-theme-icons 1.7.0" state="info" >}}

{{< blank_link link="https://hugeicons.com/icons" text="Browse the Hugeicons list" >}}

The free Hugeicons: over 6100 outline icons in the Stroke Rounded style, drawn on a 24x24 grid with round caps and joins, in a softer style with rounded corners. Many come numbered in variants, from `home-01` to `home-13`.

```go-html-template
{{ partial "icon" "hugeicons:home-01" }}
```

- **A copy, not an import.** Go refuses the Hugeicons repository as a module, because a few of its file names hold characters a module may not have. The set module therefore holds a copy of the icons, with those names normalized (`rubiks-cube`, `cpp`). The upstream commit it comes from is in its `upstream.json`.
- **Stroke weight.** Hugeicons draw at a 1.5 stroke. The module stores them at 2, like Lucide and Tabler, so the site's [stroke weight](#stroke-weight) applies to them alike.
- **Map pin.** Hugeicons' `map-pin` is a map with a pin. The pin alone is `location-01`.
- **Free icons only.** The filled styles (Solid, Bulk, Duotone, Twotone) belong to Hugeicons Pro, whose license forbids redistributing them: `solid:` fills the outline, as for Lucide.

{{< blank_link link="https://github.com/Hugolify/hugolify-theme-icons-hugeicons" text="hugolify-theme-icons-hugeicons on GitHub" >}}

## Install

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme/v2
  - path: github.com/hugolify/hugolify-theme-design-system # styling module
  - path: github.com/hugolify/hugolify-theme-icons # icons: Lucide and Simple Icons
```

The same goes with hugolify-theme-bootstrap as the styling module, imported before the core: see [Bootstrap setup](/docs/customization/design/bootstrap/setup/#install).

To add another set, import its module next to the engine:

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-icons
  - path: github.com/hugolify/hugolify-theme-icons-hugeicons # hugeicons:home-01
```

Requires Hugo >= **0.128.0** (`templates.Defer`).

## Usage

```go-html-template
{{ partial "icon" "map-pin" }}           {{/* default set: Lucide name, as-is */}}
{{ partial "icon" "solid:star" }}        {{/* default set, filled in */}}
{{ partial "icon" "brand:github" }}      {{/* brand: Simple Icons */}}
{{ partial "icon" "hugeicons:home-01" }} {{/* another set, by its prefix */}}
```

The name **is** the filename: there is no mapping table and no alias layer. Browse the set's own list to find a name, such as the {{< blank_link link="https://lucide.dev/icons/" text="Lucide icon list" >}} for the default set.

Each call renders a single element, no inline SVG:

```html
<i class="icon icon-map-pin" aria-hidden="true"></i>
<i class="icon icon-solid-star" aria-hidden="true"></i>
<i class="icon icon-brand-github" aria-hidden="true"></i>
<i class="icon icon-hugeicons-home-01" aria-hidden="true"></i>
```

The class keeps the prefix, except the default set's. One stylesheet serves the whole site, so a brand and a UI icon of the same name (`icon-x`, `icon-brand-x`), the two renderings of one icon (`icon-star`, `icon-solid-star`), or two sets drawing one name (`icon-star`, `icon-hugeicons-star`) never share a class.

In content, the [`icon` shortcode](/docs/shortcodes/icon/) and the blocks' `icon` fields take the same names: `{{</* icon icon="tabler:trowel" */>}}`.

## Default set

{{< badge text="Since hugolify-theme-icons 1.7.0" state="info" >}}

Importing a set module changes nothing on the site: the set is a complement, reached with its prefix. To make it draw the names written without a prefix, set it as the default:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
icons:
  set: hugeicons # default lucide; or tabler, bootstrap
```

Content then uses that set's names (`home-01`, `mail-01` with Hugeicons, where Lucide has `house` and `mail`), and the icons the themes call themselves (video play and pause, vCard, rating stars) come from it too. Every set module resolves those names: Tabler and Bootstrap Icons ship aliases for the ones they draw under other names, and Hugeicons draws them all.

Switching an existing site is a content migration: names differ between sets, and a same name is not always the same drawing.

Lucide and Simple Icons then stay in the module cache, with no effect on the published site. To skip downloading them, import the engine with `ignoreImports: true`, and import Simple Icons yourself if the site shows brands:

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-icons
    ignoreImports: true
  - path: github.com/hugolify/hugolify-theme-icons-hugeicons
  - path: github.com/hugolify/hugolify-theme-icons-simple-icons # brands
```

## Solid icons

{{< badge text="Since hugolify-theme-icons 1.5.0" state="info" >}}

Lucide ships no filled icon: there is no `star-fill` to ask for. The `solid:` prefix fills one in, the way `brand:` picks a logo:

```go-html-template
{{ partial "icon" "solid:star" }}
```

```html
<i class="icon icon-solid-star" aria-hidden="true"></i>
```

The name stays the set's one: `solid:` is a rendering of that icon, not another icon. At build time, the shape the outline draws is painted, and the stroke stays on top, with its weight and round joins. The color is still `--icon-color`. With another set, `solid:` comes first: `solid:hugeicons:star`.

It works wherever a name goes through the icon partial, the [`icon` shortcode](/docs/shortcodes/icon/) included: `{{</* icon icon="solid:star" */>}}`.

- It suits silhouettes, closed shapes such as `star`, `heart`, `bookmark` or `circle`: the stars of a rating, a toggled heart. On an icon drawn with inner details or open strokes, the fill covers the details: pick another icon.
- Both renderings of an icon can sit on the same page: `icon-star` and `icon-solid-star` are two classes.
- It changes nothing on a brand, already a solid fill.
- A set that draws its own filled icons, named with `-fill`, serves that drawing instead (since 1.8.0): with Bootstrap Icons, `solid:bootstrap:star` is its `star-fill`. Lucide, Tabler and Hugeicons have none, so their outline is filled.

## Approach

Icons are rendered via CSS **mask-image** from inline SVG data-URIs. No icon font, no SVG sprite, no request per icon.

```css
.icon {
  background-color: var(--icon-color, currentColor);
  display: inline-block;
  height: var(--icon-size, 1em);
  mask: var(--icon-glyph) center / contain no-repeat;
  vertical-align: -0.125em;
  width: var(--icon-size, 1em);
}
```

Each icon only differs by its `--icon-glyph`. The SVG is used as an alpha mask, so its own colors are irrelevant: the icon inherits the current text color via `currentColor` and scales with the font size.

Size and color are overridden with the two custom properties:

```css
.main-menu .icon {
  --icon-color: var(--color-brand);
  --icon-size: var(--size-24);
}
```

Brand icons render **monochrome**, the norm for social rows. A colored logo needs an inline SVG instead of a mask.

## Stroke weight

Lucide and Tabler ship every icon at `stroke-width="2"`, which reads heavy at UI sizes. The module treats stroke weight as a design token and defaults it to `1`. Change it with a single param:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
icons:
  strokeWidth: 1.5 # default 1, set 2 to restore Lucide's own weight
```

The unit is viewBox units, not pixels. Lucide, Tabler and Hugeicons are drawn on a 24x24 grid, so the rendered thickness is `strokeWidth / 24 * --icon-size`: at the default `--icon-size: 1em` (16px), `1` gives 0.67px, `1.5` gives 1px and `2` gives 1.33px. A weight of `1` is genuinely hairline at 16px and depends on the browser antialiasing, so `1.5` is the safer pick for icon-dense interfaces.

Hugeicons' own weight is `1.5`: their module stores them at `2`, so that this param sets them like the other sets. A few Hugeicons, such as `cookie` or `wrench-01`, draw a dot or a detail heavier than their lines: it takes the line weight, as Lucide's dots do.

Two limits come from the mask rendering described above:

- It is **not** a CSS variable. A mask exposes only its alpha channel, so no runtime custom property can reach the `stroke-width` attribute inside the SVG: the value is substituted into the source before encoding, at build time.
- It is **site-wide**. A per-component weight would require a second glyph set and would double the stylesheet.

The param applies to the outline sets: Lucide, Tabler and Hugeicons. Simple Icons and Bootstrap Icons are solid fills and carry no stroke.

## Build

There is no project-side build step and no Node script. The subset ships natively:

1. `partial "icon"` registers each name used during the render.
2. After the full render, `templates.Defer` resolves the union of those names.
3. One stylesheet is emitted (minified and fingerprinted in production) with the base `.icon` rule plus one `--icon-glyph` per icon actually used.

Nothing to run, and nothing to commit: there is no `yarn build:icons` step, as hugolify-theme-bootstrap needed for its font up to 1.36, and no generated font file in the project.

An unknown name logs a build warning and renders nothing: the default glyph is an empty SVG, so a missing icon is invisible rather than a solid square. The warning tells a set that isn't installed from a name the set doesn't have.

## Your own icons

A name without a prefix is looked up in your project's `assets/icons/ui/` first, then in the default set. No module mounts that folder: it holds your own icons, whatever the default set.

```txt
assets/
└── icons/
    └── ui/
        └── my-logo.svg
```

```go-html-template
{{ partial "icon" "my-logo" }}
```

Draw them like the default set's: on a 24x24 grid with `stroke-width="2"`, the [stroke weight](#stroke-weight) applies to them too. Solid fills work as well.

## Missing brands

Some brands are dropped by both Simple Icons and Lucide. hugolify-theme-icons-simple-icons ships curated SVGs in its own `assets/icons/brands/`, such as `linkedin.svg`, and local assets take precedence over the imported modules, so you can add a missing brand in your project at the same path:

```txt
assets/
└── icons/
    └── brands/
        └── linkedin.svg
```
