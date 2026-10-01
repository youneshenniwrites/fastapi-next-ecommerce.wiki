# Architecture and tools

## Monitoring closeout — 30 September 2026

[PR #219](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/219) merged as `79d7923`, after clean Codex review of `c454746` and passing application CI. Browser-session privacy protection, bounded commerce signals and development release attribution are delivered. The privacy prerequisite is complete. At that 30 September closeout, portfolio progress was **18/29 (62%)**; the current count is recorded below.

**1 October trace update:** VIN-223 verified one historical joined trace; its frontend release and filtered-description limitations are superseded for new traces by [VIN-230 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/230#issuecomment-5934081107). [PR #231](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/231) merged, main CI passed and development delivery succeeded. A new connected storefront → API → database trace shows readable fixed labels and the same release in both projects; the deployed browser bundle also carries the revision. Privacy and sampling remain unchanged, and old traces stay unchanged. VIN-232 is Done: [VIN-232 hosted evidence](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/232#issuecomment-5935362557) confirms GET, HTTP 200 and connected storefront/API/database spans on the merged release. VIN-158’s hosted acceptance is verified: [same-instance proof](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938433495) establishes A429 → independent runner B401 → A429 and subsequent A401 retry on one actual limiter, with verified signed context and release `847092c`. [Cleanup](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158#issuecomment-5938473213) confirms both development flags disabled, both apps redeployed and no diagnostic headers on either failed-login path. The canonical checklist advances to **21/29 (72%)** through merged [documentation closeout PR #245](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/245). VIN-158 is closed and its board card is Done. PR #240’s earlier 20/29 correction remains valid for its historical checkpoint; the identity outcome now has the evidence previously missing. Next: VIN-89 hosted cart recovery, then VIN-126 security headers and VIN-45 safe previews. Counters remain process-local; shared-NAT, reset/eviction and multi-instance limitations remain. VIN-238 stays Backlog for future automation refinement, reusing PR #244’s bounded probe without extra checklist credit. VIN-121 remains Done. The existing “prove or record unproven” cache-speed deadline outcome is recorded in [VIN-146 expiry disposition](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/146#issuecomment-5934521461); no speed improvement is claimed and VIN-146 remains open/Backlog. VIN-237 password visibility is Done in [PR #239](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/239). VIN-223, VIN-230, VIN-232 and VIN-237 add no checklist credit. The [canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md) owns remaining priorities.


## Components and responsibilities

| Component | Tools | Responsibility |
| --- | --- | --- |
| Storefront | Next.js App Router, React, TypeScript, Tailwind v4, shadcn/ui | Responsive VINDOR catalog, detail pages, client filtering/sorting, loading, empty and error states |
| API | Python, FastAPI, Pydantic | Request validation, authentication, authorization, product operations and customer cart quantities |
| Persistence | SQLAlchemy, PostgreSQL | Store users, products and cart lines; enforce database constraints |
| Schema changes | Alembic | Apply versioned database migrations |
| API contract | OpenAPI 3.1, Swagger UI, ReDoc, openapi-typescript, openapi-fetch | Describe endpoints, explore requests and generate frontend types |
| Local runtime | Docker Compose, uv, npm | Start services and install locked dependencies |
| Delivery | GitHub Actions, Dependabot | Run verification and propose dependency updates |

The application follows a modular monolith approach. It has separate frontend and API processes, but the backend is one application with modules, not a fleet of microservices. This keeps transactions and development manageable at the project's current scale.

## Catalog request flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js server
    participant F as FastAPI
    participant D as PostgreSQL
    B->>N: Open catalog or product page
    N->>F: GET products through typed API client
    F->>D: Query products with SQLAlchemy
    D-->>F: Product records
    F-->>N: JSON with GBP price strings
    N-->>B: Rendered storefront and product data
    Note over B: Filter and sort the loaded catalog locally
```

Next.js uses a server-side API_BASE_URL. Catalog requests use no-store caching and a timeout. The first 100 products support local filtering; this is not yet a scalable search solution.

## Authentication and data correctness

Passwords use Argon2 hashing, with legacy bcrypt verification and upgrade on login. Login returns a JWT bearer token. Protected endpoints check the active user; product writes require an active admin. Public registration creates customers only. Next.js provides registration/login screens and server-mediated registration, login, profile and logout handlers. The bearer token is stored in a host-only HttpOnly cookie; FastAPI remains authoritative for active-user checks and expiry. Registration/login screens are delivered (#25 / #64). Profile/account navigation and sign-out are delivered in #26 / #66. The [complete account journey](Customer-accounts) is verified on desktop and mobile (#27).

Prices use Decimal / NUMERIC(12,2) and serialize as exact two-place strings in GBP. Frontend money logic uses integer pennies. Database constraints and API validation protect catalog values; future order totals must also be calculated by the backend.

## Contract flow

```mermaid
flowchart LR
    M[FastAPI routes and Pydantic models] --> O[OpenAPI snapshot]
    O --> T[Generated TypeScript types]
    T --> C[Next.js API client]
    M --> S[Swagger UI and ReDoc]
    O --> P[Postman import]
```

CI regenerates the snapshot and types to detect drift. Type generation provides compile-time checks, not runtime response validation.

See [current architecture](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/architecture.md) and [API contract](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/api.md).

## Customer session boundary

PR #41 adds POST `/api/session/login`, GET `/api/session/me` and POST `/api/session/logout`. PR #64 adds POST `/api/session/register` and the `/register` and `/login` screens. Registration does not automatically sign in; successful login returns to the catalog. Mutations require an exact configured trusted origin (APP_ORIGIN or a validated APP_ORIGIN_ALIASES entry); private responses are not cached. HTTPS uses Secure cookies, and loopback HTTP requires explicit local configuration. Logout clears the browser cookie but does not revoke a copied JWT. See the [session design and configuration](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/design/customer-sessions.md).

## Hosted demo

GitHub owns code, reviews and delivery. Vercel Hobby hosts separate development and production projects for Next.js and FastAPI; Neon Free stores their data in separate PostgreSQL projects and roles. Each API has its own signing key, and each frontend uses the exact trusted HTTPS origin for session writes. No Render service or paid Azure infrastructure is used.

```mermaid
flowchart LR
    Visitor[Visitor] --> Web[Next.js on Vercel]
    Web --> API[FastAPI on Vercel]
    API --> DB[(Neon PostgreSQL)]
    Dev[Development frontend and API] --> DevDB[(Separate development database)]
```

The public endpoints are [VINDOR](https://vindor-ecommerce.vercel.app) and [Swagger](https://vindor-api-production.vercel.app/docs). The initial production release uses reviewed main commit 4606e67. Hosted PostgreSQL can suspend idle compute; the API validates pooled connections before checkout to replace closed connections. It does not retry interrupted transactions or replay writes. Free quotas and cold starts remain demo limitations.

## Frontend design system

VINDOR uses Tailwind semantic tokens and editable shadcn components. Header/footer, section headings, product cards and details are shared compositions. Mobile navigation uses a Sheet with focus management; catalog tools use Input, Checkbox and shadcn Select. Lucide supplies consistent UI icons. Product/hero artwork was subsequently replaced with licensed local photography in #59. The initial migration was delivered in [#56](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/56). [#78](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/78) subsequently standardized control radii and keyboard focus, replaced native sorting with shadcn Select, and aligned catalog/product loading layouts. The homepage keeps its static hero visible while the catalog streams through a Suspense boundary. See the [design-system handbook](Design-system) for the enforced rules and verified release evidence.

The [component guide](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/frontend/design-system.md) covers adding components with the pinned CLI, Tailwind Preflight after the completed page migration, server/client boundaries, accessibility and reduced motion. Frontend agent guidance points to the same rules.

## Photography and identity

VINDOR uses seven locally served, licensed WebP photographs, responsive image sizes,
and a Lucide placeholder for unknown catalog names. Photos are representative of
the fictional collection; sources and usage context are recorded in the repository
[photo credits](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/frontend/PHOTO_CREDITS.md).
Repository slug and database identifiers remain stable; original FORME domains
remain aliases alongside the new VINDOR addresses. The
public storefront, delivery board, Vercel projects and Neon project display names use VINDOR. Actual database names, roles and project IDs remain unchanged.

## Account page and navigation

The `/account` page contains a public HTML shell; private email and membership date are fetched through the no-store session endpoint after load. Missing/expired sessions prompt sign-in; outages show a retry state. Hidden pages do not fetch profiles and discard existing snapshots. Visible pages revalidate on focus/restoration and every minute. Guest sign-in links use client navigation without prefetching. Authenticated account navigation and successful login/logout use full navigations to discard cached session UI. Logout clears the browser cookie without revoking copied JWTs. Tests cover these cases on desktop and mobile; see [the session design](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/design/customer-sessions.md).

## Persistent cart API

Signed-in customers can read their saved cart, set absolute quantities and remove items through FastAPI. The database keys each line by customer and product; active-user authentication supplies ownership. Current backend prices determine exact GBP totals. Stock is not reserved: later shortages remain visible, reductions/removal remain allowed, and checkout must revalidate separately. PostgreSQL serializes customer cart writes and cascades deleted products out of carts.

The API is delivered in [PR #79](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/79). Storefront controls are delivered in [PR #80](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/80) (#72). See the [versioned cart contract and transaction rules](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/design/cart-api.md) for endpoint examples and validation.

## Observability

Errors, traces, logs, and metrics are intended for Sentry after VIN-121 privacy tests, configuration and live verification pass; without them both runtimes stay silent. Sampling, quota guardrails, and privacy scrubbing (auth headers, credential headers, sensitive body/query keys, user PII) are documented in the [versioned runbook](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/observability.md). The browser key is public by design; all other DSNs are server-only environment variables.


## Rate-limit identity

Authenticated cart/product write limits use the verified active customer ID after
[PR #163](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/163)
merged as `b47be4a`. Customers sharing frontend egress no longer share that write
budget. Authentication/admin checks still apply. Counters remain per-process and
resettable; this is not distributed protection.

[VIN-158 / ISSUE #158](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/158)
now has verified signed anonymous login identity, unchanged threshold separation
and actual same-instance hosted proof with diagnostic cleanup. This is process-local
protection, not a distributed budget. See the
[canonical plan](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/plans/portfolio-completion.md)
for progress, not a separate Wiki checklist.

## Order placement and payment boundary

VIN-118 stores owned draft orders with immutable GBP snapshots. VIN-119 (merged PR #181) revalidates cart, prices and stock, then atomically claims inventory, places the order and removes purchased cart lines. Customer-scoped idempotency supports retries after response loss. Placement is not payment. VIN-120 exposes checkout and order history in merged PR #188 (hosted checkout and history verified); VIN-30 adds hosted sandbox Checkout, verified webhooks, expiry/cancellation and exactly-once inventory release in [PR #194](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/194), merged as `0e89efd`. Development sandbox purchase, cancellation, expiry and replay evidence are verified; production payments remain off. See [ADR 0002](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/decisions/0002-order-transactions.md).

## Privacy prerequisite — 25 September 2026

[PR #203](https://github.com/youneshenniwrites/fastapi-next-ecommerce/pull/203) merged backend/frontend telemetry filtering, serialized SDK privacy tests, route-template metric labels and conditional source-map upload. Application CI passed on the PR head. At that merge, browser session-envelope assessment, development configuration and hosted evidence remained; the 30 September closeout above is the current status. This merge does not activate Sentry or increase the canonical completion count. See the [runbook](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/observability.md) and [VIN-121 handoff](https://github.com/youneshenniwrites/fastapi-next-ecommerce/issues/121).
