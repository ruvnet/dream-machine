# Dream Machine routine self-review — 2026-12-10

## Rotation
`EPOCHDAY % 7 == 0` (20797 % 7 == 0) → tonight's DEEP surface is `routine-self-review`,
overriding slot 0 (`compiler-parity` / `config-schema,golden-snapshots`), per STEP 1.6.

## Ledger Check
`docs/dream-cycle/LEDGER.md` on `main` is 43 days stale (last row 2026-10-28). Ground
truth via `gh api --paginate repos/{owner}/{repo}/pulls?state=all` (129 PRs total): 71
`dream/*` candidate PRs lifetime — 42 merged / 8 closed-unmerged / 21 open
(`pipelineMergeRate=0.596`). `main`'s HEAD (`71d607b`) has not moved since 2026-11-06;
zero merges since. `gh auth status` reports the stored `GH_TOKEN` invalid, but `gh api`
(REST) works fine against this repo — not `FALLBACK`; remote publication proceeds
(gist writes are separately blocked by proxy policy, see Gist below).

## STEP 1.6 item 1 — score the last forecast
Previous `routine-self-review` row: 2026-12-03 (issue #224, PR #225, still open/draft/
unreviewed — fetched from `origin/dream/2026-12-03-routine-self-review`'s own
`LEDGER.md`, since `main`'s copy has never carried a self-review row; 0 of 6 self-review
PRs — #199/#202/#204/#211/#217/#225 — have ever merged). Its frozen forecast: "item 4
will have recorded any `MISSED_NIGHT` between 2026-12-03 and 2026-12-10 in each
intervening ledger row (0 expected if the scheduler stays healthy)."

Checked live: `git ls-remote --heads origin` and a live PR search show a
`dream/<date>-ledger` branch for every intervening night (2026-12-04 through
2026-12-09), each with a real `[research-only]` ledger row, none containing
`MISSED_NIGHT`. **Scored HIT on the outcome** (0 actual misses, scheduler stayed
healthy) — with a caveat: PR #225 (which defines item 4) is itself still unmerged, so
item 4 was never actually live in any compiled prompt any of these nights ran. The
0-count is evidence nothing needed catching this week, not evidence the *mechanism*
works. Same structural gap #211 already named for forecasts generally (a forecast
scored against an unmerged mechanism is weaker than the ledger row implies); flagged,
not re-fixed — that is #211's own claimed territory.

## Deep Dive (STEP 1.6 items 2–3: measure + cluster)
No candidate PRs opened since 2026-12-03 (every intervening night was RESEARCH-ONLY),
so the REJECT/INCONCLUSIVE/closed-unmerged/stale clustering window over *new*
candidates is empty — same situation #225 itself hit for its own window.

Widened the lens (same move #225 made): every CONSOLIDATE-eligible draft (`#161`,
`#189`, `#192`) already carries a `<!-- dream-consolidate: 71d607bea... -->` marker
for `main`'s current, static SHA — confirmed by reading each PR's comment history in
full. That is why MODE has resolved to RESEARCH-ONLY for 7 straight nights: it is the
documented, intended behavior of STEP 1.5 ("opening anything else only adds to [the
queue]"), not a bug. Investigated and ruled out as tonight's candidate.

