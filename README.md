# plankit.life

Redirect stub for the retired `plankit.life` domain.

The plankit site moved to [plankit.com](https://plankit.com/). This repo exists solely to keep old `plankit.life` links from breaking — it serves a single `index.html` that redirects every request to plankit.com via meta-refresh, `<link rel="canonical">`, and a JavaScript fallback.

## How it works

- `index.html` — the redirect page.
- `CNAME` — tells GitHub Pages to serve the site at `plankit.life`.
- `.github/workflows/pages.yml` — deploys the repo root to Pages on push to `main`.

The redirect is client-side (not a true HTTP 301) because GitHub Pages doesn't support server-side redirects. Crawlers honor the `canonical` tag and drop `plankit.life` from their index over time.

All paths redirect to the root of plankit.com — path preservation was intentionally not implemented because no deep links to plankit.life were published.

## Retiring this repo

Eventually this can go away. Two paths:

1. **Let the domain lapse.** Don't renew `plankit.life` at its registrar. Once the domain expires, this redirect stops mattering and the repo can be archived.
2. **Keep the domain, archive the repo.** If you want to hold the domain indefinitely, keep this repo alive but archive it. Nothing here needs updates.
