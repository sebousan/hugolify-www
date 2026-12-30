---
title: Markdown render hooks
description: Add anchors to the Markdown headings and open the external links in a new tab with the hugolify-theme-render-hook module
icon: hash
---

{{< alert-block title="hugolify-theme-render-hook" state="info" >}}
A {{< blank_link link="https://gohugo.io/render-hooks/introduction/" text="render hook" >}} changes the HTML that Hugo writes for a Markdown element. Those of Hugolify are in a module of their own, **hugolify-theme-render-hook**.

The module is opt-in, and importing it changes nothing in your existing pages: you then enable what you need.
{{< /alert-block >}}

{{< blank_link link="https://github.com/Hugolify/hugolify-theme-render-hook" text="hugolify-theme-render-hook on GitHub" >}}

## Install

Import the module **before** the design system:

{{< alert text="`/config/_default/module.yaml`" state="light" >}}

```yaml
imports:
  # …
  - path: github.com/hugolify/hugolify-theme-render-hook
  - path: github.com/hugolify/hugolify-theme/v2
  - path: github.com/hugolify/hugolify-theme-icons # optional, for the icons
  - path: github.com/hugolify/hugolify-theme-design-system
```

{{< alert-block title="Order of the modules" state="warning" >}}
The design system holds an empty `modules/render-hook.css` file, for the sites without this module. Hugo keeps the file of the first module of the list: imported after the design system, the module has no style.
{{< /alert-block >}}

The styles need hugolify-theme-design-system v1.55.0 or later. The module has none for hugolify-theme-bootstrap: the HTML is the same, its look is yours to write.

## Heading anchors

Each heading written in Markdown becomes a link to itself, so that a reader can copy the address of a section. A `#` shows after the text on hover and on keyboard focus:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
headings:
  anchor: true # default: false
```

```md
## Getting started
```

```html
<h2 id="getting-started" class="anchor-heading anchor-heading-2">
  <a href="#getting-started" class="anchor-heading-link">Getting started</a>
</h2>
```

A heading that already contains a link is left as it is, as a link cannot hold another one.

### Attributes

Attributes go between braces, at the end of the heading:

| Attribute | Description |
| --- | --- |
| `{#my-id}` | Replaces the generated `id`. The anchor and the table of contents follow |
| `{icon="rocket"}` | Shows an [icon](/docs/customization/icons/) before the text, hidden from screen readers. Needs hugolify-theme-icons, ignored without it |
| `{class="my-class"}` | Adds a class to the heading |

They can be combined:

```md
## Getting started {#start icon="rocket"}
```

The icon does not depend on `headings.anchor`: it also shows with the anchors disabled.

### Change the look

The look of the anchors comes from a few tokens:

| Token | Default | Description |
| --- | --- | --- |
| `--anchor-heading-marker` | `"#"` | Text shown on hover |
| `--anchor-heading-marker-margin-inline-start` | `0.25em` | Space before the marker |
| `--anchor-heading-marker-opacity` | `var(--opacity-subtle)` | Opacity of the marker once shown |
| `--anchor-heading-marker-transition-duration` | `var(--duration-fast)` | Duration of the transition |
| `--anchor-heading-marker-transition-easing` | `var(--easing)` | Easing of the transition |
| `--anchor-heading-icon-size` | `1em` | Size of the icon, relative to the heading |
| `--anchor-heading-icon-margin-inline-end` | `0.4em` | Space after the icon |

{{< alert text="`/assets/css/tokens/site.css`" state="light" >}}

```css
@layer tokens {
  :root {
    --anchor-heading-marker: "¶";
  }
}
```

## Links

Needs hugolify-theme-render-hook v1.1.0 or later.

### External links

The external links written in Markdown open in a new tab, with the same HTML as the [blank_link](/docs/shortcodes/blank_link/) shortcode:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
links:
  external:
    enable: true # default: false
    domains: # optional, other domains to treat as internal
      - www.example.com
```

```md
Built with [Hugo](https://gohugo.io).
```

```html
<a href="https://gohugo.io" title="« Hugo » - external link" target="_blank" rel="noreferrer noopener">Hugo</a>
```

The `title` is translated in the language of the page. To write your own, add it after the address: `[Hugo](https://gohugo.io "The Hugo website")`.

The links to your own site do not change, even with a full address. List in `domains` the other addresses of the site, each subdomain included.

### Email and phone links

An [icon](/docs/customization/icons/) can follow the text of the `mailto:` and `tel:` links. It needs hugolify-theme-icons, and does not depend on `links.external.enable`:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
links:
  mailto:
    icon: mail # default: false
  tel:
    icon: phone # default: false
```

```md
Write to [our team](mailto:hello@example.com) or call [+33 1 23 45 67 89](tel:+33123456789).
```

Two tokens set its look:

| Token | Default | Description |
| --- | --- | --- |
| `--link-icon-size` | `0.9em` | Size of the icon, relative to the text |
| `--link-icon-margin-inline-start` | `0.25em` | Space before the icon |

## Your own render hook

A file of your site replaces the one of the module: `/layouts/_markup/render-heading.html` for the headings, `/layouts/_markup/render-link.html` for the links.

{{< blank_link link="https://gohugo.io/render-hooks/introduction/" text="See render hooks in Hugo documentation" >}}
