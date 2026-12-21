# Ledger-Signals SOTA Report — 2026-12-21

## TL;DR
`learningSignals()`'s `zeroMergeStreak` detector — the signal STEP 1.1 reads to
decide "bias to a tiny, easily-reviewable candidate" — silently inverts when
the trailing window contains **zero PR-bearing rows at all**, rather than at
least one unmerged PR. Live repro on the actual library code: 14 consecutive
`PR: NONE` rows (a run of RESEARCH-ONLY nights) report `zeroMergeStreak:
false` ("no streak detected"), while 13 identical `PR: NONE` rows plus **one**
unmerged PR report `zeroMergeStreak: true`. A worse outcome (nothing even
proposed) reads as *less* alarming than a better one (something was at least
attempted). This is not a theoretical edge case: the last two real nights on
this exact ledger (2026-12-20 and tonight, 2026-12-21) are both
MODE=RESEARCH-ONLY and both emit `PR: NONE` rows into the live 14-row window,
so the condition is actively accumulating toward triggering for real, not a
synthetic scenario.

Not implemented tonight: the review backlog is full (23 open `dream/*` PRs,
none CONSOLIDATE-eligible — see Mode Selection below), so STEPS 5–9
(candidate/baseline/evaluation) are out of scope per STEP 1.5's
MODE=RESEARCH-ONLY. This report freezes the finding and hypothesis and files
it to the implementation backlog.

## Mode Selection (STEP 1.5)
`MODE=RESEARCH-ONLY`. Measured live via `gh api` (porcelain `gh pr`/`gh issue`
refused in this environment — GraphQL-backed, confirmed 401/unreachable;
used paginated `gh api repos/.../pulls` REST instead, consistent with issue
#232's prior finding that `gh pr list` depends on GraphQL this sandbox cannot
reach):

- Open `dream/*` PRs: **23** (≥ `implementationTrack.reviewBacklogLimit`, well
  over 6).
