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

The verified baseline through PR #23 includes **79 backend tests, four frontend unit tests and six browser tests**. Backend coverage has an 85% minimum. Frontend unit coverage focuses on catalog/money logic; browser tests exercise rendering and API integration. Counts alone do not establish production readiness.

```mermaid
flowchart TD
    P[Pull request] --> B[Backend quality, PostgreSQL and container checks]
    P --> F[Frontend lint, types, contract and unit tests]
    F --> E[Production build and browser tests]
    P --> A[Dependency audits]
    B --> R[Review exact passing commit]
    E --> R
    A --> R
    R --> M[Squash merge]
```

## Delivery board

[FORME engineering delivery](https://github.com/users/youneshenniwrites/projects/1) is linked to the repository. Statuses are Backlog → Ready → In progress → In review → Done. Keep one implementation ticket active at a time. Every implementation PR references its GitHub issue, uses `Closes #number` when it fully completes that ticket, and records validation. Move a ticket to Done only after its acceptance criteria are met and its implementing PR is merged. This is the delivery policy; no additional board automation is claimed.

## PR workflow

Use focused branches such as `feat/frontend-auth` and Conventional Commit subjects such as `feat(auth): add customer sign-in`. PR bodies include Summary, Jira ticket, Changes, Validation and Compatibility/operations. Write **No Jira ticket.** when none exists. Assign the owner and apply scope labels while preserving real authorship.

Repository skills document naming, ownership, backend/frontend work and maintenance. Changes are reviewed before merge; an implementation agent's review is explicitly **self-review**, not independent approval. Dependabot proposes updates; it does not receive an automatic merge bypass.

## Build is not deployment

The frontend CI produces an artifact after browser tests pass. Azure deployment is not configured. Required-check branch protection is also a separate repository control, not something workflow YAML automatically enforces.

See [CI details](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/docs/ci.md), [contributor guidance](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/CONTRIBUTING.md), [security policy](https://github.com/youneshenniwrites/fastapi-next-ecommerce/blob/main/SECURITY.md), and [live Actions runs](https://github.com/youneshenniwrites/fastapi-next-ecommerce/actions).
