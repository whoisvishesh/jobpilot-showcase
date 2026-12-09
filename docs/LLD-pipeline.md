# LLD — The Pipeline (stage machine + sub-workflow)

## 1. Two engines, one design

The system runs the same logical pipeline in two places:

1. **n8n sub-workflow** ("Process One Job") — the production engine: one execution per job, fired async by the orchestrator or on-demand from the dashboard/Slack.
2. **Dashboard stage machine** (`server.mjs`: `stageFetch → stageGate → stageTailor → stagePoc → stageDraft → stageAudit`) — the agentic engine used for on-demand runs; it orchestrates the same building blocks and adds per-stage timeouts and idempotent re-runs.

## 2. Stage detail

### FETCH
- Sources fan out from a single config node (single-output — see war story #6 in INSIGHTS).
- LinkedIn guest search: 4 pages (`start=0..75`), regex parse, HTML entity decode; 48h lookback + remote filter.
- ATS boards: public JSON from 25+ Greenhouse, 3 Lever, 4 Ashby tenants + RemoteOK + Remotive + Himalayas; a 720h collection window (48h here once silently dropped 6,371 jobs to ~1 — INSIGHTS #3).
- WWR: text feed parse. HN: Algolia search → thread pick by title → comment parse (formats vary wildly; `/` arrives as `&#x2F;`).
- Google Jobs: SerpAPI ride-along, 1 search per run, link recovered from `apply_options[0].link` (`source_link` after the empty-link upsert collapse bug).
- **Dedupe:** by `link`, then by `company|title` — the same role posted 3× collapses; junk rows (null link/title) are swept hourly.

### GATE + SCORE
- **Verdict first.** One LLM call returns a strict JSON: scope verdict (not-PM / wrong-YOE / outside-region → reject without spending scoring effort), then `fitScore`, `atsScore`, `summary`, `missingSkills`, `hook`, `proofPoints` (from the actual resume), and outreach fields.
- YOE is parsed from the stored JD (regex `N–M years` / `N+ years`); senior-family titles imply > 5.
- Tiering: ≥ 70 ready · 50–69 maybe · < 50 skip. Slack alert at ≥ 80.
- **Manual drafts always pass the gate** — the click is the intent.

### TAILOR
- Second agent rewrites the master resume LaTeX for this JD (typed format, honest limits).
- Local `latex-compiler` container compiles; the HTTP response's `X-PDF-Pages` header enforces **one page** — a hard stop, not a prompt instruction.

### POC
- Hiring-manager discovery (name/title/email), email verification before use; careers-email fallback fetches the company site (`/careers`, `/contact`) and is **labeled `guessed — verify`**, never stored as a real address.
- Cached 6h per company; SerpAPI people-search shares the 100/month budget with Google Jobs.

### DRAFT
- Three recorded email formats (A: application · B: POC outreach · C: cold intro) captured verbatim from real sent mail — voice guard bans third-person AI-isms.
- **Two framings per job**: the AI-composed primary + a deterministic re-framing into the alternate format (no extra LLM call). Both land as Gmail drafts, never sent.
- HTML conversion: numbered lists stay continuous (blank lines don't restart the list), bold labels, house signature appended; model sign-offs stripped.
- Recipient ladder: verified POC → careers guess (labeled) → blank (recipient filled by hand in Gmail).

### AUDIT
- Checklist gate (scores present, resume compiled, one page, draft exists with recipient or explicit no-recipient) before a row is marked ready.

## 3. Resilience

- Per-AI-node error branches → `job_errors` (job title, company, stage, exact message, execution link).
- Run-level failures captured by an error-logger workflow attached via `settings.errorWorkflow` (must be published to activate).
- Batch scoring path (dashboard): sequential worker, **45s per-row timeout**, 2s inter-row gap — survives gateway rate-limiting that kills parallel fan-out (226-row backlog cleared at ~9 jobs/min).
- One-page enforcement, retry policies on flaky HTTP (LinkedIn 4×/5s, latex 6×/4s), junk-row sweeps.

## 4. Idempotency & keys

- `link` is the primary key everywhere; percent-encoded variants are normalized before matching (`normLink`).
- Direct posts without any URL get a synthetic key: `direct:<sha1(company|title)[0:16]>` — dedupe/markDone/prune keep working with no link at all.
- Duplicate intake merges into **empty fields only** — never clobbers scores/status/drafts.
