# Dream Machine routine self-review — 2026-12-24

## Rotation
`EPOCHDAY % 7 == 0` (20811 % 7 == 0) → tonight's DEEP surface is `routine-self-review`,
overriding slot 4 (`developer-experience` / `cli,tui`), per STEP 1.6.

## Ledger Check
`docs/dream-cycle/LEDGER.md` on `main` is 57 days stale (last row 2026-10-28; `HEAD`
`71d607b` has not moved since 2026-11-06 — `gh api repos/.../pulls?state=closed` shows
10 PRs merged that day, the most recent merge activity in the repo). Ground truth via
`gh api --paginate repos/{owner}/{repo}/pulls?state=all` (132 PRs total; `gh pr
list`/GraphQL still returns HTTP 401/403 in this sandbox, same defect #233 already
disclosed): 73 `dream/*` candidate PRs lifetime — 42 merged / 8 closed-unmerged / 23
open (`pipelineMergeRate = 42/73 = 0.575`). `gh auth status` reports the GH_TOKEN
invalid, but `gh api` itself works fine against the real repo (confirmed with a plain
`gh api repos/ruvnet/dream-machine`) — not `FALLBACK`.

## STEP 1.6 item 1 — score the last forecast
Previous `routine-self-review` row: 2026-12-17 (issue #241, PR #242, still
open/draft/unmerged — read from `origin/dream/2026-12-17-routine-self-review`'s own
committed report, since `main`'s ledger has never carried a self-review row in 8
attempts: #199/#202/#204/#211/#217/#225/#233/#242, 0 merged). Its frozen forecast:
metric `oldestOpenPrAgeDays` of PR #98 ("record 2026-09-08 constellation cycle"),
current value 100 (as of 2026-12-17), predicted **≥107** by tonight (2026-12-24, 7
nights later), because no mechanism in this routine retires an abandoned,
never-eligible candidate.

Measured live tonight: `gh api repos/ruvnet/dream-machine/pulls/98` → still `state:
open`, `merged_at: null`, `created_at: 2026-09-08T07:14:23Z`. `python3 -I -c
"from datetime import date; print((date(2026,12,24)-date(2026,9,8)).days)"` → **107**,
exactly the predicted floor (no intervening close, comment, or CONSOLIDATE touch —
confirmed by the PR's own `gh api .../issues/98/comments` returning zero rows).
**Scored HIT**, cleanly this time: #242's own addition (`oldestOpenPrAgeDays` in
`learningSignals`) is itself still unmerged, so nothing live *reports* 107 yet, but
the forecast was a measurement anyone could reproduce by hand, and it reproduced
exactly. Same structural caveat as every preceding self-review score: a forecast
about a signal that only exists on an unmerged branch cannot yet be read from a live
run, only reconstructed — the real fix for that caveat is not another signal, it is
a human merging one of these PRs, which item 0 below takes a different angle on.

## Deep Dive (STEP 1.6 items 2–3: measure + cluster)
No new non-self-review candidate PR opened since #242 (2026-12-17) through tonight.
The REJECT/INCONCLUSIVE/closed-unmerged window over *new* regular candidates is
empty this week — the fourth consecutive week this exact thing has been true
(#225 2026-12-03, #233 2026-12-10, #242 2026-12-17, now 2026-12-24).

Widening the lens over every open `dream/*` PR, the dominant, measurable fact is
unchanged and sharpening: **0 of 8 self-review PRs have ever merged** (#199 is now
**63 days old**, #202 56, #204 49, #211 42, #217 28, #225 21, #233 14, #242 7 — a
perfectly spaced, perfectly unreviewed weekly queue), and the wider backlog grew
from 22 to 23 open candidates this week with zero merges, zero closes. Six of the
eight prior self-review PRs (#199, #202, #204, #211, #217, #225) each proposed a
*measurement* improvement (zero-merge-streak sourcing, missed-night detection,
cross-branch forecast lookup, a CONSOLIDATE-streak cap, backlog age) — every one of
them correctly diagnosed a real gap, and every one of them is now itself an
instance of the exact problem it was trying to measure: an unreviewed PR sitting in
the queue. **Cluster: resource (human review capacity)** — this is not a diversity
of causes needing the planning/tool/memory/verification/recovery/security taxonomy;
every open `dream/*` PR, self-review and regular alike, shares the identical single
cause. It is the largest cluster for the fourth week running, and now the *only*
cluster with any new instances in it.

## Candidate
A different kind of fix than the last six self-review PRs: not another
measurement, an **escalation behavior**. `packages/compile/src/v2.ts`'s
`v2SelfReview()` gains a new STEP 1.6 item 0, evaluated before item 1: if
`openSelfReviewPrCount` (a new signal, computed the same way as `openCandidateCount`)
is ≥ 3, tonight's self-review does not open a 4th/5th/... self-review PR with yet
another incremental fix. Instead it posts one comment on the oldest still-open
self-review PR stating the count and that PR's age, skips items 2–6, and still
writes the ledger row (`[self-review-escalation]`, `evaluated=no`,
`verdict=INCONCLUSIVE`). Mechanism in one sentence: **when 3+ self-review fixes are
already waiting on a human, stop proposing a 4th and say so loudly instead.**

`packages/ledger/src/index.ts`: `learningSignals()` gains
`openSelfReviewPrCount: number | null`, from a new `SignalOptions.openSelfReviewPrCount`,
computed identically to `reviewBacklogSize`/`openCandidateCount` (`?? null`, so
omitting it is byte-identical to today). `packages/cli/src/index.ts`: new
`parseOpenSelfReviewCount()` (same fail-closed shape as `--open-count` — a
value-less flag or non-integer throws instead of becoming `NaN`), wired into the
`signals` subcommand as `--open-self-review-count N`, plus help text.

Deliberately does **not** touch `reviewBacklogLimit`, `selfReview.everyDays`,
`v2ModeSelection` (CONSOLIDATE/RESEARCH-ONLY/IMPLEMENT/RESEARCH), merge policy, the
ready-for-review predicate, evaluator entrypoints, witness computation, ledger
schema, or `packages/compile/src/index.ts`'s unconditionally-compiled STEP 1.1 text
(a first draft added an `openSelfReviewPrCount` bullet there and broke the "v1
compiles without any v2 section" test by leaking the literal string "STEP 1.6" into
v1-only output — the exact class of defect #242 flagged in its own first draft;
caught by the test suite before this became tonight's final diff, reverted, and the
whole mechanism now lives only inside `v2SelfReview()`, which compiles only when
`selfReview` is configured). The threshold `3` is a new, independent policy
constant — not a change to the existing `reviewBacklogLimit: 6` or `everyDays: 7`
values the constitution protects.

Read all 8 open self-review PRs first (#199/#202/#204/#211/#217/#225/#233/#242) to
confirm no unclaimed angle overlaps: all eight propose measurements or caps on
*existing* mode logic; none proposes an escalation path that stops the self-review
PR count from growing in the first place. No textual overlap expected with any of
them (new STEP 1.6 item 0, inserted once, before the renumbered item 1 — the other
PRs touch items 1–6 or `step11Signals()`, not this insertion point).

## Evaluation Receipt
Real evaluator: `npm test` (`vitest run && node --test scripts/*.test.mjs`), plus
`npm run lint`, `npm run typecheck` (both via `npm run build`'s `tsc`), and
`node scripts/compile-targets.mjs --check` (mirror staleness).

| | Baseline (`71d607b`, parent) | Candidate |
|---|---|---|
| vitest | 908 passed, 2 skipped (28 files) | 915 passed, 2 skipped (28 files) (+7 new, 0 regressions) |
| governance (`node --test`) | 197 | 197 (unchanged) |
| lint / typecheck | clean | clean |
| mirror check (5 targets) | pass | pass (all 5 regenerated, byte-identical to `compile()` output) |
| self-hosted `dream.config.json` compile golden snapshot | n/a | deliberately updated, diff reviewed hunk-by-hunk (STEP 1.6 item 0 insertion only) |

Live repro against the real ledger: `dream-machine ledger signals --path
docs/dream-cycle/LEDGER.md --open-count 23 --open-self-review-count 8` →
`"openSelfReviewPrCount": 8` (independently confirmed via `gh api --paginate
repos/.../pulls?state=all` filtered to `head.ref` matching
`dream/*-routine-self-review` and `state=open`: 8 rows, #199/#202/#204/#211/#217/
#225/#233/#242). `8 ≥ 3` — under tonight's own candidate, *next* week's self-review
would escalate rather than open a 9th PR.

## Baseline
Parent commit `71d607bea6608180b8c41980dc5386526d3f1f16` (`main`), this session's own
fresh checkout; `git stash -u` / `git stash pop` around the full diff for an exact
A/B on identical working-tree state (baseline rebuilt and retested from the stashed
tree before restoring the candidate — see Evaluation Receipt table above).

## Darwin Lineage
`DARWIN=not-applicable` — a learning-signal/CLI-flag/compiled-instruction-text
addition has no evolvable population or fitness function.

## Evidence
OBSERVATION: `main`'s `LEDGER.md` has zero `routine-self-review` rows despite 8 real
self-review nights, all `state:open, draft:true, merged:false`.
OBSERVATION: ground-truth `gh api --paginate` over all 132 repo PRs classifies 73
`dream/*` candidates as 42 merged / 8 closed-unmerged / 23 open.
OBSERVATION: the 8 open self-review PRs are aged 7/14/21/28/42/49/56/63 days —
every week's self-review has added exactly one, none has been reviewed.
OBSERVATION: the last human merge of any PR in this repository was 2026-11-06 (10
PRs that day); zero merges in the 48 days since.
INFERENCE: the self-review mechanism correctly rotates through measurement
improvements but has no behavior that responds to its own output staying
unreviewed — it keeps diagnosing the same disease with a new instrument each week
rather than changing what it does once the diagnosis repeats.
DECISION: add an escalation path (STEP 1.6 item 0) rather than another
measurement, triggered on a simple, auditable threshold (`openSelfReviewPrCount ≥
3`) that a human can verify by counting open PRs by hand.
REJECTION: considered wiring `openSelfReviewPrCount` into `v2ModeSelection` (STEP
1.5) instead, e.g. forcing CONSOLIDATE once self-review PRs pile up — rejected
because that touches `v2ModeSelection` directly (conflict risk with #199/#204's
unmerged edits to the same function) and because STEP 1.6 already has its own
precedence over STEP 1.5; keeping the new behavior entirely inside
`v2SelfReview()` is the smaller, more reviewable change STEP 1.6 item 4 asks for.

## Reward-Hack Check
**Pass 1** (self-critique before shipping): checked for benchmark weakening,
gold-answer edits, cherry-picking, evaluator exploitation, hidden cost, threshold
tampering, undocumented caching, and any `ROUTINE_CONSTITUTION` touch — none found.
One defect caught before the final test run: a first draft added the new signal's
description to `step11Signals()` (STEP 1.1), which compiles unconditionally for
every config including v1-only ones with no STEP 1.5/1.6 at all; it referenced
"STEP 1.6" by name and broke `v2.test.ts`'s "v1 compiles without any v2 section"
check by leaking that string into v1 output. Reverted that half of the draft;
the mechanism now lives only in `v2SelfReview()`, which is gated on
`config.selfReview` being present, exactly like every other v2-only section.
**Pass 2** (independent re-check of the final diff against the constitution list):
walked all 11 `ROUTINE_CONSTITUTION` items against the diff; none touched in
substance (see Candidate section's explicit "does not touch" list). The new `3`
threshold is additive, not a change to `reviewBacklogLimit` or `everyDays`.

## Security Review
Touches pure library functions (no I/O) in `packages/ledger`, fail-closed CLI flag
parsing in `packages/cli` (the value only reaches `Number()`/`Number.isInteger`,
never a shell, exec, or file path), and compiled-instruction text in
`packages/compile`. No new tool, permission, credential, or network surface. The
escalation path's only new side effect it instructs a *future* session to take is
posting one PR comment — the same capability every prior self-review/CONSOLIDATE
night already has and uses; no new scope.

## Regression Analysis
13 files changed: 2 logic files (`ledger/src/index.ts`, `cli/src/index.ts`), 1
compile-template file (`compile/src/v2.ts`), 2 test files extended
(`ledger/src/index.test.ts`, `cli/src/index.test.ts`), 1 test file extended with a
new assertion block (`compile/src/v2.test.ts`), 2 snapshot files updated
(`compile/src/__snapshots__/{index,targets}.test.ts.snap`), 5 mechanically
regenerated compiled mirrors (`docs/dream-cycle/compiled/*.md`, via
`node scripts/compile-targets.mjs`), 1 new report (this file). 915 vitest + 197
governance tests pass; lint/typecheck clean; mirror check clean. No
`ROUTINE_CONSTITUTION` item touched in substance.

## ADR
None — a learning-signal addition plus a new STEP 1.6 escalation behavior in the
routine's own compiled template, not a change to the engine's architecture.

## Gist
`GIST=LOCAL` — no `gh gist create` / MCP gist capability available in this
sandbox (same finding as #225/#233/#242). Full report committed as the durable
artifact instead.

## Issue
Filed as part of STEP 17–18 (see PR body / FINAL REPORT for the number).

## Merge Policy
**This PR stays draft, regardless of verdict.** Per STEP 1.6/ADR-0011's routine
constitution: "A self-review PR always stays human-review-only, whatever `prMode`
says." This session never merges and never autonomously promotes candidate state.

## Witness

```
report_sha256 : 0a44675a419022aceeb1f483510d67507f3515bfa093b3c6cee780e3983f2f9a
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 425ae08604bc61d88cf5b93dbb63388dc3865951943ee3b722344b1153959667
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-24-routine-self-review-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
