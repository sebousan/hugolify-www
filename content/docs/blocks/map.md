---
title: Map
description: Displays a simple map with one marker.
icon: map-pin
seo:
  title: Block Map
---

{{< badge text="GDPR compliant" state="success" >}}

## Frontmatter

```yml
blocks:
  - type: map
    heading: {} # (optional)
      surtitle: '' # string (optional)
      title: '' # string (optional)
      text: '' # markdown (optional)
    show_places: false # boolean (optional *)
    markers: [] # list, one marker per entry (optional *)
      - title: '' # string (optional)
        text: '' # markdown (optional)
        cta: {} # (optional)
        location: {} # GeoJSON point, or coordinates
    location: {} # GeoJSON point, from the CMS map widget (optional *)
    coordinates: {} # (optional *)
      lat: '' # float
      lng: '' # float
    zoom: 15 # [1…20], with a single marker (optional, default 15, 16 with marker_hidden)
    marker_hidden: false # boolean, centres the map on the first marker and shows none (optional)
    ui: {} # (optional)
      theme: '' # [accent, black, dark, highlight, light, neutral, white] (optional)
      grid: '' # [xsmall, small, medium, large, container, full] (optional)
      offset: '' # [start, center, end] (optional)
      align: '' # [start, center, end] (optional)
```

\* Pick one: `show_places` (one marker per page of your places section), `markers` (a list typed in the block), or the pin of the block, `location` (the CMS map widget) or `coordinates` (an object with `lat` and `lng`). `show_places` wins over the others, and `markers` over the pin of the block.

The CMS leaves the zoom empty: the theme then takes 15, or 16 with `marker_hidden`. Blocks saved by earlier versions of hugolify-admin keep the `zoom: 13` the CMS filled in. With several markers, the map fits them all and ignores the zoom.

See [Common keys](/docs/blocks/overview/#common-keys) for `heading`, `footing` and the full `ui` reference.

{{< button url="https://demo.hugolify.io/blocks/map/" text="Demo visual renderer" blank="true" >}}

### Markers

Since {{< badge text="hugolify-theme v2.86.0" state="info" >}}

Each entry of `markers` takes its position as the block does, `location` or `coordinates`. Its `title`, `text` and `cta`, all optional, fill the popup that opens on a click on its marker. An entry without a position is left out:

{{< alert text="`/content/_index.md`" state="light" >}}

```yml
blocks:
  - type: map
    markers:
      - title: Bordeaux
        text: 12 rue Sainte-Catherine
        cta:
          text: Directions
          url: https://www.openstreetmap.org/directions?to=44.8378,-0.5792
          link: true
        coordinates:
          lat: 44.8378
          lng: -0.5792
      - coordinates:
          lat: 44.6586
          lng: -1.1689
```

The CMS offers the list as *Markers*, below the position of the block. Each marker gets the same position field as the block, the map picker or `coordinates`, and starts at the default position of the map. With `show_places`, each place fills the popup of its marker with its title, its address and a link to its page.

## Files

| Module | Files |
| --- | --- |
| hugolify-theme | {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_partials/blocks/templates/map.html" text="Template" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme/tree/main/layouts/_partials/blocks/templates/map" text="Sub-templates" >}} |
| hugolify-admin | {{< blank_link link="https://github.com/Hugolify/hugolify-admin/blob/v2/layouts/_partials/admin/blocks/types/map.yml" text="Block type" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-admin/blob/v2/layouts/_partials/admin/blocks/fields/map.html" text="Fields" >}} |
| hugolify-example-blocks | {{< blank_link link="https://github.com/Hugolify/hugolify-example-blocks/blob/main/content/docs/map.md" text="Demo content" >}} |

## Styling availability

| Module | Availability | Files |
| --- | --- | --- |
| [hugolify-theme-bootstrap](/docs/customization/design/bootstrap/) | {{< badge text="Available" state="success" >}} | {{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap/blob/main/assets/sass/components/blocks/_map.sass" text="SASS" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap/blob/main/assets/js/features/map.js" text="JS" >}} |
| [hugolify-theme-design-system](/docs/customization/design/design-system/) | {{< badge text="Available" state="success" >}} | {{< blank_link link="https://github.com/Hugolify/hugolify-theme-design-system/blob/main/assets/css/components/blocks/block-map.css" text="CSS" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-design-system/blob/main/assets/js/features/map.js" text="JS" >}} |

## Related links

- [Enable / Disable javascript](/docs/customization/design/bootstrap/javascript/#map-leaflet)
- {{< blank_link link="https://www.openstreetmap.org/" text="Open street map" >}}
- {{< blank_link link="https://leafletjs.com/" text="leafletjs documentation" >}}

## CMS availability

| CMS | Hugolify Admin v2 |
| --- | --- |
| [CloudCannon](/docs/admin/cms/cloudcannon/) | {{< badge text="Without the map widget" state="warning" >}} |
| [Decap CMS](/docs/admin/cms/decap-cms/) | {{< badge text="Available" state="success" >}} |
| [Netlify CMS](/docs/admin/cms/netlify-cms/) | {{< badge text="Available" state="success" >}} |
| [Pages CMS](/docs/admin/cms/pages-cms/) | {{< badge text="Without the map widget" state="warning" >}} |
| [Static CMS](/docs/admin/cms/static-cms/) | {{< badge text="Available" state="success" >}} |
| [Sveltia CMS](/docs/admin/cms/sveltia-cms/) | {{< badge text="Available" state="success" >}} |
| [Tina CMS](/docs/admin/cms/tina-cms/) | {{< badge text="Without the map widget" state="warning" >}} |

{{< alert-block state="warning" >}}
CloudCannon, Pages CMS and Tina CMS have no map widget, so the admin gives them a `coordinates` object with `lat` and `lng` fields instead of the `location` picker. The block itself works the same.
{{< /alert-block >}}

Every CMS offers `markers` as *Markers* and `marker_hidden` as *Hide the markers*. The first v2 releases of hugolify-admin left both out.
