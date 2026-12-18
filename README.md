# MODULOS — An Independent Digital Company

Website source for **modulos.in**. This is the latest public GitHub repository snapshot with the MODULOS identity refresh merged on top. The existing service pages, client portal, admin panel, Firebase integration, blog/careers pages, and NFC business-card panel are retained.

## Project map

| Path | Purpose |
|---|---|
| `index.html`, `about.html`, `work.html`, `contact.html`, `brand-kit.html` | Name-first company site and brand assets page |
| `development.html` and other service pages | Published service catalogue |
| `login.html`, `dashboard.html`, `admin.html` | Existing client and administration flows |
| `js/app.js`, `js/app.min.js` | Application logic and the production bundle |
| `js/firebase-config.js`, `database.rules.json` | Firebase client configuration and RTDB rules source |
| `nfcbusinesscp/`, `datas/` | NFC business-card panel and data |
| `assets/brand/` | Logos, fonts, film, social assets, presentation and email signature |
| `scripts/` | Existing NFC helper and brand build/metadata scripts |

## Brand system

Primary line: **MODULOS — An Independent Digital Company.** Palette, typography, logo variants, motion identity and downloadable supporting files are documented in `assets/brand/BRAND_GUIDE.md` and `brand-kit.html`. The brand film is motion design, not documentary company footage. Work page examples are in-house only; no client outcomes are claimed there.

## Local preview

From the repository root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`. The existing browser security layer is retained; test normal page and account flows without weakening it.

## Existing app / deployment checks

- This refresh does not publish Firebase database rules or change Firebase project settings. Before relying on ticket submission, compare `database.rules.json` with the rules currently deployed in Firebase and verify authorized domains in the Firebase console.
- Keep `js/app.js` and `js/app.min.js` in sync for application changes. The current refresh updates the logged-out Contact form return path in both.
- `CNAME` contains `modulos.in`; the actual GitHub Pages publishing source is configured in repository Settings → Pages.
- `sitemap.xml`, `robots.txt`, canonical URLs and metadata are in the repository root.
- Before publishing, preview all routes and confirm the deployment source branch and any backend requirements.
