# Compiler-Parity SOTA Report — 2026

Dream Cycle 2026-12-20 · DEEP=`compiler-parity` · SCAN=`config-schema`,`golden-snapshots` · SLOT=0 (`20261220 % 5 == 0`) · `MODE=RESEARCH-ONLY`

## Rotation

`SLOT=0` (`20261220 % 5 == 0`): `DEEP=compiler-parity`, `SCAN=config-schema,golden-snapshots`.
`EPOCHDAY=20807`, `EPOCHDAY % 7 == 3` — not a `routine-self-review` night.
`DAYINT % 25 == 20`, `DAYINT % 75 == 45` — no bonus deep dive tonight.
`SESSION_COMMIT=71d607bea6608180b8c41980dc5386526d3f1f16` (`main`, static since
2026-11-06 — PR #209, a dependency bump, is the most recent thing to land).

## Build + Control-Plane

`npm ci && npm run build` — clean, no wasm/NAPI degradation (8 packages:
witness, ledger, compile, schedule, memory, cli, edge-contracts, edge-sim).
`node packages/cli/dist/bin.js version` → `0.2.0-next.3`. `npm test`:
vitest 908 passed / 2 skipped (910), governance (`node --test scripts/*.test.mjs`)
197/197. `gh auth status` fails (`GH_TOKEN` invalid for GraphQL-backed
porcelain), but `gh api user`/`gh api repos/...` (REST) work — **not
FALLBACK**. `OPENROUTER_API_KEY` is set (`LLM_EVAL` not blocked tonight),
but this slot's research and finding need no model call.

## Ledger Check / MODE

`docs/dream-cycle/LEDGER.md` on `main`: `lastRowDate=2026-10-28`,
`daysSinceLastRow=53`, `ledgerStale=true` — expected survivorship bias, not a
missed night: `CONSOLIDATE`/`RESEARCH-ONLY` ledger rows land on side branches
that only reach `main` if their PR merges (STEP 1.5's own documented bias
warning), and GitHub ground truth shows the routine fired on schedule through
yesterday (issue #244, 2026-12-19, `developer-experience`, `MODE=RESEARCH-ONLY`).
Last 7 ledger rows on `main` (#142/#143 → #176/#177, plus the 2026-10-24/10-28
CONSOLIDATE rows for #149/#150 and #157/#158): all 7 associated PRs are now
**MERGED** (ground-truthed via `gh api pulls?state=closed`), landing in the
2026-11-06 batch-merge (PRs #139,#143,#150,#158,#165,#167,#177 all merged that
day alongside dependency bumps #185/#186/#187/#205/#206/#209).

`gh api repos/ruvnet/dream-machine/pulls?state=open` (ground truth): **23 open
`dream/*` candidate PRs** (`#98,#101,#137,#141,#145,#148,#152,#154,#156,#161,
#180,#182,#184,#189,#192,#199,#202,#204,#211,#217,#225,#233,#242`).
`state=closed`: **42 merged, 8 closed-unmerged** →
`pipelineMergeRate = 42/(42+8+23) ≈ 0.575` (`dream-machine ledger outcomes
--merged "<42 nums>" --closed "<8 nums>" --open "<23 nums>" --open-count 23`).
`dream-machine ledger signals --merged "<42 nums>" --open-count 23`:
`reviewBacklogSize=23`, `duplicateDirections=[]`, `lowScoreStreak=false`,
`blockedEvalStreak=false`, `zeroMergeStreak=false` (the tool's signal looks
across the full row window, which still contains the 2026-11-06 merges;
ground truth is also `main` static since 2026-11-06 — no *new* merge in 44
days, worth flagging even though the signal itself reads false).
`dream-machine ledger backlog ...`: one open backlog item, issue #18
(2026-08-18, `security-adversarial`, ACCEPT-but-closed-unmerged) — irrelevant
to MODE selection below since that only matters once CONSOLIDATE/RESEARCH-ONLY
are both rejected.

**MODE selection (STEP 1.5, in order):**
1. `CONSOLIDATE`? Eligible = still-draft, ACCEPT-in-the-PR's-own-Evaluation-
   Receipt, non-self-review, carrying no `dream-consolidate: 71d607b…` comment
   for today's (unchanged) SHA. The 5 non-self-review drafts: `#161`, `#189`,
   `#192` each already carry a `dream-consolidate:
   71d607bea6608180b8c41980dc5386526d3f1f16` comment from a prior night
   (2026-11-10, 2026-11-18, 2026-11-23 respectively; `main` hasn't moved
   since, so the marker is still current) — **already current, not eligible**.
   `#98`/`#101` are pre-v2 "portfolio"/"constellation" branches,
   `mergeable_state: dirty` against current `main`, no Evaluation-Receipt
   shape — excluded by standing precedent (same as every prior
   RESEARCH-ONLY night). **0 eligible → CONSOLIDATE rejected.**
2. `RESEARCH-ONLY`? Open candidate PRs (23) ≥ `reviewBacklogLimit` (6) **and**
   no eligible CONSOLIDATE target → **MODE=RESEARCH-ONLY.**

Per STEP 1.5: run STEPS 2–4 and 15–18 only; open no PR; file the finding to
the implementation backlog with `evaluated=no`.

## TL;DR

`packages/compile/src/config.ts`'s `validateConfig()` (459 lines) is a large,
hand-rolled, field-by-field validator with no exhaustiveness guarantee at the
top level. Four concretely-named, still-open structural gaps exist in it
today, each discovered on a separate night over the last two months and each
still unfixed on `main`: **#227** (no rejection of unknown top-level keys —
`checkObjectShape`'s unknown-key check is wired only to the v2 sub-objects
`researchDepth`/`implementationTrack`/`selfReview`, confirmed by reading the
code, never to the top-level `DreamConfig`), **#221** (`adrConvention`'s
string-literal form `'3-digit'|'4-digit'` has zero validation — only the
`{pad,dir}` object form is checked at line 278; a config value like
`"adrConvention": "banana"` passes silently), **#183** (`autoMerge` has no
boolean-type check anywhere in the file), **#239** (cron's hour/day-of-month/
month/day-of-week fields have zero range validation — only field count,
fence-break safety and minute granularity are checked). This slot has spent
seven nights over two months finding one field-level gap at a time
(`#104,#110,#151,#183,#215,#221,#227,#239`); tonight's research asks whether
the *class* can be closed at once.

