# Audit Trail

Every CREOMS action reaches the shared **audit logs**, under its real name, with the person who did it.

## What is recorded

- **Who:** the Portal user's id and name, or a named process (e.g. *ID reader*, *Notification sync*, *Inventory system*).
- **What:** an action name from the catalogue (`lib/audit-catalog.ts`), e.g. `order.confirmed`, `ticket.escalated`, `approval.approved`, `product_stock.synced`.
- **Outcome:** success or failure, including refusals and "Request approval" blocks.
- **Target** and before/after details.
- **Never:** ID numbers, payment references, emails or message text.

One event per fact: CREOMS records staff actions; the storefront records Customer, webhook and scheduled events.

## Groups

Overview, Customer Profiles, Orders, Products & Stocks, Payments, Fulfilment, Returns, Customer Support, Management and System, plus sign-in events (`crms.signed_in`, `crms.signed_out`, `crms.access_denied`) and file events.

## Durable for money and decisions

Money and Manager-approval actions are first saved in an outbox (`crms.pending_audit_records`) inside the action's own transaction, then delivered. If delivery fails, a job retries every 15 minutes. An audit failure never undoes the action.

## Where to see it

The full log is in the **Portal → Activity logs**, controlled by the Admin. Inside CREOMS you see partial history where it helps: a Ticket's *Activity*, "AI suggestion accepted by …", a Return's *History*, and "Approved by …" on Approvals.

## Guard

`tests/audit-coverage.test.ts` fails the build if any write action does not reach the audit log (or sit on a reviewed exemption list that may only shrink).
