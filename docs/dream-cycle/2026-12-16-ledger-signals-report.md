# Ledger-Signals SOTA Report — 2026-12-16

## TL;DR
`docs/dream-cycle/LEDGER.md` on `main` is `ledgerStale=true`, `daysSinceLastRow=49` (worst value on record; `main` itself has not advanced past `71d607b` since 2026-11-06, 40 days). That headline number *understates* the real gap: since 2026-11-24 this routine has pushed **18 `dream/<DATE>-ledger` branches** (RESEARCH-ONLY nights' ledger-row commits) that carry real findings and are clean fast-forwards of `main` (`ahead_by: 2, behind_by: 0` for every one checked) — but **none of them has a pull request**, because STEP 1.5's RESEARCH-ONLY branch convention only says "commit it on a `dream/<DATE>-ledger` branch and report the branch name," never "open a PR for it." `ledger signals`/`outcomes`/`backlog`, computed only from rows that reach `main`, are structurally blind to all 18 of those nights' rows — not because anyone hid them (every night's *issue* is a real, numbered, public GitHub issue — the research trail is intact), but because the one artifact this repo calls its "only durable cross-night memory" (ADR-0001) has no path back to `main` for a RESEARCH-ONLY night at all. This is detection without correction — the same structural gap SRE/GitOps literature calls out by name (see below) — one layer below the `ledgerStale` *signal* itself, which has been free-text-flagged on ~10+ of the last 15 real rows and never once converted into an action.

## What's new
Issue #61 (2026-09-01, closed via PR #62) added `ledgerStale`/`daysSinceLastRow` as a *detected* dimension. Issue #203 (2026-11-05, PR #204, still open/draft) added a `CONSOLIDATE_STREAK` cap so staleness-driven CONSOLIDATE lock-in can't withhold research forever. Neither, nor anything since, wires `ledgerStale` itself into a STEP 1.1 action (unlike `zeroMergeStreak`, `duplicateDirections`, `lowScoreStreak`, `blockedEvalStreak`, each of which *does* change tonight's behavior). Tonight is the first report to (a) name that specific unwired-signal gap explicitly, and (b) trace it to its mechanical cause: RESEARCH-ONLY's ledger-branch convention has no PR step, so the branches — and the rows on them — pile up unreviewed and unmerged by construction, not by backlog pressure. 18 confirmed orphan branches, zero of them with any associated pull request (checked against both the 22 open and 50 closed `dream/*` PRs tonight — no `-ledger`-suffixed head ref in either list).

## Competitors (evidence grade)
- **Argo CD** (A, official docs) — drift detection (`OutOfSync`) and correction (`selfHeal`, automatic re-sync) are explicitly two separate, independently-configurable steps; running with detection on and `selfHeal: false` is documented as *not* self-healing. This repo's ledger has an exact analogue of "detection on, correction off" — except there isn't even an `OutOfSync` badge forcing a human to look, just free text in old ledger rows.
- **Google SRE Workbook / Cloud Monitoring freshness SLI** (A, official) — treats "time since last successful write" as a first-class SLI with a threshold and an error-budget *rate*, not a one-shot boolean. `ledgerStale` is the right primitive (point-in-time age) but has no SLO, no budget, and — per tonight's finding — no consumer at all.
- **"More Memory, Worse Agents"** (A, arXiv 2610.27406, Oct 2026) — an agent whose memory is an outcome log reproduces its own past errors because the log overrepresents what *merged* and underrepresents what was tried and abandoned. Maps directly: this repo's ledger only gains a row when a PR merges (or, for RESEARCH-ONLY, in principle when its branch is later found and merged — which never happens), so every open, rejected, stale, *or orphaned-by-design* night is invisible to any signal computed from `LEDGER.md` alone.
- **Governing evolving memory systems** (A, arXiv 2603.11768) — errors/omissions in an evolving memory are cumulative and persistent once the write path is broken, which matches 18 accumulating (not draining) orphan branches exactly.
- **Sakana AI Scientist** (B/A mixed, arXiv 2502.14297 independent audit) — one experiment record per run, no cross-run staleness signal; 42% of its own logged experiments had coding errors, found only by external human audit, not by the log itself — the log's mere existence didn't prevent silent failure.
- **OpenHands / SWE-agent** (A, trajectory-per-episode designs) — no shared, re-appended ledger at all, so the row/night and branch/PR conflations this repo has don't exist in their design by construction, not because they solved them.

