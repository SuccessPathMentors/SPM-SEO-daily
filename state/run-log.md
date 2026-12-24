# Run log
- 2026-12-21: repo created from the tracker export (94 actions).
- 2026-12-21 (scheduled daily run): tracker read, NOT updated (no Sheet editing tool here). No Search Console, GA4 or Bing access; no indexing requests. Found the cause of the 19 Dec breadcrumb alert; fix ready as a patch, not live. #52 baseline and #68 /de check done on a local build. EQAO dates corrected. Google Ads not touched. Rows to paste and approval list: `reports/daily-2026-12-21.md`.
- 2026-12-21 (weekly report, run about 19:54 UTC): PARTIAL. Read the live tracker, website commits and Gmail; wrote reports/weekly_2026-12-21.md. Weekly Review tab NOT written (no sheet-edit access): rows are in reports/weekly_2026-12-21_paste.md. No access to Google Ads, Search Console or the live site; Ads figures come from the tracker (20 Dec missing). No Ads or site changes. 4 approval items open.
- 2026-12-21 (daily run 2, started by hand, 20:30 UTC): PARTIAL. Tracker read, NOT updated (no Sheet editing tool). No Search Console, GA4, Bing or live site access; no indexing requests. Merged today's two earlier run branches. Drafted the MTH1W guide EN + AR (#76). Found the old 70/30 marking rule on course pages; fix ready as a patch, not live (#96). Google Ads not touched. Report: `reports/daily-2026-12-21-run2.md`.

- 2026-12-22 (daily run, partial): Tracker read; tracker NOT updated (no Sheets edit tool), rows are in `state/tracker-pending.md`. Search Console, GA4, Bing, indexing requests and the live site: not reachable. Done: breadcrumb schema fix pushed to the website repo (3e17db9; build, typecheck and new tests pass; 844 of 861 suite tests pass, the same 17 fail without the change); #68 /de check done; #52 baseline started; #75 EQAO guide draft finished. Approval list: publish EQAO guide; Ads negatives engvid, learner com, janis esl; Ads bid and tracking review (0 conversions since 8 Dec). No Google Ads changes.

- 2026-12-23 (daily, scheduled): PARTLY DONE.
  - Read: tracker (last edited 22 Dec), Gmail, website repo.
  - Not done, no access: Search Console, GA4, Bing, live site (successpathmentors.net is blocked by the session's network settings), indexing requests, writing to the Google Sheet. Rows are waiting in `state/pending-tracker-updates.md`.
  - Website: fixed the Arabic language tag on the blog list page (commit fc7587f on main). Type check, lint, production build and focused tests passed. Live page not checked.
  - Checked in a local copy of the site: 14 approved titles and metas, WhatsApp trial button (EN + AR), 36 /de pages: all correct. Baseline saved in `state/seo-baseline-2026-12-23.csv`.
  - Drafts, not published: MTH1W guide EN + AR (#76), EQAO fact check (#75).
  - Found, not changed: `tests/en-ar-content-parity.test.mjs` has 1 old failure (expects the Arabic homepage heading from before 9 Dec). `tests/acquisition-routing.test.mjs` could not run here (it needs a different build output, `dist/server`). `/ar/about-tutor` sends Arabic visitors to the English homepage.
  - Google Ads: not touched.
