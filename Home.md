# VINDOR engineering handbook

VINDOR is a fictional desk-accessories shop built as a senior software engineering portfolio. It demonstrates clear service responsibilities, precise money handling, an explicit API contract, reproducible setup, and automated verification.

**Status as of 23 September 2026:** catalog, accounts, cart, owned GBP order drafts and atomic order placement are implemented. PR #181 delivered placement; PR #187 delivered browser-fixture/recovery-test corrections. Placement claims inventory but does not collect payment. PR #188 delivered VIN-120 checkout, confirmation and history; VIN-30 implements hosted sandbox payments, expiry and exactly-once inventory release in [PR #194](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/194), merged as `0e89efd`. Hosted development acceptance passed on `8685cc1`: paid checkout/history, cancellation, expiry and duplicate expiry delivery with no second stock release. Sentry activation remains gated by privacy tests and configuration, not DSNs alone. Existing Vercel/Neon deployments do not establish hosted acceptance of every merged feature. See the [canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md) for acceptance gates.

**Demo guide update (in review):** [VIN-198 / PR #199](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/199) adds the hosted shopping walkthrough and five-minute script to the [existing demo guide](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/demo.md). The new sections are not on main until that PR merges.

[Open the delivery Kanban board](https://github.com/users/youneshenniwrites/projects/1) to see current tickets, dependencies and PR progress.

[Open the production storefront](https://vindor-ecommerce.vercel.app) · [Production Swagger docs](https://vindor-api-production.vercel.app/docs)

[Try the development storefront](https://vindor-ecommerce-development.vercel.app) · [Explore the development API](https://vindor-api-development.vercel.app/docs)

## Read the handbook

1. [Architecture and tools](Architecture-and-tools) — components, responsibilities, and how a request flows.
2. [Developer onboarding](Developer-onboarding) — run the stack, browse Swagger, and use Postman.
3. [Testing and delivery](Testing-and-delivery) — CI stages, evidence, and PR workflow.
4. [Engineering decisions and interviews](Engineering-decisions-and-interviews) — tradeoffs and a five-minute walkthrough.
5. [Delivery roadmap](Delivery-roadmap) — completed milestones and remaining work.

[Design system](Design-system) — VINDOR tokens, shadcn components, accessibility and form conventions.

## System at a glance

```mermaid
flowchart LR
    U[Browser] --> N[Next.js storefront]
    N --> F[FastAPI backend]
    S[Swagger or Postman] --> F
    F --> P[(PostgreSQL)]
```

The browser renders the storefront; Next.js fetches catalog data from FastAPI. FastAPI validates requests and owns permissions, product prices and stock. PostgreSQL persists users and products.

The repository's [versioned documentation](https://github.com/youneshenniwrites/fastapi-next-ecommerce/tree/main/docs) is the source of truth for commands and implementation details. This Wiki is the explanatory handbook; update its status alongside significant feature changes. Test counts below are a dated baseline, not a live dashboard.

The storefront was renamed from FORME to VINDOR in PR #59. New VINDOR domains are available; the original FORME URLs
remain available for compatibility. [Photography sources and licences](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/frontend/PHOTO_CREDITS.md) document the locally served WebP assets.
