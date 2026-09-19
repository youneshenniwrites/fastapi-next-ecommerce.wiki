# Delivery roadmap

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
- Application observability: Sentry error/tracing SDKs in the API and storefront with scrubbing and quota guardrails (#121, backend #122, frontend #123); live development evidence lands once the owner provides DSNs.
- Typed SQLAlchemy 2.0 models across the API with identical schema (no migration change), plus the framework audit (#132/#133); its refresh-import and infrastructure-provider classifications were corrected during the September 19 audit.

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

## Next delivery sequence

The owner-approved [portfolio completion plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/docs/portfolio-completion/docs/plans/portfolio-completion.md)
(PR #157, proposed repository change) records the working sequence. [Tracking issue #155](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/155)
owns live status and evidence.

1. Storefront rate-limit handling (#156), cart recovery (#89), and limiter trust.
2. Telemetry privacy (#121) and compatible security headers (#126); credentials must not block independent work.
3. Correct checkout (#118 → #119 → #120): draft records, atomic/idempotent placement, confirmation/history.
4. Sandbox payments (#30), live monitoring acceptance (#121), and safe previews (#45).
5. Verified hosted journey, disposable recovery evidence, focused accessibility and interview walkthrough.

Azure and broader enterprise expansion remain deferred. Merged SDKs and skills
are distinguished from operational verification and completed parent acceptance.

Additional controls such as static backend typing, code scanning and required-check rules should address a demonstrated need and arrive in focused PRs. Legacy AWS infrastructure is reference material, not the approved hosting path.

Canonical planning: [portfolio objective](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio.md) and [implementation roadmap](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/roadmap.md).
