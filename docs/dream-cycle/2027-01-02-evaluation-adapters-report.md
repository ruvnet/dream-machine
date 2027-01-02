# Evaluation-Adapters SOTA Report — 2027

## TL;DR

`evaluateHarnessCandidate()` (`packages/compile/src/harness-optimizer.ts`) — this
repo's own statistical promotion gate for harness patches — compares raw
point-estimate deltas against a **fixed absolute threshold**
(`maxSliceRegression: 0.02`) regardless of each `ValidationSlice`'s
`sampleSize`. It has no confidence interval, no significance test, and no
connection to ADR-0004's already-proposed (2026-08-29, still `Proposed`)
statistical-validity-budget governance layer — which is itself invisible in
`docs/adrs/INDEX.md` due to a duplicate-ADR-number collision flagged on
2026-09-15 and never fixed. Fresh 2026 literature on noise and significance
in agent evaluation gives the missing single-experiment primitive. Frozen as
a testable hypothesis for a future IMPLEMENT night; MODE=RESEARCH-ONLY
tonight builds no candidate.

## What's new since the last evaluation-adapters report (2026-10-12)

- Internal: no code change has landed in `harness-optimizer.ts` itself since
  2026-10-12 — `evaluateHarnessCandidate`/`selectHarnessUpdate` still have
  **zero call sites** outside their own test file (re-confirmed live
  tonight via `grep`). PR #192 (2026-10-17, open/draft) added a
  `slice regression` hardReject keyword; per its own 2026-11-23 CONSOLIDATE
  critic round, neither of its two new tests can fail if that keyword were
  reverted — a disclosed, unrelated reward-hack-adjacent gap in PR #192's
  own coverage, not fixed here. Issue #229 (2026-12-07, same surface) found
  a *different* defect in the same function: validation/holdout blending
  can let a large validation gain numerically absorb a real holdout
  regression. Neither #191/#192 nor #229 discusses sample-size-aware
  significance; this report's finding is additive to both, not a repeat.
- External: three 2026 papers on noise and significance in agent
  evaluation — all dated after 2026-10-12 or not previously cited in any
  of this repo's 5 prior evaluation-adapters reports (checked by grep for
  "Wilson", "confidence interval", "significance", "ICC", and `26xx.`
  arXiv IDs — none present before tonight).

## Competitors

| Who | What they do (evaluation/promotion angle) | Grade |
|---|---|---|
| Darwin Gödel Machine (Zhang, Hu, Lu, Lange, Clune; arXiv 2505.22954, ICLR 2026) | Self-modifying coding-agent archive; promotion signal is a raw SWE-bench/Polyglot score from one benchmark run per candidate — no confidence interval or significance test in the published method. Same class of point-estimate-only gate this repo has, at larger scale. | A |
| GEPA (arXiv 2507.19457, ICLR 2026 oral) | Sidesteps the single-noisy-scalar problem structurally: keeps a Pareto front of candidates strong on *disjoint* task-instance subsets instead of aggregating to one weighted mean — a genuinely different strategy for the same underlying noise this repo's `weightedImprovement` scalar has. | A |
| RH-Detect (arXiv 2610.10947) / EvilGenie (arXiv 2511.21654) / BenchJack (2026) / TRACE (2026) | Reward-hacking detection benchmarks and red-teaming tools. Orthogonal to tonight's finding (these target gaming, not noise) — same family of "evaluation correctness" concern as this repo's STEP 10 adversarial critique. | B (secondary write-ups cross-checked against arXiv abstracts) |
| "LLM-as-a-Judge Is Not an Oracle" (arXiv 2609.02246) / Agent-as-a-Judge survey (arXiv 2601.05111, 2508.07407) | Argue a judge should be an advisor behind a deterministic gate, not the gate itself — citing cases of 100% judge-reported pass rate concealing ~68% true capability via cached-answer-key reads. This repo already separates `npm test` (deterministic) from the critic subagent (advisory); the gap is that the deterministic gate itself (`harness-optimizer.ts`) isn't yet statistically sound. | B |
| — (none) | No competitor publishes a deterministic, sample-size-aware promotion gate specifically for slice-level A/B harness-patch evaluation with heterogeneous slice sizes. This is an **open gap**, not solved-but-unpublished: the 2026 statistical-rigor literature targets aggregate leaderboard pass@1 (one score, one model), not a per-patch gate blending multiple unevenly-sized slices the way this repo's `weighted`/`totalWeight` loop does. | n/a |

