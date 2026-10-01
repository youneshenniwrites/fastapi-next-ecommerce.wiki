# VINDOR engineering handbook

## Monitoring closeout — 30 September 2026

[PR #219](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/219) merged as `79d7923`, after clean Codex review of `c454746` and passing application CI. Browser-session privacy protection, bounded commerce signals and development release attribution are delivered. The privacy prerequisite is complete. At that 30 September closeout, portfolio progress was **18/29 (62%)**; the current count is recorded below.

**1 October update:** [VIN-223 joined trace evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/223#issuecomment-5931310439) verifies one Next.js → FastAPI → database chain with matching parent IDs. Both projects show development; the backend release is recorded, while that historical frontend sample lacks a release attribute, superseded by [VIN-230 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/230#issuecomment-5934081107) of matching releases and readable labels. No propagation code or privacy settings changed. VIN-223 is Done; documentation closeout merged in [PR #228](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/228), after the dependency audit fix in PR #229. VIN-232 is Done: [VIN-232 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/232#issuecomment-5935362557) confirms GET, HTTP 200 and connected storefront/API/database spans on the merged release. VIN-158’s hosted acceptance is verified: [same-instance proof](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938433495) establishes A429 → independent runner B401 → A429 and subsequent A401 retry on one actual limiter, with verified signed context and release `847092c`. [Cleanup](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938473213) confirms both development flags disabled, both apps redeployed and no diagnostic headers on either failed-login path. The canonical checklist advances to **21/29 (72%)** through merged [documentation closeout PR #245](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/245). VIN-158 is closed and its board card is Done. PR #240’s earlier 20/29 correction remains valid for its historical checkpoint; the identity outcome now has the evidence previously missing. Next: VIN-89 hosted cart recovery, then VIN-126 security headers and VIN-45 safe previews. Counters remain process-local; shared-NAT, reset/eviction and multi-instance limitations remain. VIN-238 stays Backlog for future automation refinement, reusing PR #244’s bounded probe without extra checklist credit. VIN-121 remains Done. The existing “prove or record unproven” cache-speed deadline outcome is recorded in [VIN-146 expiry disposition](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/146#issuecomment-5934521461); no speed improvement is claimed and VIN-146 remains open/Backlog. VIN-237 password visibility is Done in [PR #239](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/239). VIN-223, VIN-230, VIN-232 and VIN-237 add no checklist credit. The [canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md) owns remaining priorities.


VINDOR is a fictional desk-accessories shop built as a senior software engineering portfolio. It demonstrates clear service responsibilities, precise money handling, an explicit API contract, reproducible setup, and automated verification.

**Status as of 23 September 2026:** catalog, accounts, cart, owned GBP order drafts and atomic order placement are implemented. PR #181 delivered placement; PR #187 delivered browser-fixture/recovery-test corrections. Placement claims inventory but does not collect payment. PR #188 delivered VIN-120 checkout, confirmation and history; VIN-30 implements hosted sandbox payments, expiry and exactly-once inventory release in [PR #194](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/194), merged as `0e89efd`. Hosted development acceptance passed on `8685cc1`: paid checkout/history, cancellation, expiry and duplicate expiry delivery with no second stock release. Sentry activation remains gated by privacy tests and configuration, not DSNs alone. Existing Vercel/Neon deployments do not establish hosted acceptance of every merged feature. See the [canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md) for acceptance gates.

**Demo guide:** The [hosted shopping walkthrough and five-minute script](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/demo.md) are available on main through merged [PR #199](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/199) (VIN-198).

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

The storefront footer now explicitly states sandbox-only payments, no real charges and no shipping ([PR #197](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/197), merged). This is a copy clarification; hosted deployment of that revision is not asserted here.

## Privacy prerequisite — 25 September 2026

[PR #203](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/203) merged backend/frontend telemetry filtering, serialized SDK privacy tests, route-template metric labels and conditional source-map upload. Application CI passed on the PR head. At that merge, browser session-envelope assessment, development configuration and hosted evidence remained; the 30 September closeout above is the current status. This merge does not activate Sentry or increase the canonical completion count. See the [runbook](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/observability.md) and [VIN-121 handoff](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/121).
