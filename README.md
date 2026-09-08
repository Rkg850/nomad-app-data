# nomad-app-data

Over-the-air (OTA) data patches for the Detourist app.

On launch the app fetches these JSON files from
`https://raw.githubusercontent.com/Rkg850/nomad-app-data/main/<file>.json` and layers them
**over** the data bundled in the app. Any file that is missing or fails to load falls back
**silently** to the bundled version, so the app always works offline.

## Files

| File | Overrides | Shape |
|------|-----------|-------|
| `attractions.json` | Things to see (per country + per city) | `{ ISO2: { main:[{n,d}], more:[{n,d}], cities:{ slug:{ name, main, more } } } }` |
| `food.json` | Food & drink (per country + per city) | `{ ISO2: { dishes:[{n,d}], veg, breakfast, drink, cities:{ slug:{ name, note, dishes } } } }` |

Other patch files the app also looks for (add them here when needed): `visa-overrides.json`,
`transport.json`, `health.json`, `customs.json`, `safetytips.json`, `entry-overrides.json`.

## How a patch is applied

Patches replace data **by whole country**: for a country present in a patch, the app uses the
patch entry instead of the bundled one. So each country entry here must be **complete** (its
country lists *and* its cities) or the bundled data for that country is shadowed. City slugs
are the city name, lowercased, accents stripped, text before the first comma.

## Keeping this in sync

These files are generated from the app's bundled source of truth, not edited by hand:

```
# in the Detourist repo
node scripts/gen-data-patches.js data-dist
# then copy data-dist/attractions.json and data-dist/food.json here and push
```

Editing a file here changes what installed apps show on their next launch, with no app release.
