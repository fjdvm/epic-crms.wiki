# Order Assistant

**URL:** `/tickets/assistant` (handoffs), `/tickets/assistant/results` (Managers) · **Module:** Customer Support

The Order assistant is the storefront's AI chat for signed-in Customers. It is the **one place AI words reach a Customer without a person reviewing them**, so it has strict limits:

- **Read-only** — it never changes, cancels or refunds anything.
- **Own data only** — never another Customer's Order.
- **No promises** about refunds, discounts or replacements; those go to a person as a Ticket.
- Before handing off, it shows the Customer a summary, which the Customer approves before it reaches the team.

CREOMS never calls the assistant's model; it only reads what happened.

## Handoffs

![Handoffs](images/order-assistant/handoffs.png)

The **From order assistant** tab of Tickets lists every handoff: Ticket, Customer, Subject, *Why handed off*, Order, how long it has waited and the assignee. Tiles show how many questions it answered today without a Ticket and how many it handed off.

Why it hands off: damaged, wrong or spoiled item; food safety (always a person); refund, pricing or replacement (not allowed to answer); the Customer asked for a person or is upset; outside what it answers; an answer failed a check; no matching Order; Order already with the rider.

On a handed-off Ticket you see *What the customer already told the assistant*, the Customer-approved summary and the whole assistant conversation. If an assistant answer was wrong, **Mark wrong** with a reason.

## Results (Managers)

![Order assistant results](images/order-assistant/results.png)

Weekly from Monday (Manila time): questions asked, answered without a Ticket, handed off, marked wrong by staff, the top questions, and answers to review.
