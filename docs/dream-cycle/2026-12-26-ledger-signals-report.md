# Ledger-Signals SOTA Report — 2026-12-26

## TL;DR
`learningSignals()`'s `duplicateDirections` signal is the only one of its four
windowed signals that is not actually windowed: it loops over the full,
unbounded `rows` array instead of the `recent = rows.slice(-window)` slice
every sibling signal (`zeroMergeStreak`, `distinctDatesInWindow`,
`blockedEvalStreak`, `nightsConsidered`) already uses. Live-reproduced against
a synthetic ledger tonight: with `window: 3` (`nightsConsidered: 3`), a
direction repeated on 3 nights 20+ nights ago — long outside any window the
caller asked for — still gets flagged. On the real, committed
`docs/dream-cycle/LEDGER.md` (58 rows, 2026-08-13 → 2026-10-28, no pruning)
this happens to report clean today only because no finding's first six words
collide 3×+ — a property of today's data, not a property the code enforces.
**MODE=RESEARCH-ONLY tonight** (see Ledger Check): the review queue is full
(24 open `dream/*` PRs) and none is an eligible CONSOLIDATE target, so this
finding is filed for the implementation backlog, not built or evaluated
tonight.

## Ledger check
Last ledger row: 2026-10-28 (row 60, `#158` CONSOLIDATE refresh). 59 days
stale relative to tonight (`daysSinceLastRow=59`, well past the default
`staleAfterDays` threshold). 24 open `dream/*` PRs (search API, live):
`#250,242,233,225,217,211,204,202,199` (all `routine-self-review`, excluded
by rule), `#192,189,161,101,98` (other drafts), `#184,182,180,156,154,152,
148,145,141,137` (ready-for-review, non-draft). 42 merged, 8 closed-unmerged
→ `pipelineMergeRate = 42/(42+8+24) = 0.567`. `learningSignals` live:
`zeroMergeStreak=false`, `duplicateDirections=[]`, `lowScoreStreak=false`,
`blockedEvalStreak=false`, `ledgerStale=true`, `reviewBacklogSize=24`.
`ledger backlog` (live, with merged/closed/open PR lists): one entry — the
2026-08-18 unpinned-npx finding (`#18`/`#19`, `accept-closed-unmerged`),
unrelated surface, not claimed tonight (MODE priority already resolved to
RESEARCH-ONLY before backlog is consulted; STEP 1.5 checks CONSOLIDATE →
RESEARCH-ONLY → IMPLEMENT → RESEARCH in that order and stops at the first
match).

## Mode selection (STEP 1.5, shown in full — this is what made tonight
RESEARCH-ONLY instead of CONSOLIDATE)
Eligibility for CONSOLIDATE = still draft ∧ ACCEPT in the PR's own Evaluation
Receipt ∧ not `routine-self-review` ∧ no `dream-consolidate` marker for
today's exact default-branch SHA (`71d607bea6608180b8c41980dc5386526d3f1f16`)
from this routine's own account. Checked every non-self-review draft:
- `#161` (developer-experience, bare CLI flags): ACCEPT in its receipt, but
  already carries a `dream-consolidate: 71d607be…` marker posted 2026-11-10 —
  main has not moved since, so that marker covers tonight's exact SHA.
- `#189` (ledger-signals, witness verify-report false-positive): ACCEPT, but
  already carries the same `71d607be…` marker (posted 2026-11-18).
- `#192` (evaluation-adapters, hardReject slice-regression): ACCEPT, but
  already carries the same `71d607be…` marker (posted 2026-11-23).
