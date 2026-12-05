# Compiler-Parity SOTA Report — 2026

**Date:** 2026-12-05 · **Deep:** compiler-parity · **Scan:** config-schema, golden-snapshots
**Mode:** RESEARCH-ONLY (STEP 1.5) · **Evaluated:** no (finding filed to implementation backlog)

## TL;DR

Ten of the thirteen historical `compiler-parity` ledger rows on this repository
are the same bug class, rediscovered one field at a time: `@dream-machine/
compile`'s `validateConfig()` is a 459-line sequential imperative function
with no structural guarantee that every `DreamConfig` field has a matching
check. Seven of those ten rows are literally "field X had zero/incomplete
validation" (`bonusModuli` values, `adrConvention`, `slots[].deep/scan`
blanks, four `string[]` fields, `ledgerPath`/`branchPrefix`, `buildStep`,
then a full fence-breakout sweep across *every* field). Tonight's research
finds and live-verifies a structural fix: a TypeScript `satisfies
Record<keyof DreamConfig, Validator>` dispatch table converts "a new field
shipped with no validator" from a silent runtime gap — discovered on some
future dream-cycle night, months later, the same way every prior instance
was found — into a `tsc --noEmit` compile error, today, before the field
ships. This is RESEARCH-ONLY tonight (18 open `dream/*` candidate PRs is
over `implementationTrack.reviewBacklogLimit=6`, and every eligible draft
already carries today's consolidate marker — see Mode below); the finding
is filed to the backlog for a future IMPLEMENT night.

## What's new since the last compiler-parity report (2026-10-10)

The 2026-10-10 report closed the fence/span-breakout injection class across
every `DreamConfig` field (3 independent-critic rounds + 1 self-found gap)
and explicitly named two things as out of scope: (1) `buildStep.cmd`/
`controlPlaneProbes[]` accepting a well-formed-but-malicious *command string*
(different risk class, still open, not tonight's finding either — see Next
Steps), and (2) `docs/dream-cycle/LEDGER.md` staleness on `main` (a
`ledger-signals`-surface finding). Reading `packages/compile/src/config.ts`
(459 lines) tonight confirms both gaps are unchanged, and surfaces a third,
structural one neither report named: `validateConfig()` still has no
type-level mechanism forcing a new field to be validated — it is checked
field-by-field, by hand, exactly as it was when #29 (2026-08-25) first
found `adrConvention` unvalidated. The pattern has repeated at least seven
times since (`PR #29`, `#46`'s `bonusModuli` sibling fix is pre-ledger-row
`PR #29`'s own next-step; `#105`/`#111`, `#127`, `#143`, `#165`).

## Mode (STEP 1.5)

`gh api repos/ruvnet/dream-machine/pulls?state=open` → 21 open `dream/*`
branches: 6 `routine-self-review` (excluded by rule), 2 `dream/portfolio-*`
(not single-surface candidates), 13 single-surface candidate PRs (`open
candidate PRs=13`, well over `reviewBacklogLimit=6`). Of those 13, three are
still draft (`#161`, `#189`, `#192`); all three already carry a
`<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->`
comment for tonight's exact default-branch SHA, posted during the
2026-11-10 consolidation round (`main` has not moved since). Zero eligible
→ **MODE=RESEARCH-ONLY** (STEP 1.5 rule 2). `ledger outcomes --merged
<35 PRs> --closed <6 PRs> --open <13 PRs> --open-count 13`:
`pipelineMergeRate=0.659`, `reviewBacklog=13`. `ledger backlog`: one open
item (`#18`, 2026-08-18, `security-adversarial`, `accept-closed-unmerged`).
`ledger signals` (tool default, no `--merged`): `zeroMergeStreak=true` —
**false negative**, ground-truthed against `gh api .../pulls?state=closed`:
35 of 41 closed `dream/*` PRs are actually merged (last 7 ledger rows'
PRs — `#139,#143,#150,#158,#165,#167,#177` — are *all* `merged:true`).
`ledgerStale=true`, `daysSinceLastRow=38` (last `main` ledger row:
2026-10-28) — real, carried forward, out of scope for tonight's
`compiler-parity` slot per repo convention.

## Competitors

| Project | What it does for config/schema validation | Grade |
|---|---|---|
| **OpenHands** | Current SDK docs: agent/session settings are Pydantic `BaseModel`s, validated with `validate_agent_settings`/`model_validate` before an agent is constructed; a stale discriminator is rejected structurally, not by a hand-written field check. Directly analogous precedent for "typed schema over hand-rolled checks." | B (official docs, current) |
| **DSPy/GEPA** | Module I/O is declared via typed `dspy.Signature` classes (Python type hints), not free-form dict/string interpolation — the same "push correctness into the type system" idea this finding proposes for `DreamConfig`. | C (general knowledge, not independently re-verified live tonight) |
| **AutoGPT lineage** | Historically loosely-typed JSON/dict config and plugin manifests; config-drift and missing-field bugs are a long-documented class of issue in that ecosystem — a cautionary "none" precedent rather than a solution. None = the lineage predates widespread adoption of typed-schema config in this space. | C (general knowledge, not independently re-verified live tonight) |
| **SWE-agent** | Could not verify its `tools`/`config` validation approach live tonight (search returned no authoritative detail on its schema mechanism). Not claimed either way. | — (not verified) |
| **Sakana AI Scientist** | Autonomous research-loop agent, not a long-lived self-hosting control-plane config compiler — no analogous "compile a config into an authoritative nightly prompt" surface exists to compare against. None = architecturally out of scope, not solved-but-unpublished. | — (not applicable) |

## Candidates (scored fit / novelty / testability / measurability /
production-value / reviewability, 1–5 each)

| # | Candidate | fit | nov | test | meas | prod | rev | External? |
|---|---|---|---|---|---|---|---|---|
| **C1** | Exhaustive-by-construction field validation: `satisfies Record<keyof DreamConfig, Validator>` dispatch replacing the sequential hand-rolled checks | 5 | 4 | 5 | 5 | 5 | 3 | partial (TS mapped-type exhaustiveness pattern) |
| C2 | Property-based fuzz harness for `validateConfig()` via `fast-check` (generate adversarial/malformed `DreamConfig` shapes, assert never-throws + correct fence-break rejection) | 4 | 3 | 5 | 5 | 4 | 5 | yes (fast-check) |
| C3 | CommonMark "closing fence must exceed longest embedded backtick run" check on `compile()`'s own emitted fences, beyond `checkNoFenceLine`'s per-line check | 4 | 2 | 4 | 4 | 2 | 4 | yes (CommonMark spec) |
| C4 | Golden-snapshot baseline hash-pinning (pin the snapshot to a hash of `dream.config.json` + template version per 2026 golden-file-hygiene guidance) | 4 | 3 | 4 | 3 | 3 | 4 | yes (qaskills.sh/futureagi.com) |
| C5 | `buildStep.cmd`/`controlPlaneProbes` command-content allowlisting (close the explicitly-disclosed "well-formed-but-malicious command" gap) | 3 | 3 | 3 | 2 | 3 | 2 | yes (OWASP structured-separation) |

**Selected: C1.** C2/C4 (external-technique imports) scored competitively on
testability/reviewability but lower on fit/production-value: they add
defense-in-depth around the *existing* checks rather than closing the
mechanism by which every prior compiler-parity bug actually entered the
codebase (an added field with no paired check). C1 is not purely
internal-only — its mechanism is an imported, well-established TypeScript
pattern (mapped-type/`Record<K,V>` exhaustiveness, independently confirmed
live tonight, not merely cited) — applied directly to this repo's own
7-times-repeated failure mode. C5 scored lowest: it requires a value
judgement about what shell content counts as "malicious," which the
2026-10-10 report already correctly identified as a different, harder,
*policy* problem, not a parity/schema defect — restated here as **not
tonight's candidate**, same as that report's disclosure.

## PASS 2 — Deepen (C1, and C2 as runner-up)

**C1 — algorithm.** Replace `validateConfig(config: Partial<DreamConfig>):
ValidationResult`'s ~37 sequential `errors.push(...)` call sites with a
`const FIELD_VALIDATORS = { repo: validateRepo, cron: validateCron, ...,
scheduleContract: validateScheduleContract } satisfies
Record<keyof DreamConfig, FieldValidator>` table, then iterate
`Object.entries(FIELD_VALIDATORS)` to build `errors`/`warnings`. Complexity:
O(1) additional compile-time cost, O(n) runtime over n=18 fields (same as
today). Failure mode this closes: a new `DreamConfig` field shipped without
a paired validator is a `tsc --noEmit` **compile error** (`TS1360`, live-
verified below), not a latent gap. Residual limitation (found in Pass 3):
exhaustiveness guarantees a validator function *exists* for every field, not
that its body is non-trivial — a stub `() => {}` still satisfies the type.
This converts "silent gap" into "a visibly-empty function in a diff,"
reviewable but not type-checked for correctness.

**C2 (runner-up) — algorithm.** `fc.record()`-generated `Partial<DreamConfig>`
mutants, asserting (a) `validateConfig` never throws (matches the existing
"never-throws contract" comment at line ~226), and (b) any mutant containing
a bare triple-backtick line in a fence-rendered field is always rejected
(regression guard for the #165 fix). Baseline: current 1004+ vitest suite
has 0 property-based tests for this module (hand-enumerated cases only).
Metric: counterexamples found / 10,000 runs; threshold: 0 for the
already-fixed fence-break invariant (a non-zero count would itself be a
P0 regression finding).

## PASS 3 — Attack (independent critic, on C1)

- *Already solved here?* No — confirmed by reading `config.ts` in full
  tonight; purely sequential, no mapped-type dispatch.
- *Falsifiable?* Yes, and verified live (not merely argued) — see Evidence.
- *Gameable?* Only via an explicit `as any`/stub validator, which is then a
  visible, reviewable line in the diff rather than a silent gap — disclosed
  as the candidate's residual limitation above, not hidden.
- *Simpler alternative?* An ESLint custom rule achieving the same guarantee
  was considered and rejected as heavier (new lint infra) for an equivalent
  result the type system already provides for free.
- *Survives scale/adversarial input?* Yes — compile-time mechanism, zero
  runtime cost, independent of config size.
- *Verdict:* survives, with the stub-validator caveat disclosed above.
  Not fatal to the candidate; stated as a next-step constraint for the
  IMPLEMENT night that eventually builds this.

## Frozen Hypothesis

> Given `@dream-machine/compile`'s `DreamConfig` interface (18 fields, 7 of
> which have each independently caused a real, previously-shipped
> validation gap across this repository's own ledger), when
> `validateConfig()`'s field checks are restructured as a `satisfies
> Record<keyof DreamConfig, FieldValidator>` dispatch table, then adding a
> new `DreamConfig` field without a paired entry in that table should fail
> `tsc --noEmit` at compile time, subject to: 0 behavioral regression in
> `validateConfig()`'s existing accept/reject decisions for every config
> already exercised by `packages/compile/src/config.test.ts` and the
> self-hosted `dream.config.json` golden snapshot.

Not evaluated tonight (RESEARCH-ONLY; STEPS 5–14 skipped). Frozen here for
whichever night implements it.

## Evidence

- **MEASUREMENT (ledger lineage).** 7 of 13 historical `compiler-parity`
  ledger rows are instances of "field X had zero/incomplete validation":
  `bonusModuli` values, `adrConvention`, `slots[].deep/scan` blanks, 4
  `string[]` fields, `ledgerPath`/`branchPrefix`, `buildStep`, full
  fence-breakout sweep. Grade A (counted directly from the committed
  `docs/dream-cycle/LEDGER.md`, reproducible: `grep "compiler-parity"
  docs/dream-cycle/LEDGER.md`).
- **MEASUREMENT (live repro, this session).** A minimal `DreamConfigMini`
  with 3 fields, validator table covering only 2, `satisfies
  Record<keyof DreamConfigMini, Validator>`, compiled with this repo's own
  pinned `typescript@5.9.3` (`node_modules/.bin/tsc --noEmit --strict`):
  exits 2, `error TS1360: ... Property
  'newFieldNoOneRemembersToValidate' is missing in type ... but required
  in type 'Record<keyof DreamConfigMini, Validator>'`. Negative control
  (all 3 fields covered): exits 0. Grade A (reproducible, this repo's own
  toolchain, both directions shown).
- **OBSERVATION.** `packages/compile/src/config.ts:200` (`export function
  validateConfig`) is 459 lines total, ~37 `errors.push` call sites, no
  `Record<keyof DreamConfig, ...>` or equivalent exhaustiveness construct
  anywhere in the file as of `71d607b`.
- **INFERENCE.** OpenHands' current SDK docs (Grade B, official, not
  independently re-verified beyond the docs page) describe the same
  typed-schema-over-hand-rolled-checks shape this candidate proposes,
  suggesting the pattern is production-proven elsewhere in this problem
  space, not merely a theoretical TypeScript trick.

## Security Review (STEP 15)

Not security-sensitive on its own: C1 is a refactor of validation
*dispatch*, not of what is validated or how `compile()` renders output — it
changes zero runtime behavior for any config already accepted/rejected
today (that is the frozen hypothesis's own regression invariant). It does
not touch credential handling, tool/MCP authority, or the fence-breakout
class already closed by #165. The residual stub-validator gaming vector
(noted in Pass 3) is a code-review concern, not a runtime attack surface.
`buildStep.cmd`/`controlPlaneProbes` command-content trust (C5, not
selected) remains the real open security-adjacent gap on this surface,
unchanged from the 2026-10-10 disclosure.

## Darwin

`DARWIN=not-applicable` — RESEARCH-ONLY mode skips STEPS 5–14; no candidate
diff exists tonight for Darwin to operate on.

## Next Steps (concrete)

1. **Implement C1** on a future `IMPLEMENT` night (it is now the sole
   `ledger backlog` entry alongside pre-existing `#18`, oldest-first):
   build the `FIELD_VALIDATORS` dispatch table, migrate the ~37 existing
   `errors.push` sites behind it field-by-field, re-run
   `packages/compile/src/config.test.ts` + the self-hosted golden snapshot
   to confirm 0 behavioral regression, target <300 changed lines by
   migrating via mechanical extraction rather than rewriting validator
   logic.
2. **C2 (fast-check fuzz harness)** as a natural, independent follow-on
   once C1 lands — the dispatch table itself becomes the natural seam to
   fuzz exhaustively over (`Object.keys(FIELD_VALIDATORS)` gives a
   generator-ready field list for free).
3. **`buildStep.cmd`/`controlPlaneProbes` command-content trust (C5)**
   remains open and is explicitly *not* re-proposed as a parity/schema fix
   tonight — it is a `security-adversarial`-surface policy question (what
   counts as "malicious" free-form shell text), already correctly scoped
   out by the 2026-10-10 report; worth a future `security-adversarial`
   slot's full research pass rather than a one-line bolt-on here.

## Recommendation

`EVALUATED=no` (RESEARCH-ONLY mode; filed to `ledger backlog` for a future
`IMPLEMENT` night, not opened as a PR tonight). The finding is
evidence-grounded (A-grade live repro against this repo's own pinned
toolchain, A-grade direct ledger count) and non-duplicate: it names a
structural root cause underneath 7 already-merged compiler-parity fixes
rather than proposing an 8th instance of the same whack-a-mole pattern.

## Witness

```
report_sha256 : 93d0ddc6051914fc09b05e08b77a2d99945c78f136ba4121fb35e3a021000136
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 29cc8476bda62e9830d1e743cc1f6e13ecc39319c1f99f2d70c48afc84f6e3c6
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) via `dream-machine witness
stamp`, reproducible from the committed file alone:

```bash
node packages/cli/dist/bin.js witness verify-report \
  docs/dream-cycle/2026-12-05-compiler-parity-report.md \
  --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
