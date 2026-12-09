# LLD — Board ↔ Google Sheets two-way sync

## Why two stores

The n8n data table is the machine's fast board (dedupe keys, scores, stages). The Google Sheet is the human CRM — sortable history, manual edits, the inventory of record. The sync makes the Sheet authoritative for history while the board stays the working surface.

## Board → Sheet (every sync run)

- Read the full board (`Sheet1!B1:T400` widened read on the sheet side).
- Upsert by **Job URL** — never append duplicates. Source is stored as a bare token (`linkedin`, `wwr`, `hn`, `google`, `ats`, `direct`).
- Standard fields written: title, company, URL, JD (truncated), status, fit/ATS scores, summary, missing skills, POC name/title/email, posted date, Gmail draft id.
- Gmail-draft state is mirrored into the sheet's Gmail Draft column so the CRM shows what exists in Gmail.

## Sheet → Board (the bridge)

For each sheet row, match the board by URL:

- **Known row** → fill only what's missing: POC name/title/email, and `yoeEstimate` parsed from the stored JD (`N–M years` → midpoint, `N+ years` → N).
- **Sheet-only row** → *landing* is **flag-controlled** (`LAND_SHEET_ONLY`). It exists because after a board reset, every historical sheet row looks "new" and would re-flood the board. Status mapping on landing:

  | Sheet status | Board status |
  |---|---|
  | Draft Created | processed |
  | Applied / Rejected / closed | done |
  | Archived (>48h) | archived |
  | Skipped | skipped |
  | anything else | processing |

- Landing is currently **paused** (deliberate, after the Dec 3 reset) — POC/YOE fills still run.

## Operational notes

- Sync is triggered after every run, after housekeeping sweeps, and manually from the console.
- Sheet reads are quota-shared across the Google project — the sync reads once per run, not per row.
- Column indexes are positional and documented in the bridge code (r0 Title … r18 Source) — schema changes are made in one place.
- Every workflow change ships via staging clone + `PUSH TO PROD` with pre/post backups.
