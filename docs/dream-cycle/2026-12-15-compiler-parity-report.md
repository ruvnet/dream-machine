# Compiler-Parity SOTA Report — 2026-12-15

## TL;DR

Tonight's rotation (slot 0, `DAYINT 20261215 % 5 = 0`): `DEEP=compiler-parity`,
`SCAN=config-schema,golden-snapshots`. No bonus deep-dive (`20261215 % 25 =
15`, `% 75 = 40`, neither 0). `EPOCHDAY=20802`, `% 7 = 5` — not a
self-review night.

**MODE=RESEARCH-ONLY** (STEP 1.5): 22 open `dream/*` candidate PRs tonight,
well over `implementationTrack.reviewBacklogLimit=6`. `main` is still frozen
at `71d607bea6608180b8c41980dc5386526d3f1f16` (2026-11-10, PR #209) — it has
not moved in 35 days. Of the non-`routine-self-review` drafts (`#161`,
`#189`, `#192`), **all three already carry a `dream-consolidate` marker for
tonight's exact SHA** from prior consolidation rounds (2026-11-10,
2026-11-18, 2026-11-23 respectively) — zero eligible. `ledger outcomes`:
`pipelineMergeRate=0.586`, `reviewBacklog=22`; `ledger backlog` (main's
`LEDGER.md` only): 1 item (`#18`). No new candidate opened tonight.

