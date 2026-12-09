# MBTA Geographic Map

A geographically accurate map of Boston's MBTA subway and Commuter Rail (Red, Mattapan, Orange, Blue, Green, Silver, and every Commuter Rail line) on a real street map, with address search that drops a pin and lists the nearest stations.

**Open it:** https://randerson.github.io/mbta-map/

Tip: add `#` and an address to the link to share a pinned location, e.g. `https://randerson.github.io/mbta-map/#Fenway Park`.

## Data sources (all free and open)
- Street map: [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles
- Address search: [Photon](https://photon.komoot.io) with [Nominatim](https://nominatim.org) fallback (OpenStreetMap data)
- Stations and line shapes: [MBTA V3 API](https://www.mbta.com/developers/v3-api)

Single static `index.html` using [Leaflet](https://leafletjs.com). No build step, no keys.
