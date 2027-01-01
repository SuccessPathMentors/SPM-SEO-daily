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

- 2026-12-24 (daily, scheduled): PARTLY DONE.
  - Read: tracker (all of Actions, Change Log, Decision Log, Daily Tracker, Questions), Gmail (no new Google, Bing or Apple alerts found in the last 4 days), website repo (no commits since 23 Dec).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows from 21 to 24 Dec are now in one list: `state/pending-tracker-updates.md`.
  - Repo: merged the 21, 22 and 23 Dec run branches here (they were never merged to main, so each run started without the last one's work). `state/actions.md` re-synced from the tracker (94 actions).
  - Found in the website code: WhatsApp, phone and form events are sent only after a visitor clicks Accept on the cookie banner (`src/lib/analytics/client.ts`). Google Ads therefore misses leads from everyone else. The rule dates from September, before the last recorded conversion (8 Dec), so it does not by itself explain 0 conversions since then. Not changed: needs approval.
  - Draft, not published: MHF4U vs MCV4U guide EN + AR (#77), `drafts/77-mhf4u-vs-mcv4u-guide.md`.
  - The old 70/30 marking patch still applies to the website's current main. For Grades 9 and 10 the new 20% / 15% shares are quoted from ontario.ca in search; 65/25/10 for Grades 11 and 12 is seen on a school board page only.
  - Google Ads: not opened. Tracker figures: 9 to 23 Dec CA$298.15, 0 conversions; 22 Dec was CA$51.54 in one day.
  - Approval list:
    1. Send lead clicks to Google without cookies when a visitor has not accepted? A) Yes, for visitors who have not chosen; B) Yes, also for visitors who declined; C) No, keep as is. A is suggested; check the privacy policy wording first.
    2. Publish the 3 guides (EQAO, MTH1W, MHF4U vs MCV4U) after the fact checks, and under whose name? Yes / Yes with edits / No
    3. Replace the old 70/30 marking text after checking ontario.ca? Yes / No
    4. Merge this branch into main, so the next run starts from it? Yes / No
    5. Who runs one test sign-up on /register (#87)? Abdallah / Developer / Claude in a session with a browser
    6. Google Ads: add negatives "engvid", "learner com", "janis esl"? Yes / No (one by one)

- 2026-12-25 (daily, scheduled): PARTLY DONE.
  - Read: tracker (last edited 24 Dec; Actions, Change Log, Decision Log, Daily Tracker, Questions), Gmail, website repo (no commits since 23 Dec). Tracker copies in `tracker/` refreshed; `state/actions.md` matches (94 actions).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows from 21 to 25 Dec are in `state/pending-tracker-updates.md`.
  - Repo: merged the 24 Dec run branch here (it holds all earlier runs). `main` still has none of them.
  - Website security: Hostinger alerts of 20 to 23 Dec confirmed. Update tested and saved as a patch, NOT live. See `reports/website-security-update-2026-12-25.md`.
  - Gmail: Google Ads consultation invitation for Thu 7 Jan 2027, 11:00 to 11:45 EST. A test student's trial got a teacher on 21 Dec, which suggests sign-up works at least partly; #87 still needs a full test.
  - Google Ads: not opened. Tracker figures: 9 to 23 Dec CA$298.15, 0 conversions.
  - Approval list:
    1. Put the website security update live? A) Yes, Claude pushes it and someone checks the site; B) The developer does it; C) Wait. A or B this week is suggested.
    2. Send lead clicks to Google without cookies when a visitor has not accepted? A) Yes, for visitors who have not chosen; B) Yes, also for visitors who declined; C) No. A is suggested; check the privacy policy wording first.
    3. Publish the 3 guides (EQAO, MTH1W, MHF4U vs MCV4U) after the fact checks, and under whose name? Yes / Yes with edits / No
    4. Replace the old 70/30 marking text after checking ontario.ca? Yes / No
    5. Merge this branch into main, so the next run starts from it? Yes / No
    6. Who runs one test sign-up on /register (#87)? Abdallah / Developer / Claude in a session with a browser
    7. Google Ads negatives, one by one: "engvid", "learner com", "janis esl", "ishan malhi", "online tutoring companies"? Yes / No

- 2026-12-26 (daily, scheduled): PARTLY DONE.
  - Read: tracker (last edited 25 Dec; Actions, Change Log, Decision Log, Daily Tracker, Questions), Gmail, website repo (no commits since 23 Dec). Tracker copies refreshed (3 tabs changed; Actions still 94).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows are in `state/pending-tracker-updates.md`.
  - Found: Hostinger emails say the business email plan for successpathmentors.net expired on 4 Dec and its mailboxes are offline; reminders on 9, 14 and 19 Dec, no renewal email found. Not confirmed in Hostinger. contact@ is on the footer and contact page. Earlier runs missed this. Alert sent.
  - Also: prova1.net expires 29 Dec (payment failed 2 Dec); not used in the website code. Bing Places again asks to verify the listing (#42).
  - Done: search intent check for 3 terms (#55), `reports/search-intent-check-2026-12-26.md`. MHF4U text fix prepared as a patch, not live.
  - Google Ads: not opened. Tracker figures: 24 Dec CA$12.96, 2 conversions, the first since 8 Dec. Total since 9 Dec CA$311.11, 2 conversions.
  - Repo: this branch holds all earlier daily runs. `main` still has none of them.
  - Approval list:
    1. Business email: A) Renew it (Abdallah, in Hostinger); B) Stop using it and remove contact@ and europe@ from the site; C) Already renewed. A is suggested.
    2. Put the website security update live? A) Yes, Claude pushes it and someone checks the site; B) The developer does it; C) Wait. A or B is suggested.
    3. Put the MHF4U text fix live (EN + AR)? Yes / Yes with edits / No
    4. Replace the old 70/30 marking text after checking ontario.ca? Yes / No
    5. Send lead clicks to Google without cookies when a visitor has not accepted? A) Yes, for visitors who have not chosen; B) Yes, also for visitors who declined; C) No. A is suggested; check the privacy policy wording first.
    6. Publish the 3 guides (EQAO, MTH1W, MHF4U vs MCV4U) after the fact checks, and under whose name? Yes / Yes with edits / No
    7. Merge this branch into main, so the next run starts from it? Yes / No
    8. Who runs one test sign-up on /register (#87)? Abdallah / Developer / Claude in a session with a browser
    9. Google Ads negatives, one by one: "engvid", "learner com", "janis esl", "ishan malhi", "online tutoring companies", "schoolsolver"? Yes / No

- 2026-12-27 (daily, scheduled): PARTLY DONE.
  - Read: tracker (last edited 26 Dec; Actions, Change Log, Decision Log, Daily Tracker, Questions), Gmail, website repo (no commits since 23 Dec). Tracker copies refreshed (only Ads figures changed; Actions still 94).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows are in `state/pending-tracker-updates.md`.
  - Repo: continued from the 26 Dec run branch, which holds all earlier daily runs. `main` still has none of them.
  - Draft, not published: Ontario school guide for Arabic-speaking families, AR + EN (#79), `drafts/79-ontario-school-guide-arabic-families.md`.
  - Found: prova1.net expires 29 Dec (Hostinger reminder today). No renewal email found for the business email plan that expired 4 Dec. This planning repo is still public (the website repo is private); making it private was a next step in the 21 Dec Change Log.
  - Timing: the Grade 9 EQAO winter window starts 12 Jan 2027, so the EQAO guide (#75) is worth publishing first.
  - Google Ads: not opened. Tracker figures: 25 Dec CA$14.88, 0 conversions. Total since 9 Dec CA$325.99, 2 conversions (both 24 Dec; not yet confirmed as real leads).
  - Approval list:
    1. Business email: A) Renew it (Abdallah, in Hostinger); B) Stop using it and remove contact@ and europe@ from the site; C) Already renewed. A is suggested.
    2. prova1.net, before 29 Dec: A) Renew; B) Let it expire. It is not used in the website code.
    3. Put the website security update live? A) Yes, Claude pushes it and someone checks the site; B) The developer does it; C) Wait. A or B is suggested.
    4. Publish the EQAO guide first, before 12 Jan, after the fact check, and under whose name? Yes / Yes with edits / No
    5. Publish the other 3 guides (MTH1W, MHF4U vs MCV4U, Arabic-speaking families) after the fact checks? Yes / Yes with edits / No, one by one
    6. Put the MHF4U text fix live (EN + AR)? Yes / Yes with edits / No
    7. Replace the old 70/30 marking text after checking ontario.ca? Yes / No
    8. Send lead clicks to Google without cookies when a visitor has not accepted? A) Yes, for visitors who have not chosen; B) Yes, also for visitors who declined; C) No. A is suggested; check the privacy policy wording first.
    9. Merge this branch into main, so the next run starts from it? Yes / No
    10. Make this repo private (Abdallah, in GitHub settings)? Yes / No
    11. Who runs one test sign-up on /register (#87)? Abdallah / Developer / Claude in a session with a browser
    12. Google Ads negatives, one by one: "engvid", "learner com", "janis esl", "ishan malhi", "online tutoring companies", "schoolsolver", "live2learn"? Yes / No

- 2026-12-28 (daily, scheduled): PARTLY DONE.
  - Read: tracker (last edited 28 Dec, 02:39 UTC; Actions, Change Log, Decision Log, Daily Tracker, Questions), Gmail, website repo (no commits since 23 Dec). Tracker copies refreshed: 5 new actions (#95 to #99), 3 new decisions, 2 new tabs (Content Calendar, Rules Check).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows are in `state/pending-tracker-updates.md`; our new actions there were renumbered #100 to #103 because #95 to #99 are now taken.
  - Repo: continued from the 27 Dec run branch, which holds all earlier daily runs. `main` still has none of them.
  - Built, not live: EQAO parent guide page, EN + AR (#75), `reports/patches/2026-12-28-eqao-parent-guide.patch` (applies to website commit fc7587f). Type check, lint and build pass; pages viewed in both languages. Full test suite: 851 pass, 17 fail; on 25 Dec it was 846 and 17, and none of the failures is about the blog.
  - Facts: all 6 open EQAO points answered from search extracts of eqao.com and ontario.ca (`drafts/75-eqao-fact-check.md`). The pages themselves could not be opened here.
  - Small point: two headings come from the shared page template ("Curriculum Units & Academic Expectations", "Questions About This Program") and are not ideal for this guide.
  - Still open: business email plan expired 4 Dec, no renewal email found; prova1.net expires 29 Dec; Bing Places reminded again on 27 Dec to verify the listing (#42); this repo is still public.
  - Google Ads: not opened. Tracker figures: no new days since 25 Dec (26 and 27 Dec are empty). Total since 9 Dec CA$325.99, 2 conversions.
  - Approval list:
    1. Publish the EQAO guide page (EN + AR) before 12 Jan? A) Yes, company as author, like the MHF4U guide; B) Yes, with a teacher's name (send name and 2-line bio); C) Yes with edits; D) No. A is suggested.
    2. Business email: A) Renew it (Abdallah, in Hostinger); B) Stop using it and remove contact@ and europe@ from the site; C) Already renewed. A is suggested.
    3. prova1.net, expires 29 Dec: A) Renew; B) Let it expire. It is not used in the website code.
    4. Put the website security update live? A) Yes, Claude pushes it and someone checks the site; B) The developer does it; C) Wait. A or B is suggested.
    5. Publish the other 3 guides (MTH1W, MHF4U vs MCV4U, Arabic-speaking families) after the fact checks? Yes / Yes with edits / No, one by one
    6. Put the MHF4U text fix live (EN + AR)? Yes / Yes with edits / No
    7. Replace the old 70/30 marking text after checking ontario.ca? Yes / No
    8. Send lead clicks to Google without cookies when a visitor has not accepted? A) Yes, for visitors who have not chosen; B) Yes, also for visitors who declined; C) No. A is suggested; check the privacy policy wording first.
    9. Merge this branch into main, so the next run starts from it? Yes / No
    10. Make this repo private (Abdallah, in GitHub settings)? Yes / No
    11. Who runs one test sign-up on /register (#87)? Abdallah / Developer / Claude in a session with a browser
    12. Google Ads negatives, one by one: "engvid", "learner com", "janis esl", "ishan malhi", "online tutoring companies", "schoolsolver", "live2learn"? Yes / No
    13. Give this daily run access to Search Console, GA4, the Sheet and the live site (or run it where a browser is available)? Yes / No

- 2026-12-28 (weekly report, scheduled, about 14:40 UTC): PARTIAL.
  - Read: live tracker, the team's trial follow-up sheet (counts only), Gmail, website commits, earlier run logs. Continued from the 28 Dec daily run branch.
  - Result, 21 to 27 Dec: 2 trials logged (all sources; 5 the week before). Ads CA$118.98, 31 clicks, 2 conversions; 26 and 27 Dec missing from the tracker.
  - Wrote `reports/weekly_2026-12-28.md` and a Gmail draft (not sent).
  - Weekly Review tab NOT written (no Sheet editing tool); text is in `reports/weekly_2026-12-28_paste.md`.
  - No access to Google Ads, Search Console, GA4 or the live site. No Ads or website changes.
  - Approval list: 16 items in the Gmail draft; the public ones are in the report.
- 2026-12-29: PARTIAL. Read the tracker (99 actions) and Gmail. Drafted the EQAO guide EN + AR (#75, `drafts/eqao-parent-guide.md`), not published. NOT done: Search Console, indexing requests, GA4, Bing (no connector or browser in this session); live-site checks (successpathmentors.net blocked by the environment's network settings); tracker update (Drive connector cannot edit cells; rows saved in `state/pending-tracker-rows.md`); `state/` re-sync (held because this repo is public). Google Ads not touched.

- 2026-12-30 (daily, scheduled): PARTLY DONE.
  - Read: tracker (99 actions; no edit since 28 Dec, 02:39 UTC, so the copies in `tracker/` and `state/` are current), Gmail, website repo (no commits since 23 Dec).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows are in `state/pending-tracker-updates.md`.
  - Repo: joined the 28 Dec branches and the 29 Dec branch here. The 29 Dec run had started from `main` and drafted the EQAO guide a second time; the 28 Dec version (page built and tested) is kept. The 29 Dec text is still on its own branch (commit 82508b3).
  - Done: link-tagging rule drafted (#95), `drafts/95-link-tagging-rule.md`. Read-only code check: redirects seen in `src/proxy.ts` keep link tags; the WhatsApp trial message does not say where the visitor came from.
  - Found: prova1.net expired on 29 Dec; Hostinger says it can be renewed at no extra cost until 28 Jan 2027. Still open: business email plan (expired 4 Dec, no renewal email found), Bing Places verification (reminded again 29 Dec).
  - Google Ads: not opened. The tracker has no Ads figures for 26 to 29 Dec. Next read-only check: Thu 31 Dec.
  - Approval list: same open items as 28 Dec (above), with these changes:
    1. prova1.net has now expired: A) Renew by 28 Jan; B) Let it go. The website code does not use it.
    2. NEW: add a short source code to the website's WhatsApp trial message (EN + AR), so the team can see which trials came from ads? A) Yes, Claude prepares it for review (suggested); B) No.
    3. NEW: approve the link-tagging rule for social and email links? A) Yes (suggested); B) Yes with edits; C) No. No Google Ads link changes are part of this.

