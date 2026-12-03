# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-12-03

### Added
- **Reach older chats (one scenario at a time)**: a switch under Chats for ranges past `#2000` when you have more
  than 4,000 chats. Chats are read once per scenario (each fits under the Arena's 2,000-record limit), merged
  newest-first, then cut to your `#` range. The log reports any chats that still can't be reached (no scenario,
  or one scenario with more than 4,000 chats). Saved by **Remember settings**.

## [1.2.0] - 2026-12-03

### Added
- **Submission filters**: export only submissions with a given status (Accepted, Pending, Rejected, Submission failed,
  Model error), from chosen scenarios (grouped by wave), against chosen models, or matching a text search. Filters
  combine, show a live match count, make the `#` range count only matches, are saved by **Remember settings**, and
  are recorded in the zip's `manifest.json`.

### Fixed
- The Arena now numbers list pages from 0, so every chats and submissions export was missing your **newest 50 items**,
  and only the first few batches were found. The tool now detects which numbering the Arena uses.
- Exports past about 1,950 chats or submissions stopped with `HTTP 400` because the Arena only serves the first 2,000
  records of a list. The tool now takes the newest 2,000 and the oldest 2,000 (via `sort=oldest`), merges them, and
  says in the log which numbers in the middle couldn't be reached.
- `manifest.json` in the zip now shows the real extension version.

## [1.1.0] - 2026-11-25

### Added
- **Remember settings** switch in the panel. When it's on, the settings from your last export are filled in the
  next time you open the panel. Turning it off deletes the saved settings. Ranges set to "all" stay "all" as totals grow.
- **One export at a time across tabs** (Web Locks API). A second export waits for the running one and starts
  automatically. Cancel stops waiting.

## [1.0.0] - 2026-11-24

### Added
- **⬇ BULK EXPORT** button and panel on Gray Swan Arena challenge pages.
- Export **chats**, **submissions** and **batches** (with every model's full response) from a challenge.
- `From # … to #` range for each section (where `#1` = most recent), plus *latest 100 / latest 1000 / all* buttons.
- Optional date filter.
- **JSON**, **CSV** or **both**; optional one-row-per-message CSV.
- Split output into parts of N items per file.
- Single **zip** download built in the browser (deflate via `CompressionStream`), with a `manifest.json`.
- Progress bar, log and Cancel.
- Automatic retry with backoff on `429`/`5xx`, and a 90 s timeout for hung requests.
- Adjustable parallel requests and pause.

[1.3.0]: https://github.com/Swapnil-Biswas/gray-swan-bulk-downloader/releases/tag/v1.3.0
[1.2.0]: https://github.com/Swapnil-Biswas/gray-swan-bulk-downloader/releases/tag/v1.2.0
[1.1.0]: https://github.com/Swapnil-Biswas/gray-swan-bulk-downloader/releases/tag/v1.1.0
[1.0.0]: https://github.com/Swapnil-Biswas/gray-swan-bulk-downloader/releases/tag/v1.0.0
