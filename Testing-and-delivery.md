# Testing and delivery

## Automated verification

| Area | Checks | Evidence |
| --- | --- | --- |
| Backend quality | Ruff lint/format, export consistency, isolated tests and coverage | Test logs and coverage XML |
| PostgreSQL integration | Full tests against a disposable PostgreSQL database | Database-backed test results |
| Container startup | Image build, migration/startup, HTTP smoke, schema rollback/reapply | Runtime and migration evidence |
| Frontend quality | Prettier, ESLint, TypeScript, OpenAPI drift, Vitest coverage | Type/contract checks and LCOV |
| Frontend browser | Production build, Playwright desktop/mobile, axe accessibility and fault scenarios | Reports, traces, screenshots, standalone build |
| Dependency auditing | Python and npm audits on changes and a schedule | Audit reports |

The verified baseline through PR #23 includes **79 backend tests, four frontend unit tests and six browser tests**. Backend coverage has an 85% minimum. Current frontend unit coverage includes libraries and selected components, not the whole UI; browser tests exercise rendering and API integration. Counts alone do not establish production readiness.

## PR coverage comparisons

The `PR coverage comparison` workflow tests the exact pull-request head and its Git merge base with each revision's locked dependencies, then compares compatible backend/frontend totals and coverage of changed measured executable lines. Missing or incompatible baselines are reported as unavailable without inferring a pass, and failed head tests fail the job. Comparison summaries and reports are retained for 14 days as supporting evidence alongside existing thresholds. See [coverage comparisons](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/coverage-comparison.md).

