# Montserrat — OpenStreetMap places and cities

The named places and the cities of **Montserrat** (MS), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 425 places in 1 part(s) of this repository
- 78 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **2 towns** and 76 smaller settlements, 78 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Brades | town | 16.7899 | -62.2099 |
| Salem | town | 16.7508 | -62.2199 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
