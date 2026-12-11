# Ledger-Signals SOTA Report — 2026

## TL;DR
`verifyLedger()` (`packages/ledger/src/index.ts`) structurally gates every row
at/after `--since-row` (38 in CI, `docs/dream-cycle/LEDGER.md`'s 10th column
schema) on four things: header presence, column count, `verdict ∈
{ACCEPT,REJECT,INCONCLUSIVE}`, `evaluated ∈ {yes,no,blocked}`, and a real
calendar date. It performs **zero structural validation on the Witness
column** — the one column this routine's own binding discipline names
explicitly (`witness-every-quantitative-claim`, tonight's compiled prompt;
ADR-0001). Live measurement of the real committed ledger: Witness values at
or after row 38 range from 6–16-char hex prefixes, through full 64-char
`sha256(reportHash||commit)` stamps (`@dream-machine/witness`'s own `HEX64`
format), to "corrected" hash-pairs with a trailing parenthetical note (issue
#112's pattern: an originally-published witness was found wrong and the row
was amended to show old / new side by side) — with no shape in common and no
check that any of it is even plausible, let alone reproducible by `witness
verify-report`. `ledger verify` would pass a row whose Witness cell is empty,
"TBD", or copy-pasted prose.

## What's new
The last `ledger-signals` report (2026-10-11, PR #167) fixed
`duplicateDirections`' row/night conflation; `witness,verify`-adjacent work
since then (PR #189, open draft) added a *document*-level governance test —
no committed report may have more than one ambiguous `## Witness` heading —
but that is orthogonal to the **LEDGER.md column itself**. Searched
`docs/dream-cycle/*.md` and the ledger-signals report history for any prior
mention of validating the Witness *column's* shape in `verifyLedger`: none
found. This is the first finding on that gap.

## Competitors (evidence grade)
- **LEDGER: Auditable Agent Memory Under Change**, arXiv 2611.20927, Nov 2026
  (A, arXiv preprint, <12mo): explicit deterministic rules — not the model —
  decide which fact is current and what gets deleted; on a synthetic coding
  workload it leaked a forbidden value in 16/512 probes vs 249/512 for full
  replay. Directly analogous to this repo's own "deterministic library code,
  not LLM re-derivation" design for `learningSignals()` — but even that paper's
  rule-based gate assumes the recorded fields are shape-checked; ours is not.
- **SLSA v1.2** (slsa.dev, A, official spec): provenance attestations are
  schema-described but the spec text, not the schema, is canonical, and
  `slsa-verifier` cryptographically checks the *signature*, not merely
  field shape — a stronger bar than this repo's free-text Witness column,
  which carries no signature and (until now) no shape check either.
- **in-toto link attestation** (github.com/in-toto/attestation, A, official
  repo): verification requires the layout be signed by the project owner and
  each step's link metadata be signed by the correct functionary — authority
  binds to the record. This repo's Witness column has no authority binding at
  all beyond "a string a prior night typed in."
- **Sigstore Rekor v2 / CVE-2026-22703** (A, official advisory, Jan 2026,
  <12mo): the CVE was a verifier accepting a syntactically valid Rekor entry
  that didn't actually match the artifact — i.e. shape-valid but
  content-wrong. Relevant caution for this finding's own candidate: a shape
  check alone (what's proposed here) catches malformed/empty/prose Witness
  values, but — like pre-patch Cosign — does **not** by itself prove the
  value matches the cited report; cross-checking against `witness
  verify-report` is named below as the deliberately-deferred next step, not
  claimed as solved tonight.
- **NIST SP 800-92 / AU-3 "Content of Audit Records"** (A, official guidance):
  names required-field presence and format conformance as baseline audit-log
  controls, validated at ingestion. This repo's `verifyLedger` already does
  that for 4 of 10 columns; Witness is the clearest remaining gap against
  this exact control.
- **cogmem** (C, unreviewed OSS README): signs each memory as a W3C Verifiable
  Credential in a hash-chained append-only log — heavier machinery than this
  repo needs for a 10-column markdown ledger; cited for contrast, not adopted.

## Candidates (scored fit/novelty/testability/measurability/
production-value/reviewability, 1–5)
1. **Witness-column shape allowlist inside `verifyLedger`** (internal defect,
   informed by NIST AU-3 field-conformance + Rekor entry-type-matching
   framing) — 5/4/5/5/4/5 = 28. **Selected.**
2. Cross-check hex-64 Witness values against `witness verify-report` for the
   row's conventionally-named report file (Sigstore/CVE-2026-22703-style
   content binding, not just shape) — 4/4/3/4/4/3 = 22. Real naming
   inconsistency across history (portfolio nights use `Dream X; Ruflo Y; …`,
   not a single report path) makes "report file for this row" ambiguous
   enough to need its own research night; named as next step, not attempted.
3. Hash-chain each row's Witness into the previous row's (Merkle/CT-style
   tamper evidence, arXiv 2605.00065) — 3/3/2/3/3/2 = 16. Changes what the
   Witness column *means* for every historical row; far beyond one
   conceptual change, lower reviewability, risks the ledger-schema invariant
   this routine treats as structural. Rejected for scope.
4. in-toto-style separate signed attestation record per row, replacing the
   free-text column — 2/3/2/2/2/1 = 12. Architecturally heavier than a
   10-column markdown ledger needs; rejected for scope and reviewability.
5. Require all 10 columns non-placeholder/non-empty (broad AU-3 reading) —
   3/2/4/3/3/4 = 19. Narrower and less novel than #1 — the other 9 columns
   already have column-count + 3 field-specific checks; Witness is the one
   with *zero*, which is what makes #1 the sharper, more defensible target.

Candidates 3 and 4 import an external technique (Merkle/CT hash-chaining;
in-toto's signed-attestation architecture) rather than fix an internal
defect, satisfying the "≥2 external-import" floor; both lost to #1 on
scope/reviewability, consistent with this repo's own one-conceptual-change
convention (`<300 lines`, see every merged PR on this surface since #89).

## Frozen hypothesis
Given the real committed `docs/dream-cycle/LEDGER.md` and `verifyLedger`'s
existing `sinceRow`-gated checks (header, column count, verdict, evaluated,
calendar date), when a new check requires each row's Witness column, **for
rows at or after the enforced `sinceRow` boundary only**, to match one of:
(a) a 64-hex-char `sha256` stamp (`@dream-machine/witness`'s own `HEX64`
shape), (b) a 6–16-char hex prefix of such a stamp, (c) the literal `LOCAL`
(no gist capability that night), or (d) two such values joined by ` / `
optionally followed by a parenthetical correction note (the issue #112
amended-witness pattern) — then `ledger verify` should newly reject a row
whose Witness cell is empty, placeholder prose, or otherwise shapeless,
subject to: **zero false positives against every row currently at/after the
live `sinceRow=38` boundary** (measured below), and no already-merged legacy
row before that boundary is touched or re-validated.

## Benchmark / evaluation (measurement only — no candidate built tonight)
- Evaluator for a future IMPLEMENT night: `npm test` (same as every prior
  `ledger-signals` candidate).
- Corpus: the real committed `docs/dream-cycle/LEDGER.md`, read live via
  `@dream-machine/ledger`'s own `parseLedger` (not synthetic), same build used
  for tonight's `npm run build`.
- **Live measurement (not a candidate — a false-positive scan against the
  frozen hypothesis's own criterion):** of the 21 rows at/after row 38
  tonight, a `HEX64 | 6–16-hex | "LOCAL"` check alone passes 19 and fails 2
  (row 40, 2026-09-10; row 42, 2026-09-15 — both the issue #112 "corrected
  pair" pattern). Adding allowed-shape (d) above (the `A / B (note)` pattern)
  brings it to **21/21, 0 false positives**, confirming the hypothesis's own
  non-trivial clause (shape (d) is load-bearing, not decorative — without it
  the very rows that document an integrity *correction* would be the ones a
  naive version flags).
- No candidate diff, Darwin run, or evaluator run attempted tonight
  (`MODE=RESEARCH-ONLY`, STEPS 5–14 skipped per STEP 1.5). `evaluated=no`.

## Darwin
`DARWIN=not-applicable` — RESEARCH-ONLY mode skips candidate/evaluation
steps entirely; nothing for Darwin to operate on.

## Evidence
OBSERVATION (read `verifyLedger`'s 4 existing field checks; Witness absent) →
OBSERVATION (live scan of real `docs/dream-cycle/LEDGER.md`, rows 38+: 6
distinct shapes, 2 raw false positives against the naive 3-shape check) →
INFERENCE (the 2 false positives are both issue #112 corrected-witness rows,
not noise) → HYPOTHESIS (frozen above, 4-shape allowlist, `sinceRow`-gated) →
MEASUREMENT (21/21 pass with shape (d) added) → DECISION (candidate selected,
scoped for a future IMPLEMENT night; not built tonight — `evaluated=no`,
enters the implementation backlog per STEP 1.5 RESEARCH-ONLY mode).

## Reward-Hack Check
Not applicable in the strict PR sense (no candidate diff exists to game
tonight). Pre-emptive check on the measurement above instead: the
false-positive scan was run against the *real* committed ledger, not a
synthetic fixture, and the two flagged rows were individually inspected
(not just counted) to confirm they're the documented correction pattern
rather than actual corruption. No gold data, threshold, or evaluator file
exists yet for this finding to touch.

## Security Review
No prompt-injection, credential, or network surface — `verifyLedger` is pure
in-memory string/regex validation over an already-trusted, repo-committed
file. The proposed allowlist regexes are fixed-length/bounded-alternation
(`{64}`, `{6,16}`, literal, or a bounded `A / B (note)` join) — no
unbounded-repetition ReDoS surface. No change to `sinceRow`/
`legacyPrefixDigest` semantics (the fail-closed digest-mismatch behavior is
untouched; the new check is additive at the same enforcement boundary).

## Scan findings — witness
`@dream-machine/witness`'s own `Witness` type (`index.ts`) is strict (`HEX64`
regex on `stamp`/`verify`), but nothing connects that strictness back to the
ledger row that *cites* a witness — the gap is entirely on the ledger side,
not the witness package.

## Scan findings — verify
`verifyLedger`'s `sinceRow`/`legacyPrefixDigest` fail-closed design (PR #114,
#passed again every CONSOLIDATE night since) is sound and the model the new
check should reuse unchanged — enforce only at/after `sinceRow`, never touch
rows before it. No defect found in the verify mechanism itself; the gap is
what it fails to check, not how it enforces what it does check.

## Witness
```
report_sha256 : 5a4d0cfcf2bb3e438959f89ee485058aa46ae987609c4ec36203b861d2c3cb7a
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : f54680711e44b8e65a984c7cb3e90caed552d6cda2ebed6ef7fc62964883a48d
```
Reproduce: `dream-machine witness verify-report docs/dream-cycle/2026-12-11-ledger-signals-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16`

## Recommendation
1. **Next concrete step (implementation):** add the 4-shape Witness allowlist
   to `verifyLedger`, gated at the same `sinceRow` boundary CI already uses;
   ship with the measurement above as its non-tautology evidence (the 2
   corrected-pair rows must still pass).
2. **Next concrete step (research):** resolve the report-file-naming
   ambiguity for portfolio/multi-repo nights (candidate #2 above) so a future
   night can cross-check Witness *content*, not just shape, against `witness
   verify-report` — the CVE-2026-22703 lesson (shape-valid ≠ content-valid)
   applies directly once shape-checking ships.
3. **Next concrete step (process):** when this finding is picked up by a
   future IMPLEMENT night, re-run the false-positive scan against whatever
   the ledger's row count has grown to by then — it is cheap (one script, no
   build) and directly falsifies the hypothesis's own "0 false positives"
   clause before any test is written.

## Sources
- SLSA v1.2 Specification — https://slsa.dev/spec/v1.2/onepage
- in-toto attestation, link predicate — https://github.com/in-toto/attestation/blob/main/spec/predicates/link.md
- in-toto CNCF security self-assessment — https://tag-security.cncf.io/community/assessments/projects/in-toto/self-assessment/
- "Lightweight Tamper-Evident Log Integrity Verification for IoT Edge Environments: A Merkle Tree Pipeline with Adaptive Chunking", arXiv 2605.00065 (2026) — https://arxiv.org/pdf/2605.00065
- Pangea, "About Tamperproofing" (JCS canonicalization before hashing) — https://pangea.cloud/docs/audit/about-tamperproofing
- GitLab Advisory Database, CVE-2026-22703 (Cosign/Rekor verification flaw, Jan 2026) — https://advisories.gitlab.com/golang/github.com/sigstore/cosign/v2/CVE-2026-22703/
- NVIDIA AICR, "Rekor v2 Signing" (entry-type/shard matching) — https://docs.nvidia.com/aicr/contributor-guide/rekor-v-2-signing
- "LEDGER: Auditable Agent Memory Under Change", arXiv 2611.20927 (Nov 2026) — https://arxiv.org/pdf/2611.20927
- "PROJECTMEM: A Local-First, Event-Sourced Memory and Judgment Layer for AI Coding Agents", arXiv 2606.12329 (Jun 2026) — https://www.alphaxiv.org/abs/2606.12329
- cogmem (OSS, hash-chained + Verifiable-Credential-signed agent memory) — https://pypi.org/project/cogmem/
- NIST SP 800-92, Guide to Computer Security Log Management — https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf
- UpGuard, NIST SP 800-53 AU-3 "Content of Audit Records" — https://www.upguard.com/compliance/nist-sp-800-53/au/au-3.md
