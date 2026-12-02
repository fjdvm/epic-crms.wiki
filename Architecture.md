# Architecture

## Stack

| Layer | Choice |
|---|---|
| Framework | **Next.js 16.3** (App Router, Turbopack), React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI / shadcn components, lucide icons, sonner toasts, Leaflet maps |
| Data | **postgres.js** tagged SQL against Neon Postgres (no ORM in use) |
| Validation | zod |
| AI | Vercel AI SDK v7 with Groq and Google Gemini providers; tesseract.js OCR |
| Files & PDFs | pdfkit, sharp, file-type |
| Tests | vitest, Testing Library, jsdom, PGlite (in-memory Postgres) |
| Hosting | Docker image on Azure Container Apps; database on Neon |

> This is Next.js 16: middleware is `proxy.ts`, and the repo's `AGENTS.md` asks you to read the bundled docs in `node_modules/next/dist/docs/` before writing code.

## Folder layout

```
app/
  layout.tsx            root layout (fixed 1280 px desktop viewport)
  (app)/                signed-in pages: dashboard, customer-profiles, orders, transactions,
                        delivery, returns, tickets, conversations, approvals, management …
  (auth)/               signing-in, sign-in-error, no-access, unavailable
  api/                  route handlers (see API Reference)
features/<area>/        domain modules: loaders (*.ts), server actions (actions.ts), components (*.tsx)
                        ai-insights, approvals, customer-profiles, dashboard, feedback, files,
                        management, notifications, order-assistant, orders, pos-sales,
                        reports, returns, senior-pwd, settings, tickets
lib/                    shared infrastructure
  portal/               sign-in, sessions, Roles, Modules
  db.ts crms-db.ts tickets-db.ts feedback-db.ts   database clients
  storefront.ts gateway.ts                         outbound clients
  audit-*.ts pending-audit.ts durable-audit.ts     audit trail
  ai/ ocr/ psgc/ geo/ couriers/ export/            helpers
components/             ui/ (shadcn), layout/ (AppShell, sidebar), map/, loading/ …
hooks/                  use-optimistic-action and friends
proxy.ts                session-cookie gate (Next 16's middleware)
instrumentation.ts      start-up guards and server error reporting
docs/                   feature notes, db/*.sql migrations, ADRs
tests/                  vitest suites and fakes
```

## How a request is authorised

```mermaid
sequenceDiagram
  participant B as Browser
  participant P as proxy.ts
  participant Pg as Page / action
  participant A as lib/portal
  participant Po as Portal
  B->>P: GET /orders
  alt no session cookie
    P-->>B: redirect /signing-in → Portal
  else cookie present
    P->>Pg: continue
    Pg->>A: requireModule("Orders")
    A->>Po: validate(handle, module) (cached per request)
    Po-->>A: allowed + staff profile / denied / invalid / unavailable
    A-->>Pg: Staff (name, Role) or redirect
  end
```

- `proxy.ts` only checks that the session cookie exists; public routes (health, Portal callbacks, cron, internal feeds, live-signal endpoints) are exempt.
- Pages and actions call `requireModule`, `requireAnyModule`, `requireManagement` or `getShell` (`lib/portal/staff.ts`). These ask the Portal, memoised per request.
- `shopRole()` turns the Portal Role into `staff` or `manager`; `canWork`, `canManage` and `isAssignable` gate actions.

## Data access

CREOMS reads the storefront's tables and writes only its own `crms` schema. Changes to Orders, Returns and refunds go through the storefront's internal API, never directly to its tables. Details in [[Database]] and [[Integrations]].

## Server actions

Each `"use server"` action:

1. checks the Module (`requireModule`) and the Role (`canWork` / `canManage`), returning a typed refusal that is itself audited;
2. validates input;
3. takes a client `operationId` so a replay is harmless;
4. writes to `crms` or calls the storefront;
5. records an audit event (durably for money and approvals);
6. revalidates the page and returns a typed result.

Clients use `hooks/use-optimistic-action.ts` for reversible actions; see [[Instant UI]].

## Live updates

No polling anywhere. Pages listen on WebSockets through the API gateway and refetch on connect and on each message. See [[Notifications and Live Updates]].

## Errors

`instrumentation.ts` reports every uncaught server error (`lib/error-monitor.ts`) as a `system.error` audit event and, if configured, emails the owner at most once per error kind per hour. A stale-build listener shows a *Refresh* toast after a deploy.
