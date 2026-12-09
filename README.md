# JobPilot 🛩️ — I built a GTM engine, then pointed it at my own job hunt

> GTM engineers build the machine: lead gen → enrichment → scoring → outreach → CRM sync → observability. I built that machine and aimed it at the hardest sale there is — **getting hired**. This is the public story of the n8n pipeline I ran daily for 6 weeks. The full implementation lives in a [private repo](https://github.com/whoisvishesh/jobpilot).

---

## The outcome

![The funnel](diagrams/funnel.svg)

The funnel is **cycle 1** (Oct 26 → Dec 3, from the archived tracker). The shape is the point: **a scope gate kills 60% of fetched jobs before a single token is spent**, and the machine's output isn't applications — it's a 44-job hot list and **33 ready-to-send packages** (tailored resume + drafted outreach, every one human-reviewed). Applying is a human decision by design: the board reset on Dec 3 started cycle 2, and the ready queue carries forward.

| Operations behind the funnel | |
|---|---|
| **2,900+** n8n executions | every job is its own sub-workflow run — one bad JD can't kill a batch |
| **234** full job descriptions extracted | JSON-LD + page scraping, entity-decoded |
| **1,015** errors logged → triaged | grouped by cause, attributed to the failing node, zero unhandled in the last 24h of operation |
| **80+** follow-ups dispatched in one day | human-gated tranches of existing drafts, every send verified in-thread |
| **0** emails auto-sent. Ever. | drafts only; guessed recipients are labeled and never stored |

## How it works

```
FETCH    9 sources → dedupe (URL, then company|title) → land on the board
GATE     LLM scope verdict first — out-of-scope jobs never touch paid scoring
SCORE    fitScore + atsScore + missing skills + summary, tiered Ready/Maybe/Low
TAILOR   resume rewritten in LaTeX per JD → compiled → one-page check
POC      hiring-manager discovery → email verification → careers@ fallback (labeled "guessed")
DRAFT    2 outreach framings per job, house style recorded from my real sent mail
AUDIT    checklist gate before a row is marked ready
```

Full detail: [LLD: the pipeline stage machine](docs/LLD-pipeline.md)

## The system

![HLD](diagrams/hld.png)

Three planes: **Acquisition** (the n8n orchestrator — 9 source families, one sub-workflow execution per job), **Decision & outreach** (scope gate → scoring → LaTeX tailoring → POC discovery → Gmail drafts, unsent), **Ops** (zero-dependency Node.js dashboard: board, error triage, run analytics, Slack bot, two-way Sheets sync). Design rationale: [HLD.md](docs/HLD.md)

## The real workflows — not slideware

The diagram above is the system; these are the actual editor graphs. Same stages, real wiring:

| Orchestrator — 30 nodes: 9 sources merge, then fan out | Per-job sub-workflow — 32 nodes, 3 AI agents |
|---|---|
| ![orchestrator canvas](screenshots/workflow-orchestrator.png) | ![process-one-job canvas](screenshots/workflow-process-one-job.png) |

Left: rejections from Gmail sync back onto the tracker, ATS boards / WWR / HN / LinkedIn feeds merge into one deduped stream, and every surviving job becomes its own execution (the source of those 2,900+ runs). Right: one job's full journey — JD extraction → scope gate → scoring matrix → resume rewrite → LaTeX compile → one-page check → Gmail draft → tracker write.

## Operating it

| The board — match tiers, human-in-the-loop apply | The pipeline view — per-stage, per-job state | Error triage — grouped by cause |
|---|---|---|
| ![board](screenshots/board.png) | ![pipeline](screenshots/pipeline.png) | ![errors](screenshots/errors.png) |

More in [screenshots/](screenshots/) — run analytics (runs.png).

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

## What running it taught me

Daily operation broke it in ways no tutorial covers — full post-mortems in [INSIGHTS.md](docs/INSIGHTS.md):

1. **LLM gateway fell over under parallel load** → sequential batch scorer, 45s per-row timeouts. 226-row backlog cleared at ~9 jobs/min.
2. **Drafts went out with no recipient** → the Gmail node read `options.sendTo` only; the parameter sat one level up, silently ignored. Caught by auditing 38 draft records against Gmail (32 verified, 6 ghosts repaired).
3. **A 6,371-job source quietly shrank to ~1 per run** → a `FRESH_HOURS = 48` filter contradicted its own 30-day comment. Fail-closed bugs are invisible until you diff against raw source data.
4. **Reasoning models ate the token budget before writing** → `reasoning_content` consumed 1,200–1,600-token caps, returning empty extractions. Gate before you score.
5. **Config drift broke scoring silently** → two data-table nodes lost their parameters; every run "succeeded" while writing nothing. The fix came from the error telemetry the system was already logging.

## The cadence layer — drafts → delivered

A draft isn't a finish line. On top of the pipeline runs a dispatch and
follow-up layer: human-gated tranches of existing drafts, every send
verified in-thread, a 72h follow-up state machine with revert/reject/bounce
exit paths, and a do-not-retry list built from bounce taxonomy — including
one honest post-mortem where a retry loop fired 27 duplicate sends, and the
idempotency lesson that came out of it.

Full detail: [The cadence layer](docs/OUTREACH.md)

## Safety by design

- **Nothing auto-sends.** Gmail drafts only; recipient review is a human step.
- **Sends are human-gated.** Dispatch happens only on explicit go, one tranche at a time, each send verified in-thread.
- **Guessed recipients are never stored** — labeled `guessed — verify`, prefill only.
- **Manual tracking columns are sacred** — automation never touches applied/rejected status.
- **Changes ride staging** with a diff; production promotion requires typing `PUSH TO PROD`; every push is backed up first.

---

**Vishesh Chintan** · Product Manager → GTM Engineering · [LinkedIn](https://linkedin.com/in/visheshchintan) · vishesh.chintan1206@gmail.com