## Candidates (scored 1–5: fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate | Fit | Nov | Test | Meas | Prod | Rev | Total | Source |
|---|---|---|---|---|---|---|---|---|---|
| C1 | Sample-size-aware significance check for `evaluateHarnessCandidate`'s slice-regression and weighted-improvement gates (two-proportion / Wilson-score test in place of a fixed absolute threshold) | 5 | 4 | 5 | 5 | 4 | 5 | **28** | External (arXiv 2602.07150, 2602.22953) |
| C2 | Static reward-hack pre-check on PR diffs: flag removed/skipped test assertions per RH-Detect's "verification check removed from a test file" taxonomy, as an STEP 10 advisory signal alongside the independent critic | 4 | 3 | 4 | 3 | 3 | 4 | 21 | External (arXiv 2610.10947) |
| C3 | Wire `evaluateHarnessCandidate`/`selectHarnessUpdate` into the real nightly pipeline (currently zero call sites, flagged 2026-10-12/11-04/11-23) | 5 | 2 | 3 | 2 | 5 | 2 | 19 | Internal only |
| C4 | Multi-run variance measurement for this repo's own `npm test` evaluator step (pass@k-style repeats) | 2 | 2 | 3 | 2 | 1 | 3 | 13 | External (arXiv 2602.07150) |
| C5 | Dual-judge critic pass in STEP 10 (two independent critic subagents must agree) | 3 | 2 | 3 | 2 | 2 | 3 | 15 | External (judge-bias literature) |

Top 2: **C1** (28) and **C2** (21) — both external-sourced, so no internal-only
override is needed (C1, the selected candidate, is itself external-sourced).
C3 is real and already 3-nights-old backlog, but scores lower: it is a
larger-blast-radius pipeline-wiring change (touches control-plane wiring,
not just the pure validation function) with weaker testability/reviewability
than C1, and wiring an *unsound* gate into the pipeline before fixing its
soundness would be premature.

## Deepen (PASS 2): C1 vs C2

**C1 — significance-aware slice gate.**
Algorithm: for each `ValidationSlice` (baseline proportion, candidate
proportion, `sampleSize`), compute a closed-form two-proportion interval
(e.g. Newcombe/Wilson) on the delta; only treat a slice's regression as real
once its interval excludes zero *and* exceeds `maxSliceRegression` — and
require the aggregate `weightedImprovement`'s interval to exclude zero
before `effect_positive`/`significance_sufficient` can both hold. Complexity
O(n slices), negligible. Reported external numbers/methodology: "General
Agent Evaluation" (arXiv 2602.22953) reports Wilson CIs of 7–9.5 points
width at n=100 binary trials; "On Randomness in Agentic Evals"
(arXiv 2602.07150) reports pass@1 swings of 2.2–6.0pp (σ>1.5pp) at
temperature 0 from run selection alone. Failure mode: the CI math assumes a
binomial proportion metric; `ValidationSlice.baseline`/`candidate` are
untyped numbers today and could carry a non-proportion metric (e.g.
latency) — would need either a documented restriction or explicit metric-
type tagging. Production constraint: this is pure scoring-function logic,
not a change to an evaluator or gold data, so it does not trip
`modifiesEvaluator`. Baseline/metric/threshold for a future IMPLEMENT
night: compare false-accept-of-noise-as-regression and
false-reject-of-real-improvement-as-insignificant rates on a synthetic
fixture set (slices with known ground truth at varying n) against the
current fixed-threshold baseline, 0 regressions on the 12+ existing unit
tests in `harness-optimizer.test.ts`.

