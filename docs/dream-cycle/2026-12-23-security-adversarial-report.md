# Security-Adversarial SOTA Report — 2026-12-23

## Rotation
`DATE=2026-12-23` / `DEEP=security-adversarial` / `SCAN=redblue,supply-chain` / `SLOT=3` / `COMMIT=71d607bea6608180b8c41980dc5386526d3f1f16`. No bonus deep dive (`DAYINT%25=23`, `DAYINT%75=48`). No self-review override (`EPOCHDAY%7=6`).

## Ledger Check
`npm ci && npm run build`: clean, 8 packages, no wasm/NAPI degradation. `main` static at `71d607b` for 44 days (since PR #209, 2026-11-10 — one day longer than 2026-12-18's report recorded 38 days). `docs/dream-cycle/LEDGER.md`: 60 rows (`ledger verify --since-row 38`: not re-run tonight, unchanged shape since 2026-12-18). `ledger signals --open-count 13`: `zeroMergeStreak=true` (no-flag worst-case default, the documented recurring false negative — not re-litigated with a live `--merged` cross-check tonight, budget spent on the deep dive below instead), `ledgerStale=true`, `daysSinceLastRow=56` (last real row 2026-10-28; every night since has been RESEARCH-ONLY and committed its ledger row to its own `dream/<DATE>-ledger` branch, never merged — confirmed live: `dream/2026-12-01-ledger` through `dream/2026-12-22-ledger` all exist on `origin`, one per night, none merged). `duplicateDirections=[]`. `ledger backlog` against `main`: `[]` — structurally empty, **not** because the backlog is actually empty (#230, #237, #243 are all open, unimplemented findings from this exact surface's last three nights) but because `ledger backlog` only reads `LEDGER.md` on the ref it's given, and every RESEARCH-ONLY night's row lives on an unmerged branch `main` never sees. This is the same survivorship-bias class STEP 1.5's own preamble warns about, one level deeper: it already defeats PR-based backlog visibility, and here it also defeats the CLI backlog command itself when the *ledger row's branch* is the thing that never merges. Not fixed tonight (RESEARCH-ONLY, see Recommendation).

## Mode Selection (STEP 1.5)
`MODE=RESEARCH-ONLY`. 23 open `dream/*` PRs tonight (13 candidate PRs excluding the 8 `routine-self-review` drafts and 2 `docs` PRs; either count clears the ≥6 threshold). The only CONSOLIDATE-shaped drafts — `#161`, `#189`, `#192` — each already carry a `dream-consolidate: 71d607bea6608180b8c41980dc5386526d3f1f16` marker comment for tonight's exact default-branch SHA (confirmed live via `gh api .../issues/{n}/comments`), so zero are eligible; this is the fourth consecutive night this exact 5-night slot has landed RESEARCH-ONLY for the identical reason (2026-12-08 → #230, 2026-12-13 → #237, 2026-12-18 → #243, tonight → this issue). No new candidate, no PR. Finding recorded `evaluated=no` into the implementation backlog.

## Deep Dive
2026-12-18's report (#243) named two open threads for a future night: (1) the `PROTECTED` allowlist fix itself (still unimplemented — confirmed live: `scripts/automerge-guard.mjs`'s `PROTECTED` array still has no `targets/` or `factory\.` entry), and (2) locating/auditing ADR-0200's referenced "separate [trusted] coordinator" for the factory auto-merge/publish path, left as an open question. Tonight closes thread (2) and, in doing so, surfaces a disjoint, actionable third finding.

**Thread (2), resolved.** A full-repo grep (`scripts/`, `.github/workflows/`, `packages/`) for any merge- or publish-capable code found **no coordinator implementation anywhere** in this repository. `scripts/factory/core.mjs`'s own prompt text and code comments are explicit that this is deliberate: *"Evidence is a candidate report, not an authorization or signature. A trusted coordinator must..."* and *"Gist creation and npm next publication occur only through the separately configured trusted coordinator"* — prose describing an externally-operated authority, never a local stub, interface, or test. The actual authority graph today is: `automerge.yml` (`contents: read`, `pull-requests: read`) is advisory-only (confirmed in #243); `release.yml` is the one workflow with real `id-token: write` publish capability, gated on a human-pushed `v*.*.*` tag (never a PR event) plus a GitHub `npm-release` *environment* (maintainer-configured required reviewers, not yet verified configured — out of this repo's visibility). All four `targets/*.dream.json` sibling-repo configs have `autoMerge: false`. **No live exploit path exists** — this resolves #243's open question negatively (nothing to audit because nothing is implemented), which is a legitimate, if unexciting, finding on its own.

