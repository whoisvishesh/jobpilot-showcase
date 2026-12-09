# High-Level Design — JobPilot

**Status:** production (running daily Oct 26 → Dec 3, 2026) · **Owner:** Vishesh Chintan

## 1. What it is

An end-to-end job-hunt pipeline that behaves like a GTM funnel: aggregate leads (job postings) from every free channel, enrich and qualify them with an LLM, produce personalized outreach artifacts (tailored one-page resume + two email framings per job), track everything in a CRM (Google Sheets), and operate it all from a console with real observability — without ever auto-sending an email.

## 2. Component map

```
┌─────────────────────────── ACQUISITION (n8n) ───────────────────────────┐
│  Main orchestrator "Job-Automation (2026)"                              │
│  ├─ LinkedIn guest search (free, 4 pages, HTML entity decode)           │
│  ├─ ATS boards: 25+ Greenhouse / 3 Lever / 4 Ashby JSON APIs            │
│  ├─ RemoteOK · Remotive · Himalayas (keyless JSON)                      │
│  ├─ WeWorkRemotely (RSS/text) · Hacker News "who is hiring?" (Algolia)  │
│  ├─ Google Jobs via SerpAPI (free tier, 100 searches/month, ride-along) │
│  └─ Direct-post intake: paste text / link / screenshot (dashboard+Slack)│
└──────────────┬──────────────────────────────────────────────────────────┘
               │ Execute Workflow × N (async fan-out, one run per job)
┌──────────────▼──────────── DECISION & OUTREACH (sub-workflow) ──────────┐
│  AI gate (scope verdict → fit + ATS scores + summary + missing skills)  │
│  Tailor agent (resume → LaTeX per JD) → latex-compiler → one-page gate  │
│  POC discovery → verification → careers@ fallback (labeled)             │
│  Email composer (3 recorded formats → 2 framings per job) → Gmail draft │
│  Tracker writer (Sheets append + data-table upsert)                     │
└──────────────┬──────────────────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────── OPS (dashboard) ─────────────────────┐
│  server.mjs (Node 22, zero npm deps) + public/index.html                │
│  ├─ Board UI: match tiers, filters, bulk apply/skip, draft modal        │
│  ├─ Pipeline engine: FETCH→GATE→TAILOR→POC→DRAFT→AUDIT stage machine    │
│  ├─ Errors-by-cause triage · run analytics · Pilot chat                 │
│  ├─ Slack bot (Socket Mode, zero deps): intake, draft, run summaries    │
│  └─ Board ↔ Google Sheets two-way sync (upsert + status mapping)        │
└─────────────────────────────────────────────────────────────────────────┘

Supporting: latex-compiler container (local, free) · GLM-5.3-Flash via
OpenAI-compatible gateway (swappable by env) · error-logger workflow
attached to every workflow via n8n settings.errorWorkflow.
```

## 3. Data stores

| Store | Role |
|---|---|
| n8n Data Table `job_tracker` | the board: 35 columns (link, scores, JD, POC, stage, draftId…) |
| n8n Data Table `job_errors` | ops log: failing node + exact message + execution link |
| Google Sheet "(Inventory) Job-Hunt '26" | human CRM; two-way sync with the board |
| Google Drive | master resume source (LaTeX) + tailored PDFs |
| Gmail | drafts (never sent) + rejection-email detection |

## 4. Key flows

### 4.1 Daily run (manual trigger)
`Job Search Config → fan out all source branches → dedupe → per-job sub-executions → board fills → run summary to Slack (new count, sub runs, errors)`.

### 4.2 Per-job sub-workflow
`trigger → fit gate (verdict, dual scores) → tailor agent → LaTeX compile → one-page check → POC → email composer (formats A/B/C → two framings) → Gmail draft → tracker write`. Every AI node has an error branch → `job_errors`, so one bad job never kills a run.

### 4.3 Direct-post intake
Paste (text/link/screenshot) → shortlink resolve → one LLM extraction (JSON mode, vision fallback) → synthetic link key when no URL exists (`direct:<hash>`) → dedupe (URL → company|title → POC email) → outreach mode reuses the poster's own words.

### 4.4 Board ↔ Sheet sync
Board→Sheet upserts standard fields keyed by Job URL; Sheet→Board fills POC/YOE for known rows. Landing of sheet-only rows is flag-controlled. Full detail: [LLD-sync.md](LLD-sync.md).

### 4.5 Failure path
`settings.errorWorkflow` → "Run Error Logger" captures workflow, node, message, stack head, execution link for **any** failed execution; the sub also logs per-job rows. The console groups errors by root cause (e.g. "Gateway timed out", "node has issues") and can re-run affected jobs.

## 5. Non-functional choices

- **Free-first.** LinkedIn guest scraping instead of Apify; keyless ATS APIs; local LaTeX; free LLM tier with budgeted SerpAPI (100 searches/month shared between Google Jobs and POC discovery).
- **Zero-dependency ops plane.** The dashboard is Node core only — no npm supply chain; Slack uses native WebSocket (Socket Mode), so nothing is exposed publicly.
- **Everything swappable.** LLM endpoint/model via env; the dashboard treats the gateway as plain OpenAI-compatible `/chat/completions`.
- **Human-in-the-loop by construction.** Drafts, recipients, and tracking status all pass through the human.