- Eligibility check (still draft ∧ ACCEPT in own Evaluation Receipt ∧ not
  `routine-self-review` ∧ no `dream-consolidate` marker for today's exact
  default-branch SHA): 8 are `routine-self-review` (excluded by rule); 2
  (#98/#101) are legacy multi-repo "portfolio" branches, not single-surface
  candidates in the sense this mode means (consistent with prior nights'
  treatment, e.g. PR #161's 2026-10-30 consolidation comment); of the
  remaining drafts, **#161** and **#189** both already carry a
  `<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->`
  marker — and `main` has been static at exactly that SHA since 2026-11-06
  (PR #209), so that marker already covers tonight. **Zero eligible PRs.**
- pipelineMergeRate (hand-computed via `gh api`, CLI's own `ledger outcomes`
  needs explicit live PR lists which amounts to the same manual tally): 42
  merged + 8 closed-unmerged + 23 open = 73 total candidate PRs tracked,
  merged/(merged+closed+open) = 42/73 ≈ **0.575**. This directly contradicts
  the ledger-signals tool's own worst-case default (`zeroMergeStreak: true`
  with no `--merged` supplied) — a known, repeatedly-flagged false-negative
  pattern in this ledger's own history (e.g. 2026-09-20, 2026-10-11,
  2026-10-12 rows).
- `ledger backlog`: empty (no IMPLEMENT-mode candidate pending), confirming
  rule order correctly lands on RESEARCH-ONLY rather than IMPLEMENT.

Per STEP 1.5 rule 2: run STEPS 2–4 and 15–18 only; open no PR; record
`evaluated=no` so the finding enters the implementation backlog.

## What's new
Prior ledger-signals nights hardened `duplicateDirections` (dedup by
`(directionKey, date)`, PR #167), `distinctDatesInWindow`/`isValidCalendarDate`
(PR #129), and `reviewBacklogSize` (PR #109) — all real fixes to *other*
fields of the same `LearningSignals` object. None touched `zeroMergeStreak`'s
own boundary condition. Issue #232/PR #233 (2026-12-10, routine-self-review)
fixed a *different*, adjacent problem: the compiled prompt text never told a
session *how* to source `--merged` for the CLI call in the first place
(silently defaulting to the worst-case `true`). Tonight's finding is downstream
of that fix: it assumes `--merged` **is** correctly supplied with live ground
truth (as #233 now instructs), and shows the library's own boolean logic is
still wrong on exactly the input shape that is becoming common right now — a
run of RESEARCH-ONLY nights.

## Pass 1 — Discover (external SOTA)
Delegated to a research subagent; full source list, grades, and dates in
"Sources" below. Key findings:

- **Censored/delayed-reward bandits** are the closest formal analogue to a
  log where "hasn't landed yet" correlates with "will not land": Vernade,
  Carpentier & Valko, *Contextual Bandits under Delayed and Censored
  Feedback*, arXiv:1807.02089 (2018, Grade A); within the last year, two
  further advances — *Variance-Adaptive UCB with Kaplan–Meier Survival
  Estimation*, arXiv:2611.24988 (Nov 2026, Grade A) and *Delay Complexity
  Dimension: Learning with Delayed and Censored Labels*, arXiv:2610.18935
  (Oct 2026, Grade A) — now give off-the-shelf estimators for exactly "how
  long before a non-outcome counts as a loss."
- **Zero-data-point streak/ratio detectors**, directly on point: the SRE
  error-budget / burn-rate literature (Google SRE Workbook ch. 5, "Alerting
  on SLOs"; Google Cloud's burn-rate docs — both Grade A) explicitly treats a
  ratio over zero qualifying events as **undefined**, not as the ratio's
  identity element, and requires a minimum sample count before the signal is
  considered defined at all — the same 0/0-as-zero mistake `zeroMergeStreak`
  makes on an all-`PR:NONE` window.
- **Structural verification of hand-written tabular formats**: round-trip
  property testing (`parse(serialize(x)) == x`) is the standard technique
  (UPenn PL Club, Dec 2023, Grade B); the closest named injection class for a
  hand-edited delimited format is CSV/formula injection (OWASP, Grade A;
  USENIX WOOT 2025, peer-reviewed, Grade A) — relevant to the SCAN=`verify`
  surface below, no equivalent "markdown table injection" term exists in the
  literature (explicitly not fabricated).
- **Witness/attestation**: in-toto Attestation Framework and SLSA v1.2 (both
  Grade A, official specs) remain the governing shape; Sigstore's Rekor v2 GA
  (tile-backed transparency log) and a live verification-bypass,
  CVE-2026-22703 (Cosign accepting any Rekor response without the intended
  cryptographic comparison) are the concrete within-window developments —
  relevant to SCAN=`witness` below as a reminder that a witness/verify
  *implementation* bug (not just a design gap) is a realistic failure mode in
  this exact code class.

### SOTA delta
Within the last ~6 months the delay/censored-bandit line moved from general
bounds to complexity-theoretic characterizations and survival-style
estimators (Oct–Nov 2026); coding-agent memory work moved from static replay
to explicit archived-trajectory exploit/explore branching (SWE-Replay, Jan
2026) and outcome-grounded memory evaluation that penalizes plausible-looking
but ineffective memory (arXiv:2606.05646, Jun 2026) — a direct caution against
candidates #2/#4 below without held-out evidence they change behavior, not
just plausibility.

## Competitors (evidence grade)
- **Sakana AI Scientist** (B, vendor + independent eval arXiv:2502.14297):
  within-run experiment journal only; no cross-run persistent ledger or
  censored-outcome handling found. No cryptographic evidence layer — the
  independent evaluation reports ~42% of experiments fail from coding errors
  or misleading results with nothing catching this.
- **OpenHands** (A, official repo): no built-in durable cross-run ledger; the
  learning-from-history work lives in third-party papers built on its traces
  (IBM trajectory-informed memory, arXiv:2603.10600; AdaPRA, arXiv:2610.33245
  — both Grade A). Neither carries a signed/witnessed evidence artifact.
- **DSPy/GEPA** (A, official repo + arXiv:2507.19457, ICLR 2026 oral):
  explicitly learns across iterations via reflective trajectory sampling and
  a Pareto frontier — the closest published analogue in spirit to
  `learningSignals()`, but it optimizes prompts/weights, not "which research
  direction to pick next," and keeps no censored/delayed-outcome correction.
  No cryptographic attestation of its own evaluation claims.
- **SWE-agent** (A, official repo): no cross-run learning in the base agent;
  its trajectory corpus seeds SWE-Replay (arXiv:2601.22129) and SWE-Exp
  (arXiv:2507.23361), which explicitly branch "fresh" vs. "resume from a
  prior (including failed) trajectory" — SWE-Exp in particular distills a
  persistent experience bank from failures specifically to avoid redundant
  exploration, the closest external analogue to `duplicateDirections` +
  `zeroMergeStreak` combined. No witness/attestation layer.
- **AutoGPT lineage** (C, no 2026 source confirms a documented mechanism):
  open gap, not solved-but-unpublished — the project's resources visibly
  moved to hosted workflow tooling rather than agentic self-improvement;
  reported as "not found" rather than asserted as absent from silence.
- **Extra comparator — attestation stack (in-toto/SLSA/Sigstore)** (A,
  official specs): solves witness/verify-adjacent problems (provenance
  freshness, transparency logs) completely outside the agentic-learning
  space. No comparator in this set fuses a durable, bias-aware
  historical-outcome signal *with* a cryptographic witness layer — this
  repo's `ledger-signals` + `witness` packages sit in that unfused gap, which
  is a repo-specific design position, not one with a drop-in external
  precedent.

## Candidates (score 1–5: fit / novelty / testability / measurability / production-value / reviewability)
1. **Vacuous-truth-safe streak detectors** (ledger-signals) — 5/2/5/5/5/5.
   Require a minimum qualifying-row count before `zeroMergeStreak` is
   considered defined; an empty-qualifying-window case reports an explicit
   state distinct from both `true` and the current silent `false`, per the
   SRE burn-rate "0/0 is undefined, not zero" precedent. **Selected.**
2. Censored-reward correction (ledger-signals) — 4/4/3/3/4/3. Treat an
   in-flight/pending PR as censored rather than a loss using a survival-style
   expected-time-to-merge threshold (Vernade et al. / Tang et al.). Deeper,
   externally-grounded, but changes the semantics of an already-shipped
   field more invasively — next-priority follow-up, not tonight's pick.
3. Semantic-similarity `duplicateDirections` (ledger-signals) — 4/3/4/3/3/4.
   Replace exact-first-6-words matching with embedding/TF-IDF similarity
   (self-admitted-technical-debt mining precedent, arXiv:2003.09418).
   Internal-only incremental improvement; no clear production-value edge over
   the already-shipped exact-match dedup.
4. Witness-age-weighted `reviewBacklogSize` (witness) — 4/4/3/3/3/3. Weight
   backlog items by witness-triple age (SLSA/in-toto provenance-freshness
   convention) rather than raw count. Plausible but the recent memory-utility
   literature (arXiv:2606.05646) warns against adding signal weight without
   held-out evidence it changes a decision — not selected without that
   evidence.
5. Round-trip/injection-safe ledger write path (verify) — 5/3/5/4/4/5.
   Property-test `parse(serialize(x)) == x` plus CSV/formula-injection-style
   field escaping (`=`/`+`/`-`/`@`/TAB/CR) before any ledger write (OWASP +
   USENIX WOOT 2025 precedent). Strong, but overlaps PR #145's already-open,
   unmerged `escapeCell`/`splitRow` pipe-escaping fix on the identical file —
   left to that PR rather than duplicated.

Two external-sourced candidates (#1 partially, #2 fully) outscored or
matched the strongest purely-internal option (#5, which itself traces to an
external injection-class precedent); #1 is selected over #2 specifically
because it is the only candidate at ≥5 on testability, measurability, *and*
reviewability simultaneously, and because it is the narrowest fix that
doesn't touch an already-shipped field's existing, tested behavior for either
of its two currently-covered cases (PR-exists-unmerged → `true`;
PR-exists-merged → `false`).

## PASS 3 — Attack (adversarial, on Candidate #1)
- *Already solved here?* No — `index.test.ts` has exactly two `zeroMergeStreak`
  tests (PR-exists-unmerged, PR-exists-merged); neither constructs an
  all-`PR:NONE` window. Confirmed by reading the full test file.
- *Falsifiable?* Yes — live repro script constructs both scenarios against
  the real built library and shows the inversion (see Evaluation Receipt).
- *Gameable / does it leak evaluation data?* No evaluator or benchmark
  corpus is touched; this is a pure library-logic question with no
  model-call surface (`LLM_EVAL` status irrelevant to this finding either
  way).
- *Simpler alternative?* Dropping the `prsInWindow.length > 0` guard entirely
  (always compute `!merged || prsInWindow.every(...)`) would flip the result
  to `true` for an empty window, but that reintroduces the *other* mistake
  the SOTA note warns about — treating "undefined" as the ratio's identity
  element (here, vacuous-true) with no way for a caller to tell "confirmed
  zero merges among N real attempts" apart from "zero attempts, so trivially
  also zero merges." An explicit third state (or a documented, intentional
  choice of which vacuous value to return, with a dedicated test) is the
  more defensible fix — left for the IMPLEMENT night since STEPS 5–9 are
  out of scope tonight.
- *Survives scale/adversarial input?* The condition is deterministic and pure
  (no external state); the only adversarial surface would be a crafted
  `pr` cell designed to make `prNumber()` misparse — out of scope for this
  specific boolean-logic finding, already covered by PR #145's open
  escaping fix on a different function in the same file.
- Candidate survives the attack: real, unfixed, narrowly scoped, no simpler
  fix available without introducing a different known failure mode.

## Frozen Hypothesis
Given the trailing `window` (default 14) of `docs/dream-cycle/LEDGER.md` rows
contains **zero rows with a parseable PR number** (e.g., a run of
MODE=RESEARCH-ONLY nights emitting `PR: NONE`, as the real ledger now has for
2026-12-20 and 2026-12-21), when `learningSignals()` computes `zeroMergeStreak`
with live, ground-truth `mergedPrNumbers` supplied (per issue #232/PR #233's
fix), then the detector should report an outcome consistent with "no PR in
this window is known-merged" — most plausibly `true`, or an explicit
insufficient-data state — rather than its current silent `false`, which is
the exact inverse of the signal's documented purpose, subject to: the fix
must not change either of the two already-tested cases (a window containing
an unmerged PR → `true`; a window containing a merged PR → `false`).

## Benchmarks / Evaluation Receipt
`EVALUATED=no` tonight — MODE=RESEARCH-ONLY (review backlog full, zero
CONSOLIDATE-eligible PRs; STEPS 5–9 explicitly out of scope per STEP 1.5
rule 2). The finding itself is backed by a live repro against the real,
built library (not inferred from reading source):

```
Scenario A (14 nights, zero PRs proposed at all):
  zeroMergeStreak = false   (expected: should surely be true -- nothing has merged in 14 nights)
Scenario B (13 research-only + 1 unmerged PR):
  zeroMergeStreak = true    (correctly true: 1 PR in window, unmerged)
```

`npm test` on the unmodified checkout: 908 vitest passed + 2 skipped (910),
197/197 governance, 0 failures — confirms tonight's checkout itself is
healthy; no candidate diff was written, so there is nothing to regress.
`node packages/cli/dist/bin.js ledger verify --path docs/dream-cycle/LEDGER.md --since-row 38 --legacy-digest 23b02bfa98b56b374fadfb1b05df25e589dcdeab26143ae6183083d21779426a`:
OK, 58 rows (pre-append).

## Darwin Results
`DARWIN=not-applicable` — RESEARCH-ONLY mode skips STEPS 5–14; no candidate
diff exists for bounded Darwin to operate on.

## Reward-Hack Check
No candidate was written, so there is no benchmark, gold answer, threshold,
or evaluator file to weaken, cherry-pick, or exploit. The one claim this
report makes beyond the library's own source is the live repro above, run
against the unmodified, freshly-built `packages/ledger/dist/index.js` — not
inferred from reading `index.ts`.

## Security Review
Read-only research night: no new tool, credential, network, or filesystem
surface. All GitHub access was read-only `gh api` REST (porcelain `gh
pr`/`gh issue` refused/unreachable in this environment, consistent with
issue #232's prior finding); no write beyond the planned `dream/2026-12-21-ledger`
branch push and this report commit.

## Scan Findings

**`witness`**: `packages/witness/src/report-witness.ts` (the exact
`stampReport`/`verifyReport` machinery used below) is the subject of
already-open, unmerged PR #189 ("witness verify-report false-positives on a
legitimate historical report," draft, carries a `dream-consolidate` marker
for tonight's exact SHA already — see Mode Selection). No second,
independent witness finding tonight; re-reading `splitAtWitnessSection`/
`stampReport` in full found no additional defect beyond #189's own scope.
Externally: CVE-2026-22703 (Cosign/Rekor accepting any response without the
intended comparison) is a useful cautionary precedent for this package's own
future self-review — not an in-repo finding tonight.

**`verify`**: `ledger verify --since-row/--legacy-digest` (CI-gated in
`.github/workflows/ci.yml:61`) reconfirmed green on the current ledger (58
rows, OK). `escapeCell`/`splitRow`'s pipe-escaping asymmetry remains
correctly flagged and owned by already-open PR #145 (draft:false, ready for
review, unmerged) — not duplicated. `blockedEvalStreak`'s own
"majority-of-window" doc-comment mismatch remains owned by already-open PR
#154 — not duplicated.

## Gist
Attempting `gh api -X POST gists --public`; environment proxy policy is
expected to block gist writes (same 403 seen by issues #225/#232's own
2026-12 nights.) See Witness/Issue sections below for the actual outcome and
`GIST=LOCAL` fallback if so.

## Witness

```
report_sha256 : 8219761f947f239a3df1e64c3fd239a9f3729adb98f25f4e2f54d8e944d9c563
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 7b86ff5fdb67d21bbbfa5021f04ef0cbf7308d61e1995610887de05d848ec9ed
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report <committed-report-file>
```

## Recommendation
1. **Next IMPLEMENT night on `ledger-signals`**: fix `zeroMergeStreak`'s
   empty-qualifying-window case per Candidate #1, with an explicit new test
   asserting the chosen semantics (vacuous-`true` vs. an insufficient-data
   sentinel) — do not silently flip to `true` without a documented, tested
   decision on which empty-window value callers should rely on, per the
   SOTA attack-pass note above.
2. **Do not duplicate #145 (verify/escapeCell) or #189 (witness
   verify-report)** — both remain open, unreviewed, and already own their
   respective scopes; re-confirmed by full re-read tonight.
3. **Structural**: this is the third consecutive RESEARCH-ONLY night pattern
   building in this exact 14-row window (2026-12-20, 2026-12-21, and likely
   more to come while 23 PRs sit unreviewed) — the `zeroMergeStreak`
   empty-window bug is not a hypothetical; the real ledger is on a direct
   path to actually exercising it within the next few nights. A human
   reviewing even a handful of the 23 open drafts (starting with the two
   non-draft, ready-for-review PRs #180/#182, which need no further session
   work) would relieve the backlog pressure that is both masking this signal
   and preventing any MODE other than RESEARCH-ONLY/CONSOLIDATE from running.

## Sources (A = reproducible/official primary source, B = vendor claim cross-checked, C = single-source)
1. Vernade, Carpentier, Valko — "Contextual Bandits under Delayed and Censored Feedback" — arXiv:1807.02089 (2018) — A
2. Tang, Wang, Zheng — reward-dependent-delay censored-UCB — PMLR v238, AISTATS 2024 — A
3. "Variance-Adaptive UCB for MAB with Kaplan–Meier Survival Estimation" — arXiv:2611.24988 (Nov 2026) — A
4. "Delay Complexity Dimension: Learning with Delayed and Censored Labels" — arXiv:2610.18935 (Oct 2026) — A
5. Xavier et al. — "Beyond the Code: Mining Self-Admitted Technical Debt in Issue Tracker Systems" — arXiv:2003.09418 (MSR 2020) — A
6. "SWE-Replay" — arXiv:2601.22129 (Jan 2026) — A
7. "Self-Designed Evaluators and Warm Memory for Long-Horizon Agents" — arXiv:2609.33717 (Sep 2026) — A
8. "Memory utility measured by downstream outcomes" (OpenHands-based) — arXiv:2606.05646 (Jun 2026) — A
9. IBM Research — trajectory-informed memory framework — arXiv:2603.10600 (Mar 2026) — A
10. "AdaPRA: Process Reward Agents with Adaptive Rubrics for Data Science" — arXiv:2610.33245 (Oct 2026) — A
11. "GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning" — arXiv:2507.19457, ICLR 2026 oral — A
12. "SWE-Exp: Experience-Driven Software Issue Resolution" — arXiv:2507.23361 (Jul 2025) — A
13. in-toto Attestation Framework spec — github.com/in-toto/attestation — A
14. SLSA v1.2 — slsa.dev (Nov 24, 2025) — A
15. Sigstore — "Rekor v2 GA" — blog.sigstore.dev/rekor-v2-ga — A
16. CVE-2026-22703 (Cosign/Rekor verification bypass) — official CVE record — A
17. Trail of Bits — "Catching malicious package releases using a transparency log" (Dec 2025) — B
18. OWASP — "CSV Injection" — owasp.org/www-community/attacks/CSV_Injection — A
19. USENIX WOOT 2025 — "Comma Separated Vulnerabilities: Detecting Formula Injection in the Wild" — A
20. UPenn PL Club — "Exploring Round-trip Properties in Property-based Testing" (Dec 2023) — B
21. reproducible-builds.org — official definition page — A
22. Google Cloud — "Alerting on budget burn rate" docs — A
23. Google SRE Workbook, Ch. 5 "Alerting on SLOs" — sre.google/workbook — A

Sources #3/#4/#6/#7/#8/#10 are dated within the strict Dec 2025–Dec 2026
window (6, above the ≥3 floor). #14/#15/#17 sit at the edge of that window
(Oct–Nov 2025) — flagged rather than stretched. "Markdown table injection" as
a named class could not be verified in the literature; only the established
CSV/formula-injection class (#18/#19) is cited, applied here by analogy, not
asserted as an existing named CVE category for markdown tables.
