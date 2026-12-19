# Developer Experience SOTA Report — 2026

Dream Cycle 2026-12-19 · DEEP=`developer-experience` · SCAN=`cli`,`tui` · SLOT=4 (`20261219 % 5 == 4`) · `MODE=RESEARCH-ONLY`

## Rotation

`SLOT=4` (`20261219 % 5 == 4`): `DEEP=developer-experience`, `SCAN=cli,tui`.
`EPOCHDAY=20806`, `EPOCHDAY % 7 == 2` — not a `routine-self-review` night.
`DAYINT % 25 == 19`, `DAYINT % 75 == 44` — no bonus deep dive tonight.
`SESSION_COMMIT=71d607bea6608180b8c41980dc5386526d3f1f16` (`main`, static since
2026-10-19 — PR #209, a dependency bump, is the only thing to land on `main`
since).

## Ledger Check / MODE

`docs/dream-cycle/LEDGER.md` on `main`: `lastRowDate=2026-10-28`,
`daysSinceLastRow=52`, `ledgerStale=true` — but this is expected survivorship
bias, not a missed night: `CONSOLIDATE`/`RESEARCH-ONLY` ledger rows land on
side branches that only reach `main` if their PR merges (per STEP 1.5's own
documented bias warning), and GitHub ground-truth shows the routine has fired
on schedule every `SLOT=4` night through 2026-12-14 (issues #102, #121, #140,
#160, #179/#181, #214, #220, #226, #231, #238).

`gh api repos/ruvnet/dream-machine/pulls?state=open` (ground truth, not the
stale ledger): **22 open `dream/*` candidate PRs** (`#98,#101,#137,#141,#145,
#148,#152,#154,#156,#161,#180,#182,#184,#189,#192,#199,#202,#204,#211,#217,
#225,#233,#242`). `search/pull_requests`-equivalent via `state=closed`: **39
merged, 8 closed-unmerged** → `pipelineMergeRate = 39/(39+8+22) ≈ 0.565`.
`dream-machine ledger signals --open-count 22`: `zeroMergeStreak=true`
(0 merges in the last 14 distinct nights — main has been static at `71d607b`
since 2026-10-19), `reviewBacklogSize=22`, `duplicateDirections=[]`,
`lowScoreStreak=false`, `blockedEvalStreak=false`.

**MODE selection (STEP 1.5, in order):**
1. `CONSOLIDATE`? Eligible = still-draft, ACCEPT-in-receipt, non-self-review,
   no `dream-consolidate: 71d607b…` marker yet. Checked all 5 non-self-review
   drafts: `#192`, `#189`, `#161` each already carry a
   `dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16` comment
   (posted on a prior night, since `main` hasn't moved) — **already current,
   not eligible**. `#101`/`#98` are pre-v2 cross-repo "portfolio" branches,
   `mergeable_state: dirty` (real conflicts with `main`), not this routine's
   candidate-PR shape (no Evaluation Receipt) — excluded by the same
   precedent every prior `developer-experience` RESEARCH-ONLY night has
   applied. **0 eligible → CONSOLIDATE rejected.**
2. `RESEARCH-ONLY`? Open candidate PRs (22) ≥ `reviewBacklogLimit` (6) **and**
   no eligible CONSOLIDATE target → **MODE=RESEARCH-ONLY.**

Per STEP 1.5: run STEPS 2–4 and 15–18 only; open no PR; file the finding to
the implementation backlog with `evaluated=no`.

## TL;DR

`packages/cli/src/index.ts`'s `freshness verify` subcommand reuses **exit
code 2 for two incompatible things**: (a) the evaluator's own `INDETERMINATE`
receipt status — a real evidence-freshness verdict (line 780:
`receipt.status === 'FRESH' ? 0 : 'STALE' ? 1 : 2`) — and (b) every usage,
I/O, and malformed-input failure in the same subcommand that never reaches
receipt evaluation at all: missing `--policy`/`--head` (line 726), an
unreadable/unparseable policy file (line 733), a policy whose digest doesn't
match its own file — the path-traversal guard (line 745) — and `freshness
stamp`'s four analogous usage/IO paths (lines 679, 691, 708). A caller
branching on this CLI's documented 0/1/2 freshness-status contract (the one
piece of this tool's exit-code surface that *is* semantically named, unlike
the generic 0/1 used everywhere else) cannot tell "the evidence is
indeterminate" (a real promotion-gate signal — see ADR-0010, "evidence
freshness before promotion") from "the command was invoked wrong or the
policy file is corrupt" (a plumbing failure with zero evidentiary content).
Not previously filed: no open issue or PR (checked tonight, full
`search/issues` by title and by file) touches `freshness`'s exit codes; the
four prior `developer-experience` RESEARCH-ONLY nights this quarter (#214,
#220, #226, #231, #238) covered `parseArgs`/`stringFlag`/color/ANSI/JSON-
output, not this command. `packages/cli/src/index.test.ts` (lines 478–480)
already pins all three of `freshness`'s bare-usage-error paths to `code 2`,
confirming this is today's real, tested behavior, not a hypothetical.

## What's New

- **Bug class**: this is this repo's third instance of "an exit code/verdict
  value is overloaded to mean two different things depending on *how* a
  command failed" — after #102 (`verdictColor` leaking through `--no-color`)
  and, structurally closer, ADR-0002's entrypoint-liveness problem ("an exit
  code alone cannot distinguish [a genuine clean pass] from [a silent no-op]").
  ADR-0002 solved that for *evaluator entrypoints the pipeline shells out to*;
  tonight's finding is the same defect shape inside **this CLI's own**
  contract with *its* callers (a human, a CI step, or — per the
  `cli-agent-spec` source below — an autonomous agent scripting against it).
- **Where**: `packages/cli/src/index.ts:667-786` (`case 'freshness'`), both
  `stamp` and `verify` sub-paths. `verify`'s receipt-status codes (0 FRESH /
  1 STALE / 2 INDETERMINATE) are the CLI's *only* subcommand with a documented,
  intentional 3-way semantic exit code (everything else in this file returns
  a flat `0`/`1`, or `2` ad hoc for `audit-gate`'s parse errors and `ruos
  verify`'s malformed-input path — themselves inconsistent with each other,
  a secondary, smaller finding noted below for the backlog, not claimed
  tonight).
- **Why it's real, not cosmetic**: `freshness verify` backs ADR-0010
  ("evidence freshness — re-verify the read set before promotion") — exactly
  the kind of pre-promotion gate this routine's own STEP 20 "ready for
  review" predicate and any future CI wiring would want to script against.
  A script doing `dream-machine freshness verify ... ; case $? in 0) …;
  1) block-as-stale…; 2) block-as-indeterminate…; esac` today silently
  mis-files "I passed you a path that doesn't exist" and "I passed you a
  policy someone tampered with" (line 745's deliberate fail-closed
  path-traversal guard, per the comment at line 736-739) under the same
  bucket as a legitimate INDETERMINATE evidence verdict. Nothing in this
  codebase currently scripts against it (`grep -rn "freshness verify" .github/
  workflows/` → 0 hits), so the blast radius today is "latent, not yet
  tripped" — exactly the window in which this is cheapest to fix.

## Competitor / Prior-Art Rows (exit-code semantics for CLI tools callers — human, CI, or autonomous agent — branch on)

| Project / Source | How they separate "couldn't run" from "ran and produced a result" | Grade | Relevance |
|---|---|---|---|
| **sysexits.h** (BSD, via OpenBSD/FreeBSD/Linux man pages) | Dedicated base-64 range: `EX_USAGE=64` ("command was used incorrectly"), `EX_DATAERR=65` ("user-supplied input data was incorrect"), up to `EX_CONFIG=78`. Deliberately starts at 64 to avoid colliding with a program's own result codes. OpenBSD's own page calls the scheme non-portable and recommends against it; FreeBSD marks it deprecated for new code but keeps it for interface compatibility — cited as a caveat, not adopted wholesale. | A (primary, official man pages, reproducible) | The oldest prior art for exactly this split; this repo's own `freshness verify` already *half*-reinvents a 3-way result code without the "reserve a disjoint range for usage/IO failures" half. |
| **TopMark** (readthedocs, `usage/exit-codes`) | Explicit two-tier split: *semantic result* codes (`3 WOULD_CHANGE`, `69 UNSUPPORTED_FILE_TYPE` — "a signal, not a runtime failure") vs *could-not-run* codes (`64 USAGE_ERROR`, `66 FILE_NOT_FOUND`, `74 IO_ERROR`, `78 CONFIG_ERROR`, …), plus a documented *priority order* for when more than one applies, and an explicit caveat that its own `78 CONFIG_ERROR` is still overloaded ("load failed" vs "loaded and found config errors") — the same disease tonight's finding has, disclosed by its own authors rather than hidden. | A (official docs, directly fetched, reproducible) | Closest external analogue to the fix this finding needs: a small, local, *documented* split — not a full repo-wide renumbering — with an honest admission that the split is easy to get only partially right. |
| **Square (`developer.squareup.com` blog + `github.com/square/exit`)** | Reserved ranges: `80–99` user errors (`80 UsageError`, `81 UnknownSubcommand`, …), `100–119` software errors (`100 InternalError` catch-all, `101 Unavailable`), explicitly to let an SRE team compute an SLO over *software* failures without user typos polluting it. Dated 2023-01-03 (older than the 12-month floor, included for the reserved-range technique itself, not as a freshness citation). | A (official vendor blog + open-sourced library, reproducible) | Shows the same split scaled to a whole CLI surface rather than one subcommand — the candidate this finding's Pass 1 explicitly did *not* select (see Candidates below), and why. |
| **UiPath CLI docs** (`docs.uipath.com/uipath-cli/standalone/2026.10`, dated within the 12-month floor) | Exit code is derived from a `Result` envelope field (`Success→0`, `Failure/ConfigError→1`, `AuthenticationError→2`, `ValidationError→3`, `TimeoutError→4`), but the docs *themselves* disclose live mismatches: `uip tm perf-scenario execute --wait` exits `4` while reporting `Result: "Failure"`; a Cloudflare 403 reports `Failure`/exit `1` with `ErrorCode: permission_denied` instead of exit `2`. Their own fix is "don't trust the exit code alone — check `ErrorCode` too." | A (official vendor docs, directly fetched, dated 2026-10, reproducible) | A live, shipping, *admitted* instance of this exact bug class in a 2026 CLI — direct evidence this is not a theoretical concern, and that even a documented envelope-to-exit-code mapping drifts under real subcommands. |
| **`cli-agent-spec`** (`cli-agent-spec.github.io`, "critical exit codes" challenge) | Written specifically for CLIs an *autonomous agent* drives: "the exit code is the most fundamental contract between a CLI tool and its caller"; recommends reserving `2` for pre-execution usage errors, `3` for mid-operation failure, and distinct result codes (`4` precondition, `5` not-found, `10` timeout, `11` rate-limited) so an agent can map a code to an action (retry vs. fix-input vs. give-up) instead of treating every nonzero code as an undifferentiated failure. | B (community spec project, not a single vendor; general guidance, not independently reproduced tonight) | Directly names this routine's own failure mode: the Dream Machine CLI is driven by an autonomous agent (this session) at least as often as by a human, and `cli-agent-spec`'s stated harm — "retries of operations that already succeeded" / "retry loops on expected results" — is exactly what a future night or CI step would risk if it ever branches on `freshness verify`'s exit code expecting it to mean only "evidence status." |
| **Vercel Sandbox docs** (`vercel.com/academy/vercel-sandbox/predictable-exit-codes`) | Recommends distinct codes for *validation* failures vs. *runtime* failures specifically so CI "can finally tell them apart," framed around sandboxed/agent-run commands. | A (official vendor docs, reproducible) | Independent vendor confirming the same validation-vs-runtime split as TopMark/sysexits, from the sandboxed-execution angle this repo's own `--sandbox mock` Darwin evaluator shares. |
| **clig.dev** (Command Line Interface Guidelines) | "Return zero exit code on success, non-zero on failure… map the non-zero exit codes to the most important failure modes" — endorses semantic nonzero codes in principle but gives no specific numbering scheme, and its Basics section does not address the stamp/verify-style "result code vs. usage code" collision directly. | A (primary community reference, directly fetched) | The generic, cross-ecosystem baseline every other row specializes; establishes that "just use 0/1" is already considered insufficient practice, independent of this repo's specific bug. |
| **DZone / general Unix exit-code guides** | Warn that changing an existing command's exit code between versions "can be debilitating for scripts that depend on it" — a real constraint on *how* tonight's candidate fix should land (additive new code, not renumbering `0`/`1` FRESH/STALE). | C (secondary/aggregator source, article since taken down, cached text only) | Caveat that shapes the fix, not independent confirmation of the bug. |

All rows above describe the general prior art for this failure class;> the
specific defect in `packages/cli/src/index.ts`'s `freshness` subcommand was
read directly from this repo's own source and locked in by the existing
test assertions at `index.test.ts:478-480` (grade A, reproduced live tonight,
see Evidence below) — the external rows establish that the *fix shape*
(TopMark's scoped split) has real precedent, not that the bug itself is
externally documented.

## Candidates (scored 1–5: fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate fix | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | **sysexits.h full adoption** — renumber every command's codes onto the 64–78 base range | 4 | 2 | 5 | 5 | 3 | 3 | 22 |
| 2 | **Square reserved-range adoption** — 80–99 user / 100–119 software, repo-wide | 4 | 3 | 5 | 5 | 3 | 3 | 23 |
| 3 | **TopMark-style scoped split (selected)** — give `freshness`'s usage/IO/malformed-policy paths a new, disjoint code (e.g. `3`), leaving `0/1/2 = FRESH/STALE/INDETERMINATE` untouched and documented | 5 | 3 | 5 | 5 | 5 | 5 | 28 |
| 4 | **Internal-only minimal renumber** — same as #3 but with no stated external precedent, framed as a local invariant rather than an imported convention | 5 | 1 | 5 | 5 | 4 | 5 | 25 |
| 5 | **UiPath-style envelope-first** — emit a JSON envelope (`{status, usageError}`) on every path and document that callers should parse it instead of the exit code | 3 | 4 | 4 | 4 | 2 | 3 | 20 |

**Selected: #3.** It is the only candidate that is both externally-derived
(satisfying the "≥2 import an external technique" floor alongside #1/#2/#5)
and scoped to the exact collision found live tonight rather than a
repo-wide renumbering. #1 and #2 lose on production-value and reviewability:
per the DZone/UiPath stability warnings above, renumbering codes this CLI's
*other* commands already return (`0`/`1` almost everywhere) is a breaking
change with no present caller (`grep` across `.github/workflows/` found zero
scripts depending on any of this CLI's exit codes tonight) — all cost, no
measured benefit, and a much larger diff for an independent critic to
re-verify across every subcommand. #5 loses on production-value for the
same "no present caller" reason, compounded: it requires every *future*
caller to parse JSON instead of a shell exit code, a larger behavioral commit
than this repo's own stated discipline of minimal, reviewable, one-conceptual-
change diffs (every prior ACCEPT in this ledger's `developer-experience` row
is a single-function, <30-line change). #4 loses only on novelty (tied
highest on everything else) — explicitly kept in the table to make clear #3
was not selected merely *because* it cites external sources; it also happens
to be the single smallest, most reviewable fix available.

## PASS 2 — Deepen (top 2: #3 selected, #1 runner-up)

**#3 (TopMark-style scoped split).**
- *Algorithm*: `freshness stamp`'s and `freshness verify`'s six usage/IO/
  malformed-input `return { code: 2, ... }` sites (lines 679, 691, 708, 726,
  733, 745, 751, and the catch-all at 785) move to a new constant, e.g.
  `EXIT_USAGE_OR_IO = 3`. `verify`'s receipt-derived line 780 keeps
  `FRESH→0 / STALE→1 / INDETERMINATE→2` exactly as documented today —
  `2` becomes exclusively a *result*, never a *failure-to-produce-a-result*.
- *Complexity*: 8 call sites in one `case` block, ~8 lines changed (a magic
  number swap), plus `index.test.ts:478-480`'s three existing assertions
  updated from `.toBe(2)` to `.toBe(3)`, plus new assertions that a genuine
  `INDETERMINATE` receipt (e.g. a policy whose only dependency is absent)
  still returns `2`. No new runtime dependency, no schema change.
- *Reported numbers / methodology*: none fabricated — this is a CLI-contract
  consistency fix, not a benchmarked algorithm; TopMark's own docs report no
  numeric improvement either, only the qualitative claim ("deterministic
  automation... hard failures win"), graded B as a design-pattern citation
  rather than a measured result.
- *Failure modes*: if a future command reuses `EXIT_USAGE_OR_IO` for
  something that isn't actually a usage/IO failure, the same conflation
  reappears one level up — mitigated by naming the constant for its meaning
  and asserting it only at the 8 identified sites, not introducing a shared
  "miscellaneous 3" dumping ground.
- *Production constraints*: additive-only (new code `3`; `0`/`1` unchanged;
  `2` narrows from "usage-error-or-indeterminate" to "indeterminate" only,
  which is a *subset* of its old meaning, not a reassignment — any caller
  today that already (incorrectly) got `2` on a usage error will now get `3`,
  which the DZone/UiPath stability concern flags as technically a breaking
  change in the strict sense, but with zero known callers (grep evidence
  above) to break.

**#1 (sysexits.h full adoption, runner-up for comparison).**
- *Algorithm*: every subcommand's `0/1/2` scheme is remapped onto
  `EX_OK=0`, `EX_USAGE=64`, `EX_DATAERR=65`, `EX_IOERR=74`, `EX_CONFIG=78`,
  etc., repo-wide, including `ledger`, `witness`, `verify-entrypoint(s)`,
  `audit-gate`, `ruos verify` — not just `freshness`.
- *Complexity*: ~25+ call sites across the whole file (every `return { code:
  1, ...}`/`{ code: 2, ...}` site enumerated in STEP 2's grep above), all of
  `index.test.ts`'s existing exit-code assertions touched, `HELP` text and
  (per `cli-agent-spec`'s "document codes in `--help`" recommendation) a new
  documented table — a multi-hundred-line diff, not a one-conceptual-change
  candidate.
- *Reported numbers*: none available (same qualitative-only caveat as #3);
  OpenBSD's own page additionally calls the scheme "not portable" and
  "recommend[s] against" new adoption — a primary-source objection to this
  specific runner-up, strengthening #3's selection.
- *Failure modes*: touching `ledger verify`'s and `witness verify`'s
  already-tested `code: 1` usage-error paths (used by this very routine's own
  STEP 20 validation gate) for a repo-wide renumbering risks a regression in
  the routine's own self-hosting machinery — a much larger blast radius than
  one under-used evidence-freshness subcommand.
- *Production constraints*: same "no present caller" argument as the Pass 1
  table, but multiplied across every command instead of one.

**Baseline / metric / threshold (for the IMPLEMENT night this feeds):**
Baseline = parent `main@71d607b`'s current `freshness verify`/`freshness
stamp` behavior (`npm test` green, `index.test.ts:478-480` asserting `code:
2` for all three usage-error paths). Metric = exit-code-collision count: the
number of `freshness` code paths where a usage/IO/malformed-input failure and
a legitimate receipt status are not distinguishable by exit code alone
(baseline: 7 colliding paths into `code 2`; target: 0). Threshold for ACCEPT
(a future night): the 3 existing usage-error tests move to the new code, ≥2
new tests confirm a genuine `INDETERMINATE` receipt still returns `2` and is
never confused with a usage error even when both occur in the same
invocation (e.g. a missing `--head` *and* a policy that would have been
INDETERMINATE), 0 regressions elsewhere, lint/typecheck/build clean.

## PASS 3 — Attack (independent critic, adversarial)

Run against the *selected* candidate (#3) before any future night implements
it:
1. **Already solved here?** No — confirmed live tonight: `index.test.ts:478-
   480` currently *asserts* `code: 2` for all three bare-usage invocations
   (`freshness`, `freshness stamp`, `freshness verify` with no args), and
   `grep -n "return { code: 2" packages/cli/src/index.ts` shows all three of
   `freshness`'s genuine failure branches sharing that literal with its one
   receipt-status branch. Real, current, unaddressed.
2. **Falsifiable?** Yes — a unit test invoking `freshness verify` with a
   missing flag must differ in exit code from one invoking it with a policy
   whose dependencies are genuinely absent (INDETERMINATE); today both
   return `2`, after the fix they must not.
3. **Gameable / reward-hackable?** No path to game it without touching the
   evaluator itself: the fix only renumbers failure branches that already
   return nonzero; it cannot turn a real failure into a false success (every
   affected branch stays nonzero, just a *different* nonzero).
4. **Leaks evaluation data?** No — no gold data, corpus, or threshold
   touched; purely a CLI exit-code contract.
5. **Simpler alternative?** Document the ambiguity in `--help`/a comment
   without changing behavior. Rejected: per `cli-agent-spec`'s own framing,
   documentation doesn't help an automated caller that branches on the
   numeric code at runtime — only a behavior change (or structured JSON
   output, candidate #5, already scored lower on production-value) actually
   resolves the collision for a script or agent.
6. **Survives scale / adversarial input?** Yes in principle — this is a pure
   control-flow renumbering with no new parsing of untrusted input beyond
   what the existing path-traversal-guarded `freshness verify` already does
   (line 736-739's digest-before-read ordering is unaffected by this
   candidate and should not be touched by whoever implements it).
7. **Residual gap disclosed, not fixed tonight**: `audit-gate` (code 1
   usage vs. code 2 parse-error — internally consistent two-way split,
   *unlike* `freshness`) and `ruos verify` (code 1 usage vs. code 2 malformed
   input) each already separate usage from data errors correctly, but use a
   *different* two-code convention from each other and from whatever
   `freshness` adopts post-fix — a repo-wide exit-code **style**
   inconsistency (not a correctness bug like tonight's collision) that #1/#2
   above would resolve but at the reviewability cost already argued. Filed
   as a next step, not claimed as tonight's finding.

## Frozen Hypothesis (before any implementation)

> Given `dream-machine freshness verify` (and `freshness stamp`) invoked
> either with missing/invalid arguments, an unreadable or digest-mismatched
> policy file, or a policy whose declared dependencies are genuinely absent
> at evaluation time, when the six colliding `return { code: 2, ... }` usage/
> IO/malformed-input sites are changed to a new, disjoint exit code (`3`)
> while the receipt-derived `FRESH/STALE/INDETERMINATE → 0/1/2` mapping is
> left byte-identical, then: (1) every currently-passing invocation that
> reaches a real receipt keeps its exact exit code; (2) every usage/IO/
> malformed-policy failure that previously returned `2` now returns `3`; (3)
> a new test proves a genuine `INDETERMINATE` receipt (absent-but-declared
> dependency) and a genuine usage error are distinguishable by exit code
> alone in the same test file; (4) 0 regressions in the existing 478-480
> assertions once updated to the new expected code. Not modified after
> evaluation begins (no evaluation begins tonight — see Testability Gate).

## Testability Gate → STEP 5–9 (skipped: MODE=RESEARCH-ONLY)

Per STEP 1.5, a `RESEARCH-ONLY` night runs STEPS 2–4 and 15–18 only. No
candidate diff, baseline run, evaluator invocation, Darwin lineage, or
reward-hack pass happens tonight. `EVALUATED=no`. The frozen hypothesis above
and the Pass-2 baseline/metric/threshold are handed to `ledger backlog` for
whichever future `developer-experience` night draws `MODE=IMPLEMENT` (STEP
1.5 rule 3: "tonight's candidate is the oldest backlog finding... STEP 3
becomes a SOTA refresh of that finding").

`LLM_EVAL`: not blocked — `OPENROUTER_API_KEY` is present this session, but
unused: tonight's finding needs no model call to establish (pure static
source read + external documentation research), consistent with every prior
`developer-experience` finding in this ledger.

## Security Review

No security-sensitive surface. This is a pure control-flow/exit-code
renumbering proposal affecting process exit status only — no credential,
network, or filesystem-scope change, no prompt-injection vector (no LLM calls
on this path), no MCP/tool-authority change, no evaluator/gold-data/threshold
touched. The one adjacent security-relevant mechanism in this code path —
`freshness verify`'s digest-before-read path-traversal guard at line 736-739
— is explicitly called out above as something the eventual implementation
must leave untouched; the candidate renumbers failure *codes*, not failure
*conditions* or their ordering.

## Evidence

OBSERVATION (read `packages/cli/src/index.ts:667-786` directly on `main@
71d607b`; `grep -n "return { code: 2"` confirms 7 literal sites sharing `2`
across `freshness stamp` + `freshness verify`) → OBSERVATION (`index.test.ts:
478-480` currently asserts `.toBe(2)` for all three bare-usage invocations,
confirming this is today's tested, intentional-as-shipped behavior, not dead
code) → OBSERVATION (`grep -rn "freshness verify\|freshness stamp"
.github/workflows/` → 0 hits: no current CI caller to break) → INFERENCE
(cross-checked against 9 external sources on CLI exit-code semantics,
3 dated within 12 months: UiPath docs 2026.10, `cli-agent-spec`, Vercel
Sandbox docs) → HYPOTHESIS (frozen above) → DECISION (file to backlog,
`evaluated=no`, `MODE=RESEARCH-ONLY` — no promotion claim, no self-merge,
no candidate diff written).

## Scan Findings (SCAN=`cli`,`tui`)

- **cli**: tonight's finding (above) — `freshness` subcommand exit-code
  overload.
- **tui**: `packages/cli/src/tui.ts` read in full tonight (`renderDashboard`,
  `displayWidth`, `pad`, `codePointWidth`, `verdictColor`, `bySurface`); no
  new defect found distinct from already-filed `#226` (ANSI/control-byte
  neutralization) and `#220` (`NO_COLOR`/`CLICOLOR`/TTY detection), both
  still open — not duplicated. `verdictColor`'s gray fallback for any
  non-enum verdict (line 25) is consistent with `stats.other`'s existing
  fix (PR #122, merged) and introduces no new gap.

## Next Steps (concrete)

1. **Implement candidate #3** on a future `developer-experience` night that
   draws `MODE=IMPLEMENT` (this finding is now the oldest/only entry `ledger
   backlog` would surface for this surface once tonight's row lands) —
   scoped exactly as described in PASS 2, with the baseline/metric/threshold
   above.
2. **File, don't fix tonight**, the disclosed-not-claimed style
   inconsistency between `audit-gate` (code 1/2 split), `ruos verify` (code
   1/2 split), and `freshness` post-fix (code 2/3 split) — three different,
   internally-consistent-but-mutually-inconsistent two/three-way schemes in
   one CLI. A future night should decide once, repo-wide, whether this CLI
   ever wants Square's reserved-range scheme (candidate #2) rather than
   patching each subcommand's local collision as it's found.
3. **22-PR review backlog is the real bottleneck**, not research supply:
   `pipelineMergeRate≈0.565` lifetime but `zeroMergeStreak=true` for 14+
   nights straight while `main` sits static at `71d607b` since 2026-10-19 —
   this is exactly the condition issue `#242`'s open `routine-self-review`
   PR (2026-12-17, still draft/unmerged) already diagnosed
   ("`reviewBacklogSize` cannot tell a fresh backlog from a 100-day-old
   one"). Tonight's finding adds to that backlog rather than relieving it,
   by design (`MODE=RESEARCH-ONLY` exists precisely so research supply never
   outruns what STEP 1.5 can safely let a single night attempt) — the
   durable fix is a human reviewing the 8 queued `routine-self-review` PRs
   (`#199,#202,#204,#211,#217,#225,#233,#242`), not another research night.

## Witness

```
report_sha256 : f39d6a2dbe11ab57ad574769f732af93ccb97d210fb529e080feba8236fbe3dd
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 74e1a93aa0330c0490ade59697cb02dc8fd268b3f51fd7ef2aed33a7f71d034f
```

Computed against this file's content *before* this Witness section was
filled in (this repo's own hash-then-rewrite convention, via `dream-machine
witness stamp <gist> $SESSION_COMMIT --report`).

Verify:
```bash
node packages/cli/dist/bin.js witness verify-report /tmp/dream-gist-2026-12-19.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

`GIST=LOCAL` — `gh api gists` is refused by this session's network proxy
("Gist writes are not permitted through this proxy"), and no gist-creation
MCP tool is available (consistent with most prior nights in this ledger).
Published as a committed artifact at
`docs/dream-cycle/2026-12-19-developer-experience-report.md` instead.
