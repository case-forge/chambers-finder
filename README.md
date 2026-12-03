# Chambers Finder

Barristers' chambers near any family court in England and Wales. Use it at [caseforge.uk/chambers-finder](https://caseforge.uk/chambers-finder/). This repository is the tool on its own: a static web page that finds the courts and chambers nearest a postcode, and its two data files.

Chambers Finder covers England and Wales only. A postcode in Scotland, Northern Ireland, Jersey, Guernsey or the Isle of Man gets a plain note saying so, never a guess. Everything runs on the device: the page fetches its own files and nothing is sent anywhere. More tools are at [caseforge.uk](https://caseforge.uk/).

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

### Headers

`static/_headers` is in Cloudflare Pages format and carries the security headers, one Content-Security-Policy for the page and the cache rules. Other hosts need the same rules written in their own format:

- **Content-Security-Policy:** `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; manifest-src 'self'; worker-src 'self'`, plus `frame-ancestors 'none'`, `form-action 'self'`, `base-uri 'self'`, `object-src 'none'` and `upgrade-insecure-requests`. The page has no inline script and no style attribute, so this holds without exceptions.
- **`/sw.js`, `/js/*`, `/css/*`, `/vendor/*`:** `Cache-Control: no-cache`. These have fixed names, so a long lifetime would keep an old copy after a deploy.
- **`/finder/*`:** `public, max-age=31536000, immutable`. These files carry a content hash in their names.
- **`/finder-data.json`:** `public, max-age=300, must-revalidate`. It is edited in place and fetched by a fixed name.

## Updating the data

`static/finder-data.json` holds the courts and the chambers, with `schemaVersion`, `updatedOn`, `defaultTravelMiles`, `travelRadiusOptions` and `focusArea`. When editing by hand:

- Keep each `id` stable. It is the localStorage key for a person's stars and notes, so renaming one loses their saved data.
- Use decimal `lat` and `lon`. A postcode's own point from the ONS Postcode Directory is a reliable source.
- Keep `travelRadiusOptions` at 50 or below, since the radius chips stop there.
- Update `updatedOn` after a change, then run `npm test`.

The postcode table is rebuilt with `scripts/build-postcode-districts.mjs`; its header has the download links and options. Rebuild when a new ONS Postcode Directory release matters (district boundaries change slowly, so yearly is plenty), then run `npm test`.

## Offline

The tool opens and works with the network switched off after one visit. `scripts/build-offline.mjs`, run after `hugo` (`npm run build` does both), writes `public/sw.js` from the built files: it follows everything the page loads, hashes every file, and lists them in the worker, so a changed file changes the worker and browsers install the new version. The court and chambers data is fetched from the network first and the last copy is used when there is no connection. To switch offline mode off everywhere, set `[params.offline] enabled = false` in `hugo.toml` and deploy: the next deploy ships a stand-in worker that removes the worker and its caches from every browser that had it.

## Changes since 1.0.0

Version 1.2.0 collects everything changed since the first public snapshot.

- **Map.** A map of the places in the list and where the search started, drawn from an outline of England and Wales that ships with the page: no tile server and no request to any other site. Pins are coloured by state (contacted, starred, hidden), courts are square, and places on one spot fan out when pressed.
- **Courts.** Each court links to its page on GOV.UK Find a Court or Tribunal. A postcode search has Show more for courts and for chambers beyond the radius.
- **Getting about.** A chambers or a court has a Back button and opens in a new tab on a middle click. Chambers and courts are listed A to Z from the front page.
- **Saved things.** Reset all and Clear contacted ask in the page before they clear. Two offices of one chambers in the same city keep their own Called record.
- **Postcodes.** A postcode that cannot be right is flagged as it is typed.
- **Look.** The typeface is Inter Tight, self-hosted in weights 400 and 600, with the new palette: an even cool dark ladder, and warm shadows on light. Buttons are rounded rectangles; badges and pills stay ovals.
- **Data.** Chambers and offices added and addresses corrected.
- **Errors.** When a postcode lookup, a data file, a save link or a QR code fails, the message now says what the browser reported, with the error code.
- **Removed.** The command line tool and its two JSON schemas. The last release that has them is v1.2.0.
- **Updates.** A new version applies itself when the page has only just opened or the tab is in the background; otherwise a Reload button is offered, and it works. The reload notice names the file that failed to load.

## Licences

- **Code:** Mozilla Public License 2.0 (`LICENSE`).
- **Chambers directory data** (the chambers, branches and contact details in `static/finder-data.json`): Creative Commons Attribution 4.0 (CC BY 4.0). Suggested credit: "Chambers directory by CaseForge (caseforge.uk), CC BY 4.0".
- **Court list:** based in part on the GOV.UK Find a Court or Tribunal service, which contains public sector information licensed under the Open Government Licence v3.0.
- **Map outline:** Office for National Statistics licensed under the Open Government Licence v3.0. Contains OS data &copy; Crown copyright and database right 2024. The shape is `assets/finder/data/england-wales.json`.
- **Postcode data:** Office for National Statistics licensed under the Open Government Licence v3.0. Contains OS data &copy; Crown copyright and database right 2026. Contains Royal Mail data &copy; Royal Mail copyright and database right 2026.

`DATA-LICENCE.md` has the data licence in full, `NOTICE` lists every third party component the repository ships, and `THIRD-PARTY-LICENSES/` holds the full text of each component's licence. The attribution is also shown on the page itself, under "Data sources".

## Source

This repository is refreshed as a whole with each release, so a pull request here is applied by hand rather than merged.
