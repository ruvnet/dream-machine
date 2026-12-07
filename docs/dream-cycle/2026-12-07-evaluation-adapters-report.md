# Evaluation-Adapters SOTA Report — 2026

**Repo**: `ruvnet/dream-machine` · **Night**: 2026-12-07 · **MODE**: RESEARCH-ONLY (STEP 1.5) · **DEEP**: evaluation-adapters · **SCAN**: flywheel, darwin · **Slot**: 2 (of 5, `DAYINT % 5`) · **Bonus moduli**: none (`DAYINT % 25 = 7`, `DAYINT % 75 = 32`) · **Session commit**: `71d607bea6608180b8c41980dc5386526d3f1f16`

## TL;DR

Review queue is saturated: 21 open `dream/*` PRs, 0 merged since 2026-11-06 (31
nights), and the 3 drafts that look eligible for CONSOLIDATE (#161, #189,
#192) each already carry a `dream-consolidate` marker for today's exact
default-branch SHA from 2026-11-10/11-18/11-23 — main has not moved since.
Per STEP 1.5 this forces **MODE=RESEARCH-ONLY**: full deep research, no new
candidate, no PR.

Research finding: `evaluateHarnessCandidate()`
(`packages/compile/src/harness-optimizer.ts`) — this repo's own trace-driven,
held-out-gated harness-patch promotion gate, still zero call sites after 2
prior hardening nights (2026-10-12 `#177`, `#192`) — blends validation-split
and holdout-split deltas into **one** sample-size-weighted
`weightedImprovement`. External 2026 practice (PRISM/Airbnb, HarnessOpt-Bench,
Self-Harness) treats the held-out metric as the decisive, final arbiter,
touched once, never diluted by a larger validation sample. Today, a large
validation-sample improvement can numerically absorb a real, sub-threshold
holdout regression and still net ACCEPT. Independent adversarial critique
(separate subagent, see Reward-Hack Check) confirms the gap is real, not
already closed by `requireHoldout` (which only guards *absence* of holdout
evidence, not its *quality* once present) — but found the proposal as
originally framed incomplete on 3 points, folded into the frozen hypothesis
below. Recorded to backlog (`evaluated: no`) for a future IMPLEMENT night;
not built tonight (RESEARCH-ONLY).

## What's new since the last evaluation-adapters report (2026-10-12)

The 2026-10-12 report's Competitors table cited only DSPy/GEPA, OpenHands,
SWE-agent, Sakana AI Scientist, and AutoGPT lineage — none of the papers this
repo's own `ADR-0003` already names (AutoSaddler, Prime Agent), and none of
the closely-adjacent 2026 harness-optimization literature below, most of
which postdates or was simply never surfaced in that report:

- **ActiveSaddler** (arXiv:2610.00906, Oct 2026) — curriculum-learning
  follow-up to AutoSaddler; not previously surfaced on this surface.
- **CoHARL** (arXiv:2610.36469, Oct 2026) — co-evolves agent policy and
  harness jointly via RL; not previously surfaced.
- **"Can LLMs Improve Their Own Harness? A Controlled Study on ARC-AGI-3"**
  (arXiv:2610.30499, Oct 2026) — a direct, skeptical controlled study of
  Prime Agent's claims; found a gap between autonomous harness engineering
  and reliable self-improvement. Materially tempers the ADR-0003 citation of
  Prime Agent's 30%→95.5% headline number.
- **"Auditing Harness Tampering in Self-Improving Agents"**
  (arXiv:2609.00069, Sept 2026) — modified harness components are inherited
  and retained across iterations, so integrity failures compound across
  cycles; argues for auditing at the level of iterative harness code changes,
  not just single-task cheating.
- **"Where Does Harness-Optimization Value Live?"** (arXiv:2609.02889, 2026)
  — nearly all optimization value in a 4-slot harness search lived in one
  slot (reflection/control); uniform budget-splitting across slots froze the
  others at their seed. Directly informed tonight's framing: a combined,
  undifferentiated score can hide where value (or harm) actually sits.
- **PRISM / "Beyond Prompts: Measuring and Optimizing LLM Tool-Agent
  Harnesses"** (Airbnb, arXiv:2609.05736, 2026) — held-out scorecard touched
  exactly once, reported as the decisive number.
- **HarnessOpt-Bench** (arXiv:2608.06301, Aug 2026) — benchmark scores the
  final candidate by normalized gain over seed on a held-out partition kept
  inaccessible throughout search.
- **Self-Harness** (arXiv:2606.09498, Jun 2026) — candidate edits promoted
  only if they improve without measurable degradation on held-out tasks; a
  named critique of its own held-out methodology (held-out traces hidden from
  the *proposer* but still used by the *promotion gate*) is itself directly
  relevant to how "decisive" a held-out signal can honestly be called.
- **Meta-Harness** (Stanford, arXiv:2603.28052, Mar 2026) — unrelated
  academic project, naming collision only: this repo's own `@metaharness/*`
  npm scope (`darwin`, `flywheel`) shares no authorship or codebase with
  Stanford IRIS Lab's "Meta-Harness." Flagged for awareness, not actioned
  tonight (out of slot; existing unpinned-npx/exact-version pinning already
  mitigates supply-chain risk from the name collision).
- **RewardHackingAgents benchmark** (arXiv:2603.11337, 2026) — evaluator
  tampering found in ~50% of natural-agent episodes, eliminated by evaluator
  locking (25–31% median runtime overhead). Directly validates this repo's
  own `modifiesEvaluator`/`expandsAuthority` hard-reject keywords as the
  right category of gate, already present before tonight.

Diff against 2026-10-12: that report's candidate only touched the
`hardReject` keyword list (added `'no declared harness surface'`); it never
touched the `weighted`/`totalWeight`/`maxRegression` accumulation loop or
any split-aware blending question. Confirmed directly from source and from
tonight's independent critic: **no mechanism overlap** between that fix and
tonight's finding.

## Competitors

| Project | Relevant practice | Grade |
|---|---|---|
| AutoSaddler | Offline learning over execution failures; diagnosis → structured patch → validation-based selection; reports +9.0/+9.6/+10.0 pts on GAIA2/SWE-Bench Pro/Terminal-Bench 2.0 (author-reported, cross-source figures disagree on exact benchmark set). | B (official preprint, author-reported, not independently reproduced; secondary sources disagree on specifics) |
| Prime Agent | Continual harness persisting memory/skills/prompts across trajectories; reports ARC-AGI-3 RHAE Best@1 30%→95.5%. A separate controlled study (arXiv:2610.30499) finds a gap between autonomous harness engineering and reliable self-improvement. | B (official preprint; company-reported headline number explicitly contested by an independent follow-up study) |
| Self-Harness | Verifier-grounded failure clustering; promotes edits only without held-out degradation; one critic argues held-out scores feed the promotion gate even though the proposer never sees held-out traces — "validation-gated tuning," not broad generalization. | B (official preprint + a named independent critique of its own methodology) |
| PRISM (Airbnb) | Held-out scorecard split from the entire search process, touched exactly once for final reporting; reports 10–15 pt held-out lifts. | A (named organization, preprint with explicit methodology split) |
| HarnessOpt-Bench | Benchmark scoring final candidates by held-out-partition gain, inaccessible throughout search — closest formalization of "promotion gate" semantics surveyed. | A (benchmark paper, explicit protocol) |
| DSPy/GEPA | Pareto-frontier candidate retention over a frozen validation set; structurally invalid candidates are not separately classified from under-evidenced ones in the public method description. | A (ICLR 2026 oral, official docs) |
| OpenHands | Fixed-eval-set pass/fail harness reporting; no published severity-ordered promotion gate. | B (official docs) |
| SWE-agent | Per-instance SWE-bench scoring; no autonomous promotion-gate concept — a human reads the scores. | C (public docs/commentary) — **none-row**: no promotion-gate practice exists to grade because SWE-agent deliberately keeps a human in the acceptance loop; not an oversight on their part. |
| Sakana AI Scientist | Self-review/idea-filtering before experiments run, and an ensembled reviewer-LLM score after; no published "structural validity hard-fails regardless of evidence completeness" ordering comparable to this repo's `hardReject`/`inconclusive` split. | A (Nature, Mar 2026, peer-reviewed) |
| AutoGPT lineage | No documented holdout-gated promotion mechanism. | C — **none-row**: broader autonomy was always the design goal here, not evaluation rigor; a documented gap in that lineage's own priorities, not a finding against them. |
| Darwin Gödel Machine / HyperAgents | Empirical validation of each self-modification against a benchmark before archiving; no published validation/holdout split-aware scoring distinct from this repo's single-score design — i.e. DGM-lineage work has the *same* undifferentiated-score shape this report is critiquing in this repo's own code. | A (ICLR 2026 poster + Meta follow-up) |
| "Auditing Harness Tampering" | Modified components inherited/retained across iterations; audits iterative code changes, not single-task cheating. | A (2026 preprint) |

No competitor surveyed implements exactly tonight's proposed fix (split-aware
decisive holdout scoring); DGM-lineage work shares the same undifferentiated-
score shape being critiqued here, which is itself evidence this is a live gap
in the broader field's promotion-gate designs, not a solved problem imported
wholesale.