- `#98`, `#101`: multi-repo portfolio branches with mixed/aggregate verdicts,
  not single-surface candidate PRs with one Evaluation Receipt — PR #161's own
  2026-10-30 consolidation comment already established this exclusion
  ("#98/#101 are multi-repo portfolio branches, not single-surface candidate
  PRs in the sense this mode means"); both are also `mergeable_state: dirty`.
No eligible draft remains → **MODE=RESEARCH-ONLY** (open ≥ 6, none eligible).

## What's new since the last ledger-signals report
The 2026-10-11 report (PR #167, merged) fixed `duplicateDirections` counting
raw row occurrences instead of distinct `(directionKey, date)` pairs — the
"one re-appended night counted as three" bug. Its own report explicitly
scoped that fix to deduplication *within* whatever set of rows is counted,
and separately named "should `learningSignals` go further and window
`duplicateDirections` by unique date" as open from PR #129 (2026-09-21) even
earlier. Both prior reports treated "how many times does X appear" and
"does the counting respect the window" as separate questions; neither
actually checked the second one against the live code. It still isn't
windowed — `(key, date)` dedup happens, but across *all* rows ever parsed,
not the `recent` slice. This report is the first to demonstrate that gap
with a reproducible counter-example rather than name it as a hypothetical.

## Competitors (evidence grade)
- **Databricks structured streaming** (A, official docs, current): rolling
  windows are explicitly a **lifetime (unbounded) window unless you add
  `.over()` to bound it** — the exact shape of this bug, documented as the
  default behavior callers must opt out of, not a silent trap. This repo's
  `learningSignals` has the inverse problem: three of four signals *do* bound
  correctly via `recent`; only `duplicateDirections` silently stayed on the
  unbounded path.
- **Railgun / VLDB 2021** (A, peer-reviewed, arXiv:2009.00361): formalizes
  that correct sliding-window aggregation requires eviction of data that
  ages out, and that non-invertible aggregates (max/min — structurally like
  "does this direction's count cross a threshold") need explicit eviction
  logic, not just an append-only running total. Confirms the general
  principle this bug violates; not ledger/agent-specific.
- **GEPA — Reflective Prompt Evolution** (A, ICLR 2026, arXiv:2507.19457):
  avoids re-exploring a dominated mutation lineage via Pareto-frontier
  pruning over *all* historical candidates (deliberately unbounded — the
  frontier is the whole lineage, not a recent window), a different and
  explicitly-chosen tradeoff from windowing. Shows "never forget, prune by
  dominance" is a legitimate alternative design, not evidence that this
  repo's accidental unboundedness is fine — GEPA's unboundedness is a
  designed property with an explicit pruning rule attached to it; this
  repo's is an unexamined omission with no pruning rule at all.
- **ReasoningBank** (A, Google Research/ICLR 2026): distills lessons from
  both successful and failed trajectories into a persistent memory used to
  steer future action selection; its design question is "what to retain
  forever," answered deliberately. No precedent found for silently exempting
  one derived signal from a windowing policy the rest of the same memory
  module applies.
- **Mistake Notebook Learning** (A, ACL 2026 Findings): batches failures and
  gates memory updates on measured improvement, explicitly to avoid stale
  failure patterns degrading future decisions — the opposite failure mode
  (old, resolved failures keep influencing current choices) from a different
  angle than windowing, but the same underlying concern: an agent's
  "don't repeat this" signal must track what is *still true*, not what was
  *ever true*.
- **APEX-EM** (B, arXiv, Mar 2026): procedural-episodic replay buffer adding
  failures as hindsight-style negative examples; vendor/single-group paper,
  no public reproduction found, graded B not A.
- **Trajectory-Informed Memory Generation** (B, IBM Research, Mar 2026):
  explicitly warns that "naive experience accumulation leads to error
  propagation and misaligned replay" — the closest externally-stated
  articulation of this exact failure class (an unbounded, uncurated history
  silently corrupting a derived signal) found tonight. Vendor paper, graded B.
- **RetroAgent** (C, arXiv preprint, Mar 2026): single-source, distills
  lessons into a memory buffer; no windowing/staleness discussion found in
  the abstract-level material reviewed, included only as rotation coverage.

## Candidates (5, scored 1–5: fit / novelty / testability / measurability /
production-value / reviewability)
1. **Bound `duplicateDirections` to `recent`, matching its three siblings**
   (internal). 5/2/5/5/4/5. The direct fix: one line, `for (const r of rows)`
   → `for (const r of recent)`, after moving the loop below `recent`'s
   declaration (currently defined after the loop in source order — a small
   reordering, not a redesign).
2. **Adaptive (ADWIN/OPTWIN-style) windowing for staleness/streak signals**
   (external import — OPTWIN, arXiv:2305.11942, A-grade but 2023, background
   only). 3/4/2/3/3/2. Statistical sub-window comparison assumes streams of
   many i.i.d. samples; this ledger produces ~0–3 rows/night over its whole
   75-night life, nowhere near enough for the statistic to behave as
   designed in the source literature.
3. **Gate `duplicateDirections` rotation on Mistake-Notebook-style measured
   improvement** (external import — ACL 2026 Findings, A-grade).
   3/4/2/2/3/2. Would require defining a "batch outcome" concept this ledger
   doesn't have (rows aren't batched trials of one direction); a materially
   larger redesign than the bug in front of us.
4. **Replace occurrence-counting with GEPA-style Pareto-dominance pruning
   of directions** (external import — ICLR 2026, A-grade). 2/3/2/2/2/2.
   GEPA's frontier is unbounded *by design*, with an explicit dominance rule;
   borrowing just the "never forget" half without the dominance rule would
   reproduce a worse version of tonight's bug, not fix it.
