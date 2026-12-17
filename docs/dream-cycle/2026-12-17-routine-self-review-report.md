# Dream Machine routine self-review — 2026-12-17

## Rotation
`EPOCHDAY % 7 == 0` (20804 % 7 == 0) → tonight's DEEP surface is `routine-self-review`,
overriding slot 2 (`evaluation-adapters` / `flywheel,darwin`), per STEP 1.6.

## Ledger Check
`docs/dream-cycle/LEDGER.md` on `main` is 50 days stale (last row 2026-10-28; `HEAD`
`71d607b` has not moved since 2026-11-06). Ground truth via `gh api --paginate
repos/{owner}/{repo}/pulls?state=all` (131 PRs total, since `gh pr list`/GraphQL
returns HTTP 403 in this sandbox — "GitHub GraphQL is not available from Claude Code
sessions," confirmed live, same defect PR #233 already disclosed for STEP 1.5's
identical pattern): 72 `dream/*` candidate PRs lifetime — 42 merged / 8
closed-unmerged / 22 open (`pipelineMergeRate=0.583`). `gh api` (REST) itself works
fine; not `FALLBACK`.

## STEP 1.6 item 1 — score the last forecast
Previous `routine-self-review` row: 2026-12-10 (issue #232, PR #233, still
open/draft/unmerged — read from `origin/dream/2026-12-10-routine-self-review`'s own
`LEDGER.md`, since `main`'s copy has never carried a self-review row in 7 attempts:
#199/#202/#204/#211/#217/#225/#233, 0 merged). Its frozen forecast: "any session that
runs STEP 1.1 as compiled will report a live, `--merged`-sourced `zeroMergeStreak` in
its ledger row/report rather than an unqualified default-true claim — scoring metric
is presence/absence of an unqualified `zeroMergeStreak=true` narrative in the next 7
nights' outputs."

Checked live: the compiled prompt this session actually ran under (`dream.config.json`
→ `bin.js compile`, before tonight's own candidate) still carries the *old* STEP 1.1
text — `#233`'s fix is not merged, so it was never live. A first `ledger signals`
call made in this investigation, run without `--merged` (what the old wording leaves
a session to do), reproduced exactly the regression #233 described:
`"zeroMergeStreak": true` (unqualified). Re-run with the real merged `dream/*` PR
numbers supplied (`gh api --paginate .../pulls?state=all | jq` → 42 numbers) flips it
to `"zeroMergeStreak": false`. **Scored HIT on substance, MISS on mechanism**: this
report's own `zeroMergeStreak` ends up correctly qualified, but only because this
session independently read #233's PR body and reproduced its fix by hand — not
because any compiled instruction told it to. Identical structural caveat to
2026-11-12's scoring of #204 ("the MISS is evidence the fix is unmerged, not that its
logic is wrong"): a forecast scored against an unmerged mechanism is weaker than the
ledger row implies, and will keep being re-scored this way every week until a human
merges one of these seven PRs.

## Deep Dive (STEP 1.6 items 2–3: measure + cluster)
No new non-self-review candidate PR has opened since #233 (2026-12-10) through
tonight (2026-12-17) — `gh api` shows the only PRs created in that window are #234
(dependabot) and tonight's own work. So the REJECT/INCONCLUSIVE/closed-unmerged
window over *new* regular candidates is empty this week, same situation #225 and
#233 each hit for their own windows.

Widening the lens over every open `dream/*` PR (not just this week's), the dominant,
measurable fact is not any single REJECT/INCONCLUSIVE cause — it is that **0 of the
7 self-review PRs, and only 42 of 72 lifetime candidate PRs, have ever merged**, and
the backlog is not merely large (`reviewBacklogSize=22`) but *old*: the single oldest
open candidate, PR #98 ("record 2026-09-08 constellation cycle"), was opened
**100 days ago** and has had no comment, commit, close, or CONSOLIDATE touch since.
`reviewBacklogSize` alone reports the same integer whether a backlog turned over last
week or has sat untouched for a third of a year — the two self-review PRs that
targeted backlog *behavior* (#204's `CONSOLIDATE_STREAK` cap, #199's duplicate-firing
guard) both operate on counts and streaks, never on PR *age*. **Cluster: verification
(measurement blindness to backlog age)** — the largest, clearest, and the only
learning-signal dimension none of #199/#202/#204/#211/#217/#225/#233 add.

## Candidate (STEP 1.6 item 4)
Exactly one change: add an `oldestOpenPrAgeDays` learning signal (`packages/ledger/
src/index.ts`'s `learningSignals()`), computed from a new, caller-supplied
`oldestOpenPrDate` option the same way `daysSinceLastRow` is already computed from
`lastRowDate`/`today`; wire it into the CLI via a new `--oldest-open-pr-date
YYYY-MM-DD` flag on `ledger signals` (`packages/cli/src/index.ts`, same fail-closed
parsing shape as `--open-count`/`--merged`); and add one STEP 1.1 bullet in
`packages/compile/src/index.ts`'s `step11Signals()` telling a future session to
report it. Mechanism in one sentence: *`reviewBacklogSize` says how many candidates
are waiting; `oldestOpenPrAgeDays` says for how long the oldest one has been
waiting, so a backlog that is merely over-limit stops reading identically to one
that has been rotting for months.*

Read all 7 open self-review PRs' diffs/bodies first (via `gh api .../pulls/{n}` and
`.../pulls/{n}/files`) specifically to pick an unclaimed angle: #199/#202/#204/#211/
#217/#225 only touch `packages/compile/src/v2.ts`; #233 touches `step11Signals()` in
`index.ts` too (rewrites its body to add a `--merged`-sourcing command) but adds no
age signal — same function, disjoint concern, confirmed by an independent critic
subagent to have no logical overlap. Flagging for the human reviewer: #233 and
tonight's PR will conflict textually on merge (both edit `step11Signals()`); whoever
merges second needs a short manual rebase, not a revert.

## Hypothesis (frozen before implementation)
Given the self-hosted ledger's `reviewBacklogSize` signal, which reports only a
backlog's size, when an `oldestOpenPrAgeDays` signal is added (via a new, optional
`oldestOpenPrDate`/`--oldest-open-pr-date` option mirroring `openCandidateCount`'s
existing shape), then a future night can distinguish a backlog that is merely
over `implementationTrack.reviewBacklogLimit` from one that has been aging for
months, with zero regression in the test suite, zero change to any
`ROUTINE_CONSTITUTION` item, and a v1-only config's compiled output still containing
no v2-only marker string.

## Evaluation Receipt
Real evaluator: `npm test` (`vitest run && node --test scripts/*.test.mjs`), plus
`npm run lint` and `tsc` (via `npm run build`).

| | Baseline (`71d607b`, parent) | Candidate |
|---|---|---|
| vitest | 908 passed, 2 skipped (28 files) | 916 passed, 2 skipped (28 files) (+8 new, 0 regressions) |
| governance (`node --test`) | 197 | 197 (unchanged) |
| typecheck (`tsc`, 8 packages) | clean | clean |
| lint (`eslint packages`) | clean | clean |
| mirror check (`compile-targets.mjs --check`, 5 targets) | pass | pass (all 5 regenerated, byte-identical to compiler output) |
| self-hosted `dream.config.json` compile → `docs/dream-cycle/compiled/ruvnet-dream-machine.md` | n/a | byte-identical (regenerated via the same script, `diff` clean) |
| golden snapshots (`index.test.ts`, `targets.test.ts`) | n/a | 7 inline snapshots updated; every hunk is exactly the one new STEP 1.1 bullet |
| `v2.test.ts` "is opt-in" test | n/a | passes — first draft leaked the literal substring `STEP 1.5` into the unconditional STEP 1.1 text, caught by this exact test, reworded before the final run |

**Live reproduction, self-hosted ledger, real data:**
```
$ dream-machine ledger signals --path docs/dream-cycle/LEDGER.md \
    --open-count 22 --oldest-open-pr-date 2026-09-08
{
  ...
  "reviewBacklogSize": 22,
  "oldestOpenPrAgeDays": 100
}
```
`2026-09-08` is PR #98's real `created_at` date (`gh api repos/.../pulls/98`); `100`
is `daysBetween('2026-09-08','2026-12-17')`, independently confirmed via `python3
-I -c "from datetime import date; print((date(2026,12,17)-date(2026,9,8)).days)"`
→ `100`.

## Baseline
Parent commit `71d607bea6608180b8c41980dc5386526d3f1f16` (`main`), this session's own
fresh checkout. `git stash` / `git stash pop` around the full candidate diff for an
exact A/B on identical working-tree state (908/2skip → 916/2skip, governance 197
unchanged both sides).

## Darwin Lineage
`DARWIN=not-applicable` — a learning-signal/CLI-flag/compiled-instruction-text
addition has no evolvable population or fitness function (same precedent as every
prior self-review PR: #199/#202/#204/#211/#217/#225/#233).

## Evidence
OBSERVATION: `main`'s `LEDGER.md` contains zero `routine-self-review` rows despite 7
real self-review nights having run (#199/#202/#204/#211/#217/#225/#233), all
`state:open, draft:true, merged:false` — verified via `gh api
repos/.../pulls/{n}` (not a possibly-stale list endpoint). OBSERVATION: ground-truth
`gh api --paginate` pagination over all 131 repo PRs classifies 72 `dream/*`
candidates as 42 merged / 8 closed-unmerged / 22 open. OBSERVATION: the oldest open
`dream/*` candidate (#98) is 100 days old with no intervening activity. INFERENCE:
`reviewBacklogSize` (added PR #109) cannot distinguish a fresh, turning-over backlog
from this one; no existing signal measures PR age. DECISION: add
`oldestOpenPrAgeDays` rather than compete with #233's own `step11Signals()` rewrite
on the `--merged`-sourcing problem, or with #204's `CONSOLIDATE_STREAK`, #217/#225's
missed-night detection, or #211's cross-branch forecast lookup — each already
claimed, unmerged, territory. REJECTED alternative: making `oldestOpenPrAgeDays`
*drive* a MODE decision (e.g. force CONSOLIDATE above some age threshold) — rejected
because (a) that touches `v2ModeSelection` in `v2.ts`, risking a direct conflict with
#199/#204's unmerged edits to the same function, and (b) STEP 1.6 asks for "exactly
one change," and wiring a new decision rule is a materially larger, riskier change
than exposing a measurement; the measurement is shipped now, a decision rule can be
proposed on top of it once this lands and the age is visible for a few nights.

## Reward-Hack Check
**Pass 1** (this session, self-critique before shipping): checked for benchmark
weakening, gold-answer edits, cherry-picking, evaluator exploitation, hidden cost,
threshold tampering, undocumented caching, and any `ROUTINE_CONSTITUTION` touch.
One defect found and fixed pre-final-test-run: a first draft's STEP 1.1 wording
referenced "STEP 1.5" by name inside the unconditionally-compiled STEP 1.1 section,
which would leak into v1-only configs that have no STEP 1.5 at all — caught by
`v2.test.ts`'s "is opt-in" test, reworded to be self-contained, re-verified green.

**Pass 2** (independent, fresh subagent, no prior context, no authorship stake,
given the full diff, the live repo, and `ROUTINE_CONSTITUTION`): verdict **CLEAR**.
Independently confirmed: no touch to any protected constitution item; `daysBetween`/
`isValidCalendarDate` null-safety (missing or malformed `oldestOpenPrDate`/`today` →
`null`, never `NaN`); `--oldest-open-pr-date` CLI parsing is fail-closed like
`--merged`/`--open-count`, with no shell/exec surface (the value only reaches
`Date.parse` inside `daysBetween`); the `isValidCalendarDate` export is additive,
changing no existing caller; the STEP 1.1 v1-leak bug is actually fixed, verified via
snapshot diff on both a no-mode-selection and a mode-selection config; ran
`npx vitest run` on all 5 affected test files independently (340/340 passed,
matching this session's own claim, not trusted blindly); pulled all 7 open
self-review PRs via `gh api` directly and confirmed none implements
`oldestOpenPrAgeDays`/`--oldest-open-pr-date` — no functional duplication. Disclosed
3 non-blocking nitpicks: (1) direct merge-conflict risk with #233 on
`step11Signals()` — expected, textual only, flagged above for the human reviewer;
(2) the signal is informational-only, feeding no threshold/mode decision, which cuts
against STEP 1.6's stated preference for "a number, a mode threshold, or a research
floor over prose" — intentional, scoped narrowly per the Evidence section's rejected
alternative, not hidden; (3) `oldestOpenPrAgeDays` is not clamped against clock skew
(a future `oldestOpenPrDate` would yield a negative number) — untested, harmless,
same class of edge case `daysSinceLastRow` already carries unclamped.

## Security Review
Touches only: (a) a pure, deterministic library function (`learningSignals`) with no
I/O; (b) CLI flag parsing that writes nothing and executes nothing — the parsed date
string only ever reaches `Date.parse` inside `daysBetween`, never a shell, `exec`, or
file path; (c) compiled-instruction text for a future agent run. No new tool,
permission, credential, or network surface. No prompt-injection surface: the new
flag's value is not interpolated into any file path, shell argument, or template
string beyond the fixed arithmetic. Reduces a measurement/observability gap
(backlog age invisible to every learning signal) rather than introducing a risk.

## Scan Findings
- `flywheel` (slot 2's scan, not tonight's surface): not explored — self-review takes
  precedence over the slot per STEP 1.6.
- `darwin` (slot 2's scan): not explored, same reason; `DARWIN=not-applicable` above.

## Competitors
Not applicable in the external-SOTA sense — this is an introspective routine-change
night, consistent with every prior self-review report. This candidate's only real
"competitors" are the 7 other self-review PRs, each read in full via `gh api
.../pulls/{n}/files` before selecting `oldestOpenPrAgeDays` specifically to avoid
functional or line-level overlap (confirmed independently, see Reward-Hack Check).

## Gist
`gh api -X POST gists` → `403 "Gist writes are not permitted through this proxy"`
(infra policy, same as #225/#233's own finding, not a credential/FALLBACK
condition). `GIST=LOCAL`; this file is the durable artifact, committed at
`docs/dream-cycle/2026-12-17-routine-self-review-report.md`.

## Witness
```
report_sha256 : eb3785c9ed60527744af61336accf12c1889fd33bdf7aa88208784873eeded40
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : a1c11ec145873dd33c94813264038d6ceda79f2772ec743463fa0638ff319571
```

Computed over this file's canonical bytes (everything above this heading) via
`@dream-machine/witness`'s `stampReport()` canonical-exclusion scheme — reproducible
from the committed file with no unavailable intermediate bytes. Verify:
`dream-machine witness verify-report
docs/dream-cycle/2026-12-17-routine-self-review-report.md --commit
71d607bea6608180b8c41980dc5386526d3f1f16` → VALID.

## Forecast (STEP 1.6 item 5, frozen before committing)
Metric: `oldestOpenPrAgeDays` of the single oldest open `dream/*` candidate PR.
Current value: **100** (PR #98, as of 2026-12-17). Predicted value in 7 nights
(2026-12-24, next scheduled self-review): **≥107** — i.e. it will have grown by at
least the elapsed days, because no mechanism in this routine closes, merges, or
otherwise retires an abandoned candidate on its own (CONSOLIDATE only refreshes the
oldest *eligible* draft, which #98 is not — it carries no Evaluation Receipt ACCEPT
verdict), and nothing in tonight's own candidate changes that. A value *lower* than
107, or a missing/`null` reading when `--oldest-open-pr-date` was available to
supply, would be a MISS worth investigating (something closed #98, or a future
session failed to source the new flag the same way tonight failed to source
`--merged` until this report's own investigation caught it).

## Merge Policy
**This PR stays draft, regardless of verdict.** Per STEP 1.6/ADR-0011's routine
constitution: "A self-review PR always stays human-review-only, whatever `prMode`
says." This session never merges and never autonomously promotes candidate state.
