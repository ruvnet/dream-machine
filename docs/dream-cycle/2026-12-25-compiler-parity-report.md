# Compiler-Parity / UI-Management-Console SOTA Report — 2026-12-25

## TL;DR

Tonight's rotation (slot 0, `DAYINT 20261225 % 5 = 0`): `DEEP=compiler-parity`,
`SCAN=config-schema,golden-snapshots`, plus the bonus deep-dive
(`20261225 % 25 = 0`): `ui-management-console`. Not a routine-self-review
night (`EPOCHDAY % 7 = 1`).

**MODE=RESEARCH-ONLY.** 24 open `dream/*` candidate PRs (≥6), and none is
eligible for CONSOLIDATE: #192's own Evaluation Receipt verdict is REJECT;
#189 and #161 already carry a `dream-consolidate` marker for today's exact
default-branch SHA (`71d607b`, unchanged since the last two nights checked
it); #98 and #101 are stale (Sep 2026), `mergeable_state: dirty`,
old-schema multi-repo "portfolio" documents with no Evaluation Receipt in
this repo's current candidate shape, not this pipeline's current
single-repo candidate format. Per STEP 1.5, no new PR is opened tonight;
this finding is recorded `evaluated=no` into the implementation backlog for
a future IMPLEMENT night. `pipelineMergeRate=0.457`, `reviewBacklogSize=24`,
`ledgerStale=true` (`daysSinceLastRow=58` — main's `LEDGER.md` last real row
is 2026-10-28, despite ~45 PRs merged and 24 still open since).

**The finding.** This self-hosting project's own public "management
console" (`docs/site/dashboard.html` + `docs/site/data/ledger.json`,
introduced together in one commit, `9bdfa89`, under PR #29 on 2026-08-25)
has never once been wired to this repository's own real evidence ledger
(`docs/dream-cycle/LEDGER.md`, now 60 real rows). Both files still carry
their original `"generated": "2026-08-13T06:00:00Z"` sample payload,
describing fictitious nights for *other* repositories (`ruvnet/ruflo`,
`ruvnet/metaharness`) — not `ruvnet/dream-machine`, and not any of this
project's 42+ real merged findings. The page does disclose this (a
`note` field, rendered on-page in small print via `[data-source-note]`:
"Sample ledger shipped with the documentation site... not the output of a
real nightly run"), so this is not a deception finding — but the README
advertises it under the heading "### The management console" with a link
captioned "Open the live management dashboard," and no generator, script,
or CI job anywhere in the repo has ever produced `data/ledger.json` from
`LEDGER.md`. `git log --follow` on both files shows exactly one commit,
ever. The bonus `ui-management-console` surface, read literally, names
something this repo has never actually built: a console that manages (or
even displays) *this* project's own evidence.

## What's new since the last report on this surface (2026-10-10, compiler-parity)

PR #165 (merged, 2026-10-10 report) closed the fence/span-breakout
injection class across every `compile()`-interpolated config field, citing
CommonMark's own code-span escaping rule, GitHub Actions' `${{ }}`-into-
`run:` warning, and "prompt-injection literature" generically as its grade-A
sources. Two things are new on the *compiler-parity* surface since then:

- **OWASP Top 10 for LLM Applications 2026** (released 2026-08-04, after
  PR #165) keeps prompt injection at #1 but reframes the defense goal from
  "protect the conversation" to **"contain the consequences"** — it widens
  scope explicitly to attacks that manipulate *tool output* and
  *intermediate reasoning*, not just user-facing chat text. That is a
  materially sharper frame for this repo's own compiled prompt (STEP C:
  "follow `/tmp/tonight-prompt.md` EXACTLY") than the generic injection
  citation PR #165 used, because the compiled prompt's content is this
  agent's own *tool output*, consumed as its *next instructions* — the
  textbook agentic-injection shape, not the chat-injection shape OWASP's
  prior editions focused on.
- Two 2026 papers sharpen *where* that containment has to happen:
  arXiv:2605.30686 (May 2026) measures that sanitizing only the *first*
  tool observation in a chain misses roughly a third of successful
  injections — later observations matter too; arXiv:2602.22450 reports
  95% of successful injections in their study produced no visible
  output-level signal at all, acting instead through side effects (tool
  calls, file/network operations). Applied here: PR #165's own disclosed,
  deliberately-out-of-scope gap (`buildStep.cmd`/`controlPlaneProbes[]`
  still accept a well-formed-but-malicious *command*, not just a
  fence-breaking *string*) is exactly the side-effect-shaped risk these
  papers describe, not the rendering-shaped risk PR #165 closed.

