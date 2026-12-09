# The cadence layer — from drafts to delivered

The pipeline's job ends at a verified draft. But a GTM engine isn't done when
the artifact exists — it's done when the artifact is delivered, followed up,
and reconciled. This doc covers the layer I ran on top of the pipeline:
dispatch, verification, follow-up state, and incident response.

## Operating model

- **Nothing auto-sends.** Every dispatch is a human-gated tranche: the
  operator picks the batch and confirms the go; the layer executes one send
  at a time. The automation never fires a send on its own.
- **Every send is verified.** Pre-send: recipient, subject, and body read
  back from the compose. Post-send: confirmation plus the thread's message
  count incremented by exactly one, with the sent text visible in the
  thread. A send that can't be read back is treated as not-sent.
- **Drafts are the source of truth.** Sending never rewrites a body — it
  dispatches the existing draft verbatim. A missing or mismatched draft is
  skipped and flagged, never rebuilt on the fly.

## The follow-up state machine

| State | Rule | Action |
|---|---|---|
| Original only, ≥72h old | first touch | follow-up #1 (bump) |
| Follow-up #1 sent, ≥72h, no reply | second touch | follow-up #2 (once-more + referral ask) |
| Any human reply | live conversation | exit the machine — personal reply, no templates |
| Rejection received | closed | skip, log |
| Bounce / DSN received | dead address | skip, add to do-not-retry |
| Follow-up #2 already sent | done | skip — a third touch is spam |

Greeting names the person when the thread has one, else a functional
fallback. Recipients, threading, and attachments are never touched.

## Deliverability hygiene

- **Bounce taxonomy as data.** Every non-delivery report is classified
  (nonexistent group, DNS failure, policy block) and feeds a do-not-retry
  list — a dead address never gets a second attempt.
- **Recipient verification before first dispatch.** Cold-pool sends ran at a
  93% correct-recipient rate (51/55 verified before firing); the misses were
  caught by the per-row check, not by bounce reports.
- **One-day peak: 80+ dispatches, each verified in-thread.** The constraint
  isn't sending speed; it's verification depth.

## Post-mortem: 27 duplicate sends in 11 minutes

**Symptom:** five recipients received the same follow-up 4–8 times each (27
extra copies total), all within one 11-minute window.

**Root cause:** batch dispatches were driven by an automation loop that
timed out on slow page renders and retried. The retry had no memory of the
sends the first pass had already completed — each pass re-fired the whole
batch. Per-send confirmation existed, but nothing reconciled batch state
across passes.

**Fix:** one thread per pass, no retry loops; a pre-send guard that counts
existing follow-up messages in the opened thread and skips if any exist;
post-send reconciliation (count must go from n to n+1, exactly once); and
apology notes to every affected thread, owned plainly ("a glitch sent
duplicates; treat this note as the real one").

**Lesson:** *a send is a side effect, and side effects need idempotency
keys. Batch state must live in the system of record (the thread), not in
the automation's memory — a guard that reads state immediately before
acting is worth more than any retry policy.*

## Why this is GTM engineering

| Cadence layer | The GTM system it mirrors |
|---|---|
| T1/T2 state machine on 72h rules | Sequence cadences with stage-based timing |
| Revert/reject/bounce exit paths | Reply detection + suppression lists |
| Do-not-retry list from bounce taxonomy | Deliverability hygiene |
| Per-send verification + reconciliation | Delivery tracking / message-level QA |
| Human green-light per tranche | Send approval workflow |
