# Orders

**Sidebar:** Business → Orders · **URL:** `/orders`, `/orders/[id]` · **Module:** Orders (the Order page also opens with Payments, Fulfilment or Returns) · **Who:** Staff and Managers

Orders are placed by Customers on the storefront and shown here as the store has them. Staff never create Orders; the one exception is the ₱0 Replacement Order a Manager approves on a Return.

![Orders list](images/orders/orders-list.png)

## The list

- Header buttons: **ID checks** (Managers, opens Approvals) and **Products**.
- **Tabs:** To pay, To ship, To receive, Completed, Failed, Cancelled, Returns, All (the Order phases, the same names the Customer sees). **Cancel requests** is a filter link beside the tabs.
- **Phases:** To pay is an unpaid GCash, Maya or bank Order, or a Cash on Delivery Order waiting for Staff to confirm it. To ship is paid (or Cash on Delivery confirmed) and shows its step, To pack then Packed. To receive is on the way or ready for pickup. Failed has a failed delivery not yet rebooked.
- **Search** by Order no., customer or product; filter by **Payment** and **Status**.
- If you hold Fulfilment, a row's status pill is also a button that opens the next move.
- COD flags show on rows so you know to double-check.

### Card view

Switch with the list/card toggle (your choice is remembered). Cards are grouped **To pay → To ship → To receive → Completed** on All (Completed shows the last 7 days); the other tabs show one grid. A Cash on Delivery card in To pay links to Confirm order; each other card's button opens its next move. Dragging a card to the next column only opens that move's confirm dialog. *What each move does* explains every step.

![Orders card view](images/orders/orders-board.png)

## The Order page

![Order detail as Manager](images/orders/order-detail-manager.png)

Cards: **Order status** progress, **Items** (with stock reserved), **Payment**, **Senior/PWD discount**, **Returns**, **Customer**, **Delivery address**, **Lalamove booking**, **Packing** and **Delivery photo**. A Replacement Order says which Order and Return it replaces.

## Confirming a Cash on Delivery Order

Online (GCash, Maya, bank) Orders are paid on Xendit at checkout; they show *Waiting for the Customer to pay through Xendit…* until paid and **never need Staff to confirm them**.

For a COD Order:

1. Click **Confirm** (or **Confirm free delivery**).
2. The dialog shows the Order, the **COD flags** and the **Delivery fee to charge**. If the Customer saw a live Lalamove quote at checkout, the fee is **locked** at that amount.
3. Check the total: Subtotal − Approved discount + Delivery fee = Total.
4. If there are flags, choose what to do:
   - *Call to confirm, then confirm the order*
   - *Ask the customer to pay by GCash first* (leaves the Order as it is)
   - *Confirm as is*
5. **Confirm order**. The Customer is emailed.

This waits for the server (a spinner shows); it is never optimistic because the Customer is told.

### COD flags

Flags are *reasons to double-check, not a verdict*. The Customer is never told. The rules (switchable in [[Commerce Settings]]):

- First order
- First order over a set amount
- Phone refused an earlier Order
- Earlier failed delivery

## Rejecting or cancelling

| Situation | Staff | Manager |
|---|---|---|
| Placed, not yet quoted | **Request approval to reject…** with a reason; the Order stays placed until a Manager approves | **Reject** with a reason |
| Unpaid | **Request approval to cancel…** with a reason | **Cancel order** |
| **Paid** (cancelling refunds it) | **Request approval…** with a reason | **Cancel and refund** — refunds through Xendit in the Manager's name |
| Dispatched | **Request approval…** | **Cancel order…**, then **Review cancellation…** and **Refund and settle stock…** (restock or write off) |

A cancelled paid Order shows its refund status and links to [[Transactions]]. If the refund never started, Managers get **Start refund**.

## Customer cancel requests

What a Customer's **Cancel** does depends on the Order's phase (owner's decision, 6 Dec 2026):

| Phase | What happens |
|---|---|
| **To pay** | The Order is cancelled at once on the storefront. Nothing was paid, so nobody needs to decide. |
| **To ship** | A cancel request. Packing and shipping pause, and the Order shows *Customer asked to cancel · a Manager decides*. Every Manager holding Orders gets a Portal notice and an email. |
| **To receive** onward | The Customer cannot cancel. A problem after delivery is a Return. |

Only a **Manager** decides a request, with **Review cancel request…** on the Order or on [[Approvals]]:

- **Approve**: cancel the Order and release its stock. A paid Order is refunded through Xendit under the Manager's name; see [[Refunds]].
- **Decline**: the Order carries on. Give a reason the Customer will see.

The Customer can withdraw a waiting request.

## Senior/PWD Orders

If the Customer's Senior/PWD ID is waiting for review, the Order cannot be confirmed or quoted yet. Staff see that a Manager reviews the ID; Managers get **Review the ID**. See [[Senior PWD Discount]].

## Fulfilment on the Order page

With the Fulfilment Module you can **Print packing slip**, **Pack order**, **Mark as dispatched** and **Mark as delivered** here too. See [[Delivery]] for each step, and the **Failed delivery** page.

## Emails that failed

If the store could not send an Order email, a **Resend … email** button appears.
