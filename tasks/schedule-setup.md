# Scheduled tasks to create (repo: SuccessPathMentors/SPM-SEO-daily)

All context lives in this repo and the tracker, so any new chat can create these in one step.

## 1. SPM SEO daily run
- When: every day 9:00 AM Eastern (`CRON_TZ=America/New_York 46 8 * * *`)
- Prompt: Read AGENTS.md and tasks/daily.md and do the daily run exactly as written. The tracker (Google Sheet id 14VLRM_ugBiTIIBg7emCIQob_6ToE3Ew8rar8r5eZEGg) is the reporting source: read it first, update it last. Do alone: reads, tracker updates, indexing requests, link research, drafts, safe technical fixes, approved changes. Ask first (one approval list) for anything else. Never change Google Ads on this run. Log in state/run-log.md and push.

## 2. SPM weekly report
- When: Monday 10:00 AM Eastern (`CRON_TZ=America/New_York 38 9 * * 1`)
- Prompt: Read AGENTS.md and tasks/weekly-monday.md and tasks/google-ads-pm.md and produce the weekly report as written. Read-only on Google Ads. Gmail draft only, never send.