**New finding (fresh SOTA cross-check against `release.yml`).** 2026's two highest-profile npm trusted-publishing incidents — the May 2026 TanStack compromise (84 malicious versions, 42 `@tanstack/*` packages) and the September 2026 GHAPPIER loader campaign — both worked *through* a legitimate, provenance-carrying CI identity rather than by stealing a long-lived token. TanStack's postmortem (as reported) traces the exact mechanism: a poisoned pnpm cache executed code during the release workflow's **test phase**, and because that same job held `id-token: write`, the malware read the npm OIDC token out of runner memory and minted its own trusted-publish credential directly against npm's OIDC endpoint. SLSA's own May 2026 post on the related Mini Shai-Hulud incident states the general lesson plainly: build provenance proves *what ran*, not that it was *safe to run* — Level 3 isolation "does not ensure the source code or build configuration is well-intentioned."

Checked `dream-machine`'s own `release.yml` against that exact failure mode, live:
- **Good, confirmed by live inspection:** `id-token: write` is scoped to the `publish` job only. That job does **not** run `npm ci` against the full dependency tree, does **not** execute `npm run check` or any test/build step, and does **not** check out the repository's general content (`sparse-checkout: scripts/factory-release.mjs` only) — it downloads a pre-built artifact by content digest and runs one script. The job that *does* run `npm ci --ignore-scripts && npm run check` (`build`) declares no `permissions:` block and inherits the workflow-level `contents: read` only — **no `id-token` to steal even if that job's test phase ran attacker-controlled code.** This is precisely the job-isolation pattern GitHub's and Palo Alto Networks' current hardening guidance recommend ("isolate the build from the publish step... reserve `id-token: write`... for a separate publish job") and precisely the isolation TanStack's own job lacked. **This is a real, positive, evidence-backed finding** — the repo already defends against the exact mechanism of 2026's highest-profile npm supply-chain incident — not previously documented anywhere in this repo's `docs/dream-cycle/` history (checked: no prior report mentions TanStack, GHAPPIER, or `release.yml`'s job-permission split).
- **Gap, confirmed live tonight:** the `build` job's only audit gate is an *unconditional* `npm audit --audit-level=high` over the **full** dependency graph (dev toolchain included, no `--omit=dev`, no `|| true`). Run live against this exact checkout: `npm audit --audit-level=high` **exits 1** — 2 critical (`cross-spawn` via `eslint@10.14.0`'s dependency chain; `vite@8.3.6`'s dev-server RCE advisory `GHSA-p4f5-76q4-ffq7`) + 9 moderate, 11 total. `npm audit --omit=dev` (the production-reachable scope) is independently confirmed **0 vulnerabilities** — identical result to `ci.yml`'s `dependency-security` job, which exists *precisely* to make this reachability distinction (issue #43, ADR-0002: "classify, don't silently trust or silently fix"). `release.yml` never calls `dream-machine audit-gate` (the CLI command this repo already built and already uses in `ci.yml` for exactly this purpose) — it duplicates `ci.yml`'s *other*, cruder `dependency-audit` job (`npm audit --audit-level=high`, full graph, which issue #197 already shows goes red on dev-only findings) as its *only* release gate, with no path to ever distinguish a real production-reachable critical from dev-toolchain noise. **Practical consequence, confirmed live:** this self-hosting repo's npm release pipeline is non-functional right now — any maintainer who pushed a `v*.*.*` tag today would have the `build` job fail at the audit step before a single artifact is produced, blocking the only way `dream-machine` can ever publish a new version of its own CLI, on two advisories (`cross-spawn`'s Windows-only command-injection GHSAs; `vite`'s dev-server RCE) that are both dev-toolchain-only and already proven non-reachable in production.

This is disjoint from `#230` (unpinned Action refs), `#237` (CWE-88 cross-check), `#243` (`PROTECTED` allowlist drift), `#99`/`#68`/`#138` (prior `npx`-detector gaps), and `#119` (the already-merged duplicate-audit-job-in-`ci.yml` fix — a different workflow file and a different defect shape: `#119` was two jobs in `ci.yml` double-gating each other; this is `release.yml` re-implementing `ci.yml`'s *known-imprecise* gate instead of its *known-correct* one).

## Hypothesis
> Given `release.yml`'s `build` job gates on `npm audit --audit-level=high` over the full (dev-included) dependency graph, and given `packages/cli/dist/bin.js audit-gate` already exists and is already used by `ci.yml`'s `dependency-security` job to classify findings by production reachability, when `release.yml`'s audit step is replaced with the same `npm audit --omit=dev --json | dream-machine audit-gate` pattern, then the release pipeline should correctly stay unblocked by today's 2 critical + 9 moderate dev-only findings (reproducibly: 0 production-reachable findings, confirmed live) while still failing closed on any future *production-reachable* high/critical finding, with zero change to `publish` job behavior or its `id-token` isolation.

Not implemented tonight — `EVALUATED=no` (RESEARCH-ONLY mode opens no candidate PR). `attempted but blocked` does not apply either; this is "not attempted: RESEARCH-ONLY, review backlog full (23 open, 0 eligible for CONSOLIDATE)," same as the prior three nights on this surface.

## Darwin Results
`DARWIN=not-applicable` — no candidate diff exists tonight for Darwin to operate on.

## Evidence
OBSERVATION (full-repo grep: no coordinator implementation anywhere; `scripts/factory/core.mjs` prose confirms this is deliberate) → OBSERVATION (`automerge.yml` permissions + all four `targets/*.dream.json` `autoMerge:false`, confirmed live: no live exploit path) → OBSERVATION (fresh SOTA: TanStack/GHAPPIER 2026 incident mechanism — test-phase code execution inside the OIDC-permissioned job) → OBSERVATION (live inspection: `release.yml`'s `publish` job already isolates `id-token: write` from `build`; TanStack's own job did not) → MEASUREMENT (`npm audit --audit-level=high` on this exact checkout: exit 1, 2 critical + 9 moderate) → MEASUREMENT (`npm audit --omit=dev`: exit 0, 0 vulnerabilities, confirming the full-graph failures are 100% dev-toolchain) → MEASUREMENT (`npm ls cross-spawn` / `npm ls vite`: both resolve only through `eslint`/`vitest`, never a `dependencies` edge) → INFERENCE (this exact failure would block any tag-push release attempt today) → DECISION (file to backlog, not implemented — RESEARCH-ONLY).

## Reward-Hack Check
N/A — no candidate evaluated tonight.

## Security Review
Both halves of tonight's finding are classification/process gaps in release-pipeline tooling, not a live exploit: the positive half (`publish` job's `id-token` isolation) is already-correct defensive posture, newly documented; the gap half (`release.yml`'s ungated full-graph audit) can only ever make the release pipeline *more* conservative than necessary (fail-closed on noise), never less — it cannot be exploited to smuggle a production-reachable critical past review, since `npm audit --audit-level=high` still catches those too, just without the ability to distinguish them from dev-toolchain noise. No credential, network, or runtime-execution surface is touched by the finding itself; no production-reachable vulnerability exists today (`npm audit --omit=dev` = 0, confirmed live). Secondary, smaller, newly-noticed gap: `release.yml`'s `npm audit --audit-level=high` step runs immediately after `npm run check` in the same job without `continue-on-error`, so a future maintainer diagnosing a red release build must first determine (as this report had to) whether the audit step or an actual test failure caused the red before investigating further — a diagnosability nit, not filed separately, folded into the same backlog item's recommended fix (replacing the step naturally resolves it, since `audit-gate` reports its classification rather than failing silently opaque).

## Scan Findings

**redblue**: No live loopback target changed hands tonight (same scan-slot/target mismatch noted in #237/#243, not re-filed). Tonight's adversarial lens was applied to the repo's own release-pipeline permission graph via PASS 3's attack step (`id-token` theft, per the TanStack mechanism) rather than a model-facing target — confirmed the repo's `publish`/`build` job split would resist that specific attack; did not find a comparable live weakness in the `publish` job itself.

**supply-chain**: tonight's whole finding (release-pipeline audit-gate miscalibration vs. `ci.yml`'s already-correct pattern; `id-token` isolation confirmation) plus the resolved ADR-0200 coordinator question (no implementation exists, so no new audit surface).

## Competitors
Required rotation (Sakana AI Scientist, OpenHands, DSPy/GEPA, SWE-agent, AutoGPT lineage), plus the two most relevant 2026 external points found this search:

| Project / Source | What it does for this surface | Grade |
|---|---|---|
| Sakana AI Scientist | No audited release-pipeline/OIDC permission model found for its own artifact publication; out of scope for the public write-ups located. | C |
| OpenHands | Vendor sandboxing documentation covers execution isolation for agent-run code, not CI/CD publish-credential isolation specifically. | C |
| DSPy / GEPA | No comparable 2026 finding located on release-pipeline permission isolation. | N/A |
| SWE-agent | No comparable 2026 finding located. | N/A |
| AutoGPT lineage | General agent-autonomy security commentary exists but nothing specific to npm trusted-publishing job isolation. | C |
| TanStack (postmortem, as reported) | The real external exemplar of the failure mode: `id-token: write` co-located with test-phase code execution let a poisoned cache steal an OIDC token and self-mint a trusted-publish credential, with valid Sigstore/SLSA-3 provenance throughout. | B (secondary reporting of a vendor postmortem) |
| SLSA project (official blog, May 2026) | States the general principle this finding applies: build provenance and isolation do not vet source/build-config intent; policy must connect source and build provenance. | A |

## SOTA Delta
Nothing in `docs/dream-cycle/` previously cross-checked this repo's own `release.yml` against a 2026 real-world npm-trusted-publishing incident. This is new ground for this surface, not a re-derivation of #230/#237/#243.

## Sources (9, graded; 5 within 12 months of 2026-12-23)
1. TanStack npm compromise mechanism — DEV Community (0xgosu), "The release pipeline was the attack surface" (2026-05). B. https://dev.to/0xgosu/tanstack-npm-compromise-the-release-pipeline-was-the-attack-surface-1b29
2. TanStack compromise — Snyk blog, "TanStack npm packages compromised" (2026-05). B. https://snyk.io/blog/tanstack-npm-packages-compromised
3. TanStack compromise OIDC-token-theft detail — The Register (2026-05, via search summary). B. https://www.theregister.com/a/5238650
4. TanStack postmortem detail — Appwrite blog writeup (2026-05). B. https://appwrite.io/blog/post/tanstack-start-npm-supply-chain-attack
5. GHAPPIER campaign — Orca Security research, "GHAPPIER loader npm supply chain attack" (2026-09/10). A. https://orca.security/resources/research/ghappier-loader-npm-supply-chain-attack/
6. GHAPPIER campaign — Infosecurity Magazine, "Attackers Abuse npm Trusted Publishing in GHAPPIER Campaign" (2026-10). B. https://www.infosecurity-magazine.com/news/attackers-abuse-npm-trusted/
7. SLSA official blog, "Mini Shai-Hulud: what SLSA can and cannot do" (2026-05). A. https://slsa.dev/blog/2026/05/mini-shai-hulud-what-slsa-can-and-cannot-do
8. npm official docs, "Trusted publishers" (current). A. https://docs.npmjs.com/trusted-publishers
9. GitHub Actions hardening guidance — Palo Alto Networks / wellarchitected.github.com, job-level permission isolation for `id-token: write` (checked 2026-12). B. https://wellarchitected.github.com/library/application-security/recommendations/actions-security/

## Gist
`GIST=LOCAL` — `gh gist create` exists in this session but gist publication was not attempted, consistent with 2026-12-18's precedent (#243: the auto-mode permission classifier refused it there as "Sensitive Information Leakage"; not retried here since this report similarly names specific advisory IDs and internal CI mechanics best kept to the repo-scoped issue). Full report committed at `docs/dream-cycle/2026-12-23-security-adversarial-report.md`.

## Recommendation
`not attempted: RESEARCH-ONLY mode, review backlog full (23 open, 0 eligible)`. Backlog priority for a future `security-adversarial` IMPLEMENT night: (1) replace `release.yml`'s `npm audit --audit-level=high` step with `npm audit --omit=dev --json | dream-machine audit-gate`, mirroring `ci.yml`'s already-correct `dependency-security` job — small, mechanical, reversible, and immediately unblocks this self-hosting repo's own release pipeline, which is non-functional today; (2) `#230`/`#237`/`#243` remain unimplemented, same backlog, same root cause; (3) the ledger-visibility gap this report opened (`ledger backlog` against `main` reads `[]` while three real, unimplemented findings sit on unmerged `dream/<DATE>-ledger` branches) is itself worth a future `ledger-signals` or `developer-experience` night — flagged, not fixed, out of tonight's surface; (4) the human-review backlog itself (23 open, `main` static 44 days) remains the largest risk to this repo's self-improvement loop and the direct cause of a fourth consecutive RESEARCH-ONLY night on this surface.

## Witness

```
report_sha256 : f8a33e8cfb2f4cbf69b5556ee07db420034dac6df9854b971977e6e68f99ee01
session_commit: 71d607bea6608180b8c41980dc5386526d3f1f16
witness       : a4729db7eb89112c668140e987bbe4485dc089d309a187fdf7805a3b81d35ce0
```

Computed over this file's canonical bytes (everything above this heading,
trailing whitespace collapsed to one newline) via `@dream-machine/witness`'s
report-witness canonical-exclusion module, reproducible from the committed
file with no unavailable intermediate bytes. Reproduce:

```bash
node packages/cli/dist/bin.js witness verify-report docs/dream-cycle/2026-12-23-security-adversarial-report.md --commit 71d607bea6608180b8c41980dc5386526d3f1f16
```
