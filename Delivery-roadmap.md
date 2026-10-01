# Delivery roadmap

## Monitoring closeout — 30 September 2026

[PR #219](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/219) merged as `79d7923`, after clean Codex review of `c454746` and passing application CI. Browser-session privacy protection, bounded commerce signals and development release attribution are delivered. The privacy prerequisite is complete. At that 30 September closeout, portfolio progress was **18/29 (62%)**; the current count is recorded below.

**1 October trace update:** VIN-223 verified one historical joined trace; its frontend release and filtered-description limitations are superseded for new traces by [VIN-230 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/230#issuecomment-5934081107). [PR #231](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/231) merged, main CI passed and development delivery succeeded. A new connected storefront → API → database trace shows readable fixed labels and the same release in both projects; the deployed browser bundle also carries the revision. Privacy and sampling remain unchanged, and old traces stay unchanged. VIN-232 is Done: [VIN-232 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/232#issuecomment-5935362557) confirms GET, HTTP 200 and connected storefront/API/database spans on the merged release. VIN-158’s hosted acceptance is verified: [same-instance proof](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938433495) establishes A429 → independent runner B401 → A429 and subsequent A401 retry on one actual limiter, with verified signed context and release `847092c`. [Cleanup](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938473213) confirms both development flags disabled, both apps redeployed and no diagnostic headers on either failed-login path. The canonical checklist advances to **21/29 (72%)** through merged [documentation closeout PR #245](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/245). VIN-158 is closed and its board card is Done. PR #240’s earlier 20/29 correction remains valid for its historical checkpoint; the identity outcome now has the evidence previously missing. Next: VIN-89 hosted cart recovery, then VIN-126 security headers and VIN-45 safe previews. Counters remain process-local; shared-NAT, reset/eviction and multi-instance limitations remain. VIN-238 stays Backlog for future automation refinement, reusing PR #244’s bounded probe without extra checklist credit. VIN-121 remains Done. The existing “prove or record unproven” cache-speed deadline outcome is recorded in [VIN-146 expiry disposition](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/146#issuecomment-5934521461); no speed improvement is claimed and VIN-146 remains open/Backlog. VIN-237 password visibility is Done in [PR #239](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/239). VIN-223, VIN-230, VIN-232 and VIN-237 add no checklist credit. The [canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md) owns remaining priorities.


## Completed foundation

- Authentication repairs, secure hashing, active-user checks and admin-only product writes.
- Precise GBP pricing, bounded product validation and database constraints.
- Reproducible Docker/PostgreSQL setup, migrations and safe demo/admin bootstrap.
- VINDOR Next.js catalog and product pages with filtering, responsive design and state handling.
- OpenAPI documentation, generated frontend types and Postman onboarding.
- Complete registration → login → profile → logout journey, desktop/mobile verification and [account onboarding](Customer-accounts) (#27).
- Backend/frontend CI, coverage, integration/browser checks and dependency auditing.
- Contributor/security guidance, development skills, ownership and naming conventions.

- Persistent signed-in cart API with ownership, stock-aware quantities, exact totals and database constraints (#71 / PR #79).
- Signed-in cart storefront: add/update/remove controls, persistence and account isolation with desktop/mobile verification and [customer walkthrough](Cart-storefront) (#72 / PR #80).
- Public-demo abuse throttling: fixed-window 429s on auth/write endpoints with documented limits and headers (#109, eviction follow-up #115).
- Development auto-delivery from verified main revisions, mirroring the production gate (#108, hostname fix #113).
- Application observability: Sentry error/tracing SDKs in the API and storefront with scrubbing and quota guardrails (#121, backend #122, frontend #123); activation requires completed privacy tests, configuration and live verification under VIN-121.
- Typed SQLAlchemy 2.0 models across the API with identical schema (no migration change), plus the framework audit (#132/#133); its refresh-import and infrastructure-provider classifications were corrected during the September 19 audit.

- Owned order drafts and immutable GBP snapshots (VIN-118 / PR #177), followed by atomic placement with stock protection and customer-scoped idempotency (VIN-119 / PR #181).
- Account fixture and cart actionability regression corrections (VIN-89 / PR #187); broader recovery and hosted acceptance remain open.

### Retrospective record

The foundation above was completed before the Kanban board was created. The
board-only card **Delivered foundation — retrospective summary** has been archived;
this section preserves its historical context rather than representing it as an
implementation ticket.

It covered the authentication/catalog foundation, reproducible local setup, VINDOR
storefront, OpenAPI onboarding, full-stack CI and Wiki. The card referenced merged
PRs #1–5, #7–8, #12–20 and #23; consult the
[repository PR history](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pulls?q=is%3Apr+is%3Amerged)
for individual changes. This is a retrospective baseline, not a claim that the
remaining shopping journey is complete.

## Current delivery plan

VIN-120 checkout, confirmation and history merged in [PR #188](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/188), with passing CI and completed Codex/CodeRabbit reviews. VIN-30 hosted sandbox payments, inventory expiry and exactly-once release are implemented in [PR #194](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/194), merged as `0e89efd`. Hosted sandbox acceptance is complete; VIN-30 is Done. The Codex status-indicator follow-up remains deferred under VIN-38.


The [single portfolio completion plan and checklist](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md)
owns the sequence, progress and blockers. [VIN-155 / ISSUE #155](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/155)
is the handoff/evidence index; the board owns workflow state. This Wiki does not
maintain a duplicate checklist.

Issue keys use VIN plus the actual GitHub issue number. **VIN-158 / ISSUE #158**
is limiter identity work; **PR #163** implements its authenticated-write slice.
See [Testing and delivery](Testing-and-delivery#pr-workflow) for naming.

Azure and broader enterprise expansion remain deferred. Merged SDKs and skills
are distinguished from operational verification and completed parent acceptance.

Additional controls such as static backend typing, code scanning and required-check rules should address a demonstrated need and arrive in focused PRs. Legacy AWS infrastructure is reference material, not the approved hosting path.

Background context: [portfolio objective](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio.md) and [implementation roadmap](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/roadmap.md).

## Ticket execution

PR #191 delivered the [deliver-ticket workflow](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/.agents/skills/deliver-ticket/SKILL.md). Fresh repository tasks read the [saved execution mode](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/delivery-mode.md) through AGENTS.md. Mode changes require an explicit owner request; the workflow does not install scheduled wakeups.

PR #192 also delivered [connector-facing review guidance](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/AGENTS.md#review-guidelines): inspect related entry points and consolidate root causes. This guides review behavior without guaranteeing exhaustive or single-round approval.

Payment implementation and automated correctness evidence are delivered: **16/29 verified outcomes (55%)** in the canonical checklist. VIN-30 is Done: development Stripe payment, cancellation, expiry and duplicate expiry webhook delivery passed. Stock restored from 28 to 29 and stayed 29 after replay. Direct database counters were not inspected. Next priority is VIN-121 privacy-safe monitoring. Documentation closeout: [PR #196](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/196).

## Privacy prerequisite — 25 September 2026

[PR #203](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/203) merged backend/frontend telemetry filtering, serialized SDK privacy tests, route-template metric labels and conditional source-map upload. Application CI passed on the PR head. At that merge, browser session-envelope assessment, development configuration and hosted evidence remained; the 30 September closeout above is the current status. This merge does not activate Sentry or increase the canonical completion count. See the [runbook](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/observability.md) and [VIN-121 handoff](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/121).

## Planned telemetry refinement

The owner approved documentation refinement only on 25 September. [VIN-121](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/121) now specifies safe checkout/webhook/inventory logs, request rate/technical errors/p95 duration, payment processing health and frontend/API/dependency trace evidence. Expected declines are separate from technical failures; sampled counts are not total traffic. New signals still require privacy allowlist and serialized-envelope verification before hosted activation.

Optional browser LCP/INP/CLS measurement is [VIN-204](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/204), low-priority Backlog after VIN-121, not an additional portfolio completion gate. No extra vendor, Collector or paid infrastructure is included. Canonical plan refinement merged in [PR #205](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/205); the issue contains the detailed acceptance and proving vehicles. No implementation or telemetry configuration changed tonight.