## What's New

**Repo-local discovery (the most decision-relevant finding tonight, not a web
result):** this repo's own `devDependencies` already include `ajv@8.20.0` and
`ajv-formats@3.0.1`, and `scripts/check-edge-contracts.mjs` already uses
`Ajv2020({strict: true, allErrors: true})` in production governance tooling —
the exact SOTA tool for exhaustive JSON Schema validation is already sitting
in this repo's own toolchain, unused for `dream.config.json`.

**External SOTA (14 sources found; floor was 8; 6 dated within 12 months of
2026-12-20, floor was 3):**

| # | Source | Venue | Date | Grade |
|---|---|---|---|---|
| 1 | Zod v4 docs | Official docs | current | A |
| 2 | TypeBox (`sinclairzx81/typebox`) | Official repo | current | A |
| 3 | Ajv — already a devDependency here, already live in `check-edge-contracts.mjs` | Official pkg + verified local usage | current | A |
| 4 | OpenAI Agents SDK "Schema validation" guide | Official docs | current | A |
| 5 | Snyk Advisor — `zod` package health | Independent scanner | current | A/B |
| 6 | Yin et al., config-error empirical study | SOSP 2011 | 2011 | A |
| 7 | "Violet" specious-config detection | OSDI 2020 | 2020 | A |
| 8 | "Rethinking Software Misconfigurations in the Real World" | arXiv 2412.11121 | 2024-12 | B |
| 9 | InfoQ — Zod schema compilation (4.5) | Tech press on official changelog | 2026-10 | B |
| 10 | youngju.dev — Zod/Valibot/ArkType/TypeBox/Effect-Schema deep dive | Independent blog | 2026-05 | C |
| 11 | ArkType vendor micro-benchmark (14ns vs Zod 281ns) | Vendor | current | C |
| 12 | pkgpulse.com 1M-iter benchmark (Zod4 vs ArkType, 1.7×) | Blog benchmark | 2026 | C |
| 13 | `astahmer/typescript-runtime-typechecking-benchmarks` | Independent GitHub (type-check time, WIP) | 2025-10 | B |
| 14 | OX Security / Aikido / Socket.dev — `zod` package-health | Independent scanners, cross-checked | current | B |

