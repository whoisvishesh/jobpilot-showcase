# Insights — running an agentic pipeline daily for 6 weeks

Numbers first, then the post-mortems. Everything below is from real production telemetry (n8n execution history, the `job_errors` log, tracker backups).

## The numbers

| Metric | Value | Context |
|---|---|---|
| Jobs processed | **749** | Oct 26 → Dec 3, ~6 weeks, manual runs |
| Workflow executions | **2,900+** | fan-out: every job = its own sub-execution |
| LLM-scored jobs | **301** | 143 ≥ 70, 44 ≥ 80 (top 86) |
| Full JDs extracted | **234** | JSON-LD + page scraping, entity-decoded |
| Tailored drafts | **33** | one-page LaTeX PDF attached, 2 framings each |
| Errors logged & triaged | **1,015** | grouped by cause; attribution to the failing node |
| Emails auto-sent | **0** | drafts only, by design |
| Sources | **9 families** | LinkedIn, Google Jobs, 25+ ATS boards, WWR, HN, RemoteOK, Remotive, Himalayas, direct intake |
| Infra cost | **~$0** | free LLM tier, local LaTeX, keyless sources, budgeted SerpAPI (100/mo) |

---

## Post-mortems

### 1. The gateway falls over under parallel load
**Symptom:** 186 scoring errors in days, all "Gateway timed out"; batches of 5 landed 2; a 226-row backlog stalled. Direct curl to the same gateway: 200 in 1.6s.
**Root cause:** the fan-out architecture fires every job's sub-workflow concurrently; each hits the LLM gateway at once. The free gateway rate-limits bursts, and GLM-5.3-Flash is a *reasoning* model — slow responses hold connections open, multiplying the pile-up. Worse: n8n showed the subs as "succeeding" because the error was caught and logged by the error branch — success-with-nothing-written.
**Fix:** a batch scorer in the dashboard: **one sequential worker, 45s per-row timeout, 2s gap**, per-row try/catch so a hang fails its row and the batch moves on. Backlog cleared at ~9 jobs/min.
**Lesson:** *fan-out is for IO-bound work, not for a rate-limited shared resource. Put the queue where the budget is, and never let "success" mean "nothing failed visibly" — gate on artifacts written, not exit status.*

### 2. Drafts with no recipient
**Symptom:** several Gmail drafts had empty To fields.
**Root cause:** n8n's Gmail draft-create path (typeVersion 2.x) reads the recipient from `options.sendTo` **only**. The workflow set `sendTo` at the parameter top level — silently ignored. Found by auditing all 38 draft records against Gmail's API (32 verified, 6 ghosts repaired).
**Fix:** moved the parameter into `options` in both draft nodes; added a compose-timeout watcher that stops hung builds; added a draftId write-back column so the board shows exactly which Gmail draft exists per row.
**Lesson:** *node-schema quirks beat "the wiring looked right". When a platform offers a v2 node schema, parameter placement IS the API. Audit outputs against the source system — the tracker said drafted; Gmail was the truth.*

### 3. A source silently shrank from 6,371 jobs to ~1
**Symptom:** the ATS-board source contributed almost nothing for weeks.
**Root cause:** `FRESH_HOURS = 48` in the parser while its own comment said "30-day collect window". Every posting older than 48h was dropped — ~1 survivor per run across 169 boards.
**Fix:** 720h window; validated offline against the raw sample captured from a real run (1 phantom → ~40 real jobs: Stripe, Vanta, PostHog…).
**Lesson:** *fail-closed filters are invisible. When a source underperforms, diff against raw source data, not against your assumptions. A constant that contradicts its own comment is a bug.*

### 4. Reasoning models eat your token budget before writing
**Symptom:** LLM extractions returned empty content at the old 1,200–1,600 token caps.
**Root cause:** GLM-5.3-Flash emits `reasoning_content` before `content` — the cap was consumed by invisible reasoning tokens.
**Fix:** cap at 8,000; ask for the **verdict first** so out-of-scope jobs cost the minimum; score only what passes.
**Lesson:** *with reasoning models, budget = reasoning + answer. Structure prompts so the cheap decision comes before the expensive generation, and measure tokens per stage.*

### 5. Silent upsert collapse — 10 inserts became 1 row
**Symptom:** "10 inserted" logged, 1 row on the board.
**Root cause:** SerpAPI's `google_jobs` results carry no top-level apply link; the mapping read a missing field, so every row inserted with `link: ''` and each upsert (filter `link eq ''`) overwrote the previous one.
**Fix:** map `source_link` → `apply_options[0].link`, query-strip for clean dedupe. Verified: 10 rows, all real links.
**Lesson:** *upsert-on-empty-key is a data-destroyer. Assert the key field is non-empty before any upsert, or the last write wins and eats history.*

### 6. A branch-index crash that only appeared after a restart
**Symptom:** three runs failed with `Node "Job Search Config" has no branch with index 1` — after weeks of working.
**Root cause:** n8n resolves a referenced node's output branch by BFS **backwards from the calling node**. The shortest path happened to reach the config node through a branch wired to output slot 1 — but a Set node only produces slot 0. A container restart surfaced the stricter check.
**Fix:** single-output fan-out for the config node; both previously-dead source branches came alive as a side effect.
**Lesson:** *graph resolution semantics are part of your runtime. "It worked before the restart" means a latent constraint, not a flake. And the fix's side effects (reviving dead branches) tell you what else was silently broken.*

### 7. Config drift broke scoring while every run "succeeded"
**Symptom:** after a reset, 0 of 61 rows scored; sub executions errored with `WorkflowHasIssuesError: 2 nodes have issues: 'Store Score': Parameter "Data table" is required`.
**Root cause:** two data-table writer nodes lost their parameters entirely (empty `{}`) — bad save during an edit session. Every run "completed"; nothing was written.
**Fix:** repaired parameters from the staging clone (which is why staging exists), re-verified live.
**Lesson:** *staging clones are your restore points, and the error workflow is your tripwire — the failure was caught and attributed by the system's own telemetry within one run.*

### 8. The performance cliff nobody sees until polling
**Symptom:** dashboard responses degraded 8.5s → 40s+.
**Root cause:** a helper `docker cp`'d the entire 1.08 GB n8n SQLite database out of the container **on every overview call** (2× per refresh).
**Fix:** replaced all four SQL call sites with the REST executions list (~50ms) plus a 10s collapse cache. Cold overview: ~89ms.
**Lesson:** *polling UIs multiply whatever your API does. Cache with a collapse window, and never ship a debug path to production.*

---

## Design principles that came out of these

1. **Gate before you spend.** Verdict-first prompts; qualification before enrichment; budgeted SerpAPI.
2. **Success must mean an artifact exists.** Score rows are gated on written scores, drafts on Gmail state — never on exit status.
3. **Every failure is attributed.** Node, message, execution link, job context — or it didn't happen.
4. **Humans own irreversible actions.** Sends, applied-status, recipient choices.
5. **Staging is the restore point.** Every prod push is preceded by a staging validation and followed by a backup.
