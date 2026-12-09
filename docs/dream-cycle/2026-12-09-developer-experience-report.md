# Developer Experience SOTA Report — 2026-12-09

## MODE

`MODE=RESEARCH-ONLY` (STEP 1.5). 21 open `dream/*` candidate PRs tonight
(≥ `implementationTrack.reviewBacklogLimit=6`), live-counted via
`gh api repos/ruvnet/dream-machine/pulls?state=open` filtered to
`head.ref` starting `dream/`. Checked every still-draft, non-`routine-self-
review`, non-portfolio candidate in `created_at` order for CONSOLIDATE
eligibility: #161 (2026-10-09), #189 (2026-10-16), #192 (2026-10-17) each
still assert `ACCEPT` in their own Evaluation Receipt, but each already
carries a `<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->`
marker for tonight's exact default-branch SHA — `main` has not advanced
since 2026-11-10/#209 (confirmed: `git rev-parse HEAD` == that SHA tonight).
No eligible draft exists → RESEARCH-ONLY: STEPS 2-4 and 15-18 run; no
candidate, no evaluation, no PR. The finding below is recorded
`evaluated=no` and enters the implementation backlog for a future
`IMPLEMENT` night.

Ground truth via `gh api pulls?state=all` (71 `dream/*` PRs ever opened):
42 MERGED / 8 CLOSED-unmerged / 21 OPEN → `pipelineMergeRate = 42/71 =
0.596`. `ledger signals --merged <42 nums> --open-count 21`:
`zeroMergeStreak=false`, `duplicateDirections=[]`, `lowScoreStreak=false`,
`blockedEvalStreak=false`, `ledgerStale=true`, `daysSinceLastRow=42` (last
row 2026-10-28 — `main`'s `LEDGER.md` is blind to 42 days of CONSOLIDATE/
RESEARCH-ONLY activity that landed only on PR/ledger branches, the same
already-tracked blind spot as issues #61/#89/#214). `ledger backlog` (same
fate lists) returns exactly one still-open entry (#18, 2026-08-18,
`accept-closed-unmerged`) — the real backlog is far larger (issues
#214/#220/#226 among others) but invisible to this command because their
ledger rows never reached `main`. `OPENROUTER_API_KEY` is present tonight
(`LLM_EVAL` not blocked), but this finding needs no model call to establish
or test.

## TL;DR

`packages/cli/src/index.ts`'s `parseArgs()` accepts **any** `--whatever`
token and stores it in the parsed `flags` object — there is no check,
anywhere in this file, of a flag name against a known/allowed set for the
command being run. A **typo'd flag name is therefore indistinguishable from
an omitted one**, silently, on every single command, with zero error. Live-
reproduced tonight against the real built CLI (commit `71d607b`):

```
$ node packages/cli/dist/bin.js compile dream.config.json --otu /tmp/x.md
[...full compiled prompt printed to stdout...]   # exit 0, /tmp/x.md never created
$ node packages/cli/dist/bin.js init --rpeo acme/widgets
{ "repo": "owner/name", ... }                     # exit 0, silently ignored --rpeo
$ node packages/cli/dist/bin.js ledger append --path /tmp/scratch-ledger.md \
    --date 2026-12-09 --deep test --finding x --verdcit ACCEPT
appended row to /tmp/scratch-ledger.md (verdict=INCONCLUSIVE)   # exit 0
```

The third case is the sharp one. `ledger append`'s `--verdict` flag defaults
to the string literal `'INCONCLUSIVE'` when absent
(`packages/cli/src/index.ts:419`), and `'INCONCLUSIVE'` is itself a member
of the `VERDICTS` enum the command already validates against
(`VERDICTS = ['ACCEPT','REJECT','INCONCLUSIVE']`,
`packages/ledger/src/index.ts`). So the existing validation
(`if (!VERDICTS.includes(row.verdict))`) **cannot** catch this failure
mode by construction: a fallback value that happens to be a valid enum
member defeats downstream enum validation, silently. This is not a
hypothetical — `docs/dream-cycle/LEDGER.md` is this self-hosting repo's
own single most durable cross-night memory artifact, and `ledger append`
is the exact command this nightly routine itself calls (STEP 25) to write
to it every single night it runs, including tonight.

## What's new since the last developer-experience report (2026-12-04, issue #226)

2026-11-24 (#214) catalogued *value*-validation gaps (`stringFlag()` rollout,
9/22 call sites still unguarded, 3 producing uncaught crashes). 2026-11-29
(#220) and 2026-12-04 (#226) both concern color/ANSI handling (`NO_COLOR`/
TTY detection; raw ANSI/control bytes from ledger content reaching the
terminal, CWE-150). None of the three inspects flag-*name* validation — all
three assume the flag was correctly typed by the user and look at what
happens to its *value*. Tonight is the first developer-experience night to
ask "what happens when the flag name itself is wrong," which turns out to
be a disjoint, repo-wide gap underneath all of them: #214's own
`stringFlag()` fix, once fully rolled out, would still accept `--otu` as
silently meaning "flag absent" — fixing flag-*value* handling does nothing
for flag-*name* typos.

## Research — PASS 1: DISCOVER

Primary-source floor: **10 sources found** (≥ the 8 floor). Recency floor
(≥3 within 12 months of 2026-12-09, i.e. since ~2025-12-09): **not met,
disclosed not hidden** — this is a long-settled, stable area of CLI
parsing-library design; every canonical/official source found is either
undated (current stable API/docs, no publication timestamp) or explicitly
older than 12 months. One source (#9) describes current-era behavior in
this same tooling ecosystem but its exact publication date could not be
independently confirmed, so it is graded B and *not* counted toward the
recency floor rather than asserted as recent without evidence.

| # | Source | Venue / type | Date | Grade |
|---|---|---|---|---|
| 1 | Node.js official docs, `util.parseArgs()` | Official Node.js API docs (`nodejs.org/api/util.html`) | current stable API, undated | **A** — official, reproducible on the exact Node 22 runtime this session runs on. `strict` defaults to `true`; an unrecognized option throws `ERR_PARSE_ARGS_UNKNOWN_OPTION`. Notable: this repo's own hand-rolled function has the *identical name* (`parseArgs`) on the *identical runtime*, yet implements the opposite default. |
| 2 | `@pkgjs/parseargs` (Node.js org reference/prototype implementation) | Official Node.js org GitHub repo | pre-stabilization reference impl, undated | **A** — official, confirms the `strict:true` default semantics and dedicated error code later stabilized into (1). |
| 3 | Click (Python, Pallets) | Official framework docs (`click.palletsprojects.com`) | current, undated | **A** — reproducible: every option must be declared; an unknown one raises `No such option: '--x'`. Strict by construction, no escape hatch needed. |
| 4 | clap (Rust) | Official crate docs (`docs.rs/clap`) | current 4.x line, undated | **A** — reproducible: default behavior on any unrecognized argument is `error: unexpected argument`. GitHub issues #4379/discussion #5565 dispute only wording, never the fact that it errors. |
| 5 | Cobra / pflag (Go) | Official source (`pflag`'s `flag.go`) + Cobra docs | current, undated | **A** — default is `unknown flag: --x`; permissive parsing exists only as an explicit, separately-named opt-in (`pflag.UnknownFlags`, Cobra's `FParseErrWhitelist.UnknownFlags`) — silent acceptance is a deliberate, *labeled* escape hatch, never the default. |
| 6 | Commander.js (Node) | Project issues/changelog (`tj/commander.js`) | v7 changelog era (~2020-2021) | **B** — community issue threads + maintainer-described default, not fetched from one single official page. Strict by default; unrecognized option → `error: unknown option '--x' (Did you mean --y?)`. |
| 7 | yargs (Node) | Official source (`validation.js`) + issues #1701/#1977 | current, undated | **B** — the one library here where **non-strict is still the default**; `.strict()`/`.strictCommands()` is an opt-in. Genuine, honestly-reported dissenting nuance (see Competitors). |
| 8 | POSIX Utility Syntax Guidelines / `getopt()` | The Open Group Base Specifications, IEEE Std 1003.1-2024 | 2024 edition | **A** — canonical, but the 2024 edition is outside the 12-month recency window. An option character not in `optstring` returns `'?'` and prints a diagnostic *by default*; silence requires explicitly setting `opterr=0`. |
| 9 | Claude Code CLI issue tracker: malformed single-dash flag silently prefix-matches a different flag | Third-party issue-tracker aggregation (`claudeissues.com`), reporting on `anthropics/claude-code` | undated, describes current-era behavior; not independently date-confirmed | **B** — single-source, not independently verified first-hand tonight (no live repro of Claude Code itself attempted — out of scope). Cited for its framing, not as a confirmed-dated recent source: "a strict parser such as clap with hyphen values disabled, or Node's `parseArgs` in strict mode, would reject the token" — i.e. the same fix class this report recommends, named against a sibling tool in this exact ecosystem. |
| 10 | `kubectl` version-skew policy | Official Kubernetes docs (`kubernetes.io/docs/setup/release/version-skew-policy`) | current | **B** — checked specifically as a candidate *dissenting* precedent (a tool that tolerates unknown flags for forward/version-skew compatibility). **Ruled out**: real removed-flag behavior (e.g. `--short` removed in 1.28) is `unknown flag: --short`, not silent acceptance. Reported as a ruled-out counterpoint, not supporting evidence. |

**SOTA delta.** No prior `docs/dream-cycle/` report inspects flag-name
validation as a class; #214/#220/#226 are all disjoint, value- or
rendering-level gaps (see above). This is new ground.

## PASS 2: DEEPEN (top 2 candidates)

**C1 — reject unrecognized flag names (selected).** Algorithm: give `run()`
a per-command allow-list of known flag names (already implicit in each
command's own usage string / existing flag reads); after parsing, for the
dispatched command, check every key in `flags` against that command's
allow-list (plus the universal `help`/`version`) and fail closed with
`error: unknown flag '--x' (did you mean '--y'?)` before executing any
side-effecting logic. Complexity: O(flags × allowlist) per invocation,
negligible (single-digit flag counts). Reported numbers from (1)/(3)/(4)/
(5): zero of the 5 frameworks checked that are strict-by-default report
this as a measurable UX regression; it is uniformly treated as the
baseline, unremarkable behavior. Failure modes: a legitimate forward-
compatible flag passed by an older/newer caller would now hard-fail instead
of being ignored — not a concern for this repo (single caller: the nightly
routine itself, same repo, same release). Production constraint: must not
break the 3 already-permissive sites that intentionally read optional
flags for v2 compatibility (checked live tonight: none found — every flag
read in `index.ts` is declared in that command's own `HELP` usage line).

**C2 — short usage + hint instead of full-HELP dump on unknown top-level
command (scored, not selected).** `index.ts`'s `default:` switch branch
(`cmd` not matched) prints a one-line error *and* the entire ~40-line,
multi-command `HELP` constant to stderr, then exits 1
(`packages/cli/src/index.ts:808-811`). Every *other* error branch in the
same file (`ledger <bad-sub>`, `witness <bad-sub>`, `freshness <bad-sub>`,
missing required flags) already prints a short, specific, one-line usage
message instead — this is the one inconsistent branch. Sources (clig.dev,
Pigweed, Click/argparse/clap's own unknown-subcommand text — all A-grade,
undated/evergreen; GNU 2021 and Cobra issue #2145/2024-05-08 both outside
the 12-month window) are unanimous: reserve the full help dump for an
explicit `--help`/`-h`, print a short usage + hint on error. Complexity:
trivial, same shape as the existing `ledger`/`witness` dispatch errors already
in this file. Not selected as the primary candidate tonight because it is
strictly narrower (one call site, cosmetic-severity) than C1, whose worst
case is silent data corruption of this repo's own ledger — but it is a
natural, small, low-risk pairing for whichever night implements C1.

## PASS 3: ATTACK (independent critique of C1)

- **Already solved here?** No — grep-confirmed tonight: zero flag-name
  allow-list or `unknown flag` string anywhere in `packages/cli/src/*.ts`.
- **Falsifiable?** Yes — a committed regression test asserting
  `run(['ledger','append','--verdcit','ACCEPT',...])` returns `code !== 0`
  (today it returns `0`) is a direct, mechanical pass/fail.
- **Gameable?** Low risk — the fix is additive validation, not a scoring
  function; nothing to reward-hack.
- **Leaks evaluation data?** No — pure CLI-parsing logic, no evaluator/
  corpus/threshold touched.
- **A simpler alternative?** Considered: just fixing the 3 live-reproduced
  sites (`--out`, `--repo`, `--verdict`) instead of a general allow-list.
  Rejected — that would leave every *other* flag in the file (18+
  additional sites) exposed to the identical class, re-creating exactly
  the kind of narrow, site-by-site patching this surface's own ledger
  history shows repeatedly under-covers the real defect (#160→#214's "9
  remain" follow-on is itself an instance of narrow-scope rework; a
  general per-command allow-list closes the whole class at once).
- **Survives scale/adversarial input?** An allow-list check is a fixed
  small `Set` lookup per flag; no scaling concern. Adversarial input (a
  crafted flag name) is exactly the case being defended against, not a
  new risk the fix introduces.
- **Verdict:** survives tonight's attack pass. No diff exists yet to
  re-attack after implementation — left as the acceptance test for the
  future IMPLEMENT night (STEP 10 criterion, deferred).

## Hypothesis (frozen; no evaluation run tonight — RESEARCH-ONLY)

> Given a `dream-machine` CLI invocation where the user supplies a flag
> name not recognized by the dispatched command (a typo, e.g. `--verdcit`
> for `--verdict`), when `run()` is extended to check every parsed flag
> name against that command's own known-flag allow-list and fail closed
> with a specific `unknown flag '--x'` usage error (exit 1) before any
> read/write/validation logic runs, then: (1) every one of tonight's three
> live repros (`compile --otu`, `init --rpeo`, `ledger append --verdcit`)
> should produce that error instead of silently succeeding with a wrong
> default; (2) every already-passing invocation using only recognized flag
> names (the full existing `index.test.ts` suite) should remain byte-
> identical; (3) the specific `ledger append --verdcit ACCEPT` case should
> no longer be able to write a false `INCONCLUSIVE` row to
> `docs/dream-cycle/LEDGER.md`. Not modified after this point.

## Evaluation Receipt

`EVALUATED=no` / `VERDICT=INCONCLUSIVE` / reason: `MODE=RESEARCH-ONLY` by
STEP 1.5's own rule — review queue full (21 open, limit 6), no eligible
CONSOLIDATE target (#161/#189/#192 all already marked for tonight's exact
SHA). No candidate diff is built and no baseline/candidate A/B runs
tonight, by design, not because an experiment ran and failed to
distinguish them. The bug's *existence* was evaluated for real: all three
live repros above were actually executed against tonight's rebuilt CLI
(`npm ci && npm run build`, 8 packages, no wasm/NAPI degradation) before
being written down, not inferred from reading the source. The fix enters
the implementation backlog for a future `IMPLEMENT` night.

## Darwin Results

`DARWIN=not-applicable` — no candidate diff tonight for Darwin to operate
on (RESEARCH-ONLY mode, STEPS 5-9 skipped per STEP 1.5).

## Evidence

OBSERVATION: `grep`-confirmed zero flag-name allow-list anywhere in
`packages/cli/src/*.ts`; `parseArgs()` stores any `--x` unconditionally.
MEASUREMENT: three live repros against the rebuilt CLI (commit `71d607b`):
`compile --otu` (exit 0, file never written), `init --rpeo` (exit 0,
placeholder repo), `ledger append --verdcit ACCEPT` (exit 0, wrote
`INCONCLUSIVE`, not `ACCEPT`, into the target ledger file). INFERENCE: the
same root cause (`parseArgs()`'s unconditional flag-name acceptance)
affects every one of the ~20+ flag reads across all 10 top-level commands,
not just the three spot-checked tonight (not individually re-tested for
every site — disclosed as inference, not claimed as independently
measured for each one). HYPOTHESIS: frozen above. DECISION: record to
backlog, do not implement (RESEARCH-ONLY mode).

## Reward-Hack Check

No diff tonight to reward-hack. Honesty check on the research claims: all
three repro commands above were actually run against the real built
`packages/cli/dist/bin.js` this session built earlier tonight (not
assumed from reading source); the `VERDICTS`/`EVALS` enum contents were
read live via `node -e "require('./packages/ledger/dist/index.js')"`, not
recalled from memory; the "0 matches" claim for `freshness stamp`'s typo
case is *not* claimed — that command's required-flag presence check
(`if (!base || !pathsFlag)`) does catch a typo'd *required* flag (as
"missing", not by name), which is disclosed in Scan Findings below as a
real asymmetry *within* the bug class, not glossed over to make the
finding look more uniform than it is.

## Security Review

No prompt-injection, MCP/tool-authority, credential, or network-scope
surface — pure local CLI-argument-parsing logic, no subprocess/exec
boundary involved (distinct from `verify-entrypoints`' already-reviewed
`execFile` boundary, untouched here). The concrete harm class is data
integrity, not confidentiality or remote authority: a silently-accepted
flag-name typo can misrecord this repo's own self-hosting ledger state
(wrong verdict, wrong issue/PR number if those flags were ever typo'd) —
a correctness/governance risk internal to this repo's own evidence trail,
not an externally-exploitable surface. No gold data, threshold, or
evaluator config is touched by the proposed fix.

## Scan Findings — cli

Re-read `packages/cli/src/index.ts` end-to-end for this finding (817
lines). Confirmed the three live repros are representative, not
exhaustive: every other top-level command (`schedule`, `witness stamp`,
`verify-entrypoint`, `audit-gate`, `freshness`) reads its own flags via the
identical unguarded `flags.x` pattern. One real nuance found while
scanning: commands with an explicit **required**-flag presence check
(`freshness stamp --base`/`--paths`, `verify-entrypoint --cmd`, `audit-gate
--path`) *do* fail closed on a typo of that specific flag — not because
the typo is detected, but because the required flag then reads as
"absent," which they already reject. The dangerous case is specifically an
**optional** flag with a silent default (`--out`, `--repo`, `--verdict`,
`--path` on `ledger`/`tui`, `--merged`, `--open-count`, `--no-color`),
where "typo'd" and "intentionally omitted, use default" are and remain
indistinguishable. This refines, rather than contradicts, tonight's
hypothesis — a future fix should validate flag *names* regardless of
whether that flag is required or optional, since the required-flag cases
are only accidentally safe.

## Scan Findings — tui

`tui --nocolor` (missing hyphen, intended `--no-color`) reproduces the
identical root-cause gap: the dashboard renders in full color, exit 0, zero
warning that the flag was not recognized. This is a different *symptom*
of the same `parseArgs()` gap already covered by #220 (which is about the
renderer never consulting `NO_COLOR`/`CLICOLOR` env vars or TTY state at
all) — #220's fix would not help here, since the user did pass a flag,
just a misspelled one; tonight's fix (flag-name validation) is what would
catch this specific case. No new TUI-rendering defect found beyond this;
`verdictColor`/`displayWidth`/`pad` were spot-checked and remain consistent
with #103's and #226's already-tracked state.

## Competitors

| Project | How they validate CLI flag names | Grade |
|---|---|---|
| Sakana AI Scientist | No standalone CLI-argument surface comparable to `dream-machine`'s own dispatch — primarily a research-loop orchestration framework, not a flag-driven CLI tool; not a close comparison | n/a |
| OpenHands | Built on Click (confirmed via its own docs' `openhands [OPTIONS] COMMAND [ARGS]...` usage shape); Click validates every option against its declared spec by construction — no live repro of OpenHands itself attempted tonight, so this is an **inferred**, not independently reproduced, comparison (Grade C if cited standalone) | C (inferred from framework default) |
| DSPy / GEPA | Primarily a Python library API, not a standalone flag-parsed CLI; no comparable surface | n/a |
| SWE-agent | Config-file/YAML-driven invocation is its primary interface, not an extensive hand-rolled flag parser; no comparable surface found | n/a |
| AutoGPT lineage | Historically uses `argparse`-family parsing in various forks; `argparse` itself errors on unrecognized arguments by default — if accurately inherited, AutoGPT-lineage tools would already reject tonight's exact repro class, though not independently verified against a specific fork tonight | C (uncorroborated this session) |
| Node.js `util.parseArgs` (closest real comparison; not on the required list, but the sharpest one — same runtime, same function name) | `strict:true` by default; this is the external technique C1 imports | A |

None of the five required competitors have a closely comparable
hand-rolled flag parser to measure head-to-head (either no CLI, or built on
a framework whose *default* already does what C1 proposes) — the real,
closest external prior art is the Node.js runtime's own built-in
`parseArgs`, whose name this repo's own function shares and whose default
behavior (reject unknown flags) this report's selected candidate imports.

## Gist

Attempted `gh gist create --public` for this report — see
`docs/dream-cycle/receipts/2026-12-09.jsonl` for the intent/result pair.
If it failed (consistent with every prior night's proxy restriction, e.g.
2026-12-08's `HTTP 403: Gist writes are not permitted through this
proxy`), `GIST=LOCAL` and this committed file is the durable artifact —
not a stop condition, per STEP 17's own instruction.

## Witness

```
report_sha256 : 46fa888a58a9bed8aedfbde85c8a65c22969377ae1dca9410a61ed7491b7b94c
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : cc369dac20f800416e01dcd41b8f0909087ada971af0f2af75e953fd9de7b0d7
```

Computed with `dream-machine witness stamp <this-file> 71d607b... --report`
(canonical pre-"## Witness"-section bytes, per `@dream-machine/witness`'s
report-witness module, issue #112). Self-verifiable:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-09-developer-experience-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

`GIST=LOCAL` or a real gist URL — see Gist section above and
`docs/dream-cycle/receipts/2026-12-09.jsonl` for the actual outcome.

## Recommendation

`not attempted: RESEARCH-ONLY`. Recommend a future `developer-experience`
or `IMPLEMENT`-mode night builds **C1** (per-command flag-name allow-list,
fail closed on any unrecognized flag) as the primary candidate, optionally
paired with **C2** (short usage + hint on unknown top-level command,
replacing the full-HELP-dump branch) in the same PR since both touch
`index.ts`'s dispatch/error-reporting paths and C2 is near-zero
incremental risk once C1's allow-lists exist (the allow-list check is a
natural place to emit the specific "unknown flag" usage line C2 also
wants). Required acceptance test for a future night: the three live repros
above (`compile --otu`, `init --rpeo`, `ledger append --verdcit`) must each
flip from exit 0/silent-wrong-default to a non-zero exit with a specific
"unknown flag" message, with a paired regression test proving every
existing, correctly-flagged invocation in `index.test.ts` stays
byte-identical. Not a duplicate of #214 (value validation, not name
validation) or #220/#226 (rendering/color, not parsing).
