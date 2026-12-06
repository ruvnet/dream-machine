# Ledger-Signals SOTA Report — 2026

## TL;DR
`implementationBacklog()` (`packages/ledger/src/index.ts`) classifies an
unmerged finding into exactly one of three reasons —
`accept-closed-unmerged`, `evaluation-blocked`, `not-evaluated` — before
it is allowed to re-enter the backlog that IMPLEMENT-mode nights draw from.
There is no fourth branch for a row with `verdict: 'INCONCLUSIVE'` and
`evaluated: 'yes'` (a real evaluator ran, the experiment genuinely could
not distinguish candidate from baseline — not a credentials/infra block)
whose PR later closes unmerged. That exact `{verdict, evaluated, fate}`
triple falls through all three `if`/`else if` branches, `reason` stays
`null`, and the row is silently dropped — indistinguishable in the
backlog's output from a REJECT. The repo's own GLOBAL INVARIANTS say the
two are not the same thing ("A rejected hypothesis with a clean
measurement is a successful night"; INCONCLUSIVE ≠ REJECT). Zero existing
unit tests exercise this triple; every INCONCLUSIVE fixture row in
`outcomes.test.ts` sets `evaluated` to `'blocked'` or `'no'`, never `'yes'`.
Not yet reachable on the real, committed ledger (its single historical
INCONCLUSIVE row carries a grandfathered, invalid `evaluated: 'partial'`
value and is silently dropped for an unrelated, already-correct reason),
but reachable by any future night's ledger row — including, in principle,
tonight's own slot under a different outcome.

## What's new
Six prior `ledger-signals` reports (2026-08-26 through 2026-10-11) and the
2026-12-01 report (`docs/dream-cycle/2026-12-01-ledger-signals-report.md`,
on branch `dream/2026-12-01-ledger` — RESEARCH-ONLY, main has not advanced
past `71d607b` since then) covered `duplicateDirections` row/night
conflation (fixed, PR #167), `zeroMergeStreak` wiring (fixed, PR #109),
`blockedEvalStreak`'s own doc-comment mismatch (open, issue #153/PR #154 —
not duplicated here), `splitRow`'s pipe-escaping (open, issue #144/PR #145
— not duplicated here), and the SCHEDULE CONTRACT Receipts rule's missing
structural enforcement (open, issue #222 — different module entirely,
`packages/compile`, not `packages/ledger`). None of the seven prior reports
on this surface examined `implementationBacklog()`'s reason-classification
completeness; `outcomeMetrics()` (the other STEP 1.1-adjacent function)
received scrutiny in the 2026-09-11/2026-10-11 reports, but its sibling
function in the same file did not. This is the first report to audit that
function's branch coverage against its own test suite.

## Competitors (evidence grade)
- **Darwin Gödel Machine** (A — arXiv:2505.22954, ICLR 2026 poster): keeps
  an open-ended **archive of every generated agent variant**, including
  underperforming ones, and samples parents from the whole archive rather
  than always building on the newest/best. The paper's own ablation
  (hill-climbing: always mutate the most recent agent, no archive) scored
  23.0% on SWE-bench vs. 50.0% with the full archive — the authors
  attribute the gap to getting stuck in local optima. Directly relevant:
  this repo's `implementationBacklog` is exactly such an archive, and a
  finding that silently vanishes is archive data loss, not archive
  curation.
- **Huxley-Gödel Machine** (A — arXiv:2510.21614): the stated open problem
  is deciding which self-modifications to *keep*, not just which to try;
  a provably-correct Gödel-machine-style acceptance rule is impractical,
  so the field leans on empirical benchmark deltas instead. No explicit
  "inconclusive" bucket in either DGM or HGM — they are binary
  (kept-in-archive vs. discarded-at-generation), which is actually a
  weaker taxonomy than this repo's three-verdict design; the bug is in
  this repo's *implementation* of its own stronger design, not a gap
  relative to the competitor.