**SOTA delta vs. the 2026-10-10 compiler-parity report**: that report scoped
itself to fence/span-breakout string validation only and explicitly did not
evaluate a schema-library migration. No material change in the *core*
approach (schema-based exhaustive validation has been mainstream practice for
years) — but Zod 4.5 added a compilation mode narrowing its historical speed
gap vs. Ajv (source 9, grade B, no independent grade-A number pins an exact
figure).

## Competitors

| System | Own config-schema validation | Grade |
|---|---|---|
| OpenHands | `config.toml` → Pydantic models; unknown keys in `[core]` only warn, not reject; a `ValidationError` in security/MCP sections is caught and the value is simply left unapplied rather than failing the load — the same "fails open" shape as this repo's own #227 | A/B |
| DSPy/GEPA | No confirmed exhaustive schema enforcement in GEPA's own config loading found; a `jsonschema` dependency exists only in an unrelated third-party skill package | C, unresolved — reported as a gap, not guessed |
| SWE-agent | A community fork ships `config/default.yaml`; no validation code found in what was fetched | C, unresolved |
| Sakana AI Scientist | Not directly researched this pass — reported as a gap, not guessed | N/A |
| AutoGPT lineage | Not directly researched this pass — reported as a gap, not guessed | N/A |
| **Positive contrast** — OpenAI Agents SDK (TS) | Defaults tool-parameter schemas to Zod with automatic strict mode; raw JSON Schema is accepted but degrades to `unknown`-typed values — i.e. the SDK itself treats "no precise schema" as a worse mode | A |

Net read: the one well-evidenced named competitor (OpenHands) exhibits exactly
dream-machine's own #227 failure shape. The one concrete positive exemplar
found defaults to the strict-schema approach examined below, in the same
ecosystem (TypeScript).

