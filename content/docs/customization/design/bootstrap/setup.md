---
title: Setup
description: Setup hugolify-theme-bootstrap
weight: 1
icon: sliders-horizontal
---

{{< alert-block title="hugolify-theme-bootstrap" state="info" >}}
Bootstrap is include in hugolify-theme-bootstrap module.

It provides Bootstrap 5:

- SASS components and variables
- Bootstrap JS components
- Vanilla JS

Its icons come from **hugolify-theme-icons**, as with hugolify-theme-design-system, see [Icons](/docs/customization/design/bootstrap/icons/).
{{< /alert-block >}}

{{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap" text="hugolify-theme-bootstrap on GitHub" >}}

## Example project

Start from `hugolify-template` and swap its styling module for this one in `config/_default/module.yaml`, see [Install](#install). The module provides its PostCSS config (PurgeCSS included), see [PostCSS](/docs/customization/design/bootstrap/postcss/).

{{< button url="https://github.com/Hugolify/hugolify-template" text="hugolify-template" blank="true" >}}

## What it provides

- {{< blank_link link="https://getbootstrap.com/" text="Bootstrap 5" >}} (CSS + SASS + JS)
- The glyphs of its own interface (arrows, chevrons…), {{< blank_link link="https://icons.getbootstrap.com/" text="Bootstrap Icons" >}} drawings painted as masks
- SASS variables (`abstracts/_variables.sass`)
- Vendor packages (`vendors/_packages.sass`)
- Bootstrap JS component overrides (menu, tooltip, search…)
- Semantic column classes (`col-small`, `col-medium`…)
- Semantic badge classes (`badge-primary`, `badge-success`…)
- 5 color themes

## Requirements

- {{< blank_link link="https://gohugo.io/installation/" text="Hugo" >}} >= 0.158.0
- {{< blank_link link="https://sass-lang.com/dart-sass/" text="Dart Sass" >}} from Hugo 0.170, on your machine and on your host, with hugolify-theme-bootstrap >= 1.41.1, see [Prerequisites](/docs/getting-started/prerequisites/#dart-sass). Before 0.170, the extended edition of Hugo compiles the SASS
- {{< blank_link link="https://nodejs.org/" text="Node.js" >}} >= 24.5 (or >= 22.20 on Node 22), see [Prerequisites](/docs/getting-started/prerequisites/#nodejs)

## Install

```yml
# /config/_default/module.yaml
imports:
  - path: github.com/hugolify/hugolify-theme-bootstrap
  - path: github.com/hugolify/hugolify-theme/v2
  - path: github.com/hugolify/hugolify-theme-icons # Lucide and Simple Icons
  - path: github.com/hugolify/hugolify-admin/v2
```

Import it **before** hugolify-theme: the first import wins, and its partials drop the native panel invokers of the theme, which would act on the same click as the Bootstrap scripts that open the panels.

## Migration from v1

In v1, Bootstrap and Bootstrap Icons were bundled directly inside `hugolify-theme`. No styling module needed to be declared.

In v2, declare `hugolify-theme-bootstrap` explicitly, with the icon modules. The Bootstrap set, made the default one, keeps the Bootstrap Icons names of your content:

```yml
# /config/_default/module.yaml
imports:
  - path: github.com/hugolify/hugolify-theme-bootstrap # add this
  - path: github.com/hugolify/hugolify-theme/v2 # add /v2
  - path: github.com/hugolify/hugolify-theme-icons # add this
  - path: github.com/hugolify/hugolify-theme-icons-bootstrap # add this
  - path: github.com/hugolify/hugolify-admin/v2
```

```yml
# /config/_default/params.yaml
icons:
  set: bootstrap
```

No template or content changes are required: the rendering is identical to v1.
