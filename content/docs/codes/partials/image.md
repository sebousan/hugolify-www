---
title: Image
description: Displays a responsive image with srcset, type, retina, lazy loading…
icon: image
---
## Example

### Usage

```go-html-template
{{ $args := (dict
        "src" $src_image
        "alt" $alt_text
        "desktop" $desktop_size
        "mobile" $mobile_size
        ) }}
{{ partial "commons/image" $args }}
```

### HTML rendered

A lazy image, in responsive mode:

```html
<picture>
  <img src="" srcset=" 320w,  640w,  960w" sizes="auto" alt="" width="" height="" loading="lazy" decoding="async" />
</picture>
```

An eager image or one with a distinct mobile source, in default mode:

```html
<picture>
  <source srcset="" type="image/webp" media="(min-width: 577px)" />
  <source srcset="" type="image/webp" media="(max-width: 576px)" />
  <source srcset=",  2x,  3x" type="image/jpg" media="(max-width: 576px)" />
  <img src="" alt="" width="" height="" fetchpriority="high" />
</picture>
```

## Datas

```yml
src: "" // Image’s URL, required
src_mobile: "" // Another image for mobile (art direction)
alt: "" // Alternative text for a11y
desktop: "" // width x height of desktop image, required
mobile: "" // width x height of mobile image
crop: "" // Crop anchor, e.g. "center", "smart_faces" on Uploadcare, "g_auto:face" on Cloudinary
lazy: true // set false if above the fold, default true
sizes: "" // sizes attribute, e.g. "100vw, 50vw, 33vw" per breakpoint, turns the responsive mode on
widths: "" // srcset widths, e.g. "400, 800, 1200", turns the responsive mode on
class: "" // class to <img>
```

## Modes

Each provider has two ways of serving an image, picked by the partial:

- **Responsive**: one `srcset` of widths with `sizes`, the browser picks the file for the rendered width and the screen density. Used when `sizes` or `widths` is given, and by default for a lazy image.
- **Default**: fixed sizes from `desktop` and `mobile`, retina as 2x and 3x variants, the mobile one served under 576 pixels. Used for an eager image (`lazy: false`, e.g. the hero), a distinct mobile source (`src_mobile`), or a small image whose width is below `image.responsive_min_width` (320 by default).

An SVG is served as it is, with its dimensions, in both modes.

## Available for

The provider is told by the URL of the image:

- {{< blank_link link="https://gohugo.io/content-management/image-processing/" text="Hugo image processing" >}}, for the images of the repository
- {{< blank_link link="https://cloudinary.com/" text="Cloudinary" >}}
- {{< blank_link link="https://uploadcare.com/" text="Uploadcare" >}}
- {{< blank_link link="https://unsplash.com/" text="Unsplash" >}}, for the stock photos inserted by Sveltia CMS, resized on the fly by {{< blank_link link="https://docs.imgix.com/apis/rendering" text="Imgix" >}}
- {{< blank_link link="https://picsum.photos/" text="Lorem Picsum" >}}, for the stock photos inserted by Sveltia CMS, sized through their URL and always cropped around the center
- {{< blank_link link="https://developers.cloudflare.com/images/optimization/transformations/" text="Cloudflare" >}}, for the images of a zone where Cloudflare transforms images by URL, such as the custom domain of an R2 bucket, resized on the fly
- Any other image URL, such as a bucket without an image service or an image inserted by its URL: Hugo downloads it at build time and processes it as an image of the repository, see [Remote images](#remote-images)

{{< button url="/docs/admin/cms/sveltia-cms/#stock-photos" text="See stock photos in Sveltia CMS" >}}

### Cloudflare

{{< badge text="New in v2" state="success" >}}

Declare the zones whose images Cloudflare transforms, by their public URL:

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yml
image:
  cloudflare: [https://media.example.com]
```

Turn the transformations on for that zone in the Cloudflare dashboard (*Images*, *Transformations*). Every size is then requested as `/cdn-cgi/image/width=…,format=auto/…`, the format negotiated per browser, and Cloudflare serves the source itself when a transformation fails. An SVG is served as it is, without its dimensions. An image of a host left out of the list is read as an image of the repository.

{{< button url="/docs/admin/setup/#bucket" text="See buckets in the CMS" >}}

### Remote images

{{< badge text="New in v2" state="success" >}}

An image URL no provider above reads is downloaded once by Hugo, then resized like an image of the repository, WebP and AVIF included. The site serves its own copies, published under `/images/remote/`; nothing is added to the repository.

- Hugo keeps the downloads in its cache, which Netlify keeps between builds: each image is fetched once.
- That cache never expires by default. An image replaced at the same URL keeps its old copy until the cache is cleared, or until it expires after the `maxAge` set in the site configuration (`caches.getresource.maxAge`, e.g. `24h`).
- An SVG is served from its URL, and so is an image Hugo cannot download or process (a missing file, an unknown format), with a warning whose ID, `image-getremote`, can go in `ignoreLogs`.

For many images, a service that resizes them on the fly, such as Cloudflare above, keeps the builds short.

## Related link

- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_partials/commons/image.html" text="Commons file (hugolify-theme)" >}}
  - {{< blank_link link="https://github.com/Hugolify/hugolify-theme/tree/main/layouts/_partials/commons/image/responsive" text="Responsive mode, a file per provider (hugolify-theme)" >}}
  - {{< blank_link link="https://github.com/Hugolify/hugolify-theme/tree/main/layouts/_partials/commons/image/default" text="Default mode, a file per provider (hugolify-theme)" >}}
