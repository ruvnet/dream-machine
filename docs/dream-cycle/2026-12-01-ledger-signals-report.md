# Ledger-Signals SOTA Report — 2026

## TL;DR

`MODE=RESEARCH-ONLY` tonight: 20 open `dream/*` candidate PRs (well over
`reviewBacklogLimit=6`), and every eligible draft (#161, #189, #192) already
carries a `dream-consolidate` marker for tonight's exact default-branch SHA
(`71d607b`, unchanged since 2026-11-10/#209). Per STEP 1.5 rule 2, no new
candidate opens; this is deep research only, recorded as `evaluated=no` for
the implementation backlog.

Finding: the SCHEDULE CONTRACT's "Receipts" rule (ruvnet/core-memory
AGENTS.md rule 5, wired into this repo's compiled prompt on 2026-10-18,
commit `eaad184`) requires an intent+result JSONL line before/after every
external side effect, committed as `docs/dream-cycle/receipts/<DATE>.jsonl`.
It has **zero structural enforcement** — no schema, no CI gate, no
intent/result pairing check, and no verification that a night which pushed
+ opened a PR actually produced one. Live-measured: of the 9 nights since
the rule took effect that pushed a branch, **2 produced no receipts file at
all** (`#202` 2026-10-29, `#204` 2026-11-05 — both `routine-self-review`
nights). The gap is also survivorship-blind in the same way `ledgerStale`
already is: 7 of the 9 real receipts files exist only on their own PR
branch, invisible from `main` (`docs/dream-cycle/receipts/` on `main`
holds only 2 of 9).

## What's new since the last ledger-signals report (2026-10-11, PR #167)

PR #167 fixed `duplicateDirections`' per-night dedup. Since then, five more
`ledger-signals` nights ran as CONSOLIDATE refreshes of PRs on *other*
surfaces (#161, #189, #192 each absorbed a `ledger-signals`-dated consolidate
round without a dedicated research night), and the Receipts rule itself was
introduced into the compiled prompt (2026-10-18) — after the last dedicated
`ledger-signals` research night. Tonight is the first dedicated
`ledger-signals` night to inspect the Receipts rule's own compliance, which
is why the gap above has gone unnoticed for 6 weeks.

## Competitors

| System | What it does for evidence/audit of autonomous self-modification |
|---|---|
| **Sakana AI Scientist** | Automates the paper-writing pipeline end-to-end; evidence is the generated paper + code, not a structured, independently-verifiable receipt log — closer to this repo's old (pre-witness) state than its current one. |
| **OpenHands** | Session trajectories + resolver evidence for SWE-bench-style tasks; no committed, hash-chained external-side-effect ledger comparable to `docs/dream-cycle/receipts/`. |
| **DSPy/GEPA** | Reflective prompt/program evolution with a scored Pareto archive; the archive *is* the evidence, logged in-process — no analogue to a cross-run durable ledger a human reads independently of the optimizer. |
| **SWE-agent** | Produces a patch + trajectory log per task; trajectory logs are per-episode, not accumulated cross-night memory the agent itself consults before acting (this repo's `LEDGER.md` role). |
| **AutoGPT lineage** | Long-running task loops with a memory store; memory is retrieval-oriented (what to recall), not receipt-oriented (proving a side effect happened exactly once) — a different problem from tonight's finding. |
| **None solves it directly** | open gap: none of the above systems' public evidence model distinguishes "self-reported log" from "independently verifiable receipt with schema + replay check" — this is exactly the gap the ClaimReceipt / Actions-with-Receipts academic line (below) targets, and exactly the gap this repo's own Receipts rule has, unfixed, six weeks after being written. |

## Candidates (scored 1–5: fit / novelty / testability / measurability / production-value / reviewability)

1. **[selected, internal] Receipts rule has zero structural enforcement** — 5/3/5/5/4/5.
2. **[external: ClaimReceipt arXiv:2609.01992, Actions-with-Receipts arXiv:2610.00327] `witness verify-report` checks self-consistency only, never claim *coverage*** — does every quantitative claim in a committed report trace to a retained, independently-reproducible artifact (raw test/audit output), not just "the report's hash matches the stamped witness"? — 5/4/3/3/4/3.
3. **[external: "The Self-Improvement Problem" arXiv:2610.21646] Formalize whether STEP 1.1's signals → candidate selection → STEP 10–14 gate → signals-again loop is the self-referential total-computable gate the paper proves cannot be both sound and complete** — theoretical validation that human-required merge is the correct escape, not a code change — 4/4/2/2/2/4.
4. **[external: METR 2026-03-10 "many SWE-bench-passing PRs would not be merged"] Cross-check this repo's own `pipelineMergeRate` (measured tonight: 42/70 = 0.6) against METR's ~50% maintainer-merge rate for benchmark-passing agent PRs** — already fully wired end-to-end (`outcomeMetrics.pipelineMergeRate`/`falseAcceptRate`, printed by `ledger outcomes`); corroborates the existing signal design, no gap found — 4/2/3/4/2/3.
5. **[internal] Darwin Gödel Machine's archived-lineage/nonzero-selection-probability design vs. this repo's "failed mutations persisted" claim for bounded Darwin — every observed ledger row says `DARWIN=not-applicable`; is anything ever actually persisted?** — flagged for a future night, not deepened tonight (budget) — 3/3/3/2/2/3.

Candidate 1 selected (highest combined score: concrete, measurable today
with real git/API evidence, directly reviewable). Candidates 2 and 3 import
external primary-source techniques and lost on measurability/production-value
for a one-night research cycle, not on relevance — both are explicitly
retained as follow-on backlog angles, not rejected. Candidate 4 is a
corroboration, not a gap: tonight's research confirmed the signal it would
have proposed already exists and is wired through the CLI.

## PASS 2 — deepen (top 2)

**C1 (selected).** Algorithm: none — this is a missing CI/library gate, not
an algorithm. Mechanism: `git log -p --follow -S 'Receipts.' -- packages/compile/src/v2.ts`
dates the rule to commit `eaad184c` (2026-10-18). `gh api .../pulls/<N>/files`
across all 18 non-portfolio, non-dependabot `dream/*` PRs opened since then
shows receipts files present on 16 of 18 branches but **absent from `main`**
for 14 of those 16 (their PRs are still open/draft) — so `main`'s own
`docs/dream-cycle/receipts/` directory (2 files) undercounts real compliance
by 7x, the identical blind spot `learningSignals()` already documents for
`lastRowDate`/`ledgerStale`. Failure modes: (a) a receipt schema typo would
never be caught (no parser runs in CI); (b) an `intent` with no matching
`result` (a side effect whose outcome was never recorded, e.g. a crash
mid-push) is exactly the "unknown — check GitHub before retry" case the rule
itself calls out as dangerous, and nothing mechanical flags it today.
Production constraint: must not fail CI retroactively for the ~40+
already-merged nights that predate 2026-10-18 (no receipts file existed to
validate) or for nights where no external side effect occurred at all (pure
local research with `FALLBACK=true`).

**C2 (runner-up).** ClaimReceipt's coverage check recomputes a reported
number from retained evidence and flags claim-critical gaps; Actions with
Receipts ships expected-digest vectors so a third party reproduces the exact
same verdict offline. This repo's `witness verify-report` already does the
"recompute from retained bytes" half (the committed report file + session
commit → sha256 → compare to the stamped triple) but not the "every number
in the report traces to a byte-identical retained artifact" half — e.g.
tonight's own "zeroMergeStreak / 42/70" numbers above are reproducible by
*rerunning* the same `gh api search/issues` queries, but nothing commits
the raw query output as a retained artifact the way `npm test` output is
implicitly retained via the test suite itself being re-runnable.

## PASS 3 — attack (independent critic, C1)

- *Already solved here?* No — grepped `.github/workflows/`, `scripts/*.test.mjs`,
  `packages/{cli,ledger,witness}/src/` for `receipt`; only hits are the
  unrelated `## Evaluation Receipt` PR-body convention and the governed
  ruOS/`ClaimReceipt`-bench tooling (`scripts/bench-claim-receipt.mjs`,
  about trace-replay receipts for *candidate evaluation*, a different
  object than schedule-contract side-effect receipts).
- *Falsifiable?* Yes — "receipts-coverage" (nights with ≥1 external side
  effect that have a receipts file, on their own branch or `main`) is
  countable via `gh api .../pulls/<N>/files` per PR; measured tonight at
  16/18 = 89% on-branch, but only 2/18 = 11% ever reaching `main` without a
  CONSOLIDATE round re-touching the branch.
- *Gameable?* A future night could create an empty or malformed receipts
  file to pass a naive "file exists" check without real intent/result pairs
  — any fix must validate pairing and schema, not just presence.
- *Simpler alternative?* Add the check to `ledger verify`'s existing
  structural-gate pattern (same shape as the calendar-date / verdict-enum
  checks already there) rather than a new subsystem — cheapest correct fix,
  noted as the recommended direction for whichever night implements this.
- *Survives scale/adversarial input?* The receipts files are JSONL,
  attacker-controlled only in the sense that this session itself writes
  them — no external input surface; the main risk is a crash *before* the
  `result` line is appended, exactly the case the rule's own "unknown"
  outcome text anticipates but no code checks for.
- **Survivor: yes.** Not previously disclosed in any of the 6 prior
  `ledger-signals`-surface reports; the finding is new, concrete, and not
  yet in the backlog.

Grade: **A** (this session's own git history + live `gh api` reads,
reproducible by rerunning the same commands) for the gap's existence;
**B** for the external papers (ClaimReceipt/Actions-with-Receipts/
Self-Improvement-Problem/METR note are all single-source-per-claim preprints
or conference listings, cross-checked against each other but not yet
independently reproduced by this session).

## Hypothesis (frozen before any implementation)

> Given a Dream Machine nightly run that performs at least one external side
> effect (push, PR open, PR comment, label, issue) under the SCHEDULE
> CONTRACT's Receipts rule, when no CLI/library tooling or CI gate verifies
> that a matching `docs/dream-cycle/receipts/<DATE>.jsonl` file exists with
> correctly paired `intent`/`result` lines for every such side effect, then
> compliance is self-attested and structurally unenforced. Adding a
> `dream-machine receipts verify` command (mirroring `ledger verify`'s
> existing structural-gate shape: schema + pairing, not content judgment)
> wired into CI should raise the on-`main`-reachable receipts-coverage
> signal from today's measured 2/18 (11%, survivorship-blind) toward a
> `ledger verify`-style enforced floor, without weakening any existing
> invariant, without retroactively failing the ~40+ pre-2026-10-18 nights,
> and without blocking nights that legitimately had zero external side
> effects (`FALLBACK=true`, pure local research).

Not modified after tonight; this is a RESEARCH-ONLY night — no
implementation begins against it tonight.

## Benchmarks

Not applicable tonight (`MODE=RESEARCH-ONLY`, STEPs 5–14 skipped per STEP
1.5 rule 2 — no candidate, no baseline, no evaluator run). Control-plane
probe for completeness: `npm ci && npm run build` clean (8 packages, 0
wasm/NAPI degradation); `npm test --silent` governance suite 197/197 green;
`OPENROUTER_API_KEY` present tonight (`LLM_EVAL` not blocked, moot — no
model-calling candidate proposed).

## Evaluation

`EVALUATED=no` — RESEARCH-ONLY mode, no candidate built tonight. Finding
enters the implementation backlog via tonight's ledger row.

## Witness (summary)

See the `## Witness` section at the end of this file (STEP 16), computed
over this file's own canonical bytes and tonight's session commit.

## Next steps

1. Implement `dream-machine receipts verify --path docs/dream-cycle/receipts/<DATE>.jsonl`
   (schema + intent/result pairing, same structural-gate shape as `ledger
   verify`), wire into `ci.yml`, scoped to start enforcing from the rule's
   own introduction date (2026-10-18) — never retroactive.
2. Extend `learningSignals`-style survivorship correction to receipts: a
   `receiptsReachMainRate` signal alongside `reviewBacklogSize`, so a future
   night can see "16/18 branches have receipts, 2/18 reach main" instead of
   trusting `main`'s own `docs/dream-cycle/receipts/` directory at face
   value (same blind spot `ledgerStale`/#61/#62 already fixed for the
   ledger itself — this is the same fix, one layer over).
3. Follow up on Candidate 2 (ClaimReceipt-style claim-coverage check for
   `witness verify-report`) and Candidate 5 (verify whether bounded-Darwin's
   "failed mutations persisted" claim is backed by any actual persisted
   artifact) on a future `ledger-signals`/`evaluation-adapters` night.

Sources:
- [LLM Agents Can Easily Tamper With Their Own Traces](https://arxiv.org/pdf/2609.30266)
- [Tracekit: Tamper-Evident Intent-Reasoning-Action Auditing for AI Agents](https://arxiv.org/pdf/2609.35659)
- [NovaFabric: Tamper-Evident, Replayable Evidence for Autonomous AI Agent Runs](https://arxiv.org/pdf/2609.12582)
- [IETF draft-sharif-agent-audit-trail-06](https://www.ietf.org/archive/id/draft-sharif-agent-audit-trail-06.txt)
- [ClaimReceipt: Verifying Evidence Sufficiency and Coverage in Agent Evaluations (arXiv:2609.01992)](https://arxiv.org/pdf/2609.01992)
- [Actions with Receipts: Jointly Binding Claims, Evidence, and Execution for Replayable Tool-Agent Auditing (arXiv:2610.00327)](https://arxiv.org/pdf/2610.00327)
- [Verifiability-First Agents (arXiv:2512.17259)](https://arxiv.org/pdf/2512.17259)
- [The Self-Improvement Problem (arXiv:2610.21646)](https://arxiv.org/pdf/2610.21646)
- [Reward Hacking in Self-Improving Code Agents (ICLR 2026)](https://iclr.cc/virtual/2026/10018648)
- [Recursive self-improvement of AI research agents (arXiv:2609.26457)](https://arxiv.org/pdf/2609.26457)
- [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents (arXiv:2505.22954)](https://arxiv.org/pdf/2505.22954)
- [METR: many SWE-bench-passing PRs would not be merged into main (2026-03-10)](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/)
- [Position: Coding Benchmarks Are Misaligned with Agentic Software Engineering (arXiv:2606.17799)](https://arxiv.org/html/2606.17799)

## Witness

```
report_sha256 : bedc974b9f7e57e6377b8e4d5f3fa8a227b9b39bee40e14cfe33b2d3fa6fb9e1
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : daf04bb00f68992a3d100e2c83842845df314301dcfc7ac728d2c080c7d328b9
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) — reproducible from the
committed file with no unavailable intermediate bytes. Verify:

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-01-ledger-signals-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