5. **Extend the `(key, date)` dedup key to filter through `isValidCalendarDate`**
   (internal — the critic's non-blocking note from the 2026-10-11 report).
   4/1/5/4/2/5. Real, cheap, but strictly smaller in impact than #1 and not
   reachable through a `verifyLedger`-passing ledger today (per that report).

Selected: **#1**. It is internal-only; both qualifying external imports (#2,
#3) scored lower on testability, measurability and reviewability precisely
because the external techniques assume data volumes or trial structures this
76-row, hand-edited markdown ledger doesn't have — importing them now would
trade a one-line, fully-reviewable fix for a redesign whose own source
literature doesn't support the scale here. #4 is excluded the same way GEPA's
design itself argues against borrowing half of a paired mechanism.

## Deepen (top 2: #1 and #2)
**#1 — algorithm/complexity.** `learningSignals(rows, opts)` computes
`recent = rows.slice(-window)` (default `window=14`) once, then four
downstream signals; `duplicateDirections` is the only one of the four built
from `rows` directly. Complexity: today `O(n)` per call where `n` = total
ledger rows (58 today, growing every dream-cycle night with no pruning
mechanism anywhere in the codebase); after the fix, `O(window)` — bounded,
matching its siblings. Baseline (today, live): real ledger at `window ∈
{3,5,14,60}` all report `duplicateDirections: []` — not because the signal is
window-bound, but because no real direction happens to collide 3×+ in six
words today. Synthetic stress test (built and run tonight,
`/tmp/verify_window_bug2.mjs`): 3 ancient rows (2026-01-01..03, one shared
direction) + 20 unrelated recent rows (2026-02-01..20) → at `window=3`
(`nightsConsidered: 3`, i.e. the caller is told only 3 nights are "in view"),
`duplicateDirections` still returns the ancient direction. Metric/threshold
(for whoever implements #1): the same synthetic construction must return
`duplicateDirections: []` at `window=3` post-fix, while the existing
2026-08-13/14/15 in-window test (3 consecutive dates, `window` default 14)
must keep returning the direction — no loss of detection power for genuine
in-window repeats.

**#2 — algorithm/complexity.** ADWIN-family detectors (per arXiv:2305.11942
background) split an accumulating window into two adjacent sub-windows and
run a statistical test (Hoeffding-bound-based, in ADWIN's case) comparing
their means; OPTWIN reports up to 21% less retraining time and lower
detection delay than ADWIN on streaming-ML benchmarks — benchmarks with
thousands of per-step observations. Complexity: `O(log W)` amortized with
bucket merging, non-trivial new state (buckets, not a plain ring buffer).
Reported numbers do not transfer: this repo's entire append-only history is
~76 rows across ~135 calendar days; a sub-window statistical test has far too
few samples per sub-window to produce a meaningful comparison, so the
detector would almost always be in its "not enough evidence" regime.

## Attack (PASS 3 — independent critic read)
- *Already solved here?* No. Grepped `packages/ledger/src/index.test.ts`:
  every `duplicateDirections` test uses rows within a single, small, implicit
  window; none places a repeat outside an explicit `window` option and checks
  it's excluded.
- *Falsifiable?* Yes — exact reproduction script included
  (`/tmp/verify_window_bug2.mjs`), exact expected pre-/post-fix outputs
  stated above.
- *Gameable?* No — the fix reuses the already-computed `recent` binding the
  other three signals in the same function already trust; it isn't a
  special-cased carve-out for this one signal.
- *Leaks evaluation data / touches a threshold?* No — pure in-memory signal
  bookkeeping, no evaluator, corpus, or gold-answer surface touched.
- *Simpler alternative?* No simpler fix exists: `recent` is already declared
  and used three lines above the `duplicateDirections` loop; the change is
  which variable the loop reads, not new logic.
- *Survives scale/adversarial input?* Verified live at `window ∈ {3,5,14}`
  against both the real 58-row ledger and the constructed 23-row adversarial
  ledger; the bug reproduces identically at every window size tested
  (confirming it is unconditional, not a boundary-only edge case).
Verdict: survives: no counter-example against the proposed fix found; this is
recommended as tonight's backlog entry, not weakened or narrowed.

## Security review
No security-sensitive surface: no prompt injection, credential, filesystem,
network, or agent-authority path touched. Pure in-memory counting over
already-parsed ledger rows (same files reviewed for the 2026-10-11 and
2026-09-21 ledger-signals nights, which cleared the same review).

## Scan findings (witness, verify — lighter passes, no new finding)
- **witness** (`packages/witness/src/index.ts`, 142 lines): `stamp`/`verify`/
  `witnessFromHash`/`normalizeCommit` all validate input shape (hex-length
  commit sha, 64-hex report hash) and fail with a specific `reason` rather
  than silently producing a wrong witness. No gap found tonight; "none" —
  this surface has already absorbed two prior corrective nights (2026-09-15
  report-witness canonical-exclusion fix, issue #112; 2026-10-16 PR #189's
  verify-report false-positive, currently in CONSOLIDATE limbo per above).
- **verify** (`verifyLedger`/`legacyPrefixDigest`, `packages/ledger/src/
  index.ts:166-230`): already hardened against the two failure modes a fresh
  read would otherwise flag — impossible calendar dates (`isValidCalendarDate`,
  closes a documented 2026-09-21 gap) and a grandfathered-row boundary that
  trusts position instead of content (`legacyPrefixDigest`, closes a
  documented earlier gap). No new finding tonight; "none" — both obvious
  gaps for this function were each already claimed and fixed by name in
  their own prior nights.

## Frozen hypothesis
Given the real, append-only `docs/dream-cycle/LEDGER.md` (1 row on
2026-08-13, 60 rows by 2026-10-28, no pruning mechanism anywhere in this
codebase), when `learningSignals()`'s `duplicateDirections` computation is
bound to the same `recent = rows.slice(-window)` slice that
`zeroMergeStreak`, `distinctDatesInWindow`, and `blockedEvalStreak` already
use — instead of the full, unbounded `rows` array — then a direction
repeated only in ledger history *outside* the configured window should no
longer be flagged, while a direction genuinely repeated *within* the window
must still be flagged (no loss of detection power versus the existing
2026-08-13/14/15 test), subject to: the PR #167 `(key, date)` dedup stays
intact, and `pendingFindings` keep contributing exactly one occurrence each
regardless of window. Not evaluated tonight (MODE=RESEARCH-ONLY) — frozen
here, to be tested unmodified by whichever future IMPLEMENT night takes it
from the backlog.

## Evaluation status
`EVALUATED=no` — MODE=RESEARCH-ONLY (STEP 1.5 #2): the review queue is full
(24 open `dream/*` PRs ≥ `implementationTrack.reviewBacklogLimit`) and no
draft is an eligible CONSOLIDATE target (all three single-surface drafts
already carry tonight's exact-SHA marker; the two portfolio drafts are out of
scope by established precedent). Per policy, opening a new candidate PR
tonight would only add to an already-full queue, so none was built — this
finding is recorded for the implementation backlog (`evaluated=no`) instead.
`LLM_EVAL`: not blocked — `OPENROUTER_API_KEY` present — but unused tonight
since no evaluator run was in scope for this MODE.

## Next steps
1. Implement candidate #1 on a future IMPLEMENT night (oldest-backlog rule):
   move `duplicateDirections`'s loop to iterate `recent` instead of `rows`;
   add the synthetic out-of-window regression test from tonight's repro
   script as a committed unit test.
2. The review backlog itself (24 open drafts, `pipelineMergeRate=0.567`) is
   the larger standing problem this finding sits inside — already tracked by
   the open `routine-self-review` lineage (`#199`→`#250`); not re-opened
   here.
3. `#161`/`#189`/`#192` each already carry a same-SHA `dream-consolidate`
   marker from mid-November; main has not moved in over a month. The next
   night main *does* move should re-check these three immediately — they are
   the nearest-front eligible drafts once their markers go stale.

## Witness

```
report_sha256 : c47e4f0b8491c8c4dc0e36b0fb7b3bbd3544870040f8da7fa13cb1eb55c0a5b2
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 33a69519e89a72bb4efa6151da054070d17de50a1ed0b0fc3d1d1db912759e2f
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) via `@dream-machine/witness`'s
`stampReport` (canonical-exclusion). Verify from the committed file:

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-26-ledger-signals-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

Or by hand (5 steps, coreutils only):
```bash
curl -sL <RAW_GIST_URL> -o report.md
# strip the trailing "## Witness" section before hashing (canonical-exclusion)
REPORT_HASH=$(sed '/^## Witness$/Q' report.md | sed -e :a -e '/^\n*$/{$d;N;ba' -e '}' | sha256sum | awk '{print $1}')
printf '%s%s' "$REPORT_HASH" "$SESSION_COMMIT" | sha256sum | awk '{print $1}'
# ^ this value MUST equal the published witness above
```