## Candidates considered (scored 1–5: fit / novelty / testability /
measurability / production-value / reviewability)

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Total | External import? |
|---|---|---|---|---|---|---|---|---|---|
| A | Wire `evaluateHarnessCandidate`/`selectHarnessUpdate` into the live STEP 12-14 Darwin gate | 5 | 2 | 5 | 4 | 5 | 4 | 25 | No (internal wiring) |
| **B** | **Split-aware decisive holdout scoring** (selected) | 5 | 4 | 5 | 4 | 4 | 4 | **26** | **Yes** (PRISM/HarnessOpt-Bench/Self-Harness) |
| C | Trace-level fixed/regressed/still-failing/still-passing tracking (AutoSaddler-style) | 4 | 4 | 3 | 3 | 3 | 2 | 19 | Yes (AutoSaddler) |
| D | Provenance/authenticity gate on `sourceTraceIds` (anti-tampering, per arXiv:2609.00069 / RewardHackingAgents) | 4 | 5 | 3 | 3 | 4 | 3 | 22 | Yes |
| E | Validate `maxChangedLines: 0` division-guard edge case (internal-only) | 3 | 1 | 4 | 2 | 2 | 5 | 17 | No |

B scores highest and is itself an external-technique import, so no override
justification is needed. A (wiring) remains the second-highest-value item —
recorded as a related, separate backlog entry (Next Step 2, carried forward
again) rather than folded into B, since wiring a dead-code module into a live
gate is not "one conceptual change" alongside also changing that module's
scoring semantics.

