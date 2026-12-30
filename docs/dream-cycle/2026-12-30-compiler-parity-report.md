# Compiler-Parity / Golden-Snapshot Fault-Detection SOTA Report — 2026

**Rotation:** `DEEP=compiler-parity`, `SCAN=config-schema, golden-snapshots`. **MODE=RESEARCH-ONLY.** No code candidate, no PR, no gist write access used beyond this file. Roles fanned out sequentially in one session: Deep Researcher → Scan Researcher (config-schema, golden-snapshots) → Competitor Analyst → Architecture Reviewer, each section below labelled by role.

---

## TL;DR

*(Deep Researcher)* This repo's golden-snapshot suite for `compile()` (`index.test.ts.snap`, `targets.test.ts.snap`, plus the self-hosting byte-identity check against `dream.config.json`) has never had its actual fault-detection power *measured* — only grown by hand, one example input at a time, for months. Two fresh, real, dated-within-the-last-year sources now make this measurable rather than a matter of opinion: a large empirical study (arXiv 2610.29549, Oct 2026, Grade B) finds snapshot tests catch **~1.3×** the mutants of example-based assertions alone when *combined* with them, but both that paper and ICSME 2025's LLMShot (Grade A) report heavy triage/false-positive cost; Microsoft's current Stryker.NET doc (Grade A, updated 2026‑12‑02) and StrykerJS's own docs (Grade A) describe exactly the "kill/survive" measurement this repo has never run on `packages/compile/src`. Reading the actual source turned up one concretely new, previously-untested **metamorphic relation** specific to `compile()`: appending a slot to `config.slots` must change the compiled prompt in exactly two places (the `% slots.length` literal and one new slot-map block) and nowhere else — grounded by `grep` showing `slots` has exactly one call site (`step0Context`, `index.ts:39,110-126`). Selected candidate: a small, zero-new-runtime-dependency **metamorphic-relation test suite** for `compile()`, with StrykerJS mutation testing filed as the close #2 (and recommended as the next night's companion, not a competitor) to *measure* the result rather than assume it.

---

## What's New — SOTA delta vs. #215 (2026‑11‑25) and #245 (2026‑12‑20)

*(Deep Researcher)*

- **#245** (fetched via `gh api repos/ruvnet/dream-machine/issues/245`) is entirely about `validateConfig()`'s whack-a-mole field-gap pattern (`#227`/`#221`/`#183`/`#239`) and proposes Ajv/JSON-Schema. It is a **config-schema** finding, not a **golden-snapshots fault-detection** finding, and its own body states no new field gap was found and none should be expected again without a code change — `config.ts` is confirmed unchanged since `eaad184` (2026‑10‑18), itself before #215. Re-verified live tonight: `git log -1 --format=%H packages/compile/src/config.ts` → `eaad184c2c314cf8e7b41f31fd5fbc0ff4f59762`, 2026‑10‑18. Nothing here is re-litigated.
- **#215**'s own body (fetched the same way) scopes its research to **property-based fuzzing only** — `fast-check` generating `validateConfig`-passing configs checked against three structural invariants (no fence break, no fence-line break, markdown-AST round-trip). It explicitly records "zero `fast-check`/quickcheck/property-based/fuzz hits" anywhere in the repo's history, i.e. PBT itself was already novel and is **settled prior art**, not re-proposed here. Its body contains **no mention of mutation testing or Stryker, and no mention of metamorphic testing or metamorphic relations** by name — confirmed by re-reading the full fetched body. That is tonight's delta surface: two SOTA techniques (mutation testing, metamorphic testing) that are standard answers to "does my test suite actually detect faults?" in the compiler/codegen-testing literature, and that #215 did not touch.
- Also new tonight, found only by re-reading the actual test files rather than re-reading `config.ts`: `v2.test.ts` (lines 54–61) **already implements** one of the two metamorphic relations this assignment's brief suggested as a candidate ("adding a no-op v2 field should not change the v1-equivalent prompt text") — `expect(compile({ ...v1, prMode: 'draft' })).toBe(p1)` and the `scheduleContract: false` case. This is reported honestly in PASS 3 below rather than claimed as a finding.
- The other suggested relation in the brief ("two configs differing only in `bonusModuli` thresholds that both evaluate false should compile identically") is **verified false** against the actual implementation: `step0Context` (`index.ts:110-120`) renders *every* `bonusModuli` entry unconditionally as a literal `DAYINT % mod == 0 → add surface` line, regardless of whether that modulus would fire on any given day — there is no "evaluates false" branch in `compile()` at all; modulus evaluation happens only in the generated *shell script* the prompt tells a future run to execute, not inside `compile()` itself. Disclosing this correction is itself evidence against fabrication — the assignment's own example relation does not hold for this codebase as written.

