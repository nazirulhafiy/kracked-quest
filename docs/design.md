# Kracked Quest design

Doodle-style 2D platformer drawn in code on a canvas. Values below match `index.html`.

## Palette

| Token | Value | Use |
| --- | --- | --- |
| Sky | `#79c3f2` | Page background (`html`, `body`) |
| Ink | `#1a1a1a` | Outlines, text, button borders |
| Paper | `#ffffff` (88% on touch buttons) | Touch control fills |
| Shadow | `#1a1a1a` offset 3px | Chunky button shadow |

Terrain, characters, and collectibles use additional fills in the canvas drawing routines (grass greens, dirt, gold stars, Pipkin’s red Kelantan shirt with gold batik). Reuse existing draw helpers before adding new colours.

## Typography

- UI: `'Comic Sans MS', 'Chalkboard SE', sans-serif` (title screen, touch labels).
- In-canvas text uses the same family via `ctx.font`.
- Touch **JUMP** label: 18px with slight letter-spacing.

## Components

- **Canvas** — 960×540 logical size; scaled to the viewport with crisp pixels (`devicePixelRatio` capped at 2).
- **Touch bar** — Bottom overlay with circular ← / → / JUMP; shown when touch is available.
- **HUD** — Lives, score, and level name on the canvas during play.
- **Entities** — Pipkin, grumps, bees, spikes, stars, flag; vector doodles, no sprite sheets.

## Layout and behaviour

- `#wrap` flex-centers the canvas in the viewport.
- Tile grid: 48px (`T` in code); levels are ASCII character maps at the top of `index.html`.
- Mobile: ~150px touch strip; play area stays above it.
- Legacy host paths redirect to `https://polah.app/kracked/` via an inline script in `index.html`.

## Analytics

IDs, the internal cookie, and the Cloudflare `spa` flag live in [`data/analytics.json`](../data/analytics.json) (kit shape `version: 1`, same fields as sifir-sprint / cat-pinball-game / polah). [`scripts/analytics_loader.py`](../scripts/analytics_loader.py) renders **one** inline `<script data-kracked-analytics-loader>`. There is no build step, so that script is committed into [`index.html`](../index.html) `<head>`. [`scripts/check_analytics_dist.py`](../scripts/check_analytics_dist.py) fails when the page has zero loaders, two loaders, a loader that does not match the Python render, a hand-typed gtag tag, a GA4 id or CF token that is not in the registry, or a cookie name that is not the registry cookie.

| Field | Value |
| --- | --- |
| `version` | `1` |
| `internal_cookie` | `kracked_internal` |
| `spa` | `false` |
| Primary host | `polah.app` |
| `aliases` | `["www.polah.app"]` |
| `ga4_measurement_id` | `G-B3BZXWWDH9` |
| `cf_beacon_token` | `cd795175569a442ca30e7c08a6295f9f` |
| `legacy_internal_cookies` | `[]` |

Kept from this site, not copied from other zones:

- **GA4** `G-B3BZXWWDH9` is the measurement id this repo already shipped (the shared polah.app property). The id did not change; only the loader around it did.
- **CF token** `cd795175569a442ca30e7c08a6295f9f` is polah.app's Cloudflare Web Analytics site token (same token as `polah.app/`, `/sifir/`, and `/balls/`). Confirmed against those loaders on 3 Dec 2026. There was no manual beacon in this repo before; live `/kracked/` HTML only had the unconditional gtag tag.
- **Cookie** `kracked_internal` is new (same pattern as sifir's `sifir_internal`). This repo had no `?internal=1` cookie. `legacy_internal_cookies` is empty because there is no older name to honour.

Loader behaviour:

1. **Production host gate** — runs only when `location.hostname` is `polah.app` or `www.polah.app`. It does not load on localhost, `hafiy.my`, or `*.github.io`. The old unconditional gtag tag in `index.html` is gone. The hafiy.my / github.io redirect still forwards `location.search`, so `?internal=1` survives the hop to polah.app.
2. **`?internal=1`** — sets `kracked_internal=1` (`path=/`, `max-age=31536000`, `SameSite=Lax`, plus `Secure` on HTTPS). `?internal=0` clears that cookie (and any future `legacy_internal_cookies` name). While the cookie is `=1`, `gtag('config', 'G-B3BZXWWDH9', { traffic_type: 'internal' })` and this loader does not add the Cloudflare beacon. Agents opening the live site use `?internal=1` (see `AGENTS.md`).
3. **Google Analytics 4** — id from the registry, loaded after the host gate.
4. **Cloudflare Web Analytics** — manual beacon via `data-cf-beacon` with the registry token and `spa: false` (single static HTML page). Skipped for internal visits. If the zone later appends its own auto-install beacon, that copy is outside this repo; `?internal=1` skips only this loader's beacon.

CI: `python3 scripts/check_analytics_dist.py` runs in `.github/workflows/analytics-dist.yml` on pull requests (check only, no deploy). There is no Pages `workflow_dispatch` in this repo; push to `main` is the release.

No Content-Security-Policy is set; if one is added, allow `www.googletagmanager.com`, `*.google-analytics.com`, and `static.cloudflareinsights.com`.
