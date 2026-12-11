---
title: Netlify
description: The most compatible and easy-to-use hosting with Hugolify.
large: true
weight: 1
image:
  src: https://res.cloudinary.com/uncinq/image/upload/v1758128557/logo-netlify_r7ywd6.svg
---

## Available

- Form: Netlify form
- [Auth: Netlify identify](/docs/getting-started/auth/netlify/)
- [Auth: Sveltia CMS Additions](/docs/getting-started/auth/sveltia-cms-additions/)

## Dart Sass

With [hugolify-theme-bootstrap](/docs/customization/design/bootstrap/setup/) and Hugo 0.170 or later, Netlify has to install [Dart Sass](/docs/getting-started/prerequisites/#dart-sass) before it runs Hugo.

{{< alert text="`netlify.toml`" state="light" >}}

```toml
[build]
  publish = "public"
  command = """\
  curl -sfLO "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" && \
  tar -C "${HOME}/.local" -xf "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" && \
  rm "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" && \
  export PATH="${HOME}/.local/dart-sass:${PATH}" && \
  yarn build
  """

[build.environment]
  DART_SASS_VERSION = "1.109.0"
  HUGO_VERSION = "0.172.0"
```

{{< alert text="A context command, as `[context.deploy-preview]` or `[context.branch-deploy]`, replaces the one of `[build]`: start it with the same Dart Sass lines, or its build stops on `Dart Sass not found`." state="warning" >}}

## Documentation

A complete documentation of how to host is available on Hugo website.

{{< button url="https://gohugo.io/host-and-deploy/host-on-netlify/" text="See documentation" blank=true >}}

## Website

Learn more about the host and sign up.

{{< button url="https://www.netlify.com/" text="www.netlify.com" blank=true >}}
