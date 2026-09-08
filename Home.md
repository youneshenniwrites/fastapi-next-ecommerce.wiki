# FORME engineering handbook

FORME is a fictional desk-accessories shop built as a senior software engineering portfolio. It demonstrates clear service responsibilities, precise money handling, an explicit API contract, reproducible setup, and automated verification.

**Status as of 8 September 2026:** the catalog storefront and user/product API work. The complete shopping journey and Azure hosting remain planned.

[Open the delivery Kanban board](https://github.com/users/youneshenniwrites/projects/1) to see current tickets, dependencies and PR progress.

## Read the handbook

1. [Architecture and tools](Architecture-and-tools) — components, responsibilities, and how a request flows.
2. [Developer onboarding](Developer-onboarding) — run the stack, browse Swagger, and use Postman.
3. [Testing and delivery](Testing-and-delivery) — CI stages, evidence, and PR workflow.
4. [Engineering decisions and interviews](Engineering-decisions-and-interviews) — tradeoffs and a five-minute walkthrough.
5. [Delivery roadmap](Delivery-roadmap) — completed milestones and remaining work.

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