## 5 Candidates

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | External? |
|---|---|---|---|---|---|---|---|---|
| 1 | Status quo — keep hand-patching one field at a time | 2 | 1 | 5 | 3 | 2 | 5 | No |
| 2 | Rewrite schema in **Zod** (`z.strictObject` + `z.discriminatedUnion`) | 4 | 4 | 5 | 5 | 4 | 3 | Yes |
| 3 | Rewrite in **ArkType** | 3 | 3 | 4 | 3 | 2 | 2 | Yes |
| 4 | **Ajv + JSON Schema**, `additionalProperties:false`, reusing the pattern already live in `check-edge-contracts.mjs` — zero new dependency | 5 | 3 | 5 | 5 | 5 | 5 | Yes |
| 5 | Add a `fast-check` property-based fuzz-invariant harness on top of the existing validator (per open issue #215), no schema swap | 3 | 3 | 4 | 4 | 3 | 4 | Yes |

4 of 5 import an external technique (floor was 2). **Selected: #4.** Why the
others lost: **#1** is the exact pattern #227 already named as the problem —
it leaves the next unnamed field gap undiscovered until some future night
stumbles on it. **#2/#3** lose specifically on this repo's own stated
supply-chain discipline (dependency-audit CI gate, `security-adversarial`
scan surface): both add a net-new runtime dependency for a benefit (nicer
single-definition DX) that #4 gets almost entirely for free from a tool
*already present and already exercised in production governance code in this
exact repo*; ArkType additionally has no credible independent runtime
benchmark (every number found is vendor-reported or an unverifiable blog
post). **#5** loses only in scope: it catches more instances of the pattern
faster but doesn't make the bug class structurally impossible the way
`additionalProperties:false` does — it remains a good complementary follow-up,
not tonight's answer.

## Hypothesis (frozen, not yet implemented)

> Given `dream-machine`'s hand-rolled `validateConfig()`, when the top-level
> `DreamConfig` object is validated by an Ajv (JSON Schema draft 2020-12)
> schema with `additionalProperties: false` at every object level, an
> `enum`/object `anyOf` for `adrConvention`, and a `boolean` type for
> `autoMerge`, instead of individually-patched field checks, then the four
> concretely-named still-open structural gaps (#227 unknown-top-level-keys,
> #221 `adrConvention` string-literal exhaustiveness, #183 `autoMerge`
> boolean-type, #239 cron range validation) should close outright (#227,
> #221, #183) or mostly (#239 — plain JSON Schema syntax can't express numeric
> *range* without a custom format/keyword) in one schema definition rather
> than requiring N more one-off patches, subject to: 0 regressions on the
> 908-passing/2-skipped vitest suite and the 197/197 governance suite, no
> weakened accepted-value test case, and the committed `dream.config.json`
> continuing to validate unchanged.

Not implemented tonight (`MODE=RESEARCH-ONLY`) — this is the frozen claim a
future `compiler-parity` `IMPLEMENT` night would have to falsify or confirm.

## Pass 2 — Deepen (top 2: Ajv/JSON-Schema vs. Zod)

**Baseline**: the 4 named gaps above, measured directly from `config.ts`.
**Metric**: how many close under one schema with zero added per-field code;
whether a fifth, not-yet-discovered field-shaped gap becomes structurally
unrepresentable rather than merely undiscovered. **Win threshold** for a
future IMPLEMENT night: #227/#221/#183 closed outright, #239 closed ≥90%
(full range semantics need a short supplementary numeric check, disclosed —
not oversold as free), 0 regressions, no test weakened.

**Ajv mechanism**: `ajv.compile(schema)`; `additionalProperties:false`
directly closes #227; `enum:["3-digit","4-digit"]` as one `anyOf` arm closes
#221; `type:"boolean"` closes #183. Range (#239) needs a custom
`ajv.addFormat` or a short supplementary check — plain JSON Schema syntax
bounds shape, not numeric range. **Known Ajv gotcha**: `additionalProperties:
false` combined with `allOf`-composed schemas can wrongly reject keys from a
sibling `allOf` branch — the schema must be authored as one flat object, not
`allOf`-composed. **Production fit**: Ajv 8.x via `ajv/dist/2020.js` is
already proven working in this repo's Node 22/ESM toolchain today — zero new
toolchain work. **Residual gap**: plain JSON Schema has no native TS-type
generation; either the hand-written `DreamConfig` interface stays manually
synced (as now, now exhaustively validated) or a second small devDependency
(`json-schema-to-ts`) is added — the one place Zod has a structural edge.

**Zod mechanism**: `z.strictObject` rejects unknown keys per object;
`z.infer<>` derives the TS type from the same schema (no second
schema→TS step — a real advantage over Ajv). `z.discriminatedUnion` models
`AdrConvention` directly. **Cost**: a net-new runtime dependency with one
published CVE in its history (CVE-2023-4316, DoS, fixed 3.22.3 — not
disqualifying for a current pin, but a real audit-gate line item) for a
benefit this repo can get ~90% of for free from a tool already unused in
`devDependencies`.

## Pass 3 — Attack (adversarial critique of the selected candidate)

- **Already solved here?** No — confirmed by reading `config.ts`: no
  `additionalProperties`-style rejection exists for the top-level
  `DreamConfig` object; only the v2 sub-objects get it via `checkObjectShape`.
- **Falsifiable?** Yes — deterministic: `{...valid, unexpectedKey:1}`,
  `adrConvention:"5-digit"`, `autoMerge:"yes"` must all newly fail; the
  committed `dream.config.json` must still pass unchanged.
- **Gameable?** Yes, disclosed: `additionalProperties:false` only closes
  whichever object level the schema author explicitly marks — a future nested
  object added without that keyword silently reopens the hole while "looking"
  exhaustive. Mitigation for a future IMPLEMENT night: a governance test
  (matching this repo's own `test:governance` pattern) asserting every
  object-typed sub-schema in the compiled JSON Schema sets
  `additionalProperties:false`, rather than trusting the author by
  inspection.
- **Supply-chain surface**: zero new packages — `ajv`/`ajv-formats` are
  already committed `devDependencies`, already exercised in production
  governance tooling. This is the strongest point in its favor and the one
  that disqualifies Zod/ArkType/Valibot from being "free" by comparison.
- **Simpler alternative getting ~80% for less?** Yes, a real weakness not
  fully dismissed: generalizing the existing `checkObjectShape` helper
  (already used for the v2 sub-objects) to the top-level `DreamConfig`, plus
  three small targeted checks (#183 boolean, #221 enum, partial #239 range),
  is a ~20–30 line patch inside the *current* file — smaller than authoring a
  full parallel JSON Schema, at the cost of no single declarative source of
  truth and no future-proofing against the next unnamed field. A human
  reviewer should weigh this against the schema migration; this research does
  not resolve that trade-off in either direction.

## Evaluation Receipt

**not attempted: MODE=RESEARCH-ONLY** (STEP 1.5). No candidate diff was
written tonight; research supply is intentionally capped below what the
23-PR review backlog can absorb. This finding is filed to the implementation
backlog for a future `compiler-parity` night that draws `MODE=IMPLEMENT`.

## Darwin Results

`DARWIN=not-applicable` — no candidate was built tonight to evolve.

## Evidence

OBSERVATION (direct read of `packages/compile/src/config.ts`, all 459 lines;
confirmed `checkObjectShape`'s unknown-key rejection is wired only to
`researchDepth`/`implementationTrack`/`selfReview`, never the top-level
object; confirmed `adrConvention`'s string-literal branch at line 278 has no
validation; confirmed no `autoMerge` type check exists anywhere; confirmed
`cron` validation stops at field-count/fence-break/minute-granularity) →
OBSERVATION (`package.json` already lists `ajv@8.20.0`/`ajv-formats@3.0.1` as
devDependencies; `scripts/check-edge-contracts.mjs` already instantiates
`Ajv2020({strict:true, allErrors:true})` in live governance tooling) →
INFERENCE (cross-checked against 14 external sources, 6 within 12 months;
grade A/B sources for the Ajv-vs-Zod supply-chain trade-off, grade C vendor
numbers for raw speed, not used to justify the selection alone) → HYPOTHESIS
(frozen above) → DECISION (file to backlog, `evaluated=no`, no promotion
claim).

## Reward-Hack Check

**not attempted** — no candidate was evaluated tonight (RESEARCH-ONLY).

## Security Review

No security-sensitive code change tonight (pure research). The *selected*
future candidate (Ajv/JSON-Schema) is itself security-relevant in the right
direction: it adds zero new third-party runtime dependency (reuses an
already-audited devDependency), unlike the Zod/ArkType alternatives, which
would each add a new line item to this repo's own `npm audit`/dependency-audit
CI gate and `security-adversarial` supply-chain scan surface for a benefit
this repo can mostly get for free. No credential, network, or filesystem-scope
change is implied by anything researched tonight; `dream.config.json` remains
a committed, human-PR-reviewed file either way — a schema migration would
*tighten*, not loosen, what that file is allowed to contain.

## Scan Findings

- **config-schema**: the 4 named gaps above (#227/#221/#183/#239) are all
  config-schema-surface, all still open/unfixed on `main`, all independently
  confirmed live tonight by reading the current `config.ts`. No new,
  previously-unnamed field-shaped gap found tonight (checked `bonusModuli`,
  `ruosEvaluation`, `ledgerPath`, `branchPrefix` — all have adequate guards
  already).
- **golden-snapshots**: not touched tonight (no candidate built); the
  self-hosted compile output (`node packages/cli/dist/bin.js compile
  dream.config.json`) was exercised once already this session (STEP B,
  23086 bytes) with no drift from the committed template.

## Gist

`GIST=LOCAL` — `gh api gists` is refused by this session's network proxy
(confirmed again tonight, same as 2026-12-19/2026-12-14/etc.); no gist-creation
MCP tool is available. Full report committed at this file;
`/tmp/dream-gist-2026-12-20.md` holds the short-form summary used for the
issue body.

## Witness

```
report_sha256 : 897f41b486c8bd446f046c5e445d300410ef99534143a0d770d15244eda59a07
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : da48b40a959ca54ee75964337b85ae9b126f461ffa1d6aaf1e1d4c1e8e2c1b9b
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-20-compiler-parity-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

## Recommendation

`evaluated: not attempted — MODE=RESEARCH-ONLY (STEP 1.5), review backlog at
23 open unmerged dream/* PRs`. File this finding to the implementation
backlog; a future `compiler-parity` `IMPLEMENT` night should build candidate
#4 (Ajv/JSON-Schema `additionalProperties:false`) **or** the smaller
`checkObjectShape`-generalization alternative surfaced in Pass 3, and justify
whichever is chosen in the PR body against the trade-off disclosed there — not
another single-field patch. Separately and non-urgently, same observation as
2026-12-19: a human reviewing the 8 queued `routine-self-review` PRs
(`#199,#202,#204,#211,#217,#225,#233,#242`) and the 3 already-consolidated,
still-draft candidates (`#161,#189,#192`) would do more for this routine's
health than any further research night — `main` has been static at `71d607b`
since 2026-11-06 despite a lifetime `pipelineMergeRate≈0.575`.
