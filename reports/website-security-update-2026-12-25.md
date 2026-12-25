# Website security update, 25 Dec 2026 (ready, not live)

**Why:** Hostinger emailed on 20, 21, 22 and 23 Dec. Its 23 Dec scan found 9 critical and 112 high issues in the website's packages.

**What I checked:** the site runs Next.js 16.2.6. Published advisories for that version include critical remote code execution flaws in image optimisation ([AVIF](https://github.com/advisories/GHSA-2xp9-vwfh-vxw4), [SVG](https://github.com/advisories/GHSA-2464-fhr4-w9xw)). The site uses that feature with AVIF turned on. It only accepts images from our own site and YouTube thumbnails, which should limit the risk. I found no sign of an attack, but I have no access to the server or its logs.

**Update:** Next.js 16.5.3, plus compatible updates of other packages. Patch: `reports/patches/2026-12-25-nextjs-security-update.patch` (only `package.json` and `package-lock.json`; applies to website commit fc7587f).

| Check | Before | After |
|---|---|---|
| Critical / high / all issues, production packages (npm audit) | 3 / 17 / 31 | 0 / 10 / 12 |
| Tests passed / failed | 846 / 17 | 846 / 17 (the same 17) |
| Lint errors | 16 | 16 (the same) |
| Production build | OK | OK |
| 495 addresses: status, redirects, titles, metas, canonicals, language tags, schema, visible text | | No differences |

`npm ci` fails on the website's current lock file (out of sync). The patch fixes that too.

**Not checked:** the live site, a real sign-up, sending email, and the Hostinger build. Pages were compared as HTML, not by eye.

**Left after this:** 10 high issues in the chat widget (n8n), nodemailer and zod. They need larger version changes, so they are a separate job.

**To apply after a yes:** in the website repo run `git apply` with the patch, push to `main`, then check the home page, one Arabic page, the contact form and `/register`. To undo, revert the commit.
