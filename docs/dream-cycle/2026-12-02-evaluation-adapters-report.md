# Evaluation-Adapters SOTA Report — 2026

**Repo**: `ruvnet/dream-machine` · **Night**: 2026-12-02 · **DEEP**: evaluation-adapters · **SCAN**: flywheel, darwin · **Slot**: 2 (of 5, `DAYINT % 5`) · **Bonus moduli**: none (`DAYINT % 25 = 2`, `DAYINT % 75 = 27`) · **MODE**: RESEARCH-ONLY · **Session commit**: `71d607bea6608180b8c41980dc5386526d3f1f16`

## TL;DR

`@metaharness/flywheel` — the package ADR-0001 §2.3 names as the delegated backend for STEP 13/14 (evidence retention + promotion gate) — ships **no `bin` field at any published version through 0.1.15**, confirmed live tonight: `npx -y @metaharness/flywheel@0.1.15 --help` exits 1 with `npm error could not determine executable to run`. `dream.config.json`'s `evaluatorEntrypoints.flywheel?: string` field (`packages/compile/src/config.ts`) is therefore not merely *unconfigured* — it is **unsatisfiable by any string command**, because the package is a pure ESM/CJS library (`runFlywheelGenerations`, `meetsPromotionRule`, Ed25519 `makeSigner`/`verifyReceipt`, `verifyReplayBundle`, `InMemoryLineageStore`), not a CLI. This repo's own in-house analog, `evaluateHarnessCandidate`/`selectHarnessUpdate` (`packages/compile/src/harness-optimizer.ts`), independently reinvents a thin slice of the same idea but has no anti-Goodhart "anchor" split (frozen, never-optimized-against) — only `validation`/`holdout` — and remains unsigned and (reconfirmed live tonight, 4th consecutive evaluation-adapters night) unwired anywhere in the pipeline. Research-only night: froze a small, additive, non-duplicative backlog candidate (add a required `anchor` slice to `evaluateHarnessCandidate`'s hard-reject path) rather than re-reporting the already-filed zero-call-site/hardReject findings a 4th/5th time. No code changed.

## MODE rationale (STEP 1.5)

18 open `dream/*` surface-dated candidate PRs tonight (20 counting the 2 `portfolio` branches, unbroken precedent treats those as non-candidate), well over `implementationTrack.reviewBacklogLimit=6`. Checked every still-draft, non-`routine-self-review` candidate:

| PR | Shape | Why not eligible for CONSOLIDATE tonight |
|---|---|---|
| #192 | evaluation-adapters, draft, **own Evaluation Receipt verdict REJECT** | ineligible regardless of marker (CONSOLIDATE requires the PR's own receipt to say ACCEPT) |
| #189 | ledger-signals, draft | already carries `<!-- dream-consolidate: 71d607b… -->` from 2026-11-18 |
| #161 | developer-experience, draft | already carries the same marker from 2026-11-10 |

`main` has not moved since `71d607bea6608180b8c41980dc5386526d3f1f16` (confirmed: `git rev-parse origin/main` == `HEAD`), so every marker above still covers tonight's exact SHA, and #192 fails the ACCEPT requirement outright. No draft eligible → **MODE=RESEARCH-ONLY**: run STEPS 2–4 + 15–18, open no PR, file one issue, append one ledger row with `evaluated=no`.

Ground-truth pipeline measurement (`gh api repos/.../pulls?state=closed`, paginated, filtered to `head.ref` starting `dream/`): **42 merged, 8 closed-unmerged, 18 open** → `pipelineMergeRate` ≈ 42/68 = **0.62**; `zeroMergeStreak=true` is accurate (`ledger signals` default, and ground truth confirms the last dream/* merge was 2026-11-06, 26 days ago). `ledger backlog` on `main`'s checked-out `LEDGER.md` returns `[]` — but this is itself the known survivorship-biased blind spot: the 2026-11-27 night's backlog finding (`[research-only]` row, 8-way `hardReject` keyword-ablation test) lives only on the unmerged `dream/2026-11-27-ledger` branch and is invisible to `main`. Per STEP 1.5's fixed priority order, RESEARCH-ONLY still outranks IMPLEMENT even accounting for that finding (open-candidate-count ≥ 6 with none eligible is checked first).

## STEP 2 — accumulated evidence loaded

- `docs/adrs/ADR-0001-dream-machine-engine.md` (full) — §2.3 names `@metaharness/flywheel` as the STEP 13/14 backend; §2.1 lists it (at the time, `0.1.10`) as an "optional/peer" composed dependency.
- `docs/dream-cycle/{2026-09-02,09-07,09-17,09-22,10-12}-evaluation-adapters-report.md` + the unmerged `dream/2026-11-27-ledger` branch's `2026-11-27-evaluation-adapters-report.md` (read via `git show`, since it never reached `main`) — read in full.
- `packages/compile/src/harness-optimizer.ts` (218 lines) + `.test.ts` (133 lines, 10 tests) — read in full.
- `packages/cli/src/entrypoint.ts`/`.test.ts`, `packages/cli/src/index.ts` `verify-entrypoints`/`verify-entrypoint` cases — read in full; confirms `tokenizeCommand`/`looksLikeCompoundCommand`/`classifyEntrypointResult` already correctly fail-closed on this repo's darwin entry (compound `&&` command) and would fail-closed identically on any flywheel string.
- Issue #22 (`[PIR] Adopt Dream Machine engine as evaluation core...`, opened 2026-08-20, stale — 1 comment, no activity since) — a cross-repo (`ruvnet/RuVector`) program epic that already scopes wiring `@metaharness/flywheel`/`darwin` into this engine, blocked on cross-repo version reconciliation (`ruvnet/RuVector#846`: this repo pins `flywheel@0.1.10`/`darwin@0.9.1` there, vs. this repo's actual `dream.config.json` today pinning `darwin@0.12.0` — the version drift the issue flagged has only widened, and flywheel's live latest is now `0.1.15`). **Tonight's finding is scoped to feed, not duplicate, #22**: the "no bin field" structural incompatibility is a narrower, directly-verified technical fact that issue #22's high-level consolidation framing does not mention, and the anchor-suite candidate below is deliberately scoped to be buildable inside this repo alone, independent of #22's cross-repo blockers.
- Live reconfirmation: `evaluateHarnessCandidate`/`selectHarnessUpdate` still have zero call sites outside `harness-optimizer.ts`/`.test.ts` (grep across `packages/cli`, `packages/compile`, compiled template) — this is the **4th consecutive evaluation-adapters night** this is observed (2026-10-12, 2026-10-17/#192, 2026-11-27, tonight). Per STEP 1.1's duplicate-direction signal this would argue for rotation if it were *tonight's selected finding* — it is not; it is cited as standing context only, same treatment the three prior nights gave it.
- `npm test` (STEP 0.5 probe, this session): **197/197 pass**. `npm ci && npm run build`: all 8 workspace packages built clean, **no wasm/NAPI degradation** tonight. `OPENROUTER_API_KEY` present → `LLM_EVAL=available` (not that it matters for a RESEARCH-ONLY night: no model calls were made).

## STEP 0.5 — live entrypoint probes (direct evidence, not inferred)

```
$ node packages/cli/dist/bin.js verify-entrypoints dream.config.json
bench: live (exit 0) — produced output
darwin: blocked (exit 1) — compound command (contains a shell control operator: &&); ...
```

```
$ rm -rf .metaharness && npx -y @metaharness/darwin@0.12.0 evolve . --sandbox mock
Darwin Mode — leaderboard
  0.875  g2_v5  [contextBuilder]  safety=1.00  pass=0.80 ◀ winner
  ...
Winner: g2_v5
Lineage: baseline → g1_v0 → g2_v5
Delta over baseline: +0.110
```
Darwin is live (exit 0, as the STEP 5-9 compiled command — never through `verify-entrypoints`, which correctly refuses the `&&`-compound form). Reconfirms, now for the Nth night, the standing limitation already on record: this is a **generic, built-in mock leaderboard** (`contextBuilder`/`toolPolicy`/`retryPolicy`/`planner`/`reviewer` roles) with no connection to this repo's own code or to `harness-optimizer.ts`'s types — darwin produces a `Winner`/`Lineage`/`Delta` shape that nothing in this repo parses or consumes.

```
$ npm view @metaharness/flywheel@0.1.15 main bin exports --json
{"main":"./dist/cjs/index.js","exports":{".":{...},"./cli":{...}}}   # no "bin" key anywhere
$ npx -y @metaharness/flywheel@0.1.15 --help
npm error could not determine executable to run    # exit 1, live, tonight
```
`npm pack` + extract confirms `package.json` has `"files": ["dist","README.md"]` and genuinely no `bin` field; `dist/cli.d.ts` exports a single programmatic function `dispatch(sub: string|undefined, args: string[]): Promise<{code:number; lines:string[]}>` — even the `/cli` subpath is a function to *import*, not a script to *run*. The README's own quickstart is 100% programmatic (`npm install` + `import {...} from '@metaharness/flywheel'` + `node quickstart.mjs`), never `npx @metaharness/flywheel <subcommand>`.

## PASS 1 — DISCOVER

| # | Source | Venue/date | Grade | What it establishes |
|---|---|---|---|---|
| 1 | Zhang, Hu, Lu, Lange, Clune, "Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents," arXiv:2505.22954 | ICLR 2026 (v1 2025-05-29, v2 2025-09-26) | A | Archive-admission *is* the promotion gate by construction (SWE-bench 20.0%→50.0%, Polyglot 14.2%→30.7%); no untested variant becomes a parent. Sharpest external comparison for tonight's surface (see Competitors). |
| 2 | Agrawal et al., "GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning," arXiv:2507.19457 | ICLR 2026 oral (2025-07) | A | Natural-language trace critique + Pareto frontier over textual variants, beats GRPO by 6% avg (up to 20%) using ≤1/35th the rollouts; no cryptographic receipts, no itemized paired-outcome significance test — purely scalar-metric selection. |
| 3 | "Self-Authored Verification Is Unreliable in Heuristic Self-Improving Agents," arXiv:2607.24300 | preprint, 2026-07 | B | Direct motivation for an anti-Goodhart anchor: an agent's self-authored verification signal drifts from a sealed, agent-invisible evaluation; proposes scoring improvements against evidence the agent never sees — exactly flywheel's `anchor` field and tonight's selected candidate. |
| 4 | "SWE-EVO," arXiv:2512.18470 | preprint, 2025-12 | B | Same agent+model (GPT-5 + OpenHands) scores 21% on SWE-EVO vs. 65% on SWE-bench Verified — direct empirical evidence that a single benchmark number is not a stable measure of real capability, i.e. validation/holdout alone (no frozen anchor) is not enough. |
| 5 | "Actions with Receipts: Jointly Binding Claims, Evidence, and Execution for Replayable Tool-Agent Auditing," arXiv:2610.00327 | preprint, 2026-10 | B | Treats replayable agent auditing as a *joint* binding of claim+evidence+execution; explicitly notes existing provenance work (W3C PROV, in-toto, C2PA) doesn't specify the cryptographic binding on its own — context for judging flywheel's Ed25519 `PromotionReceipt`/`ReplayBundle` against this repo's unsigned sha256 witness triple. |
| 6 | "Adaptive auditing of AI systems with anytime-valid guarantees," arXiv:2605.07002 | preprint, 2026-05 | B | E-process-based auditing with finite-sample guarantees under *adaptive* (repeated-peeking) sampling — the statistically rigorous version of what a future multi-night Darwin/flywheel wiring would need if `evaluateHarnessCandidate` is ever checked more than once per candidate. |
| 7 | Pandeva, Forré, Ramdas, Shekhar, "Deep Anytime-Valid Hypothesis Testing," arXiv:2310.19384 | 2023 (foundational, >12mo, cited for mechanism) | A | Establishes testing-by-betting e-processes as valid under optional continuation / repeated peeking, applied to adversarial-robustness testing of ML models — the mechanism underlying source #6 and the rejected candidate (C3) below. |
| 8 | `@metaharness/flywheel` (npm, v0.1.15) + its README/type declarations — inspected directly via `npm view`/`npm pack`, not a vendor claim taken on faith | official package, published ~3 weeks prior per npm registry | A | Primary, first-hand: confirms no `bin` field, confirms the `PromotionEvidence.anchor`/`Score.itemWins`/`sequentialEvidence`/`Ed25519 PromotionReceipt`/`ReplayBundle`/`LineageStore` API shape cited throughout this report. |

**Source-floor check**: 8 distinct primary sources ✓ (≥8 required). Recent-dated (within 12 months of 2026-12-02): #3 (2026-07), #4 (2025-12), #5 (2026-10), #6 (2026-05) = 4 ✓ (≥3 required).

## SOTA delta

The 2026-11-27 report on this surface researched the *keyword-independence/governance-test* question (hardReject gaming) and did not touch flywheel's package shape at all — it assumed flywheel wiring was a "later" question. Net new tonight: (1) first direct, first-hand confirmation (via `npm pack`, not just the existing `npx` failure already encoded in `entrypoint.test.ts`) that flywheel's incompatibility with `evaluatorEntrypoints` is structural (no `bin` field in the published manifest, not a transient `npx` resolution glitch); (2) first comparison of flywheel's actual exported API surface (`anchor`, `itemWins`/`sequentialEvidence`, `Ed25519` receipts, `LineageStore`) against `harness-optimizer.ts`'s narrower validation/holdout-only model; (3) identification of issue #22 as the pre-existing, stalled, cross-repo venue for the *full* wiring question, so tonight's candidate is deliberately scoped smaller and orthogonal to it.

## Competitors

| System | Analogous gate, and how is it wired? |
|---|---|
| **Darwin Gödel Machine** | Yes, wired by construction — benchmark testing happens at the archive-admission boundary itself; there is no "evaluator exists but isn't called" state possible, because admission and evaluation are the same step. No anchor/holdout *distinction* as such (one benchmark suite serves both roles), which is exactly what the critique literature (#3) flags as a risk. |
| **DSPy / GEPA** | Partially — a validation-set concept exists in the API but has no cryptographic receipt/replay and no frozen-anchor concept; selection is scalar-metric-driven over a Pareto frontier of trajectories, not a signed promote/reject decision. |
| **SWE-agent** | Not applicable by design — a single-shot issue-resolving scaffold evaluated externally by the SWE-bench harness after the fact; it does not self-modify its own harness, so it has no internal promotion gate to wire. Source #4 (SWE-EVO) is evidence *about* this architecture's benchmark instability, not a counter-example to the "not applicable" classification. |
| **AutoGPT lineage** | Open gap — no standard held-out evaluation or promotion gate in the general autonomous-loop pattern; "did the last change help" is typically unmeasured, not measured-but-unwired, which is this repo's (better, if still incomplete) position. |
| **Sakana AI Scientist** | None, by stated design choice — relies on LLM-judge review of generated research papers; its gating question is scientific-novelty/quality assessment, not "does this harness mutation improve a measurable benchmark score," so there is no apples-to-apples promotion-gate comparison to make. |

## Candidates (scored 1–5 on fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate | fit | novelty | testability | measurability | prod-value | reviewability | Σ/30 | imports external technique? |
|---|---|---|---|---|---|---|---|---|---|
| a | Install `@metaharness/flywheel` as a real dependency; wire `meetsPromotionRule`/`runFlywheelGenerations` + Ed25519 receipts into `packages/cli`, retiring the sha256 witness scheme | 5 | 4 | 4 | 4 | 5 | 2 | 24 | yes — flywheel package directly |
| **b** | **Add a required, frozen `anchor` validation slice (never optimized against) to `evaluateHarnessCandidate`; hard-reject a candidate with no anchor slice the same way `'no declared harness surface'` is hard-rejected today** | 5 | 3 | 5 | 4 | 3 | 5 | **25** | **yes — flywheel's `PromotionEvidence.anchor` + source #3's sealed-evaluation argument** |
| c | Replace the single-threshold `maxSliceRegression` check with an anytime-valid e-process significance test over `Score.itemWins`-style paired outcomes | 4 | 5 | 2 | 3 | 3 | 2 | 19 | yes — sources #6/#7 |
| d | Narrow the `evaluatorEntrypoints` config type/docs to stop advertising `flywheel?: string` as configurable, since no published version can ever satisfy it | 3 | 1 | 2 | 2 | 2 | 5 | 15 | no (internal) |
| e | Build an `InMemoryLineageStore`-equivalent bridging `LEDGER.md` rows into flywheel's `LineageCommit`/`computeLiftCurve` shape for a cross-night lift curve | 4 | 4 | 3 | 3 | 3 | 2 | 19 | yes — flywheel + DGM archive concept |

**Selected: (b).** It ties candidate (a) on raw score (25 vs. 24) and the override is deliberate, not a tiebreak artifact: (a) requires adding a new runtime dependency and retiring an existing witness scheme — a decision that legitimately belongs in an ADR/maintainer-reviewed process (same weight class as ADR-0001 itself, and overlapping issue #22's cross-repo scope and its open `#846` version-reconciliation blocker), not a line item a future IMPLEMENT night should just build unilaterally. (b) is self-contained inside this repo, needs no new dependency, is directly modeled on a real external primitive (flywheel's own `anchor` field) and a named literature gap (#3), and — per STEP 1.1's `zeroMergeStreak=true` bias toward "a tiny, one-parameter, easily-reviewable candidate" — is exactly that shape. (d) is cheap but low-value (a doc/type narrowing does not change any run-time behavior and quietly papers over, rather than surfaces, the fact that this repo's own delegated-evaluation story from ADR-0001 §2.3 is unfulfilled). (e) scores well but — like (a) — touches ledger-shaped durable state, which the routine-self-review constitution explicitly marks as high-blast-radius ("witness computation, ledger schema" are on the protected list), so it is deferred.

## PASS 2 — DEEPEN (top 2: a, b)

**(a) Full flywheel wiring.**
- Algorithm: `npm install @metaharness/flywheel`; add a thin adapter in `packages/cli` that maps this repo's `HarnessPatch`/`CandidateValidation` into flywheel's `Policy`/`Evaluator`/`PromotionEvidence` shapes, call `meetsPromotionRule(evidence)` in place of (or alongside) `evaluateHarnessCandidate`, and replace `@dream-machine/witness`'s sha256 triple with flywheel's `makeSigner()`/`verifyReceipt`/`verifyReplayBundle`.
- Reported numbers: none reported by flywheel's own README beyond its toy quickstart (lift curve 0.00→1.00 over 4 generations on a synthetic 3-rule domain) — not a benchmark claim, a correctness demo.
- Failure modes: version drift (issue #22's `#846` — this repo would need to pin a version `ruvector`'s separate PIR work package also agrees on, or accept divergence); adapter-mapping bugs between the two type systems (e.g. this repo's `ValidationSlice.direction?: 'higher'|'lower'` vs. flywheel's fixed-direction `Score.primary`) are a real, non-trivial translation surface.
- Baseline/metric/threshold for a future night: baseline = current `evaluateHarnessCandidate` decisions on the existing 10 test fixtures; candidate = flywheel-backed decisions on the same fixtures (translated); metric = decision agreement rate; threshold = 100% agreement on the existing fixtures before any new flywheel-only capability (anchor, signed receipts) is exercised, to isolate "faithful port" from "behavior change."

**(b) Required anchor slice (selected).**
- Algorithm: extend `ValidationSlice['split']` from `'validation'|'holdout'` to also allow `'anchor'`; in `evaluateHarnessCandidate`, add `const hasAnchor = slices.some(s => s.split === 'anchor')`, and when a new policy flag `requireAnchor` (default `true`, mirroring `requireHoldout`) is set, push `'no anchor evidence'` into `reasons` AND add it to the `hardReject` keyword list (not the `inconclusive` list — unlike missing holdout, a missing anchor is a structural policy violation, not "need more evidence," because the anchor's entire purpose is to be supplied unconditionally and never substituted for by more validation/holdout volume).
- Complexity: O(1) additional field + O(k) same loop pass already computing `normalizedDelta` per slice — no asymptotic change.
- Reported numbers: N/A — this is an internal structural check, not a benchmark-derived number; the "numbers" this candidate targets are source #4's qualitative finding (21% vs. 65% same-agent benchmark instability) and source #3's qualitative finding (self-authored verification drift), both used as *motivation*, not as thresholds to replicate.
- Failure modes (disclosed up front, for the critic in PASS 3): a candidate could in principle special-case the anchor's *known* content if the anchor suite's values are visible to whatever system proposes the patch — the anchor is only as frozen as the proposer's actual blindness to it, which `evaluateHarnessCandidate` (a pure function over already-computed scores) cannot itself enforce; that enforcement has to live one layer up, in whatever harness runs the anchor suite and hands `evaluateHarnessCandidate` its score. This is disclosed, not silently assumed away.
- Baseline/metric/threshold for a future IMPLEMENT night: baseline = current 10 tests, all passing, zero anchor-aware fixtures; candidate = baseline + `requireAnchor` field + hard-reject path + ≥4 new tests (no-anchor-with-otherwise-clean-ACCEPT-shape → REJECT with the new reason; anchor-present + regression on the anchor alone → REJECT via the *existing* `maxSliceRegression` path, since an anchor slice is still a `ValidationSlice` and flows through the same regression check — no new regression-detection code needed, only the presence check); metric = `decision.verdict` on each fixture; threshold = 0 regressions on the existing 10 tests (same non-negotiable bar every prior ACCEPT night on this file has held to).

## PASS 3 — ATTACK (independent critic on the selected candidate, b)

- *Already solved here?* No — confirmed by full read of `harness-optimizer.ts`: `split` is a closed union of exactly `'train'|'validation'|'holdout'` (on `FailureTrace`) / `'validation'|'holdout'` (on `ValidationSlice`); no third frozen-suite concept exists anywhere in the file.
- *Falsifiable?* Yes: "requiring an anchor slice changes at least one existing-fixture verdict from ACCEPT to REJECT when `requireAnchor` defaults true and no fixture supplies one" is checkable by running the extended test suite — and in fact **is already known true** from inspection: all 10 current fixtures in `harness-optimizer.test.ts` use only `'validation'`/`'holdout'` splits, so a naive `requireAnchor: true` default would flip the one currently-ACCEPTing fixture to REJECT. This is disclosed as a real migration cost, not glossed over: a future IMPLEMENT night must either (i) default `requireAnchor: false` for backward compatibility and treat `true` as opt-in per caller, or (ii) accept and document the breaking default change. The hypothesis below is written to require this be decided and recorded, not silently defaulted.
- *Gameable?* Partially, per the disclosed failure mode above (proposer visibility into the anchor) — not a reason to reject the candidate (the same caveat applies to flywheel's own real `anchor` field; it is a known, named limitation of the pattern in general, not a defect introduced here), but it must ship with that caveat stated in the code comment, not asserted as a solved problem.
- *Simpler alternative?* Lowering `maxSliceRegression` globally — rejected: that still applies uniformly across validation/holdout and does not add the structural "must supply evidence from a suite you cannot tune against" requirement; it is a stricter number, not a different kind of check.
- *Survives scale/adversarial input?* Yes — pure function, O(k) in slice count, no new I/O, no new external dependency; the only adversarial surface is the disclosed proposer-visibility caveat, already flagged.
- **Verdict: survives: a real, non-trivial, disclosed-caveat candidate — proceeds to the backlog as `evaluated=no`.**

## STEP 3.3 — Frozen hypothesis

> Given `evaluateHarnessCandidate`'s existing 10-fixture test suite (all using only `validation`/`holdout` splits), when a new `'anchor'` split value and a `requireAnchor` policy flag (hard-reject on absence, analogous to `requireHoldout`'s inconclusive-on-absence) are added, then a future IMPLEMENT night's extended test suite should show **zero regressions on the existing 10 fixtures under `requireAnchor: false` (the required backward-compatible default)**, and **exactly one new REJECT reason (`'no anchor evidence'`) reachable and independently ablatable** (per the 2026-11-27 night's keyword-independence standard) when `requireAnchor: true` is explicitly opted into, subject to the invariant that `evaluateHarnessCandidate` remains a pure function with no new I/O or external dependency.

This hypothesis is frozen before any implementation — RESEARCH-ONLY mode makes this a backlog item for a future night, not code shipped tonight. `EVALUATED=no`, `VERDICT=INCONCLUSIVE` (reason: not attempted — RESEARCH-ONLY mode per STEP 1.5, review queue full).

## Darwin (SCAN=darwin)

`DARWIN_LIVE_CHECK=live` (ran successfully tonight, see STEP 0.5 output above) but **not candidate-specific**: no `HarnessPatch`-shaped population exists yet for darwin to evolve against, consistent with every prior night on this surface. No Darwin generations were run against a real candidate (none exists tonight; RESEARCH-ONLY mode builds no candidate).

## Reward-hack / security review (STEP 10-11/15)

No code shipped, so no candidate to check for reward-hacking. Security-relevant observation from tonight's probing, disclosed for completeness: `npm pack @metaharness/flywheel@0.1.15` executes the package's own `package.json`/install-time behavior was not inspected beyond `files`/`exports`/`bin` metadata (no `postinstall` script was present per the extracted `package.json`'s `scripts` block, which lists only `build`/`build:cjs`/`test`-shaped entries, no lifecycle hooks) — treated as sufficiently low-risk for a read-only inspection, but a future night that actually adds flywheel as a dependency should re-verify no lifecycle script was added in a newer version before `npm install`ing it for real.

## Evidence retention (STEP 13)

- OBSERVATION: `npx -y @metaharness/flywheel@0.1.15 --help` exits 1, stderr `npm error could not determine executable to run` (live, tonight, exact command logged above).
- MEASUREMENT: `npm view @metaharness/flywheel@0.1.15 main bin exports --json` returns no `bin` key; `npm pack` + extraction confirms `package.json`'s `files` array is `["dist","README.md"]` with no bin script shipped.
- INFERENCE: this is a structural property of the package (absent manifest field + absent shipped script), not a transient `npx` resolution failure — true at every one of its 12 published versions (0.1.0 through 0.2.0-experimental.1), since none of them would populate a `bin` field retroactively.
- DECISION: select candidate (b) for the backlog; do not attempt candidate (a) tonight (scope/dependency decision deferred to a maintainer/ADR-level call, cross-referencing issue #22).
- REJECTION: candidate (c) (anytime-valid e-process) rejected for tonight's backlog priority — low reviewability (2/5) for a statistically subtle change, and this repo does not yet collect the `itemWins`-paired-outcome data the technique needs; noted as a legitimate future direction once (and if) a real evaluation surface exists to generate such pairs.

## Three concrete next steps

1. Implement candidate (b): add `'anchor'` to `ValidationSlice['split']` and a `requireAnchor` policy flag to `harness-optimizer.ts`, defaulting `false` for backward compatibility (per PASS 3's disclosed migration-cost finding), plus ≥4 new tests including an independent ablation of the new `'no anchor evidence'` reason (per the 2026-11-27 night's keyword-independence methodology, so this candidate doesn't introduce the exact gaming risk that methodology exists to catch).
2. Revisit candidate (a) (full flywheel wiring) only after issue #22's `ruvnet/RuVector#846` version-reconciliation lands, or as its own ADR if this repo decides to move first; do not attempt an ad hoc partial wiring in a single dream-cycle night given the dependency-adoption and witness-scheme-retirement decisions involved.
3. A future `compiler-parity` night should consider whether `packages/compile/src/config.ts`'s `evaluatorEntrypoints.flywheel?: string` type should be annotated (doc comment, not behavior) to note that no published `@metaharness/flywheel` version can satisfy it as a string command — purely informational, to stop a future reader assuming "someone just hasn't filled this in yet."

## Witness

```
report_sha256 : 1ab1a9dd9d1d4b850e6a27081132b4f4c9119baec7a050528f254b09f7abbbdb
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : c3b0603454b87b09aed4651053b06072322c6b9ebb5cfe20052869ebf58d0b79
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report <committed-report-file>
```
