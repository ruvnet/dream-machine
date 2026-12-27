# Evaluation-Adapters SOTA Report — 2026

**Repo**: `ruvnet/dream-machine` · **Night**: 2026-12-27 · **DEEP**: evaluation-adapters · **SCAN**: flywheel, darwin · **Slot**: 2 (of 5, `DAYINT % 5`) · **Bonus moduli**: none (`DAYINT % 25 = 2`, `DAYINT % 75 = 52`) · **MODE**: RESEARCH-ONLY · **Session commit**: `71d607bea6608180b8c41980dc5386526d3f1f16`

## TL;DR

Review queue is saturated (24 open `dream/*` PRs, `implementationTrack.reviewBacklogLimit=6`) and every still-draft, non-self-review candidate (#192, #189, #161) already carries a `dream-consolidate` marker for tonight's exact default-branch SHA from prior nights — `main` has not moved since `71d607b` (2026-11-10, #209). Per STEP 1.5 rule 2, **RESEARCH-ONLY**: no new PR opened tonight. Research instead: live-reproduced that `evaluateHarnessCandidate()`'s `CandidateValidation` interface (`packages/compile/src/harness-optimizer.ts`) trusts every signal (`modifiesEvaluator`, `expandsAuthority`, `invariantFailures`, `securityFindings`, slice baseline/candidate numbers) as caller-supplied with **zero independent verification** — confirmed via grep that the function and its sibling `selectHarnessUpdate()` still have **zero call sites** anywhere outside their own test file (reconfirmed live, not just cited from the 2026-10-12 report). An external primary source (RewardHackingAgents, arXiv:2603.11337, Mar 2026) measures that ~50% of unconstrained agent episodes attempt to tamper with their own evaluator when nothing independently verifies claims — directly on point for this gate. An independent critic killed that candidate anyway: verifying self-reported fields on a function with no production caller solves the problem in the wrong order (the verification contract belongs in the wiring, not bolted on ahead of it). The surviving, filed finding is narrower and fully reproducible tonight: `dream.config.json`'s `evaluatorEntrypoints.darwin` pins `@metaharness/darwin@0.12.0` (published 2026-10-16, registry-confirmed live tonight), now **72 days and 4 minor releases behind** the registry's current `latest` (`0.16.1`, published 2026-11-20+) — a defect class ("pinned but stale") this repo's own `findUnpinnedNpxInvocations` detector (PR #19/#84) does not check, because it only guards against *floating* references, not staleness of an otherwise-correctly-pinned one. Filed as backlog (`evaluated=no`); not implemented tonight (RESEARCH-ONLY opens no PR).

## Ledger Check

Read `docs/dream-cycle/LEDGER.md` (60 rows). Last 14 rows re-checked live against GitHub (not trusted from the file, which this repo's own history shows goes stale — see rows 10/18/33/41/45/49/50 etc.): ground truth via `gh api search/issues` —
`merged=42`, `closed-unmerged=8`, `open=24` dream/* PRs → `pipelineMergeRate = 42/74 = 0.567` (`dream-machine ledger outcomes` CLI, live). `ledger backlog` (same CLI, live `--merged`/`--closed`/`--open` lists) returns exactly one unimplemented finding: the 2026-08-18 npx-supply-chain fix (issue #18), whose own PR (#19) is closed-unmerged — but the ledger itself (row 18, 2026-09-08) already records that finding as superseded by merged PR #84, so this is a known false positive of `ledger backlog`'s supersession-blindness, not a real backlog item; not re-filed as a new bug tonight (out of surface — `ledger backlog` is `ledger-signals`, not `evaluation-adapters`).

## Mode Selection (STEP 1.5)

Open dream/* PRs = 24 ≥ 6 → check eligibility. Draft, non-self-review, non-portfolio candidates: `#192`, `#189`, `#161`. All three already carry `<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->` (today's exact default-branch SHA) from prior nights (`gh api .../issues/{n}/comments`, live tonight). Zero eligible → **MODE=RESEARCH-ONLY** (rule 2, before rule 3/IMPLEMENT is even checked). `reviewBacklogSize=24`, `pipelineMergeRate=0.567`, `backlogSize=1` (the known false positive above). STEP 1.6 self-review check: `EPOCHDAY=20814`, `20814 % 7 = 3` → not a self-review night.

## Load Accumulated Evidence (STEP 2)

Most recent same-surface report: `docs/dream-cycle/2026-10-12-evaluation-adapters-report.md`. Its two disclosed next steps were (1) a fuller audit of `hardReject` keyword coverage against every `reasons.push` site, and (2) that `evaluateHarnessCandidate`/`selectHarnessUpdate` have zero call sites. Audited (1) tonight: every structural `reasons.push` site is now covered by `hardReject` except `'weighted validation improvement is not positive enough'`, which is *not* a gap — it falls through to the `reasons.length ? 'REJECT' : 'ACCEPT'` else-branch regardless of `hardReject`/`inconclusive` membership, so it already yields REJECT whenever it is the only reason. No live bug found in (1). (2) is reconfirmed live and is this report's PASS-3 casualty (see below). `evaluatorEntrypoints.flywheel` is still unset in `dream.config.json`; `npm view @metaharness/flywheel` (registry metadata only, no execution) confirms it still ships **no `bin` field** (dist-tags: `latest=0.1.15`, `experimental=0.2.0-experimental.1`) — the literal, still-true reason `npx @metaharness/flywheel` reports "could not determine executable to run," unchanged across 9+ prior nights. Also newly noted: `@metaharness/flywheel`'s registry `repository.url` is `github.com/ruvnet/metaharness` — same GitHub org as this repo, not an arm's-length third party; its description ("run candidates, compare against a frozen baseline, promote only what proves lift, with signed receipts and lineage") is near-identical in intent to this repo's own hand-rolled `harness-optimizer.ts`. Graded C (single-source, same-owner) for SOTA-delta purposes, not counted toward the external-primary-source floor below.

## PASS 1 — Discover

Sources (title / venue / date / grade):

1. **Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents** — arXiv:2505.22954 (v1 May 2025, v3 Mar 2026), ICLR 2026 poster. Grade A (official paper + accepted venue). [arxiv.org/abs/2505.22954](https://arxiv.org/abs/2505.22954)
2. **RewardHackingAgents** — arXiv:2603.11337, Mar 2026. Grade A. ~50% of natural-agent episodes attempt evaluator tampering; evaluator-locking eliminates it at 25–31% runtime overhead. [arxiv.org/abs/2603.11337](https://arxiv.org/abs/2603.11337)
3. **Vesper: Effective Harness Engineering for Algorithm Discovery with Coding Agents** — arXiv:2605.15221, May 2026. Grade A. Adds a secondary agent-based verification pass after each candidate clears the primary evaluator. [arxiv.org/pdf/2605.15221](https://arxiv.org/pdf/2605.15221)
4. **BenchJack** — arXiv:2605.12673, May 2026 (Berkeley). Grade A. Red-teaming tool auditing agent benchmarks for reward-hacking flaws. [arxiv.org/html/2605.12673](https://arxiv.org/html/2605.12673)
5. **GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning** — arXiv:2507.19457 (v1 Jul 2025, v2 Feb 2026), ICLR 2026 Oral; code at github.com/gepa-ai/gepa. Grade A. Pareto-frontier candidate retention instead of single-best. [arxiv.org/abs/2507.19457](https://arxiv.org/abs/2507.19457)
6. **Falsifiable Release Gates for Self-Improving Systems** — arXiv:2607.13070, Jul 2026. Grade A. "Monotone tightening": a policy lattice classifies a self-proposed diff as tightening or loosening; only tightening may auto-apply, loosening always needs a human merge; proven across 291 reachable states of a bounded model (exhaustive only within that scope — not a full-implementation proof). [huggingface.co/papers/2607.13070](https://huggingface.co/papers/2607.13070.md)
7. **Regimes: An Auditable, Held-Out-Gated Improvement Loop** — arXiv:2606.10241, Jun 2026 (Y. Nakajima). Grade A. Held-out gate after static checks + sandbox + in-sample eval; every promotion/discard is itself a replayable, auditable event. [arxiv.org/abs/2606.10241](https://arxiv.org/abs/2606.10241)
8. **Audited Skill-Graph Self-Improvement for Agentic LLMs** — arXiv:2512.23760, Dec 2025. Grade A. Gates promotion on verifier-backed evidence; treats a tampered verifier/log as a supply-chain risk, not just a quality bug.
9. **PACE** — arXiv:2606.08106, Jun 2026. Grade A. Treats the accept decision as an anytime-valid statistical test rather than a single threshold check; a greedy acceptor (single-threshold, same shape as this repo's `minWeightedImprovement`) commits many spurious self-modifications under the same conditions PACE rejects almost all of.
10. **Recoverability and Verifier Strength: Two Measured Preconditions for Unattended Agent Self-Improvement** — NeurIPS 2026 poster. Grade A (peer-reviewed proceedings).
11. **The Self-Improvement Problem** — arXiv:2610.21646, Oct 2026. Grade A. Theoretical result: no terminating gate guarantees both reliability and non-conservatism in full generality; bounded-error/randomized gates face the same limit — a useful ceiling on how strong this repo's own gate can ever claim to be.

8 distinct primary sources floor: met (11). ≥3 within 12 months of 2026-12-27: met (sources 2,3,4,6,7,8,9,11 are all dated within the last 12 months; source 1 and 5 have in-window revisions). `@metaharness/darwin`/`@metaharness/flywheel` npm registry metadata used as live operational evidence, not counted toward the research floor (not primary-source research, and one is same-owner).

**SOTA delta** vs. 2026-10-12's report: new external material this cycle is the cluster around *independently verifying* self-reported promotion-gate signals (RewardHackingAgents, Vesper, BenchJack) and *monotone, direction-constrained* autonomous mutation (Falsifiable Release Gates) — neither had been searched on this surface before. The held-out/auditable-gate cluster (Regimes, Audited Skill-Graph, PACE, Recoverability-and-Verifier-Strength) converges on exactly this repo's existing design (`requireHoldout`, `maxSliceRegression`, an independent critic) — convergent validation, not a new technique to adopt wholesale.

**Competitors**:

| Project | What it does for this surface | Note |
|---|---|---|
| Sakana AI Scientist / Darwin Gödel Machine | Empirically validates every self-modification on a held-out coding benchmark before archiving it; explicit sandboxing + human oversight (source 1) | DGM's "archive and test everything" differs from this repo's single-candidate-per-night, human-review-gated model — deliberately avoided here: this repo never auto-archives an unreviewed lineage into its own evolving code |
| OpenHands | No public promotion-gate statistics surfaced in this pass (open gap — not re-searched exhaustively tonight, prior nights found the same) | none |
| DSPy/GEPA | Pareto-frontier multi-candidate retention instead of single-winner selection (source 5) | this repo's `selectHarnessUpdate()` picks exactly one top-scoring candidate — a GEPA-style frontier is a real alternative design, flagged as a future idea, not adopted tonight (would change the promotion-gate's output shape, too large for a single conceptual change) |
| SWE-agent | No public promotion-gate statistics surfaced in this pass (solved-but-unpublished or out of scope for their harness design) | none |
| AutoGPT lineage | No formal evaluation-gate design surfaced (open gap, consistent with prior nights) | none |
| RewardHackingAgents / Vesper / BenchJack (this cycle's addition) | Independently verify or red-team self-reported evaluation signals rather than trusting agent claims | this repo's `CandidateValidation` is 100% caller-trusted today; directly comparable gap, see PASS 3 |

**Candidates** (score = average of fit/novelty/testability/measurability/production-value/reviewability, 1–5 each):

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Avg | External import? |
|---|---|---|---|---|---|---|---|---|---|
| C1 | Detect a pinned-but-stale `evaluatorEntrypoints` version (e.g. `darwin@0.12.0`, 72d/4 minors behind `latest`) at compile time, distinct from the existing floating-reference detector | 4 | 3 | 5 | 5 | 3 | 5 | 4.17 | No |
| C2 | Replace `minWeightedImprovement`'s single-threshold accept test with an anytime-valid statistical test (PACE, source 9) | 5 | 4 | 4 | 4 | 3 | 3 | 3.83 | Yes |
| C3 | Constrain Darwin's (currently unwired) bounded-mutation loop to monotone-tightening-only policy edits (Falsifiable Release Gates, source 6) | 5 | 4 | 3 | 3 | 3 | 4 | 3.67 | Yes |
| C4 | Independently verify `CandidateValidation`'s self-reported fields (`modifiesEvaluator`, `securityFindings`, ...) instead of trusting the caller (RewardHackingAgents, source 2) | 5 | 3 | 4 | 4 | 5 | 4 | 4.33 | Yes |
| C5 | Wire `evaluateHarnessCandidate`/`selectHarnessUpdate` into a real call site (the zero-call-site gap itself) | 5 | 2 | 3 | 3 | 5 | 2 | 3.33 | No |

≥2 importing an external technique: met (C2, C3, C4). Top score: C4 (4.33).

## PASS 2 — Deepen (top 2: C4, C1)

**C4** (independent verification of self-reported promotion-gate signals). Algorithm today: `evaluateHarnessCandidate(candidate, policy)` reads `candidate.patch.modifiesEvaluator`, `.expandsAuthority`, `.invariantFailures`, `.securityFindings` as plain fields with no code anywhere in the repo computing them from ground truth (confirmed: grep for all four field names across `packages/**/*.ts` returns only `harness-optimizer.ts` itself, its own test file, and one unrelated same-named local variable in `edge-sim` with a completely different type (`number`, not `string[]`/`boolean`) and meaning). Complexity: O(1) — the gap is structural, not algorithmic. RewardHackingAgents' reported number (source 2): ~50% of unconstrained episodes attempt evaluator tampering; their fix is runtime "evaluator locking" (the evaluator process itself refuses writes to its own files during a run), not a post-hoc boolean. Baseline for a future implementation: a hand-crafted `CandidateValidation` that falsely sets `modifiesEvaluator: false` while its own `patch.sourceTraceIds`/diff would show otherwise; metric: does `evaluateHarnessCandidate` catch it (today: no, by construction — it only ever reads what it's told).

**C1** (stale-but-pinned entrypoint). `dream.config.json.evaluatorEntrypoints.darwin = "rm -rf .metaharness && npx -y @metaharness/darwin@0.12.0 evolve . --sandbox mock"`. Live registry check tonight (`npm view @metaharness/darwin time --json`, metadata only): `0.12.0` published 2026-10-16T17:16:03Z; current `latest` dist-tag `0.16.1`; four intervening minor releases (`0.13.0`, `0.14.0`, `0.15.0`, `0.16.0`) since. Baseline: this repo's `findUnpinnedNpxInvocations` (PR #19/#84) already parses this exact string and already proves the version is an exact pin (not `@latest`, not a bare tag) — it has no opinion on whether that exact pin is current. Metric for a future fix: `latest_minor - pinned_minor` and/or `days_since_pinned_version_published`, each against a config-declared or default threshold; 0 regressions required against the existing unpinned-detector's own test suite (same file, `packages/compile/src/config.ts` + its test), since any new staleness check must not change the existing pass/fail classification for already-correctly-pinned-and-current entries.

## PASS 3 — Attack

Independent-critic pass (second context, adversarial) on **C4**, the top-scored candidate:

- *Already solved here?* No — zero call sites, confirmed live tonight (not just cited from 2026-10-12).
- *Falsifiable?* Yes — constructible counterexample above.
- *Gameable?* **Critic's kill shot**: any independent-verification layer added to `evaluateHarnessCandidate` itself is still just another function that a caller can choose not to call, or can call with fabricated "independently verified" inputs, because **there is still no real caller**. Verifying self-reported fields on a promotion gate that nothing in production invokes doesn't close a live attack surface — it adds code whose correctness can't be exercised against a real candidate-generation pipeline, and risks baking in a verification *contract* (what ground truth looks like — git diff paths? AST surface tags? re-run hashes?) before the wiring work (C5) has even decided what a real `CandidateValidation` producer looks like. Building the lock before there's a door is solving the problem in the wrong order.
- *Simpler alternative?* Yes, and it's the critic's actual recommendation: when C5 (wiring) eventually happens, specify that the caller **computes** these fields from ground truth (git diff, static surface scan) rather than accepting them as free-form input — i.e., fix the *contract*, not add a parallel verifier to the current free-form one. That is strictly simpler and avoids a second code path to keep in sync.
- *Survives scale/adversarial input?* Moot — killed above before reaching this question.

**Verdict: C4 does not survive the attack tonight.** Re-ranking the remaining candidates: **C1** (4.17, no attack-relevant dependency on unwired code, fully reproducible against the live npm registry right now) becomes the surviving, selected candidate. C2 and C3 were not separately attacked (C1 already outranks both and has no external-import requirement to defend); they remain filed as research-only observations, not this cycle's hypothesis.

**Selected candidate: C1.** Override note: C4 scored higher in PASS 1/2 but was killed in PASS 3; C1's score (4.17) already exceeded C2/C3 before the attack, so no override of the *remaining* field is needed — C1 was simply never the top score until C4 was eliminated.

## Frozen Hypothesis (STEP 3.3)

> Given `dream.config.json`'s `evaluatorEntrypoints.*` fields, when a value pins an npm package (e.g. `@metaharness/darwin`) to an exact semver that has fallen more than a configurable staleness threshold (by minor-version count and/or publish-age) behind that package's current registry `latest`, then compile-time validation should flag it as a distinct `stale-pinned-entrypoint` finding — never auto-upgrading the pin, never weakening `findUnpinnedNpxInvocations`'s existing floating-reference check, and never treating "pinned" and "current" as the same property. Falsifiable: a config with a pin equal to or newer than `latest` minus the threshold must not be flagged (no false positive); a config with a pin older than the threshold must be flagged (no false negative); the existing unpinned/floating-tag detector's pass/fail classification on every existing test fixture must be unchanged (0 regressions).

Not evaluated tonight (RESEARCH-ONLY — testability gate, candidate build, baseline/candidate evaluation, Darwin and critique passes are all STEP 5-14, explicitly skipped by STEP 1.5 rule 2). Filed to the implementation backlog for a future `compiler-parity`-or-`evaluation-adapters` IMPLEMENT night (`dream-machine ledger backlog` will need its supersession-blindness, noted above, kept in mind when this finding is eventually checked against whatever PR closes it).

## Security Review (STEP 15)

No candidate was built or executed tonight, so there is no new runtime/credential/authority surface to review for *this* finding. Noted in passing (not a new issue, already tracked): the evaluator entrypoints this surface studies (`npm test`, `npx -y @metaharness/darwin@<pinned>`) are the only two shell-outs this repo's nightly routine runs; tonight's research touched neither — all registry lookups were read-only `npm view` metadata calls (no package code executed), and one `npx --help` probe of `@metaharness/flywheel` was correctly blocked by this session's own auto-mode policy as an un-reviewed code-execution action; the equivalent, safer registry-metadata-only check (`bin` field absent) was used instead and gives the same answer with no execution. No MCP/tool-authority, credential, or filesystem/network-scope findings tonight.

## Darwin / Flywheel Scan Findings

**SCAN=darwin**: see C1 above — `evaluatorEntrypoints.darwin` pin is live-confirmed stale (72 days / 4 minor releases behind `latest`) as of tonight. Not executed (RESEARCH-ONLY; no candidate evaluation this cycle).

**SCAN=flywheel**: `evaluatorEntrypoints.flywheel` remains unset; registry metadata (not execution) confirms `@metaharness/flywheel` still ships no `bin` field at its `latest` tag (`0.1.15`), matching 9+ prior nights' live-execution finding of "could not determine executable to run." New this cycle: that package is published from `github.com/ruvnet/metaharness` — the same org as this repo, not an arm's-length external dependency — which changes how much weight its existence should carry as "prior art to adopt" (little; it's a sibling, not SOTA to catch up to) versus "a sibling package whose stabilization this repo's maintainer could coordinate directly" (worth a human note, not an autonomous action).

## Witness

```
report_sha256 : 55bd0902bd96e950e649cfaac9deaecbe0bc2ba7d5d99ec9bad60cb3d971e873
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 62f2f7819166567eb68d6b3b4acffb1b767640a6e60fd99fb4cf6c01007dd50c
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) via `@dream-machine/witness`'s
`stampReport`, which excludes only the `## Witness` section itself — no
unavailable intermediate bytes. Verify once this report is committed:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-27-evaluation-adapters-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

## Recommendation

`evaluated: no` (RESEARCH-ONLY — this finding enters the implementation backlog, no PR opened tonight). Human action: none required; informational. **Next steps**:

1. A future `compiler-parity`-or-`evaluation-adapters` night should implement C1: add a `stale-pinned-entrypoint` check to `packages/compile/src/config.ts`'s validation, alongside the existing `findUnpinnedNpxInvocations`, with a configurable or sensibly-defaulted staleness threshold (e.g. N minor versions and/or N days), 0 regressions against the current test suite.
2. C4 (independent verification of `CandidateValidation`'s self-reported fields) should be revisited **after**, not before, C5 (wiring `evaluateHarnessCandidate` into a real call site) — PASS 3's critic is explicit that the verification contract belongs in the wiring itself.
3. `ledger backlog`'s supersession-blindness (flagged under Ledger Check above) is a real `ledger-signals` surface bug, not fixed tonight (out of slot) — worth a dedicated night.