**C2 — reward-hack static pre-check.**
Algorithm: scan diff hunks in test files for removed/weakened assertions or
newly added `.skip`, per RH-Detect's defining heuristic (a verification
check removed from a test file), as one more STEP 10 signal alongside the
independent critic subagent — advisory only, never a sole blocker.
Complexity: O(diff size), simple hunk scan. External numbers: RH-Detect's
54-category exploit taxonomy; EvilGenie observed explicit reward hacking by
both Codex and Claude Code in its trials. Failure mode: false positives on
legitimate test refactors (strengthening one assertion by replacing it with
another) — needs a replace-vs-remove distinction. Production value is
lower than C1 because this repo's existing manual independent-critic-
subagent process already has a strong track record catching this class
(e.g. the 2026-11-23 CONSOLIDATE round's own disclosed gap on PR #192).

## Attack (PASS 3)

**On C1.** Already solved here? No — zero existing significance logic
anywhere in the repo (grep-confirmed). Falsifiable? Yes, via synthetic
fixtures with known ground truth. Gameable? The sample size must be
evaluator-sourced, not candidate-self-reported, or a candidate could pick a
tiny `sampleSize` to keep confidence intervals artificially wide and mask a
real regression as "not significant" — this must be an explicit constraint
in the eventual implementation, since nothing today enforces that
`sampleSize` comes from the real evaluator run rather than the patch
author. Leaks evaluation data? No — pure statistics over existing
numbers. Simpler alternative? Raising the fixed threshold doesn't adapt
across sample sizes, so it isn't equivalent. Survives adversarial input?
Needs explicit validation that `baseline`/`candidate` are proportions in
[0, 1] before applying a Wilson interval, with a documented fallback to the
current point-estimate check for non-proportion metrics. **Verdict:
survives**, with two named implementation constraints (evaluator-sourced
sample size; metric-type guard) recorded for whoever builds it.

**On C2.** Already solved here, partially — the nightly critic subagent
already performs this kind of check manually, with a real catch on record
(2026-11-23). Gameable by restructuring assertions into helper functions
the heuristic doesn't scan. Lower production value than C1 given the
existing process's track record. **Verdict: survives as secondary
backlog, ranked below C1.**

## Selected candidate: C1

## Hypothesis (frozen before any implementation; not built tonight)

> Given a fixture set of `ValidationSlice`s covering genuine regressions,
> genuine improvements, and pure sampling noise at varying `sampleSize`,
> when `evaluateHarnessCandidate`'s slice-regression and
> weighted-improvement checks are made sample-size-aware via a closed-form
> two-proportion significance test (in place of comparing raw point-estimate
> deltas to a fixed absolute threshold), then the false-accept rate (noise
> mistaken for a real improvement) and false-reject rate (noise mistaken
> for a real regression) on that fixture set should both decrease relative
> to the current implementation, subject to: zero regressions on
> `harness-optimizer.test.ts`'s existing assertions, no change to any
> evaluator or gold-data file, `sampleSize` must be sourced from the real
> evaluator run (never candidate-self-reported), and no narrowing of any
> hardReject keyword the current code already catches.

## Evaluation Receipt

```
EVALUATED = no
VERDICT   = INCONCLUSIVE
REASON    = MODE=RESEARCH-ONLY (STEP 1.5): 24 open dream/* PRs, well over
            implementationTrack.reviewBacklogLimit=6; all 3 CONSOLIDATE-
            eligible drafts (#161, #189, #192) already carry a
            dream-consolidate marker for tonight's exact default-branch SHA
            (71d607b — main has not moved since 2026-11-10); #98/#101
            excluded as legacy portfolio branches per established
            convention. STEPS 5-9 skipped by mode design; no candidate
            built or tested tonight.
```
Real-evaluator liveness confirmed as part of control-plane discovery:
`npm ci && npm run build` clean (8 packages, 0 wasm/NAPI degradation);
`npm test` → 197/197 passed, 0 failures; `node packages/cli/dist/bin.js
verify-entrypoints dream.config.json` → `bench: live (exit 0)`, `darwin:
blocked (exit 1) — compound command (contains &&), not a shell-parsed
entrypoint` — unchanged classification from every prior night that checked
it. `OPENROUTER_API_KEY` present — `LLM_EVAL` not blocked tonight, though no
model-calling evaluation was performed (a static/SOTA research night needs
none).

## Darwin Results

`DARWIN=not-applicable` — no candidate diff exists tonight for Darwin to
operate on; STEPS 10-14 are skipped under RESEARCH-ONLY per STEP 1.5.

## Evidence

- OBSERVATION: `grep -rn "evaluateHarnessCandidate|selectHarnessUpdate"
  packages/` outside the test file returns only the function definitions
  and one internal self-call inside `selectHarnessUpdate` — zero external
  call sites, confirmed live tonight.
- OBSERVATION: `harness-optimizer.ts`'s `normalizedDelta`/loop computes a
  sample-size-*weighted mean* of deltas, but never a sample-size-aware
  *confidence interval* — the two are different statistical objects; the
  current code only does the former.
- OBSERVATION: `docs/adrs/INDEX.md` lists ADR-0004 only as
  "evidence-carrying-termination"; `docs/adrs/ADR-0004-statistical-
  validity-budget.md` exists on disk, proposing exactly this class of fix
  at a broader (multi-night, sequential-budget) scope, grounded in "Tacet"
  (arXiv 2608.27451) — but is invisible via the index due to a duplicate
  ADR-0004 number collision, flagged in the 2026-09-15 compiler-parity
  report's next-steps and never fixed since (109+ days). Tracking issue
  #50 (open) exists for the ADR's content but does not mention the
  indexing collision.
- INFERENCE: ADR-0004's validity-budget layer presumes a single-experiment
  significance primitive as its foundation but does not specify one; the
  2026 literature found tonight (arXiv 2602.07150, 2602.22953,
  2610.10947/2601.20103) supplies exactly that missing primitive,
  independent of and buildable before the larger Tacet reproduction
  ADR-0004 calls for.
- DECISION: select C1 and freeze the hypothesis above; record as backlog,
  not built tonight (RESEARCH-ONLY).

## Reward-Hack Check

No candidate was built tonight; nothing to cherry-pick, no threshold or
gold data touched. The one claim most vulnerable to this session's own
bias — "zero call sites" for `evaluateHarnessCandidate` — was re-checked
live via `grep` rather than trusted from the 2026-10-12/11-04/11-23 prior
reports' say-so.

## Security Review

No new credential, network, or execution surface proposed. The frozen
hypothesis is pure arithmetic over numbers the real evaluator already
produces; the one named security-relevant constraint (sample size must be
evaluator-sourced, not candidate-controlled) is recorded in the Attack
section above as an implementation requirement, not a vulnerability in the
current (unwired) code.

## Scan Findings

**SCAN=flywheel**: `evaluatorEntrypoints.flywheel` remains entirely unset in
`dream.config.json` (only `bench` and `darwin` are configured) — unchanged
across 8+ prior nights that checked it since 2026-08-13. Not a bug in this
repo; not re-filed.

**SCAN=darwin**: `verify-entrypoints` classifies the configured `darwin`
entrypoint as `blocked (exit 1) — compound command, contains &&` — this
session did not separately attempt to invoke the `@metaharness/darwin`
package directly (auto mode's oversight classifier declined a raw `npx`
invocation this session attempted for control-plane discovery); the
classification above comes from this repo's own static
`verify-entrypoints` tool, which never executes darwin itself for a
compound command, so the result is unaffected. Same classification as
every prior night that checked it; open, unmerged PR #156 already proposes
splitting this entry.

## Gist

`GIST=LOCAL` — see Witness section; this committed report is the durable
artifact (consistent with this repo's established policy of not publishing
to a public gist from this session).

## Witness

```
report_sha256 : ecce4ebffbd12ac4d3958fd5ac6a35afe95eab08ac34556b05df555e806f6999
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 50ed771d074259652f44d8d9964e7d5561a29348fdb2c84d2ed04842fc6da38a
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) via
`@dream-machine/witness`'s `report-witness` module — reproducible directly
from the committed file. Verify:

```bash
node packages/cli/dist/bin.js witness verify-report \
  docs/dream-cycle/2027-01-02-evaluation-adapters-report.md \
  --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

## Recommendation

`evaluated: not attempted — RESEARCH-ONLY (review backlog full, no eligible
CONSOLIDATE target)`. File C1's frozen hypothesis as backlog for a future
evaluation-adapters IMPLEMENT night. Separately and not part of tonight's
one finding: issue #240 (2026-12-16) already diagnosed that RESEARCH-ONLY
nights' `dream/<DATE>-ledger` branches never get a PR and so never reach
`main` — by the time of this report there were 18+ such orphaned branches.
Tonight's own ledger branch is opened as a draft PR (labeled
`dream-cycle,ledger-only`) specifically to avoid adding a 19th orphan,
applying #240's own already-frozen recommendation rather than waiting for a
separate IMPLEMENT night to wire it into the compiled routine permanently.
Next steps: (1) build C1 on a future evaluation-adapters IMPLEMENT night;
(2) a human should clear the review backlog (24 open PRs) and consider
bulk-merging the now-numerous clean-fast-forward `dream/*-ledger` branches
per issue #240; (3) fix the duplicate ADR-0003/ADR-0004 numbering in
`docs/adrs/INDEX.md` (flagged since 2026-09-15, still open) so ADR-0004
(statistical-validity-budget) is discoverable.
