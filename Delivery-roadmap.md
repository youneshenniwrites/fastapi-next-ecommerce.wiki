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

1. **Cart storefront (#72):** add/update/remove controls and the customer journey using the delivered persistent cart API (#71 / PR #79). Implementation is in delivery; checkout remains separate.
2. **Orders and checkout:** backend-owned totals, price snapshots, atomic inventory changes, idempotency and concurrent last-item tests. Build these protections with checkout.
3. **Sandbox payments:** provider selection, verified webhooks, duplicate handling, cancellation and confirmation.
4. **Free hosted demo:** development and production run on Vercel and Neon. Automatic production releases are verified (#46, PRs #49–50); frontend previews remain #45. Azure migration remains optional future #31.
5. **Interview package:** keep diagrams, decisions, test evidence and the demo walkthrough aligned with what actually works.

Additional controls such as static backend typing, code scanning and required-check rules should address a demonstrated need and arrive in focused PRs. Legacy AWS infrastructure is reference material, not the approved hosting path.

Canonical planning: [portfolio objective](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio.md) and [implementation roadmap](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/roadmap.md).