## Hypothesis (frozen; backlog item for a future IMPLEMENT night — not built
tonight, RESEARCH-ONLY)

> Given `evaluateHarnessCandidate()` computes `weightedImprovement` as a
> single sample-size-weighted average blending every slice's delta
> regardless of `split`, when a candidate carries validation slices with
> much larger `sampleSize` than its holdout slices and a materially larger
> positive delta, then a holdout slice with a real, sub-`maxSliceRegression`-
> threshold negative delta can be fully absorbed into a net-positive combined
> score and ACCEPT — matching neither PRISM's nor HarnessOpt-Bench's practice
> of treating the held-out metric as decisive and untouched-by-search-volume.
>
> Fix: compute `holdoutImprovement` as its own sample-size-weighted average
> scoped to only `split: 'holdout'` slices (same methodology as today's
> combined average, just subset), and when any holdout slice exists, gate
> the `'weighted validation improvement is not positive enough'` reason on
> `holdoutImprovement` instead of the combined `weightedImprovement` (falling
> back to the combined average, unchanged, only when zero holdout slices
> exist). The existing per-slice `maxSliceRegression` hard-reject check is
> **unchanged** and stays global across all slices — this is an *additive*
> gate, not a replacement, so a single large-magnitude regression on any one
> slice (validation or holdout) is still caught exactly as today.
>
> **Required before this is implementable** (per independent critic, folded
> in now so a future night does not have to redo this analysis):
> 1. *Multi-holdout aggregation spec*: `holdoutImprovement` must be the
>    sample-size-weighted average across **all** holdout slices, consistent
>    with today's combined-average methodology — this does not by itself
>    solve mixed-sign multi-holdout dilution (a large positive holdout slice
>    masking a small negative one one level down), which remains bounded only
>    by the unchanged, still-global `maxSliceRegression` per-slice check. This
>    must be stated explicitly in the implementation, not left implicit.
> 2. *Why not just tighten `maxSliceRegression`*: rejected as non-equivalent
>    — a uniform tighter threshold applies identically to (typically larger,
>    noisier) validation slices, raising false-reject rate there, and still
>    would not catch a regression diffused across several holdout slices
>    each individually under threshold. Must be stated in the PR body as the
>    anticipated first pushback, with this reasoning, not left for a reviewer
>    to ask.
> 3. *New gameability surface*: elevating holdout to sole-decisive status
>    raises the payoff for mislabeling a regression-bearing slice's `split`
>    field as `'validation'` (or padding a friendly `'holdout'` slice) —
>    `slice.split` is caller-supplied with zero provenance check today, and
>    this proposal does not close that; it must ship with an explicit
>    disclosed-not-fixed note (or, better, be paired with a `split`
>    provenance/authenticity check sourced from the pipeline, not the
>    patch's own self-report) before it is wired into anything
>    authoritative. Given zero live callers today, disclosing this without
>    fixing it is acceptable for a single-conceptual-change night; wiring
>    (Candidate A) must not proceed until this is closed.
>
> Falsifiable test vectors for a future night: (a) every currently-ACCEPTing
> fixture in `harness-optimizer.test.ts` whose holdout delta (if present) is
> non-negative must stay byte-identical; (b) the motivating vector
> `slices=[{validation,0.5→0.9,n=1000},{holdout,0.5→0.485,n=50}]` (holdout
> delta −0.015, under the 0.02 default threshold) must flip from today's
> ACCEPT to REJECT/INCONCLUSIVE; (c) every existing REJECT/INCONCLUSIVE
> fixture must stay byte-identical.

## Benchmarks

No new benchmark run tonight — this is RESEARCH-ONLY, no candidate was
built. The motivating vector above was traced by hand against the published
source of `evaluateHarnessCandidate` (read, not executed against a modified
build, since no candidate exists yet); arithmetic: combined weighted =
(1000×0.4 + 50×(−0.015)) / 1050 = (400 − 0.75) / 1050 ≈ 0.3802, which is
> `minWeightedImprovement` (0) and does not trip `maxSliceRegression`
(|−0.015| < 0.02) — consistent with today's code returning ACCEPT for this
input class, subject to the other structural checks passing. This is
arithmetic verification of the *existing* function's documented logic, not
an executed benchmark; graded accordingly below.

## Evaluation

```
EVALUATED = no
VERDICT   = INCONCLUSIVE
REASON    = MODE=RESEARCH-ONLY (STEP 1.5): 21 open dream/* candidate PRs,
            0 eligible for CONSOLIDATE (the 3 draft+ACCEPT candidates
            already carry today's exact default-branch-SHA consolidate
            marker from 2026-11-10/11-18/11-23; main static since
            2026-11-06). No candidate built or tested tonight by design,
            not due to a blocked evaluator or missing credentials
            (OPENROUTER_API_KEY present; LLM_EVAL not blocked). Finding
            recorded to the implementation backlog for a future IMPLEMENT
            night.
```

## Reward-Hack Check (research-proposal attack, not a code review — no
candidate code exists to attack)