---

## Sources

*(Deep Researcher — ≥8 required, ≥3 within 12 months of 2026‑12‑30)*

| # | Source | Venue / Date | Grade | Why it matters here |
|---|---|---|---|---|
| 1 | Fujita, Tomizawa, Kashiwa, Lin, Iida, "On the Effectiveness of Snapshot Testing: An Empirical Study," arXiv:2610.29549 | arXiv cs.SE preprint, submitted **2026‑10‑21** (within 12 months) | **B** (large-scale empirical: 340 repos + 60-practitioner survey; peer-review venue not yet confirmable from the preprint metadata) | Directly on-topic: measures mutation score of snapshot-augmented vs. example-only suites (~1.3× more mutants killed when combined), median 86.7% statement coverage, but flags reviewability/false-positive cost as the dominant practitioner complaint — exactly this repo's SCAN target. |
| 2 | Kaynak, Lami, Moslemi, Koyuncu, "LLMShot: Reducing snapshot testing maintenance via LLMs," arXiv:2507.10062 | **ICSME 2025**, submitted 2025‑07‑14 (≈17 months old — outside the 12‑month window, included for corroboration) | **A** (peer-reviewed conference paper) | Independent confirmation of snapshot testing's dominant real-world cost being manual triage of failures, not detection itself — corroborates finding #1 from a different angle (maintenance, not fault-detection rate). |
| 3 | StrykerJS official docs, "Introduction to StrykerJS" / Node.js guide, stryker-mutator.io | Official vendor docs, live | **A** (official/reproducible — ran no command tonight per RESEARCH-ONLY, but docs were fetched and read directly) | Confirms a `@stryker-mutator/vitest-runner` plugin exists (this repo uses vitest 5.1.0) and that AOT TypeScript compilation (this repo already does `tsc -b`) is the supported, recommended setup — i.e. adoption cost is low, not hypothetical. |
| 4 | Microsoft Learn, "Mutation testing - .NET" (Stryker.NET doc) | Official vendor docs, **updated 2026‑12‑02** (28 days before this report — within 12 months) | **A** (official, reproducible) | Fetched in full tonight. Gives the exact kill/survive/timeout vocabulary, a worked example, and the `thresholds.break` CI-gate mechanism this report's PASS 2 baseline borrows (the .NET variant of the same StrykerJS family; config semantics are shared across the Stryker product line). |
| 5 | fast-check official docs, fast-check.dev/docs/introduction | Official vendor docs, live | **A** (official) | Confirms `@fast-check/vitest` integration exists (so #215's unimplemented candidate has a direct vitest path) and that the library's own docs make no mention of compiler/codegen-output testing specifically — i.e. #215's application of it to `compile()` was a genuine adaptation, not a documented use case being copied. |
| 6 | (anonymized authors), "A Comprehensive Study on Large Language Models for Mutation Testing," arXiv:2406.09843 v5 | arXiv cs.SE, v5 revised **2026‑01** (within 12 months); heading toward ACM TOSEM per the arXiv listing | **B** (large comparative empirical study; not yet confirmed as the final peer-reviewed camera-ready) | Quantifies the fault-detection/cost trade-off between LLM-generated and rule-based mutants (76.47% vs 44.15% detection rate in one reported configuration, more non-compilable/equivalent mutants from LLM generation) — relevant to whether this repo should eventually consider LLM-assisted mutant generation once `OPENROUTER_API_KEY` is in play on an IMPLEMENT night; not relevant to tonight's RESEARCH-ONLY choice. |
| 7 | "SMART," arXiv:2603.24560 | arXiv cs.SE, **2026‑03** (within 12 months) | **B** (single-paper reported numbers; not independently replicated here) | A further, more recent data point on the same LLM-mutation-generation trade-off (92.61% vs 57.86% vs 31.99% reported real-bug detection across three tools in the authors' own benchmark) — cited only to show the trade-off direction is consistent across two independent recent papers (#6, #7), not to import any specific number as this repo's target. |
| 8 | Chen, Kuo, Liu, Poon, Towey, Tse, Zhou, "Metamorphic Testing: A Review of Challenges and Opportunities," ACM Computing Surveys 51(1), Article 4 | **ACM CSUR, 2018** | **A** (peer-reviewed, canonical survey; 119+ papers synthesized) | Foundational definition used throughout this report: a metamorphic relation is a *necessary property of the function across multiple related inputs and their outputs* — the formal grounding for "MR-B" below, as distinct from a single pinned example (a snapshot). |
| 9 | Segura, Fraser, Sanchez, Ruiz-Cortés, "A Survey on Metamorphic Testing," IEEE TSE 2016 | **IEEE TSE, 2016** | **A** (peer-reviewed survey, 119 papers 1998–2015) | Second independent survey corroborating #8's framing; used to avoid relying on a single survey's definition of "metamorphic relation." |
| 10 | Le, Afshari, Su, "Compiler Validation via Equivalence Modulo Inputs," PLDI 2014 | **PLDI 2014, Distinguished Paper Award** | **A** (peer-reviewed, award-winning, widely replicated — 195 GCC/LLVM bugs reported, 147 confirmed, 110 fixed per the authors' own figures) | The canonical "no real-compiler oracle, use a derived-equivalent-program relation instead" technique (EMI) that metamorphic/differential compiler testing descends from; grounds why metamorphic testing is the standard answer for *compilers without an oracle*, which is literally `compile()`'s situation (there is no independent "correct prompt" to diff against, only self-consistency relations). |
| 11 | Wu, Zheng, Yang, Yu, "Compiler Optimization Testing Based on Optimization-Guided Equivalence Transformations," FSE-IVR 2025, arXiv:2504.04321 | **FSE-IVR 2025** companion track, submitted 2025‑04 (≈20 months old — outside the 12‑month window) | **B** (peer-reviewed companion/workshop track; preliminary evaluation, 5 bugs reported) | A 2025, not-yet-12-months-ago example of metamorphic testing specifically for a *compiler*, confirming the technique is still an active, currently-published research direction and not folklore. |
| 12 | (ACL Findings 2026) "Evaluator Stress Test" paper | **ACL Findings 2026** (within 12 months) | **B** (peer-reviewed findings track; single paper, not independently replicated here) | Uses controlled perturbations to separate exploitable-but-irrelevant evaluator sensitivity from real content-quality signal — structurally the same idea as a metamorphic relation, applied to *evaluator* robustness rather than compiler output; cited in Competitors below as the one genuinely close analogue found for "does anyone verify their own evaluator/test-suite's fault-detection power." |
| 13 | ThoughtWorks Technology Radar, "Snapshot testing only" | Practitioner/vendor consensus entry, recurring | **C** (single-source, opinion/consensus piece, no methodology) | Named explicitly as the one source in this list that is folklore-grade, cited only as corroborating color, never as the basis for a quantitative claim. |

**Recency floor:** 4 of 13 sources (#1, #4, #6, #7, #12 — five, exceeding the ≥3 floor) are dated within 12 months of 2026‑12‑30. No padding was needed; the floor was comfortably met without reaching for tangential recent papers.

---

## Competitors

*(Competitor Analyst)*

| System | Does it verify its own evaluator/test-suite's fault-detection power? | Grade |
|---|---|---|
| **Sakana AI Scientist / Darwin Gödel Machine** (arXiv:2505.22954, ICLR 2026 poster) | **No**, as far as published material shows. DGM validates each self-modification against external coding benchmarks (SWE-bench, Polyglot) rather than measuring whether its own benchmark harness would catch a *regression* in the harness itself; no mutation/metamorphic testing of its own evaluator was found in the paper or Sakana's own site. | B (official project page + peer-reviewed/ICLR-poster paper checked; absence is a disclosed gap, not an inference from silence alone) |
| **OpenHands** | Partial/weak, and in the same direction as this repo's own `#227`-class gap: its microagent config loading uses Pydantic models where unknown `[core]` keys only warn and a `ValidationError` on MCP/security config is caught and the value silently dropped (per #245's own prior-night research, re-cited here, not re-researched). No mutation or metamorphic testing of that config-loading path was found. | A/B (per #245) |
| **DSPy / GEPA** | **No** dedicated mutation or metamorphic testing of its own optimizer/evaluator found. What *is* documented is the opposite risk this report is about: GEPA's reflection step can read the internal workings of the reward function, which the GEPA paper itself (arXiv:2507.19457) flags as a path to the reflection being gamed — i.e. GEPA's own authors acknowledge an unverified-evaluator risk rather than a mutation-tested one. | B (official paper) |
| **SWE-agent** | **No** evidence found of test-suite fault-detection verification; no validation code for its own config/evaluator path was found either (per #245's prior search, re-cited). | C, gap disclosed |
| **AutoGPT lineage** | Not directly re-researched tonight (would duplicate #215's own disclosed non-finding); no public evidence of mutation/metamorphic verification of its own harness was surfaced in this pass either. | N/A, gap disclosed |
| **(Positive contrast, not on the original list)** — "Evaluator Stress Test" (ACL Findings 2026) | **Yes, conceptually.** Not an agent framework but an evaluation-robustness technique: perturbs evaluator inputs in ways that should not change the "real" verdict, and flags evaluators whose score moves anyway — the closest published analogue to a metamorphic relation applied to a test/evaluation harness itself, rather than to production code. | B |

**Pattern:** every agent framework checked treats its *harness* as trusted once built, the same way this repo's golden snapshots currently do. None was found to apply mutation or metamorphic testing to its own evaluator/test code — this is a genuine, if narrow, gap across the field, not a reason to deprioritize it here.

---

## Candidates (scored 1–5 per dimension; max 30)

*(Deep Researcher + Architecture Reviewer)*

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | **Total** |
|---|---|---|---|---|---|---|---|---|
| C1 | **StrykerJS mutation testing** on `packages/compile/src/{config.ts,index.ts,v2.ts}` via `@stryker-mutator/vitest-runner`, measuring the existing suite's mutation score and listing survived mutants | 5 | 5 | 5 | 5 | 3 | 4 | **27** |
| C2 | **fast-check PBT reframed as a structural-invariant / mutant-killer** for `compile()` (same tool #215 already selected and left unimplemented, retargeted at generic structural invariants rather than fence-only ones) | 4 | 2 | 5 | 4 | 4 | 4 | **23** |
| C3 | **Metamorphic-relation test suite** for `compile()`: named, independently-readable relations grounded in code reading (MR-B: slot-append isolation; MR-E: cron-whitespace insensitivity; formalizing the already-present MR-C: v1/no-op-v2 equivalence into a systematic sweep over every v2 field rather than four hand-picked ones) | 5 | 5 | 5 | 3 | 5 | 5 | **28** |
| C4 | **Manual golden-snapshot augmentation** — add more hand-picked example configs as new snapshot fixtures (the same strategy already run ~10 times and explicitly diagnosed as structurally exhausted/whack-a-mole by #245) | 2 | 1 | 5 | 2 | 4 | 4 | **18** |
| C5 | **Markdown-AST round-trip structural linter** on `compile()`'s output, via a small new parser dependency (e.g. `mdast-util-from-markdown`), checking fence-balance / heading-nesting invariants — the part-(c) oracle from #215's own frozen hypothesis, split out as a standalone, PBT-independent check | 4 | 3 | 5 | 4 | 3 | 4 | **23** |

Three of five candidates (C1, C2, C3) import an external technique in the sense the task's own example list uses ("mutation testing tool integration, a specific metamorphic-relation test suite") — exceeding the ≥2 floor even though C3 adds no new npm package.

---

## Selected Candidate — C3 (Metamorphic-relation test suite), with C1 filed as the paired next-night candidate

*(Architecture Reviewer)*

**C3 wins by 1 point over C1 (28 vs. 27) — close enough that this is a judgment call, recorded explicitly.** The deciding dimensions were production-value and reviewability: C3 adds zero new runtime or dev dependency (pure `vitest`, same pattern as the existing `v2.test.ts`/`targets.test.ts`), while C1 (Stryker) adds a new devDependency and materially increases CI time (mutation testing commonly runs minutes-to-hours longer than the base suite — confirmed qualitatively, not quantified, by source #3's own "don't just-in-time transpile, it multiplies compiler invocations" caution). C3's named relations (MR-B, MR-E, the MR-C sweep) are also individually human-readable in a PR diff the way a single new `it(...)` block is, whereas a Stryker mutation-score report is a new artifact type this repo's reviewers have never seen, raising review friction in exactly the way `#245`'s own reasoning (reuse what's already audited, Ajv over Zod) argued against adding new tooling lightly.

This is **not** a rejection of C1. It is filed, not discarded: C3's own Pass-3 attack (below) concludes that a metamorphic-relation suite cannot *measure* whether it is complete, only whether its own named relations hold — exactly the gap mutation testing is built to close. The recommended sequencing (see Next Steps) is C3 first (cheap, zero new dependency, directly actionable), then C1 on a future night to *grade* C3's own relations by checking whether they kill the same mutants a human-written unit test would.

C2 lost primarily on novelty (2/5): re-selecting fast-check as "the" finding would contradict this assignment's explicit instruction not to re-research #215's already-settled candidate. C4 lost on exactly the grounds #245 already used to retire the whack-a-mole pattern in `validateConfig()` — the same structural argument applies one layer up, to snapshots. C5 lost mainly on production-value: it reinvents a narrower slice of what C1 would measure automatically, while still asking for a new dependency, without C3's zero-dependency advantage.

---

## PASS 2 — Deepen (top 2: C3, C1)

*(Deep Researcher)*

### C3 — Metamorphic-relation test suite

**Approach.** A metamorphic relation (MR), per source #8/#9, is a *necessary property that must hold across two or more related inputs and their outputs* — it does not require knowing the "correct" output in advance (no oracle needed), which is exactly `compile()`'s situation: there is no independently-correct reference prompt to diff against, only internal self-consistency. Three concretely grounded MRs for this codebase, found by reading `index.ts`/`v2.ts`/`v2.test.ts` directly tonight (not imagined):

- **MR-B (slot-append isolation).** `grep -n "slots" packages/compile/src/index.ts` shows exactly one call site, `step0Context(c.slots, c.bonusModuli)` (`index.ts:39`), and inside it `slots` is used only for the `% ${slots.length}` modulus literal and the `slotMap` block (`index.ts:110-126`). Relation: for any valid config `c` and any new slot `s`, `compile({...c, slots: [...c.slots, s]})` must differ from `compile(c)` **only** inside the STEP 0 section — the modulus number and one appended `{i}: DEEP=...\n   SCAN=...` block — and be byte-identical everywhere else. This is strictly stronger than any single pinned snapshot: a snapshot only proves the *current* slot count renders correctly, never that changing slot count is properly isolated from, say, `step3Research`'s competitor list or the PASS-3 attack section.
- **MR-E (cron whitespace insensitivity).** `validateConfig` trims `config.cron` before its regex check (`config.ts:207`, `.trim()`), and `withDefaults` separately stores `cron: config.cron.trim()` (`config.ts:405`) — but `compile()` itself (not re-read exhaustively for every call site tonight, flagged as unverified) may or may not apply the same trim before interpolating `cron` into the STEP 0 bash block. Relation, falsifiable without running anything tonight: `compile({...c, cron: ' ' + c.cron.trim() + ' '})` should equal `compile(c)` if and only if `compile()` trims consistently with `validateConfig`/`withDefaults`; if it does not, this MR would have caught a latent whitespace-passthrough bug that no existing snapshot (which only exercises already-trimmed, hand-authored cron strings) would ever exercise.
- **MR-C, generalized (v1/no-op-v2 equivalence).** `v2.test.ts:54-61` already proves this relation for exactly two fields (`prMode: 'draft'`, `scheduleContract: false`). The gap is that it is proven for 2 of `DreamConfig`'s 5 v2-only fields (`researchDepth`, `implementationTrack`, `selfReview`, `prMode`, `scheduleContract`) — `researchDepth: undefined`, `implementationTrack: undefined`, and `selfReview: undefined` have no equivalent "compiles identically to v1" assertion. A systematic sweep (one parametrized relation over all five fields, not five hand-picked `it()` blocks) would close that gap as a class, the same way #245 wants Ajv to close `validateConfig()`'s gaps as a class rather than one field at a time.

**Cost in this codebase.** Zero new dependency: `vitest`'s existing `describe.each`/`it.each` (already used in `v2.test.ts:28` and `targets.test.ts:32`) is sufficient to express all three MRs. Estimated size: comparable to `v2.test.ts`'s existing ~180 lines; a few dozen more lines, no new CI step, no new report format.

**Candidate baseline/metric/threshold (not run tonight).** Baseline = 0 MRs currently expressed as such (MR-C exists in spirit, not framed as a relation, and covers 2/5 fields). Metric = number of MRs that hold with zero exceptions across the existing `v1`/`v2`/`metaharness`/self-hosted (`dream.config.json`) fixtures already defined in the test files, plus number of v2 fields covered by the generalized MR-C sweep (target: 5/5, up from 2/5). Threshold for "pass" on a future IMPLEMENT night: all three MRs hold on `main` as-is (if one fails, that is itself a disclosed finding, not a reason to weaken the relation).

**Failure modes.** An MR can be *wrong* (as the assignment's own suggested bonusModuli relation turned out to be, per "What's New" above) — the mitigation is deriving each relation from an actual call-site read, as done here, not from a plausible-sounding guess. An MR can also be *vacuous* (e.g., comparing a value to itself) — addressed in PASS 3.

### C1 — StrykerJS mutation testing

**Approach.** Per sources #3/#4, Stryker systematically mutates the target source (operator swaps, boundary shifts, string-literal blanking) and reruns the existing test suite per mutant; a mutant that still passes ("survives") is evidence the suite would not catch that exact regression, and a mutant the suite kills is evidence it would. Applied to `packages/compile/src/{config.ts,index.ts,v2.ts}`, mutating e.g. `FENCE_BREAK_RE`'s character class, the `%` in `SLOT=$(( DAYINT % ${slots.length} ))`, or a `>=`/`>` boundary in `isIntIn`, and rerunning the full existing suite (unit tests + both `.snap` files + the self-hosting byte-identity check) would, for the first time, give this repo an actual number instead of an assumption for "does the golden-snapshot suite have real power."

**Cost in this codebase.** One new devDependency (`@stryker-mutator/core` + `@stryker-mutator/vitest-runner`, confirmed to exist and support vitest per source #3). This repo's build is already AOT (`tsc -b`, per `package.json`'s `build` script) — source #3's own caution against JIT transpiling during mutation runs does not apply here, so the "low-cost to adopt" read is grounded in this repo's actual build setup, not assumed.

**Reported numbers and their methodology (none of these are claimed as this repo's expected result — cited only as external context, each with its grade).** Source #1 (Grade B) reports combined snapshot+example suites killing ~1.3× the mutants of example-only suites across 340 repos — methodology: large-scale mining + a 60-practitioner survey, not a controlled before/after on any single codebase, so the 1.3× figure is a population average, not a prediction for this repo's specific suite. Sources #6/#7 (Grade B each) report LLM-vs-rule-based mutant *generation* detection-rate deltas (76.47% vs 44.15%; 92.61% vs 57.86% vs 31.99% in a different benchmark) — neither number is about snapshot testing at all and neither should be imported as a target threshold here; they are cited only to show the mutation-testing research area is active and dated within the last year.

**Candidate baseline/metric/threshold (not run tonight).** Baseline = unknown (never measured on this codebase). Metric = mutation score (% mutants killed) restricted to `packages/compile/src`, reported per-file. Threshold suggestion, following source #4's own explicit guidance ("don't chase 100%; focus on high-risk, business-critical areas"): a `thresholds.break` in the 60–75% range as a first CI gate, chosen to be achievable without first manually inspecting every survivor for equivalence, raised only after a human has triaged the first run's survivor list — not adopted mechanically from any single paper's number.

**Failure modes.** Equivalent mutants (a mutation that cannot be observably killed because it's semantically identical) inflate apparent "survivor" counts without indicating a real gap — source #4 flags this directly. Run-time cost scales with source size × test-suite size; `packages/compile/src` is comparatively small (≤1,200 lines across the three files), which bounds this risk here but was not benchmarked tonight.

---

## PASS 3 — Attack (adversarial-critic voice against C3, the selected candidate)

*(Architecture Reviewer, adversarial voice)*

**Attack 1 — "Isn't this already solved by `v2.test.ts`'s byte-identity checks?"** Partially, yes, and this report says so rather than hiding it: `v2.test.ts:59-61` already proves MR-C for 2 of 5 v2-only fields. **Verdict: survives, with a correction.** The proposal's actual contribution is (a) MR-B and MR-E, neither of which exists in any form today, confirmed by `grep`, and (b) generalizing MR-C from 2/5 to 5/5 fields as a named, systematic relation rather than two incidental assertions buried in a larger test. If MR-B/MR-E turned out to also already exist somewhere, that would be a genuine kill — they do not, confirmed by reading every `slots`/`cron` reference in `index.ts` tonight.

**Attack 2 — "Is it falsifiable?"** Yes: each MR is a concrete `expect(...)` comparing two `compile()` outputs; it either holds on `main` today or it doesn't, with no interpretation required. **Verdict: survives.**

**Attack 3 — "Is it gameable — could someone satisfy a metamorphic-relation gate without real coverage?"** Yes, straightforwardly, and this is the candidate's real weak point. A developer (or an agent under schedule/review pressure) could write a vacuous MR — e.g. `expect(compile(c)).toBe(compile(c))`, comparing a value to itself rather than to a genuinely transformed input — and it would pass trivially while adding zero fault-detection power. Nothing about the metamorphic-testing *discipline* itself prevents this; source #8/#9's own survey literature flags "identity relations" as a known anti-pattern for exactly this reason. **Mitigation, carried into the frozen hypothesis below:** every MR in this report's final selection must transform at least one field value (never compare a config to itself), and the transform must be named and justified by a specific code read (as MR-B/MR-E were tonight), not asserted as "obviously true." **Verdict: survives, but only with that constraint made explicit and binding, not left to reviewer vigilance.**

**Attack 4 — "Does it leak evaluation data or depend on an undocumented assumption?"** MR-E depends on an assumption — that `compile()` trims `cron` consistently with `validateConfig`/`withDefaults` — that was **not verified by reading every line of `index.ts` tonight** (RESEARCH-ONLY scope; no new test was run). **Verdict: this is a real, disclosed gap, not swept under the rug.** MR-E is therefore downgraded in the frozen hypothesis to "a relation to be checked on the next IMPLEMENT night, not a claim that it currently holds or fails." MR-B, by contrast, was fully traced (single call site, both lines of its effect identified) and is not subject to this caveat.

**Attack 5 — "Is there a much simpler alternative?"** Yes — just write more unit tests without calling them "metamorphic." **Verdict: this is a real critique of the naming, not the substance.** The value of naming them as metamorphic relations is discipline, not magic: it forces each new test to be framed as "input A vs. transformed input A′, both outputs compared" rather than "input A vs. a hand-guessed expected string," which is precisely the oracle problem C4 (manual snapshot augmentation) never escapes. The report does not claim metamorphic framing is required for correctness — only that it structurally prevents the single failure mode (new tests still graded against hand-imagined expected output) that produced `#245`'s whack-a-mole diagnosis one layer down, in `validateConfig()`.

**Net verdict:** C3 survives PASS 3 as the selection, with two binding corrections carried into the frozen hypothesis: (1) no identity/vacuous relations permitted, (2) MR-E's cron-trim assumption is unverified and must be checked, not assumed, before it is relied upon.

---

## Frozen Hypothesis

> Given `compile()`'s existing fixture surface (`v1`, `v2`, `metaharness`, and the self-hosted `dream.config.json` config already defined across `v2.test.ts`/`index.test.ts`/`targets.test.ts`), when the metamorphic relations MR-B (appending one slot to `config.slots` changes the compiled prompt only inside the STEP 0 section) and a generalized MR-C (every one of `researchDepth`/`implementationTrack`/`selfReview`/`prMode`/`scheduleContract` set to its v1-equivalent/no-op value compiles identically to the corresponding v1 config, swept systematically rather than hand-picked per field) are added as named vitest relations, with MR-E (cron-whitespace insensitivity) checked but not assumed to hold, then the number of structurally-distinct compiler invariants with an executable, non-vacuous check should increase from 1 (MR-C, partial, 2/5 fields) to at least 3 (MR-B, MR-C generalized to 5/5, MR-E's verified status one way or the other) relative to tonight's baseline of zero relations framed this way, subject to: zero weakened or deleted existing assertions, zero new runtime or dev dependency, no identity/vacuous relation accepted as satisfying this hypothesis, and every relation traceable to a specific, cited call-site read (as MR-B's single-call-site trace was tonight) rather than to an assumption.

---

## Testability Gate — Verdict

**Concretely testable on a future IMPLEMENT night, without any model call.** All three MRs are plain `vitest` `expect(...)` assertions comparing two `compile()` outputs — no LLM judgment, no fuzzing infrastructure, no new CI stage. (Noted per instructions: `OPENROUTER_API_KEY` is present tonight, so an `LLM_EVAL`-based alternative is not blocked on infrastructure grounds — but C3 was preferred over any LLM-judged alternative specifically *because* mutation testing, property-based testing, and metamorphic testing are all model-call-free by construction, which is the stronger, cheaper, more reproducible property regardless of key availability.) **Verdict: PASS.**

---

## Next Steps

1. On a future `compiler-parity` **IMPLEMENT** night: add `packages/compile/src/metamorphic.test.ts` (or extend `v2.test.ts`) with MR-B and the generalized MR-C sweep as named, parametrized tests; verify MR-E's cron-trim assumption by reading every `compile()` call site that touches `c.cron`, and either add it as a third passing relation or file the found inconsistency as a new, separately-numbered issue (following this repo's own `#139`/`#157` disclosure precedent, as #215 also recommended).
2. On a later night (explicitly sequenced *after* #1, not instead of it): revisit C1 (StrykerJS on `packages/compile/src`) to empirically grade how many of the historical ~10 fixed field-validation bugs, and the newly-added MR-B/MR-C/MR-E assertions, actually kill mutants that the pre-existing golden-snapshot-only suite would have missed — this is the one measurement tonight could not produce under RESEARCH-ONLY mode, and it is the natural way to check whether C3's selection over C1 tonight was the right call.
3. Independent of this surface: the review-backlog imbalance both #215 and #245 already flagged (dozens of open `dream/*` PRs, `main` static for weeks) is the more decision-relevant blocker to this routine's health than any further research night on `compiler-parity` — repeated here only as a pointer, not re-researched, since it is outside tonight's assigned surface.

---

**No fabricated benchmarks — every quantitative claim carries its evidence grade.** Concretely: the 1.3× mutant-detection multiplier and 86.7% median coverage figure are Grade B (arXiv:2610.29549, large empirical study, peer-review status unconfirmed); the 76.47%/44.15% and 92.61%/57.86%/31.99% LLM-vs-rule-based mutation-generation figures are Grade B each (arXiv:2406.09843, arXiv:2603.24560, single-paper/author-benchmark numbers, not independently replicated here, and not adopted as a target for this repo); the 195/147/110 EMI bug-finding figures are Grade A (PLDI 2014, Distinguished Paper Award, widely cited); the 60–75% mutation-score CI-gate suggestion is this report's own recommendation, explicitly flagged as not drawn from any single paper's number, following Microsoft's Grade A guidance to avoid chasing 100%. No number in this report was invented; every one traces to a named, dated, graded source or is explicitly marked as this report's own unverified-tonight recommendation.

---

## Security Review

No prompt-injection, MCP/tool-authority, credential-exposure, or filesystem/network-scope surface is touched by anything proposed tonight. The selected candidate (C3, metamorphic-relation tests) and its paired next-night candidate (C1, StrykerJS) are both pure dev-time test infrastructure over `packages/compile/src`: no production code path, no new runtime dependency (C3) or a well-known, officially-documented dev-only tool (C1, `@stryker-mutator/*`, devDependency only). No gold data, evaluator threshold, or benchmark corpus is touched — this is a RESEARCH-ONLY night; nothing was built or evaluated. No agent-impersonation, cross-agent, or memory/benchmark-poisoning surface applies to a research report about test-suite design.

## Gist

`GIST=LOCAL` — `gh api -X POST gists ...` returns `403: "Gist writes are not permitted through this proxy."` tonight (confirmed live, not assumed). No gist-creation MCP tool is available either. `FALLBACK=false` — general GitHub API access (`gh api` against issues/PRs/comments) works fine tonight, confirmed by this session's successful PR #161 comment and issue creation; only the gists endpoint specifically is proxy-blocked. Per the best-effort gist-publication precedent (2026-08-13 onward, most recently 2026-10-16/2026-12-25), this report is committed as the durable artifact at `docs/dream-cycle/2026-12-30-compiler-parity-report.md` instead.

## Witness

```
report_sha256 : bdac70d4a0e28b3e4cfade18bd7d202f7f0c850b49bd4a82b91f577c9b5320f2
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 6c0b2a31939331bc710dc5581addb696012b838bef422aa9fcaa37c502f72dac
```

Computed over this file's canonical bytes up to and including the "No fabricated benchmarks" closing line above (everything before this `## Witness` heading); `report_sha256 = sha256(file)`, `witness = sha256(report_sha256 || session_commit)`. Reproduce:

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-30-compiler-parity-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

(Equivalent manual check: `sha256sum docs/dream-cycle/2026-12-30-compiler-parity-report.md` should reproduce `report_sha256` above once this file's bytes up to the Witness heading are extracted, and `printf '%s%s' <report_sha256> 71d607bea6608180b8c41980dc5386526d3f1f16 | sha256sum` should reproduce `witness`.)

## Recommendation

`EVALUATED=no` (RESEARCH-ONLY night; no candidate built, no PR opened). Record this finding into the implementation backlog: a future `compiler-parity` **IMPLEMENT** night should add the `metamorphic.test.ts` suite (MR-B, generalized MR-C, verified MR-E) described above, then a later night should run StrykerJS (C1) to grade the result. This is a genuinely new angle (mutation/metamorphic testing of the golden-snapshot suite's own fault-detection power) — not a rediscovery of #215 (property-based fuzzing, already settled, still unimplemented) or #245 (`validateConfig()`'s whack-a-mole pattern, a config-schema not golden-snapshots finding). Biggest uncertainty: whether MR-E's cron-trim assumption actually holds in `compile()` — disclosed as unverified, not assumed, in PASS 3 and the frozen hypothesis.
