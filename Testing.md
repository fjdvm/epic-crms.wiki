# Testing

```sh
npx next typegen
npx tsc --noEmit
npm test
```

All three must pass before every push (and CI runs them on every pull request).

## Setup

- **vitest** (`vitest.config.mts`), with the `@` alias to the repo root. Component tests (`.tsx`) use jsdom and Testing Library.
- About **280 test files**, mostly in the flat `tests/` folder.
- Database tests start their own **in-memory Postgres (PGlite)** mirroring the slice of the storefront schema CREOMS reads (`tests/ticket-database.ts`), so no real database is needed. `CREOMS_TEST_DATABASE_URL` is optional for schema tests against a real role.

## Shared fakes

| File | Fakes |
|---|---|
| `tests/fake-portal.ts` | The Portal: authorize, exchange, validate, grant/revoke Modules, central sign-out |
| `tests/fake-storefront.ts` | The storefront's internal API, backed by the test database |
| `tests/fake-file-storage.ts` | The gateway's file storage |

## Guard tests

| Test | Guards |
|---|---|
| `desktop-viewport.test.ts` | The fixed 1280 px desktop layout |
| `no-polling.test.ts` | No timers, focus or visibility refetching |
| `live-updates.test.tsx`, `orders-live.test.tsx` | Live updates work without polling |
| `audit-coverage.test.ts` | Every write action reaches the audit log |
| `env-example.test.ts` | Every env var read is listed in `.env.example` |
| `access.test.ts`, `access-audit.test.ts` | Portal access and the audit of denials |

## What each change needs

For each optimistic action: a test of the rollback and the refusal message. For each new page: a test of the immediate loading state.
