# Ledger-Signals / Witness-Verification SOTA Report — 2027

## TL;DR
`dream-machine witness verify-report` (added PR #111, 2026-09-15; closing
issue #112's "evidence-integrity: unreproducible witness") has run as an
**informational, never-CI-gated** check against this repo's own
`docs/dream-cycle/*.md` corpus since the night it landed. Scanning the real,
current corpus tonight: **25 of 33** reports carrying a `## Witness` heading
**fail self-verification** (76%, up from the "~24" estimate issue #188 made
2026-10-16) — meaning this repo's own extraDiscipline,
"witness-every-quantitative-claim", has been **silently unmet for the
majority of its own evidentiary corpus** for 3.5+ months, with nothing
catching it. The one fix already built for this (PR #189, draft, unmerged)
closes exactly **1** of the 25 failures — it only guards the
"ambiguous-duplicate-heading" shape, not the other two failure classes found
tonight. A naive "grandfather everything before the tool existed" framing
(the implicit shape of issue #188's own deferred next-step) is also **false**:
live testing shows 6 of the 25 failures are reports committed *after* the
self-verifying convention existed (2026-09-16 through 2026-09-22) — adoption
was ragged, not a clean before/after split, and — critically — **none of
those 6 should be "fixed forward" by editing their committed Witness section**,
because silently rewriting an already-published evidentiary artifact to make
a checker pass is the exact failure mode witnessing exists to catch. All 25
need the same explicit, hash-anchored, no-content-edit grandfather treatment
PR #189 already proved out for 1 file — just not yet extended to the other 24,
and not yet wired into a corpus-wide CI-blocking gate.

## What's new
Issue #188 (2026-10-16) found and fixed the single worst instance (the
09-10 file's forward-reference placeholder heading) and explicitly deferred
"grandfather or re-stamp the remaining ~24 older-convention reports" as a
separate, larger conceptual change, without running the actual self-verifier
(`verifyReportSelfContained`, not just the heading-count check) across the
whole corpus or classifying *why* each one fails. Tonight is the first night
to do that measurement: `witness verify-report` was run live against every
one of the 33 reports carrying a `## Witness` heading, found 25 failures
(not ~24), split them into 3 distinct failure classes by actual error
message, and discovered the adoption boundary is non-monotonic by date —
a materially different (and more specific) picture than "older reports
predate the tool."

## Live corpus measurement (tonight, `main@71d607b`)
```
$ for f in docs/dream-cycle/*.md; do
    grep -q '^## Witness$' "$f" && node packages/cli/dist/bin.js witness verify-report "$f"
  done
```
- **33** committed reports carry a `## Witness` heading.
- **8 pass** self-verification: 2026-09-15, 09-28, 09-30, 10-03, 10-08,
  10-10, 10-11, 10-12.
- **25 fail**, in 3 distinct classes (by the tool's own error message):
  1. **15× "malformed/missing field"** — the report's Witness section has no
     parseable `report_sha256`/`session_commit`/`witness` triple in the
     current `stampReport` shape at all (pre-dates the triple format or uses
     prose like "See the PR description... for the computed triple" instead
     of embedding it).
  2. **9× "witness mismatch"** — a triple *is* embedded, but the report
     explicitly documents (in its own text) that it was "Computed against
     this file's content *before* this Witness section was filled in" — the
     exact hash-then-rewrite circularity `report-witness.ts`'s own docstring
     names as the defect `stampReport`/`splitAtWitnessSection` (PR #111) was
     built to prevent, applied here to reports written before that tooling
     existed.
  3. **1× "ambiguous heading"** — 2026-09-10, PR #189's target, still
     unfixed on `main` because PR #189 is draft/unmerged.
- **Non-monotonic adoption**: 2026-09-15 (the day PR #111 shipped) passes,
  but 09-16 through 09-22 (6 reports, classes 1 and 2 both represented) still
  fail despite postdating the tool by up to a week; 09-28 onward (7
  consecutive reports through 10-12) all pass. The convention was adopted
  raggedly over ~2 weeks, not atomically the day the tool landed.
- PR #189's `GRANDFATHERED_MULTI_HEADING` mechanism (draft, unmerged) is
  scoped **only** to failure class 3 (heading count > 1) — even once merged,
  it closes exactly 1 of tonight's 25 failures. It does not run
  `verifyReportSelfContained` and does not see classes 1/2 at all.

## Frozen hypothesis
Given the real, committed `docs/dream-cycle/*.md` corpus on `main`, when a
governance test runs `verifyReportSelfContained` (not merely a heading-count
check) against every report carrying a `## Witness` heading and requires each
failure to be named in an explicit, hash-anchored grandfather map proving its
legitimacy from the file's own current bytes (no content edits to any
historical report), then the test should fail today, pointing at exactly 25
of 33 reports across 3 named failure classes, and pass once — and only once
— all 25 are accounted for by self-verification or a reproducible grandfather
entry; it must not pass by editing any historical report's committed Witness
section, and a corpus-wide CI-blocking `witness verify-report` gate should
only be promoted from informational once this holds for all 33 current files.
Not modified after this point.

## Competitors (evidence grade)
- **SLSA v1.2**, `slsa.dev/spec/v1.2/distributing-provenance` (A, official
  spec, 2025-11-24): an attestation, once published for an artifact, is
  **immutable** — it is never overwritten with a different attestation for
  the same artifact; a correction ships as a *new*, separately-published
  attestation. Directly supports tonight's finding that the 6 ragged-adoption
  reports must **not** be fixed by editing their committed Witness section.
- **in-toto Attestation / DSSE envelope spec**, `github.com/in-toto/attestation`
  spec v1 (A, official repo) and **in-toto attestation v1.2.0** (A, official
  release; Debian's package migrated to testing 2026-06-27 — within the
  research-recency floor): the payload-then-signature layering is why a DSSE
  envelope can never embed a hash of its own signed bytes including the
  signature — the same circularity this repo's `splitAtWitnessSection`
  canonical-exclusion was built to solve for an in-document triple, solved
  upstream by never embedding the signature in the signed document at all.
- **W3C XML Signature (XMLDSig) / RFC 3275 §6.6.4, "Enveloped Signature
  Transform"** (A, official W3C Recommendation + IETF RFC): the
  decades-old, standardized prior art for exactly this repo's pattern —
  strip the signature element itself from the document before computing the
  digest it signs. `splitAtWitnessSection` independently reinvents this
  transform for Markdown; no architectural surprise there, but it confirms
  the *shape* of the fix (exclude-before-hash) is right and well-trodden —
  tonight's gap is adoption completeness on the existing corpus, not the
  underlying design.
- **arXiv:2604.14014** (A, preprint, 2026-04): finds that GitHub's commit
  "Verified" checkmark is overwhelmingly a platform-rendering artifact, not a
  locally-reproducible cryptographic guarantee — a cautionary parallel for
  this repo's own Witness sections: a green-looking badge (or, here, a
  present-looking `## Witness` block) is only meaningful if something
  actually re-derives it from the committed bytes, which is precisely what
  25/33 of this corpus's blocks currently fail to do when checked.
- **Sakana AI Scientist** (B, vendor paper/blog): append-only per-run
  experiment logs, no retroactive self-verification requirement comparable
  to this repo's — deliberately avoided, not solved: their logs are not
  treated as hash-witnessed evidentiary artifacts.
- **OpenHands** (A, official repo): one-file-per-episode trajectory logs; no
  corpus-wide witnessing layer — open gap, not attempted.
- **DSPy/GEPA** (A, official repo): optimizer traces key on a generation
  index, not a calendar date or hand-edited Markdown corpus — no comparable
  backfill problem exists for them to have solved.
- **SWE-agent** (A, official repo): JSONL trajectories; no evidentiary
  self-verification layer at all — open gap.
- **AutoGPT lineage** (C, general knowledge, unverified against current
  source): historically flat run logs, no comparable mechanism.
- **OpenTimestamps / Internet Archive retroactive backfill** (Peter Todd via
  Bitcoin Magazine and Mastodon; C, blog/social, not official, but a
  well-documented, oft-cited real-world precedent): ~750M already-immutable
  files were retroactively Merkle-batched into a single Bitcoin-anchored
  timestamp proof without editing any of the files — the closest real-world
  analog to "prove old, unchangeable things after the fact, in bulk, without
  touching them." Considered and scored below as Candidate 3; not selected,
  for reasons given there.

## Candidates (scored 1–5: fit / novelty / testability / measurability / production-value / reviewability)

| # | Candidate | Fit | Nov | Test | Meas | Prod | Rev | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | **[selected]** Generalize PR #189's hash-anchored grandfather `Map` from 1 entry (heading-count only) to cover all 25 current failures across all 3 classes, each entry proving its legitimacy from the file's own committed bytes with zero content edits; only then promote `witness verify-report` from informational to a corpus-wide CI-blocking governance test | 5 | 2 | 5 | 5 | 5 | 4 | 26 |
| 2 | *(external import: SLSA/in-toto/XMLDSig)* Redesign to a detached/DSSE-style envelope — witness triple in a sidecar file or central log, never embedded in the report body — eliminating the exclude-before-hash circularity entirely rather than working around it | 3 | 5 | 3 | 3 | 2 | 2 | 18 |
| 3 | *(external import: OpenTimestamps)* Merkle-batch all 25 unverifiable reports into one combined retroactive proof instead of 25 separate grandfather entries | 2 | 4 | 2 | 2 | 1 | 2 | 13 |
| 4 | Fix-forward the 6 post-tooling stragglers (re-stamp their Witness sections correctly now); grandfather only the 19 truly pre-tooling legacy files | 2 | 1 | 4 | 4 | 2 | 1 | 14 |
| 5 | Narrower version of issue #188's own deferred next-step (2): gate only each *new* night's freshly-committed report at STEP 26 self-review; leave all 25 historical failures permanently ungated | 3 | 1 | 5 | 3 | 2 | 5 | 19 |

**Selection**: Candidate 1. Candidates 2 and 3 import real external technique
but lose on fit/production-value/reviewability for this repo's actual scale
(33 single-repo Markdown files, not a multi-verifier package ecosystem or a
750M-file archive) and both work against this repo's own stated design goal
that a report be "reproducible from the committed file with no unavailable
intermediate bytes" (`report-witness.ts`'s own docstring) — a sidecar/DSSE
split (#2) or an external Bitcoin-anchored timestamp dependency (#3) both
reintroduce exactly the "intermediate bytes elsewhere" problem this repo
already solved for new reports, while also adding a new
network/supply-chain trust anchor this repo's own `security-adversarial`
slot has repeatedly had to scrutinize (unpinned-npx, dependency-audit
findings). Candidate 4 is considered in Pass 3 and killed by this session's
own adversarial attack (see below). Candidate 5 is real and cheap but leaves
the actual backlog — 25 already-claimed-ACCEPT nights' central evidentiary
claim permanently unverifiable — untouched; it is deepened below as the
runner-up because it is the "do nothing about the backlog, just stop the
bleeding" baseline Candidate 1 must beat on production value.

## PASS 2 — deepen (Candidates 1 and 5)

**Candidate 1.** Algorithm: for each of the 33 corpus files, run
`verifyReportSelfContained` (already implemented, `packages/witness/src/
report-witness.ts`); on failure, require an entry in a generalized
`Map<filename, {failureClass, reason, proof}>` where `proof` is a
class-specific, mechanically-reproducible anchor (class 3 already has one —
PR #189's `trailingMarker`+`expectedReportHash`; classes 1/2 need an
analogous anchor — e.g. "this exact byte range, hashed this way, equals this
published legacy hash" — reusing `@dream-machine/ledger`'s
`legacyPrefixDigest` fail-closed pattern already proven for LEDGER.md rows
1..37). Complexity: O(n) file scans, same order as `splitAtWitnessSection`
itself; no concern at 33-and-growing-by-~1/night scale. Baseline (tonight):
0/33 reports CI-gated, 25/33 fail informationally, nothing would catch a
26th failure or a silent edit to an already-grandfathered entry. Metric:
count of corpus files that are neither self-verifying nor present in the
generalized grandfather map, with a passing "every entry still reproduces
from current bytes" test (PR #189's pattern #3, generalized). Threshold for
shipping the CI gate: metric == 0 across all 33 current files, reproduced
structurally verified (no metric fabrication — this repo's existing
`ledger verify --since-row` CI gate is the internal precedent for "don't
retrofix history, enforce a documented boundary going forward").

**Candidate 5.** Algorithm: STEP 26 (self-review) runs
`witness verify-report` on the night's own freshly-stamped, freshly-committed
report before the session ends; non-zero exit blocks that night's own
"Done." line. Baseline: 0 nights currently self-check their own output this
way (confirmed — no prior ledger row or report mentions this). Metric:
whether tonight's own committed report (this file) reproduces via
`witness verify-report docs/dream-cycle/2027-01-01-ledger-signals-report.md
--commit 71d607b...` once the Witness section below is filled in — checked
at the end of this very session, below. Threshold: must pass before this
report is treated as done; if it does not, the session must fix it before
finishing, not note it as a disclosed gap.

## PASS 3 — attack (Candidate 1; also kills Candidate 4)
Independent-critic framing applied by this same session, against its own
leading candidate, using the real corpus rather than a hypothetical:
- *Already solved here?* No — checked PR #189 and issue #188 in full; PR
  #189 covers 1/25, issue #188 explicitly deferred the rest unscoped.
- *Falsifiable / does the simplest version survive contact with real data?*
  The first draft of this candidate (cribbed from PR #113/#114's
  `--since-row` cutoff-commit pattern) assumed a clean chronological
  before/after split. **Falsified live**: 6 of 25 failures postdate the
  tool's introduction by up to a week. A date-cutoff gate would either
  wrongly pass judgment that adoption was atomic, or have to special-case
  those 6 anyway — at which point it is just a worse-shaped version of the
  explicit per-file Map this candidate actually proposes. Revised
  accordingly (allowlist, not cutoff) before being presented above.
- *Gameable / does "just fix it" quietly reward hacking?* Candidate 4 (fix
  forward the 6 recent stragglers by editing their committed Witness
  section) is exactly this failure mode: it would make `witness
  verify-report` pass by silently rewriting already-published evidentiary
  text, which is indistinguishable in kind from editing a gold answer to
  make a benchmark pass. Killed for this reason, supported by SLSA's own
  immutable-attestation norm (above). No report's historical body should be
  edited to satisfy tonight's or any future gate.
- *Leaks evaluation data / touches a threshold?* No threshold, gold answer,
  or evaluator file is touched by proposing or scoping this candidate
  tonight (RESEARCH-ONLY; nothing is built). The eventual implementation
  would touch test files and one new/extended Map only, per Candidate 1's
  Evidence-Freshness-adjacent design (`packages/witness/src/
  evidence-freshness.ts` already exists as a sibling concern and should be
  read first by whoever implements this).
- *Survives scale?* 33 files today, ~1/night growth; even at 365/year this
  remains a flat O(n) scan, no concern.

No Darwin run tonight: `DARWIN=not-applicable` — RESEARCH-ONLY, no candidate
diff exists for bounded evolution to operate on.

## Security Review
No prompt-injection, MCP-authority, credential, filesystem-write, or network
surface is touched by tonight's research itself (no code changed). The
*finding* is itself security/integrity-adjacent: an evidentiary-witnessing
mechanism that has been silently non-authoritative for most of its own
corpus for 3.5 months is a supply-chain-adjacent "verify, don't trust"
failure in this repo's own control plane, matching the repo's own
`extraDisciplines: ["witness-every-quantitative-claim"]`. The Candidate-4
kill above is itself the security-relevant conclusion: do not let a future
night "fix" old evidence by editing it, however well-intentioned — that is
the exact tampering shape a witness scheme exists to make detectable.

## Evaluation
`EVALUATED=no` — MODE=RESEARCH-ONLY (review backlog at 24 open `dream/*`
candidate PRs, well over `implementationTrack.reviewBacklogLimit=6`; the
3 eligible non-self-review drafts, #192/#189/#161, each already carry a
`<!-- dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16 -->` marker
for tonight's exact default-branch SHA; #98/#101 excluded by established
multi-night precedent as multi-repo portfolio branches). Per STEP 1.5,
STEPS 5–14 (candidate/baseline/evaluation/critique/Darwin) are skipped; this
finding is recorded `evaluated=no` and enters the implementation backlog for
a future IMPLEMENT night. `LLM_EVAL`: not blocked (`OPENROUTER_API_KEY` is
set), moot tonight since no model-calling evaluation stage runs in
RESEARCH-ONLY mode.

## Gist
`GIST=LOCAL` — `gh gist create --public` attempted live this session and
refused by this environment's network proxy (`HTTP 403: Gist writes are not
permitted through this proxy`), not an auth/FALLBACK condition (`gh api`
issue/PR operations against `ruvnet/dream-machine` work fine this session).
No gist-creation MCP tool is available either. Per STEP 17, this is
best-effort, not a stop condition: the full report is committed as the
durable artifact at
`docs/dream-cycle/2027-01-01-ledger-signals-report.md`.

## Witness

```
report_sha256 : e88422389069137fdb18f46bea91a0d5cda0f886445d60289acf3ce5d95d971a
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : 9cec33e4fce0c0c35575879cf3fd9b75c833c1feefedd3cf1cfd9d0888385d19
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) via
`dream-machine witness stamp <file> <commit> --report`
(`@dream-machine/witness`'s `stampReport`/`splitAtWitnessSection`, PR #111) —
reproducible from the committed file alone, no unavailable intermediate
bytes. Verify:

```bash
dream-machine witness verify-report docs/dream-cycle/2027-01-01-ledger-signals-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```

5-step manual procedure (coreutils only), per this repo's own convention:
1. Obtain the committed file at
   `docs/dream-cycle/2027-01-01-ledger-signals-report.md` (`GIST`: see
   Gist section below for whether a public gist mirror also exists).
2. Strip everything from the `## Witness` heading onward (this section
   itself), collapse trailing whitespace to one newline → `report.md`.
3. `REPORT_HASH=$(sha256sum report.md | awk '{print $1}')` — confirm it
   equals `e88422389069137fdb18f46bea91a0d5cda0f886445d60289acf3ce5d95d971a`.
4. `printf '%s%s' "$REPORT_HASH" "71d607bea6608180b8c41980dc5386526d3f1f16" | sha256sum` —
   confirm it equals `9cec33e4fce0c0c35575879cf3fd9b75c833c1feefedd3cf1cfd9d0888385d19`.
5. Confirm `session_commit` matches the PR's / issue's declared base commit.