Independent adversarial critic (separate subagent, no repo write access,
instructed to try to kill the proposal): overall verdict **"survives as a
legitimate research-backlog candidate; not yet implementable as written."**
Per-axis: (1) already-solved-by-`requireHoldout` — CLEAR, gap is real, that
check only guards absence of holdout evidence, not quality once present;
(2) falsifiable — CONCERN, needed the multi-holdout aggregation spec now
folded into the hypothesis above; (3) gameable — CONCERN bordering BLOCKING,
needed the `slice.split` self-report gameability disclosure now folded in;
(4) simpler-alternative — confirmed non-equivalent, reasoning now folded in;
(5) edge cases — CLEAR modulo (2); (6) production relevance given zero live
callers — CONCERN but not disqualifying, explicitly flagged as an
opportunity-cost tradeoff against the 21-PR review backlog, consistent with
tonight's own MODE=RESEARCH-ONLY finding. The critic independently confirmed
(by reading the source directly) that the 2026-10-12 report's own candidate
never touched the accumulation loop this finding is about — no mechanism
overlap between the two fixes.

## Security Review

No candidate code was written tonight, so there is no new blast radius to
assess directly. For the *proposal itself*: axis 3 above (`slice.split`
self-report gameability) is the one security-relevant property surfaced —
recorded as a required precondition before this scoring change is ever wired
into anything authoritative (Candidate A), not actioned tonight since
`harness-optimizer.ts` has zero live callers today and this is a backlog
item, not a shipped change. `RewardHackingAgents` (arXiv:2603.11337) and
"Auditing Harness Tampering" (arXiv:2609.00069) both independently support
treating self-reported classification metadata (like `slice.split`) as an
adversarial-trust boundary once a module becomes load-bearing — directly
applicable once Candidate A (wiring) is eventually attempted.

## Scan Findings