- 2026-12-31 (daily, scheduled): PARTLY DONE.
  - Read: tracker (99 actions; last edited 28 Dec, 02:39 UTC, so the copies here are current), Gmail previews of the last 3 days, website repo (no commits since 23 Dec).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows are in `state/pending-tracker-updates.md`.
  - Repo: this run started from `main` again; the 30 Dec branch was joined here, so this branch holds all earlier runs.
  - Draft, not published: French Immersion guide EN + AR (#78), `drafts/78-french-immersion-guide.md`.
  - Checked in the code only: the LMS works only at its secure address since 29 Dec. Website sign-up and phone codes already use it. Portal login and password reset depend on a Hostinger setting that cannot be seen here. /register was not tested.
  - Patches: security update, EQAO guide, MHF4U text and marking text still apply to the website's current main, each on its own.
  - Google Ads: not opened (rule for this run). The tracker has no Ads figures from 26 Dec on. The Thursday read-only check is due today and is not covered by this run.
  - Approval list: same open items as 28 and 30 Dec, plus:
    1. NEW: publish the French Immersion guide after the fact check? Yes / Yes with edits / No
    2. Most urgent: the EQAO guide page, before Grade 9 tests start on 12 Jan. A) Yes, company as author (suggested); B) Yes, with a teacher's name; C) Yes with edits; D) No.
    3. Merge this branch into `main`, so runs stop starting from the 21 Dec version? Yes (suggested) / No