On the **ui-management-console** surface specifically: searched
`docs/dream-cycle/*.md`, `docs/adrs/*.md`, and GitHub issues/PRs for
`ledger.json` and `dashboard.html` — no prior night or filed issue
addresses it at all. This is a first-time deep-dive on this bonus surface
(first occurrence of `DAYINT % 25 == 0` landing on a `compiler-parity`
slot in this ledger's 60-row history), so there is no internal SOTA delta
to report — only the external one above, which is why this report's two
findings are presented together: one is the external-SOTA-driven
re-reading of compiler-parity's known open gap, the other is the
internally-discovered management-console gap.

## Competitors / prior art

| System | How it handles a public, continuously-updated audit trail of autonomous-agent runs | Grade |
|---|---|---|
| Sigstore **Rekor Search UI** (`securesign/rekor-search-ui`, donated by Chainguard) | A live public search UI wired directly to the real, append-only Rekor transparency log — no sample/demo data layer ever ships in its place. This is the sharpest real precedent for "a public UI over your own append-only evidence log," and it is the one property Dream Machine's console currently lacks. | A (official repo, live service) |
| **Sakana AI Scientist** | Publishes each run's auto-generated paper and review as an artifact per-paper; no cross-run public ledger of accept/reject verdicts comparable to this repo's `LEDGER.md`/dashboard pairing. | B (vendor/project claims, not independently audited) |
| **OpenHands** (f.k.a. OpenDevin) | Resolves issues via PRs; its audit trail *is* GitHub's own UI (PR diffs, CI logs) — no separate bespoke dashboard. "None" row: solved-but-unpublished — it deliberately piggybacks on GitHub rather than building one. | B |
| **DSPy / GEPA** | Tracks a versioned Pareto frontier of evolved programs and reflective traces in local optimizer state/artifacts; no hosted public dashboard. "None" row: deliberately avoided — it ships as a library, not a hosted service. | A (official docs/repo) |
| **SWE-agent** | Trajectories and patches are published as research artifacts (JSON logs) against SWE-bench; no live "my repo's nightly runs" console. "None" row: open gap — same genre of need, unaddressed upstream. | B |
| **AutoGPT lineage** | Early UIs focused on live in-progress task state, not a durable, retrospective, cross-night evidence ledger — a different problem than the one this repo's dashboard nominally solves. | C (project history, not a current audited source) |

## Candidates (5, scored 1–5 on fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate | Import? | fit | novelty | testability | measurability | prod-value | reviewability |
|---|---|---|---|---|---|---|---|---|
| 1 **(selected)** | Wire `docs/site/data/ledger.json` + `dashboard.html`'s embedded fallback to the real `LEDGER.md`, with a golden-snapshot test enforcing both blobs stay byte-identical and reflect the live ledger. | internal | 5 | 3 | 4 | 5 | 4 | 5 |
| 2 | Apply OWASP 2026's "contain the consequences" framing: sandbox/allowlist-check `buildStep.cmd`/`controlPlaneProbes[]` against well-formed-but-malicious commands (PR #165's disclosed, descoped gap). | external (OWASP LLM Top 10 2026) | 4 | 4 | 2 | 2 | 4 | 2 |
| 3 | Apply arXiv:2605.30686's "sanitize every tool observation, not just the first" to audit `compile()` for any remaining *second-order* interpolation path beyond the one `inlineCode()` already fixed. | external (arXiv:2605.30686) | 4 | 3 | 3 | 3 | 3 | 4 |
| 4 | Apply Deno/Jest-style "canonical environment + fail on missing/stale baseline" CI discipline to formally gate the self-hosted `dream.config.json` golden-snapshot (currently only session-reported, not CI-asserted). | external (Deno/Jest snapshot-testing conventions) | 4 | 3 | 4 | 4 | 3 | 4 |
| 5 | Import SLSA/in-toto's attestation-viewer pattern: export this repo's own `witness verify-report`-checkable chain as a small, independently-verifiable public feed. | external (SLSA v1.2 / in-toto) | 3 | 4 | 2 | 2 | 3 | 2 |

**Selection: #1.** Candidates #2 and #5 are architectural-scale (sandboxing
arbitrary shell commands; a new public attestation schema) — neither fits a
single bounded, reviewable diff, and #2 directly re-opens territory PR #165
explicitly and deliberately descoped as "a different, already-acknowledged
risk class." #3 is a narrow, low-expected-yield audit: PR #165 already ran
three independent-critic rounds plus a self-found gap specifically hunting
second-order interpolation paths, so a fourth pass on the same code is
unlikely to find anything the critic rounds did not already structurally
rule out. #4 is good and genuinely complementary, but it is the **test
methodology** for #1 (the exact same two files), not a separate finding —
folded into #1's own evaluation plan below rather than run as a sixth,
duplicate-scoped candidate.

## PASS 2 — deepen (top 2: #1 selected, #5 runner-up)