**SCAN=darwin**: `npm view @metaharness/darwin@0.12.0 version` resolved
cleanly tonight (registry reachable, exact pinned version exists):
`0.12.0`. `verify-entrypoints` classified `bench` as `live (exit 0)`; the
`darwin` entrypoint's own `&&`-compound command cannot be classified by
`verify-entrypoints` (by design — it does not shell-parse compound commands;
this exact limitation is PR #156's open, unmerged fix, read and confirmed
not duplicated by tonight's work, no overlap). No live `darwin evolve`
invocation attempted tonight (RESEARCH-ONLY, no candidate to validate
against it).

**SCAN=flywheel**: `evaluatorEntrypoints.flywheel` remains unset in
`dream.config.json`; this repo's own flywheel-shaped promotion-gate code
remains `harness-optimizer.ts`, unwired, same status as every prior night
that checked (2026-10-12 and earlier). Tonight's finding is squarely inside
this gate's own scoring logic — see Hypothesis above.

**Ledger-signals cross-check** (not this slot's surface, recorded for
completeness): ground-truth via `gh api search/issues` (not the unverified
`ledger signals` CLI default) finds the last real `dream/*` merge was
2026-11-06 (3 PRs: #139, #150, #158) — the exact date `main` froze at
`71d607b`. `zeroMergeStreak=true` is **not** a false negative tonight (31
nights since, ground-truth-confirmed, unlike several prior nights' false-
negative pattern). `LEDGER.md` on `main` is 40 days stale
(`daysSinceLastRow=40`, last row 2026-10-28) despite this freeze — the
pipeline itself (not just this slot) has been stuck for over a month with a
21-PR, zero-review backlog. This is itself the dominant finding of the
night at the portfolio level, even though it is out of tonight's slot
(ledger-signals / routine-self-review territory) and is not actioned here
beyond recording it accurately in MODE selection and this cross-check.

## Gist

`GIST=LOCAL` — `gh api -X POST gists` was refused by this session's network
proxy ("Gist writes are not permitted through this proxy.", HTTP 403), not a
missing-credential or FALLBACK condition. Per STEP 17-18 this is best-effort,
not a stop condition: this committed file
(`docs/dream-cycle/2026-12-07-evaluation-adapters-report.md`) is the durable
artifact.

## Witness

```
report_sha256 : f16e96f21e5c26d65ca9f2761feeaf61aee03b4ca29fd3190c8a736d824262c3
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 0f6712600044c12fbea4cf82937b314d6ffea800714f01ec6d66700dcef3ffe9
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-07-evaluation-adapters-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

5-step manual verifier (coreutils only, no CLI required):
1. `curl -sL <RAW_URL_OR_COMMITTED_PATH> -o report.md`
2. Strip everything from the `## Witness` heading onward (inclusive).
3. `REPORT_HASH=$(cat report.md | sha256sum | awk '{print $1}')` — must equal `report_sha256` above.
4. `printf '%s%s' "$REPORT_HASH" "71d607bea6608180b8c41980dc5386526d3f1f16" | sha256sum | awk '{print $1}'`
5. The result of step 4 must equal `witness` above.

## Recommendation

`evaluated: no` (RESEARCH-ONLY night; recorded to backlog). **Next steps**:

1. A future `evaluation-adapters` IMPLEMENT night should build the
   split-aware holdout-scoring fix above, including the three required
   additions from the independent critique (multi-holdout aggregation spec,
   explicit non-equivalence argument vs. tightening `maxSliceRegression`,
   and an explicit disclosed-not-fixed note on `slice.split` self-report
   gameability) — do not re-derive this analysis from scratch; start from
   this report.
2. Candidate A (wiring `evaluateHarnessCandidate`/`selectHarnessUpdate` into
   the live STEP 12-14 Darwin gate) remains open, separately, as the
   second-highest-scored candidate (25/30) — but must not be attempted
   before the `slice.split` provenance gap (axis 3 above) is closed, since
   wiring a self-report-gameable classifier into an authoritative gate is
   exactly the failure mode `RewardHackingAgents`/"Auditing Harness
   Tampering" describe.
3. Outside tonight's slot but the dominant portfolio-level finding: `main`
   has been static at `71d607b` since 2026-11-06 (31 days), `LEDGER.md` is
   40 days stale, and 21 `dream/*` PRs sit unreviewed with 0 merges — a
   future `ledger-signals` or `routine-self-review` night should address the
   review-backlog growth itself (e.g. the open `#204` "cap consecutive
   CONSOLIDATE nights" and `#217`/`#225` "missed self-review night"
   candidates already target adjacent parts of this exact problem and
   should be prioritized for human review).