None of the A/B-grade competitors maintain a hand-edited, multi-writer, append-only ledger that is simultaneously a human-readable audit trail *and* load-bearing input to automated decision signals (ADR-0001/ADR-0011's own design choice) — the fix pattern has to come from GitOps/SRE practice, not from a competing agent framework.

## Frozen hypothesis (backlog candidate — not implemented tonight)
> Given a RESEARCH-ONLY night commits its `LEDGER.md` row and receipt to a `dream/<DATE>-ledger` branch with no pull request, when the routine is changed so that step also opens a **draft PR** for that branch (ledger-row + receipt only, no product-code diff, labeled distinctly e.g. `dream-cycle,ledger-only` so it never competes with `implementationTrack.reviewBacklogLimit`'s code-review budget), then every RESEARCH-ONLY night's row becomes reachable by an ordinary human merge instead of requiring a human to discover and hand-merge a bare branch, measurably shrinking `daysSinceLastRow` and the main-vs-real-nights gap, subject to: no change to the promotion gate, merge policy, or self-merge invariant (the PR still only a human can merge), and zero new code-review burden (diff is `docs/dream-cycle/**` only).

Not evaluated tonight — RESEARCH-ONLY mode skips STEPS 5–9. Recorded as the night's one new backlog candidate for a future `ledger-signals` or `compiler-parity` IMPLEMENT night.

## Evaluation Receipt
`evaluated: not attempted — RESEARCH-ONLY mode skips STEPS 5-9 (no candidate built, no testability gate run)`. Real-evaluator liveness confirmed as part of control-plane discovery: `npx vitest run` → 908 passed, 2 skipped (28 files); `npm run test:governance`-equivalent (`npm test`) → 197/197 governance tests green; `verify-entrypoints dream.config.json` → `bench: live (exit 0)`, `darwin: blocked (compound command, contains &&)` — same classification as the 2026-12-13 report, confirming no drift in control-plane state in the intervening 3 nights. `OPENROUTER_API_KEY` present in this session's environment — `LLM_EVAL` not blocked tonight, though no model-calling evaluation was performed or claimed (none needed for a deterministic branch/PR audit).

## Darwin
`DARWIN=not-applicable` — no candidate diff exists for Darwin to operate on; STEPS 10–14 are skipped under RESEARCH-ONLY per STEP 1.5's explicit step list.

## Evidence
- OBSERVATION: `docs/dream-cycle/LEDGER.md` on `main`, 60 rows, last row `2026-10-28`. `ledger signals --merged "<42 ground-truth merged PR numbers>" --open-count 22` → `{"zeroMergeStreak": false, "ledgerStale": true, "daysSinceLastRow": 49, "lastRowDate": "2026-10-28", "reviewBacklogSize": 22, "duplicateDirections": []}`.
- OBSERVATION: `gh api repos/ruvnet/dream-machine/pulls?state=open` (22 results) and `?state=closed` (50 `dream/*` results, confirmed no page 2) — ground truth for merged (42)/closed-unmerged (8)/open (22) PR numbers used above and in `ledger outcomes`/`ledger backlog`.
- MEASUREMENT: `ledger outcomes` → `pipelineMergeRate: 0.586`, `mergeRate: 0.944`, `acceptMergeRate: 0.967`. `ledger backlog` → one item, issue #18 (`accept-closed-unmerged`), unchanged from the 2026-12-13 report.
- OBSERVATION: `gh api repos/ruvnet/dream-machine/branches?per_page=100` (3 pages, no page-4 overflow) → 18 branches matching `dream/*-ledger` dated 2026-11-24 through 2026-12-15, zero of which appear as a head ref in either the open or closed PR lists above.
- MEASUREMENT: `gh api repos/ruvnet/dream-machine/compare/main...dream/2026-12-15-ledger` → `{"ahead_by": 2, "behind_by": 0, "status": "ahead"}`; commit `f8ce8fd` on that branch touches only `docs/dream-cycle/receipts/2026-12-15.jsonl` (the Schedule Contract's own receipts convention), confirming the branch is a clean, trivially-mergeable fast-forward, not a stale/diverged one.
- INFERENCE: the 14-row `learningSignals()` window on `main` (rows 47–60, 2026-09-18→2026-10-28) is not a rolling window of the last 14 calendar nights; it is a frozen snapshot from before the last human merge batch (2026-11-06). Every signal computed over it (`duplicateDirections`, a future `lowScoreStreak`, etc.) is structurally unable to see any pattern from the 18 orphaned nights since.
- DECISION: report the orphan-branch mechanism as tonight's Deep Dive (not the already-filed, narrower "`ledgerStale` is unwired from STEP 1.1" angle alone), since it is the concrete, novel, and more load-bearing cause — confirmed unfiled by search (`ledger branch`, `orphan`, `ledgerStale` queries against `is:issue`) before writing this up.

## Reward-Hack Check
No candidate was built tonight; nothing to cherry-pick, no threshold touched, no gold data at risk. Checked for over-claiming: is "zero PRs for 18 branches" actually true, or did I just miss a closed-and-deleted one? `gh api .../pulls?state=closed` returns PRs regardless of whether their branch still exists (GitHub retains the head-ref name on closed PRs), so a since-deleted PR would still have appeared in that 50-row list; none did. The claim is checked, not inferred from absence of search results alone.

## Security Review
No security-sensitive surface touched or proposed to run. The frozen hypothesis adds a PR-open step for a docs-only diff; no new credential, network call, or execution surface. `gh pr list`/other GraphQL porcelain was not used anywhere in this audit (confirmed GraphQL-refused per #232's prior finding) — every PR/branch fact above came from `gh api` REST calls only.

## Scan Findings

**witness**: `packages/ledger/src/index.ts`'s `verifyLedger()` (lines ~232–263) validates column count, the `Evaluated?`/`Verdict` enums, and date format — it does **not** validate the `Witness` column's content at all. Confirmed by direct inspection tonight; already tracked by issue #235 (2026-12-11, open, unfixed), not re-filed.

**verify**: The same inspection shows `verifyLedger()` and `learningSignals()` (where `ledgerStale`/`daysSinceLastRow` live) are two entirely separate functions with no call path between them — `ledger verify` cannot fail, warn, or even report on staleness, because staleness isn't part of what "verify" means in this codebase today. This is the same root gap issue #113 (2026-09-16, open, unfixed: "`ledger verify` never gates CI") already named for a different symptom; tonight's finding shows it also means there is no enforcement *surface* for staleness to attach to even if STEP 1.1 wired it up, which is why the hypothesis above proposes a process fix (open a PR) rather than a `verifyLedger` threshold (which would need #113 solved first to matter).

## Next steps
1. Human: review and merge (or squash-merge in bulk) the 18 orphaned `dream/*-ledger` branches directly — they are clean fast-forwards today; every day they wait, `main`'s `daysSinceLastRow` undercounts the real gap further.
2. Future `ledger-signals`/`compiler-parity` IMPLEMENT night: build the frozen hypothesis above (RESEARCH-ONLY opens a draft, ledger-only PR instead of a bare branch).
3. Future night: once #113 lands (`ledger verify` gates CI), revisit whether `ledgerStale` should become a hard `verifyLedger` warning, not just a `learningSignals` diagnostic — deliberately not proposed as tonight's hypothesis since it would duplicate #113's own scope.

## Witness

```
report_sha256 : ec86340a6926b67247444938fbde2787d35568de9edc517dd763481bd50dbbf2
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : bde2472d58a82900a6538ad3833e6279fe58ba3c141f08a3134a6f1f314552c6
```

Self-verified: `node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-16-ledger-signals-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16` → `VALID`.

Additional live checks, reproducible by anyone:
- `npx vitest run` on this session commit → 908 passed, 2 skipped (0 fail).
- `npm test` (governance) → 197/197 pass.
- `gh api repos/ruvnet/dream-machine/branches?per_page=100` (×3 pages) → 18 `dream/*-ledger` branches with no matching head ref in `pulls?state=open` or `pulls?state=closed`.
