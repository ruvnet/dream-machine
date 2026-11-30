# Compiler-Parity SOTA Report — 2026

## TL;DR

Tonight's rotation (slot 0, `DAYINT 20261130 % 5 = 0`): `DEEP=compiler-parity`,
`SCAN=config-schema,golden-snapshots`. No bonus deep-dive (`20261130 % 25 =
5`, `% 75 = 30`, neither 0). `EPOCHDAY=20787`, `20787 % 7 = 4` — not a
self-review night.

**MODE=RESEARCH-ONLY.** `main` (`71d607b`) has been static long enough that
every non-self-review open draft candidate PR on this surface already
carries a `<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->`
marker from an earlier CONSOLIDATE night, so none is *eligible* under STEP
1.5's predicate (measured live via `gh api search/issues` + `dream-machine
ledger outcomes/backlog`): 20 open `dream/*` PRs (`reviewBacklogSize=20`,
limit 6), `pipelineMergeRate=0.607`, `mergeRate=0.944` among tracked PRs,
`zeroMergeStreak=false` (62 merged/closed-unmerged dream/* PRs confirmed via
live GitHub search). Two PRs on *this* surface are still open and unclaimed
(#152 `evaluatorEntrypoints` shape validation, #184 `autoMerge` boolean
validation) — both read in full and **not duplicated**. The review queue is
full and current, so tonight opens no new candidate PR; the finding below is
recorded `evaluated=no` into the implementation backlog for a future
IMPLEMENT night.

`validateConfig()` (`packages/compile/src/config.ts`) has, across 7 prior
`compiler-parity` nights (PRs #11, #29, #79, #105/#111, #127, #143, #165),
progressively hardened every structured field in the `dream.config` schema
— `bonusModuli` values, `adrConvention`'s **object** form (`{pad,dir}`),
`slots[].deep/scan[]`, every `string[]` field, `ledgerPath`/`branchPrefix`,
`buildStep.cmd`/`degradeOnWasmFailure`, and (PR #165) markdown-fence-breakout
injection across nearly every interpolated field. One two-literal
discriminated field was never touched: **`adrConvention`'s *string* form**
(`'3-digit' | '4-digit'`). It is validated only when `typeof === 'object'`;
any string value, and any non-string/non-object scalar (number, boolean,
array), skips validation entirely and silently resolves to 4-digit padding
under `docs/adrs/` via `adrPad()`/`adrDir()`'s binary ternary fallback — live-
reproduced below. This is the same "silently-wrong-default, not a crash"
defect class every prior compiler-parity night has hunted, in the one
corner of the schema's two-literal unions that nobody checked for
exhaustiveness.

## What's new since the last report on this surface

Last `compiler-parity` report: 2026-10-10 (PR #165, markdown-fence-breakout
class, merged). Its own "Next steps explicitly NOT done" section named two
gaps, neither of which is tonight's finding: `buildStep.cmd`/
`controlPlaneProbes[]` accepting well-formed-but-malicious commands (a
different, arguably unfixable-as-stated risk class — see Candidate E below),
and `LEDGER.md` staleness (a `ledger-signals`-surface finding). Searched
`docs/dream-cycle/LEDGER.md` for every historical `compiler-parity` row and
the full open-PR set: **no prior finding, merged or open, touches
`adrConvention`'s string-literal exhaustiveness.** Material change since
2026-10-10: none to the config schema itself (`git log -p -- packages/compile/src/config.ts`
since `5707c825` shows no commits); the gap is pre-existing, newly found.

## Deep dive — live repro

```ts
import { validateConfig, adrPad, adrDir } from '@dream-machine/compile';

validateConfig({ ...valid, adrConvention: '5-digit' });   // { ok: true, errors: [] }  <-- should be an error
validateConfig({ ...valid, adrConvention: '4-Digit' });   // { ok: true, errors: [] }  <-- typo, silently NOT 4-digit intent-checked
validateConfig({ ...valid, adrConvention: 42 });          // { ok: true, errors: [] }  <-- wrong type entirely
validateConfig({ ...valid, adrConvention: true });        // { ok: true, errors: [] }  <-- wrong type entirely

adrPad('5-digit');  // -> 4  (silent fallback, not an error)
adrDir('5-digit');  // -> 'docs/adrs'  (silent fallback, not an error)
adrPad(42 as any);  // -> 4
adrDir(42 as any);  // -> 'docs/adrs'
```

Root cause: `validateConfig`'s only `adrConvention` branch is
`if (config.adrConvention && typeof config.adrConvention === 'object')`
(`config.ts:278`) — truthy objects only. `adrPad`/`adrDir`
(`config.ts:452-459`) are a binary ternary (`typeof conv === 'object' ? ... : (conv === '3-digit' ? 3 : 4)`)
with **no `else` branch that can fail** — every non-object input, valid or
not, resolves to a concrete number/string. There is no `never`-typed
exhaustiveness check anywhere on the `'3-digit' | '4-digit'` literal union,
unlike every other enum-shaped field in this schema (`prMode`'s own
`validateV2` check, by contrast, correctly rejects any value that is
`!== 'draft' && !== 'ready-on-accept'`).

Downstream effect: a config author who types `"adrConvention": "4-Digit"`
(wrong case) or `"adrConvention": "5-digit"` (a repo that actually wants
5-digit ADR numbers and doesn't know only the 2 literals or the object form
are supported) gets a compiled prompt whose STEP 19 ADR path/padding is
silently wrong, with `ok:true` and zero warning — discovered, if at all,
only when a human notices the wrong ADR filename shape days or weeks later.

## Competitors (how other config/schema systems handle a fixed string-literal enum)

| System | Handling | Grade |
|---|---|---|
| JSON Schema (2020-12) `enum`/`const` keywords, via Ajv | A value not present in a declared `enum` fails validation outright; Ajv's strict mode additionally flags schema authoring mistakes (ambiguous/ignored keywords) so the *schema itself* can't silently under-specify an enum | A (spec + official validator docs) |
| TypeScript `switch`-on-literal-union + `assertNever(x: never)` idiom (typescript-eslint `switch-exhaustiveness-check`) | A `default` branch that can't type-check unless every literal is handled; a bare fallback `default` (exactly this repo's `adrPad`/`adrDir` ternary shape) is the rule's documented false-safety case — it silences the exhaustiveness signal the pattern exists to provide | A (official typescript-eslint rule docs) |
| Zod/Valibot/ArkType (`z.enum([...])` / Standard Schema) | Enum/const rejection ships "for free" from the schema, including a typed discriminated failure (`safeParse`) instead of a hand-rolled `if` per field | B (practitioner benchmarks, cross-checked across 3+ independent 2026 comparisons; no single authoritative source) |
| fast-check property-based testing (`fc.constantFrom`/`fc.oneof` over declared literals, fuzzing the complement) | Generates the *complement* of a declared literal set automatically and asserts the validator rejects all of it — would have caught this exact gap (and any sibling gap) without a human enumerating cases by hand | A (official project docs) |

Always-considered list (Sakana AI Scientist, OpenHands, DSPy/GEPA, SWE-agent,
AutoGPT lineage): none publish a config-compiler validation layer comparable
to this one (`dream.config` → authoritative LLM-followed prompt); none is a
closer comparison than the four rows above for *this* surface. Solved-but-
unpublished/avoided: n/a — this is a narrow schema-correctness gap, not a
capability any of those systems claim.

## Candidates (scored 1–5: fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Total |
|---|---|---|---|---|---|---|---|---|
| A | Exhaustively validate `adrConvention`'s string form (reject any string ≠ `'3-digit'`/`'4-digit'`, reject non-string/non-object scalars) — informed by the `assertNever` exhaustiveness idiom and JSON-Schema `enum` semantics | 5 | 3 | 5 | 5 | 4 | 5 | **27** |
| B | Replace hand-rolled `validateConfig` with a Standard-Schema library (Zod/Valibot/ArkType) | 3 | 4 | 3 | 2 | 2 | 1 | 15 |
| C | Add a `fast-check` property-based fuzz suite over `validateConfig` (generates malformed values for every field, asserts `ok:false` + never-throws) | 4 | 5 | 4 | 4 | 4 | 3 | 24 |
| D | Note `bonusModuli`'s integer-like string keys (`"25"`,`"75"`) always iterate in ascending numeric order in `Object.entries()` regardless of declared order — cosmetic prompt-line-ordering only, no behavioral effect | 4 | 2 | 3 | 2 | 1 | 4 | 16 |
| E | Harden `buildStep.cmd`/`controlPlaneProbes[]` against a well-formed-but-malicious command | 2 | 2 | 1 | 1 | 2 | 2 | 10 |

**Candidates B and C import an external technique** (a Standard-Schema
validation library; property-based fuzz testing) rather than fixing an
internal defect directly — satisfying `researchDepth.externalCandidates: 2`.

**Selected: A.** A beats C, its closest competitor, on exactly the axes this
repo's own 7-night track record optimizes for: a <20-line, single-field,
immediately reviewable diff matching 7 merged precedents of the identical
shape, versus a new dependency (fast-check) and a broader test-authoring
project whose own "did I cover every field" question would need to be asked
*again* by a future night anyway. C is not rejected — it is the single
strongest **next** candidate (see Recommendation) precisely because it would
systematically catch exactly the kind of gap A fixes by hand. B is
explicitly rejected per ADR-0001 §2.3 ("compose, don't reimplement... do not
introduce dependencies merely to satisfy this prompt") and because a 300+
line schema-library swap exceeds the <300-line candidate target and would
itself need an ADR before a self-review-constitution-bound night could even
attempt it.

## Pass 2 — deepen (top 2: A, C)

**A — algorithm.** Add, beside the existing `if (... typeof === 'object')`
branch: an `else if` on `typeof config.adrConvention === 'string'` that
checks `config.adrConvention === '3-digit' || config.adrConvention ===
'4-digit'`, pushing an error naming both valid literals otherwise; and a
final `else if (config.adrConvention !== undefined)` catching every
remaining non-string/non-object/non-undefined case (number/boolean/array —
`null` already resolves to the default via `??` in `withDefaults` and never
reaches `adrPad`/`adrDir` with a bad value). Complexity: O(1), no new control
flow beyond three more `if` branches in an already-linear validator.
**No `checkNoFenceBreak` needed on the string-literal branch** — both valid
literals are fixed, and an invalid string is rejected outright before it
could carry an injected fence anyway. Failure mode this closes: config
author typo or wrong type on `adrConvention` → previously `ok:true` +
silently-wrong ADR path/padding; after → `ok:false` + a one-line, actionable
error, matching the exact shape of PRs #29/#79/#105/#127/#143.
**C — algorithm.** `fc.record` arbitraries mirroring `DreamConfig`'s shape,
with `fc.oneof(fc.constantFrom('3-digit','4-digit'), fc.string(), fc.integer(),
fc.boolean())` for `adrConvention` and analogous complement-generators for
every other field; property: `validateConfig(generated).ok === false` iff
the generated value is outside each field's declared shape, `true`
otherwise, run ≥1000 iterations with a fixed seed for reproducibility
(fast-check's own seed/path replay mechanism, source: official docs).
Complexity: bounded by iteration count, not field count — scales better than
one hand-written test per field as the schema grows.
**Baseline / metric / threshold (for a future IMPLEMENT night on either):**
baseline = `main@71d607b`'s `validateConfig` (908 passed/2 skipped vitest +
197/197 governance passing per the control-plane probe below); metric = does
`validateConfig({...valid, adrConvention: X})` return `ok:false` for every
`X` outside `{'3-digit','4-digit', well-formed object}` (A), or does the
fuzz property hold for ≥1000 generated cases with zero shrink-to-failure
counterexamples (C); threshold = 0 regressions in the existing suite, self-
hosted `dream.config.json` golden-snapshot output byte-identical (it already
uses the valid string form `'4-digit'` — see `dream.config.json`).

## Pass 3 — attack (independent critic vs. candidate A)

- **Already solved here?** No — grepped every historical ledger row and
  `index.test.ts` for `adrConvention`; zero tests assert on an invalid
  *string* value, only on malformed *object* values (`config.ts` tests at
  lines 296-330 cover only the object form).
- **Falsifiable?** Yes — a concrete before/after unit test
  (`validateConfig({...valid, adrConvention:'5-digit'}).ok === false`)
  either passes or fails.
- **Gameable?** Low surface: a two-branch addition to an existing, already-
  reviewed validator; no threshold, corpus, or gold answer involved.
- **Leaks evaluation data?** N/A — no evaluator/corpus touched.
- **Simpler alternative?** Throw inside `adrPad`/`adrDir` at use-time instead
  of validate-time — rejected: breaks `validateConfig`'s documented "never
  throws" contract (`config.ts:199`), and moves the failure from a clean
  STEP-19-adjacent validation error to an opaque crash deep inside
  `compile()`'s section builders — the exact anti-pattern PRs #110/#111 and
  #142/#143 were written to eliminate for other fields.
- **Survives scale/adversarial input?** Yes for the stated scope; does not
  by itself prevent a *third* literal being added to the `AdrConvention`
  type in the future without updating this check (a genuine compile-time
  exhaustiveness gap, since the check is hand-written `||`, not a TS `never`
  assertion over the union) — disclosed as this candidate's own honest
  limitation, not hidden. Mitigation for a future IMPLEMENT night: pair the
  runtime check with a compile-time `assertNever`-style helper (per the
  typescript-eslint idiom cited above) so adding a third literal to the type
  without updating `validateConfig` fails the build, not just silently
  passes a config at runtime.
- **Verdict:** survivor. Proceeds to backlog as the frozen hypothesis below;
  not implemented tonight (RESEARCH-ONLY).

## Hypothesis (frozen before implementation)

> Given a `dream.config.json` whose `adrConvention` field is a string value
> that is neither the literal `'3-digit'` nor `'4-digit'` (a typo, a
> different digit-count string, or a non-string/non-object scalar such as a
> number or boolean), when `validateConfig()` is extended with an exhaustive
> check over the `AdrConvention` string-literal union (mirroring the binary
> check already used for `prMode`) that rejects every value outside the two
> declared literals and every non-string/non-object scalar, then every such
> malformed config should produce a clear, actionable validation error
> (`ok:false` with a message naming both valid literals) instead of silently
> compiling under 4-digit/`docs/adrs` semantics, while every currently-valid
> config — both literal strings and well-formed `{pad,dir}` objects,
> including this repo's own self-hosted `dream.config.json` — continues to
> validate `ok:true` and compile byte-identical output, subject to 0
> regressions in the existing vitest + governance suite and the self-hosted
> golden snapshot remaining unchanged.

## Benchmarks / Evaluation Receipt

`EVALUATED=no` — MODE=RESEARCH-ONLY (STEP 1.5): the review queue is at
20/6 open candidate PRs with none eligible for consolidation; opening a new
candidate PR tonight would only add to an already-full, already-current
queue. No candidate diff was authored, no evaluator run against a diff.
Control-plane probe run tonight for context only (not an evaluation of any
candidate): `npm test` on `main@71d607b` → see Scan Findings below.

## Darwin Results

`DARWIN=not-run` — gated on STEP 5-9 testability/evaluation, which this
RESEARCH-ONLY night skips per STEP 1.5's explicit step list (2-4, 15-18
only).

## Evidence

OBSERVATION (live repro of `validateConfig`/`adrPad`/`adrDir` against 4
malformed inputs, this session, against `main@71d607b`) → INFERENCE (gap is
real, novel, non-duplicate of #152/#184, and matches this surface's
established defect taxonomy) → HYPOTHESIS (frozen above) → DECISION (defer
implementation; record `evaluated=no` to backlog per MODE=RESEARCH-ONLY).
No MEASUREMENT retained — none taken, none claimed.

## Reward-Hack Check

N/A — no candidate, no benchmark, no threshold touched tonight. Nothing to
game.

## Security Review

Pure validation-logic finding, not yet implemented. The eventual fix (STEP
"Candidate A") is strictly more restrictive (can only newly reject
previously-silently-accepted input, never newly accept something previously
rejected) — same shape and same risk profile as every merged precedent on
this surface (#29, #79, #105/#111, #127, #143, #165). No new I/O,
credential, or network surface either tonight or in the frozen candidate.

## Scan findings (config-schema, golden-snapshots)

**config-schema** — confirmed live tonight (see Deep dive): `adrConvention`
string-literal form has zero exhaustiveness check; every other enum-shaped
field in the schema (`prMode`) is correctly exhaustive. No other field
exhibits the same gap — checked `buildStep.degradeOnWasmFailure` (boolean,
correctly type-checked), `autoMerge` (boolean, **not** type-checked —
already tracked, open draft PR #184, not duplicated),
`evaluatorEntrypoints` (shape, already tracked, open draft PR #152, not
duplicated). Secondary, weaker observation (Candidate D, not selected):
`bonusModuli`'s integer-like string keys (`"25"`, `"75"`) iterate in
ascending numeric order via `Object.entries()` regardless of declared
order, per the ECMAScript `OrdinaryOwnPropertyKeys` integer-index-ordering
rule — cosmetic (affects only which "add X" bullet renders first in the
compiled prompt's bonus-moduli list), not a correctness defect; this
repo's own `dream.config.json` happens to declare them already-ascending
(`"25"` then `"75"`) so it is unaffected. Not filed as its own issue;
recorded here for the backlog.

**golden-snapshots** — `npm ci && npm run build` clean (no wasm/NAPI
degradation); self-hosted `dream.config.json` compiles byte-identical to
`/tmp/tonight-prompt.md` used to drive tonight's own session (STEP 0.5
control-plane probe). `node packages/cli/dist/bin.js version` →
`dream-machine@0.2.0-next.3`. `npm test --silent 2>&1 | tail -5` on
`main@71d607b` (context only, not a candidate evaluation):

```
vitest:     28 test files, 908 passed | 2 skipped (910 total), 0 failed
governance: 197 passed, 0 failed (scripts/*.test.mjs)
```

No drift in either committed golden-snapshot file
(`packages/compile/src/__snapshots__/index.test.ts.snap`,
`.../targets.test.ts.snap`) — unmodified this session.

## Gist

`GIST=LOCAL` — `gh auth status` reports `GH_TOKEN` invalid for
`gh gist create`; no gist-creation MCP tool available in this environment
(`gh api` itself works fine via the organization's REST-only policy, so
`FALLBACK` is **not** set — issue filing proceeds). This report is
committed as the durable artifact at
`docs/dream-cycle/2026-11-30-compiler-parity-report.md`, matching the
2026-08-30/2026-10-09 precedent for this exact condition.

## Recommendation

File the issue (no PR — MODE=RESEARCH-ONLY). `evaluated: no`. The strongest
immediately-implementable candidate for a future IMPLEMENT night is A
(adrConvention string-literal exhaustiveness, <20 lines, matches 7 merged
precedents). The strongest **structural** candidate, which should be
considered once the current review backlog (20 open PRs, limit 6) comes
down, is C (a `fast-check` property-based fuzz harness over the whole of
`validateConfig`) — it would have caught tonight's finding, #152, and #184
all at once, and would catch the *next* one-field-at-a-time gap before a
human has to find it by hand again.

### 3 concrete next steps

1. **IMPLEMENT candidate A** on a future compiler-parity night: extend
   `validateConfig`'s `adrConvention` branch with the exhaustive
   string-literal check described in Pass 2/3 above (<20 line diff,
   mirrors `prMode`'s existing pattern).
2. **Research/IMPLEMENT candidate C** once `reviewBacklogSize` drops below
   `implementationTrack.reviewBacklogLimit` (6): a `fast-check`-based fuzz
   suite over `validateConfig`, covering every field, as a structural
   replacement for one-field-at-a-time discovery.
3. **Human triage of the 20-PR review backlog** — `pipelineMergeRate=0.607`
   and `reviewBacklogSize=20` (limit 6) are both `implementationTrack`/
   `ledger-signals`-surface signals that this RESEARCH-ONLY night is itself
   evidence for: the backlog is now large enough that CONSOLIDATE nights
   are running out of eligible targets even though `zeroMergeStreak=false`
   (human review is happening, 62 dream/* PRs merged/closed-unmerged to
   date) — a self-review night (next due whenever `EPOCHDAY % 7 == 0`) may
   want to measure whether `reviewBacklogLimit` or the CONSOLIDATE
   eligibility predicate itself needs adjustment now that "every eligible
   draft already has today's marker" is a reachable steady state, not just
   a transient.

## Witness

```
report_sha256 : 291842c037291a21c38d823cb2fd32f7cbf340800ec29d9c7e12b8adbc885f2f
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : c2bf32daf449187e6957b22de8873fbfbd6f7ef6549e7be090aa017a6f585dd6
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Self-verify:

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-11-30-compiler-parity-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