Regression gates build on the comparison: line and branch coverage may decline by at most 0.5 percentage points against a compatible baseline, and changed measured executable lines require 90% coverage. Ratios use exact arithmetic before display rounding. An unavailable baseline skips only the total comparison; the changed-line gate still applies. See [coverage regression policy](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/coverage.md#regression-policy).

```mermaid
flowchart TD
    P[Pull request] --> B[Backend quality, PostgreSQL and container checks]
    P --> F[Frontend lint, types, contract and unit tests]
    F --> E[Production build and browser tests]
    P --> A[Dependency audits]
    B --> R[Review exact passing commit]
    E --> R
    A --> R
    P --> C[External Codex review]
    C --> G{Latest commit clean and all threads resolved?}
    G -->|No| X[Fix findings and request review again]
    X --> C
    G -->|Yes| R
    R --> T[Verify issue acceptance criteria]
    T --> M[Squash merge]
```

## Delivery board

[VINDOR engineering delivery](https://github.com/users/youneshenniwrites/projects/1) is linked to the repository. The repository's [delivery workflow](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/delivery.md) defines ticket scope, board transitions, PR linkage and completion evidence. The board owns live status; this Wiki explains the system. Scheduled dependency review is not configured.

## PR workflow

Use the actual GitHub issue number as the project key: **VIN-158 means ISSUE #158**, not PR #158. Keep PR numbers explicit, for example **PR #163 implements VIN-158**. Do not invent a separate numbering system.

PR titles use `[VIN-N] [type] Description`, for example `[VIN-158] [fix] Preserve anonymous visitor rate limits`. Types: `feat`, `fix`, `docs`, `test`, `ci`, `chore`, `refactor`, `perf`. Dependabot retains its upstream-title exception. Open with **Issue:** linking the issue key and title, followed by `Closes #N` or `Refs #N`, then a separate **Problem:** line. Omit the duplicate Issue section. Then use the [canonical template](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/.github/pull_request_template.md) for acceptance, evidence, review and limitations. Keep GitHub's actual `Closes #158` or `Refs #158` syntax for automation; the VIN alias alone does not close an issue.

New human branch names use `type/vin-N-short-description`, for example
`feat/vin-118-order-drafts` or `fix/vin-89-cart-recovery`. N is the actual issue
number and matches the `[VIN-N]` PR title. Keep progress on the board, not in
branch names. The owner approved this on 21 September; CI enforcement and all
repository guidance are in [PR #179](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/179)
(pending merge). It validates naming from trusted main-branch code in a separate workflow,
including docs-only PRs. After merge, verify its head-bound status before adding
it alongside existing required checks; enforcement remains pending until activation. Verified Dependabot branches are exempt; existing
PR #177 retains its reviewed branch. The delivery board shows issue cards only,
with PR links inside issues; no separate PR or Dependabot cards. Commit and squash subjects remain Conventional Commits, for example `fix(security): isolate customer write limits (VIN-158)`. Do not copy the VIN-first PR title verbatim as the squash subject. Owner assignment and labels remain in the sidebar. Preserve bot authorship and historical records. The owner approved the bracketed issue/type convention on 21 September; repository instructions and templates were merged in [PR #175](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/175).

Repository skills document naming, ownership, backend/frontend work and maintenance. Changes are reviewed before merge; an implementation agent's review is explicitly **self-review**, not independent approval. The owner's accepted external approval is a completed clean Codex review of the latest commit, with findings addressed and all discussions resolved. The [Codex review gate](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/codex-review.md) turns bot evidence into an informational status. Missing or stale evidence stays pending; CI and ticket acceptance remain mandatory. Dependabot proposes updates; it does not receive an automatic merge bypass.

## Build is not deployment

The frontend CI produces an artifact after browser tests pass. Vercel hosts development and production, backed by isolated Neon databases. The first production release was deployed from reviewed main through the CLI. GitHub-driven production CD is merged and verified through PRs #49–50, and automatic development delivery from verified main revisions mirrors that gate (#108, hostname fix #113). PR previews remain #45. The first [successful automatic release](https://github.com/youneshenniwrites/fastapi-next-ecommerce/actions/runs/34262932296) deployed main 88c4ae4. Required-check branch protection is also a separate repository control, not something workflow YAML automatically enforces.

See [CI details](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/ci.md), [contributor guidance](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/CONTRIBUTING.md), [security policy](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/SECURITY.md), and [live Actions runs](https://github.com/youneshenniwrites/fastapi-next-ecommerce/actions).

## Review progress

The informational PR status named **Codex review** shows a pending indicator and reason while waiting for a review, fixes or clean confirmation. It becomes successful only after its evidence checks pass, but is not sufficient authorization to merge. This is a status indicator, not a percentage estimate. Comment events and a scheduled refresh update it; GitHub may delay scheduled runs. A clean review does not prove a project is production-ready. The shipping agent verifies the task, CI and the reviewed commit before merging without bypassing protection.

Review activity resumed on 19 September 2026. Retire the date-bound outage instruction: normal review evidence remains required. The later owner-authorized bounded-review policy is recorded in the repository; the narrow pure-sync carry-forward procedure merged in PR #162 (`aceea1d`). It is a manual, evidence-backed exception, not automated enforcement: both original reviews, exact-diff/merge-tree proof, interaction assessment and current-head CI remain required. A completed result after merge does not prove pre-merge approval. See the [review gate](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/codex-review.md).

## Deferred enforcement

The owner merged #37 and authorized completing #35 with remaining enforcement work deferred to [#38](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/38) in Backlog. A new PR can inherit an old status attached to the same SHA. The status therefore remains informational; safe PR-specific enforcement, protection coverage and recovery verification are not yet delivered. Existing CI and conversation protections remain, with no human approval count. This delivery-specific exception is not a blanket waiver of external review for future PRs.

## Verified production sequence

```mermaid
flowchart LR
    M[Merge reviewed PR to main] --> C[All main CI succeeds]
    C --> G[Verify exact revision and previous deployment]
    G --> D[Forward migrations]
    D --> A[Deploy API and check database reads]
    A --> F[Deploy storefront]
    F --> S[Catalog and session-boundary smoke checks]
    S --> P[Successful GitHub production deployment]
```

Production runs are serialized. Missing, failed, running or stale CI prevents release; already deployed revisions are skipped. Each Vercel invocation explicitly selects its component project and organization. The GitHub production environment and run summary expose the live URL. Failed releases do not automatically downgrade the database. See the [environment runbook](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/deploy/environments/README.md) for secrets, token renewal, rollback and free-tier limitations.


### Dependency automation rollout (VIN-172)

The September 21 policy shipped in PR #173 and was proved by the protected
merge of PR #168. That policy allowed eligible patch/minor updates without a
per-PR Codex review. The initial queue PRs #165–#171 was completed.

**Current policy:** [PR #214](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/214)
introduced event-driven continuation, offline Python export repair and serial
protected merges. [PR #217](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/217)
then switched verified Dependabot PRs to CodeRabbit as their sole external reviewer.
Automation requires a formal `APPROVED` review for the current revision, no unresolved
findings and passing applicable CI before approval and protected merge. Human-authored
PRs retain the existing Codex review policy.

[PR #218](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/218)
adds bounded retries after trusted CodeRabbit rate-limit responses: at most two
retries per revision, respecting the reported reset and a safety margin. This
merged on 29 September. Exhausted retries and genuine failures remain blocked;
they never count as approval.

The repository credential expires 28 October 2026 and needs renewal before expiry.
No scheduled chat wakeup or paid API is configured.

[VIN-172](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/172)
is reopened for live verification. Live proof of the replacement workflow is still pending;
local tests and the earlier PR #168 do not prove it. Keep bot PRs out of the board.
The [versioned policy](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/dependabot.md)
is authoritative. Workflow-file merge permission remains a tracked configuration check on VIN-172; no extra token permission has been granted.

### Issue priorities and milestones

All repository issues carry a priority label and a milestone and belong to the
[delivery project](https://github.com/users/youneshenniwrites/projects/1).
High means core demo or active delivery work; medium means supporting delivery
efficiency/evidence; low means post-demo follow-ups. Dependencies and blocked
status still determine which item can start. Priority is separate from workflow
status, and a milestone is a target outcome, not an invented delivery date.

The [canonical portfolio plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md)
owns sequencing. VIN-147 targets delivery efficiency after the current queue and
VIN-158 closeout. Existing Customer accounts milestones are preserved; priorities
added to closed tickets are retrospective classification. Cancelled VIN-42 remains
closed as not planned and archived in the project, not marked delivered.

The [checkpoint guidance](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/delivery.md#evidence-backed-checkpoints), delivered in PR #201 (VIN-200), defines verification before implementation and stopping at the authorized finish line. Its handoff checker validates evidence fields only; it does not establish review approval, verify external results or install scheduled work.

## Readable telemetry verification

**1 October trace update:** VIN-223 verified one historical joined trace; its frontend release and filtered-description limitations are superseded for new traces by [VIN-230 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/230#issuecomment-5934081107). [PR #231](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/231) merged, main CI passed and development delivery succeeded. A new connected storefront → API → database trace shows readable fixed labels and the same release in both projects; the deployed browser bundle also carries the revision. Privacy and sampling remain unchanged, and old traces stay unchanged. VIN-232 is Done: [VIN-232 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/232#issuecomment-5935362557) confirms GET, HTTP 200 and connected storefront/API/database spans on the merged release. VIN-158’s hosted acceptance is verified: [same-instance proof](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938433495) establishes A429 → independent runner B401 → A429 and subsequent A401 retry on one actual limiter, with verified signed context and release `847092c`. [Cleanup](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938473213) confirms both development flags disabled, both apps redeployed and no diagnostic headers on either failed-login path. The canonical checklist advances to **21/29 (72%)** through merged [documentation closeout PR #245](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/245). VIN-158 is closed and its board card is Done. PR #240’s earlier 20/29 correction remains valid for its historical checkpoint; the identity outcome now has the evidence previously missing. Next: VIN-89 hosted cart recovery, then VIN-126 security headers and VIN-45 safe previews. Counters remain process-local; shared-NAT, reset/eviction and multi-instance limitations remain. VIN-238 stays Backlog for future automation refinement, reusing PR #244’s bounded probe without extra checklist credit. VIN-121 remains Done. The existing “prove or record unproven” cache-speed deadline outcome is recorded in [VIN-146 expiry disposition](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/146#issuecomment-5934521461); no speed improvement is claimed and VIN-146 remains open/Backlog. VIN-237 password visibility is Done in [PR #239](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/239). VIN-223, VIN-230, VIN-232 and VIN-237 add no checklist credit. The [canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md) owns remaining priorities.

## Verified PR acceptance

VIN-158’s verification mechanism in [PR #244](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/244) has completed hosted acceptance and diagnostic cleanup. Its [same-instance runbook](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/deploy/environments/README.md#vin-158-same-instance-verification) uses bounded real workstation/runner ingress, an opaque witness from the actual limiter, atomic server ordering and the actual budget to exclude cross-window false positives. Diagnostics are default-off and development-only. Closeout verified both flags disabled, Ready redeploys and absent diagnostic headers on both direct API and storefront failed-login responses. Keep the reusable hook/tests disabled for future regressions; retain the issue as the evidence/handoff source.

PR acceptance checklists list only outcomes actually verified in that PR. Pending CI/review is disclosed separately, and genuine post-merge verification stays open on the source issue until proven. Never tick unverified work, keep checked placeholders, or hide unfinished scope to imply completion. The versioned creation/ownership skills, PR template and delivery guidance are aligned in [PR #233](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/233); installed local guidance is also updated.

## VIN-232 hosted HTTP metadata — 1 October 2026

[PR #235](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/235) merged as `f4e630721184a8cfbb436cf5dd602971337c8002`; required PR/main CI and [normal development delivery](https://github.com/youneshenniwrites/fastapi-next-ecommerce/actions/runs/36887763871) passed. [Hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/232#issuecomment-5935362557) verifies one joined trace with GET, HTTP 200, matching frontend → backend parent IDs, a database child and matching development/release tags. Historical traces are unchanged; this is a connected sample, not a percentile baseline. VIN-232 is Done and adds no separate portfolio-baseline outcome; the canonical plan owns the current total.

### Deferred owner feedback: trace presentation

Keep future trace naming work small and separate from VIN-232 and the remaining portfolio delivery priorities. Consider clearer directional labels, less redundant table columns and explicit code-owned mappings for useful framework operations after inspecting actual SDK envelopes. Generic fallback labels are deliberate privacy protection. Do not expose arbitrary operation strings merely because they match a regex; do not drop all sub-millisecond spans without evidence that their loss is acceptable. The monitoring runbook already explains bounded labels. No naming implementation or sampling change is authorized by recording this feedback.

### Claude project-wide feedback — checked 1 October 2026

The feedback was reviewed against current code without treating the third-party recommendations as implementation instructions. Preserve the portfolio priority VIN-158 → VIN-89 → VIN-126.

| Feedback | Disposition |
| --- | --- |
| Process-memory limiter | Real per-instance limitation; “does not work” overstates it. VIN-158 owns hosted identity/configuration proof. Shared counters require a separate demonstrated requirement; no automatic Redis/Postgres replacement. |
| Reservation recovery | No periodic sweep exists, but expiry webhooks and customer reconciliation already do. Candidate for a small future ticket: provider-authoritative automated recovery with escalation. It must not release uncertain stock solely because a deadline elapsed. |
| JWT revocation and register enumeration | Real documented/observable tradeoffs. Candidate for scoped security decisions; token versioning needs migration and session semantics, not just a column. |
| Password recovery and refunds | Reuse VIN-127 and VIN-128; do not duplicate or bundle unrelated account deletion/email verification. |
| Placeholder/CORS/health cleanup | Deferred maintenance. Confirm consumers and measured noise before changing behavior; localhost CORS is not wildcard-origin credential exposure. |
| CI/process overhead | Reuse VIN-147 and VIN-84; measure duplication and duration without weakening gates. |
| Missing cancellation, search, images and PostgreSQL concurrency coverage | Overstated: managed unpaid cancellation, storefront search/filter/sort, licensed images and PostgreSQL concurrency CI already exist. No duplicate ticket. |
| Fulfilment, categories, variants and admin product UI | Product expansion outside the current demo finish line. |

This register stores the feedback and its disposition. Candidate items are not active work, completed acceptance, or newly created issues. Refine only the selected next item into an independently testable ticket before implementation.
