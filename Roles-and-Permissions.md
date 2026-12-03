# Roles and Permissions

Every screen, button and server action in CREOMS follows these rules. They come from `AGENTS.md` ("Roles and permissions"), which wins over any other document.

## The roles

| Portal Role | Acts in CREOMS as | Can be assigned Tickets | Portal access |
|---|---|---|---|
| Staff / Employee | **Staff** | Yes | No |
| CREOMS Manager | **Manager** | Yes | No |
| General Manager | **Manager** | Yes | No |
| CEO | **Manager** | **No** | Decided in the Portal |
| VP | **Manager** | **No** | No |
| Admin | **Manager** | **No** | **Yes — full control** |

In code, `shopRole()` in `lib/portal/roles.ts` maps every Role above to either `staff` or `manager`. Any other Role gets no shop authority. `isAssignable()` keeps CEO, VP and Admin off the assignee lists.

> **Admin** runs the system in the Portal (users and roles, activity logs, system logs, system health). Inside CREOMS an Admin acts exactly as a Manager, and their approvals and audit entries carry their own name. Managers never get the Portal.

## Staff / Employee

Staff do the shop's daily work: anything that is easy to undo.

- **Summary** shows their own work for the day ("My work today").
- **Clients:** read profiles; write notes and tasks.
- **Orders:** confirm Cash on Delivery Orders, quote the delivery fee, check the COD flags. They never confirm Online (Xendit) Orders, because those are paid at checkout.
- **Delivery:** pack, dispatch (book Lalamove or paste a Lalamove/Grab link), mark delivered, record failed deliveries and the cash collected.
- **Returns:** inspect what came back, record the QA check, mark items sellable or damaged, request a replacement or refund.
- **Tickets and Conversations:** claim, reply, put on hold, escalate, write internal notes, use AI assist.
- **AI insights** (since 30 Nov 2026): the same as Managers, including Feedback, complaint themes and Copilot, limited to the Modules they hold.
- **No access** to Management (Approvals, ID checks, Commerce Settings), Reports, or the Portal.

### "Request approval"

When Staff try something that needs a Manager, they see **Request approval…** in place of the button. They give a reason, and the request goes to [[Approvals]]. Examples:

- rejecting a placed Order or cancelling an **unpaid** one (since 4 Dec 2026)
- cancelling a **paid** Order (it refunds the money)
- cancelling after dispatch
- writing off damaged or undelivered stock
- deciding a Return (refund, replacement, reject)
- changing a refund destination
- setting a shop price

![Staff see Request approval on a paid Order](images/orders/order-detail-staff.png)

## Manager (CREOMS Manager, General Manager, CEO, VP, Admin)

Everything Staff can do, plus:

- **Approves** anything involving money, removing stock, overriding an AI warning, or moving someone else's work: refunds, rejecting or cancelling any Order, replacements, write-offs, refund destinations, shop prices and Senior/PWD ID checks. **One Manager-level approval is final at any amount.** There is no separate CEO step; a request left from the old CEO step can be finished by any Manager.
- **Tickets:** reassign a Ticket, move all of an absent teammate's Tickets at once, take or send back escalations.
- **Reports:** Delivery reports, Ticket reports, Order assistant results.
- **Management:** [[Approvals]] and [[Commerce Settings]], while they hold the Management Module.
- **Summary** shows the whole team and the approvals waiting for them.

![Manager Summary shows approvals waiting](images/summary/summary-manager.png)

## Modules

The Portal grants Modules per person. A page opens only if you hold its Module; Summary widgets show only for Modules you hold.

| Module (Portal name) | Pages | Notes |
|---|---|---|
| Overview (*Dashboard*) | Summary, AI insights, Complaint themes | Feedback is an area inside Overview for everyone holding it |
| Customer Profiles | Clients | |
| Orders | Orders | |
| Products & Stocks | Products | |
| Payments | Transactions | |
| Fulfilment | Delivery, packing slips, failed deliveries | Delivery reports are Manager-only |
| Returns | Returns | |
| Customer Support (*Tickets*) | Tickets, Conversations, Order assistant | Ticket reports and assistant results are Manager-only |
| Management | Approvals, Settings | Manager-level Roles only; Staff can never hold it |

**Exception:** the Order detail page opens for anyone holding Orders, Payments, Fulfilment *or* Returns, and each person sees only the actions their Modules allow.

The Module list lives in `lib/portal/config.ts` (`MODULES`, `AREAS`, `MANAGER_AREAS`) and the page-to-Module map in `lib/portal/pages.ts`.

## For everyone: AI never acts on its own

Anything sent to a Customer, or that changes an Order, Ticket or payment, needs a person. Every accepted AI suggestion is logged with that person's name. See [[AI Rules]] for the three narrow exceptions.

## Figma notes

Each screen of the CRM prototype in Figma has a dark note card saying who can open it. Some notes still show "CEO (view)" or "Admin (view)" and mark AI insights as Manager-only; those are out of date. The rules on this page are current.
