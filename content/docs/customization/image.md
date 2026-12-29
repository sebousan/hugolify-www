---
title: Image
description: Logo, retina, dimensions…
icon: file-image
---

## Logo

{{< alert text="`/config/default/params.yaml`" state="light" >}}

```yml
logo:
  header: '/assets/images/logo.svg'
  footer: '/assets/images/logo-footer.svg' # default: /assets/images/logo.svg
```

## Markdown images

{{< badge text="New in v2" state="success" >}}

An image written in Markdown, `![Alt text](/images/uploads/photo.jpg "Title")`, goes through the same processing as the [figure shortcode](/docs/shortcodes/figure/): a `<picture>` offering AVIF, WebP and the original format at several widths, with its size and lazy loading. This applies to an image of `assets/`, where the admin uploads, to a remote image and to the URL of an image provider such as Cloudinary or Uploadcare. An SVG keeps its file and gets its size.

Within a paragraph, the title becomes the `title` attribute of the image. An image alone on its line becomes a `<figure>`, with its title as the legend, once the site stops wrapping such images in a paragraph:

{{< alert text="`/config/_default/hugo.yaml`" state="light" >}}

```yml
markup:
  goldmark:
    parser:
      wrapStandAloneImageWithinParagraph: false
      attribute:
        block: true # optional: attributes on the line after the image
```

The theme cannot set this option for the site: Hugo does not merge the `markup` settings of a module. For a credit, use the figure shortcode, as Markdown has no syntax for it.

### Attributes

With `attribute.block`, attributes on the line after an image alone on its line apply to it:

```md
![Alt text](/images/uploads/photo.jpg "Title")
{.wide width=300 loading=eager}
```

- The class goes on the `<figure>`, every other attribute on the image.
- `width` or `height` alone, in pixels: the theme computes the other from the ratio of the image, so the browser still reserves its room. Whether the image shows at that width depends on the styling: Bootstrap keeps it (`max-width: 100%`), the design system stretches the image of a figure to the figure (`width: 100%`).
- `loading=eager` loads the image at once, with `fetchpriority="high"`, for an image at the top of the page. It gets the `image.desktop` and `image.mobile_full` sizes (see [Dimensions](#dimensions)), where a lazy image lets the browser pick the copy for the width it is displayed at.
- `sizes`, `decoding` and `fetchpriority` replace the theme's values.
- Any other attribute, such as `id` or `data-*`, is written as is. `src`, `alt` and `title` come from the Markdown.

## Retina

{{< alert text="`/config/default/params.yaml`" state="light" >}}

```yml
image:
  retina:
    desktop: false # default false, Set true to enable retina for desktop
```

## Dimensions

{{< alert text="`/config/default/params.yaml`" state="light" >}}

### Commons

```yml
hero:
  cover: '1600x400'
  cover_mobile: '360x400'
  desktop: '416x'
  mobile: '300x'
image:
  xlarge: '1600x'
  xsmall: '50x50'
  desktop: '856x'
  mobile: '300x'
  mobile_full: '360x'
  scrollsnap: '240x'
thumbnail:
  desktop: '414x177'
  mobile: '300x129'
  scrollsnap: '240x103'
navigation:
  desktop: '414x200'
  mobile: '300x150'
```

### Hero cover

{{< badge text="New in v2" state="success" >}}

The cover fills a box whose shape changes with the viewport: below 576px, the image gets its own crop, `mobile`, even without a dedicated mobile image. The home hero, taller with the design system (`--hero-home-height`), can have crops of its own.

```yml
hero:
  cover:
    desktop: '1600x400'
    mobile: '360x400'
    home: # optional
      desktop: '1600x800'
      mobile: '360x480'
```

### Sections

```yml
pages:
  thumbnail:
    desktop: '416x179'
    mobile: '300x129'
    scrollsnap: '240x103'
  image:
    desktop: '856x'
    mobile: '360x'
posts:
  …
```

### Blocks

```yml
blocks:
  editorial:
    desktop: '636x'
    mobile: '360x'
  gallery:
    mobile: '138x138'
  informations:
    image:
      ratio: .5196
```
