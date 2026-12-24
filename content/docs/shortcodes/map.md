---
title: Map
description: Displays a map with one or multiples markers in your body markdown.
icon: map-pin
---

## Example

### Markdown usage

```go-html-template
{{</* map markers=`[{"coordinates":[44.8378,-0.5792],"title":"Bordeaux"},{"coordinates":[44.6586,-1.1689],"title":"Arcachon"},{"coordinates":[44.8943,-0.1557],"title":"Saint-Émilion"}]` */>}}
```

Write the markers between backticks: the JSON holds double quotes of its own.

### HTML rendered

```html
<div class="map js-map"
  data-markers="[{&#34;coordinates&#34;:[44.8378,-0.5792],&#34;title&#34;:&#34;Bordeaux&#34;},{&#34;coordinates&#34;:[44.6586,-1.1689],&#34;title&#34;:&#34;Arcachon&#34;},{&#34;coordinates&#34;:[44.8943,-0.1557],&#34;title&#34;:&#34;Saint-Émilion&#34;}]"
  data-zoom="15"></div>
```

The script of the styling module turns it into a {{< blank_link link="https://leafletjs.com/" text="Leaflet" >}} map once it scrolls into view. It needs `map: true` in the params of the site, the default: see the JavaScript of [hugolify-theme-bootstrap](/docs/customization/design/bootstrap/javascript/#map-leaflet) or [hugolify-theme-design-system](/docs/customization/design/design-system/javascript/#features). A `tile` param of the site adds `data-tile`, see [Map tiles](/docs/customization/design/design-system/javascript/#map-tiles).

### Visual renderer

{{< map markers=`[{"coordinates":[44.8378,-0.5792],"title":"Bordeaux"},{"coordinates":[44.6586,-1.1689],"title":"Arcachon"},{"coordinates":[44.8943,-0.1557],"title":"Saint-Émilion"}]` >}}

## Datas

```yaml
markers: "" # string, a JSON array of markers: [{"coordinates":[lat, lng], "title":"…"}]
zoom: 15 # number [1…20], with a single marker (default 15, 16 with marker_hidden)
marker_hidden: false # boolean
```

- `coordinates`: the latitude, then the longitude, in decimal degrees.
- `title`: optional, the popup that opens on a click on the marker. It is HTML, such as `<strong>Bordeaux</strong><br>Place de la Bourse`.
- `zoom`: with several markers, the map fits them all and ignores it.
- `marker_hidden`: the map centres on the first marker, at `zoom`, and draws no marker.

### Markers without brackets

Before **hugolify-theme v2.86.0**, `markers` took the objects without the brackets of the array, `{…},{…}`, as the admin asked for them before **v2.0.0-65**. The theme still reads them, and puts them back in an array:

```go-html-template
{{</* map markers=`{"coordinates":[44.8378,-0.5792]},{"coordinates":[44.6586,-1.1689]}` */>}}
```

## CMS availability

| CMS | Hugolify Admin v2 |
| --- | --- |
| [CloudCannon](/docs/admin/cms/cloudcannon/) | {{< badge text="Available" state="success" >}} |
| [Decap CMS](/docs/admin/cms/decap-cms/) | {{< badge text="Available" state="success" >}} |
| [Netlify CMS](/docs/admin/cms/netlify-cms/) | {{< badge text="Available" state="success" >}} |
| [Pages CMS](/docs/admin/cms/pages-cms/) | {{< badge text="Available" state="success" >}} |
| [Static CMS](/docs/admin/cms/static-cms/) | {{< badge text="Not available" state="danger" >}} |
| [Sveltia CMS](/docs/admin/cms/sveltia-cms/) | {{< badge text="Available" state="success" >}} |
| [Tina CMS](/docs/admin/cms/tina-cms/) | {{< badge text="Not available" state="danger" >}} |

The CMS asks for the markers, the zoom and whether to hide the markers, and writes the markers between backticks. The zoom field is left empty for the default of the theme. Pages CMS inserts the shortcode as a [snippet](/docs/admin/cms/pages-cms/#shortcodes), `markers=` followed by two backticks: paste the JSON between them.

The first v2 releases of hugolify-admin asked for the markers only. Decap, Netlify and Sveltia CMS write a shortcode back with the fields they know, so a `zoom` or `marker_hidden` added by hand was lost at the next save from the rich text editor. Pages CMS inserted `markers=""`, which breaks the build once the JSON is pasted.

## Styling availability

| Module | Availability | Files |
| --- | --- | --- |
| [hugolify-theme-bootstrap](/docs/customization/design/bootstrap/) | {{< badge text="Available" state="success" >}} | {{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap/blob/main/assets/sass/components/_map.sass" text="SASS" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-bootstrap/blob/main/assets/js/features/map.js" text="JS" >}} |
| [hugolify-theme-design-system](/docs/customization/design/design-system/) | {{< badge text="Available" state="success" >}} | {{< blank_link link="https://github.com/uncinq/css-components/blob/main/css/components/map.css" text="CSS (Socle)" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-design-system/blob/main/assets/css/vendors/leaflet.css" text="Leaflet CSS" >}}, {{< blank_link link="https://github.com/Hugolify/hugolify-theme-design-system/blob/main/assets/js/features/map.js" text="JS" >}} |

## Related links

- [Map block](/docs/blocks/map/)
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_shortcodes/map.html" text="Shortcode file (hugolify-theme)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-theme/blob/main/layouts/_partials/commons/map.html" text="Map partial (hugolify-theme)" >}}
- {{< blank_link link="https://github.com/Hugolify/hugolify-admin/blob/v2/layouts/_partials/admin/shortcodes/fields/map.html" text="Shortcode fields file (hugolify-admin)" >}}
