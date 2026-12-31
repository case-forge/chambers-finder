# Chambers Finder

Barristers' chambers near any family court in England and Wales. Use it at [caseforge.uk/chambers-finder](https://caseforge.uk/chambers-finder/). This repository is the tool on its own: a static web page that finds the courts and chambers nearest a postcode, and its two data files.

Chambers Finder covers England and Wales only. A postcode in Scotland, Northern Ireland, Jersey, Guernsey or the Isle of Man gets a note saying so. Everything runs on the device: the page fetches its own files and nothing is sent anywhere. More tools are at [caseforge.uk](https://caseforge.uk/).

## What is in the repository

| Path | What it is |
| --- | --- |
| `layouts/`, `content/`, `hugo.toml` | The Hugo site: one page, a not found page and the header and footer partials |
| `assets/finder/` | The page's styles, scripts (`app.js`, `finder-core.js`) and the postcode table |
| `static/` | The court and chambers data (`finder-data.json`), the web app manifest, images, the shared browser scripts and styles, and `_headers` |
| `scripts/` | The offline worker build, the postcode table builder and the offline tool list |
| `tests/` | The tests: `npm test` |
| `DATA-LICENCE.md`, `NOTICE`, `LICENSE`, `THIRD-PARTY-LICENSES/` | The licences, see below |

## Running the site

You need Node 22 or later and Hugo 0.165.0 or later (the extended edition).

```sh
npm ci            # installs the QR code library, which Hugo publishes from node_modules
npm run build     # hugo, then the offline service worker; the site is in public/
npm run serve     # hugo server for local work (no service worker is registered)
npm test
```

Set `baseURL` in `hugo.toml` to the address the site is served from, at the root of a host (for example `https://finder.example/`). The offline worker is `/sw.js` with scope `/`, so a site under a path needs `scripts/offline-tools.mjs` changed to match.

`static/_headers` holds the security and cache headers, in Cloudflare Pages format. On any other host, set the same headers in its own format.

## Updating the data

`static/finder-data.json` holds the courts and the chambers, with `schemaVersion`, `updatedOn`, `defaultTravelMiles`, `travelRadiusOptions` and `focusArea`. When editing by hand:

- Keep each `id` stable. It is the localStorage key for a person's stars and notes, so renaming one loses their saved data.
- Use decimal `lat` and `lon`. A postcode's own point from the ONS Postcode Directory is a reliable source.
- Keep `travelRadiusOptions` at 50 or below, since the radius chips stop there.
- Update `updatedOn` after a change, then run `npm test`.

The postcode table is rebuilt with `scripts/build-postcode-districts.mjs`; its header has the download links and options. Once a year is enough. Run `npm test` afterwards.

## Offline

The tool works with the network off after one visit. `npm run build` writes the offline worker from the built files, so browsers pick up any change. Court and chambers data comes from the network first, and from the last copy when there is no connection. To switch offline mode off for everyone, set `enabled = false` under `[params.offline]` in `hugo.toml` and deploy.

## Changes

See [Releases](https://github.com/case-forge/chambers-finder/releases). The last one with the command line tool is v1.2.0.

## Licences

- **Code:** Mozilla Public License 2.0 (`LICENSE`).
- **Chambers directory data** (the chambers, branches and contact details in `static/finder-data.json`): Creative Commons Attribution 4.0 (CC BY 4.0). Suggested credit: "Chambers directory by CaseForge (caseforge.uk), CC BY 4.0".
- **Court list:** based in part on the GOV.UK Find a Court or Tribunal service, which contains public sector information licensed under the Open Government Licence v3.0.
- **Map outline:** Office for National Statistics licensed under the Open Government Licence v3.0. Contains OS data &copy; Crown copyright and database right 2024. The shape is `assets/finder/data/england-wales.json`.
- **Postcode data:** Office for National Statistics licensed under the Open Government Licence v3.0. Contains OS data &copy; Crown copyright and database right 2026. Contains Royal Mail data &copy; Royal Mail copyright and database right 2026.

`DATA-LICENCE.md` has the data licence in full, `NOTICE` lists every third party component the repository ships, and `THIRD-PARTY-LICENSES/` holds the full text of each component's licence. The attribution is also shown on the page itself, under "Data sources".

## Source

This repository is refreshed as a whole with each release, so a pull request here is applied by hand rather than merged.
