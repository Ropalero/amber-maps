# Amber Pilot – offline maps · offline mapy

Map packages for the free **Amber Pilot** app (VFR Amber, [vfr.amber.sk](https://vfr.amber.sk)).
The app downloads them itself: **Settings → Offline maps**. Nothing here needs to be downloaded by hand.

Balíky máp pre bezplatnú aplikáciu **Amber Pilot**. Aplikácia si ich stiahne sama: **Nastavenia → Offline mapy**.

| Package | Content |
|---|---|
| `skcz` | Slovakia + Czechia: 3D terrain (zoom 0–11), openAIP airspace chart (zoom 5–11) |
| `sk` | Slovakia: the same, smaller |
| `pltatry` | Poland – Tatras and Lesser Poland (Kraków, Zakopane, Nowy Sącz): the same |
| `eu` | Europe overview: vector map zoom 0–10, terrain zoom 0–8; deeper zooms come from the detailed packages or online |

`maps.json` lists the current packages (version, size, sha256). Each package is a SQLite file (`tiles(k, d)`, `metadata(name, value)`).

## Sources and licences · Zdroje a licencie

- **Terrain:** [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (Open Data; Mapzen, SRTM, EU-DEM, …, see the [attribution list](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)).
- **Airspaces, airfields, reporting points:** [openAIP](https://www.openaip.net), **CC BY-NC 4.0** – non-commercial use only, with attribution.
- **Built-up areas:** © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL.

OpenStreetMap, OpenTopoMap and EOX satellite tiles are **not** packaged here; the app only caches what the pilot has viewed.
Free, non-commercial, for flight simulation only – not for real navigation.