- **Kohavi, Tang & Xu-lineage online-experimentation practice** (A — peer
  reviewed, "KohaviEtAlMarch2026", published March 2026, via Columbia
  Statistics' public mirror of published research): documents a concrete
  re-run pattern for inconclusive A/B results — on non-significant
  outcomes, lower the target minimum-detectable-effect and re-run, rather
  than filing the idea as dead. Directly on point: the SRE/experimentation
  literature treats "inconclusive" as "needs a better-powered re-run," not
  as "same as failed." This repo's `implementationBacklog` is the exact
  mechanism that would let a future night pick such a finding back up —
  except it currently can't see it.
- **CI flaky-test quarantine practice (GitLab, CloudBees, 2026 landscape)**
  (A for GitLab's own published handbook process; B for CloudBees' vendor
  docs; C for the Harness.io 2026 blog's cited "9.8–16.3% of failed CI
  runs are flaky" IEEE TSE statistic, not independently re-verified here):
  a quarantined test keeps running and keeps being measured — it is
  explicitly *not* discarded, dequarantine is automatic and re-checked
  daily (CloudBees), and GitLab's handbook requires a named owner and a
  monitoring window before a test is allowed to leave quarantine. The
  shared principle across all three A/B-testing and CI sources: an
  ambiguous/non-conclusive result is kept visible and re-checked, never
  silently discarded. `implementationBacklog` currently does the opposite
  for one specific triple.
- **EvoCodeBench / DEI (quality-diversity evolutionary search)** (A —
  arXiv:2602.10171, Feb 2026; arXiv:2605.27130, May 2026): quality-diversity
  archives (MAP-Elites lineage) default to discarding a candidate that
  doesn't beat its cell's incumbent — the opposite retention policy from
  DGM — but DEI's 2026 critique notes that evaluating solution quality with
  a single noisy episode before insertion can keep a misleadingly-good
  solution or discard a genuinely-good one on bad luck, i.e., the *same
  class* of silent-loss risk this report found, in a different archive
  design. No single consensus answer across the field on "always keep" vs.
  "only keep if better"; this repo already chose "always keep unless
  resolved" for its own ledger backlog (ACCEPT-closed-unmerged and
  blocked/not-evaluated findings are retained) — the bug is an accidental,
  undocumented exception to that chosen policy, not a deliberate
  discard-by-design.

## Candidates (scored fit / novelty / testability / measurability /
production-value / reviewability, 1–5 each)

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Total | External import? |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **[selected]** Add a 4th `implementationBacklog` reason for `{INCONCLUSIVE, evaluated:'yes', fate:CLOSED}` | 5 | 3 | 5 | 5 | 4 | 5 | 27 | No — internal defect |
| 2 | Replace IMPLEMENT-mode's strict oldest-first backlog pick with DGM-style archive-wide sampling | 4 | 4 | 3 | 2 | 3 | 3 | 19 | Yes — DGM/HGM |
| 3 | Quarantine-style trailing-window smoothing for `zeroMergeStreak`/`blockedEvalStreak` | 4 | 3 | 3 | 3 | 3 | 4 | 20 | Yes — GitLab/CloudBees flaky quarantine *(disqualified: same surface as open issue #153/PR #154, not re-proposed)* |
| 4 | Add a Kohavi-style "signal trust guardrail": flag `learningSignals`/`outcomeMetrics` output itself as untrustworthy when `openCandidateCount` and parsed ledger rows disagree beyond a bound | 4 | 4 | 4 | 3 | 3 | 4 | 22 | Yes — Kohavi SRM-guardrail pattern |
| 5 | Auto-resurface `evaluated:'no'` findings after N idle nights (CloudBees daily-recheck analog) | 3 | 2 | 3 | 3 | 2 | 3 | 16 | Yes — CloudBees quarantine recheck |

Candidate 1 scores highest and is internal-only; per protocol, here is why
each external candidate lost:
- **#2 (DGM archive sampling)**: real, well-evidenced external technique,
  but changing *selection order* inside an archive that currently loses
  data silently is premature — you cannot meaningfully reorder an archive
  whose completeness itself hasn't been verified. Also low measurability
  tonight: proving a sampling-order change helps would need many
  IMPLEMENT-mode nights of outcome data this repo doesn't have yet
  (`ledger backlog` is non-empty only when open PRs < 6; it has been ≥ 6
  for weeks).
- **#3 (flaky-style window smoothing)**: same surface as open, unreviewed
  issue #153 / PR #154 (`blockedEvalStreak` majority-of-window). Picking it
  again would duplicate in-flight work the review queue already owns;
  disqualified by the compiled routine's own "do not rediscover a
  direction already claimed" rule, not by merit.
- **#4 (Kohavi-style trust guardrail)**: second-highest score and a
  legitimate external import, but it adds a *new* signal rather than
  fixing a proven data-loss defect in an *existing* one — lower
  production-value tonight because nothing currently consumes a
  not-yet-existing guardrail, whereas #1 fixes a function three other
  commands (`ledger backlog`, the IMPLEMENT-mode selection step, and the
  periodic self-review's cluster-by-cause step) already call.
- **#5 (auto-resurface)**: weakest practical fit — `ledger backlog`
  already treats every `evaluated:'no'`/`'blocked'` row as backlog-eligible
  indefinitely (no expiry), so "resurface after N nights" solves a problem
  (staleness blindness) this repo doesn't currently have; the real gap is
  the opposite one (#1: some rows never even make it into the backlog).

## PASS 2 — DEEPEN (top two: #1 and #4)

**#1 — backlog reason-classification gap.**
```ts
// current (packages/ledger/src/index.ts, implementationBacklog):
let reason: BacklogItem['reason'] | null = null;
if (r.verdict === 'ACCEPT' && fate === 'CLOSED') reason = 'accept-closed-unmerged';
else if (r.evaluated === 'blocked') reason = 'evaluation-blocked';
else if (r.evaluated === 'no') reason = 'not-evaluated';
if (!reason) continue;
```
Algorithm: O(rows) single pass, no external I/O, pure function — same
complexity class before and after a fix (adding one more `else if`
branch does not change the asymptotic cost). Failure mode without a fix:
silent false negative — the finding simply never appears in `backlog`'s
return value, with no warning, no error, no log line. No reported numbers
to extract (this is a correctness/coverage claim about a pure function,
not a performance claim). Production constraint: must not change the
output for any of the 5 existing `outcomes.test.ts` `implementationBacklog`
cases (lines 78–125), each of which covers one of the three existing
reasons plus the dedupe/implemented-skip/in-flight-skip paths — a fix must
be strictly additive.

**#4 — Kohavi-style trust guardrail.**
Algorithm sketch: given `openCandidateCount` (live `gh` count) and the
ledger's own parsed row count of currently-"open" PR references, compute
their disagreement; if it exceeds a bound (e.g., live count is 0 while the
ledger still lists ≥3 open-looking rows, or vice versa), surface a new
boolean (`signalsUntrustworthy` or similar) alongside the rest of
`LearningSignals`/`OutcomeMetrics` rather than emitting the rest of the
signals without comment. Reported external numbers: Kohavi-lineage SRM
guardrails are reported to catch instrumentation bugs invisible to the
primary metric itself — the mechanism (a secondary structural check gating
trust in the primary measurement) transfers directly; no numeric threshold
transfers (SRM's chi-squared cutoff is specific to randomization-unit
counts, not applicable here). Failure mode without it: exactly what
tonight's own STEP 1 ledger check surfaced — `ledgerStale=true,
daysSinceLastRow=39` while 21 PRs full of real, live, un-reflected work sit
open; the dashboard's raw booleans don't flag that mismatch as a
trust problem, a human has to know the `#61/#62` blind spot by heart.

## PASS 3 — ATTACK (independent critique of candidate #1)

- **Already solved here?** No — live search confirms no open or closed
  issue/PR mentions `implementationBacklog`, "accept-closed-unmerged", or
  an INCONCLUSIVE/closed-unmerged reason gap (`gh api search/issues`, run
  live tonight, zero matches). Confirmed absent from all 7 prior
  `ledger-signals` reports by grep.
- **Falsifiable?** Yes — reproduced live tonight on `main`
  (`71d607b`, `packages/ledger/src/index.ts`): constructing a single
  `LedgerRow` with `verdict:'INCONCLUSIVE', evaluated:'yes', pr:'#999'` and
  a fate map `{'999':'CLOSED'}`, then calling `implementationBacklog`,
  returns `[]` — the row vanishes. The identical row with `verdict:'ACCEPT'`
  instead returns one item with `reason:'accept-closed-unmerged'`. This is
  a deterministic, reproducible difference in observable output for two
  inputs that differ only in `verdict`, not a hypothetical.
- **Gameable?** No surface to game — pure function over already-parsed,
  already-committed data; no threshold, no cache, no credential, no
  network call.
- **Leaks evaluation data?** No evaluation ran tonight (`MODE=RESEARCH-ONLY`
  skips STEPs 5–14 by design); nothing to leak.
- **Simpler alternative?** Considered and rejected: "leave it as designed —
  INCONCLUSIVE-closed-unmerged *should* drop like REJECT, since neither
  produced a mergeable win." Rejected because it contradicts this repo's
  own written GLOBAL INVARIANTS verbatim ("REJECT = a mandatory criterion
  failed. INCONCLUSIVE = the experiment could not distinguish candidate
  from baseline... A rejected hypothesis with a clean measurement is a
  successful night" — the text explicitly distinguishes a *negative*
  result from an *undetermined* one, and only the implementation's branch
  logic, not the stated design, erases that distinction).
- **Survives scale and adversarial input?** Yes — the fix is additive to a
  pure, total function over a bounded enum (`Verdict` × `Evaluated` ×
  `PrFate | undefined` has exactly 3×3×5 = 45 combinations); every existing
  combination keeps its current reason, and the one new branch covers
  exactly one previously-`null` combination. No adversarial input surface
  (ledger rows are the agent's own committed output, not external/untrusted
  input at this boundary — `verifyLedger` is the layer that gates untrusted
  shape, upstream of this function).
- **Survivor: yes.**

## Frozen hypothesis
(Confirmed unmodified after this point; no implementation or evaluation
begins against it tonight — `MODE=RESEARCH-ONLY`.)

> Given a Dream Machine ledger row with `verdict: 'INCONCLUSIVE'` and
> `evaluated: 'yes'` (a real evaluator ran and the experiment genuinely
> could not distinguish candidate from baseline — not a credentials/infra
> block, and not a rejection) whose associated PR is later observed
> `CLOSED` without merging, when `implementationBacklog()` classifies that
> row today, then none of its three existing reason branches
> (`accept-closed-unmerged` / `evaluation-blocked` / `not-evaluated`)
> match, `reason` stays `null`, and the finding is silently dropped from
> the function's return value — observably identical to how a REJECT
> verdict is (correctly) dropped, even though this repo's own GLOBAL
> INVARIANTS state INCONCLUSIVE is not a rejection. Adding exactly one more
> branch, `else if (r.verdict === 'INCONCLUSIVE' && fate === 'CLOSED')
> reason = 'inconclusive-closed-unmerged'`, should make that row reappear
> in `ledger backlog`'s output, subject to: all 5 existing
> `implementationBacklog` test cases in `outcomes.test.ts` keep their exact
> current expected output (byte-identical — no reason for any existing
> case may change), and genuine REJECT-verdict rows and
> genuinely-unresolved `evaluated:'blocked'`/`'no'` rows must not gain or
> lose backlog membership as a side effect.

## Benchmarks / evaluation
Not applicable tonight. `MODE=RESEARCH-ONLY` (STEP 1.5 rule 2) runs STEPs
2–4 and 15–18 only; STEPs 5–14 (testability gate, candidate, baseline,
real-evaluator run, adversarial critique, bounded Darwin) are skipped by
design — no candidate diff is written, no baseline/candidate comparison
runs, tonight's PASS-3 critique above is the full depth of adversarial
review this finding receives before entering the backlog as `evaluated:
no`. Control-plane probe only (STEP 0.5), for completeness:
- `npm ci && npm run build`: clean, 8 packages, 0 wasm/NAPI degradation.
- `npm test --silent` (the real evaluator, run anyway as a baseline health
  check, not as part of evaluating this finding): 197/197 pass.
- `OPENROUTER_API_KEY` present → `LLM_EVAL` not blocked tonight (moot: no
  model-calling candidate proposed).
- Live repro of the finding itself (not a benchmark, a direct
  reproduction): see PASS 3 "Falsifiable?" above.

## Evidence
- OBSERVATION: `implementationBacklog`'s source has exactly 3 `if`/`else if`
  branches assigning `reason`, read live from `packages/ledger/src/index.ts`
  lines 591–594 at commit `71d607b`.
- OBSERVATION: `outcomes.test.ts`'s 5 `implementationBacklog` test cases
  (lines 78–125) cover exactly those 3 branches plus dedupe/implemented/
  in-flight skips; none sets `verdict:'INCONCLUSIVE'` with `evaluated`
  left at its default/`'yes'`.
- MEASUREMENT: live Node repro tonight — `{verdict:'ACCEPT', fate:CLOSED}`
  → 1 backlog item; `{verdict:'INCONCLUSIVE', fate:CLOSED, evaluated:'yes'}`
  → 0 backlog items, same PR/date/finding/reason-triggering shape
  otherwise.
- OBSERVATION: the real ledger's one historical INCONCLUSIVE row
  (`2026-08-23`, legacy "portfolio" schema, `evaluated:'partial'`) does not
  exercise this gap — it is already dropped for the unrelated, correct
  reason that `'partial'` matches none of the three branches either, same
  as it would under a fixed 4-branch version (no observable regression
  risk on real data).
- INFERENCE: this gap is latent, not yet triggered on the committed
  ledger, but reachable by any future genuinely-evaluated INCONCLUSIVE
  night (plausible under this repo's own slot rotation — every DEEP
  surface can in principle produce a real "ran the evaluator, result was
  a wash" outcome).
- DECISION: select this as tonight's candidate finding; freeze the
  hypothesis above; do not implement tonight (`MODE=RESEARCH-ONLY`).
- HYPOTHESIS: a fourth branch closes the gap without disturbing the other
  three (stated in the frozen hypothesis; not yet tested against the real
  suite since no candidate diff exists tonight).

## Reward-hack check
Not applicable — no candidate diff, no evaluator run, nothing to game
tonight. Recorded for completeness per STEP 10's standing requirement: no
threshold was touched, no test was written or weakened, no gold data was
read or altered, no cache was introduced. This section exists only to
confirm the N/A, not to report a result.

## Darwin
Not run — `MODE=RESEARCH-ONLY` skips STEP 12 entirely (no candidate exists
to evolve). `evaluatorEntrypoints.darwin` remains the standing unpinned-npx
exposure already tracked (issue #157/PR #158, security-adversarial
surface, unrelated to tonight).

## Security review
No security-sensitive surface touched or proposed tonight: no prompt
injection, credential, filesystem/network-scope, or agent-authority
change. `implementationBacklog` operates purely on already-parsed,
already-committed `LedgerRow[]` plus a caller-supplied `FateMap` — no new
trust boundary. One relevant observation surfaced while reviewing this
repo's two open draft "portfolio" PRs (#98, #101) during STEP 1.5 MODE
selection: both carry committed content entirely unrelated to this
repository's actual pipeline (references to "325 owned repositories," a
"Ruflo MCP remediation," and other cross-project material that does not
correspond to anything in `ruvnet/dream-machine`'s own codebase or ADRs).
This matches the repo's own already-closed, already-accepted legacy-debt
pattern from issues #48/#58 ("pre-single-repo-schema 'portfolio' nights")
and the `packages/ledger/src/__fixtures__/2026-09-21-ledger-snapshot.md`
fixture carrying the same pattern — not new contamination, but flagged
here for visibility since it directly affected tonight's STEP 1.5
eligibility determination (both PRs were excluded from CONSOLIDATE
eligibility: #98 for carrying mixed multi-verdict text rather than a
single Evaluation-Receipt ACCEPT, #101 for the same reason plus content
that does not describe a change to this repository). No action taken
beyond exclusion — never closed, never merged, per standing policy.

## Scan findings (witness, verify)

**witness scan — live, reproducible parsing ambiguity in
`parseWitnessSection`.** `packages/witness/src/report-witness.ts`'s
`FIELD_RE.witness` regex (`/\bwitness\s*:\s*([0-9a-fA-F]{64})/`) matches
the *first* occurrence of the literal text `witness:` followed by 64 hex
characters anywhere in a report's trailing `## Witness` section — not
specifically inside the fenced code block that `renderWitnessSection`
always generates. Live repro tonight: a synthetic Witness section whose
prose (before the code block) happens to contain the word "witness"
followed by a colon and a 64-hex-char string returns that prose string as
the parsed `witness` field instead of the real triple's value from the
code block below it. Every report this pipeline itself has ever
committed uses the exact `renderWitnessSection` template (code block only,
no leading prose matching that shape), so this has not yet produced a
wrong result on any committed report — but `verifyReportSelfContained` is
this repo's own self-audit mechanism for its nightly witness claims, and a
parser whose correctness depends on prose never accidentally matching its
own field pattern is one disclosed, unforced human edit away from a false
"✓ witness VALID" or false negative. Not claimed as tonight's candidate
(wrong surface — `witness` is a SCAN, not tonight's DEEP, surface; also
not independently critiqued/PASS-3'd tonight). No open issue or PR
currently names this. Recommended next step: anchor the regex to the
fenced code block specifically (e.g., require the match inside the first
` ``` ` ... ` ``` ` block in the section, mirroring how
`renderWitnessSection` always emits it), not merely anywhere in the
section text.

**verify scan — `legacyPrefixDigest`/`verifyLedger`'s `sinceRow` +
content-digest pairing (packages/ledger/src/index.ts) read clean.**
Reviewed the fail-closed behavior added for issue mismatch (a wrong
`legacyPrefixDigest` forces `sinceRow` back to 1, enforcing every row
rather than silently trusting a stale boundary) — this already defends
against exactly the "insert a row before the grandfather boundary" attack
its own doc comment describes, live-confirmed by reading the logic at
lines 239–249; no new gap found on this specific function tonight.

## Competitors recap (repeated for the issue's required section — see above)
See "Competitors" above; 5 rows, all A/B-graded, ≥3 with a primary source.

## Next steps
1. Implement the frozen hypothesis above: one additional `else if` branch
   in `implementationBacklog`, plus a new unit test asserting
   `{verdict:'INCONCLUSIVE', evaluated:'yes', fate:'CLOSED'}` now returns
   one item with `reason:'inconclusive-closed-unmerged'`, with all 5
   existing test cases re-asserted byte-identical. Smallest reasonable
   diff: touches one function, one type union, one new test.
2. Separately (not bundled): anchor `FIELD_RE.witness` to the fenced code
   block in `report-witness.ts` (scan finding above) — different file,
   different surface, should not be combined with #1 in one PR.
2a. Also separately: the Kohavi-style trust-guardrail idea (candidate #4)
    remains a plausible future `ledger-signals` night, specifically once
    this repo has a few more IMPLEMENT-mode nights of real data to show
    whether `openCandidateCount`/ledger-row disagreement is a recurring
    failure mode or a one-off.
3. Systemic, not fixed tonight: this is the **8th** consecutive
   `ledger-signals`-surface or adjacent night to confirm `main` has not
   advanced past `71d607b` (2026-11-06) and the review queue (21 open
   `dream/*` PRs) has not shrunk; issue #203 already names this exact
   pattern ("CONSOLIDATE has no exit while the review backlog never
   clears"). Tonight's own MODE selection is additional, independent
   confirmation of that same finding, not a new one — not re-filed.

## Witness

```
report_sha256 : e910083ae39b36daf52ad6d502aa7599e66fe5facf92488fe963026738494bba
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 99a40b1ff82d2fd5bff53363227b41e21d7a3bbf6cfce6245d2ab8d900984e37
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
sha256sum docs/dream-cycle/2026-12-06-ledger-signals-report.md | awk '{print $1}'  # then strip the "## Witness" section per splitAtWitnessSection before comparing
```
