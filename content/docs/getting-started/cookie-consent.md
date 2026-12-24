---
title: Cookie banner
description: Enable a cookie banner
weight: 7
icon: cookie
---

## Setup

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
cookie_banner:
  enable: false # Enable Cookie banner
  cookieconsent:
    enable: false # Use CookieConsent
    analytics: false
    functionality: false
    marketing: false
    disablePageInteraction: false
    consentModal:
      layout: box
      position: bottom left
    preferencesModal:
      layout: box
      position: right
```

The `analytics` category loads Google Analytics and [Matomo](/docs/getting-started/analytics/#matomo) with `cookies: true`. The `marketing` category loads [Meta Pixel](/docs/getting-started/analytics/#meta-pixel). The other analytics services are cookieless and load without consent. See [Analytics](/docs/getting-started/analytics/).

## Styles

Since {{< badge text="hugolify-theme-bootstrap v1.42.2" state="success" >}} {{< badge text="hugolify-theme-design-system v1.54.0" state="success" >}}

The CookieConsent panels take the look of the site. Their CSS is compiled only with `cookie_banner.enable` and `cookieconsent.enable`.

With **hugolify-theme-bootstrap**, the panels take the Bootstrap variables of the site: the colours of the body or the modal, the radius, and the primary and secondary colours on the buttons and toggles. Since **v1.42.4**, also the font and the link colour of the body. **hugolify-theme v2.90.0** passes both params to Sass. Before, PurgeCSS removed this CSS: the script writes the panels after load, so they are never in `hugo_stats.json`.

With **hugolify-theme-design-system**, the panels take the tokens of the design system: the modal tokens for the panels, the button tokens on the primary buttons, the control buttons (like `.btn-close`) on the secondary ones and the close button, and the switch tokens on the toggles. A site that changes one of these tokens changes the panels too. The theme sets the `--cc-*` variables of CookieConsent on `#cc-main`: to change one, set it on `#cc-main` in the CSS of the site, as `:root` would lose. Since **hugolify-theme v2.91.0**, the CookieConsent stylesheet is loaded in the `libs` layer of the design system, so the CSS of the site overrides its rules without `!important`.

## Your own scripts

CookieConsent runs any script marked with a category once the visitor accepts it. Add them to the script partial, rendered at the end of `body`.

{{< alert text="`/layouts/_partials/footer/scripts.html`" state="light" >}}

```html
<script type="text/plain" data-category="marketing" data-service="Example">
  // Runs after consent to the marketing category
</script>

<script type="text/plain" data-category="marketing" data-service="Example" data-src="https://example.com/tag.js"></script>
```

- `data-category` is `analytics`, `functionality` or `marketing`. Enable the matching category under `cookieconsent`, so visitors see it in the preferences modal.
- `data-service` lists the script as a separate service in the preferences modal.
- `data-src` replaces `src` for an external script.

Unlike the [analytics services](/docs/getting-started/analytics/), these scripts are rendered in every build. Wrap them in `{{ if hugo.IsProduction }}` to keep local builds out.

## Documentation

A complete documentation of how to use CookieConsent.

{{< button url="https://playground.cookieconsent.orestbida.com/" text="See documentation" blank=true >}}
