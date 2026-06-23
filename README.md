# loc — interactive globe locale picker

A single-file, self-contained **globe to pick where you are** — and adapt your
app's **language and timezone** to it. Spin it, drag it, zoom with the wheel,
**click a country** or search a postal code / city / country; the picker flies
to it and emits the detected locale. The whole UI re-localizes live.

Built for [**calcat**](https://calcat.app) and released as open source — because
it's client-side anyway, and it's genuinely reusable.

**Live demo:** https://calcatapp.github.io/loc/

## Features

- Real orthographic globe (continents, borders, graticule) via **d3-geo** — correct hemisphere clipping, no fake projection hacks.
- Drag to rotate (with inertia), **wheel to zoom**, drag sensitivity scales with zoom.
- **Click a country** → flies and zooms to it, stays put, highlighted.
- Search **postal code / city / country** (Open-Meteo + Nominatim, no API key).
- Detects **language + timezone**; the demo's whole UI (incl. a sign-in panel) re-localizes live across ~10 languages.
- No build step, no framework. One `index.html` + a self-hosted Inter font.

## Use it

Drop `index.html` (and `fonts/`) on any static host. On a successful pick it:

- sets `localStorage.calcat_locale` and a `calcat_locale` cookie,
- emits a `calcat:locale` **CustomEvent** and a `postMessage` (for iframe embeds):

```js
window.addEventListener('calcat:locale', e => {
  // { lat, lon, country, timezone, language, label }
  console.log(e.detail);
});
```

## Stack

Vanilla JS + [d3-geo](https://github.com/d3/d3-geo) + [topojson-client](https://github.com/topojson/topojson-client) + [world-atlas](https://github.com/topojson/world-atlas) (loaded from jsDelivr). Font: [Inter](https://rsms.me/inter/) (self-hosted).

## License

[MIT](LICENSE) — free for commercial use. © 2026 calcat.
