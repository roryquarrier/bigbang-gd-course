# Site build

This folder is what GitHub Pages serves (Settings → Pages → `main` / `docs`).

- `index.html` — page shell (top bar, sidebar, article, quiz host)
- `styles.css` — crown-gold-on-dark theme (dark by default, light toggle)
- `app.js` — navigation, search, theme, quiz engine, progress store
- `assets/` — the 8 original illustrations (JPEG)
- `content.js` — **generated** by `build.py`
- `build.py` — reads `../course/*.md` and `../course/quizzes.json`

## Rebuild after editing

```bash
cd docs && python3 build.py
```

Requires the `markdown` Python package.

## Facts policy

Concert facts (dates, venue, ticket prices, setlist) were researched in November
2026 from YG's official tour page, Time Out HK and HK ticketing coverage, while
the XX: COSMOS tour was playing Hong Kong. Check the live sources before
reusing those facts later.

## Images

**No photographs of the artists are used** — they're copyrighted. All artwork is
original illustration (`assets/picture-prompts.json` documents every prompt; see
`assets/picture-audit.json`).

## Progress store

`localStorage` key `bigbang-gd.progress.v2` — validated and normalised on import,
so a wrong file can never wipe progress.

## Audit test

```bash
node tests/progress-audit.mjs                                    # live site
node tests/progress-audit.mjs http://127.0.0.1:8944/index.html   # local
```
