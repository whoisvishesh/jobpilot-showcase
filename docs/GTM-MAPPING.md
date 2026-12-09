# JobPilot → GTM Engineering: the mapping

I'm a PM moving into GTM engineering. Instead of claiming transferable skills, I built the actual system a GTM engineer builds — and pointed it at my own job search. Every module below exists in production, ran daily for 6 weeks, and has telemetry behind it.

| # | JobPilot module | GTM equivalent | What it proves |
|---|---|---|---|
| 1 | 9 free source families (LinkedIn guest API, 25+ ATS boards, WWR, HN, RemoteOK, Remotive, Himalayas, SerpAPI Google Jobs) | Multi-channel lead generation | You don't need paid data vendors — you need parsing discipline and rate-limit respect |
| 2 | JD extraction (JSON-LD, page scraping, entity decode), YOE regex parsing, logo enrichment | Lead enrichment | Enrichment quality gates everything downstream |
| 3 | LLM scope-verdict **before** scoring; fit + ATS dual scores; tiering ≥70/50 | AI lead qualification & scoring | Spend budget on qualified leads only; dual signals beat one |
| 4 | Slack pings at fit ≥ 80; run summaries to a channel | Signal-based routing & alerts | The "AE" (me) sees hot leads in minutes, not at review time |
| 5 | POC discovery + email verification + careers@ fallback labeled "guessed" | Contact enrichment & verification | Verification before use; guesses are labeled, never stored |
| 6 | Tailored one-page LaTeX resume per JD + two email framings (application + cold intro), house style recorded from real sent mail | Hyper-personalized outreach at scale | Personalization that survives the "is this AI?" sniff test — voice guard, honest limits, no template smell |
| 7 | Google Sheets two-way sync, status mapping, upsert-by-key | CRM as source of truth | The CRM stays human-editable; the machine respects manual columns |
| 8 | Direct-post intake (text/link/screenshot via dashboard or Slack bot) | Signal capture from dark social | Real leads arrive as forwards and posts — build the intake path |
| 9 | 1,015 errors triaged, grouped by cause, node-level attribution | RevOps observability | If you can't attribute a failure to a node, you can't run a system at scale |
| 10 | Zero-dep dashboard + Socket Mode Slack bot (nothing exposed publicly) | GTM infra that security will approve | No public webhooks, no npm supply chain, env-first secrets |
| 11 | Staging clones, diffed promotions, `PUSH TO PROD` typed confirmations, pre/post backups | Change management for revenue systems | GTM systems change weekly; deployments need the same rigor as code |
| 12 | Budget enforcement: 100 SerpAPI searches/month shared across Google Jobs + people-search; 6h caches; per-row LLM timeouts | Cost control on per-contact APIs | GTM infra dies by a thousand API bills — budgeting is a feature |

## The one-paragraph version

> Most "AI outreach" demos generate plausible spam. This system does the unglamorous 90%: sourcing from channels that don't require vendors, deduplicating, qualifying before spending, verifying before addressing, enforcing a one-page artifact at the PDF level, syncing a CRM without clobbering human edits, triaging its own failures with node-level attribution — and refusing to auto-send. That's the job of a GTM engineer: build the boring rails that make the flashy 10% reliable.

## What I'd bring to a GTM team, concretely

- **I've run the loop end-to-end**: built it, broke it, triaged 1,015 failures, and kept it running daily for 6 weeks on free tiers.
- **I treat LLMs as pipeline components**, not magic: verdict-first prompting, token budgeting per stage, timeout isolation, output validation (JSON mode with plain-text retry).
- **I design for the human in the loop**: drafts not sends, labeled guesses, manual columns the machine never touches.
- **I instrument everything**: every run, error, and artifact is queryable — the ops console is where I live.
