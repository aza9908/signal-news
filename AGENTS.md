# AGENTS.md

## What this is
Signal: a static one-page site for an AI and robotics channel by Azamat Armanuly and Kuanysh Magauin. Trilingual (EN / KZ / RU), liquid-glass design, a news feed behind a client-side access code, with paid access through a Tribute link.

## Layout
- `index.html` markup (text carries `data-i18n` keys), `styles.css` all styling, `app.js` config, translations (`I18N` with `en`, `kz`, `ru`), news feed and paywall.
- `assets/` portrait photos.
- `news.json` prebuilt feed. `scripts/fetch-news.mjs` rebuilds it from Google News RSS (no dependencies).
- `.github/workflows/news.yml` runs that script every 6 hours and commits `news.json` to `main`.
- `server.js` tiny static file server (`npm start`, port from `PORT`, default 8080).
- `firebase.json` + `.firebaserc` Firebase Hosting config (serves the repo root).

## Commands
```bash
npm start                          # node server.js, serves the site locally
node --check app.js server.js      # syntax check, no install needed
```
There is no build step, no dependencies and no test suite. `node scripts/fetch-news.mjs` makes network calls to Google News and rewrites `news.json`; only run it when asked.

## Conventions
- English strings in `I18N` are the source of truth; keep the same keys in all three languages.
- The live feed in `app.js` tries `news.json` from GitHub raw and locally, then RSS bridges, then built-in fallback stories. Keep the fallbacks working.
- The access code check is an honor layer only; do not present it as real security.
- The README still describes an older `signal/` folder layout; trust the files over it.

## Do not
- Do not hand-edit or reformat `news.json`; the scheduled workflow overwrites it and pushes to `main`. Expect frequent bot commits and rebase before pushing.
- Do not change `.github/workflows/news.yml`, trigger it, or run `firebase deploy`.
- Do not change `TRIBUTE_URL` or `ACCESS_CODE` in `app.js` without the owner.
- Never put card numbers, bank details or API keys in the site.
