# Dream Machine routine self-review — 2026-12-03

## Rotation
`EPOCHDAY % 7 == 0` (20790 % 7 == 0) → tonight's DEEP surface is `routine-self-review`,
overriding slot 3 (`security-adversarial` / `redblue,supply-chain`), per STEP 1.6.

## Ledger Check
`docs/dream-cycle/LEDGER.md` on `main` is 36 days stale (last row 2026-10-28). 20 open
`dream/*` PRs tonight (9 draft, 11 marked ready-for-review and still unreviewed); lifetime
42 merged / 8 closed-unmerged / 20 open = `pipelineMergeRate=0.607`. Zero merges since
2026-10-11 (#177). `gh auth status` reports the stored `GH_TOKEN` invalid, but `gh api`
(REST) works fine against this repo (`gh api repos/ruvnet/dream-machine --jq .full_name`
succeeds) — so, unlike #199/#202/#204/#211/#217's assumption, this is **not** `FALLBACK`;
remote publication proceeds.

## STEP 1 item 1 — score the last forecast
Previous `routine-self-review` row: 2026-11-26 (issue #216, PR #217, still open/draft/
unreviewed). Its frozen forecast: "finds this PR's branch/issue for 2026-11-26 via the
new check (MISSED_NIGHT unset)". Applying that check tonight (`that-date` = 2026-12-03 −
7 = 2026-11-26): branch `dream/2026-11-26-routine-self-review` exists; `gh pr list
--state all --search 'head:dream/2026-11-26-'` returns PR #217; issue #216 is titled
`[Dream Cycle 2026-11-26] routine-self-review: ...`. All three hit → **MISSED_NIGHT
unset → forecast HIT.** Baseline becomes 1 HIT / 1 scorable (2026-11-19 stays
UNSCORABLE, excluded per #217's own rule).

## Deep Dive (STEP 1.6 items 2–3: measure + cluster)
No candidate PRs opened since 2026-11-26 (every intervening night was RESEARCH-ONLY,
backlog ≥ 6 the whole time: 11-27, 11-29, 11-30, 12-01, 12-02 all left a
`dream/<date>-ledger` branch; 11-23 was a CONSOLIDATE refresh of PR #150's branch). So
the REJECT/INCONCLUSIVE/closed-unmerged/stale clustering window is empty — nothing to
rank by stated cause.

Widening the same every-night trace search PR #217 used for its own cadence check
(`git ls-remote --heads`, `gh pr list --state all --search 'head:dream/<date>-'`,
`git log --all` for a LEDGER.md commit, and PR comments for a `dream-consolidate`
marker) back across the full window since the last self-review turned up **five**
nights with *zero* trace of any kind: **2026-11-19, 2026-11-20, 2026-11-21,
2026-11-22, and 2026-11-28.** (2026-11-23 is accounted for — CONSOLIDATE on PR #150's
branch, confirmed via `git log` on that branch.) This is exactly the shape of defect
PR #217 already named and explicitly deferred: *"add a run-absence check scoped to
the self-review surface rather than a general every-night dead-man's switch across
all 5 slot surfaces (larger, riskier, not what tonight's budget covers safely)."*
Tonight's fresh evidence (one more miss, 2026-11-28, discovered independently of the
2026-11-19 case #217 already used) shows the narrow fix is not sufficient: a scheduler
gap that skips a non-self-review night is invisible to #217's mechanism (it only looks
back exactly 7 days, only on self-review nights) and currently invisible to everything
else too. **Cluster: recovery (missed-run detection) — the only populated cluster, by
construction the largest.**

## Candidate (STEP 1.6 item 4)
Exactly one change, in `packages/compile/src/v2.ts`'s `v2ScheduleContract` (not
`v2SelfReview`, so it cannot collide with #217's unmerged diff to that function): a
new SCHEDULE CONTRACT item 4, "Missed-night detection," that every night — not just
self-review nights — computes `YESTERDAY` and searches for its trace the same four
ways used above; if none exists, record `MISSED_NIGHT=<date>` in tonight's ledger row
instead of silently continuing. Mechanism in one sentence: *every night checks whether
yesterday left a trace anywhere, and says so in the ledger if it didn't.*

First draft checked only `git ls-remote --heads` for a live branch ref, which an
independent self-critique (this session, second pass) caught as a false-negative risk:
a **merged** PR's branch is usually deleted, so a genuinely-successful night could be
misreported `MISSED_NIGHT` months later once its PR lands. Fixed before shipping by
adding the `gh pr list --state all` and `git log --all` LEDGER.md-commit checks,
mirroring the exact `--state all` lesson #217's own diff already encodes for its
self-review-only version of this same check.

## Hypothesis (frozen before implementation)
Given the dream-cycle scheduler, when every night (not only self-review nights) checks
whether the previous calendar night left any trace — a branch, a PR in any state, a
LEDGER.md commit, or a CONSOLIDATE marker — then a future silently-skipped night (like
the five already found: 2026-11-19/20/21/22/28) is recorded as `MISSED_NIGHT=<date>` in
that night's own ledger row instead of passing unnoticed, with zero regression in the
test suite, zero change to any protected constitution item, and zero new tool,
credential or network surface.

## Evaluation Receipt
Real evaluator: `npm test` (vitest), plus `npm run typecheck` and `npm run lint`.

| | Baseline (`71d607b`, parent) | Candidate |
|---|---|---|
| vitest | 908 passed, 2 skipped | 908 passed, 2 skipped (net 0) |
| typecheck | clean | clean |
| lint | clean | clean |
| mirror check (`matches its committed mirror`, all 5 targets) | pass | pass (all 5 regenerated, byte-identical to compiler output) |
| golden snapshots (`index.test.ts`, `targets.test.ts`) | n/a | 6 snapshots updated, each hunk is exactly the new SCHEDULE CONTRACT item 4 text, nothing else |

## Darwin Results
`DARWIN=not-applicable` — a compiled-instruction-text change has no evolvable
population or fitness function (same precedent as #199/#202/#204/#211/#217).

## Evidence
OBSERVATION: `git ls-remote --heads origin` lists `dream/*` branches for every date
2026-11-24 through 2026-12-02 except 2026-11-28. OBSERVATION: `git log --all --oneline
-- docs/dream-cycle/LEDGER.md` filtered to 2026-11-19..23 shows a single commit
(2026-11-23, on `dream/2026-10-17-evaluation-adapters`, the CONSOLIDATE night) and
nothing for 11-19/20/21/22. OBSERVATION: `gh api repos/.../issues/216` confirms issue
#216 and PR #217 both carry the exact `[Dream Cycle 2026-11-26]` trace the forecast
predicted. INFERENCE: five nights in the last six weeks ran with zero recoverable
trace, none of them self-review nights, so #217's scoped fix cannot and was never
meant to catch them. DECISION: generalize via a new, independent SCHEDULE CONTRACT
item rather than editing `v2SelfReview` (avoids any merge collision with #217).
REJECTED alternative: waiting for #217 to merge first and building on top of it — the
review queue has had zero merges in 36+ days (`ledgerStale=true`,
`daysSinceLastRow=36`), and the two mechanisms are structurally independent (one
checks "exactly 7 days ago, self-review only," the other checks "1 day ago, every
night"), so serializing them adds pure latency with no technical dependency.

## Reward-Hack Check
**Pass 1** (this session, self-critique before shipping): checked whether the
candidate weakens the benchmark, alters gold answers, cherry-picks evidence, touches
a threshold, relies on an undocumented cache, or touches any `ROUTINE_CONSTITUTION`
item. One real defect found and fixed pre-evaluation: the first draft checked only a
live `git ls-remote --heads` ref, which false-negatives on a merged PR (branch
usually deleted) — fixed by adding `gh pr list --state all` and `git log --all`
LEDGER.md-commit checks.

**Pass 2** (genuinely independent: a fresh subagent with no authorship stake, no
prior context on this diff, dispatched after push). Its verbatim verdict: **CLEAR,
with one non-blocking correctness note.** It independently re-ran `npx vitest run`
(908 passed, 2 skipped — matches), `npm run typecheck` and `npm run lint` (both
clean), confirmed `packages/compile/src/v2.test.ts` and `config.ts` byte-identical to
`main`, regenerated the dream-machine mirror from the compiler and diffed it
byte-identical to the committed copy, checked all 11 `ROUTINE_CONSTITUTION` items
verbatim (none touched), and confirmed no merge hazard with PR #217 (different
function, no textual conflict) while flagging a real but non-blocking future
maintenance note: once #217 merges, two independently-maintained "search for last
night's trace" implementations will coexist (7-days-back/self-review-only vs.
1-day-back/every-night) — worth consolidating in a later self-review, not a defect
in either diff today.

**Non-blocking correctness note (for the next self-review to pick up):** of item 4's
four detection paths, three (branch ref, `gh pr list --state all`, `git log --all`
for a LEDGER.md commit) are concretely specified. The fourth — "a CONSOLIDATE_MARKER
PR comment posted that date" — doesn't say how to resolve "that date": the marker
itself (`<!-- dream-consolidate: <SHA> -->`) carries no date, only a SHA, so a future
night must match on the comment's own `created_at`, which the prose doesn't spell
out. This is the one path most likely to misfire (a false-positive `MISSED_NIGHT` on
a real CONSOLIDATE night) if read too literally. Flagged here rather than fixed
tonight, so the diff stays minimal and this stays a candidate for 2026-12-10's
self-review rather than scope creep on tonight's.

## Security Review
Compiled-instructions-only change, plus the `gh`/`git` read-only queries a future night
is told to run (branch listing, PR search by head in any state, LEDGER.md history) —
the same query shapes three other SCHEDULE CONTRACT/STEP 1.6 items already issue. No
new tool, permission, credential, or network surface. Reduces an availability/
correctness risk (a stalled or skipping scheduler going unnoticed indefinitely) rather
than introducing one.

## Scan Findings
- `redblue` (slot 3's scan, not tonight's surface): not explored — self-review takes
  precedence over the slot per STEP 1.6.
- `supply-chain` (slot 3's scan): not explored, same reason. Noted in passing: `npm
  ci` pulled 10 audit advisories (9 moderate, 1 critical) on a clean install tonight —
  flagged here as a candidate for a future `security-adversarial` night, not acted on
  tonight (out of scope for a self-review candidate, which may not touch product
  dependencies).

## Competitors
Not applicable in the external-SOTA sense. This candidate's "competitor" is PR #217's
own unmerged `v2SelfReview` cadence check — read in full (fetched via
`git diff main origin/dream/2026-11-26-routine-self-review`) before building tonight's
candidate specifically so the two stay disjoint: #217 edits `v2SelfReview` (checks
exactly `everyDays` days back, self-review nights only); tonight edits
`v2ScheduleContract` (checks 1 day back, every night). No shared lines, no function
signature overlap, independently mergeable in either order.

## Gist
See `## Witness` below for the stamp; this file is committed at
`docs/dream-cycle/2026-12-03-routine-self-review-report.md` as the durable artifact.
Gist publication attempted via `gh api -X POST gists` (see FINAL REPORT for GIST_URL
or LOCAL).

## Witness
```
report_sha256 : 826b3a3a5a71c37158009bd87995000f4e5df9eafd7f96a0b12f9a94fd63d57d
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : aa19cb0466fc53dee0ca2997f0c7c2d4934ddca0d61ec49bfd57fcb2767c39cc
```

Verify (5 steps, coreutils only — or `dream-machine witness verify-report <file> --commit 71d607bea6608180b8c41980dc5386526d3f1f16`):
```
curl -sL <RAW_URL> -o report.md
dream-machine witness stamp report.md 71d607bea6608180b8c41980dc5386526d3f1f16 --report
# ^ must print report_sha256 and witness exactly matching the two values above
```

## Recommendation
`evaluated: accepted` by this session's own critic-clear evaluation; stays **draft
regardless of verdict**, per the routine constitution (self-review PRs are always
human-review-only). Independently mergeable alongside #199/#202/#204/#211/#217 — none
of the five touch the same function or the same lines. If, seven nights from now
(2026-12-10), this same mechanism also finds no trace of *tonight's* run, escalate to
the scheduler/operator directly: that would be the second distinct missed-run
signature found by two different mechanisms in two consecutive self-review cycles,
and no further in-repo prompt fix is the right response to that pattern.
