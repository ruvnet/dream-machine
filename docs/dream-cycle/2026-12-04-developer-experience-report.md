# Developer Experience SOTA Report — 2026

Dream Cycle 2026-12-04 · DEEP=`developer-experience` · SCAN=`cli`,`tui` · SLOT=4 (`20261204 % 5 == 4`)

## TL;DR

`@dream-machine/ledger`'s `escapeCell()` (`packages/ledger/src/index.ts:65-70`) only
neutralizes two things before a value becomes a `LEDGER.md` table cell: CR/LF
(`\r?\n` → space) and `|` (→ `\|`). It does **not** touch raw ANSI/C0/C1
control bytes — in particular the ESC byte (`0x1B`) and anything that follows
it (CSI/OSC/DCS sequences). `packages/cli/src/tui.ts`'s renderer
(`TOKEN_RE`/`displayWidth`/`pad`) independently passes any byte whose
`charCodeAt(0) === 0x1b` straight through as a zero-width "ANSI token" —
**not just the narrow `\x1b[...m` SGR color sequences its own regex matches**,
but any lone ESC byte, including the first byte of an OSC/DCS/APC/PM/SOS
sequence the regex doesn't recognize as a unit. Live-reproduced end-to-end
through the real built CLI tonight (commit `71d607b`): a `ledger append
--finding` value containing a raw OSC-0 "set window title" sequence
(`\x1b]0;PWNED\x07`) is written byte-for-byte into the committed
`docs/dream-cycle/LEDGER.md`, and `dream-machine tui --no-color` reproduces it
verbatim to the terminal — **`--no-color` does not help**, because the
injected bytes live in the row *data* (`r.finding`/`r.deep`/etc.), not in the
`c.*` SGR template strings that flag gates. This is a textbook **CWE-150
(Improper Neutralization of Escape, Meta, or Control Sequences / "ANSI
injection")** on this repo's own durable-memory artifact and its own
operator-facing TUI — the same bug class patched this year in a sibling
Claude-Code-ecosystem terminal tool (Claude HUD, CVE-2026-47090) and in two
other 2025-2026 CVEs below. Not previously flagged: no open issue or PR in
this repo mentions escape/control-byte neutralization (checked tonight,
`is:issue`/`is:pr` search for "escape injection", "OSC terminal", "control
character", "terminal title" — only unrelated hits, see Ledger Check). Not
implemented tonight — `MODE=RESEARCH-ONLY` (review queue full, no eligible
CONSOLIDATE target) — recorded to the implementation backlog per STEP 1.5
rule 2.

## What's New (SOTA delta vs. the most recent report on this surface)

The most recent `developer-experience`/`cli`,`tui` finding on `main`'s
reachable history is the 2026-09-19 report (`renderDashboard`'s `other`
bucket, PR #122, merged). Two further RESEARCH-ONLY nights on this exact
rotation slot happened since but never reached `main` (ledger rows live only
on their own branches — the same `ledgerStale` blind spot tracked by issues
#61/#89/#214/#220): 2026-11-24 (issue #214, `stringFlag()` rollout gap, 9
sites) and 2026-11-29 (issue #220, `NO_COLOR`/`CLICOLOR`/TTY detection gap).
Both are still open, unimplemented backlog items — read in full tonight to
confirm no overlap (see Ledger Check). What's new since all three: a
**distinct failure class** in the same two files. #214 is about *flag-value*
parsing crashes; #220 is about color being emitted when the user *asked for
none* (an opt-out the user controls); tonight's finding is about *arbitrary
attacker/producer-controlled bytes* being faithfully replayed to the terminal
*regardless of any flag the user sets* — a strictly more severe class
(terminal control, not just unwanted color), and the first `security`-labeled
finding proposed on this rotation slot. External SOTA also moved: CVE-2026-47090
(Claude HUD) and CVE-2026-54162 (Ember) are both from this year, i.e. after
every prior report on this surface — this exact bug class has live, dated
precedent newer than this repo's last developer-experience finding.

## SOTA Sources (graded)

| # | Source | Venue/Type | Date | Grade | Relevance |
|---|---|---|---|---|---|
| 1 | CWE-150, "Improper Neutralization of Escape, Meta, or Control Sequences" | MITRE CWE (official taxonomy) | Living entry, cited 2026 | A | Exact classification; MITRE's own text explicitly calls out LLM output as a source and recommends stripping escape codes before terminal/rendering-engine output — directly names this repo's own architecture (an LLM-authored ledger rendered by a terminal dashboard) |
| 2 | CVE-2026-47090 / VulnCheck advisory, "Claude HUD: terminal injection via OSC 8 hyperlinks" | VulnCheck + NVD + GitHub (jarrodwatts/claude-hud PR #487, commit `234d9aad`) | 2026 (patched this year) | A | Reproducible, patched, same ecosystem (a Claude-Code-adjacent terminal status tool) and nearly identical root cause: raw untrusted values (`cwd`, `branchUrl`) built into an escape sequence without stripping control characters |
| 3 | CVE-2026-54162, "Ember: unneutralized terminal escape/control sequences from Caddy logs injected into operator's TUI" | GitLab Advisory DB | 2026 | A | Closest direct structural analog found tonight: a TUI renders externally-sourced log *fields* (here: ledger *Finding* cells) without neutralizing control bytes first |
| 4 | CVE-2025-58160, tracing-subscriber ANSI escape injection | GitHub/GitLab Advisory DB (Rust `tracing-subscriber`) | 2025 | A | Official fix precedent: logged untrusted input carrying ANSI escapes into terminal output; fixed by escaping at the point data enters the log sink, the same boundary as this repo's `escapeCell()` |
| 5 | STÖK, "Weaponizing Plain-Text ANSI Escape Sequences as a Forensic Nightmare" | Black Hat USA 2023 (official conference talk + slides) | 2023 (>12mo old; background) | B | Canonical public demonstration that `cat`/`grep`/`less`/CI log viewers replay OSC 52 clipboard writes and fake prompts from plain-text log files — generalizes directly to `dream-machine tui` reading `LEDGER.md` |
| 6 | CyberArk, "Don't Trust This Title: Abusing Terminal Emulators with ANSI Escape Characters" | Vendor threat-research blog, cross-checked against MITRE/CVE entries above | 2023-2024 | B | Independent corroboration of the OSC-title-rename and fake-prompt primitives used in tonight's live repro |
| 7 | `execkit` (Rust crate) output-sanitizer source | Published crate source, `docs.rs` | 2026 | B | Concrete implementation precedent: strips C0 control bytes other than newline/tab as defense-in-depth, and special-cases OSC *before* the generic escape rule specifically so a multi-byte OSC sequence can't be swallowed/misparsed — the exact failure mode found in `tui.ts`'s `TOKEN_RE` tonight |
| 8 | `ftui-render` (Rust crate) `sanitize` module source/tests | Published crate source, `docs.rs` | 2026 | B | Independent implementation precedent: test suite explicitly asserts OSC title-change and DCS/APC/PM/SOS payloads are *consumed, not leaked* by a TUI renderer, and that a truncated/malformed escape sequence doesn't panic — both directly applicable acceptance criteria for a future fix here |
| 9 | `codeoid` PR #91, "sanitize terminal output before it reaches the TTY" | GitHub (public PR, real-world fix merged after an audit) | 2026 | C | Single-source but concrete evidence this exact class is being actively found and fixed in other LLM-adjacent coding tools in 2026, not a theoretical concern |

4 of 9 sources (CWE-150 as a living/current reference, #2, #3, #9, plus #4 at
the edge) are dated within 12 months of tonight (2026-12-04), exceeding the
≥3 floor. Grade-C source (#9) informs but does not alone justify anything —
consistent with grades A/B (#1-4, #7-8) carrying the actual recommendation.

## Competitor / Prior-Art Rows (how comparable agentic-dev-tool TUIs handle untrusted-field rendering)

| Project | How it handles untrusted text reaching terminal escape interpretation | Grade | Relevance |
|---|---|---|---|
| Claude HUD (terminal status display for Claude Code) | Did **not** handle it until CVE-2026-47090's patch this year: built OSC 8 hyperlinks from raw `cwd`/`branchUrl` with no control-byte stripping | A (official CVE + patch commit) | Nearest possible comparator: an adjacent Claude-Code-ecosystem terminal tool with the *same* CWE-150 root cause, patched in 2026 — this repo has not yet had its own instance filed, until tonight |
| Sakana AI Scientist | Public reporting pipeline logs per-experiment status as plain text/markdown artifacts, not a live ANSI-driven TUI reading those artifacts back — structurally sidesteps the replay step this bug depends on | C (repo inspection, not reproduced live) | Different architecture avoids the specific vector, not evidence it's "solved" in general |
| OpenHands (OpenDevin) | Session/trajectory TUIs in this ecosystem generally render host-controlled status enums, not free-text fields sourced from a different trust boundary (a markdown ledger editable by any merged PR) — no evidence found tonight of this exact LLM-authored-free-text-replay pattern in its CLI | C (general ecosystem knowledge, not independently reproduced tonight) | Suggests the failure mode is specific to tools (like this one) that render long-lived, externally-editable, free-text records — not universal to agentic TUIs |
| DSPy / GEPA | Structured JSON evaluation logs, consumed programmatically; no standalone colored dashboard that re-renders historical free-text fields to a terminal | n/a | Out of domain for this specific comparison |
| SWE-agent | Plain structured trajectory logs by design, same risk-avoidance-by-architecture pattern as Sakana | C | Same lesson: tools that avoid a persistent, human-editable, terminal-rendered record of free text structurally avoid this bug class |
| Rust TUI ecosystem (`execkit`, `ftui-render`) | Both explicitly sanitize untrusted/LLM-sourced text at render time — strip or consume C0/C1/OSC/DCS/APC/PM/SOS, pass through only a recognized-safe SGR subset | A/B (published crate source + tests) | Direct precedent for the recommended fix shape: a render-time allowlist, not a write-time denylist alone |

All rows are prior-art context for the general failure class; the specific
bug in `escapeCell()`/`tui.ts` was measured directly, live, tonight (grade A)
against this repo's real, built CLI — not inferred from any of the above.

## Candidates (5, scored 1-5: fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate | Source | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Total |
|---|---|---|---|---|---|---|---|---|---|
| C1 | Harden `escapeCell()` to strip/escape all C0/C1 control bytes (not just CR/LF) at write time, mirroring tracing-subscriber's (CVE-2025-58160) fix boundary | External (#4) | 5 | 3 | 5 | 5 | 4 | 5 | 27 |
| C2 | Harden `tui.ts`'s tokenizer to an allowlist (only the exact recognized SGR subset passes as a "token"; any other ESC-initiated sequence is consumed/dropped, not replayed), mirroring `execkit`/`ftui-render`'s render-time sanitizer pattern | External (#7, #8) | 5 | 4 | 5 | 5 | 5 | 4 | 28 |
| C3 | Both C1 and C2 (defense-in-depth: a clean ledger file on disk *and* a renderer that doesn't trust its input even if a future writer regresses or a merged PR hand-edits `LEDGER.md`) | Combines external #4/#7/#8 | 5 | 4 | 5 | 5 | 5 | 4 | 28 |
| C4 | A new `ledger verify` structural check that fails closed if any row contains a C0/C1/ESC byte, as a CI gate (same shape as issues #119/#120's audit-gate precedent in this repo) | Internal (reuses this repo's own CI-gate convention) | 4 | 2 | 5 | 5 | 4 | 5 | 25 |
| C5 | Replace the hand-rolled tokenizer with the `strip-ansi`/`ansi-regex` npm packages | External (general npm ecosystem) | 2 | 1 | 4 | 4 | 2 | 2 | 15 |

C5 loses immediately: `tui.ts`'s own header doc comment states it is
"dependency-free... by design," and this ledger's own history (e.g. the
2026-09-19 report) has repeatedly favored the smallest-diff fix over adding a
dependency for a problem a ~10-line regex already solves locally — adding a
runtime dependency to a CLI that currently ships zero is a disproportionate
response and a reviewability regression (an external package's own regex
could itself lag CWE-150's "neutralize OSC/DCS too, not just CSI color"
guidance, per source #7/#8's critique of plain `strip-ansi`). C4 scores well
but treats a symptom (a bad row already in the file) rather than the two
real boundaries (write and render); it is a good **complement**, not a
substitute, and is recorded as a next step rather than selected tonight.
**C3 is selected** over C1-alone or C2-alone: source #3 (Ember, CVE-2026-54162)
is a TUI-only fix that still leaves the log sink corrupted at the source;
source #4 (tracing-subscriber) is a write-side-only fix that still leaves any
*other* reader of `LEDGER.md` (e.g. GitHub's own markdown renderer, or a
future non-TUI consumer) exposed to whatever wasn't caught at write time —
neither single boundary matches MITRE's own CWE-150 guidance ("neutralize...
before output reaches a terminal **or other rendering engine**"), which reads
as a call for both.

## PASS 2 — Deepen (top two: C2, C3; C3 is C1+C2 so C1's half is covered here too)

**C1/write-time half.** Algorithm: in `escapeCell()`, after the existing
`\r?\n → ' '` and `\| → \\|` passes, add one more pass stripping every
remaining C0 control byte (`\x00`-`\x1f` except the tab already implicitly
allowed through unescaped today) and every C1 byte (`\x80`-`\x9f`, which some
terminals also interpret as 7-bit-unsafe escape introducers). Complexity:
O(n) single regex pass, same order as the two existing passes it sits next
to. Reported numbers (this repo, live tonight): the crafted repro string (71
chars, 1 OSC + 1 SGR injection) currently survives `escapeCell` unchanged;
with the proposed pass, 4 non-printable bytes (`ESC`, `BEL`, two more `ESC`s
in the SGR pair) would be removed, 0 printable bytes affected. Failure mode
if done carelessly: stripping tab (`\x09`) would break any existing Finding
text that legitimately uses it for alignment — must special-case tab
(`\x09`) and keep it unescaped, same as the function already special-cases
newline (converts rather than deletes, to avoid silently losing the
reader's sense that two ideas were separated).

**C2/render-time half.** Algorithm: change `TOKEN_RE`'s matching discipline
from "match the SGR pattern *or* fall back to any single code point" to
"match the SGR pattern *or* match-and-discard a full OSC/DCS/APC/PM/SOS
sequence (ESC + introducer + ... + its own terminator, ST or BEL) *or* fall
back to any single non-ESC code point" — i.e. an ESC byte that isn't the
start of the one recognized-safe SGR shape must not be individually
re-emitted as a "pass-through token" the way `pad()`'s current
`charCodeAt(0) === 0x1b → out += tok; continue` branch does unconditionally.
Complexity: same O(n) scan, one more alternation branch in the regex (the
`execkit`/`ftui-render` sources above use the same two-phase approach:
recognize-and-consume OSC first, generic rule second — specifically to avoid
this repo's bug of a generic rule mis-consuming/mis-replaying a sequence it
doesn't understand). Baseline/metric/threshold for a future IMPLEMENT night:
baseline = `/\x1b\]/.test(renderDashboard(evilLedger))` → `true` (confirmed
live tonight, twice, with and without `--no-color`); threshold for ACCEPT =
that assertion flips to `false` for every OSC/DCS/APC/PM/SOS payload in a
fuzz corpus of at least the Black Hat/CyberArk-documented primitives (title
rename, OSC 52 clipboard, fake prompt via cursor movement), with 0 regression
to the existing SGR-color rendering tests (`packages/cli/src/index.test.ts`,
`packages/cli/src/tui.ts`'s own `displayWidth`/`pad` unit tests) and 0
regression to the 2026-08-19 fix (PR #21, literal-newline-preserving
truncation — tab/newline must stay distinguishable from a stripped escape).

## PASS 3 — Attack (independent adversarial pass on C3)

- **Already solved here?** No — confirmed by direct code reading
  (`escapeCell`/`TOKEN_RE` both read in full) and by live repro through the
  real built CLI, not by log-inference. Re-checked for an unrelated existing
  guard (e.g. a JSON-escaping step before the markdown write) — none exists;
  `appendRow`/`renderRow` write the cell string directly.
- **Falsifiable?** Yes — the exact repro commands in the TL;DR
  (`ledger append --finding "$(printf '...\x1b]0;PWNED\x07...')"` then
  `tui --no-color`, grepped for the raw OSC bytes in the output) are
  deterministic and reproducible by anyone with this repo checked out.
- **Gameable?** No evaluator run tonight (RESEARCH-ONLY) for a candidate to
  game; the *finding* itself cannot be "gamed" toward a false positive — the
  repro greps for the literal injected byte sequence in the rendered output,
  not an inferred side effect.
- **Leaks evaluation data?** N/A — no held-out corpus or benchmark exists for
  this surface; the attack used this repo's own real `ledger append`/`tui`
  binaries against a throw-away ledger copy, never writing to the real
  `docs/dream-cycle/LEDGER.md` (confirmed: `git status` clean throughout this
  investigation, repro files live only under the session scratch directory).
- **Simpler alternative?** Considered and rejected above (C1-alone, C2-alone,
  C4-alone, C5) — see PASS-2/candidate-table reasoning; C3 is the simplest
  fix that closes both the "corrupted durable artifact" and "corrupted live
  terminal" halves of the same root cause.
- **Survives scale and adversarial input?** Not evaluated tonight (no
  candidate diff exists to stress — RESEARCH-ONLY). Flagged as the first
  acceptance-test requirement for whichever future night implements C3: a
  fuzz corpus beyond the one hand-crafted payload used tonight (malformed/
  truncated escape sequences, embedded NUL, C1 8-bit codes, nested/overlapping
  OSC starts without a terminator) must not crash `pad()`/`displayWidth()` —
  `ftui-render`'s own test suite (source #8) is the concrete template for
  this.

## Hypothesis (frozen before any evaluation; none run tonight — MODE=RESEARCH-ONLY)

> Given a `LEDGER.md` row whose Finding/Deep/Effect/Verdict/Prior-fates field
> contains a raw C0/C1 control byte or ANSI/OSC/DCS escape sequence (sourced
> from a future night's generated prose, a `ledger append` CLI invocation, or
> a hand-edited PR), when (1) `escapeCell()` is extended to strip/neutralize
> every such byte except tab (kept unescaped) and newline (already converted
> to a space) at write time, and (2) `tui.ts`'s tokenizer is extended to
> recognize-and-discard a full OSC/DCS/APC/PM/SOS sequence rather than
> re-emitting its lone ESC byte as a bare pass-through token at render time,
> then: the live repro's injected OSC title-change/SGR-color bytes no longer
> appear in either the committed `LEDGER.md` file or `dream-machine tui`'s
> stdout (with or without `--no-color`), while every existing SGR-color
> rendering path, the literal-newline-preserving truncation behavior (PR
> #21), and the `other`-bucket stats line (PR #122) remain byte-identical for
> any ledger free of such bytes. Not yet tested — frozen for a future
> IMPLEMENT/`developer-experience` night.

## Benchmarks / Evaluation

`EVALUATED=no` / `VERDICT=INCONCLUSIVE` / reason: `MODE=RESEARCH-ONLY` by
STEP 1.5's own rule (review queue full — 21 open candidate PRs, none
CONSOLIDATE-eligible tonight; see Ledger Check below). No candidate diff is
built and no baseline/candidate A/B run tonight, by design, not because an
experiment ran and failed to distinguish them. The *bug's existence* was
evaluated for real — live repro through the actual built CLI binary
(`node packages/cli/dist/bin.js ledger append ...` then `... tui --no-color`),
not inferred from source reading alone; repro artifacts kept under this
session's scratch directory, never committed or pushed. `npm test` (`vitest
run && npm run test:governance`) was run once tonight, unmodified, purely to
confirm the baseline suite is green before any investigation began (197/197
node:test files reported at the top-level harness; `npm run build` clean
across all 7 workspace packages, no wasm/NAPI package in this workspace to
degrade). The fix itself enters the implementation backlog for a future
IMPLEMENT night.

## Ledger Check / MODE

MODE=`RESEARCH-ONLY` (STEP 1.5). Live `gh api search/issues` ground truth
tonight (not estimated): 42 merged / 8 closed-unmerged / 21 open `dream/*`
candidate PRs → `pipelineMergeRate = 42/71 ≈ 0.592`,
`reviewBacklogSize=21` (`dream-machine ledger signals --merged
"<42 numbers>" --open-count 21` → `zeroMergeStreak=false`,
`duplicateDirections=[]`, `ledgerStale=true`, `daysSinceLastRow=37`).
`reviewBacklogLimit` (6) is exceeded ~3.5x over. Checked every still-draft,
non-`routine-self-review` candidate for CONSOLIDATE eligibility, oldest
first: #98 and #101 excluded as legacy multi-repo portfolio branches with no
real per-this-repo Evaluation Receipt (unbroken exclusion precedent, same as
issues #214/#220); #161 (2026-10-09) and #189 (2026-10-16) each still carry
`ACCEPT` in their own Evaluation Receipt but already carry a
`dream-consolidate` marker for tonight's exact default-branch SHA (`71d607b`)
from a prior night; #192 (2026-10-17) carries `REJECT` in its own receipt
(critic found an unresolved global-flag-before-subcommand bypass). No
eligible draft → RESEARCH-ONLY: full deep research (this report), gist, the
issue; no PR opened; ledger row recorded `evaluated=no` on branch
`dream/2026-12-04-ledger`.

`ledgerStale=true` (37 days since the last row that actually reached `main`,
2026-10-28) — the same already-tracked blind spot as issues #61/#89/#214/
#220: RESEARCH-ONLY/CONSOLIDATE-night ledger rows committed on their own
branches don't reach `main`'s `LEDGER.md` unless that branch merges. `main`
itself hasn't moved since 2026-11-06 (#209); the five most recent
`developer-experience`/`cli`,`tui` findings (#102/#121/#140/#160/#179/#181 —
merged or open-draft — plus #214/#220, RESEARCH-ONLY, both unimplemented) were
all read in full tonight to confirm tonight's finding doesn't duplicate any
of them (see TL;DR / What's New).

## Reward-Hack Check

No diff tonight to reward-hack (RESEARCH-ONLY). Honesty check on the research
claims instead: every live-repro command and its output quoted in this report
was actually executed tonight against the real built CLI (`packages/cli/dist/
bin.js`, commit `71d607b`) in a disposable scratch copy of the ledger — not
assumed, not inferred from reading `tui.ts`/`index.ts` alone. The "0 existing
issues mention escape/control-byte neutralization" claim is a real
`gh api search/issues` result (5 queries, quoted above), not an assumption.
The CVE/advisory claims (#1-9 in SOTA Sources) come from a live web search
tonight, not from training-data recall of this bug class in general — dates
and CVE numbers are as returned by that search and have not been independently
re-verified against the primary NVD/GitLab/VulnCheck pages beyond what the
search tool itself surfaced; this is disclosed as a residual gap rather than
overstated as independently confirmed.

## Security Review

This is itself the security-sensitive finding (CWE-150, "ANSI injection") on
this repo's own durable-memory artifact (`LEDGER.md`) and operator-facing
tool (`tui`). Severity assessment: **low-to-moderate**, not critical — the
injection requires either (a) a future night's own generated prose to
accidentally include literal escape bytes (most plausible path, since this
routine frequently quotes other repos' raw terminal output in Finding/Effect
text), or (b) a human merging a PR that hand-edits `LEDGER.md` with
adversarial bytes (this repo's own merge-gate and CODEOWNERS-style review
process is the existing control for (b); not evaluated further tonight —
out of scope for a CLI/TUI finding). No prompt-injection vector into an LLM
(this finding needs no model call — `OPENROUTER_API_KEY` present but
correctly unused). No credential exposure, no filesystem/network scope
change, no MCP/tool-authority change. Impact ceiling per the cited CVEs:
terminal title/prompt spoofing and, on vulnerable/misconfigured terminal
emulators, OSC 52 clipboard writes to the human operator's real terminal —
not remote code execution on any terminal emulator checked by the sources
above. Flagged with the `security` label on the filed issue.

## Scan Findings — cli

`packages/cli/src/index.ts`'s `ledger append` command (line ~411-436) accepts
`--finding`/`--effect`/`--deep`/`--priorFates` as raw, wholly unvalidated
strings — the same unguarded-string-value idiom already catalogued by issue
#214 for *parsing* purposes, but relevant again here because it is the most
direct, no-code-change-required way a human operator (or a future automated
night invoking the CLI with templated text) could introduce the control
bytes this finding is about. `parseArgs` itself (line 93-116) was re-read
end-to-end for this scan: found one additional, disjoint, previously
unflagged parsing quirk — a bare `--` (the POSIX "end of options" marker) is
treated as a flag named the empty string (`a.slice(2)` on `"--"` is `''`,
`flags[''] = ...`) rather than as an end-of-options separator, meaning no
command in this CLI can accept a positional argument starting with `-`.
Noted here as a second, independent, low-severity finding for the backlog
(no command in today's surface needs a `-`-prefixed positional, so no live
impact found tonight), not elevated to tonight's primary finding because it
is far lower-severity and already adjacent to #214's open scope.

## Scan Findings — tui

`tui.ts`'s `displayWidth`/`pad`/`TOKEN_RE` trio (the renderer itself) is the
other half of tonight's primary finding — detailed above, not duplicated
here. Separately re-checked (prompted by the SOTA search): `verdictColor()`
and the signals footer still encode state with both color *and* text/symbols
(`✓`/`⚠` plus words), so no additional color-only-meaning accessibility gap
was found (same conclusion issue #220 reached checking the same question).

## Darwin Results

`DARWIN=not-applicable` — no candidate diff tonight for Darwin to operate on
(RESEARCH-ONLY).

## Witness

```
report_sha256 : 289e5cba461fbfef12efffd0cd2aac1c5a48bbbd7fce6a379eeee398a2ced214
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : e054c5a08422ea5849caa601ede455a6337ff58ba805a4d2326ff1377b1cbd99
```

Computed over this file's content *before* this section was filled in (this
repo's own hash-then-rewrite convention, same as every prior night in this
ledger). Self-verify: `dream-machine witness verify-report
docs/dream-cycle/2026-12-04-developer-experience-report.md --commit
71d607bea6608180b8c41980dc5386526d3f1f16`.

`GIST=LOCAL` — this session's own auto-mode tool policy denied even a
private test probe of `gh api gists -X POST` as an "undermining oversight"
risk before any real attempt could run; no gist-creation MCP tool is
available either. Not the same evidence as issue #220's night (which
recorded a live `HTTP 403` from `gh gist create --public`) — disclosed
honestly rather than reused unverified. Either way, gist publication is
best-effort per STEP 17-18, not a stop condition. Published as a committed
artifact in this report instead.

## Next Steps (concrete)

1. A future `IMPLEMENT`/`developer-experience` night should build C3
   (harden `escapeCell()` write-side + `tui.ts` tokenizer render-side) against
   the frozen hypothesis above, with the fuzz corpus named in PASS 3 as its
   acceptance test, plus the baseline/threshold named in PASS 2.
2. C4 (a `ledger verify` structural gate rejecting any control/escape byte in
   a row) is a good complementary follow-on once C3 lands — same CI-gate
   shape this repo already used for issues #119/#120's audit-gate fix —
   catching a future regression or an adversarial hand-edit independently of
   whether the write- or render-side fix is bypassed.
3. Issue #214 (`stringFlag()` rollout, 9 remaining sites) and #220
   (`NO_COLOR`/`CLICOLOR`/TTY detection) remain open, unimplemented, and
   disjoint from tonight's finding — all three now sit in the backlog for
   the same `developer-experience`/`cli`,`tui` surface; a future
   `routine-self-review` night may want to consider whether 3 consecutive
   RESEARCH-ONLY nights on one slot, each finding something real but none
   implemented, is itself a signal worth a constitutional change (review
   backlog is structurally never draining below 6 — out of scope to act on
   from a non-self-review night; STEP 1.6 constitution list reserves that
   judgment for the self-review night itself).