**#1 — ledger→console wiring + golden snapshot.**
- *Algorithm*: a pure function `LEDGER.md` rows → `dream-ledger/v1` schema
  (`date/repo/deep/scan/hypothesis/finding/verdict/evidence/artifacts/
  witness`), mirroring the shape `@dream-machine/compile`'s `compile()`
  already uses for config → prompt text — same genre of "structured source
  → generated artifact" transform this repo already has a hardened,
  tested pattern for.
- *Complexity*: O(rows) parse + O(rows) emit; no network calls needed if
  the generator runs from the checked-out `LEDGER.md` (gist/issue links
  for `artifacts` would need the already-recorded Issue/PR numbers, which
  the ledger's own columns carry as free text — would need a small,
  disclosed parsing concession, not a design blocker).
- *Baseline*: both files frozen since commit `9bdfa89` (2026-08-25); 0
  bytes of drift-detection tooling exist.
- *Metric / threshold*: (a) a generator exists and is CI-invoked; (b) a
  test fails if `dashboard.html`'s embedded fallback and `data/ledger.json`
  diverge from each other; (c) the rendered page's `[data-stat-nights]`
  count matches `LEDGER.md`'s real row count. ACCEPT bar for a future
  IMPLEMENT night: all three hold, 0 regressions, self-hosted compile
  output unaffected, and the `note` disclosure field is corrected or
  removed once the data is real.
- *Failure modes*: `LEDGER.md`'s free-text `Issue`/`PR`/`Prior-night fates`
  columns are not full URLs today (e.g. `"#78"`, `"reuse ruflo#3157"`) —
  building real `artifacts.issue`/`.pr` links needs a parsing decision
  (this repo's own GitHub owner/repo prefix assumed, cross-repo refs left
  as plain text) that should be named explicitly in the candidate PR, not
  silently guessed.
