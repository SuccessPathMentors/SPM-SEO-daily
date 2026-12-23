# Rows waiting to go into the Google Sheet

The 23 Dec run could read the Sheet but not write to it. The next run with write access should enter these, check each one, then empty this file. For Actions, add the note to the end of the existing Notes; do not replace it.

**Daily Tracker, row 19 (23 Dec), columns C-E**

```
Scheduled daily run	Website: Arabic language tag on /en/blog and /ar/blog fixed (commit fc7587f). No Google Ads changes.	Search Console, GA4, Bing and the live site could not be opened. Fix access, then request indexing for the 14 topic pages.
```

**Change Log, next free row (103 when read)**

```
2026-12-22	(missing row, found in the website repo)	Website / SEO	Breadcrumb structured data leaves out unlinked middle steps (commit 3e17db9)	Search Console error of 19 Dec: missing field "item"	Error clears after Google re-crawls	Claude	Done	Press Validate fix in Search Console
```

**Change Log, row after that**

```
2026-12-23	Scheduled daily run	Website / SEO	Blog list page: Arabic language tag now points to the real Arabic address (commit fc7587f). Metadata only; no content or URL change.	Tag and canonical did not match	Google can pair the English and Arabic blog pages	Claude	Done	Check the live page; request indexing
```

**Actions, #52**

```
In progress	23 Dec: baseline of 49 key pages and 36 /de pages saved in the repo (state/seo-baseline-2026-12-23.csv), taken from a local copy of the site code. Compare after each deploy.
```

**Actions, #68**

```
In progress	23 Dec: all 36 /de pages in the sitemap have a self canonical and matching de/en/ar tags (local copy of the site code). Left: spot check on the live site.
```

**Actions, #75**

```
In progress	23 Dec: 2026-27 dates found (Grades 3 and 6: 4 May to 8 Jun 2027; Grade 9: 12 Jan to 5 Feb and 8 to 30 Jun 2027). Left: confirm the 20% rule, report-card rule, Grade 9 results timing; author name (Q30). See drafts/75-eqao-fact-check.md.
```

**Actions, #76**

```
In progress	23 Dec: draft EN + AR written, not published (drafts/76-mth1w-parent-guide.md). Needs OK, author name (Q30) and one fact check.
```

**Actions, #89**

```
In progress	23 Dec: all 14 titles and metas show correctly in a local copy of the site code. Live check and indexing requests still to do.
```

**Actions, #94**

```
In progress	23 Dec: WhatsApp button confirmed in a local copy of the site code (EN + AR). /register not tested.
```
