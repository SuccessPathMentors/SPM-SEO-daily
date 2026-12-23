# Run log
- 2026-12-21: repo created from the tracker export (94 actions).

- 2026-12-23 (daily, scheduled): PARTLY DONE.
  - Read: tracker (last edited 22 Dec), Gmail, website repo.
  - Not done, no access: Search Console, GA4, Bing, live site (successpathmentors.net is blocked by the session's network settings), indexing requests, writing to the Google Sheet. Rows are waiting in `state/pending-tracker-updates.md`.
  - Website: fixed the Arabic language tag on the blog list page (commit fc7587f on main). Type check, lint, production build and focused tests passed. Live page not checked.
  - Checked in a local copy of the site: 14 approved titles and metas, WhatsApp trial button (EN + AR), 36 /de pages: all correct. Baseline saved in `state/seo-baseline-2026-12-23.csv`.
  - Drafts, not published: MTH1W guide EN + AR (#76), EQAO fact check (#75).
  - Found, not changed: `tests/en-ar-content-parity.test.mjs` has 1 old failure (expects the Arabic homepage heading from before 9 Dec). `tests/acquisition-routing.test.mjs` could not run here (it needs a different build output, `dist/server`). `/ar/about-tutor` sends Arabic visitors to the English homepage.
  - Google Ads: not touched.
