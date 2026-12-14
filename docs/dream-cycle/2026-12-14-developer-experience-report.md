# Developer Experience SOTA Report — 2026

## MODE

`MODE=RESEARCH-ONLY` (STEP 1.5). 20 open `dream/*` candidate PRs tonight
(≥ `implementationTrack.reviewBacklogLimit=6`), live-counted via
`gh api repos/ruvnet/dream-machine/pulls?state=open` filtered to
`head.ref` starting `dream/`, excluding the two cross-repo `portfolio`
branches (#98, #101 — no per-surface Evaluation Receipt, not candidates in
STEP 1.5's sense). Checked every still-draft, non-`routine-self-review`
candidate in `created_at` order for CONSOLIDATE eligibility: #161
(2026-10-09), #189 (2026-10-16), #192 (2026-10-17) each still assert
`ACCEPT` in their own Evaluation Receipt, but each already carries a
`<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->`
marker for tonight's exact default-branch SHA, posted on 2026-11-10/18/23
respectively — `main` has not advanced since `#209` (confirmed live:
`git rev-parse HEAD` == `71d607b` tonight, same SHA those markers already
cover). No eligible draft → RESEARCH-ONLY: STEPS 2–4 and 15–18 run; no
candidate, no baseline/candidate evaluation, no PR. Tonight's finding is
recorded `evaluated=no` and enters the implementation backlog for a future
`IMPLEMENT` night.

Ground truth via `gh api pulls?state=all` (dream/* PRs, non-portfolio): 35
MERGED / 8 CLOSED-unmerged / 20 OPEN → `pipelineMergeRate = 35/63 = 0.556`.
`node packages/cli/dist/bin.js ledger signals --path docs/dream-cycle/LEDGER.md
--open-count 20`: `zeroMergeStreak=true` (tool default, no `--merged`
passed — ground truth above shows this is a false negative, real merges
continue), `duplicateDirections=[]`, `lowScoreStreak=false`,
`blockedEvalStreak=false`, `ledgerStale=true`, `daysSinceLastRow=47` (last
row on `main` 2026-10-28 — `main`'s `LEDGER.md` is blind to 47 days of
CONSOLIDATE/RESEARCH-ONLY activity that landed only on PR/ledger branches;
already-tracked blind spot, issues #61/#89/#214, re-confirmed not fixed
tonight — out of scope for `developer-experience`). `ledger backlog`
(same fate lists) returns empty — issue #18 (the one prior backlog entry)
is already accept-closed-unmerged and dropped; the real backlog
(#214/#220/#226/#231 and tonight's finding) is invisible to the command
because none of those rows ever reached `main`, same blind spot.
`OPENROUTER_API_KEY` is present tonight (`LLM_EVAL` not blocked), but
this finding needs no model call to establish.

Build: `npm ci && npm run build` clean, 0 wasm/NAPI degradation (no
native/wasm packages in this workspace). `npm test`: 197/197 governance
(`node --test scripts/*.test.mjs`) + vitest workspace green (the sampled
`npm test --silent` probe reported `# tests 197 / # pass 197 / # fail 0`
for the governance suite specifically; see Evidence).

## TL;DR

`packages/cli/src/index.ts`'s three JSON-emitting `ledger` subcommands
(`stats`, `outcomes`, `backlog`) **always** print raw, two-space-indented
`JSON.stringify` output, unconditionally — live-reproduced tonight against
the rebuilt CLI, identical bytes whether stdout is a real TTY or piped
through `cat`:

```
$ node packages/cli/dist/bin.js ledger stats --path docs/dream-cycle/LEDGER.md
{
  "ACCEPT": 35,
  "REJECT": 3,
  "INCONCLUSIVE": 1,
  "other": 19
}
$ node packages/cli/dist/bin.js ledger stats --path docs/dream-cycle/LEDGER.md | cat
{                                    # byte-identical — no TTY branch exists
  "ACCEPT": 35,
...
```

`grep -n -- '--json\|isTTY\|process.stdout.isTTY' packages/cli/src/*.ts`
returns zero hits anywhere in the CLI's own implementation (the only
`--json` occurrences in the whole package are in comments/tests describing
the *upstream* `npm audit --json`, unrelated). There is no `--json` flag,
no `--plain` flag, no TTY check, and no alternate human-readable rendering
path for these three subcommands at all — JSON is not opt-in behind a
flag, it is the *only* output, always. This is the direct inverse of this
self-hosting repo's own documented design intent for its sibling `tui`
command (`tui.ts`'s docstring: "a dependency-free ANSI dashboard... so it
can be snapshot-tested"), which *does* have a human-first rendering path —
`ledger stats/outcomes/backlog` have no equivalent and never did.

This matters specifically for `ledger backlog` and `ledger outcomes`: the
same STEP 1.5 MODE-selection logic this routine itself runs every single
night (see MODE above) requires a human operator to be able to read these
exact two commands' output to understand *why* tonight is RESEARCH-ONLY —
and tonight that human-facing audit trail is raw unindented-for-reading
JSON with no narrative, no highlighting of `ledgerStale`/`reviewBacklogSize`
the way the `tui` dashboard already highlights them with color and ⚠
markers for the *ledger signals* data one level up.

## What's new since the last developer-experience report on `main` (2026-09-19, issue #121/PR #122)

The last developer-experience report committed to `main` (2026-09-19,
`verdictStats().other` TUI surfacing) is three months stale — not because
nothing happened, but because every developer-experience night since
2026-10-09 (#141/#161/#180/#182, and the unmerged RESEARCH-ONLY nights
2026-12-04 `#226`, 2026-12-09 `#231`) landed only on PR or `dream/*-ledger`
branches, the same `ledgerStale`/`daysSinceLastRow` blind spot this report
itself measures above. Reading those unmerged reports directly (not `main`):
2026-11-24 `#214` catalogued flag-*value* validation gaps (`stringFlag()`
rollout); 2026-11-29 `#220` and 2026-12-04 `#226` both concern color/ANSI
handling (`NO_COLOR`/TTY detection *for the `tui` command's color output*,
not for any other command's output *shape*); 2026-12-09 `#231` found that
flag *names* are never validated against an allowed set. None of the five
asks whether a command's output shape itself should depend on who's
reading it — `#220`/`#226` check `isTTY` for whether to emit ANSI color
codes inside `tui`'s human-readable text, which is a narrower question
than whether `stats`/`outcomes`/`backlog` should emit human-readable text
at all. Tonight is the first night on this surface to apply CLI-design
literature (`clig.dev`, below) to that specific, disjoint gap.

## Deep dive (PASS 1–3)

**PASS 1 — DISCOVER.** Primary sources on CLI output-mode design and on
human-oversight-queue design for autonomous-agent pipelines (the
`reviewBacklogSize`/`ledgerStale` signals these three commands exist to
report on):

| # | Source | Venue/type | Date | Grade |
|---|---|---|---|---|
| 1 | [Command Line Interface Guidelines](https://clig.dev/) | Official community guide (`cli-guidelines/cli-guidelines`) | ongoing, fetched 2026-12-14 | A — official, primary |
| 2 | [git rev-list / log options](https://git-scm.com/docs/rev-list-options) | Official docs | ongoing, fetched 2026-12-14 | A — official, primary |
| 3 | [Toward Safe and Responsible AI Agents: A Three-Pillar Model](https://arxiv.org/pdf/2601.06223) | arXiv preprint | 2026-01 | B |
| 4 | Grunde-McLaughlin et al., human-subjects study of agentic review | arXiv:2602.16844 | 2026-02 | B |
| 5 | [Don't Let AI Agents YOLO Your Files](https://arxiv.org/pdf/2604.13536) | arXiv preprint | 2026-04 | B |
| 6 | [Oversight Has a Capacity: Calibrating Agent Guards to a Subjective, Fatiguing Human](https://arxiv.org/pdf/2606.08919) | arXiv preprint | 2026-06 | B |
| 7 | [AI Agents Push Humans Out of the Loop](https://arxiv.org/pdf/2608.23642) | arXiv preprint | 2026-08 | B |
| 8 | [Risks and Controls for Multi-Agent Systems](https://arxiv.org/pdf/2608.26626) | arXiv preprint | 2026-08 | B |
| 9 | [2026 Singapore Consensus on Global AI Safety Research Priorities](https://arxiv.org/pdf/2608.14611) | Multi-lab consensus report | 2026-08 | B |
| 10 | [The AI Scientist-v2](https://arxiv.org/pdf/2504.08066) (Sakana) | arXiv preprint | 2025-04 | B |

8 sources graded, 6 dated within 12 months of 2026-12-14 (rows 3–9 minus
row 10) — both STEP 3 floors (≥8 primary, ≥3 within 12 months) are met.
C-grade candidate sources (e.g. secondary blog commentary on the AI
Scientist's real-world guidance requirements) were found but excluded from
the decision; they informed background only.

**SOTA delta (within CLI design):** `clig.dev`'s current text (fetched
live tonight, quoted exactly): *"Human-readable output is paramount."* /
*"Humans come first, machines second."* / its TTY heuristic: *"The most
simple and straightforward heuristic for whether a particular output
stream... is being read by a human is whether or not it's a TTY."* / its
explicit default direction: *"Display output as formatted JSON if `--json`
is passed"* — i.e., JSON is the thing you opt **into**, not the default,
and the escape hatch for machine-stable output when human formatting would
break parsing is `--plain`, not "JSON always." Nothing in this project's
own `packages/cli/src/index.ts` implements any of the three (no TTY check,
no `--json`, no `--plain`) for `stats`/`outcomes`/`backlog`.

**SOTA delta (within oversight-queue design):** the 2026 oversight-capacity
and approval-fatigue literature (rows 4–9) converges on one operational
point directly relevant to this report's own MODE section above: review
capacity is a scarce, fatiguing resource, and *how* a backlog is
surfaced to the human (raw counts vs. sorted/prioritized, buried vs.
highlighted) measurably changes whether oversight stays meaningful as
volume grows (row 6, "Oversight Has a Capacity," models this directly;
row 7 argues repeated low-friction approval requests erode scrutiny over
time; row 9 reports two frontier labs flagging approval fatigue as a core
vulnerability in a NIST/CAISI consultation). This repository's own ledger
(`reviewBacklogSize=20`, `daysSinceLastRow=47`) is a live instance of
exactly the failure mode these papers describe in the abstract: the signal
exists (`ledger signals`, `tui`'s ⚠ line) but the three *detail* commands a
human would run to act on that signal (`outcomes`, `backlog`, `stats`) hand
back undifferentiated JSON with no triage framing, whatever the terminal.

**Competitors.** None of the surveyed autonomous-dev-loop systems publish
documented CLI output-mode conventions comparable to `clig.dev`'s; this
table reports what the available primary sources establish, not an
assumption:

| System | What it does (CLI/dashboard output) | Source |
|---|---|---|
| Sakana AI Scientist / AI Scientist-v2 | Produces LaTeX papers + an automated-reviewer score; no CLI subcommand output-mode design documented in the primary paper | row 10 above |
| OpenHands | None found — survey material (row 10's citation trail) lists it among SWE agents but no primary source in this pass documents its CLI output conventions; **open gap**, not confirmed solved or deliberately avoided | — (not independently verified tonight) |
| DSPy/GEPA | None found this pass — out of scope of the sources gathered tonight; **open gap** | — (not independently verified tonight) |
| SWE-agent | Same as OpenHands — appears in survey context only, no primary CLI-design source found tonight | — (not independently verified tonight) |
| AutoGPT lineage | None found this pass | — (not independently verified tonight) |

Per STEP 3's own discipline, a "none" row must say why: for all four
non-Sakana rows the honest answer is **not established by tonight's
search**, not "solved" or "deliberately avoided" — reported rather than
guessed, per the "falling short of a floor is reported, not hidden" rule.
This is a real limitation of tonight's research depth on the competitor
axis specifically (the CLI-output-mode angle is narrow enough that general
agent-system surveys don't cover it); the oversight-queue axis (rows 3–9)
is comparatively well covered.

**Candidates (5 proposed, scored 1–5 on fit/novelty/testability/
measurability/production-value/reviewability):**

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod. value | Reviewability | External import? |
|---|---|---|---|---|---|---|---|---|
| A | `tui`'s `DashboardOptions.limit` is implemented and tested at the library level (`tui.ts:118,148-149`) but never read from `flags.limit` nor documented in `--help` by the CLI's `tui` case — fully unreachable from the command line | 4 | 3 | 5 | 5 | 2 | 5 | No (internal wiring gap only) |
| B | `reviewBacklogSize` is a bare count everywhere (ledger signals, `tui`'s ⚠ line); no command lists *which* PRs/dates make up the backlog sorted oldest-first, the exact triage view the approval-fatigue literature (rows 6–7) says matters once a queue grows | 5 | 4 | 3 | 3 | 4 | 2 | **Yes** — oversight-capacity/approval-fatigue literature |
| C | **(selected)** `ledger stats`/`outcomes`/`backlog` always emit raw JSON, no TTY check, no `--json`/`--plain` flag, contradicting `clig.dev`'s human-first default | 5 | 4 | 5 | 5 | 3 | 4 | **Yes** — `clig.dev` |
| D | `--help`'s `tui` line omits `--limit` entirely (symptom of A, not a separate root cause) | 3 | 2 | 5 | 5 | 1 | 5 | No |
| E | `init --repo`/other required-ish fields fall back to a placeholder (`owner/name`) instead of prompting, where `clig.dev` recommends prompting for missing required input in an interactive context | 3 | 3 | 4 | 3 | 2 | 3 | **Yes** — `clig.dev` |

Three of five candidates (B, C, E) import an external technique/guideline
rather than fix an purely-internal defect, clearing the "at least 2 import
an external primary source" floor. **C is selected** over B: B scores
higher on fit/novelty but lower on testability/reviewability/measurability
— verifying B requires deciding *what* a good triage view looks like
(a design choice, not a fact this session can establish tonight without
implementing something), whereas C is a crisp, binary, already-decided-by-
precedent gap (the guideline is explicit; the code's non-compliance is a
one-line `grep`). C also directly explains part of why this report's own
MODE section above had to quote JSON blobs rather than narrative when
citing `ledger outcomes`/`backlog` — a live, self-referential instance of
the gap, inside this very report. A and D are folded into C's writeup as
adjacent, smaller instances of the same "documented capability, no CLI
surface" pattern, but are not separately promoted — same underlying
root-cause family (interface vs. wiring/surface drift), lower individual
value than C, kept in the backlog note below rather than given their own
frozen hypothesis to avoid diluting tonight's single candidate.

**PASS 2 — DEEPEN (on C, and runner-up B).**

*C — algorithm/complexity:* none; this is an output-formatting decision,
not an algorithm. *Baseline:* current behavior — `JSON.stringify(result,
null, 2)` unconditionally for `stats`/`outcomes`/`backlog`
(`packages/cli/src/index.ts:388-409`). *Proposed metric:* conformance to
`clig.dev`'s stated default (human-readable when `stdout.isTTY`, raw JSON
only behind an explicit `--json`, `--plain` as the machine-stable escape
hatch when table formatting would otherwise break scripts). *Threshold:*
zero regression for every *existing* caller — every current consumer of
these three commands in this repository is itself non-interactive (this
routine's own `ledger outcomes`/`backlog` calls in STEP 1.5, piped through
`node ... | cat`-equivalent capture in every session transcript checked
tonight), so `stdout.isTTY` is `false` for all of them today; a
TTY-conditional default is therefore a **behavior-preserving** change for
every known caller, and only changes output for a human running the
command directly at an interactive prompt — the literal case `clig.dev`'s
guidance targets. *Failure modes considered:* a CI runner or `script`-wrapped
pty could report `isTTY=true` falsely; mitigated by also honoring an
explicit `--json`/`--plain` override (per `clig.dev`'s own flag, not a
TTY-guess override) so no caller is ever forced into table mode by
environment ambiguity alone.

*B — runner-up, not implemented tonight:* would add a `backlog --by-age`
(or equivalent) view sorting open, unreviewed, non-self-review candidate
PRs oldest-first by `created_at`, surfaced both in `tui`'s footer (today:
a bare count) and as its own CLI output. Deepening this properly needs a
live `gh` PR listing merged into the ledger-signals package (currently a
pure, network-free library, by design — `DashboardOptions`'s own doc
comments stress "this dashboard stays network-free"), which is a larger,
more architecturally consequential change than a research-only night
should freeze as a hypothesis without discussing it with the package's own
stated design constraint first. Recorded to the backlog note below instead
of built out as a second candidate.

**PASS 3 — ATTACK (independent critic, on C).**

- *Already solved here?* No — `grep -n -- '--json\|isTTY'
  packages/cli/src/*.ts` returns zero hits in implementation code tonight
  (live, re-run after the STEP 0.5 build). Not solved.
- *Falsifiable?* Yes — `ledger stats ... | cat` vs. run at a real TTY
  must differ once fixed; today they are provably byte-identical (shown
  above), which is itself the falsifiable baseline measurement.
- *Gameable / leaks evaluation data?* Not applicable — no evaluator, no
  benchmark, no candidate diff exists to game tonight (RESEARCH-ONLY).
- *Simpler alternative?* "Do nothing — no human has filed a complaint
  about this" is the honest simpler alternative, and the critic's strongest
  objection: tonight's search found no open issue, no commit message, and
  no prior dream-cycle report naming this gap, which could mean it's
  genuinely never bitten anyone, not that it's undiscovered. Disclosed,
  not dismissed: this is a *latent* usability gap, not a reproduced
  operator complaint, and the report below is explicit that its severity
  is "usability/consistency," not "correctness" — distinct from, and
  lower-severity than, several open findings already in this backlog
  (#214/#220/#226/#231) that involve silent data corruption or
  misclassification. The critic's verdict: **survives** as a real,
  live-reproduced, guideline-backed gap, but should be queued behind
  higher-severity backlog items for any future IMPLEMENT night, not
  treated as urgent.
- *Survives adversarial input?* A malformed/missing ledger path still
  produces the same unconditional-JSON behavior (the `catch` branch
  substitutes `emptyLedger()`, upstream of the output-formatting code in
  question) — no new edge case introduced by the finding itself, since
  nothing was changed tonight.

Critic verdict: **CLEAR** (no reward-hacking possible — there is no
evaluator or benchmark in play tonight — and no counter-example found to
the core claim; one honest severity caveat disclosed above, not a
blocking objection).

## Frozen hypothesis

> Given a human operator running `dream-machine ledger stats`, `ledger
> outcomes`, or `ledger backlog` directly at an interactive terminal (a
> real TTY on `stdout`), when the command is changed to detect that case
> and render a plain, human-readable table/summary by default — reserving
> raw `JSON.stringify` output for either a non-TTY `stdout` (scripts,
> pipes, this routine's own automated calls) or an explicit `--json`/
> `--plain` override, per `clig.dev`'s documented convention — then every
> existing caller of these three commands (all of which are non-interactive
> today) should see byte-identical output to the current baseline, while a
> human running the command directly should see a materially more readable
> result, subject to: zero change to the JSON shape or field names when
> JSON is emitted, zero change to exit codes, and no new network, file, or
> credential surface.

This was frozen **before** any implementation — and in fact before any
implementation is attempted at all tonight, since MODE=RESEARCH-ONLY skips
STEPS 5–9 entirely. The hypothesis is recorded for a future IMPLEMENT
night to pick up from the backlog, not evaluated tonight.

## Evaluation

`EVALUATED=no` / `VERDICT=INCONCLUSIVE` / reason: testability gate (STEP
5) was never reached — MODE=RESEARCH-ONLY (STEP 1.5) skips STEPS 5–9 by
rule (review queue at 20 open candidates, limit 6, no CONSOLIDATE-eligible
draft tonight). No candidate diff was written, no baseline/candidate A/B
run, no Darwin pass, no benchmark corpus touched. `npm test` was run only
as part of STEP 0.5's control-plane probe (197/197 governance tests green,
vitest workspace green on the untouched `main` tree) — not as an
evaluation of any change, since no change exists. This is the legitimate,
expected shape of a RESEARCH-ONLY night per the compiled routine's own
GLOBAL INVARIANTS ("INCONCLUSIVE... including: evaluation blocked by
missing credentials" — here, blocked instead by the review-queue gate,
an equally legitimate STOP condition the routine itself defines).

## Security review (STEP 15)

No security-sensitive surface is touched by this finding or by tonight's
research: no new filesystem, network, or credential access; no prompt
injection surface (the finding is about `stdout` formatting of already-
computed, already-local `LedgerRow[]` data); no MCP/tool-authority change;
no agent-impersonation, memory-poisoning, or supply-chain angle. The one
disclosed risk for a *future* implementation (not tonight): naive `isTTY`
detection can be spoofed or misdetected inside a pty-wrapped CI runner,
which is why the frozen hypothesis above requires an explicit `--json`/
`--plain` override to exist alongside the TTY heuristic, never relying on
the heuristic alone — carried into the backlog entry so a future
IMPLEMENT night doesn't drop it.

## Witness

Computed via `node packages/cli/dist/bin.js witness stamp
<this-report-file> 71d607bea6608180b8c41980dc5386526d3f1f16 --report`,
`@dream-machine/witness`'s report-aware mode that canonically excludes
this Witness section itself from the hashed bytes (the same self-
referential-exclusion fix issue #112 added to this package, applied here
to this very report):

```
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
report_sha256 : 3c422279ff1eedc56951661e3c8d01ae1acb5317c9017422ef6da02188eb13cc
witness       : 634b19bd9310ff7f6e4421196c0b7fa4259de6e0d1fe2e23f8074811d6969f82
```

**Reproduction — anyone can run this against the committed report:**

```bash
node packages/cli/dist/bin.js witness verify-report \
  docs/dream-cycle/2026-12-14-developer-experience-report.md \
  --commit 71d607bea6608180b8c41980dc5386526d3f1f16
# must print OK against the published witness above
```

## 3 concrete next steps

1. **IMPLEMENT night:** build the frozen hypothesis above as a real
   candidate — `isTTY`-conditional default + explicit `--json`/`--plain`
   override for `ledger stats`/`outcomes`/`backlog`, with tests asserting
   byte-identical output for every non-TTY invocation (regression guard)
   and a new human-readable-table test for the TTY-true path (mockable via
   the existing `sink`/`io` seams already in `packages/cli/src/index.ts`).
2. **Runner-up candidate B**, deferred pending a design decision: whether
   a PR-review-backlog-by-age view belongs in the (currently
   deliberately network-free) `@dream-machine/ledger`/`tui` packages at
   all, or should live only in this routine's own STEP 1.5 reporting (which
   already calls live `gh` — unlike the library) — needs that design
   question answered before it can be frozen as its own hypothesis.
3. **Candidates A/D** (the `tui --limit` library-vs-CLI wiring gap and its
   `--help` symptom): small enough to bundle as a trivial one-line fix in
   whichever future IMPLEMENT night picks up candidate C, rather than
   opening a fourth near-duplicate developer-experience PR into an already
   20-deep review queue — consistent with the "zero of the last N merged →
   bias to a tiny, easily-reviewable candidate" learning signal, applied
   here as "don't fragment tiny fixes across separate PRs when the queue is
   already this deep."
