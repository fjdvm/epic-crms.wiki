# Development Setup

## Prerequisites

- Node.js 24 and npm
- Access to the project's database roles and service secrets (ask the owner; never commit them)

## Install and run

```sh
git clone git@github.com:fjdvm/epic-crms.git
cd epic-crms
npm ci
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

| Script | Does |
|---|---|
| `npm run dev` | Next.js dev server (Turbopack) |
| `npm run build` / `npm start` | Production build and server |
| `npm test` | vitest |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint |

## Two ways to sign in locally

1. **Real Portal (default).** Set the Portal variables; sign-in goes through the deployed Portal using the registered `localhost` callback.
2. **Dev bypass (offline work and tests).** Set `CREOMS_DEV_BYPASS=true` in `.env.local`. Every page opens as "Dev Staff". Switch Role by visiting `/api/dev/role?role=manager` (or `admin`, `ceo`, `vp`, `staff`); it sets a cookie and returns you to the page.

The bypass is for development only: CREOMS **refuses to start** if it is set with `NODE_ENV=production` or with a non-`localhost` `CREOMS_APP_URL`.

## Environment variables (names only)

| Purpose | Variables |
|---|---|
| Portal and app | `PORTAL_URL`, `PORTAL_SYSTEM_NAME`, `PORTAL_SYSTEM_SECRET`, `CREOMS_APP_URL`, `CREOMS_DEV_BYPASS` |
| Databases | `CREOMS_DATABASE_URL`, `CREOMS_WRITER_DATABASE_URL`, `CREOMS_TICKETS_DATABASE_URL`, `CREOMS_FEEDBACK_DATABASE_URL`, `CREOMS_TEST_DATABASE_URL` (tests) |
| Storefront and gateway | `CREOMS_STOREFRONT_URL`, `CREOMS_GATEWAY_URL`, `CREOMS_GATEWAY_CALLER_KEY` |
| Shared secrets | `CREOMS_SERVICE_SECRET`, `CREOMS_UPLOAD_SECRET`, `CREOMS_SIGNAL_SECRET`, `CREOMS_SYNC_SECRET`, `CRON_SECRET` |
| IMS / POS feeds | `IMS_CREOMS_SECRET`, `IMS_CREOMS_SECRET_PREVIOUS`, `POS_CREOMS_SECRET`, `POS_CREOMS_SECRET_PREVIOUS` |
| AI | `GROQ_API_KEY`, `GROQ_MODEL`, `GOOGLE_GENERATIVE_AI_API_KEY`, `GEMINI_MODEL` |
| Alerts | `OWNER_ALERT_EMAIL` |
| Build-time links | `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_HOST_URL`, `NEXT_PUBLIC_CRMS_URL`, `NEXT_PUBLIC_HRMS_URL`, `NEXT_PUBLIC_POS_URL`, `NEXT_PUBLIC_IMS_URL` |

`tests/env-example.test.ts` fails if the code reads a variable that `.env.example` does not list.

## Rules to know before you write code

- **Next.js 16 is different.** Read the guide in `node_modules/next/dist/docs/` first; middleware is `proxy.ts`.
- **Desktop layout everywhere:** fixed 1280 px viewport; never `width=device-width`, never block zoom, no phone-only layouts.
- **No polling** ([[Background Jobs]]), **Instant UI** ([[Instant UI]]), **every action audited** ([[Audit Trail]]).
- **Exports** always use `lib/export/pdf-template.ts`.
- **Roles** follow [[Roles and Permissions]].
- **UI** is built from the Figma CRM prototype (*Bren Raphael's CRM – Orders Prototype*) and the UI/UX Redesign file. Read the dark note card on each screen.
- **Hosting is Azure**, not Vercel: never use Vercel tools or `vercel env pull` here.
