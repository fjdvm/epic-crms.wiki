# Background Jobs

Scheduled work runs from **GitHub Actions**: each workflow calls a CREOMS route with `Authorization: Bearer $CRON_SECRET`. Every workflow can also be run by hand (`workflow_dispatch`).

| Workflow | Schedule | Calls | Does |
|---|---|---|---|
| `ai-insights.yml` | daily 06:00 PHT (`0 22 * * *` UTC) | `/api/cron/ai-insights` | Builds and stores the morning [[AI Insights]] |
| `feedback-analysis.yml` | 08:00, 11:00, 14:00, 17:00, 20:00 PHT | `/api/cron/feedback-analysis` | Labels new feedback sentiment and top products |
| `pending-audits.yml` | every 15 min | `/api/cron/pending-audits` | Delivers audit events that failed the first time |
| `proof-reader.yml` | every 5 min | `/api/cron/proof-reader`, `/api/cron/id-reader` | Backstop for refund proofs and ID photos not yet read |

The Proof reader and ID reader normally start straight away (after a proof is saved, or when the storefront signals a new ID); the scheduled run only catches anything missed. Each stores one result per proof or ID, so a retry never runs twice.

## Event-driven work

- **Storefront signals** (`/api/notifications/signal`): the storefront tells CREOMS something changed. CREOMS takes a short lease so bursts coalesce, syncs new events into notifications, nudges every open page over the WebSocket, and starts the ID reader if needed.
- **Durable audits:** money and approval actions save their audit event in the same transaction and deliver it right away; the cron only retries.

## The no-polling rule

No app polls (ADR-0005 in the Portal repository). Never repeat a data request on a timer, window focus or tab visibility; use the WebSocket, refetch on (re)connect, or refetch on a user action. A 30–60 s in-memory heartbeat is a keepalive, and timers that never touch the network (clocks, countdowns) are fine. `tests/no-polling.test.ts` scans the code for `setInterval`, `refetchInterval`, `refetchOnWindowFocus`, `revalidateOnFocus` and `visibilitychange`.