- 2027-01-01 (daily, scheduled): PARTLY DONE.
  - Read: tracker (99 actions; last edited 28 Dec, 02:39 UTC, so the copies here are current), Gmail previews, website repo (no commits since 23 Dec).
  - Not done, no access: Search Console, GA4, Bing, live site, indexing requests, writing to the Google Sheet. Rows are in `state/pending-tracker-updates.md`.
  - Repo: this run started from `main` again; the 31 Dec branch was joined here, so this branch holds all earlier runs.
  - Done: keyword-to-page map for all 39 keywords (#96), `drafts/96-keyword-page-map.csv`. 7 target pages in the tracker were out of date (for example MHF4U, MCV4U and MDM4U now have their own pages). Pages were checked against the 21 Dec page list, not the live site. Ad groups are suggestions.
  - Done: wording check of the guide drafts and the EQAO page (#99): no problems found by a pattern search.
  - EQAO facts searched again: dates and the 20% rule match the built page. The official pages still could not be opened here.
  - Found: `llms.txt` links the Ontario curriculum page by its old, redirected address. Small fix, not made.
  - Patches: all 4 still apply to the website's current main, each on its own.
  - Google Ads: not opened (rule for this run). The tracker has no Ads figures from 26 Dec on, so the 28 and 31 Dec checks are not recorded there.
  - Approval list: same open items as 28, 30 and 31 Dec, plus:
    1. Most urgent: the EQAO guide page, before Grade 9 tests start on 12 Jan. A) Yes, company as author (suggested); B) Yes, with a teacher's name; C) Yes with edits; D) No.
    2. NEW: which brand name goes on public pages and ads? Rules Check #12 says Mustafa Academy; AGENTS.md and the website use Success Path Mentors. A) Success Path Mentors (suggested for the website); B) Mustafa Academy; C) Both.
    3. Merge this branch into `main`, so runs stop starting from the 21 Dec version? Yes (suggested) / No
    4. This repo is still public. Make it private (Abdallah, in GitHub settings)? Yes (suggested) / No
