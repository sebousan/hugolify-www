---
title: Map
description: Displays an openstreetmap with markers.
icon: map-pin
---
## Example

### Usage

```go-html-template
{{ $markers := slice
  (dict "coordinates" (slice 44.8378 -0.5792) "title" "Bordeaux")
  (dict "coordinates" (slice 44.6586 -1.1689))
}}
{{ partial "commons/map.html" (dict "location" (jsonify $markers)) }}
```

`location` is a string, the markers as JSON: build them as a slice, then `jsonify` it, as the [Map block](/docs/blocks/map/) and the places do. The [map shortcode](/docs/shortcodes/map/) passes the JSON typed in the Markdown.

### HTML rendered

```html
<div class="map js-map"
  data-markers="[{&#34;coordinates&#34;:[44.8378,-0.5792],&#34;title&#34;:&#34;Bordeaux&#34;},{&#34;coordinates&#34;:[44.6586,-1.1689]}]"
  data-zoom="15"></div>
```

## Datas

```yml
location: "" # string, the markers as JSON: [{"coordinates":[lat, lng], "title":"…"}]
zoom: 15 # int (optional), with a single marker; default 15, 16 with marker_hidden
marker_hidden: false # boolean (optional), the map centres on the first marker and shows none
```

Each marker takes its `coordinates`, the latitude then the longitude, and an optional `title`, the HTML of its popup. With several markers, the map fits them all and ignores `zoom`. A `tile` param of the site adds `data-tile`.

## Styling availability

| Module | Availability | Files |
| --- | --- | --- |
| [hugolify-theme-bootstrap](/docs/customization/design/bootstrap/) | {{< badge text="Available" state="success" >}} | {{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap/blob/main/assets/sass/components/_map.sass" text="SASS" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap/blob/main/assets/js/features/map.js" text="JS" >}} |
| [hugolify-theme-design-system](/docs/customization/design/design-system/) | {{< badge text="Available" state="success" >}} | {{< blank_link link="https://github.com/uncinq/css-components/blob/main/css/components/map.css" text="CSS (Socle)" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-design-system/blob/main/assets/css/vendors/leaflet.css" text="Leaflet CSS" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-design-system/blob/main/assets/js/features/map.js" text="JS" >}} |

## Related links

- [Enable / Disable javascript](/docs/customization/design/bootstrap/javascript/#map-leaflet)
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_partials/commons/map.html" text="Map commons file (hugolify-theme)" >}}
