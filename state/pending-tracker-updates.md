# Rows waiting to go into the Google Sheet (one list, updated 25 Dec 2026)

This replaces the separate lists from 21, 22 and 23 Dec. Checked against the tracker on 25 Dec: none of these rows are in it yet. The last filled Change Log row was 102. Re-read the next free row before writing, verify after, then empty this file. For Actions, add the note to the end of Notes; do not replace it.

The Weekly Review rows for 14-20 Dec are separate, in `reports/weekly_2026-12-21_paste.md`.

**Daily Tracker, row 20 (24 Dec), columns C-E.** Rows 17-19 were filled by another session; leave them.

```
Scheduled daily SEO run	No website or Google Ads changes. MHF4U vs MCV4U guide drafted (EN + AR). Conversion tracking code checked.	Decide on counting clicks without cookie consent; give the routine access to the Sheet, Search Console and the live site.
```

**Daily Tracker, row 21 (25 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. Website security update tested and ready as a patch.	Approve the security update; give the routine access to the Sheet, Search Console and the live site.
```

**Change Log, from the next free row (103)**

```
2026-12-22	Scheduled daily run	Website / SEO	Breadcrumb structured data leaves out unlinked middle steps (commit 3e17db9)	Search Console error of 19 Dec: missing field "item"	Error clears after Google re-crawls	Claude	Done	Press Validate fix in Search Console
2026-12-23	Scheduled daily run	Website / SEO	Blog list page: Arabic language tag points to the real Arabic address (commit fc7587f). No content or URL change.	Tag and canonical did not match	Google can pair the English and Arabic blog pages	Claude	Done	Check the live page; request indexing
2026-12-24	Scheduled daily run	Tracking / Content	No live change. Checked the tracking code: WhatsApp, phone and form events are sent only after a visitor accepts cookies. MHF4U vs MCV4U guide drafted (EN + AR).	0 conversions since 8 Dec; blog week 3	Clear decision on tracking; third guide ready	Claude	Waiting for approval	Abdallah decides on tracking; fact check the guide
2026-12-25	Scheduled daily run	Website / Security	No live change. Tested an update of Next.js 16.2.6 to 16.5.3 and related packages: 495 pages identical, same test results, critical alerts 3 to 0.	Hostinger alerts 20 to 23 Dec: 9 critical, 112 high	Known critical flaws closed	Claude	Waiting for approval	Abdallah approves; then push, check the live site and /register
```

**Actions**

| # | Sheet row | Status | Add to Notes |
|---|---|---|---|
| 52 | 55 | In progress | 23 Dec: baselines saved in the repo (483 pages on 21 Dec, 49 key pages on 23 Dec). Compare after each deploy. |
| 56 | 59 | Not started | 24 Dec: the site sends conversion events only after a visitor accepts cookies, so Google Ads undercounts leads. Needs a decision. |
| 68 | 71 | In progress | 23 Dec: all 36 /de pages have a self canonical and matching de/en/ar tags (local copy). Left: spot check on the live site. |
| 75 | 78 | In progress | 23 Dec: 2026-27 dates found (Grades 3 and 6: 4 May to 8 Jun 2027; Grade 9: 12 Jan to 5 Feb and 8 to 30 Jun 2027). Left: open the source pages; author name (Q30). See drafts/75-eqao-fact-check.md. |
| 76 | 79 | In progress | 23 Dec: draft EN + AR ready (drafts/76-mth1w-parent-guide.md). Needs OK, author name (Q30) and a fact check. |
| 77 | 80 | In progress | 24 Dec: draft EN + AR ready (drafts/77-mhf4u-vs-mcv4u-guide.md). Needs OK, author name (Q30) and a fact check. |
| 89 | 92 | In progress | 23 Dec: 14 titles and metas correct in a local copy. Live check and indexing requests still to do. |
| 94 | 97 | In progress | 23 Dec: WhatsApp button confirmed in a local copy (EN + AR). /register not tested. |
| 95 (new) | 98 | In progress | Replace the outdated 70/30 marking text on MCV4U (EN + AR), Senior Chemistry and Senior Physics / On-page / Claude / High. Patch: reports/patches/2026-12-21-ontario-marking-rule.patch. Needs approval. |
| 96 (new) | 99 | In progress | Website security update (Next.js 16.2.6 to 16.5.3) / Security / Claude / High. Patch: reports/patches/2026-12-25-nextjs-security-update.patch. Needs approval. |

**Site Audit, new row:** Breadcrumbs, missing field "item" (Search Console, 19 Dec). High. Fix pushed 22 Dec, commit 3e17db9.

**Site Audit, new row:** Outdated website packages (Hostinger scan, 23 Dec: 9 critical, 112 high). High. Update tested 25 Dec, waiting for approval.
