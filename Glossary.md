# Glossary

The words CREOMS uses on screen and in code. Use these terms. The "Avoid" column lists words that cause confusion.

| Term | Meaning | Avoid |
|---|---|---|
| **Staff** | A person who signs in through the Portal and works in CREOMS. The Portal calls them a *User*. Each has one Role. Never a Customer. | User, admin |
| **Role** | What a Staff member is: Staff / Employee, CREOMS Manager, General Manager, CEO, VP or Admin. In CREOMS every Role except Staff acts as a **Manager**. See [[Roles and Permissions]]. | |
| **Manager-level** | CREOMS Manager, General Manager, CEO, VP and Admin. They have the same CREOMS access and permissions. | |
| **Portal** | The central sign-in site for every Bren Raphael's system. It grants Modules and runs user accounts. Signing out of CREOMS signs you out everywhere. | Auth app, login site |
| **Module** | An area of CREOMS that the Portal grants or removes per person, e.g. Orders or Returns. Each page belongs to one Module. | Permission, feature |
| **Area** | A part of a Module with its own rule: Feedback (inside Overview), Senior/PWD ID checks (inside Management, Manager-only) and Ticket reports (inside Customer Support, Manager-only). | |
| **Customer** | A person who signed up on the storefront and verified their email. | User, account, contact |
| **Lead** | A person who signed up but has not verified their email yet. Leads are counted on the Summary but never listed in Clients. | |
| **Stage** | Where a Customer is in their life with the shop: New (no order), First order (1), Repeat (2+), At risk (no order in 60 days), Lost (no order in 120 days). | |
| **Order** | A purchase a Customer placed on the storefront. Staff never create Orders, except the ₱0 **Replacement Order** made when a Manager approves a replacement. | |
| **Cash on Delivery (COD)** | The Customer pays the rider. Staff confirm COD Orders and quote the delivery fee. | |
| **Online payment** | GCash, Maya or bank transfer, paid on Xendit's page at checkout. The Order is paid before Staff see it, so Staff never confirm it. | |
| **COD flag** | A reason to double-check a COD Order before confirming it (first order, large first order, earlier refusals or failed deliveries). Not a verdict. | |
| **Delivery fee** | What the Customer pays for delivery. Locked from the live Lalamove quote the Customer saw at checkout. | |
| **Free delivery** | A Delivery Order whose subtotal after discounts is over the threshold in [[Commerce Settings]]. | |
| **Return (RMA)** | A Customer's request to send back or be compensated for items, numbered RMA-n. See [[Returns]]. | |
| **Refund** | Money sent back to a Customer through Xendit after a Manager approves it. See [[Refunds]]. | |
| **Write-off** | Removing damaged or failed-delivery stock from what can be sold. Needs a Manager. | |
| **Approval / Request approval** | Staff ask a Manager to allow an action they cannot do themselves. One Manager-level approval is final. See [[Approvals]]. | |
| **Ticket** | A support case, numbered TKT-n, opened by a Customer, by the Order assistant, or by Staff. See [[Tickets]]. | |
| **Claimer** | The person working a Ticket. Only the Claimer replies to the Customer. | Owner, assignee |
| **Service level** | The first-reply and resolve targets for Tickets, in hours. | SLA |
| **Escalation** | A Claimer asking every Manager for help on a Ticket. | |
| **Order assistant** | The storefront AI that answers a signed-in Customer about their own Orders, read-only, and hands off to a person as a Ticket. | Chatbot |
| **Copilot** | The AI advisor button on every CREOMS page. Advice only. | |
| **AI insights** | The morning AI review of the shop's data, with cards to look at. Suggestions only. | |
| **Senior/PWD discount** | A legal discount for verified Senior Citizens and Persons with Disability, after a Manager checks their ID. | |
| **ID check** | A Manager's review of an uploaded Senior/PWD ID photo. | |
| **Audit event** | A record of who did what, sent to the shared audit log and viewed in the Portal. | |

## Sidebar names vs Module names

The sidebar uses short names. The Portal keeps the original Module names.

| Sidebar | Portal Module | URL |
|---|---|---|
| Summary, AI insights | Overview (stored as *Dashboard*) | `/dashboard`, `/dashboard/ai-insights` |
| Clients | Customer Profiles | `/customer-profiles` |
| Orders | Orders | `/orders` |
| Products | Products & Stocks | `/orders/stock` |
| Transactions | Payments | `/transactions` (old `/payments` redirects) |
| Delivery | Fulfilment | `/delivery` (old `/fulfilment` redirects) |
| Returns | Returns | `/returns` |
| Tickets, Conversations | Customer Support (stored as *Tickets*) | `/tickets`, `/conversations` |
| Approvals, Settings | Management | `/approvals`, `/management/commerce-settings` |