`validateConfig()` (`packages/compile/src/config.ts`) range-checks the
`cron` field's **minute** token only (`FIXED_MINUTE_RE`, 0–59, added by PR
#24 for the documented hourly floor). The other four fields — hour,
day-of-month, month, day-of-week — have **zero range validation**: any
non-whitespace token passes. Live-reproduced against `main@71d607b`:
`"0 25 * * *"` (hour 25), `"0 9 32 * *"` (day 32), `"0 9 * 13 *"` (month
13), `"0 9 * * 8"` (ambiguous weekday), `"0 9 1,99 * *"` (list containing
99) all validate `{ok:true,errors:[]}`. This matters beyond cosmetics:
`config.cron` is not just prose in the compiled prompt — `withDefaults(c).cron`
flows verbatim into `packages/schedule/src/index.ts:80` as the literal
`cron_expression` field of the real `/schedule`-routine creation body (the
same shape this session's own scheduling tool, `create_trigger`, accepts).
A malformed value here is not a markdown-rendering defect; it is a
malformed *real recurring trigger payload*.

**Checked non-duplicate.** Read in full: issue #221 (`adrConvention`
string-literal exhaustiveness, 2026-11-30, open/`EVALUATED=no`), #227
(`validateConfig` dispatch-table exhaustiveness framework, 2026-12-05,
open/`EVALUATED=no`), #215 (property-based fuzz harness proposal,
2026-11-25, open/`EVALUATED=no`), #184/issue #183 (`autoMerge` boolean,
open PR, not draft — in human review queue), #152 (`evaluatorEntrypoints`
shape, open PR, not draft — in human review queue), and merged PR #24
("enforce documented hourly cron floor" — minute field only). None of the
six touches hour/day-of-month/month/day-of-week range validation. This is
a new, unclaimed instance of the same "silently-wrong-default" defect class
every prior `compiler-parity` night has hardened elsewhere in this schema
(`adrConvention` #29/#79, blank fields #105, string-typing #111,
path/prefix emptiness #127, `buildStep`/`degradeOnWasmFailure` #143, the
fence-break injection class #165) — the one corner of `cron` itself that
was never finished.

## What's new (frozen hypothesis for a future IMPLEMENT night — not built tonight)

No code changed. `MODE=RESEARCH-ONLY` explicitly skips STEPS 5–14 (candidate,
baseline, real evaluation, critique, Darwin) per STEP 1.5 rule 2 — the
review backlog is 22/6 with no CONSOLIDATE-eligible draft. This finding is
filed to the implementation backlog (`evaluated=no`) for a future `IMPLEMENT`
night, same disposition as #215/#221/#227.

## Rotation / Ledger Check / Mode Selection detail

- `SESSION_COMMIT=71d607bea6608180b8c41980dc5386526d3f1f16`.
- Last 14 `LEDGER.md` rows on `main` read in full (file has 54 data rows
  total). Last real `main` row: 2026-10-28 (`daysSinceLastRow=48`,
  `ledgerStale=true` — expected: every intervening slot-0/1/2/3/4 night
  since has been either `CONSOLIDATE` (row lands on the refreshed PR's own
  branch) or `RESEARCH-ONLY` (row lands on a `dream/<date>-ledger` branch),
  and `main` genuinely has not merged anything in 35 days).
- Ground-truth GitHub check (`gh api search/issues`, not the CLI's
  unverified worst-case default): 42 `dream/*` PRs merged, 8 closed
  unmerged, 22 still open. `ledger signals --merged "<42 numbers>"
  --open-count 22`: `zeroMergeStreak=false`, `duplicateDirections=[]`,
  `lowScoreStreak=false`, `blockedEvalStreak=false`, `reviewBacklogSize=22`.
  `OPENROUTER_API_KEY` is set tonight (`LLM_EVAL=available`), but neither
  evaluator entrypoint (`bench`: `npm test`; `darwin`:
  `@metaharness/darwin`) makes a model call, so this is moot for
  tonight's (skipped) evaluation steps.
- **CONSOLIDATE eligibility (STEP 1.5 rule 1), checked PR-by-PR:** of 22
  open `dream/*` PRs: 7 are `routine-self-review` (draft
  `{233,225,217,211,204,202,199}`, excluded by rule); 2 are
  `dream/portfolio-*` branches (draft `{101,98}`, different PR shape,
  unbroken exclusion precedent since 2026-09-08); 10 are already out of
  draft — **ready-for-review** `{184,182,180,156,154,152,148,145,141,137}`
  — already past CONSOLIDATE/draft stage and sitting in the human review
  queue, untouched by this routine; leaving exactly 3 still-draft
  non-self-review candidates: `{192,189,161}`. All three already carry
  `<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->`
  from an earlier night (2026-11-23 / 2026-11-18 / 2026-11-10
  respectively — verified by reading each PR's comment thread, not
  inferred). Since `main` has not advanced past that exact SHA, none is
  eligible for a *fresh* consolidate round tonight — **zero eligible**.
- → **MODE=RESEARCH-ONLY** (STEP 1.5 rule 2: open ≥ 6, none eligible). Per
  rule: "Run STEPS 2–4 and 15–18 ... open no PR ... record the finding with
  `evaluated=no`."
- **Learning-signal judgment call, disclosed.** `ledger signals`'
  `duplicateDirections` cannot see this: three consecutive
  `compiler-parity` RESEARCH-ONLY nights (2026-11-25 #215, 2026-11-30 #221,
  2026-12-05 #227) each produced a *different* unimplemented finding on
  this same surface, because their ledger rows live on unmerged
  `dream/<date>-ledger` branches invisible to a `main`-checkout `ledger
  backlog` read — the same survivorship-bias blind spot STEP 1.5 names for
  CONSOLIDATE extends to RESEARCH-ONLY's own output. This is a real,
  structural, **already-filed** pattern (issue #203, 2026-11-05,
  "CONSOLIDATE has no exit while the review backlog never clears"; draft
  self-review PR #204 open against it) — not re-filed again tonight to
  avoid piling a fourth near-duplicate meta-issue onto an already-9-deep
  open self-review queue (`#199,#202,#204,#211,#217,#225,#233`, all still
  draft/unreviewed). Considered rotating tonight's `DEEP` to the next slot
  (`ledger-signals`) under STEP 1.1's "finding repeated in ≥3 prior nights"
  signal; decided against it because the *specific* findings (#215's fuzz
  proposal, #221's `adrConvention` gap, #227's dispatch-table proposal) are
  not literally the same finding repeated, and the systemic cause is
  already tracked by #203/#204 — rotating would not add new information,
  it would just change which already-stuck surface I failed to unstick.
  Staying on the deterministic slot-0 rotation and finding a genuinely new,
  non-duplicate `compiler-parity` instance (above) seemed the better use of
  tonight's protected research budget. Disclosed here so a future
  self-review night can judge whether that call was right.

## Deep Dive — full technical detail

`packages/compile/src/config.ts:126–127`:

```ts
const CRON_RE = /^(\S+\s+){4}\S+$/;
const FIXED_MINUTE_RE = /^(?:[0-9]|[1-5][0-9])$/;
```

`validateConfig()` (lines 207–218):

```ts
if (typeof config.cron !== 'string' || !CRON_RE.test(config.cron.trim())) {
  errors.push('cron must be a 5-field expression');
} else {
  checkNoFenceBreak(config.cron.trim(), 'cron', errors);
  const [minute] = config.cron.trim().split(/\s+/);
  if (!FIXED_MINUTE_RE.test(minute)) {
    errors.push('cron minute field must be a single value from 0 to 59; minimum interval is 1 hour');
  }
}
```

`CRON_RE` only guarantees "5 whitespace-separated non-whitespace tokens" —
it says nothing about what's *inside* each token beyond the first. Only
`minute` (token 1) is pulled out and range-checked. Tokens 2–5 (hour,
day-of-month, month, day-of-week) are accepted as any non-whitespace
string, including out-of-range integers, negative numbers, or nonsense.

**Live repro** (`node -e`, against `main@71d607b`'s built
`packages/compile/dist/config.js`, using this repo's own
`dream.config.json` as the valid base and overriding only `cron`):

| Input `cron` | Field | Expected | `validateConfig()` result |
|---|---|---|---|
| `"0 25 * * *"` | hour=25 | reject (valid range 0–23) | `{ok:true,errors:[]}` |
| `"0 9 32 * *"` | day=32 | reject (valid range 1–31) | `{ok:true,errors:[]}` |
| `"0 9 * 13 *"` | month=13 | reject (valid range 1–12) | `{ok:true,errors:[]}` |
| `"0 9 * * 8"` | weekday=8 | reject or alias-to-0 explicitly (valid range 0–7, 7≡Sunday per POSIX) | `{ok:true,errors:[]}` |
| `"0 9 * * -1"` | weekday=-1 | reject | `{ok:true,errors:[]}` |
| `"0 9 1,99 * *"` | day list w/ 99 | reject (each list member must be 1–31) | `{ok:true,errors:[]}` |

Every case: `ok:true`, zero errors, zero warnings — the malformed config
compiles and would be accepted by `dream-machine schedule` without any
diagnostic.

**Downstream consequence, confirmed by reading (not just grepping)
`packages/schedule/src/index.ts`:**

```ts
export function buildRoutine(config: DreamConfig, opts: ScheduleOptions = {}): RoutineBody {
  const c = withDefaults(config);
  ...
  return {
    name: opts.name ?? routineName(config.repo),
    cron_expression: c.cron,          // <-- line 80, verbatim, unvalidated beyond minute
    enabled: true,
    ...
  };
}
```

`withDefaults()` only `.trim()`s `cron` (`config.ts:405`) — it does not
re-validate. `buildRoutine()`'s output (`RoutineBody`) is documented in the
package's own header comment as "the same body shape ... ready for an
automated POST once a callable scheduling API is confirmed" and is, today,
pasted by a human into the `/schedule` slash command or an equivalent
`RemoteTrigger`/`create_trigger`-shaped call (see
`scheduleInstructions()`). Both of those real scheduling surfaces accept a
`cron_expression` string; what each does with an out-of-range field is
scheduler-specific and not controlled by this package at all once it's
emitted — anywhere from an outright creation error (best case, loud) to a
cron-library-specific reinterpretation of the malformed field (silent,
divergent from the authored intent — see Competitors below for precedent
of exactly this happening in deployed systems).

**Scope check — not claiming this touches every cron edge case.** POSIX
`crontab(5)` lets day-of-month and day-of-week each independently be a
single value, `*`, a comma-list, a dash-range, or a `/`-step (e.g. `1-5`,
`*/15`, `1,15,30`). `CRON_RE`'s `\S+` already accepts all of that *opaquely*
for every field; a correct range-check fix must range-check each
comma/dash/step component, not just reject anything non-numeric (a naive
`/^\d+$/` check would wrongly reject this repo's own hypothetically valid
`*/4` or `1-5` usage, even though today's actual `dream.config.json` only
ever uses `"0 9 * * *"`, all plain wildcards/single-values). This is a
larger diff than the minute-only fix (PR #24) and is exactly why it is
being filed to the backlog rather than hand-waved as a one-line change — a
real implementation must decide, up front, how far to support list/range/
step syntax across 4 fields, which the frozen hypothesis below scopes
explicitly.

## Hypothesis (frozen before implementation; not amended after)

> Given `dream.config.json`'s `cron` field, whose only sub-field range
> check today is the minute token (0–59, PR #24), when `validateConfig()`
> is extended to range-check the remaining four fields — hour (0–23),
> day-of-month (1–31), month (1–12), day-of-week (0–7, with 7 aliased to
> Sunday per POSIX `crontab(5)`) — applied to every comma-separated member
> of a field (honoring existing list/range/step syntax: a `-` range or
> `/` step component checked at both of its own numeric endpoints, a bare
> `*` always accepted), then a malformed value in any of those four fields
> should produce a structured `ValidationResult` error instead of silently
> compiling `ok:true` and flowing unchanged into
> `packages/schedule/src/index.ts`'s `cron_expression` — the literal
> payload this routine's own `/schedule` creation path (and the
> `create_trigger`/`update_trigger` tool surface it mirrors) would submit
> to create or update a real recurring trigger — subject to: zero behavior
> change for any currently-valid value (including this repo's own
> self-hosted `"0 9 * * *"`), zero regression in the existing test suite or
> golden snapshots, and the fix must not narrow any list/range/step token
> that is syntactically well-formed and numerically in-range.

Not modified after freezing; no evaluation was begun tonight to modify it
against (`MODE=RESEARCH-ONLY`).

## Evaluation Receipt

`EVALUATED=no`. `MODE=RESEARCH-ONLY` (STEP 1.5) explicitly skips STEPS
5–14 — no candidate diff was authored, so there is nothing for the real
evaluator (`npm test`) to run *against a diff* tonight. Context-only
control-plane probe, run live against `main@71d607b` before any research
began:

- `npm ci && npm run build`: clean, 8 packages (`witness`, `ledger`,
  `compile`, `schedule`, `memory`, `dream-machine` (cli), `edge-contracts`,
  `edge-sim`), **0 wasm/NAPI degradation**.
- `node packages/cli/dist/bin.js version` → `0.2.0-next.3`.
- `npm test` (= `vitest run && npm run test:governance`, this repo's own
  `evaluatorEntrypoints.bench`), run in full tonight: **vitest 908 passed
  / 2 skipped (910), 28/28 files**; **governance (`node --test
  scripts/*.test.mjs`) 197/197 passed, 0 failed**. 0 regressions possible
  to claim either way — no candidate diff exists tonight for these to be
  a before/after measurement against; this is a plain context probe.
- `npm run lint` / `npm run typecheck`: not run tonight (no candidate diff
  to lint/typecheck; would be identical to `main`'s own clean state).
- Self-hosted `dream.config.json` compiles byte-identical across two
  consecutive `dream-machine compile` invocations tonight (diff: empty) —
  confirms `compile()` is still deterministic and this report's own
  "tonight's instructions" (`/tmp/tonight-prompt.md`) matches the
  checked-in config.
- `ls packages/compile/src/__snapshots__` confirms the golden-snapshot
  directory exists and was not touched tonight (no candidate diff).

## Darwin Results

`DARWIN=not-applicable` — RESEARCH-ONLY mode builds no candidate diff
tonight; Darwin only ever operates on an existing candidate (STEPS 5–14
are skipped by STEP 1.5 rule 2).

## Evidence

OBSERVATION (full re-read of `packages/compile/src/config.ts`, lines
126–356, every field cross-referenced against `DreamConfig`'s 18 top-level
fields) → OBSERVATION (`cron`'s minute-only range check, PR #24, confirmed
via `git log`/report history) → OBSERVATION (live repro, 6 malformed
`cron` inputs against `main@71d607b`'s built `config.js`, all
`{ok:true,errors:[]}`) → OBSERVATION (`packages/schedule/src/index.ts:80`
read in full: `c.cron` flows into the real `cron_expression` field,
unrevalidated by `withDefaults()`) → INFERENCE (this is a new,
non-duplicate instance of the established "silently-wrong-default"
defect class, scoped to a field this schema's own doc comment calls out
as safety-relevant: "Minimum interval 1 hour") → INFERENCE (distinguishing
this from #221/#227/#215 by direct re-read of all three issue bodies in
full) → HYPOTHESIS (frozen above) → DECISION (defer implementation;
`evaluated=no` to the backlog, same disposition as the three preceding
RESEARCH-ONLY nights on this surface).

No MEASUREMENT (in the Grade-A "ran the real evaluator against a diff"
sense) is taken or claimed tonight — the live-repro table above is an
OBSERVATION against `main`'s current, unmodified behavior, not a
before/after measurement.

## Reward-Hack Check

N/A in the usual (diff-auditing) sense — no candidate diff, no benchmark,
no threshold was touched or could be gamed tonight. The one self-check
applied to the *finding itself*: before writing it up, I verified the
defect by reading `packages/schedule/src/index.ts` end-to-end rather than
assuming severity from the field name alone — the alternative, weaker
claim ("cron is just prose in the compiled prompt, like #164's other
fields") would have been wrong and was explicitly checked against and
ruled out.

## Security Review

Not an injection vulnerability in the classic sense — `dream.config.json`
is committed, reviewed source, not attacker-supplied runtime input, and no
PoC here demonstrates code execution or privilege escalation. The relevant
framing, grounded in 2026 agentic-security research (see Competitors):
scheduled-task state is an increasingly documented persistence/control
channel for AI agents generally — Zenity's 2026 OpenClaw research showed an
agent instructed to create a scheduled task that re-injects
attacker-controlled logic on every fire, and the Cloud Security Alliance's
March 2026 "Agent Commander" note documents "scheduled task injection" as
one leg of a seven-stage cross-agent "promptware" kill chain. This repo's
own `dream.config.json` is exactly the kind of artifact a malicious or
careless PR could corrupt (it already modifies this routine's *own*
authoritative control prompt, per PR #165's prior finding), and tonight's
gap means such a PR could also silently corrupt the *real schedule* this
system runs on, with zero validation error raised anywhere in the pipeline
(`validateConfig` → `compile` → `schedule` → paste-in). The eventual fix
is a pure narrowing of acceptance (can only newly reject previously
silently-wrong input, never accept something new) — same low-risk profile
as every merged precedent on this surface (`adrConvention` #29,
`bonusModuli` #79, blank-field #105, etc.). No new I/O, credential, or
network surface would be introduced.

## Scan Findings

**config-schema** — confirmed the finding above via a full field-by-field
re-read of `validateConfig()`/`validateV2()` against every one of
`DreamConfig`'s 18 top-level fields; no other previously-unguarded field
was found tonight (`autoMerge` already claimed by open PR #184;
`evaluatorEntrypoints` shape already claimed by open PR #152; adjacent
meta-findings `#215`/`#221`/`#227` read in full and confirmed non-
overlapping with this specific finding).

**golden-snapshots** — clean build, 0 wasm/NAPI degradation; self-hosted
`dream.config.json` compiles byte-identical to tonight's own driving
prompt (`/tmp/tonight-prompt.md`, verified by running `compile` twice and
diffing); `packages/compile/src/__snapshots__/` not touched tonight (no
candidate diff).

## Competitors (how other systems validate schedule/cron-shaped config, and how agentic systems treat scheduled state as a security surface)

| System | Handling | Grade |
|---|---|---|
| POSIX / Vixie `crontab(5)` (man7.org, OpenBSD, Debian cron man pages) | Normative field ranges this finding is scoped to: minute 0–59, hour 0–23, day-of-month 1–31, month 1–12, day-of-week 0–7 (7≡Sunday, a documented extension beyond strict POSIX 0–6); day-of-month/day-of-week are OR'd, not AND'd, when both are restricted — a real subtlety an eventual fix must not get wrong even though this repo's schema doesn't currently combine them | A (spec/reference man pages) |
| `node-cron` (GitHub PR #937, merged Jan 2025) | Removed a function that **silently rewrote** invalid expressions (e.g. `0 0 30 FEB *` → `0 0 1 FEB *`) and made the library throw instead — the exact "silently-wrong-default" failure mode this finding identifies, independently confirmed in a different, widely-used cron library | A (merged upstream fix, reproducible from the PR diff) |
| `croniter` (GitHub issue, maintainer response) | Documented, deliberate quirk: day=0/month=0 alias to 1 rather than erroring (`'0 0 0 0 0'` silently resolves to Jan 1) — maintainers call this expected/historic behavior, not a bug to fix. Cited as a cautionary counter-example: "silent aliasing instead of a range error" is a real, shipped design choice this finding's fix must consciously avoid repeating | B (GitHub issue + maintainer reply, single-source but directly on-point) |
| Atlassian Jira (`JRASERVER-44857`) | Independent report of the identical failure class in a completely different product's cron UI: "some invalid cron expressions are accepted, sometimes with unexpected results" — cross-industry recurrence of this exact defect shape | B (vendor issue tracker, cross-checked against the node-cron precedent) |
| `cron-utils` (Java) — CVE-2020-26238 / CVE-2021-41269 | Unvalidated/mishandled cron-expression parsing in a library used to validate *untrusted* cron input led to a 9.8-critical EL-injection RCE and a second info-disclosure CVE from echoing raw malformed input in error messages. Not directly applicable (this repo's `cron` isn't attacker-controlled at parse time), but establishes that "a cron string reaching a real scheduler without being range/shape-validated" is a CVE-grade concern in at least one prior real system, not a theoretical one | A (NVD/GHSA, CVSS 9.8) |
| GitHub Actions `schedule:` trigger | Confirmed via a real failed-workflow log: a malformed cron attribute is rejected loudly at workflow-parse time ("invalid cron attribute"), not silently accepted — the fail-closed behavior this finding's fix should match, rather than GitHub's separately-documented "valid but never fires" gotcha (`* * * * *` is syntactically fine but not a useful schedule, a different problem this finding does not address) | B (observed workflow-run log + third-party guides, not official docs directly) |
| `cron-validate` / `cronosjs` / `@polyseam/cronx` (npm, current 2026 snapshots) | Standalone validator libraries exist with configurable per-field range presets (`npm-node-cron`, `aws`, custom) specifically because the common cron *parsers* (`cron-parser`, `node-cron`) don't all enforce ranges by default — precedent for "validation is a separate, explicit concern from parsing," which is exactly this repo's own `validateConfig()`/`compile()` split | B (package registries/socket.dev snapshots, cross-checked across 3 independent packages) |
| Sakana AI / Darwin Gödel Machine (ICLR 2026, arXiv:2505.22954) | Self-modifying coding agent; empirically validates every self-change against coding benchmarks (not a proof), under sandboxing + human oversight. No documented analogue to a schedule/cron config surface — DGM's "control channel" is its own code archive, not an external cron-shaped config file, so it offers no direct technique to import here, only a general validate-before-trust posture this finding already follows | A (peer-reviewed paper + ICLR 2026 listing) |
| OpenHands (`openhands/core/config`, pydantic-based) | Catches `pydantic.ValidationError` per TOML section and **logs + skips** the bad section rather than failing the whole load — a *softer* failure mode than this finding's proposed hard validation error; worth noting as a "none" row of sorts: OpenHands' config loader would not have caught this exact gap either, since pydantic's own field types (not custom range validators) are what it relies on, and a cron-like string field would need the same hand-written range check this finding proposes, pydantic or not | B (source mirror of the official config loader) |
| OpenClaw scheduled-task persistence (Zenity, 2026) / CSA "Agent Commander" promptware C2 note (Mar 2026) / LivePI IPI benchmark (UPenn, arXiv:2605.17986, May 2026) | Establish, as a live 2026 research theme, that scheduled-task state is a documented AI-agent control/persistence channel worth defending — not a cron-validation technique per se, but the motivating context for why this repo's own schedule-emitting config deserves the same validation rigor already given to its prompt-rendering fields (#164/#165) | A/B (vendor research notes + one UPenn benchmark paper; none is itself about cron-field validation, all are about scheduled-state-as-attack-surface) |

**Research-depth floors** (`dream.config.json`'s `researchDepth`):
`minPrimarySources=8` — **10 distinct primary sources** cited above (POSIX
crontab(5) man pages; node-cron PR #937; croniter issue; Jira
JRASERVER-44857; cron-utils CVE-2020-26238/CVE-2021-41269; GitHub Actions
schedule-trigger behavior; cron-validate/cronosjs/cronx npm registry
snapshots; Sakana/DGM ICLR 2026 paper; OpenHands config source; the
OpenClaw/Zenity+CSA+LivePI scheduled-state-as-C2 cluster, counted as one
row but three independently-dated sources) — floor met.
`minRecentSources=3` — **5 sources dated within 12 months of 2026-12-15**
(DGM ICLR 2026 listing; Zenity OpenClaw 2026 research; CSA "Agent
Commander" note, March 2026; LivePI benchmark, arXiv:2605.17986, May
2026; cron-validate/cronosjs npm registry snapshots dated 2026) — floor
met. `externalCandidates=2` — candidates #1 and #3 both import an
external technique (the POSIX spec + prior-art precedent, and a
third-party validator library, respectively) — floor met.

**A "none" row, explained.** No competitor row proposes exactly this
fix (POSIX-range-grounded, in-house, zero-new-dependency validation of a
custom JSON schema's cron field) because none of the surveyed systems has
this repo's specific shape: a hand-rolled config compiler whose only
output is a literal prompt-and-schedule payload for an autonomous agent to
submit verbatim. The closest technique import is methodological, not
code: ground the four new range checks in the external POSIX `crontab(5)`
specification (as PR #24 already did for the minute field, and as the
`node-cron`/Jira precedents show is the difference between "throws" and
"silently wrong") rather than inventing ad hoc bounds.

## Candidates (5, scored 1–5 per dimension; fit/novelty/testability/measurability/production-value/reviewability)

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | **(selected)** Range-check hour/day-of-month/month/day-of-week per POSIX `crontab(5)`, applied per list/range/step component, grounded explicitly in the external spec (imports a technique: the formal POSIX range table + the `node-cron`/Jira precedent for fail-closed-not-silent) | 5 | 4 | 5 | 5 | 5 | 5 | **29** |
| 2 | Hand-written internal range checks with ad hoc bounds, no explicit external grounding (same mechanism as #1 but not framed against the POSIX spec or precedent literature) | 5 | 3 | 5 | 5 | 4 | 5 | 27 |
| 3 | Replace `CRON_RE`/`FIXED_MINUTE_RE` with a third-party validator library (`cron-validate`/`cron-parser` strict mode) — imports an external dependency, not just a technique | 3 | 4 | 4 | 4 | 3 | 3 | 21 |
| 4 | Add a semantic "impossible date" check (e.g. day-of-month 31 combined with month February can never fire) on top of range checks | 4 | 4 | 3 | 3 | 3 | 3 | 20 |
| 5 | Narrow, `cron`-only property-based fuzz harness (fast-check), generating random field combinations and asserting round-trip validity | 3 | 2 | 4 | 4 | 2 | 4 | 19 |

Candidates #1 and #3 both import an external technique (floor:
`researchDepth.externalCandidates=2`, met). **Selected #1** (top score,
29/30): it is not internal-only (it imports the POSIX range spec and the
node-cron/Jira "fail closed, don't silently rewrite" precedent as its
design principle), scores highest on every dimension except raw novelty
(tied with #3/#4), and — unlike #3 — adds zero new runtime dependency to a
package (`@dream-machine/compile`) whose own design principle, stated by
the 2026-11-25 report (#215)'s Security Review, is "stay a pure function
(string in, string out), no network/exec." #3 lost on reviewability and
production-value specifically because of that dependency-surface cost,
not because the technique itself is unsound. #4 lost on testability/
reviewability — correctly detecting "day 31 + February" requires either a
real calendar library or careful hand-rolled leap-year logic, a
meaningfully larger and more bug-prone diff for a comparatively rare
misconfiguration. #5 lost for overlapping (not duplicating) backlog item
#215, which already proposes the broader, `compile()`-wide version of the
same idea.

## PASS 2 — Deepen (top 2: #1 and #3)

**#1 (selected).** Algorithm: for each of the 4 remaining fields, split on
`,`; for each comma-member, if it contains `/` split into
base-and-step (step must be a positive integer, no fixed upper bound
beyond the field's own range since e.g. `*/60` for minute is syntactically
legal though useless); the base is either `*` (always valid) or a
`-`-range (check both endpoints) or a bare integer (check once). Complexity:
O(field length) per field, negligible — this runs once per `compile()`/
`validateConfig()` call, not in a hot loop. Reported numbers: none to
report (no benchmark; this is a correctness check, not a performance
one). Failure modes: (a) getting the day-of-week 0–7 dual-Sunday aliasing
wrong (rejecting a valid `7` or silently remapping it instead of just
accepting it as the POSIX-legal alias of `0`); (b) accidentally tightening
behavior for a currently-valid but unusual value this repo doesn't use
today (mitigated by the frozen hypothesis's explicit "must not narrow any
list/range/step token that is syntactically well-formed and numerically
in-range" clause). Production constraint: must stay a pure function with
no new dependency, matching every merged precedent on this surface.

**#3 (runner-up).** Algorithm: delegate to `cron-parser`'s (or
`cron-validate`'s) own parser/validator, catching its thrown error (or
reading its boolean `validate()`) and translating it into this repo's
`ValidationResult` shape. Reported numbers: `cron-parser` 5.x documents a
`strict` mode (rejects combined day-of-month+day-of-week, among other
rules) per its own README (unpkg mirror, no dated changelog found).
Complexity: same order, delegated to the library. Failure modes: (a) a
supply-chain/version-pinning burden this repo doesn't currently carry for
`@dream-machine/compile` (every other package in this monorepo appears
dependency-light by design, per a spot grep of `package.json` files);
(b) the library's own error-message text becomes this repo's user-facing
validation error, coupling `validateConfig()`'s output to an external
package's wording and versioning. Production constraint: adds exactly the
kind of new dependency the 2026-11-25 report's Security Review
recommended against for this package.

## PASS 3 — Attack (independent critic read against #1)

- **Already solved here?** No — confirmed via live repro above; no merged
  or open PR touches these four fields' ranges.
- **Falsifiable?** Yes — the live-repro table is directly reproducible by
  anyone with this repo checked out, no special access needed.
- **Gameable?** The most likely reward-hack shape for a future IMPLEMENT
  night: adding a check that only rejects the exact strings used in this
  report's repro table (`"25"`, `"32"`, `"13"`, `"8"`, `"-1"`, `"99"`)
  rather than a real range check — the frozen hypothesis's explicit
  numeric bounds (0–23 / 1–31 / 1–12 / 0–7) are written precisely to make
  that distinguishable: a real fix must also reject untested values like
  `"24"` (hour) or `"0"` (month), which this report did not include in its
  repro table on purpose, as a held-out check for whoever implements it.
- **Leaks evaluation data?** N/A — no benchmark/corpus exists for this
  finding to leak against.
- **Simpler alternative?** Candidate #3 (delegate to a library) is simpler
  code but not simpler *in the dimension that matters here* — it trades a
  ~30-line pure-function diff for a new dependency in a package explicitly
  designed to avoid one.
- **Survives scale/adversarial input?** The comma/dash/step decomposition
  in PASS 2's algorithm sketch must be checked against pathological inputs
  (empty components from a stray `",,"`, a `/0` step, deeply nested
  `1-5-10` which is not valid cron syntax and should be rejected as
  malformed rather than crash) — flagged explicitly as implementation
  risk, not resolved tonight (no candidate diff exists to stress-test).
- **Verdict:** survives the attack as a *research finding*; the
  gameability and pathological-input risks above are written into the
  frozen hypothesis and this section precisely so a future IMPLEMENT
  night's own independent critic has a documented bar to hold the eventual
  diff to.

## Gist

`GIST=LOCAL` — both gist-creation paths attempted and confirmed blocked
tonight: `gh gist list`/`gh gist create` fail at the GraphQL-porcelain
proxy boundary (`"GitHub GraphQL is not available from Claude Code
sessions"`), and a direct REST fallback (`gh api gists -X POST`) returns
`"Gist writes are not permitted through this proxy."` — a different,
more specific block than prior nights' `GH_TOKEN`-invalid report, but the
same net effect. `FALLBACK=false` (`gh api` itself works fine for
issues/PRs; this is gist-specific). Full report committed as the durable
artifact at `docs/dream-cycle/2026-12-15-compiler-parity-report.md` on
branch `dream/2026-12-15-ledger` (see STEP 25 below for why it's on a
ledger-only branch, not a candidate PR).

## Witness

```
report_sha256 : 4fb4b7bd61f984097d4ec7d0309a7b72b7f574a885f842e1d7e11d47a7b36a6e
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : c90fa74c1d19023a7f9b1fad1e6a1d45d20bd44fd16a4ac1d7adba22f462d5aa
```

Reproduce (5 steps, coreutils + this repo's own CLI):

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-15-compiler-parity-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

`report_sha256` is computed over this file's canonical bytes — everything
before this `## Witness` heading (see `@dream-machine/witness`'s
`report-witness` module, issue #112) — bound to `session_commit` via
`witness = sha256(report_sha256 + session_commit)`.
