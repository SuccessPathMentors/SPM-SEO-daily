# Rows waiting to go into the Google Sheet (one list, updated 1 Jan 2027)

This replaces the separate lists from 21, 22 and 23 Dec. Checked against the tracker on 1 Jan (last edited 28 Dec, 02:39 UTC): none of these rows are in it yet. Another session added Actions #95 to #99 on 27 Dec, so the new actions below are now #100 to #103. The last filled Change Log row was 102. Re-read the next free row before writing, verify after, then empty this file. For Actions, add the note to the end of Notes; do not replace it.

The Weekly Review rows for 14-20 Dec are separate, in `reports/weekly_2026-12-21_paste.md`.

Daily Tracker rows 17-21 (21 to 25 Dec) were filled by another session; leave them.

**Daily Tracker, row 22 (26 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. Search intent check done (#55). Found that the business email plan expired on 4 Dec.	Renew the email plan if still expired; check the 2 conversions of 24 Dec; approve the MHF4U text fix and the security update.
```

**Daily Tracker, row 23 (27 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. Ontario school guide for Arabic-speaking families drafted (#79, Arabic first).	Renew prova1.net by 29 Dec if wanted; renew the business email; publish the EQAO guide before the Grade 9 tests start on 12 Jan.
```

**Daily Tracker, row 24 (28 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. EQAO parent guide built as a page (EN + AR) and tested; waiting for approval.	Approve the EQAO guide before 12 Jan; renew the business email.
```

**Daily Tracker, row 25 (29 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. EQAO guide text drafted a second time; the 28 Dec page version is the one to use.	Approve the EQAO guide before 12 Jan; renew the business email.
```

**Daily Tracker, row 26 (30 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. Link-tagging rule drafted (#95). prova1.net expired on 29 Dec.	Approve the EQAO guide before 12 Jan; decide on the WhatsApp source code; fill Ads figures for 26 to 29 Dec.
```

**Daily Tracker, row 27 (31 Dec), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. French Immersion guide drafted (#78). LMS address change of 29 Dec checked in the website code.	Approve the EQAO guide before 12 Jan; fill Ads figures for 26 to 30 Dec; Thursday Ads check still to do.
```

**Daily Tracker, row 28 (1 Jan), columns C-E**

```
Scheduled daily SEO run	No website or Google Ads changes. Keyword-to-page map filled for all 39 keywords (#96). Wording check of the guide drafts (#99).	Approve the EQAO guide before 12 Jan; fill Ads figures from 26 Dec; merge the run branch into main.
```

**Change Log, from the next free row (103)**

```
2026-12-22	Scheduled daily run	Website / SEO	Breadcrumb structured data leaves out unlinked middle steps (commit 3e17db9)	Search Console error of 19 Dec: missing field "item"	Error clears after Google re-crawls	Claude	Done	Press Validate fix in Search Console
2026-12-23	Scheduled daily run	Website / SEO	Blog list page: Arabic language tag points to the real Arabic address (commit fc7587f). No content or URL change.	Tag and canonical did not match	Google can pair the English and Arabic blog pages	Claude	Done	Check the live page; request indexing
2026-12-24	Scheduled daily run	Tracking / Content	No live change. Checked the tracking code: WhatsApp, phone and form events are sent only after a visitor accepts cookies. MHF4U vs MCV4U guide drafted (EN + AR).	0 conversions since 8 Dec; blog week 3	Clear decision on tracking; third guide ready	Claude	Waiting for approval	Abdallah decides on tracking; fact check the guide
2026-12-25	Scheduled daily run	Website / Security	No live change. Tested an update of Next.js 16.2.6 to 16.5.3 and related packages: 495 pages identical, same test results, critical alerts 3 to 0.	Hostinger alerts 20 to 23 Dec: 9 critical, 112 high	Known critical flaws closed	Claude	Waiting for approval	Abdallah approves; then push, check the live site and /register
2026-12-26	Scheduled daily run	SEO / Email	No live change. Search intent check for 3 terms (#55); MHF4U page text fix ready (EN + AR). Hostinger emails say the business email plan for successpathmentors.net expired on 4 Dec.	Action #55; inbox check	Correct MHF4U facts; contact@ works again	Claude	Waiting for approval	Abdallah checks the email plan in Hostinger; approve the text fix
2026-12-27	Scheduled daily run	Content	No live change. Ontario school guide for Arabic-speaking families drafted (Arabic first, then English).	Action #79, blog week 4	Fourth guide ready for approval	Claude	Waiting for approval	Fact check, author name (Q30), then publish
2026-12-28	Scheduled daily run	Content	No live change. EQAO parent guide built as a website page (EN + AR), ready to push: reports/patches/2026-12-28-eqao-parent-guide.patch. All 6 open facts now answered from eqao.com and ontario.ca search extracts.	Action #75; Grade 9 tests start 12 Jan 2027	Guide can go live soon after a yes	Claude	Waiting for approval	Abdallah approves; open the source pages; push; request indexing
2026-12-30	Scheduled daily run	Tracking	No live change. Link-tagging rule drafted for social, email and ad links (repo drafts/95-link-tagging-rule.md).	Action #95; no UTM rule existed	GA4 can show which post or email brought a visit	Claude	Waiting for approval	Abdallah approves; check auto-tagging in Google Ads (read-only)
2026-12-31	Scheduled daily run	Content / Website	No live change. French Immersion guide drafted (EN + AR). Code check: website sign-up already uses the secure LMS address.	Action #78; LMS moved to its secure address only on 29 Dec	Fifth guide ready for approval	Claude	Waiting for approval	Fact check, author name (Q30), then publish
2027-01-01	Scheduled daily run	SEO / Keywords	No live change. Keyword-to-page map for 39 keywords (repo drafts/96-keyword-page-map.csv); 7 target pages corrected. Wording check of the guide drafts: no problems found.	Actions #96 and #99	Each keyword points to one real page	Claude	Done	Paste columns H and O to U; confirm ad groups at the next Ads check
```

**Actions**

| # | Sheet row | Status | Add to Notes |
|---|---|---|---|
| 43 | 46 | In progress | 26 Dec: contact@successpathmentors.net appears offline since 4 Dec (Hostinger emails), so an Apple reply may have been missed. Fix the mailbox, then check the request with Apple. |
| 52 | 55 | In progress | 23 Dec: baselines saved in the repo (483 pages on 21 Dec, 49 key pages on 23 Dec). Compare after each deploy. |
| 55 | 58 | In progress | 26 Dec: done with a US search tool; page types match for all 3 terms. Left: confirm in Google Ontario; MHF4U text fix needs approval. See reports/search-intent-check-2026-12-26.md. |
| 56 | 59 | Not started | 24 Dec: the site sends conversion events only after a visitor accepts cookies, so Google Ads undercounts leads. Needs a decision. |
| 68 | 71 | In progress | 23 Dec: all 36 /de pages have a self canonical and matching de/en/ar tags (local copy). Left: spot check on the live site. |
| 75 | 78 | In progress | 28 Dec: page built and tested, EN + AR (reports/patches/2026-12-28-eqao-parent-guide.patch). Dates: Grades 3 and 6, 4 May to 8 Jun 2027; Grade 9, 12 Jan to 5 Feb and 8 to 30 Jun 2027. Grade 9 counts 20% from 2026-27 (ontario.ca). Needs OK and author choice (Q30). |
| 76 | 79 | In progress | 23 Dec: draft EN + AR ready (drafts/76-mth1w-parent-guide.md). Needs OK, author name (Q30) and a fact check. |
| 77 | 80 | In progress | 24 Dec: draft EN + AR ready (drafts/77-mhf4u-vs-mcv4u-guide.md). Needs OK, author name (Q30) and a fact check. |
| 78 | 81 | In progress | 31 Dec: draft EN + AR ready (drafts/78-french-immersion-guide.md). Needs OK, author name (Q30) and a fact check. |
| 79 | 82 | In progress | 27 Dec: draft AR + EN ready (drafts/79-ontario-school-guide-arabic-families.md). Needs OK, author name (Q30) and a fact check. |
| 87 | 90 | In progress | 31 Dec: LMS works only at its secure address since 29 Dec. In the website code, sign-up and phone codes already use it. Portal login and password reset need PORTAL_AUTH_API_BASE_URL (or NEXT_PUBLIC_API_BASE_URL) in Hostinger to start with https; value not visible to Claude. Full sign-up still not tested. |
| 89 | 92 | In progress | 23 Dec: 14 titles and metas correct in a local copy. Live check and indexing requests still to do. |
| 94 | 97 | In progress | 23 Dec: WhatsApp button confirmed in a local copy (EN + AR). /register not tested. |
| 95 | 98 | In progress | 30 Dec: rule drafted (drafts/95-link-tagging-rule.md). Left: approval, and a read-only check that auto-tagging is on. |
| 96 | 99 | In progress | 1 Jan: columns O to U prepared for all 39 keywords (drafts/96-keyword-page-map.csv). Ad group and match type are suggestions. Left: paste, compare with the live account, confirm which page the ads open. |
| 99 | 102 | In progress | 1 Jan: guide drafts and the EQAO page checked for exclamation marks, emoji, K-12, guarantees, placeholders and trial wording: no problems found. Left: live ads, and the brand name question (Rules Check #12). |
| 100 (new) | 103 | In progress | Replace the outdated 70/30 marking text on MCV4U (EN + AR), Senior Chemistry and Senior Physics / On-page / Claude / High. Patch: reports/patches/2026-12-21-ontario-marking-rule.patch. Needs approval. |
| 101 (new) | 104 | In progress | Website security update (Next.js 16.2.6 to 16.5.3) / Security / Claude / High. Patch: reports/patches/2026-12-25-nextjs-security-update.patch. Needs approval. |
| 102 (new) | 105 | Not started | Business email plan for successpathmentors.net expired 4 Dec: renew if still expired, then test contact@ and europe@ / Email / Abdallah / High. |
| 103 (new) | 106 | In progress | MHF4U page: correct the prerequisite wording, remove "ensuring students excel", add the free trial to the EN description / On-page / Claude / High. Patch: reports/patches/2026-12-26-mhf4u-page-text.patch. Needs approval. |

**Site Audit, new row:** Breadcrumbs, missing field "item" (Search Console, 19 Dec). High. Fix pushed 22 Dec, commit 3e17db9.

**Site Audit, new row:** Outdated website packages (Hostinger scan, 23 Dec: 9 critical, 112 high). High. Update tested 25 Dec, waiting for approval.

**Keyword Research, columns O to U (rows 5 to 43):** paste from `drafts/96-keyword-page-map.csv`, skipping its first two columns. Column H (page that should rank) also needs these 7 corrections: row 5 mhf4u: /en/subjects/math/grade-12-advanced-functions-mhf4u; row 6 mcv4u: /en/subjects/math/grade-12-calculus-vectors-mcv4u; row 7 advanced functions: /en/subjects/math/grade-12-advanced-functions-mhf4u; row 8 mdm4u: /en/subjects/math/grade-12-data-management-mdm4u; row 12 ontario curriculum: /en/curriculum/ontario; row 35 science tutor: /en/subjects/general-science; row 37 calculus tutor: /en/subjects/math/grade-12-calculus-vectors-mcv4u.