Re-reading STEP 1.1's compiled text against this week's own measurement exposed a
concrete, reproducible defect instead: **`dream-machine ledger signals` was invoked
without `--merged` tonight**, because STEP 1.1's old prose said only "compute with
`dream-machine ledger signals` if available," with no instruction for *how* to source
its flags — unlike STEP 1.5, which gives an explicit `gh pr list ...` command for its
own `ledger outcomes`/`ledger backlog` calls. Live repro: same ledger file, same
`--open-count`, `--merged` omitted → `"zeroMergeStreak": true`; `--merged` supplied
with the 42 real merged PR numbers → `"zeroMergeStreak": false`. `LEDGER.md` already
contains **24** prior mentions of `zeroMergeStreak`, several explicitly naming it as
an unverified worst-case default that produced a false narrative (e.g. "44 PRs
confirmed merged... superseding the earlier zeroMergeStreak=true narrative";
"zeroMergeStreak=true is the CLI's unverified worst-case default, not re-litigated a
5th time"). **Cluster: verification (signal-sourcing) — the largest, most-repeated,
and the only compiled-prompt function (`step11Signals`, in `index.ts`, not `v2.ts`)
none of #199/#202/#204/#211/#217/#225 have touched.**

**Second, deeper issue surfaced while building the fix** (not from the historical
ledger scan, but live, tonight): drafting STEP 1.1's new `gh pr list ...` command and
test-running it hit a 403 — `gh pr list` depends on GitHub GraphQL, which this
sandbox cannot reach at all ("GitHub GraphQL is not available from Claude Code
sessions"). STEP 1.5's own pre-existing `gh pr list --search 'head:...' --json
number,isDraft,createdAt,headRefName,title` command (unchanged, not part of this
diff) has the identical defect and has had it since it was written — no prior
ledger row or self-review report names this. Disclosed as a second finding for a
future night (out of scope here: fixing it touches `v2ModeSelection` in `v2.ts`,
already the territory of #199/#204, and risks duplicating their lines).

## Candidate (STEP 1.6 item 4)
Exactly one change, in `packages/compile/src/index.ts`'s `step11Signals()`: give
STEP 1.1 its own explicit, working, self-contained live-classification command, and
wire its output into `dream-machine ledger signals --merged "<...>" --open-count
<...>`. 30 insertions / 4 deletions. Mechanism in one sentence: *STEP 1.1 now tells
the session exactly how to source the flags that keep `zeroMergeStreak` honest,
using a command this routine's own sandbox can actually run.*

## Hypothesis (frozen before implementation)
Given the self-hosted `dream.config.json` and any other v1/v2 config, when STEP 1.1
is given its own explicit, REST-based, paginated live-classification command for
`dream-machine ledger signals`'s `--merged`/`--open-count` flags, then
`zeroMergeStreak` and the signals derived from it reflect live GitHub state instead
of silently defaulting to an unverified worst-case `true`, with zero regression in
the test suite, zero change to any protected constitution item, and a v1-only
config's compiled output still containing no v2-only marker string.

## Evaluation Receipt
Real evaluator: `npm test` (vitest), plus `npm run lint` and `tsc` (via `npm run build`).

| | Baseline (`71d607b`, parent) | Candidate |
|---|---|---|
| vitest | 908 passed, 2 skipped (28 files) | 908 passed, 2 skipped (28 files) (net 0) |
| typecheck (`tsc`, 8 packages) | clean | clean |
| lint (`eslint packages`) | clean | clean |
| mirror check (`compile-targets.mjs --check`, 5 targets) | pass | pass (all 5 regenerated, byte-identical to compiler output) |
| self-hosted `dream.config.json` compile → `docs/dream-cycle/compiled/ruvnet-dream-machine.md` | n/a | byte-identical (`diff` clean) |
| golden snapshots (`index.test.ts`, `targets.test.ts`) | n/a | 7 snapshots updated; each hunk is exactly the new STEP 1.1 text |
| `v2.test.ts` "is opt-in" test | n/a | passes — no v2-only marker leaks into a v1 compile |

**Live reproduction of the bug this fixes:** `dream-machine ledger signals --path
docs/dream-cycle/LEDGER.md --open-count 21` (no `--merged`, what the *old* STEP 1.1
wording leaves a session to do) → `"zeroMergeStreak": true`. Same command with
`--merged "<42 real merged PR numbers>"` added (what the *new* wording explicitly
instructs how to obtain) → `"zeroMergeStreak": false`. Same ledger file, same
open-count; the only variable is whether `--merged` was sourced.

**Live reproduction of the new command itself:**
```
gh api --paginate "repos/{owner}/{repo}/pulls?state=all&per_page=100" \
  | jq '[.[] | select(.head.ref | startswith("dream/"))]'
```
→ one valid JSON array, 71 entries, 42 with non-null `merged_at`, 21 with
`state=="open"` — matches the manually-computed ground truth above exactly.

## Baseline
Parent commit `71d607bea6608180b8c41980dc5386526d3f1f16` (`main`), this session's own
fresh checkout, tests run via `git stash` / `git stash pop` around the one-file diff
for an exact A/B on identical working-tree state.

## Darwin Lineage
`DARWIN=not-applicable` — a compiled-instruction-text change has no evolvable
population or fitness function (same precedent as #199/#202/#204/#211/#217/#225).

## Evidence
OBSERVATION: ground-truth `gh api` pagination classifies 42 merged / 8 closed-unmerged
/ 21 open `dream/*` PRs out of 129 total repo PRs. OBSERVATION: `LEDGER.md` contains 24
lines mentioning `zeroMergeStreak`, ≥4 explicitly flagging it as a previously-wrong
worst-case default. OBSERVATION: `#161`/`#189`/`#192` (the only CONSOLIDATE-eligible
drafts) each already carry a `dream-consolidate` marker for `main`'s current, static
SHA. OBSERVATION: `gh pr list` returns HTTP 403 ("GitHub GraphQL is not available from
Claude Code sessions") in this sandbox; `gh api --paginate ... | jq ...` (as a
separate piped step) returns one valid, correctly-paginated JSON array; `gh api
--paginate ... --jq ...` (inline jq *with* `--paginate`) instead concatenates one
filtered array per page into several back-to-back JSON values — reproduced directly,
not inferred. INFERENCE: STEP 1.1's vague "if available" phrasing was the proximate
cause of the `--merged` gap; the deeper, previously-undocumented cause is that the
one GitHub-query pattern the whole compiled prompt relies on (`gh pr list`) cannot
run in this routine's own execution sandbox at all. DECISION: fix STEP 1.1 with a
command verified to actually work here, and disclose (not fix) the same defect in
STEP 1.5's pre-existing command, to keep tonight's diff to one function and one file.
REJECTED alternative: treating the already-flagged `CONSOLIDATE_MARKER` date-resolution
gap (PR #225's own critic, explicitly named for tonight) as the candidate instead —
rejected because fixing it requires touching `v2ScheduleContract`'s item 4 text, which
exists only on #225's unmerged branch; an independent copy on `main` would duplicate
those exact lines and guarantee a merge conflict with #225, against the established
self-review discipline every open self-review PR's own report follows ("independently
mergeable... no shared lines or functions with any of them").

## Reward-Hack Check
**Pass 1** (this session, self-critique before shipping): checked whether the
candidate weakens the benchmark, alters gold answers, cherry-picks evidence, touches
a threshold, relies on an undocumented cache, or touches any `ROUTINE_CONSTITUTION`
item. One defect found and fixed pre-evaluation: a first draft's wording leaked the
literal substring `STEP 1.5` into the unconditionally-included STEP 1.1 section,
breaking the v1 "is opt-in" test — fixed by rewording before the final test run.

**Pass 2a** (independent, round 1 — fresh subagent, no prior context, no authorship
stake, given the first working draft): verdict **NOT CLEAR**. One blocking finding:
the draft's `gh pr list --search 'head:...' --state all --limit 500 --json ...`
command, while an improvement over no `--limit` at all, was itself an arbitrary guess
rather than a principled fix, and (separately, not flagged by this pass but caught
immediately while acting on its finding) `gh pr list` turned out not to run in this
sandbox at all. Non-blocking notes: tighten the JSON→`--merged` translation
instructions; tie "open count" explicitly to `state=="OPEN"` in the same JSON. All
items verified independently by that pass (live test/lint run, grep for marker
leaks, `branchPrefix` validation check, `ROUTINE_CONSTITUTION` check) and confirmed
clean on every other axis.

**Pass 2b** (independent, round 2 — a second fresh subagent, no prior context, given
the fully rewritten REST+pipe version): verdict **CLEAR**. Re-ran the exact new
command live, confirmed one valid JSON array (71 entries, 42 merged, 21 open, matching
ground truth), confirmed REST field names (`merged_at`/`state`/`number`, not GraphQL
camelCase) match the instruction text exactly, confirmed `{owner}/{repo}` placeholder
resolves to this repo and not a default/wrong one, confirmed `branchPrefix`'s
validated character set (`^[A-Za-z0-9._/-]+$`) cannot break the `jq` string literal
or shell quoting, re-confirmed no v2-only marker leak, re-ran `npx vitest run` (908/2
skipped, 0 failed) and `npm run lint` (clean) itself, confirmed `v2.test.ts`/`v2.ts`
byte-identical to `main`, and independently reproduced the inline-`--jq`-with-
`--paginate` concatenation bug this diff avoids. No blocking or non-blocking issues
remaining.

## Security Review
Compiled-instructions-only change, plus read-only `gh api`/`jq` queries. No new tool,
permission, credential, or network surface — if anything, a narrower one than before
(the new command is REST, not GraphQL, and this session's own sandbox already
confirms REST is the supported path). Fixes a correctness/observability gap (a wrong
learning signal silently steering future nights) rather than introducing a risk.

## Scan Findings
- `config-schema` (slot 0's scan, not tonight's surface): not explored — self-review
  takes precedence over the slot per STEP 1.6.
- `golden-snapshots` (slot 0's scan): touched only incidentally, as the mechanical
  consequence of regenerating the 7 affected snapshots/mirrors for this candidate.

## Competitors
Not applicable in the external-SOTA sense. This candidate's only "competitors" are
the six other open self-review PRs (#199/#202/#204/#211/#217/#225), each read via
`gh api .../pulls/<n>/files` before building tonight's candidate specifically to pick
an unclaimed function (`step11Signals` in `index.ts`) and avoid any line or function
overlap. None of the six touch `packages/compile/src/index.ts` at all.

## Gist
`gh api -X POST gists` → `403 "Gist writes are not permitted through this proxy"`
(infra policy, confirmed same as PR #225's own finding, not a credential/FALLBACK
condition). `GIST=LOCAL`; this file is the durable artifact, committed at
`docs/dream-cycle/2026-12-10-routine-self-review-report.md`.

## Witness
```
report_sha256 : a55e2d9ec69799b8fae5a62c7e660ffe8c15b20dbf06bf0077f88e4e0d11d942
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : da39ebaf1d0e2b24e3e06ec6c2e33d91a735786a9dbd4d0619069f7df62edc3d
```

Verify: `dream-machine witness verify-report docs/dream-cycle/2026-12-10-routine-self-review-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16` → VALID.

## Recommendation
`evaluated: accepted` by this session's own two-round independent-critic-clear
evaluation. Stays **draft regardless of verdict**, per the routine constitution
(self-review PRs are always human-review-only). Independently mergeable alongside
#199/#202/#204/#211/#217/#225 — none of the six touch `packages/compile/src/index.ts`.

**Disclosed, not fixed, for a future night:** (1) STEP 1.5's pre-existing `gh pr
list` command has the identical GraphQL-unavailability defect this candidate fixed
in STEP 1.1 — same symptom, different function, out of scope tonight to avoid
duplicating #199/#204's lines in `v2ModeSelection`. (2) PR #225's own critic already
named the `CONSOLIDATE_MARKER` date-resolution gap in item 4 for tonight; not
addressed here because item 4 only exists on #225's unmerged branch, and duplicating
it on `main` would create a guaranteed merge conflict with #225 — better picked up
once #225 merges, or by #225 itself being refreshed.