- *Production constraint*: GitHub Pages serves `docs/site/` as static
  files with no server-side build step today (confirmed: no Pages-specific
  Action in `.github/workflows/` beyond the repo's own CI) — so the
  generator must run at commit time (checked into the PR) or as a
  dedicated scheduled Action, not at request time.

**#5 — SLSA/in-toto-style attestation feed (runner-up).**
- *Algorithm*: export a subset of real `witness verify-report`-checkable
  triples (`report_sha256`/`session_commit`/`witness`) as a small JSON
  feed, analogous to an in-toto attestation bundle.
- *Baseline*: `witness verify-report` is a local, CLI-only flow (STEP 16);
  no public/served feed exists; no ADR covers a new external contract.
- *Metric*: whether a feed format can be defined that a third party could
  verify independently (e.g. by re-running `witness verify-report` against
  the linked, committed report file) without trusting this repo's live
  server.
- *Why it lost tonight*: unlike #1 (a parameter/data-wiring fix, consistent
  with every prior compiler-parity fix's "no ADR needed" precedent), this
  would be a **new external contract** — squarely the kind of change STEP
  19 reserves an ADR for — and is a strictly larger scope for one bounded
  night than #1.

## PASS 3 — attack (independent critic on candidate #1)

- *Already solved?* No — confirmed via `git log --follow` (one commit,
  ever, on both files) and a full-text search of `docs/dream-cycle/*.md`,
  `docs/adrs/*.md`, and GitHub issues/PRs for `ledger.json`/
  `dashboard.html` (zero hits).
- *Falsifiable?* Yes — directly: does a generator exist; does `LEDGER.md`'s
  real row count appear anywhere in `data/ledger.json`; does `git log`
  show more than the one founding commit. All three check out "no" as of
  `71d607b`.
- *Gameable?* Yes, in one specific way the implementation night must
  guard against: a future candidate could satisfy "no longer sample data"
  by hand-editing `data/ledger.json` once with a snapshot of real rows,
  without adding a generator or CI check — that would pass a shallow
  "is it still the 2026-08-13 sample?" check while re-creating the exact
  same staleness problem on day two. The ACCEPT bar above is written to
  require the generator + CI gate, not just a one-time data swap, for
  exactly this reason.
- *Leaks evaluation data?* N/A — no evaluator corpus or gold answers are
  touched by this surface.
- *Simpler alternative?* Two considered and rejected: (a) just delete the
  public dashboard and point the README at `dream-machine tui` instead —
  rejected because the TUI already exists for operators and the public
  site serves a different, legitimate audience (reviewers/visitors without
  repo access); the gap is incompleteness, not redundancy. (b) just make
  the `note`/disclosure more prominent instead of wiring real data —
  rejected as treating the symptom: the disclosure already exists and is
  already accurate (it does say "sample," truthfully) — the actual gap is
  that the console never *could* show real data, which a louder disclaimer
  does not fix.
- *Survives scale/adversarial input?* Partially untested tonight — a real
  generator would need to handle `LEDGER.md` rows with embedded `|`
  characters or markdown table escaping (the ledger format already
  escapes these per its own schema; not independently re-verified here).
  Flagged as a next-step check for the implementation night, not resolved
  by this research-only report.
- **Verdict: survives as a legitimate, bounded, first-time-named finding**
  — modest in security severity (the disclosure means this is a
  completeness gap, not a deception or injection vector) but concrete,
  falsifiable, and previously unclaimed.

## Frozen hypothesis (before any implementation — none occurs tonight)

> Given the Dream Machine project's public "management console"
> (`docs/site/dashboard.html` + `docs/site/data/ledger.json`), when a
> generator is added that compiles `docs/dream-cycle/LEDGER.md`'s real
> rows into that page's existing `dream-ledger/v1` JSON schema (replacing
> the static 2026-08-13 sample payload introduced in PR #29) and a
> golden-snapshot test is added asserting the embedded fallback and
> `data/ledger.json` stay byte-identical to each other and to the live
> ledger, then the public dashboard should render this self-hosting
> repository's own real nightly evidence instead of permanently
> illustrative data about unrelated repositories — subject to: zero
> change to the page's existing fetch/fallback rendering logic and CSS,
> zero regression in the existing test suite, and the sample-data
> disclosure note corrected or removed once the data is real.

Not evaluated tonight (MODE=RESEARCH-ONLY — review backlog is full and no
open PR is eligible for consolidation); recorded into the implementation
backlog for a future `IMPLEMENT` night per STEP 1.5.

## Evaluation

`EVALUATED=no` (not attempted). `VERDICT=INCONCLUSIVE`. Reason: tonight's
MODE is RESEARCH-ONLY (24 open candidate PRs, none eligible for
CONSOLIDATE) — per STEP 1.5, STEPS 5–14 (candidate/baseline/evaluation/
critique/Darwin) and STEPS 20–25 (branch/PR) are skipped by design, not
because the finding is untestable. `LLM_EVAL`: not blocked tonight
(`OPENROUTER_API_KEY` present) — not used, since no model-calling
evaluation stage applies to this finding.

## Security review

Not a security-sensitive finding. No new I/O, credential, tool/MCP
authority, or network surface is proposed. The one security-adjacent
observation (OWASP 2026 / tool-output-injection research, above) is
scoped to *explain why compiler-parity's existing, disclosed,
deliberately-out-of-scope gap deserves a sharper external citation* — it
does not itself propose touching `buildStep.cmd`/`controlPlaneProbes[]`
tonight (see candidate #2, not selected).

## Scan findings

**config-schema** — No change proposed to `packages/compile/src/config.ts`
tonight. Re-confirmed PR #165's validation coverage is unchanged on `main`
and candidate #2's gap (`buildStep.cmd`/`controlPlaneProbes[]` accepting a
well-formed-but-malicious command) remains open and disclosed, not
silently reopened or duplicated.

**golden-snapshots** — `npm test` baseline reconfirmed green tonight: 197/197
(`node --test`). No existing golden snapshot was touched. The gap named by
candidate #1 is itself a *missing* golden-snapshot test (nothing currently
asserts `dashboard.html`'s embedded fallback and `data/ledger.json` stay
byte-identical, despite the file's own comment claiming they are).

## Recommendation

Three concrete next steps, none done tonight:

1. **Implement candidate #1** on a future `IMPLEMENT` night: a generator
   from `LEDGER.md` → `dream-ledger/v1` JSON, plus the byte-identical
   golden-snapshot test, plus a corrected/removed sample-data disclosure.
2. **Decide and document** (a short ADR or an explicit README note) whether
   the public dashboard is meant to ever show live data at all, or is
   intentionally a design-demo separate from the real evidence trail
   (`dream-machine tui` / `LEDGER.md` directly) — right now neither is
   written down anywhere, which is itself part of tonight's finding.
3. **Re-open candidate #2** (OWASP 2026 "contain the consequences" framing
   for `buildStep.cmd`/`controlPlaneProbes[]`) as its own future
   RESEARCH/IMPLEMENT night once scoped small enough for one bounded PR —
   tonight only re-grounds it in a sharper, more recent external citation,
   it does not resolve it.

`evaluated: not attempted` — reason: MODE=RESEARCH-ONLY (review backlog
full, no eligible consolidation candidate).

## Witness

```
report_sha256 : 0eef0103fa21727b28e3efa7eec2e330b3bd1b3463c7192a40c0fdccc71406a5
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : a2bd90d0838db32324325089640ef80e045ec4ea66e1b6441207deb80e3a1b19
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline), per the same `witness
verify-report` convention used since PR #111 (issue #112). Self-verify:

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-25-compiler-parity-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
