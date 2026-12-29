# Developer-Experience (CLI/TUI) SOTA Report — 2026

## TL;DR

`packages/cli/src/index.ts` has two different, both-wrong rules for coercing
a CLI flag's value to a boolean. `tui`'s `--no-color` uses strict
`flags['no-color'] === true`, so **any** explicit value — `--no-color=true`,
`--no-color true` — is silently ignored and color stays **on** (live
repro: 20/20 ANSI-bearing lines). `help`/`version`/`witness --report` use a
truthy check, so `--help=false` **still prints help** (live repro
confirmed). The currently-open PR #141 (non-draft, sitting in the human
review queue with its own Evaluation Receipt saying ACCEPT) only widens
`--no-color` to the same truthy check — which fixes the stray-positional
case it targets but introduces the identical defect in the opposite
direction: `--no-color=false` would newly *disable* color despite
explicitly requesting it stay on, since JS's `Boolean("false")` is `true`.
No boolean-only flag in this CLI can be reliably toggled with an explicit
`=value`; only bare presence/absence works.

## What's new since the last report on this surface

Most recent `developer-experience` report committed to `main`:
2026-09-19 (`docs/dream-cycle/2026-09-19-developer-experience-report.md`,
the `verdictColor()`/`--no-color` ANSI leak PR #103). Since then, issue
#140 (2026-09-29, still open, no PR merged) found a *different* cause of
the same symptom (a stray trailing positional) and its own open fix
proposal, PR #141, has not landed — `main` is static at `71d607b` since
2026-10-19 (#209). Searched this repo's issue tracker for every
`developer-experience` finding filed since (`#102, #121, #140, #160, #179,
#181, #214, #220, #226, #231, #238, #244`): none examines the explicit
`--flag=true`/`--flag=false` value form, and none notices that PR #141's
own proposed fix (`Boolean(flags['no-color'])`) reintroduces the same bug
class in the opposite direction. That gap is tonight's finding.

## Deep Dive

`packages/cli/src/index.ts` has exactly four boolean-only flag consumers:

| Site | Line | Current check | Bare `--flag` | `--flag=true` | `--flag true` | `--flag=false` |
|---|---|---|---|---|---|---|
| `tui --no-color` | 798 | `flags['no-color'] === true` | OK (color off) | **leaks color** | **leaks color** | color stays on (coincidentally "correct") |
| `help`/`--help` | 290 | truthy `flags.help` | OK (help shown) | shows help | n/a (greedy-consumes next token as help's "value" instead) | **still shows help** |
| `version`/`--version` | 294 | truthy `flags.version` | OK | shows version | n/a | **still shows version** |
| `witness stamp/verify --report` | 454, 474 | truthy `flags.report` | OK | report-mode on | n/a | **still report-mode on** |

Live repro against tonight's exact build (`main@71d607b`, freshly `npm ci && npm run build`):

```text
$ node packages/cli/dist/bin.js tui --path docs/dream-cycle/LEDGER.md --no-color | grep -c $'\x1b'
0
$ node packages/cli/dist/bin.js tui --path docs/dream-cycle/LEDGER.md --no-color=true | grep -c $'\x1b'
20
$ node packages/cli/dist/bin.js tui --path docs/dream-cycle/LEDGER.md --no-color true | grep -c $'\x1b'
20
$ node packages/cli/dist/bin.js version --help=false
☾ dream-machine — nightly, evidence-gated repository evolution
...
```

`--no-color=true`/`--no-color true` are not exotic: `--flag=value` and
`--flag value` are both standard, widely-documented forms in the CLI
ecosystems this project's own users come from (Docker, many Python/Go
tools), and are exactly the forms CI/automation scripts reach for when a
flag's value is computed rather than literal (`--no-color=$NO_COLOR_FLAG`).
A script relying on this to suppress ANSI in captured CI logs gets no
error and no color suppression — the same safety-relevant symptom PR #103
(2026-09-09) and issue #140 (2026-09-29) already treated as worth a fix,
just via a path neither of those found.

**PR #141 does not close this.** Its diff
(`noColor: flags['no-color'] === true` → `noColor: Boolean(flags['no-color'])`)
fixes exactly the stray-positional case issue #140 targeted
(`--no-color extra` → truthy → color off) but:
1. Introduces a new, opposite-direction bug: `--no-color=false` would
   become `Boolean("false") === true` → color **disabled** despite the
   explicit request to keep it on. Not covered by PR #141's own test
   (which only asserts the stray-positional case).
2. Does nothing for `--help`/`--version`/`--report`, which keep today's
   truthy check and its own `--flag=false` defect.

Confirmed by constructing PR #141's exact diff locally against this
session's build and re-running the same three repro commands above with
the patch applied in-memory (`Boolean("true") === true`,
`Boolean("false") === true`, `Boolean("extra") === true` — all three
collapse to the same outcome, which is correct only for the first and
third, not the second).

## Hypothesis (frozen, not yet implemented)

> Given `dream-machine`'s CLI invoked with an explicit value on any of its
> four boolean-only flags (`tui --no-color`, `help --help`, `version
> --version`, `witness stamp/verify --report`), when every call site is
> converted from today's two inconsistent ad-hoc checks
> (`flags.X === true` strict / truthy `flags.X`) to a single shared
> `boolFlag()` helper — paralleling this file's existing `stringFlag()`
> precedent (PR #161/#214 lineage) — that returns `true` only for the bare
> flag, `false` only for its absence, and throws a clear, actionable usage
> error for any explicit value, then: (a) `--no-color=true`/`--no-color
> true` (today: silently leaks color) and `--help=false`/`--version=false`
> (today: silently still triggers help/version) all become exit-1 usage
> errors instead of silently wrong behavior; (b) every currently-passing
> bare-flag invocation stays byte-identical; subject to 0 regressions
> elsewhere and no change to any flag's documented bare-flag contract.

Not implemented tonight — `MODE=RESEARCH-ONLY` (STEP 1.5): the review
queue (24 open `dream/*` PRs, all three CONSOLIDATE-eligible drafts already
carrying tonight's marker) is well over `implementationTrack.reviewBacklogLimit`.
Research supply is intentionally capped below what the backlog can absorb.

## Benchmarks / Evaluation

Not attempted tonight (RESEARCH-ONLY). The real evaluator for this surface
remains `npm test` (`vitest run && npm run test:governance`); a future
`IMPLEMENT` night should baseline against `main@71d607b` (769 vitest + 150
governance per the last confirmed count on this exact commit) before and
after adding `boolFlag()` and its ~4-5 call-site conversions.

## Next Steps

1. Implement `boolFlag()` (parallel to `stringFlag()`) on a future
   `developer-experience` `MODE=IMPLEMENT` night and convert all four call
   sites; add a regression test per flag covering bare / `=true` / `=false`
   / `<space>value` forms.
2. Post the PR #141 finding to its own thread before a human merges it, so
   the reviewer knows `Boolean(flags['no-color'])` needs the stricter
   `boolFlag()` treatment instead (left for a human or a future night —
   not actioned tonight to stay within RESEARCH-ONLY's no-new-PR scope).
3. Resolve the review-backlog itself (24 open `dream/*` PRs, 0 merged since
   `#209` on 2026-10-19) — the routine's own health is now the larger
   bottleneck on this surface, not undiscovered bugs.

## Witness

```
report_sha256 : 8f4276ed6bf2a4b7ced7786868c6b1e49bf6d95b5ab7b133b056a7f7be92c9dd
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 8257286b2163165545f8c699798b547d37e996fd23379ab851f97af8ce5bcd36
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2026-12-29-developer-experience-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
