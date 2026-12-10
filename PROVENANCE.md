# Provenance: Delaware 153rd General Assembly (2025-2026)

This repo is the archive of one finished legislative session: **Delaware 153rd General Assembly (2025-2026)**
(OpenStates session id `153`, 2025-01-14 to 2026-06-30). It holds only that session's folder:

    country:us/state:de/sessions/153/

| | |
|---|---|
| Bills | 1,299 |
| Bills with roll-call votes | 1,047 |
| Roll-call votes | 4,120 |
| Bills with extracted text | 1,299 |
| Checked against | OpenStates' API (2026-12-10): 1,299 bills, every one here, and no action at OpenStates newer than this repo's latest (2026-10-30). Votes not compared (no OpenStates export of this session); this repo has 4,120 |
| Seeded | 2026-12-06: 1,296 bills copied unchanged from [`govbot-history/de-legislation-data`](https://github.com/govbot-history/de-legislation-data) @ [`e3b83fe1`](https://github.com/govbot-history/de-legislation-data/tree/e3b83fe14911fed9caf65724ca5d21d4b3ec67ce) ([SEED.md](SEED.md)) |
| Scraped | daily, 2026-12-07 to 2026-12-09 (3 runs, all green), on GitHub-hosted runners: OpenStates' `de` scraper, `bills`; the last run [48366793468](https://github.com/govbot-archive/de-153-scraper/actions/runs/48366793468) |
| Raw scrape | [`govbot-archive/de-153-scraper`](https://github.com/govbot-archive/de-153-scraper) @ [`6eecbcaf`](https://github.com/govbot-archive/de-153-scraper/tree/6eecbcafa8bad525576a10ee9e541870348e8580) (the last) |
| Formatted | after each scrape, by Govbot's formatter (`actions/format`); the last run that changed data: [48384768719](https://github.com/govbot-archive/de-153/actions/runs/48384768719), at [`41f030e5`](https://github.com/chihacknight/govbot/tree/41f030e5b1d7cf3e9aca057811199b98a8ead9ff) |
| Moved here | 2026-12-10: this repo from `govbot-data/de-153`, the scraper repo from `govbot-openstates-scrapers/de-153-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a daily pair ([chihacknight/govbot#449](https://github.com/chihacknight/govbot/pull/449)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/de-153-scraper` and `govbot-data/de-153`.
- Before the first scrape, the session's folder was copied unchanged from `govbot-history/de-legislation-data` (SEED.md),
  so its bills' earlier action and vote logs carry on here with their `first_seen` dates.
- The scraper ran daily from 2026-12-07 to 2026-12-09, after the session had ended; after each run the formatter
  wrote what was new into this repo. `first_seen` says when Govbot saw an item, not when it happened (every
  action and vote carries its own date): 2025-11-27 to 2026-12-07 here.
- The extract-text workflow downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
