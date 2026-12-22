# Tracker rows waiting to be entered (22 Dec 2026)

The cloud session can read the Google Sheet but has no tool to edit it. Paste these, or let the next session with Sheets access enter them, then clear this file.

## Daily Tracker, row 22 Dec
- Prompt: Scheduled daily SEO run
- Changes made: Breadcrumb structured data fix pushed to the website repo (commit 3e17db9). EQAO guide draft finished (EN + AR). No Google Ads changes.
- Next step: Allow the live site in the routine's network settings; validate the breadcrumb fix in Search Console; approve the EQAO guide.
- Search Console, GA4, Bing: not checked (no access)

## Change Log
| Date | Prompt | Area | Change | Why | Expected | By | Status | Next |
|---|---|---|---|---|---|---|---|---|
| 22 Dec 2026 | Scheduled daily SEO run | Website / SEO | Breadcrumb structured data: unlinked middle crumbs are left out (commit 3e17db9). Visible page, text and URLs unchanged | Search Console email 19 Dec: Missing field "item". Cause found on /en/curriculum/ontario | Breadcrumb error clears | Claude | Pushed; live deploy not verified | Validate fix in Search Console |

## Actions
- #52: In progress. Baseline of 20 pages saved in the repo.
- #68: Done, 22 Dec, Claude. All 36 /de URLs pass (checked on a local build).
- #75: In progress. Full draft ready in drafts/eqao-parent-guide.md, waiting for approval and author name.
- #89: add note: 14 titles and metas confirmed in a local build; live check and indexing requests still open.
- #94: add note: WhatsApp button confirmed in a local build, EN + AR; /register still untested.

## Site Audit, new row
- Breadcrumbs: Missing field "item" (Search Console, 19 Dec). High. Fix pushed 22 Dec, commit 3e17db9.
