# Delaware legislature: 153rd General Assembly (2025-2026) (153)

**A finished legislative session, archived.** 2025-01-14 to 2026-06-30 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped daily by Govbot from 2026-12-07 to 2026-12-09, after the
session had ended, until it was archived. It was `govbot-data/de-153` until it moved here; its git history is
those scrapes and the text extraction after them.
Before the first scrape, the session's bills were copied in from Govbot's older repo
(`govbot-history/de-legislation-data`, see [SEED.md](SEED.md)), so its record goes back to 2025-11-27.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrapes it was built from | [govbot-archive/de-153-scraper](https://github.com/govbot-archive/de-153-scraper) |
| Its record before the seed | [govbot-history/de-legislation-data](https://github.com/govbot-history/de-legislation-data) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- None known.

## Layout
`country:us/state:de/sessions/153/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first saw it (2025-11-27 to 2026-12-07 here; see PROVENANCE.md).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
