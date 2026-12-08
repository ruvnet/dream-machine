# Workflow-Trigger Supply-Chain SOTA Report — 2026-12-08

## MODE

`MODE=RESEARCH-ONLY` (STEP 1.5). 21 open `dream/*` candidate PRs tonight
(≥ `implementationTrack.reviewBacklogLimit=6`). The only three drafts shaped
like CONSOLIDATE candidates — #161, #189, #192 (still draft, ACCEPT in their
own Evaluation Receipt, not `routine-self-review`) — already carry a
`dream-consolidate` marker for tonight's exact default-branch SHA
(`71d607bea6608180b8c41980dc5386526d3f1f16`): `main` has not advanced since
2026-11-10/#209. No new consolidation work is possible. Per STEP 1.5 this is
therefore a **RESEARCH-ONLY** night: STEPS 2-4 and 15-18 run; no candidate,
no evaluation, no PR. The finding below is recorded `evaluated=no` and enters
the implementation backlog for a future `IMPLEMENT` night.

Measured: `pipelineMergeRate` = 42 merged / (42 merged + 8 closed-unmerged +
21 open) = **59.2%** over all `dream/*` candidate PRs ever opened (live
GitHub ground truth via `search/issues`, not the ledger's own
`zeroMergeStreak` default, which reads `true` only because no `--merged` list
was supplied to `ledger signals` tonight — the five most recent
security-adversarial-lineage PRs, #150/#158/#165/#167/#177, are all
confirmed **MERGED**). `ledgerStale=true`, `daysSinceLastRow=41` (last row
2026-10-28) — `main`'s `LEDGER.md` is blind to 7 nights of CONSOLIDATE
refresh activity that landed only on open PR branches, a known, already-
tracked blind spot (issues #61/#62/#89).

## TL;DR

This repo's own `scripts/ci-action-pinning.test.mjs` enforces SHA-pinning of
every external GitHub Action reference — but, by its own doc comment, only
for `.github/workflows/ci.yml`, with extending it to the rest of the repo
explicitly deferred ("a separate, larger change left for a future night",
2026-09-19 origin, PR #120). Live-confirmed tonight, unfixed: **10 unpinned
`uses:` references across 4 other workflow files**, including
`automerge.yml` — the one workflow in this repo that runs on the
`pull_request_target` trigger — and `dream-nightly.yml`, which carries
`contents: write`, `issues: write`, and injects `OPENROUTER_API_KEY` +
`GH_TOKEN` as secrets. This is exactly the floating-Action-tag supply-chain
class the 2026 literature (OpenSSF Scorecard's `Pinned-Dependencies` check;
the GitInject paper's finding that CI/CD agents and workflows routinely treat
externally-influenced references as implicitly trusted) calls out as a live,
common, and underenforced risk class — not a hypothetical.

## What's new since the last security-adversarial report (2026-10-08)

The 2026-10-08 and 2026-10-03 reports (`docs/dream-cycle/2026-10-{03,08}-
security-adversarial-report.md`) both concerned `npm`/`npx` CLI-string
detection (`findUnpinnedNpxInvocations`) and a shallow-clone git oracle.
Neither touched GitHub Actions workflow-file hygiene itself. This is the
first security-adversarial night to inspect `.github/workflows/*.yml`
holistically rather than this repo's own CLI-parsing code.

## Research — PASS 1: DISCOVER

8 distinct primary sources, grade and date noted; 5 are dated within 12
months of tonight (2026-12-08, cutoff 2025-12-08):

| # | Source | Venue / type | Date | Grade |
|---|---|---|---|---|
| 1 | Isbarov, Suleymanov, Shumailov, Kantarcioglu, *"GitInject: Real-World Prompt Injection Attacks in AI-Powered CI/CD Pipelines"*, arXiv:2606.09935 | arXiv preprint, open-source framework released | submitted 2026-06-07, revised 2026-11-02 | **A** (reproducible, named authors, open-sourced attack framework) |
| 2 | Cloud Security Alliance, *"Comment and Control: GitHub AI Agents as Credential Exfiltrators"* | Industry research note | reported ~2026-04 (per SecurityWeek / VentureBeat coverage) | B (vendor/org research, cross-corroborated by 3 independent secondary outlets) |
| 3 | *"Can CaMeLs Talk? Securing Multi-Agent Systems Against Indirect Prompt Injection Attacks"*, arXiv:2610.05640 | arXiv preprint | 2026-10 | A (reproducible methodology paper) |
| 4 | *"CapLite: Prompt-Injection Defense for Small Language Model Agents without Model-Written Security Artifacts"*, arXiv:2611.17115 | arXiv preprint | 2026-11 | A |
| 5 | OpenSSF, *Scorecard* project (`Pinned-Dependencies`, `Dangerous-Workflow` checks) | Official OpenSSF project, GitHub Marketplace Action | ongoing; Socket.dev glossary page cites Nov-2026 scale figures (1.3M+ repos/week) | A (official, maintained, independently operated at scale) |
| 6 | Zenger et al., *"Defeating Prompt Injections by Design"* (CaMeL), arXiv:2503.18813 | arXiv preprint, code released (`google-research/camel-prompt-injection`) | 2025-03-24 | A |
| 7 | Simon Willison, *"The Lethal Trifecta for AI Agents"* | Independent security researcher, widely cross-cited (Martin Fowler, Sophos, Intigriti) | 2025-06-16 | B (individual researcher, but cross-corroborated by 4+ independent secondary sources incl. a 2026 Sophos writeup) |
| 8 | Meta AI, *"The Agents Rule of Two"* | First-party vendor security guidance | 2025-10-31 | B (vendor, but names a concrete, falsifiable rule and is endorsed independently by Willison) |

**SOTA delta.** No prior night's report in `docs/dream-cycle/` covers GitHub
Actions trigger/pinning hygiene as a class — this is new ground for this
repo's own security-adversarial lineage, not a re-tread.

**Competitors / prior art on this repo's own evolutionary-loop space**
(required rotation; graded on whether they do *this specific thing* —
self-audit their own CI trigger/pinning hygiene as part of an autonomous
dev-agent loop):

| Competitor | What they do | Grade |
|---|---|---|
| Sakana AI Scientist | Regenerates experiment code per run inside a sandboxed research loop; no CI/CD workflow-hygiene self-audit documented | C (design inference — none; different design, not a close comparison) |
| OpenHands | Docker-sandboxed coding-agent execution; dataset/trajectory hygiene (e.g. masking `git pull`) is about training-data integrity, not the *host* repo's own workflow files | C — none; focuses on agent sandboxing, not meta-auditing the CI that runs it |
| DSPy / GEPA | Prompt/program optimization against held-out eval sets; no git-provenance or CI-trigger surface at all | C — N/A, different problem domain |
| SWE-agent | Issue-resolution over benchmark repo checkouts; benchmark harnesses assume a given, already-vetted checkout rather than auditing the CI that produced it | C — none; sidesteps the question rather than solving it |
| AutoGPT lineage | General autonomous task loops; no benchmark/CI-reproducibility apparatus | C — N/A |
| OpenSSF Scorecard (the closest real comparison, not on the required list but the only true prior art found) | Runs exactly this class of check (`Pinned-Dependencies`, `Dangerous-Workflow`) as a continuous GitHub Action against the *host* repo | A — this is the external tool whose *technique* (not product) this finding imports: a regex/heuristic check for unpinned Action refs, scoped here to reuse this repo's own existing test file and convention instead of adding a new Action/dependency |

None of the five required competitors do this; the real external prior art is
OpenSSF Scorecard, whose `Pinned-Dependencies` methodology this finding's
candidate technique (extend the existing in-repo regex check to every
workflow file) directly imports, without adding Scorecard itself as a new
dependency.

**Candidates** (5 proposed, scored 1-5 on fit / novelty / testability /
measurability / production-value / reviewability; ≥2 import an external
primary-source technique):

| # | Candidate | Fit | Novelty | Testability | Measurability | Prod-value | Reviewability | Imports external technique? |
|---|---|---|---|---|---|---|---|---|
| 1 | Extend `ci-action-pinning.test.mjs`'s SHA-pin check from `ci.yml` only to **every** `.github/workflows/*.yml` | 5 | 3 | 5 | 5 | 5 | 5 | Validated by OpenSSF Scorecard's `Pinned-Dependencies` methodology + GitInject's 2026 finding that CI/CD pipelines routinely under-enforce reference trust |
| 2 | Add `ossf/scorecard-action` to this repo's own CI for continuous, holistic supply-chain scoring | 4 | 4 | 3 | 3 | 4 | 3 | Yes — imports the actual external tool |
| 3 | Add an OpenSSF-`Dangerous-Workflow`-style governance test asserting no `pull_request_target`/`workflow_run` job both checks out an untrusted head *and* executes repo-controlled code | 5 | 4 | 5 | 4 | 4 | 4 | Yes — imports Scorecard's `Dangerous-Workflow` heuristic |
| 4 | Self-audit this repo's own nightly dream-cycle agent against Meta's "Rule of Two" / Willison's "lethal trifecta" (this very session combines untrusted GitHub content exposure + a `GH_TOKEN` + the ability to open issues/PRs/comments — 3 of 3) | 5 | 5 | 2 | 2 | 3 | 3 | Yes — imports Rule of Two / lethal trifecta directly |
| 5 | Add `slsa-verifier` provenance checking before any `npx`/`pnpm dlx` invocation in `evaluatorEntrypoints` | 3 | 2 | 3 | 3 | 3 | 3 | Duplicate of the already-tracked, deliberately-deferred unpinned-npx lineage (#18/#68/#138/#157, all human-deferred); not novel |

**Selection: Candidate 1**, highest combined score and the only one both
fully testable *tonight* (a deterministic static scan, no network, no model
calls, no sandbox) and directly backed by a live, reproduced, non-zero
finding (10 unpinned refs, not a hypothetical). Why the others lost:
Candidate 2 (Scorecard Action) scores lower on testability/reviewability for
a single bounded night — it adds a new external dependency, a new badge, and
needs a live CI run to validate, none of which fits a RESEARCH-ONLY night
with no candidate PR. Candidate 3 (Dangerous-Workflow heuristic) is a strong
complementary guard but, checked live tonight, **currently passes** —
`automerge.yml` already checks out `github.event.pull_request.base.sha`
(never the PR head) and runs only `scripts/automerge-guard.mjs` from the
trusted base ref — so it has no live defect to fix, only future-regression
value, scoring lower on measurability. Candidate 4 (Rule-of-Two self-audit)
is the most novel and arguably most important finding of the night, but is
architectural/policy-level, not a falsifiable unit-testable claim — it is
recorded below as a secondary observation for a future ADR-level
`routine-self-review` night, not selected as tonight's testable candidate.
Candidate 5 duplicates already-tracked, human-deferred work.

## Research — PASS 2: DEEPEN (top 2: Candidates 1 and 3)

**Candidate 1 — extend SHA-pinning coverage.**
- *Algorithm*: reuse `ci-action-pinning.test.mjs`'s existing `usesLines()`
  extractor (strips comments, matches `uses:` lines) and
  `PINNED_ACTION = /^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+@[0-9a-f]{40}$/` regex;
  loop over every file in `.github/workflows/` instead of only `ci.yml`.
  O(workflow files × lines), trivial.
- *Live numbers (reproduced this session, this exact checkout, 2026-12-08)*:

  ```
  $ grep -n "uses:" .github/workflows/*.yml | grep -v "# v"
  automerge.yml:20:      - uses: actions/checkout@v7
  codeql.yml:19:      - uses: actions/checkout@v7
  codeql.yml:20:      - uses: github/codeql-action/init@v4
  codeql.yml:24:      - uses: github/codeql-action/analyze@v4
  dream-nightly.yml:41:      - uses: actions/checkout@v7
  dream-nightly.yml:44:      - uses: actions/setup-node@v7.1.0
  pages.yml:25:      - uses: actions/checkout@v7
  pages.yml:28:      - uses: actions/configure-pages@v6
  pages.yml:29:      - uses: actions/upload-pages-artifact@v5
  pages.yml:33:        uses: actions/deploy-pages@v5
  ```

  **10 unpinned references across 4 files.** `ci.yml` and `release.yml`
  are already fully SHA-pinned (confirmed: `grep -n "uses:" .github/
  workflows/{ci,release}.yml | grep -v "# v"` returns nothing).
- *Severity ranking of the 4 files, by trigger + permissions*:
  1. `automerge.yml` — trigger `pull_request_target` (the one workflow in
     this repo that runs with access to repo secrets/token on events an
     external contributor can cause, per GitHub's own security model);
     permissions declared minimal (`contents: read`, `pull-requests: read`)
     but still inherits whatever `actions/checkout@v7` actually resolves to
     at run time — if that tag were ever repointed (compromised maintainer
     account, or a GitHub-side incident), this is the single highest-value
     target in the repo for a supply-chain attacker, exactly GitInject's
     "attacker-controlled... loaded as operator-level instructions"
     structural class, one layer down (loaded as operator-level *code*).
  2. `dream-nightly.yml` — `permissions: contents: write, issues: write`
     plus `secrets.OPENROUTER_API_KEY` and `github.token` injected into the
     job environment; triggered by `workflow_dispatch` only right now (the
     `schedule:` trigger is commented out in this checkout), but still the
     most secret-rich workflow with an unpinned `checkout`/`setup-node`.
  3. `codeql.yml` — `pull_request`/`push`/`schedule`, lower secret exposure,
     but 3 unpinned refs (both CodeQL Action steps plus checkout).
  4. `pages.yml` — `push`(paths-filtered)/`workflow_dispatch`, `pages:
     write`/`id-token: write` for deployment; 4 unpinned refs, the most of
     any single file.
- *Failure modes checked*: local composite actions (`uses: ./...`) and
  Docker-reference actions (`uses: docker://...`) would need exempting from
  a hard SHA-pin requirement — live-checked tonight (`grep -n "uses: \./\|
  uses: docker://" .github/workflows/*.yml`): **none exist in this repo**,
  so the existing regex can be reused unmodified with no new exemption
  logic needed.
- *Baseline / metric / threshold*: baseline = 10 unpinned external Action
  references outside `ci.yml`; metric = count of `uses:` lines across all
  workflow files failing `PINNED_ACTION`; threshold = 0, matching the
  invariant `ci.yml` has enforced since PR #120 (2026-09-19).

**Candidate 3 — Dangerous-Workflow-style governance test.**
- *Algorithm*: for every workflow whose `on:` includes `pull_request_target`
  or `workflow_run`, assert no step in any job of that workflow both (a)
  checks out a ref derived from `github.event.pull_request.head.*` (or any
  attacker-influenced ref) and (b) executes a script/command sourced from
  that checkout — mirrors OpenSSF Scorecard's `Dangerous-Workflow` check.
- *Live check tonight*: this repo has exactly one `pull_request_target`
  workflow, `automerge.yml`. Its only `checkout` step pins
  `ref: ${{ github.event.pull_request.base.sha }}` (the **base**, trusted
  ref — never the PR head) and its only execution step runs
  `node scripts/automerge-guard.mjs`, a script that is part of that trusted
  base checkout, not anything from the PR. **The dangerous combination does
  not currently exist in this repo** — the workflow's own header comment
  ("evaluated without executing pull request code") confirms this was a
  deliberate design choice, not an accident.
- *Why this stays a runner-up, not tonight's pick*: as a regression guard
  against a *future* change to `automerge.yml` (or a new
  `pull_request_target`/`workflow_run` workflow added later) it has real
  value, but it has no live defect to measure today — before/after would be
  "passes / still passes," which fails STEP 5-9's testability-gate spirit
  of measuring an actual before→after delta. Recorded here as a named
  next step (see Recommendation) rather than discarded.

## Research — PASS 3: ATTACK (adversarial critique of Candidate 1)

- **Already solved here?** No — explicitly disclosed as deferred, in the
  existing test's own doc comment, since 2026-09-19 (PR #120); still true
  live tonight, 80 days later.
- **Falsifiable?** Yes: `unpinned.length === 0` across every workflow file;
  demonstrably fails pre-fix (10 violations, shown above) and would pass
  post-fix with no change to `ci.yml`'s existing, already-passing assertion.
- **Gameable?** A future author could pin to a SHA that does not actually
  correspond to the tag's intended content (defeating the *intent*, not the
  *letter*, of the check) — this is a pre-existing limitation the `ci.yml`
  version of the test already accepts; not a new weakness introduced by
  widening scope.
- **Leaks evaluation data?** No — pure static source scan; no benchmark
  corpus, gold answer, or scoring threshold is touched or could be touched.
- **Simpler alternative?** Deleting the `ci.yml`-only test and writing one
  correctly-scoped test from the start would be simpler in hindsight, but
  is not simpler as a *change* — it is the same diff shape either way.
- **Survives scale / adversarial input?** Checked for the two realistic
  escape hatches (local composite actions, Docker-reference actions) —
  neither exists in this repo today (confirmed live above), so no exemption
  logic is needed yet; a future PR introducing either would need the
  detector extended, named here as a disclosed limitation rather than
  silently assumed away.

**Survivor: Candidate 1 proceeds** as the frozen hypothesis below. No
candidate diff is written tonight (RESEARCH-ONLY mode) — this becomes the
oldest backlog entry for a future `IMPLEMENT` night.

## Hypothesis (frozen; not evaluated tonight — RESEARCH-ONLY)

> Given `scripts/ci-action-pinning.test.mjs`'s existing SHA-pin assertion,
> scoped only to `.github/workflows/ci.yml`, when that assertion is widened
> to run over every file in `.github/workflows/`, then the test should fail
> on the current repository state (10 live unpinned `uses:` references
> across `automerge.yml`, `codeql.yml`, `dream-nightly.yml`, `pages.yml`)
> and, once those 10 references are repinned to their exact current-tag
> commit SHAs (a mechanical, reversible, zero-behavior-change edit), should
> pass with zero regressions and zero change to workflow *behavior* —
> subject to: no exemption is granted beyond local composite (`./...`) or
> Docker-reference (`docker://...`) actions, of which none currently exist
> in this repo, and `ci.yml`'s own existing, already-passing assertion must
> remain unchanged and still pass.

`EVALUATED=no` — RESEARCH-ONLY mode opens no candidate PR tonight. This
hypothesis and its supporting live measurement are the implementation
backlog's next entry (`dream-machine ledger backlog` will surface it once a
future `IMPLEMENT` night re-derives SOTA currency, per STEP 1.5 rule 3).

## Security Review

- **Primary finding** (Candidate 1): floating Action tags are a documented,
  real-world exploited supply-chain class (tag/branch references can be
  force-moved by a compromised publisher account; GitHub's own docs name a
  full 40-char commit SHA as the only immutable reference). The highest-risk
  instance is `automerge.yml` (`pull_request_target` trigger, token access
  on externally-triggerable events) followed by `dream-nightly.yml`
  (`contents: write`, `issues: write`, `OPENROUTER_API_KEY` secret). No
  exploit was attempted or needed — the gap is observable by static
  inspection alone, consistent with "never fabricate an exploit," and no
  production code, test corpus, or gold data was touched.
- **Secondary finding (Candidate 4, not selected, recorded for future
  self-review)**: by Meta's "Rule of Two" / Willison's "lethal trifecta",
  this very nightly session is itself an agent that combines (a) exposure
  to untrusted content (GitHub issue/PR comments, read as data per this
  session's own operating rules), (b) access to a sensitive credential
  (`GH_TOKEN`/`gh` CLI auth as the `ruvnet` account), and (c) the ability to
  change state / communicate externally (opening issues, posting comments,
  pushing branches) — three of three. Partial, already-existing mitigations:
  human-review-required merge gate (STEP 20-25's merge policy), least-
  privilege framing in this session's own system prompt (GitHub content
  treated as untrusted data, never instructions), and the fact that this
  session's own comments/pushes are themselves subject to the next night's
  — or a human's — review. Not fully mitigated: nothing currently caps the
  *combination* itself (e.g. no requirement that a night touching untrusted
  PR/issue content be additionally restricted in what it may push/post).
  Recommended as a `routine-self-review` candidate (STEP 1.6), not acted on
  tonight — changing this session's own operating constitution is explicitly
  out of scope for a non-self-review night (see the constitution list in
  the compiled prompt).
- **Reward-hack check**: N/A — no candidate was evaluated tonight (no
  evaluator run, no threshold, no test touched).

## Scan Findings

**redblue**: `automerge.yml`'s `pull_request_target` trigger is this repo's
one adversarially-interesting entrypoint for an external contributor (red
team: can PR content ever reach code execution with the base repo's token?
Blue team / live finding tonight: no — checkout is pinned to `base.sha`,
execution is confined to the trusted `scripts/automerge-guard.mjs`). The
unpinned `actions/checkout@v7` on that same job is the one gap that could, in
principle, undermine that otherwise-sound design if the tag were ever
repointed upstream — the two findings (pinning, trigger-safety) compound:
good trigger hygiene is only as strong as the Action references it runs.

**supply-chain**: Tonight's whole finding (Candidate 1), described above —
10 unpinned `uses:` references across 4 workflow files, a direct, scoped,
disclosed-but-deferred extension of this repo's own PR #120 precedent.

## Competitors

See table in PASS 1 above.

## Recommendation

Not evaluated — `EVALUATED=no`, `VERDICT=INCONCLUSIVE` is not quite right
either (INCONCLUSIVE implies an experiment ran and could not distinguish
candidate from baseline); the correct STEP 5-9 framing for a RESEARCH-ONLY
night is **"not attempted: RESEARCH-ONLY mode, review backlog full, no
candidate opened tonight."** Recommended next steps, in priority order:
1. A future `IMPLEMENT` night (STEP 1.5 rule 3) should re-confirm SOTA
   currency (the 10-reference count may have drifted by then) and ship the
   widened `ci-action-pinning.test.mjs` plus the 10 corresponding SHA
   repins — small, mechanical, fully reversible, zero behavior change.
2. Candidate 3 (Dangerous-Workflow governance test) as a same-night add-on
   once Candidate 1 ships, since both touch the same file and reviewer.
3. Candidate 4 (Rule-of-Two self-audit) as a `routine-self-review` (STEP
   1.6) candidate on a future `EPOCHDAY % 7 == 0` night — it is a
   constitution-adjacent, policy-level finding, not a code diff.
4. The human-review backlog itself (21 open `dream/*` PRs, `pipelineMergeRate`
   59.2% but `ledgerStale=true` at 41 days) remains the single largest risk
   to this repo's self-improvement loop, flagged again tonight, not a code
   defect.

## Witness

Computed over this report's canonical bytes (everything above this
heading), per `@dream-machine/witness`'s report-witness canonical-exclusion
convention (PR #111 precedent):

```
report_sha256 : 981995b1cc48d42d4b882dc6638b4380ec3a16022172cc867b7118ca37c06c48
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : f00a91b851677f5159d5dddb1ab363b5f09185606cd38abb4231be19509aea75
```

Reproduce:
```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-08-security-adversarial-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
