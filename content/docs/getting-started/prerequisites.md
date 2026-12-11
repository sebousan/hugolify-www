---
title: Prerequisites
description: Required to knows
weight: 1
icon: circle-check
---

## Git

{{< blank_link text="https://git-scm.com/" link="https://git-scm.com/" >}}

## Go

{{< blank_link text="https://go.dev/" link="https://go.dev/" >}}

## Hugo

{{< alert text="Minimum version 0.158.0" state="warning" >}}

**Example in macOS with brew**

```bash
brew install hugo
```

{{< blank_link link="https://gohugo.io/installation/" text="Check full documentation" >}}

## Dart Sass

Only for a site styled with [hugolify-theme-bootstrap](/docs/customization/design/bootstrap/setup/), which is written in SASS. The design system is plain CSS and doesn't need it.

{{< alert text="Required from Hugo 0.170, with hugolify-theme-bootstrap 1.41.1 or later" state="warning" >}}

Since Hugo 0.170, Dart Sass is the only SASS transpiler. It is a separate program that Hugo calls, so install it on your machine and on your host. Before 0.170, the extended edition of Hugo compiled the SASS itself, with LibSass.

**Example in macOS with brew**

```bash
brew install sass/sass/sass
```

{{< blank_link link="https://gohugo.io/functions/css/sass/#dart-sass" text="Check full documentation" >}}

On Netlify, install it in the build command, see [Netlify](/docs/getting-started/hosting/netlify/#dart-sass).

## Node.js

{{< blank_link text="https://nodejs.org/" link="https://nodejs.org/" >}}

{{< alert text="Minimum version 24.5, or 22.20 on Node 22" state="warning" >}}

Hugo runs the PostCSS pipeline of the styling modules with Node. Since Hugo 0.161, Node runs with the permission model, and older releases crash or hang the build.

On Netlify, set the version in `netlify.toml`:

```toml
[build.environment]
  NODE_VERSION = "24"
```
