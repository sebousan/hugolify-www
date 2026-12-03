---
title: Icons
description: Content icons from hugolify-theme-icons, and the glyphs the module paints itself
weight: 5
icon: face-slightly-smiling
---

{{< alert-block title="Overview" state="info" >}}
**hugolify-theme-bootstrap** ships no icon font. As with **hugolify-theme-design-system**, the project imports [hugolify-theme-icons](/docs/customization/icons/) for its icons. The glyphs the module draws for its own interface, such as arrows, chevrons or the breadcrumb house, are SVG masks painted by its SASS.
{{< /alert-block >}}

{{< badge text="Since hugolify-theme-bootstrap 1.37.0" state="info" >}}

## Content icons

hugolify-theme-icons renders the [`icon` shortcode](/docs/shortcodes/icon/), the blocks' `icon` fields, the social logos, the play and pause button of the videos and the rating stars. It ships only the icons the site uses, with no build step. Without it, those icons render nothing and the social links show as text.

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-bootstrap # before the core
  - path: github.com/hugolify/hugolify-theme/v2
  - path: github.com/hugolify/hugolify-theme-icons # Lucide and Simple Icons
  - path: github.com/hugolify/hugolify-admin/v2
```

Its default set is Lucide. See [Icons](/docs/customization/icons/) for the sets, the names and the settings.

### Keep Bootstrap Icons names

Content written with Bootstrap Icons names, such as a Hugolify v1 site's (`geo-alt`, `envelope`, `star-fill`), keeps working with the Bootstrap set made the default one: no content migration.

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-bootstrap
  - path: github.com/hugolify/hugolify-theme/v2
  - path: github.com/hugolify/hugolify-theme-icons
  - path: github.com/hugolify/hugolify-theme-icons-bootstrap # Bootstrap Icons
  - path: github.com/hugolify/hugolify-admin/v2
```

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
icons:
  set: bootstrap
```

The drawings are the same as the former webfont's, now served as masks. See [Bootstrap Icons](/docs/customization/icons/#bootstrap-icons).

## The module's glyphs

The module draws a few glyphs on pseudo-elements: the arrows of the links and of the `details`, the pagination chevrons, the breadcrumb house, the external link mark, the file, filter, search and share buttons. The SASS of the Hugolify modules styled with it draws some too, such as the contact lines of the persons (`envelope`, `phone`, `printer`).

They don't depend on the icon set of the content. They are {{< blank_link link="https://icons.getbootstrap.com/" text="Bootstrap Icons" >}} drawings, 25 of them, held in the `$icons-map` of `abstracts/_icons.default.scss` and painted by the `icon` mixin:

```scss
.my-link::before {
  @include icon("arrow-right");
  margin-right: .5em;
}
```

The glyph is a mask in `currentColor`, sized in `em`: the `font-size` and the `color` of the element set its size and its color.

### Add or redraw a glyph

Add a glyph, or replace one, in your project, with any SVG:

{{< alert text="`/assets/sass/abstracts/_variables-site.sass`" state="light" >}}

```sass
$icons-map-site: ("bell": url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><path d='...'/></svg>"))
```

The module encodes the SVG itself. To remove every glyph of the module, empty its map:

```sass
$icons-map: ()
```

A name missing from the map draws nothing, and the build prints a warning that names it.

## Upgrading from 1.36

Up to 1.36, the module served the Bootstrap Icons webfont. To upgrade a site:

1. Import hugolify-theme-icons, and hugolify-theme-icons-bootstrap with `icons.set: bootstrap` to keep the icon names of the content, as [above](#keep-bootstrap-icons-names).
2. Remove the `build:icons` script from `package.json`, and the files it generated:
   - `static/assets/fonts/bootstrap-icons/`, otherwise still published;
   - `assets/scss/bootstrap-icons/bootstrap-icons.scss`, no longer read.
3. Check the SASS of the project. `@include icon()` only knows the names of `$icons-map`: add the others with `$icons-map-site`. `$font-family-icons`, `$bootstrap-icons-map`, the `bi-*` classes and the font variants of `base/icons/` (Material Icons, Icomoon) are gone.
