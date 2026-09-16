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
- Typed SQLAlchemy 2.0 models across the API with identical schema (no migration change), plus the published framework audit with P1/P2 fixes merged (#132, #133, #84 findings).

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

1. **Orders and checkout:** backend-owned totals, price snapshots, atomic inventory changes, idempotency and concurrent last-item tests, refined into #118 → #119 → #120. Build these protections with checkout.
2. **Sandbox payments:** provider selection, verified webhooks, duplicate handling, cancellation and confirmation.
3. **Free hosted demo:** development and production run on Vercel and Neon. Automatic production releases are verified (#46, PRs #49–50); automatic development delivery from verified main revisions mirrors that gate (#108, hostname fix #113). Frontend previews remain #45. Azure migration remains optional future #31.
4. **Interview package:** keep diagrams, decisions, test evidence and the demo walkthrough aligned with what actually works.
5. **Enterprise readiness:** security hardening, reliability, and scale/compliance phases tracked in [epic #125](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/125), with scoped tickets for security headers (#126), password reset (#127), refunds (#128), SLOs (#129), restore drills (#130), and the WCAG audit (#131).

Additional controls such as static backend typing, code scanning and required-check rules should address a demonstrated need and arrive in focused PRs. Legacy AWS infrastructure is reference material, not the approved hosting path.

Canonical planning: [portfolio objective](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio.md) and [implementation roadmap](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/roadmap.md).
