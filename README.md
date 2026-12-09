# JobPilot 🛩️ — I built a GTM engine, then pointed it at my own job hunt

> **The pitch:** GTM engineers build the machine — lead gen → enrichment → scoring → outreach → CRM sync → observability. I built exactly that machine and aimed it at the hardest sale there is: getting hired. **6 weeks, 749 jobs, 2,900+ workflow executions, one person, free tiers, and 0 emails ever auto-sent.**

This is the public write-up of **JobPilot**, an agentic job-hunt pipeline I run daily on n8n. The full implementation (sanitized n8n workflow exports + the zero-dependency ops dashboard) lives in a private repo — this one tells the story and shows the work.

---

## The numbers (Oct 26 → Dec 3, 2026 — all real)

| | |
|---|---|
| **749 jobs** aggregated & deduplicated | from 9 source families: LinkedIn, Google Jobs, 25+ ATS boards (Greenhouse/Lever/Ashby), WeWorkRemotely, Hacker News, RemoteOK, Remotive, Himalayas, direct-post intake |
| **2,900+ workflow executions** | fan-out architecture — every job is its own sub-workflow run |
| **301 jobs LLM-scored** | dual scores (fit + ATS coverage); 143 ≥ 70, 44 ≥ 80 → auto-Slack-alerted |
| **33 tailored Gmail drafts** | LaTeX resume re-written per JD, compiled to a one-page PDF, attached — every draft human-reviewed |
| **1,015 errors logged → triaged** | grouped by cause in the ops console; attribution down to the failing node |
| **234 full job descriptions** extracted & stored | JSON-LD + page scraping with entity decoding |
| **0 emails auto-sent. Ever.** | drafts only; guessed recipients are labeled and never stored |

---

## What it does

```
FETCH          9 sources → dedupe (URL, then company|title) → land on the board
GATE + SCORE   LLM scope-verdict first (don't spend tokens on out-of-scope jobs),
               then fitScore + atsScore + missing skills + summary
TAILOR         resume rewritten in LaTeX for this JD → compiled → one-page check
POC            hiring-manager discovery → email verification → careers@ fallback (labeled "guessed")
DRAFT          2 email framings per job (application + cold intro), house style
               recorded from my real sent mail — never the AI's generic voice
AUDIT          checklist gate before a row is marked ready
```

Every stage is idempotent, re-runnable, and logged.

## Architecture

![JobPilot HLD](diagrams/hld.png)

Three planes: **Acquisition** (the n8n orchestrator fans out one sub-workflow execution per job), **Decision & outreach** (scope gate → scoring → LaTeX tailor → POC discovery → Gmail drafts, unsent), and **Ops** (a zero-dependency Node.js dashboard: board, error triage, run analytics, Slack bot via Socket Mode, two-way Google Sheets sync).

Deep dives: [HLD.md](docs/HLD.md) · [LLD: the pipeline stage machine](docs/LLD-pipeline.md) · [LLD: board↔sheet sync](docs/LLD-sync.md)

## What it looks like

| The board — match tiers, one-click apply | The agentic pipeline — 6 stages, per-job audit |
|---|---|
| ![board](screenshots/board.png) | ![pipeline](screenshots/pipeline.png) |

| Error triage grouped by cause | Run analytics |
|---|---|
| ![errors](screenshots/errors.png) | ![runs](screenshots/runs.png) |

## The actual n8n workflows

Not a diagram — the real editor canvases. The orchestrator fans every job out to its own sub-workflow execution (that's where the 2,900+ runs come from):

| Main orchestrator — 30 nodes, 9 sources | Per-job sub-workflow — 32 nodes, 3 AI agents |
|---|---|
| ![orchestrator](screenshots/workflow-orchestrator.png) | ![process one job](screenshots/workflow-process-one-job.png) |

On the right: JD extraction → scope gate → scoring matrix → resume rewrite → LaTeX compile → one-page check → Gmail draft → tracker write. The sanitized, importable exports of both live in the private repo.

## Why this is GTM engineering

| JobPilot | The GTM system it mirrors |
|---|---|
| 9 job sources → one board | Multi-channel lead gen into one pipeline |
| JD extraction + YOE parsing + company enrichment | Lead enrichment |
| Scope verdict → *then* paid scoring | Qualification before you spend on enrichment |
| fitScore/atsScore tiers, Slack pings at ≥ 80 | Lead scoring + signal-based routing |
| POC discovery + verified emails | Contact enrichment (the expensive part, budgeted) |
| Tailored resume + 2 outreach framings per job | Hyper-personalized sequences at scale |
| Google Sheets two-way sync | CRM as source of truth, not a black box |
| Errors grouped by cause, run analytics | RevOps observability & alert hygiene |

Full mapping: [GTM-MAPPING.md](docs/GTM-MAPPING.md)

## War stories (running it daily broke it in ways no tutorial covers)

Full post-mortems in [INSIGHTS.md](docs/INSIGHTS.md). Teasers:

1. **The LLM gateway fell over under parallel load** → replaced per-job fan-out scoring with a sequential batch scorer, per-row 45s timeouts. 226-row backlog cleared at ~9 jobs/min.
2. **Gmail drafts went out with no recipient** → the draft node read `options.sendTo` only; the parameter sat at the top level, silently ignored. Found by auditing 38 drafts against Gmail.
3. **A 6,371-job source was silently reduced to ~1 per run** → a `FRESH_HOURS = 48` filter contradicted its own 30-day comment. Fail-closed bugs are invisible until you diff against raw source data.
4. **Reasoning models eat token budgets before writing** → `reasoning_content` consumed 1,200–1,600-token caps, returning empty extractions.
5. **Config drift broke scoring silently** → two data-table nodes lost their parameters; every sub-run "succeeded" while writing nothing. The fix came from reading the error telemetry the system itself was already logging.

## Safety by design

- **Nothing auto-sends.** Gmail drafts only; recipient review is a human step.
- **Guessed recipients are never stored** — labeled `guessed — verify`, prefill only.
- **Manual tracking columns are sacred** — automation never touches applied/rejected status.
- **Changes ride staging** with a diff; production promotion requires typing `PUSH TO PROD`; every push is backed up first.

---

**Vishesh Chintan** · Product Manager → GTM Engineering · [LinkedIn](https://linkedin.com/in/visheshchintan) · vishesh.chintan1206@gmail.com
