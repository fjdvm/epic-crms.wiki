# Database

CREOMS runs on **one Neon Postgres database** shared with the storefront, reached through **separate roles** so each part can only do what it needs.

| Client (`lib/`) | Env var | Role | Can |
|---|---|---|---|
| `db.ts` → `database()` | `CREOMS_DATABASE_URL` | `creoms_readonly` | SELECT on the storefront's `public` tables it was granted |
| `crms-db.ts` → `crmsDatabase()` | `CREOMS_WRITER_DATABASE_URL` | `creoms_writer` | Own and write the `crms` schema only |
| `tickets-db.ts` → `ticketsWriterDatabase()` | `CREOMS_TICKETS_DATABASE_URL` | `creoms_tickets` | Read/update tickets, add ticket messages |
| `feedback-db.ts` → `feedbackWriterDatabase()` | `CREOMS_FEEDBACK_DATABASE_URL` | `creoms_feedback` | Write only feedback sentiment columns and analysis runs |

The **storefront owns and migrates `public`**. CREOMS never writes storefront tables directly; changes go through the storefront's internal API. Read grants for each storefront table group live in `docs/db/creoms-*-readonly.sql` and are run by the storefront owner.

## The `crms` schema

| Group | Tables |
|---|---|
| Notifications & sync | `notifications`, `notification_signal_state`, `*_sync_state` and `seen_*` ledgers (customers, tickets, feedback, orders, returns, Senior/PWD), `portal_copies` |
| Audit & access | `access_audit_sessions`, `access_audit_refusals`, `pending_audit_records` (durable outbox), `error_alerts` |
| Customers | `customer_notes`, `customer_tasks`, `customer_task_operations` |
| Approvals | `approval_settings`, `approval_requests`, `approval_events`, `approval_notices` |
| Commerce settings | `cod_settings`, `delivery_settings` (free delivery, payment window), `senior_pwd_discount_settings`, `automatic_checks`, `service_level_changes`, `ticket_service_misses` |
| Refunds & returns | `refund_proof_drafts`, `refund_proof_reads`, `refund_proof_corrections`, `return_photo_fingerprints`, `return_flag_explanations` |
| Products & stock | `product_content` (shop name, image, price, removed), `stock_count` (pushed by the IMS) |
| Tickets | `ticket_ai_suggestions`, `ticket_drafts`, `ticket_summaries`, `ticket_escalations`, `ticket_reassignments` |
| AI | `ai_insight_runs`, `ai_insight_decisions`, `ai_insight_notes`, `ai_insight_feedback`, `ai_advisor_messages` (Copilot log and daily cap), `unusual_activity_*`, `complaint_themes`, `feedback_product_advice`, `assistant_answer_flags` |
| Retired (kept) | `payment_methods`, `payment_accounts`, `payment_reference_allocations`, `payment_proof_*`, `payment_review_claims` — from the retired manual-payment flow |
| Dropped | announcements (marketing removed), `pickup_instructions`, `walk_in_customers`, `payment_window_settings` |

## Migrations

- Each change is a SQL file in `docs/db/` (`crms-*.sql` for CREOMS's schema). Most are additive and safe to re-run. `crms-schema.sql` is the first-run baseline.
- They are applied **by hand, never by CI**, usually with a runner in `scripts/deploy/migrate-*.mjs`, which connects directly (not through the pooler), sets the `creoms_writer` role and applies the file in one transaction.
- Storefront schema changes belong in the storefront's repository.
