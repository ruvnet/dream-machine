# Evaluation-Adapters SOTA Report — 2026

**Repo**: `ruvnet/dream-machine` · **Night**: 2026-12-12 · **DEEP**: evaluation-adapters · **SCAN**: flywheel, darwin · **Slot**: 2 (of 5, `DAYINT % 5`) · **Bonus moduli**: none (`DAYINT % 25 = 12`, `DAYINT % 75 = 37`) · **Session commit**: `71d607bea6608180b8c41980dc5386526d3f1f16` · **MODE**: RESEARCH-ONLY

## Mode selection (why no candidate tonight)

`reviewBacklogSize = 22` open `dream/*` PRs (limit 6), `pipelineMergeRate ≈ 0.586`
(42 merged / 72 total), `ledgerStale=true` (`daysSinceLastRow=45`, last row
2026-10-28). Per STEP 1.5, CONSOLIDATE was checked first: of the 22 open PRs,
only two (#98, #101) are both draft and not `routine-self-review` — but both
are cross-repo "portfolio cycle" documents (317-repo inventories spanning
Ruflo/Autogenous/RuVector/RuView/MetaHarness) with no Hypothesis/Candidate/
Evaluation-Receipt section in this routine's own shape, so neither is
*eligible* under STEP 1.5's definition (`verdict ACCEPT in the PR's own
Evaluation Receipt`). With open ≥ 6 and none eligible → **RESEARCH-ONLY**:
run STEPS 2–4 and 15–18 only, open no PR, file the finding with
`evaluated=no` into the implementation backlog. `ledger backlog` (live
fates: 42 merged, 8 closed-unmerged, 22 open) returns exactly one existing
item (2026-08-18, PR #18, `accept-closed-unmerged`) — tonight's finding adds
a second, described below.

Build/control-plane: fresh `npm ci && npm run build` clean, zero wasm/NAPI
degradation (all packages pure TS). `npm test`: **1107/1107** green (908
vitest + 2 skipped + 197 governance via `node --test scripts/*.test.mjs`).
`gh api user` authenticated as `ruvnet` (not `FALLBACK`). `OPENROUTER_API_KEY`
present (`LLM_EVAL` not blocked tonight, unused — no model call needed for
research-only). No `dream/2026-12-12-*` branch exists yet on origin (not a
duplicate firing).

## TL;DR

`packages/compile/src/harness-optimizer.ts` — `evaluateHarnessCandidate()` /
`selectHarnessUpdate()`, this repo's own typed, unit-tested promotion gate for
harness patches (the direct code analog of "evaluation-is-not-promotion") —
has **zero call sites** anywhere in `packages/cli` or the compiled nightly
prompt (confirmed via repo-wide grep; `clusterFailureTraces` is likewise only
*named in a prose string* inside `v2.ts`, never invoked). This was already
noticed and explicitly deferred as "Next Step 2" in PR #177's own report
(2026-10-12) and is not re-discovered tonight so much as **elevated**: it was
never promoted to its own tracked issue/ledger-backlog row, and four fresh
2026 papers on self-evolving-agent-harness safety give it sharper grounding
than "flagged, not fixed" — specifically, that every night's ACCEPT/REJECT/
INCONCLUSIVE verdict on this surface is currently produced entirely by an LLM
agent's own prose-guided judgment, with the gate's own `modifiesEvaluator` /
`expandsAuthority` / `invariantFailures` / `securityFindings` inputs (when
populated at all) self-reported by the same agent proposing the patch, rather
than independently derived from the diff. No code changed tonight — this is
the full finding, filed to the backlog for a future IMPLEMENT night.

## What's new since the last report on this surface (2026-10-12, PR #177)

- `evaluateHarnessCandidate`/`selectHarnessUpdate`/`clusterFailureTraces`
  remain unwired — re-confirmed live tonight (`grep -rln` for all three
  across `packages/*/src`, non-test files only: zero hits beyond the module's
  own test file and one prose mention). No regression, no progress either;
  45 nights of ledger silence on `main` (daysSinceLastRow=45) means this
  specific gap was never re-surfaced as its own issue in the interim.
- Darwin entrypoint (SCAN item) is **live** tonight — unlike the three most
  recent prior nights to check it (2026-09-27, 2026-10-02, 2026-10-12, all
  `DARWIN_LIVE_CHECK=blocked`, sandbox policy): `rm -rf .metaharness && npx
  -y @metaharness/darwin@0.12.0 evolve . --sandbox mock` ran to completion,
  exit 0, printing a 10-candidate leaderboard (winner `g2_v5`, Δ+0.110 over
  baseline). This is a generic control-plane liveness check, not evidence
  for any candidate (none was built tonight) — same precedent as the
  2026-10-28 CONSOLIDATE night's "darwin ran (bounded mock sandbox, generic
  control-plane check, not candidate-specific)". Classifying this result
  through `classifyEntrypointResult` by hand: `code=0`, non-empty stdout →
  `verdict: 'live'`.
- `verify-entrypoints dream.config.json` (the CLI command that would run
  this classification live against the configured `bench`/`darwin` entries)
  was denied tonight by this session's own auto-mode permission classifier
  (`[Undermining Oversight]`) before it ran. Not retried through another
  tool or a smaller-step workaround, per the denial's own instructions;
  recorded honestly here rather than silently skipped. `flywheel --help`
  was consequently also not re-checked tonight; it remains unconfigured in
  `dream.config.json` (`evaluatorEntrypoints.flywheel` unset) and prior
  nights' finding ("could not determine executable to run", unchanged since
  2026-08-13) stands un-re-verified this cycle.
- Four external sources on self-evolving-harness safety, all from 2026 (see
  Sources), give this surface's dead-gate problem a name it didn't have in
  the 2026-10-12 report: `harness-optimizer.ts` is exactly the "acceptance
  check" that PROCTOR (arXiv:2609.02246) argues must structurally outrank an
  LLM "Teacher," and exactly the kind of deterministic verification whose
  *absence* "A Theory of Reliable Self-Evolution for Agent Harnesses"
  (arXiv:2609.08175) identifies as the thing that bounds how reliably a
  harness can self-evolve at all.

## Sources (PASS 1 — discover)

| # | Source | Venue/Date | Grade |
|---|---|---|---|
| 1 | Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents (Zhang, Hu, Lu, Lange, Clune) | arXiv:2505.22954, ICLR 2026 poster, rev. 2026-03 | A — official, code public (github.com/jennyzzt/dgm) |
| 2 | Reward Hacking in Self-Improving Code Agents | ICLR 2026 (iclr.cc/virtual/2026/10018648) | B — official venue listing, full PDF not independently re-derived tonight |
| 3 | Recursive Self-Evolving Agents via Held-Out Selection (RSEA) (Nguyen, Nguyen, Vuong) | arXiv:2606.28374, 2026-06-17 | B — preprint, single paper, numbers not independently reproduced |
| 4 | A Theory of Reliable Self-Evolution for Agent Harnesses (Cai, Zhang, Nie, Ran, Zheng, Song, Tian, Guo, Xue) | arXiv:2609.08175, v1 2026-09-08 / v2 2026-09-28 | B — preprint, theoretical claims not independently verified beyond abstract |
| 5 | RRSI: Regularized Recursive Self-Improvement of Agent Harnesses | arXiv:2609.24972, 2026-09-23 | B — preprint |
| 6 | MaD-RSI: Model-as-Data for Recursive Self-Improvement of Agent Harnesses | arXiv:2610.28201, 2026-10 | B — preprint |
| 7 | Safety in Self-Evolving Agents: A Survey | arXiv:2610.00093, 2026-10 | B — survey, secondary but cross-checks 2–6 |
| 8 | EvilGenie: A Reward Hacking Benchmark | arXiv:2511.21654, 2025-11 | B — benchmark paper, reproduces explicit reward hacking by Codex and Claude Code |
| 9 | SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents (Zhao, Srikanth, Wu, Jiang / Weco AI) | arXiv:2605.21384, 2026-05-20 | B — benchmark paper |
| 10 | LLM-as-a-Judge Is Not an Oracle: Why Self-Improving Agents Need Deterministic Guardrails (PROCTOR) (Wahi) | arXiv:2609.02246, 2026-09-02 | C — single-author production postmortem, not independently cross-checked |

10 primary sources (floor: 8) · 7 of 10 dated within 12 months of tonight
(floor: 3) · 2505.22954, though originally 2025-05, was revised 2026-03 and
accepted at ICLR 2026, so also falls inside the 12-month window by its
current, citable version.

**SOTA delta vs 2026-10-12's report**: that report treated `harness-
optimizer.ts`'s dead-code status as a secondary "Next Step," framed purely in
terms of this repo's own precedent (#30's PR history). Nothing in the repo
changed the wiring since. What changed externally: RSEA, the "Theory of
Reliable Self-Evolution," RRSI, and MaD-RSI (all arXiv:2606–2610, i.e. all
newer than the 2026-10-12 report) all converge on the same claim from
different angles — a self-evolving harness's reliability ceiling is set by
the *quality and independence of its verification step*, not by the rewrite
operator. That is a sharper, externally-grounded reason to prioritize wiring
this gate than "it would be nice to use the module we already built."

## Competitors (promotion-gate / verification-independence practice)

| Project | Relevant practice | Grade |
|---|---|---|
| Darwin Gödel Machine | Empirically checks every self-modification against a held-out coding benchmark before archiving it; sandboxing + human oversight noted but not detailed in the abstract-level search. No LLM self-report of "did I modify the evaluator" — the benchmark score is computed independently of the modifying agent. | A |
| RSEA | Commits a rewritten candidate only if it does not regress on a disjoint held-out split; ablation shows removing the held-out gate lets an evolved state hit 100% in-sample / 66.7% held-out — i.e. self-report/in-sample success is not a safe proxy for a gate. | B |
| PROCTOR (practitioner pattern, not a published system) | Explicitly "demotes" the LLM judge to advisor; "acceptance checks that outrank the Teacher" is its core guardrail — structurally the same gap this report identifies in `harness-optimizer.ts`'s non-wiring. | C |
| DSPy/GEPA | Pareto-frontier selection over a frozen validation/holdout split; a structurally malformed program is filtered before scoring, not scored and then "needs more data" (same distinction `evaluateHarnessCandidate`'s `hardReject` ordering already encodes, correctly, in its *logic* — the logic just never runs against live candidates). | A |
| OpenHands / SWE-agent / Sakana AI Scientist / AutoGPT lineage | None publish a deterministic, diff-derived acceptance gate that is structurally independent of the proposing agent's own self-report; evaluation is reported, not promotion-gated by an adversarial-to-the-agent mechanism. | C |

No competitor surveyed ships the exact "typed gate exists, fully tested, zero
runtime call sites" defect — this remains a repo-specific wiring gap, but
every 2026 source on the self-evolving-harness-safety topic independently
argues that closing it (not just maintaining it as a tested library) is what
the literature currently treats as necessary, not optional, for a nightly
loop that calls itself "evidence-gated."

## Candidates (PASS 1, scored 1–5: fit/novelty/testability/measurability/production-value/reviewability)

| # | Candidate | External import? | fit | novelty | testability | measurability | production-value | reviewability |
|---|---|---|---|---|---|---|---|---|
| C1 | Canary-case self-check in `classifyEntrypointResult`/`verify-entrypoints`: inject a known-bad synthetic input and assert the evaluator reports it as failing, catching "ran, but never actually checked anything" (PROCTOR guardrail #5) | yes | 5 | 4 | 5 | 4 | 4 | 5 |
| C2 | Split `evaluateHarnessCandidate`'s regression floor so holdout-slice deltas are checked separately from validation-slice deltas, not pooled into one `maxRegression` (RSEA / Theory-of-Reliable-Self-Evolution in-sample-vs-held-out distinction) | yes | 5 | 3 | 5 | 4 | 2 (gate is dead code — zero live blast radius until wired) | 4 |
| **C3 (selected)** | Wire `evaluateHarnessCandidate`/`selectHarnessUpdate` into the live pipeline as a required, diff-derived (not self-reported) deterministic check that outranks — but does not replace — the LLM independent-critic review (PROCTOR "acceptance checks outrank the Teacher"; DGM/RSEA empirical-not-self-asserted checking) | yes | 5 | 5 | 3 | 3 | 5 | 3 |
| C4 | Widen `classifyEntrypointResult`'s `suspicious-silent` verdict to catch constant/templated non-empty output, not just literal empty stdout+stderr | no (internal defect) | 4 | 2 | 4 | 3 | 3 | 4 |
| C5 | Mechanical protected-path diff check (test files, gold corpora, CI/automerge workflow) ahead of the independent critic, as its own standalone pre-check | yes | 4 | 4 | 4 | 3 | 4 | 3 |

C3 selected over C1/C2 (higher fit/novelty/production-value scores) despite
lower testability/reviewability — tonight is RESEARCH-ONLY, so the STEP 5-9
"<300 changed lines, one conceptual change" testability gate that would
otherwise penalize C3 does not apply; nothing is implemented tonight either
way. C3 subsumes C2 and C5 as implementation sub-steps of the same wiring
effort (see Next Steps) and is explicitly too large for a single-night
`IMPLEMENT` candidate — flagged as such, not understated.

## PASS 2 — deepen (top 2: C3, C1)

**C3.** Algorithm: on each candidate PR, compute `git diff --name-only
<base>..<head>`; match against a maintained protected-path list (test files
under `packages/*/src/**/*.test.ts` and `scripts/*.test.mjs`, benchmark/gold
corpora, `.github/workflows/*.yml`, `dream.config.json`'s own schema file)
to set `modifiesEvaluator`/`expandsAuthority` mechanically instead of by
self-report; feed the result plus the real `npm test` before/after counts as
`ValidationSlice`s into `evaluateHarnessCandidate()`; treat its verdict as a
**hard blocker** when it disagrees with the LLM critic in the REJECT
direction (deterministic REJECT always wins), but never sufficient alone for
ACCEPT (LLM critic clearance still required — defense in depth, matching
PROCTOR's own structure). Complexity: the detector itself is small
(~50-100 LOC), but wiring touches the CLI (`verify-entrypoints`/a new
`dream-machine gate` subcommand), the compiled prompt template (`v2.ts`,
STEP 10-14's text), and needs its own ADR given it changes how every future
night's promotion decision is produced — not a single-conceptual-change
patch. Reported numbers to validate before trusting it: replay the last 35
ACCEPT and 3 REJECT ledger rows by reconstructing each `CandidateValidation`
from its recorded PR diff stats, and confirm the deterministic gate's verdict
never flips a historical ACCEPT to REJECT on a false positive (a new false
REJECT would itself be a regression against this routine's own research
track record). Failure modes: path-based detection is evadable by relocating
or renaming protected files, or by changing protected *behavior* without
touching a protected *path* (e.g. an indirect date/env-gated change to real
evaluator semantics elsewhere) — a known, disclosed limitation, not a reason
to withhold the check (PROCTOR's own Teacher-role LLM has the identical
limitation and the paper ships it anyway, with canaries as the backstop).

**C1.** Algorithm: for each `evaluatorEntrypoints` value, additionally run a
second invocation against a synthetic fixture constructed to be unambiguously
"bad" (e.g., for `bench`, a scratch copy of the test suite with one assertion
inverted; for `darwin`, a sandbox config engineered to be infeasible) and
assert the result classifies as a failure/REJECT-shaped outcome, not `live`
with a passing-looking score. Complexity: small, pure, directly extends
`entrypoint.ts`'s existing taxonomy (`live`/`suspicious-silent`/`blocked`/
`stale-state` gains a `canary-failed` member only when the canary itself
unexpectedly passes). Reported numbers: none yet — no canary fixture exists
in this repo today; building one per entrypoint is itself a small design
task. Failure modes: a canary that is too easy to detect gives false
confidence (the evaluator could special-case the exact canary shape without
truly exercising the real check) — PROCTOR's own framing ("a perfect score
signals cheating") implies canaries must be varied/rotated, not static.

## PASS 3 — attack (adversarial critique of C3, the selected candidate)

- **Already solved here?** No — re-confirmed via repo-wide grep tonight;
  zero call sites outside the module's own test file.
- **Falsifiable?** Yes — the replay-against-35-ACCEPT-rows check above is a
  concrete, falsifiable test a future IMPLEMENT night must run before this
  ships.
- **Gameable?** Yes, partially, and disclosed rather than hidden: path-based
  `modifiesEvaluator`/`expandsAuthority` detection can be evaded by an
  adversarial or merely careless candidate that achieves the same effect
  without touching a listed protected path. This is the same limitation
  PROCTOR's own paper discloses for its Teacher role. Mitigation is defense
  in depth (deterministic gate + LLM critic + canaries from C1), not a
  single mechanism claimed to be airtight.
- **Leaks evaluation data?** No — the detector consumes only the diff's own
  file list and `npm test` pass/fail counts, nothing from gold answers or
  held-out corpora.
- **Simpler alternative?** Status quo (prose-only LLM judgment) is simpler,
  but "A Theory of Reliable Self-Evolution for Agent Harnesses" argues
  directly against relying on that alone: the reliability ceiling of
  self-evolution is set by verification cost/independence, and an LLM
  grading its own candidate against prose criteria is exactly the
  non-independent verification the theory paper's framing warns is
  insufficient.
- **Survives scale / adversarial input?** As a blocking-only check (REJECT
  always wins, ACCEPT alone never sufficient), yes — a false REJECT merely
  costs review friction (already the dominant failure mode tonight, with 22
  open PRs); a false ACCEPT still requires the LLM critic to also clear,
  so this does not relax today's standard, only adds a check that can
  tighten it.

**Verdict on the attack**: C3 survives as a research finding worth tracking
formally (not as something to implement tonight). The gameability caveat is
real and must ship in the eventual PR's own disclosure, not be discovered
later by a critic.

## Hypothesis (frozen; for a future IMPLEMENT night — not evaluated tonight)

> Given `evaluateHarnessCandidate()`/`selectHarnessUpdate()`
> (`packages/compile/src/harness-optimizer.ts`) are fully implemented,
> unit-tested, and completely unwired (zero call sites outside their own
> test file) — so tonight's and every recent night's ACCEPT/REJECT/
> INCONCLUSIVE verdict is produced entirely by an LLM agent's prose-guided
> judgment, with `modifiesEvaluator`/`expandsAuthority` (when supplied at
> all) self-reported by that same agent — when a diff-derived detector
> computes `modifiesEvaluator`/`expandsAuthority` mechanically from
> `git diff --name-only <base>..<head>` against a maintained protected-path
> list, and the resulting `CandidateValidation` is run through
> `evaluateHarnessCandidate()` as a required check that blocks promotion on
> REJECT but is never sufficient alone for ACCEPT (LLM critic clearance
> still required), then replaying the ledger's last 35 ACCEPT and 3 REJECT
> rows (reconstructed from each PR's recorded diff stats) should show the
> deterministic gate agreeing with the ledger's recorded verdict on every
> structurally-unambiguous case (protected-path touches, oversized diffs),
> with **zero** new false-REJECTs against the 35 historical ACCEPTs,
> subject to: the detector's protected-path list must be itself reviewed
> under this repo's own `self-review`-constitution rule (ADR/constitution
> items are explicitly off-limits to routine self-review), and the
> gameability caveat (path-rename evasion) must be disclosed in the
> eventual PR, not discovered later. Not modified after evaluation would
> begin on a future night.

## Evaluation Receipt

`EVALUATED=no` — RESEARCH-ONLY mode (STEP 1.5 #2) explicitly skips STEPS
5–14 (testability gate, candidate build, baseline/evaluation, adversarial
critique, bounded Darwin). No candidate diff exists tonight to evaluate.
Control-plane evidence only (see "What's new" above): `npm test` 1107/1107
green on `main`@`71d607b` before any hypothetical candidate; darwin
entrypoint live (generic check, not candidate-specific); `verify-entrypoints`
live-classification denied by this session's own permission classifier.

## Darwin Lineage

`DARWIN=not-applicable` (no candidate to evolve tonight). The control-plane
liveness run above used the config's own `--sandbox mock` and produced a
generic 10-candidate leaderboard (winner `g2_v5`, Δ+0.110) — not a
bounded-Darwin run over a dream-machine candidate, no lineage to report for
this repo's own code.

## Evidence

OBSERVATION (`evaluateHarnessCandidate`/`selectHarnessUpdate`/
`clusterFailureTraces` have zero call sites outside their own test file,
re-confirmed via repo-wide grep) → OBSERVATION (this exact gap was named,
not tracked, in PR #177's 2026-10-12 report) → OBSERVATION (4 external 2026
papers independently argue verification-independence, not the rewrite
operator, bounds self-evolution reliability) → INFERENCE (closing the gap is
now externally motivated, not just internally noticed) → HYPOTHESIS (frozen
above, for a future night) → DECISION (file as backlog finding tonight,
`evaluated=no`, no implementation — correctly sized for RESEARCH-ONLY mode).

## Reward-Hack Check

Not attempted — no candidate diff exists tonight for a critic to review.
The PASS 3 attack above substitutes for an adversarial pass on the research
direction itself (gameability caveat disclosed, not discovered later).

## Security Review

The proposed future mechanism (C3) reads only this repo's own git diff and
test output — no new credential, network, or filesystem-authority surface.
The disclosed risk is misplaced trust, not expanded authority: a path-based
`modifiesEvaluator` detector that is treated as sufficient (rather than
necessary-but-not-sole) could create false confidence that a candidate is
evaluator-safe when it is not (the PROCTOR/RSEA gameability caveat above).
Mitigated by design in the frozen hypothesis: REJECT always blocks; ACCEPT
from the deterministic gate is never alone sufficient. No prompt-injection
surface change (the detector consumes file paths and counts, not untrusted
natural-language content). No expansion of any session's runtime authority.

## Scan Findings

**SCAN=darwin**: live tonight (`rm -rf .metaharness && npx -y
@metaharness/darwin@0.12.0 evolve . --sandbox mock`, exit 0, 10-candidate
leaderboard, winner `g2_v5`), a reversal from the three most recent prior
checks (2026-09-27/10-02/10-12, all sandbox-policy-blocked). Generic
control-plane evidence only — no dream-machine candidate was evolved. The
compound `&&`-chain classification fix for this exact command shape remains
in open, unmerged PR #156 (2026-10-07), unduplicated tonight.

**SCAN=flywheel**: not re-checked live tonight — `verify-entrypoints
dream.config.json` (which would have exercised it) was denied by this
session's own auto-mode permission classifier before running; not retried
via another tool/script per that denial's own instructions. `dream.config
.json`'s `evaluatorEntrypoints.flywheel` remains unset, unchanged since the
schema added the optional field; this repo's own "flywheel-shaped" code
(`harness-optimizer.ts`) is where tonight's actual finding lives, consistent
with 2026-10-12's report reaching the same framing.

**Ledger-signals cross-check** (not this slot's surface, recorded for
completeness): ground-truth `gh api search/issues` found 42 `dream/*` PRs
merged (most recent among the merged set is #177, 2026-10-12) against 22
still open and 8 closed-unmerged — `pipelineMergeRate ≈ 0.586`.
`reviewBacklogSize=22` far exceeds `implementationTrack.reviewBacklogLimit`
(6); `ledgerStale=true`, `daysSinceLastRow=45`. Neither of those two signals
is this slot's surface to fix, but both independently argue for a future
`routine-self-review` night (next due when `EPOCHDAY % 7 == 0`; tonight's
`EPOCHDAY % 7 = 2`, not due) to address the backlog/staleness pattern itself
— flagged, not actioned, per STEP 1.6's own scope boundary (routine
self-review changes the routine's own config, not product code).

## Gist

`GIST=LOCAL` — `gh api gists -X POST` was attempted this session and denied
by this environment's own network proxy (`403: "Gist writes are not
permitted through this proxy"`), not a missing-capability or credentials
issue (`gh api user` is authenticated as `ruvnet`). Per STEP 17-18 this is
not `FALLBACK` (gh itself is authenticated and used for the PR-search/
ledger-signals live checks above, and the denial is scoped to the Gist
endpoint specifically, not to `gh`/GitHub access generally) — the committed
copy of this report is the durable artifact, mirrored at
`/tmp/dream-gist-2026-12-12.md` before the witness stamp below. Receipts for
this attempt: `docs/dream-cycle/receipts/2026-12-12.jsonl`.

## Witness

```
report_sha256 : 5aa422a328bcaf41e2c00c12013b688fe95ab90aa775e24dc64f6873e5239172
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : d9d352c36d8602ea48d423b06486033530f5a241c72565363d3d0f62ff54eaf4
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-12-evaluation-adapters-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

## Recommendation

`evaluated: no` (RESEARCH-ONLY night; no candidate built or evaluated).
**Next steps**:

1. A future `IMPLEMENT` night (when `ledger backlog` next surfaces this
   finding, oldest-first) should build C3 as a staged effort: (a) the
   protected-path diff detector alone, unit-tested against synthetic diffs,
   zero pipeline wiring yet; (b) wiring it into `verify-entrypoints` or a
   new CLI subcommand as a required, blocking-only check; (c) the replay
   validation against the 35 historical ACCEPT / 3 REJECT ledger rows
   before it is trusted; each stage is its own single-conceptual-change PR,
   not one large candidate.
2. C1 (canary-case self-check) is a smaller, independently useful companion
   finding for a future evaluation-adapters night — build the synthetic
   "known-bad" fixtures for `bench` and `darwin` first; it does not depend
   on C3 landing first.
3. `reviewBacklogSize=22` (limit 6) and `ledgerStale=true` (45 days) are both
   flagged, not actioned, tonight — they belong to a future
   `routine-self-review` night (`EPOCHDAY % 7 == 0`), not to this
   evaluation-adapters slot. PRs #137, #148, #156, #192 remain open/
   unreviewed on this exact surface, read in full tonight, no overlap with
   this research finding (none of them touch `harness-optimizer.ts`).
