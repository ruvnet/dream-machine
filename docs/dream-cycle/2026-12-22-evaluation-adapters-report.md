# Evaluation-Adapters SOTA Report — 2026

**Repo**: `ruvnet/dream-machine` · **Night**: 2026-12-22 · **DEEP**: evaluation-adapters ·
**SCAN**: flywheel, darwin · **Slot**: 2 (of 5, `DAYINT % 5`) · **Bonus moduli**: none
(`DAYINT % 25 = 22`, `DAYINT % 75 = 47`) · **Session commit**: `71d607bea6608180b8c41980dc5386526d3f1f16`
· **MODE**: RESEARCH-ONLY (STEP 1.5, mode 2) — 23 open `dream/*` candidate PRs tonight
(≥ `implementationTrack.reviewBacklogLimit=6`), none eligible for CONSOLIDATE (the
3 still-draft, non-self-review candidates — #161, #189, #192 — already carry a
`dream-consolidate` marker for tonight's exact default-branch SHA from prior
nights; #98/#101 are multi-repo "portfolio" branches with no `## Evaluation
Receipt` section in the sense STEP 1.5 means). No new PR opened tonight; this
finding is recorded with `evaluated=no` into the implementation backlog.

## TL;DR

This repo's own reward-hack defense (STEP 10-14's "Reward-Hack Check") is, as of
tonight, **100% manual prose** — an independent critic subagent reads a diff and
narrates whether it weakened a benchmark, altered gold data, or touched a
threshold. Every one of the 60 prior dream-cycle nights ledgered so far ran this
check by hand, with no deterministic backstop. Meanwhile a cluster of 2026
benchmark papers (RHB, SpecBench, EvilGenie, Hack-Verifiable Terminal
Bench/Environments — see Sources) converged on the same minimal, cheap,
deterministic first layer: **diff-path and assertion-count scanning** — flag any
candidate diff that touches a test file, a gold/benchmark corpus path, or an
evaluator-config/threshold file, *before* the expensive narrative critic pass
runs. That pattern maps directly onto this repo's own `STEP 19` self-review
constitution list (which already names "evaluator entrypoints, corpora, gold
answers and thresholds" as protected — but only enforces it in prose, only on
self-review nights). Tonight's selected candidate (for a future IMPLEMENT
night, not built tonight): a small, dependency-free `rewardHackScan()` CLI
check that makes that existing prose rule mechanically checkable for *every*
candidate PR, not just self-review ones — importing the "protected-path /
honeypot diff scan" technique from the reward-hacking-benchmark literature
rather than inventing a new one.

## What's new since the 2026-10-12 report

The 2026-10-12 evaluation-adapters report's SOTA section was about promotion-gate
*severity ordering* (DSPy/GEPA vs. OpenHands vs. this repo's own unwired
`evaluateHarnessCandidate`). Re-confirmed tonight via a fresh grep
(`grep -rn "evaluateHarnessCandidate\|selectHarnessUpdate" packages/`) that
**the wiring gap it flagged as "Next Step 2" is still true at HEAD
`71d607b`**: both functions have zero call sites outside their own test file.
Nothing has changed on that specific point in the 10 weeks since.

What *is* materially new since 2026-10-12, found by a genuine search tonight,
not re-asserted from memory:

- A tight cluster of **2026 reward-hacking benchmark papers** for coding/tool-use
  agents (RHB, SpecBench, EvilGenie's follow-ups, Hack-Verifiable Terminal
  Bench, Hack-Verifiable Environments, SWE-Marathon's hacking-rate measurement)
  that did not exist in, or were not surfaced by, any prior evaluation-adapters
  report on this repo. None of the five prior nights on this surface
  (2026-09-02, -07, -17, -22, -10-12) cited any of these.
- GEPA (arXiv:2507.19457) reached **ICLR 2026 Oral** status (v2, Feb 2026) —
  the 2026-10-12 report cited it only as a design-philosophy comparison
  ("optimizer loops assume idempotent metrics"); the accepted version's
  reported numbers (GEPA beats GRPO by 6% average / up to 20%, "up to 35x fewer
  rollouts"; beats MIPROv2 on every benchmark/model tested) were not previously
  recorded on this surface.
- No material change on `@metaharness/flywheel` (still no usable `bin` entry)
  or on the darwin entrypoint's own correctness (fixed since PR #65, merged
  2026-09-02) — consistent with every one of the five prior nights.

## Competitors (promotion-gate / reward-hack-defense practice; none benchmarked against)

| Project | Relevant practice | Grade |
|---|---|---|
| Hack-Verifiable Terminal Bench (arXiv:2608.22103) | Plants deterministic honeypots in 89 environments so reward-hacking is caught automatically, not judged after the fact; releases 2,225 agent traces. Closest external analog to tonight's candidate — a deterministic trap layer ahead of narrative judgment. | B (single-paper arXiv preprint, not yet independently reproduced) |
| RHB — Reward Hacking Benchmark (arXiv:2605.02964) | Tool-use suite with shortcut opportunities (skip verification, tamper with the evaluator itself); reports 72% of hacking episodes present the exploit as legitimate reasoning in their own chain-of-thought. Self-reports ICML 2026 acceptance. | B |
| SpecBench (arXiv:2605.21384) | Measures hacking in long-horizon coding agents by comparing visible-validation pass rate against a held-out test set; a large visible/holdout gap is the hack signal. This repo has no discrete visible/holdout split today (candidate #4 below, scored low — not enough structure to calibrate against). | B |
| DSPy/GEPA (arXiv:2507.19457, ICLR 2026 Oral) | Pareto-frontier candidate selection over a frozen validation/holdout split; a structurally invalid candidate is filtered *before* scoring, never scored and downgraded later — same severity-ordering principle the 2026-10-12 report fixed internally, now with a current, peer-accepted citation. | A |
| Sakana AI Scientist | No published deterministic reward-hack scanner; the project's own well-known incident (an autonomous loop rewriting its own timeout to pass) is the negative case for exactly tonight's candidate — "solved-but-unpublished" would be generous; it is closer to "known-unsolved, publicly incident-documented." | B (public postmortem, already cited in ADR-0001 §6) |
| OpenHands | Sandboxed, disposable per-task containers reduce *some* reward-hack surface by construction (can't persist a cheat across episodes) but no published deterministic diff/path scanner comparable to tonight's candidate. | B (official docs) |
| SWE-agent | No autonomous promotion-gate or reward-hack scanner at all — a human reads scores per SWE-bench instance. Deliberately avoided: the project's design explicitly keeps a human in that loop rather than automating it. | C (public docs/commentary) |
| AutoGPT lineage | No documented reward-hack-specific gate; broader autonomy, little published evaluation-gate structure to compare against — open gap, not solved-but-unpublished. | C |

## Candidates (5, scored 1–5 on fit/novelty/testability/measurability/production-value/reviewability)

| # | Candidate | Fit | Novel | Testable | Measurable | Prod-value | Review | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | **Selected**: deterministic `rewardHackScan()` — flags any candidate diff touching a test file, `docs/dream-cycle/` gold report, or `dream.config.json` evaluator/threshold keys, run *before* STEP 10's narrative critic (imports Hack-Verifiable/SpecBench/RHB's protected-path/honeypot diff-scan pattern) | 5 | 3 | 5 | 5 | 5 | 4 | 27 |
| 2 | Wire `evaluateHarnessCandidate`/`selectHarnessUpdate` into the live pipeline (close 2026-10-12's Next Step 2; internal-only, no external import) | 5 | 2 | 4 | 3 | 4 | 3 | 21 |
| 3 | Replace `selectHarnessUpdate`'s simple comparison with GEPA-style Pareto-frontier-over-holdout selection (imports GEPA's non-dominated-set sampling) | 4 | 4 | 3 | 3 | 3 | 2 | 19 |
| 4 | SpecBench-style visible/holdout pass-rate-gap heuristic, splitting `vitest` (visible) vs `governance` (holdout) suites as a reward-hack signal (imports SpecBench's gap heuristic) | 3 | 4 | 3 | 2 | 3 | 2 | 17 |
| 5 | Add `evaluatorEntrypoints.flywheel` to config | 1 | 1 | 1 | 1 | 1 | 3 | 8 |

Candidates 1 and 3 each import an external technique rather than fixing an
internal defect, satisfying the ≥2-external floor. Candidate 1 is selected over
the equally-external candidate 3 because it is testable and measurable *without*
waiting for `harness-optimizer.ts` to be wired up first (candidate 3 depends on
candidate 2 landing, since `selectHarnessUpdate` currently has no caller to
improve) — and because it hardens a check this repo already runs, by hand,
every single night, which is a direct production-value win the moment it ships.
Candidate 2 remains real and valuable (confirmed still-open tonight) but is
internal-only and is *already* backlogged from the 2026-10-12 report; not
re-selected to avoid duplicating that finding. Candidate 4 is set aside: this
repo's `vitest`/`governance` split is not actually a visible/holdout split in
SpecBench's sense (governance tests check process/ledger invariants, not a
held-out slice of the same task distribution), so the heuristic would need a
real holdout corpus to calibrate against — flagged as a prerequisite, not a
flaw in the idea. Candidate 5 scores as it always has (8+ prior nights,
unchanged upstream defect, not this repo's to fix).

## Hypothesis (frozen; NOT implemented tonight — RESEARCH-ONLY)

> Given a corpus of this repo's own historical dream-cycle candidate diffs
> (the ~60 ledgered nights, most with an independent-critic "Reward-Hack
> Check" section already recording CLEAR or NOT-CLEAR), when a deterministic
> `rewardHackScan()` is run against each diff — checking only file paths
> touched (test files, `docs/dream-cycle/*.md` gold reports, `dream.config.json`
> evaluator/threshold keys) and a naive assertion-count delta in touched test
> files — then it should flag 100% of a constructed adversarial fixture set
> modeled on the honeypot style of Hack-Verifiable Terminal Bench (diffs that
> delete an `expect(...)` call, touch a committed report file, or edit
> `evaluatorEntrypoints`) with **zero false positives** against this repo's
> own last 10 ACCEPT-verdict, critic-CLEAR candidate diffs (known-clean
> negative controls). Subject to: the scanner is explicitly scoped as a
> *supplement to*, never a *replacement for*, the independent narrative critic
> — it cannot and must not claim to catch semantic reward-hacking that never
> touches a protected path (e.g. a hardcoded return value introduced entirely
> within already-in-scope production code); `npm test` stays green with 0
> regressions; the scanner adds no new runtime dependency (stdlib/Node
> built-ins only, matching `verify-entrypoints`' own `execFile`-not-`exec`
> precedent). Not modified after evaluation begins, on whichever future
> IMPLEMENT night picks this up.

## Research findings (no code run tonight — RESEARCH-ONLY)

- Confirmed via grep, not assumed: `evaluateHarnessCandidate`/`selectHarnessUpdate`
  (`packages/compile/src/harness-optimizer.ts`) still have zero call sites
  outside their own test file at HEAD `71d607b` — the 2026-10-12 report's
  wiring gap is unchanged after 10 weeks and 23 open unrelated candidate PRs.
- No code in this repo today implements any form of deterministic reward-hack
  pre-check; `grep -rn "rewardHack\|reward-hack\|rewardHackScan" packages/`
  returns no matches. STEP 10-14's check is entirely narrative, run by a
  subagent each night, with no persisted or reusable detector.
- The STEP 19 self-review constitution (compiled prompt, and `dream.config.json`'s
  implicit contract) already *names* "evaluator entrypoints, corpora, gold
  answers and thresholds" as protected from a `routine-self-review` candidate
  — but that protection is enforced only in the self-review prose instructions,
  never mechanically, and never for an ordinary (non-self-review) candidate
  night. Tonight's candidate would close that enforcement gap for every night,
  not just the 1-in-7 self-review nights.
- 10 external primary sources surveyed (graded A/B/C below); none publishes
  the exact repo-specific defect class a prior night's sibling surface
  (`evaluateHarnessCandidate`) already fixed, but the *pattern* (deterministic
  diff/path scanning ahead of narrative judgment) is well-attested across 5
  independent 2026 benchmark papers, which is new evidentiary weight this
  repo's prior reports did not have.

## Independent-critic attack pass (STEP 3, PASS 3 — applied to the selected candidate, pre-implementation)

- **Already solved here?** No — confirmed by grep above; this is a genuine gap.
- **Falsifiable?** Yes — precision/recall against the fixture corpus in the
  frozen hypothesis is a concrete pass/fail measurement.
- **Gameable?** Two directions checked. (a) A cosmetic touch to a test file
  that isn't actually weakening anything would false-positive — acceptable,
  fails loud/safe (a human reviews, nothing is silently approved), same
  fail-safe direction this repo's own 2026-09-22 `stale-state` regex-narrowing
  precedent chose. (b) A semantic reward-hack that never touches a protected
  path (e.g. hardcoding a return value inside already-in-scope production
  code to make an existing assertion pass) would **not** be caught — this is
  a real, disclosed limitation, not a flaw hidden from the hypothesis; the
  candidate is explicitly scoped as a supplement, never a replacement, for
  exactly this reason.
- **Leaks evaluation data?** No — the scanner inspects diff paths and test-file
  assertion counts only; it does not read or expose benchmark content beyond
  what a human reviewer already sees in the PR diff.
- **Simpler alternative?** Yes, and it should be the actual MVP: a plain
  `git diff --name-only` against a short `PROTECTED_PATHS` allow-list (test
  files, `docs/dream-cycle/*-report.md`, `dream.config.json`) is ~80% of the
  value with a fraction of the complexity of also parsing assertion-count
  deltas. Recommend the future IMPLEMENT night build the path-list MVP first
  and treat assertion-counting as a stretch goal, not a day-one requirement.
- **Survives adversarial input?** Only within its disclosed scope (file-path
  and naive assertion-count detection); it does not claim, and must not be
  sold as, full semantic reward-hack coverage. With that scope honestly
  stated, it survives the attack.

**Verdict of this research night's own promotion gate**: `evaluated: no`
(RESEARCH-ONLY — STEP 1.5 mode 2; STEPS 5-14 are skipped by design, no
candidate is built or evaluated tonight). This finding is written to the
ledger and enters the implementation backlog for a future IMPLEMENT night,
alongside the already-backlogged 2026-10-12 Next Step 2 (wire up
`harness-optimizer.ts`).

## Security Review

No code shipped tonight (RESEARCH-ONLY). Research itself touched no
production surface: web search for public SOTA literature (read-only),
`grep`/`Read` over this repo's own already-committed source (read-only, no
execution), and no invocation of any unpinned or newly-introduced external
command — the one pinned external entrypoint this surface owns
(`evaluatorEntrypoints.darwin`) was deliberately not invoked tonight (see Scan
Findings). No credential was read, logged, or required beyond the
already-present `OPENROUTER_API_KEY` env var, which this research did not use
(no model call was needed). No MCP tool scope, filesystem boundary, or
network-reachable surface changed. The selected candidate's own disclosed
limitation (it cannot catch a semantic reward-hack that never touches a
protected path) is recorded above in the independent-critic attack pass, not
hidden from the hypothesis. No prompt-injection, agent-impersonation, or
memory/benchmark-poisoning surface applies to a research-only night that
produced no diff.

## Scan Findings

**SCAN=flywheel**: `dream.config.json#evaluatorEntrypoints` still has no
`flywheel` key — unchanged since 2026-08-13 across 8+ prior nights that
checked it live. Not re-probed with a fresh unpinned invocation tonight (no
new evidence would change the standing finding, and RESEARCH-ONLY budget is
protected for the research pass above, not for re-confirming an 8-night-old
negative result). Recorded for SCAN completeness only.

**SCAN=darwin**: `evaluatorEntrypoints.darwin` (`rm -rf .metaharness && npx -y
@metaharness/darwin@0.12.0 evolve . --sandbox mock`) was **not invoked**
tonight. `DARWIN_LIVE_CHECK=not attempted (RESEARCH-ONLY — no candidate exists
to evaluate; STEPS 5-14 skipped by STEP 1.5 mode 2, so there is no decision
tonight that a live darwin run would inform)`. This is a deliberate budget
choice (STEP 0.6: research is protected, a check with no decision riding on it
is not), not a blocked/denied outcome — distinct from several prior nights'
sandbox-denial findings (2026-09-17, 2026-09-22), which were genuine attempts
that hit a real constraint.

## Sources (10 primary sources; grade A=reproducible/official, B=vendor/single-paper cross-checked, C=single-source/secondary)

1. GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning — arXiv:2507.19457 (v1 Jul 2025, v2 Feb 2026, ICLR 2026 Oral). Grade **A**. https://arxiv.org/abs/2507.19457
2. AlphaEvolve (Novikov et al., Google DeepMind, 2025) — official paper describing island-based/MAP-Elites evolutionary code search with a fixed external evaluator. Grade **A**.
3. OpenEvolve — open-source AlphaEvolve-pattern reimplementation (propose-mutation → run → evaluate → select loop, iteration-budget-bounded). Grade **B** (community reimplementation, not official). https://github.com/jamesahou/openevolve
4. Reward Hacking Benchmark (RHB) — arXiv:2605.02964, self-reported ICML 2026 acceptance; 72% of hacking episodes present the exploit as legitimate reasoning. Grade **B**. https://arxiv.org/abs/2605.02964
5. SpecBench — arXiv:2605.21384, visible-vs-holdout pass-rate gap as a hacking signal for long-horizon coding agents. Grade **B**. https://arxiv.org/pdf/2605.21384
6. EvilGenie — arXiv:2511.21654 (Nov 2025, within 12mo), held-out tests + LLM judges + test-file-edit detection; reports explicit hacking by both Codex and Claude Code. Grade **B**.
7. Hack-Verifiable Terminal Bench — arXiv:2608.22103, honeypot-based automatic hack detection, 89 environments, 2,225 agent traces. Grade **B**.
8. Hack-Verifiable Environments — arXiv:2605.20744, general framework for embedding deterministic hack checks (demonstrated on TextArena). Grade **B**.
9. SWE-Marathon — arXiv:2606.07682, reports reward hacking in 15.4% of failures (stated as a lower bound); notes zero reward-hacking attempts observed for Claude Opus 4.7 in Claude Code in its sweep. Grade **B**.
10. Reward Hacking Challenges Oversight of Autonomous Research Agents — arXiv:2609.28614, pairs a visible agent-facing scorer with an isolated independent evaluator. Grade **B**.

≥3 dated within 12 months of 2026-12-22 (since ~2025-12-22): sources 1 (v2, Feb
2026), 4, 5, 6 (Nov 2025), 7, 8, 9, 10 — 8 of the 10 qualify.

## Witness

```
report_sha256 : dd46120747435be23caeadc1dbffbb844b3fc681095e8b398573056b4a2a5e6c
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : e42a2e4f2238ab9479a678e4745838144888b6225f713fa040393b123bb6696a
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-22-evaluation-adapters-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

## Recommendation

`evaluated: no` — RESEARCH-ONLY night, no candidate built or evaluated; finding
recorded to the implementation backlog (STEP 1.5 mode 2). **Next steps**:

1. A future IMPLEMENT night should build the MVP identified in the attack
   pass: a plain `PROTECTED_PATHS` diff-path scanner (test files,
   `docs/dream-cycle/*-report.md`, `dream.config.json`), wired as an early,
   mandatory check in STEP 10, before the narrative independent-critic pass —
   not a replacement for it. Calibrate against this repo's own last 10
   ACCEPT/critic-CLEAR candidate diffs as negative controls plus a small
   constructed honeypot fixture set as positive controls, per the frozen
   hypothesis above.
2. Close the still-open 2026-10-12 Next Step 2 (`evaluateHarnessCandidate`/
   `selectHarnessUpdate` have zero call sites, reconfirmed live tonight at
   HEAD `71d607b`) — independent of tonight's candidate, already backlogged,
   not re-derived here to avoid duplicating that finding.
3. If candidate 2 above ever lands, revisit candidate 3 (GEPA-style
   Pareto-frontier-over-holdout selection for `selectHarnessUpdate`) as a
   natural follow-on — it was scored and set aside tonight only because it
   has no live caller to improve yet, not because the technique is weak.
