# Known Gaps

Places where the code, older docs and the rules in `AGENTS.md` don't agree yet. The rules in `AGENTS.md` are the intended behaviour; this list is for follow-up issues.

## Rule says, the app doesn't (yet)

| Rule | What the app does today |
|---|---|
| Staff "add and edit customers" | Clients has no add or edit form; Details is read-only. |
| Staff "resolve" Tickets | There is no Resolve button; the Customer marks a Ticket resolved. |
| Managers "extend the 24-hour return window" | The action exists on the server and in Approvals' labels, but no button calls it. |
| Delivery page "Refresh" for Lalamove | No Refresh button; Lalamove is read on open and on each live update. |
| Staff "Request approval" to reassign a Task | The button is shown disabled ("not available yet"). |

## Older docs that are out of date

| Where | Out of date |
|---|---|
| `CONTEXT.md` | Says Feedback is Manager-only and describes Payment proofs and the old Payments Module duties. |
| Figma note cards | Show "CEO (view)" / "Admin (view)" and AI insights as Manager-only. |
| `docs/approvals.md` | Lists a "Payments (approve anyway)" type and says Staff open Approvals. |
| `docs/staff-signals.md` | Mentions a 5-second poll (there is no polling). |
| `docs/ticket-*.md`, `docs/senior-pwd.md` | Some describe Admin as view-only. |
| `docs/ticket-escalate.md` | Says Conversations has no Escalate (its ⋯ menu does). |
| Payment window card in Settings | Says "after Staff confirm it"; online Orders now pay at checkout without Staff. |
| `docs/adr/0001-…` | Historical: marketing announcements were removed. |
| `README.md` | Still the create-next-app starter at the top. |
