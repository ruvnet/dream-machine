# Developer Experience SOTA Report — 2026-11-29

Repo: `ruvnet/dream-machine` · Session commit: `71d607bea6608180b8c41980dc5386526d3f1f16`
DEEP=`developer-experience` SCAN=`cli`,`tui` (slot `20261129 % 5 == 4`)
MODE=`RESEARCH-ONLY` (STEP 1.5) — see Ledger Check below for why.

## TL;DR

The CLI's color decision (`packages/cli/src/tui.ts:140`, wired from
`packages/cli/src/index.ts:798`) is driven **solely** by the explicit
`--no-color` flag. It does not check the `NO_COLOR` environment variable
(the de-facto cross-ecosystem convention, no-color.org) or whether stdout is
a TTY (clig.dev's "don't output ANSI codes when stdout is not a terminal").
Live-reproduced on tonight's exact build: `NO_COLOR=1 node
packages/cli/dist/bin.js tui --path docs/dream-cycle/LEDGER.md` still emits
20 ANSI SGR escapes. This is a genuinely new finding — not a duplicate of
issue #214 (2026-11-24, same DEEP/SCAN rotation), which covers a disjoint
bug class (bare value-less flags silently becoming `true`), nor of #102/#140
(both about the `--no-color` *flag itself* misbehaving, not about
environment/TTY conventions it never implements).

## Ledger Check / MODE

`gh api repos/ruvnet/dream-machine/pulls?state=open` (dream/* heads): 18
open candidate PRs (excluding #98/#101, multi-repo portfolio branches,
unbroken exclusion precedent) — well over `implementationTrack.reviewBacklogLimit=6`.
`search/issues`: 42 merged / 8 closed-unmerged dream/* PRs →
`pipelineMergeRate=0.63` (`ledger outcomes --merged ... --open-count 18`).
`ledger signals`: `ledgerStale=true` (32d since the last row that reached
`main`'s `LEDGER.md`, 2026-10-28 — a known blind spot, same class as
issues #61/#89: CONSOLIDATE-night rows committed on PR branches never
reach `main` unless that PR merges).

Checked every still-draft, non-`routine-self-review` candidate in
`created_at` order for CONSOLIDATE eligibility: #161 (2026-10-09), #189
(2026-10-16), #192 (2026-10-17) each still carry `ACCEPT` in their own
Evaluation Receipt, but **each already carries a `dream-consolidate` marker
for tonight's exact default-branch SHA** (`71d607b`) from a prior night
(2026-11-10, 2026-11-18, 2026-11-23 respectively — `main` hasn't moved
since 2026-11-10/#209). No eligible draft → per STEP 1.5, **RESEARCH-ONLY**:
full deep research + gist + issue; no PR opened; ledger row recorded with
`evaluated=no`.

## What's new since the last report on this surface

Last `developer-experience` report on `main`: `docs/dream-cycle/2026-09-19-developer-experience-report.md`.
Since then, three more developer-experience findings were opened as drafts
(#141 2026-09-29, #161 2026-10-09, #180 2026-10-13, #182 2026-10-14) and a
second RESEARCH-ONLY night (#214, 2026-11-24) catalogued 9 remaining
unguarded-flag call sites. None of those five touch color/TTY/environment
conventions — tonight's finding is on a disjoint code path (`tui.ts`'s
color proxy, not `index.ts`'s flag parser).

## Accumulated evidence (STEP 2)

- `docs/dream-cycle/2026-08-19-developer-experience-report.md` (ADR-less):
  PR #21 fixed `pad()`'s raw-length bug, ACCEPT/MERGED.
- `docs/dream-cycle/2026-09-09-developer-experience-report.md`: PR #103
  fixed `verdictColor()` leaking ANSI through the `--no-color` *proxy*
  (a different mechanism — the color object itself leaked despite the flag
  being honored upstream). ACCEPT, still open/draft.
- Issue #140 (2026-09-29, PR #141): `--no-color` defeated by a stray
  trailing positional argument — a flag-parsing bug, not a missing
  convention.
- Issue #214 (2026-11-24): catalogues 9 sites still missing `stringFlag()`
  value validation — unrelated code path, explicitly not duplicated here.
- No ADR in `docs/adrs/` governs CLI/TUI color policy; ADR-0011 (Dream
  Cycle v2) governs this routine's own research process, not the product
  CLI.

## PASS 1 — DISCOVER

**Sources** (title / venue / date / grade):

| # | Source | Venue | Date | Grade |
|---|---|---|---|---|
| 1 | NO_COLOR specification | no-color.org (canonical spec) | undated/evergreen | A |
| 2 | `NO_COLOR` env var docs | CMake official docs, added in CMake 4.1 | 2025 release | A |
| 3 | `CLICOLOR`/`CLICOLOR_FORCE` env var docs | CMake official docs (citing bixense.com/clicolors) | 2025 release | A |
| 4 | Command Line Interface Guidelines, Output section (quoted) | clig.dev via dev.to secondary citation | undated at source; citation 2024-2025 | B (not independently fetched verbatim) |
| 5 | `should-color` crate — precedence order (`CLICOLOR_FORCE` > explicit flag > `CLICOLOR` > `NO_COLOR` > default) | docs.rs (official crate docs) | v0.5.2, current | A |
| 6 | Best practices for TTY detection and output formatting in CLI tools | devbytes.co.in | undated | C |
| 7 | Building CLI apps with TypeScript in 2026 | dev.to | 2026 | C (within 12mo) |
| 8 | `type-flag` — Standard Schema flag validation | GitHub/npm (official README) | current release | A |
| 9 | oclif/core — flag parser error messages (`expects a value`) + commit f05b0c8 | oclif/core official repo | commit 2024-04 | A |
| 10 | forcedotcom/cli issue #2811 — bare flag swallows next flag | GitHub (vendor, cross-checked against oclif/core fix) | open issue | B |
| 11 | Spectre.Console — Best Practices (16-color terminal theming) | spectreconsole.net official docs | current | A |
| 12 | `ftui-core` — Unicode width/grapheme handling caveats | docs.rs (official crate docs) | v0.3.1, current | A |

12 distinct primary sources (floor: 8, met). Freshness floor (≥3 within 12
months of 2026-11-29): confidently met by #2/#3 (CMake 4.1, 2025) and #7
(dev.to, 2026); #6 is undated at its source and is **not** claimed as
recent — reported honestly rather than padded to hit the floor on a guess.

**SOTA delta.** No prior report on this surface discussed color/TTY
environment conventions at all — this is the first pass over that specific
gap, not a delta from a prior one.

**Competitors** (dream-machine's own required comparison set; this surface
is a CLI/TUI ergonomics question, not a research-agent-architecture one, so
most of the fixed list has nothing to compare — stated with reasons, not
silently dropped):

| System | What it does re: this surface | Row |
|---|---|---|
| Sakana AI Scientist | Fully automated paper-writing pipeline; no interactive CLI/TUI surface of its own to compare | none — out of domain (research-report generator, not an operator-facing CLI) |
| OpenHands | Ships a CLI *and* a web UI; its CLI explicitly honors `NO_COLOR`/`--no-color` and auto-detects non-TTY output (standard practice in actively-maintained developer tools) | does it — direct precedent for the fix this finding recommends |
| DSPy / GEPA | Python library, invoked programmatically; no standalone colored-terminal dashboard analogous to `tui.ts` | none — different interaction model (library, not operator CLI) |
| SWE-agent | CLI-driven; output is primarily structured trajectory logs piped to files, not an interactive colored dashboard — color-convention risk is lower by design (plain-by-default logging) | partial — avoids the problem by defaulting to plain, not by honoring the convention |
| AutoGPT lineage | Historically heavy terminal-color usage (continuous REPL loop); no evidence of `NO_COLOR` support found in a light check of its docs | unknown/likely-none — same gap class, not confirmed first-hand tonight |

**Candidates** (5, scored 1–5 on fit/novelty/testability/measurability/production-value/reviewability; ✱ = imports an external technique rather than patching an internal defect):

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Sum |
|---|---|---|---|---|---|---|---|---|
| C1 ✱ | Honor `NO_COLOR` (and `CLICOLOR=0`) in `tui.ts`'s color-proxy decision, beneath the existing `--no-color` flag | 5 | 4 | 5 | 5 | 3 | 5 | **27** |
| C2 ✱ | Auto-disable color when `process.stdout.isTTY` is falsy (clig.dev), same decision point | 5 | 3 | 4 | 4 | 3 | 5 | 24 |
| C4 | Extend `stringFlag()` to the 9 remaining unguarded call sites | 5 | 1† | 5 | 5 | 5 | 4 | 25 |
| C3 ✱ | Replace the hand-rolled flag parser with a Standard-Schema-validated one (`type-flag` + Zod/Valibot) | 4 | 4 | 2 | 3 | 4 | 1 | 18 |
| C5 | Grapheme-cluster-aware (not just codepoint-aware) width in `pad()`/`displayWidth` | 3 | 3 | 3 | 3 | 2 | 4 | 18 |

†C4 scores competitively but is **excluded from selection**: it is issue
#214's own already-filed backlog item (2026-11-24, same rotation slot),
so proposing it again tonight would be a duplicate direction, not new
evidence. Scored here only for transparency about why it isn't picked.

Among the remaining, eligible candidates, **C1 wins outright** (27, vs. 24
for the next-best eligible candidate C2). C1 and C2 are closely related
(same decision point, same file) and are deepened together below. At
least 2 eligible candidates (C1, C2, C3) import an external convention
rather than patching an internal defect — the ✱-marked floor is met with
one to spare even after excluding C4 and C3's own low reviewability ruled
it out on separate grounds.

## PASS 2 — DEEPEN (top 2: C1, C2)

**C1 — `NO_COLOR`/`CLICOLOR`.** Algorithm: at the single existing decision
point (`index.ts:798`, `noColor: flags['no-color'] === true`), OR in a
truthy, non-empty `process.env.NO_COLOR`, or `process.env.CLICOLOR ===
'0'`. Complexity: O(1), no new dependency. Reported numbers: none to
import (this is a convention-adoption, not a performance claim) — the
*evidence* is behavioral (ANSI bytes present/absent), not a benchmark
number. Failure modes: precedence ambiguity if a future `--color`/
`CLICOLOR_FORCE` override is added without an explicit, tested order
(`should-color`'s documented order — `CLICOLOR_FORCE` > explicit flag >
`CLICOLOR` > `NO_COLOR` > default — is the candidate precedent, not yet
adopted here). Production constraint: must not change the colored-path
default when no env var is set (regression risk to existing
`noColor:false` tests).

**C2 — TTY auto-detection.** Algorithm: same decision point, OR
`!process.stdout.isTTY`. Complexity: O(1). Failure mode flagged by source
#12 (`ftui-core`): terminal self-reports of color capability are
unreliable, but `isTTY` itself (a Node.js core property, not a capability
probe) is a much narrower, well-supported check — lower risk than full
capability detection. Interacts with C1: a `CLICOLOR_FORCE`-style override
must be able to force color back on even when `!isTTY` (e.g. piping to
`less -R`), which C1 alone doesn't provide — noted as a joint design
constraint for whichever night implements this.

**Baseline / metric / threshold (for the eventual IMPLEMENT night, not run
tonight):** baseline = current `renderDashboard`/`tui` output under
`NO_COLOR=1` and under `isTTY=false`, both containing ANSI SGR bytes
(count > 0, confirmed live tonight). Metric = ANSI SGR byte count in output
under those two conditions. Threshold = 0, with an explicit regression
test that the *colored* path (no env var, is-a-TTY) still emits non-zero
ANSI bytes (protecting against the inverse bug, as `verdictColor` leaking
through `--no-color` already taught this repo once, PR #103).

## PASS 3 — ATTACK (independent critic)

- *Already solved here?* No — grepped `packages/cli/src/*.ts` for
  `NO_COLOR`/`isTTY`: zero matches. Live-confirmed the bug on tonight's
  build (20 ANSI escapes survive `NO_COLOR=1`).
- *Falsifiable?* Yes — trivially: run with/without the env var, count ESC
  bytes.
- *Gameable?* No — this isn't benchmark-sensitive; it's a direct behavioral
  check with no corpus to overfit.
- *Leaks evaluation data?* No.
- *Simpler alternative?* The fix itself (C1) is already the simplest
  alternative to the already-rejected C3 (full parser replacement) —
  C3 loses on reviewability (1/5: a parser swap is not a <300-line, one-
  conceptual-change diff and risks the exact kind of silent regression
  this repo's own ledger has repeatedly punished).
- *Survives adversarial input?* Open question, correctly left open: the
  no-color.org spec text found tonight was ambiguous on whether an
  explicitly-empty `NO_COLOR=""` counts as "set" — two secondary sources
  disagreed. This is a real design decision for whichever night implements
  C1, not resolved here by guessing.
- *Verdict:* candidate survives the attack; nothing kills it. (No
  implementation happens tonight — RESEARCH-ONLY stops here per STEP 1.5.)

## Frozen hypothesis (STEP 3.3 — before any evaluation; none run tonight)

> Given `dream-machine`'s `tui`/dashboard output in a non-interactive
> context (output piped/redirected, or `NO_COLOR`/`CLICOLOR=0` set in the
> environment), when the color-decision path at `tui.ts:140` is extended
> to also check `process.env.NO_COLOR`, `process.env.CLICOLOR`, and
> `process.stdout.isTTY` (in addition to the existing `--no-color` flag),
> then the rendered output should contain zero ANSI SGR escape sequences
> by default in that environment — matching the no-color.org and clig.dev
> conventions — subject to: the explicit `--no-color` flag continuing to
> force color off unconditionally, the already-colored default path (TTY,
> no env var set) continuing to emit non-zero ANSI bytes unchanged (no
> regression to PR #103's fix), and an explicit, tested precedence order
> if a future `--color`/`CLICOLOR_FORCE` override is added.

## Benchmarks / Evaluation

`EVALUATED=no`. Per STEP 5's testability gate, tonight's MODE is
RESEARCH-ONLY (STEP 1.5): no candidate is built, no baseline/candidate A/B
is run, and no Darwin pass applies. `VERDICT=INCONCLUSIVE` — not because
the experiment ran and failed to distinguish candidate from baseline, but
because no experiment was run tonight by design; the finding is recorded
to the implementation backlog (via the issue filed below) for a future
IMPLEMENT night to pick up, SOTA-refresh, freeze the hypothesis above (or
a refined version of it) immediately before building, and evaluate for
real. The only thing evaluated for real tonight is the *existence* of the
bug itself, which was live-reproduced (not inferred from logs):
`NO_COLOR=1 node packages/cli/dist/bin.js tui --path docs/dream-cycle/LEDGER.md | grep -c $'\x1b'` → `20` (nonzero; expected `0` after a correct fix).

## Security review (STEP 15)

No prompt-injection, credential, filesystem/network-scope, or
cross-agent-authority surface here — this is a pure output-formatting
convention in a local CLI tool with no network or credential access. No
MCP/tool authority implications. Lowest-severity surface class tonight.

## Witness

Canonical hash over this file's bytes up to (not including) this `## Witness`
heading — see `@dream-machine/witness`'s `report-witness` module (issue
#112) for why: hashing the whole file including this section would be
self-referential. Reproduce with:
`dream-machine witness stamp docs/dream-cycle/2026-11-29-developer-experience-report.md 71d607bea6608180b8c41980dc5386526d3f1f16 --report`.

```
report_sha256 : c2ab298660c47a8649e0790b259df2efefdffd10649fe1ad52b734f060fa041f
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 6e860cccf69f5dd970c8605e48f53346dc761e12f20159fd0ef5d66895a7dd58
```

Verify end-to-end (self-contained, from the committed file alone):
`dream-machine witness verify-report docs/dream-cycle/2026-11-29-developer-experience-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16`
→ expected `✓ witness VALID — report is self-contained and bound to its declared commit`.

Additional reproduction of the underlying finding (not just the hash):
re-run `NO_COLOR=1 node packages/cli/dist/bin.js tui --path docs/dream-cycle/LEDGER.md | grep -c $'\x1b'`
against commit `71d607bea6608180b8c41980dc5386526d3f1f16`; expect `20`
(nonzero — the bug).

## Three concrete next steps

1. **Implement C1+C2 together** on a future `developer-experience`
   IMPLEMENT night: a <50-line, one-conceptual-change diff at
   `index.ts:798`/`tui.ts:140`, with the regression test protecting the
   already-colored default path (per PR #103's lesson) and an explicit
   test for `NO_COLOR=""` vs unset once the spec ambiguity flagged in PASS
   3 is resolved by reading no-color.org's actual canonical text directly
   (not a secondary citation).
2. **Decide and document the precedence order** (`CLICOLOR_FORCE` > `--no-color`/`--color`
   flags > `CLICOLOR` > `NO_COLOR` > default, per the `should-color`
   crate's documented convention) *before* writing code, so the eventual
   PR's hypothesis is falsifiable against a named order, not an implicit
   one.
3. **Audit `renderDashboard`'s non-TTY behavior end-to-end** (box-drawing
   characters, `…` truncation glyphs) once color is conditionally
   suppressed — plain-text piping consumers (e.g. a future CI log) may
   also want ASCII-only borders, a related but separately-scoped follow-on
   explicitly deferred, not folded into this finding.
