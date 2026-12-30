# Action #95: one rule for tagging links

Status: DRAFT, 30 Dec 2026. Needs Abdallah's approval. Nothing live was changed.

## The rule

1. **Google Ads links:** rely on auto-tagging (Google adds `gclid` itself). Do not add UTM tags to live ad links for now: Google says that when both are present, GA4 uses the `gclid` information for source and medium. This also avoids a change to the ads.
2. **Every social, email and listing link we post:** add the tags below.
3. **Never tag links between our own pages.** A tag on an internal link can hide where the visitor really came from.
4. **Lowercase English only, hyphens between words,** also for Arabic posts. No names, phone numbers or emails in a tag.

| Tag | Meaning | Allowed values |
|---|---|---|
| `utm_source` | Where the link is | `facebook`, `instagram`, `youtube`, `email`, `bing-places`, `apple-maps`, or the directory's name |
| `utm_medium` | Type of link | `social`, `email`, `listing` |
| `utm_campaign` | Topic and month | `eqao-guide-2027-01` |
| `utm_content` | Language and format | `en-post`, `ar-post`, `en-reel`, `ar-reel`, `en-short`, `ar-short`, `en-bio`, `ar-bio` |
| `utm_term` | Not used | leave out |

`facebook` and `instagram` here mean normal posts. Meta Ads links are not covered.

## Ready examples (EQAO guide; use only after the page is live)

```
https://successpathmentors.net/en/blog/eqao-parent-guide?utm_source=facebook&utm_medium=social&utm_campaign=eqao-guide-2027-01&utm_content=en-post
https://successpathmentors.net/ar/blog/eqao-parent-guide?utm_source=facebook&utm_medium=social&utm_campaign=eqao-guide-2027-01&utm_content=ar-post
https://successpathmentors.net/en/blog/eqao-parent-guide?utm_source=instagram&utm_medium=social&utm_campaign=eqao-guide-2027-01&utm_content=en-reel
```

## What the website code shows (commit fc7587f, read-only)

- The site reads all five UTM tags and adds them to its lead events (`src/lib/analytics/attribution.ts`).
- The redirects read in `src/proxy.ts` (www, old addresses, merged city pages) keep the tags.
- Lead events are sent only after the visitor accepts cookies, so tagged visits will also be under-counted (see Action #56).
- If a visitor accepts cookies on a later page, the site's own copy of the tags is lost, because it is read from the page open at that moment.
- **The WhatsApp trial message says nothing about the source** (`src/lib/whatsapp.ts`). The Ontario trial button opens WhatsApp, so the team cannot tell an ad lead from any other lead.

## Proposal that needs a yes: source code in the WhatsApp message

Add one short last line to the trial message, English and Arabic, for example `Ref: ON-ADS`, `Ref: FB` or `Ref: WEB`. The team copies it into the trial sheet. This would give the number we are missing: cost per booked trial from Google Ads. The code would hold no personal data. A visitor can delete the line, so counts would be approximate. The effect on the cookie rules needs a check before building.

## Still to check

- Auto-tagging is on in Google Ads (Admin, Account settings). Read-only, at a Monday or Thursday check.
- Which page the ads open. The tracker disagrees: Action #5 says `/en/landing/ontario`, Question Q32 says the homepage. Action #96 (keyword to page map) waits for this.

Sources: Google's help pages, read through search extracts: [Traffic-source dimensions, manual tagging and auto-tagging](https://support.google.com/analytics/answer/11604890), [About auto-tagging](https://support.google.com/google-ads/answer/3095550).
